<!-- omit in toc -->
# Table of contents

- [Overview](#overview)
- [The mental model](#the-mental-model)
- [What a custom provider consists of](#what-a-custom-provider-consists-of)
- [Recommended project structure](#recommended-project-structure)
- [Implementing a custom provider step by step](#implementing-a-custom-provider-step-by-step)
- [How auto-detection works](#how-auto-detection-works)
- [Optional XSD validation](#optional-xsd-validation)
- [Optional PDF embedding](#optional-pdf-embedding)
- [Testing your provider](#testing-your-provider)
- [Coding style recommendations](#coding-style-recommendations)
- [Common pitfalls](#common-pitfalls)
- [Summary](#summary)

# Overview

This page explains how to implement a custom provider for InvoiceSuite in a way that is easy to understand, easy to test, and easy to maintain.

A provider is the central integration point for a document format. It tells InvoiceSuite:

- how a format is recognized
- which reader and builder classes belong to it
- which model and serializer configuration are required
- whether XSD validation is available
- whether hybrid PDF embedding is available

A good custom provider is not just a working class. It is a small, clean format module with clear responsibilities.

# The mental model

Before you start writing code, it helps to think of a provider as a small package inside the larger InvoiceSuite architecture.

The separation is simple:

- the **provider** describes the format and wires everything together
- the **reader** reads existing documents of that format
- the **builder** creates new documents of that format
- the **model and serializer layer** map PHP objects to the serialized XML structure
- **optional validation** adds XSD support
- **optional PDF support** adds hybrid PDF embedding

If you keep these responsibilities separate, the result stays understandable. If you mix them together, the provider becomes hard to evolve and even harder to debug.

# What a custom provider consists of

In practice, a complete provider usually consists of these building blocks:

- one provider class
- one reader class
- one builder class
- one root model class or model tree
- serializer metadata and, only if really necessary, custom handlers
- optionally one XSD file
- optionally one PDF constructor class

That means you should not think of a provider as “just one class”. A provider is a format module.

# Recommended project structure

The exact directory layout is up to you, but following the structure of the built-in providers makes the code easier to navigate later.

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

This keeps the roles visible at a glance:

- provider wiring in one place
- reading logic in one place
- writing logic in one place
- XML mapping in one place
- optional PDF and XSD support clearly separated

# Implementing a custom provider step by step

## 1. Create the provider class

The provider class is the formal description of the format.

A minimal skeleton looks like this:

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

This class should stay focused. It should describe the format and wire the components together. It should not become a place for business logic.

A few rules are worth following from the start:

- `getUniqueId()` should be stable and unique
- `getContentType()` should reflect the real serialized content
- `getSerializedContentMatchesScheme()` should be strict enough to avoid false positives
- optional features such as XSD or PDF support should return empty values if the format does not support them

## 2. Implement reliable format recognition

Format recognition is one of the most important parts of a provider.

When InvoiceSuite reads a document, it asks the discovered providers whether they recognize the serialized content. If the recognition logic is too broad, the wrong provider may claim a document. If it is too strict, valid documents of your own format may not be recognized.

A simple example could look like this:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
{
    return str_contains($serializedContent, '<Invoice')
        && str_contains($serializedContent, 'urn:example:myformat:invoice:1')
        && str_contains($serializedContent, 'urn:example:myformat:profile:basic');
}
```

For production-grade formats, checking real XML nodes is usually better than checking raw strings only.

Good recognition signals are usually things like:

- namespace URIs
- root element names
- `CustomizationID`
- `ProfileID`
- guideline identifiers
- other stable format-specific markers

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

The real model will usually be much richer, but the central rule stays the same: the provider, the models, and the serializer metadata must match each other.

Use the metadata layer for XML mapping concerns such as:

- element names
- namespaces
- collections
- attributes
- object nesting
- value transformations that are really serialization-related

That keeps reader and builder code easier to understand.

## 4. Implement the reader

The reader should expose business values from the format-specific model through a clear API.

A small skeleton:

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

Good reader code should:

- return business meaning, not raw XML mechanics
- keep methods small and focused
- use naming that is easy to understand from the outside
- avoid serializer-specific concerns unless really necessary

## 5. Implement the builder

The builder writes values into the document model.

A small skeleton:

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
- avoid forcing callers to understand XML internals

If your format supports DTO import, keep that logic structured and predictable as well.

## 6. Add serializer handlers only when they are really necessary

Not every provider needs custom serializer handlers.

Use them only for real format-specific needs such as:

- special decimal formatting
- code list transformations
- custom date or time formatting
- non-trivial value normalization
- special object-to-value mappings

The cleanest provider is usually the one that solves as much as possible with models and metadata and uses handlers only for true edge cases.

## 7. Use `getParameters()` for stable format constants

`getParameters()` is the right place for stable format-level constants such as:

- customization identifiers
- profile identifiers
- guideline identifiers
- business process identifiers
- namespace-related flags
- PDF-related metadata defaults

That keeps constants in one place and reduces duplication across reader and builder code.

# How auto-detection works

InvoiceSuite discovers providers automatically. You do not register them in a central array or a manual factory map.

That sounds simple, but it helps to separate two different steps:

- **discovery**: can InvoiceSuite see your provider class at all?
- **matching**: does your provider correctly recognize the document content?

A provider is only useful when both parts work.

## Discovery

For discovery to work, your provider class must:

- be autoloadable through Composer
- extend `InvoiceSuiteAbstractDocumentFormatProvider`
- have a valid namespace-to-path mapping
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

And then your provider class might live at:

```text
src/documents/providers/myformat/InvoiceSuiteMyFormatProvider.php
```

with a matching namespace such as:

```php
namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;
```

## Matching

During reading, InvoiceSuite discovers the available providers, filters them by general content type, and then asks each candidate whether it matches the serialized content.

That means discovery alone is not enough. Your provider must also implement `getSerializedContentMatchesScheme()` in a way that is strict and reliable.

## What happens during building

During building, InvoiceSuite does not detect the provider from content. Instead, it resolves the provider by the unique ID returned from `getUniqueId()`.

That means the critical points for building are:

- the provider must be discoverable
- the unique ID must be stable and unique

## The `InvoiceSuiteClassFinder` cache

This is the part that often confuses people when they add a new custom provider and it is not discovered immediately.

InvoiceSuite uses `InvoiceSuiteClassFinder` for class discovery. In practice this means InvoiceSuite does not magically scan every file on disk on every call. It works against the class information that is available through Composer autoloading and the class finder's cached discovery state.

The practical consequence is simple:

- when you add a new provider class
- when you rename a provider class
- when you change namespace-to-path mappings
- or when you move provider files around

then the discovery layer may still work with outdated class information until Composer autoload information is refreshed.

The first thing to do in that situation is:

```bash
composer dump-autoload
```

If you prefer the optimized variant, you can also use:

```bash
composer dump-autoload -o
```

In day-to-day practice, this is the most important cache-reset step for custom providers. If the provider was not discovered because the class finder still sees the old autoload state, `dump-autoload` is usually the right fix.

If you work in a long-running process, daemon, worker, or framework runtime that keeps PHP state alive, restart that process as well after refreshing the autoload information.

A very practical troubleshooting order is this:

1. run `composer dump-autoload`
2. verify that the class can be autoloaded
3. verify that the provider extends `InvoiceSuiteAbstractDocumentFormatProvider`
4. verify that the namespace matches the file path
5. verify that `getSerializedContentMatchesScheme()` is not too strict

That sequence saves a lot of time.

# Optional XSD validation

If your format has an XSD schema, you can expose it through the provider.

At provider level, that is simply:

```php
public function getValidationXsdFilename(): string
{
    return __DIR__ . '/xsd/myformat.xsd';
}
```

If your format does not support XSD validation, return an empty string.

This allows the provider to participate in `InvoiceSuiteXsdDocumentValidator` without forcing XSD validation on every custom format.

A simple example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('myformat');
$builder->setDocumentNo('INV-1000');

$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentBuilder($builder);
$isValid = $validator->validate();
```

Practical advice:

- keep the XSD file under version control
- use a stable path relative to the provider
- validate positive and negative examples
- verify that the serializer output really matches the schema

# Optional PDF embedding

PDF embedding is optional and provider-dependent.

If your format should support hybrid PDF documents, the provider must define three things:

- allowed attachment filenames
- the default attachment filename
- the PDF constructor class

## Allowed attachment filenames

```php
public function getPdfAllowedAttachmentFilenames(): array
{
    return [
        'myformat-invoice.xml',
    ];
}
```

## Default attachment filename

```php
public function getPdfDefaultAttachmentFilename(): string
{
    return 'myformat-invoice.xml';
}
```

## PDF constructor class

```php
public function getPdfConstructorClassName(): string
{
    return InvoiceSuiteMyFormatPdfConstructor::class;
}
```

If the format does not support PDF embedding, return empty values.

A minimal format without PDF support is perfectly valid.

A small constructor skeleton could look like this:

```php
<?php

declare(strict_types=1);

namespace horstoeko\invoicesuite\documents\providers\myformat\pdf;

class InvoiceSuiteMyFormatPdfConstructor
{
    // Implement provider-specific PDF embedding logic here.
}
```

The exact constructor API depends on the PDF base classes you build on, but the design principle stays simple: PDF-specific logic belongs in a dedicated PDF class, not in the provider, reader, or builder.

# Testing your provider

A custom provider should be tested from three directions.

## Recognition tests

Test that your provider recognizes valid documents and rejects foreign documents.

This is especially important if your format belongs to an XML family that looks similar to other formats.

## Reader tests

Test that the reader extracts the expected business values from realistic documents.

Typical targets are:

- document number
- dates
- currencies
- parties
- taxes
- totals
- line items

## Builder tests

Test that the builder creates correct output and that the output can be read back again.

A strong test pattern is:

- build a document
- serialize it
- read it again
- compare the important business values

## Optional validation and PDF tests

If the provider exposes XSD validation, test valid and invalid documents.

If the provider supports PDF embedding, test:

- embedding invoice XML into a PDF
- reading the embedded XML back again
- allowed attachment filename handling

# Coding style recommendations

A custom provider becomes difficult very quickly if the code style is inconsistent or if XML details leak into every class.

A few rules help a lot.

## Keep classes focused

- the provider should wire the format together
- the reader should read
- the builder should build
- the PDF constructor should handle PDF-specific logic
- validation should stay validation-specific

## Prefer clear business-oriented names

Good examples are:

- `setDocumentNo()`
- `setDocumentCurrency()`
- `getDocumentNo()`
- `getDocumentCurrency()`

Try not to expose low-level XML concerns in the public method names.

## Keep validation and normalization near the boundary

Input normalization belongs near the builder boundary.
Document interpretation belongs in the reader.
Do not spread tiny ad-hoc conversions across unrelated methods.

## Be strict with recognition

Loose matching logic may feel convenient at first, but it causes hard-to-debug problems later when multiple providers are candidates for the same document.

## Reuse existing conventions

If your format belongs to an existing syntax family, align naming, structure, and method style with the built-in providers. That makes the custom format easier to understand for future maintainers.

## Keep the code easy to test

Small methods, clear responsibilities, and explicit boundaries are usually better than clever abstractions.

# Common pitfalls

A few mistakes appear again and again when implementing custom providers.

## Recognition logic is too broad

The wrong provider may claim foreign documents.

## Recognition logic is too strict

Your own valid documents may not be recognized.

## Models and serializer metadata drift apart

If the model tree and the XML mapping no longer match, reading and writing become unstable.

## PDF support is declared but not actually implemented

Only return PDF-related values if the provider really supports the required constructor and filename rules.

## XSD paths are wrong or unstable

Validation support is only useful if the XSD can always be resolved reliably.

## Discovery is expected to work without refreshing autoload information

When new provider classes are added, changed, renamed, or moved, `composer dump-autoload` is often the first thing to do.

# Summary

A clean custom provider in InvoiceSuite follows one simple principle: keep each responsibility in the right place.

- the provider defines the format
- the reader reads the format
- the builder writes the format
- the serializer layer maps objects to XML
- XSD validation is optional
- PDF embedding is optional
- provider discovery depends on Composer visibility and reliable matching

If you implement the provider conservatively, use strict recognition, keep the classes focused, and remember to refresh the Composer autoload state when you add or move classes, your custom provider will integrate much more smoothly into the InvoiceSuite architecture.
