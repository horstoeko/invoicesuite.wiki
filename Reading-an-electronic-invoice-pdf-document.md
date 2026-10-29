<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Creating a PDF reader](#creating-a-pdf-reader)
- [How PDF invoice detection works](#how-pdf-invoice-detection-works)
- [Providers with PDF reading support](#providers-with-pdf-reading-support)
- [Reading the embedded invoice](#reading-the-embedded-invoice)
- [Accessing the embedded invoice attachment](#accessing-the-embedded-invoice-attachment)
- [Accessing additional PDF attachments](#accessing-additional-pdf-attachments)
- [JSON serialization of PDF attachment data](#json-serialization-of-pdf-attachment-data)
- [Converting the embedded invoice for further processing](#converting-the-embedded-invoice-for-further-processing)
- [Practical advice](#practical-advice)
- [Related documentation](#related-documentation)

# Overview

`InvoiceSuitePdfDocumentReader` is the entry point for reading an electronic invoice that is embedded inside a PDF document.

This is the counterpart to the PDF builder workflow. Instead of starting from standalone structured invoice content, you start from a hybrid PDF that contains:

- a human-readable PDF invoice, and
- a machine-readable invoice attachment, usually XML for the currently PDF-capable providers

The purpose of `InvoiceSuitePdfDocumentReader` is not to replace `InvoiceSuiteDocumentReader`. Its job is different.

`InvoiceSuitePdfDocumentReader` first inspects the PDF attachments, identifies the embedded invoice attachment, detects the matching provider, and initializes the correct document reader for that embedded invoice.

After that, you continue reading the invoice data through the underlying document reader.

That is the most important thing to understand about this class:

- `InvoiceSuiteDocumentReader` reads **structured invoice content directly**
- `InvoiceSuitePdfDocumentReader` reads a **PDF container** and then exposes the embedded invoice reader

# Creating a PDF reader

As with the document reader, there are two factory methods.

Use `createFromFile()` when the PDF is stored on disk:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;

$pdfReader = InvoiceSuitePdfDocumentReader::createFromFile(__DIR__ . '/invoice-with-xml.pdf');
```

Use `createFromContent()` when the PDF already exists as a string in memory:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;

$pdfContent = file_get_contents(__DIR__ . '/invoice-with-xml.pdf');
$pdfReader = InvoiceSuitePdfDocumentReader::createFromContent($pdfContent);
```

This is the right entry point for scenarios such as:

- processing PDF invoices uploaded through a web form
- reading archived hybrid invoice PDFs from a storage service
- consuming PDFs from an API or mail attachment pipeline
- batch-importing hybrid invoices from a directory

Once the PDF reader has been created successfully, it already means that InvoiceSuite found a supported invoice attachment inside the PDF and was able to initialize the matching provider reader.

Attachment extraction uses the optional `smalot/pdfparser` backend when it is installed; otherwise it uses the required `prinsfrank/pdfparser` dependency. `InvoiceSuiteSettings::setPdfParserConfig()` accepts a Smalot `Config` object for the Smalot backend; see [Configuration](https://github.com/horstoeko/invoicesuite/wiki/Configuration).

# How PDF invoice detection works

Internally, `InvoiceSuitePdfDocumentReader` uses the PDF extractor to enumerate embedded attachments.

For each attachment, InvoiceSuite checks three things:

1. does the attachment content match a known invoice provider
2. does that provider support PDF integration at all
3. is the attachment filename valid for that provider's PDF rules

The first attachment that satisfies all three checks becomes the **invoice document attachment**.

Any remaining attachments are stored as **additional document attachments**.

This separation is important.

The invoice attachment is the machine-readable invoice document that InvoiceSuite will deserialize and expose through the document reader.

The additional attachments are simply extra files found in the same PDF package, such as supporting documents or technical annexes.

If no matching supported invoice attachment can be found, construction fails with an exception. So a successfully created `InvoiceSuitePdfDocumentReader` is strong evidence that the PDF really contains a recognizable electronic invoice attachment.

# Providers with PDF reading support

PDF reading support is provider-dependent. Not every provider currently supports invoice extraction from a PDF.

In the current codebase, these providers support PDF-integrated reading:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `zffxextendedctcfr`
- `xrechnungcii`

In practical terms, this means that PDF invoice reading is currently available for:

- ZUGFeRD / Factur-X profiles
- XRechnung CII

The providers that do **not** currently support PDF-integrated reading are:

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

This matters because a PDF may still contain attachments, but `InvoiceSuitePdfDocumentReader` only treats one of them as the invoice document when the active provider explicitly supports PDF integration.

# Reading the embedded invoice

After creating the PDF reader, the next step is to retrieve the embedded invoice reader:

```php
$documentReader = $pdfReader->getDocumentReader();
```

This returns an `InvoiceSuiteDocumentReader` initialized from the embedded invoice attachment. That facade delegates invoice-data access to the detected provider's concrete reader.

From that point on, you use the same reading API that you already know from `InvoiceSuiteDocumentReader`.

For example:

```php
$documentReader = $pdfReader->getDocumentReader();

$documentReader->getDocumentNo($documentNumber);
$documentReader->getDocumentDate($documentDate);
$documentReader->getDocumentCurrency($currency);
$documentReader->getDocumentBuyerReference($buyerReference);

printf(
    "Invoice %s from %s in %s (%s)\n",
    $documentNumber,
    $documentDate?->format('Y-m-d') ?? '',
    $currency,
    $buyerReference
);
```

You can also inspect which provider was detected:

```php
$provider = $pdfReader->getCurrentDocumentFormatProvider();

echo $provider?->getUniqueId();
```

Reading repeated structures works in exactly the same way as with the direct document reader:

```php
while ($documentReader->nextDocumentNote()) {
    $documentReader->getDocumentNote($content, $contentCode, $subjectCode);
    echo sprintf("%s (%s, %s)\n", $content, $contentCode, $subjectCode);
}
```

Reading line items is also identical:

```php
while ($documentReader->nextDocumentPosition()) {
    $documentReader->getDocumentPosition($lineId, $parentLineId, $lineStatusCode, $lineStatusReasonCode);
    $documentReader->getDocumentPositionProductDetails(
        $productId,
        $productName,
        $productDescription,
        $sellerAssignedId,
        $buyerAssignedId,
        $globalId,
        $globalIdScheme,
        $industryId,
        $modelId,
        $batchId,
        $brandName,
        $modelName,
        $originTradeCountry
    );
    $documentReader->getDocumentPositionSummation($lineNetAmount, $lineChargeTotal, $lineDiscountTotal, $lineTaxTotal, $lineGrossAmount);

    echo sprintf("Line %s: %s => %0.2f\n", $lineId, $productName, $lineNetAmount);
}
```

This means you do **not** need to learn a second invoice-reading API for hybrid PDFs. The PDF reader only adds the PDF extraction step. The actual invoice data is then read through the normal document reader.

# Accessing the embedded invoice attachment

If you need the raw invoice attachment itself, use:

```php
$invoiceAttachment = $pdfReader->getInvoiceDocumentAttachment();
```

This returns an `InvoiceSuitePdfExtractorAttachment` object or `null`.

That attachment object provides three important methods:

- `getAttachmentFilename()`
- `getAttachmentMimeType()`
- `getAttachmentContent()`

Example:

```php
$invoiceAttachment = $pdfReader->getInvoiceDocumentAttachment();

if ($invoiceAttachment !== null) {
    echo $invoiceAttachment->getAttachmentFilename() . PHP_EOL;
    echo $invoiceAttachment->getAttachmentMimeType() . PHP_EOL;

    file_put_contents(
        __DIR__ . '/' . $invoiceAttachment->getAttachmentFilename(),
        $invoiceAttachment->getAttachmentContent()
    );
}
```

This is useful when you want to:

- archive the original embedded invoice document separately
- inspect or debug the raw attachment filename and MIME type
- re-process the exact original invoice document outside the PDF
- hand the extracted invoice document to another system

The PDF reader therefore gives you both levels of access:

- the **parsed invoice reader** for structured access
- the **raw attachment object** for low-level file access

# Accessing additional PDF attachments

Hybrid invoice PDFs can contain more than one attachment. The invoice document attachment is only one of them.

All other embedded files are available through:

```php
$additionalAttachments = $pdfReader->getAdditionalDocumentAttachments();
```

This returns an array of `InvoiceSuitePdfExtractorAttachment` objects.

Each attachment again exposes:

- filename
- MIME type
- raw content

Example:

```php
foreach ($pdfReader->getAdditionalDocumentAttachments() as $attachment) {
    echo sprintf(
        "%s (%s)\n",
        $attachment->getAttachmentFilename(),
        $attachment->getAttachmentMimeType()
    );
}
```

You can also extract and save them:

```php
foreach ($pdfReader->getAdditionalDocumentAttachments() as $attachment) {
    file_put_contents(
        __DIR__ . '/attachments/' . $attachment->getAttachmentFilename(),
        $attachment->getAttachmentContent()
    );
}
```

This is especially useful when the PDF contains supporting material such as:

- delivery notes
- time sheets
- product data sheets
- spreadsheets
- images
- legal or commercial annexes

A very important distinction is this:

The **invoice document attachment** is the attachment that InvoiceSuite recognized as the supported machine-readable invoice.

The **additional document attachments** are every other embedded file that was not selected as that invoice document.

That makes the PDF reader practical not only for invoice reading, but also for archive extraction and document package processing.

# JSON serialization of PDF attachment data

`InvoiceSuitePdfDocumentReader` implements `JsonSerializable`. You can pass the PDF reader directly to `json_encode()` when you need a technical JSON representation of the recognized invoice attachment and the additional PDF attachments:

```php
$json = json_encode($pdfReader, JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR);
```

The JSON structure contains the invoice document attachment under `invoice` and the remaining attachments under `additional`. Each serialized attachment contains the Base64-encoded `content`, the original `filename`, and the attachment `mimetype`.

Example output with shortened Base64 content:

```json
{
  "invoice": {
    "content": "PD94bWwgdmVyc2lvbj0iMS4wIj8+",
    "filename": "factur-x.xml",
    "mimetype": "text/xml"
  },
  "additional": [
    {
      "content": "JVBERi0xLjQK",
      "filename": "delivery-note.pdf",
      "mimetype": "application/pdf"
    }
  ]
}
```

If you only need low-level PDF attachment extraction without invoice-provider detection, `InvoiceSuitePdfExtractor` is JSON serializable as well. In that case, `json_encode($pdfExtractor, ...)` serializes the extracted attachment list directly.

Example output for `InvoiceSuitePdfExtractor` with shortened Base64 content:

```json
[
  {
    "content": "PD94bWwgdmVyc2lvbj0iMS4wIj8+",
    "filename": "factur-x.xml",
    "mimetype": "text/xml"
  },
  {
    "content": "JVBERi0xLjQK",
    "filename": "delivery-note.pdf",
    "mimetype": "application/pdf"
  }
]
```

Use this JSON representation for export, diagnostics, archiving, or API handover of the extracted attachment data. For business-level invoice data, continue to use the underlying document reader returned by `getDocumentReader()`.

# Converting the embedded invoice for further processing

Once you have the embedded document reader, you can use the same post-processing workflows as with direct structured invoice input.

To convert the embedded invoice to a DTO:

```php
$documentReader = $pdfReader->getDocumentReader();

$dto = null;
$documentReader->convertToDTO($dto);
```

To copy it back into a builder of the same provider:

```php
$builder = $pdfReader->getDocumentReader()->copyToBuilder();
$documentContent = $builder->getContent();
```

This is useful when you want to:

- import invoice data into your own business model
- transform a PDF-embedded invoice into a normalized DTO structure
- re-serialize the embedded invoice document
- validate, enrich, or transform the invoice after extraction

You can also combine both levels of processing in one workflow:

1. extract the invoice from the PDF
2. keep the raw invoice attachment for archive purposes
3. read the business data through the document reader
4. convert it to DTO or copy it into a builder
5. process any additional attachments separately

That makes `InvoiceSuitePdfDocumentReader` a practical fit for real-world inbox, archive, and workflow automation systems.

# Practical advice

Use `InvoiceSuitePdfDocumentReader` only when your input is really a hybrid PDF. If you already have plain structured invoice content, `InvoiceSuiteDocumentReader` is the simpler and more direct choice.

Always distinguish between the PDF container and the embedded invoice. The PDF reader handles the container. The document reader handles the invoice content.

Log the detected provider and the invoice attachment filename. This makes diagnostics much easier in mixed-format environments.

Do not ignore the additional attachments. In many business scenarios they contain valuable supporting information that belongs to the same commercial transaction.

Store the raw invoice attachment if auditability matters. Even if you also convert the invoice into DTOs or internal entities, keeping the original attachment content is often useful.

Use the same reading helpers for direct document and PDF workflows. Once you have `$documentReader = $pdfReader->getDocumentReader()`, you can reuse the same header, party, tax, and line-reading code that you use for `InvoiceSuiteDocumentReader`.

# Related documentation

- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) explains how hybrid PDF invoices are created.
- [Reading an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-document) explains the document reader that is used after extracting the embedded invoice.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) explains how to validate extracted invoice content.
- [Class-InvoiceSuitePdfDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentReader) contains the generated method reference for the PDF reader.
