<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Role in the provider architecture](#role-in-the-provider-architecture)
- [Where the public API comes from](#where-the-public-api-comes-from)
- [Related pages](#related-pages)

# Overview

`InvoiceSuiteXRechnungCIIInvoiceProviderBuilder` is the format-specific builder class used by the `xrechnungcii` provider.

The class is intentionally thin. It exists so that the provider can point to a concrete builder class for this XRechnung variant, while the real behavior is inherited from `InvoiceSuiteZfFxProviderBuilder`.

# Role in the provider architecture

CII-based XRechnung reuses the common ZUGFeRD / Factur-X CII builder implementation.

That keeps the provider model explicit without duplicating the implementation for every profile or syntax variant.

# Where the public API comes from

For normal application code, use the public facade instead of instantiating this class directly:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
```

or, for reading:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');
```

The inherited methods are documented on the parent implementation page.

# Related pages

- [InvoiceSuiteZfFxProviderBuilder](https://github.com/horstoeko/invoicesuite/wiki/Class-InvoiceSuiteZfFxProviderBuilder)
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers)
- [Architecture](https://github.com/horstoeko/invoicesuite/wiki/Architecture)
