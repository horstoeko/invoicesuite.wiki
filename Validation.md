<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [Validation concepts](#validation-concepts)
  - [Factory methods](#factory-methods)
  - [Validation does not return a boolean directly](#validation-does-not-return-a-boolean-directly)
  - [Validators work on XML content, not on PDF containers](#validators-work-on-xml-content-not-on-pdf-containers)
- [XSD validation](#xsd-validation)
  - [What XSD validation is good for](#what-xsd-validation-is-good-for)
  - [Provider-aware XSD resolution](#provider-aware-xsd-resolution)
  - [Providers with XSD support in the current codebase](#providers-with-xsd-support-in-the-current-codebase)
  - [Overriding the XSD file manually](#overriding-the-xsd-file-manually)
  - [Limits of XSD validation](#limits-of-xsd-validation)
- [KoSIT validation](#kosit-validation)
  - [What KoSIT validation is good for](#what-kosit-validation-is-good-for)
  - [Default local validation setup](#default-local-validation-setup)
  - [Local mode requirements](#local-mode-requirements)
  - [Local mode workflow](#local-mode-workflow)
  - [Remote mode](#remote-mode)
  - [Customizing the KoSIT setup](#customizing-the-kosit-setup)
    - [Change the base directory](#change-the-base-directory)
    - [Change download URLs](#change-download-urls)
    - [Change archive and internal filenames](#change-archive-and-internal-filenames)
    - [Keep downloaded and unpacked files for troubleshooting](#keep-downloaded-and-unpacked-files-for-troubleshooting)
- [Docuflair validation](#docuflair-validation)
  - [Requirements](#requirements)
  - [Configure and run the validator](#configure-and-run-the-validator)
  - [Result mapping](#result-mapping)
- [Composite validation](#composite-validation)
- [Working with validation results](#working-with-validation-results)
  - [Message severities and their meaning](#message-severities-and-their-meaning)
  - [Checking the result](#checking-the-result)
  - [Iterating over all messages](#iterating-over-all-messages)
  - [Reading severity-specific messages only](#reading-severity-specific-messages-only)
  - [Validation finding metadata](#validation-finding-metadata)
  - [Typical result behavior](#typical-result-behavior)
- [Practical examples](#practical-examples)
  - [Example 1: validate an existing XML file with XSD](#example-1-validate-an-existing-xml-file-with-xsd)
  - [Example 2: validate generated XML directly from a builder](#example-2-validate-generated-xml-directly-from-a-builder)
  - [Example 3: validate already-read XML from a reader](#example-3-validate-already-read-xml-from-a-reader)
  - [Example 4: run KoSIT validation locally](#example-4-run-kosit-validation-locally)
  - [Example 5: run KoSIT validation against a remote validator host](#example-5-run-kosit-validation-against-a-remote-validator-host)
  - [Example 6: validate an XML invoice with Docuflair](#example-6-validate-an-xml-invoice-with-docuflair)
  - [Example 7: validate an XML invoice extracted from a PDF invoice](#example-7-validate-an-xml-invoice-extracted-from-a-pdf-invoice)
- [Recommendations](#recommendations)
  - [Use XSD validation as the first validation step](#use-xsd-validation-as-the-first-validation-step)
  - [Use KoSIT validation for XRechnung scenarios](#use-kosit-validation-for-xrechnung-scenarios)
  - [Use Docuflair validation only when external validation is intended](#use-docuflair-validation-only-when-external-validation-is-intended)
  - [Inspect the message bag, not just a single success flag](#inspect-the-message-bag-not-just-a-single-success-flag)
  - [Treat internal errors as an inconclusive validation run](#treat-internal-errors-as-an-inconclusive-validation-run)
  - [Keep cleanup disabled during setup and debugging](#keep-cleanup-disabled-during-setup-and-debugging)
  - [Remember that validator support depends on the input and configuration](#remember-that-validator-support-depends-on-the-input-and-configuration)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite currently provides three concrete validators:

- `InvoiceSuiteXsdDocumentValidator`
- `InvoiceSuiteKositDocumentValidator`
- `InvoiceSuiteDocuflairDocumentValidator`

`InvoiceSuiteCompositeDocumentValidator` combines the available validators and their messages. See [Composite validation](#composite-validation).

The general document layer can work with structured invoice documents such as XML and JSON. The validators described on this page are XML-focused. They do not validate the visual PDF layer itself. If you work with a PDF document that contains an embedded invoice, you must first extract the embedded invoice document and then validate its XML content when the selected validator requires XML.

The three validators serve different purposes:

- **XSD validation** checks whether the XML document is structurally valid against an XML schema.
- **KoSIT validation** checks the document against the KoSIT validator and its configured validation scenarios. In the current codebase, the built-in defaults are aimed at **XRechnung validation**.
- **Docuflair validation** sends the XML document to the Docuflair validation API and maps the returned validation result and findings into the InvoiceSuite message bag. A personal API key is required.

In practice, this means:

- use **XSD validation** when you want a fast structural check for a supported provider
- use **KoSIT validation** when you need rule-based validation for XRechnung scenarios
- use **Docuflair validation** when you intentionally want to use the external Docuflair validation service
- combine the validators that fit your workflow when you want stronger confidence in document correctness

The three concrete validators inherit from the same abstract validation base and therefore share the same basic factory pattern:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteDocuflairDocumentValidator;
use horstoeko\invoicesuite\validators\InvoiceSuiteKositDocumentValidator;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$xsdValidator = InvoiceSuiteXsdDocumentValidator::createFromContent($xmlContent);
$kositValidator = InvoiceSuiteKositDocumentValidator::createFromContent($xmlContent);
$docuflairValidator = InvoiceSuiteDocuflairDocumentValidator::createFromContent($xmlContent)
    ->setApiKey($docuflairApiKey);
```

They also share the same validation entry point:

```php
$validator->validate();
```

All validators collect their results in the internal **message bag** instead of returning a plain `true` or `false` flag. Validation findings and technical failures use different message severities, so callers can distinguish an invalid document from a validation run that could not be completed reliably.

# Validation concepts

Before looking at the validators separately, it helps to understand the common validation model used by InvoiceSuite.

## Factory methods

The concrete validators provide these factory methods:

- `createFromFile(string $fromFilename)`
- `createFromContent(string $fromDocumentContent)`
- `createFromDocumentReader(InvoiceSuiteDocumentReader $fromDocumentReader)`
- `createFromDocumentBuilder(InvoiceSuiteDocumentBuilder $fromDocumentBuilder)`
- `createFromPdfDocumentReader(InvoiceSuitePdfDocumentReader $fromPdfDocumentReader)`
- `createFromVariableContent(string $fromDocumentContent)`

`createFromPdfDocumentReader(...)` extracts the structured invoice through an existing PDF reader. `createFromVariableContent(...)` accepts XML, JSON or PDF content and selects the corresponding reader. XML and JSON still require a matching format provider, and the selected validator must support the document type. Other content types raise `InvoiceSuiteUnknownContentException`.

Use `createFromFile(...)` if you already have an XML file on disk:

```php
$validator = InvoiceSuiteXsdDocumentValidator::createFromFile(__DIR__ . '/invoice.xml');
```

Use `createFromContent(...)` if your application works with XML strings:

```php
$validator = InvoiceSuiteXsdDocumentValidator::createFromContent($xmlContent);
```

Use `createFromDocumentReader(...)` if you have already read the invoice with `InvoiceSuiteDocumentReader` and want to validate the exact same XML content:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');
$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentReader($reader);
```

Use `createFromDocumentBuilder(...)` if you have just generated a document and want to validate the generated XML before saving or sending it:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
// fill the document here

$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentBuilder($builder);
```

## Validation does not return a boolean directly

The important point is that `validate()` returns the validator instance (`static`), not a simple success flag. This allows fluent use, but the returned instance itself does not indicate whether the document is valid.

Each call to `validate()` clears the validator's message bag before starting. The messages therefore describe the latest validation run.

That means the normal workflow is:

1. create validator
2. call `validate()`
3. check for internal errors
4. check for validation errors
5. inspect warnings and informational messages when needed

Validation errors and internal errors have different meanings:

- `ERROR` means that the validator produced a validation finding. The document did not pass the selected validation rules.
- `INTERNALERROR` means that the validator itself could not work reliably, for example because a runtime requirement, schema, download, configuration, temporary file, Java process, or remote connection failed. In this case, the document's validity is unknown.

Therefore, checking only `hasErrorMessagesInMessageBag()` is not sufficient for deciding that validation succeeded. A technical failure may produce no validation errors at all.

Use the separate checks when your application needs to react differently:

```php
$validator->validate();

if ($validator->hasInternalErrorMessagesInMessageBag()) {
    echo "Validation could not be completed reliably\n";
} elseif ($validator->hasErrorMessagesInMessageBag()) {
    echo "The document is invalid\n";
} else {
    echo "The document passed validation\n";
}
```

If both cases should block the same processing step, use the combined convenience method:

```php
$validator->validate();

$validationWasSuccessful = !$validator->hasErrorOrInternalErrorMessagesInMessageBag();
```

Factory and configuration methods can still throw exceptions before a usable validation result exists, for example for a missing or unreadable input file, an unknown provider, or an invalid argument. Catch those exceptions at the application boundary where you can log or report the failed invocation. Use the message bag to evaluate a completed `validate()` call.

## Validators work on XML content, not on PDF containers

The three built-in validators are XML-focused. For hybrid PDFs, `createFromPdfDocumentReader(...)` and `createFromVariableContent(...)` extract the embedded invoice before validation. These methods validate the structured invoice, not the visible PDF layout. The console command `invoicesuite:validate` also extracts the invoice automatically for PDF input.

A practical pattern looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$pdfReader = InvoiceSuitePdfDocumentReader::createFromFile(__DIR__ . '/invoice-with-xml.pdf');
$validator = InvoiceSuiteXsdDocumentValidator::createFromPdfDocumentReader($pdfReader)
    ->validate();
```

# XSD validation

`InvoiceSuiteXsdDocumentValidator` is the structural validator in InvoiceSuite.

It loads the XML into a `DOMDocument` and validates it against an XSD file using `schemaValidate(...)`. If validation fails, the libxml errors are transferred into the InvoiceSuite message bag.

## What XSD validation is good for

XSD validation is a good choice when you want to answer questions like these:

- Is this invoice XML well-formed?
- Does it match the structural schema expected by the selected provider?
- Did document generation produce XML that is formally valid for this syntax family?

It is especially useful directly after building a document, because it gives quick structural feedback.

## Provider-aware XSD resolution

One of the nicest features of `InvoiceSuiteXsdDocumentValidator` is that it can resolve the XSD automatically.

If you create it from a builder or a reader, it takes the validation XSD directly from the current provider.

If you create it from raw XML content, it first resolves the matching provider and then takes the provider's configured XSD file.

So in many cases, the shortest complete workflow is already enough:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$validator = InvoiceSuiteXsdDocumentValidator::createFromFile(__DIR__ . '/invoice.xml');
$validator->validate();
```

## Providers with XSD support in the current codebase

In the current codebase, XSD validation is available for the provider families that expose a validation XSD file through the provider.

That currently includes:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`
- `zffxextendedctcfr`
- `xrechnungcii`
- `xrechnungublinvoice`
- `xrechnungublcreditnote`
- `peppol30invoice`
- `peppol30creditnote`
- `peppol30ciusnlinvoice`
- `peppol30ciusnlcreditnote`
- `peppol30ciusatinvoice`
- `peppol30ciusatcreditnote`
- `peppol30selfbillinginvoice`
- `peppol30selfbillingcreditnote`
- `pinteuinvoice`
- `pinteucreditnote`
- `ctcfrublinvoice`
- `ctcfrublcreditnote`
- `fatturapa`

The actual XSD file is determined by the provider. For example, the ZUGFeRD / Factur-X providers point to their profile-specific XSD files, while Peppol, XRechnung UBL, and CTC-FR UBL point to UBL schema files.

## Overriding the XSD file manually

If needed, you can override the XSD file manually with `setXsdFilename(...)`.

That is useful when you want to:

- validate against a custom schema file
- pin validation to a specific local schema copy
- test alternative schema versions

Example:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$validator = InvoiceSuiteXsdDocumentValidator::createFromContent($xmlContent)
    ->setXsdFilename(__DIR__ . '/schemas/custom-invoice.xsd');

$validator->validate();
```

The validator checks that the file exists and is readable before accepting it.

## Limits of XSD validation

XSD validation is structural validation. That is very useful, but it is not the same as full business-rule validation.

A document may still be XSD-valid while being incomplete or unsuitable for a stricter business profile. This is the main reason why KoSIT validation exists in addition to XSD validation.

# KoSIT validation

`InvoiceSuiteKositDocumentValidator` is the rule-based validator in InvoiceSuite.

It is designed to run the official KoSIT validator application and evaluate the resulting validation report. In the current codebase, the built-in defaults target an **XRechnung** validation setup.

## What KoSIT validation is good for

KoSIT validation is the better choice when you want to answer questions like these:

- Is this XRechnung document acceptable for the configured validation scenarios?
- Does the document pass more than just XML schema checks?
- Are there profile-specific warnings or errors reported by the KoSIT toolchain?

For XRechnung-related workflows, this is usually the more meaningful final validation step.

## Default local validation setup

In local mode, the validator currently works with these built-in defaults:

- validator application download URL (standalone JAR by default; ZIP downloads are also supported)
- validator scenario ZIP download URL
- validator JAR filename
- validator scenario filename

The shipped defaults currently point to:

- KoSIT validator distribution `1.6.2`
- XRechnung validation configuration `3.0.2` from release `2026-01-31`

These defaults come directly from the current class implementation. The application JAR is downloaded directly and saved under the configured local JAR filename. That filename currently defaults to `validator-1.6.1-standalone.jar`; it does not change the downloaded version `1.6.2`.

## Local mode requirements

When you use KoSIT validation in local mode, the validator checks these requirements:

- the input must be XML
- the PHP `zip` extension must be available
- Java must be installed and found on the machine

If one of these requirements is missing, the validator records an `INTERNALERROR` message and stops. This is a technical failure of the validation run, not proof that the document itself is invalid.

## Local mode workflow

The local validator workflow is roughly this:

1. check whether the content is XML
2. check local requirements
3. download the validator application (a standalone JAR by default, or a ZIP when configured)
4. download the scenario ZIP archive
5. unpack the scenario archive and, for a ZIP application download, the application archive
6. write the XML to a temporary file
7. run the Java validator
8. parse the validator XML report
9. transfer report entries into the InvoiceSuite message bag
10. clean up the working directory unless cleanup has been disabled

A minimal example looks like this:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteKositDocumentValidator;

$validator = InvoiceSuiteKositDocumentValidator::createFromFile(__DIR__ . '/xrechnung.xml');
$validator->validate();
```

## Remote mode

`InvoiceSuiteKositDocumentValidator` can also use a remote validator host that runs the KoSIT validator in daemon mode.

This is useful if:

- your application servers should not run Java locally
- you want to centralize validator management
- you want to control the validator version outside the PHP application

In remote mode, the validator sends the XML document to the configured host by HTTP POST with content type `application/xml`. Use a trusted or otherwise protected network, as the built-in remote connection uses unencrypted HTTP.

A complete setup looks like this:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteKositDocumentValidator;

$validator = InvoiceSuiteKositDocumentValidator::createFromContent($xmlContent)
    ->activateRemoteValidation('127.0.0.1', 8080);

$validator->validate();
```

You can also configure the parts separately:

```php
$validator = InvoiceSuiteKositDocumentValidator::createFromContent($xmlContent)
    ->enableRemoteMode()
    ->setRemoteModeHost('validator.example.org')
    ->setRemoteModePort(8080);
```

In remote mode, the validator checks these requirements:

Configuration methods for the local KoSIT runtime, such as custom download URLs, local working directories, or local cleanup handling, do not apply in this mode.

- the input must be XML
- the PHP `curl` extension must be available
- a remote host must be configured
- a remote port must be configured
- the remote validator endpoint must be reachable

The HTTP response is handled as follows:

| HTTP status code | Handling |
|:--|:--|
| `200` | Processes the validation report. |
| `406` | Reports a validation error (`ERROR`), even if no validation findings can be extracted from the response. |
| All other HTTP status codes | Reports a technical failure (`INTERNALERROR`). |

Connection failures are also reported as `INTERNALERROR` messages.

## Customizing the KoSIT setup

The KoSIT validator offers several configuration methods that are useful in real projects. These options only make sense when KoSIT validation is executed **locally**. In **remote mode**, the PHP side does not control the remote validator installation, scenario package, working directory, or local cleanup behavior, so these settings are generally not relevant there.

### Change the base directory

The validator uses a working directory below `sys_get_temp_dir()` by default. The real directory name is derived from the configured download URLs.

You can change the base directory like this:

```php
$validator->setBaseDirectory(__DIR__ . '/var/kosit');
```

This is useful if you want more control over temporary files or want to keep validator artifacts in a project-specific location. Use a directory that is not writable by untrusted users, especially on shared systems.

### Change download URLs

You can override the download URLs if you want to use a different validator version or a different scenario package:

```php
$validator
    ->setValidatorDownloadUrl('https://example.org/validator.zip')
    ->setValidatorScenarioDownloadUrl('https://example.org/scenarios.zip');
```

### Change archive and internal filenames

You can also override the expected filenames:

```php
$validator
    ->setValidatorAppZipFilename('my-validator.zip')
    ->setValidatorScenarioZipFilename('my-scenarios.zip')
    ->setValidatorAppJarFilename('validationtool.jar')
    ->setValidatorAppScenarioFilename('scenarios.xml');
```

This is primarily useful for advanced deployments and tests.

### Keep downloaded and unpacked files for troubleshooting

By default, the validator cleans up the working directory after validation. That is convenient in production, but not always ideal during setup.

For troubleshooting, you can disable cleanup:

```php
$validator->disableCleanup();
```

That helps when you want to inspect:

- downloaded archives
- unpacked validator files
- generated temporary XML files
- generated KoSIT report files

To switch back to the default behavior, call:

```php
$validator->enableCleanup();
```

# Docuflair validation

`InvoiceSuiteDocuflairDocumentValidator` delegates XML validation to the external Docuflair validation API. The validator first checks that the configured base URL is reachable. It then uploads the XML document as a multipart `file` to `<base-url>/api/validate` and authenticates the request with the configured personal API key.

Unlike local XSD or local KoSIT validation, this workflow transfers the invoice XML to an external service. Use it only when that data transfer is permitted by your security, privacy, and contractual requirements.

## Requirements

Docuflair validation requires:

- XML content that can be assigned to a registered InvoiceSuite provider
- the PHP `curl` extension
- a personal Docuflair API key
- network access to the configured Docuflair base URL via HTTPS
- a server certificate trusted by the PHP/cURL runtime and matching the configured hostname

The validator verifies the server certificate and hostname for both requests and does not follow HTTP redirects. TLS verification failures are reported as `INTERNALERROR` messages.

Missing configuration, connectivity problems, HTTP/API failures, and invalid response data are reported as `INTERNALERROR` messages whenever the validator can convert the failure into a validation result.

## Configure and run the validator

The default base URL is `https://invoice.docuflair.com`. You must set the API key before calling `validate()`:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteDocuflairDocumentValidator;

$validator = InvoiceSuiteDocuflairDocumentValidator::createFromFile(__DIR__ . '/invoice.xml')
    ->setApiKey($docuflairApiKey);

$validator->validate();
```

Keep the API key in your application's secret configuration and do not commit it to source control.

For a compatible self-hosted HTTPS endpoint or a different HTTPS service base URL, call `setBaseUrl(...)`. A trailing slash is removed automatically:

```php
$validator = InvoiceSuiteDocuflairDocumentValidator::createFromContent($xmlContent)
    ->setBaseUrl('https://validator.example.org/')
    ->setApiKey($docuflairApiKey);

$validator->validate();
```

## Result mapping

The Docuflair response is mapped to the InvoiceSuite message bag as follows:

- If the service cannot auto-detect the document, the validator adds an `ERROR` message.
- If the response marks the document as invalid, every returned finding is added as an `ERROR` message. Each finding carries the [common metadata fields](#validation-finding-metadata).
- If the response marks the document as valid, the validator does not add a validation error.
- Technical failures are added as `INTERNALERROR` messages.

The current implementation does not convert the API's `warningCount` into InvoiceSuite `WARNING` messages. When `isValid` is `false`, all returned findings are represented as `ERROR` messages regardless of their API-level finding value.

# Composite validation

`InvoiceSuiteCompositeDocumentValidator` discovers validators derived from `InvoiceSuiteAbstractDocumentValidator`, runs the enabled validators and copies their messages into one message bag. It is a separate coordinator and provides the same six `createFrom...` entry points described above.

Discovery uses `InvoiceSuiteSettings::getDiscoveryNamespaces()`, which defaults to `['horstoeko\invoicesuite']`. Add external validator namespaces with `InvoiceSuiteSettings::addDiscoveryNamespace()` or `addDiscoveryNamespaces()` before creating the composite validator. Both methods preserve the current namespace list; `setDiscoveryNamespaces()` replaces it. To refresh an existing instance after changing the namespace list, call `init()`. See [Provider discovery namespaces](https://github.com/horstoeko/invoicesuite/wiki/Configuration#provider-discovery-namespaces).

Validator discovery uses the same class finder cache as provider discovery. See [Cache root directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#cache-root-directory) for its configuration.

All discovered validators are enabled by default. Their individual requirements still apply, including Java for local KoSIT validation and an API key for Docuflair. Disable validators that are not part of the intended validation run.

The following example uses only XSD validation with an explicit local schema:

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteCompositeDocumentValidator;
use horstoeko\invoicesuite\validators\InvoiceSuiteDocuflairDocumentValidator;
use horstoeko\invoicesuite\validators\InvoiceSuiteKositDocumentValidator;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$validator = InvoiceSuiteCompositeDocumentValidator::createFromFile(__DIR__ . '/invoice.xml');
$validator->setDisabledValidators([
    InvoiceSuiteKositDocumentValidator::class,
    InvoiceSuiteDocuflairDocumentValidator::class,
]);
$validator->setValidatorOptions(InvoiceSuiteXsdDocumentValidator::class, [
    'setXsdFilename' => [__DIR__ . '/invoice.xsd'],
]);
$validator->validate();

foreach ($validator->getMessageBag() as $message) {
    echo $message->getMessageContent() . PHP_EOL;
}
```

`setValidatorOptions()` maps public configuration method names to their positional arguments. Methods run in array order before validation; use `[]` for a method without arguments. Calling the setter again replaces the options for that validator class. `getValidatorOptions()` returns them. Invalid method names raise `InvoiceSuiteInvalidArgumentException`.

`setDisabledValidators()` replaces the disabled-class list; `getDisabledValidators()` returns it. Each `validate()` call creates fresh concrete validator instances and clears the combined message bag. If every discovered validator is disabled, the result contains an internal error. Inspect internal errors as well as validation errors, as described below.

# Working with validation results

All validators write their findings into the internal message bag.

This is important because validation may produce:

- informational messages
- warnings
- validation errors
- internal errors

So the message bag is more expressive than a plain boolean return value.

## Message severities and their meaning

| Severity | Meaning during validation | Typical handling |
| --- | --- | --- |
| `INFO` | Diagnostic or process information. | Log or display when useful. It does not make the document invalid. |
| `WARNING` | A non-blocking validation finding. | Review according to your business policy. It does not automatically make the document invalid. |
| `ERROR` | The document violates a validation rule. | Reject, correct, or quarantine the document. The validation run itself was able to report a document-related failure. |
| `INTERNALERROR` | The validator could not execute or evaluate the document reliably. | Treat the result as inconclusive. Do not accept the document as valid; log the technical details and retry or escalate after fixing the validator environment. |

If validation and internal errors are both present, handle the internal error first because the validation result may be incomplete.

## Checking the result

A robust decision block looks like this:

```php
$validator->validate();

if ($validator->hasInternalErrorMessagesInMessageBag()) {
    foreach ($validator->getInternalErrorMessagesInMessageBag() as $message) {
        echo "Technical validation failure: " . $message->getMessageContent() . "\n";
    }
} elseif ($validator->hasErrorMessagesInMessageBag()) {
    foreach ($validator->getErrorMessagesInMessageBag() as $message) {
        echo "Invalid document: " . $message->getMessageContent() . "\n";
    }
} else {
    echo "The document passed validation\n";
}
```

The following convenience methods are available directly on all validators:

| Purpose | Check | Count | Read messages |
| --- | --- | --- | --- |
| Validation errors | `hasErrorMessagesInMessageBag()` | `countErrorMessagesInMessageBag()` | `getErrorMessagesInMessageBag()` |
| Internal errors | `hasInternalErrorMessagesInMessageBag()` | `countInternalErrorMessagesInMessageBag()` | `getInternalErrorMessagesInMessageBag()` |
| Either blocking error type | `hasErrorOrInternalErrorMessagesInMessageBag()` | `countErrorOrInternalErrorMessagesInMessageBag()` | `getErrorOrInternalErrorMessagesInMessageBag()` |
| Warnings | `hasWarningMessagesInMessageBag()` | `countWarningMessagesInMessageBag()` | `getWarningMessagesInMessageBag()` |
| Information | `hasInfoMessagesInMessageBag()` | `countInfoMessagesInMessageBag()` | `getInfoMessagesInMessageBag()` |

You can also count all relevant severities separately:

```php
printf(
    "Info: %d, Warning: %d, Error: %d, Internal error: %d\n",
    $validator->countInfoMessagesInMessageBag(),
    $validator->countWarningMessagesInMessageBag(),
    $validator->countErrorMessagesInMessageBag(),
    $validator->countInternalErrorMessagesInMessageBag()
);
```

## Iterating over all messages

The message bag implements iteration, so you can loop over all messages very easily:

```php
$validator->validate();

foreach ($validator->getMessageBag() as $message) {
    printf(
        "[%s] %s\n",
        $message->getMessageSeverityValue(),
        $message->getMessageContent()
    );
}
```

This is usually the most useful output pattern in CLI tools and test diagnostics.

## Reading severity-specific messages only

If you only need blocking messages without distinguishing their cause, you can request validation and internal errors together:

```php
foreach ($validator->getErrorOrInternalErrorMessagesInMessageBag() as $message) {
    echo $message->getMessageContent() . "\n";
}
```

Prefer the separate getters when application behavior differs between an invalid document and an inconclusive validation run.

## Validation finding metadata

Read a finding's structured details with `getMessageAdditionalData()` on the message bag item. Individual findings from XSD, KoSIT, and Docuflair always contain the same six keys.

| Key | PHP type | Value |
| --- | --- | --- |
| `source` | `string` | Validator identifier: `xsd`, `kosit`, or `docuflair`. |
| `ruleId` | `string` | Business-rule identifier when available. |
| `location` | `string` | Location supplied by the validator, such as an XPath from a KoSIT report. |
| `line` | `int` | Line number supplied by the validator. |
| `column` | `int` | Column number supplied by the validator. |
| `code` | `string` | Code supplied by the validator, including numeric libxml codes represented as strings. |

Unavailable text values are `''`. Unavailable line and column numbers are `0`. KoSIT's `UNSPECIFIC` code is preserved in `code` and leaves `ruleId` empty.

For an XSD validation error, you can read the line and code directly.

```php
foreach ($xsdValidator->getErrorMessagesInMessageBag() as $message) {
    $finding = $message->getMessageAdditionalData();

    printf("[%s, line %d] %s\n", $finding['code'], $finding['line'], $message->getMessageContent());
}
```

Technical errors, process messages, and summary messages may carry different additional data or an empty array.

## Typical result behavior

In practice, the results usually look like this:

- **XSD validator**
  - adds validation errors for schema violations reported by libxml
  - adds internal errors when the content, schema, XML processing, or validator setup prevents reliable validation
  - typically stays quiet when the XML is valid
- **KoSIT validator**
  - may add informational process output
  - may add warnings and errors parsed from the KoSIT XML report
  - adds internal errors for environment, download, configuration, process, temporary-file, and connectivity failures
- **Docuflair validator**
  - adds errors when the service cannot auto-detect the document or reports an invalid document
  - maps the returned rule ID, location, and code to the common finding metadata
  - adds internal errors for missing API configuration, connectivity, HTTP/API, and response-processing failures

# Practical examples

This section combines the most common validation scenarios into short, reusable patterns.

## Example 1: validate an existing XML file with XSD

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$validator = InvoiceSuiteXsdDocumentValidator::createFromFile(__DIR__ . '/invoice.xml');
$validator->validate();

if ($validator->hasInternalErrorMessagesInMessageBag()) {
    foreach ($validator->getInternalErrorMessagesInMessageBag() as $message) {
        echo "Technical validation failure: " . $message->getMessageContent() . "\n";
    }
} elseif ($validator->hasErrorMessagesInMessageBag()) {
    foreach ($validator->getErrorMessagesInMessageBag() as $message) {
        echo "Invalid document: " . $message->getMessageContent() . "\n";
    }
}
```

This is the simplest entry point when you already have the XML as a file.

## Example 2: validate generated XML directly from a builder

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');

$builder
    ->setDocumentNo('471102')
    ->setDocumentType('380')
    ->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'))
    ->setDocumentCurrency('EUR');

$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentBuilder($builder);
$validator->validate();

if ($validator->hasInternalErrorMessagesInMessageBag()) {
    echo "XSD validation could not be completed reliably.\n";
} elseif ($validator->hasErrorMessagesInMessageBag()) {
    echo "The generated document is not XSD-valid.\n";
}
```

This is a very practical pattern when you want to validate before saving or transmitting the generated invoice.

## Example 3: validate already-read XML from a reader

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');
$validator = InvoiceSuiteXsdDocumentValidator::createFromDocumentReader($reader);

$validator->validate();
```

This keeps the validation tied to the same document instance that you are already reading in your application.

## Example 4: run KoSIT validation locally

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteKositDocumentValidator;

$validator = InvoiceSuiteKositDocumentValidator::createFromFile(__DIR__ . '/xrechnung.xml')
    ->disableCleanup();

$validator->validate();

foreach ($validator->getMessageBag() as $message) {
    printf(
        "[%s] %s\n",
        $message->getMessageSeverityValue(),
        $message->getMessageContent()
    );
}
```

This example is good for first-time setup because keeping the files can make troubleshooting much easier.

## Example 5: run KoSIT validation against a remote validator host

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteKositDocumentValidator;

$validator = InvoiceSuiteKositDocumentValidator::createFromContent($xmlContent)
    ->activateRemoteValidation('validator.internal', 8080);

$validator->validate();

if ($validator->hasInternalErrorMessagesInMessageBag()) {
    echo "Remote KoSIT validation could not be completed reliably.\n";
} elseif ($validator->hasErrorMessagesInMessageBag()) {
    echo "Remote KoSIT validation reported errors.\n";
}
```

This pattern is useful if Java is not available on the PHP host or if you want to run validation centrally.

## Example 6: validate an XML invoice with Docuflair

```php
use horstoeko\invoicesuite\validators\InvoiceSuiteDocuflairDocumentValidator;

$validator = InvoiceSuiteDocuflairDocumentValidator::createFromFile(__DIR__ . '/invoice.xml')
    ->setApiKey($docuflairApiKey);

$validator->validate();

if ($validator->hasInternalErrorMessagesInMessageBag()) {
    echo "Docuflair validation could not be completed reliably.\n";
} elseif ($validator->hasErrorMessagesInMessageBag()) {
    echo "Docuflair reported an invalid document.\n";
}
```

This sends the invoice XML to the configured Docuflair service. Make sure that the external transfer is permitted and that the API key comes from secure application configuration.

## Example 7: validate an XML invoice extracted from a PDF invoice

```php
use horstoeko\invoicesuite\InvoiceSuitePdfDocumentReader;
use horstoeko\invoicesuite\validators\InvoiceSuiteXsdDocumentValidator;

$pdfReader = InvoiceSuitePdfDocumentReader::createFromFile(__DIR__ . '/invoice-with-xml.pdf');
$invoiceAttachment = $pdfReader->getInvoiceDocumentAttachment();

if ($invoiceAttachment === null) {
    throw new RuntimeException('No embedded invoice document found in PDF.');
}

$validator = InvoiceSuiteXsdDocumentValidator::createFromContent(
    $invoiceAttachment->getAttachmentContent()
);

$validator->validate();
```

This example shows the correct boundary between PDF handling and validation: the validator still validates XML content, but that content may have been obtained from a PDF workflow.

# Recommendations

In everyday use, these are good practical rules.

## Use XSD validation as the first validation step

XSD validation is fast, direct, and provider-aware. It is usually the first check to run after generating or importing an invoice document.

## Use KoSIT validation for XRechnung scenarios

If your workflow targets XRechnung, KoSIT validation should usually be the final validation step, because it is designed to apply more than just structural schema checks.

## Use Docuflair validation only when external validation is intended

Docuflair validation avoids a local Java validator setup, but it uploads invoice content to an external service and requires an API key. Decide explicitly whether this fits your data-protection and deployment requirements.

## Inspect the message bag, not just a single success flag

The validators are designed to give you rich feedback. Use the message bag and do not reduce the result to a single boolean too early. In particular, never interpret “no `ERROR` messages” as success without also checking for `INTERNALERROR` messages.

## Treat internal errors as an inconclusive validation run

An internal error is not a document validation result. Keep the document out of downstream processing that requires a validated invoice, retain the diagnostic messages, and retry or escalate after the technical cause has been fixed.

## Keep cleanup disabled during setup and debugging

Especially with KoSIT validation, `disableCleanup()` is extremely helpful while you are testing Java availability, download URLs, scenario packages, or report parsing.

## Remember that validator support depends on the input and configuration

The XSD validator only works meaningfully when a provider can supply a valid XSD file. The KoSIT validator works on XML input and uses its configured validation toolchain and scenarios, which in the default setup are aimed at XRechnung. The Docuflair validator requires XML input, an API key, and access to the configured remote service.

# Related documentation

- [Creating an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-document) shows where validation usually fits after document generation.
- [Reading an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-document) shows where validation usually fits in import workflows.
- [Reading an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-pdf-document) explains how to extract the embedded invoice before XML-focused validation.
- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) summarizes provider-level validation support.
- [Console commands](https://github.com/horstoeko/invoicesuite/wiki/Console-commands) documents how to select XSD, KoSIT, or Docuflair validation from the command line.
