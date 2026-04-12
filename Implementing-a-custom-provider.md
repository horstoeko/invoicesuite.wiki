<!-- omit in toc -->
# Table of contents

- [Overview](#overview)
- [How InvoiceSuite finds a custom provider](#how-invoicesuite-finds-a-custom-provider)
- [What a custom provider must consist of](#what-a-custom-provider-must-consist-of)
- [Implementing the provider class](#implementing-the-provider-class)
- [Implementing the reader and builder](#implementing-the-reader-and-builder)
- [Optional XSD validation support](#optional-xsd-validation-support)
- [Optional PDF embedding support](#optional-pdf-embedding-support)
- [Testing and troubleshooting](#testing-and-troubleshooting)
- [Coding style recommendations](#coding-style-recommendations)
- [Summary](#summary)

# Overview

This page explains how to implement a custom provider for InvoiceSuite.

The most important point comes first: a custom provider is not only one class. In practice, a complete provider integration normally consists of:

- one provider class
- one reader class
- one builder class
- one root model class or model tree
- serializer metadata and, if needed, serializer handlers
- optionally one XSD file for validation
- optionally one PDF constructor for hybrid PDF support

A good mental model is the built-in **Factur-X / ZUGFeRD EN 16931 provider**:

- `InvoiceSuiteZfFxComfortProvider`
- `InvoiceSuiteZfFxProviderReader`
- `InvoiceSuiteZfFxProviderBuilder`

This is a good reference because it shows the intended split of responsibilities very clearly:

- the **provider** describes the format and wires everything together
- the **reader** reads business values from the format-specific model
- the **builder** writes business values into the format-specific model

Just as important: provider, reader, and builder must always derive from the corresponding abstract base classes.

- provider → `InvoiceSuiteAbstractDocumentFormatProvider`
- reader → `InvoiceSuiteAbstractDocumentFormatReader`
- builder → `InvoiceSuiteAbstractDocumentFormatBuilder`

This is not only a style recommendation. It is required so that InvoiceSuite can discover the provider automatically and can instantiate the matching reader and builder classes.

# How InvoiceSuite finds a custom provider

Before you implement any business logic, it is important to understand how InvoiceSuite discovers providers.

InvoiceSuite does not use a central manual registration list. Instead, it discovers providers automatically through `InvoiceSuiteClassFinder`.

The discovery process is easier to understand if you separate it into two steps:

## Step 1: Composer must know your class

`InvoiceSuiteClassFinder` starts from Composer's registered class loaders and their class maps. That means a provider can only be discovered if Composer already knows the class.

In practice, this means:

- your class must be in an autoloaded namespace
- your namespace and file path must match
- after adding a new class, you should refresh Composer's autoload metadata

A typical PSR-4 setup might look like this:

```json
{
  "autoload": {
    "psr-4": {
      "MyCompany\\InvoiceSuiteExtensions\\": "src/"
    }
  }
}
```

If your provider class is new, run:

```bash
composer dump-autoload
```

or, if you want an optimized class map:

```bash
composer dump-autoload -o
```

This step is important because `InvoiceSuiteClassFinder` reads Composer's class map. If Composer does not know your class yet, InvoiceSuite cannot discover it either.

## Step 2: InvoiceSuiteClassFinder looks for subclasses

`InvoiceSuiteClassFinder` collects class names from Composer's registered loaders and then asks a simple but important question:

- which of these classes are subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`?

That is why the inheritance requirement matters so much. A class that does not extend `InvoiceSuiteAbstractDocumentFormatProvider` is not a provider candidate.

The same applies indirectly to reader and builder classes. The provider later instantiates them through:

- `getReaderClassName()`
- `getBuilderClassName()`

If those classes do not derive from:

- `InvoiceSuiteAbstractDocumentFormatReader`
- `InvoiceSuiteAbstractDocumentFormatBuilder`

then the provider may be discoverable, but the integration is not structurally correct and will not behave like a normal InvoiceSuite provider.

## The InvoiceSuiteClassFinder cache

`InvoiceSuiteClassFinder` keeps two kinds of cache:

- an in-memory cache during the current PHP process
- a file-based cache in InvoiceSuite's cache directory

The file-based cache is important during development. If you add, rename, or move a provider class, Composer may already know the new class after `composer dump-autoload`, but InvoiceSuite may still reuse an older cached subclass list.

That is why provider discovery problems often have two different causes:

- Composer does not know the class yet
- Composer knows the class, but InvoiceSuite is still using an old subclass cache

In practice, the first thing to do after adding a provider is still:

```bash
composer dump-autoload -o
```

If the provider is still not discovered, clear the InvoiceSuite class-finder cache as well.

InvoiceSuite provides a helper for that:

```php
use horstoeko\invoicesuite\utils\InvoiceSuiteClassFinder;

InvoiceSuiteClassFinder::clearCache();
```

Because this method was clearly designed as a Composer helper, it is also a good idea to wire it into Composer scripts. A practical example is:

```json
{
  "scripts": {
    "post-autoload-dump": [
      "@php -r \"require 'vendor/autoload.php'; \\horstoeko\\invoicesuite\\utils\\InvoiceSuiteClassFinder::clearCache();\""
    ]
  }
}
```

With that in place, every `composer dump-autoload` also clears the InvoiceSuite subclass cache.

That is often the cleanest setup while developing custom providers.

## Discovery and matching are not the same thing

A provider can be discovered and still not be selected during reading.

That is because InvoiceSuite still needs a second decision step:

- is the provider merely visible?
- or does it actually match the serialized content?

During reading, InvoiceSuite first discovers all provider classes, then checks the content type, and only then calls the provider's recognition logic.

This means:

- **discovery** depends on Composer autoloading, `InvoiceSuiteClassFinder`, and inheritance
- **matching** depends on `getContentType()` and `getSerializedContentMatchesScheme()`

A custom provider only works well if both parts are correct.

# What a custom provider must consist of

The built-in `InvoiceSuiteZfFxComfortProvider` is a good reference for the normal structure.

It extends `InvoiceSuiteAbstractDocumentFormatProvider` and provides these key responsibilities:

- a stable unique ID
- the content type
- a human-readable description
- provider parameters
- serializer configuration
- recognition logic
- the root model class
- the reader class
- the builder class
- optional PDF support
- optional XSD validation support

The matching reader and builder classes follow the same pattern:

- `InvoiceSuiteZfFxProviderReader` extends `InvoiceSuiteAbstractDocumentFormatReader`
- `InvoiceSuiteZfFxProviderBuilder` extends `InvoiceSuiteAbstractDocumentFormatBuilder`

This is the structure you should mirror for a custom format.

A practical project structure can look like this:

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
        metadata/
          ...
        pdf/
          InvoiceSuiteMyFormatPdfConstructor.php
        xsd/
          myformat.xsd
```

# Implementing the provider class

The provider class is the formal definition of the format.

A custom provider should always extend:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
```

A very small skeleton looks like this:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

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

## What the ZUGFeRD/Factur-X comfort provider shows well

`InvoiceSuiteZfFxComfortProvider` is especially useful as a reference because it is small enough to understand and still covers all important extension points.

A few concrete examples from that class are very instructive.

### Unique ID and content type

The class returns a stable unique ID and explicitly declares XML as its content type.

```php
public function getUniqueId(): string
{
    return 'zffxcomfort';
}

public function getContentType(): InvoiceSuiteContentType
{
    return InvoiceSuiteContentType::XML;
}
```

That is the pattern your own provider should follow as well.

### Provider parameters

`InvoiceSuiteZfFxComfortProvider` uses `getParameters()` to define format-specific constants such as:

- the context parameter used for recognition
- PDF XMP metadata values
- the maximum profile that the builder logic should target

That is a good example of where provider-level constants belong. They should live in the provider, not be scattered across reader and builder code.

### Recognition logic

The comfort provider does not rely on a naive string check alone. It loads the XML, creates a `DOMXPath`, registers the relevant namespaces, and checks the guideline context parameter against the provider configuration.

That is a good pattern for production-grade providers because it is more precise than simple substring matching.

The important lesson is:

- keep matching logic strict
- use stable format markers
- do not claim documents that belong to another provider

### Shared reader and builder classes are valid

One interesting detail of the built-in ZUGFeRD/Factur-X providers is that different concrete provider classes can reuse the same reader and builder classes.

`InvoiceSuiteZfFxComfortProvider` returns:

- `InvoiceSuiteZfFxProviderReader::class`
- `InvoiceSuiteZfFxProviderBuilder::class`

That means the concrete provider class does not have to be paired with a completely unique reader and builder every time. If several profiles share the same syntax family and the same implementation logic, reusing one reader and one builder is perfectly reasonable.

So the practical rule is not:

- one provider always needs one unique reader and one unique builder

The practical rule is:

- every provider must point to valid reader and builder classes
- and those classes must derive from the correct abstract base classes

# Implementing the reader and builder

The reader and builder classes are where the actual business API lives.

## Reader

A custom reader should always extend:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatReader;
```

The abstract base class already takes care of important generic work:

- storing the current format provider
- creating and initializing the serializer
- deserializing content into the provider's root model class

That is why deriving from the abstract reader is required. It is not only about naming consistency. It is how InvoiceSuite's normal reader lifecycle is established.

A small skeleton looks like this:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatReader;

class InvoiceSuiteMyFormatProviderReader extends InvoiceSuiteAbstractDocumentFormatReader
{
    public function getDocumentNo(?string &$documentNo): void
    {
        $documentNo = $this->getDocumentRootObject()?->id;
    }

    public function getDocumentCurrency(?string &$currency): void
    {
        $currency = $this->getDocumentRootObject()?->currencyCode;
    }
}
```

The built-in ZUGFeRD/Factur-X reader follows exactly this pattern. For example, methods such as `getDocumentNo()` and `getDocumentCurrency()` read the requested values from the Cross Industry Invoice model and expose them through a stable business-oriented API.

## Builder

A custom builder should always extend:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatBuilder;
```

Again, the inheritance matters technically. The abstract builder already handles:

- storing the current format provider
- creating and initializing the serializer
- creating and initializing the root document object
- serializing the document back to XML

A small skeleton looks like this:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatBuilder;

class InvoiceSuiteMyFormatProviderBuilder extends InvoiceSuiteAbstractDocumentFormatBuilder
{
    public function setDocumentNo(string $documentNo): self
    {
        $this->getDocumentRootObject()->id = $documentNo;

        return $this;
    }

    public function setDocumentCurrency(string $currencyCode): self
    {
        $this->getDocumentRootObject()->currencyCode = $currencyCode;

        return $this;
    }
}
```

The built-in ZUGFeRD/Factur-X builder follows the same principle, only on a much richer model. Methods such as `setDocumentNo()` and `setDocumentCurrency()` write into the Cross Industry Invoice object tree.

The main lesson here is simple:

- the provider wires the classes together
- the reader reads business values
- the builder writes business values
- the abstract base classes provide the common InvoiceSuite lifecycle

# Optional XSD validation support

XSD validation is optional, but if your format has a real schema, it is worth exposing it through the provider.

The good reference here is again `InvoiceSuiteZfFxComfortProvider`.

Its implementation is very small:

```php
public function getValidationXsdFilename(): string
{
    return InvoiceSuitePathUtils::combinePathWithFile(
        InvoiceSuitePathUtils::combineAllPaths(__DIR__, 'xsd'),
        'FACTUR-X_EN16931.xsd'
    );
}
```

This shows the intended pattern very clearly:

- keep the XSD file close to the provider
- return the full resolved path from the provider
- let the validator use that information later

If your custom format does not support XSD validation, return an empty string.

If your format does support it, keep these points in mind:

- version the XSD file with your code
- use stable relative paths
- test at least one valid and one invalid example
- make sure the builder output really matches the schema

A typical validation flow from application code can then look like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('myformat');
$builder->setDocumentNo('INV-1000');

$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentBuilder($builder);
$isValid = $validator->validate();
```

# Optional PDF embedding support

PDF embedding is optional as well. Only implement it if your format specification and your use case really need hybrid PDF support.

Again, `InvoiceSuiteZfFxComfortProvider` is a good reference because it shows all three required provider hooks.

## Allowed attachment filenames

The comfort provider returns a list of allowed invoice attachment names:

```php
public function getPdfAllowedAttachmentFilenames(): array
{
    return [
        'ZUGFeRD-invoice.xml',
        'zugferd-invoice.xml',
        'factur-x.xml',
        'xrechnung.xml',
    ];
}
```

This tells InvoiceSuite which embedded XML filenames are acceptable for this provider.

## Default attachment filename

The comfort provider also defines the default filename:

```php
public function getPdfDefaultAttachmentFilename(): string
{
    return 'factur-x.xml';
}
```

That default is used when XML is embedded into a PDF and no custom attachment name is supplied.

## PDF constructor class

Finally, the provider returns the format-specific constructor class:

```php
public function getPdfConstructorClassName(): string
{
    return InvoiceSuiteZffxPdfConstructor::class;
}
```

This is the decisive part. The provider itself does not perform the PDF embedding. It declares which dedicated PDF constructor class is responsible for it.

That is the pattern your own provider should follow as well.

If your format has no PDF support, return empty values for the PDF-related methods.

If your format does support PDF embedding, implement:

- valid attachment filename rules
- a sensible default attachment filename
- a dedicated PDF constructor class

# Testing and troubleshooting

A custom provider should always be tested from several directions.

## Discovery tests

Make sure the provider is actually discovered.

If discovery fails, check these points first:

- does the provider extend `InvoiceSuiteAbstractDocumentFormatProvider`?
- do reader and builder extend the correct abstract classes?
- does Composer know the new classes?
- did you run `composer dump-autoload -o`?
- is `InvoiceSuiteClassFinder` still using an older cache file?

## Recognition tests

Test that your provider recognizes valid documents and rejects foreign documents.

This is especially important when your format is structurally close to existing XML families.

## Reader tests

Test typical extraction points such as:

- document number
- dates
- currencies
- parties
- taxes
- totals

## Builder tests

A strong basic pattern is:

- build a document
- serialize it
- read it again
- compare the important business values

## Optional XSD and PDF tests

If your provider supports XSD validation, test both valid and invalid files.

If it supports PDF embedding, test:

- generating a hybrid PDF
- reading the embedded document again
- allowed attachment filename handling

# Coding style recommendations

A custom provider becomes difficult to maintain very quickly if responsibilities bleed into each other.

A few habits help a lot.

## Keep each class focused

- the provider wires the format together
- the reader reads
- the builder builds
- the PDF constructor handles PDF logic
- validators remain validator-specific

Do not turn the provider into a place for business logic.

## Prefer business-oriented method names

The public API of reader and builder classes should describe business intent.

Good examples are:

- `setDocumentNo()`
- `setDocumentCurrency()`
- `getDocumentNo()`
- `getDocumentCurrency()`

Callers should not need to understand low-level XML structure just to use your provider.

## Keep matching logic strict

Loose matching logic is one of the fastest ways to create hard-to-debug provider conflicts.

Use stable format markers and be conservative.

## Reuse existing conventions

If your format belongs to an existing syntax family, follow the naming, structure, and coding style of the built-in providers. `InvoiceSuiteZfFxComfortProvider` and its matching reader and builder are a good example of that style.

## Keep the code easy to test

Small methods, clear responsibilities, and explicit boundaries are usually better than clever abstractions.

# Summary

The safest way to implement a custom provider is to follow the same overall structure as the built-in providers.

The key rules are:

- the provider must extend `InvoiceSuiteAbstractDocumentFormatProvider`
- the reader must extend `InvoiceSuiteAbstractDocumentFormatReader`
- the builder must extend `InvoiceSuiteAbstractDocumentFormatBuilder`
- Composer must know the classes
- `InvoiceSuiteClassFinder` must be able to discover them
- `getSerializedContentMatchesScheme()` must match documents reliably
- XSD and PDF support should only be declared if they are really implemented

If you start with discovery, keep the responsibilities separated, and model your implementation after a concrete built-in provider such as `InvoiceSuiteZfFxComfortProvider`, implementing a custom provider becomes much easier and much more predictable.
