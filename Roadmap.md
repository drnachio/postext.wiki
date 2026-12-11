# Roadmap

Every milestone of the original four-phase roadmap is done. Postext now sets whole books (textbooks, magazines, literary editions, catalogues) from enriched markdown to print-ready, accessible PDF, EPUB 3, Word, InDesign, SCORM packages and a 3D book. Work continues in programmes tracked as GitHub issues, and more and more of it comes from contributors' pull requests.

---

## Open work

- **Contributor batch** ([#1545](https://github.com/drnachio/postext/issues/1545)): a book compiler that writes a whole book to PDF, HTML or EPUB from the Books panel ([#1526](https://github.com/drnachio/postext/issues/1526)), captions and notes hyphenated and broken like the body text ([#1528](https://github.com/drnachio/postext/issues/1528)), and hyphenation exception lists as files ([#1530](https://github.com/drnachio/postext/issues/1530)).
- **One book writer** for the command line and the Sandbox, with shared HTML page and PDF options ([#1544](https://github.com/drnachio/postext/issues/1544)).
- **Line-edge rules** (`citationBreaks`, `operatorBreaks`) in the remaining line breakers: the greedy fallback, verse, contents and index ([#1542](https://github.com/drnachio/postext/issues/1542)).
- **Composition conventions**: a language's typesetting rules as one named set that can be saved and shared ([#1540](https://github.com/drnachio/postext/issues/1540)).

Other open requests are the [issues](https://github.com/drnachio/postext/issues); help translating the docs and the interface into more languages is tracked in [#43](https://github.com/drnachio/postext/issues/43).

---

## Done since the first roadmap

### Foundation

- ✅ Layout data structures, Pretext measurement, the markdown parser, the configuration schema

### Editorial layout

- ✅ Multi-column layout, column-and-a-half with a side column for floats
- ✅ Column balancing, including closing pages, converging chapter by chapter
- ✅ Floats for figures, tables and boxes (column, page or side column), never overtaking each other
- ✅ Orphans, widows, runts and keep-together rules
- ✅ Tables split across pages, rotated and transposed tables, cell images
- ✅ Callouts that nest, float and split
- ✅ Pictures with a safe area that crop or grow to fill a column ([#442](https://github.com/drnachio/postext/issues/442))
- ✅ Videos (YouTube, Vimeo, own files): poster, play mark and QR code in print, players in HTML and EPUB ([#460](https://github.com/drnachio/postext/issues/460))
- ✅ Full-page plates, widths in physical units ([#1461](https://github.com/drnachio/postext/issues/1461)); manual crop and floats pinned by hand ([#1494](https://github.com/drnachio/postext/issues/1494)); figures after their paragraph ([#1492](https://github.com/drnachio/postext/issues/1492)); foot rows and figures lined up across columns ([#1496](https://github.com/drnachio/postext/issues/1496))
- ✅ Chapter styles, parts set in a chapter style, and designs kept as `.postext` files ([#1521](https://github.com/drnachio/postext/issues/1521), [#1523](https://github.com/drnachio/postext/issues/1523))

### Typography

- ✅ Knuth-Plass line breaking and TeX hyphenation
- ✅ Typed numbering and cross-references for figures, tables and custom types
- ✅ LaTeX maths
- ✅ Custom fonts
- ✅ Footnotes ([#162](https://github.com/drnachio/postext/issues/162)), CSL citations and bibliographies, a back-of-book index ([#165](https://github.com/drnachio/postext/issues/165)), a table of contents
- ✅ Heading styles, parts and part palettes, paragraph, callout and chip styles
- ✅ Chinese typesetting, horizontal and vertical ([#203](https://github.com/drnachio/postext/issues/203))
- ✅ Arabic typesetting, Modern Standard and Classical
- ✅ Japanese typesetting, vertical and horizontal ([#440](https://github.com/drnachio/postext/issues/440))
- ✅ Russian and Cyrillic typesetting ([#1747](https://github.com/drnachio/postext/issues/1747))
- ✅ Music notation engraved by Verovio: scores in the text and numbered music examples ([#1178](https://github.com/drnachio/postext/issues/1178))
- ✅ Figure styles per text style: old-style, lining, tabular, proportional ([#1237](https://github.com/drnachio/postext/issues/1237))
- ✅ Printed link addresses: inline URLs, link notes and QR codes ([#1302](https://github.com/drnachio/postext/issues/1302))
- ✅ General settings with per-language overrides for books in several languages ([#1209](https://github.com/drnachio/postext/issues/1209))
- ✅ Link colour and underline per output ([#1402](https://github.com/drnachio/postext/issues/1402)); strikethrough ([#1449](https://github.com/drnachio/postext/issues/1449)) and underline ([#1465](https://github.com/drnachio/postext/issues/1465)); character and highlight styles ([#1488](https://github.com/drnachio/postext/issues/1488))
- ✅ A symbol font for the characters a text face lacks ([#1460](https://github.com/drnachio/postext/issues/1460))
- ✅ Composition rules priced in demerits: stacks ([#1463](https://github.com/drnachio/postext/issues/1463)), hyphen ladders and divided last words ([#1466](https://github.com/drnachio/postext/issues/1466)), numbered citations and operators kept off the line edges ([#1519](https://github.com/drnachio/postext/issues/1519)); justified lines before forced breaks ([#1502](https://github.com/drnachio/postext/issues/1502)); baseline grid rules per style ([#1482](https://github.com/drnachio/postext/issues/1482))

### Output and tools

- ✅ Canvas and HTML renderers, the layout worker
- ✅ PDF with outlines, links, CMYK and grayscale, tagged PDF/UA-1
- ✅ Fillable PDF forms with number formats and calculations ([#1445](https://github.com/drnachio/postext/issues/1445))
- ✅ EPUB 3, fixed layout and reflowable
- ✅ Textbook and workbook exercises, printed and answerable on screen ([#1235](https://github.com/drnachio/postext/issues/1235))
- ✅ SCORM packages whose exercises report to a learning platform ([#1270](https://github.com/drnachio/postext/issues/1270))
- ✅ Comics, manga and newspaper strips lettered by the engine ([#553](https://github.com/drnachio/postext/issues/553))
- ✅ Print production: ICC profiles, PDF/X and preflight ([#609](https://github.com/drnachio/postext/issues/609)); spot colours ([#1468](https://github.com/drnachio/postext/issues/1468)), overprint and tints ([#1471](https://github.com/drnachio/postext/issues/1471)), a print check of a finished PDF ([#1474](https://github.com/drnachio/postext/issues/1474)), two-ink printing ([#1476](https://github.com/drnachio/postext/issues/1476)) and pictures prepared for print ([#1484](https://github.com/drnachio/postext/issues/1484))
- ✅ Special inks and die-cuts ([#1573](https://github.com/drnachio/postext/issues/1573)) and print covers: cover sheets, jackets, cases and endpapers with their spine, barcode and finishes ([#1655](https://github.com/drnachio/postext/issues/1655)), the barcode placed by the design ([#1752](https://github.com/drnachio/postext/pull/1752)), cover text boxes laid out as composed frames ([#1679](https://github.com/drnachio/postext/issues/1679)) and the cover bound on the Folio book ([#1685](https://github.com/drnachio/postext/issues/1685))
- ✅ Word import and export ([#599](https://github.com/drnachio/postext/issues/599)), reworked as semantic and formatted documents and a page facsimile, with corrections made in Word brought back into the Markdown ([#1387](https://github.com/drnachio/postext/issues/1387), [#1444](https://github.com/drnachio/postext/issues/1444))
- ✅ InDesign: IDML export ([#1447](https://github.com/drnachio/postext/issues/1447)) and import, as the `postext-idml` package ([#1500](https://github.com/drnachio/postext/issues/1500)), from the command line and the Sandbox, zipped InDesign packages included ([#1538](https://github.com/drnachio/postext/issues/1538), [#1539](https://github.com/drnachio/postext/issues/1539))
- ✅ The `postext` command line ([#617](https://github.com/drnachio/postext/issues/617)), installed with Homebrew and Scoop ([#1430](https://github.com/drnachio/postext/issues/1430)), and WebMCP tools for agents in the browser
- ✅ The libraries on JSR ([#1417](https://github.com/drnachio/postext/issues/1417)) and Postext from Python, `pip install postext` ([#1443](https://github.com/drnachio/postext/issues/1443)), and from Rust, `cargo add postext` ([#1595](https://github.com/drnachio/postext/issues/1595))
- ✅ Folio, the 3D book viewer
- ✅ Integration for content systems: text geometry, anchors, annotation marks and the `postext-viewer` page viewer ([#1760](https://github.com/drnachio/postext/issues/1760)), writing on the pages with a page editor ([#1787](https://github.com/drnachio/postext/issues/1787)), and the chapter rewritten as a developer guide for content systems and viewers ([#1841](https://github.com/drnachio/postext/issues/1841))
- ✅ Print on demand: KDP, IngramSpark and Lulu profiles ([#1773](https://github.com/drnachio/postext/issues/1773))
- ✅ `.postext` bundles and the bundle API
- ✅ Composed pages: templates, frames and slots ([#846](https://github.com/drnachio/postext/issues/846)), connectors, leaders, grids, modules and overlap checks ([#1051](https://github.com/drnachio/postext/issues/1051)), one shell for every page, modules side by side and frame looks ([#1086](https://github.com/drnachio/postext/issues/1086))
- ✅ The Sandbox: books, Design panel, previews, phone layout, find and replace ([#1480](https://github.com/drnachio/postext/issues/1480)), designs to try, save and share ([#1523](https://github.com/drnachio/postext/issues/1523)), a Design panel reworked around the page ([#1692](https://github.com/drnachio/postext/issues/1692))
- ✅ The Cookbook (232 recipes, all recaptured on `1.119.2`), the showcase books and the unified 12-language built-in guide
- ✅ The `postext-port` agent skill (with HarfBuzz rendering in the book's language, [#1951](https://github.com/drnachio/postext/issues/1951))
- ✅ The website in twelve languages, at WCAG 2.2 AAA, with the docs' films in eleven ([#1374](https://github.com/drnachio/postext/issues/1374)), aesthetic & didactic overhaul with 804 localized SVG illustrations and 12-locale human prose ([#1887](https://github.com/drnachio/postext/issues/1887)), and SEO hardening + IndexNow ([#1891](https://github.com/drnachio/postext/issues/1891), [#1934](https://github.com/drnachio/postext/issues/1934))
- ✅ HarfBuzz font-file measurement by default in browser, worker, CLI, and Node servers (`measureWithFontFiles`, no canvas required) ([#1937](https://github.com/drnachio/postext/issues/1937), [#1945](https://github.com/drnachio/postext/issues/1945), [#1957](https://github.com/drnachio/postext/issues/1957))
- ✅ Standalone `postext-sandbox` published on npm and JSR ([#1938](https://github.com/drnachio/postext/issues/1938))
- ✅ Multi-file & Markdown chapter joining in `postext join`, `joinBundleFiles`, Sandbox *Import chapters…*, and `sandbox_import_chapters` ([#1916](https://github.com/drnachio/postext/issues/1916), [#1923](https://github.com/drnachio/postext/issues/1923))
- ✅ Lost, duplicate, and over-resolved picture checks in Sandbox and bundles ([#1931](https://github.com/drnachio/postext/issues/1931)) and lighter EPUB pictures + KDP delivery-fee report ([#1882](https://github.com/drnachio/postext/issues/1882))
- ✅ Clickable links on images, design elements, and `#toc` folios across PDF, HTML, EPUB, and Folio ([#1948](https://github.com/drnachio/postext/issues/1948))
- ✅ Lists of figures, tables, and any numbered resource via `:::toc{of="figure"}` ([#1949](https://github.com/drnachio/postext/issues/1949))
- ✅ GitHub-Flavoured Markdown (GFM) input: pipe tables, block images, thematic breaks, reference links, autolinks, and *Normalise to Postext* ([#1950](https://github.com/drnachio/postext/issues/1950))

---

## Not on the roadmap

These are deliberate scope decisions; see [Architecture → Non-Goals](Architecture#non-goals):

- **CSS `column-count`.** Postext replaces CSS multi-column layout rather than wrapping it.
- **Responsive breakpoint management.** The caller decides when to lay out again.
- **Collaborative editing & editorial workflow.** Layout is stateless; permissions, review workflows, and real-time collaboration belong in the host layer (built on `postext/annotate` and `postext-viewer`).

---

## How to influence the roadmap

- React with 👍 on the [issues](https://github.com/drnachio/postext/issues) you need.
- Open an issue that describes the publication you are trying to set and where Postext falls short. A page that shows the problem helps more than a feature name.
- Use [Discussions](https://github.com/drnachio/postext/discussions) while an idea is still loose.
- `pnpm cookbook coverage` lists the features, questions and warnings no recipe covers yet, which is a good place to start contributing.

See [[Contributing]] and [[Development Setup|Development-Setup]] before starting.
