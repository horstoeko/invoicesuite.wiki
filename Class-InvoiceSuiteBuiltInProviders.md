## Summary

`horstoeko\invoicesuite\InvoiceSuiteBuiltInProviders` defines the selection keys for all bundled document format providers. Use these constants with `InvoiceSuiteDocumentBuilder::createByProviderUniqueId()`.

## Constants

| Constant | Provider unique ID | Provider class |
| --- | --- | --- |
| `ZFFX_MINIMUM` | `zffxminimum` | [InvoiceSuiteZfFxMinimumProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxMinimumProvider) |
| `ZFFX_BASIC_WL` | `zffxbasicwl` | [InvoiceSuiteZfFxBasicWlProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicWlProvider) |
| `ZFFX_BASIC` | `zffxbasic` | [InvoiceSuiteZfFxBasicProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxBasicProvider) |
| `ZFFX_COMFORT` | `zffxcomfort` | [InvoiceSuiteZfFxComfortProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxComfortProvider) |
| `ZFFX_EXTENDED` | `zffxextended` | [InvoiceSuiteZfFxExtendedProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedProvider) |
| `ZFFX_EXTENDED_CTC_FR` | `zffxextendedctcfr` | [InvoiceSuiteZfFxExtendedCtcFrProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxExtendedCtcFrProvider) |
| `XRECHNUNG_CII` | `xrechnungcii` | [InvoiceSuiteXRechnungCIIInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungCIIInvoiceProvider) |
| `XRECHNUNG_UBL_INVOICE` | `xrechnungublinvoice` | [InvoiceSuiteXRechnungUBLInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLInvoiceProvider) |
| `XRECHNUNG_UBL_CREDIT_NOTE` | `xrechnungublcreditnote` | [InvoiceSuiteXRechnungUBLCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteXRechnungUBLCreditNoteProvider) |
| `PEPPOL_30_INVOICE` | `peppol30invoice` | [InvoiceSuitePeppol30InvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30InvoiceProvider) |
| `PEPPOL_30_CREDIT_NOTE` | `peppol30creditnote` | [InvoiceSuitePeppol30CreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CreditNoteProvider) |
| `PEPPOL_30_SELF_BILLING_INVOICE` | `peppol30selfbillinginvoice` | [InvoiceSuitePeppol30SelfBillingInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingInvoiceProvider) |
| `PEPPOL_30_SELF_BILLING_CREDIT_NOTE` | `peppol30selfbillingcreditnote` | [InvoiceSuitePeppol30SelfBillingCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30SelfBillingCreditNoteProvider) |
| `PINT_EU_INVOICE` | `pinteuinvoice` | [InvoiceSuitePintEuInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuInvoiceProvider) |
| `PINT_EU_CREDIT_NOTE` | `pinteucreditnote` | [InvoiceSuitePintEuCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePintEuCreditNoteProvider) |
| `CTC_FR_UBL_INVOICE` | `ctcfrublinvoice` | [InvoiceSuiteCtcFrUBLInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLInvoiceProvider) |
| `CTC_FR_UBL_CREDIT_NOTE` | `ctcfrublcreditnote` | [InvoiceSuiteCtcFrUBLCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteCtcFrUBLCreditNoteProvider) |
| `PEPPOL_30_CIUS_NL_GOV_INVOICE` | `peppol30ciusnlinvoice` | [InvoiceSuitePeppol30CiusNlInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlInvoiceProvider) |
| `PEPPOL_30_CIUS_NL_GOV_CREDIT_NOTE` | `peppol30ciusnlcreditnote` | [InvoiceSuitePeppol30CiusNlCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusNlCreditNoteProvider) |
| `PEPPOL_30_CIUS_AT_GOV_INVOICE` | `peppol30ciusatinvoice` | [InvoiceSuitePeppol30CiusAtInvoiceProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtInvoiceProvider) |
| `PEPPOL_30_CIUS_AT_GOV_CREDIT_NOTE` | `peppol30ciusatcreditnote` | [InvoiceSuitePeppol30CiusAtCreditNoteProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30CiusAtCreditNoteProvider) |
| `FATTURA_PA` | `fatturapa` | [InvoiceSuiteFatturaPaProvider](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteFatturaPaProvider) |

## all

```php
public static function all(): array
{
}
```

Returns all bundled provider IDs. Third-party providers continue to use their own string IDs.

See [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers).
