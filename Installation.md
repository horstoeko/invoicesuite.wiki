<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Requirements](#requirements)
- [Autoloading and first usage](#autoloading-and-first-usage)
- [What to install next](#what-to-install-next)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite is installed via Composer.

After installation, the library is available through Composer autoloading and can immediately be used to read, build, validate, visualize, or further process supported electronic invoice formats.

# Installation

Run the following Composer command in your project:

```sh
composer require horstoeko/invoicesuite
```

That installs the package and its required dependencies.

# Requirements

The current package definition requires PHP `>=8.2`. It also requires these PHP extensions:

- `ext-dom`
- `ext-fileinfo`
- `ext-json`
- `ext-libxml`
- `ext-simplexml`
- `ext-zip`

PDF, console, serializer, validation, and visualization support are installed through Composer dependencies of the package. If Composer reports a missing PHP extension, install or enable that extension in the PHP runtime used by your project and then run Composer again.

# Autoloading and first usage

After installation, make sure your script loads Composer's autoloader:

```php
require __DIR__ . '/../vendor/autoload.php';
```

A very small first-use example looks like this:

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
