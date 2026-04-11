# Table of Contents

<!-- omit in toc -->
## Table of contents

- [Overview](#overview)
- [What a custom provider consists of](#what-a-custom-provider-consists-of)
- [Recommended project structure](#recommended-project-structure)
- [Implementing the provider step by step](#implementing-the-provider-step-by-step)
- [Optional XSD validation](#optional-xsd-validation)
- [Optional PDF embedding](#optional-pdf-embedding)
- [Registration and discovery](#registration-and-discovery)
- [Testing your provider](#testing-your-provider)
- [Coding style recommendations](#coding-style-recommendations)
- [Common pitfalls](#common-pitfalls)
- [Summary](#summary)

# Overview

This page explains how to implement a custom provider for InvoiceSuite.

A provider is the central integration point for a document format. It tells InvoiceSuite how a format is recognized, which reader and builder classes belong to it, which serializer configuration is needed, whether XSD validation is available, and whether the format supports embedding invoice XML into a PDF.

In practice, a complete custom provider usually consists of:

- one provider class
- one reader class
- one builder class
- one root model class or model tree
- serializer metadata and optional custom serializer handlers
- optionally one XSD file for validation
- optionally one PDF constructor for hybrid PDF support

If you keep these responsibilities well separated, adding a new format stays manageable and your code remains maintainable.

# What a custom provider consists of

A custom provider normally has four main layers.

## Provider

The provider is the formal description of the format. It derives from `InvoiceSuiteAbstractDocumentFormatProvider` and defines the format-specific wiring.

A provider typically answers questions like these:

- What is the provider unique ID?
- Is the format XML-based?
- How can an incoming document be recognized?
- Which reader and builder classes should be used?
- Which serializer metadata, handlers, listeners, subscribers, and groups are required?
- Is XSD validation available?
- Is PDF embedding available?

## Reader

The reader derives from `InvoiceSuiteAbstractDocumentFormatReader` and is responsible for reading a document of your format.

A reader should expose a clear, format-neutral API to application code. It should focus on extracting business information from the format-specific model, not on generic workflow concerns.

## Builder

The builder derives from `InvoiceSuiteAbstractDocumentFormatBuilder` and is responsible for writing a document of your format.

A builder should provide a clean and predictable set of methods for setting document data, business parties, taxes, totals, line items, and references.

## Model and serializer layer

Your model classes represent the actual XML structure of the format. InvoiceSuite uses JMS Serializer to serialize and deserialize these classes.

That means your provider is never complete without thinking about:

- root object class
- serializer metadata
- optional custom handlers
- optional listeners and subscribers
- groups, if your format needs them

# Recommended project structure

The exact folder layout is up to you, but keeping it consistent with the built-in providers makes maintenance easier.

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

A clear separation between provider, reader, builder, models, metadata, PDF code, and XSD files makes the provider much easier to understand later.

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
- `getRootClassName()`, `getReaderClassName()`, and `getBuilderClassName()` should point to concrete, dedicated classes.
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

In a production-grade provider, it is often better to parse the XML and inspect the actual nodes instead of relying only on raw string checks.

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
- custom date/time formatting
- non-trivial XML value normalization
- special object/value mappings

The cleanest provider is usually the one that solves as much as possible in models and metadata and uses handlers only for real format-specific edge cases.

## 7. Expose parameters through `getParameters()`

`getParameters()` is the right place for stable format constants and profile-level values.

Typical examples are:

- customization identifiers
- profile identifiers
- guideline identifiers
- business process identifiers
- static namespace-related flags
- PDF-related metadata defaults

Keeping those values in the provider makes your builder and reader classes easier to read and maintain.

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

# Registration and discovery

InvoiceSuite discovers providers automatically through its class discovery mechanism. In other words: you do not register a provider in a central array or a manual factory map. If your provider class is autoloadable and extends the correct abstract base class, InvoiceSuite can pick it up automatically.

## How auto-detecting of custom providers works

The auto-detection process is based on class discovery, not on hard-coded registration.

In practice, the sequence is this:

1. Composer autoload information must know your class.
2. InvoiceSuite scans the available classes through its internal class discovery helper.
3. Only classes that extend `InvoiceSuiteAbstractDocumentFormatProvider` are considered provider candidates.
4. The discovered provider classes are instantiated and made available to the reader and builder facade classes.
5. During document reading, InvoiceSuite asks the discovered providers whether they match the serialized content.
6. During document building, the provider can then be selected explicitly by its unique ID.

This means there are two different aspects to keep in mind:

- **discovery**: can InvoiceSuite see your provider class at all?
- **matching**: does your provider correctly recognize the document content?

A provider can only participate in automatic format recognition if both parts are implemented correctly.

## What your custom provider must fulfill

For automatic discovery to work, your provider class must:

- be autoloadable through Composer
- extend `InvoiceSuiteAbstractDocumentFormatProvider`
- be part of the application codebase that Composer knows about
- have a valid namespace / file path mapping
- contain no syntax errors that prevent loading

A simple example with PSR-4 autoloading could look like this in `composer.json`:

```json
{
  "autoload": {
    "psr-4": {
      "MyCompany\InvoiceSuiteExtensions\": "src/"
    }
  }
}
```

And then your provider class could live at:

```text
src/documents/providers/myformat/InvoiceSuiteMyFormatProvider.php
```

with a matching namespace such as:

```php
namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;
```

After adding a new provider class, refresh Composer autoloading so that the class discovery can see the new class:

```bash
composer dump-autoload
```

## What happens during reading

When you call `InvoiceSuiteDocumentReader::createFrom...()`, InvoiceSuite does not require you to specify the provider manually.

Instead, it works roughly like this:

- discover all available providers
- keep only providers whose general content type fits
- call `getSerializedContentMatchesScheme()` on each matching candidate
- use the first provider that positively identifies the document

That is why `getSerializedContentMatchesScheme()` should be implemented carefully. If it is too broad, your provider may claim documents that belong to another format. If it is too strict, valid documents of your own format may not be recognized.

A reliable provider therefore needs both:

- correct Composer visibility
- strict and format-appropriate matching logic

## What happens during building

When you call `InvoiceSuiteDocumentBuilder::createByProviderUniqueId('myformat')`, InvoiceSuite does not rely on auto-detection from content. In this case, it resolves the provider from the discovered provider list by the unique ID returned from `getUniqueId()`.

That means auto-discovery is still relevant during building, but matching logic is not. For building, the critical parts are:

- the provider must be discoverable
- the unique ID must be stable and unique

## Practical troubleshooting for custom providers

If a custom provider is not discovered, the first things to check are usually:

- Composer autoload configuration
- namespace and file path mapping
- whether `composer dump-autoload` was run after adding the class
- whether the class really extends `InvoiceSuiteAbstractDocumentFormatProvider`
- whether the provider file can be loaded without syntax errors

If a provider is discovered but not selected automatically during reading, the usual causes are different:

- `getContentType()` does not match the real content type
- `getSerializedContentMatchesScheme()` is too strict
- `getSerializedContentMatchesScheme()` checks the wrong markers
- another provider matches earlier because your recognition logic is too broad or too weak

A good practical approach is to start with a very small positive test document and one or two clearly foreign documents and then tighten the matching logic until recognition is both reliable and stable.

# Testing your provider

A custom provider should be tested from three directions.

## 1. Recognition tests

Make sure your provider recognizes valid documents and rejects foreign documents.

This is especially important if your format is structurally similar to other XML invoice families.

## 2. Reader tests

Test that the reader extracts the expected values from realistic documents.

Typical targets are:

- document number
- dates
- currencies
- parties
- taxes
- totals
- positions

## 3. Builder tests

Test that the builder produces correct documents and that serialized output can be read back again.

A strong custom-provider test strategy often includes:

- build a document
- serialize it
- read it again
- compare the key business values

## 4. Optional validation and PDF tests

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

If you implement the provider conservatively, use strict format recognition, keep the code readable, and follow a consistent coding style, your custom format will integrate much more smoothly into the InvoiceSuite architecture.
