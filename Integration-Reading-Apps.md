# Integration: reading apps and other viewers

> Using Postext in a reading app, e-reader, or study platform: trimmed spreads, word-snapped highlights that survive new editions, margin notes with a notebook, persistent reading position, and custom viewer rendering

*Generated from [`docs/integration-readers-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-readers-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-readers), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is for developers building a reading app, e-reader, or study platform with Postext. It shows how to display trimmed spreads, let readers snap selections to whole words, and paint color highlights or margin notes over any passage. Because annotations are stored as text anchors, every highlight and note finds its passage again even after the publisher ships a revised edition. You will also learn how to bookmark and restore a reader's exact position across devices and editions. Every capability works both in the built-in Postext viewer and inside your own custom page renderer.

**The same integration API that lets editorial tools inspect a book also powers reading apps: readers select, highlight, and annotate passages, and their marks stay anchored to the text.**

Although the [integration overview](Integration) focuses on editors and reviewers, the underlying API makes no assumptions about who is reading the page. Whether you are building a consumer reading app, a publisher's catalog e-reader, a textbook study platform, or a digital library, the core questions are identical: which words did the reader select, where do they sit on the page, how do I shade or flag them, and will those marks survive next year's revised edition? Your app owns the UI and persistence; Postext handles all of the page geometry.

| What the reader wants | What your app uses |
| --- | --- |
| Read clean pages as printed, singly or in two-page spreads | `trim`, `spread: 'facing'`, and `zoom: 'fit-page'` on the viewer |
| Select a passage and snap cleanly to whole words | The viewer's `select` event and `wordRangeAt` |
| Highlight text in color or attach a margin note | `setAnnotations` with `highlight` and `note` marks |
| Anchor a floating toolbar or note card beside the passage | `rangeRects` and `pageToClient` |
| Click or tap a mark to edit or inspect it | `annotationclick`, or `annotationAt` in a custom viewer |
| Keep highlights and notes intact across revised editions | `textAnchor` to save, `resolveAnchor` to relocate |
| Jump straight to a passage from a notebook or bookmark list | `revealAnnotation` |
| Reopen the book right where they stopped reading | `scrollPosition`, or a saved anchor with `revealOffset` |

The examples below start from a viewer already attached to a laid-out chapter, following the [Quick start](Integration-Quick-Start). To load a `.postext` bundle or raw Markdown, fonts, and images from app storage one chapter at a time, see [Loading books](Integration-Loading-Books). Every viewer option and event shown here is documented in the [Viewer reference](Integration-Viewer-Reference).

Want to try both patterns live? The highlighter and margin notebook each have a complete, runnable Cookbook recipe: [a reader's highlighter](https://postext.dev/en/cookbook/reader-highlighter.md) and [a reader's notebook](https://postext.dev/en/cookbook/reader-notebook.md).

## Pages for reading

Readers don't want printer's crop marks, and on wide screens a book reads best as two-page facing spreads. Three viewer options configure a clean reading layout right away:

```js
import { createViewer } from 'postext-viewer';

const wide = matchMedia('(min-width: 900px)').matches;
const view = createViewer(element, {
  document: doc,
  markdown,
  trim: true,                           // hide bleed and crop marks
  spread: wide ? 'facing' : 'none',     // show two-page spreads on wide screens
  zoom: wide ? 'fit-page' : 'fit-width',
  labels: appLabels,                    // localized accessibility labels for screen readers
});
```

Enabling `trim` hides the bleed visually without shifting the page coordinate system, so selection ranges, annotations, and anchors keep the exact same coordinates. In facing-page mode, Page Up and Page Down step spread by spread, and page 1 opens alone on the appropriate binding side. When the viewport resizes across your breakpoint, update the spread with `view.setOptions({ spread })` and the zoom separately with `view.setZoom(zoom)`. For CSS sizing and layout integration, see the [page viewer guide](Integration-Page-Viewer#size-and-place).

## A highlighter

A typical reading highlighter works in two strokes: the reader drags across a passage, a compact color bar pops up above the selection, and tapping a swatch shades the text. Tapping an existing highlight reopens the bar so the reader can switch colors or delete it.

```js
import { buildDocument, wordRangeAt } from 'postext';
import { createViewer } from 'postext-viewer';

const PENS = { yellow: '#f2c230', green: '#5cb85c', blue: '#4a90d9', pink: '#e26a9a' };
const doc = buildDocument({ markdown }, config);
const view = createViewer(element, { document: doc, markdown, zoom: 'fit-width' });

let highlights = load(); // [{ id, pen, range }], see "Keeping the marks" below
let pending = null; // bar target: { range } for a new highlight, { id } for an existing one

// Expand drags that start or end mid-word to whole word boundaries.
const snap = ({ start, end }) => {
  const a = wordRangeAt(markdown, start, { locale: config.locale });
  const b = wordRangeAt(markdown, end, { locale: config.locale });
  return { start: a && a.start < start && start < a.end ? a.start : start,
    end: b && b.start < end && end < b.end ? b.end : end };
};

view.on('select', ({ range, source }) => {
  if (source === 'api') return; // ignore the echo from our own setSelection
  if (!range) return closeBar(); // hide your toolbar when selection clears
  pending = { range: snap(range) };
  view.setSelection(pending.range);
  openBar(pending.range);
});
view.on('annotationclick', ({ id }) => {
  pending = { id };
  openBar(highlights.find((h) => h.id === id).range);
});

function pick(pen) {
  if (pending.id) highlights = highlights.map((h) => (h.id === pending.id ? { ...h, pen } : h));
  else highlights = [...highlights, { id: crypto.randomUUID(), pen, range: pending.range }];
  closeBar();
  view.setSelection(null);
  save(highlights);
  view.setAnnotations(highlights.map(({ id, pen, range }) =>
    ({ id, kind: 'highlight', range, color: PENS[pen] })));
}
```

Three subtle details make this feel polished:

- **Snap before saving.** Just like a browser, the viewer tracks selections at character granularity. Calling `wordRangeAt` on the source Markdown expands partial drags to clean word boundaries using locale-aware segmentation (including Chinese and Japanese), so stored highlights never start or end mid-word.
- **Ignore programmatic echoes.** Calling `view.setSelection` triggers a `select` event with `source: 'api'`. Filtering out `source === 'api'` prevents an infinite snap-and-reopen loop and lets `view.setSelection(null)` clear the selection cleanly inside `pick`.
- **Your app owns the palette and state.** A `highlight` mark accepts any CSS color and paints it as a translucent wash (35% opacity by default; adjust via `marks: { highlightOpacity }`) so the underlying ink stays sharp. The viewer itself is stateless for annotations—every `setAnnotations` call replaces the active list from your app's source of truth.

### The bar over the words

Build the floating toolbar in your own HTML and position it directly over the viewer. `view.rangeRects` returns the bounding boxes of the selected passage in page pixels, and `pageToClient` projects any page point into viewport coordinates at the current zoom and scroll offset:

```js
function placeBar(range) {
  const first = view.rangeRects(range)[0];
  const at = first && view.pageToClient(first.pageIndex,
    first.rect.x + first.rect.width / 2, first.rect.y);
  if (!at) return closeBar(); // passage isn't rendered on any page
  Object.assign(bar.style, { left: `${at.x}px`, top: `${at.y - 10}px` });
}
view.on('zoomchange', () => pending && placeBar(currentRange()));
view.on('scroll', () => pending && placeBar(currentRange()));
```

Style the bar with `position: fixed` and `transform: translate(-50%, -100%)` to center it cleanly above the opening line of the passage, and re-run `placeBar` on `zoomchange` and `scroll`. If you want the toolbar to hide whenever the passage scrolls out of sight, check whether `at.y` lies within `view.element.getBoundingClientRect()`.

## Notes in the margin

Study and textbook apps often pair highlights with reader commentary: selecting a passage tints the words, drops a numbered flag into the margin, and opens a note card beneath the text. A companion notebook panel beside the viewer lists every note in reading order.

```js
const view = createViewer(element, {
  document: doc, markdown, zoom: 'fit-width',
  marks: { noteSide: 'end' }, // place every flag in the trailing margin
});

function render() {
  notes.sort((a, b) => a.range.start - b.range.start); // number in reading order
  view.setAnnotations(notes.map(({ id, range }, i) => ({
    id, kind: 'note', range, label: String(i + 1), color: '#0f766e',
  })));
  renderNotebook(notes); // render your app's sidebar list
}

view.on('select', ({ range, source }) => {
  if (range && source !== 'api') openCard({ range, mode: 'write' }); // open your editor card
});
view.on('annotationclick', ({ id }) => openCard({ id, mode: 'read' }));
```

Each `note` mark lightly tints the passage and draws a margin flag connected by a dashed leader line. By default, flags pick the nearest side margin; set `noteSide: 'end'` to line them all up along the trailing margin (right side in left-to-right books) or `'start'` for the leading margin. Flags competing for the same vertical line stack downward automatically without overlapping. Make sure your book's page geometry leaves enough margin width for flags to breathe—narrow outer margins leave no room for them. Flag labels render in `marks.fontFamily` (defaulting to `system-ui, sans-serif`).

Position the note card the same way as the highlighter bar, anchoring beneath the *last* rectangle of the range rather than above the first:

```js
const last = view.rangeRects(range).at(-1);
const at = view.pageToClient(last.pageIndex, last.rect.x, last.rect.y + last.rect.height);
```

In your notebook sidebar, clicking an entry calls `view.revealAnnotation(id, { block: 'center' })` and opens the card—scrolling the annotated passage straight to the middle of the viewport regardless of which page it sits on. Display the book's actual printed page number (including front-matter roman numerals) using `pageLabel`:

```js
const { pageIndex } = view.rangeRects(note.range)[0];
const printed = doc.pages[pageIndex].pageLabel; // "iv", "37"
```

## Keeping the marks

Readers expect their highlights and study notes to outlive any single edition. Yet the moment a publisher corrects a typo, adds a footnote, or edits a paragraph, every character offset downstream shifts. Persist **text anchors** instead of raw `{ start, end }` offsets:

```js
import { textAnchor, resolveAnchor } from 'postext/annotate';

const save = (marks) => localStorage.setItem(key, JSON.stringify(
  marks.map(({ id, pen, range }) => ({ id, pen, anchor: textAnchor(markdown, range) }))));

const load = () => (JSON.parse(localStorage.getItem(key) ?? '[]')).flatMap((m) => {
  const found = resolveAnchor(markdown, m.anchor);
  if (found.status === 'exact' || found.status === 'moved') {
    return [{ ...m, range: { start: found.start, end: found.end } }];
  }
  return []; // ambiguous or orphaned: see below
});
```

`textAnchor` records the range, the quoted text, and up to 32 characters of surrounding context on both sides. When the chapter reopens, `resolveAnchor` relocates the passage and returns one of four outcomes:

- **`exact`**: Same offsets, same words—the everyday fast path.
- **`moved`**: The passage shifted elsewhere and was matched by its surrounding context. Re-save the updated anchor so future lookups resolve directly.
- **`ambiguous`**: The quoted words appear more than once and surrounding context couldn't disambiguate them. `found.candidates` lists every match so you can let the reader pick or set the mark aside.
- **`orphaned`**: The passage no longer exists in the revised edition. Avoid silently discarding a reader's work—surface orphaned notes separately alongside `anchor.text` (for example, *"This passage was removed in the current edition"*).

Because anchors serialize to plain JSON, you can sync the exact same records to a backend to follow readers from phone to tablet. Key records by book and chapter file—there is no need to include the edition identifier, since anchors re-resolve across editions automatically. See [Anchors and edits](Integration-Anchors-and-Edits) for matching details and [Loading books](Integration-Loading-Books#what-to-store) for what else to persist alongside chapters.

## Where the reader left off

Within the same edition, `view.scrollPosition` captures the reader's exact spot as `{ pageIndex, fraction }`—independent of zoom level or screen dimensions:

```js
view.on('pagechange', () => {
  localStorage.setItem(placeKey, JSON.stringify(view.scrollPosition));
});

const saved = JSON.parse(localStorage.getItem(placeKey) ?? 'null');
if (saved) view.scrollPosition = saved; // { pageIndex, fraction }
```

You can assign `view.scrollPosition` immediately after `createViewer`, because pages are already laid out during initialization.

Across *different* editions (or across devices with different page layouts), a page index may no longer point to the same paragraph. Save a zero-width text anchor at the top of the viewport instead, and jump to it on reopen with `revealOffset`:

```js
import { caretNear } from 'postext';
import { textAnchor, resolveAnchor } from 'postext/annotate';

function readingPlace() {
  const { pageIndex, fraction } = view.scrollPosition;
  const page = view.document.pages[pageIndex];
  const hit = caretNear(view.document, pageIndex, page.width / 2,
    Math.max(0, fraction) * page.height, { markdown });
  return hit && textAnchor(markdown, { start: hit.offset, end: hit.offset });
}

const found = resolveAnchor(markdown, savedPlace);
if (found.status === 'exact' || found.status === 'moved') {
  view.revealOffset(found.start, { block: 'start' });
}
```

`caretNear` finds the nearest text offset even when the sampled coordinate falls inside a margin or over an illustration, and a zero-width anchor resolves reliably from its surrounding context alone.

## In a viewer of your own

If your app already renders pages its own way—pre-rendered PNGs from the [command line](Command-Line), a custom HTML canvas, or a native tablet view—you can skip `postext-viewer` altogether and call the underlying geometry and annotation primitives directly.

**Rendering marks:** Call `layoutAnnotations` once per document to compute mark geometry. Then paint each page onto a canvas in page pixels with `paintAnnotations`, or generate a page-sized SVG overlay to layer above an image with `annotationsSvg`:

```js
import { layoutAnnotations, annotationsSvg, annotationAt } from 'postext/annotate';

const shapes = layoutAnnotations(doc, marks, { fontFamily: 'Inter' });
// Render one page's marks as a page-sized SVG; each mark is wrapped in <g data-annotation="id">
overlay.innerHTML = annotationsSvg(shapes, doc.pages[i], { pageIndex: i });
```

**Hit-testing pointers:** Scale pointer coordinates into page pixels using the rendered page's bounding box, then query annotations first and text carets second:

```js
import { caretAt } from 'postext';

pageImage.addEventListener('pointerup', (e) => {
  const r = pageImage.getBoundingClientRect();
  const x = (e.clientX - r.left) * (doc.pages[i].width / r.width);
  const y = (e.clientY - r.top) * (doc.pages[i].height / r.height);
  const [id] = annotationAt(shapes, i, x, y); // topmost mark under pointer, if any
  if (id) return openMark(id);                 // open your app's card
  const hit = caretAt(doc, i, x, y);           // otherwise find the character boundary
  if (hit) extendSelection(hit.offset);        // update your app's selection
});
```

That linear scale assumes the image displays the full untrimmed sheet (matching `renderPage` and CLI page images). Once you have two offsets from `caretAt`, snap them with `wordRangeAt` and paint selections from `rangeRects` just as you would in the built-in viewer. See [Text on the page](Integration-Text-on-the-Page) for rotated frames and vertical layouts, [Your own canvas](https://postext.dev/en/cookbook/own-canvas-page-view.md) for a complete custom selection and caret implementation, and [Server and pipelines](Integration-Server-and-Pipelines#page-images-with-marks) for burning annotations directly into server-rendered page images.

## Before release

Reading apps juggle diverse catalogs across phones, tablets, and desktops. Before shipping, review [Production](Integration-Production) for three critical checks: keeping the canvas rendering window within mobile memory budgets ([Memory](Integration-Production#memory)), configuring localized UI labels and writing directions across your catalog's languages ([Languages and writing directions](Integration-Production#languages-and-writing-directions)), and diagnosing blank pages or misaligned marks ([Troubleshooting](Integration-Production#troubleshooting)).

## In the Cookbook

| Recipe | What it demonstrates |
| --- | --- |
| [A reader's highlighter: a passage and a colour](https://postext.dev/en/cookbook/reader-highlighter.md) | Four-color highlights, word-boundary snapping, anchors persisted in `localStorage`, and a companion list beside the pages |
| [A reader's notebook: notes on what they select](https://postext.dev/en/cookbook/reader-notebook.md) | Selection-based notes, margin flags, a popover card anchored from page coordinates, and a synced notebook |
| [A book in a page viewer: pages, zoom, navigation](https://postext.dev/en/cookbook/book-in-a-page-viewer.md) | Custom app toolbar with zoom controls and a live page counter |
| [Notes in the margin, with a popover from page coordinates](https://postext.dev/en/cookbook/margin-notes-with-popovers.md) | Margin flags and anchored popovers for annotations loaded from an external backend |
| [Search results drawn on the pages](https://postext.dev/en/cookbook/search-results-on-pages.md) | Tinted search matches, boxed active result, and next/previous navigation |
| [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md) | Highlights and margin flags working seamlessly on Arabic and vertical Japanese spreads |
| [Marks as SVG over page images, for a report](https://postext.dev/en/cookbook/marks-as-svg-over-pages.md) | Headless SVG mark overlays layered over static PNG pages without `postext-viewer` |
