<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Before you start](#before-you-start)
- [Creating an invoice step by step](#creating-an-invoice-step-by-step)
  - [Choose the target provider](#choose-the-target-provider)
  - [Create and fill the document header](#create-and-fill-the-document-header)
  - [Add the seller and buyer](#add-the-seller-and-buyer)
  - [Add delivery data, taxes, payment data, and totals](#add-delivery-data-taxes-payment-data-and-totals)
  - [Add invoice lines](#add-invoice-lines)
  - [Save the invoice document](#save-the-invoice-document)
- [Creating an invoice from DTOs](#creating-an-invoice-from-dtos)
  - [Build the document DTO](#build-the-document-dto)
  - [Build the line DTOs](#build-the-line-dtos)
  - [Generate the invoice document from the DTO graph](#generate-the-invoice-document-from-the-dto-graph)
- [How to read the BT annotations in the Factur-X / ZUGFeRD builder](#how-to-read-the-bt-annotations-in-the-factur-x--zugferd-builder)
- [Which workflow should you use](#which-workflow-should-you-use)
- [Practical recommendations](#practical-recommendations)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite creates electronic invoice documents through `InvoiceSuiteDocumentBuilder`. The serialized document content can be XML or JSON, depending on the selected provider and content type. The examples on this page use `zffxcomfort`, so their generated output is XML.

There are two common workflows:

- **build the document step by step with builder methods**
- **build a neutral DTO graph first and let the builder convert it into the target format**

This page is based on the provided example files:

- `01_BuildInvoice.php`
- `01_BuildInvoiceFromDTO.php`

Both examples use `zffxcomfort`, which means **Factur-X / ZUGFeRD COMFORT**. The same overall approach also applies to other providers, although available methods and supported business terms can differ.

# Before you start

Make sure Composer autoloading is available:

```php
require __DIR__ . '/../vendor/autoload.php';
```

In the sample setup, an additional helper file is loaded as well:

```php
require __DIR__ . '/00_ExampleHelpers.php';
```

That helper is not required by InvoiceSuite itself. It only belongs to the example environment.

# Creating an invoice step by step

## Choose the target provider

The first decision is always the target format. You select it by provider unique ID:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

In the provided example, this means:

- syntax family: **Factur-X / ZUGFeRD**
- profile: **COMFORT**

Other providers are selected in the same way. The [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) page lists the built-in provider IDs and their capabilities:

```php
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextendedctcfr');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('ctcfrublinvoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('ctcfrublcreditnote');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
```

The selected provider determines the target document syntax, the available business terms, the serializer behavior, the profile restrictions, and optional PDF or validation support.

For `zffxextendedctcfr`, `ctcfrublinvoice`, and `ctcfrublcreditnote`, BT-23 is not prefilled by the provider. Set the billing framework explicitly without replacing the provider-defined BT-24 value:

```php
$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextendedctcfr');
$documentBuilder->setContextParameterProfileID('B1');
```

Replace `B1` with the BT-23 value required for the concrete French billing scenario.

## Create and fill the document header

The first example starts with the basic document header:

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

The example follows the usual header order:

- document number
- document type
- document date
- notes
- document currency
- optional tax currency

For Factur-X / ZUGFeRD, the builder docblocks expose the corresponding BT references. The broader mapping is collected in the [BT rule overview](https://github.com/horstoeko/invoicesuite/wiki/BT-rule-overview). The most important ones here are:

- `setDocumentNo()` → **BT-1**
- `setDocumentType()` → **BT-3**
- `setDocumentDate()` → **BT-2-00**
- `addDocumentNote()` → **BT-22**, with optional note subject information
- `setDocumentCurrency()` → **BT-5**
- `setDocumentTaxCurrency()` → **BT-6**

The second note is especially instructive because it shows that a document note can be qualified with a subject code. That is often better than storing only unstructured free text.

## Add the seller and buyer

The next part of the example adds the trading parties.

Seller section:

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

Buyer section:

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

For EN 16931-compliant CII output, the person name and department name of a contact are alternatives, not cumulative fields. For the seller, `newPersonName` and `newDepartmentName` both represent the seller contact point (BT-41) and must not be populated together (CII-SR-465). The same applies to the buyer contact point (BT-56) under CII-SR-466. InvoiceSuite deliberately does not choose a precedence between the two values; the application must decide which representation is appropriate.

These snippets show how InvoiceSuite groups party information into logical building blocks:

- identifiers
- name
- address
- tax registrations
- contact data
- electronic communication

Selected Factur-X / ZUGFeRD BT references include:

- `setDocumentSellerName()` → **BT-27**
- `setDocumentSellerDescription()` / `addDocumentSellerDescription()` → **BT-33**
- `setDocumentSellerAddress()` → **BT-35** to **BT-40**
- `setDocumentBuyerName()` → **BT-44**
- `setDocumentBuyerAddress()` → **BT-50** to **BT-55**

## Add delivery data, taxes, payment data, and totals

The first example then moves from identification data to commercial content.

Delivery date:

```php
$documentBuilder->setDocumentSupplyChainEvent(
    DateTime::createFromFormat('Ymd', '20241114')
);
```

This maps to **BT-72** in the Factur-X / ZUGFeRD builder.

Buyer reference:

```php
$documentBuilder->setDocumentBuyerReference('0814-4711');
```

This corresponds to **BT-10** and is especially important in XRechnung-related public-sector scenarios.

Tax breakdown:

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

The example also shows that invoice-level taxes are usually stored as a breakdown of tax combinations. Typical BT references here are:

- **BT-116** tax base amount
- **BT-117** tax amount
- **BT-118** tax category code
- **BT-118-0** tax type code
- **BT-119** tax rate

Payment terms and payment means:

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

This part is important because it clearly separates three different invoice concepts:

- payment terms text
- payment means
- creditor reference

Selected BT references include:

- `addDocumentPaymentTerm()` → **BT-20**
- `setDocumentPaymentMean()` → **BT-81** and related payment data terms depending on the parameters used
- `setDocumentPaymentCreditorReferenceID()` → **BT-90**

Document totals:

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

This section is essential because many receiving systems and validators expect the invoice-level monetary summary to be complete and internally consistent. Typical BT references include:

- **BT-106** line net total
- **BT-107** total allowances
- **BT-108** total charges
- **BT-109** tax basis total
- **BT-110** tax total
- **BT-111** tax total in accounting currency
- **BT-112** invoice total with VAT
- **BT-113** prepaid amount
- **BT-115** amount due

## Add invoice lines

The line-item workflow in the first example follows a very clear pattern:

1. create the line with `addDocumentPosition()`
2. add product details
3. set prices
4. set quantities
5. set line tax
6. set line summation

First line item:

```php
$documentBuilder->addDocumentPosition('1');

$documentBuilder->setDocumentPositionProductDetails(
    newProductGlobalId: '4012345001235',
    newProductGlobalIdType: '0160',
    newProductSellerId: 'TB100A4',
    newProductName: 'Trennblätter A4'
);

$documentBuilder->setDocumentPositionNetPrice(9.9000);
$documentBuilder->setDocumentPositionGrossPrice(9.9000);
$documentBuilder->setDocumentPositionQuantities(20.0000, 'H87');
$documentBuilder->setDocumentPositionTax(
    newTaxCategory: 'S',
    newTaxType: 'VAT',
    newTaxPercent: 19.0
);
$documentBuilder->setDocumentPositionSummation(198.00);
```

This line already illustrates the typical structure of an invoice line in InvoiceSuite. Selected BT references include:

- `addDocumentPosition()` → **BT-126**
- `setDocumentPositionProductDetails()` → **BT-153**, **BT-155**, **BT-157**
- `setDocumentPositionGrossPrice()` → **BT-148** (price before the item price discount, excluding VAT)
- `setDocumentPositionGrossPriceAllowanceCharge()` / `addDocumentPositionGrossPriceAllowanceCharge()` → **BT-147**
- `setDocumentPositionNetPrice()` → **BT-146**
- `setDocumentPositionQuantities()` → **BT-129**, **BT-130**
- `setDocumentPositionTax()` → **BT-151**, **BT-152**
- `setDocumentPositionSummation()` → **BT-131**

Set the net price first, then the optional gross price, then any price discount. In the UBL builders, the net-price setter recreates the native price structure and removes previously written gross-price and discount data; the gross-price setter initializes its discount to zero. Gross and net prices share the same price-basis quantity and unit. The supplied net price must equal gross price minus discount; these methods do not calculate that relationship automatically.

On UBL price level, `AllowanceCharge` is `0..1` and its charge indicator is `false`. Both allowance/charge methods set or replace that single discount. The generic percentage, allowance-basis and reason parameters are not mapped there. BT-148 is set with `setDocumentPositionGrossPrice()`, not with the discount-basis parameter. Price discounts are distinct from position-level and document-level allowances or charges.

Second line item:

```php
$documentBuilder->addDocumentPosition('2');

$documentBuilder->setDocumentPositionProductDetails(
    newProductGlobalId: '4000050986428',
    newProductGlobalIdType: '0160',
    newProductSellerId: 'ARNR2',
    newProductName: 'Joghurt Banane'
);

$documentBuilder->setDocumentPositionNetPrice(5.5000);
$documentBuilder->setDocumentPositionGrossPrice(5.5000);
$documentBuilder->setDocumentPositionQuantities(50.0000, 'H87');
$documentBuilder->setDocumentPositionTax(
    newTaxCategory: 'S',
    newTaxType: 'VAT',
    newTaxPercent: 7.0
);
$documentBuilder->setDocumentPositionSummation(275.00);
```

The second line is useful because it shows the same structural pattern with a different VAT rate. It is also a good reminder that the line-level taxes and the invoice-level tax breakdown must match logically.

## Save the invoice document

At the end of the first example, the generated document is written to disk. Because the selected provider is Factur-X / ZUGFeRD, the target file is an XML file:

```php
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice.xml');
```

That is usually the last step of the creation workflow.

# Creating an invoice from DTOs

The second example, `01_BuildInvoiceFromDTO.php`, demonstrates the DTO-based workflow.

This approach is especially useful when your application already has a business object model and you do not want to populate the target provider syntax step by step. Instead, you build a neutral DTO graph and let the builder map that graph into the selected provider format.

## Build the document DTO

The header DTO in the example is intentionally rich. A shortened excerpt looks like this:

```php
$dtoDocumentHeader = (new InvoiceSuiteDocumentHeaderDTO())
    ->setNumber('R87654321012345')
    ->setDescription('WARENRECHNUNG')
    ->setType(InvoiceSuiteCodelistDocumentTypes::COMMERCIAL_INVOICE->value)
    ->setDate(DateTime::createFromFormat('Ymd', '20241115'))
    ->addNote(new InvoiceSuiteNoteDTO('Es bestehen Rabatt- oder Bonusvereinbarungen.', 'ST3', 'AAK'))
    ->setCurrency(InvoiceSuiteCodelistCurrencyCodes::EURO->value)
    ->addBuyerReference((new InvoiceSuiteIdDTO())->setId('SomeRef'))
    ->setSellerParty((new InvoiceSuitePartyDTO())
        ->addId((new InvoiceSuiteIdDTO())->setId('549910'))
        ->addGlobalId((new InvoiceSuiteIdDTO())->setId('4333741000005')->setIdType('0088'))
        ->addName('MUSTERLIEFERANT GMBH')
        ->addDescription('Sitz der Gesellschaft: Musterstadt'))
    ->setBuyerParty((new InvoiceSuitePartyDTO())
        ->addId((new InvoiceSuiteIdDTO())->setId('009420'))
        ->addName('MUSTER-KUNDE GMBH'));
```

This excerpt shows the key advantage of the DTO workflow:

- the code expresses invoice business data directly
- nested structures are modeled as nested DTOs
- the DTO graph is independent from the final provider syntax

The full example goes much further and also includes:

- multiple notes
- seller, buyer, ship-to, and invoicee parties
- tax rows
- document-level allowances and service charges
- payment terms with discount periods
- a full invoice summation

## Build the line DTOs

The example then creates line DTOs separately and adds them to the header. A shortened excerpt from the first line looks like this:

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

The first DTO line also shows how the DTO model mirrors the conceptual structure of a line item:

- line identity
- product definition
- gross and net price
- billed quantity
- tax
- line summation

The full DTO example goes even further by demonstrating:

- package quantities
- product characteristics
- reference products for mixed products
- line-level discounts inside the gross price structure
- zero-value lines

That makes the DTO example especially valuable for larger application scenarios.

## Generate the invoice document from the DTO graph

Once the header DTO and the position DTOs are complete, the actual document generation becomes very compact:

```php
$dtoDocumentHeader->addPosition($dtoDocumentPositionOne);
$dtoDocumentHeader->addPosition($dtoDocumentPositionTwo);
$dtoDocumentHeader->addPosition($dtoDocumentPositionThree);
$dtoDocumentHeader->addPosition($dtoDocumentPositionFour);
$dtoDocumentHeader->addPosition($dtoDocumentPositionFive);
$dtoDocumentHeader->addPosition($dtoDocumentPositionSix);

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
$documentBuilder->createFromDTO($dtoDocumentHeader);
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice_2.xml');
```

This is the core reason why the DTO approach is attractive: most of the business complexity is captured in the DTO graph, while the final builder call remains small and format-focused.

`fromDTO($dtoDocumentHeader)` is an alias for `createFromDTO($dtoDocumentHeader)` and returns the builder for fluent calls.

`createFromDTO()` applies the selected provider's mapping. The UBL builders write the net price first, then the optional gross price and the first entry in its allowance/charge collection. Further price-discount entries are not mapped. Supply consistent net, gross, discount, and price-basis values in the DTO.

# How to read the BT annotations in the Factur-X / ZUGFeRD builder

The Factur-X / ZUGFeRD builders contain very useful docblocks that reference the EN 16931 business terms, usually in the form of **BT-...** annotations.

These annotations are helpful because they tell you which semantic field a builder method represents.

For example:

- `setDocumentNo()` points to **BT-1**
- `setDocumentBuyerReference()` points to **BT-10**
- `setDocumentPositionSummation()` points to **BT-131**

This makes the builder API easier to understand from a standards perspective. If you know the EN 16931 terminology already, the BT annotations help you move quickly from the business requirement to the correct builder method.

At the same time, the BT annotations should not be read too mechanically.

A builder method can:

- cover one primary BT term
- map optional related terms as well
- bundle multiple technical format nodes behind one semantic method

So the BT reference is best understood as a **semantic orientation aid**, not as a one-line replacement for reading the method signature and the profile rules.

For learning and implementation work, a solid workflow is this:

1. identify the business term you need
2. find the related builder method and read its docblock
3. inspect the method parameters
4. check whether the selected provider profile supports the scenario
5. validate the resulting document if the use case is sensitive

# Which workflow should you use

The answer depends on your application architecture.

Use the **step-by-step builder workflow** when:

- you want to learn the InvoiceSuite API directly
- you build documents procedurally
- the invoice structure is assembled in a linear way
- you want immediate control over the order and granularity of the builder calls

Use the **DTO workflow** when:

- your application already has a domain model or transfer model
- you want to decouple business data from provider syntax details
- you plan to support multiple output providers
- you want a conversion-friendly internal representation

Neither approach is universally better. They solve different integration styles.

# Practical recommendations

A few practical habits make invoice creation easier.

- Choose the provider early and deliberately.
- Fill the document header and the party data before working on totals.
- Keep the invoice-level tax breakdown consistent with the line-level tax data.
- Treat the document summation as a critical consistency block.
- For Factur-X / ZUGFeRD, use the BT annotations in the builder docblocks as your semantic guide.
- Prefer the DTO approach when your application already works with structured business objects.
- Save and [validate](https://github.com/horstoeko/invoicesuite/wiki/Validation) the generated document in development so profile or consistency issues become visible early.

# Related documentation

- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) helps you choose the right provider before building a document.
- [BT rule overview](https://github.com/horstoeko/invoicesuite/wiki/BT-rule-overview) maps business terms to builder methods for Factur-X / ZUGFeRD-oriented workflows.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) explains how to check generated document content.
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) continues from structured invoice content to a hybrid PDF invoice.
