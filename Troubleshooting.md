<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Provider selection and detection](#provider-selection-and-detection)
- [PDF creation](#pdf-creation)
- [PDF reading](#pdf-reading)
- [Validation](#validation)
- [Configuration and serialization](#configuration-and-serialization)
- [Legacy migration](#legacy-migration)
- [Debugging checklist](#debugging-checklist)
- [Related documentation](#related-documentation)

# Overview

This page collects common problems that can occur when creating, reading, validating, or migrating electronic invoice workflows with InvoiceSuite.

Use it as a practical first stop when an example works differently than expected or when a document cannot be created, detected, embedded, extracted, or validated.

In this page, **structured invoice content** means the machine-readable invoice payload, for example XML or JSON. A **PDF invoice document** means a PDF container that may embed such structured invoice content as an attachment.

# Provider selection and detection

When creating an invoice, provider selection is explicit. Use a provider constant from `InvoiceSuiteBuiltInProviders` or a known provider unique ID such as `zffxcomfort`, `xrechnungcii`, or `xrechnungublinvoice`.

When reading an invoice, provider detection is content-based. If detection fails, check these points first:

- Is the input really the structured invoice content and not a PDF container?
- Is the structured invoice content complete and not truncated?
- Does the document syntax match one of the supported provider families?
- Are you using the document reader for structured invoice content and the PDF reader for hybrid PDF content?

For standalone structured invoice files, use `InvoiceSuiteDocumentReader`. For hybrid PDFs with an embedded structured invoice document, use `InvoiceSuitePdfDocumentReader`.

If a custom provider is missing from `invoicesuite:providers:list`, verify that its classes are present in Composer's class map. Registering the provider directory under `autoload.classmap` ensures this without requiring an optimized autoloader. Discovery is restricted to `horstoeko\invoicesuite` by default. In PHP, add external namespaces with `InvoiceSuiteSettings::addDiscoveryNamespace()` or `addDiscoveryNamespaces()`. For CLI invocations, supply `--discovery-namespace` as below, replacing the example namespace with your provider namespace:

```sh
composer dump-autoload
vendor/bin/invoicesuite invoicesuite:cache:rebuild --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='MyCompany\InvoiceSuiteExtensions'
vendor/bin/invoicesuite invoicesuite:providers:list --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='MyCompany\InvoiceSuiteExtensions'
```

Supply the namespace options on each CLI invocation that needs the external provider. The same namespace setting also controls validator discovery in `InvoiceSuiteCompositeDocumentValidator`. When using `setDiscoveryNamespaces()` or CLI namespace options, keep `horstoeko\invoicesuite` in the list for built-in providers and validators. To restore the default list in PHP, call `InvoiceSuiteSettings::setDefaultDiscoveryNamespaces()`; `setDiscoveryNamespaces([])` instead disables namespace filtering. See [Provider discovery namespaces](https://github.com/horstoeko/invoicesuite/wiki/Configuration#provider-discovery-namespaces).

# PDF creation

Hybrid PDF creation requires two separate assets:

- the structured invoice document, usually created by `InvoiceSuiteDocumentBuilder`
- an existing human-readable PDF layout

The PDF builder does not design the visible invoice layout. It embeds the machine-readable invoice content into an existing PDF.

If PDF creation fails or the output does not contain the expected invoice attachment, check these points:

- Did you choose a provider with PDF support?
- Did you pass a valid PDF file or valid PDF content?
- Did you create or pass valid structured invoice content before creating the PDF builder?
- Did you call relationship, PDF/A, metadata, deterministic-mode, and attachment methods before `generatePdfDocumentAndGetContent()` or `generatePdfDocumentAndSaveToFile(...)`?
- Are additional attachments being confused with the structured invoice attachment?

The structured invoice attachment is the electronic invoice itself. Additional attachments are only supporting documents carried by the same PDF.

# PDF reading

PDF reading is provider-dependent. A PDF may contain attachments, but InvoiceSuite can only treat one of them as the invoice document when the matching provider supports PDF integration.

If a hybrid PDF cannot be read, check these points:

- Does the PDF actually contain an embedded structured invoice attachment?
- Does the attachment filename match a filename accepted by the provider?
- Is the embedded invoice content compatible with a supported provider?
- Are you trying to read a UBL provider from a PDF even though only the CII-based PDF providers currently support PDF integration?

After creating an `InvoiceSuitePdfDocumentReader`, continue with the underlying `InvoiceSuiteDocumentReader` returned by `getDocumentReader()`.

# Validation

InvoiceSuite validation operates on structured invoice content. It does not validate the visual PDF layer itself. For a hybrid PDF, extract or read the embedded invoice document first and validate that structured content.

For XSD validation, check that the provider exposes schema support and that the document belongs to the expected syntax family. XSD, KoSIT, and Docuflair are XML-oriented checks; JSON-based formats need their own validation strategy.

For local KoSIT validation, check these points:

- Java is installed and executable from the PHP process.
- The configured base directory is writable.
- Downloaded KoSIT artifacts are available locally.
- The selected validation scenario matches the document type and syntax.

For remote KoSIT validation, check host, port, URL path, TLS setup, firewall rules, and whether the remote service is reachable from the PHP runtime.

For Docuflair validation, check these points:

- The PHP `curl` extension is enabled.
- A non-empty personal API key was supplied with `setApiKey(...)` or `--docuflair-api-key`.
- The configured base URL is valid and reachable from the PHP runtime.
- The service accepts the uploaded XML document and returns valid JSON.
- Uploading the invoice content to the external service is permitted by your security and privacy requirements.

Authentication, request-size, rate-limit, connectivity, or response-processing failures are technical validation failures. Inspect the `INTERNALERROR` messages instead of treating the document as invalid.

# Configuration and serialization

`InvoiceSuiteSettings` affects serialization, numeric formatting, and related behavior where the selected provider uses these settings. Not every setting has visible effects in every workflow.

If a setting appears to have no effect, check these points:

- Is the setting applied before the document is generated?
- Does the selected provider use this setting?
- Are you inspecting newly generated output rather than an old file?
- Are the cache settings applied before reader, builder or validator initialization?
- Are the resolved cache directories readable and writable by the PHP process?
- Does an explicit serializer or class finder cache directory override the common cache root?

To inspect the effective cache directories, including fallback paths, use:

```php
use horstoeko\invoicesuite\utils\InvoiceSuiteCacheUtils;

$serializerCacheDirectory = InvoiceSuiteCacheUtils::getSerializerCacheDirectory();
$classFinderCacheDirectory = InvoiceSuiteCacheUtils::getClassFinderCacheDirectory();
```

An empty value returned by an `InvoiceSuiteSettings` cache directory getter means no explicit override is configured; it does not disable caching. If a custom provider or validator is missing, verify that cache clearing targets the same class finder directory as the application. The console commands operate on the directory resolved in their own PHP process and do not clear JMS serializer cache data. In a long-running PHP process, also consider the in-memory discovery results and already registered providers or validators.

See [Cache root directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#cache-root-directory) and [Class finder cache directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#class-finder-cache-directory) for configuration details.

When in doubt, create a small isolated example that generates fresh structured invoice content into a new file and compare only that output.

# Legacy migration

The legacy compatibility layer helps projects move from `horstoeko/zugferd` to `horstoeko/invoicesuite`, but both packages should not be treated as two independent stacks inside the same project.

If migration fails, check these points:

- Is `horstoeko/invoicesuite` installed instead of the old package?
- Does Composer report a package conflict with `horstoeko/zugferd`?
- Are old class names used intentionally through the compatibility layer?
- Is new code already using the native InvoiceSuite entry points where possible?

A good migration path is to keep old code working first, then gradually move new or changed parts to the native InvoiceSuite APIs.

# Debugging checklist

For support cases, collect these details before digging deeper:

- provider unique ID
- content type of the failing input, for example XML, JSON, or PDF
- document or PDF workflow
- create or read direction
- exact exception message
- whether validation is XSD, local KoSIT, remote KoSIT, or Docuflair
- PHP version and enabled extensions
- whether the failing file is freshly generated or comes from an external system

A small reproducible script based on one of the examples is usually the fastest way to isolate the problem.

# Related documentation

- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) is the first place to check provider IDs and capabilities.
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) and [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document) explain the PDF-specific workflows referenced here.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) explains XSD, KoSIT, and Docuflair behavior in more detail.
- [Legacy support](https://github.com/horstoeko/invoicesuite/wiki/Legacy-support) gives migration context for projects coming from `horstoeko/zugferd`.
