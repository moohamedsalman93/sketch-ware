# Sketch Ware

Sketch Ware is a zero-dependency, embeddable whiteboard/drawing widget that ships as a single vanilla JavaScript file (`sketch.js`). It supports touch, mouse, and pen input (including Apple Pencil), includes a draggable toolbar, lasso editing, ruler guides, undo/redo, and multi-format export helpers.

The widget is designed to work everywhere—from dropping a `<script>` tag in static HTML to bundling it as an npm dependency for React, Angular, Next.js, or any other framework—and it can also be delivered via a CDN.

## Features

- **Lightweight footprint** – a single file with no runtime dependencies.
- **Rich toolset** – pencil, pen, marker, eraser, lasso selection, ruler snapping, move/pan.
- **Input-aware** – works with touch, stylus/Apple Pencil, and traditional pointers.
- **Customizable toolbar** – dock, float, drag, collapse, or restyle with pure CSS.
- **Export-ready** – download SVG, PNG, or JSON with one click, or integrate programmatically.
- **Stateful API** – load/save strokes, toggle read-only mode, inspect widget state.
- **Accessibility-focused** – prevents accidental text selection, respects pointer events, and exposes ARIA-friendly controls that you can enhance.
- **Framework agnostic** – works in vanilla HTML, React, Angular, Svelte, Vue, or any environment that lets you mount a DOM node.

## Table of Contents

