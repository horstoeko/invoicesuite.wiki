# Creating an electronic invoice PDF document

<!-- omit in toc -->
## Table of contents

- [Creating an electronic invoice PDF document](#creating-an-electronic-invoice-pdf-document)
  - [Overview](#overview)
  - [What this page is about](#what-this-page-is-about)
  - [Important: not every provider supports PDF embedding](#important-not-every-provider-supports-pdf-embedding)
  - [Providers with PDF support](#providers-with-pdf-support)
    - [Notes](#notes)
  - [Providers without PDF support](#providers-without-pdf-support)
  - [How PDF embedding works in InvoiceSuite](#how-pdf-embedding-works-in-invoicesuite)
    - [Stage 1: Create the XML invoice](#stage-1-create-the-xml-invoice)
    - [Stage 2: Embed the XML into a PDF](#stage-2-embed-the-xml-into-a-pdf)
  - [Step 1: Create the electronic invoice as usual](#step-1-create-the-electronic-invoice-as-usual)
  - [Step 2: Use an existing PDF as the visual document](#step-2-use-an-existing-pdf-as-the-visual-document)
  - [Step 3: Combine the invoice XML and the PDF](#step-3-combine-the-invoice-xml-and-the-pdf)
  - [Complete example](#complete-example)
  - [Creating the PDF document directly from XML content](#creating-the-pdf-document-directly-from-xml-content)
  - [Public methods of `InvoiceSuitePdfDocumentBuilder`](#public-methods-of-invoicesuitepdfdocumentbuilder)
    - [Factory methods](#factory-methods)
    - [Output methods](#output-methods)
    - [Creator metadata methods](#creator-metadata-methods)
    - [Invoice attachment relationship methods](#invoice-attachment-relationship-methods)
    - [Additional attachment methods](#additional-attachment-methods)
    - [Deterministic mode methods](#deterministic-mode-methods)
    - [PDF meta information methods](#pdf-meta-information-methods)
    - [Attachment pane visibility methods](#attachment-pane-visibility-methods)
  - [Invoice attachment versus additional attachments](#invoice-attachment-versus-additional-attachments)
    - [1. The invoice attachment](#1-the-invoice-attachment)
    - [2. Additional attachments](#2-additional-attachments)
  - [Relationship types of the embedded invoice XML](#relationship-types-of-the-embedded-invoice-xml)
  - [Additional attachments in detail](#additional-attachments-in-detail)
    - [What additional attachments are for](#what-additional-attachments-are-for)
    - [Add an additional file from disk](#add-an-additional-file-from-disk)
    - [Add an additional file from content](#add-an-additional-file-from-content)
    - [Relationship types for additional attachments](#relationship-types-for-additional-attachments)
    - [Filename and MIME type handling](#filename-and-mime-type-handling)
    - [Inspect queued additional attachments](#inspect-queued-additional-attachments)
  - [Metadata and creator information](#metadata-and-creator-information)
  - [Deterministic output](#deterministic-output)
  - [Attachment pane visibility](#attachment-pane-visibility)
  - [Reading back an embedded invoice from a PDF](#reading-back-an-embedded-invoice-from-a-pdf)
  - [Summary](#summary)

## Overview

InvoiceSuite can create a PDF document that contains an embedded electronic invoice XML.

This is useful when you want to combine:

- a human-readable PDF representation of an invoice, and
- a machine-readable XML invoice document

into a single file.

In InvoiceSuite, this is handled by `InvoiceSuitePdfDocumentBuilder`.

---

## What this page is about

This page explains how to:

1. create the electronic invoice XML with `InvoiceSuiteDocumentBuilder`
2. take an existing PDF file as the visual representation
3. embed the generated XML invoice into that PDF
4. optionally attach additional files to the same PDF
5. save the final PDF document

The important point is that InvoiceSuite does **not** generate the visual PDF invoice layout itself in this step. Instead, it takes an **existing PDF** and adds the XML invoice as an embedded attachment.

---

## Important: not every provider supports PDF embedding

PDF embedding is **provider-dependent**.

That means:

- some document format providers support XML embedding into a PDF
- some providers do not

A provider is considered PDF-capable only if it defines all of the following:

- valid XML attachment filenames for the PDF
- a default XML attachment filename
- a PDF constructor class

So before creating a PDF-embedded invoice, always make sure that the provider you selected actually supports PDF.

---

## Providers with PDF support

In the current codebase, the following providers support PDF embedding:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `xrechnungcii`

### Notes

The ZUGFeRD / Factur-X providers accept these invoice XML attachment names:

- `ZUGFeRD-invoice.xml`
- `zugferd-invoice.xml`
- `factur-x.xml`
- `xrechnung.xml`

Their default invoice XML attachment filename is:

- `factur-x.xml`

The `xrechnungcii` provider currently supports PDF embedding as well. Its invoice XML attachment filename is:

- `xrechnung.xml`

Its default invoice XML attachment filename is also:

- `xrechnung.xml`

---

## Providers without PDF support

In the current codebase, the following providers do **not** support PDF embedding:

- `fatturapa`
- `peppol30invoice`
- `peppol30creditnote`
- `xrechnungublinvoice`
- `xrechnungublcreditnote`

If you try to build a PDF-embedded invoice for one of these providers, the required PDF configuration is not available.

---

## How PDF embedding works in InvoiceSuite

The process is intentionally split into two stages.

### Stage 1: Create the XML invoice

First, you create the electronic invoice document in the usual way with `InvoiceSuiteDocumentBuilder`.

### Stage 2: Embed the XML into a PDF

Then, you pass that document builder together with an existing PDF file or PDF content to `InvoiceSuitePdfDocumentBuilder`.

Conceptually, the flow looks like this:

```text
InvoiceSuiteDocumentBuilder
    -> generates invoice XML

Existing PDF file
    -> provides the visual document

InvoiceSuitePdfDocumentBuilder
    -> embeds the invoice XML into the PDF
    -> optionally adds further attachments
    -> writes the final PDF document
```

This means the XML invoice remains the authoritative structured invoice document, while the PDF serves as the human-readable representation.

---

## Step 1: Create the electronic invoice as usual

Start by creating the invoice XML with the provider you need.

Example with ZUGFeRD / Factur-X COMFORT:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');

$documentBuilder
    ->setDocumentNo('471102')
    ->setDocumentType('380')
    ->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'))
    ->setDocumentCurrency('EUR');

$documentBuilder->setDocumentSellerName('Supplier Ltd.');
$documentBuilder->setDocumentBuyerName('Customer Inc.');

$documentBuilder->addDocumentPosition('1');
$documentBuilder->setDocumentPositionProductDetails(newProductName: 'Product A');
$documentBuilder->setDocumentPositionNetPrice(99.00);
$documentBuilder->setDocumentPositionQuantities(1.0, 'H87');
$documentBuilder->setDocumentPositionTax(
    newTaxCategory: 'S',
    newTaxType: 'VAT',
    newTaxPercent: 19.0
);
$documentBuilder->setDocumentPositionSummation(99.00);

$documentBuilder->setDocumentSummation(
    newNetAmount: 99.00,
    newChargeTotalAmount: 0.00,
    newDiscountTotalAmount: 0.00,
    newTaxBasisAmount: 99.00,
    newTaxTotalAmount: 18.81,
    newGrossAmount: 117.81,
    newPrepaidAmount: 0.00,
    newDueAmount: 117.81
);
```

At this point, you have a normal electronic invoice builder. Nothing PDF-specific has happened yet.

---

## Step 2: Use an existing PDF as the visual document

The PDF builder does not start from scratch. It expects an **already existing PDF**.

That PDF can be:

- a PDF file created by your ERP or shop system
- a PDF generated by your own invoice layout engine
- any other PDF that should become the visual carrier of the embedded XML invoice

In practice, this means you usually have:

- one system or process that creates the invoice PDF layout
- InvoiceSuite adding the structured invoice XML afterwards

---

## Step 3: Combine the invoice XML and the PDF

Now create an `InvoiceSuitePdfDocumentBuilder` from:

- the already prepared `InvoiceSuiteDocumentBuilder`
- the existing PDF file

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentBuilderAndPdfFile(
    $documentBuilder,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

This creates a new PDF that contains the electronic invoice XML as an embedded attachment.

---

## Complete example

The following example shows the complete workflow in one place:

```php
use DateTime;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

require __DIR__ . '/../vendor/autoload.php';

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');

$documentBuilder->setDocumentNo('471102');
$documentBuilder->setDocumentType('380');
$documentBuilder->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'));
$documentBuilder->setDocumentCurrency('EUR');

$documentBuilder->setDocumentSellerName('Supplier Ltd.');
$documentBuilder->setDocumentSellerAddress(
    newPostcode: '80333',
    newAddressLine1: 'Supplier Street 20',
    newCity: 'Munich',
    newCountryId: 'DE'
);

$documentBuilder->setDocumentBuyerName('Customer Inc.');
$documentBuilder->setDocumentBuyerAddress(
    newPostcode: '10115',
    newAddressLine1: 'Customer Street 10',
    newCity: 'Berlin',
    newCountryId: 'DE'
);

$documentBuilder->addDocumentPosition('1');
$documentBuilder->setDocumentPositionProductDetails(newProductName: 'Consulting service');
$documentBuilder->setDocumentPositionNetPrice(100.00);
$documentBuilder->setDocumentPositionQuantities(1.0, 'H87');
$documentBuilder->setDocumentPositionTax(
    newTaxCategory: 'S',
    newTaxType: 'VAT',
    newTaxPercent: 19.0
);
$documentBuilder->setDocumentPositionSummation(100.00);

$documentBuilder->addDocumentTax(
    newTaxAmount: 19.00,
    newTaxType: 'VAT',
    newBasisAmount: 100.00,
    newTaxCategory: 'S',
    newTaxPercent: 19.00
);

$documentBuilder->setDocumentSummation(
    newNetAmount: 100.00,
    newChargeTotalAmount: 0.00,
    newDiscountTotalAmount: 0.00,
    newTaxBasisAmount: 100.00,
    newTaxTotalAmount: 19.00,
    newGrossAmount: 119.00,
    newPrepaidAmount: 0.00,
    newDueAmount: 119.00
);

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentBuilderAndPdfFile(
    $documentBuilder,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder
    ->setAdditionalCreatorTool('My ERP System')
    ->setDocumentRelationshipTypeToAlternative()
    ->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

This example is deliberately simple. In a real application, you would usually build the invoice data more completely before embedding it into the PDF.

---

## Creating the PDF document directly from XML content

If you already have the XML content as a string, you do not need to keep the original `InvoiceSuiteDocumentBuilder` instance.

You can also create the PDF builder directly from raw XML content:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$xmlContent = $documentBuilder->getContent();

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfFile(
    $xmlContent,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

There is also a content-based variant if both the XML and the PDF are already available as strings:

```php
$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfContent(
    $xmlContent,
    $pdfContent
);
```

This is especially useful in service-oriented or API-driven applications where files are not necessarily stored on disk.

---

## Public methods of `InvoiceSuitePdfDocumentBuilder`

`InvoiceSuitePdfDocumentBuilder` exposes a compact public API. Most projects only need a small subset of it, but it is helpful to understand the full surface.

### Factory methods

Use these methods to create the PDF builder instance:

- `createFromDocumentBuilderAndPdfFile(...)`
  - Use this if you already have an `InvoiceSuiteDocumentBuilder` and a PDF file on disk.
- `createFromDocumentBuilderAndPdfContent(...)`
  - Use this if you already have an `InvoiceSuiteDocumentBuilder` and the PDF is already loaded as a string.
- `createFromDocumentContentAndPdfFile(...)`
  - Use this if you only have the invoice XML string and a PDF file on disk.
- `createFromDocumentContentAndPdfContent(...)`
  - Use this if both the invoice XML and the PDF are already available as strings.

In all four cases, InvoiceSuite checks whether the detected or selected provider supports PDF embedding.

### Output methods

- `generatePdfDocumentAndGetContent()`
  - Generates the final PDF and returns it as a string.
  - Useful for HTTP responses, API output, storage services, or custom persistence.
- `generatePdfDocumentAndSaveToFile(string $toFilename)`
  - Generates the final PDF and writes it to a file.
  - This is usually the most convenient option for command-line scripts and batch processing.

### Creator metadata methods

- `getAdditionalCreatorTool()`
- `setAdditionalCreatorTool(string $newAdditionalCreatorTool)`
- `getCreatorToolName()`

These methods control the creator-tool information written into the PDF metadata. This is useful if you want to record that the PDF was assembled by your own ERP, invoicing system, or middleware in addition to InvoiceSuite.

### Invoice attachment relationship methods

- `getDocumentRelationshipType()`
- `setDocumentRelationshipType(string $newDocumentRelationshipType)`
- `setDocumentRelationshipTypeToData()`
- `setDocumentRelationshipTypeToAlternative()`
- `setDocumentRelationshipTypeToSource()`

These methods apply only to the **embedded invoice XML itself**, not to the additional attachments.

### Additional attachment methods

- `getaddAdditionalDocument()`
- `addAdditionalDocumentByRealFile(...)`
- `addAdditionalDocumentByContent(...)`

These methods manage **additional attachments** inside the PDF, such as delivery notes, spreadsheets, product sheets, or image files.

`getaddAdditionalDocument()` returns the current list of queued additional attachments. The method name looks unusual because it mirrors the underlying implementation.

### Deterministic mode methods

- `getDeterministicMode()`
- `setDeterministicMode(bool $newDeterministicMode)`
- `setDeterministicModeToEnabled()`
- `setDeterministicModeToDisabled()`

These methods are mainly useful for tests and reproducible output scenarios.

### PDF meta information methods

- `getMetaInformationAuthorTemplate()` / `setMetaInformationAuthorTemplate(...)`
- `getMetaInformationKeywordTemplate()` / `setMetaInformationKeywordTemplate(...)`
- `getMetaInformationTitleTemplate()` / `setMetaInformationTitleTemplate(...)`
- `getMetaInformationSubjectTemplate()` / `setMetaInformationSubjectTemplate(...)`
- `getMetaInformationCallback()` / `setMetaInformationCallback(...)`

These are advanced methods that let you influence the generated PDF metadata more precisely.

### Attachment pane visibility methods

- `getAttachmentPaneVisibility()`
- `setAttachmentPaneVisibility(bool $newAttachmentPaneVisibility)`

These methods control whether the PDF viewer should open with the attachments pane visible.

---

## Invoice attachment versus additional attachments

It is important to distinguish between two different kinds of embedded files.

### 1. The invoice attachment

This is the **actual electronic invoice XML**.

It is:

- generated or supplied as the structured invoice document
- subject to provider rules
- restricted to the provider's allowed invoice attachment filenames
- handled through the provider-specific PDF constructor

Examples:

- `factur-x.xml`
- `xrechnung.xml`
- `zugferd-invoice.xml`

This invoice XML attachment is the core business document of the hybrid PDF.

### 2. Additional attachments

These are **supplementary files** that you optionally attach to the same PDF.

They are:

- not the invoice XML itself
- not restricted by the provider's invoice attachment filename list
- identified by their own filename and detected MIME type
- intended as supporting documents

Examples:

- delivery notes
- time sheets
- calculation spreadsheets
- product datasheets
- images
- terms and conditions
- quality reports

This distinction matters because the XML invoice and the additional attachments have different semantics, different default relationship types, and different filename rules.

---

## Relationship types of the embedded invoice XML

For the embedded invoice XML itself, InvoiceSuite supports the following relationship types:

- `Data`
- `Alternative`
- `Source`

You can set them explicitly:

```php
$pdfBuilder->setDocumentRelationshipTypeToData();
$pdfBuilder->setDocumentRelationshipTypeToAlternative();
$pdfBuilder->setDocumentRelationshipTypeToSource();
```

Or directly via a string:

```php
$pdfBuilder->setDocumentRelationshipType('Alternative');
```

If an invalid relationship type is passed, InvoiceSuite falls back to `Data` for the invoice attachment.

In the PDF constructor base class, the default relationship type for the invoice attachment is `Alternative`.

That default makes sense for hybrid invoices because the XML and the visual PDF are typically two representations of the same invoice content.

---

## Additional attachments in detail

Besides the invoice XML itself, InvoiceSuite can attach further documents to the PDF.

### What additional attachments are for

Additional attachments are meant for **supporting material** that belongs together with the invoice, but is not the invoice XML itself.

Typical examples are:

- a delivery note PDF
- a CSV or XLSX calculation file
- a machine-generated report
- a product image or technical drawing
- contractual or legal supporting documents

These files are useful in archive, audit, logistics, and customer-service scenarios where one combined PDF package is easier to exchange and store than a loose collection of files.

### Add an additional file from disk

```php
$pdfBuilder->addAdditionalDocumentByRealFile(
    __DIR__ . '/delivery-note.pdf',
    'Delivery note',
    'Supplement'
);
```

Parameters:

- first argument: real filename on disk
- second argument: display name shown in the PDF attachment list
- third argument: attachment relationship type

### Add an additional file from content

```php
$pdfBuilder->addAdditionalDocumentByContent(
    $csvContent,
    'calculation.csv',
    'Calculation details',
    'Supplement'
);
```

Parameters:

- first argument: raw file content
- second argument: filename, including extension
- third argument: display name shown in the PDF attachment list
- fourth argument: attachment relationship type

### Relationship types for additional attachments

For additional attachments, InvoiceSuite supports these relationship types:

- `Data`
- `Alternative`
- `Source`
- `Supplement`
- `Unspecified`

If you do not pass a relationship type for an additional attachment, InvoiceSuite uses `Supplement` by default.

If you pass an invalid relationship type for an additional attachment, InvoiceSuite also falls back to `Supplement`.

This is intentionally different from the invoice XML attachment, which uses `Alternative` by default and only allows `Data`, `Alternative`, or `Source`.

### Filename and MIME type handling

Additional attachments are not validated against the provider's invoice XML attachment filenames.

Instead, InvoiceSuite:

- takes the filename you provide
- derives the file extension from that filename
- detects the MIME type from the extension
- stores both filename and MIME type in the attachment information

This means the filename of an additional attachment can be much more flexible than the filename of the invoice XML attachment.

However, the filename must still have a recognizable extension. If InvoiceSuite cannot determine a MIME type for the supplied filename extension, it raises an exception.

### Inspect queued additional attachments

If needed, you can inspect the additional attachments that were queued before generating the final PDF:

```php
$attachments = $pdfBuilder->getaddAdditionalDocument();
```

Each entry contains the attachment content, filename, display name, relationship type, and MIME type.

---

## Metadata and creator information

You can store an additional creator tool name in the generated PDF.

This is useful if the PDF was created by a specific ERP, shop, or invoicing system and you want that fact to be reflected in the PDF metadata.

```php
$pdfBuilder->setAdditionalCreatorTool('My ERP System');
```

Internally, InvoiceSuite combines that information with the library name and version when building the final metadata.

For advanced scenarios, you can also customize metadata templates for:

- author
- keywords
- title
- subject

or use a metadata callback if you need central control over the generated meta information.

---

## Deterministic output

The underlying PDF constructor also supports deterministic mode.

This can be useful in testing scenarios where you want reproducible binary output as far as possible.

```php
$pdfBuilder->setDeterministicModeToEnabled();
```

If you do not need deterministic output, you can simply ignore this feature.

---

## Attachment pane visibility

Some PDF viewers can open the attachments pane automatically.

InvoiceSuite exposes this through:

```php
$pdfBuilder->setAttachmentPaneVisibility(true);
```

or

```php
$pdfBuilder->setAttachmentPaneVisibility(false);
```

This affects viewer behavior only. It does not change the embedded invoice XML or the additional attachments themselves.

---

## Reading back an embedded invoice from a PDF

The counterpart to `InvoiceSuitePdfDocumentBuilder` is `InvoiceSuitePdfDocumentReader`.

It can:

- inspect a PDF
- locate the embedded invoice XML
- detect the matching provider
- deserialize the XML into the provider-specific reader
- expose any additional attachments found in the PDF

Basic example:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;

$pdfReader = InvoiceSuitePdfDocumentReader::createFromFile(__DIR__ . '/invoice-with-xml.pdf');

$documentReader = $pdfReader->getDocumentReader();
$invoiceAttachment = $pdfReader->getInvoiceDocumentAttachment();
$otherAttachments = $pdfReader->getAdditionalDocumentAttachments();
```

This is particularly helpful for validation, ingestion, or archive scenarios.

---

## Summary

To create a PDF document with an embedded electronic invoice in InvoiceSuite, follow this workflow:

1. create the invoice XML with `InvoiceSuiteDocumentBuilder`
2. make sure the selected provider supports PDF embedding
3. provide an existing PDF as the visual invoice document
4. combine both with `InvoiceSuitePdfDocumentBuilder`
5. optionally attach more files and set metadata
6. save the final PDF

The most important practical limitation is that **PDF embedding is not available for every provider**.

In the current implementation, PDF support is available for:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `xrechnungcii`

If your application depends on hybrid PDF/XML output, provider selection should therefore be part of your design decision from the beginning.
