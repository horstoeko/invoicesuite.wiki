<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Start with these pages](#start-with-these-pages)
- [How to read generated class pages](#how-to-read-generated-class-pages)
- [Format provider classes](#format-provider-classes)
  - [Factur-X / ZUGFeRD providers](#factur-x--zugferd-providers)
  - [XRechnung providers](#xrechnung-providers)
  - [Peppol BIS Billing 3.0 providers](#peppol-bis-billing-30-providers)
  - [Peppol BIS Self-Billing 3.0 providers](#peppol-bis-self-billing-30-providers)
  - [Peppol PINT-EU Billing providers](#peppol-pint-eu-billing-providers)
  - [CTC-FR UBL providers](#ctc-fr-ubl-providers)
  - [Dutch NLCIUS providers](#dutch-nlcius-providers)
  - [Austrian CIUS-AT-GOV providers](#austrian-cius-at-gov-providers)
  - [FatturaPA provider](#fatturapa-provider)
- [Builder and reader classes](#builder-and-reader-classes)
  - [Shared implementation classes](#shared-implementation-classes)
  - [Factur-X / ZUGFeRD builders and readers](#factur-x--zugferd-builders-and-readers)
  - [XRechnung builders and readers](#xrechnung-builders-and-readers)
  - [Peppol BIS Billing 3.0 builders and readers](#peppol-bis-billing-30-builders-and-readers)
  - [Peppol BIS Self-Billing 3.0 builders and readers](#peppol-bis-self-billing-30-builders-and-readers)
  - [Peppol PINT-EU Billing builders and readers](#peppol-pint-eu-billing-builders-and-readers)
  - [CTC-FR UBL builders and readers](#ctc-fr-ubl-builders-and-readers)
  - [Dutch NLCIUS builders and readers](#dutch-nlcius-builders-and-readers)
  - [Austrian CIUS-AT-GOV builders and readers](#austrian-cius-at-gov-builders-and-readers)
  - [FatturaPA builders and readers](#fatturapa-builders-and-readers)
- [PDF-related classes](#pdf-related-classes)

# Overview

This page is a structured index of the class reference pages in the InvoiceSuite wiki.

For normal usage, start with the public entry points. The provider-specific pages are mainly useful when you want to understand how a format family is implemented internally or when you are implementing your own provider.

# Start with these pages

These are the most important public entry classes for day-to-day work:

- [InvoiceSuiteDocumentBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteDocumentBuilder)
- [InvoiceSuiteDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteDocumentReader)
- [InvoiceSuitePdfDocumentBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentBuilder)
- [InvoiceSuitePdfDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentReader)


# How to read generated class pages

The class reference pages describe method names, parameters, documented return types and summaries. An `&` before a parameter marks a reference: invoice getters write their output into the supplied variable and return the reader for fluent calls. Class names in generated signatures can be abbreviated; use the namespaces and imports from the corresponding source class when adapting a signature.

Some provider-specific builder and reader classes are intentionally thin adapter classes. If such a class page lists no own public methods, normal application code should still use the central `InvoiceSuiteDocumentBuilder` or `InvoiceSuiteDocumentReader` entry point and select the required provider by unique ID. The actual behavior is inherited from the shared implementation path for the corresponding syntax family.

The bundled provider IDs and constants are documented in [InvoiceSuiteBuiltInProviders](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteBuiltInProviders).

# Format provider classes

Provider classes describe supported invoice formats and profiles. They are the central format definition classes behind the builder and reader facades.

## Factur-X / ZUGFeRD providers

- [InvoiceSuiteZfFxMinimumProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxMinimumProvider)
- [InvoiceSuiteZfFxBasicWlProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicWlProvider)
- [InvoiceSuiteZfFxBasicProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicProvider)
- [InvoiceSuiteZfFxComfortProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxComfortProvider)
- [InvoiceSuiteZfFxExtendedProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedProvider)
- [InvoiceSuiteZfFxExtendedCtcFrProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedCtcFrProvider)

## XRechnung providers

- [InvoiceSuiteXRechnungCIIInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungCIIInvoiceProvider)
- [InvoiceSuiteXRechnungUBLInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLInvoiceProvider)
- [InvoiceSuiteXRechnungUBLCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLCreditNoteProvider)

## Peppol BIS Billing 3.0 providers

- [InvoiceSuitePeppol30InvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30InvoiceProvider)
- [InvoiceSuitePeppol30CreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CreditNoteProvider)

## Peppol BIS Self-Billing 3.0 providers

- [InvoiceSuitePeppol30SelfBillingInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingInvoiceProvider)
- [InvoiceSuitePeppol30SelfBillingCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingCreditNoteProvider)

## Peppol PINT-EU Billing providers

- [InvoiceSuitePintEuInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuInvoiceProvider)
- [InvoiceSuitePintEuCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuCreditNoteProvider)

## CTC-FR UBL providers

- [InvoiceSuiteCtcFrUBLInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLInvoiceProvider)
- [InvoiceSuiteCtcFrUBLCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLCreditNoteProvider)

## Dutch NLCIUS providers

- [InvoiceSuitePeppol30CiusNlInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlInvoiceProvider)
- [InvoiceSuitePeppol30CiusNlCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlCreditNoteProvider)

## Austrian CIUS-AT-GOV providers

- [InvoiceSuitePeppol30CiusAtInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtInvoiceProvider)
- [InvoiceSuitePeppol30CiusAtCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtCreditNoteProvider)

## FatturaPA provider

- [InvoiceSuiteFatturaPaProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProvider)

# Builder and reader classes

The following class pages document the format-specific builders and readers that sit behind the generic document builder and document reader APIs.

## Shared implementation classes

These classes hold the common implementation used by more than one concrete provider.

- [InvoiceSuiteZfFxProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxProviderBuilder)
- [InvoiceSuiteZfFxProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxProviderReader)

## Factur-X / ZUGFeRD builders and readers

All six Factur-X / ZUGFeRD profile providers use the shared `InvoiceSuiteZfFxProviderBuilder` and `InvoiceSuiteZfFxProviderReader` classes listed above. There are no profile-specific builder or reader classes in the current codebase; the selected provider supplies the profile context.

## XRechnung builders and readers

XRechnung reuses common implementation paths depending on the syntax family:

- CII-based XRechnung reuses the ZUGFeRD / Factur-X CII implementation.
- UBL-based XRechnung reuses the Peppol / UBL implementation.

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

## Peppol BIS Self-Billing 3.0 builders and readers

- [InvoiceSuitePeppol30SelfBillingInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingInvoiceProviderBuilder)
- [InvoiceSuitePeppol30SelfBillingInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingInvoiceProviderReader)
- [InvoiceSuitePeppol30SelfBillingCreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingCreditNoteProviderBuilder)
- [InvoiceSuitePeppol30SelfBillingCreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingCreditNoteProviderReader)

## Peppol PINT-EU Billing builders and readers

- [InvoiceSuitePintEuInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuInvoiceProviderBuilder)
- [InvoiceSuitePintEuInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuInvoiceProviderReader)
- [InvoiceSuitePintEuCreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuCreditNoteProviderBuilder)
- [InvoiceSuitePintEuCreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuCreditNoteProviderReader)

## CTC-FR UBL builders and readers

- [InvoiceSuiteCtcFrUBLInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLInvoiceProviderBuilder)
- [InvoiceSuiteCtcFrUBLInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLInvoiceProviderReader)
- [InvoiceSuiteCtcFrUBLCreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLCreditNoteProviderBuilder)
- [InvoiceSuiteCtcFrUBLCreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLCreditNoteProviderReader)

## Dutch NLCIUS builders and readers

- [InvoiceSuitePeppol30CiusNlInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlInvoiceProviderBuilder)
- [InvoiceSuitePeppol30CiusNlInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlInvoiceProviderReader)
- [InvoiceSuitePeppol30CiusNlCreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlCreditNoteProviderBuilder)
- [InvoiceSuitePeppol30CiusNlCreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlCreditNoteProviderReader)

Serializer handlers: [InvoiceSuitePeppol30CiusNlInvoiceSerializerHandler](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlInvoiceSerializerHandler) and [InvoiceSuitePeppol30CiusNlCreditNoteSerializerHandler](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlCreditNoteSerializerHandler).

## Austrian CIUS-AT-GOV builders and readers

- [InvoiceSuitePeppol30CiusAtInvoiceProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtInvoiceProviderBuilder)
- [InvoiceSuitePeppol30CiusAtInvoiceProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtInvoiceProviderReader)
- [InvoiceSuitePeppol30CiusAtCreditNoteProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtCreditNoteProviderBuilder)
- [InvoiceSuitePeppol30CiusAtCreditNoteProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtCreditNoteProviderReader)

Serializer handlers: [InvoiceSuitePeppol30CiusAtInvoiceSerializerHandler](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtInvoiceSerializerHandler) and [InvoiceSuitePeppol30CiusAtCreditNoteSerializerHandler](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtCreditNoteSerializerHandler).

## FatturaPA builders and readers

- [InvoiceSuiteFatturaPaProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProviderBuilder)
- [InvoiceSuiteFatturaPaProviderReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProviderReader)

# PDF-related classes

These classes are used when working with hybrid PDF documents or embedded invoice attachments:

- [InvoiceSuitePdfDocumentBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentBuilder)
- [InvoiceSuitePdfDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfDocumentReader)
- [InvoiceSuitePdfExtractor](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfExtractor)
- [InvoiceSuitePdfAConverter](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePdfAConverter)

`InvoiceSuitePdfDocumentReader` and `InvoiceSuitePdfExtractor` are also JSON serializable. This is useful for exporting or handing over extracted PDF attachment data; attachment content is represented as Base64-encoded JSON content.

At a high level, `InvoiceSuitePdfDocumentReader` serializes to an object with the recognized invoice attachment and the additional attachments:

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

`InvoiceSuitePdfExtractor` serializes the attachment list directly:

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
