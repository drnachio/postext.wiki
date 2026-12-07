# Integration: Postext inside a content system

> The developer guide for building on Postext: content, editorial and review systems and reading apps that show laid-out pages. The model (Markdown as the truth, UTF-16 ranges, layout, pages, geometry, marks), every package and entry (postext, postext/geometry, postext/annotate, postext/worker, postext/bundle, postext-viewer and its entries), what stays in the host, reading paths by goal and the Cookbook's developer recipes

*Generated from [`docs/integration-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This chapter is for developers who build tools on Postext. Some build a system where authors write and editors correct a book. Others build an app where people read a book and make notes. This page explains how the parts fit together and which part does what. It also says what Postext leaves to the tool, such as who may change a text. It ends with the pages to read for each kind of work.

**A content system shows the book's real pages, lets people point at its words, and draws its own marks on them. Postext does the page work; the system keeps the workflow.**

This chapter is for developers who build on Postext. After it, a host can
lay out the books it keeps, show their pages, turn what people do on a page
into ranges of the text, draw marks, keep them through revisions, and let
people write on the pages, without reading Postext's source code.

## Two kinds of host

**Content, editorial and review systems.** A team writes and corrects books
in a content management system. It wants to see the pages as they will
print, select a sentence on page 37, attach a comment to it, strike a word
and write the correction between the lines, and find that comment again
after the author has rewritten the paragraph. A translation or review tool
asks the same questions. Each step needs to know where a piece of text lies
on a laid-out page, which is what Postext computes.

**Reading apps and viewers.** A reading app, an e-reader, a study platform
or a library's online reader shows the finished book. Its readers highlight
passages, write notes in the margin and find them again in the next
edition. Some apps draw the pages themselves, on a canvas of their own, in
3D, or as images. The calls are the same: nothing in the integration API
knows who is looking at the pages.

Both kinds of host use the same packages. The pages of this chapter speak of
"the host" for either.

## The model

**The Markdown is the truth.** A book is one Markdown file per chapter, a
configuration (its design), resources (figures and tables) and fonts. The
host keeps them. Everything Postext gives back, a page, a selection, a mark,
an edit, is stated in terms of that Markdown.

**Ranges are offsets in a chapter's file.** A range is `{ start, end }`:
UTF-16 code units in the chapter's Markdown string as it was laid out, the
front matter included, end excluded. `markdown.slice(start, end)` is the
text of the range. A range of one chapter means nothing in another, so a
host stores the chapter beside every range it keeps.

The work goes in four steps, each with its own calls:

| Step | From | To | Calls |
| --- | --- | --- | --- |
| Layout | Markdown and settings | A `VDTDocument`: every page, every line on it, and the offsets each line came from | `buildDocument`, `createLayoutWorker().build`, `buildBundle` |
| Pages | The document | Pixels: a canvas per page, an image, a PDF | `createViewer`, `renderPageToCanvas`, `renderPage` |
| Geometry | A range, or a point on a page | The rectangles the range covers, or the offset, word and block under the point | `rangeRects`, `caretRect`, `caretAt`, `wordAt`, `blockAt`, `wordRangeAt` |
| Marks | Ranges with a kind (highlight, strike, note…) | Shapes in the text's own frame, painted or written as SVG | `setAnnotations`, `layoutAnnotations`, `paintAnnotations`, `annotationsSvg` |

Two more calls keep the ranges right while the text changes. An **anchor**
(`textAnchor`) is a range stored with its words and some context;
`resolveAnchor` finds it in a later version of the text, or says that it
cannot. An **edit** is a range and the text that replaces it: the viewer
reports what a person types as edits, `applyEdit` writes one into the
Markdown, and `applyEdits` writes the host's own changes and carries every
other anchor along.

## The packages

`postext` and `postext-viewer` are released together. This chapter
documents `postext` 1.112.0 and `postext-viewer` 0.10.0. Both are on npm and
on JSR (`@postext/postext`, `@postext/viewer`); see
[Install](Integration-Quick-Start#install).

```sh
npm install postext postext-viewer
```

| Entry | For | Main names |
| --- | --- | --- |
| `postext` | Laying out a chapter or a book, painting pages, loading fonts and pictures, and the geometry calls a host needs | `buildDocument`, `buildDocumentWithFonts`, `prepareFonts`, `registerResourceImage`, `renderPageToCanvas`, `rangeRects`, `caretAt`, `wordAt`, `blockAt`, `wordRangeAt`, `sourceAt`, `continuationAfter`, `openBundle`, `buildBundle`, `createLayoutAhead` |
| `postext/geometry` | The geometry calls and the pieces they are built from (line placement, frame matrices, caret moves), for a host that paints its own caret or selection | `rangeRects`, `caretRect`, `moveCaret`, `blockFrameMatrix` |
| `postext/annotate` | Anchors, edits and marks: pure functions that run in a browser, a worker or Node | `textAnchor`, `resolveAnchor`, `applyEdits`, `mapOffset`, `layoutAnnotations`, `paintAnnotations`, `annotationsSvg`, `annotationAt` |
| `postext/worker` | The layout on a Web Worker, so the page stays free while a chapter is laid out | `createLayoutWorker`; its handle's `build`, `prepareFonts`, `registerFonts`, `warm`, `dispose` |
| `postext/bundle` | `.postext` files and stored settings: the bundle calls of `postext`, plus the low-level codec and the rules versions | `openBundle`, `createBundle`, `buildBundle`, `layOutChapter`, `CONFIG_VERSION`, `migrateConfig` |
| `postext-viewer` | The page viewer: pages in a scrolling column, selections and presses as Markdown ranges, marks, host layers, a caret and text input | `createViewer`, `DEFAULT_LABELS`, `viewerStyles` |
| `postext-viewer/react` | The viewer as a React component | `<PostextViewer>` |
| `postext-viewer/markdown` | An edit of the page written into Markdown, with Markdown's syntax escaped; pure, no browser needed | `applyEdit`, `escapeText`, `escapeLine` |
| `postext-viewer/editor` | The page editor for a host that keeps Markdown: a viewer, a layout worker, `applyEdit` and an undo history in one call | `createPageEditor`, `createHistory`, `groupOf` |
| `postext-viewer/editor/react` | The page editor as a React component, apart from `postext-viewer/react` so that a host of the viewer alone loads no layout worker | `<PageEditor>` |
| `postext-viewer/styles.css` | The viewer's stylesheet as a file, for a page whose content security policy refuses the `<style>` element the viewer adds (npm only) | loaded with `injectStyles: false` |

Everything runs in the browser. `postext`, `postext/geometry`,
`postext/annotate`, `postext/bundle` and `postext-viewer/markdown` also run
in Node, Bun and Deno, given an `OffscreenCanvas` such as `@napi-rs/canvas`
for the layout, so a server can write page images with their marks or a PDF
of comments (see [Server and pipelines](Integration-Server-and-Pipelines)).

## What stays in the host

Postext has no idea of people, roles, states or decisions. There is no
"reviewer", no "pending change", no "approve" button in any of these
packages, and there will not be. A content system already has its own model
of who may do what. It stores its comments and suggestions in its own
database. It decides whether a struck word is a suggestion, an order or a
change already made.

The host maps its records onto what Postext understands:

- a **range** of the Markdown (`{ start, end }`, UTF-16 offsets in the chapter's file, front matter counted);
- an **anchor**, the range with the text it covered and some context on each side, to store beside the record;
- an **annotation**, a range with a kind of mark (`highlight`, `underline`, `strike`, `replace`, `insert`, `note`, `box`), an optional colour, label or text;
- an **edit**, a range and the text that replaces it.

Everything else (threads, authors, notifications, accepting a suggestion and
writing it into the Markdown, saving, permissions) is the host's code.
`applyEdits` writes the Markdown and moves the other anchors, but deciding to
call it belongs to the host. The viewer refuses nothing on its own: a host
that locks part of the text refuses the selections and edits it reports
(`preventDefault()`).

## Where to start

Each path lists the pages in the order to read them.

**Show the pages of a book in a CMS, with selections and marks.**
1. [Quick start](Integration-Quick-Start): one chapter in the viewer, a selection turned into a highlight and stored.
2. [Loading books](Integration-Loading-Books): the host's storage to laid-out chapters, fonts and pictures, a worker, what to store.
3. [The page viewer](Integration-Page-Viewer), then the [Viewer reference](Integration-Viewer-Reference) for every option, event and method.
4. [Annotation marks](Integration-Annotation-Marks) for the kinds of mark and how they look.

**Keep comments in place while the text changes.**
1. [Anchors and edits](Integration-Anchors-and-Edits), before designing the tables: store anchors, not bare offsets.
2. [Loading books](Integration-Loading-Books#what-to-store) for the chapter texts the anchors count in.

**Draw on pages the host already shows** (page images from the command line, the HTML renderer, a canvas of its own).
1. [Text on the page](Integration-Text-on-the-Page): where a range lies, what is under a point.
2. [Annotation marks](Integration-Annotation-Marks): marks on a canvas or as SVG over an image.

**Build a reading app.**
1. [Quick start](Integration-Quick-Start).
2. [Reading apps and other viewers](Integration-Reading-Apps): a highlighter, a reader's notebook, and the same marks in a viewer the app draws itself.

**Let people write on the pages.**
1. [Editing on the page](Integration-Editing-on-the-Page): the caret, the keys, the input surface, `edit` events and `applyEdit`; and a host whose model is not Markdown.
2. [The page editor](Integration-Page-Editor): the whole loop in one call for a host that keeps Markdown, with undo, saving and the measured times of a key.

**Run Postext on a server or in a content pipeline.**
1. [Server and pipelines](Integration-Server-and-Pipelines): Node, page images with their marks, PDF, EPUB, Word and InDesign exports, the command line and checks.

**Go to production.**
1. [Production](Integration-Production): performance and memory budgets, security, accessibility, languages, versions, testing and troubleshooting.

## In the Cookbook

The [Cookbook](https://postext.dev/en/cookbook.md) has a part for developers: small runnable
examples of each step, each with its own CodePen.

| Task | Recipes |
| --- | --- |
| Show the pages | [A book in a page viewer](https://postext.dev/en/cookbook/book-in-a-page-viewer.md); [your own canvas, without the viewer](https://postext.dev/en/cookbook/own-canvas-page-view.md) |
| Read what people point at | [A selection as a Markdown range](https://postext.dev/en/cookbook/selection-as-markdown-range.md); [a click back to the source](https://postext.dev/en/cookbook/click-to-markdown-source.md) |
| Draw marks | [Highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md); [proofreading marks](https://postext.dev/en/cookbook/proofreading-marks-on-pages.md); [notes in the margin with a popover](https://postext.dev/en/cookbook/margin-notes-with-popovers.md); [search results on the pages](https://postext.dev/en/cookbook/search-results-on-pages.md); [the same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md) |
| Marks without the viewer | [Marks as SVG over page images, for a report](https://postext.dev/en/cookbook/marks-as-svg-over-pages.md) |
| Keep marks through revisions | [Anchors through a revision](https://postext.dev/en/cookbook/anchors-through-a-revision.md); [applying accepted edits and carrying the other notes](https://postext.dev/en/cookbook/applying-accepted-edits.md) |
| Reading apps | [A reader's highlighter](https://postext.dev/en/cookbook/reader-highlighter.md); [a reader's notebook](https://postext.dev/en/cookbook/reader-notebook.md) |
| Write on the page | [A page editor in one call](https://postext.dev/en/cookbook/writing-on-the-page.md); [edits into your own model](https://postext.dev/en/cookbook/edits-into-your-own-model.md); [two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md) |
