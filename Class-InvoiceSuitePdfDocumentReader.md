## Summary

Class representing the PDF document reader

`InvoiceSuitePdfDocumentReader` implements `JsonSerializable`. `json_encode($pdfReader)` serializes the detected invoice attachment under `invoice` and all other attachments under `additional`. Attachment content is Base64-encoded through `InvoiceSuitePdfExtractorAttachment`.

Example output with shortened Base64 content:

```json
{
  "invoice": {
    "content": "PD94bWwgdmVyc2lvbj0iMS4wIj8+",
    "filename": "factur-x.xml",
    "mimetype": "text/xml"
  },
  "additional": [
    {
      "content": "JVBERi0xLjQK",
      "filename": "delivery-note.pdf",
      "mimetype": "application/pdf"
    }
  ]
}
```

## Methods

### createFromFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create PDF reader by file_

#### Signature

```php
public static function createFromFile(string $fromFile): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromFile | string | :x: |

#### Returns

Returns a value of type __static__

### createFromContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create PDF reader by content_

#### Signature

```php
public static function createFromContent(string $fromContent): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromContent | string | :x: |

#### Returns

Returns a value of type __static__

### getDocumentReader

#### Summary

_Returns the document reader_

#### Signature

```php
public function getDocumentReader(): \InvoiceSuiteDocumentReader
{
}

```

#### Returns

Returns a value of type __\InvoiceSuiteDocumentReader__

### getInvoiceDocumentAttachment

#### Summary

_Get the invoice document attachment_

#### Signature

```php
public function getInvoiceDocumentAttachment(): null|\InvoiceSuitePdfExtractorAttachment
{
}

```

#### Returns

Returns a value of type __null|\InvoiceSuitePdfExtractorAttachment__

### getAdditionalDocumentAttachments

#### Summary

_Get all additional document attachment_

#### Signature

```php
public function getAdditionalDocumentAttachments(): array
{
}

```

#### Returns

Returns a value of type __array<int, \InvoiceSuitePdfExtractorAttachment>__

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
