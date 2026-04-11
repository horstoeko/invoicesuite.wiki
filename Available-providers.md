# Table of Contents

<!-- omit in toc -->
## Table of contents

- [Overview](#overview)
- [Available providers](#available-providers)
- [Factur-X / ZUGFeRD providers](#factur-x--zugferd-providers)
- [XRechnung providers](#xrechnung-providers)
- [Peppol BIS Billing 3.0 providers](#peppol-bis-billing-30-providers)
- [FatturaPA provider](#fatturapa-provider)
- [How to use a provider](#how-to-use-a-provider)
- [Choosing the right provider](#choosing-the-right-provider)

# Overview

InvoiceSuite is built around a provider-based architecture. Each provider represents one concrete invoice format, profile, or document type and acts as the technical entry point for creating and reading documents in that format.

This page provides a compact overview of the providers that are currently available in the library. It is intended as a practical lookup page when you need to answer questions such as:

- Which provider unique IDs are currently available?
- Which provider should I use for Factur-X / ZUGFeRD?
- Which provider should I use for XRechnung?
- Which providers support invoices and which support credit notes?

In day-to-day usage, the provider unique ID is especially important when creating a document with `InvoiceSuiteDocumentBuilder::createByProviderUniqueId(...)`.

# Available providers

The currently available providers are grouped into four families:

- Factur-X / ZUGFeRD
- XRechnung
- Peppol BIS Billing 3.0
- FatturaPA

The following sections list the available provider unique IDs and briefly explain their intended use.

# Factur-X / ZUGFeRD providers

These providers are used for the Factur-X / ZUGFeRD family and mainly represent different profile levels.

| Provider unique ID | Family | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `zffxminimum` | Factur-X / ZUGFeRD | CII | MINIMUM | Entry-level profile for simple invoice scenarios |
| `zffxbasicwl` | Factur-X / ZUGFeRD | CII | BASIC WL | Basic profile variant with limited data model |
| `zffxbasic` | Factur-X / ZUGFeRD | CII | BASIC | Broader profile than BASIC WL |
| `zffxcomfort` | Factur-X / ZUGFeRD | CII | COMFORT | Common practical profile for many business scenarios |
| `zffxextended` | Factur-X / ZUGFeRD | CII | EXTENDED | Most feature-rich profile in this family |

These providers are typically the right choice when you want to generate or read a Factur-X / ZUGFeRD document and you already know which profile level is required.

# XRechnung providers

XRechnung is represented in two technical syntax families in InvoiceSuite:

- CII-based XRechnung
- UBL-based XRechnung

| Provider unique ID | Family | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `xrechnungcii` | XRechnung | CII | Invoice | XRechnung represented in CII syntax |
| `xrechnungublinvoice` | XRechnung | UBL | Invoice | UBL-based XRechnung invoice |
| `xrechnungublcreditnote` | XRechnung | UBL | Credit note | UBL-based XRechnung credit note |

This distinction is important because “XRechnung” is not handled as one single technical format in the library. Instead, InvoiceSuite reflects the underlying syntax family explicitly.

If you need a CII-style XRechnung document, use `xrechnungcii`. If you need a UBL-style XRechnung document, use one of the UBL-based providers.

# Peppol BIS Billing 3.0 providers

These providers are used for Peppol BIS Billing 3.0 in UBL syntax.

| Provider unique ID | Family | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `peppol30invoice` | Peppol BIS Billing 3.0 | UBL | Invoice | Standard Peppol BIS Billing 3.0 invoice |
| `peppol30creditnote` | Peppol BIS Billing 3.0 | UBL | Credit note | Standard Peppol BIS Billing 3.0 credit note |

These are the right providers when you want to work with Peppol BIS Billing 3.0 documents directly.

# FatturaPA provider

InvoiceSuite also contains a dedicated provider for the Italian FatturaPA format.

| Provider unique ID | Family | Syntax | Profile / document type | Notes |
|:--|:--|:--|:--|:--|
| `fatturapa` | FatturaPA | FatturaPA XML | Invoice | Dedicated implementation for the Italian FatturaPA format |

This provider is separate from the Factur-X / ZUGFeRD, XRechnung, and Peppol families because it follows its own format model and serialization path.

# How to use a provider

When you create a document, you select the provider explicitly by its unique ID.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

Further examples:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$zugferdBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
$xrechnungBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
$peppolBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
$fatturaPaBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('fatturapa');
```

When reading a document with `InvoiceSuiteDocumentReader`, provider selection is normally automatic. In that case, the library identifies the matching provider based on the serialized input.

# Choosing the right provider

A good rule of thumb is:

- choose `zffx...` when you need Factur-X / ZUGFeRD
- choose `xrechnung...` when you need XRechnung
- choose `peppol30...` when you need Peppol BIS Billing 3.0
- choose `fatturapa` when you need FatturaPA

Within one family, the provider name usually tells you whether you are dealing with:

- a specific profile level, such as `minimum`, `basic`, `comfort`, or `extended`
- a specific syntax family, such as `cii` or `ubl`
- a specific business document type, such as `invoice` or `creditnote`

If you are unsure which provider to use, start by identifying the business format first, then the syntax family, and finally the target profile or document type.
