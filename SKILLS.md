---
name: senangwebs-loading
description: Customizable loading screens with spinner, pulse, image, backdrop blur, minimum duration, and fade-out options.
version: 1.2.6
package: senangwebs-loading
---

# SenangWebs Loading (SWL)

## Quick Reference

- **Purpose**: Full-page loading overlay that remains visible until page load
- **Entry**: `src/js/swl.js` → `dist/swl.js`, `dist/swl.min.js`; `index.js` (main) re-exports `dist/swl.js`
- **Global**: `SWL` (UMD name; it exposes no methods, see JavaScript API)
- **Dependencies**: none
- **Scripts**: `npm run build`, `npm run dev`, `npm test`

## Workflow

Work from the repository root. Read `README.md`, `package.json`, and the source files you will touch before editing. Match existing patterns and the `swl-` CSS prefix. Rebuild `dist/swl.js` and `dist/swl.min.js` after source changes. The GitHub repository is named `senangwebs_loading` (underscore); the npm package is `senangwebs-loading`.

## HTML Data Attributes

| Attribute | Values | Description |
|---|---|---|
| `data-swl` | flag | Loading container |
| `data-swl-type` | `spinner`, `pulse`, `image` | Loader style; default `spinner` |
| `data-swl-color` | CSS color | Spinner/pulse color; default `#000000` |
| `data-swl-image` | URL | Custom loading image for `image` type |
| `data-swl-duration` | milliseconds | Minimum display duration; default `0` |
| `data-swl-bg-color` | CSS color | Overlay color; default `#ffffff` |
| `data-swl-bg-opacity` | 0.0-1.0 | Overlay opacity; default `0.8` |
| `data-swl-bg-blur` | pixels | Backdrop blur; default `0` |
| `data-swl-z-index` | number | Overlay z-index; default `9999` |

## JavaScript API

SWL initializes automatically from `[data-swl]` elements on DOMContentLoaded and removes the overlay after the window `load` event. It does not currently expose public `init`, `show`, or `hide` methods.

## Focus Areas

- Loader types: SVG spinner, SVG pulse, custom `<img>`, or custom child content
- Minimum duration enforcement relative to initialization time
- Smooth fade-out after the window `load` event
- Custom image preloading and error handling
- Backdrop blur, color, opacity, and z-index stacking
- Body scroll locking and restoration
- Page-already-loaded and timing edge cases

## Implementation Guidance

- Preserve backward compatibility for public attributes and CSS classes
- Keep configurable inline styles, including `data-swl-z-index`, able to override defaults
- Keep the library dependency-free at runtime
- Handle the `load` event having fired before initialization
- Add focused regression tests in `test/swl.test.js` for behavior changes

## Validation

```bash
npm run build
npm test        # test/swl.test.js
```

Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.
