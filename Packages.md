# Packages

Postext is published as seven npm packages that share one layout. `postext` lays the document out; the others read the result. The monorepo also holds the Sandbox component and the website (see [[Project Structure|Project-Structure]]).

| Package | Version | What it does |
|---|---|---|
| [`postext`](https://www.npmjs.com/package/postext) | 1.65 | The layout engine, plus canvas and HTML renderers, the layout worker, `.postext` bundles and a React component. |
| [`postext-pdf`](https://www.npmjs.com/package/postext-pdf) | 1.65 | Print-ready and accessible PDF. |
| [`postext-epub`](https://www.npmjs.com/package/postext-epub) | 0.51 | EPUB 3, fixed layout or reflowable. |
| [`postext-scorm`](https://www.npmjs.com/package/postext-scorm) | 0.3 | SCORM 1.2 and 2004 packages for learning platforms, with exercises that report to the LMS. |
| [`postext-folio`](https://www.npmjs.com/package/postext-folio) | 0.54 | A 3D book viewer on three.js. |
| [`postext-citeproc`](https://www.npmjs.com/package/postext-citeproc) | 1.65 | Citations and bibliographies in CSL styles. |
| [`postext-cli`](https://www.npmjs.com/package/postext-cli) | 1.65 | The `postext` command line, as one self-contained executable per system (also on each GitHub Release). |
| `postext-sandbox` | — | The Sandbox editor as a React component (used by postext.dev, not published to npm). |
| `@postext/typescript-config` | — | Shared TypeScript settings (internal). |

All packages are ESM only and written in strict TypeScript. Each can also be imported from esm.sh (`https://esm.sh/postext`, `https://esm.sh/postext-pdf`, …).

---

## `postext`

The core. Enriched markdown and a configuration in, a laid-out `VDTDocument` out.

| Entry | Contents |
|---|---|
| `postext` | `buildDocument`, the canvas renderer (`renderPage`, `renderPageToCanvas`, `renderToCanvas`), the HTML renderer (`renderToHtml`, `renderToHtmlIndexed`), the parser, defaults and resolvers for every configuration section, the math engine, hyphenation, warnings, outlines, bundles (re-exported), the citation engine registry, the exercise runtime (`attachExercises`, `EXERCISE_SCRIPT`), figure styles and the configuration layers of a book in several languages (`mergeConfigLayers`, `leastConfigOverride`, `commonConfig`). |
| `postext/worker` | `createLayoutWorker()`: layout on a Web Worker with last-wins cancellation and font transfer. |
| `postext/worker/entry` | The worker script itself, for bundlers that need its URL. |
| `postext/bundle` | `.postext` files: `openBundle`, `createBundle`, `buildBundle`, font and image adapters, the zip codec and configuration migrations (`migrateConfig`, `CONFIG_VERSION`). |
| `postext/react` | `createLayout(content, config)`: a component that shows the pages. |

Dependencies: [`@chenglou/pretext`](https://github.com/chenglou/pretext) (measurement), Hypher with TeX patterns (hyphenation), MathJax (maths, bundled and loaded on demand), `gray-matter` (frontmatter). Peer: `react` ≥ 18, used only by `postext/react`.

Source: [`packages/postext`](https://github.com/drnachio/postext/tree/develop/packages/postext).

## `postext-pdf`

Writes a `VDTDocument`, or a book's chapters, as PDF: embedded and subset fonts with kerning, HarfBuzz shaping for Arabic, vector SVG figures and PDF print masters, outlines, links, page labels, RGB/CMYK/grayscale, crop marks, and tagged PDF/UA-1 output.

| Entry | Contents |
|---|---|
| `postext-pdf` | `renderToPdf(doc, options)`, `decompressWoff2`, `svgToVectorDrawing`, the `PdfFontProvider` and warning types. |
| `postext-pdf/worker` | `createPdfWorker()`: the same render on a worker. |
| `postext-pdf/worker/entry` | The worker script. |

Built on `pdf-lib`, `@pdf-lib/fontkit` and `wawoff2` (patched in `patches/` for bundlers). Peer: `postext` of the same major. Source: [`packages/postext-pdf`](https://github.com/drnachio/postext/tree/develop/packages/postext-pdf). Guide: [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs).

## `postext-epub`

Writes a book as EPUB 3.3, in the browser or in Node: a fixed layout (`pre-paginated`, every printed page with real text) or a reflowable book in semantic XHTML. Fonts, navigation, print page markers, right-to-left books and accessibility metadata; checked with EPUBCheck.

| Entry | Contents |
|---|---|
| `postext-epub` | `renderToEpub(chapters, options)`, `readEpub` (for viewers), `packEpub`, `buildFixedPublication`, `buildReflowablePublication`. |
| `postext-epub/worker` | `createEpubWorker()`. |
| `postext-epub/worker/entry` | The worker script. |

Peer: `postext`. Source: [`packages/postext-epub`](https://github.com/drnachio/postext/tree/develop/packages/postext-epub). Guide: [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub).

## `postext-scorm`

Writes a book, or the chapters and sections picked from it, as a SCORM 1.2 or SCORM 2004 (4th edition) package: the zip Moodle, Canvas, Blackboard and most learning management systems import as a course. The content is `postext-epub`'s, fixed pages or reflowable text, as HTML5; each SCO has a launch page with a small player, and the exercises send their score, completion, pass or fail and each answer as an interaction. Runs in the browser or in Node.

Exports `renderToScorm(docs, options)`, `scormTree`, `scormOrganization`, `treeLeaves`, `scormLeaves`, `manifestXml`, `cutDocument`. Dependency: `fflate`. Peers: `postext`, `postext-epub`. Source: [`packages/postext-scorm`](https://github.com/drnachio/postext/tree/develop/packages/postext-scorm). Guide: [SCORM packages](Programmatic-Usage-HTML-Folio-and-EPUB#scorm-packages-postext-scorm).

## `postext-folio`

Shows a laid-out document, or any set of page images, as a book whose leaves curl and cast shadows in three.js. Left- and right-bound books, paper stocks, lighting, tilt; pages are painted on demand around the open spread.

Exports `createFolioFromDocument`, `createFolio` (from page images), `PageFlipper`, `FlatPageFlipper` (a flat light table), `spreadsOf`, `paperSpec`, `FOLIO_CSS`. Peers: `postext`, `three` ≥ 0.160. Source: [`packages/postext-folio`](https://github.com/drnachio/postext/tree/develop/packages/postext-folio). Guide: [A 3D book](Programmatic-Usage-HTML-Folio-and-EPUB#a-3d-book-postext-folio).

## `postext-citeproc`

Formats the citations a document writes in Pandoc syntax with [citeproc-js](https://github.com/Juris-M/citeproc-js) and builds the bibliography. Bundles 19 CSL styles (APA, Chicago, Harvard, ISO 690, GB/T 7714 2015 and 2025, MLA, IEEE, Vancouver, AMA, Nature, OSCOLA…) and 12 CSL locales; any other CSL style can be passed whole.

| Entry | Contents |
|---|---|
| `postext-citeproc/register` | Registers the engine with Postext. Import it once, or hand `setCitationEngineLoader(() => import('postext-citeproc/register'))` to load it only when a document cites. |
| `postext-citeproc` | `createCiteprocEngine`, `STYLES`, `LOCALES`, `STYLE_CATALOG`, `parseBibtex`. |
| `postext-citeproc/catalog` | The style list alone, for a picker. |

The package is MIT; citeproc-js is CPAL 1.0 / AGPL 1.0 and the styles and locales are CC BY-SA 3.0 (see its `THIRD_PARTY_LICENSES.md`). Guide: [Citations](Configuration-Notes-and-References#citations).

## `postext-cli`

The `postext` command: `pdf`, `html`, `epub`, `image`, `images`, `docx`, `import-docx`, `pack`, `unpack`, `info`, `check` and `build --watch`, from a `.postext` bundle, a book folder or loose Markdown, with `--json` reports and stable exit codes for scripts and agents. [Bun](https://bun.sh) compiles it with the engine, the writers, Skia (`@napi-rs/canvas`), HarfBuzz, the ICC profiles and the default fonts into one executable per system: macOS arm64 and x64, Linux x64, arm64 and musl, Windows x64. Every release attaches them to the [GitHub Release](https://github.com/drnachio/postext/releases/latest) with `SHA256SUMS` and `readme.txt`; on npm, `postext-cli` is a launcher whose optional dependencies `postext-cli-<system>` carry the executables. Source: [`packages/postext-cli`](https://github.com/drnachio/postext/tree/develop/packages/postext-cli). Guide: [[Command Line|Command-Line]].

## `postext-sandbox`

The editor at [postext.dev/en/sandbox](https://postext.dev/en/sandbox) as a React component (`<PostextSandbox />`): library of books, markdown editor, Design and Resources panels, Canvas / PDF / Folio / HTML / EPUB previews, the SCORM export, checks and storage in IndexedDB. See [[Sandbox]], [Standalone usage](Sandbox-Agents-Embedding-and-Presets#standalone-usage).

---

## Versions and releases

- `postext`, `postext-pdf`, `postext-citeproc` and `postext-cli` share a version number (the command line carries the engine it was built with); `postext-epub`, `postext-scorm` and `postext-folio` have their own. A companion package needs the `postext` it was released with, or a later one of the same major, so upgrade them together.
- Releases are automatic. Merging `develop` into `main` runs the Release workflow, which bumps every package (patch by default, `minor` or `major` from the PR label), builds and tests them, publishes them to npm, builds the command-line executables (tested on Linux, Alpine, macOS and Windows and attached to the GitHub Release) and regenerates the showcase layouts. See [Development Setup](Development-Setup#releases).
- `.postext` bundles and stored configurations carry a `configVersion`; `migrateConfig` keeps books written by older releases laying out as they did.
