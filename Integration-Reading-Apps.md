# Integration: reading apps and other viewers

> The integration API in a reading app, an e-reader or a study platform: pages shown for reading, a highlighter that snaps to words and keeps its colours across editions, reader notes in the margin with a notebook, the place where the reader left off, and the same marks in a viewer of your own

*Generated from [`docs/integration-readers-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-readers-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-readers), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers who build an app where people read a book. It shows how readers can mark passages in colour and write notes beside them. The marks are saved on the reader's device and still find their words when a corrected edition comes out. The app can also open the book where the reader stopped. The same tools work in the ready-made viewer and in a viewer the app draws itself.

**The calls a content system uses to point at a book's words serve a reading app just as well: readers select, mark and annotate, and the marks follow the text.**

The [overview](Integration) speaks of editors and reviewers, but
nothing in the integration API knows who is looking at the pages. A reading
app, an e-reader for a publisher's catalogue, a study platform with
textbooks or a library's online reader asks the same questions: which words
did the reader select, where are they on the page, how do I paint a colour
over them, and will they still be there in next year's edition. The host
is the app, the records are the reader's, and Postext does the same page
work.

| The reader wants to | The app uses |
| --- | --- |
| Read the pages as the book prints them, one or two at a time | The viewer's `trim`, `spread: 'facing'` and `zoom: 'fit-page'` |
| Select a passage, and get whole words even after a careless drag | The viewer's `select` event, `wordRangeAt` |
| Shade it in a colour, or attach a note to it | `setAnnotations` with `highlight` and `note` marks |
| See a toolbar or a note card right over the words | `rangeRects` and `pageToClient` |
| Press a mark to change or read it | `annotationclick`, or `annotationAt` outside the viewer |
| Keep the marks after the publisher corrects the book | `textAnchor` to store, `resolveAnchor` to find again |
| Find a passage from a list of marks | `revealAnnotation` |
| Open the book where they stopped | `scrollPosition`, or an anchor and `revealOffset` |

The examples below assume a viewer on a laid-out chapter, as in the
[Quick start](Integration-Quick-Start). [Loading
books](Integration-Loading-Books) covers getting a book from the app's
storage to that point: a `.postext` bundle or Markdown and settings, its
fonts and pictures, and a chapter at a time. Every option and event used
here is in the [Viewer reference](Integration-Viewer-Reference).

The highlighter and the notebook are the core of two Cookbook recipes, with
a runnable pen each: [a reader's highlighter](https://postext.dev/en/cookbook/reader-highlighter.md)
and [a reader's notebook](https://postext.dev/en/cookbook/reader-notebook.md).

## Pages for reading

A reader does not want crop marks, and a book reads best by its openings
on a wide screen. Three options of the viewer do it:

```js
import { createViewer } from 'postext-viewer';

const wide = matchMedia('(min-width: 900px)').matches;
const view = createViewer(element, {
  document: doc,
  markdown,
  trim: true,                           // pages without bleed and crop marks
  spread: wide ? 'facing' : 'none',     // the book's openings on a wide screen
  zoom: wide ? 'fit-page' : 'fit-width',
  labels: appLabels,                    // the app's language: names read by screen readers
});
```

With `trim` the coordinates stay the sheet's, so ranges, marks and
anchors are the same as without it. With facing pages, Page Up and Page
Down go by openings, and the first page stands alone on the side the book
is bound on. On a change of screen width, call `view.setOptions({ spread })`
and `view.setZoom(zoom)`: the zoom has a call of its own. The [page
viewer guide](Integration-Page-Viewer#size-and-place) shows how to give
the viewer its place in the app's layout.

## A highlighter

The reader drags across a sentence, a small bar with four colours appears
over it, and a press shades the sentence. A press on a shaded passage
brings the bar back to change the colour or remove it.

```js
import { buildDocument, wordRangeAt } from 'postext';
import { createViewer } from 'postext-viewer';

const PENS = { yellow: '#f2c230', green: '#5cb85c', blue: '#4a90d9', pink: '#e26a9a' };
const doc = buildDocument({ markdown }, config);
const view = createViewer(element, { document: doc, markdown, zoom: 'fit-width' });

let highlights = load(); // [{ id, pen, range }], see "Keeping the marks" below
let pending = null; // what the bar acts on: { range } for a new one, { id } for one saved

// A drag that starts or ends inside a word takes the whole word.
const snap = ({ start, end }) => {
  const a = wordRangeAt(markdown, start, { locale: config.locale });
  const b = wordRangeAt(markdown, end, { locale: config.locale });
  return { start: a && a.start < start && start < a.end ? a.start : start,
    end: b && b.start < end && end < b.end ? b.end : end };
};

view.on('select', ({ range, source }) => {
  if (source === 'api') return; // the app's own setSelection coming back
  if (!range) return closeBar(); // the app's own bar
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

Three details matter:

- **Snap before storing.** The viewer selects character by character, as a
  browser does. `wordRangeAt` works on the Markdown alone and follows the
  language's word rules (Chinese and Japanese included), so the stored
  range never starts in the middle of a word.
- **Ignore the echo.** `setSelection` fires `select` again, with the
  snapped range and `source: 'api'`. Without the check the handler would
  snap and offer the bar forever. The same check lets `setSelection(null)`
  in `pick` pass.
- **Colours are the app's.** A `highlight` mark takes any CSS colour and
  lays it as a translucent fill over the words (35 % by default,
  `marks: { highlightOpacity }` changes it), so the ink stays legible. The
  marks are the app's own data: the viewer keeps no list of them, and every
  `setAnnotations` replaces the whole set.

### The bar over the words

The bar is the app's own HTML, placed over the viewer. `view.rangeRects`
gives the pieces of the range on the pages, in page pixels; `pageToClient`
turns a point of a page into window coordinates at the current zoom and
scroll.

```js
function placeBar(range) {
  const first = view.rangeRects(range)[0];
  const at = first && view.pageToClient(first.pageIndex,
    first.rect.x + first.rect.width / 2, first.rect.y);
  if (!at) return closeBar(); // the passage is on no page
  Object.assign(bar.style, { left: `${at.x}px`, top: `${at.y - 10}px` });
}
view.on('zoomchange', () => pending && placeBar(currentRange()));
view.on('scroll', () => pending && placeBar(currentRange()));
```

With `position: fixed` and `translate(-50%, -100%)` on the bar, it sits
centred above the first line of the passage and follows it when the reader
scrolls or zooms. A bar that should stay inside the viewer's box can hide
itself when `at.y` falls outside `view.element.getBoundingClientRect()`.

## Notes in the margin

A study app lets the reader write a note on a passage. The passage is
tinted, a numbered flag goes in the outer margin, and the flag opens the
note in a card under its words. A notebook beside the pages lists every
note in reading order.

```js
const view = createViewer(element, {
  document: doc, markdown, zoom: 'fit-width',
  marks: { noteSide: 'end' }, // every flag in the end margin
});

function render() {
  notes.sort((a, b) => a.range.start - b.range.start); // numbered in reading order
  view.setAnnotations(notes.map(({ id, range }, i) => ({
    id, kind: 'note', range, label: String(i + 1), color: '#0f766e',
  })));
  renderNotebook(notes); // the app's own list
}

view.on('select', ({ range, source }) => {
  if (range && source !== 'api') openCard({ range, mode: 'write' }); // the app's own card
});
view.on('annotationclick', ({ id }) => openCard({ id, mode: 'read' }));
```

A `note` mark tints the words and draws a flag on the margin nearest its
line, joined to the words by a dashed leader; `noteSide: 'end'` sends all
flags to the end margin of the line (the right one in a left-to-right
book), and `'start'` to the other. Flags at the same height stack down the
margin without overlapping. Leave the margin room for them in the book's
own design: a page with a narrow outer margin has nowhere to put a flag.
The flag's label is set in `marks.fontFamily` (`system-ui, sans-serif` by
default).

The card is placed like the highlighter's bar, under the last piece of the
range instead of over the first:

```js
const last = view.rangeRects(range).at(-1);
const at = view.pageToClient(last.pageIndex, last.rect.x, last.rect.y + last.rect.height);
```

Each entry of the notebook is a button that calls
`view.revealAnnotation(id, { block: 'center' })` and opens the card: the
viewer scrolls the note's words to the middle of the view, whatever page
they are on. The page number printed beside the entry is the page's own
label, which may be a roman numeral in front matter:

```js
const { pageIndex } = view.rangeRects(note.range)[0];
const printed = doc.pages[pageIndex].pageLabel; // "iv", "37"
```

## Keeping the marks

A reader's marks outlive the edition they were made in. The publisher
fixes a typo, a footnote is added, a paragraph is rewritten, and every
offset after the change moves. Store an anchor, not the bare range:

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

`textAnchor` keeps the range, the words it covered and up to 32 characters
of text on each side. `resolveAnchor` looks for them in the text the app
has now:

- **exact**: same place, same words. The common case.
- **moved**: the words are found elsewhere, by their context. Save the
  anchor again so the next search starts from the new place.
- **ambiguous**: the words occur more than once and the context does not
  settle which. The answer lists the `candidates`: show them and let the
  reader choose, or keep the mark aside.
- **orphaned**: the words are gone. Do not drop the reader's note in
  silence; list it apart with the words it was about (`anchor.text`): "this
  passage was removed in the new edition".

The anchor is plain JSON, so the same records can go to the app's server to
follow the reader from phone to tablet. Key them by the book and the
chapter file; the edition does not need to be part of the key, because the
anchor finds its words in any edition. [Anchors and
edits](Integration-Anchors-and-Edits) has the details, and [Loading
books](Integration-Loading-Books#what-to-store) what else to keep beside
the chapters.

## Where the reader left off

Within one edition, the viewer's `scrollPosition` is enough: a page index
and a fraction of that page, the same at any zoom and screen size.

```js
view.on('pagechange', () => {
  localStorage.setItem(placeKey, JSON.stringify(view.scrollPosition));
});

const saved = JSON.parse(localStorage.getItem(placeKey) ?? 'null');
if (saved) view.scrollPosition = saved; // { pageIndex, fraction }
```

`scrollPosition` can be set right after `createViewer`: the pages are
placed within the call. Across editions the page index no longer points at
the same text. Keep an anchor of the text at the top of the view instead,
and reveal it in the new edition:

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

`caretNear` answers the place in text nearest a point, also when the
point is in a margin or on a picture; an empty anchor is found again by its
context alone.

## In a viewer of your own

An app that already draws the pages its own way (page images from the
[command line](Command-Line), a canvas, a native view on a
tablet) does without `postext-viewer` and uses the functions underneath.

Painting: `layoutAnnotations` lays the marks out once for the document;
`paintAnnotations` paints a page's marks on a canvas context in page pixels,
and `annotationsSvg` writes them as an SVG the size of the page to lay over
an image.

```js
import { layoutAnnotations, annotationsSvg, annotationAt } from 'postext/annotate';

const shapes = layoutAnnotations(doc, marks, { fontFamily: 'Inter' });
// One page's marks, as an SVG of the page's size; each mark is a <g data-annotation="id">
overlay.innerHTML = annotationsSvg(shapes, doc.pages[i], { pageIndex: i });
```

Pointing: turn the pointer into page pixels with the page element's size,
then ask what is there.

```js
import { caretAt } from 'postext';

pageImage.addEventListener('pointerup', (e) => {
  const r = pageImage.getBoundingClientRect();
  const x = (e.clientX - r.left) * (doc.pages[i].width / r.width);
  const y = (e.clientY - r.top) * (doc.pages[i].height / r.height);
  const [id] = annotationAt(shapes, i, x, y); // the mark on top, if any
  if (id) return openMark(id);                 // the app's own card
  const hit = caretAt(doc, i, x, y);           // else the character boundary under the pointer
  if (hit) extendSelection(hit.offset);        // the app's own selection
});
```

The conversion assumes the image shows the whole sheet, as `renderPage`
and the command line's page images do. A selection made from two `caretAt`
offsets is snapped with `wordRangeAt` and painted from `rangeRects` like
any other range. [Text on the page](Integration-Text-on-the-Page) has the
details for turned frames and vertical pages, and the Cookbook recipe
[Your own canvas](https://postext.dev/en/cookbook/own-canvas-page-view.md) builds a selection
and a caret this way. [Server and
pipelines](Integration-Server-and-Pipelines#page-images-with-marks) makes the
same page images with their marks outside the browser.

## Before release

A reading app opens many books on many devices. [Production](Integration-Production)
covers what to check: the memory of the painting window on a phone
([Memory](Integration-Production#memory)), labels and writing
directions for each language of the catalogue ([Languages and writing
directions](Integration-Production#languages-and-writing-directions)),
and what to do when a page shows blank or a mark lands on the wrong words
([Troubleshooting](Integration-Production#troubleshooting)).

## In the Cookbook

| Recipe | Shows |
| --- | --- |
| [A reader's highlighter: a passage and a colour](https://postext.dev/en/cookbook/reader-highlighter.md) | Four colours over the selection, words snapped, anchors in `localStorage`, a list beside the pages |
| [A reader's notebook: notes on what they select](https://postext.dev/en/cookbook/reader-notebook.md) | Notes written on a selection, flags in the margin, a card placed from page coordinates, a notebook |
| [A book in a page viewer: pages, zoom, navigation](https://postext.dev/en/cookbook/book-in-a-page-viewer.md) | The app's own toolbar with zoom buttons and a page counter |
| [Notes in the margin, with a popover from page coordinates](https://postext.dev/en/cookbook/margin-notes-with-popovers.md) | Flags and a popover under the words, for notes that come from elsewhere |
| [Search results drawn on the pages](https://postext.dev/en/cookbook/search-results-on-pages.md) | Every match tinted, the current one boxed, next and previous |
| [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md) | The same marks on Arabic and vertical Japanese pages |
| [Marks as SVG over page images, for a report](https://postext.dev/en/cookbook/marks-as-svg-over-pages.md) | The same marks without the viewer, over PNG pages |
