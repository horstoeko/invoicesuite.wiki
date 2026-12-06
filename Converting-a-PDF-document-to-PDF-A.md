<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Converting a PDF file](#converting-a-pdf-file)
- [Converting PDF content](#converting-pdf-content)
- [Configuring metadata](#configuring-metadata)
- [Choosing a conformance level](#choosing-a-conformance-level)
- [Transparency groups for imported pages](#transparency-groups-for-imported-pages)
- [Static file conversion](#static-file-conversion)
- [Legacy support](#legacy-support)
- [Output and limitations](#output-and-limitations)
- [Error handling](#error-handling)
- [Validating the result](#validating-the-result)
- [Related documentation](#related-documentation)

# Overview

`InvoiceSuitePdfAConverter` converts an existing PDF into a standalone **PDF/A-3 candidate without embedding invoice XML**.

This is useful for preparing a supporting PDF before attaching it to an electronic invoice, or for processing PDF documents independently of invoice generation. No invoice builder, invoice reader or format provider is required.

The converter imports the source pages with FPDI, writes PDF 1.7, adds XMP metadata and uses the existing InvoiceSuite PDF writer to include an ICC output intent. The default conformance declaration is **PDF/A-3b**.

The result must be validated independently. A completed conversion or a PDF/A declaration in the metadata does not establish that the document satisfies all requirements of the selected level.

If you want to embed a machine-readable invoice into a PDF, use [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document).

# Converting a PDF file

The examples assume that Composer's `vendor/autoload.php` has already been loaded.

Use `createFromPdfFile()` when the source document is stored on disk:

```php
use horstoeko\invoicesuite\pdfs\convert\InvoiceSuitePdfAConverter;

$pdfConverter = InvoiceSuitePdfAConverter::createFromPdfFile(__DIR__ . '/document.pdf');

$pdfConverter
    ->setTitle('Supporting document')
    ->setAuthor('Supplier Ltd.')
    ->setCreatorTool('My ERP System')
    ->generatePdfDocumentAndSaveToFile(__DIR__ . '/document-pdfa.pdf');
```

This uses `InvoiceSuitePdfAConformanceLevel::BASIC`, the default setting. The generated document contains no invoice XML attachment.

# Converting PDF content

Use `createFromPdfContent()` when the application already has the raw PDF bytes, for example from an upload, a storage service or an API response.

```php
use horstoeko\invoicesuite\pdfs\convert\InvoiceSuitePdfAConverter;

$sourcePdfContent = file_get_contents(__DIR__ . '/document.pdf');

if (false === $sourcePdfContent) {
    throw new RuntimeException('Unable to read the source PDF');
}

$pdfConverter = InvoiceSuitePdfAConverter::createFromPdfContent($sourcePdfContent);

$pdfAContent = $pdfConverter
    ->setTitle('Supporting document')
    ->setAuthor('Supplier Ltd.')
    ->setCreatorTool('My ERP System')
    ->generatePdfDocumentAndGetContent();
```

`$pdfAContent` is a string containing the generated PDF bytes. The application can return it in a response or pass it to its own storage layer.

# Configuring metadata

The converter provides these metadata methods:

| Setting | Fluent setter | Getter | Default |
| --- | --- | --- | --- |
| Document title | `setTitle(string $title)` | `getTitle(): string` | `''` |
| Document author | `setAuthor(string $author)` | `getAuthor(): string` | `''` |
| Creator tool | `setCreatorTool(string $creatorTool)` | `getCreatorTool(): string` | `''` |

The setters return the same converter instance. Configure them before calling an output method.

The title and author are written to the PDF information dictionary and corresponding XMP metadata. `getCreatorTool()` returns the configured application string. During generation, the converter builds a creator value containing `InvoiceSuite PHP library v<installed version> by HorstOeko`. A non-empty application string is prepended with ` / `, for example `My ERP System / InvoiceSuite PHP library v<installed version> by HorstOeko`. The same generated creator value is used in the PDF information dictionary and XMP `CreatorTool`.

The source PDF's title, author and creator are not copied automatically.

# Choosing a conformance level

Use the existing `InvoiceSuitePdfAConformanceLevel` enum to select the conformance declaration:

| Enum case | XMP conformance value | Declared PDF/A level |
| --- | --- | --- |
| `InvoiceSuitePdfAConformanceLevel::ACCESSIBLE` | `A` | PDF/A-3a |
| `InvoiceSuitePdfAConformanceLevel::BASIC` | `B` | PDF/A-3b; default |
| `InvoiceSuitePdfAConformanceLevel::UNICODE` | `U` | PDF/A-3u |

For example, to select the Unicode level:

```php
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel;

$pdfConverter->setPdfAConformanceLevel(InvoiceSuitePdfAConformanceLevel::UNICODE);

$conformanceLevel = $pdfConverter->getPdfAConformanceLevel();
// $conformanceLevel is InvoiceSuitePdfAConformanceLevel::UNICODE.
// $conformanceLevel->value is 'U'.

$pdfConverter->generatePdfDocumentAndSaveToFile(__DIR__ . '/document-pdfa-unicode.pdf');
```

`setPdfAConformanceLevel()` is fluent. `getPdfAConformanceLevel()` returns the enum case, not a string.

The selected value controls `pdfaid:conformance` in the XMP metadata. The PDF/A part remains `3`. Selecting `ACCESSIBLE` or `UNICODE` does not perform an accessibility or Unicode audit of the source document and does not replace PDF/A validation.

# Transparency groups for imported pages

Imported pages use transparency groups by default. The fluent setter and getter are:

```php
$pdfConverter->setImportPagesAsTransparencyGroup(false);
$usesTransparencyGroups = $pdfConverter->getImportPagesAsTransparencyGroup();
```

The default is `true`. This setting is passed to FPDI page import; it does not repair transparency in the source PDF or establish PDF/A conformance. Select it for the source documents you process and validate the resulting PDF independently.

# Static file conversion

For a single file-to-file operation, use `convertPdfFile()`:

```php
use horstoeko\invoicesuite\pdfs\convert\InvoiceSuitePdfAConverter;
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel;

InvoiceSuitePdfAConverter::convertPdfFile(
    __DIR__ . '/document.pdf',
    __DIR__ . '/document-pdfa.pdf',
    'Supporting document',
    'Supplier Ltd.',
    'My ERP System',
    InvoiceSuitePdfAConformanceLevel::BASIC,
    true
);
```

The parameters are:

| Position | Parameter | Type | Required / default |
| --- | --- | --- | --- |
| 1 | `$sourcePdfFilename` | `string` | Required |
| 2 | `$destinationPdfFilename` | `string` | Required |
| 3 | `$title` | `string` | Required |
| 4 | `$author` | `string` | Required |
| 5 | `$creatorTool` | `string` | Optional; `''` |
| 6 | `$pdfAConformanceLevel` | `InvoiceSuitePdfAConformanceLevel` | Optional; `InvoiceSuitePdfAConformanceLevel::BASIC` |
| 7 | `$importPagesAsTransparencyGroup` | `bool` | Optional; `true` |

The optional conformance parameter follows `$creatorTool`; the transparency-group flag follows the conformance parameter. Existing calls that omit these options use `BASIC` and `true`.

`convertPdfFile()` writes the destination file and returns `void`.

# Legacy support

The compatibility layer provides `horstoeko\zugferd\ZugferdPdfAConverter`. It inherits the native converter's factory, metadata, conformance, transparency-group and output methods, including all seven parameters of the static `convertPdfFile()` method.

```php
use horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel;
use horstoeko\zugferd\ZugferdPdfAConverter;

$pdfConverter = ZugferdPdfAConverter::createFromPdfFile(__DIR__ . '/document.pdf');

$pdfConverter
    ->setTitle('Supporting document')
    ->setAuthor('Supplier Ltd.')
    ->setCreatorTool('My ERP System')
    ->setPdfAConformanceLevel(InvoiceSuitePdfAConformanceLevel::BASIC)
    ->setImportPagesAsTransparencyGroup(true)
    ->generatePdfDocumentAndSaveToFile(__DIR__ . '/document-pdfa-legacy.pdf');
```

The legacy factories return a `ZugferdPdfAConverter` instance. The conformance setting uses the same native enum shown above.

# Output and limitations

| Output method | Result |
| --- | --- |
| `generatePdfDocumentAndGetContent()` | Returns the generated PDF as a string. |
| `generatePdfDocumentAndSaveToFile(string $destinationPdfFilename)` | Writes the PDF and returns the same converter instance. |

Each output call generates a new PDF from the stored source content and the current configuration.

Use different source and destination filenames. The destination directory must exist and be writable. Writing to an existing destination overwrites that file.

The converter imports page content into a new document:

- Existing embedded files, including invoice XML, are not transferred to the output document.
- Original document metadata is replaced with the converter's configured metadata.
- Interactive content and document structures such as form fields, annotations, bookmarks and layers are not preserved by this converter.
- Some PDFs, including encrypted documents or files using compressed cross-reference or object streams, require parser capabilities beyond the bundled open-source FPDI parser.

See the [FPDI limitations](https://manuals.setasign.com/fpdi-manual/v2/limitations/) for details about page import and parser support.

# Error handling

The factories read or store the input. PDF parsing and page import take place when an output method is called.

Relevant errors include:

| Exception | Typical cause |
| --- | --- |
| `InvoiceSuiteFileNotFoundException` | The source file is missing or fails the initial readable-file check. |
| `InvoiceSuiteFileNotReadableException` | Reading the source content fails after that check. |
| `setasign\Fpdi\PdfParser\PdfParserException` or `setasign\Fpdi\PdfReader\PdfReaderException` | The source PDF cannot be parsed or imported. |
| `RuntimeException` | The required XMP metadata template cannot be loaded or is invalid. |

The two InvoiceSuite file exceptions are in the `horstoeko\invoicesuite\exceptions` namespace. File output can also raise an exception from the underlying PDF writer, for example when the destination cannot be written. Handle conversion and output errors at the application's processing boundary.

# Validating the result

Validate the generated PDF with an independent PDF/A validator such as [veraPDF](https://docs.verapdf.org/cli/validation/).

For the default `BASIC` setting, select the PDF/A-3b validation profile:

```bash
verapdf --format text --flavour 3b document-pdfa.pdf
```

For a document generated with `UNICODE`, select PDF/A-3u:

```bash
verapdf --format text --flavour 3u document-pdfa-unicode.pdf
```

Use `3a` for `ACCESSIBLE`. Inspect the validation report to determine whether the generated document satisfies the selected profile.

The invoice XML validators described in [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) validate structured invoice content. They do not establish PDF/A conformance of the PDF itself.

The complete converter API is listed in [InvoiceSuitePdfAConverter](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfAConverter).

# Related documentation

- [Repository example: `19_ConvertPdfToPdfA.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/19_ConvertPdfToPdfA.php)
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document)
- [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document)
- [Legacy support](https://github.com/horstoeko/invoicesuite/wiki/Legacy-support)
- [Installation](https://github.com/horstoeko/invoicesuite/wiki/Installation)
