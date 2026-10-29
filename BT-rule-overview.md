<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Coverage and scope](#coverage-and-scope)
- [How to use this page](#how-to-use-this-page)
- [Standard BT rules](#standard-bt-rules)
- [Extended BT rules](#extended-bt-rules)
- [Profile support matrix](#profile-support-matrix)

# Overview

This page provides an overview of all BT rules that are currently documented in InvoiceSuite and shows where they are implemented in the builder API.

The mapping is especially useful when you want to answer questions such as:

- Which builder method implements a specific business term?
- Where can I set a specific BT value in code?
- Which BT rules are available only from a certain profile level?
- Which method should I call when I know the BT rule, but not the API name?

The BT annotations are currently concentrated in the Factur-X / ZUGFeRD builder implementation. This page therefore acts as a practical lookup table between the BT notation used in the documentation and the corresponding builder methods in InvoiceSuite.

# Coverage and scope

This page currently focuses on the BT annotations used in the Factur-X / ZUGFeRD builder implementation, especially in:

```text
src/documents/providers/zffx/InvoiceSuiteZfFxProviderBuilder.php
```

Class reference:

```text
horstoeko\invoicesuite\documents\providers\zffx\InvoiceSuiteZfFxProviderBuilder
```

Important scope note:

- This page lists the BT rules that are **currently covered by the documented builder annotations in InvoiceSuite**.
- It is therefore an implementation-oriented index, not a standalone reproduction of the EN 16931 specification.
- If additional builders, readers, or providers receive BT annotations later, this page should be extended accordingly.

Current totals covered by this page:

- Standard BT rules: **214**
- Extended `BT-X-*` rules: **415**
- Total annotated BT entries: **629**

# How to use this page

Each entry contains three main pieces of information plus a separate implementation line:

- **BT rule**: the business term identifier from the docblock annotation
- **Profile**: the minimum profile or availability level mentioned in the annotation
- **Description**: the textual explanation from the annotated parameter
- **Class::method(s)**: shown in a separate row directly below the main BT entry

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

<table>
  <colgroup>
    <col style="width: 20%;">
    <col style="width: 20%;">
    <col style="width: 60%;">
  </colgroup>
  <thead>
    <tr>
      <th align="left">BT rule</th>
      <th align="left">Profile</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><code>BT-1</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">The document no issued by the seller</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentNo()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-2-00</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Date of the document. The date when the document was issued by the seller</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDate()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-3</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">The type of the document</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentType()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-5</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Code for the invoice currency</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentCurrency()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-6</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Code for the tax currency</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTaxCurrency()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-7-00</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Date on which tax is due</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-8</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Code for the date on which tax is due</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-9</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Date by which payment is due</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-10</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">An identifier assigned by the buyer and used for internal routing</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-11</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Project number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProjectReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProjectReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-11-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Project name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProjectReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProjectReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-12</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Contract number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentContractReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentContractReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-13</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Buyers's order number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-14</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Seller's order confirmation number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-15</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Receipt notification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentReceivingAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentReceivingAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-16</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Shipping notification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDespatchAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentDespatchAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-17</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-17-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document type code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-18</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-18-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document type code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-18-1</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document reference-type code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-19</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Posting reference of the byuer</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPostingReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPostingReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-20</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Text description of the payment terms</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-20-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-21</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Qualification of the free text for the invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentNote()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentNote()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-21-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-22</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Free text containing unstructured information that is relevant to the invoice as a whole</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentNote()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentNote()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-25</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Identification of an invoice previously sent</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-26</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Date of the previous invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-27</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-28</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-29</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-29-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-29-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-30</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-30-1</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-31</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-31-0</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-32</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-32-0</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-33</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Further legal information that is relevant for the seller</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerDescription()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerDescription()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-34</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-34-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-35</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-36</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-37</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-38</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-39</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-40</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-41</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of contact person or department or office for the contact point. In CII, PersonName and DepartmentName are alternative representations of BT-41 and must not be used together (CII-SR-465).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-41-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of the department for the contact point. In CII, this is an alternative representation of BT-41 and must not be used together with PersonName (CII-SR-465).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-42</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-43</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-44</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-45</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-46</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-46-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-46-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-47</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-47-1</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-48</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-48-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-49</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-49-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-50</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-51</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-52</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-53</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-54</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-55</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-56</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of contact person or department or office for the contact point. In CII, PersonName and DepartmentName are alternative representations of BT-56 and must not be used together (CII-SR-466).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-56-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of the department for the contact point. In CII, this is an alternative representation of BT-56 and must not be used together with PersonName (CII-SR-466).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-57</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-58</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-59</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-60</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-60-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-60-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-61</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-61-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-62</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-63</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-63-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-64</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-65</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-66</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-67</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-68</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-69</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-70</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-71</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-71-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-71-1</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-72</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Actual delivery date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSupplyChainEvent()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-73</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Start of the billing period</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBillingPeriod()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBillingPeriod()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-74</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">End of the billing period</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBillingPeriod()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBillingPeriod()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-75</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-76</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-77</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-78</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-79</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-80</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-81</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Expected or used means of payment expressed as a code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-82</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Expected or used means of payment expressed in text form</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-83</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Text value used to link the payment to the invoice issued by the sellerA text value used to link the payment to the invoice issued by the seller</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-84</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Payment account identifier</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-84-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">National account number (not for SEPA)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-85</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of the payment account</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-86</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Identifier of the payment service provider</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsCreditTransferNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsCreditTransferNoSepa()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-87</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Primary account number (PAN) of the payment card</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsPaymentCard()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsPaymentCard()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-88</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of the payment card holder</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsPaymentCard()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsPaymentCard()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-89</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Identification of the mandate reference</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-90</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Creditor identifier</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentCreditorReferenceID()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentCreditorReferenceID()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-91</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Identifier of the account to be debited</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitNoSepa()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-92</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Amount of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-93</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The base amount that may be used in conjunction with the percentage of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-94</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-95</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Coded description of the tax category</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-95-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Coded description of the tax type</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-96</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Tax Rate (Percentage)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-97</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Reason given as a code for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-98</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Reason given in text form for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-99</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Amount of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-100</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">The base amount that may be used in conjunction with the percentage of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-101</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-104</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Reason given as a code for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-105</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Reason given in text form for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-106</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Sum of the net amounts of all invoice lines</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-107</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Sum of the discounts</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-108</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Sum of the charges</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-109</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Total invoice amount excluding sales tax</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-110</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Total amount of the invoice sales tax (in the invoice currency)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-111</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Total amount of the invoice sales tax (in the ledger currency)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-112</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Total invoice amount including sales tax</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-113</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Prepayment amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-114</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Rounding amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-115</code></td>
      <td valign="top">MINIMUM</td>
      <td valign="top">Payment amount due</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-116</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Tax base amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-117</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Tax total amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-118</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Coded description of the tax category</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-118-0</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Coded description of the tax type</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-119</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Tax Rate (Percentage)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-120</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Reason for tax exemption (free text)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-121</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Reason for tax exemption (Code)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-122</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-122-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document type code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-123</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document description</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-125</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Additional document attachment</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-126</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Identification of the position</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-127</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Text that contains unstructured information that is relevant to the invoice item</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNote()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionNote()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-128</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Object identification at the level on position-level</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalObjectReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalObjectReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-128-0</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Labelling of the object identifier</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalObjectReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalObjectReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-128-1</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Schema identifier, Type of identifier for an item on which the invoice item is based</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalObjectReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalObjectReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-129</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Invoiced quantity</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-130</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Invoiced quantity unit</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-131</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Net amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-132</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Buyer's order confirmation line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBuyerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionBuyerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-133</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Posting reference of the byuer</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionPostingReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionPostingReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-134</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Start of the billing period</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBillingPeriod()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-135</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">End of the billing period</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBillingPeriod()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-136</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Amount of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-137</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">The base amount that may be used in conjunction with the percentage of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-138</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-139</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Reason given in text form for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-140</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Reason given as a code for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-141</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Amount of the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-144</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Reason given in text form for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-145</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Reason given as a code for the surcharge or discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-146</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Unit price excluding sales tax after deduction of the discount on the item price</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-147</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Discount amount or charge amount on the item price. The UBL price mapping supports one discount with <code>newIsCharge=false</code>; <code>add...</code> replaces it rather than accumulating discounts.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-147-02</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Switch for charge/discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-148</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Unit price excluding sales tax before deduction of the discount on the item price. UBL stores it in <code>Price/AllowanceCharge/BaseAmount</code>; set the net price before the gross price and the price discount.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPrice()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-149</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Number of item units for which the price applies</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-149-1</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Number of item units for which the price applies</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPrice()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-150</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Unit code of the number of item units for which the price applies</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPrice()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-150-1</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Unit code of the number of item units for which the price applies</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPrice()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-151</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Coded description of the tax category</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-151-0</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Coded description of the tax type</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-152</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Tax Rate (Percentage)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-153</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Name of the product (product name)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-154</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Product description of the item, the item description makes it possible to describe the item</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-155</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Identifier assigned to the product by the seller</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-156</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Identifier assigned to the product by the buyer</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-157</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Product global id</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-157-1</code></td>
      <td valign="top">BASIC</td>
      <td valign="top">Type of the product global id</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-158</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Classification identifier</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-158-1</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Identifier for the identification scheme of the item classification</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-158-2</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Version of the identification scheme</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-159</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Code indicating the country the goods came from</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-160</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Name of the attribute or characteristic ("Colour")</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-161</code></td>
      <td valign="top">EN 16931</td>
      <td valign="top">Value of the attribute or characteristic ("Red")</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-162</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-163</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-164</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-165</code></td>
      <td valign="top">BASIC WL</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-216</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the account to be debited</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMean()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentMeanAsDirectDebitNoSepa()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentMeanAsDirectDebitNoSepa()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-340</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-340-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-348</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-349</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-350</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-351</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-352</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-353</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-354</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-367</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-367-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-375</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-376</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-377</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-378</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-379</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-380</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-381</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeAddress()</code></td>
    </tr>
  </tbody>
</table>
# Extended BT rules

The following table lists all annotated extended `BT-X-*` rules currently found in the codebase.

<table>
  <colgroup>
    <col style="width: 20%;">
    <col style="width: 20%;">
    <col style="width: 60%;">
  </colgroup>
  <thead>
    <tr>
      <th align="left">BT rule</th>
      <th align="left">Profile</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top"><code>BT-X-1-00</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Indicates that the document is a copy</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentIsCopy()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-2</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The documenttype as free text</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDescription()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-3-00</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Indicates that the document is a test</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentIsTest()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-4</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Language indicator. The language code in which the document was written</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentLanguage()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-5</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Code to classify the content of the free text of the invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentNote()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentNote()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-6-000</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Contractual due date of the document</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentCompleteDate()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-7</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-8</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type to specify whether the invoice line is</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-9</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Code to classify the content of the free text of the invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNote()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionNote()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-10</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Code for qualifying the free text for the invoice item</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNote()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionNote()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-11</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type (Code) of product characteristic</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-12</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Value of the characteristic (numerical measured)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-12-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Unit of value of the characteristic</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductCharacteristic()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductCharacteristic()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-15</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Product global id</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-15-1</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the product global id</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-16</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identifier assigned to the product by the seller</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-17</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identifier assigned to the product by the buyer</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-18</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the product (product name)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-19</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Product description of the item, the item description makes it possible to describe the item</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-20</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Quantity Quantity of the referenced product contained</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-20-1</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Unit code of the quantity of the referenced product contained</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-21</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBuyerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionBuyerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-22</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBuyerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionBuyerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-24</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionContractReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionContractReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-25</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionContractReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionContractReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-26</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Contract dateBuyer's order confirmation date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentContractReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentContractReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionContractReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionContractReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-27</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-29</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-30</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document type code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-31</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document attachment</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-32</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document reference-type code</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-33</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-34</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Discount or charge on the item price in percent</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-35</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Base amount of the discount or charge</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-36</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for discount or charge (free text)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-37</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax total amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-38</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Coded description of the tax type</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-39</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for tax exemption (free text)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-40</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Coded description of the tax category</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-41</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for tax exemption (Code)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-42</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax Rate (Percentage)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionNetPriceTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-43</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Ultimate customer order number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateCustomerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateCustomerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-44</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Ultimate customer order line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateCustomerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateCustomerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-45</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Ultimate customer order date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateCustomerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateCustomerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-46</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Charge Free quantity</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-46-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Charge Free quantity unit</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-47</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Package quantity</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-47-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Package quantity unit</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-48</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-49</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-49-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-50</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-51</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-51-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-52</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-54</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-54-1</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-55</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-56</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-57</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-65</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-65-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-66</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-66-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-67</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-68</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-68-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-69</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-70</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-70-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-71</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-72</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-72-1</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-73</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-74</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-75</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact pointThe party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-75-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-76</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-77</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-78</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-79</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-80</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-81</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-82</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-83</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-83-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-84</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-84-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-85</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top"></td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSupplyChainEvent()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-86</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Shipping notification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDespatchAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDespatchAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-87</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Shipping notification line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDespatchAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDespatchAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-88</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Shipping notification date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDespatchAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDespatchAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-89</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Receipt notification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReceivingAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReceivingAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-90</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Receipt notification line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReceivingAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReceivingAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-91</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Receipt notification date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReceivingAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReceivingAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-92</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Delivery slip number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDeliveryNoteReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDeliveryNoteReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-93</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Delivery slip line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDeliveryNoteReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDeliveryNoteReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-94</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Delivery slip date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionDeliveryNoteReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionDeliveryNoteReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-95</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax total amount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-96</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for tax exemption (free text)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-97</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for tax exemption (Code)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-99</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the posting reference</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionPostingReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionPostingReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-107</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-115</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-116</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-117</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-117-1</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-118</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-118-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-119</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-120</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-121</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-122</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-123</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-124</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-125</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-125-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-126</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-127</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-127-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-128</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-129</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-129-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-130</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-131</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-132</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-133</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-134</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-135</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-138</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name with which an article can be classified according to type or quality</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductClassification()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionProductClassification()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-143</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-143-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-145</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDeliveryTerms()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-146</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Seller's order confirmation date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-147</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-149</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-150</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top"></td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateCustomerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateCustomerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-151</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top"></td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateCustomerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateCustomerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-153</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-153-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-154</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-155</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-156</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-157</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-158</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-159</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-160</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-160-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-161</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-161-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-162</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-163</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-163-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-164</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-165</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-165-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-166</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-167</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-168</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-169</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-170</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-171</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-172</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-173</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-174</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-175</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-176</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-177</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-178</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-180</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-180-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-181</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-182</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-182-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-183</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-184</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-184-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-185</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-186</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-187</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-188</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-189</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-190</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-191</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-192</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-193</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-194</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-195</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-196</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-197</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-199</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification numberThe type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-199-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-200</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Shipping notification date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDespatchAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentDespatchAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-201</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Receipt notification date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentReceivingAdviceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentReceivingAdviceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-202</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Delivery slip number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDeliveryNoteReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentDeliveryNoteReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-203</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Delivery slip date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentDeliveryNoteReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentDeliveryNoteReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-205</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-206</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-206-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-207</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-208</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-208-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-209</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-210</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-211</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-212</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-213</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-214</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-215</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-216</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-217</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-218</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-219</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-220</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-221</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-222</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-222-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-223</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-223-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-224</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-225</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-225-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-226</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-227</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-227-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-228</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-229</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-230</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-231</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-232</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-233</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-234</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-235</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-236</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-237</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-238</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-239</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-240</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-241</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-241-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-242</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-242-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-243</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-244</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-245</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-246</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-247</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-248</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-249</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-250</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-251</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-252</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-253</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-254</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-255</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-256</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-256-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-257</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-257-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-264</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Further information of the billing period (Obsolete)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBillingPeriod()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBillingPeriod()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionBillingPeriod()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-271</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification of the service fee</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-272</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Amount of the service fee</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-273</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Coded description of the tax category</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-273-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Coded description of the tax type</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-274</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax Rate (Percentage)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentLogisticServiceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentLogisticServiceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-276</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Due date reference date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-277</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Maturity period (basis)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-278</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Maturity period (unit)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-279</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Base amount of the payment penalty</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-280</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Percentage of the payment penalty</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-281</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Amount of the payment penalty</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentPenaltyTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentPenaltyTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-282</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Due date reference date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-283</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Maturity period (basis)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-284</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Maturity period (unit)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-285</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Base amount of the payment discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-286</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Percentage of the payment discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-287</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Amount of the payment discount</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPaymentDiscountTermsInLastPaymentTerm()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPaymentDiscountTermsInLastPaymentTerm()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-290</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the posting reference</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPostingReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPostingReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-291</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Amount of the advance payment</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePayment()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePayment()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-292</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Date on which the advance payment was received</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePayment()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePayment()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-293</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax amount included in the advance payment</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-294</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Coded description of the tax type</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-295</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for tax exemption (free text)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-296</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Coded description of the tax category</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-297</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason for tax exemption (code)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-298</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax rate (percentage)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSpecifiedAdvancePaymentIncludedTradeTax()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-299</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional document description</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionAdditionalReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionAdditionalReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-301</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">ID of the product (product id, Order-X interoperable)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-304</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification of the parent position</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPosition()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-305</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">ID of the product (product id, Order-X interoperable)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-308</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">ID of the product (product id, Order-X interoperable)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-309</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Id assigned by the industry</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code><br><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionReferencedProduct()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionReferencedProduct()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-310</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuotationReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionQuotationReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-311</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuotationReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionQuotationReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-312</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Buyer's order confirmation date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuotationReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionQuotationReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-313</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reason code for discount or charge (free text)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionGrossPriceAllowanceCharge()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionGrossPriceAllowanceCharge()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-327</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Sum of the charges</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-328</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Sum of the discounts</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-329</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Total amount of the line (in the invoice currency)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-330</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Total invoice line amount including sales tax</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSummation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-331</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification of an invoice previously sent</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-332</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type code of previous invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-333</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Date of the previous invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-334</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Additional information about the buyer/customer party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerDescription()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-335</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-336</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-337</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-338</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-338-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-339</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-339-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-341</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-341-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-342</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-343</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-344</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-345</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-346</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-362</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-363</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-364</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-365</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-365-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-366</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-366-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-368</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-368-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-369</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-370</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-372</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-373</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-374</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-396</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-397</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-398</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-399</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-400</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-401</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-402</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-403</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Quotation numberquotation number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentQuotationReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentQuotationReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-404</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Quotation datequotation date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentQuotationReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentQuotationReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-406</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-407</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-408</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-409</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-409-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-410</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-410-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-411</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Tax identification number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-411-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentTaxRegistration()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentTaxRegistration()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-412</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-412-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-413</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-414</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-416</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-417</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-418</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-419</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-420</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-421</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-422</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-423</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-424</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-425</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-468</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayeeRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayeeRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-476</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The full formal name under which the party is registered</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerName()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerName()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-477</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name by which the party is known, if different from the party's name</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-478</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">An identifier of the party. In many systems, identification is key information.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-479</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">A global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-479-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the global identifier of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerGlobalId()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerGlobalId()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-480</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-480-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the identification number of the legal registration of the party</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerLegalOrganisation()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerLegalOrganisation()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-482</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-482-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The type for the party's electronic address</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerCommunication()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerCommunication()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-483</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-484</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of contact person or department or office for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-485</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the department for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-487</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Telephone number for the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-488</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Fax number of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-489</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">E-Mail address of the contact point</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerContact()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerContact()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-497</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Zip code of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-498</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">The main line in the address. This is usually the street name and house number or the post office box.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-499</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-500</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-501</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Name of the city or municipality in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-502</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Country in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-503</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Region or federal state in which the party's address is located</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPayerAddress()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPayerAddress()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-533</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Unique model identifier of the product</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-534</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Batch (lot) identifier of the product</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-535</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Brand name of the product</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-536</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Model name of the product</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionProductDetails()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-537</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Seller's order confirmation number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSellerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionSellerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-538</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Seller's order confirmation line number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSellerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionSellerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-539</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Seller's order confirmation date</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionSellerOrderReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionSellerOrderReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-540</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Identification of an invoice line previously sent</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-541</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionShipToRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionShipToRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-542</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionUltimateShipToRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentPositionUltimateShipToRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-543</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-544</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-545</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSalesAgentRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSalesAgentRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-546</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerTaxRepresentativeRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerTaxRepresentativeRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-547</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSellerTaxRepresentativeRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentSellerTaxRepresentativeRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-548</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentProductEndUserRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentProductEndUserRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-549</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentBuyerAgentRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentBuyerAgentRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-550</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipToRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipToRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-551</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentUltimateShipToRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentUltimateShipToRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-552</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentShipFromRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentShipFromRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-553</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoicerRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoicerRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-554</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Party role code (UNTDID 3035)</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceeRoleCode()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceeRoleCode()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-555</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type code of previous invoice</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentInvoiceReference()</code><br><code>InvoiceSuiteZfFxProviderBuilder::addDocumentInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-558</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Reference number</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-559</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Type of the referenced document</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-560</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Issue date of the reference</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentSpecifiedAdvancePaymentInvoiceReference()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-561</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Per Package unit quantity</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
    <tr>
      <td valign="top"><code>BT-X-561-0</code></td>
      <td valign="top">EXTENDED</td>
      <td valign="top">Per Package unit quantity unit</td>
    </tr>
    <tr>
      <td colspan="3" valign="top"><code>InvoiceSuiteZfFxProviderBuilder::setDocumentPositionQuantities()</code></td>
    </tr>
  </tbody>
</table>
# Profile support matrix

The following matrices show from which ZUGFeRD / Factur-X profile level each annotated BT rule is available. A check mark means that the rule is available in that profile and all higher profiles.

## Standard BT rules matrix

| BT rule | MINIMUM | BASIC WL | BASIC | EN 16931 | EXTENDED |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `BT-1` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-2-00` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-3` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-5` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-6` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-7-00` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-8` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-9` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-10` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-11` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-11-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-12` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-13` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-14` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-15` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-16` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-17` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-17-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-18` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-18-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-18-1` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-19` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-20` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-20-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-21` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-21-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-22` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-25` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-26` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-27` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-28` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-29` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-29-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-29-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-30` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-30-1` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-31` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-31-0` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-32` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-32-0` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-33` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-34` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-34-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-35` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-36` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-37` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-38` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-39` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-40` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-41` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-41-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-42` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-43` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-44` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-45` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-46` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-46-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-46-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-47` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-47-1` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-48` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-48-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-49` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-49-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-50` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-51` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-52` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-53` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-54` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-55` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-56` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-56-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-57` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-58` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-59` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-60` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-60-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-60-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-61` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-61-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-62` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-63` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-63-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-64` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-65` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-66` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-67` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-68` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-69` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-70` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-71` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-71-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-71-1` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-72` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-73` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-74` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-75` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-76` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-77` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-78` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-79` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-80` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-81` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-82` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-83` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-84` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-84-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-85` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-86` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-87` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-88` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-89` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-90` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-91` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-92` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-93` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-94` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-95` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-95-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-96` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-97` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-98` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-99` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-100` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-101` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-104` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-105` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-106` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-107` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-108` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-109` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-110` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-111` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-112` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-113` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-114` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-115` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-116` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-117` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-118` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-118-0` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-119` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-120` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-121` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-122` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-122-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-123` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-125` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-126` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-127` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-128` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-128-0` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-128-1` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-129` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-130` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-131` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-132` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-133` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-134` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-135` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-136` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-137` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-138` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-139` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-140` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-141` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-144` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-145` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-146` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-147` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-147-02` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-148` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-149` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-149-1` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-150` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-150-1` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-151` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-151-0` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-152` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-153` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-154` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-155` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-156` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-157` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-157-1` | :x: | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-158` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-158-1` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-158-2` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-159` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-160` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-161` | :x: | :x: | :x: | :white_check_mark: | :white_check_mark: |
| `BT-162` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-163` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-164` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-165` | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `BT-216` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-340` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-340-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-348` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-349` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-350` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-351` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-352` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-353` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-354` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-367` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-367-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-375` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-376` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-377` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-378` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-379` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-380` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-381` | :x: | :x: | :x: | :x: | :white_check_mark: |
## Extended BT rules matrix

| BT rule | MINIMUM | BASIC WL | BASIC | EN 16931 | EXTENDED |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `BT-X-1-00` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-2` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-3-00` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-4` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-5` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-6-000` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-7` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-8` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-9` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-10` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-11` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-12` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-12-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-15` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-15-1` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-16` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-17` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-18` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-19` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-20` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-20-1` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-21` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-22` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-24` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-25` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-26` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-27` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-29` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-30` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-31` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-32` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-33` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-34` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-35` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-36` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-37` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-38` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-39` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-40` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-41` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-42` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-43` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-44` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-45` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-46` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-46-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-47` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-47-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-48` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-49` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-49-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-50` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-51` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-51-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-52` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-54` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-54-1` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-55` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-56` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-57` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-65` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-65-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-66` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-66-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-67` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-68` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-68-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-69` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-70` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-70-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-71` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-72` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-72-1` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-73` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-74` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-75` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-75-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-76` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-77` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-78` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-79` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-80` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-81` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-82` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-83` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-83-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-84` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-84-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-85` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-86` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-87` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-88` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-89` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-90` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-91` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-92` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-93` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-94` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-95` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-96` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-97` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-99` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-107` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-115` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-116` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-117` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-117-1` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-118` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-118-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-119` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-120` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-121` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-122` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-123` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-124` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-125` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-125-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-126` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-127` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-127-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-128` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-129` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-129-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-130` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-131` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-132` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-133` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-134` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-135` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-138` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-143` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-143-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-145` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-146` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-147` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-149` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-150` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-151` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-153` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-153-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-154` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-155` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-156` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-157` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-158` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-159` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-160` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-160-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-161` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-161-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-162` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-163` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-163-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-164` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-165` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-165-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-166` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-167` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-168` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-169` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-170` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-171` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-172` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-173` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-174` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-175` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-176` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-177` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-178` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-180` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-180-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-181` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-182` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-182-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-183` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-184` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-184-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-185` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-186` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-187` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-188` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-189` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-190` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-191` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-192` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-193` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-194` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-195` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-196` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-197` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-199` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-199-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-200` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-201` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-202` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-203` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-205` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-206` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-206-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-207` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-208` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-208-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-209` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-210` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-211` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-212` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-213` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-214` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-215` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-216` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-217` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-218` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-219` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-220` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-221` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-222` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-222-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-223` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-223-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-224` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-225` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-225-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-226` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-227` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-227-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-228` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-229` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-230` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-231` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-232` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-233` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-234` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-235` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-236` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-237` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-238` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-239` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-240` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-241` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-241-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-242` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-242-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-243` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-244` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-245` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-246` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-247` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-248` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-249` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-250` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-251` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-252` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-253` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-254` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-255` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-256` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-256-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-257` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-257-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-264` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-271` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-272` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-273` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-273-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-274` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-276` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-277` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-278` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-279` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-280` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-281` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-282` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-283` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-284` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-285` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-286` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-287` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-290` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-291` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-292` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-293` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-294` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-295` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-296` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-297` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-298` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-299` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-301` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-304` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-305` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-308` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-309` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-310` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-311` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-312` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-313` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-327` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-328` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-329` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-330` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-331` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-332` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-333` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-334` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-335` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-336` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-337` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-338` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-338-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-339` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-339-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-341` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-341-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-342` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-343` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-344` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-345` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-346` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-362` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-363` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-364` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-365` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-365-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-366` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-366-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-368` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-368-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-369` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-370` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-372` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-373` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-374` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-396` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-397` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-398` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-399` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-400` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-401` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-402` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-403` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-404` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-406` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-407` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-408` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-409` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-409-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-410` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-410-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-411` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-411-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-412` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-412-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-413` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-414` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-416` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-417` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-418` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-419` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-420` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-421` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-422` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-423` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-424` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-425` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-468` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-476` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-477` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-478` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-479` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-479-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-480` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-480-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-482` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-482-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-483` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-484` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-485` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-487` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-488` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-489` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-497` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-498` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-499` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-500` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-501` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-502` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-503` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-533` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-534` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-535` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-536` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-537` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-538` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-539` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-540` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-541` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-542` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-543` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-544` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-545` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-546` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-547` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-548` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-549` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-550` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-551` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-552` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-553` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-554` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-555` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-558` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-559` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-560` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-561` | :x: | :x: | :x: | :x: | :white_check_mark: |
| `BT-X-561-0` | :x: | :x: | :x: | :x: | :white_check_mark: |
