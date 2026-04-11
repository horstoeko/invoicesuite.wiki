<!-- omit in toc -->
# Table of contents

- [Overview](#overview)
- [How a custom provider is found](#how-a-custom-provider-is-found)
- [What a custom provider consists of](#what-a-custom-provider-consists-of)
- [Recommended project structure](#recommended-project-structure)
- [Implementing the provider step by step](#implementing-the-provider-step-by-step)
- [Optional XSD validation](#optional-xsd-validation)
- [Optional PDF embedding](#optional-pdf-embedding)
- [Testing your provider](#testing-your-provider)
- [Coding style recommendations](#coding-style-recommendations)
- [Common pitfalls](#common-pitfalls)
- [Summary](#summary)

# Overview

This page explains how to implement a custom provider for InvoiceSuite.

A provider is the central integration point for a document format. It tells InvoiceSuite how a format is recognized, which reader and builder classes belong to it, which serializer configuration is needed, whether XSD validation is available, and whether the format supports embedding invoice XML into a PDF.

A good custom provider is not just a class that “makes InvoiceSuite accept another XML”. It is a small format package with clear responsibilities:

- the provider describes the format
- the reader reads it
- the builder writes it
- the model and serializer layer map it to XML
- XSD validation and PDF embedding are optional extensions

The most important practical question usually comes first: **how does InvoiceSuite actually find my provider?**

# How a custom provider is found

InvoiceSuite does not use a central manual registry where you have to add your provider class by hand. Instead, it uses automatic class discovery.

That is very convenient, but it also means that there are two different problems you have to think about from the beginning:

- **discovery**: can InvoiceSuite see your provider class at all?
- **matching**: if it can see the provider, does the provider correctly identify documents of your format?

If discovery fails, your provider does not exist from InvoiceSuite’s point of view. If discovery works but matching fails, the provider exists but will not be selected automatically for incoming documents.

## The role of `InvoiceSuiteClassFinder`

The automatic discovery is based on `InvoiceSuiteClassFinder`.

In practice, `InvoiceSuiteClassFinder` is the component that scans the classes available through Composer autoloading and collects provider candidates. It then keeps only those classes that actually extend `InvoiceSuiteAbstractDocumentFormatProvider`.

A simplified mental model looks like this:

1. Composer autoloading knows which classes exist.
2. `InvoiceSuiteClassFinder` looks at the available classes.
3. It filters them to provider classes.
4. InvoiceSuite uses that discovered provider list in the document facade classes.

So the first practical rule is simple:

**If Composer cannot see your provider class, InvoiceSuite cannot see it either.**

## Why `composer dump-autoload` matters

This is the point many developers overlook when they add a new provider for the first time.

If you add a new PHP class or change namespaces and paths, Composer may still work with outdated autoload information until you regenerate it.

That is why the first troubleshooting step should usually be:

```bash
composer dump-autoload
```

If you want Composer to build an optimized autoload map, use:

```bash
composer dump-autoload -o
```

In day-to-day work, this is often the practical way to “clear the discovery cache”.

## What about the `InvoiceSuiteClassFinder` cache?

When people talk about the `InvoiceSuiteClassFinder` cache, they usually mean the practical effect that InvoiceSuite works with a discovered class list that is based on the current Composer autoload state.

That means:

- if you add a provider class
- or move it to another namespace
- or change the autoload mapping

then InvoiceSuite may still behave as if nothing changed until the Composer autoload information is refreshed.

In practical terms, the safest sequence after adding or moving a provider is:

```bash
composer dump-autoload
```

or, if you want optimized autoload data:

```bash
composer dump-autoload -o
```

Then start a fresh CLI process, test run, or request cycle.

That is the important practical takeaway:

**You usually do not “manually clear InvoiceSuiteClassFinder” directly. You refresh what it sees by rebuilding Composer autoload information.**

## What has to be true for discovery to work?

For automatic discovery to work, your provider class must:

- be autoloadable through Composer
- extend `InvoiceSuiteAbstractDocumentFormatProvider`
- be located under a namespace and file path that matches your Composer autoload rules
- contain no syntax errors that prevent loading

A simple PSR-4 example in `composer.json` could look like this:

```json
{
  "autoload": {
    "psr-4": {
      "MyCompany\\InvoiceSuiteExtensions\\": "src/"
    }
  }
}
```

Then your provider class could live at:

```text
src/documents/providers/myformat/InvoiceSuiteMyFormatProvider.php
```

with a matching namespace such as:

```php
namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;
```

If you add that class and InvoiceSuite still does not find it, the first checks should be:

- is the namespace correct?
- is the file path correct?
- does the class extend `InvoiceSuiteAbstractDocumentFormatProvider`?
- does `composer dump-autoload` fix the issue?

## What happens during reading?

When you call one of the `InvoiceSuiteDocumentReader::createFrom...()` methods, InvoiceSuite does not require you to specify the provider manually.

Instead, it works roughly like this:

1. discover all available providers
2. keep only providers whose general content type fits
3. call `getSerializedContentMatchesScheme()` on the remaining candidates
4. use the first provider that positively identifies the document

That is why `getSerializedContentMatchesScheme()` is so important. Discovery alone is not enough. Your provider must also have reliable format recognition.

## What happens during building?

When you call `InvoiceSuiteDocumentBuilder::createByProviderUniqueId('myformat')`, InvoiceSuite does not perform content-based matching. In that case, it resolves the provider from the discovered provider list by its unique ID.

That means discovery still matters, but the important method here is:

```php
public function getUniqueId(): string
```

A builder can only be created if the provider:

- has been discovered successfully
- returns a stable and unique provider ID

## A practical troubleshooting order

If a custom provider does not work, use this order instead of changing random pieces of code.

### Step 1: Make sure the provider can be discovered

Check:

- Composer autoload settings
- namespace and file path
- inheritance from `InvoiceSuiteAbstractDocumentFormatProvider`
- `composer dump-autoload`

### Step 2: Make sure the provider can match documents

Check:

- `getContentType()`
- `getSerializedContentMatchesScheme()`
- whether your recognition logic is too broad or too strict

### Step 3: Only then debug reader or builder logic

If discovery and matching are wrong, debugging reader or builder methods is usually wasted effort.

# What a custom provider consists of

A complete custom provider normally has four main layers.

## Provider

The provider is the formal description of the format. It derives from `InvoiceSuiteAbstractDocumentFormatProvider` and defines the wiring.

A provider typically answers questions like these:

- What is the provider unique ID?
- Is the format XML-based?
- How can an incoming document be recognized?
- Which reader and builder classes should be used?
- Which serializer metadata, handlers, listeners, subscribers, and groups are required?
- Is XSD validation available?
- Is PDF embedding available?

## Reader

The reader derives from `InvoiceSuiteAbstractDocumentFormatReader` and is responsible for reading documents of your format.

A good reader exposes business values through a predictable API. It should not turn into a second serializer layer.

## Builder

The builder derives from `InvoiceSuiteAbstractDocumentFormatBuilder` and is responsible for writing documents of your format.

A good builder should give application code a stable and readable set of business methods instead of exposing low-level XML details.

## Model and serializer layer

Your model classes represent the actual XML structure of the format. InvoiceSuite uses JMS Serializer to serialize and deserialize these classes.

That means a provider is never complete without thinking about:

- the root object class
- serializer metadata
- optional custom handlers
- optional listeners and subscribers
- serializer groups if your format needs them

# Recommended project structure

The exact folder layout is up to you, but keeping it close to the built-in providers makes maintenance much easier.

A practical structure looks like this:

```text
src/
  documents/
    providers/
      myformat/
        InvoiceSuiteMyFormatProvider.php
        InvoiceSuiteMyFormatProviderReader.php
        InvoiceSuiteMyFormatProviderBuilder.php
        models/
          MyFormatDocument.php
          ...
        metadata/
          ...
        pdf/
          InvoiceSuiteMyFormatPdfConstructor.php
        xsd/
          myformat.xsd
```

A clear separation between provider, reader, builder, models, metadata, PDF code, and XSD files will save you time later.

# Implementing the provider step by step

## 1. Create the provider class

The provider class is the entry point for your format.

A minimal provider skeleton looks like this:

```php
<?php

declare(strict_types=1);

namespace horstoeko\invoicesuite\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
use horstoeko\invoicesuite\utils\InvoiceSuiteContentType;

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

    public function getParameters(): array
    {
        return [
            'CustomizationId' => 'urn:example:myformat:invoice:1',
            'ProfileId' => 'urn:example:myformat:profile:basic',
        ];
    }

    public function getSerializerMetadataDirectories(): array
    {
        return [
            __DIR__ . '/metadata',
        ];
    }

    public function getSerializerHandlers(): array
    {
        return [];
    }

    public function getSerializerListeners(): array
    {
        return [];
    }

    public function getSerializerSubscribers(): array
    {
        return [];
    }

    public function getSerializerGroups(): array
    {
        return ['myformat'];
    }

    public function getSerializedContentMatchesScheme(string $serializedContent): bool
    {
        return str_contains($serializedContent, 'urn:example:myformat:invoice:1');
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

This skeleton already shows the central contract of a provider.

A few implementation notes matter here:

- `getUniqueId()` should be stable and descriptive.
- `getContentType()` should reflect the real serialized format.
- `getSerializedContentMatchesScheme()` should be strict enough to avoid false positives.
- `getRootClassName()`, `getReaderClassName()`, and `getBuilderClassName()` should point to concrete classes.
- optional features such as XSD and PDF support should return empty values if not supported.

## 2. Implement reliable format recognition

Format recognition is one of the most important parts of a provider. A provider should not claim documents that belong to other formats.

Good recognition logic usually combines a few stable signals such as:

- namespace URIs
- root element names
- `CustomizationID`
- `ProfileID`
- guideline identifiers
- other format-specific markers

A simple example:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
{
    return str_contains($serializedContent, '<Invoice')
        && str_contains($serializedContent, 'urn:example:myformat:invoice:1')
        && str_contains($serializedContent, 'urn:example:myformat:profile:basic');
}
```

In production code, parsing the XML and inspecting real nodes is often safer than relying only on string checks.

## 3. Implement the root model and serializer metadata

Your provider must point to one root model class. That root model represents the document root of your format.

Example:

```php
<?php

declare(strict_types=1);

namespace horstoeko\invoicesuite\documents\providers\myformat\models;

class MyFormatDocument
{
    public ?string $id = null;
    public ?string $issueDate = null;
    public ?string $currencyCode = null;
}
```

In real providers, the model will of course be much richer. The important point is that the provider and the serializer must agree on the same model tree.

If you need custom XML element names, namespaces, attributes, collections, or value transformations, keep that logic in the serializer metadata layer instead of scattering it across reader and builder code.

## 4. Implement the reader

The reader should expose the important business values of your format through a predictable API.

A simplified skeleton:

```php
<?php

declare(strict_types=1);

namespace horstoeko\invoicesuite\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatReader;

class InvoiceSuiteMyFormatProviderReader extends InvoiceSuiteAbstractDocumentFormatReader
{
    public function getDocumentNo(?string &$documentNo): void
    {
        $documentNo = $this->getRootDocument()?->id;
    }

    public function getDocumentCurrency(?string &$currency): void
    {
        $currency = $this->getRootDocument()?->currencyCode;
    }
}
```

The exact methods depend on your format and the data you want to expose, but the style should stay consistent:

- use descriptive method names
- map from model values to business values
- keep the methods focused
- avoid serializer-specific code in the reader unless really necessary

## 5. Implement the builder

The builder should construct the document model in a clean and incremental way.

A simplified skeleton:

```php
<?php

declare(strict_types=1);

namespace horstoeko\invoicesuite\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatBuilder;

class InvoiceSuiteMyFormatProviderBuilder extends InvoiceSuiteAbstractDocumentFormatBuilder
{
    public function setDocumentNo(string $documentNo): self
    {
        $this->getRootDocument()->id = $documentNo;

        return $this;
    }

    public function setDocumentCurrency(string $currencyCode): self
    {
        $this->getRootDocument()->currencyCode = $currencyCode;

        return $this;
    }
}
```

A good builder should:

- initialize the root model cleanly
- provide stable and descriptive business methods
- validate arguments where appropriate
- keep format-specific XML details out of calling code

If your format supports DTO import, the builder should also participate in `createFromDTO()` in a structured and predictable way.

## 6. Add serializer handlers only when you really need them

Not every provider needs custom serializer handlers.

Use them only for cases such as:

- special decimal formatting
- code list transformations
- custom date or time formatting
- non-trivial XML value normalization
- special object or value mappings

The cleanest provider is usually the one that solves as much as possible in models and metadata and uses handlers only for real edge cases.

## 7. Expose parameters through `getParameters()`

`getParameters()` is the right place for stable format constants and profile-level values.

Typical examples are:

- customization identifiers
- profile identifiers
- guideline identifiers
- business process identifiers
- static namespace-related flags
- PDF-related metadata defaults

Keeping those values in the provider makes the reader and builder classes easier to read and maintain.

# Optional XSD validation

If your custom format has an XSD schema, you can expose it through the provider.

At provider level, the implementation is simple:

```php
public function getValidationXsdFilename(): string
{
    return __DIR__ . '/xsd/myformat.xsd';
}
```

If your format does not support XSD validation, return an empty string.

This optional hook allows your provider to participate in `InvoiceSuiteXsdDocumentValidator` without forcing XSD validation on every custom format.

Practical advice:

- keep the XSD file under version control
- use a path relative to the provider
- validate both positive and negative examples
- make sure your serializer really emits XML that matches the schema

A simple validation example from application code could look like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('myformat');
$builder->setDocumentNo('INV-1000');

$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentBuilder($builder);
$isValid = $validator->validate();
```

The exact validation workflow depends on your application, but the provider only needs to supply the XSD path.

# Optional PDF embedding

PDF embedding is also provider-dependent.

If your format should support hybrid PDF documents, your provider must define three PDF-related methods.

## Allowed attachment filenames

```php
public function getPdfAllowedAttachmentFilenames(): array
{
    return [
        'myformat-invoice.xml',
    ];
}
```

This tells InvoiceSuite which attachment filenames are acceptable for the embedded invoice XML.

## Default attachment filename

```php
public function getPdfDefaultAttachmentFilename(): string
{
    return 'myformat-invoice.xml';
}
```

This is the default name used when the invoice XML is embedded into a PDF.

## PDF constructor class

```php
public function getPdfConstructorClassName(): string
{
    return InvoiceSuiteMyFormatPdfConstructor::class;
}
```

The PDF constructor is the format-specific piece that knows how to build a compliant hybrid PDF for your provider.

If your format does not support PDF embedding, keep these methods empty.

A minimal provider without PDF support is perfectly valid. Only implement PDF support if the format specification and your use case actually require it.

## Example PDF constructor skeleton

```php
<?php

declare(strict_types=1);

namespace horstoeko\invoicesuite\documents\providers\myformat\pdf;

class InvoiceSuiteMyFormatPdfConstructor
{
    // Implement the provider-specific PDF embedding logic here.
}
```

The exact constructor API depends on the PDF embedding base classes you choose to build on, but the design principle stays the same: PDF-specific logic belongs in a dedicated class, not in the provider, reader, or builder.

# Testing your provider

A custom provider should be tested from three directions.

## Recognition tests

Make sure your provider recognizes valid documents and rejects foreign documents.

This is especially important if your format is structurally similar to other XML invoice families.

## Reader tests

Test that the reader extracts the expected values from realistic documents.

Typical targets are:

- document number
- dates
- currencies
- parties
- taxes
- totals
- positions

## Builder tests

Test that the builder produces correct documents and that serialized output can be read back again.

A strong custom-provider test strategy often includes:

- build a document
- serialize it
- read it again
- compare the key business values

## Optional validation and PDF tests

If your provider exposes XSD validation, test valid and invalid documents.

If your provider supports PDF embedding, test:

- embedding invoice XML into a PDF
- reading the embedded document back again
- allowed attachment filename handling

# Coding style recommendations

A custom provider becomes hard to maintain very quickly if the code style is inconsistent or if XML details are mixed into every class.

A few habits help a lot.

## Keep classes focused

- the provider should wire things together
- the reader should read
- the builder should build
- the PDF constructor should handle PDF-specific logic
- validators should stay validation-specific

Do not turn the provider class into a place for business logic.

## Prefer clear method names

Builder and reader methods should describe business intent, not low-level XML mechanics.

Good examples:

- `setDocumentNo()`
- `setDocumentCurrency()`
- `getDocumentNo()`
- `getDocumentCurrency()`

Avoid vague names that force the caller to understand your XML structure.

## Keep validation and normalization close to the boundary

Input normalization belongs near the builder boundary.

Document interpretation belongs in the reader.

Do not spread small ad-hoc conversions across unrelated methods.

## Be strict with format recognition

Loose recognition logic may look convenient during development, but it creates hard-to-debug issues later when multiple providers could match the same document.

## Reuse existing conventions

If your format belongs to an existing syntax family, align naming, method style, and directory structure with the built-in providers. That makes the code easier to understand for future maintainers.

## Write code that is easy to test

Small methods, clear responsibilities, and explicit dependencies help much more than clever abstractions.

# Common pitfalls

A few mistakes appear again and again when implementing new providers.

## The provider is not discovered at all

Typical causes are:

- missing or wrong Composer autoload configuration
- namespace and file path mismatch
- forgetting `composer dump-autoload`
- syntax errors in the provider class

## Recognition logic is too broad

If `getSerializedContentMatchesScheme()` is too permissive, the wrong provider may claim a document.

## Serializer metadata and models do not match

If the root model and metadata drift apart, reading and writing become unstable quickly.

## PDF support is declared but not actually implemented

Only return PDF-related values if the provider truly supports the required constructor and filename rules.

## XSD path is wrong or unstable

Validation support is only useful if the XSD can always be resolved reliably.

## Reader and builder APIs drift apart

If the builder writes values in one conceptual model and the reader exposes another, your provider becomes difficult to reason about.

# Summary

A clean custom provider in InvoiceSuite is built around a simple principle: keep each responsibility in the right place.

- the provider defines the format
- the reader reads the format
- the builder writes the format
- the serializer layer maps models to XML
- XSD validation is optional
- PDF embedding is optional

If you start with discovery, make Composer autoloading part of your troubleshooting routine, implement strict format recognition, and keep the code readable, your custom format will integrate much more smoothly into the InvoiceSuite architecture.
