# Table of Contents

- [Table of Contents](#table-of-contents)
- [Overview](#overview)
- [Summary](#summary)
- [Methods](#methods)

# Overview

This page provides the class and method reference for `InvoiceSuiteFatturaPaProvider`.
It is intended as a compact API reference for the currently documented methods of this class.

## Summary

## Methods

### getUniqueId

#### Summary

_Get the unique identificator for this provider_

#### Signature

```php
public function getUniqueId(): string
{
}

```

#### Returns

Returns a value of type __string__

### getContentType

#### Summary

_Returns the content type of the (invoice) document_

#### Signature

```php
public function getContentType(): \InvoiceSuiteContentType
{
}

```

#### Returns

Returns a value of type __\InvoiceSuiteContentType__

### getDescription

#### Summary

_Get a short description for the provider_

#### Signature

```php
public function getDescription(): string
{
}

```

#### Returns

Returns a value of type __string__

### getParameters

#### Summary

_Get parameters_

#### Signature

```php
public function getParameters(): array
{
}

```

#### Returns

Returns a value of type __array<string,mixed>__

### getSerializerMetadataDirectories

#### Summary

_Get meta data directories_

#### Signature

```php
public function getSerializerMetadataDirectories(): array
{
}

```

#### Returns

Returns a value of type __array<string,string>__

### getSerializerHandlers

#### Summary

_Get custom handlers_

#### Signature

```php
public function getSerializerHandlers(): array
{
}

```

#### Returns

Returns a value of type __array<int,string>__

### getSerializerListeners

#### Summary

_Get custom listeners_

#### Signature

```php
public function getSerializerListeners(): array
{
}

```

#### Returns

Returns a value of type __array<string,\Closure>__

### getSerializerSubscribers

#### Summary

_Get event subscribers_

#### Signature

```php
public function getSerializerSubscribers(): array
{
}

```

#### Returns

Returns a value of type __array<int,string>__

### getSerializerGroups

#### Summary

_Get context groups_

#### Signature

```php
public function getSerializerGroups(): array
{
}

```

#### Returns

Returns a value of type __string[]__

### getSerializedContentMatchesScheme

#### Summary

_Returns true if the content matches the requirements for this format provider, otherwise false_

#### Signature

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| serializedContent | string | :x: |

#### Returns

Returns a value of type __bool__

### getRootClassName

#### Summary

_Returns the classname of the root invoice-object_

#### Signature

```php
public function getRootClassName(): string
{
}

```

#### Returns

Returns a value of type __string__

### getReaderClassName

#### Summary

_Returns the reader classname for this format provider_

#### Signature

```php
public function getReaderClassName(): string
{
}

```

#### Returns

Returns a value of type __string__

### getBuilderClassName

#### Summary

_Returns the builder classname for this format provider_

#### Signature

```php
public function getBuilderClassName(): string
{
}

```

#### Returns

Returns a value of type __string__

### getPdfAllowedAttachmentFilenames

#### Summary

_Returns a list of valid PDF attachment filenames_

#### Signature

```php
public function getPdfAllowedAttachmentFilenames(): array
{
}

```

#### Returns

Returns a value of type __string[]__

### getPdfDefaultAttachmentFilename

#### Summary

_Get the default PDF attachment filename_

#### Signature

```php
public function getPdfDefaultAttachmentFilename(): string
{
}

```

#### Returns

Returns a value of type __string__

### getPdfConstructorClassName

#### Summary

_Returns the PDF constructor classname for this format provider_

#### Signature

```php
public function getPdfConstructorClassName(): string
{
}

```

#### Returns

Returns a value of type __string__

### getValidationXsdFilename

#### Summary

_Returns the full file name (including path) for the XSD schema that matches this provider._

#### Signature

```php
public function getValidationXsdFilename(): string
{
}

```

#### Returns

Returns a value of type __string__
