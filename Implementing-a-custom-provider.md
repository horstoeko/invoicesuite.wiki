<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [How InvoiceSuite finds a custom provider](#how-invoicesuite-finds-a-custom-provider)
- [The InvoiceSuiteClassFinder cache](#the-invoicesuiteclassfinder-cache)
- [What a custom provider consists of](#what-a-custom-provider-consists-of)
- [Creating the provider scaffold with the console command](#creating-the-provider-scaffold-with-the-console-command)
- [Implementing the provider class](#implementing-the-provider-class)
- [Implementing the reader](#implementing-the-reader)
- [Implementing the builder](#implementing-the-builder)
- [Optional XSD validation support](#optional-xsd-validation-support)
- [Optional PDF embedding support](#optional-pdf-embedding-support)
- [Summary](#summary)

# Overview

This page explains how to implement a custom provider for InvoiceSuite.

The most important idea is this: InvoiceSuite does not know your custom format in advance. It can only use your format if it can discover the provider class, instantiate it, and then instantiate the matching reader and builder classes.

That is why a custom implementation always starts with three required classes:

- one provider class derived from `InvoiceSuiteAbstractDocumentFormatProvider`
- one reader class derived from `InvoiceSuiteAbstractDocumentFormatReader`
- one builder class derived from `InvoiceSuiteAbstractDocumentFormatBuilder`

This is not just a style recommendation. It is the basis for the provider discovery and usage flow.

A good mental model is:

1. InvoiceSuite finds provider classes.
2. The provider points to the correct reader and builder.
3. The reader and builder work on the format-specific root object.
4. Optional features such as XSD validation and PDF embedding are exposed by the provider.

The built-in `InvoiceSuiteZfFxComfortProvider` and its related classes are a good reference for this structure.

# How InvoiceSuite finds a custom provider

Before looking at provider, reader, and builder code, it is important to understand how a custom provider is discovered at all.

InvoiceSuite uses `InvoiceSuiteClassFinder` to search for classes that extend `InvoiceSuiteAbstractDocumentFormatProvider`.

The discovery process is conceptually simple:

1. Composer must know the class through autoloading.
2. `InvoiceSuiteClassFinder` reads the registered Composer class maps.
3. It checks which classes are subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`.
4. These provider classes become available to the reader and builder facade classes.

That means a custom provider must satisfy all of the following points:

- the provider class must be autoloadable through Composer
- the provider class must extend `InvoiceSuiteAbstractDocumentFormatProvider`
- the provider must reference a reader class that extends `InvoiceSuiteAbstractDocumentFormatReader`
- the provider must reference a builder class that extends `InvoiceSuiteAbstractDocumentFormatBuilder`

Strictly speaking, provider auto-detection looks for subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`. But in practice the provider is only usable after discovery if the referenced reader and builder classes also derive from the correct abstract base classes. Otherwise discovery may succeed, but actual usage will fail when InvoiceSuite tries to instantiate the reader or builder.

A minimal custom provider class therefore only becomes a real InvoiceSuite provider if all three classes belong together and inherit from the correct abstract classes.

## Why `composer dump-autoload` matters

`InvoiceSuiteClassFinder` can only find classes that Composer already knows about.

So after adding a new provider class, a new reader, a new builder, or changing PSR-4 mappings, the first practical step is usually:

```bash
composer dump-autoload
```

If you prefer optimized autoloading, you can also use:

```bash
composer dump-autoload -o
```

If Composer does not know your class yet, InvoiceSuite cannot discover it.

This is the most common reason why a new custom provider is "not found" even though the PHP file already exists in the project.

# The InvoiceSuiteClassFinder cache

`InvoiceSuiteClassFinder` does not scan the whole world on every call without remembering anything. It keeps an in-memory cache for subclass lookups and also writes cache files under InvoiceSuite's internal cache directory.

That is useful for performance, but it also means this practical rule matters:

- when you add or rename provider classes, you should refresh Composer autoloading
- when autoloading is refreshed, the provider discovery cache should be cleared as well

Your `composer.json` already contains exactly the right hook for this:

```json
"scripts": {
    "post-autoload-dump": [
        "horstoeko\\invoicesuite\\utils\\InvoiceSuiteClassFinder::clearCache"
    ]
}
```

This is important and helpful.

It means that when you run:

```bash
composer dump-autoload
```

Composer does two things for you:

1. it rebuilds the autoload information
2. it then calls `InvoiceSuiteClassFinder::clearCache`

So in your project you do not need a separate manual cache-clearing step in normal development. Running `composer dump-autoload` is already the correct and sufficient way to refresh discovery after adding a custom provider.

In practical terms, if a newly added provider is not discovered, the most sensible first check is usually:

```bash
composer dump-autoload
```

and then retry the provider lookup or document reading.

# What a custom provider consists of

A complete custom provider usually has these parts:

- a provider class
- a reader class
- a builder class
- a format-specific root model and related model classes
- serializer metadata and, if needed, serializer handlers/listeners/subscribers
- optionally an XSD file
- optionally a PDF constructor class

The built-in ZUGFeRD / Factur-X providers are a useful reference because they keep these responsibilities clearly separated.

A practical folder layout can look like this:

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
        xsd/
          myformat.xsd
```

If your format supports hybrid PDF documents, a PDF constructor class can be added in a dedicated PDF-related namespace or folder as well.

# Creating the provider scaffold with the console command

InvoiceSuite also provides a console command that creates the basic provider, reader, and builder files for a new custom provider. This is the recommended starting point when you do not want to write the three class shells by hand.

The command is:

```bash
vendor/bin/invoicesuite invoicesuite:providers:make \
    'MyCompany\InvoiceSuiteExtensions\documents\providers\myformat' \
    src/documents/providers/myformat \
    InvoiceSuiteMyFormatProvider \
    --unique-id=myformat \
    --description='My custom invoice format'
```

When working inside the InvoiceSuite repository itself, the same command can also be called through the bundled executable:

```bash
php bin/invoicesuite invoicesuite:providers:make \
    'MyCompany\InvoiceSuiteExtensions\documents\providers\myformat' \
    src/documents/providers/myformat \
    InvoiceSuiteMyFormatProvider \
    --unique-id=myformat \
    --description='My custom invoice format'
```

The command writes these files to the target directory:

```text
InvoiceSuiteMyFormatProvider.php
InvoiceSuiteMyFormatProviderReader.php
InvoiceSuiteMyFormatProviderBuilder.php
```

The generated scaffold already uses the correct base classes:

- the provider extends `InvoiceSuiteAbstractDocumentFormatProvider`
- the reader extends `InvoiceSuiteAbstractDocumentFormatReader`
- the builder extends `InvoiceSuiteAbstractDocumentFormatBuilder`

The scaffold is intentionally incomplete. It contains the technical class structure, but the format-specific parts still need to be implemented manually: the root model class, serializer metadata, format recognition, reader methods, builder methods, and optional XSD/PDF support.

Use `--force` only when you intentionally want to overwrite already generated files:

```bash
vendor/bin/invoicesuite invoicesuite:providers:make \
    'MyCompany\InvoiceSuiteExtensions\documents\providers\myformat' \
    src/documents/providers/myformat \
    InvoiceSuiteMyFormatProvider \
    --unique-id=myformat \
    --description='My custom invoice format' \
    --force
```

After generating or changing the provider classes, refresh Composer autoloading so the provider can be discovered:

```bash
composer dump-autoload
```

If InvoiceSuite has already created class finder cache files, rebuild the InvoiceSuite cache as well. This makes sure that newly added, renamed, or removed provider classes are reflected in the provider discovery result:

```bash
vendor/bin/invoicesuite invoicesuite:cache:rebuild
```

Inside the InvoiceSuite repository, the same command can be called through the bundled executable:

```bash
php bin/invoicesuite invoicesuite:cache:rebuild
```

After that, `invoicesuite:providers:list` is the quickest check whether InvoiceSuite can see the provider:

```bash
vendor/bin/invoicesuite invoicesuite:providers:list
```

The cache rebuild clears and repopulates the class finder cache before the provider list is checked. If the provider is listed there, the same provider is also available to the reader, builder, detection, validation, visualization, and PDF-related console workflows. These commands do not need a separate registration step. They use the provider discovery mechanism described above.

# Implementing the provider class

The provider class is the central definition of the format. It must extend `InvoiceSuiteAbstractDocumentFormatProvider`.

That requirement is fundamental, because `InvoiceSuiteClassFinder` looks for subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`.

A built-in example is `InvoiceSuiteZfFxComfortProvider`.

Its job is to define:

- a stable provider ID
- the content type
- a short description
- format parameters
- serializer wiring
- the recognition logic for incoming serialized content
- the root model class
- the reader class
- the builder class
- optional PDF support
- optional XSD support

A simplified provider skeleton therefore looks like this:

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
            'ContextParameter' => 'urn:example:myformat:invoice:1',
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

## What to learn from `InvoiceSuiteZfFxComfortProvider`

`InvoiceSuiteZfFxComfortProvider` is a very good reference because it is compact but complete.

A few details are especially instructive.

### Format parameters

The provider uses `getParameters()` to return stable format-specific values such as:

- `ContextParameter`
- `AlternativeContextParameters`
- PDF-related XMP values
- the maximum profile indicator

That is a good pattern for custom providers as well. Put stable, format-defining constants into the provider instead of scattering them across builder and reader code.

### Recognition logic

`InvoiceSuiteZfFxComfortProvider::getSerializedContentMatchesScheme()` does not rely on a casual string match only. It loads the XML into `DOMDocument`, uses `DOMXPath`, registers the relevant namespaces, and checks for the expected guideline context parameter.

That is a strong example to follow. Recognition logic should be precise enough to avoid false positives. A custom provider should not claim documents that belong to another format.

### Reader and builder wiring

The Comfort provider explicitly returns:

- `InvoiceSuiteZfFxProviderReader::class`
- `InvoiceSuiteZfFxProviderBuilder::class`

This is another reason why reader and builder must derive from their matching abstract base classes. The provider discovery step is only useful if the referenced classes are valid InvoiceSuite reader and builder implementations.

# Implementing the reader

The reader class must extend `InvoiceSuiteAbstractDocumentFormatReader`.

That matters for two reasons:

- InvoiceSuite expects a real format reader implementation
- the base class already handles serializer initialization and deserialization into the provider-specific root class

A good practical reference is `InvoiceSuiteZfFxProviderReader`.

The base reader class already provides:

- provider handling
- serializer initialization
- `deserializeFromContent()`
- access to the document root object

In the ZUGFeRD / Factur-X reader, a small helper method is used to work with the concrete root type:

```php
protected function getCrossIndustryRootObject(): CrossIndustryInvoiceType
{
    return $this->getDocumentRootObject();
}
```

That is the right pattern for a custom reader as well.

Instead of inventing a new root-object API, derive from `InvoiceSuiteAbstractDocumentFormatReader`, then add a small typed helper for your own model tree.

A custom reader skeleton can therefore look like this:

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

    public function getDocumentNo(?string &$documentNo): static
    {
        $documentNo = $this->getMyFormatRootObject()->getId()?->getValue() ?? '';

        return $this;
    }
}
```

The important point is not the exact property names. The important point is the structure:

- derive from `InvoiceSuiteAbstractDocumentFormatReader`
- use the deserialized root object from the base class
- add a typed helper method for the concrete root model
- expose business-oriented getter methods

That is exactly the pattern used by the built-in ZUGFeRD / Factur-X reader.

# Implementing the builder

The builder class must extend `InvoiceSuiteAbstractDocumentFormatBuilder`.

Again, this matters both structurally and practically:

- InvoiceSuite expects a real format builder implementation
- the base class already initializes the serializer and the document root object for the selected provider

A good reference is `InvoiceSuiteZfFxProviderBuilder`.

There, the same pattern is used as in the reader: a small helper method returns the concrete root object type.

```php
protected function getCrossIndustryRootObject(): CrossIndustryInvoiceType
{
    return $this->getDocumentRootObject();
}
```

This is the correct pattern to mirror in a custom builder.

A custom builder skeleton can therefore look like this:

```php
<?php

declare(strict_types=1);

namespace MyCompany\InvoiceSuiteExtensions\documents\providers\myformat;

use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatBuilder;
use MyCompany\InvoiceSuiteExtensions\documents\providers\myformat\models\MyFormatDocument;

class InvoiceSuiteMyFormatProviderBuilder extends InvoiceSuiteAbstractDocumentFormatBuilder
{
    protected function getMyFormatRootObject(): MyFormatDocument
    {
        return $this->getDocumentRootObject();
    }

    public function setDocumentNo(string $documentNo): static
    {
        $this->getMyFormatRootObject()->getIdWithCreate()->setValue($documentNo);

        return $this;
    }
}
```

This example deliberately follows the same idea as `InvoiceSuiteZfFxProviderBuilder`:

- derive from `InvoiceSuiteAbstractDocumentFormatBuilder`
- add a typed helper for the concrete root object
- implement business-oriented methods
- keep provider wiring and serializer wiring out of application code

The built-in ZUGFeRD / Factur-X builder also shows another important pattern: provider parameters can be consumed by the builder during initialization. For example, `initDocumentRootObject()` uses provider parameter values such as `ContextParameter` and `BusinessProcess` to initialize the document context.

That is a useful design for custom providers too. If your format has fixed identifiers that should always be initialized in the document root, the builder is a good place to apply them.

# Optional XSD validation support

XSD validation is optional, but if your format has a schema, the provider can expose it very neatly.

`InvoiceSuiteZfFxComfortProvider` does exactly that in `getValidationXsdFilename()`.

Conceptually, the method says:

- the provider supports XSD validation
- this is the exact XSD file that belongs to the provider

A custom provider can implement the same hook like this:

```php
public function getValidationXsdFilename(): string
{
    return __DIR__ . '/xsd/myformat.xsd';
}
```

If your format does not support XSD validation, return an empty string.

The ZUGFeRD / Factur-X Comfort provider shows a slightly stronger variant by building the path explicitly with `InvoiceSuitePathUtils` and returning the concrete schema file for the profile.

That is a good approach if your provider has profile-specific schemas or if you want path handling to stay explicit and readable.

# Optional PDF embedding support

PDF embedding is also optional and is defined entirely at provider level.

`InvoiceSuiteZfFxComfortProvider` is again a useful reference because it implements all three relevant PDF methods.

## Allowed invoice attachment filenames

The Comfort provider returns a list of allowed embedded XML filenames such as:

- `ZUGFeRD-invoice.xml`
- `zugferd-invoice.xml`
- `factur-x.xml`
- `xrechnung.xml`

This is exposed through `getPdfAllowedAttachmentFilenames()`.

A custom provider can do the same if the format specification defines one or more valid invoice attachment names.

## Default invoice attachment filename

The Comfort provider returns `factur-x.xml` in `getPdfDefaultAttachmentFilename()`.

That is the filename InvoiceSuite will use by default when embedding the invoice XML into a PDF.

A custom provider should return the canonical filename for its own format.

## PDF constructor class

The Comfort provider returns `InvoiceSuiteZffxPdfConstructor::class` in `getPdfConstructorClassName()`.

This tells InvoiceSuite which PDF constructor implementation should be used for hybrid PDF generation.

A custom provider with PDF support should do the same:

```php
public function getPdfConstructorClassName(): string
{
    return InvoiceSuiteMyFormatPdfConstructor::class;
}
```

If your format does not support PDF embedding, keep the PDF methods empty.

That is perfectly valid. PDF support should only be declared if the format really supports it and if the matching constructor class exists.

# Summary

A custom provider becomes part of InvoiceSuite in two stages:

1. Composer must know the classes.
2. `InvoiceSuiteClassFinder` must be able to discover the provider class.

That is why the inheritance rules are so important:

- the provider must extend `InvoiceSuiteAbstractDocumentFormatProvider`
- the reader must extend `InvoiceSuiteAbstractDocumentFormatReader`
- the builder must extend `InvoiceSuiteAbstractDocumentFormatBuilder`

This is the clean path that makes the provider discoverable and usable.

Once discovery works, the provider defines the rest:

- how the format is recognized
- which root model class is used
- which reader and builder belong to the format
- whether XSD validation is available
- whether PDF embedding is available

If you want a practical blueprint, `InvoiceSuiteZfFxComfortProvider` and its related reader and builder classes are a very good place to start. They show the expected structure clearly and demonstrate how InvoiceSuite wires format detection, document reading, document building, optional XSD validation, and optional PDF embedding together.
