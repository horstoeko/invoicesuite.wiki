# Table of Contents

- [Overview](#overview)
- [Providers with PDF support](#providers-with-pdf-support)
- [Create a PDF document with an embedded invoice](#create-a-pdf-document-with-an-embedded-invoice)
- [Public methods of InvoiceSuitePdfDocumentBuilder](#public-methods-of-invoicesuitepdfdocumentbuilder)
- [Invoice XML attachment and additional attachments](#invoice-xml-attachment-and-additional-attachments)
- [Read an embedded invoice back from a PDF](#read-an-embedded-invoice-back-from-a-pdf)
- [Summary](#summary)

# Overview

InvoiceSuite can create a PDF document that contains an embedded electronic invoice XML.

This is useful when you want to combine a human-readable PDF invoice with a machine-readable XML invoice in one file. In InvoiceSuite, this hybrid workflow is handled by `InvoiceSuitePdfDocumentBuilder`.

The key limitation is provider support. PDF embedding is not available for every provider. A provider must define the PDF-specific configuration that InvoiceSuite needs, such as supported invoice attachment filenames, a default filename, and a PDF constructor class.

# Providers with PDF support

In the current codebase, PDF embedding is supported by these providers:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `xrechnungcii`

In practical terms, this means that PDF embedding is currently available for the Factur-X / ZUGFeRD profiles and for XRechnung CII.

The following providers do not currently offer PDF support:

- `fatturapa`
- `peppol30invoice`
- `peppol30creditnote`
- `xrechnungublinvoice`
- `xrechnungublcreditnote`

For the Factur-X / ZUGFeRD providers, the accepted invoice XML attachment filenames are:

- `ZUGFeRD-invoice.xml`
- `zugferd-invoice.xml`
- `factur-x.xml`
- `xrechnung.xml`

The default invoice XML filename is `factur-x.xml`.

For `xrechnungcii`, the invoice XML filename is `xrechnung.xml`, and the default filename is also `xrechnung.xml`.

# Create a PDF document with an embedded invoice

The workflow has two steps. First, create the electronic invoice XML with a normal `InvoiceSuiteDocumentBuilder`. Second, combine that XML with an existing PDF file that acts as the human-readable invoice document.

A minimal example looks like this:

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

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentBuilderAndPdfFile(
    $documentBuilder,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder
    ->setAdditionalCreatorTool('My ERP System')
    ->setDocumentRelationshipTypeToAlternative()
    ->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

Nothing in this step generates the visual PDF layout itself. InvoiceSuite expects that a normal PDF already exists and then embeds the XML invoice into that PDF.

If you already have the invoice XML as a string, you can build the hybrid PDF directly from content instead of from the original document builder:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;

$xmlContent = $documentBuilder->getContent();

$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfFile(
    $xmlContent,
    __DIR__ . '/invoice-layout.pdf'
);

$pdfBuilder->generatePdfDocumentAndSaveToFile(__DIR__ . '/invoice-with-xml.pdf');
```

If both XML and PDF are already available as strings, the in-memory variant is available as well:

```php
$pdfBuilder = InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfContent(
    $xmlContent,
    $pdfContent
);
```

That variant is especially useful in API-driven or service-oriented environments.

# Public methods of InvoiceSuitePdfDocumentBuilder

`InvoiceSuitePdfDocumentBuilder` has a compact API with a few clearly separated responsibilities.

The factory methods create the builder instance:

- `createFromDocumentBuilderAndPdfFile(...)`
- `createFromDocumentBuilderAndPdfContent(...)`
- `createFromDocumentContentAndPdfFile(...)`
- `createFromDocumentContentAndPdfContent(...)`

Use the `DocumentBuilder` variants when you still work with an `InvoiceSuiteDocumentBuilder` object. Use the `DocumentContent` variants when you already have the generated XML as a string. Use the `PdfFile` variants for files on disk and the `PdfContent` variants for already loaded PDF content.

The output methods generate the final hybrid PDF:

- `generatePdfDocumentAndGetContent()`
- `generatePdfDocumentAndSaveToFile(string $toFilename)`

The first returns the resulting PDF as a string. The second writes it directly to a file.

The creator-tool methods control PDF metadata about the generating application:

- `getAdditionalCreatorTool()`
- `setAdditionalCreatorTool(string $newAdditionalCreatorTool)`
- `getCreatorToolName()`

The methods for the embedded invoice XML relationship are:

- `getDocumentRelationshipType()`
- `setDocumentRelationshipType(string $newDocumentRelationshipType)`
- `setDocumentRelationshipTypeToData()`
- `setDocumentRelationshipTypeToAlternative()`
- `setDocumentRelationshipTypeToSource()`

These methods apply only to the embedded invoice XML. They do not apply to the additional attachments discussed below.

The methods for optional supporting files are:

- `getaddAdditionalDocument()`
- `addAdditionalDocumentByRealFile(...)`
- `addAdditionalDocumentByContent(...)`

These methods manage extra files embedded in the same PDF in addition to the invoice XML.

For deterministic or reproducible output, the builder also provides:

- `getDeterministicMode()`
- `setDeterministicMode(bool $newDeterministicMode)`
- `setDeterministicModeToEnabled()`
- `setDeterministicModeToDisabled()`

Advanced projects can also customize PDF metadata templates and callbacks through the dedicated metadata helper methods, and attachment-pane visibility can be controlled with:

- `getAttachmentPaneVisibility()`
- `setAttachmentPaneVisibility(bool $newAttachmentPaneVisibility)`

# Invoice XML attachment and additional attachments

When working with hybrid invoices, it is important to separate two different concepts.

The first is the embedded invoice XML itself. This is the actual structured electronic invoice. It is generated from the selected provider, it is subject to the provider's filename rules, and it is the core business document inside the PDF.

For the embedded invoice XML, InvoiceSuite supports the relationship types `Data`, `Alternative`, and `Source`. These can be set through the dedicated document-relationship methods. In practice, `Alternative` is a common choice because the XML and the visible PDF are two representations of the same invoice.

The second concept is additional attachments. These are optional supporting files stored inside the same PDF alongside the invoice XML. They are not the invoice itself and they are not restricted by the provider's invoice XML filename rules.

Typical additional attachments are:

- delivery notes
- time sheets
- calculation spreadsheets
- product sheets
- images
- technical drawings
- contractual or legal supporting documents
- machine-generated reports

This makes additional attachments useful in archiving, audit, logistics, customer-service, and document-exchange scenarios where one combined package is easier to handle than multiple loose files.

You can add an additional file from disk like this:

```php
$pdfBuilder->addAdditionalDocumentByRealFile(
    __DIR__ . '/delivery-note.pdf',
    'Delivery note',
    'Supplement'
);
```

You can also attach content that already exists in memory:

```php
$pdfBuilder->addAdditionalDocumentByContent(
    $attachmentContent,
    'timesheet.csv',
    'Timesheet export',
    'Supplement'
);
```

These additional attachments have their own attachment type or relationship context and should be understood as supporting documents. They are separate from the document relationship type that is assigned to the invoice XML itself.

# Read an embedded invoice back from a PDF

InvoiceSuite also provides `InvoiceSuitePdfDocumentReader` to extract embedded invoice XML from an existing PDF.

The basic idea is the reverse of the creation process. The reader inspects the PDF attachments, looks for an embedded invoice document that matches one of the PDF-capable providers, and then exposes the XML invoice content for further processing.

This is useful when you receive a hybrid invoice PDF and want to import the structured XML rather than parsing the visible PDF layout.

# Summary

To create a PDF document with an embedded electronic invoice, first build the invoice XML with a normal document builder and then combine that XML with an existing PDF through `InvoiceSuitePdfDocumentBuilder`.

Only a subset of providers currently supports this hybrid workflow. The embedded invoice XML and the optional supporting attachments are separate concepts and should be treated separately in both documentation and implementation.

Once that distinction is clear, the API is straightforward and fits well into both file-based and in-memory processing flows.
