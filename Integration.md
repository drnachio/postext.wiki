# Integration: Postext inside a content system

> Developer guide for embedding Postext inside content systems, editorial tools, and reading apps: the Markdown-first model, every package entry point, host boundaries, reading paths, and Cookbook recipes

*Generated from [`docs/integration-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This chapter is for developers building applications on top of Postext. Whether you are creating an editorial workspace where teams write and proofread books or a reading app where people highlight passages and take notes, the same packages power both. This overview explains how the packages fit together, how Markdown offsets tie every rendered page back to its source, and which workflow responsibilities stay in your application. Use the reading paths at the end to jump straight to the guide that fits your project.

**Embed real typeset pages in your application, map user interactions back to source text, and render your own marks on top. Postext handles typesetting and page geometry; your application owns the workflow.**

This chapter gives developers everything needed to integrate Postext into a host application: laying out stored books, rendering pages, translating clicks and selections into Markdown ranges, drawing annotations that survive revisions, and enabling on-page editing—without having to read Postext's source code.

> **Figure: Architecture for integrating Postext into your application**
> Your app passes content and configuration to buildDocument() and reuses the resulting VDT tree across viewers, editors, or server-side PDF.
>
> *One TypeScript core powers interactive readers, visual editors, and batch PDF generation.*

## Two kinds of host

**Content, editorial, and review systems.** Publishing teams draft, proofread, and translate books inside a CMS or editorial workspace. They want to inspect real print pages, select a sentence on page 37 to attach a comment, strike a word and write a correction between the lines, and still find that comment after the author rewrites the paragraph. Translation and QA tools depend on the same foundation: knowing precisely where each span of source text lands on a laid-out page.

**Reading apps and viewers.** E-readers, study platforms, and digital libraries present finished publications to readers who highlight passages, jot margin notes, and expect those notes to carry over into the next edition. Some apps adopt Postext's built-in viewer; others paint pages onto a custom canvas, render them in 3D, or display pre-rendered images. The integration calls are identical—nothing in the API assumes who is looking at the pages.

Both kinds of application build on the same packages. Throughout this chapter, **"the host"** refers to whichever one you are building.

## The model

**Markdown is the source of truth.** A book consists of one Markdown file per chapter, a configuration object describing its design, resources (figures and tables), and fonts—all stored by the host. Every page, selection, mark, and edit that Postext returns is expressed in terms of that Markdown.

**Ranges are UTF-16 offsets inside a chapter file.** A range is `{ start, end }`, measured in UTF-16 code units against the chapter's Markdown string as laid out—front matter included, `end` exclusive—so `markdown.slice(start, end)` always returns the exact source text. Because offsets are local to one chapter, a host should always store the chapter identifier alongside every persisted range.

Integration flows through four stages, each with its own entry points:

| Step | From | To | Calls |
| --- | --- | --- | --- |
| Layout | Markdown and configuration | A `VDTDocument` containing every page, every line, and the source offsets each line came from | `buildDocument`, `createLayoutWorker().build`, `buildBundle` |
| Pages | The document | Rendered output: a canvas per page, raster images, or PDF | `createViewer`, `renderPageToCanvas`, `renderPage` |
| Geometry | A range, or a point on a page | The rectangles covering that range, or the offset, word, and block under that point | `rangeRects`, `caretRect`, `caretAt`, `wordAt`, `blockAt`, `wordRangeAt` |
| Marks | Ranges paired with a mark kind (highlight, strike, note…) | Shapes aligned to the text's own coordinate frame, painted on canvas or exported as SVG | `setAnnotations`, `layoutAnnotations`, `paintAnnotations`, `annotationsSvg` |

Two further primitives keep ranges intact as text evolves. An **anchor** (`textAnchor`) pairs a range with its quoted text and surrounding context; `resolveAnchor` relocates it in a later draft, or reports when the passage can no longer be matched. An **edit** pairs a range with its replacement text: the viewer emits user typing as edits, `applyEdit` writes a single edit into Markdown, and `applyEdits` applies a batch of host changes while shifting every other anchor along with them.

## The packages

`postext` and `postext-viewer` are released together. This chapter documents `postext` 1.112.0 and `postext-viewer` 0.10.0. Both packages are published on npm and JSR (`@postext/postext`, `@postext/viewer`); see [Install](Integration-Quick-Start#install).

```sh
npm install postext postext-viewer
```

| Entry | For | Main names |
| --- | --- | --- |
| `postext` | Laying out a chapter or full book, rendering pages, loading fonts and images, and core page geometry | `buildDocument`, `buildDocumentWithFonts`, `prepareFonts`, `registerResourceImage`, `renderPageToCanvas`, `rangeRects`, `caretAt`, `wordAt`, `blockAt`, `wordRangeAt`, `sourceAt`, `continuationAfter`, `openBundle`, `buildBundle`, `createLayoutAhead` |
| `postext/geometry` | Page geometry helpers and lower-level primitives (line placement, frame matrices, caret movement) for hosts drawing their own carets or selections | `rangeRects`, `caretRect`, `moveCaret`, `blockFrameMatrix` |
| `postext/annotate` | Anchors, edits, and visual marks—pure functions that run in browsers, workers, or Node | `textAnchor`, `resolveAnchor`, `applyEdits`, `mapOffset`, `layoutAnnotations`, `paintAnnotations`, `annotationsSvg`, `annotationAt` |
| `postext/worker` | Running layout inside a Web Worker so the main thread stays responsive | `createLayoutWorker`; its handle's `build`, `prepareFonts`, `registerFonts`, `warm`, `dispose` |
| `postext/bundle` | Reading and writing `.postext` archives and stored configs, including the low-level codec and schema migrations | `openBundle`, `createBundle`, `buildBundle`, `layOutChapter`, `CONFIG_VERSION`, `migrateConfig` |
| `postext-viewer` | Scrolling page viewer with selections and clicks mapped to Markdown ranges, marks, custom host layers, caret rendering, and text input | `createViewer`, `DEFAULT_LABELS`, `viewerStyles` |
| `postext-viewer/react` | React component wrapper around the page viewer | `<PostextViewer>` |
| `postext-viewer/markdown` | Pure helpers that apply page edits back into Markdown with proper syntax escaping—no browser required | `applyEdit`, `escapeText`, `escapeLine` |
| `postext-viewer/editor` | All-in-one page editor for Markdown-backed hosts: viewer, layout worker, `applyEdit`, and undo history wired together | `createPageEditor`, `createHistory`, `groupOf` |
| `postext-viewer/editor/react` | React component for the page editor, kept separate from `postext-viewer/react` so read-only viewers never bundle a layout worker | `<PageEditor>` |
| `postext-viewer/styles.css` | Standalone viewer stylesheet for strict Content Security Policies that disallow injected `<style>` tags (npm only) | loaded with `injectStyles: false` |

Every entry runs in the browser. `postext`, `postext/geometry`, `postext/annotate`, `postext/bundle`, and `postext-viewer/markdown` also run on Node, Bun, and Deno, which measure text from the font files with `measureWithFontFiles` (from `postext/shaping`); paired with an `OffscreenCanvas` implementation such as `@napi-rs/canvas`, a server also renders annotated page images or proofread PDFs (see [Server and pipelines](Integration-Server-and-Pipelines)).

## What stays in the host

Postext deliberately knows nothing about people, roles, workflow states, or editorial decisions. There is no "reviewer" role, no "pending change" status, and no "approve" button in these packages—by design. Every content system already has its own permission model, stores comments and suggestions in its own database, and decides whether a struck word is a proposal, an instruction, or an accepted change.

The host simply translates its domain records into four Postext primitives:

- a **range** in the Markdown (`{ start, end }`, UTF-16 offsets in the chapter file, front matter included);
- an **anchor**, capturing that range with its quoted text and surrounding context to store alongside your record;
- an **annotation**, pairing a range with a mark kind (`highlight`, `underline`, `strike`, `replace`, `insert`, `note`, `box`) and an optional colour, label, or text;
- an **edit**, pairing a range with its replacement text.

Everything else—threads, authors, notifications, accepting suggestions, saving changes, and permissions—lives in host code. `applyEdits` updates the Markdown and shifts surviving anchors, but deciding when to call it is up to your application. Likewise, the viewer enforces no read-only locks on its own: to protect a region of text, intercept the selection or edit event and call `preventDefault()`.

## Where to start

Pick the goal closest to yours and read the pages in order.

**Embed book pages in a CMS with selections and annotations.**
1. [Quick start](Integration-Quick-Start): render a chapter in the viewer, turn a selection into a highlight, and persist it.
2. [Loading books](Integration-Loading-Books): move from host storage to laid-out chapters, fonts, images, a layout worker, and storage design.
3. [The page viewer](Integration-Page-Viewer), followed by the [Viewer reference](Integration-Viewer-Reference) for every option, event, and method.
4. [Annotation marks](Integration-Annotation-Marks) for every mark kind and how each renders.

**Keep comments attached while the text changes.**
1. [Anchors and edits](Integration-Anchors-and-Edits)—read this before designing your database schema so you store anchors rather than bare offsets.
2. [Loading books](Integration-Loading-Books#what-to-store) for storing the exact chapter text those anchors count into.

**Overlay marks on pages your host already renders** (CLI page images, the HTML renderer, or your own canvas).
1. [Text on the page](Integration-Text-on-the-Page): map ranges to page rectangles and hit-test points back to source text.
2. [Annotation marks](Integration-Annotation-Marks): paint marks onto a canvas or export them as SVG over page images.

**Build a reading app.**
1. [Quick start](Integration-Quick-Start).
2. [Reading apps and other viewers](Integration-Reading-Apps): build a highlighter, a reader's notebook, and custom-rendered views using the same marks.

**Let users edit directly on the page.**
1. [Editing on the page](Integration-Editing-on-the-Page): caret movement, keyboard handling, the input surface, `edit` events, `applyEdit`, and integrating non-Markdown data models.
2. [The page editor](Integration-Page-Editor): the full editing loop in a single call for Markdown-backed hosts, complete with undo, saving, and measured keystroke latency.

**Run Postext on a server or in a publishing pipeline.**
1. [Server and pipelines](Integration-Server-and-Pipelines): Node integration, annotated page images, PDF, EPUB, Word, and InDesign exports, CLI workflows, and automated checks.

**Prepare for production.**
1. [Production](Integration-Production): performance and memory budgets, security, accessibility, multilingual support, versioning, testing, and troubleshooting.

## In the Cookbook

The developer section of the [Cookbook](https://postext.dev/en/cookbook.md) pairs each integration step with a small runnable example and its own CodePen.

| Task | Recipes |
| --- | --- |
| Show the pages | [A book in a page viewer](https://postext.dev/en/cookbook/book-in-a-page-viewer.md); [your own canvas, without the viewer](https://postext.dev/en/cookbook/own-canvas-page-view.md) |
| Read what people point at | [A selection as a Markdown range](https://postext.dev/en/cookbook/selection-as-markdown-range.md); [a click back to the source](https://postext.dev/en/cookbook/click-to-markdown-source.md) |
| Draw marks | [Highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md); [proofreading marks](https://postext.dev/en/cookbook/proofreading-marks-on-pages.md); [notes in the margin with a popover](https://postext.dev/en/cookbook/margin-notes-with-popovers.md); [search results on the pages](https://postext.dev/en/cookbook/search-results-on-pages.md); [the same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md) |
| Marks without the viewer | [Marks as SVG over page images, for a report](https://postext.dev/en/cookbook/marks-as-svg-over-pages.md) |
| Keep marks through revisions | [Anchors through a revision](https://postext.dev/en/cookbook/anchors-through-a-revision.md); [applying accepted edits and carrying the other notes](https://postext.dev/en/cookbook/applying-accepted-edits.md) |
| Reading apps | [A reader's highlighter](https://postext.dev/en/cookbook/reader-highlighter.md); [a reader's notebook](https://postext.dev/en/cookbook/reader-notebook.md) |
| Write on the page | [A page editor in one call](https://postext.dev/en/cookbook/writing-on-the-page.md); [edits into your own model](https://postext.dev/en/cookbook/edits-into-your-own-model.md); [two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md) |
