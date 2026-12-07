# Integration: loading books

> From the host's storage to a laid-out document and back: Markdown and settings, .postext bundles (openBundle, loadBundleFonts, registerBundleImages, buildBundle, layOutChapter), fonts and pictures, the chapters of a book (continuation, outline, pageIndexOffset, ownChapter), layout in a worker (createLayoutWorker, progress, stats, cancelling, tapesKey), caches, what to store, engine upgrades (configVersion, migrateConfig) and languages

*Generated from [`docs/integration-books-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-books-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-books), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It explains how a system that keeps books in its own database turns them into pages. It covers the text of each chapter, the design settings, the fonts and the pictures. It shows how the chapters of a book follow one another, with their page numbers and contents. It shows how to do the work in the background so the screen stays quick while people type. It says what to save, and how to keep old books looking the same after an update of Postext.

**A host keeps a book as Markdown files, settings, pictures and fonts. Postext turns them into laid-out documents, one per chapter, and lays a chapter out again each time its text changes.**

Every other page of this chapter starts from a laid-out document: the
`VDTDocument` that `buildDocument` returns. This page is the way there from
the host's storage, and the way to keep that document current while people
work on the book.

| The host keeps | It goes to | Section |
| --- | --- | --- |
| One Markdown file per chapter, and the book's settings | `buildDocument({ markdown, resources }, config)` | [Markdown and settings](#markdown-and-settings) |
| A `.postext` file | `openBundle`, then `buildBundle` | [Bundles](#bundles) |
| Font files and pictures | `prepareFonts`, `registerResourceImage` | [Fonts and pictures](#fonts-and-pictures) |
| A book of many chapters | `buildBundle`, or one chapter with its `continuation` and `outline` | [Chapters of a book](#chapters-of-a-book) |
| A chapter people are writing | `createLayoutWorker().build(…, { tapesKey })` | [Layout in a worker](#layout-in-a-worker) |

[Programmatic usage](Programmatic-Usage) and
[Bundles](Programmatic-Usage-Bundles) describe every call in full. This
page puts them in the order a host uses them.

## Markdown and settings

A document is laid out from two values: the content and the settings.

```js
import { buildDocument } from 'postext';

const doc = buildDocument(
  { markdown, resources },          // the content: one chapter
  config,                           // the settings: the book's design
);
```

| Field of the content | What it holds |
| --- | --- |
| `markdown` | The chapter's text, front matter included. Every offset the engine and the viewer report counts in this string. |
| `resources` | The figures and tables the text embeds (`::resource{id="…"}`) or cites (`:ref{id="…"}`). A picture names its file by `bitmap.fileId` or `svg.fileId` and gives its size in pixels. |
| `metadata` | Title, author and the rest, for running heads and the PDF. The chapter's own front matter wins over it. |
| `continuation` | What the chapters before this one left: pages, page numbering, heading and resource counters. See [Chapters of a book](#chapters-of-a-book). |
| `outline` | The book's headings and index marks with their pages, for a chapter that prints the contents or an index. |
| `editing` | `true` for a chapter people write in on the page: every space has its own caret stop and an empty paragraph is a block. A text without these is laid out as without the option. See [the editing layout](Integration-Editing-on-the-Page#what-is-typed-has-a-place-the-editing-layout). |

The settings are a `PostextConfig`: any part of it, with the engine's
defaults for the rest. The host stores the object as its design editor or
the Sandbox wrote it, and passes it to every layout of the book. The
[Configuration](Configuration) pages describe every field.

`buildDocument` runs on the thread that calls it and returns when the
chapter is laid out. It does not stop at a wrong reference or an unknown
style: it sets a fallback and records it in `doc.contentWarnings`, each
entry with a `kind` and, for the content kinds, the range of the Markdown
(`sourceStart`, `sourceEnd`) and the page. A face the font set could not
give is a `fontFallback` entry. A host shows these beside the text, as the
Sandbox's checks do. The kinds are listed under
[Warnings in the document](Programmatic-Usage#warnings-in-the-document).

**The offsets.** Every range of these pages counts UTF-16 code units in the
`markdown` string as it was passed: the front matter counts, a `\r` before a
line break counts, and a character outside the Basic Multilingual Plane (an
emoji, a rare Chinese character) counts two. Store the text exactly as it
was laid out. A host that changes line endings or Unicode normalisation when
it saves moves every offset after the change; do it once, on import, before
any anchor is made.

## Bundles

A `.postext` file is a whole book in one zip: a `preset.json` manifest, one
Markdown file per chapter, the pictures and the font files. The Sandbox, the
command line and the agent skill read and write it. A host can store the
file as it is, or open it once and keep its parts in its own tables.

```js
import { openBundle, loadBundleFonts, registerBundleImages, buildBundle } from 'postext';

const bundle = await openBundle(await file.arrayBuffer(), { locale: 'en' });
await loadBundleFonts(bundle);      // its faces, into document.fonts and the font registry
await registerBundleImages(bundle); // its pictures, decoded for the canvas

const docs = buildBundle(bundle);   // one VDTDocument per chapter, in book order
```

| Field of `openBundle`'s result | What it holds |
| --- | --- |
| `chapters` | `{ title, file, markdown }` per chapter, in book order. The offsets of each chapter count in its `markdown`. |
| `config` | The settings, ready for `buildDocument`, with the edition's language applied and `customFonts` naming the bundle's own font files. A manifest written by an older engine is read through `migrateConfig` (see [Engine upgrades](#engine-upgrades)). |
| `resources` | The resources, with the captions of the language read. |
| `files` | Every file of the zip by its path. A resource's `fileId` is that path, so `bundle.files.get(fileId)` gives the bytes. |
| `fonts` | One entry per face: `{ family, weight, style, format, file, bytes }`. |
| `locale`, `locales` | The language read, and every language the book carries. |
| `start` | Where the book starts when it is part of a longer one (page 58, chapter 4). `buildBundle` lays the first chapter out from there. |
| `warnings` | What could not be read: a font file the zip does not hold, a missing print master. |

`openBundle` throws when the bytes are not a zip, when there is no valid
`preset.json`, or when a chapter or a picture the manifest names is missing.

`createBundle({ name, chapters, config, resources, files })` writes the
file from the host's own records, for an export or a hand-over to the
Sandbox or the command line. Its `bytes` are the `.postext` file.

`layOutChapter(job, context)` is the step `buildBundle` takes for each
chapter, for a host that spreads the chapters over workers of its own
(`buildBundleParallel`). [Bundles](Programmatic-Usage-Bundles) has every
field, books in several languages, design bundles and the low-level codec.

## Fonts and pictures

### Fonts for the layout

The layout measures each word with the faces the font set has when it runs.
A face that is not loaded is measured as a fallback font, and the lines break
for that font. A page painted later with the real face then shows text that
runs past the measure or stops short of it. Load every face before the first
layout.

`prepareFonts(content, config, options)` loads the faces a configuration and
its text ask for: the body, the headings, lists, boxes, tables, running heads
and the rest, in each weight and slant the settings use, for the characters
the text holds. A face the page declares (an `@font-face` rule, a `FontFace`
already added) is loaded through the font set. A face the page does not
declare is asked of `resolve`, which answers with the files:

```js
import { prepareFonts, buildDocument } from 'postext';

// The host's own font store: a URL (or bytes) for a face, or null.
async function resolve(family, weight, style) {
  return `/fonts/${family.replaceAll(' ', '')}-${weight}-${style}.woff2`;
}

const report = await prepareFonts({ markdown, resources }, config, { resolve });
// report.loaded, report.missing, report.synthesized: { family, weight, style }[]
const doc = buildDocument({ markdown, resources }, config);
```

`resolve(family, weight, style, { text, codePoints })` may also answer
several files (the `unicode-range` slices of a face). A family served in
slices, such as the Chinese, Japanese and Arabic families of Google Fonts and
Fontsource, brings only the slices the text needs.
`buildDocumentWithFonts(content, config, { resolve })` prepares the faces,
lays out, loads any face the pages turned out to need, and lays out again.
The resolver's contract, the report and figure styles are in
[Loading fonts before layout](Programmatic-Usage#loading-fonts-before-layout).

A bundle carries its faces. `loadBundleFonts(bundle)` adds them to
`document.fonts` and to the engine's font registry. A family the bundle
names but does not carry (one it expects from Google Fonts) still has to be
loaded by the host, with `prepareFonts`.

Faces that arrive later (a slice for a character just typed, a weight the
pages turned out to use) are seen by the next layout. `onFontsChanged`
tells the host when that happens, so it can lay the chapter out again:

```js
import { onFontsChanged } from 'postext';

const off = onFontsChanged((families) => relayout()); // the host's own function
```

### Fonts in a layout worker

A worker has a font set of its own. It holds the faces sent to it and the
fonts installed on the system, and none of the page's web fonts. Text in a
family the worker does not have is measured with a fallback font: the
worker's client prints one console warning per family, and the build's
stats list it in `missingFonts`.

`worker.prepareFonts(content, config, options)` runs `prepareFonts` on the
page and sends the worker the files of every face it found in the font
registry: the resolver's files, a bundle's faces, and the page's own
`@font-face` rules where the page can read their files. A host with the
bytes at hand sends them itself:

```js
await worker.registerFonts([
  { family: 'EB Garamond', weight: 400, style: 'normal', buffer: regularBytes },
  { family: 'EB Garamond', weight: 400, style: 'italic', buffer: italicBytes },
]);
```

`registerFonts` transfers each `buffer`: the host's copy is empty afterwards,
so send a copy of bytes it keeps. A family whose files change under the same
name is dropped first with `unregisterFonts([family])`.

### Pictures

The layout reads a picture's size from its resource: `bitmap.width` and
`bitmap.height` in pixels, or the SVG's. It needs no image. The painting
needs the decoded image, registered under the resource's `fileId` before
the page is painted:

```js
import { registerResourceImage, registerSvgImage } from 'postext';

// A bitmap.
const blob = await (await fetch(`/media/${fileId}`)).blob();
registerResourceImage(fileId, await createImageBitmap(blob));

// An SVG: its markup, with the faces its text names embedded.
await registerSvgImage('map.svg', svgText);
```

A picture that is not registered is painted as a grey box marked "Image"
or "SVG", and the rest of the page as usual. `registerBundleImages(bundle)` registers
every picture of a bundle. The images are kept per copy of the engine's
module, on the page where they are painted: a layout worker does not need
them. A picture that arrives after the viewer painted its page needs
`viewer.repaint()`.

## Chapters of a book

A book is laid out one chapter at a time. Each chapter goes on from the one
before it: its first page falls on the side the pages before it leave, its
page numbers go on, its first `#` heading is the next chapter number, and
its figures go on being numbered. A chapter that prints the contents
(`:::toc`) or an index (`:::index`) needs the pages of every chapter.

### The whole book

`buildBundle` does all of this for any object with `chapters`, `config` and
`resources`, not only for an opened bundle:

```js
import { buildBundle, createBundleLayoutCache } from 'postext';

const layoutCache = createBundleLayoutCache(); // kept for the life of the book on screen

const docs = buildBundle(
  { chapters: rows.map((row) => ({ markdown: row.markdown })), config, resources },
  { layoutCache, onChapter: (index, doc) => progress(index) },
);
```

- **The book's metadata.** The first chapter's front matter is the book's: its `title` and `author` reach every chapter's running heads and `doc.metadata`. A front-matter block at the top of a later chapter is not read, and its characters still count in that chapter's offsets.
- **The contents and the index.** The book is laid out again, up to three times, while the page labels the contents print still move.
- **Only what changed.** With a `layoutCache` handed to every build, a chapter whose inputs did not change is taken from the build before. `layoutCache.stats.laidOut[i]` says which chapters were laid out. The cache does not see the fonts: make a new one when the faces change.
- **A thread.** `buildBundle` runs on the thread that calls it. Call it where a busy page does not matter (an import, an export, a server), or in a worker of the host's own. `buildBundleParallel(book, { layOutChapters })` gives the same documents from an executor that lays several chapters out at once, on as many workers as the host starts.

Each document knows where it stands: `doc.pageIndexOffset` is the number of
pages before it in the book, and each page's `pageLabel` is the number
printed on it.

### One chapter in the viewer

The viewer shows one document. For chapter `i`:

```js
import { createViewer } from 'postext-viewer';

const viewer = createViewer(el, {
  document: docs[i],
  markdown: rows[i].markdown,
  geometry: { ownChapter: i },          // the chapter's position in the book
  spread: 'facing',                     // pairs pages by pageIndexOffset, as the book is bound
  labels: { page: 'Page {label}' },     // the printed page number, not the count from 1
});
```

The selection, the presses and the marks count in that chapter's Markdown.
A page of a composed book can hold text that a story carried in from another
chapter; there the viewer's `click` and `caretAt` give a `chapter` beside the
offset, and `ownChapter` tells the engine which number means the document's
own file (see [Text on the page](Integration-Text-on-the-Page)). A host
stores the chapter beside every anchor, since an anchor's offsets mean
nothing in another chapter's file.

### One chapter on its own

While a person works on one chapter, the host lays out that chapter alone,
in a worker, many times. It gives the chapter what the book around it
would: a `continuation` and the book's `outline`. Both are read from a
layout of the whole book:

```js
import { continuationAfter, contentOutline, outlineFromDoc } from 'postext';

/** What chapter `i` needs from the rest of its book, read from `docs`
 *  (one laid-out document per chapter, from buildBundle). */
function chapterContext(chapters, docs, config, resources, i) {
  let counters;                // the counters at the end of the chapters so far
  let inherited;               // those chapter `i` starts from
  const outline = [];
  chapters.forEach(({ markdown }, k) => {
    if (k === i) inherited = counters;
    outline.push(...outlineFromDoc(docs[k], contentOutline({ markdown, resources }, config, counters).outline));
    counters = continuationAfter({ markdown, resources }, config, counters);
  });
  const before = docs[i - 1];
  const last = before?.pages.at(-1);
  const continuation = before && {
    ...inherited,
    pageIndexOffset: (before.pageIndexOffset ?? 0) + before.pages.length,
    pageNumbering: { startAt: last.pageNumberValue + 1, format: last.pageNumberFormat },
  };
  return { continuation, outline, metadata: docs[0].metadata };
}
```

- `continuationAfter(content, config, before)` reads the counters from the text alone, with no layout: headings, figures and tables, footnotes numbered through the book, the open `:::part`. Chain it chapter by chapter.
- The page half (`pageIndexOffset`, `pageNumbering`) comes from the pages before. An edit that changes a chapter's page count moves the side every later chapter starts on, so the host lays the book out again (with its `layoutCache`, only what moved) when a chapter's last page changes.
- Pass `outline` to every chapter laid out alone, not only to the one that prints the contents. A chapter without it derives an outline of its own and lays itself out again until its page labels settle; in an editing build that is one more pass on every key.
- A book that prints its total page count (`{bookTotalPages}`) also passes `bookPageCount` in the continuation.

The function covers a book whose stories do not jump between chapter files.
A book with such jumps (composed pages whose text goes on in a later
chapter) is laid out with `buildBundle`, which hands the stories on.

## Layout in a worker

A chapter laid out for the first time takes a tenth of a second or more,
and a whole book seconds. On the page's main thread that time blocks
typing, scrolling and painting. `postext/worker` runs the same layout on a Web Worker:

```js
import { createLayoutWorker } from 'postext/worker';

const worker = createLayoutWorker();
await worker.prepareFonts({ markdown, resources }, config, { resolve });

const doc = await worker.build({ markdown, resources }, config);
```

`build(content, config, options)` takes what `buildDocument` takes and
resolves with the same document. The worker keeps a measurement cache for
its whole life, so a second build of a text with one changed paragraph
measures that paragraph alone.

| Option of `build` | What it does |
| --- | --- |
| `signal` | An `AbortSignal`. Aborting it rejects the build with an `AbortError`; the worker stops it at the next block, or drops it if it has not started. |
| `onProgress` | Called at most every 80 ms with `{ pass, blocks, totalBlocks, pages }`: the placement pass, the blocks placed out of all, the pages opened. |
| `onStats` | Called before the build resolves with `{ passes, totalMs, cached?, missingFonts?, tapes?, pagesSent? }`. |
| `resourcesKey` | A name for the resource list. Builds under the same key send the list once; the worker keeps it. Change the key when the list changes. |
| `cacheKey` | A fingerprint of everything the document depends on. The worker keeps its last eight documents by key and answers a repeat from them. |
| `tapesKey` | The name of the document being edited (a chapter's id). See [A chapter that changes](#a-chapter-that-changes). |

The settings cross to the worker once. The client compares each build's
`config` with the last one it sent, by its JSON text, and when it reads the
same it sends a number in its place; the worker lays out with the object it
holds. A `config` changed in place is therefore seen and sent again. A
`config` that cannot be written as JSON (one with a cycle) is sent with every
build.

### Builds in order

The worker lays out one build at a time, in the order they were asked for.
A new build does not stop an older one. A preview that only wants the last
text aborts the build before it:

```js
let pending = null;

async function relayout(markdown) {
  pending?.abort();
  pending = new AbortController();
  try {
    const doc = await worker.build({ markdown, resources }, config, { signal: pending.signal, resourcesKey });
    viewer.setDocument(doc, { markdown });
  } catch (error) {
    if (error.name !== 'AbortError') throw error;
  }
}
```

`worker.dispose()` ends the worker and rejects every build still pending
with an `AbortError`. Call it when the view that owns the worker goes away.

### A chapter that changes

`tapesKey` names the chapter being edited. The worker keeps what the last
build under that name recorded, the checkpoints of each placement pass, and
lays the next text out from the page before the edit. It then sends only
the pages that changed (`stats.pagesSent`), and the client gives the host
the same page objects as before for the others. `viewer.setDocument` keeps
those pages, their painting and the host's layers without comparing them.

```js
const doc = await worker.build(
  { markdown, resources, editing: true, continuation, outline, metadata },
  config,
  { tapesKey: chapterId, resourcesKey },
);
viewer.setDocument(doc, { markdown, caret });
```

- One name at a time. A build under another name starts that chapter anew, and drops what the worker held for the first one.
- A chapter of fewer than 24 pages is laid out whole on every build, under a name or not: below that size recording the checkpoints costs more than it saves.
- A document built under a name is not kept in the document cache.
- The pages kept from the build before are the same objects, with their offsets moved in place to the new text. A document an earlier build under the name returned is therefore not a record of its own text: keep the Markdown beside it, or keep the latest document only.
- The option is marked experimental in the types: its name and shape may still change in a minor release.

The page editor (`createPageEditor` of `postext-viewer/editor`) drives the
worker this way, and is the model for a host that writes its own loop:

- It starts one worker of its own, or takes the host's (`worker`), and builds every state of the text under one name, with `editing: true`, a `resourcesKey` that changes when `setConfig` brings a new resource list, and the settings sent once.
- It prepares the fonts on the worker before the first layout, after a new design, and again when a character is typed that no text before had: its face may be in another slice of the family. No layout starts while fonts are on their way.
- It keeps one build in flight. When it lands and the text has moved on, it asks for the text as it is now. Builds are not aborted: a key typed during a build is laid out by the build after it.
- Its `layout` option replaces the worker with a function of the host's, `(content, config) => document`. A host whose chapter sits in a book adds the chapter's context there:

```js
import { createPageEditor } from 'postext-viewer/editor';

const { continuation, outline, metadata } = chapterContext(chapters, docs, config, resources, i);
const editor = await createPageEditor(el, {
  markdown: chapters[i].markdown,
  config,
  resources,
  layout: (content, settings) => worker.build(
    { ...content, continuation, outline, metadata },
    settings,
    { tapesKey: chapterIds[i], resourcesKey },
  ),
  viewer: { geometry: { ownChapter: i } },
});
```

With `layout` the editor does not load fonts: the host prepares them on its
worker first. [The page editor](Integration-Page-Editor) has the
rest: history, layout ahead of the worker on the page's own thread, saving,
and the measured times of a key.

### From a CDN

With a bundler (Vite, webpack, Next.js) `createLayoutWorker()` needs no
options: the bundler emits the worker as a file of the app. Loaded from
esm.sh, it starts the matching worker of the same version through a
one-line module in a `blob:` URL. Any other server is named with
`createLayoutWorker({ url })`, and must allow cross-origin requests. See
[Loading the worker from a CDN](Programmatic-Usage#loading-the-worker-from-a-cdn).

## Caches

| Cache | Where | Keeps | Dropped |
| --- | --- | --- | --- |
| Measurements | The worker, one for its life; on the main thread, the `createMeasurementCache()` the host passes to `buildDocument` or `buildBundle` | Every paragraph measured, by its text, fonts, width and line-breaking options | Per family, when that family's faces change |
| Documents | The worker | The last eight documents, by `cacheKey` | When any face changes |
| Checkpoints | The worker | One chapter's, by `tapesKey` | On a build under another name |
| Chapters of a book | The host's `createBundleLayoutCache()` | Each chapter's document, by its inputs | Never by itself: make a new one when the faces change |
| Pages on screen | The viewer | The painting of each page in view | When the page leaves the painted window or changes |

`worker.warm(content, config, { cacheKey })` lays a document out into the
worker's cache without sending it back, for a chapter the person may open
next. The next `build` with that key answers at once. The `editing` option
is part of the key the worker uses; the host need not put it in its own.

A `cacheKey` is the host's to make, from what the layout reads: the
Markdown, the settings, the resources, the continuation and outline, and
the engine version. `stableStringify(value)` of `postext` writes JSON with
the keys of every object sorted, so equal contents give equal text, and
`hashStringWide(text)` hashes it into two 32-bit hashes and the length, a key
that does not confuse two long texts:

```js
import { hashStringWide, stableStringify } from 'postext';
import postextPackage from 'postext/package.json' with { type: 'json' };

const ENGINE = postextPackage.version; // '1.112.0'
const cacheKey = hashStringWide(stableStringify([ENGINE, markdown, config, resourcesKey, continuation, outline]));
```

## What to store

What a host keeps for a book, and why:

| Record | Why |
| --- | --- |
| One Markdown text per chapter, in book order | Anchors, marks and edits count in one chapter's text. A book stored as one text would move every offset of every chapter after an edit. |
| The settings, with `configVersion` | The settings say how the book is set; the version says under which rules they were written, so a later engine reads them as they were meant (see [Engine upgrades](#engine-upgrades)). |
| The resources, and their files by `fileId` | A resource record holds the caption, the table or the picture's size; the file is painted. The `fileId` is the link between them. |
| Font files, or where to get them | The pages are only right with the faces they were laid out with. |
| The engine version the pages were laid out with | To know when stored pages, page counts and page images are stale. |
| Per chapter, its page count and the number of its last page, with stamps | A book opens with its chapters already in place, and lays out only the chapter on screen. |

A schema, in SQL; any store that keeps the same fields will do:

```sql
create table books (
  id              text primary key,
  config          json not null,      -- PostextConfig, as the host's design editor wrote it
  config_version  integer not null,   -- CONFIG_VERSION when config was written (22 in postext 1.112.0)
  locale          text not null
);

create table chapters (
  id        text primary key,
  book_id   text not null references books(id),
  position  integer not null,         -- book order, from 0: the `ownChapter` of the viewer
  markdown  text not null             -- byte for byte what was laid out
);

create table resources (
  id       text not null,             -- the id the Markdown names
  book_id  text not null references books(id),
  record   json not null,             -- Resource: kind, caption, bitmap { fileId, width, height }…
  primary key (book_id, id)
);

create table files (
  book_id  text not null references books(id),
  file_id  text not null,             -- a resource's fileId, or a font's
  bytes    blob not null,
  primary key (book_id, file_id)
);

-- What a layout of each chapter gave, valid while its stamps match.
create table chapter_pages (
  chapter_id        text primary key references chapters(id),
  engine            text not null,     -- the postext version
  inputs            text not null,     -- hashStringWide(stableStringify(...)) of what the chapter is laid out from
  page_count        integer not null,
  last_page_number  integer not null,
  last_page_format  text not null
);
```

The page records are a host's own; the engine has no format for them. A
record whose stamps match gives the next chapter its `pageIndexOffset` and
`pageNumbering` without a layout. The Sandbox keeps the same records, and
writes them into the `.postext` files it exports as `layouts.json`, which
`openBundle` ignores. [Server and pipelines](Integration-Server-and-Pipelines)
covers that file.

The anchors of comments and highlights go in tables of their own, with the
chapter's id beside each one: see [Anchors and edits](Integration-Anchors-and-Edits).

## Engine upgrades

A book laid out and approved must keep its pages when the host takes a new
release of Postext. The engine has three means to that end, and the host one.

**Rules are numbered.** `CONFIG_VERSION` (22 in postext 1.112.0) names the
rules a configuration is written for. When a release changes what a setting
means, or what the engine does where no setting is given, the number goes
up, and `migrateConfig` writes into an older configuration the value that
keeps the old result: a pin. Store the number with the settings, and read
the settings through `migrateConfig`:

```js
import { CONFIG_VERSION, migrateConfig } from 'postext/bundle';

const book = await db.getBook(bookId);          // the host's own call
const chapters = await db.getChapters(bookId);  // the host's own call
let config = book.config;
if (book.config_version !== CONFIG_VERSION) {
  config = migrateConfig(config, book.config_version, { content: chapters.map((c) => c.markdown) });
  await db.saveConfig(bookId, config, CONFIG_VERSION); // once: never migrate the same settings twice
}
```

`content` is the book's Markdown. Most pins are given only where the text
has what they are about (maths, an inline figure, a heading), which keeps
the stored settings short. Without it every pin the version calls for is
given. Migrate once and store the result under the new number: some pins
multiply a value, and a configuration migrated twice would change twice.
`openBundle` does this for a bundle's manifest. The pins, one per change of
rules, are listed under [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier).

**New levers are off.** A new behaviour that would move lines in a book laid
out before arrives as a setting that is off by default, such as
`shrinkListSpacing` of [column balancing](Configuration-Widows-Orphans-and-Balancing).
A book takes it when its designer turns it on.

**Fixes can still move a page.** A fix to the layout that has no setting and
no pin applies to every book.

**The host pins the version.** Name the exact versions in the host's
dependencies, without a range, and the same version on a CDN:

```json
{
  "dependencies": {
    "postext": "1.112.0",
    "postext-viewer": "0.10.0"
  }
}
```

`postext` and `postext-viewer` are released together, and the viewer asks
for the engine release it was built with, or a later 1.x, as its peer
(`postext-viewer` 0.10.0 with `postext` 1.112.0). Before taking a new one, lay the
stored books out with the old version and the new and compare, chapter by
chapter, the page counts and the page each heading lands on. `postext info
book.postext --pages --json` gives the pages of a bundle from the command
line (see [Server and pipelines](Integration-Server-and-Pipelines)). Store the
engine version beside the page records and the page images, and treat
records of another version as stale.

## Languages and writing directions

The settings carry the language: `locale` (`'en-us'`, `'ar'`, `'ja'`) sets
the hyphenation, the built-in labels of figures and tables, the language the
text is shaped in, and the direction. `direction: 'auto'`, the default, sets a book in Arabic,
Hebrew, Persian or Urdu right to left; `layout.writingMode: 'vertical-rl'`
sets a Chinese or Japanese book in vertical lines. See
[Text direction](Configuration-Hyphenation-and-Language#text-direction) and
[Vertical writing](Configuration-Page-and-Layout#vertical-writing).

Nothing changes for the host. The offsets are positions in the Markdown,
which keeps the text in reading order whatever the direction, so an anchor,
a mark and an edit are the same calls on a right-to-left page and on a
vertical page. The engine and the viewer turn the offsets into the right
shapes: rotated pieces on a vertical page, pieces that run from the right
on an Arabic line. A book bound on its right edge (Arabic, vertical
Japanese) pairs its pages the other way in `spread: 'facing'`.

- **Fonts.** A family served in `unicode-range` slices brings the slices the text needs through `prepareFonts`. For a vertical page, `loadVerticalAlternates(family, faces)` loads the font's vertical forms of the punctuation, where the browser applies them to canvas text.
- **Editions.** A bundle in several languages is opened in one with `openBundle(bytes, { locale })`. Each language has chapters of its own, so the host keeps a chapter text, and its anchors, per language.
- **The viewer's words.** The viewer names its pages and announces selections in English unless its `labels` say otherwise; the keys are listed in the [Viewer reference](Integration-Viewer-Reference#labels).

The Cookbook draws the same marks on an Arabic page and on a vertical
Japanese page: [the same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md).
