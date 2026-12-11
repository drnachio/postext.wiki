# Packages

Postext is published as **ten npm packages** (all libraries also on JSR under `@postext/*`), plus a Python package on PyPI and a Rust crate on crates.io — all released in lockstep at **`1.119.2`**. `postext` lays the document out; the companion packages render, export, edit, or package the result (see [[Project Structure|Project-Structure]]).

| Package | Version | JSR | What it does |
|---|---|---|---|
| [`postext`](https://www.npmjs.com/package/postext) | 1.119.2 | [`@postext/postext`](https://jsr.io/@postext/postext) | The layout engine, HarfBuzz font-file measurement (`measureWithFontFiles`), canvas and HTML renderers, the layout worker, `.postext` bundles and designs, Word import and export, geometry/annotations, and a React component. |
| [`postext-pdf`](https://www.npmjs.com/package/postext-pdf) | 1.119.2 | [`@postext/pdf`](https://jsr.io/@postext/pdf) | Print-ready and accessible PDF (PDF/UA-1, PDF/X), with form fields, spot colours, covers, clickable links on images/design elements, and print preflight. |
| [`postext-epub`](https://www.npmjs.com/package/postext-epub) | 1.119.2 | [`@postext/epub`](https://jsr.io/@postext/epub) | EPUB 3.3, fixed layout or reflowable, with interactive exercises, lighter-picture optimisation, and KDP delivery-fee report. |
| [`postext-scorm`](https://www.npmjs.com/package/postext-scorm) | 1.119.2 | [`@postext/scorm`](https://jsr.io/@postext/scorm) | SCORM 1.2 and 2004 packages for learning platforms, with exercises that report to the LMS. |
| [`postext-folio`](https://www.npmjs.com/package/postext-folio) | 1.119.2 | [`@postext/folio`](https://jsr.io/@postext/folio) | A 3D book viewer on three.js with bound print covers and clickable links. |
| [`postext-citeproc`](https://www.npmjs.com/package/postext-citeproc) | 1.119.2 | [`@postext/citeproc`](https://jsr.io/@postext/citeproc) | Citations and bibliographies in CSL styles. |
| [`postext-idml`](https://www.npmjs.com/package/postext-idml) | 1.119.2 | [`@postext/idml`](https://jsr.io/@postext/idml) | InDesign Markup (IDML) in both directions: a laid-out book as an IDML package, and an IDML document or zipped InDesign package as a Postext book. |
| [`postext-viewer`](https://www.npmjs.com/package/postext-viewer) | 1.119.2 | [`@postext/viewer`](https://jsr.io/@postext/viewer) | An embeddable page viewer for content systems: pages in a scroll or facing, zoom, selection as Markdown ranges, annotation marks and host layers, writing on the page, and a page editor, with React components. |
| [`postext-sandbox`](https://www.npmjs.com/package/postext-sandbox) | 1.119.2 | [`@postext/sandbox`](https://jsr.io/@postext/sandbox) | The full interactive Sandbox editor as a standalone React component (`<PostextSandbox />`), in 12 languages. |
| [`postext-cli`](https://www.npmjs.com/package/postext-cli) | 1.119.2 | — | The `postext` command line, as one self-contained executable per system (also on each GitHub Release, in Homebrew, and in Scoop). |
| [`postext`](https://pypi.org/project/postext/) (PyPI) | 1.119.2 | — | The command line as a Python library: `pip install postext`. |
| [`postext`](https://crates.io/crates/postext) (crates.io) | 1.119.2 | — | The command line as a Rust crate: `cargo add postext`. |
| `@postext/typescript-config` | — | — | Shared TypeScript settings (internal). |

All the JavaScript packages are ESM only and written in strict TypeScript. Each can also be imported from esm.sh (`https://esm.sh/postext`, `https://esm.sh/postext-pdf`, …). The libraries are on [JSR](https://jsr.io/@postext) too, with the same code and version numbers; there the import names are the JSR names (`@postext/postext/worker` for `postext/worker`), and the ICC profiles (`postext/icc/*`) are only on npm. See [Installing](Programmatic-Usage#installing).

---

## `postext`

The core. Enriched markdown and a configuration in, a laid-out `VDTDocument` out.

| Entry | Contents |
|---|---|
| `postext` | `buildDocument`, the canvas renderer (`renderPage`, `renderPageToCanvas`, `renderToCanvas`), the HTML renderer (`renderToHtml`, `renderToHtmlIndexed`), the page display list (`pageDisplayList`) the page-faithful writers share, the parser, defaults and resolvers for every configuration section, the math engine, hyphenation, warnings, outlines, bundles (re-exported), the citation engine registry, the exercise runtime (`attachExercises`, `EXERCISE_SCRIPT`), figure styles, the configuration layers of a book in several languages (`mergeConfigLayers`, `leastConfigOverride`, `commonConfig`), chapter styles and designs (`extractDesign`, `applyDesign`, `revertDesign`, `DESIGN_PARTS`). |
| `postext/worker` | `createLayoutWorker()`: layout on a Web Worker with last-wins cancellation and font transfer. |
| `postext/worker/entry` | The worker script itself, for bundlers that need its URL. |
| `postext/bundle` | `.postext` files: `openBundle`, `createBundle`, `buildBundle`, design files (`createDesignBundle`, `openDesignBundle`), font and image adapters, the zip codec and configuration migrations (`migrateConfig`, `CONFIG_VERSION`). |
| `postext/word` | Word documents without a DOM: `semanticDocx` (semantic or formatted), `facsimileDocx`, `planWordFonts`, `applyDocxEdits` for corrections made in an exported file, and `readDocx`, `analyzeDocx`, `wordToPostext` for any other `.docx`. |
| `postext/writer` | What a page-faithful writer outside the engine needs beside the display list: resolved styles, colour and font-string helpers, picture sizes. `postext-idml` is written on it. |
| `postext/react` | `createLayout(content, config)`: a component that shows the pages. |
| `postext/icc/*` | The bundled ICC output profiles (npm only). |

Dependencies: [`@chenglou/pretext`](https://github.com/chenglou/pretext) (measurement), Hypher with TeX patterns (hyphenation), MathJax (maths, bundled and loaded on demand), `gray-matter` (frontmatter). Peer: `react` ≥ 18, used only by `postext/react`.

Source: [`packages/postext`](https://github.com/drnachio/postext/tree/develop/packages/postext).

## `postext-pdf`

Writes a `VDTDocument`, or a book's chapters, as PDF: embedded and subset fonts with kerning, HarfBuzz shaping for Arabic, vector SVG figures and PDF print masters, outlines, links, page labels, fillable form fields, RGB/CMYK/grayscale, spot colours and two-ink jobs, crop marks, PDF/X, and tagged PDF/UA-1 output.

| Entry | Contents |
|---|---|
| `postext-pdf` | `renderToPdf(doc, options)`, `decompressWoff2`, `svgToVectorDrawing`, `inspectPrintPdf` (a finished PDF read back for print) and `inspectPrintMaster`, the `PdfFontProvider` and warning types. |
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

## `postext-idml`

InDesign Markup in both directions, with no dependency on InDesign. The export writes the laid-out pages as an `.idml` package that keeps the lines Postext set (a forced break per line), with spreads, folio sections, native tables, hyperlinks, swatches, right-to-left and vertical stories, and the document's fonts beside it when asked. The import reads an `.idml`, or a zipped InDesign package with its `Links/` and `Document fonts/` folders, as the chapters, configuration and resources of a Postext book (composed pages or a flowing book), with a report of what was lost or approximated.

| Entry | Contents |
|---|---|
| `postext-idml` | `idmlDocument` (export), `idmlToPostext` and `importBundleInput` (import), `readIdml` and `inspectIdml` (the typed reader), `openIdmlArchive`, `readFontFace`. |
| `postext-idml/export`, `/import`, `/read` | Each half on its own. |

Dependency: `fflate`. Peer: `postext`. Before 1.76 the export was the `postext/idml` subpath of the engine. Source: [`packages/postext-idml`](https://github.com/drnachio/postext/tree/develop/packages/postext-idml). Guides: [InDesign packages](Programmatic-Usage#indesign-packages-postext-idml), [[InDesign: import, export and porting|InDesign-Import-and-Export]].

## `postext-viewer`

An embeddable viewer for a content system that shows Postext pages: a vertical track of pages with zoom (a number, `fit-width` or `fit-page`), navigation, a selection made on the page and reported as a Markdown range with its text, click and hover events with the offset under the pointer, annotation marks from `postext/annotate`, and layers the host draws or mounts its own elements in, over each page. Pages run down a scroll or sit two by two as facing pages. Keyboard and screen readers are supported. With `editable` the viewer has a caret and takes typing, input methods and the clipboard, and reports each edit as a range of the Markdown in its `edit` event; the host applies it and hands the new layout back. A host that stores Markdown can take the page editor, which does that with a layout worker and an undo history. It has no workflow: roles, comments and decisions stay in the host.

| Entry | Contents |
|---|---|
| `postext-viewer` | `createViewer(container, options)`, which returns the viewer handle (`setDocument`, `setAnnotations`, `setSelection`, `goToPage`, `setZoom`, `revealAnnotation`, `pageToClient`, `clientToPage`, `on`, `destroy`, …). |
| `postext-viewer/react` | `PostextViewer`, the same as a React component. |
| `postext-viewer/markdown` | `applyEdit(markdown, edit)`, which writes an edit of the viewer into Markdown and returns the new text, the selection and a map of offsets; `escapeText`, `escapeLine`. |
| `postext-viewer/editor` | `createPageEditor(element, options)`: a viewer, its layout worker and an undo history over one Markdown text. |
| `postext-viewer/editor/react` | `PageEditor`, the same as a React component. |
| `postext-viewer/styles.css` | The viewer's styles as a file, for a page whose content security policy forbids injected styles. |

Peer: `postext` (and `react` for the component). Source: [`packages/postext-viewer`](https://github.com/drnachio/postext/tree/develop/packages/postext-viewer). Guides: [[Integration: the page viewer|Integration-Page-Viewer]] and [[Editing on the page|Integration-Editing-on-the-Page]].

## `postext-cli`

The `postext` command: `pdf`, `html`, `epub`, `image`, `images`, `docx`, `idml`, `import-docx`, `import-idml`, `design`, `pack`, `unpack`, `info`, `check` and `build --watch`, from a `.postext` bundle, a book folder or loose Markdown, with `--json` reports and stable exit codes for scripts and agents. `--design` sets any book in a design file or in another book's design. [Bun](https://bun.sh) compiles it with the engine, the writers, Skia (`@napi-rs/canvas`), HarfBuzz, the ICC profiles and the default fonts into one executable per system: macOS arm64 and x64, Linux x64, arm64 and musl, Windows x64. Every release attaches them to the [GitHub Release](https://github.com/drnachio/postext/releases/latest) with `SHA256SUMS` and `readme.txt`, and updates the Homebrew tap (`brew install drnachio/postext/postext`) and the Scoop bucket (`scoop bucket add postext https://github.com/drnachio/scoop-postext`, then `scoop install postext`). On npm, `postext-cli` is a launcher whose optional dependencies `postext-cli-<system>` carry the executables. Source: [`packages/postext-cli`](https://github.com/drnachio/postext/tree/develop/packages/postext-cli). Guide: [[Command Line|Command-Line]].

## `postext` for Python

`pip install postext` (Python 3.9 or later) makes the command line a Python library: `postext.pdf(…)`, `html`, `epub`, `image`, `images`, `docx`, `import_docx`, `pack`, `unpack`, `info`, `check` and `build` run the command with `--json` and return its report as dataclasses, and `pdf_bytes` takes and returns bytes. The wheel is pure Python with no dependencies; on first use it downloads the executable of its own version from the GitHub Release, checks it against `SHA256SUMS` and keeps it in a cache. `POSTEXT_BIN` points it at an executable you already have (Homebrew, Scoop, a local build). Source: [`packages/postext-python`](https://github.com/drnachio/postext/tree/develop/packages/postext-python). Guide: [Python](Command-Line#python).

## `postext` for Rust

`cargo add postext` ([`packages/postext-rust`](https://github.com/drnachio/postext/tree/develop/packages/postext-rust)) exposes the same CLI commands as typed builders whose `.run()` returns the structured `--json` report and whose `.bytes()` returns the generated output. Like the Python package, it downloads the matching release binary on first use, verifies `SHA256SUMS`, shares the binary cache, and honours `POSTEXT_BIN`. Guide: [Rust](Command-Line#rust).

## `postext-sandbox`

Published on npm as `postext-sandbox` and on JSR as `@postext/sandbox`, shipping the full editor at [postext.dev/en/sandbox](https://postext.dev/en/sandbox) as a standalone React component (`<PostextSandbox />`): library of books, Markdown editor (with GFM notes and *Normalise to Postext*), Design panel with its Designs page, Resources panel, Canvas / PDF / Folio / HTML / EPUB previews, Word, InDesign and SCORM exports, multi-file chapter import, checks, scoped CSS stylesheet, and 12-language UI. See [[Sandbox]], [Standalone usage](Sandbox-Agents-Embedding-and-Presets#standalone-usage).

---

## Versions and releases

- **Unified lockstep versioning:** every package (`postext`, `postext-pdf`, `postext-epub`, `postext-scorm`, `postext-folio`, `postext-citeproc`, `postext-idml`, `postext-viewer`, `postext-sandbox`, `postext-cli`, `postext` on PyPI, and `postext` on crates.io) shares one version number and upgrades together.
- Releases are automatic. Merging `develop` into `main` runs the Release workflow, which bumps every package (patch by default, `minor` or `major` from the PR label), builds and tests them, publishes them to npm, JSR, PyPI and crates.io, builds the command-line executables (tested on Linux, Alpine, macOS and Windows and attached to the GitHub Release), updates the Homebrew tap and the Scoop bucket and regenerates the showcase layouts. See [Development Setup](Development-Setup#releases).
- `.postext` bundles and stored configurations carry a `configVersion`; `migrateConfig` keeps books written by older releases laying out as they did.
