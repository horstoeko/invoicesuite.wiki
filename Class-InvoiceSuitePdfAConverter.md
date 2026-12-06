## Summary

`horstoeko\invoicesuite\pdfs\convert\InvoiceSuitePdfAConverter` imports an existing PDF into a new standalone PDF/A-3 candidate without embedding invoice XML.

See [Converting a PDF document to PDF/A](https://github.com/horstoeko/invoicesuite/wiki/Converting-a-PDF-document-to-PDF-A) for metadata, conformance, transparency groups, legacy support and independent validation.

## Methods

### createFromPdfFile

#### Signature

```php
public static function createFromPdfFile(string $sourcePdfFilename): static
{
}
```

### createFromPdfContent

#### Signature

```php
public static function createFromPdfContent(string $pdfContent): static
{
}
```

### convertPdfFile

#### Signature

```php
public static function convertPdfFile(
    string $sourcePdfFilename,
    string $destinationPdfFilename,
    string $title,
    string $author,
    string $creatorTool = '',
    \horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel $pdfAConformanceLevel = \horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel::BASIC,
    bool $importPagesAsTransparencyGroup = true
): void
{
}
```

### getTitle

#### Signature

```php
public function getTitle(): string
{
}
```

### setTitle

#### Signature

```php
public function setTitle(string $title): static
{
}
```

### getAuthor

#### Signature

```php
public function getAuthor(): string
{
}
```

### setAuthor

#### Signature

```php
public function setAuthor(string $author): static
{
}
```

### getCreatorTool

#### Signature

```php
public function getCreatorTool(): string
{
}
```

### setCreatorTool

#### Signature

```php
public function setCreatorTool(string $creatorTool): static
{
}
```

### getPdfAConformanceLevel

#### Signature

```php
public function getPdfAConformanceLevel(): \horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel
{
}
```

### setPdfAConformanceLevel

#### Signature

```php
public function setPdfAConformanceLevel(\horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel $newPdfAConformanceLevel): static
{
}
```

### getImportPagesAsTransparencyGroup

#### Signature

```php
public function getImportPagesAsTransparencyGroup(): bool
{
}
```

### setImportPagesAsTransparencyGroup

#### Signature

```php
public function setImportPagesAsTransparencyGroup(bool $importPagesAsTransparencyGroup): static
{
}
```

### generatePdfDocumentAndGetContent

#### Signature

```php
public function generatePdfDocumentAndGetContent(): string
{
}
```

### generatePdfDocumentAndSaveToFile

#### Signature

```php
public function generatePdfDocumentAndSaveToFile(string $destinationPdfFilename): static
{
}
```
