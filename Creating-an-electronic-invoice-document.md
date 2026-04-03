# Creating an electronic invoice document

This page explains how to generate an electronic invoice with InvoiceSuite.

The examples on this page are based on the provided Factur-X / ZUGFeRD **COMFORT** examples and use `InvoiceSuiteDocumentBuilder` directly or through the DTO layer.

Although the code snippets below use `zffxcomfort`, the general workflow is the same for other providers as well. In most cases, only the provider unique ID changes.

<!-- omit in toc -->
## Table of contents

- [Overview](#overview)
- [Choosing the target format](#choosing-the-target-format)
- [Approach 1: build the document step by step](#approach-1-build-the-document-step-by-step)
  - [1. Create the builder](#1-create-the-builder)
  - [2. Set the document header](#2-set-the-document-header)
  - [3. Set seller and buyer data](#3-set-seller-and-buyer-data)
  - [4. Add delivery, references, taxes, payment terms, and totals](#4-add-delivery-references-taxes-payment-terms-and-totals)
  - [5. Add invoice lines](#5-add-invoice-lines)
  - [6. Save the generated XML](#6-save-the-generated-xml)
- [Approach 2: build the document from DTOs](#approach-2-build-the-document-from-dtos)
  - [1. Create the document header DTO](#1-create-the-document-header-dto)
  - [2. Create the line item DTOs](#2-create-the-line-item-dtos)
  - [3. Generate the document from the DTO](#3-generate-the-document-from-the-dto)
- [How to read the BT annotations in the Factur-X / ZUGFeRD builder](#how-to-read-the-bt-annotations-in-the-factur-x--zugferd-builder)
- [Which approach should you use?](#which-approach-should-you-use)
- [Practical tips](#practical-tips)
- [Complete example files](#complete-example-files)

## Overview

InvoiceSuite creates electronic invoices through the central class `InvoiceSuiteDocumentBuilder`.

There are two common ways to build a document:

1. **Step by step with builder methods**
   - You create a builder for a target provider.
   - You call methods such as `setDocumentNo()`, `setDocumentSellerName()`, `addDocumentTax()`, and `addDocumentPosition()`.
   - This is a good approach when you want full control over the document while building it.

2. **From a neutral DTO model**
   - You fill an `InvoiceSuiteDocumentHeaderDTO` and the related DTO objects.
   - You pass the DTO structure to `createFromDTO()`.
   - This is a good approach when your application already works with its own domain or transfer objects.

In both cases, the result is an electronic invoice document in the format defined by the selected provider.

## Choosing the target format

The first decision is always: **Which document format should be generated?**

You select the target format by using the provider unique ID.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

In this example, the target format is **Factur-X / ZUGFeRD COMFORT**.

Other providers can be selected in the same way, for example:

```php
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('fatturapa');
```

This provider selection is important because it defines:

- the target XML syntax
- the supported business terms
- the serializer configuration
- optional profile restrictions
- optional PDF and validation behavior

## Approach 1: build the document step by step

This approach is based on the example file `01_BuildInvoice.php`.

It is the most direct and often the easiest way to understand how the builder works.

### 1. Create the builder

Start by creating a builder for the target format:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

At this point, InvoiceSuite creates the internal document structure for the selected provider.

### 2. Set the document header

Next, set the basic document information:

```php
use horstoeko\invoicesuite\codelists\InvoiceSuiteCodelistCurrencyCodes;

$documentBuilder->setDocumentNo('471102');
$documentBuilder->setDocumentType('380');
$documentBuilder->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'));
$documentBuilder->addDocumentNote('Rechnung gemäß Bestellung vom 01.11.2024.');
$documentBuilder->setDocumentCurrency(InvoiceSuiteCodelistCurrencyCodes::EURO->value);
$documentBuilder->setDocumentTaxCurrency(InvoiceSuiteCodelistCurrencyCodes::POUND_STERLING->value);
```

These values form the document header and are among the first things that should be set.

For Factur-X / ZUGFeRD, the builder docblocks document the corresponding BT references, for example:

- `setDocumentNo()` → **BT-1**
- `setDocumentType()` → **BT-3**
- `setDocumentDate()` → **BT-2-00**
- `setDocumentCurrency()` → **BT-5**
- `setDocumentTaxCurrency()` → **BT-6**
- `addDocumentNote()` → **BT-22**, and optionally **BT-21** / **BT-X-5**

A useful detail in the example is the second note with subject code `REG`:

```php
$documentBuilder->addDocumentNote(
    "Lieferant GmbH\nLieferantenstraße 20\n80333 München\nDeutschland\nGeschäftsführer: Hans Muster\nHandelsregisternummer: H A 123\n",
    newSubjectCode: 'REG'
);
```

This shows that document notes are not only for free text, but can also be qualified by a subject code.

### 3. Set seller and buyer data

After the general document header, you usually define the involved parties.

#### Seller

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

In Factur-X / ZUGFeRD, the docblocks also map many of these fields to business terms, for example:

- `setDocumentSellerName()` → **BT-27**
- `setDocumentSellerAddress()` contains fields such as **BT-35**, **BT-37**, **BT-38**, **BT-40**

#### Buyer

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

For Factur-X / ZUGFeRD, typical BT mappings here are:

- `setDocumentBuyerName()` → **BT-44**
- `setDocumentBuyerAddress()` contains fields such as **BT-50**, **BT-52**, **BT-53**, **BT-55**

### 4. Add delivery, references, taxes, payment terms, and totals

Once the parties are defined, you can add the operational and commercial information that completes the invoice header.

#### Delivery date

```php
$documentBuilder->setDocumentSupplyChainEvent(
    DateTime::createFromFormat('Ymd', '20241114')
);
```

For Factur-X / ZUGFeRD this corresponds to **BT-72**.

#### Buyer reference

```php
$documentBuilder->setDocumentBuyerReference('0814-4711');
```

For Factur-X / ZUGFeRD this corresponds to **BT-10**.

In XRechnung scenarios, this value is often used for the buyer reference required for routing, for example a Leitweg-ID.

#### Tax breakdown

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

In the ZUGFeRD / Factur-X builder, this method is documented as the **document tax breakdown** and maps to BTs such as:

- **BT-116** tax base amount
- **BT-117** tax amount
- **BT-118** tax category
- **BT-118-0** tax type
- **BT-119** tax percentage
- optionally **BT-120** and **BT-121** for exemption reasons

#### Payment terms and payment means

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

Important BT references from the Factur-X / ZUGFeRD builder docblocks include:

- `addDocumentPaymentTerm()` → **BT-20**, optionally **BT-9** and **BT-89**
- `setDocumentPaymentMean()` → **BT-81**, **BT-83**, **BT-84**, **BT-86**, **BT-89**, **BT-91**, depending on the data you provide

#### Document totals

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

For Factur-X / ZUGFeRD, this method covers the important invoice totals, including:

- **BT-106** line net total
- **BT-107** allowance total
- **BT-108** charge total
- **BT-109** tax basis total
- **BT-110** tax total
- **BT-111** tax total in accounting currency
- **BT-112** grand total
- **BT-113** prepaid amount
- **BT-114** rounding amount
- **BT-115** amount due

### 5. Add invoice lines

After the document-level information, add the line items.

This is a very important builder concept:

> After calling `addDocumentPosition()`, the following line-related methods work on the **current position** until you add the next position.

#### Add the first position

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

The most important BT references from the ZUGFeRD / Factur-X builder docblocks are:

- `addDocumentPosition()` → **BT-126**
- `setDocumentPositionProductDetails()` includes **BT-153**, **BT-154**, **BT-155**, **BT-157**, **BT-157-1**, depending on the values used
- `setDocumentPositionGrossPrice()` → **BT-148**
- `setDocumentPositionNetPrice()` → **BT-146**
- `setDocumentPositionQuantities()` → **BT-129** and **BT-130**
- `setDocumentPositionTax()` → **BT-151**, **BT-151-0**, **BT-152**
- `setDocumentPositionSummation()` → **BT-131**

#### Add the next position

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

The pattern stays the same for every additional line.

### 6. Save the generated XML

When all data has been added, serialize and save the generated invoice document:

```php
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice.xml');
```

If you need the XML string directly instead of writing a file, use:

```php
$xml = $documentBuilder->getContent();
```

## Approach 2: build the document from DTOs

This approach is based on the example file `01_BuildInvoiceFromDTO.php`.

It is especially useful if your application already has a structured invoice model and you want to keep your business data separate from the provider-specific builder calls.

### 1. Create the document header DTO

The DTO-based approach starts with an `InvoiceSuiteDocumentHeaderDTO`.

Example:

```php
use horstoeko\invoicesuite\codelists\InvoiceSuiteCodelistCurrencyCodes;
use horstoeko\invoicesuite\codelists\InvoiceSuiteCodelistDocumentTypes;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteIdDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteNoteDTO;

$dtoDocumentHeader = (new InvoiceSuiteDocumentHeaderDTO())
    ->setNumber('R87654321012345')
    ->setDescription('WARENRECHNUNG')
    ->setType(InvoiceSuiteCodelistDocumentTypes::COMMERCIAL_INVOICE->value)
    ->setDate(DateTime::createFromFormat('Ymd', '20241115'))
    ->addNote(new InvoiceSuiteNoteDTO('Es bestehen Rabatt- oder Bonusvereinbarungen.', 'ST3', 'AAK'))
    ->setCurrency(InvoiceSuiteCodelistCurrencyCodes::EURO->value)
    ->addBuyerReference((new InvoiceSuiteIdDTO())->setId('SomeRef'));
```

The DTO becomes the neutral representation of the invoice header.

In the full example, the DTO also contains:

- seller party
- buyer party
- ship-to party
- invoicee party
- order references
- additional references
- delivery event
- taxes
- allowances and charges
- payment terms
- summation

This makes DTO-based generation especially suitable for applications that already manage invoice data in an internal object model.

### 2. Create the line item DTOs

Line items are modeled through `InvoiceSuiteDocumentPositionDTO` and related DTO classes.

A simplified example:

```php
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentPositionDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteIdDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuitePriceGrossDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuitePriceNetDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteProductDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteQuantityDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteTaxDTO;
use horstoeko\invoicesuite\documents\dto\InvoiceSuitesummationLineDTO;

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

After creating the position DTOs, add them to the header DTO:

```php
$dtoDocumentHeader->addPosition($dtoDocumentPositionOne);
$dtoDocumentHeader->addPosition($dtoDocumentPositionTwo);
$dtoDocumentHeader->addPosition($dtoDocumentPositionThree);
```

The full example shows that the DTO model supports much more than a minimal line item, for example:

- product characteristics
- line discounts
- package quantities
- reference products
- free-of-charge items
- mixed product structures

### 3. Generate the document from the DTO

Once the DTO graph is complete, generate the target document with the provider-specific builder:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
$documentBuilder->createFromDTO($dtoDocumentHeader);
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice_2.xml');
```

This is the key idea of the DTO approach:

- your application fills the neutral DTO model
- the selected provider builder translates it into the target invoice syntax

## How to read the BT annotations in the Factur-X / ZUGFeRD builder

The Factur-X / ZUGFeRD builder contains very helpful DocBlocks that document business terms directly on the builder methods.

A typical example looks like this:

```php
/**
 * Sets the new document number (e.g. invoice number)
 *
 * @param null|string $newDocumentNo __BT-1, From MINIMUM__ The document no issued by the seller
 * @return static
 */
public function setDocumentNo(?string $newDocumentNo = null): static
```

These annotations are extremely useful when you implement Factur-X / ZUGFeRD generation.

They tell you two things at once:

1. **Which business term is represented**
   - for example `BT-1`, `BT-5`, `BT-10`, `BT-131`

2. **From which profile or level the value is available**
   - for example `From MINIMUM`
   - `From BASIC WL`
   - `From BASIC`
   - `From EN 16931`
   - `From EXTENDED`

### How to use these annotations in practice

When you are unsure whether a field is available in a specific Factur-X / ZUGFeRD profile, check the builder docblock first.

For example:

- `setDocumentNo()` is documented as **BT-1, From MINIMUM**
- `setDocumentCurrency()` is documented as **BT-5, From MINIMUM**
- `addDocumentNote()` is documented as **BT-22, From BASIC WL**
- `setDocumentBuyerReference()` is documented as **BT-10, From MINIMUM**
- `addDocumentTax()` is documented as document tax breakdown fields **BT-116** to **BT-121**
- `setDocumentSummation()` covers totals such as **BT-106** to **BT-115**
- `setDocumentPositionProductDetails()` documents product-related terms such as **BT-153**, **BT-154**, **BT-155**, **BT-157**

This means the builder itself doubles as a practical implementation guide for Factur-X / ZUGFeRD.

## Which approach should you use?

### Use the step-by-step builder approach when:

- you want to understand the structure of the target format
- you build invoices directly in application code
- you want to control the document creation sequence explicitly
- you only need a small or medium-sized invoice model

### Use the DTO approach when:

- your application already has a structured invoice model
- you want a clear separation between business data and output format
- you want to reuse the same business data for different providers
- you plan to convert, enrich, validate, or transform documents later

In practice, many applications start with direct builder calls and later move to DTO-based generation when the model becomes more complex.

## Practical tips

### Set header data first

A good order is:

1. create the builder
2. set the document header
3. set seller and buyer data
4. set taxes, terms, and totals
5. add positions
6. save the document

### Keep the line-item workflow in mind

Line item methods usually work on the **current position**. Always call `addDocumentPosition()` first.

### Use code lists where possible

Where InvoiceSuite provides codelists, prefer them over raw strings.

Example:

```php
use horstoeko\invoicesuite\codelists\InvoiceSuiteCodelistCurrencyCodes;

$documentBuilder->setDocumentCurrency(
    InvoiceSuiteCodelistCurrencyCodes::EURO->value
);
```

### Use DTOs for complex scenarios

If your document contains many optional structures, nested references, product characteristics, discounts, or shipping data, the DTO-based approach is often easier to maintain.

### Validate after generation

After generating the document, it is a good idea to validate it before sending or embedding it into a PDF workflow.

InvoiceSuite provides dedicated validation components for that purpose.

## Complete example files

The examples used for this page are based on these files:

- `01_BuildInvoice.php`
- `01_BuildInvoiceFromDTO.php`

These files are a good starting point if you want to create your first provider-based invoice generation workflow with InvoiceSuite.
