# Getting Started

Install Postext, lay out a first page, then write the same document as a PDF, an EPUB or a 3D book. To set books without writing code, use the [command line or Python](#without-code-the-command-line-and-python) at the end of this page, or the [Sandbox](https://postext.dev/en/sandbox). Every snippet here also runs from a CDN (`https://esm.sh/postext`) with nothing to install; the [Cookbook](https://postext.dev/en/cookbook) and the live examples on [postext.dev](https://postext.dev/en/docs/configuration#programmatic-usage) are built that way.

For the ideas behind the engine, read [[Introduction]]. For every setting, see [[Configuration]]. For the full programming guide, see [[Programmatic Usage|Programmatic-Usage]].

---

## Prerequisites

- **Browser or server:** Postext measures text straight from the font files with HarfBuzz (`measureWithFontFiles`), so layout runs identically in Chrome, Safari, Firefox, Web Workers, the CLI, and Node servers with **no canvas required** (see [[Server and pipelines|Integration-Server-and-Pipelines]]).
- **Node.js 20 or later** and any package manager, if you install from npm.

---

## Install

```bash
npm install postext
```

The other packages are added when you need them:

```bash
npm install postext-pdf         # PDF (PDF/UA & PDF/X)
npm install postext-epub        # EPUB 3 (fixed & reflowable)
npm install postext-folio three # 3D book viewer
npm install postext-citeproc    # citations in CSL styles
npm install postext-idml        # InDesign (IDML) export and import
npm install postext-scorm       # SCORM packages for a learning platform
npm install postext-viewer      # embeddable page viewer & on-page editor
npm install postext-sandbox     # full interactive Sandbox React component
```

Word import and export need no extra package: they are `postext/word`.

The same libraries are on [JSR](https://jsr.io/@postext) under `@postext/*` (`@postext/postext`, `@postext/pdf`, …):

```bash
deno add jsr:@postext/postext   # Deno
pnpm add jsr:@postext/postext   # pnpm 10.9 or later
npx jsr add @postext/postext    # npm
```

From JSR the import names are the JSR names (`@postext/postext/worker` for `postext/worker`). See [Installing](Programmatic-Usage#installing) for the one case that needs care (citations installed with npm or Bun).

`react` (18 or later) is a peer dependency of `postext`, used only by `postext/react`; the main entry never loads it.

---

## Your first page

Postext measures text with the fonts the browser has loaded, so load them before building. The defaults are EB Garamond for the body and Open Sans for headings.

```ts
import { buildDocument, renderPage } from 'postext';

await Promise.all([
  document.fonts.load('16px "EB Garamond"'),
  document.fonts.load('bold 16px "Open Sans"'),
]);

const doc = buildDocument(
  { markdown: '# Hello, Postext\n\nA paragraph of body text, broken with Knuth-Plass and hyphenated.' },
  {
    page: { sizePreset: '17x24' },
    layout: { layoutType: 'double', gutterWidth: { value: 0.75, unit: 'cm' } },
    bodyText: { fontFamily: 'EB Garamond', fontSize: { value: 10, unit: 'pt' } },
  },
);

// One <canvas> per page.
for (const page of doc.pages) document.body.append(renderPage(page, doc));
```

`buildDocument` returns a `VDTDocument`: pages, columns, blocks and measured lines with their coordinates. Every output reads it:

- `renderPage(page, doc)` / `renderPageToCanvas(page, doc, canvas)` / `renderToCanvas(doc)` draw pages on canvas.
- `renderToHtml(doc)` returns absolutely positioned HTML; `renderToHtmlIndexed(doc)` adds a per-block index for patching a live view. See [Integrating the HTML viewer](Programmatic-Usage-HTML-Folio-and-EPUB#integrating-the-html-viewer).
- `renderToPdf`, `renderToEpub` and `createFolioFromDocument` come from their own packages (below).

If the markdown contains maths, start the math engine first with `await initMathEngine()`.

---

## A PDF

The PDF embeds real font files, so `renderToPdf` asks a font provider for the bytes of each face it sets. This one fetches static WOFF2 files from Fontsource:

```ts
import { renderToPdf, decompressWoff2 } from 'postext-pdf';

const fontProvider = async (family: string, weight: number, style: string) => {
  const id = family.toLowerCase().replace(/\s+/g, '-');
  const url = `https://cdn.jsdelivr.net/npm/@fontsource/${id}@latest/files/${id}-latin-${weight}-${style}.woff2`;
  const res = await fetch(url);
  return decompressWoff2(new Uint8Array(await res.arrayBuffer()));
};

const bytes = await renderToPdf(doc, { fontProvider });
const url = URL.createObjectURL(new Blob([bytes], { type: 'application/pdf' }));
```

Pictures need a `resourceBytes` provider too. Colour space, outlines and tagged (accessible) output follow the document's `pdfGeneration` settings. For long books, `postext-pdf/worker` writes the file on a worker. See [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs).

---

## An EPUB

`renderToEpub` takes the book's chapters in order:

```ts
import { renderToEpub } from 'postext-epub';

const epub = await renderToEpub([doc], {
  layout: 'reflowable', // or 'fixed': every printed page as it is
  metadata: { title: 'Hello', language: 'en' },
});
```

See [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub).

---

## A 3D book

```ts
import { createFolioFromDocument } from 'postext-folio';

createFolioFromDocument(document.getElementById('book')!, doc);
```

Drag a page by its edge, click it or use the arrow keys. See [A 3D book](Programmatic-Usage-HTML-Folio-and-EPUB#a-3d-book-postext-folio).

---

## A whole book from a `.postext` file

A `.postext` bundle (what the Sandbox exports) holds a book's chapters, configuration, pictures and fonts:

```ts
import { openBundle, loadBundleFonts, registerBundleImages, buildBundle, renderPage } from 'postext';

const bundle = await openBundle(file);        // a File, Blob or ArrayBuffer
await loadBundleFonts(bundle);
await registerBundleImages(bundle);
const chapters = buildBundle(bundle);         // one VDTDocument per chapter, each continuing the last
```

`createBundle` writes one from code. See [Bundles](Programmatic-Usage-Bundles#bundles-postext-files).

---

## Layout in a Web Worker

For live previews and editors, run layout off the main thread. A newer build cancels the one in flight:

```ts
import { createLayoutWorker } from 'postext/worker';

const layout = createLayoutWorker();
await layout.registerFonts(fontPayloads); // font files as ArrayBuffers, transferred

const controller = new AbortController();
const doc = await layout.build(content, config, { signal: controller.signal });
// controller.abort() rejects the pending build with an AbortError.

layout.dispose();
```

See [Running layout in a Web Worker](Programmatic-Usage#running-layout-in-a-web-worker), including how to load the worker from a CDN.

---

## React

```tsx
import { createLayout } from 'postext/react';

const Article = createLayout({ markdown: '# Hello' }, { page: { sizePreset: '17x24' } });

export const Page = () => <Article className="pages" />;
```

See [React](Programmatic-Usage#react).

---

## Without code: the command line, Python and Rust

The `postext` command line sets a `.postext` bundle, a book folder or loose Markdown files with the same engine as the Sandbox:

```bash
brew install drnachio/postext/postext        # macOS or Linux; Scoop on Windows, or npx postext-cli
postext pdf book.postext -o book.pdf
postext join book.postext 00-preface.md 05-chapter.md -o book.postext
postext check book/ --json
postext import-idml package.zip -o book.postext
```

From Python, `pip install postext` gives the same commands as functions:

```python
import postext

report = postext.pdf("book.postext", out="book.pdf")
print(report.output.pages, "pages")
```

From Rust, `cargo add postext` provides typed builders over the same executable:

```rust
let report = postext::pdf("book.postext").out("book.pdf").run()?;
let pdf = postext::pdf(std::fs::read("book.postext")?).bytes()?;
```

See [[Command Line|Command-Line]] and its [Python](Command-Line#python) and [Rust](Command-Line#rust) sections.

---

## Next steps

- Write real content → [[Document Format|Document-Format]]
- Tune the layout → [[Configuration]]
- See complete publications and their code → [[Cookbook and Showcase|Cookbook-and-Showcase]]
- Try it without code → [Sandbox](https://postext.dev/en/sandbox)
- Learn the internals → [[Architecture]]
