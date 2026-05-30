## Summary

Class representing an extractor for PDF attachments

`InvoiceSuitePdfExtractor` implements `JsonSerializable`. `json_encode($pdfExtractor)` serializes the extracted attachment list directly. Each attachment contains Base64-encoded `content`, the original `filename`, and the attachment `mimetype`.

Example output with shortened Base64 content:

```json
[
  {
    "content": "PD94bWwgdmVyc2lvbj0iMS4wIj8+",
    "filename": "factur-x.xml",
    "mimetype": "text/xml"
  },
  {
    "content": "JVBERi0xLjQK",
    "filename": "delivery-note.pdf",
    "mimetype": "application/pdf"
  }
]
```

## Methods

### fromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Start getting attached files from a PDF file_

#### Signature

```php
public static function fromFile(string $pdfFilename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfFilename | string | :x: |

#### Returns

Returns a value of type __static__

### fromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Start getting attached files from a PDF content_

#### Signature

```php
public static function fromContent(string $pdfContent): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| pdfContent | string | :x: |

#### Returns

Returns a value of type __static__

### getIterator

#### Summary

_Enable foreach_

#### Signature

```php
public function getIterator(): array
{
}

```

#### Returns

Returns a value of type __\Traversable<int,\InvoiceSuitePdfExtractorAttachment>__

### count

#### Summary

_Enable count_

#### Signature

```php
public function count(): void
{
}

```

### offsetExists

#### Summary

_Check if an attachment exists at index_

#### Signature

```php
public function offsetExists(mixed $offset): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| offset | mixed | :heavy_check_mark: |

#### Returns

Returns a value of type __bool__

### offsetGet

#### Summary

_Get an attachment by index_

#### Signature

```php
public function offsetGet(mixed $offset): null|\InvoiceSuitePdfExtractorAttachment
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| offset | mixed | :heavy_check_mark: |

#### Returns

Returns a value of type __null|\InvoiceSuitePdfExtractorAttachment__

### offsetSet

#### Summary

_Set an attachment at index. Disallow external modification_

#### Signature

```php
public function offsetSet(mixed $offset, mixed $value): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| offset | mixed | :heavy_check_mark: |
| value | mixed | :heavy_check_mark: |

### offsetUnset

#### Summary

_Remove an attachment at index. Disallow external modification_

#### Signature

```php
public function offsetUnset(mixed $offset): void
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| offset | mixed | :heavy_check_mark: |

### toArray

#### Summary

_Get a shallow copy of the attáchments_

#### Signature

```php
public function toArray(): array
{
}

```

#### Returns

Returns a value of type __array<int,\InvoiceSuitePdfExtractorAttachment>__
