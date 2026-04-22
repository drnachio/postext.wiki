# Packages

Postext ships three public npm packages plus one private workspace package. They live under `packages/` in the [monorepo](Project-Structure).

---

## `postext`

**The core layout engine.** Published to npm as [`postext`](https://www.npmjs.com/package/postext). Current version: `0.3.x`.

Semantic content in, layout geometry out. Zero DOM dependencies during layout — the entire pipeline runs on canvas font metrics via `@chenglou/pretext`.

### Installation

```bash
npm install postext
```

### Entry points

| Import | Purpose |
|---|---|
| `postext` | Main entry. Pipeline, canvas/HTML backends, measurement helpers, parsing, defaults, types. |
| `postext/worker` | Client helper for off-main-thread builds (`createLayoutWorker`, `BuildCancelledError`). |
| `postext/worker/entry` | The worker source you bundle into a `Worker` script. |

### Peer dependencies

- `react` ≥ 18 — only needed if you import `createLayout` (the React component helper).

### What it does not do

- No DOM rendering primitives beyond what the HTML and canvas backends emit — use `postext-pdf` for PDF output, or write your own backend that consumes `VDTDocument`.
- No server-side rendering — the engine depends on canvas font metrics, so it is browser-only.
- No font loading — fonts must already be available when measurement runs. See [Configuration → Running layout in a Web Worker](Configuration#running-layout-in-a-web-worker) for the ArrayBuffer pattern used to ship fonts into the layout worker.

See [[API Reference|API-Reference]] for the full export surface and [[Architecture]] for what happens inside.

---

## `postext-pdf`

**Browser-native PDF renderer.** Published as `postext-pdf`. Current version: `0.1.x`.

Consumes a `VDTDocument` produced by `postext` and renders a physical PDF with:

- Per-weight font embedding (so bold actually looks bold).
- Faithful glyph positioning — the same measurements that drove the VDT drive the PDF.
- Justification, crop marks, baseline grid — everything the canvas/HTML backends render.
- Vector paths for math (via MathJax SVG), so formulas stay vectorial at any zoom level.

### Installation

```bash
npm install postext postext-pdf
```

`postext` is a peer dependency.

### Exports

| Export | Purpose |
|---|---|
| `renderToPdf(vdt, options)` | Produces `Uint8Array` PDF bytes. |
| `RenderToPdfOptions` | Options: `fontProvider`, color space, metadata. |
| `PdfFontProvider` | Callback `(family, weight, style) => Promise<ArrayBuffer>` returning TTF/OTF bytes. |
| `decompressWoff2(bytes)` | Helper to convert WOFF2 → TTF in the browser (used inside font providers). |

### Why a separate package

PDF rendering pulls in `pdf-lib` (~160 KB) and `@pdf-lib/fontkit`. Most web integrations never emit PDFs — installing the PDF path only when needed keeps the base bundle small.

### Minimal example

```ts
import { buildDocument } from 'postext';
import { renderToPdf } from 'postext-pdf';

const vdt = buildDocument(content, config);

const bytes = await renderToPdf(vdt, {
  fontProvider: async (family, weight, style) => {
    const res = await fetch(`/fonts/${family}-${weight}${style === 'italic' ? '-italic' : ''}.ttf`);
    return res.arrayBuffer();
  },
});

const blob = new Blob([bytes], { type: 'application/pdf' });
```

For a Fontsource-based provider that fetches per-weight static WOFF2 files and decompresses to TTF in the browser, see [Configuration → Generating PDFs](Configuration#generating-pdfs).

---

## `postext-sandbox`

**Embeddable React component for interactive experimentation.** Published as `postext-sandbox`. Current version: `0.1.x`.

Packages the exact UI that powers [postext.dev/sandbox](https://postext.dev): a VS-Code-like interface with activity bar, resizable markdown editor (CodeMirror 6), form-based configuration panel, and three synchronized preview tabs — **Canvas**, **HTML**, and **PDF** — all fed by a single off-main-thread layout worker.

### Installation

```bash
npm install postext-sandbox postext
```

React ≥ 18 is a peer dependency.

### Usage

```tsx
import { PostextSandbox } from 'postext-sandbox';

export function App() {
  return (
    <PostextSandbox
      initialMarkdown="# Hello"
      initialConfig={{ layout: { layoutType: 'double' } }}
      onMarkdownChange={(md) => console.log(md)}
      onConfigChange={(cfg) => console.log(cfg)}
    />
  );
}
```

See [[Sandbox]] for props, styling requirements, persisted state, and the list of CSS custom properties your host page must provide.

---

## `@postext/typescript-config`

**Internal workspace package.** Shared strict TSConfig presets consumed by every other package. Not published to npm. Change these preset files to evolve the TypeScript strictness bar for the whole monorepo in one place.

---

## Version policy

- `postext` follows semver. The API is still pre-1.0 — expect minor breaking changes between `0.x` releases, captured in GitHub releases.
- `postext-pdf` and `postext-sandbox` are also pre-1.0 and follow `postext`. A breaking change in `postext` may require a matching update in one of the others.
- Publishing happens from the root with `pnpm publish-postext` after a release has been tagged on `main`.
