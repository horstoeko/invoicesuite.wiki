# Table of Contents

- [Overview](#overview)
- [Source of the mapping](#source-of-the-mapping)
- [How to use this page](#how-to-use-this-page)
- [Standard BT rules](#standard-bt-rules)
- [Extended BT rules](#extended-bt-rules)

# Overview

This page provides an overview of all BT rules that are currently annotated in the InvoiceSuite codebase and shows where they are implemented in the builder API.

The mapping is especially useful when you want to answer questions such as:

- Which builder method implements a specific business term?
- Where can I set a specific BT value in code?
- Which BT rules are available only from a certain profile level?
- Which method should I call when I know the BT rule, but not the API name?

At the time of writing, the BT annotations are concentrated in the Factur-X / ZUGFeRD builder implementation. This page therefore acts as a practical lookup table between the BT notation used in the documentation and the corresponding builder methods in InvoiceSuite.

# Source of the mapping

The mapping on this page is based on the docblock annotations in:

```php
src/documents/providers/zffx/InvoiceSuiteZfFxProviderBuilder.php
```

Class reference:

```php
horstoeko\invoicesuite\documents\providers\zffx\InvoiceSuiteZfFxProviderBuilder
```

Important scope note:

- This page lists the BT rules that are **currently annotated in the source code**.
- It is therefore a code-oriented index, not a standalone reproduction of the EN 16931 specification.
- If additional builders, readers, or providers receive BT annotations later, this page should be extended accordingly.

Current totals extracted from the source:

- Standard BT rules: **194**
- Extended `BT-X-*` rules: **315**
- Total annotated BT entries: **509**

# How to use this page

Each row contains four pieces of information:

- **BT rule**: the business term identifier from the docblock annotation
- **Profile**: the minimum profile or availability level mentioned in the annotation
- **Description**: the textual explanation from the annotated parameter
- **Class::method(s)**: the implementing class together with the builder method or methods that expose the BT rule

A few practical examples:

- If you are looking for **`BT-1`** (invoice number), use `InvoiceSuiteZfFxProviderBuilder::setDocumentNo()`.
- If you are looking for **`BT-10`** (buyer reference), use `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerReference()`.
- If you are looking for **`BT-146`** (item net price), use `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()`.
- If you are looking for the invoice totals such as **`BT-106`** to **`BT-115`**, look at `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()`.
- If you are looking for payment-means-related terms such as **`BT-81`**, **`BT-83`**, **`BT-84`**, **`BT-89`**, **`BT-90`**, or **`BT-91`**, look at `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()` and related payment methods.

You will also notice that some BT rules point to more than one method. This usually means one of the following:

- the library offers both `set...()` and `add...()` variants
- the same BT rule can be populated in more than one context
- the same rule is surfaced through convenience methods that target the same underlying structure

# Standard BT rules

The following table lists all annotated standard BT rules currently found in the codebase.

| BT rule | Profile | Description | Class::method(s) |
|---|---|---|---|
| `BT-1` | MINIMUM | The document no issued by the seller | `InvoiceSuiteZfFxProviderBuilder::setDocumentNo()` |
| `BT-2-00` | MINIMUM | Date of the document. The date when the document was issued by the seller | `InvoiceSuiteZfFxProviderBuilder::setDocumentDate()` |
| `BT-3` | MINIMUM | The type of the document | `InvoiceSuiteZfFxProviderBuilder::setDocumentType()` |
| `BT-5` | MINIMUM | Code for the invoice currency | `InvoiceSuiteZfFxProviderBuilder::setDocumentCurrency()` |
| `BT-6` | BASIC WL | Code for the tax currency | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxCurrency()` |
| `BT-7-00` | EN 16931 | Date on which tax is due | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-8` | BASIC WL | Code for the date on which tax is due | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-9` | BASIC WL | Date by which payment is due | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentTerm()` |
| `BT-10` | MINIMUM | An identifier assigned by the buyer and used for internal routing | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerReference()` |
| `BT-11` | EN 16931 | Project number | `InvoiceSuiteZfFxProviderBuilder::setDocumentProjectReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProjectReference()` |
| `BT-11-0` | EN 16931 | Project name | `InvoiceSuiteZfFxProviderBuilder::setDocumentProjectReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProjectReference()` |
| `BT-12` | BASIC WL | Contract number | `InvoiceSuiteZfFxProviderBuilder::setDocumentContractReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentContractReference()` |
| `BT-13` | MINIMUM | Buyers's order number | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerOrderReference()` |
| `BT-14` | EN 16931 | Seller's order confirmation number | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerOrderReference()` |
| `BT-15` | EN 16931 | Receipt notification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentReceivingAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentReceivingAdviceReference()` |
| `BT-16` | BASIC WL | Shipping notification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentDespatchAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentDespatchAdviceReference()` |
| `BT-17` | EN 16931 | Additional document number | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-17-0` | EN 16931 | Additional document type code | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-18` | EN 16931 | Additional document number | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-18-0` | EN 16931 | Additional document type code | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-18-1` | EN 16931 | Additional document reference-type code | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-19` | BASIC WL | Posting reference of the byuer | `InvoiceSuiteZfFxProviderBuilder::setDocumentPostingReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPostingReference()` |
| `BT-20` | _BASIC WL | Text description of the payment terms | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentTerm()` |
| `BT-20-1` | BASIC WL | Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-21` | BASIC WL | Qualification of the free text for the invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentNote()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentNote()` |
| `BT-21-1` | BASIC WL | Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-22` | BASIC WL | Free text containing unstructured information that is relevant to the invoice as a whole | `InvoiceSuiteZfFxProviderBuilder::setDocumentNote()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentNote()` |
| `BT-25` | BASIC WL | Identification of an invoice previously sent | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceReference()` |
| `BT-26` | BASIC WL | Date of the previous invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceReference()` |
| `BT-27` | MINIMUM | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerName()` |
| `BT-28` | BASIC WL | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerLegalOrganisation()` |
| `BT-29` | BASIC WL | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerId()` |
| `BT-29-0` | BASIC WL | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerGlobalId()` |
| `BT-29-1` | BASIC WL | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerGlobalId()` |
| `BT-30` | MINIMUM | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerLegalOrganisation()` |
| `BT-30-1` | MINIMUM | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerLegalOrganisation()` |
| `BT-31` | MINIMUM | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()` |
| `BT-31-0` | MINIMUM | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()` |
| `BT-32` | MINIMUM | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()` |
| `BT-32-0` | MINIMUM | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()` |
| `BT-34` | BASIC WL | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerCommunication()` |
| `BT-34-1` | BASIC WL | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerCommunication()` |
| `BT-35` | BASIC WL | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-36` | BASIC WL | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-37` | BASIC WL | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-38` | BASIC WL | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-39` | BASIC WL | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-40` | MINIMUM | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-41` | EN 16931 | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()` |
| `BT-41-0` | EN 16931 | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()` |
| `BT-42` | EN 16931 | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()` |
| `BT-43` | EN 16931 | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()` |
| `BT-44` | MINIMUM | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerName()` |
| `BT-45` | EN 16931 | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerLegalOrganisation()` |
| `BT-46` | BASIC WL | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerId()` |
| `BT-46-0` | BASIC WL | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerGlobalId()` |
| `BT-46-1` | BASIC WL | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerGlobalId()` |
| `BT-47` | MINIMUM | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerLegalOrganisation()` |
| `BT-47-1` | MINIMUM | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerLegalOrganisation()` |
| `BT-48` | BASIC WL | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRegistration()` |
| `BT-48-0` | BASIC WL | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRegistration()` |
| `BT-49` | BASIC WL | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerCommunication()` |
| `BT-49-1` | BASIC WL | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerCommunication()` |
| `BT-50` | BASIC WL | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-51` | BASIC WL | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-52` | BASIC WL | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-53` | BASIC WL | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-54` | BASIC WL | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-55` | BASIC WL | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-56` | EN 16931 | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()` |
| `BT-56-0` | EN 16931 | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()` |
| `BT-57` | EN 16931 | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()` |
| `BT-58` | EN 16931 | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()` |
| `BT-59` | BASIC WL | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeName()` |
| `BT-60` | BASIC WL | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeId()` |
| `BT-60-0` | BASIC WL | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeGlobalId()` |
| `BT-60-1` | BASIC WL | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeGlobalId()` |
| `BT-61` | BASIC WL | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeLegalOrganisation()` |
| `BT-61-1` | BASIC WL | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeLegalOrganisation()` |
| `BT-62` | BASIC WL | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeName()` |
| `BT-63` | BASIC WL | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeTaxRegistration()` |
| `BT-63-0` | BASIC WL | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeTaxRegistration()` |
| `BT-64` | BASIC WL | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-65` | BASIC WL | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-66` | BASIC WL | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-67` | BASIC WL | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-68` | BASIC WL | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-69` | BASIC WL | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-70` | BASIC WL | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToName()` |
| `BT-71` | BASIC WL | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToId()` |
| `BT-71-0` | BASIC WL | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToGlobalId()` |
| `BT-71-1` | BASIC WL | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToGlobalId()` |
| `BT-72` | BASIC WL | Actual delivery date | `InvoiceSuiteZfFxProviderBuilder::setDocumentSupplyChainEvent()` |
| `BT-73` | BASIC WL | Start of the billing period | `InvoiceSuiteZfFxProviderBuilder::setDocumentBillingPeriod()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBillingPeriod()` |
| `BT-74` | BASIC WL | End of the billing period | `InvoiceSuiteZfFxProviderBuilder::setDocumentBillingPeriod()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBillingPeriod()` |
| `BT-75` | BASIC WL | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |
| `BT-76` | BASIC WL | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |
| `BT-77` | BASIC WL | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |
| `BT-78` | BASIC WL | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |
| `BT-79` | BASIC WL | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |
| `BT-80` | BASIC WL | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |
| `BT-81` | BASIC WL | Expected or used means of payment expressed as a code | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()` |
| `BT-82` | EN 16931 | Expected or used means of payment expressed in text form | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()` |
| `BT-83` | BASIC WL | Text value used to link the payment to the invoice issued by the seller<br>A text value used to link the payment to the invoice issued by the seller | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentReference()` |
| `BT-84` | BASIC WL | Payment account identifier | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()` |
| `BT-84-0` | BASIC WL | National account number (not for SEPA) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()` |
| `BT-85` | EN 16931 | Name of the payment account | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()` |
| `BT-86` | EN 16931 | Identifier of the payment service provider | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()` |
| `BT-87` | EN 16931 | Primary account number (PAN) of the payment card | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsPaymentCard()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsPaymentCard()` |
| `BT-88` | EN 16931 | Name of the payment card holder | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsPaymentCard()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsPaymentCard()` |
| `BT-89` | BASIC WL | Identification of the mandate reference | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentTerm()` |
| `BT-90` | BASIC WL | Creditor identifier | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentCreditorReferenceID()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentCreditorReferenceID()` |
| `BT-91` | BASIC WL | Identifier of the account to be debited | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitNoSepa()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitNoSepa()` |
| `BT-92` | BASIC WL | Amount of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-93` | BASIC WL | The base amount that may be used in conjunction with the percentage of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-94` | BASIC WL | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20 | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-95` | BASIC WL | Coded description of the tax category | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-95-0` | BASIC WL | Coded description of the tax type | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-96` | BASIC WL | Tax Rate (Percentage) | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-97` | BASIC WL | Reason given as a code for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-98` | BASIC WL | Reason given in text form for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-99` | BASIC WL | Amount of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-100` | BASIC WL | The base amount that may be used in conjunction with the percentage of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-101` | BASIC WL | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20 | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-104` | BASIC WL | Reason given as a code for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-105` | BASIC WL | Reason given in text form for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()` |
| `BT-106` | BASIC WL | Sum of the net amounts of all invoice lines | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-107` | BASIC WL | Sum of the discounts | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-108` | BASIC WL | Sum of the charges | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-109` | MINIMUM | Total invoice amount excluding sales tax | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-110` | MINIMUM | Total amount of the invoice sales tax (in the invoice currency) | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-111` | BASIC WL | Total amount of the invoice sales tax (in the ledger currency) | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-112` | MINIMUM | Total invoice amount including sales tax | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-113` | BASIC WL | Prepayment amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-114` | EN16931 | Rounding amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-115` | MINIMUM | Payment amount due | `InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()` |
| `BT-116` | BASIC WL | Tax base amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-117` | BASIC WL | Tax total amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-118` | BASIC WL | Coded description of the tax category | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-118-0` | BASIC WL | Coded description of the tax type | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-119` | BASIC WL | Tax Rate (Percentage) | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-120` | BASIC WL | Reason for tax exemption (free text) | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-121` | BASIC WL | Reason for tax exemption (Code) | `InvoiceSuiteZfFxProviderBuilder::setDocumentTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTax()` |
| `BT-122` | EN 16931 | Additional document number | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-122-0` | EN 16931 | Additional document type code | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-123` | EN 16931 | Additional document description | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-125` | EN 16931 | Additional document attachment | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-126` | BASIC | Identification of the position | `InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()` |
| `BT-127` | BASIC | Text that contains unstructured information that is relevant to the invoice item | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNote()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionNote()` |
| `BT-128` | EN 16931 | Object identification at the level on position-level | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalObjectReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalObjectReference()` |
| `BT-128-0` | EN 16931 | Labelling of the object identifier | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalObjectReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalObjectReference()` |
| `BT-128-1` | EN 16931 | Schema identifier, Type of identifier for an item on which the invoice item is based | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalObjectReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalObjectReference()` |
| `BT-129` | BASIC | Invoiced quantity | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-130` | BASIC | Invoiced quantity unit | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-131` | BASIC | Net amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()` |
| `BT-132` | EN 16931 | Buyer's order confirmation line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBuyerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionBuyerOrderReference()` |
| `BT-133` | EN 16931 | Posting reference of the byuer | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionPostingReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionPostingReference()` |
| `BT-134` | BASIC | Start of the billing period | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBillingPeriod()` |
| `BT-135` | BASIC | End of the billing period | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBillingPeriod()` |
| `BT-136` | BASIC | Amount of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-137` | EN 16931 | The base amount that may be used in conjunction with the percentage of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-138` | EN 16931 | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20 | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-139` | BASIC | Reason given in text form for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-140` | BASIC | Reason given as a code for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-141` | BASIC | Amount of the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-144` | BASIC | Reason given in text form for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-145` | BASIC | Reason given as a code for the surcharge or discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()` |
| `BT-146` | BASIC | Unit price excluding sales tax after deduction of the discount on the item price | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()` |
| `BT-147` | BASIC | Discount amount or charge amount on the item price | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()` |
| `BT-147-02` | BASIC | Switch for charge/discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()` |
| `BT-148` | BASIC | Unit price excluding sales tax before deduction of the discount on the item price | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPrice()` |
| `BT-149` | BASIC | Number of item units for which the price applies | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()` |
| `BT-149-1` | BASIC | Number of item units for which the price applies | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPrice()` |
| `BT-150` | BASIC | Unit code of the number of item units for which the price applies | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()` |
| `BT-150-1` | BASIC | Unit code of the number of item units for which the price applies | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPrice()` |
| `BT-151` | BASIC | Coded description of the tax category | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()` |
| `BT-151-0` | BASIC | Coded description of the tax type | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()` |
| `BT-152` | BASIC | Tax Rate (Percentage) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()` |
| `BT-153` | BASIC | Name of the product (product name) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-154` | EN 16931 | Product description of the item, the item description makes it possible to describe the item | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-155` | EN 16931 | Identifier assigned to the product by the seller | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-156` | EN 16931 | Identifier assigned to the product by the buyer | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-157` | BASIC | Product global id | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-157-1` | BASIC | Type of the product global id | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-158` | EN 16931 | Classification identifier | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()` |
| `BT-158-1` | EN 16931 | Identifier for the identification scheme of the item classification | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()` |
| `BT-158-2` | EN 16931 | Version of the identification scheme | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()` |
| `BT-159` | EN 16931 | Code indicating the country the goods came from | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-160` | EN 16931 | Name of the attribute or characteristic ("Colour") | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()` |
| `BT-161` | EN 16931 | Value of the attribute or characteristic ("Red") | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()` |
| `BT-162` | BASIC WL | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()` |
| `BT-163` | BASIC WL | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()` |
| `BT-164` | BASIC WL | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeAddress()` |
| `BT-165` | BASIC WL | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()` |

# Extended BT rules

The following table lists all annotated `BT-X-*` rules currently found in the codebase. These are extension-level annotations used by the Factur-X / ZUGFeRD builder layer.

| BT rule | Profile | Description | Class::method(s) |
|---|---|---|---|
| `BT-X-1-00` | EXTENDED | Indicates that the document is a copy | `InvoiceSuiteZfFxProviderBuilder::setDocumentIsCopy()` |
| `BT-X-2` | EXTENDED | The documenttype as free text | `InvoiceSuiteZfFxProviderBuilder::setDocumentDescription()` |
| `BT-X-3-00` | EXTENDED | Indicates that the document is a test | `InvoiceSuiteZfFxProviderBuilder::setDocumentIsTest()` |
| `BT-X-4` | EXTENDED | Language indicator. The language code in which the document was written | `InvoiceSuiteZfFxProviderBuilder::setDocumentLanguage()` |
| `BT-X-5` | EXTENDED | Code to classify the content of the free text of the invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentNote()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentNote()` |
| `BT-X-6-000` | EXTENDED | Contractual due date of the document | `InvoiceSuiteZfFxProviderBuilder::setDocumentCompleteDate()` |
| `BT-X-7` | EXTENDED | Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included | `InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()` |
| `BT-X-8` | EXTENDED | Type to specify whether the invoice line is | `InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()` |
| `BT-X-9` | EXTENDED | Code to classify the content of the free text of the invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNote()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionNote()` |
| `BT-X-10` | EXTENDED | Code for qualifying the free text for the invoice item | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNote()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionNote()` |
| `BT-X-11` | EXTENDED | Type (Code) of product characteristic | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()` |
| `BT-X-12` | EXTENDED | Value of the characteristic (numerical measured) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()` |
| `BT-X-12-0` | EXTENDED | Unit of value of the characteristic | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()` |
| `BT-X-15` | EXTENDED | Product global id | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-15-1` | EXTENDED | Type of the product global id | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-16` | EXTENDED | Identifier assigned to the product by the seller | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-17` | EXTENDED | Identifier assigned to the product by the buyer | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-18` | EXTENDED | Name of the product (product name) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-19` | EXTENDED | Product description of the item, the item description makes it possible to describe the item | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-20` | EXTENDED | Quantity Quantity of the referenced product contained | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-20-1` | EXTENDED | Unit code of the quantity of the referenced product contained | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-21` | EXTENDED | Buyer's order confirmation number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBuyerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionBuyerOrderReference()` |
| `BT-X-22` | EXTENDED | Buyer's order confirmation date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBuyerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionBuyerOrderReference()` |
| `BT-X-24` | EXTENDED | Buyer's order confirmation number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionContractReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionContractReference()` |
| `BT-X-25` | EXTENDED | Buyer's order confirmation line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionContractReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionContractReference()` |
| `BT-X-26` | EXTENDED | Contract date<br>Buyer's order confirmation date | `InvoiceSuiteZfFxProviderBuilder::setDocumentContractReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentContractReference()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPositionContractReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionContractReference()` |
| `BT-X-27` | EXTENDED | Additional document number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-29` | EXTENDED | Additional document line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-30` | EXTENDED | Additional document type code | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-31` | EXTENDED | Additional document attachment | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-32` | EXTENDED | Additional document reference-type code | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-33` | EXTENDED | Additional document date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-34` | EXTENDED | Discount or charge on the item price in percent | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()` |
| `BT-X-35` | EXTENDED | Base amount of the discount or charge | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()` |
| `BT-X-36` | EXTENDED | Reason for discount or charge (free text) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()` |
| `BT-X-37` | EXTENDED | Tax total amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()` |
| `BT-X-38` | EXTENDED | Coded description of the tax type | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()` |
| `BT-X-39` | EXTENDED | Reason for tax exemption (free text) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()` |
| `BT-X-40` | EXTENDED | Coded description of the tax category | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()` |
| `BT-X-41` | EXTENDED | Reason for tax exemption (Code) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()` |
| `BT-X-42` | EXTENDED | Tax Rate (Percentage) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()` |
| `BT-X-43` | EXTENDED | Ultimate customer order number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateCustomerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateCustomerOrderReference()` |
| `BT-X-44` | EXTENDED | Ultimate customer order line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateCustomerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateCustomerOrderReference()` |
| `BT-X-45` | EXTENDED | Ultimate customer order date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateCustomerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateCustomerOrderReference()` |
| `BT-X-46` | EXTENDED | Charge Free quantity | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-X-46-0` | EXTENDED | Charge Free quantity unit | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-X-47` | EXTENDED | Package quantity | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-X-47-0` | EXTENDED | Package quantity unit | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-X-48` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToId()` |
| `BT-X-49` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToGlobalId()` |
| `BT-X-49-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToGlobalId()` |
| `BT-X-50` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToName()` |
| `BT-X-51` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToLegalOrganisation()` |
| `BT-X-51-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToLegalOrganisation()` |
| `BT-X-52` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToLegalOrganisation()` |
| `BT-X-54` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()` |
| `BT-X-54-1` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()` |
| `BT-X-55` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()` |
| `BT-X-56` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()` |
| `BT-X-57` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()` |
| `BT-X-65` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToCommunication()` |
| `BT-X-65-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToCommunication()` |
| `BT-X-66` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToTaxRegistration()` |
| `BT-X-66-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToTaxRegistration()` |
| `BT-X-67` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToId()` |
| `BT-X-68` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToGlobalId()` |
| `BT-X-68-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToGlobalId()` |
| `BT-X-69` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToName()` |
| `BT-X-70` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToLegalOrganisation()` |
| `BT-X-70-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToLegalOrganisation()` |
| `BT-X-71` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToLegalOrganisation()` |
| `BT-X-72` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()` |
| `BT-X-72-1` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()` |
| `BT-X-73` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()` |
| `BT-X-74` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()` |
| `BT-X-75` | EXTENDED | E-Mail address of the contact point<br>The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToCommunication()` |
| `BT-X-75-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToCommunication()` |
| `BT-X-76` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-77` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-78` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-79` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-80` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-81` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-82` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()` |
| `BT-X-83` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToCommunication()` |
| `BT-X-83-0` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToCommunication()` |
| `BT-X-84` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToTaxRegistration()` |
| `BT-X-84-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToTaxRegistration()` |
| `BT-X-85` | EXTENDED |  | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSupplyChainEvent()` |
| `BT-X-86` | EXTENDED | Shipping notification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDespatchAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDespatchAdviceReference()` |
| `BT-X-87` | EXTENDED | Shipping notification line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDespatchAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDespatchAdviceReference()` |
| `BT-X-88` | EXTENDED | Shipping notification date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDespatchAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDespatchAdviceReference()` |
| `BT-X-89` | EXTENDED | Receipt notification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReceivingAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReceivingAdviceReference()` |
| `BT-X-90` | EXTENDED | Receipt notification line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReceivingAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReceivingAdviceReference()` |
| `BT-X-91` | EXTENDED | Receipt notification date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReceivingAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReceivingAdviceReference()` |
| `BT-X-92` | EXTENDED | Delivery slip number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDeliveryNoteReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDeliveryNoteReference()` |
| `BT-X-93` | EXTENDED | Delivery slip line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDeliveryNoteReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDeliveryNoteReference()` |
| `BT-X-94` | EXTENDED | Delivery slip date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDeliveryNoteReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDeliveryNoteReference()` |
| `BT-X-95` | EXTENDED | Tax total amount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()` |
| `BT-X-96` | EXTENDED | Reason for tax exemption (free text) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()` |
| `BT-X-97` | EXTENDED | Reason for tax exemption (Code) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()` |
| `BT-X-99` | EXTENDED | Type of the posting reference | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionPostingReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionPostingReference()` |
| `BT-X-107` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()` |
| `BT-X-115` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()` |
| `BT-X-116` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeId()` |
| `BT-X-117` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeGlobalId()` |
| `BT-X-117-1` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeGlobalId()` |
| `BT-X-118` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeLegalOrganisation()` |
| `BT-X-118-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeLegalOrganisation()` |
| `BT-X-119` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeLegalOrganisation()` |
| `BT-X-120` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeContact()` |
| `BT-X-121` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeContact()` |
| `BT-X-122` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeContact()` |
| `BT-X-123` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeContact()` |
| `BT-X-124` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeContact()` |
| `BT-X-125` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeCommunication()` |
| `BT-X-125-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentTaxRepresentativeCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentTaxRepresentativeCommunication()` |
| `BT-X-126` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserId()` |
| `BT-X-127` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserGlobalId()` |
| `BT-X-127-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserGlobalId()` |
| `BT-X-128` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserName()` |
| `BT-X-129` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserLegalOrganisation()` |
| `BT-X-129-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserLegalOrganisation()` |
| `BT-X-130` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserLegalOrganisation()` |
| `BT-X-131` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()` |
| `BT-X-132` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()` |
| `BT-X-133` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()` |
| `BT-X-134` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()` |
| `BT-X-135` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()` |
| `BT-X-138` | EXTENDED | Name with which an article can be classified according to type or quality | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()` |
| `BT-X-143` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserCommunication()` |
| `BT-X-143-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserCommunication()` |
| `BT-X-145` | EXTENDED | The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS | `InvoiceSuiteZfFxProviderBuilder::setDocumentDeliveryTerms()` |
| `BT-X-146` | EXTENDED | Seller's order confirmation date | `InvoiceSuiteZfFxProviderBuilder::setDocumentSellerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentSellerOrderReference()` |
| `BT-X-147` | EXTENDED | Buyer's order date | `InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerOrderReference()` |
| `BT-X-149` | EXTENDED | Additional document date | `InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()` |
| `BT-X-150` | EXTENDED |  | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateCustomerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateCustomerOrderReference()` |
| `BT-X-151` | EXTENDED |  | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateCustomerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateCustomerOrderReference()` |
| `BT-X-153` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToLegalOrganisation()` |
| `BT-X-153-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToLegalOrganisation()` |
| `BT-X-154` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToLegalOrganisation()` |
| `BT-X-155` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()` |
| `BT-X-156` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()` |
| `BT-X-157` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()` |
| `BT-X-158` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()` |
| `BT-X-159` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()` |
| `BT-X-160` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToCommunication()` |
| `BT-X-160-0` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToCommunication()` |
| `BT-X-161` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToTaxRegistration()` |
| `BT-X-161-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipToTaxRegistration()` |
| `BT-X-162` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToId()` |
| `BT-X-163` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToGlobalId()` |
| `BT-X-163-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToGlobalId()` |
| `BT-X-164` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToName()` |
| `BT-X-165` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToLegalOrganisation()` |
| `BT-X-165-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToLegalOrganisation()` |
| `BT-X-166` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToLegalOrganisation()` |
| `BT-X-167` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()` |
| `BT-X-168` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()` |
| `BT-X-169` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()` |
| `BT-X-170` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()` |
| `BT-X-171` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()` |
| `BT-X-172` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-173` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-174` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-175` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-176` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-177` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-178` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()` |
| `BT-X-180` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToTaxRegistration()` |
| `BT-X-180-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToTaxRegistration()` |
| `BT-X-181` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromId()` |
| `BT-X-182` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromGlobalId()` |
| `BT-X-182-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromGlobalId()` |
| `BT-X-183` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromName()` |
| `BT-X-184` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromLegalOrganisation()` |
| `BT-X-184-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromLegalOrganisation()` |
| `BT-X-185` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromLegalOrganisation()` |
| `BT-X-186` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()` |
| `BT-X-187` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()` |
| `BT-X-188` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()` |
| `BT-X-189` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()` |
| `BT-X-190` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()` |
| `BT-X-191` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-192` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-193` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-194` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-195` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-196` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-197` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()` |
| `BT-X-199` | EXTENDED | Tax identification number<br>The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromCommunication()` |
| `BT-X-199-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).<br>The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromCommunication()` |
| `BT-X-200` | EXTENDED | Shipping notification date | `InvoiceSuiteZfFxProviderBuilder::setDocumentDespatchAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentDespatchAdviceReference()` |
| `BT-X-201` | EXTENDED | Receipt notification date | `InvoiceSuiteZfFxProviderBuilder::setDocumentReceivingAdviceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentReceivingAdviceReference()` |
| `BT-X-202` | EXTENDED | Delivery slip number | `InvoiceSuiteZfFxProviderBuilder::setDocumentDeliveryNoteReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentDeliveryNoteReference()` |
| `BT-X-203` | EXTENDED | Delivery slip date | `InvoiceSuiteZfFxProviderBuilder::setDocumentDeliveryNoteReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentDeliveryNoteReference()` |
| `BT-X-205` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerId()` |
| `BT-X-206` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerGlobalId()` |
| `BT-X-206-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerGlobalId()` |
| `BT-X-207` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerName()` |
| `BT-X-208` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerLegalOrganisation()` |
| `BT-X-208-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerLegalOrganisation()` |
| `BT-X-209` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerLegalOrganisation()` |
| `BT-X-210` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()` |
| `BT-X-211` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()` |
| `BT-X-212` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()` |
| `BT-X-213` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()` |
| `BT-X-214` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()` |
| `BT-X-215` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-216` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-217` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-218` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-219` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-220` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-221` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()` |
| `BT-X-222` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerCommunication()` |
| `BT-X-222-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerCommunication()` |
| `BT-X-223` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerTaxRegistration()` |
| `BT-X-223-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerTaxRegistration()` |
| `BT-X-224` | EXTENDED | An identifier of the party. In many systems, identification is key information. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeId()` |
| `BT-X-225` | EXTENDED | A global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeGlobalId()` |
| `BT-X-225-0` | EXTENDED | Type of the global identifier of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeGlobalId()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeGlobalId()` |
| `BT-X-226` | EXTENDED | The full formal name under which the party is registered | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeName()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeName()` |
| `BT-X-227` | EXTENDED | Identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeLegalOrganisation()` |
| `BT-X-227-0` | EXTENDED | Type of the identification number of the legal registration of the party | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeLegalOrganisation()` |
| `BT-X-228` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeLegalOrganisation()` |
| `BT-X-229` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()` |
| `BT-X-230` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()` |
| `BT-X-231` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()` |
| `BT-X-232` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()` |
| `BT-X-233` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()` |
| `BT-X-234` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-235` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-236` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-237` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-238` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-239` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-240` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()` |
| `BT-X-241` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeCommunication()` |
| `BT-X-241-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeCommunication()` |
| `BT-X-242` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeTaxRegistration()` |
| `BT-X-242-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeTaxRegistration()` |
| `BT-X-243` | EXTENDED | Name by which the party is known, if different from the party's name | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeLegalOrganisation()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeLegalOrganisation()` |
| `BT-X-244` | EXTENDED | Name of contact person or department or office for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()` |
| `BT-X-245` | EXTENDED | Name of the department for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()` |
| `BT-X-246` | EXTENDED | Telephone number for the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()` |
| `BT-X-247` | EXTENDED | Fax number of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()` |
| `BT-X-248` | EXTENDED | E-Mail address of the contact point | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()` |
| `BT-X-249` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-250` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-251` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-252` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-253` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-254` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-255` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()` |
| `BT-X-256` | EXTENDED | The party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeCommunication()` |
| `BT-X-256-0` | EXTENDED | The type for the party's electronic address | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeCommunication()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeCommunication()` |
| `BT-X-257` | EXTENDED | Tax identification number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeTaxRegistration()` |
| `BT-X-257-0` | EXTENDED | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number). | `InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeTaxRegistration()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeTaxRegistration()` |
| `BT-X-264` | EXTENDED | Further information of the billing period (Obsolete) | `InvoiceSuiteZfFxProviderBuilder::setDocumentBillingPeriod()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentBillingPeriod()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBillingPeriod()` |
| `BT-X-271` | EXTENDED | Identification of the service fee | `InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()` |
| `BT-X-272` | EXTENDED | Amount of the service fee | `InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()` |
| `BT-X-273` | EXTENDED | Coded description of the tax category | `InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()` |
| `BT-X-273-0` | EXTENDED | Coded description of the tax type | `InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()` |
| `BT-X-274` | EXTENDED | Tax Rate (Percentage) | `InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()` |
| `BT-X-276` | EXTENDED | Due date reference date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()` |
| `BT-X-277` | EXTENDED | Maturity period (basis) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()` |
| `BT-X-278` | EXTENDED | Maturity period (unit) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()` |
| `BT-X-279` | EXTENDED | Base amount of the payment penalty | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()` |
| `BT-X-280` | EXTENDED | Percentage of the payment penalty | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()` |
| `BT-X-281` | EXTENDED | Amount of the payment penalty | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()` |
| `BT-X-282` | EXTENDED | Due date reference date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()` |
| `BT-X-283` | EXTENDED | Maturity period (basis) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()` |
| `BT-X-284` | EXTENDED | Maturity period (unit) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()` |
| `BT-X-285` | EXTENDED | Base amount of the payment discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()` |
| `BT-X-286` | EXTENDED | Percentage of the payment discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()` |
| `BT-X-287` | EXTENDED | Amount of the payment discount | `InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()` |
| `BT-X-290` | EXTENDED | Type of the posting reference | `InvoiceSuiteZfFxProviderBuilder::setDocumentPostingReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPostingReference()` |
| `BT-X-299` | EXTENDED | Additional document description | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()` |
| `BT-X-301` | EXTENDED | ID of the product (product id, Order-X interoperable) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()` |
| `BT-X-304` | EXTENDED | Identification of the parent position | `InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()` |
| `BT-X-305` | EXTENDED | ID of the product (product id, Order-X interoperable) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-X-308` | EXTENDED | ID of the product (product id, Order-X interoperable) | `InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-309` | EXTENDED | Id assigned by the industry | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()`<br>`InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()` |
| `BT-X-310` | EXTENDED | Buyer's order confirmation number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuotationReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionQuotationReference()` |
| `BT-X-311` | EXTENDED | Buyer's order confirmation line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuotationReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionQuotationReference()` |
| `BT-X-312` | EXTENDED | Buyer's order confirmation date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuotationReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionQuotationReference()` |
| `BT-X-313` | EXTENDED | Reason code for discount or charge (free text) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()` |
| `BT-X-327` | EXTENDED | Sum of the charges | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()` |
| `BT-X-328` | EXTENDED | Sum of the discounts | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()` |
| `BT-X-329` | EXTENDED | Total amount of the line (in the invoice currency) | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()` |
| `BT-X-330` | EXTENDED | Total invoice line amount including sales tax | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()` |
| `BT-X-331` | EXTENDED | Identification of an invoice previously sent | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()` |
| `BT-X-332` | EXTENDED | Type code of previous invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()` |
| `BT-X-333` | EXTENDED | Date of the previous invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()` |
| `BT-X-396` | EXTENDED | Zip code of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-397` | EXTENDED | The main line in the address. This is usually the street name and house number or the post office box. | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-398` | EXTENDED | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-399` | EXTENDED | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line. | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-400` | EXTENDED | Name of the city or municipality in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-401` | EXTENDED | Country in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-402` | EXTENDED | Region or federal state in which the party's address is located | `InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()` |
| `BT-X-403` | EXTENDED | Quotation number<br>quotation number | `InvoiceSuiteZfFxProviderBuilder::setDocumentQuotationReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentQuotationReference()` |
| `BT-X-404` | EXTENDED | Quotation date<br>quotation date | `InvoiceSuiteZfFxProviderBuilder::setDocumentQuotationReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentQuotationReference()` |
| `BT-X-533` | EXTENDED | Unique model identifier of the product | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-X-534` | EXTENDED | Batch (lot) identifier of the product | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-X-535` | EXTENDED | Brand name of the product | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-X-536` | EXTENDED | Model name of the product | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()` |
| `BT-X-537` | EXTENDED | Seller's order confirmation number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSellerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionSellerOrderReference()` |
| `BT-X-538` | EXTENDED | Seller's order confirmation line number | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSellerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionSellerOrderReference()` |
| `BT-X-539` | EXTENDED | Seller's order confirmation date | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSellerOrderReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionSellerOrderReference()` |
| `BT-X-540` | EXTENDED | Identification of an invoice line previously sent | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()` |
| `BT-X-555` | EXTENDED | Type code of previous invoice | `InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceReference()`<br>`InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceReference()` |
| `BT-X-561` | EXTENDED | Per Package unit quantity | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
| `BT-X-561-0` | EXTENDED | Per Package unit quantity unit | `InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()` |
