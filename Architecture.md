# Architecture

<!-- omit in toc -->
## Table of contents

- [Architecture](#architecture)
  - [Overview](#overview)
  - [Architecture at a glance](#architecture-at-a-glance)
  - [Core principle](#core-principle)
  - [The central idea: the provider concept](#the-central-idea-the-provider-concept)
    - [What a provider actually describes](#what-a-provider-actually-describes)
    - [Example: explicit provider selection for building](#example-explicit-provider-selection-for-building)
  - [Reader and builder as format-neutral facades](#reader-and-builder-as-format-neutral-facades)
    - [Reader](#reader)
    - [Builder](#builder)
    - [Delegation through forwarding](#delegation-through-forwarding)
  - [Automatic provider discovery](#automatic-provider-discovery)
  - [How a document format is recognized](#how-a-document-format-is-recognized)
    - [Typical recognition markers](#typical-recognition-markers)
  - [Anatomy of a provider](#anatomy-of-a-provider)
    - [Why provider parameters matter](#why-provider-parameters-matter)
  - [Reader and builder per provider](#reader-and-builder-per-provider)
    - [Reader](#reader-1)
    - [Builder](#builder-1)
  - [Serializer and root object](#serializer-and-root-object)
  - [DTO layer as a neutral exchange model](#dto-layer-as-a-neutral-exchange-model)
    - [Reading into a DTO](#reading-into-a-dto)
    - [Writing from a DTO](#writing-from-a-dto)
    - [Why the DTO layer matters](#why-the-dto-layer-matters)
  - [Cross-format conversion](#cross-format-conversion)
  - [Current provider families](#current-provider-families)
    - [ZUGFeRD / Factur-X](#zugferd--factur-x)
    - [XRechnung](#xrechnung)
    - [Peppol BIS Billing 3.0](#peppol-bis-billing-30)
    - [FatturaPA](#fatturapa)
  - [PDF layer](#pdf-layer)
    - [PDF reader](#pdf-reader)
    - [PDF builder](#pdf-builder)
  - [Validation](#validation)
    - [XSD validation](#xsd-validation)
    - [KoSIT validation](#kosit-validation)
  - [Visualization](#visualization)
  - [Legacy compatibility](#legacy-compatibility)
  - [Why this architecture was chosen](#why-this-architecture-was-chosen)
    - [1. Clear separation of responsibilities](#1-clear-separation-of-responsibilities)
    - [2. Strong extensibility](#2-strong-extensibility)
    - [3. Unified usage across different standards](#3-unified-usage-across-different-standards)
    - [4. Clean conversion strategy](#4-clean-conversion-strategy)
    - [5. Technical specifics stay with the format](#5-technical-specifics-stay-with-the-format)
  - [Summary](#summary)

## Overview

InvoiceSuite is built as a **provider-based architecture**.
Its main goal is to unify different e-invoicing standards behind one consistent API without mixing format-specific rules.

At its core, the architecture consists of five layers:

1. **Public entry points**
   - `InvoiceSuiteDocumentReader`
   - `InvoiceSuiteDocumentBuilder`

2. **Provider layer**
   - derived from `InvoiceSuiteAbstractDocumentFormatProvider`

3. **Format-specific reader and builder layer**
   - readers derived from `InvoiceSuiteAbstractDocumentFormatReader`
   - builders derived from `InvoiceSuiteAbstractDocumentFormatBuilder`

4. **Format-bound model classes**
   - for example UBL, CII, or FatturaPA root objects

5. **Neutral DTO layer**
   - format-independent data transfer objects in `src/documents/dto`

On top of that, the library provides additional building blocks for:

- **PDF hybrid documents**
- **Validation**
- **Visualization**
- **Legacy compatibility**

---

## Architecture at a glance

```text
Application Code
    │
    ├── InvoiceSuiteDocumentReader
    │       │
    │       ├── provider detection
    │       └── delegates to the concrete provider reader
    │
    └── InvoiceSuiteDocumentBuilder
            │
            ├── provider selection by unique ID
            └── delegates to the concrete provider builder

Provider
    │
    ├── defines format characteristics
    ├── defines the root model class
    ├── defines reader/builder classes
    ├── defines serializer configuration
    ├── defines PDF support
    └── defines XSD validation

Concrete Reader / Builder
    │
    ├── works on format-bound model classes
    ├── reads/writes document data
    ├── converts to/from DTO
    └── uses JMS Serializer

DTO Layer
    │
    └── neutral, cross-format invoice model
```

---

## Core principle

The library intentionally separates:

- **a unified public API**
- **format-specific implementations**
- **a neutral data exchange model**

This allows application code to always work with the same central classes, regardless of whether the document is internally processed as:

- ZUGFeRD / Factur-X
- XRechnung CII
- XRechnung UBL
- Peppol BIS Billing
- FatturaPA

The public API stays stable, while all format-specific behavior is encapsulated inside providers and their readers/builders.

---

## The central idea: the provider concept

The **provider concept** is the core architectural principle of InvoiceSuite.

A provider fully describes one concrete document format or profile.
It is therefore much more than an identifier. It is the **central format definition**.

Every provider derives from:

```php
horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider
```

A provider defines, among other things:

- a **unique ID**
- the document **content type**, for example XML
- a **description**
- format-specific **parameters**
- the document model **root class**
- the concrete **reader class**
- the concrete **builder class**
- the **serializer configuration**
- the **recognition logic** for incoming content
- PDF-related information
- the XSD file for schema validation

### What a provider actually describes

Typical decisions made by a provider include:

- How can an incoming document be recognized as this format?
- Which model class is the root of the document tree?
- Which serializer groups must be enabled?
- Which handlers, listeners, and subscribers are required?
- Can this format be embedded into or extracted from a PDF?
- Is an XSD schema available for validation?

### Example: explicit provider selection for building

When creating a document, the provider is selected explicitly:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
```

So the library does not guess or auto-detect the target format during document creation.
When writing, the application explicitly decides **which target format** should be produced.

---

## Reader and builder as format-neutral facades

### Reader

`InvoiceSuiteDocumentReader` is the main entry point for **reading** a document.

Internally, the following happens when a reader is created:

1. available providers are resolved
2. each provider checks whether it understands the content
3. the first matching provider is selected
4. its concrete reader deserializes the document

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);
```

The caller does **not** need to know whether the document is ZUGFeRD, XRechnung, Peppol, or FatturaPA.

### Builder

`InvoiceSuiteDocumentBuilder` is the main entry point for **creating** a document.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');

$builder
    ->setDocumentNo('RE-2026-0001')
    ->setDocumentCurrency('EUR');
```

### Delegation through forwarding

Both reader and builder are intentionally thin facades.
Missing methods are forwarded via `__call` to the concrete reader or builder of the active provider.

This has two major benefits:

- the library exposes a **unified entry point**
- the actual business logic remains **encapsulated per format**

---

## Automatic provider discovery

InvoiceSuite does not hard-code all providers in one central list.
Instead, providers are discovered automatically.

This is handled by `InvoiceSuiteClassFinder`.

The process is:

1. read the Composer class map
2. inspect the available classes
3. find all subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`
4. register them as available providers
5. cache the result

This is an important part of the extensibility story:
New formats are integrated by adding a new provider, not by extending a central switch statement.

---

## How a document format is recognized

Format recognition happens **inside the provider itself**.
The central reader only asks:
**“Which provider can process this content?”**

For this, every provider implements:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
```

In addition, the abstract base class already checks the generic content type, such as XML.

### Typical recognition markers

Depending on the format, a provider may use different criteria:

- **CII / ZUGFeRD / Factur-X / XRechnung CII**
  - checks `GuidelineSpecifiedDocumentContextParameter`
- **UBL / Peppol / XRechnung UBL**
  - checks `CustomizationID` and `ProfileID`
- **FatturaPA**
  - checks the root structure and header elements

This means the recognition logic lives exactly where it belongs:
**inside the format definition itself**.

---

## Anatomy of a provider

A provider is the format-specific description unit.
Conceptually, a custom provider typically looks like this:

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

    public function getSerializerMetadataDirectories(): array
    {
        return [];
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
        // format-specific recognition logic
        return true;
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

### Why provider parameters matter

`getParameters()` is intentionally open-ended.
It allows a provider to store all format- or profile-relevant constants, such as:

- context parameters
- customization IDs
- profile IDs
- PDF XMP information
- business process IDs
- profile-specific switches

This keeps the business logic flexible and avoids duplicating constants across multiple classes.

---

## Reader and builder per provider

Each provider points to exactly one reader and exactly one builder.

### Reader

A concrete reader is responsible for:

- deserializing the serialized document
- reading from format-bound model classes
- exposing data through getter methods
- converting the document into the neutral DTO structure

### Builder

A concrete builder is responsible for:

- initializing the format-specific root object
- writing business data into format-bound model classes
- creating a document from a DTO
- serializing the result again

---

## Serializer and root object

The concrete document representation is based on two elements:

1. **Root object**
2. **JMS Serializer**

The provider determines the root class:

```php
public function getRootClassName(): string
```

The builder initializes an empty document model from this class.
The reader deserializes incoming content directly into that root class.

The serializer configuration is also defined by the provider:

- metadata directories
- handlers
- listeners
- subscribers
- groups

This allows each format to bring its own clean serialization setup.

---

## DTO layer as a neutral exchange model

One of the most important architectural features of InvoiceSuite is the **DTO layer**.

It represents a neutral, cross-format invoice model, for example for:

- document header
- parties
- addresses
- notes
- line items
- prices
- taxes
- payment terms
- references
- totals

### Reading into a DTO

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);

$dto = null;
$reader->convertToDTO($dto);
```

### Writing from a DTO

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
$builder->createFromDTO($dto);
```

### Why the DTO layer matters

The DTO layer decouples:

- the **business invoice model**
- from the **technical target format**

This enables common scenarios such as:

- reading one format and processing it in the application
- converting between formats
- building a document without directly working on UBL or CII classes
- reusing the same business data for multiple output formats

---

## Cross-format conversion

Because readers can convert to DTO and builders can create from DTO, the architecture naturally supports conversion workflows.

Example:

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

In addition, the facades offer convenience methods such as:

- `copyToReader()`
- `copyToBuilder()`

This underlines that reader and builder are two views of the same architectural model.

---

## Current provider families

Architecturally, the library is organized into several format families.

### ZUGFeRD / Factur-X

Currently available providers include:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`

This family shares large parts of the technical infrastructure, especially in the CII, reader, builder, and PDF areas.

### XRechnung

Two technical variants are currently represented:

- **CII-based**
  - `xrechnungcii`
- **UBL-based**
  - `xrechnungublinvoice`
  - `xrechnungublcreditnote`

This shows that XRechnung is not treated as one monolithic format, but according to its syntax family.

### Peppol BIS Billing 3.0

- `peppol30invoice`
- `peppol30creditnote`

### FatturaPA

- `fatturapa`

---

## PDF layer

In addition to XML processing, the library contains a dedicated PDF layer:

- `InvoiceSuitePdfDocumentReader`
- `InvoiceSuitePdfDocumentBuilder`

This layer is provider-dependent as well.

### PDF reader

The PDF reader extracts attachments from a PDF and looks for the embedded invoice document.
A provider is considered only if:

- the embedded content matches the provider
- PDF support is available for the provider
- the attachment filename is allowed

### PDF builder

The PDF builder combines:

- an existing PDF
- with an XML document coming from an `InvoiceSuiteDocumentBuilder`

The rules for this are again defined by the provider, for example:

- default XML attachment filename
- allowed attachment filenames
- the PDF constructor to use

This means the PDF logic is not global either. It is described per format.

---

## Validation

Validation is intentionally separated from the reader/builder logic.

Currently, the most relevant validators are:

- `InvoiceSuiteXsdDocumentValidator`
- `InvoiceSuiteKositDocumentValidator`

### XSD validation

XSD validation uses the schema file provided by the provider.
A provider is suitable for XSD validation if it exposes a valid XSD file.

### KoSIT validation

KoSIT validation is a separate rule-based validation layer and is especially relevant for XRechnung.

The important point is:
The provider remains the authoritative source for identifying the document format and its technical capabilities.

---

## Visualization

`InvoiceSuiteVisualizer` adds a dedicated rendering/output layer.

It is not part of the core format definition, but a convenience layer built on top of it:

- reader or builder in
- HTML or PDF out

So visualization builds on the document architecture, but does not replace it.

---

## Legacy compatibility

Under `src/compat/zugferd`, the library provides a compatibility layer for older Zugferd-oriented APIs.

Architecturally, this matters because it allows:

- existing code to remain migratable
- the new provider-based architecture to be introduced
- without forcing an abrupt break for older users

The compatibility layer therefore acts as an adapter around the new core.

---

## Why this architecture was chosen

The provider-based architecture offers several advantages.

### 1. Clear separation of responsibilities

- the public API stays stable
- format logic stays encapsulated
- extensions remain local

### 2. Strong extensibility

A new format mainly requires:

- a new provider
- a new reader
- a new builder
- optionally new model classes, serializer handlers, and XSDs

The rest of the library needs little or no change.

### 3. Unified usage across different standards

Application developers always work with the same entry points:

- `InvoiceSuiteDocumentReader`
- `InvoiceSuiteDocumentBuilder`

### 4. Clean conversion strategy

The DTO layer enables cross-format processing without coupling application code directly to internal XML models.

### 5. Technical specifics stay with the format

Recognition, serialization, PDF behavior, and validation are described in the provider and its surrounding classes, not in one global special-case implementation.

---

## Summary

At its core, InvoiceSuite is a **provider-based, cross-format architecture for electronic invoices**.

The central collaboration model is:

- **Reader** for reading
- **Builder** for creating
- **Provider** as the formal format definition
- **DTOs** as the neutral exchange model
- **PDF, validation, and visualization layers** as complementary building blocks

The provider concept is the most important architectural element:
It makes it possible to integrate new formats without unnecessarily complicating the public API or existing formats.
