## Summary

## Methods

### initDocumentRootObject

#### Summary

_{@inheritDoc}_

#### Signature

```php
public function initDocumentRootObject(): static
{
}

```

#### Returns

Returns a value of type __static__

### setContextParameter

#### Summary

_Init context parameter for profile definition_

#### Signature

```php
public function setContextParameter(
  string $newContextParameter,
  string $newBusinessProcessContextParameter = '',
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContextParameter | string | :x: |
| newBusinessProcessContextParameter | string | :x: |

#### Returns

Returns a value of type __static__

### setContextParameterID

#### Summary

_Set the Customization ID_

#### Signature

```php
public function setContextParameterID(string $newContextParameter): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContextParameter | string | :x: |

#### Returns

Returns a value of type __static__

### setContextParameterProfileID

#### Summary

_Set the Profile ID_

#### Signature

```php
public function setContextParameterProfileID(string $newBusinessProcessContextParameter): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBusinessProcessContextParameter | string | :x: |

#### Returns

Returns a value of type __static__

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
| newDocumentNo | string | :heavy_check_mark: | __BT-1, From MINIMUM__ The document no issued by the seller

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
| newDocumentType | string | :heavy_check_mark: | __BT-3, From MINIMUM__ The type of the document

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
| newDocumentDescription | string | :heavy_check_mark: | __BT-X-2, From EXTENDED__ The documenttype as free text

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
| newDocumentLanguage | string | :heavy_check_mark: | __BT-X-4, From EXTENDED__ Language indicator. The language code in which the document was written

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
| newDocumentDate | DateTimeInterface | :heavy_check_mark: | __BT-2-00, From MINIMUM__ Date of the document. The date when the document was issued by the seller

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
| newCompleteDate | DateTimeInterface | :heavy_check_mark: | __BT-X-6-000, From EXTENDED__ Contractual due date of the document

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
| newDocumentCurrency | string | :heavy_check_mark: | __BT-5, From MINIMUM__ Code for the invoice currency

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
| newDocumentTaxCurrency | string | :heavy_check_mark: | __BT-6, From BASIC WL__ Code for the tax currency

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
| newDocumentIsCopy | bool | :heavy_check_mark: | __BT-X-1-00, From EXTENDED__ Indicates that the document is a copy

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
| newDocumentIsTest | bool | :heavy_check_mark: | __BT-X-3-00, From EXTENDED__ Indicates that the document is a test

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
| newContent | string | :heavy_check_mark: | __BT-22, From BASIC WL__ Free text containing unstructured information that is relevant to the invoice as a whole
| newContentCode | string | :heavy_check_mark: | __BT-X-5, From EXTENDED__ Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | __BT-21, From BASIC WL__ Qualification of the free text for the invoice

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
| newContent | string | :heavy_check_mark: | __BT-22, From BASIC WL__ Free text containing unstructured information that is relevant to the invoice as a whole
| newContentCode | string | :heavy_check_mark: | __BT-X-5, From EXTENDED__ Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | __BT-21, From BASIC WL__ Qualification of the free text for the invoice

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
| newStartDate | DateTimeInterface | :heavy_check_mark: | __BT-73, From BASIC WL__ Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | __BT-74, From BASIC WL__ End of the billing period
| newDescription | string | :heavy_check_mark: | __BT-X-264, From EXTENDED__ Further information of the billing period (Obsolete)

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
| newStartDate | DateTimeInterface | :heavy_check_mark: | __BT-73, From BASIC WL__ Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | __BT-74, From BASIC WL__ End of the billing period
| newDescription | string | :heavy_check_mark: | __BT-X-264, From EXTENDED__ Further information of the billing period (Obsolete)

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
| newType | string | :heavy_check_mark: | __BT-X-290, From EXTENDED__ Type of the posting reference
| newAccountId | string | :heavy_check_mark: | __BT-19, From BASIC WL__ Posting reference of the byuer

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
| newType | string | :heavy_check_mark: | __BT-X-290, From EXTENDED__ Type of the posting reference
| newAccountId | string | :heavy_check_mark: | __BT-19, From BASIC WL__ Posting reference of the byuer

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-14, From EN 16931__ Seller's order confirmation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-146, From EXTENDED__ Seller's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-14, From EN 16931__ Seller's order confirmation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-146, From EXTENDED__ Seller's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-13, From MINIMUM__ Buyers's order number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-147, From EXTENDED__ Buyer's order date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-13, From MINIMUM__ Buyers's order number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-147, From EXTENDED__ Buyer's order date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-403, From EXTENDED__ Quotation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-404, From EXTENDED__ Quotation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-403, From EXTENDED__ quotation number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-404, From EXTENDED__ quotation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-12, From BASIC WL__ Contract number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Contract date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-12, From BASIC WL__ Contract number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Contract date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-122, BT-17, BT-18, From EN 16931__ Additional document number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-149, From EXTENDED__ Additional document date
| newTypeCode | string | :heavy_check_mark: | __BT-122-0, BT-17-0, BT-18-0, From EN 16931__ Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | __BT-18-1, From EN 16931__ Additional document reference-type code
| newDescription | string | :heavy_check_mark: | __BT-123, From EN 16931__ Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | __BT-125, From EN 16931__ Additional document attachment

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-122, BT-17, BT-18, From EN 16931__ Additional document number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-149, From EXTENDED__ Additional document date
| newTypeCode | string | :heavy_check_mark: | __BT-122-0, BT-17-0, BT-18-0, From EN 16931__ Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | __BT-18-1, From EN 16931__ Additional document reference-type code
| newDescription | string | :heavy_check_mark: | __BT-123, From EN 16931__ Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | __BT-125, From EN 16931__ Additional document attachment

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-25, From BASIC WL__ Identification of an invoice previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-26, From BASIC WL__Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | __BT-X-555, From EXTENDED__ Type code of previous invoice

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-25, From BASIC WL__ Identification of an invoice previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-26, From BASIC WL__Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | __BT-X-555, From EXTENDED__ Type code of previous invoice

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-11, From EN 16931__ Project number
| newName | string | :heavy_check_mark: | __BT-11-0, From EN 16931__ Project name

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-11, From EN 16931__ Project number
| newName | string | :heavy_check_mark: | __BT-11-0, From EN 16931__ Project name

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-150, From EXTENDED__
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-151, From EXTENDED__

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-150, From EXTENDED__
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-151, From EXTENDED__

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-16, From BASIC WL__ Shipping notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-200, From EXTENDED__ Shipping notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-16, From BASIC WL__ Shipping notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-200, From EXTENDED__ Shipping notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-15, From EN 16931__ Receipt notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-201, From EXTENDED__ Receipt notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-15, From EN 16931__ Receipt notification number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-201, From EXTENDED__ Receipt notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-202, From EXTENDED__ Delivery slip number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-203, From EXTENDED__ Delivery slip date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-202, From EXTENDED__ Delivery slip number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-203, From EXTENDED__ Delivery slip date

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
| newDate | DateTimeInterface | :heavy_check_mark: | __BT-72, From BASIC WL__ Actual delivery date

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
| newBuyerReference | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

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
| newCode | string | :heavy_check_mark: | __BT-X-145, From EXTENDED__ The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS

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
| newName | string | :heavy_check_mark: | __BT-27, From MINIMUM__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-27, From MINIMUM__ The full formal name under which the party is registered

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
| newDescription | string | :heavy_check_mark: | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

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
| newDescription | string | :heavy_check_mark: | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-543, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-543, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-29, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-29, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-29-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-29-1, From BASIC WL__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-29-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-29-1, From BASIC WL__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-31-0/BT-32-0, From MINIMUM__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-31/BT-32, From MINIMUM__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-31-0/BT-32-0, From MINIMUM__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-31/BT-32, From MINIMUM__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-35, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-36, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-162, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-38, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-37, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-40, From MINIMUM__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-39, From BASIC WL__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-35, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-36, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-162, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-38, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-37, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-40, From MINIMUM__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-39, From BASIC WL__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-30-1, From MINIMUM__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-30, From MINIMUM__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-28, From BASIC WL__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-30-1, From MINIMUM__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-30, From MINIMUM__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-28, From BASIC WL__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-41, From EN 16931__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-41-0, From EN 16931__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-42, From EN 16931__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-107, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-43, From EN 16931__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-41, From EN 16931__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-41-0, From EN 16931__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-42, From EN 16931__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-107, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-43, From EN 16931__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-34-1, From BASIC WL__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-34, From BASIC WL__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-34-1, From BASIC WL__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-34, From BASIC WL__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-44, From MINIMUM__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-44, From MINIMUM__ The full formal name under which the party is registered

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
| newDescription | string | :heavy_check_mark: | __BT-X-334, From EXTENDED__ Additional information about the buyer/customer party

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-544, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-544, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-46-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-46-1, From BASIC WL__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-46-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-46-1, From BASIC WL__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-48-0, From BASIC WL__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-48, From BASIC WL__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-48-0, From BASIC WL__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-48, From BASIC WL__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-50, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-51, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-163, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-53, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-52, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-55, From BASIC WL__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-54, From BASIC WL__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-50, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-51, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-163, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-53, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-52, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-55, From BASIC WL__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-54, From BASIC WL__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-47-1, From MINIMUM__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-47, From MINIMUM__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-45, From EN 16931__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-47-1, From MINIMUM__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-47, From MINIMUM__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-45, From EN 16931__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-56, From EN 16931__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-56-0, From EN 16931__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-57, From EN 16931__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-115, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-58, From EN 16931__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-56, From EN 16931__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-56-0, From EN 16931__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-57, From EN 16931__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-115, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-58, From EN 16931__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-49-1, From BASIC WL__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-49, From BASIC WL__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-49-1, From BASIC WL__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-49, From BASIC WL__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-62, From BASIC WL__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-62, From BASIC WL__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-547, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-547, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-116, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-116, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-117, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-117-1, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-117, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-117-1, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-63-0, From BASIC WL__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-63, From BASIC WL__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-63-0, From BASIC WL__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-63, From BASIC WL__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-64, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-65, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-164, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-67, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-66, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-69, From BASIC WL__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-68, From BASIC WL__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-64, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-65, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-164, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-67, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-66, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-69, From BASIC WL__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-68, From BASIC WL__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-118-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-118, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-119, From EXTENDED__ Name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Set the legal information of the seller's tax representative party_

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
| newType | string | :heavy_check_mark: | __BT-X-118-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-118, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-119, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-120, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-121, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-122, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-123, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-124, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-120, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-121, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-122, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-123, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-124, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-125-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-125, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-125-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-125, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-362, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-362, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-546, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-546, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-364, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-364, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-365, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-365-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-365, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-365-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-367-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-367, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-367-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-367, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-376, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-377, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-378, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-375, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-379, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-380, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-381, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-376, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-377, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-378, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-375, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-379, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-380, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-381, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-366-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-366, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-363, From EXTENDED__ Name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Set the legal information of the buyer's tax representative party_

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
| newType | string | :heavy_check_mark: | __BT-X-366-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-366, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-363, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-369, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-370, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-372, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-373, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-374, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-369, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-370, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-372, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-373, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-374, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-368-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-368, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-368-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-368, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-335, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-335, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-545, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-545, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-337, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-337, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-338, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-338-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-338, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-338-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-340-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-340, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-340-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-340, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-349, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-350, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-351, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-348, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-352, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-353, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-354, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-349, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-350, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-351, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-348, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-352, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-353, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-354, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-339-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-339, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-336, From EXTENDED__ Name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentSalesAgentLegalOrganisation

#### Summary

_Set the legal information of the sales agent party_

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
| newType | string | :heavy_check_mark: | __BT-X-339-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-339, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-336, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-342, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-343, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-344, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-345, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-346, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-342, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-343, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-344, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-345, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-346, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-341-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-341, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-341-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-341, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-406, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-406, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-549, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-549, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-408, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-408, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-409, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-409-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-409, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-409-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-411-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-411, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-411-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-411, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-420, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-421, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-422, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-419, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-423, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-424, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-425, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-420, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-421, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-422, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-419, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-423, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-424, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-425, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-410-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-410, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-407, From EXTENDED__ Name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentBuyerAgentLegalOrganisation

#### Summary

_Set the legal information of the buyer agent party_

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
| newType | string | :heavy_check_mark: | __BT-X-410-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-410, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-407, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-413, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-414, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-416, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-417, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-418, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-413, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-414, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-416, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-417, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-418, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-412-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-412, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-412-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-412, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-128, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-128, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-548, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-548, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-126, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-126, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-127, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-127-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-127, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-127-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: |  Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: |  Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: |  Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: |  Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-397, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-398, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-399, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-396, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-400, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-401, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-402, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-397, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-398, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-399, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-396, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-400, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-401, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-402, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-129-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-129, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-130, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-129-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-129, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-130, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-131, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-132, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-133, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-134, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-135, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-131, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-132, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-133, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-134, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-135, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-143-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-143, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-143-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-143, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-70, From BASIC WL__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-70, From BASIC WL__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-550, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-550, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-71, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-71, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-71-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-71-1, From BASIC WL__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-71-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-71-1, From BASIC WL__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-161-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-161, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-161-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-161, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-75, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-76, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-165, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-78, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-77, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-80, From BASIC WL__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-79, From BASIC WL__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-75, From BASIC WL__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-76, From BASIC WL__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-165, From BASIC WL__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-78, From BASIC WL__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-77, From BASIC WL__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-80, From BASIC WL__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-79, From BASIC WL__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-153-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-153, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-154, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-153-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-153, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-154, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-155, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-156, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-157, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-158, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-159, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-155, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-156, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-157, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-158, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-159, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-160, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-160-0, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-160, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-160-0, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-164, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-164, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-551, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-551, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-162, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-162, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-163, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-163-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-163, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-163-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-180-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-180, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-180-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-180, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-173, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-174, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-175, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-172, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-176, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-177, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-178, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-173, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-174, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-175, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-172, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-176, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-177, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-178, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-165-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-165, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-166, From EXTENDED__ Name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentUltimateShipToLegalOrganisation

#### Summary

_Add legal information of the ultimate Ship-To party_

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
| newType | string | :heavy_check_mark: | __BT-X-165-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-165, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-166, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-167, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-168, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-169, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-170, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-171, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-167, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-168, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-169, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-170, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-171, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-83, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-83-0, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-83, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-83-0, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-183, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-183, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-552, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-552, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-181, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-181, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-182, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-182-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-182, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-182-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-199-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-199, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-199-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-199, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-192, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-193, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-194, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-191, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-195, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-196, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-197, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-192, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-193, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-194, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-191, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-195, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-196, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-197, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-184-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-184, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-185, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-184-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-184, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-185, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-186, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-187, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-188, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-189, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-190, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-186, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-187, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-188, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-189, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-190, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-199, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-199-0, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-199, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-199-0, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-207, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-207, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-553, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-553, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-205, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-205, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-206, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-206-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-206, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-206-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-223-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-223, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-223-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-223, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-216, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-217, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-218, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-215, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-219, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-220, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-221, From EXTENDED__ Region or federal state in which the party's address is located

#### Returns

Returns a value of type __static__

### addDocumentInvoicerAddress

#### Summary

_Set the address of the Invoicer party_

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-216, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-217, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-218, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-215, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-219, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-220, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-221, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-208-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-208, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-209, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-208-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-208, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-209, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-210, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-211, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-212, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-213, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-214, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-210, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-211, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-212, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-213, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-214, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-222-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-222, From EXTENDED__ The party's electronic address

#### Returns

Returns a value of type __static__

### addDocumentInvoicerCommunication

#### Summary

_Add a communication information of the Invoicer party_

#### Signature

```php
public function addDocumentInvoicerCommunication(?string $newType = null, ?string $newUri = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: | __BT-X-222-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-222, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-226, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-226, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-554, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-554, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-224, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-224, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-225, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-225-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-225, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-225-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-242-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-242, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-242-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-242, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-235, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-236, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-237, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-234, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-238, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-239, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-240, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-235, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-236, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-237, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-234, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-238, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-239, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-240, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-227-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-227, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-228, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-227-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-227, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-228, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-229, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-230, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-231, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-232, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-233, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-229, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-230, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-231, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-232, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-233, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-241-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-241, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-241-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-241, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-59, From BASIC WL__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-59, From BASIC WL__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-468, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-468, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-60, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-60, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-60-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-60-1, From BASIC WL__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-60-0, From BASIC WL__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-60-1, From BASIC WL__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-257-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-257, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-257-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-257, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-250, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-251, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-252, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-249, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-253, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-254, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-255, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-250, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-251, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-252, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-249, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-253, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-254, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-255, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-61-1, From BASIC WL__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-61, From BASIC WL__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-243, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-61-1, From BASIC WL__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-61, From BASIC WL__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-243, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-244, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-245, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-246, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-247, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-248, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-244, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-245, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-246, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-247, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-248, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-256-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-256, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-256-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-256, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-476, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-476, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-483, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-483, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-478, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-478, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-479, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-479-0, From EXTENDED__  Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-479, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-479-0, From EXTENDED__  Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-??, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-??, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-??, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-??, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-498, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-499, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-500, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-497, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-501, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-502, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-503, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-498, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-499, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-500, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-497, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-501, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-502, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-503, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-480-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-480, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-477, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-480-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-480, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-477, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-484, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-485, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-487, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-488, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-489, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-484, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-485, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-487, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-488, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-489, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-482-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-482, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-482-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-482, From EXTENDED__ The party's electronic address

#### Returns

Returns a value of type __static__

### setDocumentPaymentMean

#### Summary

_Set Payment mean_

_Replaces the payment means and clears the remembered mandate and mandate references<br/>inherited from payment means. Mandates supplied directly with payment terms are preserved._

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
| newTypeCode | string | :heavy_check_mark: | __BT-81, From BASIC WL__ Expected or used means of payment expressed as a code
| newName | string | :heavy_check_mark: | __BT-82, From EN 16931__ Expected or used means of payment expressed in text form
| newFinancialCardId | string | :heavy_check_mark: | __BT-87, From EN 16931__ Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | __BT-88, From EN 16931__ Name of the payment card holder
| newBuyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Identifier of the account to be debited
| newPayeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | __BT-85, From EN 16931__ Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Text value used to link the payment to the invoice issued by the seller
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | __BT-216, From EXTENDED__ Name of the account to be debited

#### Returns

Returns a value of type __static__

### addDocumentPaymentMean

#### Summary

_Add Payment mean_

_A supplied mandate replaces the remembered mandate and updates inherited payment term<br/>mandates. Without a mandate, the remembered value is retained._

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
| newTypeCode | string | :heavy_check_mark: | __BT-81, From BASIC WL__ Expected or used means of payment expressed as a code
| newName | string | :heavy_check_mark: | __BT-82, From EN 16931__ Expected or used means of payment expressed in text form
| newFinancialCardId | string | :heavy_check_mark: | __BT-87, From EN 16931__ Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | __BT-88, From EN 16931__ Name of the payment card holder
| newBuyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Identifier of the account to be debited
| newPayeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | __BT-85, From EN 16931__ Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Text value used to link the payment to the invoice issued by the seller
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | __BT-216, From EXTENDED__ Name of the account to be debited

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
| newPayeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | __BT-85, From EN 16931__ Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Text value used to link the payment to the invoice issued by the seller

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
| newPayeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | __BT-85, From EN 16931__ Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Text value used to link the payment to the invoice issued by the seller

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
| newPayeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | __BT-85, From EN 16931__ Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Text value used to link the payment to the invoice issued by the seller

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
| newPayeeIban | string | :heavy_check_mark: | __BT-84, From BASIC WL__ Payment account identifier
| newPayeeAccountName | string | :heavy_check_mark: | __BT-85, From EN 16931__ Name of the payment account
| newPayeeProprietaryId | string | :heavy_check_mark: | __BT-84-0, From BASIC WL__ National account number (not for SEPA)
| newPayeeBic | string | :heavy_check_mark: | __BT-86, From EN 16931__ Identifier of the payment service provider
| newPaymentReference | string | :heavy_check_mark: | __BT-83, From BASIC WL__ Text value used to link the payment to the invoice issued by the seller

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
| newBuyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | __BT-216, From EXTENDED__ Name of the account to be debited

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
| newBuyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | __BT-216, From EXTENDED__ Name of the account to be debited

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
| newBuyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | __BT-216, From EXTENDED__ Name of the account to be debited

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
| newBuyerIban | string | :heavy_check_mark: | __BT-91, From BASIC WL__ Identifier of the account to be debited
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference
| newBuyerAccountName | string | :heavy_check_mark: | __BT-216, From EXTENDED__ Name of the account to be debited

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
| newFinancialCardId | string | :heavy_check_mark: | __BT-87, From EN 16931__ Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | __BT-88, From EN 16931__ Name of the payment card holder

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
| newFinancialCardId | string | :heavy_check_mark: | __BT-87, From EN 16931__ Primary account number (PAN) of the payment card
| newFinancialCardHolder | string | :heavy_check_mark: | __BT-88, From EN 16931__ Name of the payment card holder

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
| newId | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Creditor identifier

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
| newId | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Creditor identifier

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
| newId | string | :heavy_check_mark: | __BT-83, From BASIC WL__ A text value used to link the payment to the invoice issued by the seller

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
| newId | string | :heavy_check_mark: | __BT-83, From BASIC WL__ A text value used to link the payment to the invoice issued by the seller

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
| newDescription | string | :heavy_check_mark: | __BT-20, From _BASIC WL__ Text description of the payment terms
| newDueDate | DateTimeInterface | :heavy_check_mark: | __BT-9, From BASIC WL__ Date by which payment is due
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference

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
| newDescription | string | :heavy_check_mark: | __BT-20, From _BASIC WL__ Text description of the payment terms
| newDueDate | DateTimeInterface | :heavy_check_mark: | __BT-9, From BASIC WL__ Date by which payment is due
| newMandate | string | :heavy_check_mark: | __BT-89, From BASIC WL__ Identification of the mandate reference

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
| newBaseAmount | float | :heavy_check_mark: | __BT-X-285, From EXTENDED__ Base amount of the payment discount
| newDiscountAmount | float | :heavy_check_mark: | __BT-X-287, From EXTENDED__ Amount of the payment discount
| newDiscountPercent | float | :heavy_check_mark: | __BT-X-286, From EXTENDED__ Percentage of the payment discount
| newBaseDate | DateTimeInterface | :heavy_check_mark: | __BT-X-282, From EXTENDED__ Due date reference date
| newBasePeriod | float | :heavy_check_mark: | __BT-X-283, From EXTENDED__ Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Maturity period (unit)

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
| newBaseAmount | float | :heavy_check_mark: | __BT-X-285, From EXTENDED__ Base amount of the payment discount
| newDiscountAmount | float | :heavy_check_mark: | __BT-X-287, From EXTENDED__ Amount of the payment discount
| newDiscountPercent | float | :heavy_check_mark: | __BT-X-286, From EXTENDED__ Percentage of the payment discount
| newBaseDate | DateTimeInterface | :heavy_check_mark: | __BT-X-282, From EXTENDED__ Due date reference date
| newBasePeriod | float | :heavy_check_mark: | __BT-X-283, From EXTENDED__ Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Maturity period (unit)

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
| newBaseAmount | float | :heavy_check_mark: | __BT-X-279, From EXTENDED__ Base amount of the payment penalty
| newPenaltyAmount | float | :heavy_check_mark: | __BT-X-281, From EXTENDED__ Amount of the payment penalty
| newPenaltyPercent | float | :heavy_check_mark: | __BT-X-280, From EXTENDED__ Percentage of the payment penalty
| newBaseDate | DateTimeInterface | :heavy_check_mark: | __BT-X-276, From EXTENDED__ Due date reference date
| newBasePeriod | float | :heavy_check_mark: | __BT-X-277, From EXTENDED__ Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | __BT-X-278, From EXTENDED__ Maturity period (unit)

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
| newBaseAmount | float | :heavy_check_mark: | __BT-X-279, From EXTENDED__ Base amount of the payment penalty
| newPenaltyAmount | float | :heavy_check_mark: | __BT-X-281, From EXTENDED__ Amount of the payment penalty
| newPenaltyPercent | float | :heavy_check_mark: | __BT-X-280, From EXTENDED__ Percentage of the payment penalty
| newBaseDate | DateTimeInterface | :heavy_check_mark: | __BT-X-276, From EXTENDED__ Due date reference date
| newBasePeriod | float | :heavy_check_mark: | __BT-X-277, From EXTENDED__ Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | __BT-X-278, From EXTENDED__ Maturity period (unit)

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
| newTaxCategory | string | :heavy_check_mark: | __BT-118, From BASIC WL__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-118-0, From BASIC WL__ Coded description of the tax type
| newBasisAmount | float | :heavy_check_mark: | __BT-116, From BASIC WL__ Tax base amount
| newTaxAmount | float | :heavy_check_mark: | __BT-117, From BASIC WL__ Tax total amount
| newTaxPercent | float | :heavy_check_mark: | __BT-119, From BASIC WL__ Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason for tax exemption (Code)
| newTaxDueDate | DateTimeInterface | :heavy_check_mark: | __BT-7-00, From EN 16931__ Date on which tax is due
| newTaxDueCode | string | :heavy_check_mark: | __BT-8, From BASIC WL__ Code for the date on which tax is due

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
| newTaxCategory | string | :heavy_check_mark: | __BT-118, From BASIC WL__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-118-0, From BASIC WL__ Coded description of the tax type
| newBasisAmount | float | :heavy_check_mark: | __BT-116, From BASIC WL__ Tax base amount
| newTaxAmount | float | :heavy_check_mark: | __BT-117, From BASIC WL__ Tax total amount
| newTaxPercent | float | :heavy_check_mark: | __BT-119, From BASIC WL__ Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-120, From BASIC WL__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-121, From BASIC WL__ Reason for tax exemption (Code)
| newTaxDueDate | DateTimeInterface | :heavy_check_mark: | __BT-7-00, From EN 16931__ Date on which tax is due
| newTaxDueCode | string | :heavy_check_mark: | __BT-8, From BASIC WL__ Code for the date on which tax is due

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
| newChargeIndicator | bool | :heavy_check_mark: | __BT-20-1/BT-21-1, From BASIC WL__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | __BT-93/BT-100, From BASIC WL__ The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newTaxCategory | string | :heavy_check_mark: | __BT-95, From BASIC WL__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-95-0, From BASIC WL__ Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | __BT-96, From BASIC WL__ Tax Rate (Percentage)
| newAllowanceChargeReason | string | :heavy_check_mark: | __BT-98/BT-105, From BASIC WL__ Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-97/BT-104, From BASIC WL__ Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | __BT-94/BT-101, From BASIC WL__ Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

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
| newChargeIndicator | bool | :heavy_check_mark: | __BT-20-1/BT-21-1, From BASIC WL__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | __BT-92/BT-99, From BASIC WL__ Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | __BT-93/BT-100, From BASIC WL__ The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newTaxCategory | string | :heavy_check_mark: | __BT-95, From BASIC WL__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-95-0, From BASIC WL__ Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | __BT-96, From BASIC WL__ Tax Rate (Percentage)
| newAllowanceChargeReason | string | :heavy_check_mark: | __BT-98/BT-105, From BASIC WL__ Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-97/BT-104, From BASIC WL__ Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | __BT-94/BT-101, From BASIC WL__ Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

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
| newChargeAmount | float | :heavy_check_mark: | __BT-X-272, From EXTENDED__ Amount of the service fee
| newDescription | string | :heavy_check_mark: | __BT-X-271, From EXTENDED__ Identification of the service fee
| newTaxCategory | string | :heavy_check_mark: | __BT-X-273, From EXTENDED__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-X-273-0, From EXTENDED__ Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | __BT-X-274, From EXTENDED__ Tax Rate (Percentage)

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
| newChargeAmount | float | :heavy_check_mark: | __BT-X-272, From EXTENDED__ Amount of the service fee
| newDescription | string | :heavy_check_mark: | __BT-X-271, From EXTENDED__ Identification of the service fee
| newTaxCategory | string | :heavy_check_mark: | __BT-X-273, From EXTENDED__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-X-273-0, From EXTENDED__ Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | __BT-X-274, From EXTENDED__ Tax Rate (Percentage)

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
| newNetAmount | float | :heavy_check_mark: | __BT-106, From BASIC WL__ Sum of the net amounts of all invoice lines
| newChargeTotalAmount | float | :heavy_check_mark: | __BT-108, From BASIC WL__ Sum of the charges
| newDiscountTotalAmount | float | :heavy_check_mark: | __BT-107, From BASIC WL__ Sum of the discounts
| newTaxBasisAmount | float | :heavy_check_mark: | __BT-109, From MINIMUM__ Total invoice amount excluding sales tax
| newTaxTotalAmount | float | :heavy_check_mark: | __BT-110, From MINIMUM__ Total amount of the invoice sales tax (in the invoice currency)
| newTaxTotalAmount2 | float | :heavy_check_mark: | __BT-111, From BASIC WL__ Total amount of the invoice sales tax (in the ledger currency)
| newGrossAmount | float | :heavy_check_mark: | __BT-112, From MINIMUM__ Total invoice amount including sales tax
| newDueAmount | float | :heavy_check_mark: | __BT-115, From MINIMUM__ Payment amount due
| newPrepaidAmount | float | :heavy_check_mark: | __BT-113, From BASIC WL__ Prepayment amount
| newRoungingAmount | float | :heavy_check_mark: | __BT-114, From EN16931__ Rounding amount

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
| newPaidAmount | float | :heavy_check_mark: | __BT-X-291, From EXTENDED__ Amount of the advance payment
| newFormattedReceivedDateTime | DateTimeInterface | :heavy_check_mark: | __BT-X-292, From EXTENDED__ Date on which the advance payment was received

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
| newPaidAmount | float | :heavy_check_mark: | __BT-X-291, From EXTENDED__ Amount of the advance payment
| newFormattedReceivedDateTime | DateTimeInterface | :heavy_check_mark: | __BT-X-292, From EXTENDED__ Date on which the advance payment was received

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
| newTaxCategory | string | :heavy_check_mark: | __BT-X-296, From EXTENDED__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-X-294, From EXTENDED__ Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | __BT-X-293, From EXTENDED__ Tax amount included in the advance payment
| newTaxPercent | float | :heavy_check_mark: | __BT-X-298, From EXTENDED__ Tax rate (percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-X-295, From EXTENDED__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-X-297, From EXTENDED__ Reason for tax exemption (code)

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
| newTaxCategory | string | :heavy_check_mark: | __BT-X-296, From EXTENDED__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-X-294, From EXTENDED__ Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | __BT-X-293, From EXTENDED__ Tax amount included in the advance payment
| newTaxPercent | float | :heavy_check_mark: | __BT-X-298, From EXTENDED__ Tax rate (percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-X-295, From EXTENDED__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-X-297, From EXTENDED__ Reason for tax exemption (code)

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-558, From EXTENDED__ Reference number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-560, From EXTENDED__ Issue date of the reference
| newTypeCode | string | :heavy_check_mark: | __BT-X-559, From EXTENDED__ Type of the referenced document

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
| newPositionId | string | :heavy_check_mark: | __BT-126, From BASIC__ Identification of the position
| newParentPositionId | string | :heavy_check_mark: | __BT-X-304, From EXTENDED__ Identification of the parent position
| newLineStatusCode | string | :heavy_check_mark: | __BT-X-7, From EXTENDED__ Indicates whether the invoice item contains prices that must be taken into account when calculating the invoice amount or whether only information is included
| newLineStatusReasonCode | string | :heavy_check_mark: | __BT-X-8, From EXTENDED__ Type to specify whether the invoice line is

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
| newContent | string | :heavy_check_mark: | __BT-127, From BASIC__ Text that contains unstructured information that is relevant to the invoice item
| newContentCode | string | :heavy_check_mark: | __BT-X-9, From EXTENDED__ Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | __BT-X-10, From EXTENDED__ Code for qualifying the free text for the invoice item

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
| newContent | string | :heavy_check_mark: | __BT-127, From BASIC__ Text that contains unstructured information that is relevant to the invoice item
| newContentCode | string | :heavy_check_mark: | __BT-X-9, From EXTENDED__ Code to classify the content of the free text of the invoice
| newSubjectCode | string | :heavy_check_mark: | __BT-X-10, From EXTENDED__ Code for qualifying the free text for the invoice item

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
| newProductId | string | :heavy_check_mark: | __BT-X-305, From EXTENDED__ ID of the product (product id, Order-X interoperable)
| newProductName | string | :heavy_check_mark: | __BT-153, From BASIC__ Name of the product (product name)
| newProductDescription | string | :heavy_check_mark: | __BT-154, From EN 16931__ Product description of the item, the item description makes it possible to describe the item
| newProductSellerId | string | :heavy_check_mark: | __BT-155, From EN 16931__ Identifier assigned to the product by the seller
| newProductBuyerId | string | :heavy_check_mark: | __BT-156, From EN 16931__ Identifier assigned to the product by the buyer
| newProductGlobalId | string | :heavy_check_mark: | __BT-157, From BASIC__ Product global id
| newProductGlobalIdType | string | :heavy_check_mark: | __BT-157-1, From BASIC__ Type of the product global id
| newProductIndustryId | string | :heavy_check_mark: | __BT-X-309, From EXTENDED__ Id assigned by the industry
| newProductModelId | string | :heavy_check_mark: | __BT-X-533, From EXTENDED__ Unique model identifier of the product
| newProductBatchId | string | :heavy_check_mark: | __BT-X-534, From EXTENDED__ Batch (lot) identifier of the product
| newProductBrandName | string | :heavy_check_mark: | __BT-X-535, From EXTENDED__ Brand name of the product
| newProductModelName | string | :heavy_check_mark: | __BT-X-536, From EXTENDED__ Model name of the product
| newProductOriginTradeCountry | string | :heavy_check_mark: | __BT-159, From EN 16931__ Code indicating the country the goods came from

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
| newProductCharacteristicDescription | string | :heavy_check_mark: | __BT-160, From EN 16931__ Name of the attribute or characteristic ("Colour")
| newProductCharacteristicValue | string | :heavy_check_mark: | __BT-161, From EN 16931__ Value of the attribute or characteristic ("Red")
| newProductCharacteristicType | string | :heavy_check_mark: | __BT-X-11, From EXTENDED__ Type (Code) of product characteristic
| newProductCharacteristicMeasureValue | float | :heavy_check_mark: | __BT-X-12, From EXTENDED__ Value of the characteristic (numerical measured)
| newProductCharacteristicMeasureUnit | string | :heavy_check_mark: | __BT-X-12-0, From EXTENDED__ Unit of value of the characteristic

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
| newProductCharacteristicDescription | string | :heavy_check_mark: | __BT-160, From EN 16931__ Name of the attribute or characteristic ("Colour")
| newProductCharacteristicValue | string | :heavy_check_mark: | __BT-161, From EN 16931__ Value of the attribute or characteristic ("Red")
| newProductCharacteristicType | string | :heavy_check_mark: | __BT-X-11, From EXTENDED__ Type (Code) of product characteristic
| newProductCharacteristicMeasureValue | float | :heavy_check_mark: | __BT-X-12, From EXTENDED__ Value of the characteristic (numerical measured)
| newProductCharacteristicMeasureUnit | string | :heavy_check_mark: | __BT-X-12-0, From EXTENDED__ Unit of value of the characteristic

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
| newProductClassificationCode | string | :heavy_check_mark: | __BT-158, From EN 16931__ Classification identifier
| newProductClassificationListId | string | :heavy_check_mark: | __BT-158-1, From EN 16931__ Identifier for the identification scheme of the item classification
| newProductClassificationListVersionId | string | :heavy_check_mark: | __BT-158-2, From EN 16931__ Version of the identification scheme
| newProductClassificationCodeClassname | string | :heavy_check_mark: | __BT-X-138, From EXTENDED__ Name with which an article can be classified according to type or quality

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
| newProductClassificationCode | string | :heavy_check_mark: | __BT-158, From EN 16931__ Classification identifier
| newProductClassificationListId | string | :heavy_check_mark: | __BT-158-1, From EN 16931__ Identifier for the identification scheme of the item classification
| newProductClassificationListVersionId | string | :heavy_check_mark: | __BT-158-2, From EN 16931__ Version of the identification scheme
| newProductClassificationCodeClassname | string | :heavy_check_mark: | __BT-X-138, From EXTENDED__ Name with which an article can be classified according to type or quality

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
| newProductId | string | :heavy_check_mark: | __BT-X-301, From EXTENDED__ ID of the product (product id, Order-X interoperable)
| newProductName | string | :heavy_check_mark: | __BT-X-18, From EXTENDED__ Name of the product (product name)
| newProductDescription | string | :heavy_check_mark: | __BT-X-19, From EXTENDED__ Product description of the item, the item description makes it possible to describe the item
| newProductSellerId | string | :heavy_check_mark: | __BT-X-16, From EXTENDED__ Identifier assigned to the product by the seller
| newProductBuyerId | string | :heavy_check_mark: | __BT-X-17, From EXTENDED__ Identifier assigned to the product by the buyer
| newProductGlobalId | string | :heavy_check_mark: | __BT-X-15, From EXTENDED__ Product global id
| newProductGlobalIdType | string | :heavy_check_mark: | __BT-X-15-1, From EXTENDED__ Type of the product global id
| newProductIndustryId | string | :heavy_check_mark: | __BT-X-309, From EXTENDED__ Id assigned by the industry
| newProductUnitQuantity | float | :heavy_check_mark: | __BT-X-20, From EXTENDED__ Quantity Quantity of the referenced product contained
| newProductUnitQuantityUnit | string | :heavy_check_mark: | __BT-X-20-1, From EXTENDED__ Unit code of the quantity of the referenced product contained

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
| newProductId | string | :heavy_check_mark: | __BT-X-308, From EXTENDED__ ID of the product (product id, Order-X interoperable)
| newProductName | string | :heavy_check_mark: | __BT-X-18, From EXTENDED__ Name of the product (product name)
| newProductDescription | string | :heavy_check_mark: | __BT-X-19, From EXTENDED__ Product description of the item, the item description makes it possible to describe the item
| newProductSellerId | string | :heavy_check_mark: | __BT-X-16, From EXTENDED__ Identifier assigned to the product by the seller
| newProductBuyerId | string | :heavy_check_mark: | __BT-X-17, From EXTENDED__ Identifier assigned to the product by the buyer
| newProductGlobalId | string | :heavy_check_mark: | __BT-X-15, From EXTENDED__ Product global id
| newProductGlobalIdType | string | :heavy_check_mark: | __BT-X-15-1, From EXTENDED__ Type of the product global id
| newProductIndustryId | string | :heavy_check_mark: | __BT-X-309, From EXTENDED__ Id assigned by the industry
| newProductUnitQuantity | float | :heavy_check_mark: | __BT-X-20, From EXTENDED__ Quantity Quantity of the referenced product contained
| newProductUnitQuantityUnit | string | :heavy_check_mark: | __BT-X-20-1, From EXTENDED__ Unit code of the quantity of the referenced product contained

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-537, From EXTENDED__ Seller's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-538, From EXTENDED__ Seller's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-539, From EXTENDED__ Seller's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-537, From EXTENDED__ Seller's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-538, From EXTENDED__ Seller's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-539, From EXTENDED__ Seller's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-21, From EXTENDED__ Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-132, From EN 16931__ Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-22, From EXTENDED__ Buyer's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-21, From EXTENDED__ Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-132, From EN 16931__ Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-22, From EXTENDED__ Buyer's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-310, From EXTENDED__ Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-311, From EXTENDED__ Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-312, From EXTENDED__ Buyer's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-310, From EXTENDED__ Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-311, From EXTENDED__ Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-312, From EXTENDED__ Buyer's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-24, From EXTENDED__ Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-25, From EXTENDED__ Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Buyer's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-24, From EXTENDED__ Buyer's order confirmation number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-25, From EXTENDED__ Buyer's order confirmation line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-26, From EXTENDED__ Buyer's order confirmation date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-27, From EXTENDED__ Additional document number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-29, From EXTENDED__ Additional document line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-33, From EXTENDED__ Additional document date
| newTypeCode | string | :heavy_check_mark: | __BT-X-30, From EXTENDED__ Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | __BT-X-32, From EXTENDED__ Additional document reference-type code
| newDescription | string | :heavy_check_mark: | __BT-X-299, From EXTENDED__ Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | __BT-X-31, From EXTENDED__ Additional document attachment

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-27, From EXTENDED__ Additional document number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-29, From EXTENDED__ Additional document line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-33, From EXTENDED__ Additional document date
| newTypeCode | string | :heavy_check_mark: | __BT-X-30, From EXTENDED__ Additional document type code
| newReferenceTypeCode | string | :heavy_check_mark: | __BT-X-32, From EXTENDED__ Additional document reference-type code
| newDescription | string | :heavy_check_mark: | __BT-X-299, From EXTENDED__ Additional document description
| newInvoiceSuiteAttachment | horstoeko\invoicesuite\utils\InvoiceSuiteAttachment | :heavy_check_mark: | __BT-X-31, From EXTENDED__ Additional document attachment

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-43, From EXTENDED__ Ultimate customer order number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-44, From EXTENDED__ Ultimate customer order line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-45, From EXTENDED__ Ultimate customer order date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-43, From EXTENDED__ Ultimate customer order number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-44, From EXTENDED__ Ultimate customer order line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-45, From EXTENDED__ Ultimate customer order date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-86, From EXTENDED__ Shipping notification number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-87, From EXTENDED__ Shipping notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-88, From EXTENDED__ Shipping notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-86, From EXTENDED__ Shipping notification number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-87, From EXTENDED__ Shipping notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-88, From EXTENDED__ Shipping notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-89, From EXTENDED__ Receipt notification number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-90, From EXTENDED__ Receipt notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-91, From EXTENDED__ Receipt notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-89, From EXTENDED__ Receipt notification number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-90, From EXTENDED__ Receipt notification line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-91, From EXTENDED__ Receipt notification date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-92, From EXTENDED__ Delivery slip number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-93, From EXTENDED__ Delivery slip line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-94, From EXTENDED__ Delivery slip date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-92, From EXTENDED__ Delivery slip number
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-93, From EXTENDED__ Delivery slip line number
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-94, From EXTENDED__ Delivery slip date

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-331, From EXTENDED__ Identification of an invoice previously sent
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-540, From EXTENDED__ Identification of an invoice line previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-333, From EXTENDED__ Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | __BT-X-332, From EXTENDED__ Type code of previous invoice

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-X-331, From EXTENDED__ Identification of an invoice previously sent
| newReferenceLineNumber | string | :heavy_check_mark: | __BT-X-540, From EXTENDED__ Identification of an invoice line previously sent
| newReferenceDate | DateTimeInterface | :heavy_check_mark: | __BT-X-333, From EXTENDED__ Date of the previous invoice
| newTypeCode | string | :heavy_check_mark: | __BT-X-332, From EXTENDED__ Type code of previous invoice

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-128, From EN 16931__ Object identification at the level on position-level
| newTypeCode | string | :heavy_check_mark: | __BT-128-0, From EN 16931__ Labelling of the object identifier
| newReferenceTypeCode | string | :heavy_check_mark: | __BT-128-1, From EN 16931__ Schema identifier, Type of identifier for an item on which the invoice item is based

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
| newReferenceNumber | string | :heavy_check_mark: | __BT-128, From EN 16931__ Object identification at the level on position-level
| newTypeCode | string | :heavy_check_mark: | __BT-128-0, From EN 16931__ Labelling of the object identifier
| newReferenceTypeCode | string | :heavy_check_mark: | __BT-128-1, From EN 16931__ Schema identifier, Type of identifier for an item on which the invoice item is based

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
| newGrossPrice | float | :heavy_check_mark: | __BT-148, From BASIC__ Unit price excluding sales tax before deduction of the discount on the item price
| newGrossPriceBasisQuantity | float | :heavy_check_mark: | __BT-149-1, From BASIC__ Number of item units for which the price applies
| newGrossPriceBasisQuantityUnit | string | :heavy_check_mark: | __BT-150-1, From BASIC__ Unit code of the number of item units for which the price applies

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
| newGrossPriceAllowanceChargeAmount | float | :heavy_check_mark: | __BT-147, From BASIC__ Discount amount or charge amount on the item price
| newIsCharge | bool | :heavy_check_mark: | __BT-147-02, From BASIC__ Switch for charge/discount
| newGrossPriceAllowanceChargePercent | float | :heavy_check_mark: | __BT-X-34, From EXTENDED__ Discount or charge on the item price in percent
| newGrossPriceAllowanceChargeBasisAmount | float | :heavy_check_mark: | __BT-X-35, From EXTENDED__ Base amount of the discount or charge
| newGrossPriceAllowanceChargeReason | string | :heavy_check_mark: | __BT-X-36, From EXTENDED__ Reason for discount or charge (free text)
| newGrossPriceAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-X-313, From EXTENDED__ Reason code for discount or charge (free text)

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
| newGrossPriceAllowanceChargeAmount | float | :heavy_check_mark: | __BT-147, From BASIC__ Discount amount or charge amount on the item price
| newIsCharge | bool | :heavy_check_mark: | __BT-147-02, From BASIC__ Switch for charge/discount
| newGrossPriceAllowanceChargePercent | float | :heavy_check_mark: | __BT-X-34, From EXTENDED__ Discount or charge on the item price in percent
| newGrossPriceAllowanceChargeBasisAmount | float | :heavy_check_mark: | __BT-X-35, From EXTENDED__ Base amount of the discount or charge
| newGrossPriceAllowanceChargeReason | string | :heavy_check_mark: | __BT-X-36, From EXTENDED__ Reason for discount or charge (free text)
| newGrossPriceAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-X-313, From EXTENDED__ Reason code for discount or charge (free text)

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
| newNetPrice | float | :heavy_check_mark: | __BT-146, From BASIC__ Unit price excluding sales tax after deduction of the discount on the item price
| newNetPriceBasisQuantity | float | :heavy_check_mark: | __BT-149, From BASIC__ Number of item units for which the price applies
| newNetPriceBasisQuantityUnit | string | :heavy_check_mark: | __BT-150, From BASIC__ Unit code of the number of item units for which the price applies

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
| newTaxCategory | string | :heavy_check_mark: | __BT-X-40, From EXTENDED__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-X-38, From EXTENDED__ Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | __BT-X-37, From EXTENDED__ Tax total amount
| newTaxPercent | float | :heavy_check_mark: | __BT-X-42, From EXTENDED__ Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-X-39, From EXTENDED__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-X-41, From EXTENDED__ Reason for tax exemption (Code)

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
| newTaxCategory | string | :heavy_check_mark: | __BT-X-40, From EXTENDED__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-X-38, From EXTENDED__ Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | __BT-X-37, From EXTENDED__ Tax total amount
| newTaxPercent | float | :heavy_check_mark: | __BT-X-42, From EXTENDED__ Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-X-39, From EXTENDED__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-X-41, From EXTENDED__ Reason for tax exemption (Code)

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
| newQuantity | float | :heavy_check_mark: | __BT-129, From BASIC__ Invoiced quantity
| newQuantityUnit | string | :heavy_check_mark: | __BT-130, From BASIC__ Invoiced quantity unit
| newChargeFreeQuantity | float | :heavy_check_mark: | __BT-X-46, From EXTENDED__ Charge Free quantity
| newChargeFreeQuantityUnit | string | :heavy_check_mark: | __BT-X-46-0, From EXTENDED__ Charge Free quantity unit
| newPackageQuantity | float | :heavy_check_mark: | __BT-X-47, From EXTENDED__ Package quantity
| newPackageQuantityUnit | string | :heavy_check_mark: | __BT-X-47-0, From EXTENDED__ Package quantity unit
| newPerPackageUnitQuantity | float | :heavy_check_mark: | __BT-X-561, From EXTENDED__ Per Package unit quantity
| newPerPackageUnitQuantityUnit | string | :heavy_check_mark: | __BT-X-561-0, From EXTENDED__ Per Package unit quantity unit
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
| newName | string | :heavy_check_mark: | __BT-X-50, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-50, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-541, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-541, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-48, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-48, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-49, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-49-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-49, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-49-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-66-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-66, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-66-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-66, From EXTENDED__ Tax identification number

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
| newType | string | :heavy_check_mark: | __BT-X-51-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-51, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-52, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newType | string | :heavy_check_mark: | __BT-X-51-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-51, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-52, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-54, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-54-1, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-55, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-56, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-57, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-54, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-54-1, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-55, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-56, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-57, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-65-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-65, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-65-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-65, From EXTENDED__ The party's electronic address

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
| newName | string | :heavy_check_mark: | __BT-X-69, From EXTENDED__ The full formal name under which the party is registered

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
| newName | string | :heavy_check_mark: | __BT-X-69, From EXTENDED__ The full formal name under which the party is registered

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-542, From EXTENDED__ Party role code (UNTDID 3035)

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
| newRoleCode | string | :heavy_check_mark: | __BT-X-542, From EXTENDED__ Party role code (UNTDID 3035)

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
| newId | string | :heavy_check_mark: | __BT-X-67, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newId | string | :heavy_check_mark: | __BT-X-67, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-68, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-68-0, From EXTENDED__ Type of the global identifier of the party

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
| newGlobalId | string | :heavy_check_mark: | __BT-X-68, From EXTENDED__ A global identifier of the party
| newGlobalIdType | string | :heavy_check_mark: | __BT-X-68-0, From EXTENDED__ Type of the global identifier of the party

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-84-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-84, From EXTENDED__ Tax identification number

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
| newTaxRegistrationType | string | :heavy_check_mark: | __BT-X-84-0, From EXTENDED__ Type of tax identification number of the party (e.g. FC = Tax number or VA = Sales tax identification number).
| newTaxRegistrationId | string | :heavy_check_mark: | __BT-X-84, From EXTENDED__ Tax identification number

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-77, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-78, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-79, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-76, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-80, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-81, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-82, From EXTENDED__ Region or federal state in which the party's address is located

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
| newAddressLine1 | string | :heavy_check_mark: | __BT-X-77, From EXTENDED__ The main line in the address. This is usually the street name and house number or the post office box.
| newAddressLine2 | string | :heavy_check_mark: | __BT-X-78, From EXTENDED__ Line 2 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newAddressLine3 | string | :heavy_check_mark: | __BT-X-79, From EXTENDED__ Line 3 of the address. This is an additional address line in an address that can be used to provide additional details in addition to the main line.
| newPostcode | string | :heavy_check_mark: | __BT-X-76, From EXTENDED__ Zip code of the city or municipality in which the party's address is located
| newCity | string | :heavy_check_mark: | __BT-X-80, From EXTENDED__ Name of the city or municipality in which the party's address is located
| newCountryId | string | :heavy_check_mark: | __BT-X-81, From EXTENDED__ Country in which the party's address is located
| newSubDivision | string | :heavy_check_mark: | __BT-X-82, From EXTENDED__ Region or federal state in which the party's address is located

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
| newType | string | :heavy_check_mark: | __BT-X-70-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-70, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-71, From EXTENDED__ Name by which the party is known, if different from the party's name

#### Returns

Returns a value of type __static__

### addDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Set the legal information of the ultimate Ship-To party_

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
| newType | string | :heavy_check_mark: | __BT-X-70-0, From EXTENDED__ Type of the identification number of the legal registration of the party
| newId | string | :heavy_check_mark: | __BT-X-70, From EXTENDED__ Identification number of the legal registration of the party
| newName | string | :heavy_check_mark: | __BT-X-71, From EXTENDED__ Name by which the party is known, if different from the party's name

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
| newPersonName | string | :heavy_check_mark: | __BT-X-72, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-72-1, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-73, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-74, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-75, From EXTENDED__ E-Mail address of the contact point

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
| newPersonName | string | :heavy_check_mark: | __BT-X-72, From EXTENDED__ Name of contact person or department or office for the contact point
| newDepartmentName | string | :heavy_check_mark: | __BT-X-72-1, From EXTENDED__ Name of the department for the contact point
| newPhoneNumber | string | :heavy_check_mark: | __BT-X-73, From EXTENDED__ Telephone number for the contact point
| newFaxNumber | string | :heavy_check_mark: | __BT-X-74, From EXTENDED__ Fax number of the contact point
| newEmailAddress | string | :heavy_check_mark: | __BT-X-75, From EXTENDED__ E-Mail address of the contact point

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
| newType | string | :heavy_check_mark: | __BT-X-75-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-75, From EXTENDED__ The party's electronic address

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
| newType | string | :heavy_check_mark: | __BT-X-75-0, From EXTENDED__ The type for the party's electronic address
| newUri | string | :heavy_check_mark: | __BT-X-75, From EXTENDED__ The party's electronic address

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
| newDate | DateTimeInterface | :heavy_check_mark: | __BT-X-85, From EXTENDED__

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
| newStartDate | DateTimeInterface | :heavy_check_mark: | __BT-134, From BASIC__ Start of the billing period
| newEndDate | DateTimeInterface | :heavy_check_mark: | __BT-135, From BASIC__ End of the billing period
| newDescription | string | :heavy_check_mark: | __BT-X-264, From EXTENDED__ Further information of the billing period (Obsolete)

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
| newTaxCategory | string | :heavy_check_mark: | __BT-151, From BASIC__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-151-0, From BASIC__ Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | __BT-X-95, From EXTENDED__ Tax total amount
| newTaxPercent | float | :heavy_check_mark: | __BT-152, From BASIC__ Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-X-96, From EXTENDED__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-X-97, From EXTENDED__ Reason for tax exemption (Code)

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
| newTaxCategory | string | :heavy_check_mark: | __BT-151, From BASIC__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-151-0, From BASIC__ Coded description of the tax type
| newTaxAmount | float | :heavy_check_mark: | __BT-X-95, From EXTENDED__ Tax total amount
| newTaxPercent | float | :heavy_check_mark: | __BT-152, From BASIC__ Tax Rate (Percentage)
| newExemptionReason | string | :heavy_check_mark: | __BT-X-96, From EXTENDED__ Reason for tax exemption (free text)
| newExemptionReasonCode | string | :heavy_check_mark: | __BT-X-97, From EXTENDED__ Reason for tax exemption (Code)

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
| newChargeIndicator | bool | :heavy_check_mark: | __BG-27-0/BG-28-0, From BASIC__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | __BT-136/BT-141, From BASIC__ Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | __BT-137, From EN 16931__ The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newAllowanceChargeReason | string | :heavy_check_mark: | __BT-139/BT-144, From BASIC__ Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-140/BT-145, From BASIC__ Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | __BT-138, From EN 16931__ Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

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
| newChargeIndicator | bool | :heavy_check_mark: | __BG-27-0/BG-28-0, From BASIC__ Switch that indicates whether the following data refer to an surcharge or a discount, true means that this an charge
| newAllowanceChargeAmount | float | :heavy_check_mark: | __BT-136/BT-141, From BASIC__ Amount of the surcharge or discount
| newAllowanceChargeBaseAmount | float | :heavy_check_mark: | __BT-137, From EN 16931__ The base amount that may be used in conjunction with the percentage of the surcharge or discount
| newAllowanceChargeReason | string | :heavy_check_mark: | __BT-139/BT-144, From BASIC__ Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-140/BT-145, From BASIC__ Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | __BT-138, From EN 16931__ Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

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
| newNetAmount | float | :heavy_check_mark: | __BT-131, From BASIC__ Net amount
| newChargeTotalAmount | float | :heavy_check_mark: | __BT-X-327, From EXTENDED__ Sum of the charges
| newDiscountTotalAmount | float | :heavy_check_mark: | __BT-X-328, From EXTENDED__ Sum of the discounts
| newTaxTotalAmount | float | :heavy_check_mark: | __BT-X-329, From EXTENDED__ Total amount of the line (in the invoice currency)
| newGrossAmount | float | :heavy_check_mark: | __BT-X-330, From EXTENDED__ Total invoice line amount including sales tax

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
| newType | string | :heavy_check_mark: | __BT-X-99, From EXTENDED__ Type of the posting reference
| newAccountId | string | :heavy_check_mark: | __BT-133, From EN 16931__ Posting reference of the byuer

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
| newType | string | :heavy_check_mark: | __BT-X-99, From EXTENDED__ Type of the posting reference
| newAccountId | string | :heavy_check_mark: | __BT-133, From EN 16931__ Posting reference of the byuer

#### Returns

Returns a value of type __static__
