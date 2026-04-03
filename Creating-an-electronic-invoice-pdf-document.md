<!-- omit in toc -->
## Table of contents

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
- [Adding additional attachments](#adding-additional-attachments)
  - [Attach an additional file](#attach-an-additional-file)
  - [Attach additional content directly](#attach-additional-content-directly)
- [Relationship types of the embedded XML](#relationship-types-of-the-embedded-xml)
- [Metadata and creator information](#metadata-and-creator-information)
- [Deterministic output](#deterministic-output)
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
4. save the final PDF document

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

These providers define valid PDF attachment names, a default attachment filename, and a PDF constructor implementation.

### Notes

- The ZUGFeRD / Factur-X providers use PDF embedding directly as part of their hybrid-document model.
- `xrechnungcii` also exposes PDF support in the current implementation.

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
    -> embeds the XML into the PDF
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

## Adding additional attachments

Besides the invoice XML itself, InvoiceSuite can attach further documents to the PDF.

Examples:

- delivery notes
- time sheets
- terms and conditions
- supporting spreadsheets or images

### Attach an additional file

```php
$pdfBuilder->addAdditionalDocumentByRealFile(
    __DIR__ . '/delivery-note.pdf',
    'Delivery note',
    'Supplement'
);
```

### Attach additional content directly

```php
$pdfBuilder->addAdditionalDocumentByContent(
    $csvContent,
    'calculation.csv',
    'Calculation details',
    'Supplement'
);
```

If no relationship type is specified for additional attachments, InvoiceSuite uses `Supplement` by default.

---

## Relationship types of the embedded XML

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

In the PDF constructor base class, the default relationship type for the invoice attachment is `Alternative`.

---

## Metadata and creator information

You can store an additional creator tool name in the generated PDF.

This is useful if the PDF was created by a specific ERP, shop, or invoicing system and you want that fact to be reflected in the PDF metadata.

```php
$pdfBuilder->setAdditionalCreatorTool('My ERP System');
```

Internally, InvoiceSuite combines that information with the library name and version when building the final metadata.

---

## Deterministic output

The underlying PDF constructor also supports deterministic mode.

This can be useful in testing scenarios where you want reproducible binary output as far as possible.

```php
$pdfBuilder->setDeterministicModeToEnabled();
```

If you do not need deterministic output, you can simply ignore this feature.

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
