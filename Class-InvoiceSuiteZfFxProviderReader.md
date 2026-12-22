## Summary

## Methods

### convertToDTO

#### Summary

_Create a DTO from this document_

#### Signature

```php
public function convertToDTO(
  ?horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO $newDocumentDTO,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentDTO | horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO | :heavy_check_mark: | Data-Transfer-Object

#### Returns

Returns a value of type __static__

### getDocumentNo

#### Summary

_Gets the document number (e.g. invoice number)_

#### Signature

```php
public function getDocumentNo(?string $newDocumentNo): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentNo | string | :heavy_check_mark: | __BT-1, From MINIMUM__ The document no issued by the seller

#### Returns

Returns a value of type __static__

### getDocumentType

#### Summary

_Gets the document type code_

#### Signature

```php
public function getDocumentType(?string $newDocumentType): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentType | string | :heavy_check_mark: | __BT-3, From MINIMUM__ The type of the document

#### Returns

Returns a value of type __static__

### getDocumentDescription

#### Summary

_Gets the document description_

#### Signature

```php
public function getDocumentDescription(?string $newDocumentDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentDescription | string | :heavy_check_mark: | __BT-X-2, From EXTENDED__ The documenttype as free text

#### Returns

Returns a value of type __static__

### getDocumentLanguage

#### Summary

_Gets the document language_

#### Signature

```php
public function getDocumentLanguage(?string $newDocumentLanguage): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentLanguage | string | :heavy_check_mark: | __BT-X-4, From EXTENDED__ Language indicator. The language code in which the document was written

#### Returns

Returns a value of type __static__

### getDocumentDate

#### Summary

_Gets the document date (e.g. invoice date)_

#### Signature

```php
public function getDocumentDate(?DateTimeInterface $newDocumentDate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentDate | DateTimeInterface | :heavy_check_mark: | __BT-2-00, From MINIMUM__ Date of the document. The date when the document was issued by the seller

#### Returns

Returns a value of type __static__

### getDocumentCompleteDate

#### Summary

_Gets the document period_

#### Signature

```php
public function getDocumentCompleteDate(?DateTimeInterface $newCompleteDate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newCompleteDate | DateTimeInterface | :heavy_check_mark: | __BT-X-6-000, From EXTENDED__ Contractual due date of the document

#### Returns

Returns a value of type __static__

### getDocumentCurrency

#### Summary

_Gets the document currency_

#### Signature

```php
public function getDocumentCurrency(?string $newDocumentCurrency): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentCurrency | string | :heavy_check_mark: | __BT-5, From MINIMUM__ Code for the invoice currency

#### Returns

Returns a value of type __static__

### getDocumentTaxCurrency

#### Summary

_Gets the new document tax currency_

#### Signature

```php
public function getDocumentTaxCurrency(?string $newDocumentTaxCurrency): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentTaxCurrency | string | :heavy_check_mark: | __BT-6, From BASIC WL__ Code for the tax currency

#### Returns

Returns a value of type __static__

### getDocumentIsCopy

#### Summary

_Gets the new status of the copy indicator_

#### Signature

```php
public function getDocumentIsCopy(?bool $newDocumentIsCopy = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentIsCopy | bool | :heavy_check_mark: | __BT-X-1-00, From EXTENDED__ Indicates that the document is a copy

#### Returns

Returns a value of type __static__

### getDocumentIsTest

#### Summary

_Gets the status of the test indicator_

#### Signature

```php
public function getDocumentIsTest(?bool $newDocumentIsTest): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentIsTest | bool | :heavy_check_mark: | __BT-X-3-00, From EXTENDED__ Indicates that the document is a test

#### Returns

Returns a value of type __static__

### firstDocumentNote

#### Summary

_Go to the first document of the document_

#### Signature

```php
public function firstDocumentNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentNote

#### Summary

_Go to the next document of the document_

#### Signature

```php
public function nextDocumentNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentNote

#### Summary

_Get a note to the document._

#### Signature

```php
public function getDocumentNote(?string $newContent, ?string $newContentCode, ?string $newSubjectCode): static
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

### firstDocumentBillingPeriod

#### Summary

_Go to the first billing period_

#### Signature

```php
public function firstDocumentBillingPeriod(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBillingPeriod

#### Summary

_Go to the next billing period_

#### Signature

```php
public function nextDocumentBillingPeriod(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBillingPeriod

#### Summary

_Get the start and/or end date of the billing period_

#### Signature

```php
public function getDocumentBillingPeriod(
  ?DateTimeInterface $newStartDate,
  ?DateTimeInterface $newEndDate,
  ?string $newDescription,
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

### firstDocumentPostingReference

#### Summary

_Go to the first posting reference_

#### Signature

```php
public function firstDocumentPostingReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPostingReference

#### Summary

_Go to the next posting reference_

#### Signature

```php
public function nextDocumentPostingReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPostingReference

#### Summary

_Get a posting reference_

#### Signature

```php
public function getDocumentPostingReference(?string $newType, ?string $newAccountId): static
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

### firstDocumentSellerOrderReference

#### Summary

_Go to the first associated seller's order confirmation_

#### Signature

```php
public function firstDocumentSellerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerOrderReference

#### Summary

_Go to the next associated seller's order confirmation_

#### Signature

```php
public function nextDocumentSellerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerOrderReference

#### Summary

_Get the associated seller's order confirmation._

#### Signature

```php
public function getDocumentSellerOrderReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentBuyerOrderReference

#### Summary

_Go to the first associated buyer's order confirmation_

#### Signature

```php
public function firstDocumentBuyerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerOrderReference

#### Summary

_Go to the next associated buyer's order confirmation_

#### Signature

```php
public function nextDocumentBuyerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerOrderReference

#### Summary

_Get the associated buyer's order confirmation._

#### Signature

```php
public function getDocumentBuyerOrderReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentQuotationReference

#### Summary

_Go to the first associated quotation_

#### Signature

```php
public function firstDocumentQuotationReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentQuotationReference

#### Summary

_Go to the next associated quotation_

#### Signature

```php
public function nextDocumentQuotationReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentQuotationReference

#### Summary

_Get the associated quotation_

#### Signature

```php
public function getDocumentQuotationReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentContractReference

#### Summary

_Go to the first associated contract_

#### Signature

```php
public function firstDocumentContractReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentContractReference

#### Summary

_Go to the next associated contract_

#### Signature

```php
public function nextDocumentContractReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentContractReference

#### Summary

_Get the associated contract_

#### Signature

```php
public function getDocumentContractReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentAdditionalReference

#### Summary

_Go to the first additional associated document_

#### Signature

```php
public function firstDocumentAdditionalReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentAdditionalReference

#### Summary

_Go to the next additional associated document_

#### Signature

```php
public function nextDocumentAdditionalReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentAdditionalReference

#### Summary

_Get an additional associated document_

#### Signature

```php
public function getDocumentAdditionalReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
  ?string $newTypeCode,
  ?string $newReferenceTypeCode,
  ?string $newDescription,
  ?horstoeko\invoicesuite\utils\InvoiceSuiteAttachment $newInvoiceSuiteAttachment,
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

### firstDocumentInvoiceReference

#### Summary

_Go to the first additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function firstDocumentInvoiceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceReference

#### Summary

_Go to the next additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function nextDocumentInvoiceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceReference

#### Summary

_Get an additional invoice document (reference to preceding invoice)_

#### Signature

```php
public function getDocumentInvoiceReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
  ?string $newTypeCode,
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

### firstDocumentProjectReference

#### Summary

_Go to the first additional project reference_

#### Signature

```php
public function firstDocumentProjectReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProjectReference

#### Summary

_Go to the next additional project reference_

#### Signature

```php
public function nextDocumentProjectReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProjectReference

#### Summary

_Get an additional project reference_

#### Signature

```php
public function getDocumentProjectReference(?string $newReferenceNumber, ?string $newName): static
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

### firstDocumentUltimateCustomerOrderReference

#### Summary

_Go to the first additional ultimate customer order reference_

#### Signature

```php
public function firstDocumentUltimateCustomerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateCustomerOrderReference

#### Summary

_Go to the next additional ultimate customer order reference_

#### Signature

```php
public function nextDocumentUltimateCustomerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateCustomerOrderReference

#### Summary

_Get an additional ultimate customer order reference_

#### Signature

```php
public function getDocumentUltimateCustomerOrderReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentDespatchAdviceReference

#### Summary

_Go to the first additional despatch advice reference_

#### Signature

```php
public function firstDocumentDespatchAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentDespatchAdviceReference

#### Summary

_Go to the next additional despatch advice reference_

#### Signature

```php
public function nextDocumentDespatchAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentDespatchAdviceReference

#### Summary

_Get an additional despatch advice reference_

#### Signature

```php
public function getDocumentDespatchAdviceReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentReceivingAdviceReference

#### Summary

_Go to the first additional Receiving advice reference_

#### Signature

```php
public function firstDocumentReceivingAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentReceivingAdviceReference

#### Summary

_Go to the next additional receiving advice reference_

#### Signature

```php
public function nextDocumentReceivingAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentReceivingAdviceReference

#### Summary

_Get an additional receiving advice reference_

#### Signature

```php
public function getDocumentReceivingAdviceReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentDeliveryNoteReference

#### Summary

_Go to the first additional delivery note reference_

#### Signature

```php
public function firstDocumentDeliveryNoteReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentDeliveryNoteReference

#### Summary

_Go to the next additional delivery note reference_

#### Signature

```php
public function nextDocumentDeliveryNoteReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentDeliveryNoteReference

#### Summary

_Get an additional delivery note reference_

#### Signature

```php
public function getDocumentDeliveryNoteReference(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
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

### getDocumentSupplyChainEvent

#### Summary

_Get the date of the delivery_

#### Signature

```php
public function getDocumentSupplyChainEvent(?DateTimeInterface $newDate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDate | DateTimeInterface | :heavy_check_mark: | __BT-72, From BASIC WL__ Actual delivery date

#### Returns

Returns a value of type __static__

### getDocumentBuyerReference

#### Summary

_Get the identifier assigned by the buyer and used for internal routing_

#### Signature

```php
public function getDocumentBuyerReference(?string $newBuyerReference): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBuyerReference | string | :heavy_check_mark: | __BT-10, From MINIMUM__ An identifier assigned by the buyer and used for internal routing

#### Returns

Returns a value of type __static__

### getDocumentDeliveryTerms

#### Summary

_Get information on the delivery conditions_

#### Signature

```php
public function getDocumentDeliveryTerms(?string $newCode = null): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newCode | string | :heavy_check_mark: | __BT-X-145, From EXTENDED__ The code indicating the type of delivery for these commercial delivery terms. To be selected from the entries in the list UNTDID 4053 + INCOTERMS

#### Returns

Returns a value of type __static__

### getDocumentSellerName

#### Summary

_Get the name of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-27, From MINIMUM__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentSellerDescription

#### Summary

_Get the description of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | __BT-33, From EN 16931__ Further legal information that is relevant for the seller

#### Returns

Returns a value of type __static__

### getDocumentSellerRoleCode

#### Summary

_Get the role code of the Seller trade party._

#### Signature

```php
public function getDocumentSellerRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-543, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentSellerId

#### Summary

_Go to the first ID of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerId

#### Summary

_Go to the next ID of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerId

#### Summary

_Get the ID of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-29, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentSellerGlobalId

#### Summary

_Go to the first ID of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerGlobalId

#### Summary

_Go to the next ID of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerGlobalId

#### Summary

_Get the Global ID of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentSellerTaxRegistration

#### Summary

_Go to the first Tax Registration of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRegistration

#### Summary

_Go to the next Tax Registration of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRegistration

#### Summary

_Get the Tax Registration of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentSellerAddress

#### Summary

_Go to the first address of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerAddress

#### Summary

_Go to the next address of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerAddress

#### Summary

_Set the address of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentSellerLegalOrganisation

#### Summary

_Go to the first the legal information of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerLegalOrganisation

#### Summary

_Go to the next the legal information of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerLegalOrganisation

#### Summary

_Get the legal information of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentSellerContact

#### Summary

_Go to the first contact information of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerContact

#### Summary

_Go to the next contact information of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerContact

#### Summary

_Get the contact information of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentSellerCommunication

#### Summary

_Go to the first communication information of the seller/supplier party_

#### Signature

```php
public function firstDocumentSellerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerCommunication

#### Summary

_Go to the next communication information of the seller/supplier party_

#### Signature

```php
public function nextDocumentSellerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerCommunication

#### Summary

_Get communication information of the seller/supplier party_

#### Signature

```php
public function getDocumentSellerCommunication(?string $newType, ?string $newUri): static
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

### getDocumentBuyerName

#### Summary

_Get the name of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-44, From MINIMUM__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentBuyerDescription

#### Summary

_Get the description of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | __BT-X-334, From EXTENDED__ Additional information about the buyer/customer party

#### Returns

Returns a value of type __static__

### getDocumentBuyerRoleCode

#### Summary

_Get the role code of the Buyer trade party._

#### Signature

```php
public function getDocumentBuyerRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-544, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentBuyerId

#### Summary

_Go to the first ID of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerId

#### Summary

_Go to the next ID of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerId

#### Summary

_Get the ID of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-46, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentBuyerGlobalId

#### Summary

_Go to the first ID of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerGlobalId

#### Summary

_Go to the next ID of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerGlobalId

#### Summary

_Get the Global ID of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentBuyerTaxRegistration

#### Summary

_Go to the first Tax Registration of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRegistration

#### Summary

_Go to the next Tax Registration of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRegistration

#### Summary

_Get the Tax Registration of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentBuyerAddress

#### Summary

_Go to the first address of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAddress

#### Summary

_Go to the next address of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAddress

#### Summary

_Set the address of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentBuyerLegalOrganisation

#### Summary

_Go to the first the legal information of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerLegalOrganisation

#### Summary

_Go to the next the legal information of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerLegalOrganisation

#### Summary

_Get the legal information of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentBuyerContact

#### Summary

_Go to the first contact information of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerContact

#### Summary

_Go to the next contact information of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerContact

#### Summary

_Get the contact information of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentBuyerCommunication

#### Summary

_Go to the first communication information of the buyer/customer party_

#### Signature

```php
public function firstDocumentBuyerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerCommunication

#### Summary

_Go to the next communication information of the buyer/customer party_

#### Signature

```php
public function nextDocumentBuyerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerCommunication

#### Summary

_Get communication information of the buyer/customer party_

#### Signature

```php
public function getDocumentBuyerCommunication(?string $newType, ?string $newUri): static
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

### getDocumentBuyerRequisitionerName

#### Summary

_Get the name of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentBuyerRequisitionerDescription

#### Summary

_Get the description of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer requisitioner party

#### Returns

Returns a value of type __static__

### getDocumentBuyerRequisitionerRoleCode

#### Summary

_Get the role code of the BuyerRequisitioner trade party._

#### Signature

```php
public function getDocumentBuyerRequisitionerRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentBuyerRequisitionerId

#### Summary

_Go to the first ID of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerId

#### Summary

_Go to the next ID of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerId

#### Summary

_Get the ID of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentBuyerRequisitionerGlobalId

#### Summary

_Go to the first global ID of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerGlobalId

#### Summary

_Go to the next global ID of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerGlobalId

#### Summary

_Get the Global ID of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Go to the first Tax Registration of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Go to the next Tax Registration of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerTaxRegistration

#### Summary

_Get the Tax Registration of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentBuyerRequisitionerAddress

#### Summary

_Go to the first address of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerAddress

#### Summary

_Go to the next address of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerAddress

#### Summary

_Get the address of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Go to the first the legal information of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Go to the next the legal information of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerLegalOrganisation

#### Summary

_Get the legal information of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentBuyerRequisitionerContact

#### Summary

_Go to the first contact information of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerContact

#### Summary

_Go to the next contact information of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerContact

#### Summary

_Get the contact information of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentBuyerRequisitionerCommunication

#### Summary

_Go to the first communication information of the buyer requisitioner party_

#### Signature

```php
public function firstDocumentBuyerRequisitionerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerRequisitionerCommunication

#### Summary

_Go to the next communication information of the buyer requisitioner party_

#### Signature

```php
public function nextDocumentBuyerRequisitionerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerRequisitionerCommunication

#### Summary

_Get communication information of the buyer requisitioner party_

#### Signature

```php
public function getDocumentBuyerRequisitionerCommunication(?string $newType, ?string $newUri): static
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

### getDocumentSellerTaxRepresentativeName

#### Summary

_Get the name of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-62, From BASIC WL__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentSellerTaxRepresentativeDescription

#### Summary

_Get the description of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the seller's tax representative party

#### Returns

Returns a value of type __static__

### getDocumentSellerTaxRepresentativeRoleCode

#### Summary

_Get the role code of the SellerTaxRepresentative trade party._

#### Signature

```php
public function getDocumentSellerTaxRepresentativeRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-547, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentSellerTaxRepresentativeId

#### Summary

_Go to the first ID of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeId

#### Summary

_Go to the next ID of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeId

#### Summary

_Get the ID of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-116, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Go to the first ID of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Go to the next ID of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeGlobalId

#### Summary

_Get the Global ID of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Go to the first Tax Registration of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Go to the next Tax Registration of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeTaxRegistration

#### Summary

_Get the Tax Registration of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentSellerTaxRepresentativeAddress

#### Summary

_Go to the first address of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeAddress

#### Summary

_Go to the next address of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeAddress

#### Summary

_Set the address of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Go to the first the legal information of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Go to the next the legal information of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeLegalOrganisation

#### Summary

_Get the legal information of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentSellerTaxRepresentativeContact

#### Summary

_Go to the first contact information of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeContact

#### Summary

_Go to the next contact information of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeContact

#### Summary

_Get the contact information of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentSellerTaxRepresentativeCommunication

#### Summary

_Go to the first communication information of the seller's tax representative party_

#### Signature

```php
public function firstDocumentSellerTaxRepresentativeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSellerTaxRepresentativeCommunication

#### Summary

_Go to the next communication information of the seller's tax representative party_

#### Signature

```php
public function nextDocumentSellerTaxRepresentativeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSellerTaxRepresentativeCommunication

#### Summary

_Get communication information of the seller's tax representative party_

#### Signature

```php
public function getDocumentSellerTaxRepresentativeCommunication(?string $newType, ?string $newUri): static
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

### getDocumentBuyerTaxRepresentativeName

#### Summary

_Get the name of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-362, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentBuyerTaxRepresentativeDescription

#### Summary

_Get the description of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer's tax representative party

#### Returns

Returns a value of type __static__

### getDocumentBuyerTaxRepresentativeRoleCode

#### Summary

_Get the role code of the BuyerTaxRepresentative trade party._

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-546, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentBuyerTaxRepresentativeId

#### Summary

_Go to the first ID of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeId

#### Summary

_Go to the next ID of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeId

#### Summary

_Get the ID of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-364, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Go to the first ID of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Go to the next ID of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeGlobalId

#### Summary

_Get the Global ID of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Go to the first Tax Registration of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Go to the next Tax Registration of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeTaxRegistration

#### Summary

_Get the Tax Registration of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentBuyerTaxRepresentativeAddress

#### Summary

_Go to the first address of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeAddress

#### Summary

_Go to the next address of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeAddress

#### Summary

_Set the address of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Go to the first the legal information of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Go to the next the legal information of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeLegalOrganisation

#### Summary

_Get the legal information of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentBuyerTaxRepresentativeContact

#### Summary

_Go to the first contact information of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeContact

#### Summary

_Go to the next contact information of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeContact

#### Summary

_Get the contact information of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentBuyerTaxRepresentativeCommunication

#### Summary

_Go to the first communication information of the buyer's tax representative party_

#### Signature

```php
public function firstDocumentBuyerTaxRepresentativeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerTaxRepresentativeCommunication

#### Summary

_Go to the next communication information of the buyer's tax representative party_

#### Signature

```php
public function nextDocumentBuyerTaxRepresentativeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerTaxRepresentativeCommunication

#### Summary

_Get communication information of the buyer's tax representative party_

#### Signature

```php
public function getDocumentBuyerTaxRepresentativeCommunication(?string $newType, ?string $newUri): static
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

### getDocumentSalesAgentName

#### Summary

_Get the name of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-335, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentSalesAgentDescription

#### Summary

_Get the description of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the sales agent party

#### Returns

Returns a value of type __static__

### getDocumentSalesAgentRoleCode

#### Summary

_Get the role code of the SalesAgent trade party._

#### Signature

```php
public function getDocumentSalesAgentRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-545, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentSalesAgentId

#### Summary

_Go to the first ID of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentId

#### Summary

_Go to the next ID of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentId

#### Summary

_Get the ID of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-337, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentSalesAgentGlobalId

#### Summary

_Go to the first ID of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentGlobalId

#### Summary

_Go to the next ID of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentGlobalId

#### Summary

_Get the Global ID of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentSalesAgentTaxRegistration

#### Summary

_Go to the first Tax Registration of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentTaxRegistration

#### Summary

_Go to the next Tax Registration of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentTaxRegistration

#### Summary

_Get the Tax Registration of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentSalesAgentAddress

#### Summary

_Go to the first address of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentAddress

#### Summary

_Go to the next address of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentAddress

#### Summary

_Set the address of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentSalesAgentLegalOrganisation

#### Summary

_Go to the first the legal information of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentLegalOrganisation

#### Summary

_Go to the next the legal information of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentLegalOrganisation

#### Summary

_Get the legal information of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentSalesAgentContact

#### Summary

_Go to the first contact information of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentContact

#### Summary

_Go to the next contact information of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentContact

#### Summary

_Get the contact information of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentSalesAgentCommunication

#### Summary

_Go to the first communication information of the sales agent party_

#### Signature

```php
public function firstDocumentSalesAgentCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSalesAgentCommunication

#### Summary

_Go to the next communication information of the sales agent party_

#### Signature

```php
public function nextDocumentSalesAgentCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSalesAgentCommunication

#### Summary

_Get communication information of the sales agent party_

#### Signature

```php
public function getDocumentSalesAgentCommunication(?string $newType, ?string $newUri): static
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

### getDocumentBuyerAgentName

#### Summary

_Get the name of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-406, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentBuyerAgentDescription

#### Summary

_Get the description of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the buyer agent party

#### Returns

Returns a value of type __static__

### getDocumentBuyerAgentRoleCode

#### Summary

_Get the role code of the BuyerAgent trade party._

#### Signature

```php
public function getDocumentBuyerAgentRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-549, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentBuyerAgentId

#### Summary

_Go to the first ID of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentId

#### Summary

_Go to the next ID of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentId

#### Summary

_Get the ID of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-408, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentBuyerAgentGlobalId

#### Summary

_Go to the first ID of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentGlobalId

#### Summary

_Go to the next ID of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentGlobalId

#### Summary

_Get the Global ID of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentBuyerAgentTaxRegistration

#### Summary

_Go to the first Tax Registration of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentTaxRegistration

#### Summary

_Go to the next Tax Registration of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentTaxRegistration

#### Summary

_Get the Tax Registration of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentBuyerAgentAddress

#### Summary

_Go to the first address of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentAddress

#### Summary

_Go to the next address of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentAddress

#### Summary

_Set the address of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentBuyerAgentLegalOrganisation

#### Summary

_Go to the first the legal information of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentLegalOrganisation

#### Summary

_Go to the next the legal information of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentLegalOrganisation

#### Summary

_Get the legal information of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentBuyerAgentContact

#### Summary

_Go to the first contact information of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentContact

#### Summary

_Go to the next contact information of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentContact

#### Summary

_Get the contact information of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentBuyerAgentCommunication

#### Summary

_Go to the first communication information of the buyer agent party_

#### Signature

```php
public function firstDocumentBuyerAgentCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentBuyerAgentCommunication

#### Summary

_Go to the next communication information of the buyer agent party_

#### Signature

```php
public function nextDocumentBuyerAgentCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentBuyerAgentCommunication

#### Summary

_Get communication information of the buyer agent party_

#### Signature

```php
public function getDocumentBuyerAgentCommunication(?string $newType, ?string $newUri): static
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

### getDocumentProductEndUserName

#### Summary

_Get the name of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-128, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentProductEndUserDescription

#### Summary

_Get the description of the product end user party_

#### Signature

```php
public function getDocumentProductEndUserDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the product end user party

#### Returns

Returns a value of type __static__

### getDocumentProductEndUserRoleCode

#### Summary

_Get the role code of the ProductEndUser trade party._

#### Signature

```php
public function getDocumentProductEndUserRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-548, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentProductEndUserId

#### Summary

_Go to the first ID of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserId

#### Summary

_Go to the next ID of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserId

#### Summary

_Get the ID of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-126, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentProductEndUserGlobalId

#### Summary

_Go to the first ID of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserGlobalId

#### Summary

_Go to the next ID of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserGlobalId

#### Summary

_Get the Global ID of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentProductEndUserTaxRegistration

#### Summary

_Go to the first Tax Registration of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserTaxRegistration

#### Summary

_Go to the next Tax Registration of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserTaxRegistration

#### Summary

_Get the Tax Registration of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentProductEndUserAddress

#### Summary

_Go to the first address of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserAddress

#### Summary

_Go to the next address of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserAddress

#### Summary

_Set the address of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentProductEndUserLegalOrganisation

#### Summary

_Go to the first the legal information of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserLegalOrganisation

#### Summary

_Go to the next the legal information of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserLegalOrganisation

#### Summary

_Get the legal information of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentProductEndUserContact

#### Summary

_Go to the first contact information of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserContact

#### Summary

_Go to the next contact information of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserContact

#### Summary

_Get the contact information of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentProductEndUserCommunication

#### Summary

_Go to the first communication information of the product end-user party_

#### Signature

```php
public function firstDocumentProductEndUserCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentProductEndUserCommunication

#### Summary

_Go to the next communication information of the product end-user party_

#### Signature

```php
public function nextDocumentProductEndUserCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentProductEndUserCommunication

#### Summary

_Get communication information of the product end-user party_

#### Signature

```php
public function getDocumentProductEndUserCommunication(?string $newType, ?string $newUri): static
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

### getDocumentShipToName

#### Summary

_Get the name of the Ship-To party_

#### Signature

```php
public function getDocumentShipToName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-70, From BASIC WL__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentShipToDescription

#### Summary

_Get the description of the ship-to party_

#### Signature

```php
public function getDocumentShipToDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ship-to party

#### Returns

Returns a value of type __static__

### getDocumentShipToRoleCode

#### Summary

_Get the role code of the ShipTo trade party._

#### Signature

```php
public function getDocumentShipToRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-550, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentShipToId

#### Summary

_Go to the first ID of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToId

#### Summary

_Go to the next ID of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToId

#### Summary

_Get the ID of the Ship-To party_

#### Signature

```php
public function getDocumentShipToId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-71, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentShipToGlobalId

#### Summary

_Go to the first ID of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToGlobalId

#### Summary

_Go to the next ID of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToGlobalId

#### Summary

_Get the Global ID of the Ship-To party_

#### Signature

```php
public function getDocumentShipToGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentShipToTaxRegistration

#### Summary

_Go to the first Tax Registration of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToTaxRegistration

#### Summary

_Go to the next Tax Registration of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToTaxRegistration

#### Summary

_Get the Tax Registration of the Ship-To party_

#### Signature

```php
public function getDocumentShipToTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentShipToAddress

#### Summary

_Go to the first address of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToAddress

#### Summary

_Go to the next address of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToAddress

#### Summary

_Set the address of the Ship-To party_

#### Signature

```php
public function getDocumentShipToAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentShipToLegalOrganisation

#### Summary

_Go to the first the legal information of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToLegalOrganisation

#### Summary

_Go to the next the legal information of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToLegalOrganisation

#### Summary

_Get the legal information of the Ship-To party_

#### Signature

```php
public function getDocumentShipToLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentShipToContact

#### Summary

_Go to the first contact information of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToContact

#### Summary

_Go to the next contact information of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToContact

#### Summary

_Get the contact information of the Ship-To party_

#### Signature

```php
public function getDocumentShipToContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentShipToCommunication

#### Summary

_Go to the first communication information of the Ship-To party_

#### Signature

```php
public function firstDocumentShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipToCommunication

#### Summary

_Go to the next communication information of the Ship-To party_

#### Signature

```php
public function nextDocumentShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipToCommunication

#### Summary

_Get communication information of the Ship-To party_

#### Signature

```php
public function getDocumentShipToCommunication(?string $newType, ?string $newUri): static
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

### getDocumentUltimateShipToName

#### Summary

_Get the name of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-164, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentUltimateShipToDescription

#### Summary

_Get the description of the ultimate ship-to party_

#### Signature

```php
public function getDocumentUltimateShipToDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ultimate ship-to party

#### Returns

Returns a value of type __static__

### getDocumentUltimateShipToRoleCode

#### Summary

_Get the role code of the UltimateShipTo trade party._

#### Signature

```php
public function getDocumentUltimateShipToRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-551, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentUltimateShipToId

#### Summary

_Go to the first ID of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToId

#### Summary

_Go to the next ID of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToId

#### Summary

_Get the ID of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-162, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentUltimateShipToGlobalId

#### Summary

_Go to the first ID of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToGlobalId

#### Summary

_Go to the next ID of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToGlobalId

#### Summary

_Get the Global ID of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentUltimateShipToTaxRegistration

#### Summary

_Go to the first Tax Registration of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToTaxRegistration

#### Summary

_Go to the next Tax Registration of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToTaxRegistration

#### Summary

_Get the Tax Registration of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentUltimateShipToAddress

#### Summary

_Go to the first address of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToAddress

#### Summary

_Go to the next address of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToAddress

#### Summary

_Set the address of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentUltimateShipToLegalOrganisation

#### Summary

_Go to the first the legal information of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToLegalOrganisation

#### Summary

_Go to the next the legal information of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToLegalOrganisation

#### Summary

_Get the legal information of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentUltimateShipToContact

#### Summary

_Go to the first contact information of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToContact

#### Summary

_Go to the next contact information of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToContact

#### Summary

_Get the contact information of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentUltimateShipToCommunication

#### Summary

_Go to the first communication information of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentUltimateShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentUltimateShipToCommunication

#### Summary

_Go to the next communication information of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentUltimateShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentUltimateShipToCommunication

#### Summary

_Get communication information of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentUltimateShipToCommunication(?string $newType, ?string $newUri): static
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

### getDocumentShipFromName

#### Summary

_Get the name of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-183, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentShipFromDescription

#### Summary

_Get the description of the ship-from party_

#### Signature

```php
public function getDocumentShipFromDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the ship-from party

#### Returns

Returns a value of type __static__

### getDocumentShipFromRoleCode

#### Summary

_Get the role code of the ShipFrom trade party._

#### Signature

```php
public function getDocumentShipFromRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-552, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentShipFromId

#### Summary

_Go to the first ID of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromId

#### Summary

_Go to the next ID of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromId

#### Summary

_Get the ID of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-181, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentShipFromGlobalId

#### Summary

_Go to the first ID of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromGlobalId

#### Summary

_Go to the next ID of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromGlobalId

#### Summary

_Get the Global ID of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentShipFromTaxRegistration

#### Summary

_Go to the first Tax Registration of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromTaxRegistration

#### Summary

_Go to the next Tax Registration of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromTaxRegistration

#### Summary

_Get the Tax Registration of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentShipFromAddress

#### Summary

_Go to the first address of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromAddress

#### Summary

_Go to the next address of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromAddress

#### Summary

_Set the address of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentShipFromLegalOrganisation

#### Summary

_Go to the first the legal information of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromLegalOrganisation

#### Summary

_Go to the next the legal information of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromLegalOrganisation

#### Summary

_Get the legal information of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentShipFromContact

#### Summary

_Go to the first contact information of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromContact

#### Summary

_Go to the next contact information of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromContact

#### Summary

_Get the contact information of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentShipFromCommunication

#### Summary

_Go to the first communication information of the Ship-From party_

#### Signature

```php
public function firstDocumentShipFromCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentShipFromCommunication

#### Summary

_Go to the next communication information of the Ship-From party_

#### Signature

```php
public function nextDocumentShipFromCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentShipFromCommunication

#### Summary

_Get communication information of the Ship-From party_

#### Signature

```php
public function getDocumentShipFromCommunication(?string $newType, ?string $newUri): static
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

### getDocumentInvoicerName

#### Summary

_Get the name of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-207, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentInvoicerDescription

#### Summary

_Get the description of the invoicer party_

#### Signature

```php
public function getDocumentInvoicerDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the invoicer party

#### Returns

Returns a value of type __static__

### getDocumentInvoicerRoleCode

#### Summary

_Get the role code of the Invoicer trade party._

#### Signature

```php
public function getDocumentInvoicerRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-553, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentInvoicerId

#### Summary

_Go to the first ID of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerId

#### Summary

_Go to the next ID of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerId

#### Summary

_Get the ID of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-205, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentInvoicerGlobalId

#### Summary

_Go to the first ID of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerGlobalId

#### Summary

_Go to the next ID of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerGlobalId

#### Summary

_Get the Global ID of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentInvoicerTaxRegistration

#### Summary

_Go to the first Tax Registration of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerTaxRegistration

#### Summary

_Go to the next Tax Registration of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerTaxRegistration

#### Summary

_Get the Tax Registration of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentInvoicerAddress

#### Summary

_Go to the first address of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerAddress

#### Summary

_Go to the next address of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerAddress

#### Summary

_Set the address of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentInvoicerLegalOrganisation

#### Summary

_Go to the first the legal information of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerLegalOrganisation

#### Summary

_Go to the next the legal information of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerLegalOrganisation

#### Summary

_Get the legal information of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentInvoicerContact

#### Summary

_Go to the first contact information of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerContact

#### Summary

_Go to the next contact information of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerContact

#### Summary

_Get the contact information of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentInvoicerCommunication

#### Summary

_Go to the first communication information of the Invoicer party_

#### Signature

```php
public function firstDocumentInvoicerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoicerCommunication

#### Summary

_Go to the next communication information of the Invoicer party_

#### Signature

```php
public function nextDocumentInvoicerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoicerCommunication

#### Summary

_Get communication information of the Invoicer party_

#### Signature

```php
public function getDocumentInvoicerCommunication(?string $newType, ?string $newUri): static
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

### getDocumentInvoiceeName

#### Summary

_Get the name of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-226, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentInvoiceeDescription

#### Summary

_Get the description of the invoicee party_

#### Signature

```php
public function getDocumentInvoiceeDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the invoicee party

#### Returns

Returns a value of type __static__

### getDocumentInvoiceeRoleCode

#### Summary

_Get the role code of the Invoicee trade party._

#### Signature

```php
public function getDocumentInvoiceeRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-554, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentInvoiceeId

#### Summary

_Go to the first ID of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeId

#### Summary

_Go to the next ID of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeId

#### Summary

_Get the ID of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-224, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentInvoiceeGlobalId

#### Summary

_Go to the first ID of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeGlobalId

#### Summary

_Go to the next ID of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeGlobalId

#### Summary

_Get the Global ID of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentInvoiceeTaxRegistration

#### Summary

_Go to the first Tax Registration of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeTaxRegistration

#### Summary

_Go to the next Tax Registration of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeTaxRegistration

#### Summary

_Get the Tax Registration of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentInvoiceeAddress

#### Summary

_Go to the first address of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeAddress

#### Summary

_Go to the next address of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeAddress

#### Summary

_Set the address of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentInvoiceeLegalOrganisation

#### Summary

_Go to the first the legal information of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeLegalOrganisation

#### Summary

_Go to the next the legal information of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeLegalOrganisation

#### Summary

_Get the legal information of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentInvoiceeContact

#### Summary

_Go to the first contact information of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeContact

#### Summary

_Go to the next contact information of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeContact

#### Summary

_Get the contact information of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentInvoiceeCommunication

#### Summary

_Go to the first communication information of the Invoicee party_

#### Signature

```php
public function firstDocumentInvoiceeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentInvoiceeCommunication

#### Summary

_Go to the next communication information of the Invoicee party_

#### Signature

```php
public function nextDocumentInvoiceeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentInvoiceeCommunication

#### Summary

_Get communication information of the Invoicee party_

#### Signature

```php
public function getDocumentInvoiceeCommunication(?string $newType, ?string $newUri): static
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

### getDocumentPayeeName

#### Summary

_Get the name of the Payee party_

#### Signature

```php
public function getDocumentPayeeName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-59, From BASIC WL__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentPayeeDescription

#### Summary

_Get the description of the payee party_

#### Signature

```php
public function getDocumentPayeeDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the payee party

#### Returns

Returns a value of type __static__

### getDocumentPayeeRoleCode

#### Summary

_Get the role code of the Payee trade party._

#### Signature

```php
public function getDocumentPayeeRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-468, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentPayeeId

#### Summary

_Go to the first ID of the Payee party_

#### Signature

```php
public function firstDocumentPayeeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeId

#### Summary

_Go to the next ID of the Payee party_

#### Signature

```php
public function nextDocumentPayeeId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeId

#### Summary

_Get the ID of the Payee party_

#### Signature

```php
public function getDocumentPayeeId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-60, From BASIC WL__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentPayeeGlobalId

#### Summary

_Go to the first ID of the Payee party_

#### Signature

```php
public function firstDocumentPayeeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeGlobalId

#### Summary

_Go to the next ID of the Payee party_

#### Signature

```php
public function nextDocumentPayeeGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeGlobalId

#### Summary

_Get the Global ID of the Payee party_

#### Signature

```php
public function getDocumentPayeeGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentPayeeTaxRegistration

#### Summary

_Go to the first Tax Registration of the Payee party_

#### Signature

```php
public function firstDocumentPayeeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeTaxRegistration

#### Summary

_Go to the next Tax Registration of the Payee party_

#### Signature

```php
public function nextDocumentPayeeTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeTaxRegistration

#### Summary

_Get the Tax Registration of the Payee party_

#### Signature

```php
public function getDocumentPayeeTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentPayeeAddress

#### Summary

_Go to the first address of the Payee party_

#### Signature

```php
public function firstDocumentPayeeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeAddress

#### Summary

_Go to the next address of the Payee party_

#### Signature

```php
public function nextDocumentPayeeAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeAddress

#### Summary

_Get the address of the Payee party_

#### Signature

```php
public function getDocumentPayeeAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentPayeeLegalOrganisation

#### Summary

_Go to the first the legal information of the Payee party_

#### Signature

```php
public function firstDocumentPayeeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeLegalOrganisation

#### Summary

_Go to the next the legal information of the Payee party_

#### Signature

```php
public function nextDocumentPayeeLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeLegalOrganisation

#### Summary

_Get the legal information of the Payee party_

#### Signature

```php
public function getDocumentPayeeLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentPayeeContact

#### Summary

_Go to the first contact information of the Payee party_

#### Signature

```php
public function firstDocumentPayeeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeContact

#### Summary

_Go to the next contact information of the Payee party_

#### Signature

```php
public function nextDocumentPayeeContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeContact

#### Summary

_Get the contact information of the Payee party_

#### Signature

```php
public function getDocumentPayeeContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentPayeeCommunication

#### Summary

_Go to the first communication information of the Payee party_

#### Signature

```php
public function firstDocumentPayeeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayeeCommunication

#### Summary

_Go to the next communication information of the Payee party_

#### Signature

```php
public function nextDocumentPayeeCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayeeCommunication

#### Summary

_Get communication information of the Payee party_

#### Signature

```php
public function getDocumentPayeeCommunication(?string $newType, ?string $newUri): static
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

### getDocumentPayerName

#### Summary

_Get the name of the Payer party_

#### Signature

```php
public function getDocumentPayerName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-476, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentPayerDescription

#### Summary

_Get the description of the payer party_

#### Signature

```php
public function getDocumentPayerDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the payer party

#### Returns

Returns a value of type __static__

### getDocumentPayerRoleCode

#### Summary

_Get the role code of the Payer trade party._

#### Signature

```php
public function getDocumentPayerRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-483, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentPayerId

#### Summary

_Go to the first ID of the Payer party_

#### Signature

```php
public function firstDocumentPayerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerId

#### Summary

_Go to the next ID of the Payer party_

#### Signature

```php
public function nextDocumentPayerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerId

#### Summary

_Get the ID of the Payer party_

#### Signature

```php
public function getDocumentPayerId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-478, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentPayerGlobalId

#### Summary

_Go to the first ID of the Payer party_

#### Signature

```php
public function firstDocumentPayerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerGlobalId

#### Summary

_Go to the next ID of the Payer party_

#### Signature

```php
public function nextDocumentPayerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerGlobalId

#### Summary

_Get the Global ID of the Payer party_

#### Signature

```php
public function getDocumentPayerGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentPayerTaxRegistration

#### Summary

_Go to the first Tax Registration of the Payer party_

#### Signature

```php
public function firstDocumentPayerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerTaxRegistration

#### Summary

_Go to the next Tax Registration of the Payer party_

#### Signature

```php
public function nextDocumentPayerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerTaxRegistration

#### Summary

_Get the Tax Registration of the Payer party_

#### Signature

```php
public function getDocumentPayerTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentPayerAddress

#### Summary

_Go to the first address of the Payer party_

#### Signature

```php
public function firstDocumentPayerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerAddress

#### Summary

_Go to the next address of the Payer party_

#### Signature

```php
public function nextDocumentPayerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerAddress

#### Summary

_Get the address of the Payer party_

#### Signature

```php
public function getDocumentPayerAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentPayerLegalOrganisation

#### Summary

_Go to the first the legal information of the Payer party_

#### Signature

```php
public function firstDocumentPayerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerLegalOrganisation

#### Summary

_Go to the next the legal information of the Payer party_

#### Signature

```php
public function nextDocumentPayerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerLegalOrganisation

#### Summary

_Get the legal information of the Payer party_

#### Signature

```php
public function getDocumentPayerLegalOrganisation(?string $newType, ?string $newId, ?string $newName): static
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

### firstDocumentPayerContact

#### Summary

_Go to the first contact information of the Payer party_

#### Signature

```php
public function firstDocumentPayerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerContact

#### Summary

_Go to the next contact information of the Payer party_

#### Signature

```php
public function nextDocumentPayerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerContact

#### Summary

_Get the contact information of the Payer party_

#### Signature

```php
public function getDocumentPayerContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentPayerCommunication

#### Summary

_Go to the first communication information of the Payer party_

#### Signature

```php
public function firstDocumentPayerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPayerCommunication

#### Summary

_Go to the next communication information of the Payer party_

#### Signature

```php
public function nextDocumentPayerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPayerCommunication

#### Summary

_Get communication information of the Payer party_

#### Signature

```php
public function getDocumentPayerCommunication(?string $newType, ?string $newUri): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newType | string | :heavy_check_mark: |
| newUri | string | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### firstDocumentPaymentMean

#### Summary

_Go to the first Payment mean_

#### Signature

```php
public function firstDocumentPaymentMean(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentMean

#### Summary

_Go to the next Payment mean_

#### Signature

```php
public function nextDocumentPaymentMean(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentMean

#### Summary

_Get Payment mean_

#### Signature

```php
public function getDocumentPaymentMean(
  ?string $newTypeCode,
  ?string $newName,
  ?string $newFinancialCardId,
  ?string $newFinancialCardHolder,
  ?string $newBuyerIban,
  ?string $newPayeeIban,
  ?string $newPayeeAccountName,
  ?string $newPayeeProprietaryId,
  ?string $newPayeeBic,
  ?string $newPaymentReference,
  ?string $newMandate,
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

### firstDocumentPaymentCreditorReferenceID

#### Summary

_Go to the first Unique bank details of the payee or the seller_

#### Signature

```php
public function firstDocumentPaymentCreditorReferenceID(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentCreditorReferenceID

#### Summary

_Go to the next Unique bank details of the payee or the seller_

#### Signature

```php
public function nextDocumentPaymentCreditorReferenceID(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentCreditorReferenceID

#### Summary

_Get Unique bank details of the payee or the seller_

#### Signature

```php
public function getDocumentPaymentCreditorReferenceID(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-90, From BASIC WL__ Creditor identifier

#### Returns

Returns a value of type __static__

### firstDocumentPaymentReference

#### Summary

_Go to the first link to the invoice issued by the seller_

#### Signature

```php
public function firstDocumentPaymentReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentReference

#### Summary

_Go to the next link to the invoice issued by the seller_

#### Signature

```php
public function nextDocumentPaymentReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentReference

#### Summary

_Get a link to the invoice issued by the seller_

#### Signature

```php
public function getDocumentPaymentReference(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-83, From BASIC WL__ A text value used to link the payment to the invoice issued by the seller

#### Returns

Returns a value of type __static__

### firstDocumentPaymentTerm

#### Summary

_Go to the first payment term_

#### Signature

```php
public function firstDocumentPaymentTerm(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentTerm

#### Summary

_Go to the next payment term_

#### Signature

```php
public function nextDocumentPaymentTerm(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentTerm

#### Summary

_Get payment term_

#### Signature

```php
public function getDocumentPaymentTerm(
  ?string $newDescription,
  ?DateTimeInterface $newDueDate,
  ?string $newMandate,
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

### firstDocumentPaymentDiscountTermsInLastPaymentTerm

#### Summary

_Go to the first payment discount term in latest resolved payment term_

#### Signature

```php
public function firstDocumentPaymentDiscountTermsInLastPaymentTerm(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentDiscountTermsInLastPaymentTerm

#### Summary

_Go to the last payment discount term in latest resolved payment term_

#### Signature

```php
public function nextDocumentPaymentDiscountTermsInLastPaymentTerm(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentDiscountTermsInLastPaymentTerm

#### Summary

_Get payment discount terms in latest resolved payment terms_

#### Signature

```php
public function getDocumentPaymentDiscountTermsInLastPaymentTerm(
  ?float $newBaseAmount,
  ?float $newDiscountAmount,
  ?float $newDiscountPercent,
  ?DateTimeInterface $newBaseDate,
  ?float $newBasePeriod,
  ?string $newBasePeriodUnit,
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

### firstDocumentPaymentPenaltyTermsInLastPaymentTerm

#### Summary

_Go to the first payment penalty term in latest resolved payment term_

#### Signature

```php
public function firstDocumentPaymentPenaltyTermsInLastPaymentTerm(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPaymentPenaltyTermsInLastPaymentTerm

#### Summary

_Go to the last payment penalty term in latest resolved payment term_

#### Signature

```php
public function nextDocumentPaymentPenaltyTermsInLastPaymentTerm(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPaymentPenaltyTermsInLastPaymentTerm

#### Summary

_Get payment penalty terms in latest resolved payment terms_

#### Signature

```php
public function getDocumentPaymentPenaltyTermsInLastPaymentTerm(
  ?float $newBaseAmount,
  ?float $newPenaltyAmount,
  ?float $newPenaltyPercent,
  ?DateTimeInterface $newBaseDate,
  ?float $newBasePeriod,
  ?string $newBasePeriodUnit,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newBaseAmount | float | :heavy_check_mark: | __BT-X-285, From EXTENDED__ Base amount of the payment penalty
| newPenaltyAmount | float | :heavy_check_mark: | __BT-X-287, From EXTENDED__ Amount of the payment penalty
| newPenaltyPercent | float | :heavy_check_mark: | __BT-X-286, From EXTENDED__ Percentage of the payment penalty
| newBaseDate | DateTimeInterface | :heavy_check_mark: | __BT-X-282, From EXTENDED__ Due date reference date
| newBasePeriod | float | :heavy_check_mark: | __BT-X-283, From EXTENDED__ Maturity period (basis)
| newBasePeriodUnit | string | :heavy_check_mark: | __BT-X-284, From EXTENDED__ Maturity period (unit)

#### Returns

Returns a value of type __static__

### firstDocumentTax

#### Summary

_Go to the first Document Tax Breakdown_

#### Signature

```php
public function firstDocumentTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentTax

#### Summary

_Go to the next Document Tax Breakdown_

#### Signature

```php
public function nextDocumentTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentTax

#### Summary

_Get Document Tax Breakdown_

#### Signature

```php
public function getDocumentTax(
  ?string $newTaxCategory,
  ?string $newTaxType,
  ?float $newBasisAmount,
  ?float $newTaxAmount,
  ?float $newTaxPercent,
  ?string $newExemptionReason,
  ?string $newExemptionReasonCode,
  ?DateTimeInterface $newTaxDueDate,
  ?string $newTaxDueCode,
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

### firstDocumentAllowanceCharge

#### Summary

_Go to the first Document Allowance/Charge_

#### Signature

```php
public function firstDocumentAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentAllowanceCharge

#### Summary

_Go to the next Document Allowance/Charge_

#### Signature

```php
public function nextDocumentAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentAllowanceCharge

#### Summary

_Get Document Allowance/Charge_

#### Signature

```php
public function getDocumentAllowanceCharge(
  ?bool $newChargeIndicator,
  ?float $newAllowanceChargeAmount,
  ?float $newAllowanceChargeBaseAmount,
  ?string $newTaxCategory,
  ?string $newTaxType,
  ?float $newTaxPercent,
  ?string $newAllowanceChargeReason,
  ?string $newAllowanceChargeReasonCode,
  ?float $newAllowanceChargePercent,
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
| newTaxCategory | string | :heavy_check_mark: | __BT-95/BT-102, From BASIC WL__ Coded description of the tax category
| newTaxType | string | :heavy_check_mark: | __BT-95-0/BT-102-0, From BASIC WL__ Coded description of the tax type
| newTaxPercent | float | :heavy_check_mark: | __BT-96/BT-103, From BASIC WL__ Tax Rate (Percentage)
| newAllowanceChargeReason | string | :heavy_check_mark: | __BT-98/BT-105, From BASIC WL__ Reason given in text form for the surcharge or discount
| newAllowanceChargeReasonCode | string | :heavy_check_mark: | __BT-97/BT-104, From BASIC WL__ Reason given as a code for the surcharge or discount
| newAllowanceChargePercent | float | :heavy_check_mark: | __BT-94/BT-101, From BASIC WL__ Percentage that may be used, in conjunction with the document level allowance base amount, to calculate the document level allowance or charge amount. To state 20%, use value 20

#### Returns

Returns a value of type __static__

### firstDocumentLogisticServiceCharge

#### Summary

_Go to the first Document Logistic Service Charge_

#### Signature

```php
public function firstDocumentLogisticServiceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentLogisticServiceCharge

#### Summary

_Go to the next Document Logistic Service Charge_

#### Signature

```php
public function nextDocumentLogisticServiceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentLogisticServiceCharge

#### Summary

_Get Document Logistic Service Charge_

#### Signature

```php
public function getDocumentLogisticServiceCharge(
  ?float $newChargeAmount,
  ?string $newDescription,
  ?string $newTaxCategory,
  ?string $newTaxType,
  ?float $newTaxPercent,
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

### getDocumentSummation

#### Summary

_Get the document summation_

#### Signature

```php
public function getDocumentSummation(
  ?float $newNetAmount,
  ?float $newChargeTotalAmount,
  ?float $newDiscountTotalAmount,
  ?float $newTaxBasisAmount,
  ?float $newTaxTotalAmount,
  ?float $newTaxTotalAmount2,
  ?float $newGrossAmount,
  ?float $newDueAmount,
  ?float $newPrepaidAmount,
  ?float $newRoungingAmount,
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

### firstDocumentSpecifiedAdvancePayment

#### Summary

_Go to the first specified advance payment_

#### Signature

```php
public function firstDocumentSpecifiedAdvancePayment(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSpecifiedAdvancePayment

#### Summary

_Go to the next specified advance payment_

#### Signature

```php
public function nextDocumentSpecifiedAdvancePayment(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSpecifiedAdvancePayment

#### Summary

_Get the current specified advance payment_

#### Signature

```php
public function getDocumentSpecifiedAdvancePayment(
  ?float $newPaidAmount,
  ?DateTimeInterface $newFormattedReceivedDateTime,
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

### firstDocumentSpecifiedAdvancePaymentIncludedTradeTax

#### Summary

_Go to the first tax information in the current specified advance payment_

#### Signature

```php
public function firstDocumentSpecifiedAdvancePaymentIncludedTradeTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentSpecifiedAdvancePaymentIncludedTradeTax

#### Summary

_Go to the next tax information in the current specified advance payment_

#### Signature

```php
public function nextDocumentSpecifiedAdvancePaymentIncludedTradeTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentSpecifiedAdvancePaymentIncludedTradeTax

#### Summary

_Get tax information from the current specified advance payment_

#### Signature

```php
public function getDocumentSpecifiedAdvancePaymentIncludedTradeTax(
  ?string $newTaxCategory,
  ?string $newTaxType,
  ?float $newTaxAmount,
  ?float $newTaxPercent,
  ?string $newExemptionReason,
  ?string $newExemptionReasonCode,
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

### getDocumentSpecifiedAdvancePaymentInvoiceSpecifiedReferencedDocument

#### Summary

_Get the invoice reference from the current specified advance payment_

#### Signature

```php
public function getDocumentSpecifiedAdvancePaymentInvoiceSpecifiedReferencedDocument(
  ?string $newReferenceNumber,
  ?DateTimeInterface $newReferenceDate,
  ?string $newTypeCode,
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

### firstDocumentPosition

#### Summary

_Go to the first document position_

#### Signature

```php
public function firstDocumentPosition(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPosition

#### Summary

_Go to the next document position_

#### Signature

```php
public function nextDocumentPosition(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPosition

#### Summary

_Get position general information_

#### Signature

```php
public function getDocumentPosition(
  ?string $newPositionId,
  ?string $newParentPositionId,
  ?string $newLineStatusCode,
  ?string $newLineStatusReasonCode,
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

### firstDocumentPositionNote

#### Summary

_Go to the first text information of the latest position_

#### Signature

```php
public function firstDocumentPositionNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionNote

#### Summary

_Go to the next text information of the latest position_

#### Signature

```php
public function nextDocumentPositionNote(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionNote

#### Summary

_Get text information from latest position_

#### Signature

```php
public function getDocumentPositionNote(
  ?string $newContent,
  ?string $newContentCode,
  ?string $newSubjectCode,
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

### getDocumentPositionProductDetails

#### Summary

_Get product details from latest position_

#### Signature

```php
public function getDocumentPositionProductDetails(
  ?string $newProductId,
  ?string $newProductName,
  ?string $newProductDescription,
  ?string $newProductSellerId,
  ?string $newProductBuyerId,
  ?string $newProductGlobalId,
  ?string $newProductGlobalIdType,
  ?string $newProductIndustryId,
  ?string $newProductModelId,
  ?string $newProductBatchId,
  ?string $newProductBrandName,
  ?string $newProductModelName,
  ?string $newProductOriginTradeCountry,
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

### firstDocumentPositionProductCharacteristic

#### Summary

_Go to the first product characteristics from latest position_

#### Signature

```php
public function firstDocumentPositionProductCharacteristic(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductCharacteristic

#### Summary

_Go to the next product characteristics from latest position_

#### Signature

```php
public function nextDocumentPositionProductCharacteristic(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductCharacteristic

#### Summary

_Get product characteristics from latest position_

#### Signature

```php
public function getDocumentPositionProductCharacteristic(
  ?string $newProductCharacteristicDescription,
  ?string $newProductCharacteristicValue,
  ?string $newProductCharacteristicType,
  ?float $newProductCharacteristicMeasureValue,
  ?string $newProductCharacteristicMeasureUnit,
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

### firstDocumentPositionProductClassification

#### Summary

_Go to the first product classification from latest position_

#### Signature

```php
public function firstDocumentPositionProductClassification(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionProductClassification

#### Summary

_Go to the next product classification from latest position_

#### Signature

```php
public function nextDocumentPositionProductClassification(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionProductClassification

#### Summary

_Get product classification from latest position_

#### Signature

```php
public function getDocumentPositionProductClassification(
  ?string $newProductClassificationCode,
  ?string $newProductClassificationListId,
  ?string $newProductClassificationListVersionId,
  ?string $newProductClassificationCodeClassname,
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

### firstDocumentPositionReferencedProduct

#### Summary

_Go to the first referenced product in latest position_

#### Signature

```php
public function firstDocumentPositionReferencedProduct(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionReferencedProduct

#### Summary

_Go to the next referenced product in latest position_

#### Signature

```php
public function nextDocumentPositionReferencedProduct(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionReferencedProduct

#### Summary

_Get referenced product from latest position_

#### Signature

```php
public function getDocumentPositionReferencedProduct(
  ?string $newProductId,
  ?string $newProductName,
  ?string $newProductDescription,
  ?string $newProductSellerId,
  ?string $newProductBuyerId,
  ?string $newProductGlobalId,
  ?string $newProductGlobalIdType,
  ?string $newProductIndustryId,
  ?float $newProductUnitQuantity,
  ?string $newProductUnitQuantityUnit,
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

### firstDocumentPositionSellerOrderReference

#### Summary

_Go to the first associated seller's order confirmation (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionSellerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionSellerOrderReference

#### Summary

_Go to the next associated seller's order confirmation (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionSellerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionSellerOrderReference

#### Summary

_Get the associated seller's order confirmation (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionSellerOrderReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionBuyerOrderReference

#### Summary

_Go to the first associated buyer's order confirmation (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionBuyerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerOrderReference

#### Summary

_Go to the next associated buyer's order confirmation (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionBuyerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerOrderReference

#### Summary

_Get the associated buyer's order confirmation (line reference)._

#### Signature

```php
public function getDocumentPositionBuyerOrderReference(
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

### firstDocumentPositionQuotationReference

#### Summary

_Go to the first associated quotation (line reference)_

#### Signature

```php
public function firstDocumentPositionQuotationReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionQuotationReference

#### Summary

_Go to the next associated quotation (line reference)_

#### Signature

```php
public function nextDocumentPositionQuotationReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionQuotationReference

#### Summary

_Get the associated quotation (line reference)._

#### Signature

```php
public function getDocumentPositionQuotationReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionContractReference

#### Summary

_Go to the first associated contract (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionContractReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionContractReference

#### Summary

_Go to the next associated contract (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionContractReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionContractReference

#### Summary

_Get the associated contract (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionContractReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionAdditionalReference

#### Summary

_Go to first additional associated document (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionAdditionalReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAdditionalReference

#### Summary

_Go to next additional associated document (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionAdditionalReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAdditionalReference

#### Summary

_Get an additional associated document (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionAdditionalReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
  ?string $newTypeCode,
  ?string $newReferenceTypeCode,
  ?string $newDescription,
  ?horstoeko\invoicesuite\utils\InvoiceSuiteAttachment $newInvoiceSuiteAttachment,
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

### firstDocumentPositionUltimateCustomerOrderReference

#### Summary

_Go to the first an additional ultimate customer order reference (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateCustomerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateCustomerOrderReference

#### Summary

_Go to the next an additional ultimate customer order reference (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateCustomerOrderReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateCustomerOrderReference

#### Summary

_Get an additional ultimate customer order reference (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionUltimateCustomerOrderReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionDespatchAdviceReference

#### Summary

_Go to the first additional despatch advice reference (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionDespatchAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionDespatchAdviceReference

#### Summary

_Go to the next additional despatch advice reference (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionDespatchAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionDespatchAdviceReference

#### Summary

_Get an additional despatch advice reference (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionDespatchAdviceReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionReceivingAdviceReference

#### Summary

_Go to the first additional receiving advice reference (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionReceivingAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionReceivingAdviceReference

#### Summary

_Go to the next additional receiving advice reference (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionReceivingAdviceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionReceivingAdviceReference

#### Summary

_Get an additional receiving advice reference (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionReceivingAdviceReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionDeliveryNoteReference

#### Summary

_Go to the first additional delivery note reference (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionDeliveryNoteReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionDeliveryNoteReference

#### Summary

_Go to the next additional delivery note reference (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionDeliveryNoteReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionDeliveryNoteReference

#### Summary

_Get an additional delivery note reference (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionDeliveryNoteReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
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

### firstDocumentPositionInvoiceReference

#### Summary

_Go to the first additional invoice document (reference to preceding invoice) (line reference) from latest position_

#### Signature

```php
public function firstDocumentPositionInvoiceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionInvoiceReference

#### Summary

_Go to the next additional invoice document (reference to preceding invoice) (line reference) from latest position_

#### Signature

```php
public function nextDocumentPositionInvoiceReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionInvoiceReference

#### Summary

_Get an additional invoice document (reference to preceding invoice) (line reference) from latest position_

#### Signature

```php
public function getDocumentPositionInvoiceReference(
  ?string $newReferenceNumber,
  ?string $newReferenceLineNumber,
  ?DateTimeInterface $newReferenceDate,
  ?string $newTypeCode,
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

### firstDocumentPositionAdditionalObjectReference

#### Summary

_Go to the first additional object reference_

#### Signature

```php
public function firstDocumentPositionAdditionalObjectReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAdditionalObjectReference

#### Summary

_Go to the next additional object reference_

#### Signature

```php
public function nextDocumentPositionAdditionalObjectReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAdditionalObjectReference

#### Summary

_Get an additional object reference_

#### Signature

```php
public function getDocumentPositionAdditionalObjectReference(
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

### firstDcumentPositionGrossPrice

#### Summary

_Returns true if a gross price was specified_

#### Signature

```php
public function firstDcumentPositionGrossPrice(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionGrossPrice

#### Summary

_Get the position's gross price from latest position_

#### Signature

```php
public function getDocumentPositionGrossPrice(
  ?float $newGrossPrice,
  ?float $newGrossPriceBasisQuantity,
  ?string $newGrossPriceBasisQuantityUnit,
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

### firstDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Go to the first discount or charge from the gross price from latest position_

#### Signature

```php
public function firstDocumentPositionGrossPriceAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Go to the next discount or charge from the gross price from latest position_

#### Signature

```php
public function nextDocumentPositionGrossPriceAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionGrossPriceAllowanceCharge

#### Summary

_Get discount or charge from the gross price from latest position_

#### Signature

```php
public function getDocumentPositionGrossPriceAllowanceCharge(
  ?float $newGrossPriceAllowanceChargeAmount,
  ?bool $newIsCharge,
  ?float $newGrossPriceAllowanceChargePercent,
  ?float $newGrossPriceAllowanceChargeBasisAmount,
  ?string $newGrossPriceAllowanceChargeReason,
  ?string $newGrossPriceAllowanceChargeReasonCode,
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

### firstDocumentPositionNetPrice

#### Summary

_Returns true if a net price was specified_

#### Signature

```php
public function firstDocumentPositionNetPrice(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionNetPrice

#### Summary

_Get the position's net price from latest position_

#### Signature

```php
public function getDocumentPositionNetPrice(
  ?float $newNetPrice,
  ?float $newNetPriceBasisQuantity,
  ?string $newNetPriceBasisQuantityUnit,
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

### firstDocumentPositionNetPriceTax

#### Summary

_Go to the first position's net price included tax from latest position_

#### Signature

```php
public function firstDocumentPositionNetPriceTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionNetPriceTax

#### Summary

_Go to the next position's net price included tax from latest position_

#### Signature

```php
public function nextDocumentPositionNetPriceTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionNetPriceTax

#### Summary

_Get the position's net price included tax from latest position_

#### Signature

```php
public function getDocumentPositionNetPriceTax(
  ?string $newTaxCategory,
  ?string $newTaxType,
  ?float $newTaxAmount,
  ?float $newTaxPercent,
  ?string $newExemptionReason,
  ?string $newExemptionReasonCode,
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

### getDocumentPositionQuantities

#### Summary

_Get the position's quantities from latest position_

#### Signature

```php
public function getDocumentPositionQuantities(
  ?float $newQuantity,
  ?string $newQuantityUnit,
  ?float $newChargeFreeQuantity,
  ?string $newChargeFreeQuantityUnit,
  ?float $newPackageQuantity,
  ?string $newPackageQuantityUnit,
  ?float $newPerPackageUnitQuantity,
  ?string $newPerPackageUnitQuantityUnit,
  ?float $newRequestedQuantity,
  ?string $newRequestedQuantityUnit,
  ?float $newAgreedQuantity,
  ?string $newAgreedQuantityUnit,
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

### getDocumentPositionBuyerRequisitionerName

#### Summary

_Get the name of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | the full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentPositionBuyerRequisitionerDescription

#### Summary

_Get the description of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level buyer requisitioner party

#### Returns

Returns a value of type __static__

### getDocumentPositionBuyerRequisitionerRoleCode

#### Summary

_Get the role code of the PositionBuyerRequisitioner trade party._

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | The role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentPositionBuyerRequisitionerId

#### Summary

_Go to the first ID of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerId

#### Summary

_Go to the next ID of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerId

#### Summary

_Get the ID of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentPositionBuyerRequisitionerGlobalId

#### Summary

_Go to the first global ID of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerGlobalId

#### Summary

_Go to the next global ID of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerGlobalId

#### Summary

_Get the Global ID of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerGlobalId(
  ?string $newGlobalId,
  ?string $newGlobalIdType,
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

### firstDocumentPositionBuyerRequisitionerTaxRegistration

#### Summary

_Go to the first Tax Registration of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerTaxRegistration

#### Summary

_Go to the next Tax Registration of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerTaxRegistration

#### Summary

_Get the Tax Registration of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentPositionBuyerRequisitionerAddress

#### Summary

_Go to the first address of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerAddress

#### Summary

_Go to the next address of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerAddress

#### Summary

_Get the address of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentPositionBuyerRequisitionerLegalOrganisation

#### Summary

_Go to the first the legal information of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerLegalOrganisation

#### Summary

_Go to the next the legal information of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerLegalOrganisation

#### Summary

_Get the legal information of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentPositionBuyerRequisitionerContact

#### Summary

_Go to the first contact information of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerContact

#### Summary

_Go to the next contact information of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerContact

#### Summary

_Get the contact information of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentPositionBuyerRequisitionerCommunication

#### Summary

_Go to the first communication information of the position-level buyer requisitioner party_

#### Signature

```php
public function firstDocumentPositionBuyerRequisitionerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBuyerRequisitionerCommunication

#### Summary

_Go to the next communication information of the position-level buyer requisitioner party_

#### Signature

```php
public function nextDocumentPositionBuyerRequisitionerCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBuyerRequisitionerCommunication

#### Summary

_Get communication information of the position-level buyer requisitioner party_

#### Signature

```php
public function getDocumentPositionBuyerRequisitionerCommunication(?string $newType, ?string $newUri): static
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

### getDocumentPositionShipToName

#### Summary

_Get the name of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-50, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentPositionShipToDescription

#### Summary

_Get the description of the position-level ship-to party_

#### Signature

```php
public function getDocumentPositionShipToDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level ship-to party

#### Returns

Returns a value of type __static__

### getDocumentPositionShipToRoleCode

#### Summary

_Get the role code of the PositionShipTo trade party._

#### Signature

```php
public function getDocumentPositionShipToRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-541, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentPositionShipToId

#### Summary

_Go to the first ID of the Ship-To party_

#### Signature

```php
public function firstDocumentPositionShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToId

#### Summary

_Go to the next ID of the Ship-To party_

#### Signature

```php
public function nextDocumentPositionShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToId

#### Summary

_Get the ID of the Ship-To party_

#### Signature

```php
public function getDocumentPositionShipToId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-48, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentPositionShipToGlobalId

#### Summary

_Go to the first ID of the Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToGlobalId

#### Summary

_Go to the next ID of the Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToGlobalId

#### Summary

_Get the Global ID of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentPositionShipToTaxRegistration

#### Summary

_Go to the first Tax Registration of the Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToTaxRegistration

#### Summary

_Go to the next Tax Registration of the Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToTaxRegistration

#### Summary

_Get the Tax Registration of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentPositionShipToAddress

#### Summary

_Go to the first address of the Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToAddress

#### Summary

_Go to the first address of the Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToAddress

#### Summary

_Get the address of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentPositionShipToLegalOrganisation

#### Summary

_Go to the first the legal information of the Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToLegalOrganisation

#### Summary

_Go to the next the legal information of the Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToLegalOrganisation

#### Summary

_Get the legal information of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentPositionShipToContact

#### Summary

_Go to the first contact information of the Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToContact

#### Summary

_Go to the next contact information of the Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToContact

#### Summary

_Get the contact information of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentPositionShipToCommunication

#### Summary

_Go to the first communication information of the Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionShipToCommunication

#### Summary

_Go to the next communication information of the Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionShipToCommunication

#### Summary

_Get the communication information of the Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionShipToCommunication(?string $newType, ?string $newUri): static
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

### getDocumentPositionUltimateShipToName

#### Summary

_Get the name of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToName(?string $newName): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newName | string | :heavy_check_mark: | __BT-X-69, From EXTENDED__ The full formal name under which the party is registered

#### Returns

Returns a value of type __static__

### getDocumentPositionUltimateShipToDescription

#### Summary

_Get the description of the position-level ultimate ship-to party_

#### Signature

```php
public function getDocumentPositionUltimateShipToDescription(?string $newDescription): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDescription | string | :heavy_check_mark: | Additional information about the position-level ultimate ship-to party

#### Returns

Returns a value of type __static__

### getDocumentPositionUltimateShipToRoleCode

#### Summary

_Get the role code of the PositionUltimateShipTo trade party._

#### Signature

```php
public function getDocumentPositionUltimateShipToRoleCode(?string $newRoleCode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newRoleCode | string | :heavy_check_mark: | __BT-X-542, From EXTENDED__ Party role code (UNTDID 3035)

#### Returns

Returns a value of type __static__

### firstDocumentPositionUltimateShipToId

#### Summary

_Go to the first ID of the ultimate Ship-To party_

#### Signature

```php
public function firstDocumentPositionUltimateShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToId

#### Summary

_Go to the next ID of the ultimate Ship-To party_

#### Signature

```php
public function nextDocumentPositionUltimateShipToId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToId

#### Summary

_Get the ID of the ultimate Ship-To party_

#### Signature

```php
public function getDocumentPositionUltimateShipToId(?string $newId): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newId | string | :heavy_check_mark: | __BT-X-67, From EXTENDED__ An identifier of the party. In many systems, identification is key information.

#### Returns

Returns a value of type __static__

### firstDocumentPositionUltimateShipToGlobalId

#### Summary

_Go to the first ID of the ultimate Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToGlobalId

#### Summary

_Go to the next ID of the ultimate Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateShipToGlobalId(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToGlobalId

#### Summary

_Get the Global ID of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToGlobalId(?string $newGlobalId, ?string $newGlobalIdType): static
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

### firstDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Go to the first Tax Registration of the ultimate Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Go to the next Tax Registration of the ultimate Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateShipToTaxRegistration(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToTaxRegistration

#### Summary

_Get the Tax Registration of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToTaxRegistration(
  ?string $newTaxRegistrationType,
  ?string $newTaxRegistrationId,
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

### firstDocumentPositionUltimateShipToAddress

#### Summary

_Go to the first address of the ultimate Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToAddress

#### Summary

_Go to the first address of the ultimate Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateShipToAddress(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToAddress

#### Summary

_Get the address of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToAddress(
  ?string $newAddressLine1,
  ?string $newAddressLine2,
  ?string $newAddressLine3,
  ?string $newPostcode,
  ?string $newCity,
  ?string $newCountryId,
  ?string $newSubDivision,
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

### firstDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Go to the first the legal information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Go to the next the legal information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateShipToLegalOrganisation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToLegalOrganisation

#### Summary

_Get the legal information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToLegalOrganisation(
  ?string $newType,
  ?string $newId,
  ?string $newName,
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

### firstDocumentPositionUltimateShipToContact

#### Summary

_Go to the first contact information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToContact

#### Summary

_Go to the next contact information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateShipToContact(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToContact

#### Summary

_Get the contact information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToContact(
  ?string $newPersonName,
  ?string $newDepartmentName,
  ?string $newPhoneNumber,
  ?string $newFaxNumber,
  ?string $newEmailAddress,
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

### firstDocumentPositionUltimateShipToCommunication

#### Summary

_Go to the first communication information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function firstDocumentPositionUltimateShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionUltimateShipToCommunication

#### Summary

_Go to the next communication information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function nextDocumentPositionUltimateShipToCommunication(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionUltimateShipToCommunication

#### Summary

_Get the communication information of the ultimate Ship-To party from latest position_

#### Signature

```php
public function getDocumentPositionUltimateShipToCommunication(?string $newType, ?string $newUri): static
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

### getDocumentPositionSupplyChainEvent

#### Summary

_Get the date of the delivery from latest position_

#### Signature

```php
public function getDocumentPositionSupplyChainEvent(?DateTimeInterface $newDate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDate | DateTimeInterface | :heavy_check_mark: | __BT-X-85, From EXTENDED__

#### Returns

Returns a value of type __static__

### firstDocumentPositionBillingPeriod

#### Summary

_Go to the first billing period_

#### Signature

```php
public function firstDocumentPositionBillingPeriod(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionBillingPeriod

#### Summary

_Go to the next billing period_

#### Signature

```php
public function nextDocumentPositionBillingPeriod(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionBillingPeriod

#### Summary

_Get the start and/or end date of the billing period from latest position_

#### Signature

```php
public function getDocumentPositionBillingPeriod(
  ?DateTimeInterface $newStartDate,
  ?DateTimeInterface $newEndDate,
  ?string $newDescription,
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

### firstDocumentPositionTax

#### Summary

_Go to the first position's tax information from latest position_

#### Signature

```php
public function firstDocumentPositionTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionTax

#### Summary

_Go to the next position's tax information from latest position_

#### Signature

```php
public function nextDocumentPositionTax(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionTax

#### Summary

_Get the position's tax information from latest position_

#### Signature

```php
public function getDocumentPositionTax(
  ?string $newTaxCategory,
  ?string $newTaxType,
  ?float $newTaxAmount,
  ?float $newTaxPercent,
  ?string $newExemptionReason,
  ?string $newExemptionReasonCode,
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

### firstDocumentPositionAllowanceCharge

#### Summary

_Go to the first Document position Allowance/Charge from latest position_

#### Signature

```php
public function firstDocumentPositionAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionAllowanceCharge

#### Summary

_Go to the next Document position Allowance/Charge from latest position_

#### Signature

```php
public function nextDocumentPositionAllowanceCharge(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionAllowanceCharge

#### Summary

_Get Document position Allowance/Charge from latest position_

#### Signature

```php
public function getDocumentPositionAllowanceCharge(
  ?bool $newChargeIndicator,
  ?float $newAllowanceChargeAmount,
  ?float $newAllowanceChargeBaseAmount,
  ?string $newAllowanceChargeReason,
  ?string $newAllowanceChargeReasonCode,
  ?float $newAllowanceChargePercent,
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

### firstDocumentPositionSummation

#### Summary

_Returns true if a position summation exists_

#### Signature

```php
public function firstDocumentPositionSummation(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionSummation

#### Summary

_Get the document position summation from latest position_

#### Signature

```php
public function getDocumentPositionSummation(
  ?float $newNetAmount,
  ?float $newChargeTotalAmount,
  ?float $newDiscountTotalAmount,
  ?float $newTaxTotalAmount,
  ?float $newGrossAmount,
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

### firstDocumentPositionPostingReference

#### Summary

_Go to the first posting reference from latest position_

#### Signature

```php
public function firstDocumentPositionPostingReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### nextDocumentPositionPostingReference

#### Summary

_Go to the next posting reference from latest position_

#### Signature

```php
public function nextDocumentPositionPostingReference(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getDocumentPositionPostingReference

#### Summary

_Get a position's posting reference from latest position_

#### Signature

```php
public function getDocumentPositionPostingReference(?string $newType, ?string $newAccountId): static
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
