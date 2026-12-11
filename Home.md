<p align="center">
  <a href="https://postext.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://postext.dev/brand/readme-banner-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://postext.dev/brand/readme-banner-light.png" />
      <img src="https://postext.dev/brand/readme-banner-dark.png" alt="Postext — Open-source typesetting engine: a programmable typesetter for the web and for print" width="100%" />
    </picture>
  </a>
</p>

# Postext Wiki

Postext is a programmable layout engine that brings five centuries of print typesetting rules to modern software. It takes enriched Markdown — or standard GitHub-Flavoured Markdown — with declared figures, tables, notes, and citations, and sets it as a book, textbook, or magazine: columns that end level, no orphans or widows, Knuth–Plass justification, hyphenation in 21 languages, floats, footnotes, running heads, tables of contents, lists of figures and tables, and back-of-book indexes. The same layout comes out as **Canvas**, **HTML**, **PDF (PDF/UA & PDF/X)**, **EPUB 3**, **Word (`.docx`)**, **InDesign (`.idml`)**, a **SCORM** package for a learning platform, or a **3D Folio book**.

Built on [`@chenglou/pretext`](https://github.com/chenglou/pretext) and **HarfBuzz** font-file measurement (`measureWithFontFiles`), so layout runs pixel-identically in the browser, in a Web Worker, from the CLI, and on Node servers — with no DOM and no canvas required.

<p align="center">
  <a href="https://postext.dev/en/sandbox">
    <img src="https://postext.dev/docs-shots/en/sandbox-layout.webp" alt="Postext Sandbox showing enriched Markdown on the left and a live double-page illustrated textbook spread on the right" width="100%" />
  </a>
</p>

- **Current release:** **`1.119.2`** (every package released in lockstep)
- **Repository:** [drnachio/postext](https://github.com/drnachio/postext)
- **Website, docs, Sandbox & Cookbook:** [postext.dev](https://postext.dev), in 12 languages (English, Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese, and Arabic), built to WCAG 2.2 AAA with 804 localized SVG illustrations and 232 Cookbook recipes
- **npm & JSR:** [`postext`](https://www.npmjs.com/package/postext), [`postext-pdf`](https://www.npmjs.com/package/postext-pdf), [`postext-epub`](https://www.npmjs.com/package/postext-epub), [`postext-scorm`](https://www.npmjs.com/package/postext-scorm), [`postext-folio`](https://www.npmjs.com/package/postext-folio), [`postext-citeproc`](https://www.npmjs.com/package/postext-citeproc), [`postext-idml`](https://www.npmjs.com/package/postext-idml), [`postext-viewer`](https://www.npmjs.com/package/postext-viewer), [`postext-sandbox`](https://www.npmjs.com/package/postext-sandbox), and [`postext-cli`](https://www.npmjs.com/package/postext-cli); the libraries are also on [JSR](https://jsr.io/@postext) as `@postext/*`
- **Command line:** one self-contained executable per system on every [release](https://github.com/drnachio/postext/releases/latest), in Homebrew (`brew install drnachio/postext/postext`) and Scoop (see [[Command Line|Command-Line]])
- **Python & Rust:** [`pip install postext`](https://pypi.org/project/postext/) and [`cargo add postext`](https://crates.io/crates/postext)
- **Community:** [Discord](https://discord.gg/CSzm6hr8YD), [Discussions](https://github.com/drnachio/postext/discussions)
- **License:** MIT

---

## Start here

- [[Introduction]] — what Postext is and the problem it solves.
- [[Features]] — everything it does today, with links to the details.
- [[Getting Started|Getting-Started]] — install, first layout, PDF, EPUB, 3D book, worker.
- [[Sandbox]] — the in-browser editor at [postext.dev/en/sandbox](https://postext.dev/en/sandbox), with pages on its [Design and Checks panels](Sandbox-Design-and-Checks-Panels), [previews](Sandbox-Previews), [books, Word files and saving](Sandbox-Books-Word-and-Saving) and [embedding](Sandbox-Agents-Embedding-and-Presets).
- [[Cookbook and Showcase|Cookbook-and-Showcase]] — complete examples and the showcase books.

## Writing and configuring

- [[Document Format|Document-Format]] — the markdown Postext reads, in six pages:
  the basics ·
  [directives](Document-Format-Directives) ·
  [inline formatting and formulas](Document-Format-Inline-Formatting) ·
  [notes and references](Document-Format-Notes-and-References) ·
  [pictures and tables](Document-Format-Resources) ·
  [videos](Document-Format-Videos)
- [[Configuration]] — every setting, split into:
  [page and layout](Configuration-Page-and-Layout) ·
  [headers and footers](Configuration-Headers-and-Footers) ·
  [body text](Configuration-Text) ·
  [hyphenation and language](Configuration-Hyphenation-and-Language) ·
  [headings](Configuration-Headings) ·
  [widows, orphans and balancing](Configuration-Widows-Orphans-and-Balancing) ·
  [lists and maths](Configuration-Lists-and-Maths) ·
  [notes and references](Configuration-Notes-and-References) ·
  [East Asian typography](Configuration-East-Asian-Typography) ·
  [resources](Configuration-Resources) ·
  [styles](Configuration-Styles) ·
  [callout boxes](Configuration-Callout-Boxes) ·
  [exercises](Configuration-Exercises) ·
  [comics](Configuration-Comics) ·
  [composed pages](Configuration-Composed-Pages) ·
  [fonts, colours and viewers](Configuration-Fonts-Colors-and-Viewers)
- [[Hyphenation and Justification|Hyphenation-and-Justification]] — Knuth-Plass line breaking and hyphenation.
- [[Chinese Layout|Chinese-Layout]], [[Japanese Layout|Japanese-Layout]], [[Arabic Layout|Arabic-Layout]] and [[Cyrillic Layout|Cyrillic-Layout]] — guides to books in those scripts.
- [[Comics]] — comic pages, manga and newspaper strips: panels, lettering and reading direction.
- [[Music Notation|Music-Notation]] — scores written as ABC, MusicXML, MEI or Humdrum, engraved by Verovio in the column, and numbered music examples.
- [[Exercises]] — textbook and workbook exercises in twelve kinds, their solutions and teacher's edition, answered on screen in HTML and EPUB, and reported to an LMS from a SCORM package.
- [[Composed Pages|Composed-Pages]] — pages built from a template of frames and slots, and spreads of two facing pages.
- [[Special inks and die-cuts|Special-Inks-and-Die-Cuts]] — metallic and fluorescent inks, hot foil, opaque white and varnish as spot colours with a finish, and die-cuts through one or more leaves.
- [[Print covers|Print-Covers]] — print versions with their binding, ISBN and spine, the cover sheet with flaps, jacket, case and endpapers, its design, finishes and text, and a collection's catalogue.
- [[InDesign: import, export and porting|InDesign-Import-and-Export]] — an InDesign document as a Postext book, a Postext book as an IDML package, and when to port with the agent skill instead.
- [[Agent Skill|Agent-Skill]] — `postext-port`, for turning existing publications into Postext projects with a coding agent.
- [[Command Line|Command-Line]] — `postext`, one executable for macOS, Linux and Windows: PDF, HTML, EPUB, page images, Word, InDesign, design files, bundles and checks, with JSON output for scripts and agents, and the same commands from Python.
- [[WebMCP]] — what an agent in the browser can do with the Sandbox through its 71 WebMCP tools (look at the pages, change any setting, edit the text, add resources, apply designs and chapter styles, run the checks, export) and the call for each one, with real arguments and answers.

## Using it from code

- [[Programmatic Usage|Programmatic-Usage]] — `buildDocument`, warnings, fonts and workers; then [PDF files](Programmatic-Usage-PDF), [the HTML viewer, Folio, EPUB and SCORM](Programmatic-Usage-HTML-Folio-and-EPUB) and [`.postext` bundles](Programmatic-Usage-Bundles).
- [[Integration]] — for content systems that show Postext pages: [text on the page](Integration-Text-on-the-Page), [anchors and edits](Integration-Anchors-and-Edits), [annotation marks](Integration-Annotation-Marks), [a quick start](Integration-Quick-Start), [loading books](Integration-Loading-Books), [the page viewer](Integration-Page-Viewer) and [its reference](Integration-Viewer-Reference), [reading apps](Integration-Reading-Apps), [editing on the page](Integration-Editing-on-the-Page), [the page editor](Integration-Page-Editor), [servers and pipelines](Integration-Server-and-Pipelines) and [production](Integration-Production).
- [[API Reference|API-Reference]] — the public entry points of every package.
- [[Packages]] — what each package does and how they are released.

## Internals and contributing

- [[Architecture]] — the Virtual Document Tree and the convergence loop; [the layout pipeline](Architecture-Layout-Pipeline) has its own page.
- [[Project Structure|Project-Structure]] — the monorepo map.
- [[Development Setup|Development-Setup]] — build, test, release.
- [[Contributing]] — how to help.
- [[Roadmap]] — what is done and what is open.

---

## About this wiki

The doc pages (Introduction, Architecture, Configuration and its pages, Programmatic Usage and its pages, Integration and its pages, Document Format and its pages, Justification, Chinese, Japanese, Arabic and Cyrillic layout, Comics, Music Notation, Exercises, Composed Pages, Sandbox and its pages, Special inks and die-cuts, Print covers, InDesign, Agent Skill, Command Line, WebMCP, Contributing) are generated from the English MDX in [`docs/`](https://github.com/drnachio/postext/tree/develop/docs) by `apps/web/scripts/wiki/sync.ts`. Edit the MDX, then run the script (see [Development Setup](Development-Setup#updating-the-wiki)). The other pages are written here by hand. The illustrated, multilingual version of the docs is at [postext.dev/en/docs](https://postext.dev/en/docs).
