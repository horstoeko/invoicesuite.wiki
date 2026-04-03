# Creating an electronic invoice PDF document

<!-- omit in toc -->
## Table of contents

- [Overview](#overview)
- [Providers with PDF support](#providers-with-pdf-support)
- [Creating a PDF document with an embedded invoice](#creating-a-pdf-document-with-an-embedded-invoice)
- [Public methods of `InvoiceSuitePdfDocumentBuilder`](#public-methods-of-invoicesuitepdfdocumentbuilder)
- [Invoice XML attachment and additional attachments](#invoice-xml-attachment-and-additional-attachments)
- [Reading an embedded invoice back from a PDF](#reading-an-embedded-invoice-back-from-a-pdf)
- [Summary](#summary)

## Overview

InvoiceSuite can create a PDF document that contains an embedded electronic invoice XML.

This is useful when you want to combine:

- a human-readable PDF representation of an invoice, and
- a machine-readable XML invoice document

into a single file.

In InvoiceSuite, this is handled by `InvoiceSuitePdfDocumentBuilder`.

A very important limitation is that PDF embedding is **provider-dependent**. Not every provider supports PDF output in this hybrid form.

The overall idea is simple:

1. create the electronic invoice XML with `InvoiceSuiteDocumentBuilder`
2. take an existing PDF as the visual invoice document
3. embed the XML invoice into that PDF
4. optionally add more attachments to the same PDF
5. save the final PDF document

InvoiceSuite does **not** generate the visual PDF layout itself in this step. Instead, it takes an **existing PDF** and adds the XML invoice as an embedded attachment.

## Providers with PDF support

In the current codebase, the following providers support PDF embedding:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `xrechnungcii`

These are the providers that currently define the PDF-specific configuration required by InvoiceSuite, including allowed invoice XML attachment filenames, a default attachment filename, and a PDF constructor class.

In practical terms, this means that PDF embedding is currently available for:

- **ZUGFeRD / Factur-X** profiles
- **XRechnung CII**

The following providers do **not** currently support PDF embedding:

- `fatturapa`
- `peppol30invoice`
- `peppol30creditnote`
- `xrechnungublinvoice`
- `xrechnungublcreditnote`

For the ZUGFeRD / Factur-X providers, the accepted invoice XML attachment filenames are:

- `ZUGFeRD-invoice.xml`
- `zugferd-invoice.xml`
- `factur-x.xml`
- `xrechnung.xml`

The default invoice XML attachment filename is:

- `factur-x.xml`

For `xrechnungcii`, the invoice XML attachment filename is:

- `xrechnung.xml`

and the default filename is also:

- `xrechnung.xml`

## Creating a PDF document with an embedded invoice

The workflow is intentionally split into two parts.

First, create the invoice XML in the usual way with `InvoiceSuiteDocumentBuilder`.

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

Next, take an **existing PDF** that will act as the visual invoice document. This can be a PDF created by your ERP, a shop system, a reporting engine, or any other process that already produces the human-readable invoice layout.

Then combine the invoice XML and the PDF with `InvoiceSuitePdfDocumentBuilder`:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentBuilderAndPdfFile(
    $documentBuilder,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

This creates a new PDF that contains the electronic invoice XML as an embedded attachment.

A complete minimal example looks like this:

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

If you already have the XML as a string, you do not need to keep the original `InvoiceSuiteDocumentBuilder` instance. You can also build the PDF document directly from XML content:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$xmlContent = $documentBuilder->getContent();

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfFile(
    $xmlContent,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

If both XML and PDF are already available as strings, you can also use:

```php
$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfContent(
    $xmlContent,
    $pdfContent
);
```

This is especially useful in service-oriented or API-driven applications where documents are not primarily handled as files on disk.

## Public methods of `InvoiceSuitePdfDocumentBuilder`

`InvoiceSuitePdfDocumentBuilder` has a relatively compact public API. The most important methods fall into a few clear groups.

The factory methods are used to create the builder instance:

- `createFromDocumentBuilderAndPdfFile(...)`
- `createFromDocumentBuilderAndPdfContent(...)`
- `createFromDocumentContentAndPdfFile(...)`
- `createFromDocumentContentAndPdfContent(...)`

Use the `DocumentBuilder` variants if you still work with an `InvoiceSuiteDocumentBuilder` object. Use the `DocumentContent` variants if you already have the generated XML as a string. Use the `PdfFile` variants when the visual PDF is stored on disk, and the `PdfContent` variants when it is already loaded into memory.

The output methods are:

- `generatePdfDocumentAndGetContent()`
- `generatePdfDocumentAndSaveToFile(string $toFilename)`

The first method returns the generated PDF as a string, which is useful for HTTP responses, storage services, or APIs. The second writes the final PDF directly to a file, which is usually the most convenient option in scripts and batch jobs.

The creator metadata methods are:

- `getAdditionalCreatorTool()`
- `setAdditionalCreatorTool(string $newAdditionalCreatorTool)`
- `getCreatorToolName()`

These methods control the creator-tool information that is written into the PDF metadata. This is useful when the final PDF was assembled by your own ERP, invoicing system, middleware, or service.

The methods for the embedded invoice XML relationship are:

- `getDocumentRelationshipType()`
- `setDocumentRelationshipType(string $newDocumentRelationshipType)`
- `setDocumentRelationshipTypeToData()`
- `setDocumentRelationshipTypeToAlternative()`
- `setDocumentRelationshipTypeToSource()`

These methods apply only to the **embedded invoice XML itself**. They do **not** apply to additional attachments.

The additional attachment methods are:

- `getaddAdditionalDocument()`
- `addAdditionalDocumentByRealFile(...)`
- `addAdditionalDocumentByContent(...)`

These methods manage optional supporting files inside the same PDF.

The deterministic mode methods are:

- `getDeterministicMode()`
- `setDeterministicMode(bool $newDeterministicMode)`
- `setDeterministicModeToEnabled()`
- `setDeterministicModeToDisabled()`

These are mainly useful in testing and reproducible output scenarios.

The PDF metadata helper methods are:

- `getMetaInformationAuthorTemplate()` / `setMetaInformationAuthorTemplate(...)`
- `getMetaInformationKeywordTemplate()` / `setMetaInformationKeywordTemplate(...)`
- `getMetaInformationTitleTemplate()` / `setMetaInformationTitleTemplate(...)`
- `getMetaInformationSubjectTemplate()` / `setMetaInformationSubjectTemplate(...)`
- `getMetaInformationCallback()` / `setMetaInformationCallback(...)`

These are advanced methods for projects that want fine-grained control over PDF metadata generation.

Finally, attachment pane visibility can be controlled with:

- `getAttachmentPaneVisibility()`
- `setAttachmentPaneVisibility(bool $newAttachmentPaneVisibility)`

This controls whether a PDF viewer should open with the attachment pane visible. It changes viewer behavior, not the invoice XML or the attachments themselves.

## Invoice XML attachment and additional attachments

When working with PDF-embedded invoices, it is important to distinguish between two different kinds of embedded files.

The first is the **invoice XML attachment**. This is the actual structured electronic invoice document. It is generated or supplied as invoice XML, it is governed by provider-specific rules, and it is restricted to the invoice attachment filenames allowed by the active provider. This attachment is the core business document of the hybrid PDF.

For the embedded invoice XML itself, InvoiceSuite supports these relationship types:

- `Data`
- `Alternative`
- `Source`

You can set them like this:

```php
$pdfBuilder->setDocumentRelationshipTypeToData();
$pdfBuilder->setDocumentRelationshipTypeToAlternative();
$pdfBuilder->setDocumentRelationshipTypeToSource();
```

or directly by string:

```php
$pdfBuilder->setDocumentRelationshipType('Alternative');
```

If an invalid relationship type is passed, InvoiceSuite falls back to `Data` for the invoice attachment. In the PDF constructor base class, the default relationship type for the embedded invoice XML is `Alternative`, which makes sense for hybrid invoices because the XML and the visual PDF are usually two representations of the same invoice content.

The second category is **additional attachments**. These are optional supporting files that can be attached to the same PDF alongside the invoice XML. They are not the invoice itself and are not restricted by the provider's invoice XML filename rules.

Typical examples are:

- delivery notes
- time sheets
- calculation spreadsheets
- product sheets
- images
- technical drawings
- contractual or legal supporting documents
- machine-generated reports

These additional files are useful in archive, audit, logistics, customer-service, and document exchange scenarios where one combined PDF package is easier to store or transfer than a loose collection of separate files.

You can add an additional file from disk like this:

```php
$pdfBuilder->addAdditionalDocumentByRealFile(
    __DIR__ . '/delivery-note.pdf',
    'Delivery note',
    'Supplement'
);
```

You can also add one from raw content:

```php
$pdfBuilder->addAdditionalDocumentByContent(
    $csvContent,
    'calculation.csv',
    'Calculation details',
    'Supplement'
);
```

For additional attachments, InvoiceSuite supports these relationship types:

- `Data`
- `Alternative`
- `Source`
- `Supplement`
- `Unspecified`

If you do not pass a relationship type for an additional attachment, InvoiceSuite uses `Supplement` by default. If you pass an invalid relationship type, it also falls back to `Supplement`.

That is intentionally different from the invoice XML attachment, which uses its own smaller set of allowed relationship types and different defaults.

Additional attachments are also handled differently regarding filenames and MIME types. They are not validated against the provider's invoice XML attachment filename list. Instead, InvoiceSuite takes the filename you provide, derives the extension from it, detects the MIME type from that extension, and stores both pieces of information in the attachment metadata. Because of that, additional attachments are much more flexible than the invoice XML attachment. The only practical requirement is that the filename has a recognizable extension so a MIME type can be determined.

If you want to inspect the queued additional attachments before generating the final PDF, you can use:

```php
$attachments = $pdfBuilder->getaddAdditionalDocument();
```

Each entry contains the attachment content, filename, display name, relationship type, and MIME type.

## Reading an embedded invoice back from a PDF

The counterpart to `InvoiceSuitePdfDocumentBuilder` is `InvoiceSuitePdfDocumentReader`.

It can inspect a PDF, locate the embedded invoice XML, detect the matching provider, deserialize the XML into the provider-specific reader, and expose any additional attachments found in the PDF.

Basic example:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;

$pdfReader = InvoiceSuitePdfDocumentReader::createFromFile(__DIR__ . '/invoice-with-xml.pdf');

$documentReader = $pdfReader->getDocumentReader();
$invoiceAttachment = $pdfReader->getInvoiceDocumentAttachment();
$otherAttachments = $pdfReader->getAdditionalDocumentAttachments();
```

This is especially useful for ingestion, validation, archive, and interoperability scenarios.

## Summary

To create a PDF document with an embedded electronic invoice in InvoiceSuite, follow this workflow:

1. create the invoice XML with `InvoiceSuiteDocumentBuilder`
2. make sure the selected provider supports PDF embedding
3. provide an existing PDF as the visual invoice document
4. combine both with `InvoiceSuitePdfDocumentBuilder`
5. optionally add more attachments and metadata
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
