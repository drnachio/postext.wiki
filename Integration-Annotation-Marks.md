# Integration: annotation marks

> layoutAnnotations lays highlights, underlines, struck words, replacements between the lines, insertion carets, margin notes and boxes over the laid-out pages; paintAnnotations, annotationsSvg and annotationAt paint them and find them under a point; ANNOTATION_KINDS, the options of each kind and of the layout, MarkPrimitive and MarkCanvas, marks on right-to-left and vertical pages, painting order, hit testing and when to lay marks out again

*Generated from [`docs/integration-marks-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-marks-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-marks), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It shows how to draw proofreading marks on the pages: highlights, underlines, crossed-out words, new words written above the line, a mark where text goes in, notes in the margin and boxes. The marks follow the lines, even on pages set right to left or in vertical columns. They can be drawn on a canvas or as an SVG picture placed over a page image. A click on a mark tells which one it is. The marks must be placed again each time the pages change.

**Seven kinds of mark, laid out in the text's own frame, painted on a canvas or written as SVG.**

`layoutAnnotations` turns the host's annotations into drawing primitives on
the sheet. It reads the lines of the laid-out document, so a strike crosses
the letters at the height of their middle, a replacement is written in the
leading above the struck words, and a note's flag goes to the nearest margin
with a dashed leader to its words.

```js
import { layoutAnnotations, paintAnnotations } from 'postext/annotate';

const shapes = layoutAnnotations(doc, [
  { id: 'c1', kind: 'highlight', range: { start: 41, end: 57 } },
  { id: 'c2', kind: 'replace', range: { start: 87, end: 92 }, text: 'young bees' },
  { id: 'c3', kind: 'note', range: { start: 110, end: 115 }, label: '3' },
]);
paintAnnotations(ctx, shapes, { pageIndex: 0, scale: 2 });
```

A mark knows nothing of who made it or what became of it. The host picks the
kind, the colour and the label from its own records: a comment becomes a
`note`, an accepted correction a `replace`, a fact to check a `highlight` in
the colour of its state. The ranges come from
[anchors](Integration-Anchors-and-Edits) resolved against the text being
shown.

## The kinds

| Kind | Drawn as | Uses |
| --- | --- | --- |
| `highlight` | A translucent fill over each piece of the range (opacity 0.35, `highlightOpacity`). | `range`, `color` |
| `underline` | A line under the baseline; on a vertical page, a sideline on the right of the column. | `range`, `color` |
| `strike` | A line through the middle of the letters. | `range`, `color` |
| `replace` | The strike, and `text` written over the struck words on a paper-coloured label. | `range`, `text`, `color` |
| `insert` | A caret under the line at `range.start`, and `text` over it. | `range.start`, `text`, `color` |
| `note` | The range tinted (opacity 0.18), and a flag in the margin with `label`, joined to the range by a dashed leader. | `range`, `label`, `color` |
| `box` | An outline round each piece. | `range`, `color` |

`ANNOTATION_KINDS` lists the seven names, in this order, and `AnnotationKind`
is their type. A host that reads kinds from its database checks them against
the list before it lays marks out.

An annotation (`Annotation`) has these fields:

| Field | What it is |
| --- | --- |
| `id` | The host's id, a string. `annotationAt` answers with it, and the SVG writes it on the mark. |
| `kind` | One of `ANNOTATION_KINDS`. |
| `range` | A `TextRange` of the chapter's Markdown. An `insert` marks the point `range.start` and ignores `range.end`. |
| `text` | `replace`: the new text; `insert`: the text inserted. Without it, a `replace` is a strike and an `insert` a caret alone. Other kinds ignore it. |
| `label` | `note`: a short label in its flag (a number, an initial). Without it the flag shows the note's number among the notes of its margin on that page, counted from 1 in the order given. Other kinds ignore it. |
| `color` | A CSS colour. Absent: the kind's default. |
| `chapter` | The position in the book of the chapter the range is in, for text a story carried in from another chapter (see [Text on the page](Integration-Text-on-the-Page#chapters-and-books)). |

The default colours (`DEFAULT_ANNOTATION_COLORS`) are each at least 3:1
against white paper and against dark paper (#1e1e1e):

| Kind | Default |
| --- | --- |
| `highlight` | `#c08300` |
| `underline` | `#2f6fd6` |
| `strike` | `#d6322b` |
| `replace` | `#d6322b` |
| `insert` | `#1f8a4c` |
| `note` | `#8a55d6` |
| `box` | `#2f6fd6` |

A host that colours marks by author or by state passes `color`, and checks
its own colours for contrast against the paper of its pages.

### How each kind is drawn

Sizes come from the marked text's em, not from the line's height, which
grows with the leading.

- **Strike**: through the middle of the lowercase letters, 0.27 em over the baseline; on a vertical page, down the middle of the column. Its width is 7 % of the line's height, at least 1 px.
- **Underline**: 0.13 em under the baseline, 6 % of the line's height wide, at least 1 px. On a vertical page it is a sideline on the right of the column, halfway between the letters and the edge of the line.
- **Replace**: the strike, and the new text on the first page of the range only, centred over the first piece. The text is set at 0.62 of the marked text's em in `fontFamily`, on a label in the `paper` colour (opacity 0.94) with a thin rule in the mark's colour. The label stands just over the letters; the leading is rarely room enough for it, so it may cover the foot of the line above, and the label keeps that readable.
- **Insert**: a wedge at the foot of the line, its point at the insertion, sized from the text's em; with `text`, a label over the line as for a replacement. The caret's place is the one [`caretRect`](Integration-Text-on-the-Page#a-caret-caretrect) gives.
- **Note**: each piece of the range tinted, and on the first page of the range a flag in the margin. The flag is set in white on the mark's colour, weight 600, at 0.78 of the em of the largest text the notes of that margin mark. Its leader goes from the flag to the start of the range.
- **Box**: an outline round each piece, padded by 6 % of the line's height.
- **Highlight**: each piece filled at `highlightOpacity`.

Labels of replacements and insertions on one page are pushed apart along
their line, the later ones forward, so that none covers another. Note flags
stack along the margin without overlapping and stay on the page: each is
centred in its margin (or set against the page's edge, 2 px in, when the
margin is narrower than the flag), placed level with its range, and pushed
along the margin past the flags before it, then back from the foot of the
page if needed. A label too long for a side margin is cut short with an
ellipsis, and replaced by the note's number when not even one letter fits;
the full label stays on the annotation for the host to show elsewhere. The
margins are those of the page's text area.

## Layout options

`layoutAnnotations(doc, annotations, options)` takes an
`AnnotationLayoutOptions`:

| Option | Default | What it does |
| --- | --- | --- |
| `fontFamily` | `'system-ui, sans-serif'` | The family the marks' own text (replacements, insertions, flags) is set in. |
| `measure` | The browser's canvas, in the document's language | `(text, font) => number \| null`: the width of a text in a CSS font, for Node or a host with its own font metrics. `null`, or no canvas, gives an estimate of 0.55 em a character. |
| `noteSide` | `'nearest'` | Which margin a note's flag goes to: the nearer one, or the `'start'` or `'end'` margin of the line (left and right on a left-to-right page, right and left on a right-to-left page, head and foot on a vertical one). |
| `highlightOpacity` | `0.35` | The opacity of a highlight. Notes keep their own tint. |
| `paper` | `'#ffffff'` | The colour behind the labels of replacements and insertions. Set it to the page's paper on a dark or tinted page. |
| `ownChapter` | none | The position in the book of the chapter `doc` lays out. |
| `pages` | every page | `{ from, to }`, `to` excluded: only marks on these pages, for a document stitched from several chapters. |

The [viewer](Integration-Page-Viewer) takes the same options, without
`ownChapter` and `pages`, as its `marks` option, and sets `ownChapter` from
its `geometry` option.

## The shapes

Each annotation gives one `AnnotationShape` per page it reaches, in the order
the annotations were given:

```js
{
  id: 'c2', kind: 'replace', pageIndex: 0, color: '#d6322b',
  primitives: [ /* polygon | line | text, in painting order */ ],
  hitAreas:   [ /* polygons on the sheet */ ],
  bounds:     { x, y, width, height },
}
```

A mark whose range is not on the pages gives no shape: a range of front
matter, of a table's cells, of a chapter the document does not lay out. A
host that lists its records beside the pages compares the ids it gave with
the ids of the shapes, and shows the missing ones as "not on these pages".

The primitives (`MarkPrimitive`) are in page px on the sheet:

| Type | Fields |
| --- | --- |
| `polygon` | `points` (`FramePoint[]`), `fill?`, `stroke?`, `lineWidth?`, `opacity?`, `dash?` |
| `line` | `from`, `to`, `stroke`, `lineWidth`, `dash?`, `opacity?` |
| `text` | `at` (the baseline point the text is aligned on), `text`, `font` (a CSS font shorthand), `fill`, `angle` (radians, turned about `at`), `align` (`'left' \| 'center' \| 'right'`) |

A host can paint them with its own drawing code (WebGL, a PDF writer, a
native view), or use one of the two painters.

### On a canvas: `paintAnnotations`

`paintAnnotations(ctx, shapes, { pageIndex, scale })` paints shapes on a 2D
context whose origin is the page's top-left corner. Paint the page first
(`renderPage`, `renderPageToCanvas`), then the marks. Both renderers leave
the context at the identity transform, so `scale` is the scale the page was
painted at:

```js
import { renderPageToCanvas } from 'postext';
import { paintAnnotations } from 'postext/annotate';

const scale = 2;
renderPageToCanvas(doc.pages[3], doc, canvas, { scale });
paintAnnotations(canvas.getContext('2d'), shapes, { pageIndex: 3, scale });
```

- `pageIndex` picks the shapes of one page. Without it every shape is painted, whatever page it belongs to: set it whenever a canvas shows one page.
- `scale` is device px per page px. Default 1.
- The context is left as it was found (its transform, alpha, font and line settings).

The context can be anything with the methods and properties of `MarkCanvas`:
`save`, `restore`, `beginPath`, `moveTo`, `lineTo`, `closePath`, `fill`,
`stroke`, `fillText`, `translate`, `rotate`, `scale`, `setLineDash`, and
`fillStyle`, `strokeStyle`, `lineWidth`, `globalAlpha`, `font`, `textAlign`,
`lineCap`, `lineJoin`. A browser's `CanvasRenderingContext2D`, an
`OffscreenCanvasRenderingContext2D` in a worker, a Node canvas, or an object
of the host's that records the calls all qualify.

### As SVG over an image: `annotationsSvg`

```js
import { annotationsSvg } from 'postext/annotate';

const svg = annotationsSvg(shapes, doc.pages[0], { pageIndex: 0 });
overlay.innerHTML = svg; // over an <img> of the page, same box
```

> **Runnable example: Postext · proofreading marks over a page image** — Lay highlight, replacement, strike, insertion, underline and note marks over a page image as SVG, and find the mark under a click. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/marks-svg))

