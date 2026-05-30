<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [What a custom format must provide](#what-a-custom-format-must-provide)
- [How InvoiceSuite finds a custom provider](#how-invoicesuite-finds-a-custom-provider)
- [The InvoiceSuiteClassFinder cache](#the-invoicesuiteclassfinder-cache)
- [Step 1: Decide what the format is responsible for](#step-1-decide-what-the-format-is-responsible-for)
- [Step 2: Create a provider scaffold](#step-2-create-a-provider-scaffold)
- [Step 3: Implement the provider class](#step-3-implement-the-provider-class)
- [Step 4: Implement the root model and serializer setup](#step-4-implement-the-root-model-and-serializer-setup)
- [Step 5: Implement the reader](#step-5-implement-the-reader)
- [Step 6: Implement the builder](#step-6-implement-the-builder)
- [Step 7: Use method tracing consistently](#step-7-use-method-tracing-consistently)
- [Step 8: Use the MessageBag correctly](#step-8-use-the-messagebag-correctly)
- [Step 9: Understand the traits used by custom formats](#step-9-understand-the-traits-used-by-custom-formats)
- [Step 10: Add optional XSD validation support](#step-10-add-optional-xsd-validation-support)
- [Step 11: Add optional PDF embedding support](#step-11-add-optional-pdf-embedding-support)
- [Step 12: Rebuild discovery and verify the provider](#step-12-rebuild-discovery-and-verify-the-provider)
- [Implementation checklist](#implementation-checklist)
- [Summary](#summary)
- [Related documentation](#related-documentation)

# Overview

This guide explains how to implement a custom document format for InvoiceSuite.

A custom format is not just a single class. It is a small set of classes that work together:

- a provider derived from `InvoiceSuiteAbstractDocumentFormatProvider`
- a reader derived from `InvoiceSuiteAbstractDocumentFormatReader`
- a builder derived from `InvoiceSuiteAbstractDocumentFormatBuilder`
- a root model and related model classes
- serializer configuration for the format-specific object tree
- optionally XSD validation support
- optionally hybrid PDF support

The provider is the central entry point. It defines the format, the reader, the builder, the serializer setup, detection rules, validation support, and PDF support.

The reader and builder then work with the format-specific root model:

- the reader turns serialized content into a root object and exposes read methods
- the builder creates a root object, fills it, and serializes it back to XML or another supported content type

The built-in `InvoiceSuiteZfFxComfortProvider`, `InvoiceSuiteZfFxProviderReader`, and `InvoiceSuiteZfFxProviderBuilder` are good reference implementations because they show the expected structure clearly.

# What a custom format must provide

A minimal custom format needs these three classes:

```text
InvoiceSuiteMyFormatProvider.php
InvoiceSuiteMyFormatProviderReader.php
InvoiceSuiteMyFormatProviderBuilder.php
```

A practical folder layout can look like this:

```text
src/
  documents/
    providers/
      myformat/
        InvoiceSuiteMyFormatProvider.php
        InvoiceSuiteMyFormatProviderReader.php
        InvoiceSuiteMyFormatProviderBuilder.php
        InvoiceSuiteMyFormatSerializerHandler.php
        models/
          MyFormatDocument.php
          ...
        metadata/
          ...
        xsd/
          myformat.xsd
```

The exact model and metadata layout depends on the format. The important point is that the provider, reader, builder, model tree, and serializer setup must describe the same document structure.

Do not duplicate responsibilities:

- format identity belongs into the provider
- content detection belongs into the provider
- serializer wiring belongs into the provider
- root-object initialization belongs into the builder
- read access belongs into the reader
- write access belongs into the builder
- non-fatal diagnostics belong into the MessageBag
- tracing belongs around reader and builder methods, not into the model classes

# How InvoiceSuite finds a custom provider

InvoiceSuite uses `InvoiceSuiteClassFinder` to search for classes that extend `InvoiceSuiteAbstractDocumentFormatProvider`.

The discovery process is conceptually simple:

1. Composer must know the class through autoloading.
2. `InvoiceSuiteClassFinder` reads the registered Composer class maps.
3. It checks which classes are subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`.
4. These provider classes become available to the reader and builder facade classes.

A custom provider must therefore satisfy all of these points:

- the provider class must be autoloadable through Composer
- the provider class must extend `InvoiceSuiteAbstractDocumentFormatProvider`
- the provider must return a reader class derived from `InvoiceSuiteAbstractDocumentFormatReader`
- the provider must return a builder class derived from `InvoiceSuiteAbstractDocumentFormatBuilder`

Strictly speaking, provider auto-detection looks for subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`. In practice, the provider is only usable if the referenced reader and builder classes also derive from the correct abstract base classes. Otherwise discovery may succeed, but actual reading or building will fail when InvoiceSuite tries to instantiate the reader or builder.

## Why `composer dump-autoload` matters

`InvoiceSuiteClassFinder` can only find classes that Composer already knows about.

After adding a provider, reader, builder, model class, serializer handler, or changing PSR-4 mappings, refresh Composer autoloading:

```bash
composer dump-autoload
```

For optimized autoloading, use:

```bash
composer dump-autoload -o
```

If Composer does not know your class yet, InvoiceSuite cannot discover it.

This is the most common reason why a new custom provider is not found even though the PHP file already exists in the project.

# The InvoiceSuiteClassFinder cache

`InvoiceSuiteClassFinder` keeps an in-memory cache for subclass lookups and also writes cache files under InvoiceSuite's internal cache directory.

That is useful for performance, but it also means this practical rule matters:

- when you add or rename provider classes, refresh Composer autoloading
- when autoloading is refreshed, the provider discovery cache should be cleared as well

A project can wire this into `composer.json`:

```json
"scripts": {
    "post-autoload-dump": [
        "horstoeko\\invoicesuite\\utils\\InvoiceSuiteClassFinder::clearCache"
    ]
}
```

With that hook in place, this command refreshes Composer autoloading and clears the InvoiceSuite class finder cache:

```bash
composer dump-autoload
```

To rebuild the provider discovery cache explicitly, use:

```bash
vendor/bin/invoicesuite invoicesuite:cache:rebuild
```

To check the discovered providers, use:

```bash
vendor/bin/invoicesuite invoicesuite:providers:list
```

# Step 1: Decide what the format is responsible for

Before writing code, define the boundaries of the custom format.

Important questions are:

- Is the format XML, JSON, or another supported content type?
- What is the root model class?
- How can a document be recognized reliably?
- Which serializer groups are needed?
- Are custom JMS serializer handlers needed?
- Are serializer listeners or subscribers needed?
- Is there an XSD schema?
- Can the format be embedded into a PDF document?
- Which methods should be exposed on the builder?
- Which methods should be exposed on the reader?

This avoids a common design problem: moving format rules into random reader or builder methods. Stable format rules should usually live in the provider, because the provider describes the format.

Good examples of provider-level rules are:

- a customization ID
- a profile ID
- a guideline context parameter
- default PDF attachment filenames
- allowed PDF attachment filenames
- XMP profile values
- schema file paths
- serializer groups

# Step 2: Create a provider scaffold

InvoiceSuite contains a console command that can create the first provider, reader, and builder files for a custom format:

```bash
vendor/bin/invoicesuite invoicesuite:providers:make \
    'MyCompany\InvoiceSuiteExtensions\documents\providers\myformat' \
    src/documents/providers/myformat \
    InvoiceSuiteMyFormatProvider \
    --unique-id=myformat \
    --description='My custom invoice format'
```

The command writes three files into the target directory:

- `InvoiceSuiteMyFormatProvider.php`
- `InvoiceSuiteMyFormatProviderReader.php`
- `InvoiceSuiteMyFormatProviderBuilder.php`

The generated classes are a scaffold only. They already use the correct abstract base classes, but the format-specific parts still have to be completed manually.

That usually includes:

- provider version
- content type
- root model class
- content recognition
- serializer metadata
- serializer handlers
- serializer listeners or subscribers
- XSD support
- PDF support
- reader methods
- builder methods
- tests

After generating or editing the classes, refresh discovery in this order:

```bash
composer dump-autoload
vendor/bin/invoicesuite invoicesuite:cache:rebuild
vendor/bin/invoicesuite invoicesuite:providers:list
```

# Step 3: Implement the provider class

The provider class is the central format definition. It must extend `InvoiceSuiteAbstractDocumentFormatProvider`.

Its job is to define:

- a stable provider ID
- the content type
- a short description
- the provider version
- format parameters
- serializer metadata directories
- serializer handlers
- serializer listeners
- serializer subscribers
- serializer groups
- the recognition logic for incoming serialized content
- the root model class
- the reader class
- the builder class
- optional PDF support
- optional XSD support

A simplified provider skeleton can look like this:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use Closure;
use DOMDocument;
use DOMXPath;
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
use horstoeko\invoicesuite\utils\InvoiceSuiteContentType;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\MyFormatDocument;
use z4kn4fein\SemVer\Version;

class InvoiceSuiteMyFormatProvider extends InvoiceSuiteAbstractDocumentFormatProvider
{
    public function getUniqueId(): string
    {
        return 'myformat';
    }

    public function getContentType(): InvoiceSuiteContentType
    {
        return InvoiceSuiteContentType::XML;
    }

    public function getDescription(): string
    {
        return 'My custom invoice format';
    }

    public function getVersion(): Version
    {
        return Version::create(1, 0, 0);
    }

    /**
     * @return array<string, mixed>
     */
    public function getParameters(): array
    {
        return [
            'CustomizationId' => 'urn:example:myformat:invoice:1',
            'ProfileId' => 'urn:example:myformat:profile:1',
        ];
    }

    /**
     * @return array<string, string>
     */
    public function getSerializerMetadataDirectories(): array
    {
        return [];
    }

    /**
     * @return array<int, string>
     */
    public function getSerializerHandlers(): array
    {
        return [
            InvoiceSuiteMyFormatSerializerHandler::class,
        ];
    }

    /**
     * @return array<string, Closure>
     */
    public function getSerializerListeners(): array
    {
        return [];
    }

    /**
     * @return array<int, string>
     */
    public function getSerializerSubscribers(): array
    {
        return [];
    }

    /**
     * @return array<string>
     */
    public function getSerializerGroups(): array
    {
        return ['myformat'];
    }

    public function getSerializedContentMatchesScheme(
        string $serializedContent
    ): bool {
        $previousUseInternalErrors = libxml_use_internal_errors(true);
        libxml_clear_errors();

        try {
            $contentDomDocument = new DOMDocument();

            if (!$contentDomDocument->loadXML($serializedContent)) {
                return false;
            }

            $contentDomXPath = new DOMXPath($contentDomDocument);
            $contentDomXPath->registerNamespace('my', 'urn:example:myformat:invoice:1');

            return false !== $contentDomXPath->query('/my:Invoice')
                && 1 === $contentDomXPath->query('/my:Invoice')->length;
        } finally {
            libxml_clear_errors();
            libxml_use_internal_errors($previousUseInternalErrors);
        }
    }

    public function getRootClassName(): string
    {
        return MyFormatDocument::class;
    }

    public function getReaderClassName(): string
    {
        return InvoiceSuiteMyFormatProviderReader::class;
    }

    public function getBuilderClassName(): string
    {
        return InvoiceSuiteMyFormatProviderBuilder::class;
    }

    /**
     * @return array<string>
     */
    public function getPdfAllowedAttachmentFilenames(): array
    {
        return [];
    }

    public function getPdfDefaultAttachmentFilename(): string
    {
        return '';
    }

    public function getPdfConstructorClassName(): string
    {
        return '';
    }

    public function getValidationXsdFilename(): string
    {
        return '';
    }
}
```

The example intentionally keeps optional PDF and XSD support empty. That is valid. A provider should only declare optional capabilities that really exist.

## Recognition logic

The recognition method is important:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
```

InvoiceSuite first checks the content type through `getIsSatisfiableBySerializedContent()`. After that, the provider-specific recognition method decides whether the document really belongs to this provider.

For XML formats, prefer `DOMDocument` and `DOMXPath`. Avoid a casual string match for serious format detection. The built-in ZUGFeRD / Factur-X and Peppol providers are good references here.

Good recognition logic should:

- reject invalid XML safely
- use namespaces correctly
- check the root element
- check stable format identifiers such as customization ID, profile ID, or guideline context parameter
- avoid false positives against similar formats

## Provider parameters

`getParameters()` is the right place for stable format-specific values.

The builder and reader can access them through the inherited current-provider helpers:

```php
$customizationId = $this->getCurrentDocumentFormatProviderParameterValue(
    'CustomizationId',
    ''
);
```

There are typed helpers for integer and boolean values as well:

```php
$maxLineCount = $this->getCurrentDocumentFormatProviderParameterValueInt('MaxLineCount', 0);
$strictMode = $this->getCurrentDocumentFormatProviderParameterValueBool('StrictMode', false);
```

Use provider parameters for stable format rules. Do not scatter those values across unrelated builder or reader methods.

# Step 4: Implement the root model and serializer setup

The root model is the object returned by `getRootClassName()`.

For a builder, InvoiceSuite creates this object automatically during construction through `HandlesDocumentRootObject`.

For a reader, InvoiceSuite creates it by deserializing the incoming content through JMS Serializer.

The root model must therefore match the serializer setup:

- the PHP object tree must represent the document structure
- properties must be serializable and deserializable
- serializer groups must match the provider's `getSerializerGroups()` result
- custom scalar handling must be implemented through serializer handlers if needed
- listeners or subscribers should only be used for real serializer events

The provider controls serializer setup through these methods:

```php
public function getSerializerMetadataDirectories(): array;
public function getSerializerHandlers(): array;
public function getSerializerListeners(): array;
public function getSerializerSubscribers(): array;
public function getSerializerGroups(): array;
```

`HandlesDocumentSerializer` builds the serializer from this provider information. The reader and builder both inherit that behavior from their abstract base classes.

If the model classes use JMS annotations, metadata directories can be empty. If the format uses external metadata files, return the matching metadata directories.

A custom serializer handler is useful when the raw XML representation does not map cleanly to normal PHP scalar types or enums.

# Step 5: Implement the reader

The reader class must extend `InvoiceSuiteAbstractDocumentFormatReader`.

The base class already handles:

- the current format provider
- serializer initialization
- deserialization through `deserializeFromContent()`
- the document root object
- the MessageBag
- method tracing

A custom reader should focus on format-specific read access.

A useful pattern is a small typed helper for the root object:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatReader;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\MyFormatDocument;

class InvoiceSuiteMyFormatProviderReader extends InvoiceSuiteAbstractDocumentFormatReader
{
    protected function getMyFormatRootObject(): MyFormatDocument
    {
        return $this->getDocumentRootObject();
    }

    public function getDocumentNo(?string &$newDocumentNo): static
    {
        $this->traceMethodEnter(__METHOD__);

        $newDocumentNo = $this->getMyFormatRootObject()->getId()?->getValue() ?? '';

        return $this->traceMethodExit(__METHOD__);
    }
}
```

The example only shows the pattern. In a real reader, all abstract methods inherited through `InvoiceSuiteAbstractDocumentBaseReader` must be implemented.

Reader methods should usually:

- call `traceMethodEnter(__METHOD__)` at the beginning
- read from the typed root object
- set the by-reference output parameter
- call `traceMethodExit(__METHOD__)` before returning normally
- use `traceMethodEarlyExit()` if a guard condition prevents normal processing
- add MessageBag entries for non-fatal diagnostic information

Keep reader methods business-oriented. Application code should not need to know the internal structure of your model tree.

# Step 6: Implement the builder

The builder class must extend `InvoiceSuiteAbstractDocumentFormatBuilder`.

The base class already handles:

- the current format provider
- serializer initialization
- root object creation
- serialization through `getContent()`
- saving serialized content through `saveContentToFile()`
- the MessageBag
- method tracing

A custom builder should focus on filling the format-specific root object.

Use the same typed-root-object pattern as in the reader:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatBuilder;
use horstoeko\invoicesuite\utils\InvoiceSuiteStringUtils;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\MyFormatDocument;

class InvoiceSuiteMyFormatProviderBuilder extends InvoiceSuiteAbstractDocumentFormatBuilder
{
    public function initDocumentRootObject(): static
    {
        $this->getMyFormatRootObject()
            ->getCustomizationIdWithCreate()
            ->setValue(
                $this->getCurrentDocumentFormatProviderParameterValue('CustomizationId', '')
            );

        return $this;
    }

    protected function getMyFormatRootObject(): MyFormatDocument
    {
        return $this->getDocumentRootObject();
    }

    public function setDocumentNo(?string $newDocumentNo = null): static
    {
        $this->traceMethodEnter(__METHOD__);

        if (InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentNo)) {
            return $this->traceMethodEarlyExit(
                __METHOD__,
                'stringIsNullOrEmpty',
                'InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentNo)'
            );
        }

        $this->getMyFormatRootObject()->getIdWithCreate()->setValue($newDocumentNo);

        return $this->traceMethodExit(__METHOD__);
    }
}
```

The example shows three important patterns:

1. `initDocumentRootObject()` is the right place for required default values from the provider.
2. The builder uses a typed helper to avoid repeated untyped root-object access.
3. Guard conditions return through `traceMethodEarlyExit()` so the MessageBag explains why the method did nothing.

The example only shows the pattern. In a real builder, all abstract methods inherited through `InvoiceSuiteAbstractDocumentBaseBuilder` must be implemented.

Builder methods should usually:

- accept nullable values if they mirror the existing InvoiceSuite builder style
- use InvoiceSuite utility classes for checks and conversions where possible
- avoid silently writing invalid structures
- use early exits for empty optional values
- add MessageBag entries for non-fatal diagnostics
- return `static` for fluent usage

# Step 7: Use method tracing consistently

Reader and builder classes inherit tracing through `HandlesMethodTracing`.

The available trace methods are:

```php
protected function traceMethodCall(
    string $newMethod,
    string $newEvent,
    string $newReason = '',
    string $newGuard = ''
): static;

protected function traceMethodEnter(string $newMethod): static;
protected function traceMethodExit(string $newMethod): static;
protected function traceMethodEarlyExit(
    string $newMethod,
    string $newReason,
    string $newGuard
): static;
```

In normal reader and builder code, use the three specific wrappers:

- `traceMethodEnter(__METHOD__)`
- `traceMethodExit(__METHOD__)`
- `traceMethodEarlyExit(__METHOD__, $reason, $guard)`

`traceMethodCall()` is the generic internal method behind those wrappers. Custom format code should normally not call it directly unless there is a very specific reason.

## Normal method flow

For a normal successful method call, use this structure:

```php
public function setDocumentCurrency(?string $newDocumentCurrency = null): static
{
    $this->traceMethodEnter(__METHOD__);

    $this->getMyFormatRootObject()
        ->getDocumentCurrencyWithCreate()
        ->setValue($newDocumentCurrency ?? '');

    return $this->traceMethodExit(__METHOD__);
}
```

This creates trace messages for entering and leaving the method.

## Early exit flow

Use `traceMethodEarlyExit()` when a method intentionally does nothing because a guard condition prevents useful work.

```php
if (InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentCurrency)) {
    return $this->traceMethodEarlyExit(
        __METHOD__,
        'stringIsNullOrEmpty',
        'InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentCurrency)'
    );
}
```

The reason should be short and stable. The guard should describe the condition that caused the early exit.

Examples for reasons:

- `stringIsNullOrEmpty`
- `datetimeIsNullOrEmpty`
- `oneIsNullOrEmpty`
- `allIsNullOrEmpty`
- `unsupportedDocumentType`
- `invalidTaxCategory`

The guard should be readable and specific enough to explain the skipped operation.

## What tracing writes to the MessageBag

Tracing is implemented through the MessageBag.

A normal enter or exit trace adds an info message with additional data similar to this:

```php
[
    'event' => 'enter',
    'method' => 'MyProviderBuilder::setDocumentNo',
    'reason' => '',
    'guard' => '',
    'istrace' => 'yes',
]
```

An early exit adds an `early_exit` trace and also an exit warning with additional data similar to this:

```php
[
    'event' => 'exit',
    'method' => 'MyProviderBuilder::setDocumentNo',
    'reason' => 'stringIsNullOrEmpty',
    'guard' => 'InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentNo)',
    'istrace' => 'yes',
    'early_exit' => 'yes',
]
```

This makes tracing useful for debugging fluent builder calls. If a method did not write anything because a value was empty or invalid, the MessageBag can show exactly where and why it returned early.

# Step 8: Use the MessageBag correctly

Reader and builder classes inherit MessageBag support through `HandlesMessageBag`.

The MessageBag is intended for diagnostics, tracing, validation-like information, and non-fatal problems. It should not be used as a replacement for the document model itself.

## Adding messages

Use the severity-specific methods when possible:

```php
$this->addInfoMessageToMessageBag('The document was initialized.');

$this->addWarningMessageToMessageBag(
    'The optional buyer reference was empty.',
    null,
    ['field' => 'BuyerReference']
);

$this->addErrorMessageToMessageBag(
    'The document type is not supported by this provider.',
    null,
    ['documentType' => $newDocumentType]
);

$this->addInternalErrorMessageToMessageBag(
    'The serializer returned an unexpected object type.'
);
```

Use severities consistently:

- `INFO` for informational diagnostics and traces
- `WARNING` for recoverable situations or skipped optional data
- `ERROR` for problems that make the produced or read document questionable
- `INTERNALERROR` for unexpected internal states

Hard failures should still use exceptions where the library cannot continue safely.

## Reading messages

The inherited methods allow checking, counting, and reading messages:

```php
$builder->hasMessagesInMessageBag();
$builder->hasWarningMessagesInMessageBag();
$builder->hasErrorOrInternalErrorMessagesInMessageBag();

$builder->countInfoMessagesInMessageBag();
$builder->countWarningMessagesInMessageBag();
$builder->countErrorOrInternalErrorMessagesInMessageBag();

$warnings = $builder->getWarningMessagesInMessageBag();
$errors = $builder->getErrorOrInternalErrorMessagesInMessageBag();
```

`InvoiceSuiteMessageBag` is iterable, countable, and JSON serializable. Each item is represented by `InvoiceSuiteMessageBagItem` and contains:

- message content
- severity
- timestamp
- additional data

That means a caller can inspect messages programmatically after building, reading, or validating a document.

## Clearing and copying messages

A MessageBag can be cleared:

```php
$builder->clearMessageBag();
```

Messages can also be copied from one MessageBag into another:

```php
$builder->copyFromMessageBag($validator->getMessageBag());
```

That is useful when a higher-level component wants to keep diagnostics from a lower-level operation.

## MessageBag and validators

Validators also use `HandlesMessageBag` through `InvoiceSuiteAbstractDocumentValidator`.

A custom format does not automatically need a custom validator. But if you add one, the same MessageBag rules apply:

- add warnings for recoverable validation findings
- add errors for validation failures
- use internal errors for unexpected validator states
- expose the result through the inherited MessageBag methods

For XSD validation, the provider only has to expose the XSD file. The existing validator infrastructure can then use the provider's schema support.

# Step 9: Understand the traits used by custom formats

Most traits are already applied by the abstract base classes. A normal custom provider, reader, and builder should not blindly add traits again.

## Traits inherited by custom readers and builders

When your reader extends `InvoiceSuiteAbstractDocumentFormatReader`, it inherits these traits:

- `HandlesCurrentDocumentFormatProvider`
- `HandlesDocumentRootObject`
- `HandlesDocumentSerializer`
- `HandlesMessageBag`
- `HandlesMethodTracing`

When your builder extends `InvoiceSuiteAbstractDocumentFormatBuilder`, it inherits the same traits.

That means custom reader and builder classes already have access to:

- the current provider
- provider parameters
- the document root object
- the initialized serializer
- MessageBag functionality
- method tracing

You do not need to add these traits again in a normal custom reader or builder.

## Provider class

The provider class extends `InvoiceSuiteAbstractDocumentFormatProvider` and does not normally need traits.

The provider should stay a clear, explicit format definition. Avoid putting mutable state, tracing, or MessageBag handling into the provider unless there is a very specific reason.

## Traits that are useful in special cases

InvoiceSuite contains additional traits that are useful in specific internal contexts:

| Trait | Typical use |
| --- | --- |
| `HandlesDocumentFormatProviders` | Resolving and registering available providers in facade classes, commands, and validators. |
| `HandlesCallForwarding` | Forwarding facade calls to the current format-specific reader or builder. Usually not needed inside a custom provider implementation. |
| `HandlesSafeInvoking` | Compatibility facades that need safe optional method calls. Usually not needed for new provider code. |
| `HandlesRawContents` | Storing original XML or PDF content in facades, validators, and PDF helpers. |
| `HandlesKeyValuePairs` | Temporary key-value state inside a builder if a format really needs it. Use sparingly. |
| `HandlesObjectFlags` | Flags on generated model objects, mostly useful for serializer/model internals. |

The important rule is simple: derive from the correct abstract base class first. Only add an extra trait if the class really needs that specific behavior.

# Step 10: Add optional XSD validation support

XSD validation is optional.

If the format has a schema, the provider can expose it through `getValidationXsdFilename()`:

```php
public function getValidationXsdFilename(): string
{
    return __DIR__ . '/xsd/myformat.xsd';
}
```

InvoiceSuite checks XSD support through `getValidationXsdAvailable()` on the provider. That method returns `true` only if:

- `getValidationXsdFilename()` is not empty
- the referenced file is readable

If your format does not support XSD validation, return an empty string:

```php
public function getValidationXsdFilename(): string
{
    return '';
}
```

Do not return a placeholder path. A provider should only advertise XSD validation if the schema really exists and belongs to that provider.

# Step 11: Add optional PDF embedding support

PDF embedding is also optional and is defined at provider level.

A provider declares PDF support through these methods:

```php
public function getPdfAllowedAttachmentFilenames(): array;
public function getPdfDefaultAttachmentFilename(): string;
public function getPdfConstructorClassName(): string;
```

InvoiceSuite checks PDF support through `getIsPdfSupportAvailable()` on the provider. PDF support is available only if:

- a PDF constructor class name is returned
- the constructor class derives from `InvoiceSuiteAbstractPdfConstructor`
- at least one allowed attachment filename exists
- a default attachment filename exists

A provider with PDF support can look like this:

```php
public function getPdfAllowedAttachmentFilenames(): array
{
    return [
        'myformat-invoice.xml',
    ];
}

public function getPdfDefaultAttachmentFilename(): string
{
    return 'myformat-invoice.xml';
}

public function getPdfConstructorClassName(): string
{
    return InvoiceSuiteMyFormatPdfConstructor::class;
}
```

If the format does not support hybrid PDF documents, keep these methods empty:

```php
public function getPdfAllowedAttachmentFilenames(): array
{
    return [];
}

public function getPdfDefaultAttachmentFilename(): string
{
    return '';
}

public function getPdfConstructorClassName(): string
{
    return '';
}
```

That is valid and better than declaring incomplete PDF support.

# Step 12: Rebuild discovery and verify the provider

After adding or changing the custom provider, run:

```bash
composer dump-autoload
vendor/bin/invoicesuite invoicesuite:cache:rebuild
vendor/bin/invoicesuite invoicesuite:providers:list
```

Then test the provider through the normal facade classes.

For reading:

```php
$documentReader = InvoiceSuiteDocumentReader::createFromContent($content);

$documentNo = null;
$documentReader->getDocumentNo($documentNo);
```

For building:

```php
$documentBuilder = InvoiceSuiteDocumentBuilder::createWithFormatProvider(
    new InvoiceSuiteMyFormatProvider()
);

$documentBuilder
    ->setDocumentNo('INV-1000')
    ->setDocumentCurrency('EUR');

$content = $documentBuilder->getContent();
```

After building or reading, inspect the MessageBag when debugging:

```php
if ($documentBuilder->hasWarningMessagesInMessageBag()) {
    foreach ($documentBuilder->getWarningMessagesInMessageBag() as $messageBagItem) {
        echo $messageBagItem->getMessageContent();
    }
}
```

This is especially useful when builder methods use `traceMethodEarlyExit()`.

# Implementation checklist

Use this checklist when reviewing a custom format implementation:

- The provider is autoloadable by Composer.
- The provider extends `InvoiceSuiteAbstractDocumentFormatProvider`.
- The provider has a stable `getUniqueId()` value.
- The provider returns the correct `InvoiceSuiteContentType`.
- The provider returns a meaningful `getVersion()` value.
- `getSerializedContentMatchesScheme()` avoids false positives.
- The provider returns the correct root model class.
- The provider returns a reader class derived from `InvoiceSuiteAbstractDocumentFormatReader`.
- The provider returns a builder class derived from `InvoiceSuiteAbstractDocumentFormatBuilder`.
- Serializer groups match the model annotations or metadata.
- Serializer handlers are registered only when needed.
- Serializer listeners and subscribers are registered only when needed.
- The reader has a typed helper for the root object.
- The builder has a typed helper for the root object.
- The builder initializes required root values in `initDocumentRootObject()`.
- Reader and builder methods use tracing consistently.
- Early exits use a clear reason and a readable guard.
- Non-fatal diagnostics are written to the MessageBag.
- Real hard failures still throw exceptions.
- XSD support is declared only if the schema exists and is readable.
- PDF support is declared only if all required PDF pieces exist.
- `composer dump-autoload` has been run after adding classes.
- `invoicesuite:cache:rebuild` has been run after changing provider discovery.
- `invoicesuite:providers:list` shows the provider.
- Unit tests cover provider detection, reading, building, and important early exits.

# Summary

A custom InvoiceSuite format should be built around one clear provider, one reader, and one builder.

The provider describes the format and wires everything together. The reader exposes business-oriented read access. The builder exposes business-oriented write access and initializes the root object according to provider parameters.

The abstract reader and builder base classes already provide the important infrastructure:

- current provider handling
- serializer handling
- root-object handling
- MessageBag support
- method tracing

Use those inherited features instead of rebuilding them in custom classes.

For tracing, prefer a consistent method shape:

```php
$this->traceMethodEnter(__METHOD__);

// do work or return through traceMethodEarlyExit()

return $this->traceMethodExit(__METHOD__);
```

For diagnostics, use the MessageBag. For hard failures, throw exceptions. For optional unsupported features, return empty provider values instead of incomplete placeholder implementations.

# Related documentation

- [Architecture](https://github.com/horstoeko/invoicesuite/wiki/Architecture) explains the provider, reader, and builder model behind custom formats.
- [Console commands](https://github.com/horstoeko/invoicesuite/wiki/Console-commands) documents the `invoicesuite:providers:make`, cache, and detection commands used while developing providers.
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) is useful when comparing custom provider capabilities with built-in providers.
- [Class and method overview](https://github.com/horstoeko/invoicesuite/wiki/Class-and-method-overview) links to generated references for existing providers, readers, and builders.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) explains how validators use provider capabilities such as XSD support.
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) explains PDF embedding from the application side.
