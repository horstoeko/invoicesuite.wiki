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
  - [Visualizer cache directory](#visualizer-cache-directory)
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

Numeric formatting support depends on the active provider and its serializer handlers. The shared reader and builder infrastructure uses the serializer-cache and discovery settings across provider families.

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
- visualizer cache directory: empty string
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

The common root directory for the InvoiceSuite caches is controlled through:

- `setCacheRootDirectory(string $cacheRootDirectory)`
- `getCacheRootDirectory()`
- `hasCacheRootDirectory()`

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setCacheRootDirectory(__DIR__ . '/var/cache/invoicesuite');
```

Without an explicit root, InvoiceSuite uses `<system temporary directory>/invoicesuite/cache`, also when running from a PHAR.

| Cache | Directory relative to the resolved root | Explicit override |
|:--|:--|:--|
| JMS serializer | `jms` | `setSerializerCacheDirectory()` |
| Class finder | `classfinder` | `setClassFinderCacheDirectory()` |
| Visualizer | `visualizer` | `setVisualizerCacheDirectory()` |

Each explicit override takes precedence over the common root for that cache only and is used directly. All four getters return the configured values, not the resolved paths. The `has...()` methods check whether a non-empty, non-whitespace value is configured, not whether the directory exists or is writable. Pass an empty string to the corresponding setter to restore its fallback behavior; this does not disable caching.

Configure the directories during application bootstrap, before reader, builder or validator initialization or PDF visualization. The PHP process must be able to create and write to the required directories. Changing the settings does not move or delete existing cache files.

The InvoiceSuite directory utility uses permission mode `0700` by default on systems supporting Unix permissions. Existing directory permissions are not changed automatically. Use application-specific cache directories that are not writable by untrusted users, especially on shared systems.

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

This setting affects the internal JMS serializer that InvoiceSuite builds in the abstract reader and builder classes. Without an explicit override, it uses the `jms` subdirectory of the resolved cache root.

## Class finder cache directory

The class finder cache configuration is controlled through:

- `setClassFinderCacheDirectory(string $classFinderCacheDirectory)`
- `getClassFinderCacheDirectory()`
- `hasClassFinderCacheDirectory()`

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setClassFinderCacheDirectory(__DIR__ . '/cache/classfinder');
```

This setting affects the file-based class discovery cache for providers and validators. Without an explicit override, it uses the `classfinder` subdirectory of the resolved cache root. Changing the directory does not reset in-memory discovery results.

## Visualizer cache directory

The visualizer cache configuration is controlled through:

- `setVisualizerCacheDirectory(string $visualizerCacheDirectory)`
- `getVisualizerCacheDirectory()`
- `hasVisualizerCacheDirectory()`

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setVisualizerCacheDirectory(__DIR__ . '/cache/visualizer');
```

This setting controls the `tempDir` passed to mPDF for PDF visualization. Without an explicit override, it uses the `visualizer` subdirectory of the resolved cache root. mPDF manages its own subdirectories within that directory. The pre-init callback can override `tempDir` for the PDF engine. See [Visualization](https://github.com/horstoeko/invoicesuite/wiki/Visualization#visualizer-cache-directory).

The same cache configuration methods are also available through `ZugferdSettings`. Both settings classes share the configured values. See [Legacy support](https://github.com/horstoeko/invoicesuite/wiki/Legacy-support#configuration-and-settings).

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

Numeric formatting and serializer setup are two internal usage paths; provider discovery and PDF attachment extraction also consume their respective settings.

First, supported serializer handlers read the numeric formatting settings when values are converted to their serialized string representation. This means the settings mainly affect **document generation**, for example when you call:

```php
$documentContent = $builder->getContent();
```

Second, the cache directories are resolved internally when setting up the JMS serializer, discovering classes or initializing the visualizer for PDF output.

So in practice:

- precision and separator settings influence generated invoice content where the active serializer handler supports them
- serializer-cache settings influence serializer setup across readers and builders
- class finder and visualizer cache settings control their respective runtime directories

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

The serializer cache directory is broader in scope because readers and builders across provider families use the same serializer setup path.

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
InvoiceSuiteSettings::setCacheRootDirectory(__DIR__ . '/cache');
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

In production environments, it can be useful to define the serializer cache explicitly.

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

InvoiceSuiteSettings::setSerializerCacheDirectory(__DIR__ . '/var/cache/invoicesuite');

$reader = InvoiceSuiteDocumentReader::createFromContent($documentContent);
```

This keeps the cache location predictable and easier to manage operationally.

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