`annotationsSvg(shapes, page, options)` takes the shapes, the page's size
(`{ width, height }`, a `VDTPage` will do) and `AnnotationsSvgOptions`, whose
one field is `pageIndex`: only the shapes of that page. The SVG has the
page's size and a `viewBox` in page px, so it scales with the image under it,
and no background. Coordinates are rounded to two decimals; ids, colours and
texts are escaped. Each mark is a `<g data-annotation="c2" data-kind="replace">`,
which CSS can style and events can find:

```css
.page-overlay svg { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }
.page-overlay [data-annotation] { pointer-events: visiblePainted; cursor: pointer; }
```

Text in the SVG is set with `font-size`, `font-family` and `font-weight`
attributes: the page that shows it needs `fontFamily` available, as for any
text. This is the way to mark up pages a system already has as images: the
command line's `postext images`, a page cache, a server that renders a page
for an e-mail or a report (see [Server and pipelines](Integration-Server-and-Pipelines#page-images-with-marks)).

## Which mark is under a point: `annotationAt`

```js
import { annotationAt } from 'postext/annotate';

const ids = annotationAt(shapes, pageIndex, x, y); // ['c3', 'c1']: the one on top first
```

`x` and `y` are page px on the sheet of page `pageIndex` (the viewer's
`clientToPage` gives them). Each mark is found by its hit areas:

| Kind | Hit areas |
| --- | --- |
| `highlight`, `note` | The pieces of the range; a note's flag too (not its leader). |
| `underline`, `strike`, `replace` | The pieces of the range, and the line widened to at least 3 px on each side; a replacement's label too. |
| `insert` | The wedge, and the label when there is text. |
| `box` | The whole area inside each outline. |

A point over two marks gives both, top first. A mark shows once however many
of its areas the point is in. A point on another page's shapes gives nothing:
the call reads only the shapes whose `pageIndex` is the one given.

The SVG's own elements can take events too (`event.target.closest('[data-annotation]')`),
but they are as thin as they are drawn: a strike is a line one or two px
wide. `annotationAt` finds a strike anywhere on its words and is the better
answer for a pointer.

## Painting order

Marks are painted in the order the annotations are given: a mark given later
is painted over one given earlier, and `annotationAt` answers it first. Within
a mark, its primitives are painted in order; a note's flag and leader belong
to the note's shape, so they are painted at the note's place in the order.

- Give highlights and notes (fills) first and strikes, replacements and insertions (lines and labels) last, so that a fill never covers a struck word or a label.
- Give the record a person is working on last, so it is on top and is the first id `annotationAt` answers.
- The viewer paints, over the page, the selection first, then the marks, then the host's [layers](Integration-Page-Viewer#host-layers).

## Right-to-left and vertical pages

Nothing changes in the call: each mark is laid out in its piece's own frame
(the quad [`rangeRects`](Integration-Text-on-the-Page#where-a-range-lies-rangerects)
gives), so the same annotations give the right marks on every page.

| Kind | Right to left | Vertical (`vertical-rl`) |
| --- | --- | --- |
| `highlight`, `box`, `note` tint | The pieces, as the line breaks the range; a mixed-direction line gives a piece per run. | The pieces down the columns. |
| `underline` | Under the baseline. | A sideline on the right of the column. |
| `strike` | Through the middle of the letters. | Down the middle of the column. |
| `replace`, `insert` text | Over the line, reading the right way round, never upside down. | Upright, one character under another, down the column on its right side. |
| `note` flag | The nearer side margin; `noteSide: 'start'` is the right one. | The head or the foot margin, whichever is nearer; `'start'` is the head. A label is not cut there. |

In a composed frame turned by an angle, the marks are turned with it. The
[same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md)
recipe lays one list of marks over an Arabic page and a vertical Japanese
page.

## Keeping shapes up to date

Shapes belong to one layout and one list of annotations. Lay the annotations
out again when:

- **The document is laid out again**: a new text, other settings, a font that loaded after the first layout, another page size. A new `VDTDocument` means new shapes, even when the page you look at did not change.
- **The list changes**: a mark added, removed, recoloured or relabelled. Lay out the whole list, not the new mark alone: the flags of a margin stack together and the labels of a page push each other apart, so one new note may move the others.
- **The options change**: `fontFamily`, `noteSide`, `paper`, `highlightOpacity`, `measure`.
- **The marks' font loads** after a layout that measured its labels in a fallback face.

They do not change with zoom, scroll or the scale a page is painted at: they
are in page px, and `scale` is given when painting.

After a new revision of the text, the order is: resolve the anchors against
the new Markdown (see [Anchors and edits](Integration-Anchors-and-Edits)), lay
the document out, then lay the marks out from the resolved ranges. A mark
laid out from an old range on a new layout lands on the wrong words. The
[viewer](Integration-Page-Viewer) lays the marks out again on
`setDocument` and `setAnnotations`; it needs the ranges already resolved.

### Costs

`layoutAnnotations` asks `rangeRects` for each mark (`caretRect` for an
insertion), so its cost grows with the number of marks and with the size of
the document (see [Costs](Integration-Text-on-the-Page#costs)). Then it
compares each label with the earlier labels of its page, and places the flags
of each margin. Painting costs a few canvas calls per primitive. For a long
list on a long chapter, keep the shapes until one of the changes above
happens, and lay out the marks of the pages in view when the list runs into
hundreds.

## In the Cookbook

- [Proofreading marks: strike, replace and insert](https://postext.dev/en/cookbook/proofreading-marks-on-pages.md)
- [Notes in the margin, with a popover from page coordinates](https://postext.dev/en/cookbook/margin-notes-with-popovers.md)
- [Marks as SVG over page images, for a report](https://postext.dev/en/cookbook/marks-as-svg-over-pages.md)
- [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md)
- [Highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md)
