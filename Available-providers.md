<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [How provider selection works](#how-provider-selection-works)
- [Available providers](#available-providers)
  - [Factur-X / ZUGFeRD providers](#factur-x--zugferd-providers)
  - [XRechnung providers](#xrechnung-providers)
  - [Peppol BIS Billing 3.0 providers](#peppol-bis-billing-30-providers)
  - [FatturaPA provider](#fatturapa-provider)
- [Choosing the right provider](#choosing-the-right-provider)
- [Related examples](#related-examples)

# Overview

InvoiceSuite is built around a provider-based architecture. Each provider represents one concrete invoice format, profile, syntax family, or document type.

When you create a document, you choose the provider explicitly. When you read a document, InvoiceSuite usually detects the provider automatically from the serialized invoice content.

The provider unique ID is therefore one of the most important practical identifiers in the library.

# How provider selection works

For creation, the provider is selected by unique ID:

```php
use horstoeko\invoicesuite\InvoiceSuiteBuiltInProviders;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId(
    InvoiceSuiteBuiltInProviders::ZFFX_COMFORT
);
```

A string value also works:

```php
$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

Using `InvoiceSuiteBuiltInProviders` is usually easier to maintain because typos in provider IDs become more visible in code.

For reading, the usual entry point is provider detection:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');
```

InvoiceSuite then asks the registered providers whether they can handle the content.

# Available providers

The bundled providers are grouped into these families:

- Factur-X / ZUGFeRD
- XRechnung
- Peppol BIS Billing 3.0
- FatturaPA

## Factur-X / ZUGFeRD providers

These providers use CII syntax and represent the common Factur-X / ZUGFeRD profile levels.

| Constant | Provider unique ID | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `InvoiceSuiteBuiltInProviders::ZFFX_MINIMUM` | `zffxminimum` | CII | MINIMUM | Entry-level profile for simple invoice scenarios |
| `InvoiceSuiteBuiltInProviders::ZFFX_BASIC_WL` | `zffxbasicwl` | CII | BASIC WL | Basic profile variant with limited data model |
| `InvoiceSuiteBuiltInProviders::ZFFX_BASIC` | `zffxbasic` | CII | BASIC | Broader profile than BASIC WL |
| `InvoiceSuiteBuiltInProviders::ZFFX_COMFORT` | `zffxcomfort` | CII | COMFORT / EN 16931 | Common practical profile for many business scenarios |
| `InvoiceSuiteBuiltInProviders::ZFFX_EXTENDED` | `zffxextended` | CII | EXTENDED | Most feature-rich profile in this family |

Use these providers when you need Factur-X / ZUGFeRD XML or a Factur-X / ZUGFeRD hybrid PDF.

## XRechnung providers

XRechnung is represented in CII and UBL syntax. This distinction matters because the root document model and the technical implementation path are different.

| Constant | Provider unique ID | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `InvoiceSuiteBuiltInProviders::XRECHNUNG_CII` | `xrechnungcii` | CII | Invoice | XRechnung represented in CII syntax |
| `InvoiceSuiteBuiltInProviders::XRECHNUNG_UBL_INVOICE` | `xrechnungublinvoice` | UBL | Invoice | UBL-based XRechnung invoice |
| `InvoiceSuiteBuiltInProviders::XRECHNUNG_UBL_CREDIT_NOTE` | `xrechnungublcreditnote` | UBL | Credit note | UBL-based XRechnung credit note |

Use `xrechnungcii` when you need CII. Use one of the UBL providers when your target process explicitly expects UBL Invoice or UBL CreditNote.

## Peppol BIS Billing 3.0 providers

These providers use UBL syntax and target Peppol BIS Billing 3.0 documents directly.

| Constant | Provider unique ID | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `InvoiceSuiteBuiltInProviders::PEPPOL_30_INVOICE` | `peppol30invoice` | UBL | Invoice | Peppol BIS Billing 3.0 invoice |
| `InvoiceSuiteBuiltInProviders::PEPPOL_30_CREDIT_NOTE` | `peppol30creditnote` | UBL | Credit note | Peppol BIS Billing 3.0 credit note |

Use these providers when the target process is Peppol BIS Billing 3.0 rather than XRechnung.

## FatturaPA provider

The bundled FatturaPA provider is represented by this unique ID:

| Constant | Provider unique ID | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `InvoiceSuiteBuiltInProviders::FATTURA_PA` | `fatturapa` | FatturaPA XML | Invoice | Italian FatturaPA provider |

This provider has its own XML structure and should not be treated as a ZUGFeRD, XRechnung, or Peppol variant.

# Choosing the right provider

A good selection process is:

1. Identify the business format: Factur-X / ZUGFeRD, XRechnung, Peppol, or FatturaPA.
2. Identify the syntax family if the format has more than one technical representation, especially CII vs. UBL.
3. Identify the document type, for example invoice vs. credit note.
4. Select the matching provider unique ID or `InvoiceSuiteBuiltInProviders` constant.

Practical shortcuts:

- choose `zffx...` for Factur-X / ZUGFeRD
- choose `xrechnung...` for XRechnung
- choose `peppol30...` for Peppol BIS Billing 3.0
- choose `fatturapa` for FatturaPA

If you need a hybrid PDF invoice, also check whether the provider supports PDF integration. That is covered on the [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) page.

# Related examples

The following examples show provider selection in practice:

- [`01_BuildInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/01_BuildInvoice.php) for Factur-X / ZUGFeRD COMFORT
- [`11_BuildXRechnungCiiInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/11_BuildXRechnungCiiInvoice.php) for XRechnung CII
- [`12_BuildXRechnungUblInvoice.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/12_BuildXRechnungUblInvoice.php) for XRechnung UBL Invoice
- [`13_BuildXRechnungUblCreditNote.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/13_BuildXRechnungUblCreditNote.php) for XRechnung UBL CreditNote
- [`16_ListProviders.php`](https://github.com/horstoeko/invoicesuite/blob/master/examples/16_ListProviders.php) for listing the registered providers and selected capabilities
