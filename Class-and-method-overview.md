# Table of Contents

- [Table of Contents](#table-of-contents)
- [Overview](#overview)

# Overview

This page provides the class and method reference for `and-method-overview`.
It is intended as a compact API reference for the currently documented class information.

<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Main entry points](#main-entry-points)
- [PDF processing](#pdf-processing)
- [Provider classes](#provider-classes)
  - [ZUGFeRD / Factur-X providers](#zugferd--factur-x-providers)
  - [XRechnung providers](#xrechnung-providers)
  - [Peppol BIS Billing 3.0 providers](#peppol-bis-billing-30-providers)
  - [FatturaPA provider](#fatturapa-provider)
- [Builder and reader classes](#builder-and-reader-classes)
  - [Shared builder and reader classes](#shared-builder-and-reader-classes)
  - [ZUGFeRD / Factur-X builders and readers](#zugferd--factur-x-builders-and-readers)
  - [XRechnung builders and readers](#xrechnung-builders-and-readers)
  - [Peppol BIS Billing 3.0 builders and readers](#peppol-bis-billing-30-builders-and-readers)
  - [FatturaPA builder and reader](#fatturapa-builder-and-reader)
  - [Additional generated class pages](#additional-generated-class-pages)

# Overview

This page provides a structured navigation overview of the available class reference pages in the InvoiceSuite wiki.

It is intended as a quick index for readers who already know the main workflows and want to jump directly to a specific class. The list is grouped by responsibility and by format family so that related classes can be found more easily.

# Main entry points

These are the most important public entry classes for day-to-day work with InvoiceSuite:

- [InvoiceSuiteDocumentBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteDocumentBuilder)
- [InvoiceSuiteDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteDocumentReader)

# PDF processing

These classes are used when working with PDF documents that contain embedded invoice XML or when extracting invoice content from PDF files:

- [InvoiceSuitePdfDocumentBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentBuilder)
- [InvoiceSuitePdfDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentReader)
- [InvoiceSuitePdfExtractor](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfExtractor)

# Provider classes

Provider classes describe the supported invoice formats and profiles. They are the central format definition classes behind the builder and reader facades.

## ZUGFeRD / Factur-X providers

- [InvoiceSuiteZfFxMinimumProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxMinimumProvider)
- [InvoiceSuiteZfFxBasicProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicProvider)
- [InvoiceSuiteZfFxBasicWlProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicWlProvider)
- [InvoiceSuiteZfFxComfortProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxComfortProvider)
- [InvoiceSuiteZfFxExtendedProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedProvider)

## XRechnung providers

- [InvoiceSuiteXRechnungCIIInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungCIIInvoiceProvider)
- [InvoiceSuiteXRechnungUBLInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLInvoiceProvider)
- [InvoiceSuiteXRechnungUBLCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLCreditNoteProvider)

## Peppol BIS Billing 3.0 providers

- [InvoiceSuitePeppol30InvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30InvoiceProvider)
- [InvoiceSuitePeppol30CreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CreditNoteProvider)

## FatturaPA provider

- [InvoiceSuiteFatturaPaProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProvider)

# Builder and reader classes

The following class pages document the format-specific builders and readers that sit behind the generic document builder and document reader APIs.

## Shared builder and reader classes

These classes are shared across more than one profile or act as a common implementation layer:

- [InvoiceSuiteZfFxProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxProviderBuilder)
- [InvoiceSuiteZfFxProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxProviderReader)

## ZUGFeRD / Factur-X builders and readers

- [InvoiceSuiteZfFxMinimumProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxMinimumProviderBuilder)
- [InvoiceSuiteZfFxMinimumProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxMinimumProviderReader)
- [InvoiceSuiteZfFxBasicProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicProviderBuilder)
- [InvoiceSuiteZfFxBasicProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicProviderReader)
- [InvoiceSuiteZfFxBasicWlProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicWlProviderBuilder)
- [InvoiceSuiteZfFxBasicWlProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicWlProviderReader)
- [InvoiceSuiteZfFxComfortProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxComfortProviderBuilder)
- [InvoiceSuiteZfFxComfortProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxComfortProviderReader)
- [InvoiceSuiteZfFxExtendedProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedProviderBuilder)
- [InvoiceSuiteZfFxExtendedProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedProviderReader)

## XRechnung builders and readers

- [InvoiceSuiteXRechnungCIIInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungCIIInvoiceProviderBuilder)
- [InvoiceSuiteXRechnungCIIInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungCIIInvoiceProviderReader)
- [InvoiceSuiteXRechnungUBLInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLInvoiceProviderBuilder)
- [InvoiceSuiteXRechnungUBLInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLInvoiceProviderReader)
- [InvoiceSuiteXRechnungUBLCreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLCreditNoteProviderBuilder)
- [InvoiceSuiteXRechnungUBLCreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLCreditNoteProviderReader)

## Peppol BIS Billing 3.0 builders and readers

- [InvoiceSuitePeppol30InvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30InvoiceProviderBuilder)
- [InvoiceSuitePeppol30InvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30InvoiceProviderReader)
- [InvoiceSuitePeppol30CreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CreditNoteProviderBuilder)
- [InvoiceSuitePeppol30CreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CreditNoteProviderReader)

## FatturaPA builder and reader

- [InvoiceSuiteFatturaPaProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProviderBuilder)
- [InvoiceSuiteFatturaPaProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProviderReader)

## Additional generated class pages

The wiki currently also contains a few additional generated class pages that can be useful as technical reference pages:

- [InvoiceSuiteUblInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteUblInvoiceProviderBuilder)
- [InvoiceSuiteUblInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteUblInvoiceProviderReader)
