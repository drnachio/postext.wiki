# Getting Started

This page walks through installing Postext, producing your first layout, and wiring the engine into an interactive UI via the Web Worker entry point.

For conceptual background before you write any code, read [[Introduction]]. For the full configuration reference, see [[Configuration]]. For how the engine works under the hood, see [[Architecture]].

---

## Prerequisites

- **Node.js** ≥ 20
- **pnpm** ≥ 10 (only if you are developing Postext itself; end users can use npm, yarn, or pnpm)
- A modern browser (Chrome, Safari, or Firefox). Postext is **browser-only** — it depends on canvas font metrics from `@chenglou/pretext`.

---

## Install

```bash
npm install postext
# or
pnpm add postext
# or
yarn add postext
```

For PDF output, also install the separate renderer package:

```bash
npm install postext-pdf
```

Postext lists React ≥ 18 as a peer dependency (used by the optional `createLayout` React component). You only need it if you import the React helper.

---

## Your first layout

```ts
import { buildDocument, renderToHtml } from 'postext';

const content = {
  markdown: `
# Hello, Postext

This is a paragraph of body text. It will be measured with DOM-free
canvas metrics, laid out with Knuth-Plass optimal line breaking, and
rendered into positioned HTML.
`,
};

const config = {
  page: { sizePreset: '17x24' },
  layout: { layoutType: 'double', gutterWidth: { value: 0.75, unit: 'cm' } },
  bodyText: {
    fontFamily: 'EB Garamond',
    fontSize: { value: 9, unit: 'pt' },
    textAlign: 'justify',
    hyphenation: { enabled: true, locale: 'en-us' },
  },
};

const vdt = buildDocument(content, config);
const html = renderToHtml(vdt);

document.getElementById('output')!.innerHTML = html;
```

`buildDocument` produces a `VDTDocument` — a tree of pages, columns, blocks, and measured lines with absolute coordinates. `renderToHtml` turns it into positioned `<div>` elements.

For a rasterized preview, use `renderToCanvas(vdt)`. For print output, pass the same VDT to `renderToPdf` from `postext-pdf`.

---

## Rendering to canvas

```ts
import { buildDocument, renderToCanvas } from 'postext';

const vdt = buildDocument(content, config);
const canvases = renderToCanvas(vdt);  // one canvas per page

// Attach each page canvas to the DOM
for (const canvas of canvases) {
  document.body.appendChild(canvas);
}
```

You can also render a single page on demand with `renderPage(vdt, pageIndex)` or `renderPageToCanvas(vdt, pageIndex, canvas)` — useful for lazy rendering with `IntersectionObserver`.

---

## Asynchronous layout in a Web Worker (recommended for UIs)

Interactive integrations — live previews, editors, anything that rebuilds the document on every keystroke or resize — should run the pipeline off the main thread. The dedicated worker entry point keeps the UI responsive, gives you last-wins cancellation via `AbortSignal`, and ships fonts as transferable `ArrayBuffer`s so measurement stays pixel-identical to a main-thread build.

```ts
import { createLayoutWorker } from 'postext/worker';

const layout = createLayoutWorker();

// Register each font family once. ArrayBuffers are transferred (zero copy).
await layout.registerFonts(fontPayloads);

const controller = new AbortController();

try {
  const vdt = await layout.build(content, config, { signal: controller.signal });
  // render the VDT
} catch (err) {
  if (err.name === 'AbortError') {
    // superseded by a newer build
  } else {
    throw err;
  }
}

// Abort any in-flight build (the worker checks a cancellation hook between
// passes and throws BuildCancelledError, which the client surfaces as AbortError)
controller.abort();

// Tear the worker down when the component unmounts
layout.dispose();
```

The worker also maintains its own persistent measurement cache and a content-keyed math raster cache, so successive rebuilds stay cheap.

The Sandbox uses exactly this pattern — see [[Sandbox]] for the UX and [Configuration → Running layout in a Web Worker](Configuration#running-layout-in-a-web-worker) for the full integration recipe.

---

## Generating a PDF

```ts
import { buildDocument } from 'postext';
import { renderToPdf, createPdfFontProvider } from 'postext-pdf';

const vdt = buildDocument(content, config);

const fontProvider = createPdfFontProvider({
  // Fetch per-weight static WOFF2 files and decompress to TTF.
  // See postext-pdf docs for the built-in Fontsource helper.
});

const bytes = await renderToPdf(vdt, { fontProvider });

// In a browser:
const blob = new Blob([bytes], { type: 'application/pdf' });
window.open(URL.createObjectURL(blob));
```

Per-weight static fonts (rather than a single variable font) are required so that bold text actually embeds at the bold weight. See [Configuration → Generating PDFs](Configuration#generating-pdfs) for the full recipe.

---

## Embedding the Sandbox

If you want an interactive editor out of the box, install the sandbox package:

```bash
npm install postext-sandbox postext
```

```tsx
import { PostextSandbox } from 'postext-sandbox';

export function App() {
  return (
    <PostextSandbox
      initialMarkdown="# Hello"
      initialConfig={{ layout: { layoutType: 'double' } }}
    />
  );
}
```

See [[Sandbox]] for props, styling requirements, and CSS custom properties.

---

## Next steps

- Write real content → [[Document Format|Document-Format]]
- Tune the layout → [[Configuration]]
- Understand why breaks happen where they do → [[Hyphenation and Justification|Hyphenation-and-Justification]]
- Learn the internals → [[Architecture]]
