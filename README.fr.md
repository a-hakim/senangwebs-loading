# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

SenangWebs Loading (SWL) est une bibliothèque JavaScript légère qui fournit des écrans de chargement personnalisables pour les applications Web. Avec une configuration minimale, vous pouvez ajouter des animations de chargement élégantes à vos pages Web, améliorant l'expérience utilisateur pendant le chargement de la page.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Caractéristiques

- Indicateur de chargement instantané avant les charges DOM
- Facile à intégrer aux projets existants
- Plusieurs types de chargeurs: spinner, pulsation et image personnalisée
- Couleurs personnalisables pour les chargeurs et la superposition
- Niveau d'empilage de superposition configurable
- Option d'effet flou de fond
- Définition de la durée minimale pour assurer la visibilité de l'écran de chargement
- Chargement prioritaire - affiche immédiatement avant le contenu de la page
- Transitions douces de décoloration
- Préchargement de l'image
- Aucune dépendance, JavaScript de vanille pure
- Compatible avec le CSS Tailwind
- Réactif et fonctionne sur tous les navigateurs modernes

<a id="examples"></a>
## Exemples
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

## Installation

<a id="using-npm"></a>
### En utilisant npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### En utilisant un CDN

Incluez SenangWebs Loading dans la section d'en-tête de votre fichier HTML avec l'attribut defer:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## Utilisation

1. Incluez le fichier JavaScript SWL dans la section d'en-tête de votre HTML avec défer:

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

2. Ajoutez un élément div avec l'attribut `data-swl` et toutes les options de personnalisation:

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
## Options de configuration

Vous pouvez personnaliser le chargeur en utilisant les attributs de données suivants:

| Attribut | Par défaut | Définition |
|---|---:|---|
| `data-swl-type` | `spinner` | Type de chargeur: `spinner`, `pulse`ou `image` |
| `data-swl-color` | `#000000` | Couleur de tourneau ou de pulsation |
| `data-swl-image` | aucun | URL du chargement d'image personnalisé |
| `data-swl-duration` | `0` | Durée d'affichage minimale en millisecondes |
| `data-swl-bg-color` | `#ffffff` | Couleur d'arrière-plan de superposition |
| `data-swl-bg-opacity` | `0.8` | Opacité de fond de superposition |
| `data-swl-bg-blur` | `0` | Légende de fond en pixels |
| `data-swl-z-index` | `9999` | Niveau d'empilage de superposition; la valeur configurée dépasse la valeur par défaut |

<a id="performance-best-practices"></a>
## Les meilleures pratiques en matière de performance

1. Placez le script dans la tête avec attribut defer:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. Préchargement d'images personnalisées du chargement:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. Utilisez une durée minimale appropriée:
- Pour les petites pages: 500 à 1000 ms
- Pour les pages moyennes: 1000-2000 ms
- Pour les pages lourdes en contenu: 2000-3000ms

4. Choisissez un z-index qui correspond à votre demande:
- Le défaut est `9999`
- Utiliser une valeur plus élevée lorsque le chargeur doit apparaître au-dessus des modules d'application
- Utilisez une valeur inférieure lorsque l'interface utilisateur de l'application sélectionnée doit rester visible

<a id="examples-1"></a>
## Exemples

<a id="default-spinner"></a>
### Spinner par défaut

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### Chargeur pulsant avec couleur personnalisée

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### Chargeur d'image personnalisé

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### Couche personnalisée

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
### Contenu du chargement personnalisé

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## Soutien au navigateur

SenangWebs Loading fonctionne sur tous les navigateurs modernes, y compris:

- Le chrome
- Firefox
- Le safari
- Résultats
- Opéra

<a id="contributing"></a>
## Contribution

Les contributions sont les bienvenues ! S'il vous plaît, n'hésitez pas à soumettre une demande de retrait.

<a id="license"></a>
## La licence

Ce projet est sous licence MIT - voir le fichier [LICENSE.md](LICENSE.md) pour plus de détails.

<a id="acknowledgments"></a>
## Les remerciements

- Inspiré par diverses bibliothèques de téléchargement d'écran dans la communauté du développement Web
- Merci à tous ceux qui ont contribué à améliorer cette bibliothèque.

<a id="support"></a>
## Soutien

Si vous rencontrez des problèmes ou avez des questions, veuillez déposer un problème sur le référentiel GitHub.
