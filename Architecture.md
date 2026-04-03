<!-- omit in toc -->
## Table of contentse

- [Architektur / Architecture](#architektur--architecture)
  - [Deutsch](#deutsch)
  - [Überblick](#überblick)
  - [Architektur auf einen Blick](#architektur-auf-einen-blick)
  - [Grundprinzip](#grundprinzip)
  - [Die zentrale Idee: das Provider-Konzept](#die-zentrale-idee-das-provider-konzept)
    - [Was ein Provider konkret beschreibt](#was-ein-provider-konkret-beschreibt)
    - [Beispiel: explizite Provider-Auswahl beim Erzeugen](#beispiel-explizite-provider-auswahl-beim-erzeugen)
  - [Reader und Builder als formatneutrale Fassade](#reader-und-builder-als-formatneutrale-fassade)
    - [Reader](#reader)
    - [Builder](#builder)
    - [Delegation per Forwarding](#delegation-per-forwarding)
  - [Automatische Provider-Erkennung](#automatische-provider-erkennung)
  - [Wie ein Dokumentformat erkannt wird](#wie-ein-dokumentformat-erkannt-wird)
    - [Typische Erkennungsmerkmale](#typische-erkennungsmerkmale)
  - [Aufbau eines Providers](#aufbau-eines-providers)
    - [Warum Provider-Parameter wichtig sind](#warum-provider-parameter-wichtig-sind)
  - [Reader und Builder pro Provider](#reader-und-builder-pro-provider)
    - [Reader](#reader-1)
    - [Builder](#builder-1)
  - [Serializer und Root-Objekt](#serializer-und-root-objekt)
  - [DTO-Schicht als neutrales Austauschmodell](#dto-schicht-als-neutrales-austauschmodell)
    - [Lesen in DTO](#lesen-in-dto)
    - [Schreiben aus DTO](#schreiben-aus-dto)
    - [Warum die DTO-Schicht wichtig ist](#warum-die-dto-schicht-wichtig-ist)
  - [Formatübergreifende Konvertierung](#formatübergreifende-konvertierung)
  - [Aktuelle Provider-Familien](#aktuelle-provider-familien)
    - [ZUGFeRD / Factur-X](#zugferd--factur-x)
    - [XRechnung](#xrechnung)
    - [Peppol BIS Billing 3.0](#peppol-bis-billing-30)
    - [FatturaPA](#fatturapa)
  - [PDF-Schicht](#pdf-schicht)
    - [PDF Reader](#pdf-reader)
    - [PDF Builder](#pdf-builder)
  - [Validierung](#validierung)
    - [XSD-Validierung](#xsd-validierung)
    - [KoSIT-Validierung](#kosit-validierung)
  - [Visualisierung](#visualisierung)
  - [Legacy-Kompatibilität](#legacy-kompatibilität)
  - [Warum diese Architektur gewählt wurde](#warum-diese-architektur-gewählt-wurde)
    - [1. Klare Trennung der Verantwortlichkeiten](#1-klare-trennung-der-verantwortlichkeiten)
    - [2. Gute Erweiterbarkeit](#2-gute-erweiterbarkeit)
    - [3. Einheitliche Nutzung trotz unterschiedlicher Standards](#3-einheitliche-nutzung-trotz-unterschiedlicher-standards)
    - [4. Saubere Konvertierungsstrategie](#4-saubere-konvertierungsstrategie)
    - [5. Technische Besonderheiten bleiben beim Format](#5-technische-besonderheiten-bleiben-beim-format)
  - [Zusammenfassung](#zusammenfassung)
  - [English](#english)
  - [Overview](#overview)
  - [Architecture at a glance](#architecture-at-a-glance)
  - [Core principle](#core-principle)
  - [The central idea: the provider concept](#the-central-idea-the-provider-concept)
    - [What a provider actually describes](#what-a-provider-actually-describes)
    - [Example: explicit provider selection for building](#example-explicit-provider-selection-for-building)
  - [Reader and builder as format-neutral facades](#reader-and-builder-as-format-neutral-facades)
    - [Reader](#reader-2)
    - [Builder](#builder-2)
    - [Delegation through forwarding](#delegation-through-forwarding)
  - [Automatic provider discovery](#automatic-provider-discovery)
  - [How a document format is recognized](#how-a-document-format-is-recognized)
    - [Typical recognition markers](#typical-recognition-markers)
  - [Anatomy of a provider](#anatomy-of-a-provider)
    - [Why provider parameters matter](#why-provider-parameters-matter)
  - [Reader and builder per provider](#reader-and-builder-per-provider)
    - [Reader](#reader-3)
    - [Builder](#builder-3)
  - [Serializer and root object](#serializer-and-root-object)
  - [DTO layer as a neutral exchange model](#dto-layer-as-a-neutral-exchange-model)
    - [Reading into a DTO](#reading-into-a-dto)
    - [Writing from a DTO](#writing-from-a-dto)
    - [Why the DTO layer matters](#why-the-dto-layer-matters)
  - [Cross-format conversion](#cross-format-conversion)
  - [Current provider families](#current-provider-families)
    - [ZUGFeRD / Factur-X](#zugferd--factur-x-1)
    - [XRechnung](#xrechnung-1)
    - [Peppol BIS Billing 3.0](#peppol-bis-billing-30-1)
    - [FatturaPA](#fatturapa-1)
  - [PDF layer](#pdf-layer)
    - [PDF reader](#pdf-reader-1)
    - [PDF builder](#pdf-builder-1)
  - [Validation](#validation)
    - [XSD validation](#xsd-validation)
    - [KoSIT validation](#kosit-validation)
  - [Visualization](#visualization)
  - [Legacy compatibility](#legacy-compatibility)
  - [Why this architecture was chosen](#why-this-architecture-was-chosen)
    - [1. Clear separation of responsibilities](#1-clear-separation-of-responsibilities)
    - [2. Strong extensibility](#2-strong-extensibility)
    - [3. Unified usage across different standards](#3-unified-usage-across-different-standards)
    - [4. Clean conversion strategy](#4-clean-conversion-strategy)
    - [5. Technical specifics stay with the format](#5-technical-specifics-stay-with-the-format)
  - [Summary](#summary)

# Architektur / Architecture

## Deutsch

## Überblick

InvoiceSuite ist als **providerbasierte Architektur** aufgebaut.
Das zentrale Ziel ist, unterschiedliche E-Invoice-Standards unter einer einheitlichen API zusammenzuführen, ohne die formatspezifischen Regeln zu vermischen.

Im Kern besteht die Architektur aus fünf Ebenen:

1. **Öffentliche Einstiegspunkte**
   - `InvoiceSuiteDocumentReader`
   - `InvoiceSuiteDocumentBuilder`

2. **Provider-Schicht**
   - abgeleitet von `InvoiceSuiteAbstractDocumentFormatProvider`

3. **Formatspezifische Reader- und Builder-Schicht**
   - Reader abgeleitet von `InvoiceSuiteAbstractDocumentFormatReader`
   - Builder abgeleitet von `InvoiceSuiteAbstractDocumentFormatBuilder`

4. **Formatgebundene Modellklassen**
   - z. B. UBL-, CII- oder FatturaPA-Root-Objekte

5. **Neutrale DTO-Schicht**
   - formatübergreifende Data Transfer Objects unter `src/documents/dto`

Darauf aufbauend existieren zusätzliche Bausteine für:

- **PDF-Hybrid-Dokumente**
- **Validierung**
- **Visualisierung**
- **Legacy-Kompatibilität**

---

## Architektur auf einen Blick

```text
Application Code
    │
    ├── InvoiceSuiteDocumentReader
    │       │
    │       ├── Provider-Erkennung
    │       └── delegiert an konkreten Provider-Reader
    │
    └── InvoiceSuiteDocumentBuilder
            │
            ├── Provider-Auswahl per Unique ID
            └── delegiert an konkreten Provider-Builder

Provider
    │
    ├── definiert Formatmerkmale
    ├── definiert Root-Modellklasse
    ├── definiert Reader-/Builder-Klassen
    ├── definiert Serializer-Konfiguration
    ├── definiert PDF-Unterstützung
    └── definiert XSD-Validierung

Konkreter Reader / Builder
    │
    ├── arbeitet auf formatgebundenen Modellklassen
    ├── liest/schreibt Dokumentdaten
    ├── konvertiert nach/von DTO
    └── nutzt JMS Serializer

DTO-Schicht
    │
    └── neutrales, formatübergreifendes Rechnungsmodell
```

---

## Grundprinzip

Die Bibliothek trennt bewusst zwischen:

- **einheitlicher Benutzerschnittstelle**
- **formatspezifischer Implementierung**
- **neutralem Datenaustauschmodell**

Dadurch kann ein Anwendungsentwickler immer mit denselben zentralen Klassen arbeiten, unabhängig davon, ob das Dokument intern als:

- ZUGFeRD / Factur-X
- XRechnung CII
- XRechnung UBL
- Peppol BIS Billing
- FatturaPA

verarbeitet wird.

Die öffentliche API bleibt also stabil, während die Formatlogik in den Providern und ihren Readern/Buildern kapsuliert ist.

---

## Die zentrale Idee: das Provider-Konzept

Das **Provider-Konzept** ist der Kern von InvoiceSuite.

Ein Provider beschreibt ein konkretes Dokumentformat oder Profil vollständig.
Er ist damit nicht nur eine Kennung, sondern die **zentrale Formatdefinition**.

Jeder Provider leitet sich ab von:

```php
horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider
```

Ein Provider definiert insbesondere:

- eine **eindeutige ID**
- den **Content-Typ** des Dokuments, z. B. XML
- eine **Beschreibung**
- formatspezifische **Parameter**
- die **Root-Klasse** des Dokumentmodells
- die konkrete **Reader-Klasse**
- die konkrete **Builder-Klasse**
- die **Serializer-Konfiguration**
- die **Erkennungslogik** für eingehende Inhalte
- PDF-bezogene Informationen
- die XSD-Datei für die Schema-Validierung

### Was ein Provider konkret beschreibt

Typische Entscheidungen, die im Provider getroffen werden:

- Woran erkennt man, dass ein XML-Dokument zu diesem Format gehört?
- Welche Modellklasse ist die Wurzel des Dokumentbaums?
- Welche Serializer-Gruppen müssen aktiv sein?
- Welche Handler, Listener und Subscriber werden benötigt?
- Kann das Format in ein PDF eingebettet oder aus einem PDF extrahiert werden?
- Gibt es ein XSD-Schema für die Validierung?

### Beispiel: explizite Provider-Auswahl beim Erzeugen

Beim Erzeugen wird der Provider bewusst ausgewählt:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
```

Hier wird also nicht geraten oder automatisch erkannt.
Beim Schreiben muss die Anwendung bewusst sagen, **für welches Zielformat** gebaut werden soll.

---

## Reader und Builder als formatneutrale Fassade

### Reader

`InvoiceSuiteDocumentReader` ist der zentrale Einstieg zum **Lesen** eines Dokuments.

Beim Erzeugen eines Readers passiert intern Folgendes:

1. verfügbare Provider werden ermittelt
2. jeder Provider prüft, ob er den Inhalt versteht
3. der erste passende Provider wird ausgewählt
4. dessen konkreter Reader deserialisiert das Dokument

Beispiel:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);
```

Der Aufrufer muss hier **nicht wissen**, ob es sich um ZUGFeRD, XRechnung, Peppol oder FatturaPA handelt.

### Builder

`InvoiceSuiteDocumentBuilder` ist der zentrale Einstieg zum **Erzeugen** eines Dokuments.

Beispiel:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');

$builder
    ->setDocumentNo('RE-2026-0001')
    ->setDocumentCurrency('EUR');
```

### Delegation per Forwarding

Sowohl Reader als auch Builder sind bewusst schlanke Fassaden.
Fehlende Methoden werden per `__call` an den konkreten Reader bzw. Builder des aktiven Providers weitergereicht.

Das hat zwei Vorteile:

- die Bibliothek bietet einen **einheitlichen Einstiegspunkt**
- die eigentliche Fachlogik bleibt **formatspezifisch gekapselt**

---

## Automatische Provider-Erkennung

InvoiceSuite registriert die Provider nicht hart verdrahtet in einer festen Liste.
Stattdessen werden sie automatisch ermittelt.

Dafür verwendet die Bibliothek `InvoiceSuiteClassFinder`.

Das Prinzip:

1. Composer-Classmap wird eingelesen
2. alle Klassen werden geprüft
3. alle Unterklassen von `InvoiceSuiteAbstractDocumentFormatProvider` werden gefunden
4. die Treffer werden als verfügbare Provider registriert
5. das Ergebnis wird gecacht

Das ist wichtig für die Erweiterbarkeit:
Neue Formate werden nicht über zentrale Switch-Blöcke eingebunden, sondern durch das Hinzufügen eines neuen Providers.

---

## Wie ein Dokumentformat erkannt wird

Die Erkennung eines Formats geschieht **im Provider selbst**.
Die zentrale Reader-Klasse fragt nur:
**„Welcher Provider kann diesen Inhalt verarbeiten?“**

Jeder Provider implementiert dazu:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
```

Zusätzlich prüft die Basisklasse bereits, ob der generelle Content-Typ passt, z. B. XML.

### Typische Erkennungsmerkmale

Je nach Format verwendet ein Provider unterschiedliche Kriterien:

- **CII / ZUGFeRD / Factur-X / XRechnung CII**
  - Prüfung auf `GuidelineSpecifiedDocumentContextParameter`
- **UBL / Peppol / XRechnung UBL**
  - Prüfung auf `CustomizationID` und `ProfileID`
- **FatturaPA**
  - Prüfung auf Root-Struktur und Header-Elemente

Damit liegt die Erkennungslogik genau dort, wo sie hingehört:
**im Format selbst**.

---

## Aufbau eines Providers

Ein Provider ist die formatbezogene Beschreibungseinheit.
Typischerweise sieht ein eigener Provider konzeptionell so aus:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
use horstoeko\invoicesuite\utils\InvoiceSuiteContentType;

class MyFormatProvider extends InvoiceSuiteAbstractDocumentFormatProvider
{
    public function getUniqueId(): string
    {
        return 'myformat';
    }

    public function getContentType(): InvoiceSuiteContentType
    {
        return InvoiceSuiteContentType::XML;
    }

    public function getDescription(): string
    {
        return 'My custom invoice format';
    }

    public function getParameters(): array
    {
        return [
            'CustomizationId' => '...',
            'ProfileId' => '...',
        ];
    }

    public function getSerializerMetadataDirectories(): array
    {
        return [];
    }

    public function getSerializerHandlers(): array
    {
        return [];
    }

    public function getSerializerListeners(): array
    {
        return [];
    }

    public function getSerializerSubscribers(): array
    {
        return [];
    }

    public function getSerializerGroups(): array
    {
        return ['myformat'];
    }

    public function getSerializedContentMatchesScheme(string $serializedContent): bool
    {
        // format-specific recognition logic
        return true;
    }

    public function getRootClassName(): string
    {
        return MyRootDocument::class;
    }

    public function getReaderClassName(): string
    {
        return MyFormatReader::class;
    }

    public function getBuilderClassName(): string
    {
        return MyFormatBuilder::class;
    }

    public function getPdfAllowedAttachmentFilenames(): array
    {
        return [];
    }

    public function getPdfDefaultAttachmentFilename(): string
    {
        return '';
    }

    public function getPdfConstructorClassName(): string
    {
        return '';
    }

    public function getValidationXsdFilename(): string
    {
        return '';
    }
}
```

### Warum Provider-Parameter wichtig sind

`getParameters()` ist bewusst offen gehalten.
Hier hinterlegt ein Provider alle format- oder profilrelevanten Konstanten, z. B.:

- Context Parameter
- Customization ID
- Profile ID
- PDF-XMP-Informationen
- Business Process IDs
- profilbezogene Schalter

Dadurch bleibt die Fachlogik flexibel und muss nicht an vielen Stellen dupliziert werden.

---

## Reader und Builder pro Provider

Jeder Provider verweist auf genau einen Reader und genau einen Builder.

### Reader

Ein konkreter Reader ist dafür verantwortlich,

- das serialisierte Dokument zu deserialisieren
- formatgebundene Modellklassen zu lesen
- Daten über Getter-Methoden verfügbar zu machen
- das Dokument in die neutrale DTO-Struktur zu überführen

### Builder

Ein konkreter Builder ist dafür verantwortlich,

- das Root-Objekt des Formats zu initialisieren
- Fachdaten in die formatgebundenen Modellklassen zu schreiben
- ein Dokument aus einem DTO aufzubauen
- das Ergebnis wieder zu serialisieren

---

## Serializer und Root-Objekt

Die konkrete Dokumentrepräsentation basiert auf zwei Bausteinen:

1. **Root-Objekt**
2. **JMS Serializer**

Der Provider bestimmt die Root-Klasse:

```php
public function getRootClassName(): string
```

Der Builder initialisiert aus dieser Klasse das leere Dokumentmodell.
Der Reader deserialisiert eingehende Inhalte direkt in genau diese Root-Klasse.

Die Serializer-Konfiguration wird ebenfalls vom Provider bestimmt:

- Metadata Directories
- Handler
- Listener
- Subscriber
- Groups

Dadurch kann jedes Format seine eigene Serialisierungslogik sauber mitbringen.

---

## DTO-Schicht als neutrales Austauschmodell

Eine der wichtigsten Architektureigenschaften von InvoiceSuite ist die **DTO-Schicht**.

Sie bildet ein neutrales, formatübergreifendes Rechnungsmodell ab, zum Beispiel für:

- Dokumentkopf
- Parteien
- Adressen
- Notizen
- Positionen
- Preise
- Steuern
- Zahlungsbedingungen
- Referenzen
- Summen

### Lesen in DTO

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);

$dto = null;
$reader->convertToDTO($dto);
```

### Schreiben aus DTO

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
$builder->createFromDTO($dto);
```

### Warum die DTO-Schicht wichtig ist

Die DTO-Schicht entkoppelt:

- das **fachliche Rechnungsmodell**
- vom **technischen Zielformat**

Dadurch werden typische Szenarien möglich:

- Lesen eines Formats und Weiterverarbeitung in der Anwendung
- Konvertierung zwischen Formaten
- Aufbau eines Dokuments ohne direkte Arbeit an UBL- oder CII-Klassen
- Verwendung derselben fachlichen Daten für mehrere Ausgabeformate

---

## Formatübergreifende Konvertierung

Weil Reader nach DTO und Builder aus DTO arbeiten können, ergibt sich eine natürliche Konvertierungsachse.

Beispiel:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$reader = InvoiceSuiteDocumentReader::createFromContent($sourceXml);

$dto = null;
$reader->convertToDTO($dto);

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
$builder->createFromDTO($dto);

$convertedXml = $builder->getContent();
```

Zusätzlich unterstützen die Fassaden Komfortmethoden wie:

- `copyToReader()`
- `copyToBuilder()`

Das unterstreicht, dass Reader und Builder als zwei Ansichten derselben Architektur gedacht sind.

---

## Aktuelle Provider-Familien

Die Bibliothek gruppiert sich architektonisch in mehrere Formatfamilien.

### ZUGFeRD / Factur-X

Aktuell vorhanden sind unter anderem Provider für:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`

Diese Familie teilt sich große Teile der technischen Infrastruktur, insbesondere im Bereich CII, Reader, Builder und PDF-Unterstützung.

### XRechnung

Aktuell sind zwei technische Varianten abgebildet:

- **CII-basiert**
  - `xrechnungcii`
- **UBL-basiert**
  - `xrechnungublinvoice`
  - `xrechnungublcreditnote`

Damit wird deutlich, dass XRechnung architektonisch nicht als monolithisches Format behandelt wird, sondern abhängig von der Syntaxfamilie.

### Peppol BIS Billing 3.0

- `peppol30invoice`
- `peppol30creditnote`

### FatturaPA

- `fatturapa`

---

## PDF-Schicht

Zusätzlich zur XML-Verarbeitung gibt es eine eigene PDF-Schicht:

- `InvoiceSuitePdfDocumentReader`
- `InvoiceSuitePdfDocumentBuilder`

Diese Schicht ist ebenfalls providerabhängig.

### PDF Reader

Der PDF-Reader extrahiert Anhänge aus einem PDF und sucht darin nach dem eingebetteten Rechnungsdokument.
Ein Provider kommt nur dann in Frage, wenn:

- der eingebettete Inhalt zum Provider passt
- PDF-Unterstützung für den Provider vorhanden ist
- der Anhangsdateiname erlaubt ist

### PDF Builder

Der PDF-Builder kombiniert:

- ein bestehendes PDF
- mit einem XML-Dokument aus einem `InvoiceSuiteDocumentBuilder`

Die Regeln dafür liefert wieder der Provider, z. B.:

- Standard-Dateiname des XML-Anhangs
- zulässige Dateinamen
- zu verwendender PDF-Constructor

Dadurch ist auch die PDF-Logik nicht global, sondern formatspezifisch beschrieben.

---

## Validierung

Die Validierung ist bewusst als eigene Schicht von der Reader-/Builder-Logik getrennt.

Aktuell sind insbesondere relevant:

- `InvoiceSuiteXsdDocumentValidator`
- `InvoiceSuiteKositDocumentValidator`

### XSD-Validierung

Die XSD-Validierung nutzt das vom Provider gelieferte Schema.
Ein Provider ist dafür geeignet, wenn er eine gültige XSD-Datei bereitstellt.

### KoSIT-Validierung

Die KoSIT-Validierung ist eine separate, regelbasierte Validierungsschicht und insbesondere für XRechnung relevant.

Wichtig ist:
Auch hier bleibt der Provider die maßgebliche Quelle dafür, welches Dokumentformat vorliegt und welche technischen Voraussetzungen erfüllt sind.

---

## Visualisierung

Mit `InvoiceSuiteVisualizer` existiert zusätzlich eine Darstellungs- bzw. Ausgabeschicht.

Sie ist nicht Teil der eigentlichen Formatdefinition, sondern eine darauf aufbauende Komfortfunktion:

- Reader oder Builder hinein
- HTML oder PDF heraus

Die Visualisierung baut also auf der bestehenden Dokumentarchitektur auf, ersetzt sie aber nicht.

---

## Legacy-Kompatibilität

Unter `src/compat/zugferd` existiert eine Kompatibilitätsschicht für ältere Zugferd-bezogene APIs.

Architektonisch ist das wichtig, weil dadurch:

- bestehender Code migrierbar bleibt
- die neue providerbasierte Architektur eingeführt werden kann
- ohne die alte Nutzung abrupt zu brechen

Die Legacy-Schicht ist also eine Adapter-Schicht rund um den neuen Kern.

---

## Warum diese Architektur gewählt wurde

Die providerbasierte Architektur hat mehrere Vorteile:

### 1. Klare Trennung der Verantwortlichkeiten

- öffentliche API bleibt stabil
- Formatlogik bleibt gekapselt
- Erweiterungen bleiben lokal

### 2. Gute Erweiterbarkeit

Ein neues Format benötigt im Wesentlichen:

- einen neuen Provider
- einen neuen Reader
- einen neuen Builder
- ggf. neue Modellklassen, Serializer-Handler und XSDs

Der Rest der Bibliothek muss dafür nur minimal oder gar nicht angepasst werden.

### 3. Einheitliche Nutzung trotz unterschiedlicher Standards

Anwendungsentwickler arbeiten immer mit denselben Einstiegspunkten:

- `InvoiceSuiteDocumentReader`
- `InvoiceSuiteDocumentBuilder`

### 4. Saubere Konvertierungsstrategie

Die DTO-Schicht erlaubt formatübergreifende Verarbeitung, ohne dass die Anwendung direkt an die internen XML-Modelle gekoppelt wird.

### 5. Technische Besonderheiten bleiben beim Format

Erkennung, Serialisierung, PDF-Verhalten und Validierung werden jeweils im Provider und seiner Umgebung beschrieben, nicht in einer zentralen Sonderlogik.

---

## Zusammenfassung

InvoiceSuite ist im Kern eine **providerbasierte, formatübergreifende Architektur für elektronische Rechnungen**.

Das zentrale Zusammenspiel ist:

- **Reader** für das Lesen
- **Builder** für das Erzeugen
- **Provider** als formale Formatdefinition
- **DTOs** als neutrales Austauschmodell
- **PDF-, Validierungs- und Visualisierungs-Schichten** als ergänzende Bausteine

Das Provider-Konzept ist dabei der wichtigste Architekturbaustein:
Es sorgt dafür, dass neue Formate integriert werden können, ohne die öffentliche API oder bestehende Formate unnötig zu verkomplizieren.

---

## English

## Overview

InvoiceSuite is built as a **provider-based architecture**.
Its main goal is to unify different e-invoicing standards behind one consistent API without mixing format-specific rules.

At its core, the architecture consists of five layers:

1. **Public entry points**
   - `InvoiceSuiteDocumentReader`
   - `InvoiceSuiteDocumentBuilder`

2. **Provider layer**
   - derived from `InvoiceSuiteAbstractDocumentFormatProvider`

3. **Format-specific reader and builder layer**
   - readers derived from `InvoiceSuiteAbstractDocumentFormatReader`
   - builders derived from `InvoiceSuiteAbstractDocumentFormatBuilder`

4. **Format-bound model classes**
   - for example UBL, CII, or FatturaPA root objects

5. **Neutral DTO layer**
   - format-independent data transfer objects in `src/documents/dto`

On top of that, the library provides additional building blocks for:

- **PDF hybrid documents**
- **Validation**
- **Visualization**
- **Legacy compatibility**

---

## Architecture at a glance

```text
Application Code
    │
    ├── InvoiceSuiteDocumentReader
    │       │
    │       ├── provider detection
    │       └── delegates to the concrete provider reader
    │
    └── InvoiceSuiteDocumentBuilder
            │
            ├── provider selection by unique ID
            └── delegates to the concrete provider builder

Provider
    │
    ├── defines format characteristics
    ├── defines the root model class
    ├── defines reader/builder classes
    ├── defines serializer configuration
    ├── defines PDF support
    └── defines XSD validation

Concrete Reader / Builder
    │
    ├── works on format-bound model classes
    ├── reads/writes document data
    ├── converts to/from DTO
    └── uses JMS Serializer

DTO Layer
    │
    └── neutral, cross-format invoice model
```

---

## Core principle

The library intentionally separates:

- **a unified public API**
- **format-specific implementations**
- **a neutral data exchange model**

This allows application code to always work with the same central classes, regardless of whether the document is internally processed as:

- ZUGFeRD / Factur-X
- XRechnung CII
- XRechnung UBL
- Peppol BIS Billing
- FatturaPA

The public API stays stable, while all format-specific behavior is encapsulated inside providers and their readers/builders.

---

## The central idea: the provider concept

The **provider concept** is the core architectural principle of InvoiceSuite.

A provider fully describes one concrete document format or profile.
It is therefore much more than an identifier. It is the **central format definition**.

Every provider derives from:

```php
horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider
```

A provider defines, among other things:

- a **unique ID**
- the document **content type**, for example XML
- a **description**
- format-specific **parameters**
- the document model **root class**
- the concrete **reader class**
- the concrete **builder class**
- the **serializer configuration**
- the **recognition logic** for incoming content
- PDF-related information
- the XSD file for schema validation

### What a provider actually describes

Typical decisions made by a provider include:

- How can an incoming document be recognized as this format?
- Which model class is the root of the document tree?
- Which serializer groups must be enabled?
- Which handlers, listeners, and subscribers are required?
- Can this format be embedded into or extracted from a PDF?
- Is an XSD schema available for validation?

### Example: explicit provider selection for building

When creating a document, the provider is selected explicitly:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungcii');
```

So the library does not guess or auto-detect the target format during document creation.
When writing, the application explicitly decides **which target format** should be produced.

---

## Reader and builder as format-neutral facades

### Reader

`InvoiceSuiteDocumentReader` is the main entry point for **reading** a document.

Internally, the following happens when a reader is created:

1. available providers are resolved
2. each provider checks whether it understands the content
3. the first matching provider is selected
4. its concrete reader deserializes the document

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);
```

The caller does **not** need to know whether the document is ZUGFeRD, XRechnung, Peppol, or FatturaPA.

### Builder

`InvoiceSuiteDocumentBuilder` is the main entry point for **creating** a document.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('zffxextended');

$builder
    ->setDocumentNo('RE-2026-0001')
    ->setDocumentCurrency('EUR');
```

### Delegation through forwarding

Both reader and builder are intentionally thin facades.
Missing methods are forwarded via `__call` to the concrete reader or builder of the active provider.

This has two major benefits:

- the library exposes a **unified entry point**
- the actual business logic remains **encapsulated per format**

---

## Automatic provider discovery

InvoiceSuite does not hard-code all providers in one central list.
Instead, providers are discovered automatically.

This is handled by `InvoiceSuiteClassFinder`.

The process is:

1. read the Composer class map
2. inspect the available classes
3. find all subclasses of `InvoiceSuiteAbstractDocumentFormatProvider`
4. register them as available providers
5. cache the result

This is an important part of the extensibility story:
New formats are integrated by adding a new provider, not by extending a central switch statement.

---

## How a document format is recognized

Format recognition happens **inside the provider itself**.
The central reader only asks:
**“Which provider can process this content?”**

For this, every provider implements:

```php
public function getSerializedContentMatchesScheme(string $serializedContent): bool
```

In addition, the abstract base class already checks the generic content type, such as XML.

### Typical recognition markers

Depending on the format, a provider may use different criteria:

- **CII / ZUGFeRD / Factur-X / XRechnung CII**
  - checks `GuidelineSpecifiedDocumentContextParameter`
- **UBL / Peppol / XRechnung UBL**
  - checks `CustomizationID` and `ProfileID`
- **FatturaPA**
  - checks the root structure and header elements

This means the recognition logic lives exactly where it belongs:
**inside the format definition itself**.

---

## Anatomy of a provider

A provider is the format-specific description unit.
Conceptually, a custom provider typically looks like this:

```php
use horstoeko\invoicesuite\documents\abstracts\InvoiceSuiteAbstractDocumentFormatProvider;
use horstoeko\invoicesuite\utils\InvoiceSuiteContentType;

class MyFormatProvider extends InvoiceSuiteAbstractDocumentFormatProvider
{
    public function getUniqueId(): string
    {
        return 'myformat';
    }

    public function getContentType(): InvoiceSuiteContentType
    {
        return InvoiceSuiteContentType::XML;
    }

    public function getDescription(): string
    {
        return 'My custom invoice format';
    }

    public function getParameters(): array
    {
        return [
            'CustomizationId' => '...',
            'ProfileId' => '...',
        ];
    }

    public function getSerializerMetadataDirectories(): array
    {
        return [];
    }

    public function getSerializerHandlers(): array
    {
        return [];
    }

    public function getSerializerListeners(): array
    {
        return [];
    }

    public function getSerializerSubscribers(): array
    {
        return [];
    }

    public function getSerializerGroups(): array
    {
        return ['myformat'];
    }

    public function getSerializedContentMatchesScheme(string $serializedContent): bool
    {
        // format-specific recognition logic
        return true;
    }

    public function getRootClassName(): string
    {
        return MyRootDocument::class;
    }

    public function getReaderClassName(): string
    {
        return MyFormatReader::class;
    }

    public function getBuilderClassName(): string
    {
        return MyFormatBuilder::class;
    }

    public function getPdfAllowedAttachmentFilenames(): array
    {
        return [];
    }

    public function getPdfDefaultAttachmentFilename(): string
    {
        return '';
    }

    public function getPdfConstructorClassName(): string
    {
        return '';
    }

    public function getValidationXsdFilename(): string
    {
        return '';
    }
}
```

### Why provider parameters matter

`getParameters()` is intentionally open-ended.
It allows a provider to store all format- or profile-relevant constants, such as:

- context parameters
- customization IDs
- profile IDs
- PDF XMP information
- business process IDs
- profile-specific switches

This keeps the business logic flexible and avoids duplicating constants across multiple classes.

---

## Reader and builder per provider

Each provider points to exactly one reader and exactly one builder.

### Reader

A concrete reader is responsible for:

- deserializing the serialized document
- reading from format-bound model classes
- exposing data through getter methods
- converting the document into the neutral DTO structure

### Builder

A concrete builder is responsible for:

- initializing the format-specific root object
- writing business data into format-bound model classes
- creating a document from a DTO
- serializing the result again

---

## Serializer and root object

The concrete document representation is based on two elements:

1. **Root object**
2. **JMS Serializer**

The provider determines the root class:

```php
public function getRootClassName(): string
```

The builder initializes an empty document model from this class.
The reader deserializes incoming content directly into that root class.

The serializer configuration is also defined by the provider:

- metadata directories
- handlers
- listeners
- subscribers
- groups

This allows each format to bring its own clean serialization setup.

---

## DTO layer as a neutral exchange model

One of the most important architectural features of InvoiceSuite is the **DTO layer**.

It represents a neutral, cross-format invoice model, for example for:

- document header
- parties
- addresses
- notes
- line items
- prices
- taxes
- payment terms
- references
- totals

### Reading into a DTO

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\documents\dto\InvoiceSuiteDocumentHeaderDTO;

$reader = InvoiceSuiteDocumentReader::createFromContent($xmlContent);

$dto = null;
$reader->convertToDTO($dto);
```

### Writing from a DTO

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('peppol30invoice');
$builder->createFromDTO($dto);
```

### Why the DTO layer matters

The DTO layer decouples:

- the **business invoice model**
- from the **technical target format**

This enables common scenarios such as:

- reading one format and processing it in the application
- converting between formats
- building a document without directly working on UBL or CII classes
- reusing the same business data for multiple output formats

---

## Cross-format conversion

Because readers can convert to DTO and builders can create from DTO, the architecture naturally supports conversion workflows.

Example:

```php
use horstoeko\invoicesuite\InvoiceSuiteDocumentReader;
use horstoeko\invoicesuite\InvoiceSuiteDocumentBuilder;

$reader = InvoiceSuiteDocumentReader::createFromContent($sourceXml);

$dto = null;
$reader->convertToDTO($dto);

$builder = InvoiceSuiteDocumentBuilder::createByProviderUniqueId('xrechnungublinvoice');
$builder->createFromDTO($dto);

$convertedXml = $builder->getContent();
```

In addition, the facades offer convenience methods such as:

- `copyToReader()`
- `copyToBuilder()`

This underlines that reader and builder are two views of the same architectural model.

---

## Current provider families

Architecturally, the library is organized into several format families.

### ZUGFeRD / Factur-X

Currently available providers include:

- `zffxminimum`
- `zffxbasic`
- `zffxbasicwl`
- `zffxcomfort`
- `zffxextended`

This family shares large parts of the technical infrastructure, especially in the CII, reader, builder, and PDF areas.

### XRechnung

Two technical variants are currently represented:

- **CII-based**
  - `xrechnungcii`
- **UBL-based**
  - `xrechnungublinvoice`
  - `xrechnungublcreditnote`

This shows that XRechnung is not treated as one monolithic format, but according to its syntax family.

### Peppol BIS Billing 3.0

- `peppol30invoice`
- `peppol30creditnote`

### FatturaPA

- `fatturapa`

---

## PDF layer

In addition to XML processing, the library contains a dedicated PDF layer:

- `InvoiceSuitePdfDocumentReader`
- `InvoiceSuitePdfDocumentBuilder`

This layer is provider-dependent as well.

### PDF reader

The PDF reader extracts attachments from a PDF and looks for the embedded invoice document.
A provider is considered only if:

- the embedded content matches the provider
- PDF support is available for the provider
- the attachment filename is allowed

### PDF builder

The PDF builder combines:

- an existing PDF
- with an XML document coming from an `InvoiceSuiteDocumentBuilder`

The rules for this are again defined by the provider, for example:

- default XML attachment filename
- allowed attachment filenames
- the PDF constructor to use

This means the PDF logic is not global either. It is described per format.

---

## Validation

Validation is intentionally separated from the reader/builder logic.

Currently, the most relevant validators are:

- `InvoiceSuiteXsdDocumentValidator`
- `InvoiceSuiteKositDocumentValidator`

### XSD validation

XSD validation uses the schema file provided by the provider.
A provider is suitable for XSD validation if it exposes a valid XSD file.

### KoSIT validation

KoSIT validation is a separate rule-based validation layer and is especially relevant for XRechnung.

The important point is:
The provider remains the authoritative source for identifying the document format and its technical capabilities.

---

## Visualization

`InvoiceSuiteVisualizer` adds a dedicated rendering/output layer.

It is not part of the core format definition, but a convenience layer built on top of it:

- reader or builder in
- HTML or PDF out

So visualization builds on the document architecture, but does not replace it.

---

## Legacy compatibility

Under `src/compat/zugferd`, the library provides a compatibility layer for older Zugferd-oriented APIs.

Architecturally, this matters because it allows:

- existing code to remain migratable
- the new provider-based architecture to be introduced
- without forcing an abrupt break for older users

The compatibility layer therefore acts as an adapter around the new core.

---

## Why this architecture was chosen

The provider-based architecture offers several advantages.

### 1. Clear separation of responsibilities

- the public API stays stable
- format logic stays encapsulated
- extensions remain local

### 2. Strong extensibility

A new format mainly requires:

- a new provider
- a new reader
- a new builder
- optionally new model classes, serializer handlers, and XSDs

The rest of the library needs little or no change.

### 3. Unified usage across different standards

Application developers always work with the same entry points:

- `InvoiceSuiteDocumentReader`
- `InvoiceSuiteDocumentBuilder`

### 4. Clean conversion strategy

The DTO layer enables cross-format processing without coupling application code directly to internal XML models.

### 5. Technical specifics stay with the format

Recognition, serialization, PDF behavior, and validation are described in the provider and its surrounding classes, not in one global special-case implementation.

---

## Summary

At its core, InvoiceSuite is a **provider-based, cross-format architecture for electronic invoices**.

The central collaboration model is:

- **Reader** for reading
- **Builder** for creating
- **Provider** as the formal format definition
- **DTOs** as the neutral exchange model
- **PDF, validation, and visualization layers** as complementary building blocks

The provider concept is the most important architectural element:
It makes it possible to integrate new formats without unnecessarily complicating the public API or existing formats.
