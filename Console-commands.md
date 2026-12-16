<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [How to run the console application](#how-to-run-the-console-application)
- [Global console options](#global-console-options)
- [InvoiceSuite settings options](#invoicesuite-settings-options)
- [Available InvoiceSuite commands](#available-invoicesuite-commands)
- [`invoicesuite:providers:list`](#invoicesuiteproviderslist)
- [`invoicesuite:providers:make`](#invoicesuiteprovidersmake)
- [`invoicesuite:detect`](#invoicesuitedetect)
- [`invoicesuite:merge`](#invoicesuitemerge)
- [`invoicesuite:pdfattachmentsexport`](#invoicesuitepdfattachmentsexport)
- [`invoicesuite:validate`](#invoicesuitevalidate)
- [`invoicesuite:visualize`](#invoicesuitevisualize)
- [`invoicesuite:cache:clear`](#invoicesuitecacheclear)
- [`invoicesuite:cache:rebuild`](#invoicesuitecacherebuild)
- [Summary](#summary)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite ships with a small Symfony Console application. The console commands are useful for quick checks, batch processing, development tasks, and command-line based workflows around electronic invoice documents.

The commands are registered by `InvoiceSuiteConsoleApplication` and implemented in `src/console/commands`.

They cover these workflows:

- listing available document format providers
- creating a provider, reader, and builder scaffold
- detecting the format of an XML, JSON, or PDF invoice document
- embedding an XML or JSON invoice document into a PDF file
- exporting embedded and additional attachments from a hybrid PDF invoice document
- validating XML invoice documents with XSD, KoSIT, and/or Docuflair
- rendering XML or JSON invoice documents as PDF or HTML
- clearing and rebuilding InvoiceSuite class finder cache files

The console layer uses the same provider-based architecture as the PHP API. This means provider detection, reader creation, builder creation, validation support, and PDF support all depend on the providers available to InvoiceSuite.

# How to run the console application

After installing InvoiceSuite through Composer, the console entry point is available as Composer binary:

```sh
vendor/bin/invoicesuite list
```

When working inside the InvoiceSuite repository itself, you can also call the bundled executable directly:

```sh
php bin/invoicesuite list
```

The examples below use `vendor/bin/invoicesuite`, because that is the most common form when InvoiceSuite is used as a dependency in another project.

To inspect a command directly, use `--help`:

```sh
vendor/bin/invoicesuite invoicesuite:validate --help
```

# Global console options

All commands also support the standard Symfony Console options.

| Option | Description |
|:--|:--|
| `-h`, `--help` | Display help for the given command. |
| `--silent` | Do not output any message. |
| `-q`, `--quiet` | Only errors are displayed. All other output is suppressed. |
| `-V`, `--version` | Display the console application version. |
| `--ansi`, `--no-ansi` | Force or disable ANSI output. |
| `-n`, `--no-interaction` | Do not ask any interactive question. |
| `-v`, `-vv`, `-vvv`, `--verbose` | Increase output verbosity. |

# InvoiceSuite settings options

Commands that discover document format providers use the namespace list from `InvoiceSuiteSettings`, which defaults to `['horstoeko\invoicesuite']`. Without `-N` / `--discovery-namespace`, the configured list is retained. To include external providers or validators, supply the repeatable option:

```sh
vendor/bin/invoicesuite invoicesuite:providers:list \
    --discovery-namespace='horstoeko\invoicesuite' \
    --discovery-namespace='Acme\InvoiceSuite\Providers'
```

Supplied namespaces replace the configured list. Keep `horstoeko\invoicesuite` when built-in providers and validators should remain available, and supply these options on each CLI invocation that needs the external namespace. In application PHP code, use `InvoiceSuiteSettings::addDiscoveryNamespace()` or `addDiscoveryNamespaces()` to extend the current list instead. See [Provider discovery namespaces](https://github.com/horstoeko/invoicesuite/wiki/Configuration#provider-discovery-namespaces) for PHP configuration and resetting the default.

Commands that initialize a reader or visualizer can also set the JMS serializer cache directory with `-c` / `--cache-directory`. The value is passed to `InvoiceSuiteSettings::setSerializerCacheDirectory()` before the command performs its work. It overrides only the JMS serializer cache directory, not the common cache root or the class finder cache directory.

`InvoiceSuiteSettings::setCacheRootDirectory()` and `setClassFinderCacheDirectory()` are PHP configuration methods; there are no corresponding CLI options. Settings are process-local. A standalone console invocation does not inherit directory settings from an application bootstrap in another PHP process. Unless configured within the console process itself, the class finder cache uses `<system temporary directory>/invoicesuite/cache/classfinder`. See [Cache root directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#cache-root-directory) for the resolution rules.

| Option | Available for |
|:--|:--|
| `-N`, `--discovery-namespace` | `providers:list`, `detect`, `merge`, `pdfattachmentsexport`, `validate`, `visualize`, `cache:rebuild` |
| `-c`, `--cache-directory` | `detect`, `pdfattachmentsexport`, `visualize` |

# Available InvoiceSuite commands

| Command | Description |
|:--|:--|
| `invoicesuite:providers:list` | Lists all available document format providers. |
| `invoicesuite:providers:make` | Generates a provider, reader, and builder scaffold. |
| `invoicesuite:detect` | Detects the format of a given file. |
| `invoicesuite:merge` | Embeds an XML or JSON invoice document into a PDF file. |
| `invoicesuite:pdfattachmentsexport` | Exports attachments from a hybrid PDF invoice document. |
| `invoicesuite:validate` | Validates XML invoices or the embedded invoice XML from PDF documents with XSD, KoSIT, and/or Docuflair. |
| `invoicesuite:visualize` | Visualizes an XML or JSON invoice document as PDF or HTML. |
| `invoicesuite:cache:clear` | Clears InvoiceSuite class finder cache files. |
| `invoicesuite:cache:rebuild` | Rebuilds InvoiceSuite class finder cache files. |

# `invoicesuite:providers:list`

Lists all available document format providers known to InvoiceSuite.

This command is useful when you want to check which provider unique IDs are currently available and whether a provider exposes PDF support or XSD validation support.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:providers:list [options]
```

## Arguments

This command has no command-specific arguments.

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--output-json` | - | none | `false` | Outputs the result as JSON instead of a table. |
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces. |

## Output

Without `--output-json`, the command prints a table with these columns:

| Column | Description |
|:--|:--|
| `Provider` | Provider unique ID. |
| `Description` | Short provider description. |
| `Version` | Provider version. |
| `Content-Type` | Provider content type, for example XML or JSON. |
| `PDF` | Indicates whether PDF embedding support is available. |
| `XSD` | Indicates whether XSD validation support is available. |

With `--output-json`, every provider item contains these fields:

| Field | Description |
|:--|:--|
| `id` | Provider unique ID. |
| `description` | Short provider description. |
| `version` | Provider version. |
| `contentType` | Provider content type. |
| `pdfSupportAvailable` | Whether PDF support is available. |
| `xsdValidationAvailable` | Whether XSD validation support is available. |

## Examples

List providers as table:

```sh
vendor/bin/invoicesuite invoicesuite:providers:list
```

List providers as JSON:

```sh
vendor/bin/invoicesuite invoicesuite:providers:list --output-json
```

# `invoicesuite:providers:make`

Generates a scaffold for a new custom provider.

The command creates three PHP files in the target directory:

- the provider class
- the reader class
- the builder class

The generated provider extends `InvoiceSuiteAbstractDocumentFormatProvider`. The generated reader extends `InvoiceSuiteAbstractDocumentFormatReader`. The generated builder extends `InvoiceSuiteAbstractDocumentFormatBuilder`.

The scaffold is intentionally only a starting point. The generated classes still contain TODO sections for the format-specific behavior.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:providers:make [options] [--] <namespace> <directory> <provider-class>
```

## Arguments

| Argument | Required | Description |
|:--|:--:|:--|
| `namespace` | yes | Target PHP namespace for the generated classes. |
| `directory` | yes | Target directory. The directory is created automatically if it does not exist. |
| `provider-class` | yes | Provider class name without namespace. |

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--unique-id` | - | optional string | Lowercase provider class name | Provider unique ID returned by the generated provider. |
| `--description` | - | optional string | Lowercase provider class name | Provider description returned by the generated provider. |
| `--force` | `-f` | none | `false` | Overwrites existing target files. |

## Generated filenames

For a provider class named `MyInvoiceProvider`, the command writes these files:

```text
MyInvoiceProvider.php
MyInvoiceProviderReader.php
MyInvoiceProviderBuilder.php
```

## Examples

Create a provider scaffold:

```sh
vendor/bin/invoicesuite invoicesuite:providers:make \
    'Acme\InvoiceSuite\Providers' \
    src/InvoiceSuite/Providers \
    AcmeInvoiceProvider \
    --unique-id=acmeinvoice \
    --description='ACME invoice provider'
```

Overwrite already existing scaffold files:

```sh
vendor/bin/invoicesuite invoicesuite:providers:make \
    'Acme\InvoiceSuite\Providers' \
    src/InvoiceSuite/Providers \
    AcmeInvoiceProvider \
    --unique-id=acmeinvoice \
    --description='ACME invoice provider' \
    --force
```

The generated provider classes must be present in the application's Composer class map. An explicit class-map entry ensures discovery without requiring an optimized autoloader. For the example above, the application's `composer.json` can contain:

```json
{
    "autoload": {
        "classmap": [
            "src/InvoiceSuite/Providers/"
        ]
    }
}
```

After adding or changing provider classes, refresh Composer autoloading:

```sh
composer dump-autoload
```

If you want to rebuild the InvoiceSuite class finder cache immediately, run:

```sh
vendor/bin/invoicesuite invoicesuite:cache:rebuild --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='Acme\InvoiceSuite\Providers'
```

A final provider check is usually helpful:

```sh
vendor/bin/invoicesuite invoicesuite:providers:list --discovery-namespace='horstoeko\invoicesuite' --discovery-namespace='Acme\InvoiceSuite\Providers'
```

# `invoicesuite:detect`

Detects the invoice document format of a given file.

The command accepts XML, JSON, and PDF files. For XML and JSON input, it uses `InvoiceSuiteDocumentReader`. For PDF input, it uses `InvoiceSuitePdfDocumentReader` and also reports information about the embedded invoice attachment and additional PDF attachments.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:detect [options] [--] <input-file>
```

## Arguments

| Argument | Required | Description |
|:--|:--:|:--|
| `input-file` | yes | File to detect the format of. |

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--output-json` | - | none | `false` | Outputs the result as JSON instead of a table. |
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces. |
| `--cache-directory` | `-c` | optional string | none | Sets the cache directory for the internal JMS serializer. |

## Output

For XML and JSON input, the table output contains:

| Info | Description |
|:--|:--|
| `ID` | Detected provider unique ID. |
| `Description` | Detected provider description. |
| `Error` | `no` if detection succeeded. |

For PDF input, additional information is shown:

| Info | Description |
|:--|:--|
| `Document Attachment name` | Filename of the embedded invoice document attachment. |
| `Document Attachment type` | MIME type of the embedded invoice document attachment. |
| `Additional attachments` | Number of additional PDF attachments. |
| `Attachment name` | Filename of an additional attachment. |
| `Attachment type` | MIME type of an additional attachment. |

With `--output-json`, the JSON output for structured invoice content contains `id`, `description`, and `error`.

For PDF files, the JSON output additionally contains `documentAttachmentName`, `documentAttachmentMimeType`, `noOfAdditionalAttachments`, and `additionalAttachments`.

## Examples

Detect a structured invoice document (XML example):

```sh
vendor/bin/invoicesuite invoicesuite:detect invoice.xml
```

Detect a hybrid PDF invoice document:

```sh
vendor/bin/invoicesuite invoicesuite:detect invoice.pdf
```

Return JSON output:

```sh
vendor/bin/invoicesuite invoicesuite:detect invoice.pdf --output-json
```

# `invoicesuite:merge`

Embeds an XML or JSON invoice document into a PDF file and writes a new target PDF file.

The command uses `InvoiceSuitePdfDocumentBuilder::createFromDocumentContentAndPdfFile(...)`. The matching provider is detected from the invoice document content. PDF embedding therefore depends on the detected provider exposing PDF support.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:merge [options] [--] <document-file> <pdf-file> <output-file>
```

## Arguments

| Argument | Required | Description |
|:--|:--:|:--|
| `document-file` | yes | XML or JSON invoice document to embed. |
| `pdf-file` | yes | Base PDF file. |
| `output-file` | yes | Target PDF file. Parent directories are created automatically if needed. |

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--force` | `-f` | none | `false` | Overwrites the target PDF file if it already exists. |
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces. |

## Important details

The target file must not already exist unless `--force` is used.

## Examples

Embed a structured invoice document into a base PDF:

```sh
vendor/bin/invoicesuite invoicesuite:merge invoice.xml invoice-base.pdf invoice-final.pdf
```

Overwrite the target PDF if it already exists:

```sh
vendor/bin/invoicesuite invoicesuite:merge invoice.xml invoice-base.pdf invoice-final.pdf --force
```


# `invoicesuite:pdfattachmentsexport`

Exports attachments from a hybrid PDF invoice document.

The command reads the PDF with `InvoiceSuitePdfDocumentReader` and exports all attachments that are exposed by the reader:

- the embedded invoice document attachment, if available
- all additional PDF attachments, if available

By default, the attachments are written as separate files into the target directory. Alternatively, the command can create JSON output. The JSON file name is derived from the input PDF file name.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:pdfattachmentsexport [options] [--] <input-file> <target-directory>
```

## Arguments

| Argument | Required | Description |
|:--|:--:|:--|
| `input-file` | yes | Hybrid PDF invoice document to read. The file must exist and must be a PDF file. |
| `target-directory` | yes | Target directory for exported attachment files or for the generated JSON export file. The directory is created automatically if it does not exist. |

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--output-json` | - | required string | `0` | Controls JSON output. Allowed values are `0`, `1`, `2`, and `3`. |
| `--force` | `-f` | none | `false` | Overwrites target files if they already exist. |
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces. |
| `--cache-directory` | `-c` | optional string | none | Sets the cache directory for the internal JMS serializer. |

## JSON output modes

| Value | Behavior |
|:--:|:--|
| `0` | No JSON output. Attachments are exported as files into the target directory. |
| `1` | Writes a JSON file into the target directory. |
| `2` | Prints the JSON output to the console. |
| `3` | Writes a JSON file into the target directory and also prints the JSON output to the console. |

Any other value is rejected.

## File output

Without JSON output, exported files are written to the target directory. The generated filenames contain the attachment index, the attachment type, and the original attachment filename.

The attachment type is either `invoice` for the embedded invoice document attachment or `additional` for additional PDF attachments.

Existing target files are not overwritten unless `--force` is used.

## JSON output

With `--output-json=1`, the command writes a JSON file into the target directory. The JSON file name is based on the input PDF file name:

```text
invoice.pdf -> invoice.json
```

Each JSON item contains these fields:

| Field | Description |
|:--|:--|
| `type` | Attachment type. The value is `invoice` or `additional`. |
| `index` | Attachment index. |
| `filename` | Original attachment filename from the PDF. |
| `mimeType` | Attachment MIME type from the PDF. |
| `content` | Base64-encoded attachment content. |

When `--output-json=2` is used, the JSON is printed to the console instead of being written to a file.

When `--output-json=3` is used, both outputs are created.

Existing JSON files are not overwritten unless `--force` is used.

## Examples

Export all attachments as files:

```sh
vendor/bin/invoicesuite invoicesuite:pdfattachmentsexport invoice.pdf var/attachments
```

Overwrite existing attachment files:

```sh
vendor/bin/invoicesuite invoicesuite:pdfattachmentsexport invoice.pdf var/attachments --force
```

Export attachments to a JSON file:

```sh
vendor/bin/invoicesuite invoicesuite:pdfattachmentsexport invoice.pdf var/attachments --output-json=1
```

Print JSON output to the console:

```sh
vendor/bin/invoicesuite invoicesuite:pdfattachmentsexport invoice.pdf var/attachments --output-json=2
```

Write JSON to a file and also print it to the console:

```sh
vendor/bin/invoicesuite invoicesuite:pdfattachmentsexport invoice.pdf var/attachments --output-json=3
```

# `invoicesuite:validate`

Validates an XML invoice document or the embedded invoice XML from a supported hybrid PDF with XSD, KoSIT, and/or Docuflair validation.

For PDF input, the command extracts the invoice XML through `InvoiceSuitePdfDocumentReader` before validating it. The bundled validators remain XML-focused; recognizing JSON input does not provide JSON validation. For JSON-based custom formats, use a format-specific validation path outside this command unless the provider exposes a compatible XML validation workflow.

The command treats messages with severity `ERROR` and `INTERNALERROR` as blocking. A validator result is successful only when its message bag contains neither severity. If any selected validator reports an `ERROR` or `INTERNALERROR`, the command marks that validator as `invalid` and returns a failure exit code.

The `invalid` status describes the overall validation attempt and does not always mean that the invoice document itself violates a validation rule:

- `ERROR` means that the document did not pass the selected validation rules.
- `INTERNALERROR` means that the validation run could not be completed or evaluated reliably because of a technical problem. The document's validity is unknown.

Inspect the separate counts and message lists to distinguish both cases. If both severities occur, handle the internal error first because the validation findings may be incomplete. See [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) for the corresponding PHP API.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:validate [options] [--] <input-file>
```

## Arguments

| Argument | Required | Description |
|:--|:--:|:--|
| `input-file` | yes | XML invoice or PDF with an embedded XML invoice. JSON input is recognized, but the bundled validators require XML. |

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--output-json` | - | none | `false` | Outputs the validation result as JSON instead of table and message output. |
| `--hide-messages` | - | none | `false` | Do not output validator messages (table-output mode only). |
| `--validator` | - | required string | `all` | Validator to use. Allowed values are `all`, `xsd`, `kosit`, and `docuflair`. |
| `--xsd-file` | - | required string | none | Uses a custom XSD file for XSD validation. |
| `--kosit-base-directory` | - | required string | none | Base directory for KoSIT validator downloads and temporary files. |
| `--kosit-keep-files` | - | none | `false` | Keeps KoSIT validator downloads and temporary files. |
| `--kosit-remote-host` | - | required string | none | Remote KoSIT validator host. |
| `--kosit-remote-port` | - | required integer | `0` | Remote KoSIT validator port. |
| `--docuflair-base-url` | - | required string | none | Overrides the Docuflair API base URL. Without this option, the validator default `https://invoice.docuflair.com` is used. |
| `--docuflair-api-key` | - | required string | none | Sets the personal API key required for Docuflair validation. |
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces. |

## Validator selection

| Value | Behavior |
|:--|:--|
| `all` | Runs XSD, KoSIT, and Docuflair validation. |
| `xsd` | Runs only XSD validation. |
| `kosit` | Runs only KoSIT validation. |
| `docuflair` | Runs only Docuflair validation. |

Any other value is rejected.

Docuflair validation requires `--docuflair-api-key`. Because `all` is the default, an invocation with `--validator=all` also requires that option. Without an API key, the Docuflair validator adds an `INTERNALERROR` message and the command returns exit code `1`.

## Exit code

For a completed command invocation, the validation result controls the exit code as follows:

| Exit code | Meaning |
|:--|:--|
| `0` | Every selected validator completed without `ERROR` or `INTERNALERROR` messages. |
| `1` | At least one selected validator reported an `ERROR` or `INTERNALERROR` message. |

Warnings and informational messages do not affect the exit code. With `--validator=all`, a blocking message from XSD, KoSIT, or Docuflair validation is enough to return exit code `1`.

## Output

Without `--output-json`, each selected validator prints a table with:

| Column | Description |
|:--|:--|
| `Validator` | Validator name, for example `XSD`, `KoSIT`, or `Docuflair`. |
| `Info` | Result field: status, errors, internal errors, warnings, or infos. |
| `Value` | Result value. |

The table reports `Errors` and `Internal Errors` separately. After the table, all messages from the validator message bag are printed line by line together with their severity.

With `--output-json`, the command prints one single JSON document followed by a line break. Table output and individual message lines are not printed in this mode.

The top-level object contains one property for each selected validator. The possible top-level properties are `xsd`, `kosit`, and `docuflair`.

When `--validator=all` is used, the JSON document contains all three validator results in the same output.

Each validator result contains these fields:

| Field | Description |
|:--|:--|
| `status` | `valid` when neither `ERROR` nor `INTERNALERROR` messages exist, otherwise `invalid`. |
| `errors` | Number of `ERROR` messages. |
| `internalerrors` | Number of `INTERNALERROR` messages. |
| `warnings` | Number of warning messages. |
| `infos` | Number of info messages. |
| `errormessages` | Error message list. |
| `internalerrormessages` | Internal-error message list. |
| `warningmessages` | Warning message list. |
| `infomessages` | Info message list. |

Each JSON message exposes its additional data as `messageAdditionalData`. Individual validation findings from XSD, KoSIT, and Docuflair use the same six fields and type-specific defaults. See [Validation finding metadata](https://github.com/horstoeko/invoicesuite/wiki/Validation#validation-finding-metadata).

For automated processing, evaluate `status` or the process exit code first. When the result is `invalid`, use `errors` and `internalerrors` to decide whether the document failed validation, the validation run failed technically, or both conditions occurred. The corresponding message lists provide the details for logging or diagnostics.

## XSD examples

Validate with the default XSD resolution:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml --validator=xsd
```

Validate with a custom XSD file:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=xsd \
    --xsd-file=schema/custom-invoice.xsd
```

Return JSON output for XSD validation:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml --validator=xsd --output-json
```

In this case, the JSON document contains only the `xsd` result object.

## KoSIT examples

Validate with KoSIT and a custom base directory:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=kosit \
    --kosit-base-directory=var/kosit
```

Keep downloaded and temporary KoSIT files:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=kosit \
    --kosit-base-directory=var/kosit \
    --kosit-keep-files
```

Use a remote KoSIT validator:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=kosit \
    --kosit-remote-host=127.0.0.1 \
    --kosit-remote-port=8080
```

## Docuflair examples

Validate with the default Docuflair base URL:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=docuflair \
    --docuflair-api-key="$DOCUFLAIR_API_KEY"
```

Use a different Docuflair-compatible base URL:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=docuflair \
    --docuflair-base-url=https://validator.example.org \
    --docuflair-api-key="$DOCUFLAIR_API_KEY"
```

The invoice XML is uploaded to the configured service. Keep the API key out of scripts and source control, and use this validator only when the external transfer is permitted.

## Combined examples

Run XSD, KoSIT, and Docuflair validation together:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=all \
    --docuflair-api-key="$DOCUFLAIR_API_KEY"
```

Return one JSON document containing all three validator results:

```sh
vendor/bin/invoicesuite invoicesuite:validate invoice.xml \
    --validator=all \
    --docuflair-api-key="$DOCUFLAIR_API_KEY" \
    --output-json
```

In this case, the JSON document contains the `xsd`, `kosit`, and `docuflair` result objects.

# `invoicesuite:visualize`

Renders an XML or JSON invoice document as human-readable PDF or HTML output.

The command uses `InvoiceSuiteVisualizer::createFromFile(...)`. If no custom template is given, the built-in default template is used.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:visualize [options] [--] <input-file> <output-file>
```

## Arguments

| Argument | Required | Description |
|:--|:--:|:--|
| `input-file` | yes | XML or JSON invoice document to visualize. |
| `output-file` | yes | Target PDF or HTML file. Parent directories are created automatically if needed. |

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--format` | - | required string | `pdf` | Output format. Allowed values are `pdf` and `html`. |
| `--template` | - | required string | none | Uses a custom visualizer template file. |
| `--pdf-font-directory` | - | required string, repeatable | none | Adds a directory where the PDF engine searches for fonts. PDF only. |
| `--pdf-font-data` | - | required string, repeatable | none | Adds a font definition in the form `name:style:filename`. PDF only. |
| `--pdf-font-default` | - | required string | none | Sets the default PDF font. PDF only. |
| `--pdf-paper-size` | - | required string | `A4` | Sets the PDF paper size, for example `A4`, `A5` or `Letter`. PDF only. |
| `--pdf-orientation` | - | required string | `P` | Sets the PDF orientation. Allowed values are `P` and `L`. PDF only. |
| `--embed` | - | none | `false` | Embed XML or JSON invoice document to target file (PDF only) |
| `--force` | `-f` | none | `false` | Overwrites the target file if it already exists. |
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces. |
| `--cache-directory` | `-c` | optional string | none | Sets the cache directory for the internal JMS serializer. |

## Format selection

| Value | Behavior |
|:--|:--|
| `pdf` | Renders a PDF file. |
| `html` | Renders an HTML file. |

Any other value is rejected.

## PDF page setup

For PDF output, `--pdf-paper-size` and `--pdf-orientation` are passed to the internal `InvoiceSuiteVisualizer` PDF configuration. The command combines both values into the mPDF format notation used by `InvoiceSuiteVisualizer::setPdfPaperSize(...)`, for example `A4-P` or `A5-L`.

## PDF font setup

Additional fonts can be configured with repeatable `--pdf-font-directory` and `--pdf-font-data` options. Font data uses the form `name:style:filename`, matching `InvoiceSuiteVisualizer::addPdfFontData(...)`. Common style keys are `R`, `B`, `I` and `BI`.

The font file name is usually relative to one of the configured font directories. Use `--pdf-font-default` when the added font should be used as the default PDF font.

## Examples

Render a PDF with the default template:

```sh
vendor/bin/invoicesuite invoicesuite:visualize invoice.xml invoice-preview.pdf
```

Render HTML with the default template:

```sh
vendor/bin/invoicesuite invoicesuite:visualize invoice.xml invoice-preview.html --format=html
```

Render with a custom template:

```sh
vendor/bin/invoicesuite invoicesuite:visualize invoice.xml invoice-preview.pdf \
    --template=templates/invoice-visualization.php
```

Render a landscape PDF with a different paper size:

```sh
vendor/bin/invoicesuite invoicesuite:visualize invoice.xml invoice-preview.pdf \
    --pdf-paper-size=A5 \
    --pdf-orientation=L
```

Render a PDF with an additional font directory and a custom default font:

```sh
vendor/bin/invoicesuite invoicesuite:visualize invoice.xml invoice-preview.pdf \
    --pdf-font-directory=/path/to/fonts \
    --pdf-font-data=frutiger:R:Frutiger-Normal.ttf \
    --pdf-font-data=frutiger:I:FrutigerObl-Normal.ttf \
    --pdf-font-default=frutiger
```

Overwrite the target file if it already exists:

```sh
vendor/bin/invoicesuite invoicesuite:visualize invoice.xml invoice-preview.pdf --force
```

# `invoicesuite:cache:clear`

Clears InvoiceSuite class finder cache files.

This command is useful after adding, removing, or changing custom providers when you want to refresh InvoiceSuite's cached class discovery data manually. It removes readable `*.cache` files from the class finder cache directory resolved in the console process. It does not clear the JMS serializer cache or cache files in other directories.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:cache:clear
```

## Arguments

This command has no command-specific arguments.

## Options

This command has no command-specific options.

## Examples

Clear InvoiceSuite class finder cache files:

```sh
vendor/bin/invoicesuite invoicesuite:cache:clear
```

# `invoicesuite:cache:rebuild`

Rebuilds InvoiceSuite class finder cache files.

The command first clears the existing class finder cache files in the resolved directory. Afterwards, it resolves document format providers within the configured discovery namespaces and writes a fresh class finder cache file. It does not prebuild validator discovery cache entries.

This command is useful after adding, removing, or changing custom providers when you want to make sure the provider discovery cache is recreated immediately.

The JMS serializer cache is still created by the serializer itself when invoice documents are read or written.

## Usage

```sh
vendor/bin/invoicesuite invoicesuite:cache:rebuild [options]
```

## Arguments

This command has no command-specific arguments.

## Options

| Option | Shortcut | Value | Default | Description |
|:--|:--|:--|:--|:--|
| `--discovery-namespace` | `-N` | optional string, repeatable | none | Restricts provider discovery to the supplied namespace or namespaces before rebuilding the class finder cache. |

## Examples

Rebuild InvoiceSuite class finder cache files:

```sh
vendor/bin/invoicesuite invoicesuite:cache:rebuild
```

# Summary

The console commands are thin command-line entry points around the same core APIs used by InvoiceSuite itself:

- `invoicesuite:providers:list` helps inspect provider availability.
- `invoicesuite:providers:make` creates the required provider, reader, and builder class scaffold for custom formats.
- `invoicesuite:detect` checks which provider can read a structured invoice document or hybrid PDF invoice document.
- `invoicesuite:merge` creates a hybrid PDF invoice document from structured invoice content and a base PDF.
- `invoicesuite:pdfattachmentsexport` exports invoice and additional attachments from a hybrid PDF invoice document.
- `invoicesuite:validate` runs XSD, KoSIT, and/or Docuflair validation.
- `invoicesuite:visualize` creates human-readable PDF or HTML output from an electronic invoice document.
- `invoicesuite:cache:clear` clears InvoiceSuite class finder cache files.
- `invoicesuite:cache:rebuild` clears and rebuilds InvoiceSuite class finder cache files.

For application code, the PHP API remains the primary integration point. The console commands are useful for manual checks, automation, CI jobs, and development workflows around the supported providers and document formats.

# Related documentation

- [Available providers](https://github.com/horstoeko/invoicesuite/wiki/Available-providers) explains the provider IDs listed by `invoicesuite:providers:list`.
- [Implementing a custom provider](https://github.com/horstoeko/invoicesuite/wiki/Implementing-a-custom-provider) expands on `invoicesuite:providers:make` and class-finder cache behavior.
- [Validation](https://github.com/horstoeko/invoicesuite/wiki/Validation) explains the validator concepts behind `invoicesuite:validate`.
- [Visualization](https://github.com/horstoeko/invoicesuite/wiki/Visualization) explains the rendering concepts behind `invoicesuite:visualize`.
