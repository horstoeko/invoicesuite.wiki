# Configuration

<!-- omit in toc -->
## Table of contents

- [Configuration](#configuration)
  - [Overview](#overview)
  - [The configuration class](#the-configuration-class)
  - [Important characteristics](#important-characteristics)
    - [1. Settings are global](#1-settings-are-global)
    - [2. Settings are feature-specific](#2-settings-are-feature-specific)
    - [3. Settings are provider-dependent](#3-settings-are-provider-dependent)
  - [What can be configured](#what-can-be-configured)
  - [1. Decimal precision for common numeric categories](#1-decimal-precision-for-common-numeric-categories)
  - [2. Decimal and thousands separators](#2-decimal-and-thousands-separators)
  - [3. Special decimal places for specific XML node paths](#3-special-decimal-places-for-specific-xml-node-paths)
  - [4. Unit price precision helper](#4-unit-price-precision-helper)
  - [5. Serializer cache directory](#5-serializer-cache-directory)
  - [6. Package path helpers](#6-package-path-helpers)
  - [Static and global behavior](#static-and-global-behavior)
  - [How settings are applied internally](#how-settings-are-applied-internally)
    - [XML number formatting](#xml-number-formatting)
    - [JMS serializer cache initialization](#jms-serializer-cache-initialization)
  - [Provider support and limitations](#provider-support-and-limitations)
  - [Providers that use the numeric formatting settings](#providers-that-use-the-numeric-formatting-settings)
    - [ZUGFeRD / Factur-X](#zugferd--factur-x)
    - [Peppol BIS Billing 3.0](#peppol-bis-billing-30)
    - [XRechnung](#xrechnung)
  - [Providers that do not use the numeric formatting settings in the same way](#providers-that-do-not-use-the-numeric-formatting-settings-in-the-same-way)
    - [FatturaPA](#fatturapa)
  - [Serializer cache directory support](#serializer-cache-directory-support)
  - [Typical usage patterns](#typical-usage-patterns)
  - [Example: configure precision globally](#example-configure-precision-globally)
  - [Example: configure higher precision for unit prices](#example-configure-higher-precision-for-unit-prices)
  - [Example: configure a serializer cache directory](#example-configure-a-serializer-cache-directory)
  - [What `InvoiceSuiteSettings` does not do](#what-invoicesuitesettings-does-not-do)
  - [Recommendations](#recommendations)
  - [Summary](#summary)

## Overview

InvoiceSuite provides a central configuration class named `InvoiceSuiteSettings`.

This class contains **global, static settings** that influence selected parts of the library, especially XML serialization behavior and the configuration of the internal JMS serializer.

However, these settings are **not applied uniformly to every format provider**. This is an important architectural detail:

- some providers actively use `InvoiceSuiteSettings`
- some providers only use parts of it
- some providers do not use the formatting-related settings at all

Because of that, `InvoiceSuiteSettings` should be understood as a **shared configuration entry point for supported serializer features**, not as a universal configuration layer that automatically affects every format in the same way.

## The configuration class

The central configuration class is:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
```

`InvoiceSuiteSettings` exposes static getter and setter methods for a small set of global configuration values.

At the moment, the class provides settings for:

- amount decimals
- quantity decimals
- percent decimals
- measure decimals
- decimal separator
- thousands separator
- special decimal place mappings per XML node path
- a convenience helper for unit amount precision
- the cache directory used by the internal JMS serializer

## Important characteristics

There are three properties that are especially important to understand.

### 1. Settings are global

All settings are stored statically. They do not belong to a specific builder, reader, provider, or document instance.

This means:

- changing a setting affects the current PHP process globally
- the setting is shared across subsequent document operations
- the setting is not isolated per provider instance

### 2. Settings are feature-specific

`InvoiceSuiteSettings` does not control the whole library. It only affects the areas where the implementation explicitly reads from it.

### 3. Settings are provider-dependent

Not every provider uses every setting. In particular, the numeric formatting settings are only effective for providers whose serializer handlers consult `InvoiceSuiteSettings`.

## What can be configured

## 1. Decimal precision for common numeric categories

The class supports four global precision settings:

- `setAmountDecimals(int $decimals)`
- `setQuantityDecimals(int $decimals)`
- `setPercentDecimals(int $decimals)`
- `setMeasureDecimals(int $decimals)`

These values are used by supported serializer handlers to format numbers when XML content is generated.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setQuantityDecimals(4);
InvoiceSuiteSettings::setPercentDecimals(2);
InvoiceSuiteSettings::setMeasureDecimals(3);
```

## 2. Decimal and thousands separators

The class also allows controlling the characters used during number formatting:

- `setDecimalSeparator(string $separator)`
- `setThousandsSeparator(string $separator)`

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setDecimalSeparator('.');
InvoiceSuiteSettings::setThousandsSeparator('');
```

In practice, XML invoice formats usually expect machine-readable numeric values, so the safest default is typically:

- decimal separator: `.`
- thousands separator: empty string

## 3. Special decimal places for specific XML node paths

Some formats require or benefit from a different precision for specific XML elements.

For this purpose, `InvoiceSuiteSettings` supports path-based overrides:

- `setSpecialDecimalPlacesMaps(array $maps)`
- `addSpecialDecimalPlacesMap(string $nodePath, int $decimals)`
- `getSpecialDecimalPlacesMap(string $nodePath, int $defaultDecimalPlaces)`

These mappings are resolved by XML node path, allowing very specific numeric formatting rules.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::addSpecialDecimalPlacesMap(
    '/Invoice/cac:InvoiceLine/cac:Price/cbc:PriceAmount',
    6
);
```

This is especially useful for unit prices or other values where the general amount precision would be too low.

## 4. Unit price precision helper

Because unit prices are a common special case, `InvoiceSuiteSettings` provides a convenience method:

```php
InvoiceSuiteSettings::setUnitAmountDecimals(int $decimals);
```

This method registers special decimal mappings for well-known unit price node paths, including CII and UBL-based invoice structures.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setUnitAmountDecimals(6);
```

This is usually preferable to manually configuring the most common price paths one by one.

## 5. Serializer cache directory

InvoiceSuite builds its internal JMS serializer in the abstract reader and builder classes.

The serializer cache directory can be configured globally via:

- `setSerializerCacheDirectory(string $directory)`
- `getSerializerCacheDirectory()`
- `hasSerializerCacheDirectory()`

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setSerializerCacheDirectory(__DIR__ . '/cache/jms');
```

If no cache directory is configured explicitly, InvoiceSuite falls back to its internal default cache directory.

## 6. Package path helpers

The class also exposes helper methods:

- `getRootDirectory()`
- `getSourceDirectory()`

These are utility methods rather than behavioral configuration settings, but they are still part of the class API.

## Static and global behavior

Because `InvoiceSuiteSettings` is static, configuration is usually done once during application bootstrap.

Typical examples are:

- a framework service provider
- a bootstrap file
- a CLI entry point before document processing starts
- a test setup method

A typical initialization block might look like this:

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

In long-running processes, you should keep in mind that changing these values later will affect later operations in the same process as well.

## How settings are applied internally

There are two main application paths.

### XML number formatting

Supported serializer handlers read from `InvoiceSuiteSettings` when formatting numeric values during XML serialization.

This means the settings mainly influence **document generation / serialization output**, for example when calling:

```php
$builder->getContent();
```

### JMS serializer cache initialization

The serializer cache directory is applied when InvoiceSuite initializes the internal JMS serializer in the abstract reader and builder classes.

This affects serializer creation for reader and builder instances across formats.

## Provider support and limitations

This is the most important section for understanding configuration behavior correctly.

## Providers that use the numeric formatting settings

The numeric formatting settings from `InvoiceSuiteSettings` are used by serializer handlers in these provider families:

### ZUGFeRD / Factur-X

The ZUGFeRD / Factur-X serializer handler reads:

- amount decimals
- quantity decimals
- percent decimals
- measure decimals
- decimal separator
- thousands separator
- special decimal path mappings

### Peppol BIS Billing 3.0

The Peppol serializer handlers also read the same numeric formatting settings.

### XRechnung

The current XRechnung serializer handlers inherit from the ZUGFeRD or Peppol serializer handlers:

- XRechnung CII uses the ZUGFeRD/Factur-X serializer handler path
- XRechnung UBL Invoice uses the Peppol invoice serializer handler path
- XRechnung UBL Credit Note uses the Peppol credit note serializer handler path

As a result, the numeric formatting settings are also effective for these XRechnung providers.

## Providers that do not use the numeric formatting settings in the same way

### FatturaPA

FatturaPA uses its own dedicated serializer handler.

That handler has its own formatting logic and does **not** read the numeric formatting options from `InvoiceSuiteSettings` for decimal serialization in the same way as ZUGFeRD / Peppol / XRechnung do.

This means that changing settings such as:

- `setAmountDecimals(...)`
- `setQuantityDecimals(...)`
- `setDecimalSeparator(...)`
- `setThousandsSeparator(...)`
- special decimal path maps

should **not** be assumed to automatically affect FatturaPA output.

This is the key limitation to keep in mind: **`InvoiceSuiteSettings` is not a universal formatting layer across all providers.**

## Serializer cache directory support

The serializer cache directory is broader in scope.

Both abstract format readers and abstract format builders initialize the internal JMS serializer through the same serializer setup path. As a result, the configured serializer cache directory is generally relevant across provider families when readers or builders are instantiated.

## Typical usage patterns

## Example: configure precision globally

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setQuantityDecimals(4);
InvoiceSuiteSettings::setPercentDecimals(2);
InvoiceSuiteSettings::setMeasureDecimals(3);
InvoiceSuiteSettings::setDecimalSeparator('.');
InvoiceSuiteSettings::setThousandsSeparator('');

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
```

## Example: configure higher precision for unit prices

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setUnitAmountDecimals(6);

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
```

This keeps regular monetary totals at two decimals while allowing more precision for price-per-unit nodes.

## Example: configure a serializer cache directory

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

InvoiceSuiteSettings::setSerializerCacheDirectory(__DIR__ . '/cache/jms');

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);
```

For predictable behavior, it is recommended to configure the cache directory before creating readers or builders.

## What `InvoiceSuiteSettings` does not do

`InvoiceSuiteSettings` does not:

- select a provider
- change the architecture of a provider
- replace provider-specific business rules
- redefine XSD or KoSIT validation rules
- guarantee identical formatting behavior across all providers
- act as a per-document configuration object

It is a **global helper for selected serializer and formatting concerns**, not a full provider configuration API.

## Recommendations

- Configure `InvoiceSuiteSettings` early during application startup.
- Treat all settings as process-global state.
- Use `setUnitAmountDecimals(...)` when unit prices need more precision than regular amounts.
- Use explicit path mappings only when you need a very specific XML node override.
- Do not assume that every provider honors every numeric setting.
- If provider-specific behavior matters, test the generated output for the concrete provider you are using.

## Summary

`InvoiceSuiteSettings` is InvoiceSuite's central global configuration class for selected serializer-related features.

It is especially useful for:

- numeric precision
- decimal formatting
- unit price precision
- serializer cache configuration

At the same time, it is important to understand its limits:

- it is static and global
- it is not provider-neutral in every detail
- numeric formatting support depends on the serializer handler of the concrete provider

In the current architecture, this means:

- ZUGFeRD / Factur-X use it
- Peppol uses it
- XRechnung uses it through inherited serializer handlers
- FatturaPA should not be assumed to use it for numeric formatting in the same way

So the safest mental model is:

**`InvoiceSuiteSettings` provides shared configuration hooks where a provider implementation explicitly supports them.**
