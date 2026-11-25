<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Creating a reader](#creating-a-reader)
- [How provider detection works](#how-provider-detection-works)
- [Reading header data](#reading-header-data)
- [Reading repeating structures](#reading-repeating-structures)
- [Reading party data](#reading-party-data)
- [Reading taxes payment data and totals](#reading-taxes-payment-data-and-totals)
- [Reading invoice lines](#reading-invoice-lines)
- [Converting the document to a DTO or builder](#converting-the-document-to-a-dto-or-builder)
- [Working with the message bag](#working-with-the-message-bag)
- [Practical advice](#practical-advice)
- [Related documentation](#related-documentation)

# Overview

`InvoiceSuiteDocumentReader` is the main entry point for reading an electronic invoice from structured invoice content such as XML or JSON.

It gives you a uniform API for documents that may internally belong to different provider families such as those listed on [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers):

- ZUGFeRD / Factur-X
- XRechnung CII
- XRechnung UBL
- Peppol BIS Billing 3.0
- CTC-FR EXTENDED in CII or UBL syntax
- ...

This means that your application usually does **not** need to know the serialized syntax in advance. You pass document content or a filename into `InvoiceSuiteDocumentReader`, and InvoiceSuite resolves the matching provider automatically.

A typical reading workflow has four steps:

1. create the reader from a file or from raw document content
2. let InvoiceSuite detect the matching provider
3. read scalar values, repeating structures, parties, taxes, and positions
4. optionally convert the result to a DTO or copy it into a builder

The sample file `02_ReadInvoice.php` follows exactly this pattern and is a good reference for the procedural reading style.

# Creating a reader

There are two factory methods.

Use `createFromFile()` if the document already exists on disk:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/01_SimpleInvoice.xml');
```

Use `createFromContent()` if the serialized invoice document is already available as a string:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$documentContent = file_get_contents(__DIR__ . '/01_SimpleInvoice.xml');
$reader = InvoiceSuiteDocumentReader::createFromContent($documentContent);
```

Both methods end up at the same internal workflow. The difference is only where the serialized document content comes from.

The examples use `.xml` files because the bundled European examples are mainly XML-based. For a JSON-capable provider, the same entry points can be used with JSON serialized content.

In practice, `createFromFile()` is convenient for scripts, batch jobs, and tests. `createFromContent()` is usually the better choice in applications that already exchange structured invoice content through APIs, queues, database storage, or memory buffers.

Once the reader exists, you can inspect the detected provider if you need to:

```php
$provider = $reader->getCurrentDocumentFormatProvider();
$providerId = $provider?->getUniqueId();
$providerDescription = $provider?->getDescription();
```

This is useful when you want to log which format was detected, branch on provider-specific behavior, or display diagnostic information.

# How provider detection works

`InvoiceSuiteDocumentReader` is provider-based.

Internally, the reader resolves the registered format providers and asks each provider whether the given serialized content matches its format rules. The first matching provider becomes the active provider, and that provider's concrete reader deserializes the document.

Most UBL providers identify a document through both `CustomizationID` and `ProfileID`. CTC-FR UBL is different: its provider matches the fixed CTC-FR `CustomizationID`, while `ProfileID` is an optional, document-specific billing framework code and is not used as a fixed detection value.

This is why code such as the following works without you hardcoding the target syntax:

```php
$reader = InvoiceSuiteDocumentReader::createFromContent($documentContent);
```

That design has two practical benefits.

First, your application can accept different invoice formats through one entry point.

Second, you can write format-neutral reading code for the common data that InvoiceSuite exposes consistently, such as invoice number, dates, parties, taxes, and invoice lines.

If no provider matches the content, reader creation fails with an exception. Successful construction already means that InvoiceSuite could identify a matching provider for the document.

# Reading header data

The simplest part of the API is the set of scalar getter methods for top-level document information.

The sample file starts with exactly these calls:

```php
$reader->getDocumentNo($documentNumber);
$reader->getDocumentType($documentType);
$reader->getDocumentDescription($documentDescription);
$reader->getDocumentLanguage($documentLanguage);
$reader->getDocumentDate($documentDate);
$reader->getDocumentCompleteDate($documentCompleteDate);
$reader->getDocumentCurrency($documentCurrency);
$reader->getDocumentTaxCurrency($documentTaxCurrency);
$reader->getDocumentIsCopy($documentIsCopy);
$reader->getDocumentBuyerReference($documentBuyerReference);
```

This style is typical for InvoiceSuite readers: the value is returned through an output parameter.

A minimal example looks like this:

```php
$reader->getDocumentNo($documentNumber);
$reader->getDocumentDate($documentDate);
$reader->getDocumentCurrency($documentCurrency);

printf("Invoice %s from %s in currency %s\n",
    $documentNumber,
    $documentDate?->format('Y-m-d') ?? '',
    $documentCurrency
);
```

Important header methods include:

- `getDocumentNo()`
- `getDocumentType()`
- `getDocumentDescription()`
- `getDocumentLanguage()`
- `getDocumentDate()`
- `getDocumentCompleteDate()`
- `getDocumentCurrency()`
- `getDocumentTaxCurrency()`
- `getDocumentIsCopy()`
- `getDocumentIsTest()`
- `getDocumentBuyerReference()`
- `getDocumentSupplyChainEvent()`
- `getDocumentDeliveryTerms()`

These methods are the best starting point because they quickly tell you what the document is, when it was issued, which currency is used, and whether the document contains important routing or delivery information.

The example file formats the values immediately after reading them:

```php
echo "Document Number ........ {$documentNumber}\n";
echo "Document Type .......... {$documentType}\n";
echo "Document Name .......... {$documentDescription}\n";
echo 'Document Date .......... ' . $documentDate?->format('d.m.Y') . "\n";
echo "Document Currency ...... {$documentCurrency}\n";
echo "Document Leitweg ....... {$documentBuyerReference}\n";
```

That is a good pattern for debugging, console tools, imports, and validation logs.

# Reading repeating structures

Many document parts can occur multiple times. InvoiceSuite uses a consistent pattern for these sections:

1. move a pointer with `first...()` or `next...()`
2. read the current element with `get...()`

The sample file uses this pattern for notes, billing periods, order references, additional references, invoice references, project references, and more.

A simple example with document notes looks like this:

```php
while ($reader->nextDocumentNote()) {
    $reader->getDocumentNote($content, $contentCode, $subjectCode);
    echo sprintf("%s (%s, %s)\n", $content, $contentCode, $subjectCode);
}
```

This deserves a short explanation.

`next...()` can be used directly in a loop, even when no explicit `first...()` was called before. Internally, the pointer is initialized on first use and then advanced to the first available entry. That is why the loop in the example works as expected.

If you want to restart reading the same section from the beginning, call the matching `first...()` method first.

Example:

```php
if ($reader->firstDocumentBillingPeriod()) {
    do {
        $reader->getDocumentBillingPeriod($startDate, $endDate, $description);
        echo sprintf(
            "%s - %s (%s)\n",
            $startDate?->format('Y-m-d') ?? '',
            $endDate?->format('Y-m-d') ?? '',
            $description
        );
    } while ($reader->nextDocumentBillingPeriod());
}
```

The same iteration pattern is used throughout the API. Common examples are:

- `nextDocumentNote()` / `getDocumentNote()`
- `nextDocumentBillingPeriod()` / `getDocumentBillingPeriod()`
- `nextDocumentBuyerOrderReference()` / `getDocumentBuyerOrderReference()`
- `nextDocumentAdditionalReference()` / `getDocumentAdditionalReference()`
- `nextDocumentInvoiceReference()` / `getDocumentInvoiceReference()`
- `nextDocumentPaymentTerm()` / `getDocumentPaymentTerm()`
- `nextDocumentTax()` / `getDocumentTax()`
- `nextDocumentPosition()` / `getDocumentPosition()`

This uniformity is one of the strongest parts of the reader API, because once you understand the pattern for one repeated section, you can apply it to many others.

# Reading party data

A large part of invoice reading is party data. InvoiceSuite exposes this consistently for all major business roles.

The sample file demonstrates the seller section in detail:

```php
$reader->getDocumentSellerName($documentSellerName);
echo sprintf("Seller Name ........ %s\n", $documentSellerName);

while ($reader->nextDocumentSellerGlobalId()) {
    $reader->getDocumentSellerGlobalId($sellerGlobalId, $sellerGlobalIdType);
    echo sprintf("Seller Global ID ... %s (%s)\n", $sellerGlobalId, $sellerGlobalIdType);
}

while ($reader->nextDocumentSellerTaxRegistration()) {
    $reader->getDocumentSellerTaxRegistration($taxType, $taxId);
    echo sprintf("Seller Tax Reg. .... %s (%s)\n", $taxId, $taxType);
}
```

The available party groups include:

- seller
- buyer
- tax representative
- product end user
- ship-to
- ultimate ship-to
- ship-from
- invoicer
- invoicee
- payee

For each party, InvoiceSuite usually exposes the same categories of information:

- name
- local IDs
- global IDs
- tax registrations
- postal addresses
- legal organisation data
- contact data
- communication endpoints

That makes it easy to write reusable helper functions. For example, if your application imports parties generically, you can apply the same reading logic to seller, buyer, payee, or ship-to data.

A typical address-reading block looks like this:

```php
while ($reader->nextDocumentBuyerAddress()) {
    $reader->getDocumentBuyerAddress(
        $line1,
        $line2,
        $line3,
        $postcode,
        $city,
        $countryId,
        $subDivision
    );

    echo sprintf("%s, %s %s, %s\n", $line1, $postcode, $city, $countryId);
}
```

A typical contact-reading block looks like this:

```php
while ($reader->nextDocumentSellerContact()) {
    $reader->getDocumentSellerContact($name, $department, $phone, $fax, $email);
    echo sprintf("%s / %s / %s\n", $name, $phone, $email);
}
```

This is very practical for ERP imports, account matching, business partner synchronization, and audit exports.

# Reading taxes payment data and totals

Once the parties are read, the next important sections are taxes, payment information, allowances or charges, and monetary totals.

Document-level tax rows are read like this:

```php
while ($reader->nextDocumentTax()) {
    $reader->getDocumentTax(
        $category,
        $taxType,
        $basisAmount,
        $taxAmount,
        $percent,
        $exemptionReason,
        $exemptionReasonCode,
        $taxDueDate,
        $taxDueCode
    );

    echo sprintf(
        "Tax: %s on %0.2f with %0.2f%% => %0.2f\n",
        $category,
        $basisAmount,
        $percent,
        $taxAmount
    );
}
```

Document-level payment means are read like this:

```php
while ($reader->nextDocumentPaymentMean()) {
    $reader->getDocumentPaymentMean(
        $typeCode,
        $paymentMeansName,
        $financialCardId,
        $financialCardHolder,
        $buyerIban,
        $payeeIban,
        $payeeAccountName,
        $payeeProprietaryId,
        $payeeBic,
        $paymentReference,
        $mandate,
        $buyerAccountName
    );

    echo sprintf("Payment mean %s / IBAN %s / mandate %s\n", $typeCode, $buyerIban, $mandate);
}
```

Payment terms are also iterable. This matters because invoices can contain more than one textual payment term, and the last payment term can itself contain nested discount or penalty terms.

Example:

```php
while ($reader->nextDocumentPaymentTerm()) {
    $reader->getDocumentPaymentTerm($description, $dueDate, $mandate);
    echo sprintf("Payment term: %s (%s)\n", $description, $dueDate?->format('Y-m-d') ?? '');
}
```

The document summation is a single structured section and is therefore read with one getter call:

```php
$reader->getDocumentSummation(
    $lineNetAmount,
    $chargeTotalAmount,
    $allowanceTotalAmount,
    $taxBasisAmount,
    $taxTotalAmount,
    $taxTotalAmountAccountingCurrency,
    $grandTotalAmount,
    $paidAmount,
    $dueAmount,
    $roundingAmount
);
```

This part is especially valuable if you want to validate consistency between line totals, tax totals, and the final amount due.

# Reading invoice lines

Invoice lines are the heart of most invoice imports.

The basic loop is:

```php
while ($reader->nextDocumentPosition()) {
    $reader->getDocumentPosition($lineId, $parentLineId, $lineStatusCode, $lineStatusReasonCode);

    $reader->getDocumentPositionProductDetails(
        $productId,
        $productName,
        $productDescription,
        $sellerAssignedId,
        $buyerAssignedId,
        $globalId,
        $globalIdScheme,
        $industryId,
        $modelId,
        $batchId,
        $brandName,
        $modelName,
        $originTradeCountry
    );

    $reader->getDocumentPositionNetPrice($netPrice, $netPriceBasisQuantity, $netPriceBasisQuantityUnit);
    $reader->getDocumentPositionQuantities(
        $billedQuantity,
        $unitCode,
        $chargeFreeQuantity,
        $chargeFreeUnitCode,
        $packageQuantity,
        $packageUnitCode,
        $perPackageQuantity,
        $perPackageUnitCode
    );
    $reader->getDocumentPositionSummation($lineNetAmount, $lineChargeTotal, $lineDiscountTotal, $lineTaxTotal, $lineGrossAmount);

    echo sprintf(
        "Line %s: %s / qty %s %s / net price %0.4f / line total %0.2f\n",
        $lineId,
        $productName,
        $billedQuantity,
        $unitCode,
        $netPrice,
        $lineNetAmount
    );
}
```

The sample file you provided focuses more heavily on header and party data, but the same iteration pattern applies to positions as well.

Within each active position, you can continue reading nested structures such as:

- position notes
- product characteristics
- product classifications
- referenced products
- position-level order references
- position-level invoice references
- gross prices and price allowances or charges (one price discount in UBL)
- position taxes
- position allowances or charges
- position billing periods
- position shipping information

Read an optional gross price with `firstDcumentPositionGrossPrice()` and `getDocumentPositionGrossPrice($grossPrice, $priceBasisQuantity, $priceBasisUnit)`. The spelling `firstDcument...` is the existing API name. After `firstDocumentPositionGrossPriceAllowanceCharge()`, use `getDocumentPositionGrossPriceAllowanceCharge($priceDiscount, $isCharge, $percent, $basisAmount, $reason, $reasonCode)`. In UBL, the amount output is BT-147; the generic percentage and allowance-basis outputs remain zero and the reason outputs remain empty. Check the two sections separately: BT-147 can be present without the optional BT-148.

This is one of the strongest design choices in InvoiceSuite. A line is not treated as a single flat record. Instead, it can contain its own structured sub-sections, which makes the reader suitable for more advanced invoice content as well.

# Converting the document to a DTO or builder

The reader can do more than just expose raw values.

If you want a neutral business object model, convert the document into a DTO:

```php
$dto = null;
$reader->convertToDTO($dto);
```

The `toDTO()` convenience method returns the DTO directly:

```php
$dto = $reader->toDTO();
```

To serialize and reconstruct that DTO as JSON, use `InvoiceSuiteDocumentDTOSerializer`:

```php
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentDTOSerializer;

$serializer = new InvoiceSuiteDocumentDTOSerializer();
$dtoJson = $serializer->serialize($dto);
$restoredDto = $serializer->deserialize($dtoJson);
```

`deserialize()` returns an `InvoiceSuiteDocumentHeaderDTO`. This JSON represents the neutral DTO graph. To produce a target invoice format, pass the reconstructed DTO to a builder configured for that provider through `createFromDTO()` or its alias `fromDTO()`.

The DTO workflow is useful when you want to:

- normalize multiple input formats into one application model
- validate and enrich invoice data in your own service layer
- pass invoice data around without tying your code to provider-specific serialized models
- convert from one provider family to another later

The reader can also be copied back into a builder of the same provider:

```php
$builder = $reader->copyToBuilder();
$documentContent = $builder->getContent();
```

This is very practical when you want to:

- load an invoice and serialize it again
- read, modify, and re-export a document
- use a reader as the starting point for corrective processing or transformation

You can also access the original document content that the reader was created from:

```php
$originalDocumentContent = $reader->getOriginalDocumentContent();
```

That is useful when you need to archive the exact original input alongside your parsed data.

# Working with the message bag

InvoiceSuite readers maintain an internal message bag. This is helpful for diagnostics and non-fatal issues.

The core methods are:

- `hasMessagesInMessageBag()`
- `hasInfoMessagesInMessageBag()`
- `hasWarningMessagesInMessageBag()`
- `hasErrorMessagesInMessageBag()`
- `countMessagesInMessageBagBySeverity()`
- `countInfoMessagesInMessageBag()`
- `countWarningMessagesInMessageBag()`
- `countErrorMessagesInMessageBag()`
- `getMessagesInMessageBagBySeverity()`
- `getInfoMessagesInMessageBag()`
- `getWarningMessagesInMessageBag()`
- `getErrorMessagesInMessageBag()`

A typical diagnostic block looks like this:

```php
if ($reader->hasWarningMessagesInMessageBag()) {
    foreach ($reader->getWarningMessagesInMessageBag() as $message) {
        echo $message->getMessageContent() . PHP_EOL;
    }
}
```

This is particularly useful in import scenarios where you do not want to reject a document immediately, but still want to record warnings or soft validation problems.

# Practical advice

Start simple. First read a few scalar fields such as number, date, currency, seller, buyer, and totals. Then add loops for the repeating structures you actually need.

Prefer `createFromContent()` if your application already has the document content in memory. This avoids unnecessary temporary files.

Use the provider ID for diagnostics. Logging the detected provider is extremely helpful when you accept mixed invoice formats.

Use the repeating-structure pattern consistently. `next...()` plus `get...()` is the standard way to walk through notes, references, taxes, payment means, and positions.

Convert to DTO when you want a format-neutral business model. Stay with the direct reader API when you mainly need extraction and reporting.

Check the message bag in automated imports. It helps you detect non-fatal issues without losing the whole document.

Finally, keep your own helper methods small and focused. For example, one method can read the header, one can read the seller, one can read the buyer, and one can iterate invoice lines. That gives you clean code while still taking full advantage of the rich reader API.

# Related documentation

- [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document) explains the PDF container workflow before handing embedded content to `InvoiceSuiteDocumentReader`.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) shows how to validate document content after reading or before import.
- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document) explains the matching builder workflow.
- [Class-InvoiceSuiteDocumentReader](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteDocumentReader) contains the generated method reference for the document reader.