- [Quick Start](#quick-start)
- [Features](#features)
- [Installation Options](#installation-options)
- [Framework Guides](#framework-guides)
  - [React](#react)
  - [Angular](#angular)
- [Using the Widget](#using-the-widget)
- [Configuration Reference](#configuration-reference)
- [Public API](#public-api)
- [Styling & Theming](#styling--theming)
- [Exporting & Persisting Data](#exporting--persisting-data)
- [Browser & Device Support](#browser--device-support)
- [Development Workflow](#development-workflow)
- [Publishing via npm & CDN](#publishing-via-npm--cdn)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Quick Start

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Sketch Ware Demo</title>
    <style>
      body { font-family: sans-serif; margin: 0; }
      #whiteboard { width: 100%; height: 600px; }
    </style>
    <script src="sketch.js"></script>
  </head>
  <body>
    <div id="whiteboard"></div>
    <script>
      const widget = new SketchWidget("#whiteboard", {
        width: 1024,
        height: 640,
        backgroundColor: "#fff",
        exportFormat: "both",
      });

      widget.waitForReady().then(() => console.log("Sketch Ware ready!"));
    </script>
  </body>
</html>
```

### Declarative auto-init

If a container has the `data-sketch-widget` attribute, Sketch Ware creates a widget automatically on `DOMContentLoaded`, using any available `data-*` overrides:

```html
<div
  data-sketch-widget
  data-width="600"
  data-height="400"
  data-background-color="#fafafa"
  data-export-format="svg"
></div>
```

## Installation Options

### 1. npm (recommended for apps & bundlers)

Sketch Ware will be published as `sketch-ware` on npm. Once available:

```bash
npm install sketch-ware
# or
yarn add sketch-ware
```

Usage inside an ES module / bundler:

```ts
import SketchWidget from "sketch-ware";

const widget = new SketchWidget(container, config);
```

> Until the package is published, you can copy `sketch.js` into your project or reference it via Git URLs (`npm install <git repo>#main`).

### 2. CDN (drop-in `<script>` tag)

After tagging a release on GitHub, you can point users to a CDN such as jsDelivr or unpkg. Replace `<org>` and `<tag>` with your GitHub org/user and release tag:

```html
<!-- jsDelivr -->
<script src="https://cdn.jsdelivr.net/gh/<org>/sketch-ware@<tag>/sketch.js"></script>

<!-- unpkg (once published to npm) -->
<script src="https://unpkg.com/sketch-ware@latest/dist/sketch.js"></script>
```

### 3. Direct download / self-host

Because the library is a single file, you can also download `sketch.js`, serve it from your own origin, and version it however you like.

## Framework Guides

### React

```tsx
import { useEffect, useRef } from "react";
import SketchWidget from "sketch-ware";

export function SketchCanvas() {
  const hostRef = useRef<HTMLDivElement | null>(null);

  useEffect(() => {
    if (!hostRef.current) return;

    const widget = new SketchWidget(hostRef.current, {
      width: 1024,
      height: 640,
      editable: true,
      exportFormat: "both",
    });

    return () => widget.destroy();
  }, []);

  return <div ref={hostRef} style={{ width: "100%", height: 640 }} />;
}
```

Tips:

- Wrap imperative calls (e.g., `widget.updateConfig`) inside `useEffect` or event handlers.
- If you lazy-load `sketch.js` via CDN, guard access until `window.SketchWidget` exists.

### Angular

```ts
import {
  AfterViewInit,
  Component,
  ElementRef,
  OnDestroy,
  ViewChild,
} from '@angular/core';
import SketchWidget from 'sketch-ware';

@Component({
  selector: 'app-sketch-canvas',
  template: `<div #board class="sketch-host"></div>`,
  styles: [`.sketch-host { width: 100%; height: 640px; }`],
})
export class SketchCanvasComponent implements AfterViewInit, OnDestroy {
  @ViewChild('board', { static: true }) board!: ElementRef<HTMLDivElement>;
  private widget?: SketchWidget;

  ngAfterViewInit(): void {
    this.widget = new SketchWidget(this.board.nativeElement, {
      width: 1024,
      height: 640,
      editable: true,
    });
  }

  ngOnDestroy(): void {
    this.widget?.destroy();
  }
}
```

Bundle-time builds can import `sketch-ware` directly. CDN builds can declare `declare const SketchWidget: typeof import("sketch-ware");` after the script loads.

## Using the Widget

```js
const widget = new SketchWidget("#target", {
  tools: ["pencil", "pen", "marker", "eraser", "lasso", "ruler"],
  colors: ["#000", "#FF3B30", "#FF9500"],
  toolbarPosition: "floating",
  editable: true,
});
```

Key capabilities:

- Pencil, pen, marker, eraser, lasso, ruler, and move (pan) tools
- Adjustable thickness & opacity, color palette, undo/redo, clear
- Lasso selection with drag, duplicate, delete
- SVG, PNG, or JSON export helpers
- Responsive toolbar that can be docked or floated, horizontal/vertical
- Read-only mode for embedding annotations without edits
- Apple Pencil optimized pointer handling and stroke smoothing

## Configuration Reference

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `width` / `height` | `number` | `800` / `600` | Canvas size in CSS pixels. Percentages are resolved relative to the container. |
| `backgroundColor` | `string` | `#fcfcfa` | Canvas fill color. |
| `tools` | `string[]` | `["pencil","pen","marker","eraser","lasso","ruler"]` | Order and availability of toolbar tools. |
| `colors` | `string[]` | Palette of 9 swatches | Customizes the color swatches. |
| `exportFormat` | `"svg" \| "png" \| "both" \| "json"` | `"svg"` | Controls what happens when the export button is clicked. |
| `theme` | `"light" \| "dark"` | `"light"` | Reserved for future theming hooks. |
| `showToolbar` | `boolean` | `true` | Whether the toolbar is rendered. |
| `toolbarPosition` | `"top" \| "bottom" \| "left" \| "right" \| "floating"` | `"bottom"` | Docking position or floating toolbar. |
| `toolbarOrientation` | `"horizontal" \| "vertical"` | `"horizontal"` | Layout of toolbar controls. |
| `toolbarDraggable` | `boolean` | `true` | Enables drag handle when toolbarPosition is `"floating"`. |
| `toolbarCollapsible` | `boolean` | `true` | Enables collapse/expand button. |
| `toolbarCollapsed` | `boolean` | `false` | Initial collapsed state. |
| `editable` | `boolean` | `false` | Whether drawing is enabled. Set `readOnly` or `editable` (readOnly wins). |
| `readOnly` | `boolean` | `false` | Forces non-editable mode when `true`. |

Any option can be changed later via `widget.updateConfig({ ... })`.

## Public API

The constructor returns an instance exposing a set of imperative helpers:

- `updateConfig(partialConfig)` – merge new settings and re-render if needed.
- `setEditable(boolean)` / `setReadOnly(boolean)` – toggle editability.
- `setToolbarVisibility(boolean)` / `isToolbarVisible()` – show/hide toolbar.
- `toggleOrientation()` – switch between horizontal/vertical layouts.
- `setToolbarPosition(position, x?, y?)` – dock or float the toolbar.
- `clear()` – remove every stroke and reset undo history.
- `undo()` / `redo()` – accessible via toolbar buttons; can be called manually if you expose them.
- `exportDrawing()` – run the configured export pipeline (`exportSVG`, `exportPNG`, or `exportJSON` individually if you need them).
- `getStrokes()` / `loadStrokes(strokes)` – serialize or restore raw stroke data.
- `waitForReady()` – promise that resolves once the canvas and DOM are ready.
- `getState()` – inspect runtime values such as current tool, color, stroke count, etc.
- `destroy()` – detach event listeners and clear the container (useful in SPA unmounts).

Because `sketch.js` attaches `SketchWidget` to `window`, you can keep things simple in static sites; npm/bundler builds should export the same class.

## Styling & Theming

Sketch Ware injects a `<style>` block (id: `sketch-widget-styles`) with sensible defaults. To customize:

- Override classes such as `.sketch-toolbar`, `.tool-btn`, `.color-swatch`, `.thickness-slider`, `.alpha-slider`, `.sketch-widget.non-editable`, etc.
- You can call `widget.addStyles()` manually if you need to re-inject styles after removing them.
- Floating toolbars gain `.sketch-toolbar.dragging` while being repositioned, allowing bespoke transitions.
- Supply your own CSS after `sketch.js` so the cascade wins.

## Exporting & Persisting Data

- `exportSVG()`, `exportPNG()`, and `exportJSON()` each download a file with the current strokes.
- Use `getStrokes()` to store drawing data server-side (JSON) and `loadStrokes()` to hydrate the widget later.
- The JSON schema contains version info, canvas sizing, tool metadata, and individual point coordinates.

## Browser & Device Support

- Tested on the latest Chrome, Edge, Safari, and Firefox (desktop).
- Touch + Pencil paths validated on iPadOS 17 (Safari + Chrome) and Android Chrome.
- Pointer events are required; IE11 is not supported. For legacy browsers, a `pointer-events` polyfill may work but is not officially maintained.
- High-DPI canvases are supported; the widget scales to the device pixel ratio automatically.

If you encounter a specific device quirk, please open an issue with the browser/device/version matrix plus a screen recording or exported JSON.

## Development Workflow

1. **Clone & install**
   ```bash
   git clone https://github.com/<org>/sketch-ware.git
   cd sketch-ware
   npm install   # installs dev tooling such as prettier/eslint if configured
   ```
2. **Run a local dev server**
   ```bash
   npx serve .
   # or use any static server that can host sketch.js + a test HTML page
   ```
3. **Lint/format (optional but recommended)**
   ```bash
   npx prettier --write sketch.js README.md
   ```
4. **Build artifacts**
   - Create a minified build: `npx esbuild sketch.js --minify --outfile=dist/sketch.min.js`.
   - Generate type definitions (if you plan to ship them) using `tsc --emitDeclarationOnly` against a `.d.ts` wrapper.
5. **Test**
   - Use the browser devtools performance panel to ensure redraw throttling works under pressure.
   - Verify pointer interactions across mouse, touch, and stylus.

Feel free to script these steps in `package.json` once you formalize the toolchain.

## Publishing via npm & CDN

1. **Prepare package metadata**
   - Run `npm init`, set `"name": "sketch-ware"`, `"type": "module"`, `"exports"` pointing to `./sketch.js` (and optionally `dist/sketch.min.js` if you add a build step).
   - Include `"files": ["sketch.js", "README.md", "LICENSE"]`.
2. **Transpile/minify (optional)**
   - For CDN/production, create a minified copy (e.g., `esbuild sketch.js --outfile=dist/sketch.min.js --minify`).
3. **Version & publish**
   - `npm version <patch|minor|major>`
   - `npm publish --access public`
4. **Tag releases for CDN**
   - `git tag v1.0.0 && git push origin --tags`
   - jsDelivr can now serve `https://cdn.jsdelivr.net/gh/<org>/sketch-ware@v1.0.0/sketch.js`.
5. **Document integrity / SRI (optional)**
   - Provide `integrity` hashes for script tags if you expect usage on third-party sites.

## FAQ

**Does Sketch Ware depend on any frameworks?**  
No. It uses plain DOM + Canvas APIs, so it works anywhere JavaScript runs in a browser context.

**How do I save sketches to my backend?**  
Call `widget.getStrokes()` or `widget.exportJSON()` and persist the output. Later, call `widget.loadStrokes(data.strokes)` to restore.

**Can I make the toolbar hidden or custom?**  
Yes—set `showToolbar: false` to hide it, or mount your own UI and call the public API (e.g., `widget.setEditable`, `widget.undo`). You can also override CSS classes to restyle the built-in toolbar.

**Is TypeScript supported?**  
The runtime is vanilla JS, but you can author a `index.d.ts` file that declares the `SketchWidget` constructor and APIs. Shipping official typings is on the roadmap.

**Can I use it inside iframes or shadow DOM?**  
Yes, as long as the document provides `window`, `document`, and Canvas APIs. For shadow DOM, ensure styles are injected or re-applied inside the shadow root.

**How big is the library?**  
The raw `sketch.js` is ~80 KB unminified. Minified + gzip typically drops below 30 KB.

## Contributing

- Fork the repo, create a topic branch, and open a pull request.
- Please lint/format your changes and include repro steps or demo pages when fixing UX bugs.
- Bug reports are most actionable when they include browser/OS info and, if possible, exported JSON from `exportJSON()`.

## Support & Feedback

- Open a GitHub issue for bugs or feature requests.
- Discussions/ideas: enable GitHub Discussions or link to your community channel (Discord/Slack/etc.).
- For security disclosures, email the maintainer privately before filing a public issue.

## License

Choose a license (MIT is recommended for permissive OSS projects). Once selected, add a `LICENSE` file and update this section accordingly.


