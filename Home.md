# Postext Wiki

**A programmable typesetter for the web.**

Postext is a browser-native layout engine that brings the rules of print typesetting to the web. It takes enriched markdown with figures, tables, notes and citations, and sets it as a book or a magazine: columns that end level, no orphans or widows, hyphenation, floats, footnotes, running heads, a table of contents and an index. The same layout comes out as **canvas**, **HTML**, **PDF**, **EPUB 3** or a **3D book**.

It is built on [`@chenglou/pretext`](https://github.com/chenglou/pretext) for DOM-free text measurement.

- **Repository:** [drnachio/postext](https://github.com/drnachio/postext)
- **Website, docs, Sandbox and Cookbook:** [postext.dev](https://postext.dev), in English, Spanish, Catalan, Chinese and Arabic
- **npm:** [`postext`](https://www.npmjs.com/package/postext), [`postext-pdf`](https://www.npmjs.com/package/postext-pdf), [`postext-epub`](https://www.npmjs.com/package/postext-epub), [`postext-folio`](https://www.npmjs.com/package/postext-folio), [`postext-citeproc`](https://www.npmjs.com/package/postext-citeproc), [`postext-cli`](https://www.npmjs.com/package/postext-cli)
- **Command line:** one self-contained executable per system, on every [release](https://github.com/drnachio/postext/releases/latest) (see [[Command Line|Command-Line]])
- **License:** MIT

---

## Start here

- [[Introduction]] — what Postext is and the problem it solves.
- [[Features]] — everything it does today, with links to the details.
- [[Getting Started|Getting-Started]] — install, first layout, PDF, EPUB, 3D book, worker.
- [[Sandbox]] — the in-browser editor at [postext.dev/en/sandbox](https://postext.dev/en/sandbox).
- [[Cookbook and Showcase|Cookbook-and-Showcase]] — complete examples and the showcase books.

## Writing and configuring

- [[Document Format|Document-Format]] — the markdown Postext reads: directives, resources, footnotes, citations, index marks.
- [[Configuration]] — every setting, split into:
  [page and layout](Configuration-Page-and-Layout) ·
  [text](Configuration-Text) ·
  [notes and references](Configuration-Notes-and-References) ·
  [East Asian typography](Configuration-East-Asian-Typography) ·
  [resources](Configuration-Resources) ·
  [styles](Configuration-Styles) ·
  [comics](Configuration-Comics) ·
  [fonts, colours and viewers](Configuration-Fonts-Colors-and-Viewers)
- [[Hyphenation and Justification|Hyphenation-and-Justification]] — Knuth-Plass line breaking and hyphenation.
- [[Chinese Layout|Chinese-Layout]], [[Japanese Layout|Japanese-Layout]] and [[Arabic Layout|Arabic-Layout]] — guides to books in those scripts.
- [[Comics]] — comic pages, manga and newspaper strips: panels, lettering and reading direction.
- [[Agent Skill|Agent-Skill]] — `postext-port`, for turning existing publications into Postext projects with a coding agent.
- [[Command Line|Command-Line]] — `postext`, one executable for macOS, Linux and Windows: PDF, HTML, EPUB, page images, Word, bundles and checks, with JSON output for scripts and agents.
- [[WebMCP]] — what an agent in the browser can do with the Sandbox through its 36 WebMCP tools (look at the pages, change any setting, edit the text, add resources, run the checks, export) and the call for each one, with real arguments and answers.

## Using it from code

- [[Programmatic Usage|Programmatic-Usage]] — workers, HTML viewer, PDF, Folio, EPUB and `.postext` bundles.
- [[API Reference|API-Reference]] — the public entry points of every package.
- [[Packages]] — what each package does and how they are released.

## Internals and contributing

- [[Architecture]] — the Virtual Document Tree, the layout passes and the convergence loop.
- [[Project Structure|Project-Structure]] — the monorepo map.
- [[Development Setup|Development-Setup]] — build, test, release.
- [[Contributing]] — how to help.
- [[Roadmap]] — what is done and what is open.

---

## About this wiki

The doc pages (Introduction, Architecture, Configuration, Document Format, Justification, Sandbox, Chinese, Japanese and Arabic layout, Comics, Agent Skill, Command Line, WebMCP, Contributing) are generated from the English MDX in [`docs/`](https://github.com/drnachio/postext/tree/develop/docs) by `apps/web/scripts/wiki/sync.ts`. Edit the MDX, then run the script (see [Development Setup](Development-Setup#updating-the-wiki)). The other pages are written here by hand. The illustrated, multilingual version of the docs is at [postext.dev/en/docs](https://postext.dev/en/docs).
