# Table of Contents

- [Overview](#overview)
- [Architecture model](#architecture-model)
- [Provider concept](#provider-concept)
- [Document flow](#document-flow)
- [DTO layer](#dto-layer)
- [Format families and supporting layers](#format-families-and-supporting-layers)
- [Summary](#summary)

# Overview

InvoiceSuite is built as a provider-based architecture. Its goal is to offer one consistent API for different electronic invoice formats without mixing format-specific rules into one monolithic implementation.

In practice, this means that application code works with a small number of central entry points, while the actual document logic is delegated to the provider, reader, builder, serializer, and model classes that belong to the selected format.

# Architecture model

At a high level, the architecture is built around three ideas:

1. a unified public API for reading and creating documents
2. a provider layer that defines the concrete document format
3. a neutral DTO layer for cross-format data exchange

The main public entry points are:

- `InvoiceSuiteDocumentReader`
- `InvoiceSuiteDocumentBuilder`

The internal structure behind these classes looks like this:

```text
Application Code
    │
    ├── InvoiceSuiteDocumentReader
    │       └── delegates to the reader of the matching provider
    │
    └── InvoiceSuiteDocumentBuilder
            └── delegates to the builder of the selected provider

Provider
    │
    ├── defines format characteristics
    ├── defines the root model class
    ├── defines reader and builder classes
    ├── defines serializer configuration
    ├── defines PDF support
    └── defines XSD validation

Concrete Reader / Builder
    │
    ├── works with format-bound model classes
    ├── reads or writes document data
    ├── serializes or deserializes XML
    └── converts to or from DTO
```

This separation keeps the public API stable while allowing each supported format to keep its own syntax rules, serializer settings, and helper logic.

# Provider concept

The provider concept is the most important architectural principle in InvoiceSuite.

Every format is represented by a class derived from `InvoiceSuiteAbstractDocumentFormatProvider`. A provider is more than a simple identifier. It is the formal description of one concrete document format or profile.

A provider typically defines:

- a unique provider ID
- the document content type, for example XML
- a human-readable description
- format-specific parameters such as profile or customization identifiers
- the root model class
- the reader class
- the builder class
- serializer metadata directories, handlers, listeners, subscribers, and groups
- the logic that decides whether serialized content matches the format
- PDF-related configuration
- the XSD file used for schema validation

A simplified custom provider looks like this:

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

    public function getSerializedContentMatchesScheme(string $serializedContent): bool
    {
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
}
```

The provider also contains the recognition logic for incoming content. This is why format detection does not live in one central switch statement. Instead, the central reader asks each provider whether it can handle the content.

That design brings two important benefits. First, the format-specific logic stays close to the format itself. Second, adding a new format is straightforward: implement a new provider, connect it to a reader and builder, and let the discovery mechanism find it.

# Document flow

Reading and building use the same architectural pattern: a small public facade delegates to the concrete implementation of the active provider.

To read a document, application code creates a reader from serialized content:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);
```

Internally, InvoiceSuite resolves the available providers, asks each one whether it matches the content, and then instantiates the corresponding concrete reader.

To create a document, the provider is selected explicitly:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
```

This is an important distinction. Reading is driven by provider recognition. Building is driven by explicit provider choice.

Both facades are intentionally thin. Missing methods are forwarded through `__call` to the concrete reader or builder of the active provider. This keeps the entry points simple while still exposing rich format-specific behavior.

The concrete document representation is based on the provider-defined root model class together with JMS Serializer. The provider decides which class is used as the document root and which serializer configuration is applied. The builder initializes that root object for document creation, and the reader deserializes incoming content into that same root object.

# DTO layer

The DTO layer provides a neutral, format-independent exchange model under `src/documents/dto`. It represents invoice data such as header values, parties, addresses, notes, taxes, prices, positions, references, payment terms, and totals without exposing the application to a specific XML syntax.

A reader can convert a provider-specific document into DTOs:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);

$dto = null;
$reader->convertToDTO($dto);
```

A builder can create a provider-specific document from DTOs:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
$builder->createFromDTO($dto);
```

This makes several common use cases much easier:

- reading one format and processing it in business code
- converting from one format into another
- building invoices from application-level objects instead of XML model classes
- reusing the same business data for multiple output formats

The DTO layer is therefore not just a convenience API. It is the architectural bridge between the external application model and the internal document formats.

# Format families and supporting layers

InvoiceSuite currently groups its document logic into several provider families.

The ZUGFeRD / Factur-X family includes providers such as:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`

XRechnung is represented in two syntax families:

- CII-based: `xrechnungcii`
- UBL-based: `xrechnungublinvoice`, `xrechnungublcreditnote`

Peppol BIS Billing 3.0 is represented by:

- `peppol30invoice`
- `peppol30creditnote`

A dedicated `fatturapa` provider covers the Italian format.

Around the core reader, builder, provider, and DTO model, the library also contains supporting layers for PDF-embedded invoices, schema and rule validation, visualization, and backward compatibility with older Zugferd-oriented APIs.

These layers build on top of the same provider-based core. They do not replace it.

# Summary

InvoiceSuite is a cross-format architecture for electronic invoices built around a provider model.

The public API stays compact, the provider defines the format, the reader and builder implement the operational behavior, and the DTO layer provides a neutral bridge for business data and format conversion.

This architecture keeps the library extensible, reduces central special-case logic, and makes it possible to support multiple invoice standards without sacrificing a consistent programming model.
