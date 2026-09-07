## Summary

Provider definition for CTC-FR EXTENDED (AFNOR XP Z12-012) invoices in UBL syntax. It extends [`InvoiceSuitePeppol30InvoiceProvider`](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuitePeppol30InvoiceProvider) and is selected with the provider unique ID `ctcfrublinvoice`.

The provider fixes BT-24 through its `CustomizationID`. BT-23 is an optional, document-specific billing framework code and therefore has no provider default. It also enables the CTC-FR purchase-order reference date while suppressing the billing-reference document type.

## Methods

### getUniqueId

```php
public function getUniqueId(): string
{
}
```

### getDescription

```php
public function getDescription(): string
{
}
```

### getParameters

```php
public function getParameters(): array
{
}
```

### getSerializerHandlers

```php
public function getSerializerHandlers(): array
{
}
```

### getSerializedContentMatchesScheme

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
{
}
```

### getReaderClassName

```php
public function getReaderClassName(): string
{
}
```

### getBuilderClassName

```php
public function getBuilderClassName(): string
{
}
```
