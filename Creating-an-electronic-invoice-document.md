# Creating an electronic invoice document

<!-- omit in toc -->
## Table of contents

- [Creating an electronic invoice document](#creating-an-electronic-invoice-document)
  - [Information](#information)
  - [Overview](#overview)
  - [Before you start](#before-you-start)
  - [Choose the target format](#choose-the-target-format)
  - [Workflow A: build the invoice step by step](#workflow-a-build-the-invoice-step-by-step)
    - [1. Create the builder](#1-create-the-builder)
    - [2. Fill the document header](#2-fill-the-document-header)
    - [3. Add seller and buyer data](#3-add-seller-and-buyer-data)
      - [Seller data](#seller-data)
      - [Buyer data](#buyer-data)
    - [4. Add delivery, references, taxes, payment information, and totals](#4-add-delivery-references-taxes-payment-information-and-totals)
      - [Delivery date](#delivery-date)
      - [Buyer reference](#buyer-reference)
      - [Tax breakdown](#tax-breakdown)
      - [Payment terms and payment means](#payment-terms-and-payment-means)
      - [Document totals](#document-totals)
    - [5. Add invoice lines](#5-add-invoice-lines)
      - [First line item](#first-line-item)
      - [Second line item](#second-line-item)
    - [6. Save the XML document](#6-save-the-xml-document)
  - [Workflow B: build the invoice from DTOs](#workflow-b-build-the-invoice-from-dtos)
    - [1. Create the document header DTO](#1-create-the-document-header-dto)
    - [2. Add invoice line DTOs](#2-add-invoice-line-dtos)
    - [3. Generate the document from the DTO structure](#3-generate-the-document-from-the-dto-structure)
  - [How to read the BT annotations in the Factur-X / ZUGFeRD builder](#how-to-read-the-bt-annotations-in-the-factur-x--zugferd-builder)
    - [Why these annotations are helpful](#why-these-annotations-are-helpful)
    - [Important limitation](#important-limitation)
  - [Which workflow should you use?](#which-workflow-should-you-use)
  - [Practical advice](#practical-advice)

## Information

This page explains how to generate an electronic invoice with InvoiceSuite.

The examples on this page are based on the provided sample files:

- `01_BuildInvoice.php`
- `01_BuildInvoiceFromDTO.php`

Both examples use the provider `zffxcomfort`, which generates a **Factur-X / ZUGFeRD COMFORT** invoice document. The same overall workflow also applies to other providers, although available methods, supported features, and profile restrictions may differ.

## Overview

InvoiceSuite generates electronic invoices through `InvoiceSuiteDocumentBuilder`.

There are two common ways to create a document:

1. **Use the builder directly**
   - You create a builder for a specific provider.
   - You call builder methods such as `setDocumentNo()`, `setDocumentSellerName()`, `addDocumentTax()`, and `addDocumentPosition()`.
   - This is the best way to learn the API and gives you full procedural control.

2. **Build a DTO structure first**
   - You fill an `InvoiceSuiteDocumentHeaderDTO` and related DTO objects.
   - You pass the DTO structure to `createFromDTO()`.
   - This is often the better choice if your application already works with its own business objects or data transfer objects.

The examples below use both approaches.

## Before you start

Make sure your project loads Composer's autoloader:

```php
require __DIR__ . '/../vendor/autoload.php';
```

In the provided examples, a helper file is also loaded:

```php
require __DIR__ . '/00_ExampleHelpers.php';
```

This helper is not required by InvoiceSuite itself. It is only part of the example setup.

## Choose the target format

The first step is always to decide which output format you want to generate.

You do that by selecting the provider unique ID:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

In the sample files, `zffxcomfort` is used, which means:

- syntax family: **Factur-X / ZUGFeRD**
- profile: **COMFORT**

Other providers are selected in the same way, for example:

```php
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('fatturapa');
```

The selected provider determines:

- the target XML syntax
- the supported business terms
- the serializer configuration
- profile-dependent restrictions
- optional PDF and validation capabilities

## Workflow A: build the invoice step by step

This workflow is based on `01_BuildInvoice.php`.

It is the most direct way to understand how invoice creation works in InvoiceSuite: you create the document first, then fill it section by section.

### 1. Create the builder

Start by creating a builder for the required format:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

At this point, InvoiceSuite creates the internal root document structure for the selected provider.

### 2. Fill the document header

The sample starts with the basic invoice metadata:

```php
use horstoeko\invoicesuite\codelists\InvoiceSuiteCodelistCurrencyCodes;

$documentBuilder->setDocumentNo('471102');
$documentBuilder->setDocumentType('380');
$documentBuilder->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'));
$documentBuilder->addDocumentNote('Rechnung gemäß Bestellung vom 01.11.2024.');
$documentBuilder->addDocumentNote(
    "Lieferant GmbH\nLieferantenstraße 20\n80333 München\nDeutschland\nGeschäftsführer: Hans Muster\nHandelsregisternummer: H A 123\n",
    newSubjectCode: 'REG'
);
$documentBuilder->setDocumentCurrency(InvoiceSuiteCodelistCurrencyCodes::EURO->value);
$documentBuilder->setDocumentTaxCurrency(InvoiceSuiteCodelistCurrencyCodes::POUND_STERLING->value);
```

This is a good sequence to follow in your own code:

- document number
- document type
- document date
- invoice notes
- invoice currency
- optional tax currency

For **Factur-X / ZUGFeRD**, the builder docblocks already expose the relevant BT references for these methods:

- `setDocumentNo()` → **BT-1**
- `setDocumentType()` → **BT-3**
- `setDocumentDate()` → **BT-2-00**
- `addDocumentNote()` → **BT-22**, optionally **BT-21** and **BT-X-5**
- `setDocumentCurrency()` → **BT-5**
- `setDocumentTaxCurrency()` → **BT-6**

The second note in the example is especially useful because it shows that a note can be qualified with a subject code:

```php
$documentBuilder->addDocumentNote(
    "...",
    newSubjectCode: 'REG'
);
```

That is more expressive than adding unqualified free text only.

### 3. Add seller and buyer data

Once the document header is in place, the sample adds the trading parties.

#### Seller data

```php
$documentBuilder->setDocumentSellerId('549910');
$documentBuilder->setDocumentSellerGlobalId('4000001123452', '0088');
$documentBuilder->setDocumentSellerName('Lieferant GmbH');
$documentBuilder->setDocumentSellerAddress(
    newPostcode: '80333',
    newAddressLine1: 'Lieferantenstraße 20',
    newCity: 'München',
    newCountryId: 'DE'
);
$documentBuilder->addDocumentSellerTaxRegistration('FC', '201/113/40209');
$documentBuilder->addDocumentSellerTaxRegistration('VA', 'DE123456789');
$documentBuilder->addDocumentSellerContact('Hans Meier', '', '+49-800-1234567-0', '+49-800-1234567-1', 'hm@seller.de');
$documentBuilder->addDocumentSellerCommunication('EM', 'info@seller.de');
```

This excerpt is a good illustration of how InvoiceSuite separates party information into logical groups:

- identifiers
- party name
- postal address
- tax registrations
- contact person
- electronic communication

Relevant Factur-X / ZUGFeRD BT references include:

- `setDocumentSellerName()` → **BT-27**
- `setDocumentSellerAddress()` → **BT-35**, **BT-36**, **BT-37**, **BT-38**, **BT-39**, **BT-40**
- `addDocumentSellerTaxRegistration()` → **BT-31** and related identification elements, depending on usage

#### Buyer data

```php
$documentBuilder->setDocumentBuyerId('GE2020211');
$documentBuilder->setDocumentBuyerName('Kunden AG Mitte');
$documentBuilder->setDocumentBuyerAddress(
    newPostcode: '69876',
    newAddressLine1: 'Kundenstraße 15',
    newCity: 'Frankfurt',
    newCountryId: 'DE'
);
$documentBuilder->addDocumentBuyerCommunication('EM', 'info@buyer.de');
```

This mirrors the seller structure and keeps the document model predictable.

Important BT references here are:

- `setDocumentBuyerName()` → **BT-44**
- `setDocumentBuyerAddress()` → **BT-50**, **BT-51**, **BT-52**, **BT-53**, **BT-54**, **BT-55**

### 4. Add delivery, references, taxes, payment information, and totals

The next part of the sample fills the commercial data that turns the header into a complete invoice.

#### Delivery date

```php
$documentBuilder->setDocumentSupplyChainEvent(
    DateTime::createFromFormat('Ymd', '20241114')
);
```

In the Factur-X / ZUGFeRD builder, this maps to **BT-72**.

#### Buyer reference

```php
$documentBuilder->setDocumentBuyerReference('0814-4711');
```

This corresponds to **BT-10**.

This field is particularly important in public-sector and XRechnung-related scenarios, where the buyer reference may be required for routing.

#### Tax breakdown

The sample adds two tax summary entries:

```php
$documentBuilder->addDocumentTax(
    newTaxAmount: 19.25,
    newTaxType: 'VAT',
    newBasisAmount: 275.00,
    newTaxCategory: 'S',
    newTaxPercent: 7.00
);

$documentBuilder->addDocumentTax(
    newTaxAmount: 37.62,
    newTaxType: 'VAT',
    newBasisAmount: 198.00,
    newTaxCategory: 'S',
    newTaxPercent: 19.00
);
```

This is a good example because it shows that the invoice-level tax section normally contains one entry per tax combination.

For Factur-X / ZUGFeRD, the corresponding business terms are typically:

- **BT-116** tax base amount
- **BT-117** tax amount
- **BT-118** tax category code
- **BT-118-0** tax type code
- **BT-119** tax rate

#### Payment terms and payment means

The sample then adds payment instructions:

```php
$documentBuilder->addDocumentPaymentTerm(
    'Zahlbar innerhalb 30 Tagen netto bis 15.12.2024, 3% Skonto innerhalb 10 Tagen bis 25.11.2024'
);

$documentBuilder->setDocumentPaymentMean(
    newTypeCode: '59',
    newBuyerIban: 'DE02120300000000202051',
    newMandate: '287982197798127'
);

$documentBuilder->setDocumentPaymentCreditorReferenceID('94467863782647362');
```

That example is pedagogically useful because it clearly separates three concepts:

- the **payment terms text**
- the **payment means**
- the **creditor reference**

Relevant BT references from the Factur-X / ZUGFeRD builder are:

- `addDocumentPaymentTerm()` → **BT-20**, optionally **BT-9** and **BT-89**
- `setDocumentPaymentMean()` → **BT-81**, **BT-83**, **BT-84**, **BT-86**, **BT-89**, **BT-91** depending on which fields are filled
- `setDocumentPaymentCreditorReferenceID()` → **BT-90**

#### Document totals

Finally, the invoice-level monetary totals are set:

```php
$documentBuilder->setDocumentSummation(
    newNetAmount: 473.00,
    newChargeTotalAmount: 0.00,
    newDiscountTotalAmount: 0.00,
    newTaxBasisAmount: 473.00,
    newTaxTotalAmount: 56.87,
    newTaxTotalAmount2: 49.00,
    newGrossAmount: 529.87,
    newPrepaidAmount: 0.00,
    newDueAmount: 529.87
);
```

This part is essential because many validators and receiving systems expect the document totals to be present and internally consistent.

Important BT references include:

- **BT-106** sum of invoice line net amounts
- **BT-107** total discounts
- **BT-108** total charges
- **BT-109** tax basis total
- **BT-110** tax total
- **BT-111** tax total in accounting currency
- **BT-112** invoice total with VAT
- **BT-113** prepaid amount
- **BT-115** amount due

### 5. Add invoice lines

After the invoice header is complete, the sample adds the invoice lines.

The workflow always follows the same pattern:

1. create the line with `addDocumentPosition()`
2. fill the product data
3. set prices
4. set quantity
5. set line tax
6. set line totals

#### First line item

```php
$documentBuilder->addDocumentPosition('1');

$documentBuilder->setDocumentPositionProductDetails(
    newProductGlobalId: '4012345001235',
    newProductGlobalIdType: '0160',
    newProductSellerId: 'TB100A4',
    newProductName: 'Trennblätter A4'
);

$documentBuilder->setDocumentPositionGrossPrice(9.9000);
$documentBuilder->setDocumentPositionNetPrice(9.9000);
$documentBuilder->setDocumentPositionQuantities(20.0000, 'H87');
$documentBuilder->setDocumentPositionTax(
    newTaxCategory: 'S',
    newTaxType: 'VAT',
    newTaxPercent: 19.0
);
$documentBuilder->setDocumentPositionSummation(198.00);
```

This line already shows the standard structure of an invoice item in InvoiceSuite.

Relevant Factur-X / ZUGFeRD BT references include:

- `addDocumentPosition()` → **BT-126**
- `setDocumentPositionProductDetails()` → **BT-153**, **BT-155**, **BT-157**, **BT-157-1**
- `setDocumentPositionGrossPrice()` → **BT-148**
- `setDocumentPositionNetPrice()` → **BT-146**
- `setDocumentPositionQuantities()` → **BT-129**, **BT-130**
- `setDocumentPositionTax()` → **BT-151**, **BT-151-0**, **BT-152**
- `setDocumentPositionSummation()` → **BT-131**

#### Second line item

The second sample line follows the same pattern but uses a different tax rate:

```php
$documentBuilder->addDocumentPosition('2');

$documentBuilder->setDocumentPositionProductDetails(
    newProductGlobalId: '4000050986428',
    newProductGlobalIdType: '0160',
    newProductSellerId: 'ARNR2',
    newProductName: 'Joghurt Banane'
);

$documentBuilder->setDocumentPositionGrossPrice(5.5000);
$documentBuilder->setDocumentPositionNetPrice(5.5000);
$documentBuilder->setDocumentPositionQuantities(50.0000, 'H87');
$documentBuilder->setDocumentPositionTax(
    newTaxCategory: 'S',
    newTaxType: 'VAT',
    newTaxPercent: 7.0
);
$documentBuilder->setDocumentPositionSummation(275.00);
```

This is a good reminder that line taxes and invoice tax summaries must match each other logically.

### 6. Save the XML document

At the end of the sample, the generated invoice is saved to disk:

```php
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice.xml');
```

That is usually the last step of the generation workflow.

## Workflow B: build the invoice from DTOs

This workflow is based on `01_BuildInvoiceFromDTO.php`.

Instead of calling builder methods one by one, it first creates a complete DTO graph and then asks the builder to transform that DTO structure into the provider-specific document format.

This is often the cleaner approach in larger business applications.

### 1. Create the document header DTO

The example begins with a large `InvoiceSuiteDocumentHeaderDTO` chain:

```php
$dtoDocumentHeader = (new InvoiceSuiteDocumentHeaderDTO())
    ->setNumber('R87654321012345')
    ->setDescription('WARENRECHNUNG')
    ->setType(InvoiceSuiteCodelistDocumentTypes::COMMERCIAL_INVOICE->value)
    ->setDate(DateTime::createFromFormat('Ymd', '20241115'))
    ->addNote(new InvoiceSuiteNoteDTO('Es bestehen Rabatt- oder Bonusvereinbarungen.', 'ST3', 'AAK'))
    ->addNote(new InvoiceSuiteNoteDTO('Der Verkäufer bleibt Eigentümer der Waren bis zu vollständigen Erfüllung der Kaufpreisforderung.', 'EEV', 'AAJ'))
    ->setCurrency(InvoiceSuiteCodelistCurrencyCodes::EURO->value)
    ->addBuyerReference((new InvoiceSuiteIdDTO())
        ->setId('SomeRef'))
    ->setSellerParty((new InvoiceSuitePartyDTO())
        ->addId((new InvoiceSuiteIdDTO())
            ->setId('549910'))
        ->addGlobalId((new InvoiceSuiteIdDTO())
            ->setId('4333741000005')
            ->setIdType('0088'))
        ->addName('MUSTERLIEFERANT GMBH'))
    ->setBuyerParty((new InvoiceSuitePartyDTO())
        ->addId((new InvoiceSuiteIdDTO())
            ->setId('009420'))
        ->addName('MUSTER-KUNDE GMBH'));
```

This shows the core idea of the DTO workflow very well:

- the invoice header is represented as a business object
- nested structures are added as nested DTOs
- the code is independent from the target XML syntax

The full example goes much further and also includes:

- multiple notes
- seller, buyer, ship-to, and invoicee parties
- tax rows
- document-level allowances and service charges
- payment terms with discount periods
- document summation

### 2. Add invoice line DTOs

The example then creates invoice line DTOs separately and adds them to the header.

A shortened excerpt from the first line looks like this:

```php
$dtoDocumentPositionOne = (new InvoiceSuiteDocumentPositionDTO())
    ->setLineId('1')
    ->setProduct((new InvoiceSuiteProductDTO())
        ->setGlobalId((new InvoiceSuiteIdDTO())
            ->setId('4123456000014')
            ->setIdType('0160'))
        ->setSellerId('ZS997')
        ->setName('Zitronensäure 100ml'))
    ->setGrossPrice((new InvoiceSuitePriceGrossDTO())
        ->setAmount(1.0000))
    ->setNetPrice((new InvoiceSuitePriceNetDTO())
        ->setAmount(1.0000))
    ->setQuantityBilled((new InvoiceSuiteQuantityDTO())
        ->setQuantity(100.0000)
        ->setQuantityUnit('H87'))
    ->addTax((new InvoiceSuiteTaxDTO())
        ->setCategory('S')
        ->setType('VAT')
        ->setPercent(19.0))
    ->setSummation((new InvoiceSuitesummationLineDTO())
        ->setNetAmount(100.00));
```

That structure is especially useful when your application already has a clear separation between:

- invoice header data
- line item data
- party data
- monetary totals
- tax and payment information

The DTO example is also valuable because it demonstrates more advanced data scenarios than the direct builder example, such as:

- line-level allowance charges
- package quantities
- referenced products
- free-of-charge line items
- mixed VAT rates within one document

### 3. Generate the document from the DTO structure

After all DTOs have been created, the actual document generation becomes very compact:

```php
$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
$documentBuilder->createFromDTO($dtoDocumentHeader);
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice_2.xml');
```

This is one of the main strengths of the DTO approach: the provider-specific XML creation is reduced to a single transformation step.

The example also validates the result afterwards:

```php
validateInvoiceSuiteDocumentBuilder($documentBuilder);
```

That helper is part of the sample code, not of the required core workflow, but validating generated invoices is generally a very good idea.

## How to read the BT annotations in the Factur-X / ZUGFeRD builder

The Factur-X / ZUGFeRD builders are documented with BT references directly in their PHPDoc blocks.

Example:

```php
/**
 * Sets the new document number (e.g. invoice number)
 *
 * @param null|string $newDocumentNo __BT-1, From MINIMUM__ The document no issued by the seller
 */
public function setDocumentNo(?string $newDocumentNo = null): static
```

These annotations are extremely useful when implementing or reviewing invoice generation.

They can be read as follows:

- **BT-1**
  - The method writes business term BT-1.
- **From MINIMUM**
  - The field is already available from the MINIMUM profile onward.
- **Description text**
  - The docblock explains the business meaning of the field.

Another example:

```php
/**
 * Add a note to the document
 *
 * @param null|string $newContent     __BT-22, From BASIC WL__ Free text containing unstructured information that is relevant to the invoice as a whole
 * @param null|string $newContentCode __BT-X-5, From EXTENDED__ Code to classify the content of the free text of the invoice
 * @param null|string $newSubjectCode __BT-21, From BASIC WL__ Qualification of the free text for the invoice
 */
```

This tells you that:

- the note text itself belongs to **BT-22**
- the note subject belongs to **BT-21**
- the content classification code is an **extended** term

### Why these annotations are helpful

They make it much easier to:

- map legal or standard documentation to API methods
- understand profile-specific restrictions
- see whether a field is available in MINIMUM, BASIC, BASIC WL, EN 16931, or EXTENDED
- document your own invoice generation code consistently

### Important limitation

These BT annotations are especially valuable for the **Factur-X / ZUGFeRD** builders.

You should not assume that every provider uses the same BT notation in the same way. Other providers may expose different terminology, different structures, or different levels of inline documentation.

## Which workflow should you use?

Use the **direct builder workflow** if:

- you want to understand the provider API step by step
- you build documents procedurally
- you want very explicit control over each section

Use the **DTO workflow** if:

- your application already has a business object model
- you want to separate data collection from XML generation
- you want a format-independent preparation layer
- you expect to support multiple output formats later

Both workflows are valid and supported.

## Practical advice

- Start with one provider and one realistic sample invoice.
- Fill the header first, then parties, then payment/tax information, then line items.
- Keep invoice-level taxes and line-level taxes logically consistent.
- Save and validate test documents early.
- For Factur-X / ZUGFeRD, use the BT annotations in the builder docblocks as a guide when deciding which builder method maps to which business term.
- If your application already works with structured data objects, prefer `createFromDTO()`.
