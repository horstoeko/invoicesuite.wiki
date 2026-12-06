<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Which example should you start with](#which-example-should-you-start-with)
- [How to run the examples](#how-to-run-the-examples)
- [Example index](#example-index)
- [Generated and local working files](#generated-and-local-working-files)
- [Related documentation](#related-documentation)

# Overview

The `examples` directory contains small, executable PHP scripts that show the most common InvoiceSuite workflows.

The examples are intentionally focused on real entry points of the library:

- `InvoiceSuiteDocumentBuilder` for creating structured electronic invoice documents
- `InvoiceSuiteDocumentReader` for reading structured electronic invoice documents
- `InvoiceSuitePdfDocumentBuilder` for creating hybrid PDF invoices with an embedded invoice document
- `InvoiceSuitePdfDocumentReader` for reading hybrid PDF invoices and their attachments
- `InvoiceSuiteVisualizer` for rendering invoice data as HTML or PDF
- `InvoiceSuiteXsdDocumentValidator`, `InvoiceSuiteKositDocumentValidator`, and `InvoiceSuiteDocuflairDocumentValidator` for validation
- `InvoiceSuiteSettings` for global serialization and formatting settings
- `InvoiceSuitePdfAConverter` for standalone PDF/A-3 candidate generation

Several examples reuse source files from `tests/assets`. This keeps the scripts compact and makes it easier to focus on the API that is being demonstrated.

# Which example should you start with

A practical learning order is:

1. Start with [`01_BuildInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/01_BuildInvoice.php) to see basic invoice document generation. This example writes XML because it uses a Factur-X / ZUGFeRD provider.
2. Continue with [`02_ReadInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/02_ReadInvoice.php) to understand the reader API.
3. Look at [`03_BuildPdfInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/03_BuildPdfInvoice.php) if you need hybrid PDF invoices.
4. Use [`07_ValidationXsd.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationXsd.php), the KoSIT examples, or the Docuflair example when validation becomes relevant. [`07_ValidationComposite.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationComposite.php) demonstrates the coordinator and per-validator configuration.
5. Use [`16_ListProviders.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/16_ListProviders.php) when you want to understand the available providers and their capabilities.

The examples with higher numbers are not necessarily more advanced in every detail. They are grouped roughly by workflow: build, read, PDF, visualization, validation, conversion, provider selection, and settings.

# How to run the examples

Run the examples from a checked-out InvoiceSuite project with Composer dependencies installed:

```bash
php examples/01_BuildInvoice.php
php examples/02_ReadInvoice.php
php examples/03_BuildPdfInvoice.php
```

Some examples depend on output from another example or on local files in `tests/assets`. `04_ReadPdfInvoice.php` reads `examples/04_Invoice.pdf`; copy the generated `03_Invoice.pdf` to that filename before running it, or adjust its input path.

`01_BuildInvoiceFromDTO.php` also calls the validation helper after writing its XML. The remote KoSIT host and port are hard-coded in `00_ExampleHelpers.php`. Adjust that helper for your environment or omit the validation call if you only want to generate the file.

Typical sequence:

```bash
php examples/01_BuildInvoice.php
php examples/02_ReadInvoice.php
php examples/03_BuildPdfInvoice.php
php examples/05_Visualizer.php
php examples/07_ValidationXsd.php
```

A few examples require additional runtime capabilities:

- XML-based examples and validation examples require the PHP DOM/libxml extension.
- PDF-related examples require the dependencies used by the PDF builder, reader, or visualizer.
- Local KoSIT validation requires Java and downloads the KoSIT validator artifacts into the configured base directory.
- Remote KoSIT validation requires a running KoSIT validator service.
- Docuflair validation requires the PHP cURL extension, a personal API key, and access to the configured remote service.

# Example index

| Example | Purpose | Main output / result |
| --- | --- | --- |
| [`00_ExampleHelpers.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/00_ExampleHelpers.php) | Shared helper functions used by other example files. This file is not meant as a standalone workflow example. | Console output helpers and shared rendering/validation helper functions. |
| [`01_BuildInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/01_BuildInvoice.php) | Creates a Factur-X / ZUGFeRD COMFORT invoice by calling the builder methods directly. | `examples/01_SimpleInvoice.xml` |
| [`01_BuildInvoiceFromDTO.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/01_BuildInvoiceFromDTO.php) | Creates a Factur-X / ZUGFeRD COMFORT invoice from a DTO graph. | `examples/01_SimpleInvoice_2.xml` |
| [`02_ReadInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/02_ReadInvoice.php) | Reads an existing structured invoice document with `InvoiceSuiteDocumentReader`. The bundled input file is XML. | Console output with the read invoice data. |
| [`03_BuildPdfInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/03_BuildPdfInvoice.php) | Creates a hybrid PDF invoice by embedding an electronic invoice document into an existing PDF file. | `examples/03_Invoice.pdf` |
| [`04_ReadPdfInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/04_ReadPdfInvoice.php) | Reads a hybrid PDF invoice and accesses the embedded electronic invoice document through the reader API. | Console output with the invoice data read from the embedded invoice document. |
| [`05_Visualizer.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/05_Visualizer.php) | Renders an electronic invoice document with the built-in default visualizer template. | `examples/05_Invoice.html`, `examples/05_Invoice.pdf` |
| [`07_ValidationXsd.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationXsd.php) | Validates an electronic invoice XML document against the XSD schema configured by the detected provider. | Console output with provider, XSD file, status, and validation messages. |
| [`07_ValidationComposite.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationComposite.php) | Demonstrates composite validation, per-validator options and disabling external validators in the default configuration. | Console output with combined validation status and message bag entries. |
| [`07_ValidationDocuflair.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationDocuflair.php) | Validates an electronic invoice XML document through the external Docuflair validation service. | Console output with validation status and message bag entries. |
| [`07_ValidationKosit_Local.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationKosit_Local.php) | Validates an electronic invoice XML document with the KoSIT validator in local mode. | Console output with KoSIT validation result and message bag entries. |
| [`07_ValidationKosit_Remote.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/07_ValidationKosit_Remote.php) | Validates an electronic invoice XML document through a KoSIT validator running in remote daemon mode. | Console output with remote URL, validation result, and message bag entries. |
| [`08_ReadPdfInvoiceAttachments.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/08_ReadPdfInvoiceAttachments.php) | Reads the embedded invoice document attachment and additional attachments from a hybrid PDF invoice. | `examples/08_factur-x.xml`, `examples/08_Attachment_*.*` |
| [`09_ReadModifyBuildInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/09_ReadModifyBuildInvoice.php) | Reads an invoice document, copies it to a builder, changes selected values, and writes it again. The bundled example uses XML. | `examples/09_ModifiedInvoice.xml` |
| [`10_BuildAndReadInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/10_BuildAndReadInvoice.php) | Builds an invoice and immediately reads the generated content again through `copyToReader()`. | `examples/10_BuiltInvoice.xml` and console output from the generated reader. |
| [`11_BuildXRechnungCiiInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/11_BuildXRechnungCiiInvoice.php) | Creates an XRechnung invoice in CII syntax by selecting the XRechnung CII provider explicitly. | `examples/11_XRechnungCiiInvoice.xml` |
| [`12_BuildXRechnungUblInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/12_BuildXRechnungUblInvoice.php) | Creates an XRechnung invoice in UBL Invoice syntax by selecting the UBL invoice provider explicitly. | `examples/12_XRechnungUblInvoice.xml` |
| [`13_BuildXRechnungUblCreditNote.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/13_BuildXRechnungUblCreditNote.php) | Creates an XRechnung credit note in UBL CreditNote syntax by selecting the UBL credit note provider explicitly. | `examples/13_XRechnungUblCreditNote.xml` |
| [`14_BuildPdfInvoiceWithAttachments.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/14_BuildPdfInvoiceWithAttachments.php) | Creates a hybrid PDF invoice and embeds additional supporting documents. | `examples/14_InvoiceWithAttachments.pdf` |
| [`15_VisualizerCustomTemplate.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/15_VisualizerCustomTemplate.php) | Renders an invoice with a small custom visualizer template file. | `examples/15_CustomTemplate.tmpl`, `examples/15_CustomTemplateInvoice.html`, `examples/15_CustomTemplateInvoice.pdf` |
| [`16_ListProviders.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/16_ListProviders.php) | Lists the registered document format providers and selected provider capabilities. | Console output with provider IDs, descriptions, PDF support, and XSD support. |
| [`17_Settings.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/17_Settings.php) | Configures global `InvoiceSuiteSettings` before creating an invoice document. | `examples/17_SettingsInvoice.xml` and console output with active settings. |
| [`18_BuildVisualizedPdfInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/18_BuildVisualizedPdfInvoice.php) | Builds an electronic invoice document, renders it as a visual PDF, and embeds the structured invoice document into that PDF. | `examples/18_Invoice.xml`, `examples/18_VisualInvoice.pdf`, `examples/18_HybridInvoice.pdf`, and console output |
| [`19_ConvertPdfToPdfA.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/19_ConvertPdfToPdfA.php) | Converts a sample PDF into a standalone PDF/A-3b candidate without embedding invoice XML. Validate the output independently. | `examples/19_ConvertedPdfA.pdf` |
| [`20_BuildAustrianPeppol.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/20_BuildAustrianPeppol.php) | Builds Austrian public-sector examples using the standard Peppol BIS Billing providers and Austrian order, supplier and receiver references. | `examples/20_AustrianPeppolInvoice.xml`, `examples/20_AustrianPeppolCreditNote.xml` |
| [`21_BuildAustrianCiusUbl.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/21_BuildAustrianCiusUbl.php) | Builds an invoice and credit note with the CIUS-AT-GOV UBL providers. | `examples/21_AustrianCiusUblInvoice.xml`, `examples/21_AustrianCiusUblCreditNote.xml` |

# Generated and local working files

The examples can create temporary result files inside the `examples` directory. These files are not source files and should normally not be committed.

Common generated or local working files include:

- `01_SimpleInvoice.xml`
- `01_SimpleInvoice_2.xml`
- `03_Invoice.pdf`
- `04_Invoice.pdf`
- `05_Invoice.html`
- `05_Invoice.pdf`
- `08_factur-x.xml`
- `08_Attachment_*.*`
- `09_ModifiedInvoice.xml`
- `10_BuiltInvoice.xml`
- `11_XRechnungCiiInvoice.xml`
- `12_XRechnungUblInvoice.xml`
- `13_XRechnungUblCreditNote.xml`
- `14_InvoiceWithAttachments.pdf`
- `15_CustomTemplate.tmpl`
- `15_CustomTemplateInvoice.html`
- `15_CustomTemplateInvoice.pdf`
- `17_SettingsInvoice.xml`
- `18_Invoice.xml`
- `18_VisualInvoice.pdf`
- `18_HybridInvoice.pdf`
- `19_ConvertedPdfA.pdf`
- `20_AustrianPeppolInvoice.xml`
- `20_AustrianPeppolCreditNote.xml`
- `21_AustrianCiusUblInvoice.xml`
- `21_AustrianCiusUblCreditNote.xml`

# Related documentation

For more detailed explanations of the concepts used in the examples, see these wiki pages:

- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document)
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document)
- [Reading an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-document)
- [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document)
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation)
- [Visualization](https://github.com/horstoeko/invoicesuite/wiki/Visualization)
- [Configuration](https://github.com/horstoeko/invoicesuite/wiki/Configuration)
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers)
- [Converting a PDF document to PDF/A](https://github.com/horstoeko/invoicesuite/wiki/Converting-a-PDF-document-to-PDF-A)
