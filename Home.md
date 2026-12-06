<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Start here](#start-here)
- [Core concepts](#core-concepts)
- [Common workflows](#common-workflows)
- [Troubleshooting](#troubleshooting)
- [Reference pages](#reference-pages)
- [Advanced topics](#advanced-topics)

# Overview

InvoiceSuite is a PHP library for creating, reading, validating, visualizing, and processing electronic invoices. Its main focus is European invoice formats and real-world interoperability scenarios.

The library currently contains providers for these format families:

- **Factur-X / ZUGFeRD** in CII syntax
- **XRechnung** in CII and UBL syntax
- **Peppol BIS Billing 3.0** in UBL syntax
- **Peppol BIS Self-Billing 3.0** in UBL syntax
- **Peppol PINT-EU Billing** in UBL syntax
- **Dutch NLCIUS / SI-UBL 2.0** in UBL 2.1 syntax
- **Austrian CIUS-AT-GOV** in UBL 2.1 syntax
- **CTC-FR EXTENDED (AFNOR XP Z12-012)** in CII and UBL syntax
- **FatturaPA** as a bundled provider

At the structured document level, the provider API supports XML and JSON. All bundled providers currently use XML. Some specialized workflows are intentionally XML-focused, especially XSD, KoSIT, and Docuflair validation.

The central design idea is simple: application code works with a stable public API, while format-specific behavior is encapsulated behind providers, readers, and builders.

# Start here

If you are new to InvoiceSuite, the most useful reading order is:

1. [Installation](https://github.com/horstoeko/invoicesuite/wiki/Installation)
2. [Examples](https://github.com/horstoeko/invoicesuite/wiki/Examples)
3. [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers)
4. [Architecture](https://github.com/horstoeko/invoicesuite/wiki/Architecture)

This gives you a practical first result before going into the deeper provider architecture.

# Core concepts

InvoiceSuite is built around three central concepts:

- A **provider** describes one concrete format, profile, or document type.
- A **builder** creates invoice documents for a selected provider.
- A **reader** detects and reads existing invoice documents.

The most important entry points are:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');
```

The example filename is XML because all bundled providers currently use XML. The same document-reader entry point can also be used with a custom JSON-based provider when the selected or detected provider supports JSON.

For hybrid PDF invoices, the corresponding entry points are:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentBuilder;
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;
```

# Common workflows

Use these pages when you want to solve a concrete task:

- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document)
- [Reading an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-document)
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document)
- [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document)
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation)
- [Visualization](https://github.com/horstoeko/invoicesuite/wiki/Visualization)
- [Configuration](https://github.com/horstoeko/invoicesuite/wiki/Configuration)

# Troubleshooting

Use the [Troubleshooting](https://github.com/horstoeko/invoicesuite/wiki/Troubleshooting) page when provider detection, PDF embedding, PDF extraction, validation, configuration, or migration behaves differently than expected.

# Reference pages

Use these pages when you already know the workflow and need details:

- [Examples](https://github.com/horstoeko/invoicesuite/wiki/Examples)
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers)
- [Class and method overview](https://github.com/horstoeko/invoicesuite/wiki/Class-and-method-overview)
- [BT-Rules for ZUGFeRD/Factur-X/XRechnung](https://github.com/horstoeko/invoicesuite/wiki/BT-rule-overview)
- [Console commands](https://github.com/horstoeko/invoicesuite/wiki/Console-commands)

# Advanced topics

These pages are useful when you migrate existing code or extend InvoiceSuite itself:

- [Architecture](https://github.com/horstoeko/invoicesuite/wiki/Architecture)
- [Implementing a custom provider](https://github.com/horstoeko/invoicesuite/wiki/Implementing-a-custom-provider)
- [Legacy Support for horstoeko/zugferd](https://github.com/horstoeko/invoicesuite/wiki/Legacy-support)
