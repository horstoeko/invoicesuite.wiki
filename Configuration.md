<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Configuration model](#configuration-model)
  - [The role of `InvoiceSuiteSettings`](#the-role-of-invoicesuitesettings)
  - [Default values](#default-values)
  - [Why provider support matters](#why-provider-support-matters)
- [Available settings](#available-settings)
  - [Numeric precision settings](#numeric-precision-settings)
  - [Decimal and thousands separators](#decimal-and-thousands-separators)
  - [Special decimal-place mappings](#special-decimal-place-mappings)
  - [The unit-price helper](#the-unit-price-helper)
  - [Cache root directory](#cache-root-directory)
  - [Serializer cache directory](#serializer-cache-directory)
  - [Class finder cache directory](#class-finder-cache-directory)
  - [Provider discovery namespaces](#provider-discovery-namespaces)
  - [PDF parser configuration](#pdf-parser-configuration)
  - [Package path helpers](#package-path-helpers)
- [How the settings are used internally](#how-the-settings-are-used-internally)
- [Provider support and limitations](#provider-support-and-limitations)
- [Practical usage patterns](#practical-usage-patterns)
  - [Bootstrap configuration example](#bootstrap-configuration-example)
  - [Precision example for generated invoice content](#precision-example-for-generated-invoice-content)
  - [Example for unit prices with more decimals](#example-for-unit-prices-with-more-decimals)
  - [Example for serializer cache configuration](#example-for-serializer-cache-configuration)
- [What `InvoiceSuiteSettings` does not do](#what-invoicesuitesettings-does-not-do)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite exposes a central configuration class named `InvoiceSuiteSettings`.

This class provides **global, static settings** for numeric formatting, cache directories, discovery namespaces and optional PDF parser configuration.

Numeric formatting support depends on the active provider and its serializer handlers. The shared reader and builder infrastructure uses the cache-directory and discovery settings across provider families.

# Configuration model

## The role of `InvoiceSuiteSettings`

The central class is:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
```

`InvoiceSuiteSettings` stores its values statically. That means the settings belong to the current PHP process, not to a single builder instance, reader instance, provider instance, or invoice document.

This has a few practical consequences:

- changing a setting affects later operations in the same process
- settings are usually configured once during bootstrap
- settings are shared across later readers and builders
- there is no provider-local settings object

## Default values

Out of the box, the class defines these defaults:

- amount decimals: `2`
- quantity decimals: `2`
- percent decimals: `2`
- measure decimals: `2`
- decimal separator: `.`
- thousands separator: empty string
- special decimal-place maps: empty array
- cache root directory: empty string
- serializer cache directory: empty string
- class finder cache directory: empty string
- discovery namespaces: `['horstoeko\invoicesuite']`
- PDF parser configuration: `null`

Those defaults are deliberately conservative and are suitable for many structured invoice generation scenarios.

## Why provider support matters

The presence of a setting method does not automatically mean that every provider uses it.

For example, the numeric precision and separator settings only matter if the serializer handler of the active format actually reads from `InvoiceSuiteSettings`. This is true for some provider families and not true in the same way for others.

That is why configuration should always be understood in two layers:

1. what the configuration class offers
2. where the active provider actually consumes those settings

# Available settings

## Numeric precision settings

`InvoiceSuiteSettings` provides four basic precision categories:

- `getAmountDecimals()` / `setAmountDecimals(int $decimals)`
- `getQuantityDecimals()` / `setQuantityDecimals(int $decimals)`
- `getPercentDecimals()` / `setPercentDecimals(int $decimals)`
- `getMeasureDecimals()` / `setMeasureDecimals(int $decimals)`

These methods are used to control the decimal precision for different kinds of numeric values when supported providers serialize structured invoice content.

A typical setup looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setQuantityDecimals(4);
InvoiceSuiteSettings::setPercentDecimals(2);
InvoiceSuiteSettings::setMeasureDecimals(3);
```

In practice, these categories usually mean:

- **amount decimals** for monetary amounts such as line totals and invoice totals
- **quantity decimals** for invoiced quantities
- **percent decimals** for tax rates or discount percentages
- **measure decimals** for additional measurable values where separate control is helpful

The corresponding getter methods are useful when you want to inspect or reuse the current configuration in your own bootstrap or helper code:

```php
$currentAmountPrecision = InvoiceSuiteSettings::getAmountDecimals();
$currentQuantityPrecision = InvoiceSuiteSettings::getQuantityDecimals();
```

## Decimal and thousands separators

The class also exposes:

- `getDecimalSeparator()` / `setDecimalSeparator(string $separator)`
- `getThousandsSeparator()` / `setThousandsSeparator(string $separator)`

These methods control how numeric values are rendered into strings by supported serializer handlers.

Typical configuration:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setDecimalSeparator('.');
InvoiceSuiteSettings::setThousandsSeparator('');
```

For machine-readable invoice content, this is usually the safest choice:

- decimal separator: `.`
- thousands separator: empty string

That avoids localized formatting such as `1.234,56`, which would be inappropriate in numeric fields of structured invoice documents.

## Special decimal-place mappings

Some serialized fields need a different precision than the general amount precision. For XML-based providers, these mappings are usually expressed as node paths. For JSON-based custom providers, the exact meaning depends on the serializer setup used by that provider. This is why `InvoiceSuiteSettings` supports path-specific mappings:

- `getSpecialDecimalPlacesMaps()`
- `getSpecialDecimalPlacesMap(string $nodePath, int $defaultDecimalPlaces)`
- `setSpecialDecimalPlacesMaps(array $maps)`
- `addSpecialDecimalPlacesMap(string $nodePath, int $decimals)`

This allows you to say: for one specific serialized node or path, use a different precision than the default.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::addSpecialDecimalPlacesMap(
    '/Invoice/cac:InvoiceLine/cac:Price/cbc:PriceAmount',
    6
);
```

This is especially useful for values such as unit prices where two decimals may not be enough.

A full reset can also be useful in tests or in controlled bootstrap code:

```php
InvoiceSuiteSettings::setSpecialDecimalPlacesMaps([
    '/Invoice/cac:InvoiceLine/cac:Price/cbc:PriceAmount' => 6,
]);
```

`getSpecialDecimalPlacesMap()` is a read helper that returns the matching precision for a path or falls back to the default you pass in.

## The unit-price helper

A very practical convenience method is:

- `setUnitAmountDecimals(int $decimals)`

This helper registers CII gross- and net-price `ChargeAmount` paths and UBL Invoice `PriceAmount` paths. The current implementation does not register CreditNote price paths or `AllowanceCharge/Amount` and `AllowanceCharge/BaseAmount`. Add those paths explicitly with `addSpecialDecimalPlacesMap()` when they need a different precision. Keep the serialized net price, gross price and price discount consistent.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setUnitAmountDecimals(6);
```

This means you can keep normal monetary totals at two decimals while allowing line-level unit prices to use six decimals.

That is often exactly what you want for invoices with:

- very small unit prices
- large quantities
- price calculation scenarios where rounding too early would be problematic

## Cache root directory

The common root directory for InvoiceSuite caches is controlled through:

- `setCacheRootDirectory(string $cacheRootDirectory)`
- `getCacheRootDirectory()`
- `hasCacheRootDirectory()`

Use this setting to relocate both the JMS serializer cache and the class finder cache without configuring each directory separately:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setCacheRootDirectory(__DIR__ . '/var/cache/invoicesuite');
```

The default cache root is `<system temporary directory>/invoicesuite/cache`. The two cache directories are resolved independently:

| Cache | Default directory | Directory with a custom cache root | Explicit override |
|:--|:--|:--|:--|
| JMS serializer | `<system temporary directory>/invoicesuite/cache/jms` | `<cache root>/jms` | `setSerializerCacheDirectory()` |
| Class finder | `<system temporary directory>/invoicesuite/cache/classfinder` | `<cache root>/classfinder` | `setClassFinderCacheDirectory()` |

An explicit cache-specific directory takes precedence over the common root. It is used directly, without appending `jms` or `classfinder`. Changing the common root does not replace an existing explicit override.

All three settings default to an empty string. Their getters return the configured values, not the resolved paths. Their `has...()` methods indicate whether a non-empty, non-whitespace value is configured; they do not check whether the directory exists or is writable. Pass an empty string to the corresponding setter to restore its fallback behavior. An empty value does not disable caching.

The same resolution rules apply when InvoiceSuite runs from a PHAR. Configure the directories during application bootstrap, before creating readers, builders or composite validators. Choose directories that the PHP process can create if necessary and read and write afterwards. Changing the settings does not move or delete existing cache files.

Applications using the legacy `horstoeko\zugferd` namespace can configure all three cache directories through `ZugferdSettings` using the same setter, getter and `has...()` methods. Both settings classes share the same underlying values and follow the same resolution rules. See [Configuration and settings in the legacy support guide](https://github.com/horstoeko/invoicesuite/wiki/Legacy-support#configuration-and-settings) for examples.

## Serializer cache directory

The serializer cache configuration is controlled through:

- `setSerializerCacheDirectory(string $serializerCacheDirectory)`
- `getSerializerCacheDirectory()`
- `hasSerializerCacheDirectory()`

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setSerializerCacheDirectory(__DIR__ . '/cache/jms');
```

This setting affects the internal JMS serializer that InvoiceSuite builds in the abstract reader and builder classes.

The settings getter is useful if your application wants to inspect the explicit override:

```php
if (InvoiceSuiteSettings::hasSerializerCacheDirectory()) {
    $serializerCacheDirectory = InvoiceSuiteSettings::getSerializerCacheDirectory();
}
```

Without an explicit override, the serializer cache uses the `jms` subdirectory of the resolved cache root. The serializer setting does not change the class finder cache directory. Configure it before creating readers or builders, because the directory is applied when their serializer is initialized.

To inspect the effective directory, including any fallback, use:

```php
use horstoeko\invoicesuite\utils\InvoiceSuiteCacheUtils;

$serializerCacheDirectory = InvoiceSuiteCacheUtils::getSerializerCacheDirectory();
```

## Class finder cache directory

The class finder cache configuration is controlled through:

- `setClassFinderCacheDirectory(string $classFinderCacheDirectory)`
- `getClassFinderCacheDirectory()`
- `hasClassFinderCacheDirectory()`

This setting controls the file-based cache used by `InvoiceSuiteClassFinder` for class discovery, including document format providers and composite validators. It does not configure the JMS serializer cache.

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setClassFinderCacheDirectory(__DIR__ . '/cache/classfinder');
```

Without an explicit override, the class finder cache uses the `classfinder` subdirectory of the resolved cache root. To inspect the effective directory, use:

```php
use horstoeko\invoicesuite\utils\InvoiceSuiteCacheUtils;

$classFinderCacheDirectory = InvoiceSuiteCacheUtils::getClassFinderCacheDirectory();
```

The class finder also caches subclass lookups in memory. Changing the cache directory does not reset those results. Configure the directory before discovery starts. `InvoiceSuiteClassFinder::clearCache()` removes readable `*.cache` files from the currently resolved class finder cache directory; it does not clear the JMS serializer cache or the in-memory results. `InvoiceSuiteClassFinder::factory()->init()` resets the in-memory lookup results and reloads the Composer class map.

The console cache commands use the class finder cache directory resolved in their own PHP process. See [Console commands](https://github.com/horstoeko/invoicesuite/wiki/Console-commands#invoicesuite-settings-options) for the distinction between PHP settings and CLI options.

## Provider discovery namespaces

`getDiscoveryNamespaces()` returns the configured namespace prefixes. By default, discovery is restricted to `horstoeko\invoicesuite`, which keeps unrelated application and dependency classes out of the scan.

The same setting controls format provider discovery and validator discovery in `InvoiceSuiteCompositeDocumentValidator`. Applications with external providers or validators must include their namespaces explicitly. Configure this before creating readers, builders or composite validators.

To add one namespace without replacing the configured list:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::addDiscoveryNamespace('MyCompany\InvoiceSuiteExtensions');
```

For several namespace prefixes, use the array variant:

```php
InvoiceSuiteSettings::addDiscoveryNamespaces([
    'MyCompany\InvoiceProviders',
    'MyCompany\InvoiceValidators',
]);
```

`addDiscoveryNamespace(?string $discoveryNamespace)` ignores `null` and empty strings. `addDiscoveryNamespaces(array $discoveryNamespaces)` accepts an array of strings or `null` values and applies the same check to each entry. Passing `[]` to `addDiscoveryNamespaces()` leaves the list unchanged. Both methods preserve the current namespace list and return `void`.

To replace the entire list instead, use `setDiscoveryNamespaces(array $discoveryNamespaces)`:

```php
InvoiceSuiteSettings::setDiscoveryNamespaces([
    'horstoeko\invoicesuite',
    'MyCompany\InvoiceSuiteExtensions',
]);
```

The setter replaces the list. Keep `horstoeko\invoicesuite` when built-in providers and validators should remain available. Custom classes must also be present in Composer's class map; an explicit `autoload.classmap` entry ensures this without requiring an optimized autoloader.

To restore the built-in discovery namespace, use:

```php
InvoiceSuiteSettings::setDefaultDiscoveryNamespaces();
```

This resets the list to `['horstoeko\invoicesuite']`. It is different from `setDiscoveryNamespaces([])`, which explicitly disables namespace filtering. Unrestricted discovery can autoload unrelated classes with missing optional dependencies. Adding a non-empty namespace after `setDiscoveryNamespaces([])` enables filtering for the added namespace prefixes.

Namespace filters apply to subsequent discovery calls. Already-created readers and builders keep their registered providers; call `init()` on an existing composite validator to refresh its registered validator list. Namespace-specific cache entries are selected automatically.

## PDF parser configuration

`setPdfParserConfig(?object $config)` and `getPdfParserConfig()` configure PDF attachment extraction. When `smalot/pdfparser` is installed, the extractor uses Smalot and applies a `Smalot\PdfParser\Config` instance supplied here. Otherwise it uses `prinsfrank/pdfparser`; this setting does not configure that backend. Pass `null` to reset it.

## Package path helpers

The class also includes two helper methods:

- `getRootDirectory()`
- `getSourceDirectory()`

These are not behavioral settings. They are path helpers that return:

- the package root directory
- the package source directory

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

$rootDir = InvoiceSuiteSettings::getRootDirectory();
$srcDir = InvoiceSuiteSettings::getSourceDirectory();
```

These methods are mainly useful in infrastructure code, debugging, testing, or extension scenarios.

# How the settings are used internally

Numeric formatting, serializer setup, class discovery and PDF attachment extraction consume their respective settings.

First, supported serializer handlers read the numeric formatting settings when values are converted to their serialized string representation. This means the settings mainly affect **document generation**, for example when you call:

```php
$documentContent = $builder->getContent();
```

Second, the resolved serializer cache directory is used when InvoiceSuite initializes its internal JMS serializer in the abstract reader and builder base classes.

Third, the resolved class finder cache directory is used for file-based subclass lookups and cache clearing.

So in practice:

- precision and separator settings influence generated invoice content where the active serializer handler supports them
- serializer-cache settings influence serializer setup across readers and builders
- class finder cache settings influence file-based provider and validator discovery
- the common cache root provides the fallback location for both caches

# Provider support and limitations

This is the most important section for understanding `InvoiceSuiteSettings` correctly.

The numeric formatting settings are effective in provider families whose serializer handlers read from `InvoiceSuiteSettings`.

This applies to:

- **ZUGFeRD / Factur-X**
- **UBL providers based on the Peppol serializer handlers**
  - Peppol BIS Billing 3.0
  - Peppol BIS Self-Billing 3.0
  - Peppol PINT-EU Billing
  - Dutch NLCIUS / SI-UBL 2.0
  - Austrian CIUS-AT-GOV
  - CTC-FR UBL
- **XRechnung**
  - `xrechnungcii` through the CII/ZUGFeRD path
  - `xrechnungublinvoice` through the UBL/Peppol path
  - `xrechnungublcreditnote` through the UBL/Peppol path

For these providers, settings such as amount precision, quantity precision, decimal separator, and special decimal maps are meaningful when documents are serialized.

```php
InvoiceSuiteSettings::setAmountDecimals(4);
InvoiceSuiteSettings::setDecimalSeparator('.');
InvoiceSuiteSettings::setUnitAmountDecimals(6);
```

The cache directory settings are broader in scope because readers and builders across provider families use the same serializer setup and class discovery paths. Composite validator discovery also uses the class finder cache.

# Practical usage patterns

## Bootstrap configuration example

Because the settings are static and global, configuration is usually performed once during application bootstrap.

A realistic bootstrap block looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setQuantityDecimals(4);
InvoiceSuiteSettings::setPercentDecimals(2);
InvoiceSuiteSettings::setMeasureDecimals(3);
InvoiceSuiteSettings::setUnitAmountDecimals(6);
InvoiceSuiteSettings::setDecimalSeparator('.');
InvoiceSuiteSettings::setThousandsSeparator('');
InvoiceSuiteSettings::setCacheRootDirectory(__DIR__ . '/var/cache/invoicesuite');
```

Typical places for this are:

- a framework service provider
- a bootstrap file
- a CLI entry point
- a test setup method

## Precision example for generated invoice content

Suppose you generate a ZUGFeRD or Peppol invoice and want quantities with four decimals while keeping totals at two decimals.

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setQuantityDecimals(4);

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');
```

In a supported provider family, line totals and document totals will keep the normal two-decimal behavior, while quantities will be formatted with four decimals where the serializer uses quantity precision.

## Example for unit prices with more decimals

A very common use case is a higher precision for unit prices.

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

InvoiceSuiteSettings::setAmountDecimals(2);
InvoiceSuiteSettings::setUnitAmountDecimals(6);

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
```

This is useful when a line such as `0.123456` must stay precise even though the invoice totals still need normal monetary rounding.

## Example for serializer cache configuration

In production environments, it can be useful to configure a common cache root and override the serializer cache directory independently.

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

InvoiceSuiteSettings::setCacheRootDirectory(__DIR__ . '/var/cache/invoicesuite');
InvoiceSuiteSettings::setSerializerCacheDirectory(__DIR__ . '/var/cache/serializer');

$reader = InvoiceSuiteDocumentReader::createFromContent($documentContent);
```

In this example, the JMS serializer uses `var/cache/serializer`, while the class finder uses `var/cache/invoicesuite/classfinder`, both relative to the directory containing the bootstrap code. To override the class finder location as well, call `setClassFinderCacheDirectory()` before creating the reader. This keeps the cache locations predictable and easier to manage operationally.

# What `InvoiceSuiteSettings` does not do

A few expectations should be avoided.

`InvoiceSuiteSettings` does **not**:

- create per-document settings objects
- isolate configuration by provider instance
- validate whether your chosen precision values are business-appropriate
- force every provider to use the numeric formatting settings
- replace provider-specific business rules or validation rules

It is best understood as a **central settings class for selected technical behaviors**, not as a universal policy engine for the whole library.

# Related documentation

- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document) shows where settings should be applied before document generation.
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) helps you check whether a provider supports the workflow you are configuring.
- [Troubleshooting](https://github.com/horstoeko/invoicesuite/wiki/Troubleshooting) contains checks for settings that appear to have no effect.
