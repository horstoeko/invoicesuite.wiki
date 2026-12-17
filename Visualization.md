<!-- omit in toc -->
# Table of Contents

- [Overview](#overview)
- [What the visualization layer does](#what-the-visualization-layer-does)
- [Creating a visualizer](#creating-a-visualizer)
- [Rendering HTML markup](#rendering-html-markup)
- [Rendering PDF output](#rendering-pdf-output)
- [Working with templates and renderers](#working-with-templates-and-renderers)
  - [File template renderer](#file-template-renderer)
  - [String template renderer](#string-template-renderer)
  - [Laravel renderer](#laravel-renderer)
- [Implementing your own renderer](#implementing-your-own-renderer)
- [Customizing PDF generation](#customizing-pdf-generation)
  - [Paper size](#paper-size)
  - [Fonts](#fonts)
  - [Visualizer cache directory](#visualizer-cache-directory)
  - [Pre-init callback](#pre-init-callback)
  - [Post-init callback](#post-init-callback)
- [Using the built-in default template](#using-the-built-in-default-template)
- [Practical examples](#practical-examples)
  - [Example 1: render a PDF from an existing invoice document file](#example-1-render-a-pdf-from-an-existing-invoice-document-file)
  - [Example 2: render HTML right after creating an invoice](#example-2-render-html-right-after-creating-an-invoice)
  - [Example 3: render with a custom PHP template file](#example-3-render-with-a-custom-php-template-file)
  - [Example 4: render in Laravel with a Blade view](#example-4-render-in-laravel-with-a-blade-view)
- [When to use visualization and when not to](#when-to-use-visualization-and-when-not-to)
- [Summary](#summary)
- [Related documentation](#related-documentation)

# Overview

InvoiceSuite contains a dedicated visualization layer in `src/visualizers`.

Its purpose is simple: it takes an electronic invoice document that has already been created or read by InvoiceSuite and turns it into a human-readable representation.

In practice, this means:

- structured invoice document in, currently XML or JSON
- `InvoiceSuiteDocumentReader` internally
- HTML markup out, or
- PDF out

The central entry point is:

```php
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;
```

The visualization layer is a convenience layer on top of the reader and builder APIs. It does **not** replace the normal document creation or reading workflow. It also does **not** create a hybrid PDF with an embedded machine-readable invoice document. That is the job of `InvoiceSuitePdfDocumentBuilder`.

# What the visualization layer does

The visualizer always works with an `InvoiceSuiteDocumentReader` internally.

That means you can start from different input forms:

- an existing `InvoiceSuiteDocumentReader`
- an `InvoiceSuiteDocumentBuilder`
- raw structured invoice content
- a document file on disk

Internally, the visualizer converts those inputs into a reader and then passes that reader into a renderer.

This is an important design detail because your template code works against the same reader API that is used elsewhere in the library. The template is therefore not tied to one provider-specific serialized model. It asks the reader for document data through methods like:

- `getDocumentNo(...)`
- `getDocumentDate(...)`
- `getDocumentBuyerName(...)`
- `firstDocumentPosition()` / `nextDocumentPosition()`
- `getDocumentPositionProductDetails(...)`
- `getDocumentSummation(...)`

This makes the visualization layer format-neutral as long as the underlying reader can provide the requested information.

# Creating a visualizer

`InvoiceSuiteVisualizer` offers four static factory methods.

```php
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

InvoiceSuiteVisualizer::createFromDocumentReader($reader);
InvoiceSuiteVisualizer::createFromDocumentBuilder($builder);
InvoiceSuiteVisualizer::createFromContent($documentContent);
InvoiceSuiteVisualizer::createFromFile(__DIR__ . '/invoice.xml');
```

These methods are meant for different application styles.

`createFromDocumentReader(...)` is the best choice if you already read a document and want to render it.

`createFromDocumentBuilder(...)` is convenient if you just created a document and want to generate a visual representation immediately afterwards.

`createFromContent(...)` is useful in service-oriented applications that work with serialized invoice strings.

`createFromFile(...)` is useful in scripts, command-line tools, or batch jobs where the invoice document is already stored on disk.

A very small example looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$visualizer = InvoiceSuiteVisualizer::createFromDocumentReader($reader);
```

At this point, the visualizer exists, but it still needs a renderer and a template before it can generate markup.

# Rendering HTML markup

The most direct output method is:

```php
$markup = $visualizer->renderMarkup();
```

This returns HTML as a string.

That is useful if you want to:

- return the markup in an HTTP response
- store the HTML somewhere else
- post-process it before PDF generation
- debug the template output before involving the PDF engine

A complete minimal example with the built-in default template looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$visualizer = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setDefaultTemplate();

$html = $visualizer->renderMarkup();

file_put_contents(__DIR__ . '/invoice-preview.html', $html);
```

This is often the best starting point when you develop your own template, because HTML is much easier to inspect than PDF.

# Rendering PDF output

The visualizer can also turn the rendered markup into a PDF via mPDF.

There are two output methods:

```php
$pdfContent = $visualizer->renderPdf();
$visualizer->renderPdfFile(__DIR__ . '/invoice.pdf');
```

`renderPdf()` returns the final PDF as a string. This is useful if you want to stream the PDF to a browser, upload it to object storage, or attach it to an email without writing it to a local file first.

`renderPdfFile(...)` writes the generated PDF directly to disk.

A typical example looks like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setDefaultTemplate()
    ->renderPdfFile(__DIR__ . '/invoice.pdf');
```

Remember that this produces a normal human-readable PDF from the invoice data. It does **not** embed the machine-readable invoice document back into the PDF. If you need a hybrid PDF with an embedded invoice document, use the dedicated PDF builder documented separately.

# Working with templates and renderers

The visualizer separates two concepts:

- the **renderer**
- the **template**

The renderer defines **how** a template is resolved and rendered.
The template defines **what** markup is generated.

The public methods for this part are:

```php
$visualizer->setRenderer($renderer);
$visualizer->setTemplate($template);
$visualizer->setDefaultTemplate();
```

`setDefaultTemplate()` is the easiest way to get started. It switches to the file-based renderer and uses the built-in template from `src/visualizers/templates/default.tmpl`.

For custom setups, you choose a renderer explicitly and then pass the matching template value.

## File template renderer

The default renderer class is:

```php
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerFileTemplateRenderer;
```

It expects `setTemplate(...)` to receive a path to a readable template file.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerFileTemplateRenderer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$visualizer = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setRenderer(new InvoiceSuiteVisualizerFileTemplateRenderer())
    ->setTemplate(__DIR__ . '/templates/invoice.php');

$html = $visualizer->renderMarkup();
```

Inside such a template file, the variable `$document` is available and contains the `InvoiceSuiteDocumentReader`.

A tiny example template could look like this:

```html
<?php
/** @var \horstoeko\invoicesuite\InvoiceSuiteDocumentReader $document */
$document->getDocumentNo($documentNo);
$document->getDocumentDate($documentDate);
$document->getDocumentBuyerName($buyerName);
?>

<h1>Invoice <?php echo $documentNo; ?></h1>
<p>Date: <?php echo $documentDate?->format('Y-m-d'); ?></p>
<p>Buyer: <?php echo $buyerName; ?></p>
```

The file renderer is the most flexible option if you want to build your own PHP-based templates around the reader API.

## String template renderer

The string renderer class is:

```php
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerStringTemplateRenderer;
```

It treats the template as a non-empty string and returns that string unchanged.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerStringTemplateRenderer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$html = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setRenderer(new InvoiceSuiteVisualizerStringTemplateRenderer())
    ->setTemplate('<h1>Invoice preview</h1><p>This is static markup.</p>')
    ->renderMarkup();
```

This renderer is useful when your HTML is already prepared elsewhere and you only want to pass it through the visualizer pipeline. It is **not** meant for dynamic PHP template execution.

## Laravel renderer

For Laravel applications, InvoiceSuite provides:

```php
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerLaravelRenderer;
```

This renderer uses Laravel's `view()` helper and expects the template name to be a Blade view name.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerLaravelRenderer;

$reader = InvoiceSuiteDocumentReader::createFromFile(storage_path('app/invoice.xml'));

$html = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setRenderer(new InvoiceSuiteVisualizerLaravelRenderer())
    ->setTemplate('invoices.preview')
    ->renderMarkup();
```

In the Blade view, the reader is available as `$document`.

That means you can do things like this:

```blade
@php
    $document->getDocumentNo($documentNo);
    $document->getDocumentBuyerName($buyerName);
@endphp

<h1>Invoice {{ $documentNo }}</h1>
<p>Buyer: {{ $buyerName }}</p>
```

This renderer only makes sense in a Laravel environment where the `view()` helper exists.

# Implementing your own renderer

You are not limited to the built-in renderer implementations. If your project needs a different rendering strategy, you can implement your own renderer class and attach it with `setRenderer(...)`.

The base class for custom renderers is:

```php
use horstoeko\invoicesuite\visualizers\abstracts\InvoiceSuiteVisualizerAbstractRenderer;
```

A custom renderer is useful when, for example, you want to:

- integrate another template engine
- load templates from a database or remote storage
- preprocess the reader data before rendering
- enforce application-specific rendering conventions

A custom renderer implements both `templateExists(string $template): bool` and `render(InvoiceSuiteDocumentReader $documentReader, string $template): string`. This example accepts the template identifier `invoice-preview`:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\abstracts\InvoiceSuiteVisualizerAbstractRenderer;

class MyCustomRenderer extends InvoiceSuiteVisualizerAbstractRenderer
{
    /**
     * {@inheritDoc}
     */
    public function templateExists(string $template): bool
    {
        return 'invoice-preview' === $template;
    }

    /**
     * {@inheritDoc}
     */
    public function render(InvoiceSuiteDocumentReader $documentReader, string $template): string
    {
        $documentReader->getDocumentNo($documentNo);

        return sprintf(
            "<h1>Invoice %s</h1><p>Rendered by a custom renderer.</p>",
            htmlspecialchars((string)$documentNo, ENT_QUOTES, "UTF-8")
        );
    }
}
```

You can then use your renderer like this:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$html = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setRenderer(new MyCustomRenderer())
    ->setTemplate('invoice-preview')
    ->renderMarkup();
```

If the built-in file, string, or Laravel renderers do not fit your application architecture, `InvoiceSuiteVisualizerAbstractRenderer` is the intended extension point.

# Customizing PDF generation

The PDF generation part is intentionally compact, but it still provides useful extension points.

The most important PDF-related methods are:

```php
$visualizer->addPdfFontDirectory($directory);
$visualizer->addPdfFontData($name, $style, $filename);
$visualizer->setPdfFontDefault($font);
$visualizer->setPdfPaperSize('A4-P');
$visualizer->setPdfPreInitCallback($callback);
$visualizer->setPdfPostInitCallback($callback);
```

## Paper size

`setPdfPaperSize(...)` accepts values in the format `<Format>-<Orientation>`, for example:

- `A4-P`
- `A4-L`
- `Letter-P`

Example:

```php
$visualizer->setPdfPaperSize('A4-L');
```

If the value does not match the expected pattern, the current paper size remains unchanged.

## Fonts

The visualizer supports additional font directories and font definitions for mPDF.

Example:

```php
$visualizer
    ->addPdfFontDirectory(__DIR__ . '/fonts')
    ->addPdfFontData('frutiger', 'R', 'Frutiger-Normal.ttf')
    ->addPdfFontData('frutiger', 'I', 'FrutigerObl-Normal.ttf')
    ->setPdfFontDefault('frutiger');
```

This is useful when your invoice template must use a corporate font or when you need font support beyond the default mPDF setup.

## Visualizer cache directory

By default, the visualizer uses `<system temporary directory>/invoicesuite/cache/visualizer` as the mPDF `tempDir`. Configure the common cache root or override the visualizer directory before rendering PDF output:

```php
use horstoeko\invoicesuite\InvoiceSuiteSettings;

InvoiceSuiteSettings::setVisualizerCacheDirectory(__DIR__ . '/cache/visualizer');
```

mPDF creates and manages its own subdirectories within this writable directory. See [Visualizer cache directory](https://github.com/horstoeko/invoicesuite/wiki/Configuration#visualizer-cache-directory) for the configuration rules.

## Pre-init callback

The pre-init callback lets you change the mPDF configuration array **before** the mPDF instance is created.

Example:

```php
$visualizer->setPdfPreInitCallback(
    function (array $config, InvoiceSuiteVisualizer $visualizer): array {
        $config['margin_left'] = 20;
        $config['margin_right'] = 20;
        $config['margin_top'] = 15;

        return $config;
    }
);
```

This is the right hook if you want to modify low-level mPDF options, including overriding the resolved `tempDir`.

## Post-init callback

The post-init callback runs **after** the mPDF instance has been created.

Example:

```php
use Mpdf\Mpdf;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$visualizer->setPdfPostInitCallback(
    function (Mpdf $pdf, InvoiceSuiteVisualizer $visualizer): void {
        $pdf->SetTitle('Invoice Preview');
        $pdf->SetAuthor('InvoiceSuite');
    }
);
```

This is useful when you want to call mPDF methods directly after initialization.

# Using the built-in default template

InvoiceSuite ships with a default template in:

```text
src/visualizers/templates/default.tmpl
```

This template is a good reference implementation because it demonstrates how to work with the reader API in a renderer template.

It shows, among other things, how to:

- read buyer information
- output document number and date
- iterate through invoice positions
- render position notes
- render gross and net prices
- render line-level tax data
- render document-level allowances and logistic service charges
- render document totals and VAT breakdown
- render payment terms

That makes the default template useful in two different ways:

- as a ready-to-use template for simple previews
- as a starting point for your own custom template

A simple example based on the built-in template is:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$visualizer = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setDefaultTemplate();

$html = $visualizer->renderMarkup();
$visualizer->renderPdfFile(__DIR__ . '/invoice-preview.pdf');
```

If you want a custom layout, the most practical workflow is usually:

1. start with `setDefaultTemplate()`
2. look at `default.tmpl`
3. copy the template into your own application
4. adjust layout, wording, styling, and data selection
5. switch to `InvoiceSuiteVisualizerFileTemplateRenderer` with your own template file

# Practical examples

## Example 1: render a PDF from an existing invoice document file

```php
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$visualizer = InvoiceSuiteVisualizer::createFromFile(__DIR__ . '/invoice.xml')
    ->setDefaultTemplate();

$visualizer->renderPdfFile(__DIR__ . '/invoice.pdf');
```

This is the shortest useful end-to-end example.

## Example 2: render HTML right after creating an invoice

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxcomfort');
$builder->setDocumentNo('471102');
$builder->setDocumentType('380');
$builder->setDocumentDate(DateTime::createFromFormat('Ymd', '20241115'));
$builder->setDocumentCurrency('EUR');

$visualizer = InvoiceSuiteVisualizer::createFromDocumentBuilder($builder)
    ->setDefaultTemplate();

$html = $visualizer->renderMarkup();
```

This is useful in systems where the structured invoice document is generated first and the human-readable preview is needed immediately afterwards.

## Example 3: render with a custom PHP template file

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerFileTemplateRenderer;

$reader = InvoiceSuiteDocumentReader::createFromFile(__DIR__ . '/invoice.xml');

$visualizer = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setRenderer(new InvoiceSuiteVisualizerFileTemplateRenderer())
    ->setTemplate(__DIR__ . '/templates/my-invoice.php')
    ->setPdfPaperSize('A4-P');

$visualizer->renderPdfFile(__DIR__ . '/my-invoice.pdf');
```

## Example 4: render in Laravel with a Blade view

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\visualizers\InvoiceSuiteVisualizer;
use horstoeko\invoicesuite\visualizers\renderers\InvoiceSuiteVisualizerLaravelRenderer;

$reader = InvoiceSuiteDocumentReader::createFromFile(storage_path('app/invoice.xml'));

$pdfContent = InvoiceSuiteVisualizer::createFromDocumentReader($reader)
    ->setRenderer(new InvoiceSuiteVisualizerLaravelRenderer())
    ->setTemplate('invoices.show')
    ->renderPdf();
```

This is a good fit if your application already has a Blade-based design system.

# When to use visualization and when not to

The visualization layer is a good fit when you want to create a readable preview or a regular PDF from invoice data.

Use it when you want:

- HTML previews in a browser
- printable PDFs
- a custom invoice layout based on the reader API
- a framework-specific view integration such as Laravel Blade

Do **not** confuse it with the hybrid PDF functionality.

If your goal is:

- a PDF that contains an embedded machine-readable invoice document
- provider-specific PDF attachment rules
- additional attached files inside the PDF

then the correct entry point is `InvoiceSuitePdfDocumentBuilder`, not `InvoiceSuiteVisualizer`; see [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document).

# Summary

The visualization layer in InvoiceSuite provides a simple but flexible way to create human-readable output from electronic invoice documents.

The central ideas are:

- `InvoiceSuiteVisualizer` is the entry point
- it always works internally with an `InvoiceSuiteDocumentReader`
- renderers decide how templates are resolved
- templates decide how invoice data is displayed
- output can be generated as HTML or as PDF via mPDF

For simple use cases, the built-in default template is enough to get started quickly. For real applications, the most common next step is to create a custom file-based or framework-based template and keep using the same reader API inside that template.

# Related documentation

- [Reading an electronic invoice document](https://github.com/horstoeko/invoicesuite/wiki/Reading-an-electronic-invoice-document) explains the reader API used internally by the visualizer.
- [Creating an electronic invoice PDF document](https://github.com/horstoeko/invoicesuite/wiki/Creating-an-electronic-invoice-pdf-document) explains hybrid PDF creation, which is separate from visual rendering.
- [Examples](https://github.com/horstoeko/invoicesuite/wiki/Examples) lists visualizer examples, including default and custom-template rendering.
