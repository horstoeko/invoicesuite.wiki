# Table of Contents

- [Overview](#overview)
- [Configuration model](#configuration-model)
- [Available settings](#available-settings)
- [Provider support](#provider-support)
- [Typical usage](#typical-usage)
- [Summary](#summary)

# Overview

InvoiceSuite provides a central configuration class named `InvoiceSuiteSettings`.

This class contains global static settings that influence selected parts of the library, especially number formatting during XML serialization and the cache directory used for the internal JMS serializer.

One important detail must always be kept in mind: `InvoiceSuiteSettings` is not used in exactly the same way by every provider. Some providers actively use the formatting-related settings, some use only parts of them, and some do not use them for decimal serialization at all.

# Configuration model

The central configuration class is:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
```

`InvoiceSuiteSettings` is static. The settings do not belong to a reader, builder, provider, or document instance. They belong to the current PHP process.

That means:

- a changed setting affects later document operations in the same process
- the configuration is usually done once during application bootstrap
- the settings should be understood as shared runtime configuration, not as per-document options

In practice, this makes `InvoiceSuiteSettings` a small but important infrastructure class. It is best used early in the application lifecycle, for example in a bootstrap file, a framework service provider, a CLI entry point, or a test setup.

# Available settings

The class provides a focused set of settings rather than a huge configuration surface.

For numeric formatting, InvoiceSuite supports global precision settings for common categories:

- `setAmountDecimals(int $decimals)`
- `setQuantityDecimals(int $decimals)`
- `setPercentDecimals(int $decimals)`
- `setMeasureDecimals(int $decimals)`

It also supports control over decimal and thousands separators:

- `setDecimalSeparator(string $separator)`
- `setThousandsSeparator(string $separator)`

For special XML nodes that require a different precision, `InvoiceSuiteSettings` supports path-based overrides:

- `setSpecialDecimalPlacesMaps(array $maps)`
- `addSpecialDecimalPlacesMap(string $nodePath, int $decimals)`
- `getSpecialDecimalPlacesMap(string $nodePath, int $defaultDecimalPlaces)`

Because unit prices are a frequent special case, the class also provides a convenience helper:

```php
InvoiceSuiteSettings::setUnitAmountDecimals(int $decimals);
```

That helper registers special decimal mappings for common unit price paths in supported CII and UBL structures.

In addition, the serializer cache directory can be configured globally:

- `setSerializerCacheDirectory(string $directory)`
- `getSerializerCacheDirectory()`
- `hasSerializerCacheDirectory()`

Finally, the class exposes package path helpers such as `getRootDirectory()` and `getSourceDirectory()`. These are utility methods rather than behavioral configuration settings, but they are still part of the public API.

# Provider support

This is the most important part of the configuration story.

The serializer cache directory is broadly relevant because the abstract readers and builders initialize the internal JMS serializer through the same setup path. In other words, cache-directory configuration is generally applicable across provider families.

The numeric formatting settings are more specific. They only take effect where the underlying serializer handlers consult `InvoiceSuiteSettings`.

In the current codebase, the numeric formatting settings are used by the serializer handlers in these provider families:

- ZUGFeRD / Factur-X
- Peppol BIS Billing 3.0
- XRechnung, because the current XRechnung providers reuse the ZUGFeRD or Peppol serializer handler paths

This means settings such as `setAmountDecimals(...)`, `setQuantityDecimals(...)`, `setPercentDecimals(...)`, `setMeasureDecimals(...)`, separator settings, and special decimal path maps are effective for those families.

FatturaPA is different. It uses its own dedicated serializer handler and does not consult the numeric formatting options from `InvoiceSuiteSettings` for decimal serialization in the same way. Because of that, the formatting-related settings should not be assumed to automatically affect FatturaPA output.

That is the key limitation to remember: `InvoiceSuiteSettings` is a shared configuration entry point for supported serializer features, not a universal formatting layer that every provider interprets identically.

# Typical usage

A common initialization block looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setQuantityDecimals(4);
InvoiceSuiteSettings::setPercentDecimals(2);
InvoiceSuiteSettings::setMeasureDecimals(3);
InvoiceSuiteSettings::setUnitAmountDecimals(6);
InvoiceSuiteSettings::setDecimalSeparator('.');
InvoiceSuiteSettings::setThousandsSeparator('');
InvoiceSuiteSettings::setSerializerCacheDirectory(__DIR__ . '/cache/jms');
```

This setup is usually done once before creating or reading documents.

If you only want to increase precision for unit prices while leaving general amount precision unchanged, a smaller configuration is often enough:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setUnitAmountDecimals(6);
```

The practical recommendation is simple: use `InvoiceSuiteSettings` deliberately and early, and be aware of the provider-specific behavior. If you rely on formatting output for a specific provider family, validate the generated XML with that family in mind.

# Summary

`InvoiceSuiteSettings` is the central runtime configuration class of InvoiceSuite.

It is global, static, and intentionally small. It mainly controls numeric serialization details and the JMS serializer cache directory. Those settings are very useful, but they are not interpreted uniformly by every provider.

For ZUGFeRD / Factur-X, Peppol, and the current XRechnung providers, the numeric formatting settings are part of normal document generation. For FatturaPA, they are not. Keeping that distinction in mind is the key to using configuration correctly.
