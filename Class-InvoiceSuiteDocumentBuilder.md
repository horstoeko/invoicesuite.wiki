## Summary

Class representing the document builder

## Methods

### __call

#### Summary

_Dynamically pass missing methods to the builder provided by format provider_

#### Signature

```php
public function __call(mixed $method, mixed $parameters): mixed
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| method | mixed | :x: |
| parameters | mixed | :x: |

#### Returns

Returns a value of type __mixed__

### createByProviderUniqueId <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create a new InvoiceDocumentBuilder instance for the given format provider_

#### Signature

```php
public static function createByProviderUniqueId(string $formatProviderUniqueId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| formatProviderUniqueId | string | :x: |

#### Returns

Returns a value of type __static__

### getContent

#### Summary

_Get the content as XML string_

#### Signature

```php
public function getContent(): string
{
}

```

#### Returns

Returns a value of type __string__

### saveContentToFile

#### Summary

_Save the XML content to a file_

#### Signature

```php
public function saveContentToFile(string $tofile): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| tofile | string | :x: |

### copyToReader

#### Summary

_Copy Builder to a Reader instance_

#### Signature

```php
public function copyToReader(): \InvoiceSuiteDocumentReader
{
}

```

#### Returns

Returns a value of type __\InvoiceSuiteDocumentReader__

### hasMessagesInMessageBag

#### Summary

_Check if any messages exist in the internal message bag._

#### Signature

```php
public function hasMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasMessagesInMessageBagBySeverity

#### Summary

_Check if any messages with the given severity exist in internal message bag._

#### Signature

```php
public function hasMessagesInMessageBagBySeverity(
  horstoeko\invoicesuite\utils\InvoiceSuiteMessageSeverity $filterSeverity,
): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filterSeverity | horstoeko\invoicesuite\utils\InvoiceSuiteMessageSeverity | :x: |

#### Returns

Returns a value of type __bool__

### hasInfoMessagesInMessageBag

#### Summary

_Check if any INFO messages exist in internal message bag._

#### Signature

```php
public function hasInfoMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasWarningMessagesInMessageBag

#### Summary

_Check if any WARNING messages exist in internal message bag._

#### Signature

```php
public function hasWarningMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasErrorMessagesInMessageBag

#### Summary

_Check if any ERROR messages exist in internal message bag._

#### Signature

```php
public function hasErrorMessagesInMessageBag(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### countMessagesInMessageBagBySeverity

#### Summary

_Count messages by severity in internal message bag._

#### Signature

```php
public function countMessagesInMessageBagBySeverity(
  horstoeko\invoicesuite\utils\InvoiceSuiteMessageSeverity $filterSeverity,
): int
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filterSeverity | horstoeko\invoicesuite\utils\InvoiceSuiteMessageSeverity | :x: |

#### Returns

Returns a value of type __int__

### countInfoMessagesInMessageBag

#### Summary

_Count INFO messages in internal message bag._

#### Signature

```php
public function countInfoMessagesInMessageBag(): int
{
}

```

#### Returns

Returns a value of type __int__

### countWarningMessagesInMessageBag

#### Summary

_Count WARNING messages in internal message bag._

#### Signature

```php
public function countWarningMessagesInMessageBag(): int
{
}

```

#### Returns

Returns a value of type __int__

### countErrorMessagesInMessageBag

#### Summary

_Count ERROR messages in internal message bag._

#### Signature

```php
public function countErrorMessagesInMessageBag(): int
{
}

```

#### Returns

Returns a value of type __int__

### getMessagesInMessageBagBySeverity

#### Summary

_Get messages by severity from internal message bag._

#### Signature

```php
public function getMessagesInMessageBagBySeverity(
  horstoeko\invoicesuite\utils\InvoiceSuiteMessageSeverity $filterSeverity,
): array
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| filterSeverity | horstoeko\invoicesuite\utils\InvoiceSuiteMessageSeverity | :x: |

#### Returns

Returns a value of type __array<int, \InvoiceSuiteMessageBagItem>__

### getInfoMessagesInMessageBag

#### Summary

_Get INFO messages from internal message bag._

#### Signature

```php
public function getInfoMessagesInMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array<int, \InvoiceSuiteMessageBagItem>__

### getWarningMessagesInMessageBag

#### Summary

_Get WARNING messages from internal message bag._

#### Signature

```php
public function getWarningMessagesInMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array<int, \InvoiceSuiteMessageBagItem>__

### getErrorMessagesInMessageBag

#### Summary

_Get ERROR messages from internal message bag._

#### Signature

```php
public function getErrorMessagesInMessageBag(): array
{
}

```

#### Returns

Returns a value of type __array<int, \InvoiceSuiteMessageBagItem>__

### createFromDTO

#### Summary

_Create a document by a DTO_

#### Signature

```php
public function createFromDTO(
  horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO $newDocumentDTO,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentDTO | horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO | :x: | Data-Transfer-Object

#### Returns

Returns a value of type __static__

### setDocumentNo

#### Summary

_Sets the new document number (e.g. invoice number)_

#### Signature

```php
public function setDocumentNo(?string $newDocumentNo = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentNo | string | :heavy_check_mark: | The document no issued by the seller

#### Returns

Returns a value of type __static__

### setDocumentType

#### Summary

_Sets the new document type code_

#### Signature

```php
public function setDocumentType(?string $newDocumentType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentType | string | :heavy_check_mark: | The type of the document

#### Returns

Returns a value of type __static__

### setDocumentDescription

#### Summary

_Sets the new document description_

#### Signature

```php
public function setDocumentDescription(?string $newDocumentDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentDescription | string | :heavy_check_mark: | The documenttype as free text

#### Returns

Returns a value of type __static__

### setDocumentLanguage

#### Summary

_Sets the new document language_

#### Signature

```php
public function setDocumentLanguage(?string $newDocumentLanguage = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentLanguage | string | :heavy_check_mark: | Language indicator. The language code in which the document was written

#### Returns

Returns a value of type __static__

### setDocumentDate

#### Summary

_Sets the new document date (e.g. invoice date)_

#### Signature

```php
public function setDocumentDate(?DateTimeInterface $newDocumentDate = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentDate | DateTimeInterface | :heavy_check_mark: | Date of the document. The date when the document was issued by the seller

#### Returns

Returns a value of type __static__

### setDocumentCompleteDate

#### Summary

_Sets the new document period_

#### Signature

```php
public function setDocumentCompleteDate(?DateTimeInterface $newCompleteDate = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newCompleteDate | DateTimeInterface | :heavy_check_mark: | Contractual due date of the document

#### Returns

Returns a value of type __static__

### setDocumentCurrency

#### Summary

_Sets the new document currency_

#### Signature

```php
public function setDocumentCurrency(?string $newDocumentCurrency = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentCurrency | string | :heavy_check_mark: | Code for the invoice currency

#### Returns

Returns a value of type __static__

### setDocumentTaxCurrency

#### Summary

_Sets the new document tax currency_

#### Signature

```php
public function setDocumentTaxCurrency(?string $newDocumentTaxCurrency = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentTaxCurrency | string | :heavy_check_mark: | Code for the tax currency

#### Returns

Returns a value of type __static__

### setDocumentIsCopy

#### Summary

_Sets the new status of the copy indicator_

#### Signature

```php
public function setDocumentIsCopy(?bool $newDocumentIsCopy = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentIsCopy | bool | :heavy_check_mark: | Indicates that the document is a copy

#### Returns

Returns a value of type __static__

### setDocumentIsTest

#### Summary

_Sets the new status of the test indicator_

#### Signature

```php
public function setDocumentIsTest(?bool $newDocumentIsTest = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentIsTest | bool | :heavy_check_mark: | Indicates that the document is a test

#### Returns

Returns a value of type __static__

### setDocumentNote

#### Summary

_Set a note to the document. This clears all added notes_

#### Signature

```php
public function setDocumentNote(
  ?string $newContent = null,
  ?string $newContentCode = null,
  ?string $newSubjectCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContent | string | :heavy_check_mark: | Free text containing unstructured information that is relevant to the invoice as a whole
| newContentCode | string | :heavy_check_mark: | Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | Qualification of the free text for the invoice

#### Returns

Returns a value of type __static__

### addDocumentNote

#### Summary

_Add a note to the document_

#### Signature

```php
public function addDocumentNote(
  ?string $newContent = null,
  ?string $newContentCode = null,
  ?string $newSubjectCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContent | string | :heavy_check_mark: | Free text containing unstructured information that is relevant to the invoice as a whole
| newContentCode | string | :heavy_check_mark: | Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | Qualification of the free text for the invoice

#### Returns

Returns a value of type __static__

### setDocumentBillingPeriod

#### Summary

_Set the start and/or end date of the billing period_

#### Signature

```php
public function setDocumentBillingPeriod(
  ?DateTimeInterface $newStartDate = null,
  ?DateTimeInterface $newEndDate = null,
  ?string $newDescription = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newStartDate | DateTimeInterface | :heavy_check_mark: | Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | End of the billing period
| newDescription | string | :heavy_check_mark: | Further information of the billing period (Obsolete)

#### Returns

Returns a value of type __static__

### addDocumentBillingPeriod

#### Summary

_Add a the start and/or end date of the billing period_

#### Signature

```php
public function addDocumentBillingPeriod(
  ?DateTimeInterface $newStartDate = null,
  ?DateTimeInterface $newEndDate = null,
  ?string $newDescription = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newStartDate | DateTimeInterface | :heavy_check_mark: | Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | End of the billing period
| newDescription | string | :heavy_check_mark: | Further information of the billing period (Obsolete)

#### Returns

Returns a value of type __static__

### setDocumentPostingReference

#### Summary

_Set a posting reference_

#### Signature

```php
public function setDocumentPostingReference(?string $newType = null, ?string $newAccountId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | Type of the posting reference
| newAccountId | string | :heavy_check_mark: | Posting reference of the byuer

#### Returns

Returns a value of type __static__

### addDocumentPostingReference

#### Summary

_Add a posting reference_

#### Signature

```php
public function addDocumentPostingReference(?string $newType = null, ?string $newAccountId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | Type of the posting reference
| newAccountId | string | :heavy_check_mark: | Posting reference of the byuer

#### Returns

Returns a value of type __static__

### setDocumentSellerOrderReference

#### Summary

_Set the associated seller's order confirmation._

#### Signature

```php
public function setDocumentSellerOrderReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Seller's order confirmation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Seller's order confirmation date

#### Returns

Returns a value of type __static__

### addDocumentSellerOrderReference

#### Summary

_Add an associated seller's order confirmation._

#### Signature

```php
public function addDocumentSellerOrderReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Seller's order confirmation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Seller's order confirmation date

#### Returns

Returns a value of type __static__

### setDocumentBuyerOrderReference

#### Summary

_Set the associated buyer's order_

#### Signature

```php
public function setDocumentBuyerOrderReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyers's order number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order date

#### Returns

Returns a value of type __static__

### addDocumentBuyerOrderReference

#### Summary

_Add an associated buyer's order_

#### Signature

```php
public function addDocumentBuyerOrderReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyers's order number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order date

#### Returns

Returns a value of type __static__

### setDocumentQuotationReference

#### Summary

_Set the associated quotation_

#### Signature

```php
public function setDocumentQuotationReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Quotation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | quotation date

#### Returns

Returns a value of type __static__

### addDocumentQuotationReference

#### Summary

_Add an associated quotation_

#### Signature

```php
public function addDocumentQuotationReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | quotation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | quotation date

#### Returns

Returns a value of type __static__

### setDocumentContractReference

#### Summary

_Set the associated contract_

#### Signature

```php
public function setDocumentContractReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Contract number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Contract date

#### Returns

Returns a value of type __static__

### addDocumentContractReference

#### Summary

_Add am associated contract_

#### Signature

```php
public function addDocumentContractReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Contract number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Contract date

#### Returns

Returns a value of type __static__

### setDocumentAdditionalReference

#### Summary

_Set an additional associated document_

#### Signature

```php
public function setDocumentAdditionalReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
  ?string $newReferenceTypeCode = null,
  ?string $newDescription = null,
  ?horstoeko\invoicesuite\utils\InvoiceSuiteAttachment $newInvoiceSuiteAttachment = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Additional document number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Additional document date
| newTypeCode | string | :heavy_check_mark: | Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | Additional document reference-type code
| newDescription | string | :heavy_check_mark: | Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | Additional document attachment

#### Returns

Returns a value of type __static__

### addDocumentAdditionalReference

#### Summary

_Add an additional associated document_

#### Signature

```php
public function addDocumentAdditionalReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
  ?string $newReferenceTypeCode = null,
  ?string $newDescription = null,
  ?horstoeko\invoicesuite\utils\InvoiceSuiteAttachment $newInvoiceSuiteAttachment = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Additional document number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Additional document date
| newTypeCode | string | :heavy_check_mark: | Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | Additional document reference-type code
| newDescription | string | :heavy_check_mark: | Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | Additional document attachment

#### Returns

Returns a value of type __static__

### setDocumentInvoiceReference

#### Summary

_Set an additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function setDocumentInvoiceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Identification of an invoice previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | Type code of previous invoice

#### Returns

Returns a value of type __static__

### addDocumentInvoiceReference

#### Summary

_Add an additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function addDocumentInvoiceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Identification of an invoice previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | Type code of previous invoice

#### Returns

Returns a value of type __static__

### setDocumentProjectReference

#### Summary

_Set an additional project reference_

#### Signature

```php
public function setDocumentProjectReference(?string $newReferenceNumber = null, ?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Project number
| newName | string | :heavy_check_mark: | Project name

#### Returns

Returns a value of type __static__

### addDocumentProjectReference

#### Summary

_Add an additional project reference_

#### Signature

```php
public function addDocumentProjectReference(?string $newReferenceNumber = null, ?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Project number
| newName | string | :heavy_check_mark: | Project name

#### Returns

Returns a value of type __static__

### setDocumentUltimateCustomerOrderReference

#### Summary

_Set an additional ultimate customer order reference_

#### Signature

```php
public function setDocumentUltimateCustomerOrderReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: |
| newReferenceDate | DateTimeInterface | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### addDocumentUltimateCustomerOrderReference

#### Summary

_Add an additional ultimate customer order reference_

#### Signature

```php
public function addDocumentUltimateCustomerOrderReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: |
| newReferenceDate | DateTimeInterface | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### setDocumentDespatchAdviceReference

#### Summary

_Set an additional despatch advice reference_

#### Signature

```php
public function setDocumentDespatchAdviceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Shipping notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Shipping notification date

#### Returns

Returns a value of type __static__

### addDocumentDespatchAdviceReference

#### Summary

_Add an additional despatch advice reference_

#### Signature

```php
public function addDocumentDespatchAdviceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Shipping notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Shipping notification date

#### Returns

Returns a value of type __static__

### setDocumentReceivingAdviceReference

#### Summary

_Set an additional receiving advice reference_

#### Signature

```php
public function setDocumentReceivingAdviceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Receipt notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Receipt notification date

#### Returns

Returns a value of type __static__

### addDocumentReceivingAdviceReference

#### Summary

_Set an additional receiving advice reference_

#### Signature

```php
public function addDocumentReceivingAdviceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Receipt notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Receipt notification date

#### Returns

Returns a value of type __static__

### setDocumentDeliveryNoteReference

#### Summary

_Set an additional delivery note_

#### Signature

```php
public function setDocumentDeliveryNoteReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Delivery slip number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Delivery slip date

#### Returns

Returns a value of type __static__

### addDocumentDeliveryNoteReference

#### Summary

_Add an additional delivery note_

#### Signature

```php
public function addDocumentDeliveryNoteReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Delivery slip number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Delivery slip date

#### Returns

Returns a value of type __static__

### setDocumentSupplyChainEvent

#### Summary

_Set the date of the delivery_

#### Signature

```php
public function setDocumentSupplyChainEvent(?DateTimeInterface $newDate = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDate | DateTimeInterface | :heavy_check_mark: | Actual delivery date

#### Returns

Returns a value of type __static__

### setDocumentBuyerReference

#### Summary

_Set the identifier assigned by the buyer and used for internal routing_

#### Signature

```php
public function setDocumentBuyerReference(?string $newBuyerReference = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBuyerReference | string | :heavy_check_mark: | An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __static__

### setDocumentDeliveryTerms

#### Summary

_Set information on the delivery conditions_

#### Signature

```php
public function setDocumentDeliveryTerms(?string $newCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newCode | string | :heavy_check_mark: | The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS

#### Returns

Returns a value of type __static__

### setDocumentSellerName

#### Summary

_Set the name of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentSellerName

#### Summary

_Add a name of the seller/supplier party_

#### Signature

```php
public function addDocumentSellerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentSellerDescription

#### Summary

_Set a description of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Further legal information that is relevant for the seller

#### Returns

Returns a value of type __static__

### addDocumentSellerDescription

#### Summary

_Add a description of the seller/supplier party_

#### Signature

```php
public function addDocumentSellerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Further legal information that is relevant for the seller

#### Returns

Returns a value of type __static__

### setDocumentSellerRoleCode

#### Summary

_Set the role code of the Seller trade party._

#### Signature

```php
public function setDocumentSellerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentSellerRoleCode

#### Summary

_Add the role code of the Seller trade party._

#### Signature

```php
public function addDocumentSellerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentSellerId

#### Summary

_Set the ID of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentSellerId

#### Summary

_Add an ID to the seller/supplier party_

#### Signature

```php
public function addDocumentSellerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentSellerGlobalId

#### Summary

_Set the Global ID of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentSellerGlobalId

#### Summary

_Add an ID to the seller/supplier party_

#### Signature

```php
public function addDocumentSellerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRegistration

#### Summary

_Set the Tax Registration of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRegistration

#### Summary

_Add an Tax Registration to the seller/supplier party_

#### Signature

```php
public function addDocumentSellerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentSellerAddress

#### Summary

_Set the address of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentSellerAddress

#### Summary

_Add an address to the seller/supplier party_

#### Signature

```php
public function addDocumentSellerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentSellerLegalOrganisation

#### Summary

_Set the legal information of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentSellerLegalOrganisation

#### Summary

_Add a legal information of the seller/supplier party_

#### Signature

```php
public function addDocumentSellerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentSellerContact

#### Summary

_Set the contact information of the seller/supplier party_

_For EN 16931-compliant CII output, `$newPersonName` and `$newDepartmentName` are alternative CII representations<br/>of the seller contact point (BT-41) and must not both be populated (CII-SR-465). The builder does not apply any precedence._

#### Signature

```php
public function setDocumentSellerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentSellerContact

#### Summary

_Add contact information of the seller/supplier party_

_For EN 16931-compliant CII output, `$newPersonName` and `$newDepartmentName` are alternative CII representations<br/>of the seller contact point (BT-41) and must not both be populated (CII-SR-465). The builder does not apply any precedence._

#### Signature

```php
public function addDocumentSellerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentSellerCommunication

#### Summary

_Set communication information of the seller/supplier party_

#### Signature

```php
public function setDocumentSellerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentSellerCommunication

#### Summary

_Add communication information of the seller/supplier party_

#### Signature

```php
public function addDocumentSellerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentBuyerName

#### Summary

_Set the name of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentBuyerName

#### Summary

_Add a name of the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentBuyerDescription

#### Summary

_Set a description of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer/customer party

#### Returns

Returns a value of type __static__

### addDocumentBuyerDescription

#### Summary

_Add a description of the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer/customer party

#### Returns

Returns a value of type __static__

### setDocumentBuyerRoleCode

#### Summary

_Set the role code of the Buyer trade party._

#### Signature

```php
public function setDocumentBuyerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentBuyerRoleCode

#### Summary

_Add the role code of the Buyer trade party._

#### Signature

```php
public function addDocumentBuyerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentBuyerId

#### Summary

_Set the ID of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentBuyerId

#### Summary

_Add an ID to the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentBuyerGlobalId

#### Summary

_Set the Global ID of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentBuyerGlobalId

#### Summary

_Add an ID to the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRegistration

#### Summary

_Set the Tax Registration of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRegistration

#### Summary

_Add an Tax Registration to the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentBuyerAddress

#### Summary

_Set the address of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentBuyerAddress

#### Summary

_Add an address to the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentBuyerLegalOrganisation

#### Summary

_Set the legal information of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentBuyerLegalOrganisation

#### Summary

_Add a legal information of the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentBuyerContact

#### Summary

_Set the contact information of the buyer/customer party_

_For EN 16931-compliant CII output, `$newPersonName` and `$newDepartmentName` are alternative CII representations<br/>of the buyer contact point (BT-56) and must not both be populated (CII-SR-466). The builder does not apply any precedence._

#### Signature

```php
public function setDocumentBuyerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: |
| newDepartmentName | string | :heavy_check_mark: |
| newPhoneNumber | string | :heavy_check_mark: |
| newFaxNumber | string | :heavy_check_mark: |
| newEmailAddress | string | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### addDocumentBuyerContact

#### Summary

_Add contact information of the buyer/customer party_

_For EN 16931-compliant CII output, `$newPersonName` and `$newDepartmentName` are alternative CII representations<br/>of the buyer contact point (BT-56) and must not both be populated (CII-SR-466). The builder does not apply any precedence._

#### Signature

```php
public function addDocumentBuyerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentBuyerCommunication

#### Summary

_Set communication information of the buyer/customer party_

#### Signature

```php
public function setDocumentBuyerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentBuyerCommunication

#### Summary

_Add a communication information of the buyer/customer party_

#### Signature

```php
public function addDocumentBuyerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerName

#### Summary

_Set the name of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerName

#### Summary

_Add a name of the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerDescription

#### Summary

_Set a description of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer requisitioner party

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerDescription

#### Summary

_Add a description of the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer requisitioner party

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerRoleCode

#### Summary

_Set the role code of the BuyerRequisitioner trade party._

#### Signature

```php
public function setDocumentBuyerRequisitionerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerRoleCode

#### Summary

_Add the role code of the BuyerRequisitioner trade party._

#### Signature

```php
public function addDocumentBuyerRequisitionerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerId

#### Summary

_Set the ID of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerId

#### Summary

_Add an ID to the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerGlobalId

#### Summary

_Set the Global ID of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerGlobalId

#### Summary

_Add an ID to the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Set the Tax Registration of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Add an Tax Registration to the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerAddress

#### Summary

_Set the address of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerAddress

#### Summary

_Add an address to the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Set the legal information of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Add a legal information of the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerContact

#### Summary

_Set the contact information of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: |
| newDepartmentName | string | :heavy_check_mark: |
| newPhoneNumber | string | :heavy_check_mark: |
| newFaxNumber | string | :heavy_check_mark: |
| newEmailAddress | string | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerContact

#### Summary

_Add contact information of the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentBuyerRequisitionerCommunication

#### Summary

_Set communication information of the buyer requisitioner party_

#### Signature

```php
public function setDocumentBuyerRequisitionerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentBuyerRequisitionerCommunication

#### Summary

_Add a communication information of the buyer requisitioner party_

#### Signature

```php
public function addDocumentBuyerRequisitionerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeName

#### Summary

_Set the name of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeName

#### Summary

_Add a name of the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeDescription

#### Summary

_Set a description of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the seller's tax representative party

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeDescription

#### Summary

_Add a description of the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the seller's tax representative party

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeRoleCode

#### Summary

_Set the role code of the SellerTaxRepresentative trade party._

#### Signature

```php
public function setDocumentSellerTaxRepresentativeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeRoleCode

#### Summary

_Add the role code of the SellerTaxRepresentative trade party._

#### Signature

```php
public function addDocumentSellerTaxRepresentativeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeId

#### Summary

_Set the ID of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeId

#### Summary

_Add an ID to the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Set the Global ID of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Add an ID to the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Set the Tax Registration of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Add an Tax Registration to the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeAddress

#### Summary

_Set the address of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeAddress

#### Summary

_Add an address to the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Set the legal information of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Add a legal information of the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeContact

#### Summary

_Set the contact information of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeContact

#### Summary

_Add contact information of the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentSellerTaxRepresentativeCommunication

#### Summary

_Set communication information of the seller's tax representative party_

#### Signature

```php
public function setDocumentSellerTaxRepresentativeCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeCommunication

#### Summary

_Add a communication information of the seller's tax representative party_

#### Signature

```php
public function addDocumentSellerTaxRepresentativeCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeName

#### Summary

_Set the name of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeName

#### Summary

_Add a name of the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeDescription

#### Summary

_Set a description of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer's tax representative party

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeDescription

#### Summary

_Add a description of the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer's tax representative party

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeRoleCode

#### Summary

_Set the role code of the BuyerTaxRepresentative trade party._

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeRoleCode

#### Summary

_Add the role code of the BuyerTaxRepresentative trade party._

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeId

#### Summary

_Set the ID of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeId

#### Summary

_Add an ID to the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Set the Global ID of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Add an ID to the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Set the Tax Registration of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Add an Tax Registration to the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeAddress

#### Summary

_Set the address of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeAddress

#### Summary

_Add an address to the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Set the legal information of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Add a legal information of the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeContact

#### Summary

_Set the contact information of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeContact

#### Summary

_Add contact information of the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentBuyerTaxRepresentativeCommunication

#### Summary

_Set communication information of the buyer's tax representative party_

#### Signature

```php
public function setDocumentBuyerTaxRepresentativeCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeCommunication

#### Summary

_Add a communication information of the buyer's tax representative party_

#### Signature

```php
public function addDocumentBuyerTaxRepresentativeCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentName

#### Summary

_Set the name of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentName

#### Summary

_Add a name of the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentDescription

#### Summary

_Set a description of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the sales agent party

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentDescription

#### Summary

_Add a description of the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the sales agent party

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentRoleCode

#### Summary

_Set the role code of the SalesAgent trade party._

#### Signature

```php
public function setDocumentSalesAgentRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentRoleCode

#### Summary

_Add the role code of the SalesAgent trade party._

#### Signature

```php
public function addDocumentSalesAgentRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentId

#### Summary

_Set the ID of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentId

#### Summary

_Add an ID to the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentGlobalId

#### Summary

_Set the Global ID of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentGlobalId

#### Summary

_Add an ID to the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentTaxRegistration

#### Summary

_Set the Tax Registration of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentTaxRegistration

#### Summary

_Add an Tax Registration to the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentAddress

#### Summary

_Set the address of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentAddress

#### Summary

_Add an address to the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentLegalOrganisation

#### Summary

_Set the legal information of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentLegalOrganisation

#### Summary

_Add a legal information of the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentContact

#### Summary

_Set the contact information of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentContact

#### Summary

_Add contact information of the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentSalesAgentCommunication

#### Summary

_Set communication information of the sales agent party_

#### Signature

```php
public function setDocumentSalesAgentCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentCommunication

#### Summary

_Add a communication information of the sales agent party_

#### Signature

```php
public function addDocumentSalesAgentCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentName

#### Summary

_Set the name of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentName

#### Summary

_Add a name of the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentDescription

#### Summary

_Set a description of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer agent party

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentDescription

#### Summary

_Add a description of the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer agent party

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentRoleCode

#### Summary

_Set the role code of the BuyerAgent trade party._

#### Signature

```php
public function setDocumentBuyerAgentRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentRoleCode

#### Summary

_Add the role code of the BuyerAgent trade party._

#### Signature

```php
public function addDocumentBuyerAgentRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentId

#### Summary

_Set the ID of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentId

#### Summary

_Add an ID to the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentGlobalId

#### Summary

_Set the Global ID of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentGlobalId

#### Summary

_Add an ID to the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentTaxRegistration

#### Summary

_Set the Tax Registration of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentTaxRegistration

#### Summary

_Add an Tax Registration to the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentAddress

#### Summary

_Set the address of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentAddress

#### Summary

_Add an address to the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentLegalOrganisation

#### Summary

_Set the legal information of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentLegalOrganisation

#### Summary

_Add a legal information of the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentContact

#### Summary

_Set the contact information of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentContact

#### Summary

_Add contact information of the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentBuyerAgentCommunication

#### Summary

_Set communication information of the buyer agent party_

#### Signature

```php
public function setDocumentBuyerAgentCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentCommunication

#### Summary

_Add a communication information of the buyer agent party_

#### Signature

```php
public function addDocumentBuyerAgentCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserName

#### Summary

_Set the name of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserName

#### Summary

_Add a name of the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserDescription

#### Summary

_Set a description of the product end user party_

#### Signature

```php
public function setDocumentProductEndUserDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the product end user party

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserDescription

#### Summary

_Add a description of the product end user party_

#### Signature

```php
public function addDocumentProductEndUserDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the product end user party

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserRoleCode

#### Summary

_Set the role code of the ProductEndUser trade party._

#### Signature

```php
public function setDocumentProductEndUserRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserRoleCode

#### Summary

_Add the role code of the ProductEndUser trade party._

#### Signature

```php
public function addDocumentProductEndUserRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserId

#### Summary

_Set the ID of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserId

#### Summary

_Add an ID to the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserGlobalId

#### Summary

_Set the Global ID of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserGlobalId

#### Summary

_Add an ID to the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserTaxRegistration

#### Summary

_Set the Tax Registration of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserTaxRegistration

#### Summary

_Add an Tax Registration to the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserAddress

#### Summary

_Set the address of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserAddress

#### Summary

_Add an address to the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserLegalOrganisation

#### Summary

_Set the legal information of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserLegalOrganisation

#### Summary

_Add a legal information of the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserContact

#### Summary

_Set the contact information of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserContact

#### Summary

_Add contact information of the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentProductEndUserCommunication

#### Summary

_Set communication information of the product end-user party_

#### Signature

```php
public function setDocumentProductEndUserCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentProductEndUserCommunication

#### Summary

_Add a communication information of the product end-user party_

#### Signature

```php
public function addDocumentProductEndUserCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentShipToName

#### Summary

_Set the name of the Ship-To party_

#### Signature

```php
public function setDocumentShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentShipToName

#### Summary

_Add a name of the Ship-To party_

#### Signature

```php
public function addDocumentShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentShipToDescription

#### Summary

_Set a description of the ship-to party_

#### Signature

```php
public function setDocumentShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ship-to party

#### Returns

Returns a value of type __static__

### addDocumentShipToDescription

#### Summary

_Add a description of the ship-to party_

#### Signature

```php
public function addDocumentShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ship-to party

#### Returns

Returns a value of type __static__

### setDocumentShipToRoleCode

#### Summary

_Set the role code of the ShipTo trade party._

#### Signature

```php
public function setDocumentShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentShipToRoleCode

#### Summary

_Add the role code of the ShipTo trade party._

#### Signature

```php
public function addDocumentShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentShipToId

#### Summary

_Set the ID of the Ship-To party_

#### Signature

```php
public function setDocumentShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentShipToId

#### Summary

_Add an ID to the Ship-To party_

#### Signature

```php
public function addDocumentShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentShipToGlobalId

#### Summary

_Set the Global ID of the Ship-To party_

#### Signature

```php
public function setDocumentShipToGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentShipToGlobalId

#### Summary

_Add an ID to the Ship-To party_

#### Signature

```php
public function addDocumentShipToGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentShipToTaxRegistration

#### Summary

_Set the Tax Registration of the Ship-To party_

#### Signature

```php
public function setDocumentShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentShipToTaxRegistration

#### Summary

_Add an Tax Registration to the Ship-To party_

#### Signature

```php
public function addDocumentShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentShipToAddress

#### Summary

_Set the address of the Ship-To party_

#### Signature

```php
public function setDocumentShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentShipToAddress

#### Summary

_Add an address to the Ship-To party_

#### Signature

```php
public function addDocumentShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentShipToLegalOrganisation

#### Summary

_Set the legal information of the Ship-To party_

#### Signature

```php
public function setDocumentShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentShipToLegalOrganisation

#### Summary

_Add a legal information of the Ship-To party_

#### Signature

```php
public function addDocumentShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentShipToContact

#### Summary

_Set the contact information of the Ship-To party_

#### Signature

```php
public function setDocumentShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentShipToContact

#### Summary

_Add contact information of the Ship-To party_

#### Signature

```php
public function addDocumentShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentShipToCommunication

#### Summary

_Set communication information of the Ship-To party_

#### Signature

```php
public function setDocumentShipToCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentShipToCommunication

#### Summary

_Add a communication information of the Ship-To party_

#### Signature

```php
public function addDocumentShipToCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToName

#### Summary

_Set the name of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToName

#### Summary

_Add a name of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToDescription

#### Summary

_Set a description of the ultimate ship-to party_

#### Signature

```php
public function setDocumentUltimateShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ultimate ship-to party

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToDescription

#### Summary

_Add a description of the ultimate ship-to party_

#### Signature

```php
public function addDocumentUltimateShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ultimate ship-to party

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToRoleCode

#### Summary

_Set the role code of the UltimateShipTo trade party._

#### Signature

```php
public function setDocumentUltimateShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToRoleCode

#### Summary

_Add the role code of the UltimateShipTo trade party._

#### Signature

```php
public function addDocumentUltimateShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToId

#### Summary

_Set the ID of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToId

#### Summary

_Add an ID to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToGlobalId

#### Summary

_Set the Global ID of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToGlobalId

#### Summary

_Add an ID to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToTaxRegistration

#### Summary

_Set the Tax Registration of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToTaxRegistration

#### Summary

_Add an Tax Registration to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToAddress

#### Summary

_Set the address of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToAddress

#### Summary

_Add an address to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToLegalOrganisation

#### Summary

_Set the legal information of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToLegalOrganisation

#### Summary

_Add a legal information of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToContact

#### Summary

_Set the contact information of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToContact

#### Summary

_Add contact information of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentUltimateShipToCommunication

#### Summary

_Set communication information of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentUltimateShipToCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToCommunication

#### Summary

_Add a communication information of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentUltimateShipToCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentShipFromName

#### Summary

_Set the name of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentShipFromName

#### Summary

_Add a name of the Ship-From party_

#### Signature

```php
public function addDocumentShipFromName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentShipFromDescription

#### Summary

_Set a description of the ship-from party_

#### Signature

```php
public function setDocumentShipFromDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ship-from party

#### Returns

Returns a value of type __static__

### addDocumentShipFromDescription

#### Summary

_Add a description of the ship-from party_

#### Signature

```php
public function addDocumentShipFromDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ship-from party

#### Returns

Returns a value of type __static__

### setDocumentShipFromRoleCode

#### Summary

_Set the role code of the ShipFrom trade party._

#### Signature

```php
public function setDocumentShipFromRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentShipFromRoleCode

#### Summary

_Add the role code of the ShipFrom trade party._

#### Signature

```php
public function addDocumentShipFromRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentShipFromId

#### Summary

_Set the ID of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentShipFromId

#### Summary

_Add an ID to the Ship-From party_

#### Signature

```php
public function addDocumentShipFromId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentShipFromGlobalId

#### Summary

_Set the Global ID of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentShipFromGlobalId

#### Summary

_Add an ID to the Ship-From party_

#### Signature

```php
public function addDocumentShipFromGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentShipFromTaxRegistration

#### Summary

_Set the Tax Registration of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentShipFromTaxRegistration

#### Summary

_Add an Tax Registration to the Ship-From party_

#### Signature

```php
public function addDocumentShipFromTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentShipFromAddress

#### Summary

_Set the address of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentShipFromAddress

#### Summary

_Add an address to the Ship-From party_

#### Signature

```php
public function addDocumentShipFromAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentShipFromLegalOrganisation

#### Summary

_Set the legal information of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentShipFromLegalOrganisation

#### Summary

_Add a legal information of the Ship-From party_

#### Signature

```php
public function addDocumentShipFromLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentShipFromContact

#### Summary

_Set the contact information of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentShipFromContact

#### Summary

_Add contact information of the Ship-From party_

#### Signature

```php
public function addDocumentShipFromContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentShipFromCommunication

#### Summary

_Set communication information of the Ship-From party_

#### Signature

```php
public function setDocumentShipFromCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentShipFromCommunication

#### Summary

_Add a communication information of the Ship-From party_

#### Signature

```php
public function addDocumentShipFromCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentInvoicerName

#### Summary

_Set the name of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentInvoicerName

#### Summary

_Add a name of the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentInvoicerDescription

#### Summary

_Set a description of the invoicer party_

#### Signature

```php
public function setDocumentInvoicerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the invoicer party

#### Returns

Returns a value of type __static__

### addDocumentInvoicerDescription

#### Summary

_Add a description of the invoicer party_

#### Signature

```php
public function addDocumentInvoicerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the invoicer party

#### Returns

Returns a value of type __static__

### setDocumentInvoicerRoleCode

#### Summary

_Set the role code of the Invoicer trade party._

#### Signature

```php
public function setDocumentInvoicerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentInvoicerRoleCode

#### Summary

_Add the role code of the Invoicer trade party._

#### Signature

```php
public function addDocumentInvoicerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentInvoicerId

#### Summary

_Set the ID of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentInvoicerId

#### Summary

_Add an ID to the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentInvoicerGlobalId

#### Summary

_Set the Global ID of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentInvoicerGlobalId

#### Summary

_Add an ID to the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentInvoicerTaxRegistration

#### Summary

_Set the Tax Registration of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentInvoicerTaxRegistration

#### Summary

_Add an Tax Registration to the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentInvoicerAddress

#### Summary

_Set the address of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentInvoicerAddress

#### Summary

_Add an address to the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentInvoicerLegalOrganisation

#### Summary

_Set the legal information of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentInvoicerLegalOrganisation

#### Summary

_Add a legal information of the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentInvoicerContact

#### Summary

_Set the contact information of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentInvoicerContact

#### Summary

_Add contact information of the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentInvoicerCommunication

#### Summary

_Set communication information of the Invoicer party_

#### Signature

```php
public function setDocumentInvoicerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentInvoicerCommunication

#### Summary

_Add communication information of the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeName

#### Summary

_Set the name of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeName

#### Summary

_Add a name of the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeDescription

#### Summary

_Set a description of the invoicee party_

#### Signature

```php
public function setDocumentInvoiceeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the invoicee party

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeDescription

#### Summary

_Add a description of the invoicee party_

#### Signature

```php
public function addDocumentInvoiceeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the invoicee party

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeRoleCode

#### Summary

_Set the role code of the Invoicee trade party._

#### Signature

```php
public function setDocumentInvoiceeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeRoleCode

#### Summary

_Add the role code of the Invoicee trade party._

#### Signature

```php
public function addDocumentInvoiceeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeId

#### Summary

_Set the ID of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeId

#### Summary

_Add an ID to the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeGlobalId

#### Summary

_Set the Global ID of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeGlobalId

#### Summary

_Add an ID to the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeTaxRegistration

#### Summary

_Set the Tax Registration of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeTaxRegistration

#### Summary

_Add an Tax Registration to the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeAddress

#### Summary

_Set the address of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeAddress

#### Summary

_Add an address to the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeLegalOrganisation

#### Summary

_Set the legal information of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeLegalOrganisation

#### Summary

_Add a legal information of the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeContact

#### Summary

_Set the contact information of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeContact

#### Summary

_Add contact information of the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentInvoiceeCommunication

#### Summary

_Set communication information of the Invoicee party_

#### Signature

```php
public function setDocumentInvoiceeCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentInvoiceeCommunication

#### Summary

_Add a communication information of the Invoicee party_

#### Signature

```php
public function addDocumentInvoiceeCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPayeeName

#### Summary

_Set the name of the Payee party_

#### Signature

```php
public function setDocumentPayeeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentPayeeName

#### Summary

_Add a name of the Payee party_

#### Signature

```php
public function addDocumentPayeeName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentPayeeDescription

#### Summary

_Set a description of the payee party_

#### Signature

```php
public function setDocumentPayeeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the payee party

#### Returns

Returns a value of type __static__

### addDocumentPayeeDescription

#### Summary

_Add a description of the payee party_

#### Signature

```php
public function addDocumentPayeeDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the payee party

#### Returns

Returns a value of type __static__

### setDocumentPayeeRoleCode

#### Summary

_Set the role code of the Payee trade party._

#### Signature

```php
public function setDocumentPayeeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentPayeeRoleCode

#### Summary

_Add the role code of the Payee trade party._

#### Signature

```php
public function addDocumentPayeeRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentPayeeId

#### Summary

_Set the ID of the Payee party_

#### Signature

```php
public function setDocumentPayeeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentPayeeId

#### Summary

_Add an ID to the Payee party_

#### Signature

```php
public function addDocumentPayeeId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentPayeeGlobalId

#### Summary

_Set the Global ID of the Payee party_

#### Signature

```php
public function setDocumentPayeeGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentPayeeGlobalId

#### Summary

_Add an ID to the Payee party_

#### Signature

```php
public function addDocumentPayeeGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentPayeeTaxRegistration

#### Summary

_Set the Tax Registration of the Payee party_

#### Signature

```php
public function setDocumentPayeeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentPayeeTaxRegistration

#### Summary

_Add an Tax Registration to the Payee party_

#### Signature

```php
public function addDocumentPayeeTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentPayeeAddress

#### Summary

_Set the address of the Payee party_

#### Signature

```php
public function setDocumentPayeeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentPayeeAddress

#### Summary

_Add an address to the Payee party_

#### Signature

```php
public function addDocumentPayeeAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentPayeeLegalOrganisation

#### Summary

_Set the legal information of the Payee party_

#### Signature

```php
public function setDocumentPayeeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentPayeeLegalOrganisation

#### Summary

_Add a legal information of the Payee party_

#### Signature

```php
public function addDocumentPayeeLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentPayeeContact

#### Summary

_Set the contact information of the Payee party_

#### Signature

```php
public function setDocumentPayeeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentPayeeContact

#### Summary

_Add contact information of the Payee party_

#### Signature

```php
public function addDocumentPayeeContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentPayeeCommunication

#### Summary

_Set communication information of the Payee party_

#### Signature

```php
public function setDocumentPayeeCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentPayeeCommunication

#### Summary

_Add a communication information of the Payee party_

#### Signature

```php
public function addDocumentPayeeCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPayerName

#### Summary

_Set the name of the Payer party_

#### Signature

```php
public function setDocumentPayerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentPayerName

#### Summary

_Add a name of the Payer party_

#### Signature

```php
public function addDocumentPayerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentPayerDescription

#### Summary

_Set a description of the payer party_

#### Signature

```php
public function setDocumentPayerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the payer party

#### Returns

Returns a value of type __static__

### addDocumentPayerDescription

#### Summary

_Add a description of the payer party_

#### Signature

```php
public function addDocumentPayerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the payer party

#### Returns

Returns a value of type __static__

### setDocumentPayerRoleCode

#### Summary

_Set the role code of the Payer trade party._

#### Signature

```php
public function setDocumentPayerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentPayerRoleCode

#### Summary

_Add the role code of the Payer trade party._

#### Signature

```php
public function addDocumentPayerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentPayerId

#### Summary

_Set the ID of the Payer party_

#### Signature

```php
public function setDocumentPayerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentPayerId

#### Summary

_Add an ID to the Payer party_

#### Signature

```php
public function addDocumentPayerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentPayerGlobalId

#### Summary

_Set the Global ID of the Payer party_

#### Signature

```php
public function setDocumentPayerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentPayerGlobalId

#### Summary

_Add an ID to the Payer party_

#### Signature

```php
public function addDocumentPayerGlobalId(?string $newGlobalId = null, ?string $newGlobalIdType = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentPayerTaxRegistration

#### Summary

_Set the Tax Registration of the Payer party_

#### Signature

```php
public function setDocumentPayerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentPayerTaxRegistration

#### Summary

_Add an Tax Registration to the Payer party_

#### Signature

```php
public function addDocumentPayerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentPayerAddress

#### Summary

_Set the address of the Payer party_

#### Signature

```php
public function setDocumentPayerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentPayerAddress

#### Summary

_Add an address to the Payer party_

#### Signature

```php
public function addDocumentPayerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentPayerLegalOrganisation

#### Summary

_Set the legal information of the Payer party_

#### Signature

```php
public function setDocumentPayerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentPayerLegalOrganisation

#### Summary

_Add a legal information of the Payer party_

#### Signature

```php
public function addDocumentPayerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentPayerContact

#### Summary

_Set the contact information of the Payer party_

#### Signature

```php
public function setDocumentPayerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentPayerContact

#### Summary

_Add contact information of the Payer party_

#### Signature

```php
public function addDocumentPayerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentPayerCommunication

#### Summary

_Set communication information of the Payer party_

#### Signature

```php
public function setDocumentPayerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentPayerCommunication

#### Summary

_Add a communication information of the Payer party_

#### Signature

```php
public function addDocumentPayerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPaymentMean

#### Summary

_Set Payment mean_

#### Signature

```php
public function setDocumentPaymentMean(
  ?string $newTypeCode = null,
  ?string $newName = null,
  ?string $newFinancialCardId = null,
  ?string $newFinancialCardHolder = null,
  ?string $newBuyerIban = null,
  ?string $newPayeeIban = null,
  ?string $newPayeeAccountName = null,
  ?string $newPayeeProprietaryId = null,
  ?string $newPayeeBic = null,
  ?string $newPaymentReference = null,
  ?string $newMandate = null,
  ?string $newBuyerAccountName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTypeCode | string | :heavy_check_mark: | Expected or used means of payment expressed as a code
| newName | string | :heavy_check_mark: | Expected or used means of payment expressed in text form
| newFinancialCardId | string | :heavy_check_mark: | Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | Name of the payment card holder
| newBuyerIban | string | :heavy_check_mark: | Identifier of the account to be debited
| newPayeeIban | string | :heavy_check_mark: | Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | Text value used to link the payment to the invoice issued by the seller
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | Name of the account to be debited

#### Returns

Returns a value of type __static__

### addDocumentPaymentMean

#### Summary

_Add Payment mean_

#### Signature

```php
public function addDocumentPaymentMean(
  ?string $newTypeCode = null,
  ?string $newName = null,
  ?string $newFinancialCardId = null,
  ?string $newFinancialCardHolder = null,
  ?string $newBuyerIban = null,
  ?string $newPayeeIban = null,
  ?string $newPayeeAccountName = null,
  ?string $newPayeeProprietaryId = null,
  ?string $newPayeeBic = null,
  ?string $newPaymentReference = null,
  ?string $newMandate = null,
  ?string $newBuyerAccountName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTypeCode | string | :heavy_check_mark: | Expected or used means of payment expressed as a code
| newName | string | :heavy_check_mark: | Expected or used means of payment expressed in text form
| newFinancialCardId | string | :heavy_check_mark: | Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | Name of the payment card holder
| newBuyerIban | string | :heavy_check_mark: | Identifier of the account to be debited
| newPayeeIban | string | :heavy_check_mark: | Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | Text value used to link the payment to the invoice issued by the seller
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | Name of the account to be debited

#### Returns

Returns a value of type __static__

### setDocumentPaymentMeanAsCreditTransferSepa

#### Summary

_Set Payment mean (as SEPA credit transfer, German: Überweisung)_

#### Signature

```php
public function setDocumentPaymentMeanAsCreditTransferSepa(
  ?string $newPayeeIban = null,
  ?string $newPayeeAccountName = null,
  ?string $newPayeeProprietaryId = null,
  ?string $newPayeeBic = null,
  ?string $newPaymentReference = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPayeeIban | string | :heavy_check_mark: | Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | Text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### addDocumentPaymentMeanAsCreditTransferSepa

#### Summary

_Add Payment mean (as SEPA credit transfer, German: Überweisung)_

#### Signature

```php
public function addDocumentPaymentMeanAsCreditTransferSepa(
  ?string $newPayeeIban = null,
  ?string $newPayeeAccountName = null,
  ?string $newPayeeProprietaryId = null,
  ?string $newPayeeBic = null,
  ?string $newPaymentReference = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPayeeIban | string | :heavy_check_mark: | Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | Text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### setDocumentPaymentMeanAsCreditTransferNoSepa

#### Summary

_Set Payment mean (as non-SEPA credit transfer, German: Überweisung)_

#### Signature

```php
public function setDocumentPaymentMeanAsCreditTransferNoSepa(
  ?string $newPayeeIban = null,
  ?string $newPayeeAccountName = null,
  ?string $newPayeeProprietaryId = null,
  ?string $newPayeeBic = null,
  ?string $newPaymentReference = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPayeeIban | string | :heavy_check_mark: | Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | Text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### addDocumentPaymentMeanAsCreditTransferNoSepa

#### Summary

_Add Payment mean (as non-SEPA credit transfer, German: Überweisung)_

#### Signature

```php
public function addDocumentPaymentMeanAsCreditTransferNoSepa(
  ?string $newPayeeIban = null,
  ?string $newPayeeAccountName = null,
  ?string $newPayeeProprietaryId = null,
  ?string $newPayeeBic = null,
  ?string $newPaymentReference = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPayeeIban | string | :heavy_check_mark: | Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | Text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### setDocumentPaymentMeanAsDirectDebitSepa

#### Summary

_Set Payment mean (as SEPA direct debit, German: Lastschrift)_

#### Signature

```php
public function setDocumentPaymentMeanAsDirectDebitSepa(
  ?string $newBuyerIban = null,
  ?string $newMandate = null,
  ?string $newBuyerAccountName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBuyerIban | string | :heavy_check_mark: | Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | Name of the account to be debited

#### Returns

Returns a value of type __static__

### addDocumentPaymentMeanAsDirectDebitSepa

#### Summary

_Add Payment mean (as SEPA direct debit, German: Lastschrift)_

#### Signature

```php
public function addDocumentPaymentMeanAsDirectDebitSepa(
  ?string $newBuyerIban = null,
  ?string $newMandate = null,
  ?string $newBuyerAccountName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBuyerIban | string | :heavy_check_mark: | Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | Name of the account to be debited

#### Returns

Returns a value of type __static__

### setDocumentPaymentMeanAsDirectDebitNoSepa

#### Summary

_Set Payment mean (as non-SEPA direct debit, German: Lastschrift)_

#### Signature

```php
public function setDocumentPaymentMeanAsDirectDebitNoSepa(
  ?string $newBuyerIban = null,
  ?string $newMandate = null,
  ?string $newBuyerAccountName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBuyerIban | string | :heavy_check_mark: | Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | Name of the account to be debited

#### Returns

Returns a value of type __static__

### addDocumentPaymentMeanAsDirectDebitNoSepa

#### Summary

_Add Payment mean (as non SEPA direct debit, German: Lastschrift)_

#### Signature

```php
public function addDocumentPaymentMeanAsDirectDebitNoSepa(
  ?string $newBuyerIban = null,
  ?string $newMandate = null,
  ?string $newBuyerAccountName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBuyerIban | string | :heavy_check_mark: | Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | Name of the account to be debited

#### Returns

Returns a value of type __static__

### setDocumentPaymentMeanAsPaymentCard

#### Summary

_Set Payment mean (as payment card)_

#### Signature

```php
public function setDocumentPaymentMeanAsPaymentCard(
  ?string $newFinancialCardId = null,
  ?string $newFinancialCardHolder = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFinancialCardId | string | :heavy_check_mark: | Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | Name of the payment card holder

#### Returns

Returns a value of type __static__

### addDocumentPaymentMeanAsPaymentCard

#### Summary

_Add Payment mean (as payment card)_

#### Signature

```php
public function addDocumentPaymentMeanAsPaymentCard(
  ?string $newFinancialCardId = null,
  ?string $newFinancialCardHolder = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFinancialCardId | string | :heavy_check_mark: | Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | Name of the payment card holder

#### Returns

Returns a value of type __static__

### setDocumentPaymentCreditorReferenceID

#### Summary

_Set Unique bank details of the payee or the seller_

#### Signature

```php
public function setDocumentPaymentCreditorReferenceID(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | Creditor identifier

#### Returns

Returns a value of type __static__

### addDocumentPaymentCreditorReferenceID

#### Summary

_Add Unique bank details of the payee or the seller_

#### Signature

```php
public function addDocumentPaymentCreditorReferenceID(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | Creditor identifier

#### Returns

Returns a value of type __static__

### setDocumentPaymentReference

#### Summary

_Set a link to the invoice issued by the seller_

#### Signature

```php
public function setDocumentPaymentReference(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | A text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### addDocumentPaymentReference

#### Summary

_Add a link to the invoice issued by the seller_

#### Signature

```php
public function addDocumentPaymentReference(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | A text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### setDocumentPaymentTerm

#### Summary

_Set payment term_

#### Signature

```php
public function setDocumentPaymentTerm(
  ?string $newDescription = null,
  ?DateTimeInterface $newDueDate = null,
  ?string $newMandate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Text description of the payment terms
| newDueDate | DateTimeInterface | :heavy_check_mark: | Date by which payment is due
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference

#### Returns

Returns a value of type __static__

### addDocumentPaymentTerm

#### Summary

_Add payment term_

#### Signature

```php
public function addDocumentPaymentTerm(
  ?string $newDescription = null,
  ?DateTimeInterface $newDueDate = null,
  ?string $newMandate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Text description of the payment terms
| newDueDate | DateTimeInterface | :heavy_check_mark: | Date by which payment is due
| newMandate | string | :heavy_check_mark: | Identification of the mandate reference

#### Returns

Returns a value of type __static__

### setDocumentPaymentDiscountTermsInLastPaymentTerm

#### Summary

_Set payment discount terms in last added payment terms_

#### Signature

```php
public function setDocumentPaymentDiscountTermsInLastPaymentTerm(
  ?float $newBaseAmount = null,
  ?float $newDiscountAmount = null,
  ?float $newDiscountPercent = null,
  ?DateTimeInterface $newBaseDate = null,
  ?float $newBasePeriod = null,
  ?string $newBasePeriodUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseAmount | float | :heavy_check_mark: | Base amount of the payment discount
| newDiscountAmount | float | :heavy_check_mark: | Amount of the payment discount
| newDiscountPercent | float | :heavy_check_mark: | Percentage of the payment discount
| newBaseDate | DateTimeInterface | :heavy_check_mark: | Due date reference date
| newBasePeriod | float | :heavy_check_mark: | Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | Maturity period (unit)

#### Returns

Returns a value of type __static__

### addDocumentPaymentDiscountTermsInLastPaymentTerm

#### Summary

_Add payment discount terms in last added payment terms_

#### Signature

```php
public function addDocumentPaymentDiscountTermsInLastPaymentTerm(
  ?float $newBaseAmount = null,
  ?float $newDiscountAmount = null,
  ?float $newDiscountPercent = null,
  ?DateTimeInterface $newBaseDate = null,
  ?float $newBasePeriod = null,
  ?string $newBasePeriodUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseAmount | float | :heavy_check_mark: | Base amount of the payment discount
| newDiscountAmount | float | :heavy_check_mark: | Amount of the payment discount
| newDiscountPercent | float | :heavy_check_mark: | Percentage of the payment discount
| newBaseDate | DateTimeInterface | :heavy_check_mark: | Due date reference date
| newBasePeriod | float | :heavy_check_mark: | Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | Maturity period (unit)

#### Returns

Returns a value of type __static__

### setDocumentPaymentPenaltyTermsInLastPaymentTerm

#### Summary

_Set payment penalty terms in last added payment terms_

#### Signature

```php
public function setDocumentPaymentPenaltyTermsInLastPaymentTerm(
  ?float $newBaseAmount = null,
  ?float $newPenaltyAmount = null,
  ?float $newPenaltyPercent = null,
  ?DateTimeInterface $newBaseDate = null,
  ?float $newBasePeriod = null,
  ?string $newBasePeriodUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseAmount | float | :heavy_check_mark: | Base amount of the payment penalty
| newPenaltyAmount | float | :heavy_check_mark: | Amount of the payment penalty
| newPenaltyPercent | float | :heavy_check_mark: | Percentage of the payment penalty
| newBaseDate | DateTimeInterface | :heavy_check_mark: | Due date reference date
| newBasePeriod | float | :heavy_check_mark: | Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | Maturity period (unit)

#### Returns

Returns a value of type __static__

### addDocumentPaymentPenaltyTermsInLastPaymentTerm

#### Summary

_Add payment penalty terms in last added payment terms_

#### Signature

```php
public function addDocumentPaymentPenaltyTermsInLastPaymentTerm(
  ?float $newBaseAmount = null,
  ?float $newPenaltyAmount = null,
  ?float $newPenaltyPercent = null,
  ?DateTimeInterface $newBaseDate = null,
  ?float $newBasePeriod = null,
  ?string $newBasePeriodUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseAmount | float | :heavy_check_mark: | Base amount of the payment penalty
| newPenaltyAmount | float | :heavy_check_mark: | Amount of the payment penalty
| newPenaltyPercent | float | :heavy_check_mark: | Percentage of the payment penalty
| newBaseDate | DateTimeInterface | :heavy_check_mark: | Due date reference date
| newBasePeriod | float | :heavy_check_mark: | Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | Maturity period (unit)

#### Returns

Returns a value of type __static__

### setDocumentTax

#### Summary

_Set Document Tax Breakdown_

#### Signature

```php
public function setDocumentTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newBasisAmount = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
  ?DateTimeInterface $newTaxDueDate = null,
  ?string $newTaxDueCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newBasisAmount | float | :heavy_check_mark: | Tax base amount
| newTaxAmount | float | :heavy_check_mark: | Tax total amount
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (Code)
| newTaxDueDate | DateTimeInterface | :heavy_check_mark: | Date on which tax is due
| newTaxDueCode | string | :heavy_check_mark: | Code for the date on which tax is due

#### Returns

Returns a value of type __static__

### addDocumentTax

#### Summary

_Add Document Tax Breakdown_

#### Signature

```php
public function addDocumentTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newBasisAmount = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
  ?DateTimeInterface $newTaxDueDate = null,
  ?string $newTaxDueCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newBasisAmount | float | :heavy_check_mark: | Tax base amount
| newTaxAmount | float | :heavy_check_mark: | Tax total amount
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (Code)
| newTaxDueDate | DateTimeInterface | :heavy_check_mark: | Date on which tax is due
| newTaxDueCode | string | :heavy_check_mark: | Code for the date on which tax is due

#### Returns

Returns a value of type __static__

### setDocumentAllowanceCharge

#### Summary

_Set Document Allowance/Charge_

#### Signature

```php
public function setDocumentAllowanceCharge(
  ?bool $newChargeIndicator = null,
  ?float $newAllowanceChargeAmount = null,
  ?float $newAllowanceChargeBaseAmount = null,
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxPercent = null,
  ?string $newAllowanceChargeReason = null,
  ?string $newAllowanceChargeReasonCode = null,
  ?float $newAllowanceChargePercent = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newChargeIndicator | bool | :heavy_check_mark: | Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newAllowanceChargeReason | string | :heavy_check_mark: | Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

#### Returns

Returns a value of type __static__

### addDocumentAllowanceCharge

#### Summary

_Add Document Allowance/Charge_

#### Signature

```php
public function addDocumentAllowanceCharge(
  ?bool $newChargeIndicator = null,
  ?float $newAllowanceChargeAmount = null,
  ?float $newAllowanceChargeBaseAmount = null,
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxPercent = null,
  ?string $newAllowanceChargeReason = null,
  ?string $newAllowanceChargeReasonCode = null,
  ?float $newAllowanceChargePercent = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newChargeIndicator | bool | :heavy_check_mark: | Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newAllowanceChargeReason | string | :heavy_check_mark: | Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

#### Returns

Returns a value of type __static__

### setDocumentLogisticServiceCharge

#### Summary

_Set Document Logistic Service Charge_

#### Signature

```php
public function setDocumentLogisticServiceCharge(
  ?float $newChargeAmount = null,
  ?string $newDescription = null,
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxPercent = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newChargeAmount | float | :heavy_check_mark: | Amount of the service fee
| newDescription | string | :heavy_check_mark: | Identification of the service fee
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)

#### Returns

Returns a value of type __static__

### addDocumentLogisticServiceCharge

#### Summary

_Add Document Logistic Service Charge_

#### Signature

```php
public function addDocumentLogisticServiceCharge(
  ?float $newChargeAmount = null,
  ?string $newDescription = null,
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxPercent = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newChargeAmount | float | :heavy_check_mark: | Amount of the service fee
| newDescription | string | :heavy_check_mark: | Identification of the service fee
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)

#### Returns

Returns a value of type __static__

### prepareDocumentSummation

#### Summary

_Prepare the document-level summation (Sets all values to zero)_

#### Signature

```php
public function prepareDocumentSummation(): static
{
}

```

#### Returns

Returns a value of type __static__

### setDocumentSummation

#### Summary

_Set the document summation_

#### Signature

```php
public function setDocumentSummation(
  ?float $newNetAmount = null,
  ?float $newChargeTotalAmount = null,
  ?float $newDiscountTotalAmount = null,
  ?float $newTaxBasisAmount = null,
  ?float $newTaxTotalAmount = null,
  ?float $newTaxTotalAmount2 = null,
  ?float $newGrossAmount = null,
  ?float $newDueAmount = null,
  ?float $newPrepaidAmount = null,
  ?float $newRoungingAmount = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newNetAmount | float | :heavy_check_mark: | Sum of the net amounts of all invoice lines
| newChargeTotalAmount | float | :heavy_check_mark: | Sum of the charges
| newDiscountTotalAmount | float | :heavy_check_mark: | Sum of the discounts
| newTaxBasisAmount | float | :heavy_check_mark: | Total invoice amount excluding sales tax
| newTaxTotalAmount | float | :heavy_check_mark: | Total amount of the invoice sales tax (in the invoice currency)
| newTaxTotalAmount2 | float | :heavy_check_mark: | VAT total in the tax accounting currency
| newGrossAmount | float | :heavy_check_mark: | Total invoice amount including sales tax
| newDueAmount | float | :heavy_check_mark: | Payment amount due
| newPrepaidAmount | float | :heavy_check_mark: | Prepayment amount
| newRoungingAmount | float | :heavy_check_mark: | Rounding amount

#### Returns

Returns a value of type __static__

### setDocumentSpecifiedAdvancePayment

#### Summary

_Set the specified advance payment_

#### Signature

```php
public function setDocumentSpecifiedAdvancePayment(
  ?float $newPaidAmount = null,
  ?DateTimeInterface $newFormattedReceivedDateTime = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPaidAmount | float | :heavy_check_mark: | Amount of the advance payment
| newFormattedReceivedDateTime | DateTimeInterface | :heavy_check_mark: | Date on which the advance payment was received

#### Returns

Returns a value of type __static__

### addDocumentSpecifiedAdvancePayment

#### Summary

_Add a specified advance payment_

#### Signature

```php
public function addDocumentSpecifiedAdvancePayment(
  ?float $newPaidAmount = null,
  ?DateTimeInterface $newFormattedReceivedDateTime = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPaidAmount | float | :heavy_check_mark: | Amount of the advance payment
| newFormattedReceivedDateTime | DateTimeInterface | :heavy_check_mark: | Date on which the advance payment was received

#### Returns

Returns a value of type __static__

### setDocumentSpecifiedAdvancePaymentIncludedTradeTax

#### Summary

_Set tax information in the last specified advance payment_

#### Signature

```php
public function setDocumentSpecifiedAdvancePaymentIncludedTradeTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | Tax amount included in the advance payment
| newTaxPercent | float | :heavy_check_mark: | Tax rate (percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (code)

#### Returns

Returns a value of type __static__

### addDocumentSpecifiedAdvancePaymentIncludedTradeTax

#### Summary

_Add tax information to the last specified advance payment_

#### Signature

```php
public function addDocumentSpecifiedAdvancePaymentIncludedTradeTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | Tax amount included in the advance payment
| newTaxPercent | float | :heavy_check_mark: | Tax rate (percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (code)

#### Returns

Returns a value of type __static__

### setDocumentSpecifiedAdvancePaymentInvoiceReference

#### Summary

_Set the invoice reference in the last specified advance payment_

#### Signature

```php
public function setDocumentSpecifiedAdvancePaymentInvoiceReference(
  ?string $newReferenceNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Reference number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Issue date of the reference
| newTypeCode | string | :heavy_check_mark: | Type of the referenced document

#### Returns

Returns a value of type __static__

### addDocumentPosition

#### Summary

_Add a new position to document_

#### Signature

```php
public function addDocumentPosition(
  ?string $newPositionId = null,
  ?string $newParentPositionId = null,
  ?string $newLineStatusCode = null,
  ?string $newLineStatusReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPositionId | string | :heavy_check_mark: | Identification of the position
| newParentPositionId | string | :heavy_check_mark: | Identification of the parent position
| newLineStatusCode | string | :heavy_check_mark: | Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included
| newLineStatusReasonCode | string | :heavy_check_mark: | Type to specify whether the invoice line is

#### Returns

Returns a value of type __static__

### setDocumentPositionNote

#### Summary

_Set text information to latest added position_

#### Signature

```php
public function setDocumentPositionNote(
  ?string $newContent = null,
  ?string $newContentCode = null,
  ?string $newSubjectCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContent | string | :heavy_check_mark: | Text that contains unstructured information that is relevant to the invoice item
| newContentCode | string | :heavy_check_mark: | Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | Code for qualifying the free text for the invoice item

#### Returns

Returns a value of type __static__

### addDocumentPositionNote

#### Summary

_Add text information to latest added position_

#### Signature

```php
public function addDocumentPositionNote(
  ?string $newContent = null,
  ?string $newContentCode = null,
  ?string $newSubjectCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContent | string | :heavy_check_mark: | Text that contains unstructured information that is relevant to the invoice item
| newContentCode | string | :heavy_check_mark: | Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | Code for qualifying the free text for the invoice item

#### Returns

Returns a value of type __static__

### setDocumentPositionProductDetails

#### Summary

_Add product details to latest added position_

#### Signature

```php
public function setDocumentPositionProductDetails(
  ?string $newProductId = null,
  ?string $newProductName = null,
  ?string $newProductDescription = null,
  ?string $newProductSellerId = null,
  ?string $newProductBuyerId = null,
  ?string $newProductGlobalId = null,
  ?string $newProductGlobalIdType = null,
  ?string $newProductIndustryId = null,
  ?string $newProductModelId = null,
  ?string $newProductBatchId = null,
  ?string $newProductBrandName = null,
  ?string $newProductModelName = null,
  ?string $newProductOriginTradeCountry = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductId | string | :heavy_check_mark: | ID of the product (product id, Order-X interoperable)
| newProductName | string | :heavy_check_mark: | Name of the product (product name)
| newProductDescription | string | :heavy_check_mark: | Product description of the item, the item description makes it possible to describe the item
| newProductSellerId | string | :heavy_check_mark: | Identifier assigned to the product by the seller
| newProductBuyerId | string | :heavy_check_mark: | Identifier assigned to the product by the buyer
| newProductGlobalId | string | :heavy_check_mark: | Product global id
| newProductGlobalIdType | string | :heavy_check_mark: | Type of the product global id
| newProductIndustryId | string | :heavy_check_mark: | Id assigned by the industry
| newProductModelId | string | :heavy_check_mark: | Unique model identifier of the product
| newProductBatchId | string | :heavy_check_mark: | Batch (lot) identifier of the product
| newProductBrandName | string | :heavy_check_mark: | Brand name of the product
| newProductModelName | string | :heavy_check_mark: | Model name of the product
| newProductOriginTradeCountry | string | :heavy_check_mark: | Code indicating the country the goods came from

#### Returns

Returns a value of type __static__

### setDocumentPositionProductCharacteristic

#### Summary

_Set product characteristics in latest added position_

#### Signature

```php
public function setDocumentPositionProductCharacteristic(
  ?string $newProductCharacteristicDescription = null,
  ?string $newProductCharacteristicValue = null,
  ?string $newProductCharacteristicType = null,
  ?float $newProductCharacteristicMeasureValue = null,
  ?string $newProductCharacteristicMeasureUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductCharacteristicDescription | string | :heavy_check_mark: | Name of the attribute or characteristic ("Colour")
| newProductCharacteristicValue | string | :heavy_check_mark: | Value of the attribute or characteristic ("Red")
| newProductCharacteristicType | string | :heavy_check_mark: | Type (Code) of product characteristic
| newProductCharacteristicMeasureValue | float | :heavy_check_mark: | Value of the characteristic (numerical measured)
| newProductCharacteristicMeasureUnit | string | :heavy_check_mark: | Unit of value of the characteristic

#### Returns

Returns a value of type __static__

### addDocumentPositionProductCharacteristic

#### Summary

_Add product characteristics in latest added position_

#### Signature

```php
public function addDocumentPositionProductCharacteristic(
  ?string $newProductCharacteristicDescription = null,
  ?string $newProductCharacteristicValue = null,
  ?string $newProductCharacteristicType = null,
  ?float $newProductCharacteristicMeasureValue = null,
  ?string $newProductCharacteristicMeasureUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductCharacteristicDescription | string | :heavy_check_mark: | Name of the attribute or characteristic ("Colour")
| newProductCharacteristicValue | string | :heavy_check_mark: | Value of the attribute or characteristic ("Red")
| newProductCharacteristicType | string | :heavy_check_mark: | Type (Code) of product characteristic
| newProductCharacteristicMeasureValue | float | :heavy_check_mark: | Value of the characteristic (numerical measured)
| newProductCharacteristicMeasureUnit | string | :heavy_check_mark: | Unit of value of the characteristic

#### Returns

Returns a value of type __static__

### setDocumentPositionProductClassification

#### Summary

_Set product classification in latest added position_

#### Signature

```php
public function setDocumentPositionProductClassification(
  ?string $newProductClassificationCode = null,
  ?string $newProductClassificationListId = null,
  ?string $newProductClassificationListVersionId = null,
  ?string $newProductClassificationCodeClassname = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductClassificationCode | string | :heavy_check_mark: | Classification identifier
| newProductClassificationListId | string | :heavy_check_mark: | Identifier for the identification scheme of the item classification
| newProductClassificationListVersionId | string | :heavy_check_mark: | Version of the identification scheme
| newProductClassificationCodeClassname | string | :heavy_check_mark: | Name with which an article can be classified according to type or quality

#### Returns

Returns a value of type __static__

### addDocumentPositionProductClassification

#### Summary

_Add product classification in latest added position_

#### Signature

```php
public function addDocumentPositionProductClassification(
  ?string $newProductClassificationCode = null,
  ?string $newProductClassificationListId = null,
  ?string $newProductClassificationListVersionId = null,
  ?string $newProductClassificationCodeClassname = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductClassificationCode | string | :heavy_check_mark: | Classification identifier
| newProductClassificationListId | string | :heavy_check_mark: | Identifier for the identification scheme of the item classification
| newProductClassificationListVersionId | string | :heavy_check_mark: | Version of the identification scheme
| newProductClassificationCodeClassname | string | :heavy_check_mark: | Name with which an article can be classified according to type or quality

#### Returns

Returns a value of type __static__

### setDocumentPositionReferencedProduct

#### Summary

_Set referenced product in latest added position_

#### Signature

```php
public function setDocumentPositionReferencedProduct(
  ?string $newProductId = null,
  ?string $newProductName = null,
  ?string $newProductDescription = null,
  ?string $newProductSellerId = null,
  ?string $newProductBuyerId = null,
  ?string $newProductGlobalId = null,
  ?string $newProductGlobalIdType = null,
  ?string $newProductIndustryId = null,
  ?float $newProductUnitQuantity = null,
  ?string $newProductUnitQuantityUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductId | string | :heavy_check_mark: | ID of the product (product id, Order-X interoperable)
| newProductName | string | :heavy_check_mark: | Name of the product (product name)
| newProductDescription | string | :heavy_check_mark: | Product description of the item, the item description makes it possible to describe the item
| newProductSellerId | string | :heavy_check_mark: | Identifier assigned to the product by the seller
| newProductBuyerId | string | :heavy_check_mark: | Identifier assigned to the product by the buyer
| newProductGlobalId | string | :heavy_check_mark: | Product global id
| newProductGlobalIdType | string | :heavy_check_mark: | Type of the product global id
| newProductIndustryId | string | :heavy_check_mark: | Id assigned by the industry
| newProductUnitQuantity | float | :heavy_check_mark: | Quantity Quantity of the referenced product contained
| newProductUnitQuantityUnit | string | :heavy_check_mark: | Unit code of the quantity of the referenced product contained

#### Returns

Returns a value of type __static__

### addDocumentPositionReferencedProduct

#### Summary

_Add referenced product in latest added position_

#### Signature

```php
public function addDocumentPositionReferencedProduct(
  ?string $newProductId = null,
  ?string $newProductName = null,
  ?string $newProductDescription = null,
  ?string $newProductSellerId = null,
  ?string $newProductBuyerId = null,
  ?string $newProductGlobalId = null,
  ?string $newProductGlobalIdType = null,
  ?string $newProductIndustryId = null,
  ?float $newProductUnitQuantity = null,
  ?string $newProductUnitQuantityUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newProductId | string | :heavy_check_mark: | ID of the product (product id, Order-X interoperable)
| newProductName | string | :heavy_check_mark: | Name of the product (product name)
| newProductDescription | string | :heavy_check_mark: | Product description of the item, the item description makes it possible to describe the item
| newProductSellerId | string | :heavy_check_mark: | Identifier assigned to the product by the seller
| newProductBuyerId | string | :heavy_check_mark: | Identifier assigned to the product by the buyer
| newProductGlobalId | string | :heavy_check_mark: | Product global id
| newProductGlobalIdType | string | :heavy_check_mark: | Type of the product global id
| newProductIndustryId | string | :heavy_check_mark: | Id assigned by the industry
| newProductUnitQuantity | float | :heavy_check_mark: | Quantity Quantity of the referenced product contained
| newProductUnitQuantityUnit | string | :heavy_check_mark: | Unit code of the quantity of the referenced product contained

#### Returns

Returns a value of type __static__

### setDocumentPositionSellerOrderReference

#### Summary

_Set the associated seller's order confirmation (line reference)._

#### Signature

```php
public function setDocumentPositionSellerOrderReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Seller's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Seller's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Seller's order confirmation date

#### Returns

Returns a value of type __static__

### addDocumentPositionSellerOrderReference

#### Summary

_Add an associated seller's order confirmation (line reference)._

#### Signature

```php
public function addDocumentPositionSellerOrderReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Seller's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Seller's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Seller's order confirmation date

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerOrderReference

#### Summary

_Set the associated buyer's order confirmation (line reference)._

#### Signature

```php
public function setDocumentPositionBuyerOrderReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order confirmation date

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerOrderReference

#### Summary

_Add an associated buyer's order confirmation (line reference)._

#### Signature

```php
public function addDocumentPositionBuyerOrderReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order confirmation date

#### Returns

Returns a value of type __static__

### setDocumentPositionQuotationReference

#### Summary

_Set the associated quotation (line reference)._

#### Signature

```php
public function setDocumentPositionQuotationReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order confirmation date

#### Returns

Returns a value of type __static__

### addDocumentPositionQuotationReference

#### Summary

_Add an associated quotation (line reference)._

#### Signature

```php
public function addDocumentPositionQuotationReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order confirmation date

#### Returns

Returns a value of type __static__

### setDocumentPositionContractReference

#### Summary

_Set the associated contract (line reference)._

#### Signature

```php
public function setDocumentPositionContractReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order confirmation date

#### Returns

Returns a value of type __static__

### addDocumentPositionContractReference

#### Summary

_Add an associated contract (line reference)._

#### Signature

```php
public function addDocumentPositionContractReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Buyer's order confirmation date

#### Returns

Returns a value of type __static__

### setDocumentPositionAdditionalReference

#### Summary

_Set an additional associated document (line reference)_

#### Signature

```php
public function setDocumentPositionAdditionalReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
  ?string $newReferenceTypeCode = null,
  ?string $newDescription = null,
  ?horstoeko\invoicesuite\utils\InvoiceSuiteAttachment $newInvoiceSuiteAttachment = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Additional document number
| newReferenceLineNumber | string | :heavy_check_mark: | Additional document line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Additional document date
| newTypeCode | string | :heavy_check_mark: | Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | Additional document reference-type code
| newDescription | string | :heavy_check_mark: | Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | Additional document attachment

#### Returns

Returns a value of type __static__

### addDocumentPositionAdditionalReference

#### Summary

_Add an additional associated document (line reference)_

#### Signature

```php
public function addDocumentPositionAdditionalReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
  ?string $newReferenceTypeCode = null,
  ?string $newDescription = null,
  ?horstoeko\invoicesuite\utils\InvoiceSuiteAttachment $newInvoiceSuiteAttachment = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Additional document number
| newReferenceLineNumber | string | :heavy_check_mark: | Additional document line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Additional document date
| newTypeCode | string | :heavy_check_mark: | Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | Additional document reference-type code
| newDescription | string | :heavy_check_mark: | Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | Additional document attachment

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateCustomerOrderReference

#### Summary

_Set an additional ultimate customer order reference (line reference)_

#### Signature

```php
public function setDocumentPositionUltimateCustomerOrderReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Ultimate customer order number
| newReferenceLineNumber | string | :heavy_check_mark: | Ultimate customer order line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Ultimate customer order date

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateCustomerOrderReference

#### Summary

_Add an additional ultimate customer order reference (line reference)_

#### Signature

```php
public function addDocumentPositionUltimateCustomerOrderReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Ultimate customer order number
| newReferenceLineNumber | string | :heavy_check_mark: | Ultimate customer order line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Ultimate customer order date

#### Returns

Returns a value of type __static__

### setDocumentPositionDespatchAdviceReference

#### Summary

_Set an additional despatch advice reference_

#### Signature

```php
public function setDocumentPositionDespatchAdviceReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Shipping notification number
| newReferenceLineNumber | string | :heavy_check_mark: | Shipping notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Shipping notification date

#### Returns

Returns a value of type __static__

### addDocumentPositionDespatchAdviceReference

#### Summary

_Add an additional despatch advice reference_

#### Signature

```php
public function addDocumentPositionDespatchAdviceReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Shipping notification number
| newReferenceLineNumber | string | :heavy_check_mark: | Shipping notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Shipping notification date

#### Returns

Returns a value of type __static__

### setDocumentPositionReceivingAdviceReference

#### Summary

_Set an additional receiving advice reference_

#### Signature

```php
public function setDocumentPositionReceivingAdviceReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Receipt notification number
| newReferenceLineNumber | string | :heavy_check_mark: | Receipt notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Receipt notification date

#### Returns

Returns a value of type __static__

### addDocumentPositionReceivingAdviceReference

#### Summary

_Add an additional receiving advice reference_

#### Signature

```php
public function addDocumentPositionReceivingAdviceReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Receipt notification number
| newReferenceLineNumber | string | :heavy_check_mark: | Receipt notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Receipt notification date

#### Returns

Returns a value of type __static__

### setDocumentPositionDeliveryNoteReference

#### Summary

_Set an additional delivery note_

#### Signature

```php
public function setDocumentPositionDeliveryNoteReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Delivery slip number
| newReferenceLineNumber | string | :heavy_check_mark: | Delivery slip line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Delivery slip date

#### Returns

Returns a value of type __static__

### addDocumentPositionDeliveryNoteReference

#### Summary

_Add an additional delivery note_

#### Signature

```php
public function addDocumentPositionDeliveryNoteReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Delivery slip number
| newReferenceLineNumber | string | :heavy_check_mark: | Delivery slip line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Delivery slip date

#### Returns

Returns a value of type __static__

### setDocumentPositionInvoiceReference

#### Summary

_Set an additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function setDocumentPositionInvoiceReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Identification of an invoice previously sent
| newReferenceLineNumber | string | :heavy_check_mark: | Identification of an invoice line previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | Type code of previous invoice

#### Returns

Returns a value of type __static__

### addDocumentPositionInvoiceReference

#### Summary

_Add an additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function addDocumentPositionInvoiceReference(
  ?string $newReferenceNumber = null,
  ?string $newReferenceLineNumber = null,
  ?DateTimeInterface $newReferenceDate = null,
  ?string $newTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Identification of an invoice previously sent
| newReferenceLineNumber | string | :heavy_check_mark: | Identification of an invoice line previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | Type code of previous invoice

#### Returns

Returns a value of type __static__

### setDocumentPositionAdditionalObjectReference

#### Summary

_Set an additional object reference_

#### Signature

```php
public function setDocumentPositionAdditionalObjectReference(
  ?string $newReferenceNumber = null,
  ?string $newTypeCode = null,
  ?string $newReferenceTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Object identification at the level on position-level
| newTypeCode | string | :heavy_check_mark: | Labelling of the object identifier
| newReferenceTypeCode | string | :heavy_check_mark: | Schema identifier, Type of identifier for an item on which the invoice item is based

#### Returns

Returns a value of type __static__

### addDocumentPositionAdditionalObjectReference

#### Summary

_Add an additional object reference_

#### Signature

```php
public function addDocumentPositionAdditionalObjectReference(
  ?string $newReferenceNumber = null,
  ?string $newTypeCode = null,
  ?string $newReferenceTypeCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newReferenceNumber | string | :heavy_check_mark: | Object identification at the level on position-level
| newTypeCode | string | :heavy_check_mark: | Labelling of the object identifier
| newReferenceTypeCode | string | :heavy_check_mark: | Schema identifier, Type of identifier for an item on which the invoice item is based

#### Returns

Returns a value of type __static__

### setDocumentPositionGrossPrice

#### Summary

_Set the position's gross price_

#### Signature

```php
public function setDocumentPositionGrossPrice(
  ?float $newGrossPrice = null,
  ?float $newGrossPriceBasisQuantity = null,
  ?string $newGrossPriceBasisQuantityUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGrossPrice | float | :heavy_check_mark: | Unit price excluding sales tax before deduction of the discount on the item price
| newGrossPriceBasisQuantity | float | :heavy_check_mark: | Number of item units for which the price applies
| newGrossPriceBasisQuantityUnit | string | :heavy_check_mark: | Unit code of the number of item units for which the price applies

#### Returns

Returns a value of type __static__

### setDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Set discount or charge to the gross price_

#### Signature

```php
public function setDocumentPositionGrossPriceAllowanceCharge(
  ?float $newGrossPriceAllowanceChargeAmount = null,
  ?bool $newIsCharge = null,
  ?float $newGrossPriceAllowanceChargePercent = null,
  ?float $newGrossPriceAllowanceChargeBasisAmount = null,
  ?string $newGrossPriceAllowanceChargeReason = null,
  ?string $newGrossPriceAllowanceChargeReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGrossPriceAllowanceChargeAmount | float | :heavy_check_mark: | Discount amount or charge amount on the item price
| newIsCharge | bool | :heavy_check_mark: | Switch for charge/discount
| newGrossPriceAllowanceChargePercent | float | :heavy_check_mark: | Discount or charge on the item price in percent
| newGrossPriceAllowanceChargeBasisAmount | float | :heavy_check_mark: | Base amount of the discount or charge
| newGrossPriceAllowanceChargeReason | string | :heavy_check_mark: | Reason for discount or charge (free text)
| newGrossPriceAllowanceChargeReasonCode | string | :heavy_check_mark: | Reason code for discount or charge (free text)

#### Returns

Returns a value of type __static__

### addDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Add discount or charge to the gross price_

#### Signature

```php
public function addDocumentPositionGrossPriceAllowanceCharge(
  ?float $newGrossPriceAllowanceChargeAmount = null,
  ?bool $newIsCharge = null,
  ?float $newGrossPriceAllowanceChargePercent = null,
  ?float $newGrossPriceAllowanceChargeBasisAmount = null,
  ?string $newGrossPriceAllowanceChargeReason = null,
  ?string $newGrossPriceAllowanceChargeReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGrossPriceAllowanceChargeAmount | float | :heavy_check_mark: | Discount amount or charge amount on the item price
| newIsCharge | bool | :heavy_check_mark: | Switch for charge/discount
| newGrossPriceAllowanceChargePercent | float | :heavy_check_mark: | Discount or charge on the item price in percent
| newGrossPriceAllowanceChargeBasisAmount | float | :heavy_check_mark: | Base amount of the discount or charge
| newGrossPriceAllowanceChargeReason | string | :heavy_check_mark: | Reason for discount or charge (free text)
| newGrossPriceAllowanceChargeReasonCode | string | :heavy_check_mark: | Reason code for discount or charge (free text)

#### Returns

Returns a value of type __static__

### setDocumentPositionNetPrice

#### Summary

_Set the position's net price_

#### Signature

```php
public function setDocumentPositionNetPrice(
  ?float $newNetPrice = null,
  ?float $newNetPriceBasisQuantity = null,
  ?string $newNetPriceBasisQuantityUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newNetPrice | float | :heavy_check_mark: | Unit price excluding sales tax after deduction of the discount on the item price
| newNetPriceBasisQuantity | float | :heavy_check_mark: | Number of item units for which the price applies
| newNetPriceBasisQuantityUnit | string | :heavy_check_mark: | Unit code of the number of item units for which the price applies

#### Returns

Returns a value of type __static__

### setDocumentPositionNetPriceTax

#### Summary

_Set the position's net price included tax_

#### Signature

```php
public function setDocumentPositionNetPriceTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | Tax total amount
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (Code)

#### Returns

Returns a value of type __static__

### addDocumentPositionNetPriceTax

#### Summary

_Add the position's net price included tax_

#### Signature

```php
public function addDocumentPositionNetPriceTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | Tax total amount
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (Code)

#### Returns

Returns a value of type __static__

### setDocumentPositionQuantities

#### Summary

_Set the position's quantities_

#### Signature

```php
public function setDocumentPositionQuantities(
  ?float $newQuantity = null,
  ?string $newQuantityUnit = null,
  ?float $newChargeFreeQuantity = null,
  ?string $newChargeFreeQuantityUnit = null,
  ?float $newPackageQuantity = null,
  ?string $newPackageQuantityUnit = null,
  ?float $newPerPackageUnitQuantity = null,
  ?string $newPerPackageUnitQuantityUnit = null,
  ?float $newRequestedQuantity = null,
  ?string $newRequestedQuantityUnit = null,
  ?float $newAgreedQuantity = null,
  ?string $newAgreedQuantityUnit = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newQuantity | float | :heavy_check_mark: | Invoiced quantity
| newQuantityUnit | string | :heavy_check_mark: | Invoiced quantity unit
| newChargeFreeQuantity | float | :heavy_check_mark: | Charge Free quantity
| newChargeFreeQuantityUnit | string | :heavy_check_mark: | Charge Free quantity unit
| newPackageQuantity | float | :heavy_check_mark: | Package quantity
| newPackageQuantityUnit | string | :heavy_check_mark: | Package quantity unit
| newPerPackageUnitQuantity | float | :heavy_check_mark: | Per Package unit quantity
| newPerPackageUnitQuantityUnit | string | :heavy_check_mark: | Per Package unit quantity unit
| newRequestedQuantity | float | :heavy_check_mark: | Requested quantity
| newRequestedQuantityUnit | string | :heavy_check_mark: | Requested quantity unit
| newAgreedQuantity | float | :heavy_check_mark: | Agreed quantity
| newAgreedQuantityUnit | string | :heavy_check_mark: | Agreed quantity unit

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerName

#### Summary

_Set the name of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerName

#### Summary

_Add a name of the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerDescription

#### Summary

_Set a description of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level buyer requisitioner party

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerDescription

#### Summary

_Add a description of the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level buyer requisitioner party

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerRoleCode

#### Summary

_Set the role code of the PositionBuyerRequisitioner trade party._

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerRoleCode

#### Summary

_Add the role code of the PositionBuyerRequisitioner trade party._

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerId

#### Summary

_Set the ID of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerId

#### Summary

_Add an ID to the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerGlobalId

#### Summary

_Set the Global ID of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerGlobalId

#### Summary

_Add an ID to the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerTaxRegistration

#### Summary

_Set the Tax Registration of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerTaxRegistration

#### Summary

_Add an Tax Registration to the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerAddress

#### Summary

_Set the address of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerAddress

#### Summary

_Add an address to the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerLegalOrganisation

#### Summary

_Set the legal information of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerLegalOrganisation

#### Summary

_Add a legal information of the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerContact

#### Summary

_Set the contact information of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: |
| newDepartmentName | string | :heavy_check_mark: |
| newPhoneNumber | string | :heavy_check_mark: |
| newFaxNumber | string | :heavy_check_mark: |
| newEmailAddress | string | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerContact

#### Summary

_Add contact information of the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentPositionBuyerRequisitionerCommunication

#### Summary

_Set communication information of the position-level buyer requisitioner party_

#### Signature

```php
public function setDocumentPositionBuyerRequisitionerCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentPositionBuyerRequisitionerCommunication

#### Summary

_Add a communication information of the position-level buyer requisitioner party_

#### Signature

```php
public function addDocumentPositionBuyerRequisitionerCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToName

#### Summary

_Set the name of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToName

#### Summary

_Add a name of the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToDescription

#### Summary

_Set a description of the position-level ship-to party_

#### Signature

```php
public function setDocumentPositionShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level ship-to party

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToDescription

#### Summary

_Add a description of the position-level ship-to party_

#### Signature

```php
public function addDocumentPositionShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level ship-to party

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToRoleCode

#### Summary

_Set the role code of the PositionShipTo trade party._

#### Signature

```php
public function setDocumentPositionShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToRoleCode

#### Summary

_Add the role code of the PositionShipTo trade party._

#### Signature

```php
public function addDocumentPositionShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToId

#### Summary

_Set the ID of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToId

#### Summary

_Add an ID to the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToGlobalId

#### Summary

_Set the Global ID of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToGlobalId

#### Summary

_Add an ID to the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToTaxRegistration

#### Summary

_Set the Tax Registration of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToTaxRegistration

#### Summary

_Add an Tax Registration to the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToAddress

#### Summary

_Set the address of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToAddress

#### Summary

_Add an address to the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToLegalOrganisation

#### Summary

_Set the legal information of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToLegalOrganisation

#### Summary

_Add a legal information of the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToContact

#### Summary

_Set the contact information of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToContact

#### Summary

_Add contact information of the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentPositionShipToCommunication

#### Summary

_Add communication information of the Ship-To party_

#### Signature

```php
public function setDocumentPositionShipToCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentPositionShipToCommunication

#### Summary

_Add a communication information of the Ship-To party_

#### Signature

```php
public function addDocumentPositionShipToCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToName

#### Summary

_Set the name of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToName

#### Summary

_Add a name of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToName(?string $newName = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToDescription

#### Summary

_Set a description of the position-level ultimate ship-to party_

#### Signature

```php
public function setDocumentPositionUltimateShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level ultimate ship-to party

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToDescription

#### Summary

_Add a description of the position-level ultimate ship-to party_

#### Signature

```php
public function addDocumentPositionUltimateShipToDescription(?string $newDescription = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level ultimate ship-to party

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToRoleCode

#### Summary

_Set the role code of the PositionUltimateShipTo trade party._

#### Signature

```php
public function setDocumentPositionUltimateShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToRoleCode

#### Summary

_Add the role code of the PositionUltimateShipTo trade party._

#### Signature

```php
public function addDocumentPositionUltimateShipToRoleCode(?string $newRoleCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToId

#### Summary

_Set the ID of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToId

#### Summary

_Add an ID to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToId(?string $newId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToGlobalId

#### Summary

_Set the Global ID of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToGlobalId

#### Summary

_Add an ID to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToGlobalId(
  ?string $newGlobalId = null,
  ?string $newGlobalIdType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newGlobalId | string | :heavy_check_mark: | a global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | type of the global identifier of the party

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Set the Tax Registration of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Add an Tax Registration to the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToTaxRegistration(
  ?string $newTaxRegistrationType = null,
  ?string $newTaxRegistrationId = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxRegistrationType | string | :heavy_check_mark: | Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | tax identification number

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToAddress

#### Summary

_Set the address of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToAddress

#### Summary

_Add a address of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToAddress(
  ?string $newAddressLine1 = null,
  ?string $newAddressLine2 = null,
  ?string $newAddressLine3 = null,
  ?string $newPostcode = null,
  ?string $newCity = null,
  ?string $newCountryId = null,
  ?string $newSubDivision = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAddressLine1 | string | :heavy_check_mark: | The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Set the legal information of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Add a legal information of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToLegalOrganisation(
  ?string $newType = null,
  ?string $newId = null,
  ?string $newName = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToContact

#### Summary

_Set the contact information of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToContact

#### Summary

_Add contact information of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToContact(
  ?string $newPersonName = null,
  ?string $newDepartmentName = null,
  ?string $newPhoneNumber = null,
  ?string $newFaxNumber = null,
  ?string $newEmailAddress = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPersonName | string | :heavy_check_mark: | name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | E-Mail address of the contact point

#### Returns

Returns a value of type __static__

### setDocumentPositionUltimateShipToCommunication

#### Summary

_Add communication information of the ultimate Ship-To party_

#### Signature

```php
public function setDocumentPositionUltimateShipToCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToCommunication

#### Summary

_Add communication information of the ultimate Ship-To party_

#### Signature

```php
public function addDocumentPositionUltimateShipToCommunication(
  ?string $newType = null,
  ?string $newUri = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | the type for the party's electronic address
| newUri | string | :heavy_check_mark: | the party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPositionSupplyChainEvent

#### Summary

_Set the date of the delivery_

#### Signature

```php
public function setDocumentPositionSupplyChainEvent(?DateTimeInterface $newDate = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDate | DateTimeInterface | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### setDocumentPositionBillingPeriod

#### Summary

_Set the position's start and/or end date of the billing period_

#### Signature

```php
public function setDocumentPositionBillingPeriod(
  ?DateTimeInterface $newStartDate = null,
  ?DateTimeInterface $newEndDate = null,
  ?string $newDescription = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newStartDate | DateTimeInterface | :heavy_check_mark: | Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | End of the billing period
| newDescription | string | :heavy_check_mark: | Further information of the billing period (Obsolete)

#### Returns

Returns a value of type __static__

### addDocumentPositionBillingPeriod

#### Summary

_Add a position's start and/or end date of the billing period_

#### Signature

```php
public function addDocumentPositionBillingPeriod(
  ?DateTimeInterface $newStartDate = null,
  ?DateTimeInterface $newEndDate = null,
  ?string $newDescription = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newStartDate | DateTimeInterface | :heavy_check_mark: | Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | End of the billing period
| newDescription | string | :heavy_check_mark: | Further information of the billing period (Obsolete)

#### Returns

Returns a value of type __static__

### setDocumentPositionTax

#### Summary

_Set the position's tax information_

#### Signature

```php
public function setDocumentPositionTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | Tax total amount
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (Code)

#### Returns

Returns a value of type __static__

### addDocumentPositionTax

#### Summary

_Add a position's tax information_

#### Signature

```php
public function addDocumentPositionTax(
  ?string $newTaxCategory = null,
  ?string $newTaxType = null,
  ?float $newTaxAmount = null,
  ?float $newTaxPercent = null,
  ?string $newExemptionReason = null,
  ?string $newExemptionReasonCode = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newTaxCategory | string | :heavy_check_mark: | Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | Tax total amount
| newTaxPercent | float | :heavy_check_mark: | Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | Reason for tax exemption (Code)

#### Returns

Returns a value of type __static__

### setDocumentPositionAllowanceCharge

#### Summary

_Set Document position Allowance/Charge_

#### Signature

```php
public function setDocumentPositionAllowanceCharge(
  ?bool $newChargeIndicator = null,
  ?float $newAllowanceChargeAmount = null,
  ?float $newAllowanceChargeBaseAmount = null,
  ?string $newAllowanceChargeReason = null,
  ?string $newAllowanceChargeReasonCode = null,
  ?float $newAllowanceChargePercent = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newChargeIndicator | bool | :heavy_check_mark: | Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newAllowanceChargeReason | string | :heavy_check_mark: | Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

#### Returns

Returns a value of type __static__

### addDocumentPositionAllowanceCharge

#### Summary

_Add Document position Allowance/Charge_

#### Signature

```php
public function addDocumentPositionAllowanceCharge(
  ?bool $newChargeIndicator = null,
  ?float $newAllowanceChargeAmount = null,
  ?float $newAllowanceChargeBaseAmount = null,
  ?string $newAllowanceChargeReason = null,
  ?string $newAllowanceChargeReasonCode = null,
  ?float $newAllowanceChargePercent = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newChargeIndicator | bool | :heavy_check_mark: | Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newAllowanceChargeReason | string | :heavy_check_mark: | Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

#### Returns

Returns a value of type __static__

### setDocumentPositionSummation

#### Summary

_Set the document position summation_

#### Signature

```php
public function setDocumentPositionSummation(
  ?float $newNetAmount = null,
  ?float $newChargeTotalAmount = null,
  ?float $newDiscountTotalAmount = null,
  ?float $newTaxTotalAmount = null,
  ?float $newGrossAmount = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newNetAmount | float | :heavy_check_mark: | Net amount
| newChargeTotalAmount | float | :heavy_check_mark: | Sum of the charges
| newDiscountTotalAmount | float | :heavy_check_mark: | Sum of the discounts
| newTaxTotalAmount | float | :heavy_check_mark: | Total amount of the line (in the invoice currency)
| newGrossAmount | float | :heavy_check_mark: | Total invoice line amount including sales tax

#### Returns

Returns a value of type __static__

### setDocumentPositionPostingReference

#### Summary

_Set a position's posting reference_

#### Signature

```php
public function setDocumentPositionPostingReference(?string $newType = null, ?string $newAccountId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | Type of the posting reference
| newAccountId | string | :heavy_check_mark: | Posting reference of the byuer

#### Returns

Returns a value of type __static__

### addDocumentPositionPostingReference

#### Summary

_Add a position's posting reference_

#### Signature

```php
public function addDocumentPositionPostingReference(?string $newType = null, ?string $newAccountId = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | Type of the posting reference
| newAccountId | string | :heavy_check_mark: | Posting reference of the byuer

#### Returns

Returns a value of type __static__

### hasCurrentDocumentFormatProvider

#### Summary

_Returns true if a format provider is set, otherwise false_

#### Signature

```php
public function hasCurrentDocumentFormatProvider(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasNotCurrentDocumentFormatProvider

#### Summary

_Returns true if a format provider is not set, otherwise false_

#### Signature

```php
public function hasNotCurrentDocumentFormatProvider(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getCurrentDocumentFormatProvider

#### Summary

_Returns the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProvider(): null|\InvoiceSuiteAbstractDocumentFormatProvider
{
}

```

#### Returns

Returns a value of type __null|\InvoiceSuiteAbstractDocumentFormatProvider__

### setCurrentDocumentFormatProvider

#### Summary

_Set the requested format provider_

#### Signature

```php
public function setCurrentDocumentFormatProvider(
  horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider $newDocumentFormatProvider,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentFormatProvider | horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider | :x: |

#### Returns

Returns a value of type __static__

### resolveCurrentDocumentFormatProviderParameters

#### Summary

_Resolve parameters from the requested format provider_

#### Signature

```php
public function resolveCurrentDocumentFormatProviderParameters(): array
{
}

```

#### Returns

Returns a value of type __array<string, mixed>__

### hasCurrentDocumentFormatProviderParameter

#### Summary

_Returns true if a parameter exists for the requested format provider_

#### Signature

```php
public function hasCurrentDocumentFormatProviderParameter(string $parameterName): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

#### Returns

Returns a value of type __bool__

### getCurrentDocumentFormatProviderParameterValue

#### Summary

_Returns the parameter value for the request parameter for the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProviderParameterValue(string $parameterName, mixed $defaultValue): mixed
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |
| defaultValue | mixed | :x: |

#### Returns

Returns a value of type __mixed__

### getCurrentDocumentFormatProviderParameterValueInt

#### Summary

_Returns the integer-typed parameter value for the request parameter for the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProviderParameterValueInt(string $parameterName, int $defaultValue): int
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |
| defaultValue | int | :x: |

#### Returns

Returns a value of type __int__

### getCurrentDocumentFormatProviderParameterValueBool

#### Summary

_Returns the integer-typed parameter value for the request parameter for the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProviderParameterValueBool(string $parameterName, bool $defaultValue): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |
| defaultValue | bool | :x: |

#### Returns

Returns a value of type __bool__

### getRegisteredDocumentFormatProviders

#### Summary

_Get the list of registered format providers_

#### Signature

```php
public function getRegisteredDocumentFormatProviders(): array
{
}

```

#### Returns

Returns a value of type __\InvoiceSuiteAbstractDocumentFormatProvider[]__

### registerDocumentFormatProvider

#### Summary

_Register another format provider_

#### Signature

```php
public function registerDocumentFormatProvider(
  horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider $invoiceSuiteAbstractFormatProvider,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| invoiceSuiteAbstractFormatProvider | horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider | :x: |

#### Returns

Returns a value of type __static__

### unregisterDocumentFormatProvider

#### Summary

_Remove an already defined format provider_

#### Signature

```php
public function unregisterDocumentFormatProvider(
  horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider $existingProvider,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| existingProvider | horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider | :x: |

#### Returns

Returns a value of type __static__

### findDocumentFormatProviderByUniqueId

#### Summary

_Find a format provider by it's id_

#### Signature

```php
public function findDocumentFormatProviderByUniqueId(
  string $formatProviderUniqueId,
): null|\InvoiceSuiteAbstractDocumentFormatProvider
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| formatProviderUniqueId | string | :x: |

#### Returns

Returns a value of type __null|\InvoiceSuiteAbstractDocumentFormatProvider__

### findDocumentFormatProviderByUniqueIdOrFail

#### Summary

_Find a format provider by it's id. When no provider for the given unique id was found an exception is raised_

#### Signature

```php
public function findDocumentFormatProviderByUniqueIdOrFail(
  string $formatProviderUniqueId,
): null|\InvoiceSuiteAbstractDocumentFormatProvider
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| formatProviderUniqueId | string | :x: |

#### Returns

Returns a value of type __null|\InvoiceSuiteAbstractDocumentFormatProvider__

### resolveAvailableDocumentFormatProviders

#### Summary

_Initialize additionall format providers_

#### Signature

```php
public function resolveAvailableDocumentFormatProviders(): static
{
}

```

#### Returns

Returns a value of type __static__
