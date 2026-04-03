<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Why legacy support exists](#why-legacy-support-exists)
- [How the legacy layer works](#how-the-legacy-layer-works)
- [Available legacy classes](#available-legacy-classes)
- [Using the legacy API with InvoiceSuite](#using-the-legacy-api-with-invoicesuite)
  - [Creating a document with the legacy builder](#creating-a-document-with-the-legacy-builder)
  - [Reading a document with the legacy reader](#reading-a-document-with-the-legacy-reader)
  - [Creating a PDF with embedded XML](#creating-a-pdf-with-embedded-xml)
  - [Reading an embedded XML from a PDF](#reading-an-embedded-xml-from-a-pdf)
- [Profiles and provider mapping](#profiles-and-provider-mapping)
- [Configuration and settings](#configuration-and-settings)
- [Validation and conversion](#validation-and-conversion)
  - [XSD validation](#xsd-validation)
  - [KoSIT validation](#kosit-validation)
  - [Profile conversion](#profile-conversion)
- [Quick descriptors](#quick-descriptors)
- [Migration strategies](#migration-strategies)
  - [Strategy 1: package replacement with minimal code changes](#strategy-1-package-replacement-with-minimal-code-changes)
  - [Strategy 2: hybrid migration](#strategy-2-hybrid-migration)
  - [Strategy 3: full migration to native InvoiceSuite APIs](#strategy-3-full-migration-to-native-invoicesuite-apis)
- [Important limitations](#important-limitations)
- [Summary](#summary)

# Overview

InvoiceSuite contains a dedicated **legacy compatibility layer** for existing projects that were originally built against `horstoeko/zugferd`.

The purpose of this layer is not to keep the old package alive as a separate architectural world. The goal is the opposite: it allows existing code to move to `horstoeko/invoicesuite` while still using familiar class names, familiar namespaces, and familiar programming patterns.

This is why the documentation for legacy support always starts from the `horstoeko/invoicesuite` point of view:

- `horstoeko/invoicesuite` is the new core library
- the old `horstoeko/zugferd` package is the historical reference
- the compatibility layer exists so that old projects can be migrated with less friction

In practical terms, this means that you install InvoiceSuite as the replacement package and can still write code such as:

```php
use horstoeko\zugferd\ZugferdDocumentBuilder;
use horstoeko\zugferd\ZugferdDocumentReader;
use horstoeko\zugferd\ZugferdProfiles;
```

while the actual work is already performed by the new InvoiceSuite core.

# Why legacy support exists

The old `horstoeko/zugferd` package was centered around ZUGFeRD and closely related workflows. InvoiceSuite is broader in scope and follows a provider-based architecture that supports multiple electronic invoice formats and profiles.

Without a compatibility layer, existing projects would have to migrate in a single big step:

- new package name
- new core classes
- new architectural concepts
- new provider IDs
- new PDF and validator entry points

That kind of migration is possible, but it is not always realistic for productive systems.

The legacy layer solves this by acting as an adapter between the old API style and the new core. It makes gradual migration possible.

This gives you three major benefits:

- you can replace the package dependency first
- you can keep working legacy code alive
- you can migrate to the native InvoiceSuite API step by step later

Because `horstoeko/invoicesuite` declares a Composer conflict with `horstoeko/zugferd`, both packages are not meant to be installed side by side. The compatibility layer is therefore designed as a **replacement path**, not as a parallel-installation model.

# How the legacy layer works

The compatibility layer lives physically under:

```text
src/compat/zugferd
```

But the exposed namespace intentionally remains:

```php
horstoeko\zugferd
```

That is a very important design choice. It means that many existing `use` statements can stay unchanged.

Internally, the legacy classes delegate to the new InvoiceSuite classes.

The most important delegations are:

- `ZugferdDocumentBuilder` → `InvoiceSuiteDocumentBuilder`
- `ZugferdDocumentReader` → `InvoiceSuiteDocumentReader`
- `ZugferdDocumentPdfBuilder` → `InvoiceSuitePdfDocumentBuilder`
- `ZugferdDocumentPdfReader` → `InvoiceSuitePdfDocumentReader`
- `ZugferdXsdValidator` → `InvoiceSuiteXsdDocumentValidator`
- `ZugferdKositValidator` → `InvoiceSuiteKositDocumentValidator`
- `ZugferdSettings` → `InvoiceSuiteSettings`

So the legacy classes are not separate implementations of the old logic. They are compatibility wrappers around the new provider-based engine.

That is the core idea to keep in mind:

**When you use the legacy API inside InvoiceSuite, you are already using InvoiceSuite.**

# Available legacy classes

The compatibility layer covers the main public workflows of the old package.

The most important classes are:

| Legacy class | Purpose |
|---|---|
| `ZugferdDocumentBuilder` | Create XML invoice documents using the classic Zugferd-style API |
| `ZugferdDocumentReader` | Read XML invoice documents using the classic reader API |
| `ZugferdDocumentPdfBuilder` | Embed the XML invoice into a PDF |
| `ZugferdDocumentPdfReader` | Read an embedded invoice XML from a PDF |
| `ZugferdProfiles` | Legacy profile constants and profile metadata |
| `ZugferdSettings` | Legacy settings facade |
| `ZugferdDocumentProfileConverter` | Convert documents between legacy profile targets |
| `ZugferdXsdValidator` | XSD-based validation wrapper |
| `ZugferdKositValidator` | KoSIT validation wrapper |
| `ZugferdQuickDescriptor` and derived classes | High-level descriptor workflow for simpler invoice creation |
| `ZugferdDocumentPdfMerger` | PDF merge support in the legacy namespace |
| `ZugferdDocumentPdfReaderExt` | Extended PDF reading helper in the legacy namespace |
| `ZugferdProfileResolver` | Legacy profile resolution helper |
| `ZugferdPackageVersion` | Version helper |
| `ZugferdSpecificationVersions` | Specification version helper |
| Legacy code lists and enum-style code lists | Compatibility constants for existing code |

This means the compatibility layer is broad enough for the usual lifecycle of a document:

- create
- read
- embed into PDF
- read back from PDF
- configure
- validate
- convert

# Using the legacy API with InvoiceSuite

The main migration entry point is simple: replace the old package with InvoiceSuite, then keep using the old namespace where that helps.

```bash
composer require horstoeko/invoicesuite
```

Because the package declares a Composer conflict with `horstoeko/zugferd`, you should not plan for a setup where both packages coexist in the same installation. The intended migration path is to remove the old package dependency and let InvoiceSuite provide the legacy namespace through its built-in compatibility layer.

## Creating a document with the legacy builder

The classic builder workflow is still available.

```php
use DateTime;
use horstoeko\zugferd\ZugferdDocumentBuilder;
use horstoeko\zugferd\ZugferdProfiles;

$document = ZugferdDocumentBuilder::createNew(ZugferdProfiles::PROFILE_EN16931);

$document->setDocumentInformation(
    'RE-2026-0001',
    '380',
    new DateTime('2026-04-03'),
    'EUR'
);

$document->setDocumentSeller('Supplier Ltd.');
$document->setDocumentSellerAddress('Supplier Street 1', '', '', '10115', 'Berlin', 'DE');

$document->setDocumentBuyer('Customer Inc.');
$document->setDocumentBuyerAddress('Customer Street 10', '', '', '20095', 'Hamburg', 'DE');

$document->addDocumentPaymentMean('58');
$document->addNewPosition('1');
$document->setDocumentPositionProductDetails('Product A');
$document->setDocumentPositionNetPrice(100.00);
$document->setDocumentPositionQuantity(1.0, 'H87');
$document->setDocumentPositionTax('S', 'VAT', 19.0);
$document->setDocumentPositionLineSummation(100.00);

$document->writeFile(__DIR__ . '/invoice.xml');
```

The exact method names remain the legacy API names. Internally, the builder forwards the call to the InvoiceSuite document builder.

If you want to access the native builder directly from legacy code, you can do so:

```php
$nativeBuilder = $document->getDocumentBuilderInstance();
$xml = $nativeBuilder->getContent();
```

This is a useful bridge when you want to keep most of the old code, but already need a new InvoiceSuite feature that only exists on the native class.

## Reading a document with the legacy reader

The legacy reader still supports the classic “read and guess” workflow.

```php
use horstoeko\zugferd\ZugferdDocumentReader;

$reader = ZugferdDocumentReader::readAndGuessFromFile(__DIR__ . '/invoice.xml');

$reader->getDocumentInformation(
    $documentNo,
    $documentType,
    $documentDate,
    $currency
);

$reader->getDocumentSeller($sellerName);
$reader->getDocumentBuyer($buyerName);

echo $documentNo . PHP_EOL;
echo $sellerName . PHP_EOL;
echo $buyerName . PHP_EOL;
```

Again, this keeps the old calling style, but internally the document has already been detected and parsed through `InvoiceSuiteDocumentReader`.

You can also access the native reader instance:

```php
$nativeReader = $reader->getDocumentReaderInstance();
```

That is especially helpful when you want to combine legacy reading code with DTO conversion or newer provider-specific reader features.

## Creating a PDF with embedded XML

The legacy PDF builder is also available.

```php
use horstoeko\zugferd\ZugferdDocumentPdfBuilder;

$pdfBuilder = ZugferdDocumentPdfBuilder::fromPdfFile(
    $document,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder
    ->setAdditionalCreatorTool('My ERP System')
    ->setAttachmentRelationshipTypeToAlternative()
    ->saveDocument(__DIR__ . '/invoice-hybrid.pdf');
```

This keeps the classic idea of taking an existing invoice XML document and attaching it to an existing PDF.

The legacy abstraction still exposes the typical operations:

- save the resulting PDF to a file
- output the PDF inline
- get the PDF as a string
- set creator metadata
- control the XML relationship type
- add additional attachments

Internally, all of this is handled through `InvoiceSuitePdfDocumentBuilder`.

## Reading an embedded XML from a PDF

The legacy PDF reader is still available as well.

```php
use horstoeko\zugferd\ZugferdDocumentPdfReader;

$reader = ZugferdDocumentPdfReader::readAndGuessFromFile(__DIR__ . '/invoice-hybrid.pdf');
$reader->getDocumentInformation($documentNo, $documentType, $documentDate, $currency);
```

You can also extract only the embedded XML as a string:

```php
use horstoeko\zugferd\ZugferdDocumentPdfReader;

$xml = ZugferdDocumentPdfReader::getXmlFromFile(__DIR__ . '/invoice-hybrid.pdf');
```

This remains one of the most convenient legacy entry points if your application receives PDF invoices but still needs access to the structured electronic invoice data.

# Profiles and provider mapping

One of the most important jobs of the legacy layer is mapping old profile constants to the correct InvoiceSuite provider IDs.

The legacy API still uses constants from `ZugferdProfiles`, for example:

```php
use horstoeko\zugferd\ZugferdProfiles;

ZugferdProfiles::PROFILE_BASIC;
ZugferdProfiles::PROFILE_EN16931;
ZugferdProfiles::PROFILE_EXTENDED;
ZugferdProfiles::PROFILE_XRECHNUNG_3;
```

Internally, these legacy profiles are mapped to InvoiceSuite providers.

| Legacy profile constant | Meaning | InvoiceSuite provider |
|---|---|---|
| `PROFILE_MINIMUM` | Factur-X / ZUGFeRD MINIMUM | `zffxminimum` |
| `PROFILE_BASIC` | Factur-X / ZUGFeRD BASIC | `zffxbasic` |
| `PROFILE_BASICWL` | Factur-X / ZUGFeRD BASIC WL | `zffxbasicwl` |
| `PROFILE_EN16931` | Factur-X / ZUGFeRD EN 16931 / COMFORT | `zffxcomfort` |
| `PROFILE_EXTENDED` | Factur-X / ZUGFeRD EXTENDED | `zffxextended` |
| `PROFILE_XRECHNUNG` | XRechnung legacy constant | `xrechnungcii` |
| `PROFILE_XRECHNUNG_2` | XRechnung 2.0 legacy constant | `xrechnungcii` |
| `PROFILE_XRECHNUNG_2_1` | XRechnung 2.1 legacy constant | `xrechnungcii` |
| `PROFILE_XRECHNUNG_2_2` | XRechnung 2.2 legacy constant | `xrechnungcii` |
| `PROFILE_XRECHNUNG_2_3` | XRechnung 2.3 legacy constant | `xrechnungcii` |
| `PROFILE_XRECHNUNG_3` | XRechnung 3.0 legacy constant | `xrechnungcii` |

This mapping is important for two reasons.

First, it allows old code to keep using the old profile constants.

Second, it makes visible that the legacy layer is intentionally focused on the classic ZUGFeRD / Factur-X / XRechnung-CII style workflows. InvoiceSuite itself supports a broader provider world, including UBL-based XRechnung and Peppol, but that broader provider model belongs to the native InvoiceSuite API, not to the historical Zugferd compatibility surface.

The builder also lets you inspect the legacy profile metadata:

```php
$profileId = $document->getProfileId();
$profileDefinition = $document->getProfileDefinition();
$description = $document->getProfileDefinitionParameter('description');
```

That can be useful in migration scenarios, diagnostics, and tests.

# Configuration and settings

`ZugferdSettings` remains available as a legacy facade.

```php
use horstoeko\zugferd\ZugferdSettings;

ZugferdSettings::setAmountDecimals(2);
ZugferdSettings::setQuantityDecimals(4);
ZugferdSettings::setPercentDecimals(2);
ZugferdSettings::setMeasureDecimals(3);
ZugferdSettings::setUnitAmountDecimals(6);
ZugferdSettings::setDecimalSeparator('.');
ZugferdSettings::setThousandsSeparator('');
ZugferdSettings::setSerializerCacheDirectory(__DIR__ . '/cache/jms');
```

This is useful when you want to keep the old configuration style even though the implementation is already based on `InvoiceSuiteSettings`.

The settings facade still exposes:

- numeric precision settings
- decimal and thousands separators
- special decimal overrides for XML node paths
- unit amount precision helper
- serializer cache directory
- compatibility path helpers for assets, YAML, schema, schematron, and XSLT locations
- ICC profile and XMP metadata filenames

That makes it suitable for legacy bootstrap code and legacy helper functions that still expect a `ZugferdSettings` class.

At the same time, the same general limitation as in native InvoiceSuite still applies:

- settings are global and static
- not every provider uses numeric settings in exactly the same way
- the settings are helper hooks, not a full provider configuration system

# Validation and conversion

The legacy layer also keeps important validation and conversion workflows available.

## XSD validation

`ZugferdXsdValidator` is the legacy XSD validation wrapper.

```php
use horstoeko\zugferd\ZugferdXsdValidator;

$validator = new ZugferdXsdValidator($document);
$validator->validate();

if ($validator->hasValidationErrors()) {
    print_r($validator->validationErrors());
}
```

The constructor accepts either legacy builder or reader objects. Internally, it creates the corresponding native InvoiceSuite XSD validator.

## KoSIT validation

`ZugferdKositValidator` is the legacy wrapper for KoSIT-based validation.

```php
use horstoeko\zugferd\ZugferdKositValidator;

$validator = ZugferdKositValidator::fromZugferdDocument($document)
    ->setBaseDirectory(__DIR__ . '/tmp/kosit')
    ->enableCleanup();

$validator->validate();

if ($validator->hasValidationErrors()) {
    print_r($validator->getValidationErrors());
}
```

This keeps the old validator-oriented usage style while delegating to the native `InvoiceSuiteKositDocumentValidator`.

## Profile conversion

`ZugferdDocumentProfileConverter` remains available for conversion workflows.

```php
use horstoeko\zugferd\ZugferdDocumentProfileConverter;
use horstoeko\zugferd\ZugferdProfiles;

$convertedXml = ZugferdDocumentProfileConverter::convertFromFileToString(
    __DIR__ . '/source.xml',
    ZugferdProfiles::PROFILE_EXTENDED
);
```

This is especially useful for migration projects that still think in terms of old profile constants, but already run on top of InvoiceSuite.

# Quick descriptors

The compatibility layer also keeps the classic quick descriptor approach.

The main class is:

```php
use horstoeko\zugferd\quick\ZugferdQuickDescriptor;
```

and there are profile-focused derivatives such as:

- `ZugferdQuickDescriptorEn16931`
- `ZugferdQuickDescriptorExtended`
- `ZugferdQuickDescriptorXRechnung`
- `ZugferdQuickDescriptorXRechnung2`
- `ZugferdQuickDescriptorXRechnung3`

These classes are useful when you want a simpler, task-oriented document creation style instead of calling many low-level builder methods yourself.

Example:

```php
use DateTime;
use horstoeko\zugferd\quick\ZugferdQuickDescriptorEn16931;

$descriptor = ZugferdQuickDescriptorEn16931::doCreateNew()
    ->doCreateInvoice('RE-2026-0001', new DateTime('2026-04-03'), 'EUR')
    ->doSetSeller('Supplier Ltd.', 'SUP-1')
    ->doSetBuyer('Customer Inc.', 'CUST-1')
    ->doAddTradeLineItem('Product A', 'P-1', 1.0, 'H87', 100.00, 19.0);

$descriptor->writeFile(__DIR__ . '/invoice.xml');
```

Quick descriptors are particularly helpful for old projects that intentionally adopted the simplified “descriptor” style and do not want to migrate all document-building code at once.

# Migration strategies

There is no single correct migration strategy. In practice, three strategies work well.

## Strategy 1: package replacement with minimal code changes

This is the most conservative path.

- remove the old `horstoeko/zugferd` dependency
- install `horstoeko/invoicesuite` as the replacement package
- keep the old `horstoeko\zugferd` namespace in application code
- keep using legacy builders, readers, settings, validators, and quick descriptors
- verify the existing business workflows on top of the new core

Because `horstoeko/invoicesuite` declares `horstoeko/zugferd` as a Composer conflict, this replacement is intentionally exclusive. In other words: the migration strategy is **replace first, then stabilize**, not **install both and switch later**.

This is usually the best first step for productive systems.

## Strategy 2: hybrid migration

This is often the most practical medium-term approach.

- keep legacy entry points in stable areas of the application
- use `getDocumentBuilderInstance()` and `getDocumentReaderInstance()` when you need native InvoiceSuite features
- migrate new modules directly to `InvoiceSuiteDocumentBuilder`, `InvoiceSuiteDocumentReader`, and provider IDs

Here, “hybrid” means a hybrid **API style inside the same codebase**, not a hybrid Composer installation. The old and new programming models can coexist in your application, while the installed package remains only `horstoeko/invoicesuite`.

## Strategy 3: full migration to native InvoiceSuite APIs

This is the target state if you want to use the full provider-based architecture.

- replace `ZugferdDocumentBuilder` with `InvoiceSuiteDocumentBuilder`
- replace `ZugferdDocumentReader` with `InvoiceSuiteDocumentReader`
- replace legacy profile constants with explicit provider IDs
- move from a Zugferd-centric mindset to a provider-centric mindset
- use DTO workflows where they simplify conversion and integration

This is the cleanest option for new development and for projects that want access to the full multi-format architecture of InvoiceSuite.

# Important limitations

The legacy layer is intentionally broad, but it should not be misunderstood as a promise that every historical helper class of the old package exists forever unchanged.

The primary focus of the compatibility layer is on the main document workflows:

- building
- reading
- PDF embedding and extraction
- settings
- profile handling
- conversion
- validation
- quick descriptor workflows

When comparing the old package to the current InvoiceSuite compatibility layer, you should especially keep this in mind:

- not every historical helper or utility class is mirrored one-to-one
- the real implementation now lives in the new InvoiceSuite core
- format coverage and architecture are broader in InvoiceSuite than in the old package
- the legacy namespace is a migration bridge, not the long-term architectural center

If your old application uses specialized helper classes that are not part of the current compatibility layer, plan a targeted migration for those areas instead of assuming a perfect one-to-one replacement.

A good example is the difference between “keep the old public workflow alive” and “preserve every old internal helper class forever”. The first is the goal of legacy support. The second is not.

# Summary

The legacy support in InvoiceSuite exists so that existing `horstoeko/zugferd` projects can move to `horstoeko/invoicesuite` without having to rewrite everything immediately.

The key facts are:

- the new library is `horstoeko/invoicesuite`
- the compatibility layer still exposes the `horstoeko\zugferd` namespace
- the old-style builder, reader, PDF, settings, profile, validation, and quick descriptor workflows are still available
- internally, these classes delegate to the new InvoiceSuite core
- this makes gradual migration possible

So the recommended mental model is simple:

**Use the legacy layer when you need compatibility. Use the native InvoiceSuite API when you want the full new architecture.**
