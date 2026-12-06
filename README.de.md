# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

SenangWebs Loading (SWL) ist eine leichte JavaScript-Bibliothek, die benutzerdefinierbare Ladebildschirme für Webanwendungen bietet. Mit minimalem Setup können Sie elegante Ladeanimationen zu Ihren Webseiten hinzufügen und die Benutzererfahrung während der Seiteladen verbessern.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Eigenschaften

- Instant Loading-Indikator vor DOM-Laden
- Einfache Integration mit bestehenden Projekten
- Mehrere Lade-Typen: Spinner, Puls und benutzerdefiniertes Bild
- Anpassbare Farben für Ladegeräte und Überlagerungen
- Konfigurationsfähige Überlagerungsstufe
- Option für Hintergrundblur-Effekt
- Einstellung der Mindestdauer zur Gewährleistung der Sichtbarkeit des Ladebildschirms
- Prioritätsbelastung - direkt vor dem Inhalt der Seite angezeigt
- Glatte Verblendungsübergänge
- Bildvorlastung unterstützt
- Keine Abhängigkeiten, reine Vanille-JavaScript
- Kompatibel mit Tailwind CSS
- Reaktiv und funktioniert auf allen modernen Browsern

<a id="examples"></a>
## Beispiele
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

## Installation

<a id="using-npm"></a>
### Mit npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### Verwendung eines CDN

Fügen Sie SenangWebs Loading in den Kopfbereich Ihrer HTML-Datei mit dem Attribut defer ein:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## Verwendung

1. Fügen Sie die JavaScript-Datei SWL in den Kopfbereich Ihrer HTML mit defer:

```html
<!-- If installed via npm -->
<head>
  <script src="path/to/swl.js" defer></script>
</head>

<!-- Or if using unpkg -->
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

2. Fügen Sie ein Div-Element mit dem `data-swl`-Attribut und allen Anpassungsoptionen hinzu:

```html
<div 
  data-swl 
  data-swl-type="spinner" 
  data-swl-color="#007bff" 
  data-swl-duration="2000"
  data-swl-bg-color="#ffffff"
  data-swl-bg-opacity="0.8"
  data-swl-bg-blur="5"
  data-swl-z-index="9999"
>
  <!-- Optional: Custom loader content -->
</div>
```

<a id="configuration-options"></a>
## Konfigurationsoptionen

Sie können den Ladegerät mit folgenden Datenattributen anpassen:

| Eigenschaft | Standard | Beschreibung |
|---|---:|---|
| `data-swl-type` | `spinner` | Typ des Laders: `spinner`, `pulse`oder `image` |
| `data-swl-color` | `#000000` | Farbe des Spinners oder des Pulsens |
| `data-swl-image` | keine | URL für den benutzerdefinierten Bildlader |
| `data-swl-duration` | `0` | Mindestdarbietungsdauer in Millisekunden |
| `data-swl-bg-color` | `#ffffff` | Hintergrundfarbe |
| `data-swl-bg-opacity` | `0.8` | Überlagerung von Hintergrundunsicherheit |
| `data-swl-bg-blur` | `0` | Hintergrundblur in Pixeln |
| `data-swl-z-index` | `9999` | Überlagerungsstufe; der konfigurierte Wert überschreitet den Standardwert |

<a id="performance-best-practices"></a>
## Leistungsfähigste Verfahren

1. Stellen Sie das Skript in den Kopf mit dem Defer-Attribut:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. Vorladen von benutzerdefinierten Laderbildern:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. Verwenden Sie eine angemessene Mindestdauer:
- Für kleine Seiten: 500-1000 ms
- Für mittlere Seiten: 1000-2000 ms
- Für Inhaltsschwere Seiten: 2000-3000ms

4. Wählen Sie einen z-Index aus, der mit Ihrer Anwendung übereinstimmt:
- Standard ist `9999`
- Verwenden Sie einen höheren Wert, wenn der Ladegerät über den Anwendungsmodalen angezeigt werden muss
- Verwenden Sie einen niedrigeren Wert, wenn die ausgewählte Anwendungsoberfläche sichtbar bleiben soll

<a id="examples-1"></a>
## Beispiele

<a id="default-spinner"></a>
### Standard Spinner

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### Pulsender Ladegerät mit benutzerdefinierter Farbe

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### Ein individueller Bildlader

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### Anpasste Überlagerung

```html
<div 
  data-swl
  data-swl-type="spinner"
  data-swl-color="#00ff00" 
  data-swl-duration="3000" 
  data-swl-bg-color="#000000"
  data-swl-bg-opacity="0.5"
  data-swl-bg-blur="5"
  data-swl-z-index="10000">
</div>
```

<a id="custom-loader-content"></a>
### Inhalte der benutzerdefinierten Ladegeräte

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## Browserunterstützung

SenangWebs Loading funktioniert auf allen modernen Browsern, einschließlich:

- Chrom
- Firefox
- Safari
- Rande
- Oper

<a id="contributing"></a>
## Mitwirkung

Beiträge sind willkommen! Bitte fühlen Sie sich frei, einen Rücktrittsantrag einzureichen.

<a id="license"></a>
## Lizenz

Dieses Projekt ist unter der MIT-Lizenz lizenziert - siehe die Datei [LICENSE.md](LICENSE.md) für Details.

<a id="acknowledgments"></a>
## Anerkennung

- Inspiriert durch verschiedene Ladeschirmbibliotheken in der Webentwicklungsgemeinschaft
- Danke an alle Mitwirkenden, die zur Verbesserung dieser Bibliothek beigetragen haben.

<a id="support"></a>
## Unterstützung

Wenn Sie Probleme haben oder Fragen haben, stellen Sie bitte ein Problem im GitHub-Repository ein.
