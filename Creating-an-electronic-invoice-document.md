# Table of Contents

- [Overview](#overview)
- [Choose the target format](#choose-the-target-format)
- [Build the invoice step by step](#build-the-invoice-step-by-step)
- [Build the invoice from DTOs](#build-the-invoice-from-dtos)
- [How to read the BT annotations in the Factur-X / ZUGFeRD builder](#how-to-read-the-bt-annotations-in-the-factur-x--zugferd-builder)
- [Practical advice](#practical-advice)
- [Summary](#summary)

# Overview

InvoiceSuite generates electronic invoices through `InvoiceSuiteDocumentBuilder`.

This page explains the two most common creation workflows and uses the provided example files as the teaching baseline:

- `01_BuildInvoice.php`
- `01_BuildInvoiceFromDTO.php`

Both examples use the provider `zffxcomfort`, which creates a Factur-X / ZUGFeRD COMFORT document. The same general workflow also applies to other providers, although supported methods, restrictions, and profile-specific business terms may differ.

# Choose the target format

The first decision is always the target provider. The provider defines the XML syntax, the profile, the serializer configuration, and the business rules that apply to the generated document.

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

In the examples, `zffxcomfort` means:

- syntax family: Factur-X / ZUGFeRD
- profile: COMFORT

Other providers are selected in exactly the same way:

```php
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
InvoiceSuiteDocumentBuilder::createByProviderUniqueId('fatturapa');
```

A good mental model is this: the builder API feels similar across providers, but the selected provider decides what that builder ultimately creates.

# Build the invoice step by step

The file `01_BuildInvoice.php` shows the most direct workflow. You create a builder, then fill the document section by section.

A typical starting point is the document header:

```php
use horstoeko\invoicesuite\codelists\InvoiceSuiteCodelistCurrencyCodes;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');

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

This excerpt is a good teaching example because it shows the normal order of work: set the core document metadata first, then add optional notes and currency information. For Factur-X / ZUGFeRD, the builder docblocks already point to the relevant business terms, for example `setDocumentNo()` to **BT-1**, `setDocumentDate()` to **BT-2-00**, `setDocumentType()` to **BT-3**, `setDocumentCurrency()` to **BT-5**, `setDocumentTaxCurrency()` to **BT-6**, and `addDocumentNote()` to **BT-22** with optional related note identifiers.

The example then fills seller and buyer data:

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

This part is useful because it teaches how InvoiceSuite structures party data. You do not add one big party blob. Instead, you add identifiers, names, addresses, registrations, contacts, and communications separately. In Factur-X / ZUGFeRD terms, `setDocumentSellerName()` maps to **BT-27**, `setDocumentSellerAddress()` covers the seller address business terms, `setDocumentBuyerName()` maps to **BT-44**, and `setDocumentBuyerAddress()` covers the buyer address terms.

After the parties, the example fills the commercial section of the invoice:

```php
$documentBuilder->setDocumentSupplyChainEvent(DateTime::createFromFormat('Ymd', '20241114'));
$documentBuilder->setDocumentBuyerReference('0814-4711');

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

$documentBuilder->addDocumentPaymentTerm(
    'Zahlbar innerhalb 30 Tagen netto bis 15.12.2024, 3% Skonto innerhalb 10 Tagen bis 25.11.2024'
);

$documentBuilder->setDocumentPaymentMean(
    newTypeCode: '59',
    newBuyerIban: 'DE02120300000000202051',
    newMandate: '287982197798127'
);

$documentBuilder->setDocumentPaymentCreditorReferenceID('94467863782647362');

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

This is the point where the invoice becomes complete from a business perspective. The delivery date maps to **BT-72**, the buyer reference to **BT-10**, the tax breakdown to the BT-116 to BT-119 group, the payment terms and payment means to the BT-20 and BT-81 to BT-91 area depending on the fields used, and the final summation to the well-known monetary total terms such as **BT-106**, **BT-109**, **BT-110**, **BT-112**, and **BT-115**.

The line-item part of the example follows a very regular pattern. First create the line, then fill product details, prices, quantities, taxes, and line totals:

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

This makes the item model easy to learn. For Factur-X / ZUGFeRD, the docblocks are especially helpful here: `addDocumentPosition()` maps to **BT-126**, `setDocumentPositionProductDetails()` covers product identification and name terms such as **BT-153**, **BT-155**, and **BT-157**, `setDocumentPositionGrossPrice()` maps to **BT-148**, `setDocumentPositionNetPrice()` to **BT-146**, `setDocumentPositionQuantities()` to **BT-129** and **BT-130**, `setDocumentPositionTax()` to the BT-151 group, and `setDocumentPositionSummation()` to **BT-131**.

The second line in the example repeats the same structure with a different VAT rate. That repetition is pedagogically useful because it shows that the workflow stays stable even when the commercial values change.

At the end, the XML is simply saved:

```php
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice.xml');
```

# Build the invoice from DTOs

The file `01_BuildInvoiceFromDTO.php` shows the second major workflow. Instead of filling the builder directly, it first creates a complete DTO graph and then asks the builder to transform that DTO structure into the provider-specific XML.

The central object is `InvoiceSuiteDocumentHeaderDTO`:

```php
$dtoDocumentHeader = (new InvoiceSuiteDocumentHeaderDTO())
    ->setNumber('R87654321012345')
    ->setDescription('WARENRECHNUNG')
    ->setType(InvoiceSuiteCodelistDocumentTypes::COMMERCIAL_INVOICE->value)
    ->setDate(DateTime::createFromFormat('Ymd', '20241115'))
    ->addNote(new InvoiceSuiteNoteDTO('Es bestehen Rabatt- oder Bonusvereinbarungen.', 'ST3', 'AAK'))
    ->addNote(new InvoiceSuiteNoteDTO('Der Verkäufer bleibt Eigentümer der Waren bis zu vollständigen Erfüllung der Kaufpreisforderung.', 'EEV', 'AAJ'))
    ->setCurrency(InvoiceSuiteCodelistCurrencyCodes::EURO->value)
    ->addBuyerReference((new InvoiceSuiteIdDTO())->setId('SomeRef'))
    ->setSellerParty((new InvoiceSuitePartyDTO())
        ->addId((new InvoiceSuiteIdDTO())->setId('549910'))
        ->addGlobalId((new InvoiceSuiteIdDTO())->setId('4333741000005')->setIdType('0088'))
        ->addName('MUSTERLIEFERANT GMBH'))
    ->setBuyerParty((new InvoiceSuitePartyDTO())
        ->addId((new InvoiceSuiteIdDTO())->setId('009420'))
        ->addName('MUSTER-KUNDE GMBH'));
```

This is a very good approach when your application already has its own business model. The DTO graph is independent of the final XML syntax. The example then extends the header with many realistic structures such as ship-to party, invoicee party, tax rows, allowance charges, service charges, payment terms, and document totals.

The same principle applies to line items. The example creates each `InvoiceSuiteDocumentPositionDTO` separately and adds it to the document header. A shortened extract looks like this:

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

Once all positions are attached to the header DTO, the provider-specific document is created in one step:

```php
$documentBuilder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
$documentBuilder->createFromDTO($dtoDocumentHeader);
$documentBuilder->saveContentToFile(__DIR__ . '/01_SimpleInvoice_2.xml');
```

This workflow is usually the better choice in larger applications because it keeps the business data model separate from the XML writer API.

# How to read the BT annotations in the Factur-X / ZUGFeRD builder

One of the most helpful aspects of the Factur-X / ZUGFeRD builders is that many builder methods are documented with BT references in their docblocks.

These BT annotations are best understood as a bridge between the programming API and the semantic model of the standard. If a method docblock says that it maps to **BT-1**, **BT-10**, or **BT-131**, it tells you which business term you are filling when you call that method.

This is extremely useful when you do one of the following things:

- build documents against a formal implementation guideline
- compare library calls with documentation from ZUGFeRD, Factur-X, or XRechnung
- debug validation errors that reference a business term instead of an XML node
- teach the domain model to developers who know the standard terminology better than the class names

The important limitation is that the BT annotations are guidance, not magic. They help you understand the semantic intention of a method, but you still need to build a logically consistent invoice. A correct BT mapping does not automatically guarantee that totals, taxes, references, profile restrictions, and document relationships are all valid together.

# Practical advice

If you are learning InvoiceSuite, start with the direct builder workflow. It makes the document structure visible and teaches the order in which invoice data is typically added.

If your application already has rich domain objects or a service layer that produces invoice data in a neutral form, prefer the DTO workflow. It scales better and keeps the XML-specific layer isolated.

For Factur-X / ZUGFeRD and XRechnung-related work, keep the builder docblocks nearby. The BT annotations are one of the best ways to connect the API to the business semantics of the invoice standard.

# Summary

There are two normal ways to create an electronic invoice with InvoiceSuite.

You can fill an `InvoiceSuiteDocumentBuilder` directly, which is ideal for learning and for procedural document creation, or you can build a DTO graph first and pass it to `createFromDTO()`, which is often the better fit for larger business applications.

The two supplied examples demonstrate both approaches well, and the Factur-X / ZUGFeRD BT annotations make the builder API easier to understand in terms of formal business terms.
