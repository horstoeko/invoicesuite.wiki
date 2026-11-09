<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [PDF support by provider](#pdf-support-by-provider)
  - [Providers with PDF support](#providers-with-pdf-support)
  - [Providers without PDF support](#providers-without-pdf-support)
- [Creating a PDF with an embedded invoice](#creating-a-pdf-with-an-embedded-invoice)
  - [Build the invoice document first](#build-the-invoice-document-first)
  - [Use an existing PDF as the visual invoice](#use-an-existing-pdf-as-the-visual-invoice)
  - [Combine both parts with `InvoiceSuitePdfDocumentBuilder`](#combine-both-parts-with-invoicesuitepdfdocumentbuilder)
  - [Create the PDF directly from serialized invoice content](#create-the-pdf-directly-from-serialized-invoice-content)
- [Working with `InvoiceSuitePdfDocumentBuilder`](#working-with-invoicesuitepdfdocumentbuilder)
  - [Call order](#call-order)
  - [Factory methods](#factory-methods)
  - [Output methods](#output-methods)
  - [Creator metadata methods](#creator-metadata-methods)
  - [Relationship methods for the invoice document attachment](#relationship-methods-for-the-invoice-document-attachment)
  - [PDF/A conformance-level methods](#pdfa-conformance-level-methods)
  - [Methods for additional attachments](#methods-for-additional-attachments)
  - [Deterministic mode and metadata templates](#deterministic-mode-and-metadata-templates)
  - [Attachment pane visibility](#attachment-pane-visibility)
  - [Transparency groups for imported PDF pages](#transparency-groups-for-imported-pdf-pages)
- [Invoice document attachment versus additional attachments](#invoice-document-attachment-versus-additional-attachments)
  - [The embedded invoice document attachment](#the-embedded-invoice-document-attachment)
  - [Additional attachments in the same PDF](#additional-attachments-in-the-same-pdf)
- [Reading an embedded invoice back from a PDF](#reading-an-embedded-invoice-back-from-a-pdf)
- [Practical recommendations](#practical-recommendations)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite can create a PDF document that contains an embedded machine-readable invoice document.

This is useful when you want to combine:

- a human-readable PDF invoice for people
- a machine-readable invoice document for systems

into one hybrid document. At the structured document level, InvoiceSuite currently supports XML and JSON. The PDF-capable providers listed below currently use XML-based invoice attachments.

In InvoiceSuite, this is handled by `InvoiceSuitePdfDocumentBuilder`.

The important architectural limitation is that **not every provider supports PDF embedding**. Hybrid PDF creation is only available for providers that define the necessary PDF configuration, such as supported invoice attachment filenames and a PDF constructor class.

# PDF support by provider

## Providers with PDF support

In the current codebase, the following providers support PDF embedding:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `zffxextendedctcfr`
- `xrechnungcii`

In practical terms, this means PDF embedding is currently available for:

- **ZUGFeRD / Factur-X**
- **XRechnung CII**

For the ZUGFeRD / Factur-X providers, the allowed invoice XML attachment filenames are:

- `ZUGFeRD-invoice.xml`
- `zugferd-invoice.xml`
- `factur-x.xml`
- `xrechnung.xml`

Their default invoice XML attachment filename is:

- `factur-x.xml`

For `xrechnungcii`, the invoice XML attachment filename is:

- `xrechnung.xml`

and the default filename is also:

- `xrechnung.xml`

## Providers without PDF support

The following providers do not currently provide PDF embedding support:

- `peppol30invoice`
- `peppol30creditnote`
- `peppol30selfbillinginvoice`
- `peppol30selfbillingcreditnote`
- `pinteuinvoice`
- `pinteucreditnote`
- `ctcfrublinvoice`
- `ctcfrublcreditnote`
- `xrechnungublinvoice`
- `xrechnungublcreditnote`
- `fatturapa`

If you need a hybrid PDF invoice, you therefore have to choose a PDF-capable provider from the beginning.

# Creating a PDF with an embedded invoice

## Build the invoice document first

The first step is always the same as in normal invoice generation: create the electronic invoice document with `InvoiceSuiteDocumentBuilder`.

A minimal example using `zffxcomfort` looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');

$documentBuilder->setDocumentNo('471102');
$documentBuilder->setDocumentType('380');
$documentBuilder->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'));
$documentBuilder->setDocumentCurrency('EUR');

$documentBuilder->setDocumentSellerName('Supplier Ltd.');
$documentBuilder->setDocumentBuyerName('Customer Inc.');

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
```

At this point you have a normal electronic invoice builder. The document is still just structured invoice content; with the `zffxcomfort` provider used here, that content is XML.

## Use an existing PDF as the visual invoice

The hybrid-PDF builder does **not** create the visible PDF layout itself. Instead, it takes an already existing PDF and embeds the machine-readable invoice document into it.

That PDF may come from:

- an ERP system
- a reporting engine
- a shop system
- a template-based PDF generator
- any other system that already produces the human-readable invoice layout

## Combine both parts with `InvoiceSuitePdfDocumentBuilder`

Once you have both parts, you combine them like this:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentBuilderAndPdfFile(
    $documentBuilder,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder
    ->setAdditionalCreatorTool('My ERP System')
    ->setDocumentRelationshipTypeToAlternative()
    ->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

This is the core hybrid-PDF workflow in InvoiceSuite.

A useful mental model is:

```text
InvoiceSuiteDocumentBuilder
    -> produces structured invoice content

Existing PDF
    -> provides the human-readable visual invoice

InvoiceSuitePdfDocumentBuilder
    -> embeds the invoice document into the existing PDF
    -> optionally adds more attachments
    -> writes the final hybrid PDF
```

## Create the PDF directly from serialized invoice content

If you already have the serialized invoice content as a string, you do not need to keep the original document builder instance.

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$documentContent = $documentBuilder->getContent();

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfFile(
    $documentContent,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

If both the invoice document and the PDF are already in memory as strings, you can use:

```php
$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfContent(
    $documentContent,
    $pdfContent
);
```

That is especially useful in service-oriented applications, queues, or HTTP APIs where documents are not primarily handled as files on disk.

# Working with `InvoiceSuitePdfDocumentBuilder`

## Call order

A reliable hybrid-PDF workflow usually follows this order:

1. create and fill the `InvoiceSuiteDocumentBuilder`
2. create the `InvoiceSuitePdfDocumentBuilder` from invoice document content and an existing PDF
3. configure PDF-specific options such as creator metadata, invoice attachment relationship type, PDF/A conformance level, deterministic mode, additional attachments, or attachment pane visibility
4. call `generatePdfDocumentAndGetContent()` or `generatePdfDocumentAndSaveToFile(...)`

All PDF-specific configuration methods must be called before one of the final output methods. The builder writes these values while the final PDF is generated.

## Factory methods

The public factory methods are:

- `createFromDocumentBuilderAndPdfFile(...)`
- `createFromDocumentBuilderAndPdfContent(...)`
- `createFromDocumentContentAndPdfFile(...)`
- `createFromDocumentContentAndPdfContent(...)`

These methods let you choose between two axes:

- invoice source as a builder object or as serialized document content
- PDF source as a file path or as raw PDF content

A practical rule is:

- use the `DocumentBuilder` variants when you are still working with the builder object
- use the `DocumentContent` variants when the serialized invoice document has already been generated
- use the `PdfFile` variants for disk-based workflows
- use the `PdfContent` variants for in-memory workflows

## Output methods

The main output methods are:

- `generatePdfDocumentAndGetContent()`
- `generatePdfDocumentAndSaveToFile(string $toFilename)`

Use `generatePdfDocumentAndGetContent()` when you want to send the final PDF directly to a browser, API response, object storage, or mail attachment process.

Use `generatePdfDocumentAndSaveToFile()` when the hybrid PDF should simply be written to disk.

## Creator metadata methods

These methods control the creator-tool information written into the PDF metadata:

- `getAdditionalCreatorTool()`
- `setAdditionalCreatorTool(string $newAdditionalCreatorTool)`
- `getCreatorToolName()`

This is helpful when the final PDF was assembled by your own application and you want the metadata to reflect that:

```php
$pdfBuilder->setAdditionalCreatorTool('My ERP System');
```

## Relationship methods for the invoice document attachment

These methods apply **only to the embedded invoice document itself**:

- `getDocumentRelationshipType()`
- `setDocumentRelationshipType(InvoiceSuitePdfAttachmentRelationship $newDocumentRelationshipType)`
- `setDocumentRelationshipTypeToData()`
- `setDocumentRelationshipTypeToAlternative()`
- `setDocumentRelationshipTypeToSource()`

They define how the invoice document is related to the visible PDF. The getter returns an `InvoiceSuitePdfAttachmentRelationship` enum. For the embedded invoice document, use the `DATA`, `ALTERNATIVE`, or `SOURCE` case. The implementation falls back to `DATA` for the other relationship cases.

In most hybrid-invoice scenarios, `Alternative` is a good semantic fit because the visible PDF and the structured invoice document represent the same business document in two forms.

Example:

```php
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship;

$pdfBuilder->setDocumentRelationshipType(InvoiceSuitePdfAttachmentRelationship::ALTERNATIVE);
```

Call these methods before the final output method, either `generatePdfDocumentAndGetContent()` or `generatePdfDocumentAndSaveToFile(...)`. The relationship type is written while the final PDF is generated.

## PDF/A conformance-level methods

These methods control the PDF/A conformance level written to the final PDF metadata:

- `getPdfAConformanceLevel()`
- `setPdfAConformanceLevel(InvoiceSuitePdfAConformanceLevel $newPdfAConformanceLevel)`
- `setPdfAConformanceLevelToAccessible()`
- `setPdfAConformanceLevelToBasic()`
- `setPdfAConformanceLevelToUnicode()`

The supported enum cases are:

- `InvoiceSuitePdfAConformanceLevel::ACCESSIBLE` with the value `A`
- `InvoiceSuitePdfAConformanceLevel::BASIC` with the value `B`
- `InvoiceSuitePdfAConformanceLevel::UNICODE` with the value `U`

The getter returns an `InvoiceSuitePdfAConformanceLevel` enum. By default, the PDF/A conformance level is `InvoiceSuitePdfAConformanceLevel::BASIC`.

For most applications, the named convenience methods are the clearest option:

```php
$pdfBuilder->setPdfAConformanceLevelToBasic();
```

You can also use the typed setter directly:

```php
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel;

$pdfBuilder->setPdfAConformanceLevel(InvoiceSuitePdfAConformanceLevel::UNICODE);
```

Call these methods before the final output method, either `generatePdfDocumentAndGetContent()` or `generatePdfDocumentAndSaveToFile(...)`. The PDF/A conformance level is applied while the final PDF is generated.

This setting affects the PDF/A conformance metadata of the generated PDF. It does not change the embedded invoice document, the invoice attachment relationship type, or the list of additional attachments.

## Methods for additional attachments

These methods are for optional files that you want to embed **in addition to** the invoice document:

- `getAdditionalDocuments()`
- `addAdditionalDocumentByRealFile(...)`
- `addAdditionalDocumentByContent(...)`

Example from a real file:

```php
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship;

$pdfBuilder->addAdditionalDocumentByRealFile(
    __DIR__ . '/delivery-note.pdf',
    'Delivery note',
    InvoiceSuitePdfAttachmentRelationship::SUPPLEMENT
);
```

Example from raw content:

```php
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship;

$pdfBuilder->addAdditionalDocumentByContent(
    $csvContent,
    'timesheet.csv',
    'Timesheet export',
    InvoiceSuitePdfAttachmentRelationship::SUPPLEMENT
);
```

## Deterministic mode and metadata templates

The builder also offers advanced methods for deterministic output and fine-grained metadata generation.

Deterministic mode:

- `getDeterministicMode()`
- `setDeterministicMode(bool $newDeterministicMode)`
- `setDeterministicModeToEnabled()`
- `setDeterministicModeToDisabled()`

This is mainly useful in testing or reproducible-build scenarios.

Metadata-template methods:

- `getMetaInformationAuthorTemplate()` / `setMetaInformationAuthorTemplate(...)`
- `getMetaInformationKeywordTemplate()` / `setMetaInformationKeywordTemplate(...)`
- `getMetaInformationTitleTemplate()` / `setMetaInformationTitleTemplate(...)`
- `getMetaInformationSubjectTemplate()` / `setMetaInformationSubjectTemplate(...)`
- `getMetaInformationCallback()` / `setMetaInformationCallback(...)`

These methods are advanced options for applications that want more control over the PDF metadata values.

## Attachment pane visibility

The builder also lets you control whether the PDF viewer should open with the attachment pane visible:

- `getAttachmentPaneVisibility()`
- `setAttachmentPaneVisibility(bool $newAttachmentPaneVisibility)`

Example:

```php
$pdfBuilder->setAttachmentPaneVisibility(true);
```

This does not change the invoice document itself. It only affects the viewer presentation behavior.

## Transparency groups for imported PDF pages

By default, FPDI adds a transparency group for each imported PDF page. If a PDF viewer or printer driver renders colors incorrectly, you can disable these groups before generating the final PDF.

- `setImportPagesAsTransparencyGroup(bool $importPagesAsTransparencyGroup)`

```php
$pdfBuilder->setImportPagesAsTransparencyGroup(false);
```

Pass `true` to enable transparency groups again.

# Invoice document attachment versus additional attachments

This distinction is very important.

## The embedded invoice document attachment

The **invoice document attachment** is the actual electronic invoice document. It is generated by `InvoiceSuiteDocumentBuilder` or passed in as serialized document content, and it is subject to provider-specific rules. For the currently PDF-capable providers, this attachment is XML-based.

Those rules include:

- whether the provider supports PDF embedding at all
- which invoice attachment filenames are allowed
- which default attachment filename is used
- which PDF constructor class is responsible for the final PDF assembly

The relationship-type methods `setDocumentRelationshipType...()` apply only to this invoice document attachment.

## Additional attachments in the same PDF

**Additional attachments** are optional supporting files embedded into the same PDF alongside the invoice document. They are not the invoice itself and they are not governed by the provider's invoice attachment filename restrictions.

Typical examples are:

- delivery notes
- time sheets
- calculation files
- CSV exports
- product sheets
- technical drawings
- images
- legal or contractual supporting documents

These files are useful when one hybrid PDF should carry not only the invoice itself but also the related business documents that belong to the transaction.

When you add additional attachments, InvoiceSuite determines the MIME type from the file extension. The relationship type is passed as an `InvoiceSuitePdfAttachmentRelationship` enum. If no relationship type is specified, the implementation uses `InvoiceSuitePdfAttachmentRelationship::SUPPLEMENT`.

This is an important semantic difference:

- **invoice document attachment** = the machine-readable invoice itself
- **additional attachments** = supporting files carried by the same PDF package

# Reading an embedded invoice back from a PDF

InvoiceSuite also provides `InvoiceSuitePdfDocumentReader` for the reverse direction.

That reader can be used to:

- inspect a PDF for embedded invoice data
- extract the invoice document attachment
- detect the provider of the extracted invoice
- access additional embedded documents

So the hybrid-PDF support in InvoiceSuite is not limited to writing. The library also supports reading the embedded invoice back out of the PDF container.

# Practical recommendations

A few rules help a lot in real projects.

- Choose a provider with PDF support from the beginning.
- Treat the visible PDF and the machine-readable invoice document as two separate assets that are combined later.
- Do not confuse the invoice document attachment with optional additional attachments.
- Use `Alternative` for the invoice relationship type when the PDF and the structured invoice document are two representations of the same invoice.
- Use additional attachments deliberately and give them meaningful display names.
- Prefer the `...Content...` factory methods in service and API workflows.
- Use deterministic mode in tests when reproducibility matters.

# Related documentation

- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document) explains the builder workflow that produces the embedded invoice document.
- [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document) covers the reverse workflow for extracting and reading embedded invoice data.
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) shows which providers support PDF creation and PDF reading.
- [Class-InvoiceSuitePdfDocumentBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentBuilder) contains the generated method reference for the PDF builder.
