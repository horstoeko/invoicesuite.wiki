<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
  - [The central idea](#the-central-idea)
  - [The main building blocks](#the-main-building-blocks)
  - [A typical processing flow](#a-typical-processing-flow)
- [The provider concept](#the-provider-concept)
  - [What a provider defines](#what-a-provider-defines)
  - [Why the provider model matters](#why-the-provider-model-matters)
  - [A conceptual provider skeleton](#a-conceptual-provider-skeleton)
- [How reading and building work](#how-reading-and-building-work)
  - [Reading a document](#reading-a-document)
  - [Building a document](#building-a-document)
  - [Forwarding and the unified API](#forwarding-and-the-unified-api)
- [How formats are discovered and recognized](#how-formats-are-discovered-and-recognized)
- [The DTO layer](#the-dto-layer)
- [Current format families](#current-format-families)
- [Supporting layers](#supporting-layers)
- [Why the architecture is structured this way](#why-the-architecture-is-structured-this-way)
- [Shared implementation classes](#shared-implementation-classes)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite is designed as a **provider-based architecture** for electronic invoices. The main goal is to offer one stable API for multiple invoice syntaxes and profiles while keeping the format-specific rules in well-separated components.

From an application point of view, the library exposes only a few central entry points. Internally, however, the processing is split into providers, format-specific readers and builders, format-bound model classes, and a neutral DTO layer. This makes the library easier to extend and easier to use at the same time.

# Architecture

## The central idea

InvoiceSuite deliberately separates three concerns:

- a **unified public API**
- **format-specific implementations**
- a **neutral exchange model**

That separation allows application code to work with the same central classes regardless of whether the actual document is created or read as:

- ZUGFeRD / Factur-X
- XRechnung CII
- XRechnung UBL
- Peppol BIS Billing 3.0
- Peppol BIS Self-Billing 3.0
- Peppol PINT-EU Billing
- Dutch NLCIUS / SI-UBL 2.0
- Austrian CIUS-AT-GOV
- CTC-FR EXTENDED in CII and UBL syntax
- FatturaPA
- ...

The public API stays stable, while the format-specific behavior is encapsulated in the provider layer.

## The main building blocks

At a high level, the architecture consists of five layers.

1. **Public entry points**
   - `InvoiceSuiteDocumentReader`
   - `InvoiceSuiteDocumentBuilder`

2. **Provider layer**
   - classes derived from `InvoiceSuiteAbstractDocumentFormatProvider`

3. **Format-specific reader and builder layer**
   - readers derived from `InvoiceSuiteAbstractDocumentFormatReader`
   - builders derived from `InvoiceSuiteAbstractDocumentFormatBuilder`

4. **Format-bound model classes**
   - for example CII, or UBL root objects

5. **Neutral DTO layer**
   - DTO classes in `src/documents/dto`

A compact picture looks like this:

```text
Application code
    |
    +-- InvoiceSuiteDocumentReader
    |       |
    |       +-- provider detection
    |       +-- concrete reader
    |       +-- format-bound model
    |       +-- optional conversion to DTO
    |
    +-- InvoiceSuiteDocumentBuilder
            |
            +-- provider selection by unique ID
            +-- concrete builder
            +-- format-bound model
            +-- optional creation from DTO

Provider
    |
    +-- format identity
    +-- recognition logic
    +-- root class
    +-- reader class
    +-- builder class
    +-- serializer configuration
    +-- PDF support
    +-- XSD validation
```

## A typical processing flow

When you **read** a document, the library starts with the serialized content and asks the available providers which one can handle it. Once a provider matches, its concrete reader is instantiated and deserializes the content into the correct root class.

When you **build** a document, the flow is the other way around. The application explicitly chooses a provider, the provider chooses the correct builder and root class, and the builder writes the data into the format-specific model. The result can then be serialized as structured invoice content, currently XML or JSON depending on provider support, or used as the source for a hybrid PDF.

# The provider concept

The provider concept is the architectural core of InvoiceSuite.

A provider is not just an identifier. It is the formal description of a concrete document format or profile. Each provider inherits from:

```text
horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider
```

## What a provider defines

A provider typically defines all technical characteristics that belong to a format:

- a **unique ID** such as `zffxcomfort` or `peppol30invoice`
- the **content type**, for example XML or JSON
- a **human-readable description**
- the **provider implementation version**
- format-specific **parameters** such as profile constants or identifiers
- the **root class** of the document model
- the concrete **reader class**
- the concrete **builder class**
- the **JMS serializer configuration**
- the **recognition logic** for incoming content
- the **PDF attachment rules** and the PDF constructor class
- the **XSD filename** used for schema validation

This means the provider answers questions such as:

- How can this format be recognized?
- Which object class should be used as the root document?
- Which reader and builder belong to this format?
- Which serializer metadata, handlers, listeners, and subscribers are needed?
- Can this format be embedded into a PDF?
- Which XSD belongs to this format?

## Why the provider model matters

This model has a few important consequences.

First, InvoiceSuite does not need one giant switch statement for all supported invoice syntaxes. Second, new formats can be added locally by creating a new provider and the related reader and builder classes. Third, format-specific behavior stays close to the format instead of being scattered across the library.

For applications, the benefit is that the public API remains stable even when more providers are added later.

## A conceptual provider skeleton

A custom provider conceptually looks like this:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
use horstoeko\invoicesuite\utils\InvoiceSuiteContentType;

class MyFormatProvider extends InvoiceSuiteAbstractDocumentFormatProvider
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
            'CustomizationId' => '...',
            'ProfileId' => '...',
        ];
    }

    public function getRootClassName(): string
    {
        return MyRootDocument::class;
    }

    public function getReaderClassName(): string
    {
        return MyFormatReader::class;
    }

    public function getBuilderClassName(): string
    {
        return MyFormatBuilder::class;
    }

    public function getSerializedContentMatchesScheme(string $serializedContent): bool
    {
        return true;
    }
}
```

The real providers usually define more details, especially serializer metadata, handler classes, PDF support, and validation settings. But the basic idea is already visible in this reduced skeleton: one provider brings together everything that makes a format work.

# How reading and building work

## Reading a document

The main entry point for reading is `InvoiceSuiteDocumentReader`.

A minimal example looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($serializedInvoiceContent);
```

Internally, the library performs these steps:

1. collect the available providers
2. ask each provider whether the content matches its scheme
3. pick the first matching provider
4. create the concrete reader class for that provider
5. deserialize the content into the provider-specific root object

The caller does not need to know in advance whether the serialized content is CII, UBL, ZUGFeRD / Factur-X, Peppol, FatturaPA, or another supported provider format.

## Building a document

The main entry point for creating a document is `InvoiceSuiteDocumentBuilder`.

A minimal example looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');

$builder
    ->setDocumentNo('RE-2026-0001')
    ->setDocumentCurrency('EUR');
```

Here the provider is selected explicitly, because the target format must be known before the document can be constructed. The provider determines the concrete builder class, the root class, the serializer setup, and all profile-specific behavior.

## Forwarding and the unified API

Both `InvoiceSuiteDocumentReader` and `InvoiceSuiteDocumentBuilder` act as thin facades. Missing method calls are forwarded to the active concrete reader or builder via `__call`.

This is an important architectural detail because it allows InvoiceSuite to provide one entry point per direction of work while still keeping the actual business logic in provider-specific classes.

From the outside, the library feels unified. Internally, the format-specific implementation remains cleanly separated.

# How formats are discovered and recognized

Providers are not hard-coded in one central registry. Instead, InvoiceSuite discovers them automatically through `InvoiceSuiteClassFinder`.

The general idea is:

1. inspect the Composer class map below the configured namespace prefixes
2. find all subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`
3. register them as available providers
4. cache the result

`InvoiceSuiteClassFinder` caches subclass lookups in memory and on disk. The file-based cache uses the `classfinder` subdirectory of the common cache root by default, or an explicit directory configured with `InvoiceSuiteSettings::setClassFinderCacheDirectory()`. `InvoiceSuiteSettings::setCacheRootDirectory()` changes the common root for both the class finder and JMS serializer caches unless a cache-specific override is configured. See [Cache root directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#cache-root-directory) for the resolution rules.

Custom providers must therefore be present in Composer's class map. An explicit `autoload.classmap` entry in the application or provider package ensures this without requiring an optimized autoloader. A PSR-4 entry can autoload a known class, but does not by itself guarantee that it is listed in the class map.

The scan is restricted to `horstoeko\invoicesuite` by default. Add external provider namespaces with `InvoiceSuiteSettings::addDiscoveryNamespace()` or `addDiscoveryNamespaces()`. Both methods preserve the current namespace list, including the built-in default. Use `setDiscoveryNamespaces()` to replace the list. The same setting controls validator discovery in `InvoiceSuiteCompositeDocumentValidator`.

`setDefaultDiscoveryNamespaces()` restores the built-in namespace list. Passing `[]` to `setDiscoveryNamespaces()` explicitly disables namespace filtering. See [Provider discovery namespaces](https://github.com/horstoeko/invoicesuite/wiki/Configuration#provider-discovery-namespaces) for configuration and migration details.

Once the providers are known, the reader can use their recognition logic.

The decisive method is:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
```

Typical recognition markers are:

- **CII / ZUGFeRD / Factur-X / XRechnung CII**
  - `GuidelineSpecifiedDocumentContextParameter`
- **UBL / Peppol / XRechnung UBL**
  - `CustomizationID` and `ProfileID`
- **CTC-FR UBL**
  - `CustomizationID`; `ProfileID` is an optional, document-specific billing framework code
- **FatturaPA**
  - `FatturaElettronicaHeader` below the `FatturaElettronica` root

This puts the recognition logic exactly where it belongs: inside the format definition itself.

# The DTO layer

One of the most useful architectural features of InvoiceSuite is the DTO layer under `src/documents/dto`.

The DTO classes provide a neutral, cross-format invoice model for concepts such as:

- document header
- parties and addresses
- notes
- references
- line items
- taxes
- totals
- payment terms

This layer is important because it decouples the **business invoice model** from the **technical target syntax**.

Reading into a DTO can look like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($serializedInvoiceContent);

$dto = null;
$reader->convertToDTO($dto);
```

Building from a DTO can look like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
$builder->createFromDTO($dto);
```

The DTO layer makes scenarios such as these much easier:

- reading one format and processing it in application code
- converting from one format family to another
- building a document without manually touching UBL or CII model classes
- reusing the same business data for several target formats

A simple conversion flow therefore becomes possible:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$reader = InvoiceSuiteDocumentReader::createFromContent($sourceXml);

$dto = null;
$reader->convertToDTO($dto);

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
$builder->createFromDTO($dto);

$convertedXml = $builder->getContent();
```

# Current format families

In the current codebase, the provider architecture is grouped around a few important families.

- **ZUGFeRD / Factur-X**
  - `zffxminimum`
  - `zffxbasic`
  - `zffxbasicwl`
  - `zffxcomfort`
  - `zffxextended`
  - `zffxextendedctcfr`

- **XRechnung**
  - `xrechnungcii`
  - `xrechnungublinvoice`
  - `xrechnungublcreditnote`

- **Peppol BIS Billing 3.0**
  - `peppol30invoice`
  - `peppol30creditnote`

- **Peppol BIS Self-Billing 3.0**
  - `peppol30selfbillinginvoice`
  - `peppol30selfbillingcreditnote`

- **Peppol PINT-EU Billing**
  - `pinteuinvoice`
  - `pinteucreditnote`

- **CTC-FR EXTENDED (AFNOR XP Z12-012)**
  - `zffxextendedctcfr` in CII syntax
  - `ctcfrublinvoice` in UBL Invoice syntax
  - `ctcfrublcreditnote` in UBL CreditNote syntax

- **Dutch NLCIUS / SI-UBL 2.0**
  - `peppol30ciusnlinvoice`
  - `peppol30ciusnlcreditnote`

- **Austrian CIUS-AT-GOV**
  - `peppol30ciusatinvoice`
  - `peppol30ciusatcreditnote`

- **FatturaPA**
  - `fatturapa`

One important architectural insight is that XRechnung is represented in two technical families: a CII-based variant and a UBL-based variant. That is why the provider model works so well here. The functional business concept is similar, but the syntax families and technical implementation paths are different.

# Supporting layers

On top of the core provider-reader-builder architecture, the library contains several supporting layers.

- **PDF layer**
  - [`InvoiceSuitePdfDocumentBuilder`](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentBuilder)
  - [`InvoiceSuitePdfDocumentReader`](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentReader)
  - used for [hybrid PDF invoices](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) with embedded invoice document attachments, usually XML for the currently PDF-capable providers

- **Validation layer**
  - schema validation through XSD-based validators
  - rule-based validation through the KoSIT validator
  - external API-based validation through the Docuflair validator
  - explained in the [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) guide

- **Visualization layer**
  - `InvoiceSuiteVisualizer`
  - renders human-readable output such as HTML or PDF views
  - explained in the [Visualization](https://github.com/horstoeko/invoicesuite/wiki/Visualization) guide

- **Legacy compatibility layer**
  - especially under `src/compat/zugferd`
  - helps migrate older code to the newer architecture
  - explained in the [Legacy support](https://github.com/horstoeko/invoicesuite/wiki/Legacy-support) guide

These layers are intentionally built around the same provider concept instead of bypassing it.

# Why the architecture is structured this way

The architecture aims to balance three things: a stable public API, clear separation of responsibilities, and extensibility.

The provider-based design makes that possible.

- **Application code stays simple** because it works with `InvoiceSuiteDocumentReader` and `InvoiceSuiteDocumentBuilder`.
- **Format logic stays local** because every provider carries its own recognition logic, root class, serializer setup, and PDF/validation details.
- **New formats are easier to add** because the architecture does not depend on one giant central decision block.
- **Conversion is easier to implement** because the DTO layer provides a neutral exchange model.
- **Technical peculiarities stay near the format** instead of being spread across the whole library.

In short, InvoiceSuite is not just a collection of invoice models. It is a deliberately structured processing platform for multiple electronic invoice syntaxes and profiles.

# Shared implementation classes

The format-specific reader and builder implementations in the current code are:

| Syntax family | Shared builder | Shared reader |
|:--|:--|:--|
| CII (ZUGFeRD / Factur-X and XRechnung CII) | `InvoiceSuiteZfFxProviderBuilder` | `InvoiceSuiteZfFxProviderReader` |
| UBL Invoice | `InvoiceSuitePeppol30InvoiceProviderBuilder` | `InvoiceSuitePeppol30InvoiceProviderReader` |
| UBL CreditNote | `InvoiceSuitePeppol30CreditNoteProviderBuilder` | `InvoiceSuitePeppol30CreditNoteProviderReader` |
| FatturaPA | `InvoiceSuiteFatturaPaProviderBuilder` | `InvoiceSuiteFatturaPaProviderReader` |

The UBL adapters for XRechnung, Self-Billing, PINT-EU and CTC-FR inherit from the corresponding Invoice or CreditNote implementation. The provider supplies the concrete context, recognition logic and serializer settings. The exhaustive provider list is maintained in [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers).

# Related documentation

- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) explains the built-in provider IDs and their capabilities.
- [Class and method overview](https://github.com/horstoeko/invoicesuite/wiki/Class-and-method-overview) links the architecture to the generated class reference.
- [Implementing a custom provider](https://github.com/horstoeko/invoicesuite/wiki/Implementing-a-custom-provider) shows how the provider concept is extended in your own code.
- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document) and [Reading an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-document) show the main builder and reader workflows.
