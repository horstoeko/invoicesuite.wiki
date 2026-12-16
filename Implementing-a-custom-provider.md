<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [The mental model](#the-mental-model)
- [What belongs where](#what-belongs-where)
- [Before writing code](#before-writing-code)
- [A practical folder layout](#a-practical-folder-layout)
- [Step 1: Register the provider in Composer's class map](#step-1-register-the-provider-in-composers-class-map)
- [Step 2: Start with the provider scaffold](#step-2-start-with-the-provider-scaffold)
- [Step 3: Implement the provider deliberately](#step-3-implement-the-provider-deliberately)
- [Step 4: Design the model tree and serializer setup together](#step-4-design-the-model-tree-and-serializer-setup-together)
- [Step 5: Implement the reader as a stable read API](#step-5-implement-the-reader-as-a-stable-read-api)
- [Step 6: Implement the builder as a stable write API](#step-6-implement-the-builder-as-a-stable-write-api)
- [Step 7: Use tracing where it helps](#step-7-use-tracing-where-it-helps)
- [Step 8: Use the MessageBag for diagnostics, not for control flow](#step-8-use-the-messagebag-for-diagnostics-not-for-control-flow)
- [Step 9: Use traits with restraint](#step-9-use-traits-with-restraint)
- [Step 10: Add XSD support only when the provider really has a schema](#step-10-add-xsd-support-only-when-the-provider-really-has-a-schema)
- [Step 11: Add PDF support only when the provider can build a valid hybrid PDF](#step-11-add-pdf-support-only-when-the-provider-can-build-a-valid-hybrid-pdf)
- [Step 12: Rebuild discovery and test the provider from the outside](#step-12-rebuild-discovery-and-test-the-provider-from-the-outside)
- [A realistic implementation order](#a-realistic-implementation-order)
- [Review checklist](#review-checklist)
- [Related documentation](#related-documentation)

# Overview

This guide explains how to add a new document format to InvoiceSuite.

A custom format is not implemented by one large class. It is a small format package built around three central classes:

- a provider derived from `InvoiceSuiteAbstractDocumentFormatProvider`
- a reader derived from `InvoiceSuiteAbstractDocumentFormatReader`
- a builder derived from `InvoiceSuiteAbstractDocumentFormatBuilder`

Around those three classes you normally also need a root model, child model classes, JMS serializer attributes or external metadata, and sometimes a serializer handler. XSD validation and PDF embedding are optional. They should only be declared when the format really supports them.

The most important rule is simple: keep the provider boring and precise. It should describe the format. The reader should read. The builder should write. The model should represent the serialized structure. When those boundaries stay clean, the format remains maintainable.

# The mental model

InvoiceSuite works with a provider-based architecture.

The public classes such as `InvoiceSuiteDocumentReader` and `InvoiceSuiteDocumentBuilder` are facade classes. They do not know every invoice syntax in detail. Instead, they resolve a provider and forward the actual format-specific work to the reader or builder owned by that provider.

The flow for reading looks like this:

1. Application code passes serialized content to `InvoiceSuiteDocumentReader::createFromContent()`.
2. InvoiceSuite resolves all available providers.
3. Each provider is asked whether the content can belong to it.
4. The matching provider creates its format-specific reader.
5. The reader deserializes the content into the provider's root model.
6. Application code calls neutral read methods such as `getDocumentNo()`.

The flow for building is similar, but starts with the provider ID:

1. Application code calls `InvoiceSuiteDocumentBuilder::createByProviderUniqueId()`.
2. InvoiceSuite resolves the provider with this unique ID.
3. The provider creates its format-specific builder.
4. The builder creates and initializes the provider's root model.
5. Application code calls neutral write methods such as `setDocumentNo()`.
6. `getContent()` serializes the root model with the serializer setup defined by the provider.

That is why a provider is more than a label. It is the contract between the public API and the format-specific implementation.

# What belongs where

A custom implementation becomes much easier to review when every part has a narrow job.

| Part | Responsibility | Should not do |
| --- | --- | --- |
| Provider | Format identity, content type, detection, root class, reader class, builder class, serializer setup, parameters, optional XSD/PDF capability. | Business-level reading or writing. |
| Reader | Read values from the deserialized root object and expose them through the neutral reader API. | Guess the provider, rebuild serializer setup, change format rules. |
| Builder | Fill the root object and serialize it through the base class. | Detect incoming content, validate whole documents as a side effect. |
| Root model and child models | Represent the serialized document structure. | Hide business logic in model setters. |
| Serializer handler | Bridge format-specific scalar or value-object serialization that cannot be mapped cleanly with serializer attributes. | Become a place for general reader or builder logic. |
| MessageBag | Collect diagnostics, trace entries and non-fatal findings. | Replace exceptions or the document model. |
| Traits | Share focused, reusable behavior. | Become a dumping ground for unrelated helper methods. |

A good sign is that a new developer can open the provider and understand the format's identity without reading hundreds of builder methods.

# Before writing code

Before touching PHP files, decide what the new format actually is. This sounds obvious, but it prevents most later cleanup work.

Answer these questions first:

- Is the serialized document XML or JSON?
- What is the stable root element or root structure?
- Which value identifies the profile or variant?
- Does the format have one profile or several profiles?
- Can several provider classes share one reader and one builder?
- Which values are fixed provider parameters?
- Which values must be supplied by application code through builder methods?
- Which read methods are expected by the neutral reader API?
- Can the format be validated by XSD?
- Can the format be embedded into a PDF document?
- Are serializer attributes enough, or is a custom handler needed?

For formats with several closely related profiles, prefer several small provider classes that share the same reader and builder when the XML structure is the same. ZUGFeRD / Factur-X providers are a useful reference for that pattern: the provider changes profile parameters, while the reader and builder can stay shared.

Do not create separate reader and builder classes just because there are several profile names. Create separate reader and builder classes only when the structure or behavior really differs.

# A practical folder layout

A custom format can live in the library itself or in a separate Composer package. The important part is that Composer can autoload the provider class.

A practical layout looks like this:

```text
src/
  documents/
    providers/
      myformat/
        InvoiceSuiteMyFormatProvider.php
        InvoiceSuiteMyFormatProviderReader.php
        InvoiceSuiteMyFormatProviderBuilder.php
        InvoiceSuiteMyFormatSerializerHandler.php
        InvoiceSuiteMyFormatChecksProfiles.php
        models/
          main/
            MyFormatInvoice.php
            MyFormatInvoiceType.php
          basic/
            AmountType.php
            IdentifierType.php
            TextType.php
        xsd/
          myformat.xsd
```

This is only an example. The exact layout depends on the format. Keep related classes close together, but do not force everything into one directory if the format has many model classes.

A naming convention that works well in InvoiceSuite is:

- `InvoiceSuiteMyFormatProvider` for the provider
- `InvoiceSuiteMyFormatProviderReader` for the reader
- `InvoiceSuiteMyFormatProviderBuilder` for the builder
- `InvoiceSuiteMyFormatSerializerHandler` for serializer-specific value conversion
- `InvoiceSuiteMyFormatChecksProfiles` for profile checks that are shared by reader and builder

The names should explain the purpose. Avoid names such as `Helper`, `Manager`, or `Processor` unless the class really has a narrow and obvious job.

# Step 1: Register the provider in Composer's class map

InvoiceSuite discovers providers through Composer's registered class map. `InvoiceSuiteClassFinder` looks there for classes that are subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`.

A PSR-4 mapping makes a known class autoloadable. InvoiceSuite enumerates class-map entries, so register the provider directory explicitly under `autoload.classmap` to ensure discovery also works without an optimized autoloader.

When InvoiceSuite is installed as a dependency, add the provider directory to the `composer.json` of the application:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        },
        "classmap": [
            "src/InvoiceSuite/Providers/"
        ]
    }
}
```

The directory name is only an example. It can point to any dedicated directory that contains the application's custom provider classes.

If the custom provider is delivered as a separate Composer package, that package should declare its own provider directory under `autoload.classmap`:

```json
{
    "autoload": {
        "psr-4": {
            "Acme\\InvoiceSuite\\": "src/"
        },
        "classmap": [
            "src/Providers/"
        ]
    }
}
```

After adding, removing or renaming provider classes, rebuild Composer's autoload files:

```bash
composer dump-autoload
```

The `-o` option is not required for directories explicitly listed under `autoload.classmap`.

The provider must also be instantiable without constructor arguments. The discovery code creates providers with `new $className()`. A provider constructor with required parameters will therefore break discovery. Put stable configuration into `getParameters()` instead of constructor arguments.

Discovery is restricted to `horstoeko\invoicesuite` by default. Include your custom namespace before creating readers or builders:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::addDiscoveryNamespace('MyCompany\InvoiceSuiteExtensions');
```

Replace the example namespace with your provider namespace. For several namespaces, use `addDiscoveryNamespaces()` with an array. Both methods preserve the configured namespace list and ignore `null` and empty strings. Use `setDiscoveryNamespaces()` to replace the list or `setDefaultDiscoveryNamespaces()` to restore the built-in default. See [Provider discovery namespaces](https://github.com/horstoeko/invoicesuite/wiki/Configuration#provider-discovery-namespaces) for details.

If the provider does not appear, check both its Composer class-map entry and the configured discovery namespaces. A class that is only available through a PSR-4 lookup is not enumerated by the ClassFinder.

`InvoiceSuiteClassFinder` also caches subclass lookups in memory and on disk. Clearing the file-based cache after autoload changes avoids confusing old results. By default, the file-based cache uses the `classfinder` subdirectory of the common cache root. Configure `InvoiceSuiteSettings::setCacheRootDirectory()` or `setClassFinderCacheDirectory()` before discovery if your application needs a different location. See [Class finder cache directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#class-finder-cache-directory) for details.

For the default cache location, use:

```bash
vendor/bin/invoicesuite invoicesuite:cache:clear
vendor/bin/invoicesuite invoicesuite:cache:rebuild --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='MyCompany\InvoiceSuiteExtensions'
```

A project can also wire cache clearing into Composer:

```json
{
    "scripts": {
        "post-autoload-dump": [
            "horstoeko\\invoicesuite\\utils\\InvoiceSuiteClassFinder::clearCache"
        ]
    }
}
```

Then `composer dump-autoload` also clears the InvoiceSuite class finder cache resolved in the Composer process. If your application configures a custom cache location, ensure the same setting is applied in the process that clears the cache. Neither this helper nor the cache commands clears the JMS serializer cache.

# Step 2: Start with the provider scaffold

InvoiceSuite provides a command for generating the first provider, reader and builder files:

```bash
vendor/bin/invoicesuite invoicesuite:providers:make \
    'MyCompany\InvoiceSuiteExtensions\documents\providers\myformat' \
    src/documents/providers/myformat \
    InvoiceSuiteMyFormatProvider \
    --unique-id=myformat \
    --description='My custom invoice format'
```

The command creates:

```text
InvoiceSuiteMyFormatProvider.php
InvoiceSuiteMyFormatProviderReader.php
InvoiceSuiteMyFormatProviderBuilder.php
```

Treat those files as a starting point, not as finished code. The scaffold cannot know your model class, serializer groups, profile identifiers, XSD file or PDF capabilities.

After generation, go through the provider first. Do not start by filling hundreds of reader or builder methods. If the provider is not correct, reader and builder code will be built on sand.

Also check the content type constant in the generated provider. The actual enum cases are `InvoiceSuiteContentType::XML` and `InvoiceSuiteContentType::JSON`.

# Step 3: Implement the provider deliberately

The provider class is the format definition. It must extend `InvoiceSuiteAbstractDocumentFormatProvider` and implement all abstract methods.

A compact XML provider skeleton can look like this:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use Closure;
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
use horstoeko\invoicesuite\utils\InvoiceSuiteContentType;
use horstoeko\invoicesuite\utils\InvoiceSuiteXmlUtils;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\main\MyFormatInvoice;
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
            $contentDomDocument = InvoiceSuiteXmlUtils::loadXml($serializedContent);

            if (false === $contentDomDocument) {
                return false;
            }

            $contentDomXPath = InvoiceSuiteXmlUtils::createDomXPath($contentDomDocument);
            $contentDomXPath->registerNamespace('my', 'urn:example:myformat:invoice:1');

            $invoiceNodes = $contentDomXPath->query('/my:Invoice');
            $customizationIdNodes = $contentDomXPath->query(
                "/my:Invoice/my:CustomizationId[text()='urn:example:myformat:invoice:1']"
            );

            return false !== $invoiceNodes
                && false !== $customizationIdNodes
                && 1 === $invoiceNodes->length
                && 1 === $customizationIdNodes->length;
        } finally {
            libxml_clear_errors();
            libxml_use_internal_errors($previousUseInternalErrors);
        }
    }

    public function getRootClassName(): string
    {
        return MyFormatInvoice::class;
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

This skeleton does not try to be clever. That is intentional. A provider should be easy to read.

## Provider identity

`getUniqueId()` is used by `InvoiceSuiteDocumentBuilder::createByProviderUniqueId()`. Keep it stable. Changing it is a breaking change for application code.

Good IDs are short, lowercase and profile-aware when needed:

```text
myformat
myformatbasic
myformatcomfort
myformatextended
```

Avoid marketing names or version numbers unless the version is part of the actual provider identity.

`getVersion()` is the provider implementation version. It is not automatically the same as the invoice standard version. Use it to describe the version of this provider implementation.

## Content type

`getContentType()` tells InvoiceSuite how the document should be serialized and deserialized. Currently the enum has these cases:

```php
InvoiceSuiteContentType::XML;
InvoiceSuiteContentType::JSON;
```

Most electronic invoice formats in this library are XML-based. Do not use JSON just because some surrounding API transports JSON. The content type describes the invoice document content itself.

## Provider parameters

`getParameters()` is the right place for stable format facts.

Good parameter candidates are:

- customization ID
- profile ID
- guideline context parameter
- business process ID
- XMP profile name and version
- maximum supported profile
- default flags that shape generated XML

Reader and builder classes can access provider parameters through inherited helper methods:

```php
$customizationId = $this->getCurrentDocumentFormatProviderParameterValue(
    'CustomizationId',
    ''
);

$strictMode = $this->getCurrentDocumentFormatProviderParameterValueBool(
    'StrictMode',
    false
);
```

Use provider parameters for values that belong to the format definition. Do not repeat the same string literal throughout the builder.

## Recognition logic

`getSerializedContentMatchesScheme()` decides whether incoming content really belongs to the provider. This method is used after the general content type check.

For XML formats, prefer `InvoiceSuiteXmlUtils`, which creates and loads `DOMDocument` and `DOMXPath` instances consistently with the library. Do not use casual string matching for serious provider detection. Similar formats often share element names, namespaces and business terms. A loose detection method can easily select the wrong provider.

A good XML recognition method usually checks:

- whether the XML is parseable
- the root element
- the namespace
- one stable profile or customization identifier
- sometimes document type, if invoice and credit note share large parts of the structure

Keep detection strict enough to avoid false positives, but not so strict that valid documents are rejected because of optional elements.

A common mistake is checking only the root element. That is often not enough. UBL invoices, Peppol invoices and XRechnung UBL invoices can look very similar at root level. The profile or customization value is what usually makes the difference.

## Reader and builder class names

`getReaderClassName()` and `getBuilderClassName()` return the concrete classes used by the provider.

They must point to classes that derive from the correct abstract base classes:

- reader: `InvoiceSuiteAbstractDocumentFormatReader`
- builder: `InvoiceSuiteAbstractDocumentFormatBuilder`

Provider discovery only proves that the provider was found. It does not mean the reader and builder are usable. A wrong class name here will fail later when InvoiceSuite tries to instantiate or use the class.

## Optional capabilities

The provider also declares optional XSD and PDF support.

Return empty values when the feature is not supported:

```php
public function getValidationXsdFilename(): string
{
    return '';
}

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

Do not return placeholder paths or placeholder class names. That makes the provider look more capable than it is and leads to confusing runtime errors.

# Step 4: Design the model tree and serializer setup together

The provider's `getRootClassName()` returns the root model used by the serializer.

For a builder, the base class creates the root object when the builder is constructed:

```php
$this->createAndInitDocumentRootObjectByFormatProvider();
```

For a reader, the base class deserializes the content into this root object:

```php
$this->documentSerializer->deserialize(
    $fromContent,
    $this->getCurrentDocumentFormatProvider()->getRootClassName(),
    $this->getCurrentDocumentFormatProvider()->getContentType()->value,
    DeserializationContext::create()->setGroups(
        $this->getCurrentDocumentFormatProvider()->getSerializerGroups()
    )
);
```

That means the root class, model attributes and serializer groups must agree. If one of those three pieces is wrong, the reader may deserialize an incomplete object or the builder may serialize empty XML.

## Root model

A root XML model defines the XML root and namespaces through PHP attributes, as the bundled models do:

```php
use JMS\Serializer\Annotation as JMS;

#[JMS\XmlRoot(name: 'Invoice', namespace: 'urn:example:myformat:invoice:1')]
#[JMS\XmlNamespace(uri: 'urn:example:myformat:invoice:1', prefix: 'my')]
class MyFormatInvoice extends MyFormatInvoiceType
{
}
```

The concrete structure often lives in a base type class:

```php
use JMS\Serializer\Annotation as JMS;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\basic\MyFormatIdentifierType;

class MyFormatInvoiceType
{
    /**
     * @var null|MyFormatIdentifierType
     */
    #[JMS\Groups(['myformat'])]
    #[JMS\Type(MyFormatIdentifierType::class)]
    #[JMS\Expose]
    #[JMS\SerializedName('ID')]
    #[JMS\XmlElement(namespace: 'urn:example:myformat:invoice:1', cdata: false)]
    #[JMS\Accessor(getter: 'getID', setter: 'setID')]
    private ?MyFormatIdentifierType $iD = null;

    public function getID(): ?MyFormatIdentifierType
    {
        return $this->iD;
    }

    public function getIDWithCreate(): MyFormatIdentifierType
    {
        if (null === $this->iD) {
            $this->iD = new MyFormatIdentifierType();
        }

        return $this->iD;
    }

    public function setID(?MyFormatIdentifierType $newID): static
    {
        $this->iD = $newID;

        return $this;
    }
}
```

The `get...WithCreate()` pattern is useful for builders. It keeps builder code readable and avoids repeated null checks while creating nested XML structures.

Use `#[JMS\Type(MyFormatIdentifierType::class)]` for model-valued properties. Import the model class or use its fully qualified `::class` name. The `JMS\Serializer\Annotation` namespace contains the PHP attribute classes despite its name. DocBlock annotations additionally require a Doctrine annotation reader, which is not part of the package's declared dependencies.

## Serializer groups

`getSerializerGroups()` must match the groups used in model attributes or external metadata.

If the provider returns this:

```php
public function getSerializerGroups(): array
{
    return ['myformat'];
}
```

then the model properties that should be serialized need the matching `#[JMS\Groups(['myformat'])]` attribute.

If the group is missing, the property may be skipped even though the object is filled correctly.

## Serializer handlers

`HandlesDocumentSerializer` already registers default handlers, XML schema date handling and enum support. Add custom handlers only when normal mapping is not enough.

A custom handler is useful for things such as:

- a date format that differs from the default schema date handling
- enum-like values that are wrapped in custom classes
- special scalar objects generated from an XSD
- binary content that needs a specific representation

Do not put document navigation or business logic into a serializer handler. A handler should only convert between PHP values and serialized values.

## Metadata directories, listeners and subscribers

Return empty arrays when you do not need these extension points.

Use metadata directories when the format relies on external serializer metadata files instead of attributes.

Use listeners or subscribers when you really need serializer events. They are powerful, but they also make serialization behavior less obvious. Prefer model attributes and explicit model methods when possible.

# Step 5: Implement the reader as a stable read API

The reader extends `InvoiceSuiteAbstractDocumentFormatReader`. The base class already handles:

- the current provider
- serializer creation
- deserialization from content
- root object storage
- MessageBag handling
- method tracing

The reader should focus on one job: read business values from the deserialized root object.

A small typed root helper is usually worth it:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatReader;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\main\MyFormatInvoice;

class InvoiceSuiteMyFormatProviderReader extends InvoiceSuiteAbstractDocumentFormatReader
{
    protected function getMyFormatRootObject(): MyFormatInvoice
    {
        return $this->getDocumentRootObject();
    }
}
```

This helper is not business logic. It is a type boundary. It keeps the actual reader methods cleaner and helps static analysis understand the model type.

A read method can then stay simple:

```php
public function getDocumentNo(
    ?string &$newDocumentNo
): static {
    $this->traceMethodEnter(__METHOD__);

    $newDocumentNo = $this->getMyFormatRootObject()->getID()?->getValue() ?? '';

    $this->traceMethodExit(__METHOD__);

    return $this;
}
```

For by-reference output parameters, always set a value. Do not leave the caller's variable untouched. If the format has no value, return the neutral empty value used by the existing API style, for example `''`, `null`, `false`, or an empty DTO collection depending on the method.

## Iteration methods

The abstract reader API contains many `first...()` and `next...()` methods. These methods are used for document notes, positions, references, allowances, taxes and similar repeated structures.

Keep iteration state inside the reader, not inside the model classes. The model represents the document. The reader decides where it currently is while exposing the neutral API.

A practical pattern is:

- `firstDocumentNote()` resets the internal pointer and selects the first item
- `nextDocumentNote()` advances the pointer and returns `true` when an item exists
- `getDocumentNote()` reads from the current item

If a repeated structure does not exist in your format, return `false` from the navigation methods and neutral empty values from the getter.

## DTO conversion

`convertToDTO()` should read through the public reader methods where possible. That keeps DTO conversion consistent with normal read access.

A good DTO conversion method does not walk the model tree in a completely separate way unless there is a clear reason. Otherwise a bug can be fixed in `getDocumentNo()` but still exist in `convertToDTO()`.

# Step 6: Implement the builder as a stable write API

The builder extends `InvoiceSuiteAbstractDocumentFormatBuilder`. The base class already handles:

- the current provider
- serializer creation
- root object creation
- `getContent()`
- `saveContentToFile()`
- MessageBag handling
- method tracing

The builder should focus on filling the root object.

Use the same typed root helper pattern as in the reader:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatBuilder;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\main\MyFormatInvoice;

class InvoiceSuiteMyFormatProviderBuilder extends InvoiceSuiteAbstractDocumentFormatBuilder
{
    protected function getMyFormatRootObject(): MyFormatInvoice
    {
        return $this->getDocumentRootObject();
    }
}
```

## Initialize provider-defined values in `initDocumentRootObject()`

The builder root object is created during construction. After that, `initDocumentRootObject()` is called.

Use this method for values that must always exist for this provider:

```php
public function initDocumentRootObject(): static
{
    $this->getMyFormatRootObject()
        ->getCustomizationIdWithCreate()
        ->setValue(
            $this->getCurrentDocumentFormatProviderParameterValue('CustomizationId', '')
        );

    $this->getMyFormatRootObject()
        ->getProfileIdWithCreate()
        ->setValue(
            $this->getCurrentDocumentFormatProviderParameterValue('ProfileId', '')
        );

    return $this;
}
```

This is better than requiring every application to remember the same fixed values. If a value is part of the provider's profile definition, the provider or builder should supply it.

## Write methods should be small, but not microscopic

A builder method should usually:

1. trace method entry
2. handle guard conditions
3. map the neutral API value to the format model
4. trace method exit
5. return `static`

Example:

```php
public function setDocumentNo(
    ?string $newDocumentNo = null
): static {
    $this->traceMethodEnter(__METHOD__);

    if (InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentNo)) {
        return $this->traceMethodEarlyExit(
            __METHOD__,
            'stringIsNullOrEmpty',
            'InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentNo)'
        );
    }

    $this->getMyFormatRootObject()
        ->getIDWithCreate()
        ->setValue($newDocumentNo ?? '');

    $this->traceMethodExit(__METHOD__);

    return $this;
}
```

Do not split this into five private methods if those methods are used only once and do not clarify anything. InvoiceSuite builder methods are allowed to be direct as long as they are readable.

## Guard conditions

Use early exits for optional values that cannot be written meaningfully.

Good reasons are short and stable:

```text
stringIsNullOrEmpty
datetimeIsNullOrEmpty
oneIsNullOrEmpty
allIsNullOrEmpty
invalidDocumentType
unsupportedTaxRegistrationType
unsupportedProfile
```

The guard string should show the condition that caused the early exit. It is diagnostic text, so make it useful.

Do not use early exits to hide real errors. If a method cannot continue safely because the internal model is inconsistent, that is not a harmless skipped optional value. Throw an exception or add an error/internal-error message, depending on the severity.

## DTO creation

`createFromDTO()` should call builder methods instead of writing the whole model tree independently. That keeps DTO conversion and normal builder usage aligned.

Good pattern:

```php
public function createFromDTO(
    InvoiceSuiteDocumentHeaderDTO $newDocumentDTO
): static {
    $this->traceMethodEnter(__METHOD__);

    $this
        ->setDocumentNo($newDocumentDTO->getNumber())
        ->setDocumentType($newDocumentDTO->getType())
        ->setDocumentCurrency($newDocumentDTO->getCurrency());

    $this->traceMethodExit(__METHOD__);

    return $this;
}
```

This keeps the public builder methods as the single mapping layer.

# Step 7: Use tracing where it helps

Reader and builder classes inherit tracing through `HandlesMethodTracing`.

The available methods are:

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

In normal provider code, use the wrappers:

```php
$this->traceMethodEnter(__METHOD__);
$this->traceMethodExit(__METHOD__);
return $this->traceMethodEarlyExit(__METHOD__, 'reason', 'guard');
```

`traceMethodCall()` is the generic internal method behind those wrappers. Custom provider code should rarely call it directly.

## Normal flow

Use this shape for a normal successful method:

```php
public function setDocumentCurrency(
    ?string $newDocumentCurrency = null
): static {
    $this->traceMethodEnter(__METHOD__);

    $this->getMyFormatRootObject()
        ->getDocumentCurrencyCodeWithCreate()
        ->setValue($newDocumentCurrency ?? '');

    $this->traceMethodExit(__METHOD__);

    return $this;
}
```

## Early exit flow

Use `traceMethodEarlyExit()` when the method intentionally does nothing:

```php
if (InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentCurrency)) {
    return $this->traceMethodEarlyExit(
        __METHOD__,
        'stringIsNullOrEmpty',
        'InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentCurrency)'
    );
}
```

An early exit is not a failure by itself. It says: the method was called, but the input did not contain enough useful information to write anything.

## What tracing writes

Tracing writes into the MessageBag.

A normal `traceMethodEnter(__METHOD__)` adds an info message with additional data similar to this:

```php
[
    'event' => 'enter',
    'method' => 'InvoiceSuiteMyFormatProviderBuilder::setDocumentNo',
    'reason' => '',
    'guard' => '',
    'istrace' => 'yes',
];
```

A normal `traceMethodExit(__METHOD__)` adds another info message with `event` set to `exit`.

`traceMethodEarlyExit()` adds an info message with `event` set to `early_exit` and also a warning message that represents the implied exit:

```php
[
    'event' => 'exit',
    'method' => 'InvoiceSuiteMyFormatProviderBuilder::setDocumentNo',
    'reason' => 'stringIsNullOrEmpty',
    'guard' => 'InvoiceSuiteStringUtils::stringIsNullOrEmpty($newDocumentNo)',
    'istrace' => 'yes',
    'early_exit' => 'yes',
];
```

That warning is useful when debugging fluent builder calls. It answers the question: why did this method not write anything?

## When not to trace

Do not trace every tiny private helper just because tracing exists. Trace public reader and builder methods, and maybe larger protected mapping methods when they are important for debugging.

Tracing every low-level helper inside a loop can make the MessageBag noisy and large. The trace should explain the public API flow, not drown it.

# Step 8: Use the MessageBag for diagnostics, not for control flow

Reader, builder and validators use `HandlesMessageBag`.

The MessageBag is for diagnostics:

- tracing
- skipped optional values
- recoverable warnings
- validation findings
- information that helps diagnose reading or building

It is not a replacement for exceptions, return values, or the model tree.

## Adding messages

Use the severity-specific methods when possible:

```php
$this->addInfoMessageToMessageBag(
    'The document root object was initialized.'
);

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

Use the severities with a clear meaning:

| Severity | Use for |
| --- | --- |
| `INFO` | Trace entries and harmless diagnostic notes. |
| `WARNING` | Recoverable situations, skipped optional values, suspicious but non-fatal input. |
| `ERROR` | Problems that make the document questionable or invalid, but can still be collected. |
| `INTERNALERROR` | Unexpected internal states that should normally not happen. |

If the library cannot continue safely, throw an exception. Do not only add an error message and then continue with broken state.

## Reading messages

The facade classes expose the MessageBag of the active reader or builder. Typical checks are:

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

`InvoiceSuiteMessageBag` is iterable, countable and JSON serializable. Each item is an `InvoiceSuiteMessageBagItem` with message content, severity, timestamp and additional data.

## Clearing and copying messages

Use `clearMessageBag()` when the same reader or builder instance is reused for a separate diagnostic run:

```php
$builder->clearMessageBag();
```

Use `copyFromMessageBag()` when a higher-level component should keep diagnostics from a lower-level operation:

```php
$builder->copyFromMessageBag($validator->getMessageBag());
```

This is especially useful around validators, because validators also use the same MessageBag concept.

## MessageBag and validators

A custom provider does not automatically need a custom validator. If the format has an XSD, the existing XSD validator can use the provider's `getValidationXsdFilename()` support.

When implementing a custom validator, follow the same rule as reader and builder code:

- collect validation findings in the MessageBag
- use warnings for recoverable findings
- use errors for real validation failures
- use internal errors for broken validator state
- throw exceptions only when the validator itself cannot run safely

# Step 9: Use traits with restraint

Most traits needed by a custom reader or builder are already included by the abstract base classes.

`InvoiceSuiteAbstractDocumentFormatReader` and `InvoiceSuiteAbstractDocumentFormatBuilder` already use:

- `HandlesCurrentDocumentFormatProvider`
- `HandlesDocumentRootObject`
- `HandlesDocumentSerializer`
- `HandlesMessageBag`
- `HandlesMethodTracing`

Do not add those traits again in your custom reader or builder.

## Traits you normally do not need in a provider package

Some traits are meant for facade classes, commands, validators or internal helpers:

| Trait | Why a normal custom provider rarely needs it |
| --- | --- |
| `HandlesCallForwarding` | Used by facade classes to forward calls to the active format-specific reader or builder. |
| `HandlesDocumentFormatProviders` | Used where providers are resolved or registered. A provider itself should not resolve providers. |
| `HandlesRawContents` | Useful for facades and PDF helpers that keep original XML/PDF content. Normal reader/builder code already works on the root object. |
| `HandlesSafeInvoking` | Useful for compatibility code with optional method paths. New provider code should prefer explicit calls. |

Adding those traits to provider classes usually means responsibilities are drifting.

## Traits that can make sense

`HandlesKeyValuePairs` can be useful in a builder when the format needs temporary state while mapping several public API calls to one later XML structure. Use it sparingly and keep key names clear.

`HandlesObjectFlags` is often useful in generated model objects or serializer-related model code. It should not become a place for business decisions.

A format-specific trait can be useful when several provider variants share the same checks. For example, a `InvoiceSuiteMyFormatChecksProfiles` trait can hold profile comparison methods used by both reader and builder.

A good format-specific trait has a focused name and a focused job. A bad one is called `InvoiceSuiteMyFormatHelper` and slowly collects unrelated methods.

# Step 10: Add XSD support only when the provider really has a schema

XSD validation is optional.

If the format has a schema file, return the full filename:

```php
public function getValidationXsdFilename(): string
{
    return __DIR__ . '/xsd/myformat.xsd';
}
```

The provider method `getValidationXsdAvailable()` returns `true` only when:

- `getValidationXsdFilename()` is not empty
- the file is readable

If there is no schema, return an empty string:

```php
public function getValidationXsdFilename(): string
{
    return '';
}
```

Do not point to a directory, placeholder file or schema from a different profile. XSD support should be boring and exact.

Also remember that XSD validation is structural validation. It does not automatically prove that all business rules of a profile are fulfilled. For some formats, a rule-based validator may still be needed.

# Step 11: Add PDF support only when the provider can build a valid hybrid PDF

PDF support is optional and provider-level.

A provider declares PDF support through:

```php
public function getPdfAllowedAttachmentFilenames(): array;
public function getPdfDefaultAttachmentFilename(): string;
public function getPdfConstructorClassName(): string;
```

`getIsPdfSupportAvailable()` returns `true` only when:

- the PDF constructor class name is not empty
- the class derives from `InvoiceSuiteAbstractPdfConstructor`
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

If the format cannot be embedded into PDF, return empty values. That is not a weakness. It is an honest capability declaration.

Also be careful with attachment filenames. The filename is part of format interoperability. Do not invent a filename if the target standard requires a specific one.

# Step 12: Rebuild discovery and test the provider from the outside

After adding or changing a provider, run:

```bash
composer dump-autoload
vendor/bin/invoicesuite invoicesuite:cache:clear
vendor/bin/invoicesuite invoicesuite:cache:rebuild --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='MyCompany\InvoiceSuiteExtensions'
vendor/bin/invoicesuite invoicesuite:providers:list --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='MyCompany\InvoiceSuiteExtensions'
```

Replace the example namespace with your provider namespace. Each CLI invocation needs its own options. These commands do not inherit custom cache directory settings from a separate application process. In the application, configure discovery and any custom cache directories as shown in Step 1 before testing the provider through the public facade classes.

For building:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('myformat');

$documentBuilder
    ->setDocumentNo('INV-1000')
    ->setDocumentCurrency('EUR');

$content = $documentBuilder->getContent();
```

For reading:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$documentReader = InvoiceSuiteDocumentReader::createFromContent($content);

$documentNo = null;
$documentReader->getDocumentNo($documentNo);
```

When something does not work, inspect the MessageBag:

```php
foreach ($documentBuilder->getWarningMessagesInMessageBag() as $messageBagItem) {
    echo $messageBagItem->getMessageContent() . PHP_EOL;
}
```

This is particularly useful when builder methods use `traceMethodEarlyExit()`.

# A realistic implementation order

For a new format, this order usually works better than trying to implement everything at once.

1. Add provider, reader and builder scaffolds.
2. Make the provider discoverable.
3. Add the root model and enough serializer metadata to serialize an empty root document.
4. Implement provider detection against a tiny real sample document.
5. Implement `initDocumentRootObject()` in the builder.
6. Implement only a small set of mandatory builder methods.
7. Serialize a minimal valid document.
8. Read that document back through `InvoiceSuiteDocumentReader`.
9. Implement DTO conversion.
10. Add repeated structures such as notes, positions, taxes and references.
11. Add XSD support if a schema exists.
12. Add PDF support if the format really supports hybrid PDF documents.
13. Add tests for discovery, detection, serialization, deserialization, MessageBag output and early exits.
14. Run PHPStan and PHP-CS-Fixer.

This order gives you a working vertical slice early. That is easier to debug than a large half-finished provider package.

# Review checklist

Use this checklist before considering a custom provider complete.

## Provider

- The provider directory is registered under Composer's `autoload.classmap`.
- The provider namespace is included in the configured discovery namespaces.
- The provider is autoloadable by Composer.
- The provider can be instantiated without constructor arguments.
- `getUniqueId()` is stable and unique.
- `getContentType()` returns the real document content type.
- `getVersion()` returns a meaningful implementation version.
- `getParameters()` contains stable provider-level values, not random runtime state.
- `getSerializedContentMatchesScheme()` rejects invalid content safely.
- Detection checks root structure and stable format/profile identifiers.
- The root class name is correct.
- The reader class derives from `InvoiceSuiteAbstractDocumentFormatReader`.
- The builder class derives from `InvoiceSuiteAbstractDocumentFormatBuilder`.
- Optional XSD support is declared only when a readable schema exists.
- Optional PDF support is declared only when all PDF pieces exist.

## Serializer and model

- Serializer groups match model annotations or metadata.
- `@JMS\Type(...)` strings contain correct FQCNs.
- Required XML namespaces are declared on the root model.
- Repeated elements are mapped as arrays or lists correctly.
- Custom handlers are used only for real conversion problems.
- The builder can serialize a minimal root document.
- The reader can deserialize a real sample document.

## Reader

- All abstract reader methods are implemented.
- By-reference output parameters are always set.
- Repeated structures have clear pointer behavior.
- DTO conversion uses reader methods where practical.
- Public methods use tracing consistently.
- Missing optional structures return neutral values.

## Builder

- All abstract builder methods are implemented.
- `initDocumentRootObject()` writes mandatory provider-level values.
- Builder methods map the neutral API to the model tree directly and readably.
- Guard conditions use `traceMethodEarlyExit()` with clear reasons.
- DTO creation uses builder methods where practical.
- Public methods return `static` for fluent usage.

## Diagnostics and tests

- MessageBag entries use sensible severity levels.
- Tracing is useful but not noisy.
- Provider detection has positive and negative tests.
- Builder output can be read back by the reader.
- Important early exits are covered by tests.
- XSD support is tested if provided.
- PDF support is tested if provided.
- PHPStan passes with `build/phpstan.neon`.
- PHP-CS-Fixer is applied with `build/phpcsfixer.php`.

# Related documentation

- [Architecture](https://github.com/horstoeko/invoicesuite/wiki/Architecture) explains the provider, reader and builder model behind the library.
- [Console commands](https://github.com/horstoeko/invoicesuite/wiki/Console-commands) documents provider generation and cache commands.
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) helps compare custom provider capabilities with built-in providers.
- [Class and method overview](https://github.com/horstoeko/invoicesuite/wiki/Class-and-method-overview) links to the generated class reference pages.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) explains how validators use provider capabilities such as XSD support.
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) explains PDF embedding from the application side.
