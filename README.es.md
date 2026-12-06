# SenangWebs Loading (SWL)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

SenangWebs Loading (SWL) es una librería de JavaScript ligera que proporciona pantallas de carga personalizables para aplicaciones web. Con una configuración mínima, puede añadir elegantes animaciones de carga a sus páginas web, mejorando la experiencia del usuario durante la carga de la página.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE.md)

<a id="features"></a>
## Características

- Indicador de carga instantánea antes de las cargas DOM
- Fácil integración con los proyectos existentes
- Tipos múltiples de cargadores: girador, pulsador e imagen personalizada
- Colores personalizables para cargadores y superposición
- Nivel de empilación de superposición configurable
- Opción de efecto de fondo borroso
- Configuración de duración mínima para garantizar la visibilidad de la pantalla de carga
- Carga prioritaria - muestra inmediatamente antes del contenido de la página
- Transiciones suaves de desvanecimiento
- Soporte de precarga de imágenes
- No hay dependencias, JavaScript de vainilla pura
- Compatible con el CSS Tailwind
- Respondiente y funciona en todos los navegadores modernos

<a id="examples"></a>
## Ejemplos
[https://unpkg.com/senangwebs-loading@latest/examples/index.html](https://unpkg.com/senangwebs-loading@latest/examples/index.html)

<a id="installation"></a>
## Instalación

<a id="using-npm"></a>
### Utilizando npm

```bash
npm install senangwebs-loading
```

<a id="using-a-cdn"></a>
### El uso de un CDN

Incluya SenangWebs Loading en la sección de cabeza de tu archivo HTML con el atributo defer:

```html
<head>
  <script src="https://unpkg.com/senangwebs-loading@latest/dist/swl.js" defer></script>
</head>
```

<a id="usage"></a>
## Utilización

1. Incluya el archivo JavaScript SWL en la sección de cabeza de su HTML con defer:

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

2. Añadir un elemento div con el atributo `data-swl` y cualquier opción de personalización:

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
## Opciones de configuración

Puede personalizar el cargador utilizando los siguientes atributos de datos:

| El atributo | Por defecto | Descripción |
|---|---:|---|
| `data-swl-type` | `spinner` | Tipo de carga: `spinner`, `pulse`, o `image` |
| `data-swl-color` | `#000000` | Coloración del rotor o del pulso |
| `data-swl-image` | ninguno | URL para el cargador de imágenes personalizado |
| `data-swl-duration` | `0` | Duración mínima de visualización en milisegundos |
| `data-swl-bg-color` | `#ffffff` | Color de fondo de superposición |
| `data-swl-bg-opacity` | `0.8` | Opacidad del fondo de superposición |
| `data-swl-bg-blur` | `0` | Difusión de fondo en píxeles |
| `data-swl-z-index` | `9999` | Nivel de apilamiento de superposición; el valor configurado supera el valor predeterminado |

<a id="performance-best-practices"></a>
## Las mejores prácticas de desempeño

1. Coloque el guión en la cabeza con el atributo defer:
```html
<head>
  <script src="path/to/swl.js" defer></script>
</head>
```

2. Precargar imágenes personalizadas del cargador:
```html
<head>
  <link rel="preload" href="path/to/loader.gif" as="image">
</head>
```

3. Utilice una duración mínima adecuada:
- Para páginas pequeñas: 500-1000 ms
- Para páginas medianas: 1000-2000 ms
- Para páginas con contenido pesado: 2000-3000ms

4. Seleccione un índice z que coincida con su solicitud:
- El estándar es `9999`
- Utilice un valor más alto cuando el cargador debe aparecer por encima de los módulos de aplicación
- Use un valor más bajo cuando la interfaz de usuario de la aplicación seleccionada siga siendo visible

<a id="examples-1"></a>
## Ejemplos

<a id="default-spinner"></a>
### Por defecto girador

```html
<div data-swl data-swl-color="#007bff" data-swl-duration="2000"></div>
```

<a id="pulsing-loader-with-custom-color"></a>
### Cargador pulsante con color personalizado

```html
<div data-swl data-swl-type="pulse" data-swl-color="#ff0000" data-swl-duration="3000"></div>
```

<a id="custom-image-loader"></a>
### Cargador de imágenes personalizado

```html
<div data-swl data-swl-type="image" data-swl-image="/path/to/your/loader.gif" data-swl-duration="2500"></div>
```

<a id="customized-overlay"></a>
### Superposición personalizada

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
### Contenido de cargador personalizado

```html
<div data-swl data-swl-duration="2000">
  <div class="custom-loader">Loading...</div>
</div>
```

<a id="browser-support"></a>
## Soporte para el navegador

SenangWebs Loading funciona en todos los navegadores modernos, incluyendo:

- El cromo
- Firefox
- Safari
- El borde
- Ópera

<a id="contributing"></a>
## Contribución

¡Las contribuciones son bienvenidas! Por favor, siéntase libre de presentar una solicitud de retirada.

<a id="license"></a>
## Licencia

Este proyecto está licenciado bajo la licencia MIT - ver el archivo [LICENSE.md](LICENSE.md) para más detalles.

<a id="acknowledgments"></a>
## Reconocimientos

- Inspirado en varias bibliotecas de pantallas de carga en la comunidad de desarrollo web
- Gracias a todos los contribuyentes que han ayudado a mejorar esta biblioteca

<a id="support"></a>
## Apoyo

Si encuentra algún problema o tiene preguntas, envíe un problema en el repositorio de GitHub.
