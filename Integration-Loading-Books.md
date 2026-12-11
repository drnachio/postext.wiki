# Integration: loading books

> Moving between your storage and laid-out documents: Markdown and configuration, .postext bundles (openBundle, loadBundleFonts, registerBundleImages, buildBundle, layOutChapter), fonts and images, multi-chapter books (continuation, outline, pageIndexOffset, ownChapter), Web Worker layout (createLayoutWorker, progress, stats, cancellation, tapesKey), caches, storage schemas, engine upgrades (configVersion, migrateConfig), and writing directions

*Generated from [`docs/integration-books-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-books-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-books), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is for developers integrating Postext into an application that stores books in its own database. It explains how to turn chapter Markdown, design settings, fonts, and images into laid-out pages, whether from separate records or a single bundle archive. You will also learn how multi-chapter books share numbering and tables of contents, and how to run layout in a Web Worker so the interface stays responsive while authors type. Finally, it covers what to persist in storage and how to keep published books looking identical across Postext upgrades.

**Your application stores a book as Markdown files, design settings, images, and fonts. Postext compiles those inputs into laid-out documents—one per chapter—and rebuilds a chapter whenever its text changes.**

Every other guide in this section starts with a laid-out `VDTDocument` returned by `buildDocument`. This page bridges the gap from your own storage to that document, and shows how to keep pages up to date while authors edit.

| What your app stores | What you call | Section |
| --- | --- | --- |
| One Markdown file per chapter, plus book settings | `buildDocument({ markdown, resources }, config)` | [Markdown and settings](#markdown-and-settings) |
| A `.postext` archive | `openBundle`, then `buildBundle` | [Bundles](#bundles) |
| Font files and images | `prepareFonts`, `registerResourceImage` | [Fonts and pictures](#fonts-and-pictures) |
| A multi-chapter book | `buildBundle`, or single chapters with `continuation` and `outline` | [Chapters of a book](#chapters-of-a-book) |
| A chapter being actively edited | `createLayoutWorker().build(…, { tapesKey })` | [Layout in a worker](#layout-in-a-worker) |

For exhaustive API signatures, see [Programmatic usage](Programmatic-Usage) and [Bundles](Programmatic-Usage-Bundles). Here, we walk through the calls in the order a host application actually wires them together.

## Markdown and settings

Laying out a chapter takes two arguments: its content and the book's configuration.

```js
import { buildDocument } from 'postext';

const doc = buildDocument(
  { markdown, resources },          // content for a single chapter
  config,                           // the book's design configuration
);
```

| Content field | Purpose |
| --- | --- |
| `markdown` | The chapter's full Markdown source, including front matter. Every offset reported by the engine and viewer indexes into this exact string. |
| `resources` | Figures and tables embedded with `::resource{id="…"}` or referenced with `:ref{id="…"}`. Image resources identify their asset via `bitmap.fileId` or `svg.fileId` and declare their pixel dimensions. |
| `metadata` | Book-level metadata (title, author, and so on) for running heads and PDF properties. The chapter's own front matter takes precedence when present. |
| `continuation` | State carried forward from earlier chapters: page offsets, page numbering, heading counters, and resource counters. See [Chapters of a book](#chapters-of-a-book). |
| `outline` | Headings and index marks across the book with their resolved page numbers, used by chapters that render a table of contents or an index. |
| `editing` | Set to `true` when people edit directly on the page: every space gets a caret stop and empty paragraphs remain selectable blocks. Chapters without trailing spaces or empty paragraphs lay out identically with or without this flag. See [the editing layout](Integration-Editing-on-the-Page#what-is-typed-has-a-place-the-editing-layout). |

The second argument is a `PostextConfig` object—any subset of settings, with Postext's defaults filling in the rest. Persist the object exactly as your design editor or the Sandbox produced it, and pass it to every chapter build in the book. Every field is documented under [Configuration](Configuration).

`buildDocument` runs synchronously on the calling thread and returns the finished document. Rather than throwing on a broken cross-reference or an unrecognized style, it falls back gracefully and records an entry in `doc.contentWarnings` with a `kind` and, for content issues, the Markdown range (`sourceStart`, `sourceEnd`) and page index. Missing fonts appear as `fontFallback` warnings. Surface these alongside the editor, just as the Sandbox's design checks do. See [Warnings in the document](Programmatic-Usage#warnings-in-the-document) for every warning kind.

**Keep offsets stable.** All source ranges count UTF-16 code units in the exact `markdown` string you passed in: front matter counts, a `\r` before `\n` counts, and characters outside the Basic Multilingual Plane (emoji, rare CJK ideographs) count as two units. Store the Markdown byte-for-byte as laid out. If your storage pipeline normalizes line endings or Unicode forms on save, every offset after the change shifts—normalize once on import, before creating any anchors.

## Bundles

A `.postext` file packages an entire book in a single ZIP archive: a `preset.json` manifest, one Markdown file per chapter, images, and font files. The Sandbox, the CLI, and the Postext agent skill all read and write this format. Your application can store the archive directly or unpack it on import into its own database tables.

```js
import { openBundle, loadBundleFonts, registerBundleImages, buildBundle } from 'postext';

const bundle = await openBundle(await file.arrayBuffer(), { locale: 'en' });
await loadBundleFonts(bundle);      // loads bundled fonts into document.fonts and the font registry
await registerBundleImages(bundle); // decodes bundled images for canvas rendering

const docs = buildBundle(bundle);   // one VDTDocument per chapter, in book order
```

| Field on `openBundle` result | What it contains |
| --- | --- |
| `chapters` | Array of `{ title, file, markdown }` entries in book order. Each chapter's offsets index into its own `markdown` string. |
| `config` | Ready-to-use settings for `buildDocument`, with the selected edition's locale applied and `customFonts` pointing to the bundle's font files. Manifests written by older versions of Postext are automatically passed through `migrateConfig` (see [Engine upgrades](#engine-upgrades)). |
| `resources` | Resource records with captions localized to the opened edition. |
| `files` | Map of every file in the ZIP keyed by its archive path. Each resource's `fileId` matches that path, so `bundle.files.get(fileId)` returns the raw bytes. |
| `fonts` | One descriptor per bundled face: `{ family, weight, style, format, file, bytes }`. |
| `locale`, `locales` | The locale that was opened, and the list of all locales available in the bundle. |
| `start` | Optional starting counters when the bundle represents a later volume (for example, page 58, chapter 4). `buildBundle` starts the first chapter from there. |
| `warnings` | Non-fatal issues encountered while reading the archive, such as a missing font file or missing print master. |

`openBundle` throws if the input is not a valid ZIP archive, lacks a valid `preset.json`, or references a missing chapter or image file.

Going in the other direction, `createBundle({ name, chapters, config, resources, files })` packages your stored records back into a `.postext` archive for export or handoff to the Sandbox and CLI; its `bytes` property holds the binary file.

If you want to distribute chapter builds across your own worker pool, `layOutChapter(job, context)` exposes the per-chapter step used internally by `buildBundle` and `buildBundleParallel`. See [Bundles](Programmatic-Usage-Bundles) for the full specification, multilingual editions, design bundles, and the low-level codec.

## Fonts and pictures

### Fonts for the layout

Postext measures every word using the fonts currently loaded in the font registry when layout runs. If a face has not finished loading, the engine measures a system fallback font instead—and breaks lines for that fallback. Painting the page later with the real typeface then produces lines that overflow or fall short of the measure. Always load every required face before the first layout.

`prepareFonts(content, config, options)` inspects both the configuration and the chapter text to find every family, weight, and style in use—body copy, headings, lists, boxes, tables, running heads—for the exact characters present in the text. Faces already declared on the page (via `@font-face` or `FontFace`) load through the browser's font set. Anything undeclared is requested from your `resolve` callback:

```js
import { prepareFonts, buildDocument } from 'postext';

// Resolve a face from your font store to a URL (or raw bytes), or return null.
async function resolve(family, weight, style) {
  return `/fonts/${family.replaceAll(' ', '')}-${weight}-${style}.woff2`;
}

const report = await prepareFonts({ markdown, resources }, config, { resolve });
// report.loaded, report.missing, report.synthesized: { family, weight, style }[]
const doc = buildDocument({ markdown, resources }, config);
```

Your `resolve(family, weight, style, { text, codePoints })` callback can also return multiple files when a face is split into `unicode-range` subsets. For large CJK and Arabic families served in slices (such as Google Fonts or Fontsource), only the subsets covering characters in the text are fetched. If you want an all-in-one helper, `buildDocumentWithFonts(content, config, { resolve })` prepares fonts, runs layout, loads any additional faces discovered during layout, and rebuilds if needed. See [Loading fonts before layout](Programmatic-Usage#loading-fonts-before-layout) for the full resolver contract, report format, and figure styles.

For `.postext` archives, `loadBundleFonts(bundle)` registers every bundled face into both `document.fonts` and Postext's font registry. If a bundle references an external family that it does not embed (for example, a Google Font), load that family separately with `prepareFonts`.

When new faces arrive after initial layout—such as a subset for a newly typed character or a weight introduced by an edit—the next layout picks them up automatically. Subscribe to `onFontsChanged` to trigger a relayout whenever that happens:

```js
import { onFontsChanged } from 'postext';

const off = onFontsChanged((families) => relayout()); // your own relayout trigger
```

### Fonts in a layout worker

A Web Worker has its own isolated font environment: it can see fonts transferred to it and locally installed system fonts, but not the web fonts declared on your main page. Any family missing from the worker falls back to a system font; the worker client logs one console warning per missing family and reports those families in `stats.missingFonts`.

Call `worker.prepareFonts(content, config, options)` to run `prepareFonts` on the main page and automatically transfer every resolved face to the worker—including files from your `resolve` callback, bundled fonts, and readable `@font-face` rules on the page. For each family named in the configuration, it also transfers any sibling cuts already in the registry (such as italic and bold), even if the config only names the regular weight, so italics inside a styled callout use the true italic cut rather than a synthetic slant. No extra network fetches are triggered for those sibling cuts.

If you already hold font bytes in memory, transfer them directly with `registerFonts`:

```js
await worker.registerFonts([
  { family: 'EB Garamond', weight: 400, style: 'normal', buffer: regularBytes },
  { family: 'EB Garamond', weight: 400, style: 'italic', buffer: italicBytes },
]);
```

Because `registerFonts` transfers each `buffer` to the worker, your copy is neutered afterward—pass a copy if you need to keep the bytes on the main thread. When replacing a family's files under the same name, clear the old faces first with `unregisterFonts([family])`.

### Pictures

During layout, Postext only needs an image's pixel dimensions from its resource metadata (`bitmap.width` and `bitmap.height`, or the SVG's dimensions)—it never needs the decoded image file to break pages. Rendering the page, however, requires registering each decoded image under its `fileId` before painting:

```js
import { registerResourceImage, registerSvgImage } from 'postext';

// Bitmap image
const blob = await (await fetch(`/media/${fileId}`)).blob();
registerResourceImage(fileId, await createImageBitmap(blob));

// SVG markup (with any referenced fonts embedded)
await registerSvgImage('map.svg', svgText);
```

Any unregistered image renders as a gray placeholder labeled "Image" or "SVG" while the rest of the page paints normally. For bundles, `registerBundleImages(bundle)` registers every image in one call. Decoded images live in module memory on the main thread where painting happens; a layout worker never needs them. If an image finishes loading after the viewer has already painted its page, call `viewer.repaint()`.

## Chapters of a book

Postext lays out books one chapter at a time, chaining state from each chapter into the next: a chapter opens on the verso or recto side left by the previous one, continues page numbering, advances the `#` chapter counter, and keeps figure numbering continuous. Meanwhile, any chapter that prints a table of contents (`:::toc`) or index (`:::index`) needs the resolved page numbers of every chapter in the book.

### The whole book

`buildBundle` handles this entire multi-chapter pipeline—and it works on any plain object with `chapters`, `config`, and `resources`, not just an opened `.postext` archive:

```js
import { buildBundle, createBundleLayoutCache } from 'postext';

const layoutCache = createBundleLayoutCache(); // reuse while the book stays open

const docs = buildBundle(
  { chapters: rows.map((row) => ({ markdown: row.markdown })), config, resources },
  { layoutCache, onChapter: (index, doc) => progress(index) },
);
```

- **Book-wide metadata.** The first chapter's front matter supplies the book's metadata (`title`, `author`, and so on) for running heads and `doc.metadata` across every chapter. Front matter at the top of later chapters is not parsed as book metadata, though its characters still count toward that chapter's UTF-16 offsets.
- **Tables of contents and indexes.** `buildBundle` runs up to three layout passes until every page label printed in `:::toc` or `:::index` settles.
- **Incremental rebuilds.** Passing a `layoutCache` lets Postext reuse unchanged chapters from the previous build; inspect `layoutCache.stats.laidOut[i]` to see which chapters actually rebuilt. Because the cache does not track font changes, create a fresh cache whenever loaded fonts change.
- **Main thread vs. workers.** `buildBundle` runs synchronously on the calling thread—ideal for imports, exports, server builds, or inside a dedicated worker. To build multiple chapters concurrently across a worker pool, use `buildBundleParallel(book, { layOutChapters })`.

Each returned document knows its place in the book: `doc.pageIndexOffset` holds the number of pages preceding it, and each page's `pageLabel` holds the formatted number printed on that page.

### One chapter in the viewer

The viewer displays a single `VDTDocument` at a time. When opening chapter `i`:

```js
import { createViewer } from 'postext-viewer';

const viewer = createViewer(el, {
  document: docs[i],
  markdown: rows[i].markdown,
  geometry: { ownChapter: i },          // this chapter's 0-based index in the book
  spread: 'facing',                     // pairs verso/recto pages using pageIndexOffset
  labels: { page: 'Page {label}' },     // displays the printed page label instead of 1-based index
});
```

Selections, clicks, and marks all use offsets into that chapter's Markdown. In composed-page books, a page can carry text from a story threaded across chapters; in that case, the viewer's `click` event and `caretAt` include a `chapter` field alongside the offset, and `ownChapter` tells the geometry helpers which chapter index corresponds to the current file (see [Text on the page](Integration-Text-on-the-Page)). Always store the chapter identifier alongside every anchor—offsets from one chapter are meaningless in another.

### One chapter on its own

While an author edits a single chapter, rebuilding the entire book on every keystroke is wasteful. Instead, lay out that chapter alone in a worker and pass it the book context—`continuation` and `outline`—extracted from the last full-book build:

```js
import { continuationAfter, contentOutline, outlineFromDoc } from 'postext';

/** Build the book context chapter `i` needs from `docs`
 *  (one laid-out document per chapter, returned by buildBundle). */
function chapterContext(chapters, docs, config, resources, i) {
  let counters;                // running counters after all chapters seen so far
  let inherited;               // counters at the start of chapter `i`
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

- `continuationAfter(content, config, before)` computes counters—headings, figures, tables, book-wide footnotes, and any open `:::part`—directly from the text without running layout. Chain it across chapters in order.
- The pagination fields (`pageIndexOffset` and `pageNumbering`) come from the preceding chapter's laid-out pages. Whenever an edit changes a chapter's page count, subsequent chapters may flip sides or shift page numbers, so rebuild the book with `layoutCache` (which only re-lays out chapters whose inputs changed).
- Always pass `outline` to standalone chapter builds, even if that chapter does not contain a `:::toc`. Without it, the engine derives an internal outline and runs an extra pass to settle page labels—adding a full pass to every keystroke during editing.
- If the book's running heads or footers display the total page count (`{bookTotalPages}`), include `bookPageCount` in `continuation` as well.

This helper covers books whose text stories stay within their own chapter files. Books with cross-chapter composed stories should be built with `buildBundle`, which threads stories across chapter boundaries automatically.

## Layout in a worker

First-time layout of a chapter can take 100 ms or more, and an entire book can take seconds. Running that on the main thread freezes typing, scrolling, and painting. `postext/worker` moves the exact same layout engine onto a Web Worker:

```js
import { createLayoutWorker } from 'postext/worker';

const worker = createLayoutWorker();
await worker.prepareFonts({ markdown, resources }, config, { resolve });

const doc = await worker.build({ markdown, resources }, config);
```

`worker.build(content, config, options)` accepts the same content and configuration as `buildDocument` and resolves to an identical `VDTDocument`. The worker retains a measurement cache for its entire lifetime, so rebuilding a chapter after editing one paragraph only re-measures that paragraph.

| `build` option | What it does |
| --- | --- |
| `signal` | An `AbortSignal`. Aborting rejects the build with an `AbortError`; the worker halts at the next block boundary, or drops the request if it has not started yet. |
| `onProgress` | Invoked at most every 80 ms with `{ pass, blocks, totalBlocks, pages }`: current placement pass, blocks placed, total blocks, and pages opened so far. |
| `onStats` | Invoked right before the build resolves with `{ passes, totalMs, cached?, missingFonts?, tapes?, pagesSent? }`. |
| `resourcesKey` | A cache identifier for the resource list. Repeated builds with the same key skip resending `resources`; change the key whenever the resource list changes. |
| `cacheKey` | A fingerprint of all inputs the document depends on. The worker caches its last eight documents by key and returns matching builds immediately. |
| `tapesKey` | Identifier for the chapter currently being edited (for example, its chapter ID). See [A chapter that changes](#a-chapter-that-changes). |

The configuration object is sent across the worker boundary only when it changes. The client compares each build's `config` against the last one sent by serializing it to JSON; when unchanged, it sends a numeric token instead so the worker reuses its cached copy. Mutating `config` in place is detected and re-sent automatically. A `config` that cannot be JSON-serialized (such as one with circular references) is sent on every build.

### Builds in order

The worker processes builds sequentially, in the order they are requested—starting a new build does not automatically cancel an older one. In a live preview where only the latest text matters, abort the previous request with an `AbortController`:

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

Call `worker.dispose()` when tearing down the view; it terminates the worker thread and rejects any queued builds with `AbortError`.

### A chapter that changes

Pass `tapesKey` to speed up incremental edits on the active chapter. The worker saves placement checkpoints from the previous build under that key and restarts layout from the page immediately before the edit. It then transfers only the modified pages (`stats.pagesSent`), and the client stitches them onto the existing page objects from the previous document. When you hand that document to `viewer.setDocument`, untouched pages keep their cached canvases and overlay layers without any diffing.

```js
const doc = await worker.build(
  { markdown, resources, editing: true, continuation, outline, metadata },
  config,
  { tapesKey: chapterId, resourcesKey },
);
viewer.setDocument(doc, { markdown, caret });
```

- **One active chapter at a time.** Building under a different `tapesKey` starts a fresh checkpoint history for the new chapter and discards the previous one.
- **Short-chapter threshold.** Chapters under 24 pages always lay out in full—below that length, recording checkpoints costs more than it saves.
- **Not cached by `cacheKey`.** Builds made with `tapesKey` bypass the worker's eight-document cache.
- **Shared page instances.** Unchanged pages are reused by reference with their source offsets shifted in place for the new text. Earlier `VDTDocument` objects returned under the same `tapesKey` are therefore mutated and should not be kept as historical snapshots—store the Markdown instead, or retain only the latest document.
- **Experimental API.** `tapesKey` is marked experimental in the TypeScript types; its name and shape may evolve in a minor release.

The built-in page editor (`createPageEditor` in `postext-viewer/editor`) uses this exact architecture and serves as a reference if you build your own loop:

- It manages its own layout worker (or accepts yours via `worker`), builds every edit under a single `tapesKey` with `editing: true`, rotates `resourcesKey` whenever `setConfig` supplies new resources, and sends `config` only when it changes.
- It prepares fonts on the worker before the first layout, after every config change, and whenever the user types a character not previously seen in the chapter (in case it needs another `unicode-range` slice). No layout starts while fonts are loading.
- It keeps at most one build in flight. When that build finishes, if the text has changed in the meantime, it immediately kicks off a build for the latest Markdown—never aborting mid-build so keystrokes stay smooth.
- Its `layout` option lets you replace the built-in worker with your own `(content, config) => document` function, which is how you inject book context for a multi-chapter book:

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

When you supply a custom `layout` function, the editor skips automatic font loading—call `worker.prepareFonts` yourself beforehand. See [The page editor](Integration-Page-Editor) for undo history, main-thread layout ahead, saving strategies, and measured keystroke latencies.

### From a CDN

In bundled apps (Vite, webpack, Next.js), `createLayoutWorker()` works with zero configuration—your bundler emits the worker asset automatically. When imported from `esm.sh`, it boots the matching worker version via a one-line `blob:` wrapper module. For any other CDN or static host, pass `createLayoutWorker({ url })` pointing to a CORS-enabled URL. See [Loading the worker from a CDN](Programmatic-Usage#loading-the-worker-from-a-cdn).

## Caches

Postext uses five distinct caches across the layout and rendering pipeline:

| Cache | Lives in | Stores | Invalidated when |
| --- | --- | --- | --- |
| Measurements | The worker (one per worker lifetime); on the main thread, a `createMeasurementCache()` passed to `buildDocument` or `buildBundle` | Measured paragraphs keyed by text, fonts, column width, and line-breaking options | Per font family, when that family's faces change |
| Documents | The worker | The last eight built documents, keyed by `cacheKey` | When any loaded face changes |
| Checkpoints | The worker | Placement checkpoints for one chapter, keyed by `tapesKey` | When a build uses a different `tapesKey` |
| Book chapters | Your `createBundleLayoutCache()` instance | Each chapter's `VDTDocument`, keyed by its inputs | Manual: create a new cache whenever fonts change |
| Rendered pages | The viewer | Painted canvases for visible pages | When a page scrolls out of the render window or changes |

To preload a chapter the reader is likely to open next, call `worker.warm(content, config, { cacheKey })`. It lays out the chapter into the worker's document cache without serializing the result back to the main thread, so a subsequent `build` with the same key resolves immediately. The worker includes `editing` in its internal key automatically, so you do not need to hash it yourself.

Build your `cacheKey` from every input that affects layout: Markdown, config, resources, continuation, outline, and the Postext engine version. `stableStringify(value)` produces deterministic JSON with sorted object keys, and `hashStringWide(text)` turns it into a collision-resistant fingerprint combining two 32-bit hashes and the string length:

```js
import { hashStringWide, stableStringify } from 'postext';
import postextPackage from 'postext/package.json' with { type: 'json' };

const ENGINE = postextPackage.version; // '1.112.0'
const cacheKey = hashStringWide(stableStringify([ENGINE, markdown, config, resourcesKey, continuation, outline]));
```

## What to store

Here is the minimal data model for persisting a Postext book in your own backend:

| What to store | Why it matters |
| --- | --- |
| One Markdown string per chapter, in book order | Anchors, marks, and edits index into a single chapter's Markdown. Storing an entire book in one string would shift every anchor in later chapters whenever an earlier chapter is edited. |
| Design settings plus `configVersion` | The settings define the typography; `configVersion` records which engine rules they were authored under so future upgrades preserve the layout (see [Engine upgrades](#engine-upgrades)). |
| Resources and their binary files by `fileId` | Resource records hold captions, tables, and image dimensions; binary files hold the pixels to paint. `fileId` links the two. |
| Font files (or resolver URLs) | Pages only reproduce faithfully when laid out with the exact font files they were designed for. |
| Engine version used for layout | Lets you detect when cached page counts, numbering, or rendered page images are stale. |
| Per-chapter page count and last page number, with input hashes | Allows opening any chapter immediately with accurate starting page numbers, without laying out preceding chapters first. |

Here is a reference SQL schema—any document store or relational database that holds the same columns works just as well:

```sql
create table books (
  id              text primary key,
  config          json not null,      -- PostextConfig as written by your design editor
  config_version  integer not null,   -- CONFIG_VERSION when config was written (22 in postext 1.112.0)
  locale          text not null
);

create table chapters (
  id        text primary key,
  book_id   text not null references books(id),
  position  integer not null,         -- 0-based book order (passed as ownChapter to the viewer)
  markdown  text not null             -- stored byte-for-byte as laid out
);

create table resources (
  id       text not null,             -- ID referenced in the chapter Markdown
  book_id  text not null references books(id),
  record   json not null,             -- Resource record: kind, caption, bitmap { fileId, width, height }…
  primary key (book_id, id)
);

create table files (
  book_id  text not null references books(id),
  file_id  text not null,             -- resource or font fileId
  bytes    blob not null,
  primary key (book_id, file_id)
);

-- Cached pagination summary per chapter, valid while engine and inputs match.
create table chapter_pages (
  chapter_id        text primary key references chapters(id),
  engine            text not null,     -- postext version
  inputs            text not null,     -- hashStringWide(stableStringify(...)) of chapter layout inputs
  page_count        integer not null,
  last_page_number  integer not null,
  last_page_format  text not null
);
```

The `chapter_pages` table is entirely yours—Postext does not prescribe a storage format for pagination caches. When `engine` and `inputs` still match, you can compute the next chapter's `pageIndexOffset` and `pageNumbering` directly from these columns without laying out earlier chapters. The Sandbox uses the same idea and writes this summary into exported `.postext` archives as `layouts.json` (which `openBundle` ignores); see [Server and pipelines](Integration-Server-and-Pipelines) for details.

Store comment and highlight anchors in their own tables alongside each anchor's chapter ID—see [Anchors and edits](Integration-Anchors-and-Edits).

## Engine upgrades

Once a book is proofed and approved, upgrading Postext should not silently reflow its pages. Postext provides three safeguards in the engine, paired with one discipline on the host side.

**1. Versioned rules and migration pins.** `CONFIG_VERSION` (22 in postext 1.112.0) identifies the rule set a configuration was authored for. Whenever a release changes a default behavior or the meaning of a setting, `CONFIG_VERSION` increments and `migrateConfig` inserts explicit compatibility pins into older configs so they keep producing their original layout. Always persist `CONFIG_VERSION` alongside `config`, and run `migrateConfig` on load when the stored version is behind:

```js
import { CONFIG_VERSION, migrateConfig } from 'postext/bundle';

const book = await db.getBook(bookId);          // your storage lookup
const chapters = await db.getChapters(bookId);  // your storage lookup
let config = book.config;
if (book.config_version !== CONFIG_VERSION) {
  config = migrateConfig(config, book.config_version, { content: chapters.map((c) => c.markdown) });
  await db.saveConfig(bookId, config, CONFIG_VERSION); // save once: never migrate the same config twice
}
```

Passing `content` (the book's Markdown) keeps migrated configs concise: most pins are added only if the book actually uses the affected feature (such as math, inline figures, or headings). Without `content`, every pin for the version span is added. Always save the migrated config alongside the new `CONFIG_VERSION`—some pins scale existing values, so running migration twice on the same config would apply them twice. `openBundle` handles this migration automatically for `.postext` manifests. For the full list of pins, see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier).

**2. New layout levers default to off.** Any new typographic capability that could shift lines in existing books ships disabled by default—for example, `shrinkListSpacing` in [column balancing](Configuration-Widows-Orphans-and-Balancing). Existing titles only adopt it when a designer opts in.

**3. Bug fixes can still shift pagination.** Genuine layout bug fixes that have no config knob or pin apply to every book.

**4. Pin exact package versions.** Lock both `postext` and `postext-viewer` to exact versions in `package.json` (no `^` or `~`), and match the same version on any CDN:

```json
{
  "dependencies": {
    "postext": "1.112.0",
    "postext-viewer": "0.10.0"
  }
}
```

`postext` and `postext-viewer` ship in lockstep, with each viewer version declaring its matching engine version (or later `1.x`) as a peer dependency (`postext-viewer` 0.10.0 pairs with `postext` 1.112.0). Before upgrading in production, lay out a representative set of stored books on both the old and new versions and diff chapter page counts and heading page numbers. From the command line, `postext info book.postext --pages --json` outputs a bundle's pagination map (see [Server and pipelines](Integration-Server-and-Pipelines)). Always tag cached page summaries and rendered images with the engine version so records from older releases are automatically invalidated.

## Languages and writing directions

Language and script behavior flows straight from the book's configuration: `locale` (`'en-us'`, `'ar'`, `'ja'`, and so on) controls hyphenation, built-in figure and table labels, text shaping, and default reading direction. With `direction: 'auto'` (the default), Arabic, Hebrew, Persian, and Urdu books lay out right to left; `layout.writingMode: 'vertical-rl'` sets Chinese and Japanese books in vertical columns. See [Text direction](Configuration-Hyphenation-and-Language#text-direction) and [Vertical writing](Configuration-Page-and-Layout#vertical-writing).

Your integration code stays completely unchanged across scripts. Offsets always index into the chapter's Markdown in logical reading order regardless of visual direction, so anchors, marks, and edits use the exact same API calls on left-to-right, right-to-left, and vertical pages. Postext and the viewer translate those offsets into the appropriate visual geometry—rotated quads on vertical pages, right-to-left runs on Arabic lines—and `spread: 'facing'` automatically reverses spread pairing for right-bound books (Arabic and vertical Japanese).

- **Fonts.** Families distributed as `unicode-range` subsets load only the slices needed by the chapter through `prepareFonts`. For vertical layouts, call `loadVerticalAlternates(family, faces)` to load vertical punctuation alternates where the browser supports them on canvas.
- **Multilingual editions.** Open a specific language from a multilingual bundle with `openBundle(bytes, { locale })`. Because each language edition has its own chapter Markdown, store chapter text and anchors per language.
- **Viewer UI labels.** Page titles and screen-reader announcements default to English unless you supply translated strings via `labels`; every label key is listed in the [Viewer reference](Integration-Viewer-Reference#labels).

See the Cookbook for a working cross-script demo: [the same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md).
