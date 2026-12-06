## Summary

Class representing the PDF document builder

## Methods

### createFromDocumentBuilderAndPdfFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create the PDF builder from a document builder and a PDF file_

#### Signature

```php
public static function createFromDocumentBuilderAndPdfFile(
  horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder $fromDocumentBuilder,
  string $fromPdfFilename,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromDocumentBuilder | horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder | :x: |
| fromPdfFilename | string | :x: |

#### Returns

Returns a value of type __static__

### createFromDocumentBuilderAndPdfContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create the PDF builder from a document builder and a PDF content_

#### Signature

```php
public static function createFromDocumentBuilderAndPdfContent(
  horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder $fromDocumentBuilder,
  string $fromPdfContent,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromDocumentBuilder | horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder | :x: |
| fromPdfContent | string | :x: |

#### Returns

Returns a value of type __static__

### createFromDocumentContentAndPdfFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create the PDF builder from a document content and a PDF file_

#### Signature

```php
public static function createFromDocumentContentAndPdfFile(
  string $fromDocumentContent,
  string $fromPdfFilename,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromDocumentContent | string | :x: |
| fromPdfFilename | string | :x: |

#### Returns

Returns a value of type __static__

### createFromDocumentContentAndPdfContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create the PDF builder from a document content and a PDF content_

#### Signature

```php
public static function createFromDocumentContentAndPdfContent(
  string $fromDocumentContent,
  string $fromPdfContent,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromDocumentContent | string | :x: |
| fromPdfContent | string | :x: |

#### Returns

Returns a value of type __static__

### createFromDocumentFileAndPdfFile <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create the PDF builder from a document file and a PDF file_

#### Signature

```php
public static function createFromDocumentFileAndPdfFile(string $fromDocumentFile, string $fromPdfFile): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromDocumentFile | string | :x: |
| fromPdfFile | string | :x: |

#### Returns

Returns a value of type __static__

### createFromDocumentFileAndPdfContent <span style="color: white; background-color: blue; padding: 0.2em 0.5em; border-radius: 0.2em; font-size: .8rem">``[static]``</span>

#### Summary

_Create the PDF builder from a document file and a PDF content_

#### Signature

```php
public static function createFromDocumentFileAndPdfContent(string $fromDocumentFile, string $fromPdfContent): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| fromDocumentFile | string | :x: |
| fromPdfContent | string | :x: |

#### Returns

Returns a value of type __static__

### generatePdfDocumentAndGetContent

#### Summary

_Get the content of the generated PDF as string_

#### Signature

```php
public function generatePdfDocumentAndGetContent(): string
{
}

```

#### Returns

Returns a value of type __string__

### generatePdfDocumentAndSaveToFile

#### Summary

_Save the content of the generated PDF to a file_

#### Signature

```php
public function generatePdfDocumentAndSaveToFile(string $toFilename): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| toFilename | string | :x: |

#### Returns

Returns a value of type __static__

### getAdditionalCreatorTool

#### Summary

_Get the additional creator tool (e.g. the ERP software that called the PHP library)_

#### Signature

```php
public function getAdditionalCreatorTool(): string
{
}

```

#### Returns

Returns a value of type __string__

### setAdditionalCreatorTool

#### Summary

_Set the additional creator tool (e.g. the ERP software that called the PHP library)_

#### Signature

```php
public function setAdditionalCreatorTool(string $newAdditionalCreatorTool): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAdditionalCreatorTool | string | :x: |

#### Returns

Returns a value of type __static__

### getCreatorToolName

#### Summary

_Get the creator tool name_

#### Signature

```php
public function getCreatorToolName(): string
{
}

```

#### Returns

Returns a value of type __string__

### getDocumentRelationshipType

#### Summary

_Get the relationship type of the attached invoice document_

#### Signature

```php
public function getDocumentRelationshipType(): \InvoiceSuitePdfAttachmentRelationship
{
}

```

#### Returns

Returns a value of type __\InvoiceSuitePdfAttachmentRelationship__

### setDocumentRelationshipType

#### Summary

_Set the relationship type of the attached invoice document_

#### Signature

```php
public function setDocumentRelationshipType(
  horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship $newDocumentRelationshipType,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentRelationshipType | horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship | :x: |

#### Returns

Returns a value of type __static__

### setDocumentRelationshipTypeToData

#### Summary

_Set the type of relationship for the XML attachment to "Data"_

#### Signature

```php
public function setDocumentRelationshipTypeToData(): static
{
}

```

#### Returns

Returns a value of type __static__

### setDocumentRelationshipTypeToAlternative

#### Summary

_Set the type of relationship for the XML attachment to "Alternative"_

#### Signature

```php
public function setDocumentRelationshipTypeToAlternative(): static
{
}

```

#### Returns

Returns a value of type __static__

### setDocumentRelationshipTypeToSource

#### Summary

_Set the type of relationship for the XML attachment to "Source"_

#### Signature

```php
public function setDocumentRelationshipTypeToSource(): static
{
}

```

#### Returns

Returns a value of type __static__

### getPdfAConformanceLevel

#### Summary

_Returns the PDF/A Conformance Level. This will return "A", "B" or "U"_

#### Signature

```php
public function getPdfAConformanceLevel(): \InvoiceSuitePdfAConformanceLevel
{
}

```

#### Returns

Returns a value of type __\InvoiceSuitePdfAConformanceLevel__

### setPdfAConformanceLevel

#### Summary

_Set the PDF/A Conformance Level_

#### Signature

```php
public function setPdfAConformanceLevel(
  horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel $newPdfAConformanceLevel,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newPdfAConformanceLevel | horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAConformanceLevel | :x: |

#### Returns

Returns a value of type __static__

### setPdfAConformanceLevelToAccessible

#### Summary

_Set the PDF/A Conformane Level to "Accessible" (A)_

#### Signature

```php
public function setPdfAConformanceLevelToAccessible(): static
{
}

```

#### Returns

Returns a value of type __static__

### setPdfAConformanceLevelToBasic

#### Summary

_Set the PDF/A Conformane Level to "Basic" (B)_

#### Signature

```php
public function setPdfAConformanceLevelToBasic(): static
{
}

```

#### Returns

Returns a value of type __static__

### setPdfAConformanceLevelToUnicode

#### Summary

_Set the PDF/A Conformane Level to "Unicode" (U)_

#### Signature

```php
public function setPdfAConformanceLevelToUnicode(): static
{
}

```

#### Returns

Returns a value of type __static__

### setImportPagesAsTransparencyGroup

#### Summary

_Set whether imported PDF pages use transparency groups_

#### Signature

```php
public function setImportPagesAsTransparencyGroup(bool $importPagesAsTransparencyGroup): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| importPagesAsTransparencyGroup | bool | :x: |

#### Returns

Returns a value of type __static__

### getAdditionalDocuments

#### Summary

_Get a list of additional documents to attach_

#### Signature

```php
public function getAdditionalDocuments(): array
{
}

```

#### Returns

Returns a value of type __array<int, array{content: string, filename: string, displayname: string, relationship: \InvoiceSuitePdfAttachmentRelationship, mimetype: string}>__

### addAdditionalDocumentByRealFile

#### Summary

_Add an additional document to attach by an existing file_

#### Signature

```php
public function addAdditionalDocumentByRealFile(
  string $newFullFilename,
  string $newDisplayName = '',
  ?horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship $newRelationshipType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newFullFilename | string | :x: |
| newDisplayName | string | :x: |
| newRelationshipType | horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### addAdditionalDocumentByContent

#### Summary

_Add an additional document to attach by a content string_

#### Signature

```php
public function addAdditionalDocumentByContent(
  string $newContent,
  string $newFilename,
  string $newDisplayName = '',
  ?horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship $newRelationshipType = null,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newContent | string | :x: |
| newFilename | string | :x: |
| newDisplayName | string | :x: |
| newRelationshipType | horstoeko\invoicesuite\pdfs\enum\InvoiceSuitePdfAttachmentRelationship | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### getDeterministicMode

#### Summary

_Get the status of deterministic mode_

#### Signature

```php
public function getDeterministicMode(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setDeterministicMode

#### Summary

_Set the status of deterministic mode_

#### Signature

```php
public function setDeterministicMode(bool $newDeterministicMode): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDeterministicMode | bool | :x: |

#### Returns

Returns a value of type __static__

### setDeterministicModeToEnabled

#### Summary

_Enable deterministic mode_

#### Signature

```php
public function setDeterministicModeToEnabled(): static
{
}

```

#### Returns

Returns a value of type __static__

### setDeterministicModeToDisabled

#### Summary

_Disable deterministic mode_

#### Signature

```php
public function setDeterministicModeToDisabled(): static
{
}

```

#### Returns

Returns a value of type __static__

### getMetaInformationAuthorTemplate

#### Summary

_Get the template for author-metainformation_

#### Signature

```php
public function getMetaInformationAuthorTemplate(): string
{
}

```

#### Returns

Returns a value of type __string__

### setMetaInformationAuthorTemplate

#### Summary

_Set the template for author-metainformation_

#### Signature

```php
public function setMetaInformationAuthorTemplate(string $newMetaInformationAuthorTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newMetaInformationAuthorTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### getMetaInformationKeywordTemplate

#### Summary

_Get the template for keyword-metainformation_

#### Signature

```php
public function getMetaInformationKeywordTemplate(): string
{
}

```

#### Returns

Returns a value of type __string__

### setMetaInformationKeywordTemplate

#### Summary

_Set the template for keyword-metainformation_

#### Signature

```php
public function setMetaInformationKeywordTemplate(string $newMetaInformationKeywordTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newMetaInformationKeywordTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### getMetaInformationTitleTemplate

#### Summary

_Get the template for title-metainformation_

#### Signature

```php
public function getMetaInformationTitleTemplate(): string
{
}

```

#### Returns

Returns a value of type __string__

### setMetaInformationTitleTemplate

#### Summary

_Set the template for title-metainformation_

#### Signature

```php
public function setMetaInformationTitleTemplate(string $newMetaInformationTitleTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newMetaInformationTitleTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### getMetaInformationSubjectTemplate

#### Summary

_Get the template for subject-metainformation_

#### Signature

```php
public function getMetaInformationSubjectTemplate(): string
{
}

```

#### Returns

Returns a value of type __string__

### setMetaInformationSubjectTemplate

#### Summary

_Set the template for subject-metainformation_

#### Signature

```php
public function setMetaInformationSubjectTemplate(string $newMetaInformationSubjectTemplate): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newMetaInformationSubjectTemplate | string | :x: |

#### Returns

Returns a value of type __static__

### getMetaInformationCallback

#### Summary

_Get the callback for metainformation_

#### Signature

```php
public function getMetaInformationCallback(): null|callable
{
}

```

#### Returns

Returns a value of type __null|callable__

### setMetaInformationCallback

#### Summary

_Set the callback for metainformation_

#### Signature

```php
public function setMetaInformationCallback(?callable $newMetaInformationCallback): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newMetaInformationCallback | callable | :heavy_check_mark: |

#### Returns

Returns a value of type __static__

### getAttachmentPaneVisibility

#### Summary

_Get the attachment pane visibility_

#### Signature

```php
public function getAttachmentPaneVisibility(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### setAttachmentPaneVisibility

#### Summary

_Set the attachment pane visibility_

#### Signature

```php
public function setAttachmentPaneVisibility(bool $newAttachmentPaneVisibility): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newAttachmentPaneVisibility | bool | :x: |

#### Returns

Returns a value of type __static__

### hasCurrentDocumentFormatProvider

#### Summary

_Returns true if a format provider is set, otherwise false_

#### Signature

```php
public function hasCurrentDocumentFormatProvider(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### hasNotCurrentDocumentFormatProvider

#### Summary

_Returns true if a format provider is not set, otherwise false_

#### Signature

```php
public function hasNotCurrentDocumentFormatProvider(): bool
{
}

```

#### Returns

Returns a value of type __bool__

### getCurrentDocumentFormatProvider

#### Summary

_Returns the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProvider(): null|\InvoiceSuiteAbstractDocumentFormatProvider
{
}

```

#### Returns

Returns a value of type __null|\InvoiceSuiteAbstractDocumentFormatProvider__

### setCurrentDocumentFormatProvider

#### Summary

_Set the requested format provider_

#### Signature

```php
public function setCurrentDocumentFormatProvider(
  horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider $newDocumentFormatProvider,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| newDocumentFormatProvider | horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider | :x: |

#### Returns

Returns a value of type __static__

### resolveCurrentDocumentFormatProviderParameters

#### Summary

_Resolve parameters from the requested format provider_

#### Signature

```php
public function resolveCurrentDocumentFormatProviderParameters(): array
{
}

```

#### Returns

Returns a value of type __array<string, mixed>__

### hasCurrentDocumentFormatProviderParameter

#### Summary

_Returns true if a parameter exists for the requested format provider_

#### Signature

```php
public function hasCurrentDocumentFormatProviderParameter(string $parameterName): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |

#### Returns

Returns a value of type __bool__

### getCurrentDocumentFormatProviderParameterValue

#### Summary

_Returns the parameter value for the request parameter for the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProviderParameterValue(string $parameterName, mixed $defaultValue): mixed
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |
| defaultValue | mixed | :x: |

#### Returns

Returns a value of type __mixed__

### getCurrentDocumentFormatProviderParameterValueInt

#### Summary

_Returns the integer-typed parameter value for the request parameter for the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProviderParameterValueInt(string $parameterName, int $defaultValue): int
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |
| defaultValue | int | :x: |

#### Returns

Returns a value of type __int__

### getCurrentDocumentFormatProviderParameterValueBool

#### Summary

_Returns the integer-typed parameter value for the request parameter for the requested format provider_

#### Signature

```php
public function getCurrentDocumentFormatProviderParameterValueBool(string $parameterName, bool $defaultValue): bool
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| parameterName | string | :x: |
| defaultValue | bool | :x: |

#### Returns

Returns a value of type __bool__

### getRegisteredDocumentFormatProviders

#### Summary

_Get the list of registered format providers_

#### Signature

```php
public function getRegisteredDocumentFormatProviders(): array
{
}

```

#### Returns

Returns a value of type __\InvoiceSuiteAbstractDocumentFormatProvider[]__

### registerDocumentFormatProvider

#### Summary

_Register another format provider_

#### Signature

```php
public function registerDocumentFormatProvider(
  horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider $invoiceSuiteAbstractFormatProvider,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| invoiceSuiteAbstractFormatProvider | horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider | :x: |

#### Returns

Returns a value of type __static__

### unregisterDocumentFormatProvider

#### Summary

_Remove an already defined format provider_

#### Signature

```php
public function unregisterDocumentFormatProvider(
  horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider $existingProvider,
): static
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| existingProvider | horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider | :x: |

#### Returns

Returns a value of type __static__

### findDocumentFormatProviderByUniqueId

#### Summary

_Find a format provider by it's id_

#### Signature

```php
public function findDocumentFormatProviderByUniqueId(
  string $formatProviderUniqueId,
): null|\InvoiceSuiteAbstractDocumentFormatProvider
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| formatProviderUniqueId | string | :x: |

#### Returns

Returns a value of type __null|\InvoiceSuiteAbstractDocumentFormatProvider__

### findDocumentFormatProviderByUniqueIdOrFail

#### Summary

_Find a format provider by it's id. When no provider for the given unique id was found an exception is raised_

#### Signature

```php
public function findDocumentFormatProviderByUniqueIdOrFail(
  string $formatProviderUniqueId,
): null|\InvoiceSuiteAbstractDocumentFormatProvider
{
}

```
#### Parameters

| Name | Type | Allows Null | Description
| :------ | :------ | :-----: | :------
| formatProviderUniqueId | string | :x: |

#### Returns

Returns a value of type __null|\InvoiceSuiteAbstractDocumentFormatProvider__

### resolveAvailableDocumentFormatProviders

#### Summary

_Initialize additionall format providers_

#### Signature

```php
public function resolveAvailableDocumentFormatProviders(): static
{
}

```

#### Returns

Returns a value of type __static__
