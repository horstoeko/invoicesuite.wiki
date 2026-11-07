<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Installation](#installation)
  - [Using the PHAR as a library](#using-the-phar-as-a-library)
- [Requirements](#requirements)
- [Autoloading and first usage](#autoloading-and-first-usage)
- [What to install next](#what-to-install-next)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite is available as a Composer package and as a standalone PHAR. Either distribution can be used to read, build, validate, visualize, or further process supported electronic invoice formats.

# Installation

Install InvoiceSuite and its dependencies with Composer.

```sh
composer require horstoeko/invoicesuite
```

## Using the PHAR as a library

For projects without Composer, download `invoicesuite.phar` from the [GitHub releases](https://github.com/horstoeko/invoicesuite/releases). The PHAR bundles InvoiceSuite and its production dependencies.

Place the PHAR next to your PHP script and load its bundled autoloader.

```php
<?php

use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

require_once 'phar://' . __DIR__ . '/invoicesuite.phar/vendor/autoload.php';

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');
```

# Requirements

The Composer package declares PHP `>=8.2` and the following PHP extensions.

- `ext-dom`
- `ext-fileinfo`
- `ext-json`
- `ext-libxml`
- `ext-simplexml`
- `ext-zip`

PDF, console, serializer, validation, and visualization support are installed through Composer dependencies of the package. If Composer reports a missing PHP extension, install or enable that extension in the PHP runtime used by your project and then run Composer again.

The PHAR requires PHP's `phar` extension and a PHP runtime that meets the requirements of its bundled dependencies.

# Autoloading and first usage

For a Composer installation, load your project's autoloader.

```php
require __DIR__ . '/../vendor/autoload.php';
```

With either autoloader loaded, you can create a document builder.

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
```

If that works, the package is installed and autoloading is set up correctly.

# What to install next

After the base package is installed, the next step depends on your use case:

- if you want a quick overview of executable scripts, continue with the [examples page](https://github.com/horstoeko/invoicesuite/wiki/Examples)
- if you want to **generate invoices**, continue with [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document)
- if you want to **create hybrid PDF invoices**, continue with [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document)
- if you want to **tune numeric formatting or serializer behavior**, continue with the [configuration page](https://github.com/horstoeko/invoicesuite/wiki/Configuration)
- if you want to understand the internal model, continue with the [architecture page](https://github.com/horstoeko/invoicesuite/wiki/Architecture)

# Related documentation

- [Troubleshooting](https://github.com/horstoeko/invoicesuite/wiki/Troubleshooting) helps when Composer, autoloading, provider detection, or validation setup behaves unexpectedly.
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) is the next useful page after installation if you need to choose a target invoice format.
