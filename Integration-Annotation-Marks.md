# Integration: annotation marks

> Lay out and render editorial proofreading marks—highlights, underlines, strikes, interlinear replacements, insertion carets, margin notes, and boxes—over composed Postext pages on canvas or SVG, with hit testing and full RTL and vertical support

*Generated from [`docs/integration-marks-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-marks-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-marks), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This developer guide explains how to draw proofreading and editorial marks directly onto composed Postext pages, including highlights, underlines, strikethroughs, interlinear replacements, insertion carets, margin notes, and boxes. Every mark follows the exact geometry of the laid-out lines—even on right-to-left pages or vertical columns. You can render the marks onto a canvas or generate a standalone SVG overlay to sit cleanly over a page image. Built-in hit testing tells your application which mark sits beneath a user's click or pointer. Because marks depend on the composed lines, you simply lay them out again whenever the text or page layout changes.

**Seven proofreading mark types, aligned to the text's own coordinate frame and ready to paint on canvas or export as SVG.**

Proofreading and editorial review happen directly on composed pages—not in raw Markdown. `layoutAnnotations` translates your application's annotation records into crisp drawing primitives positioned against the laid-out lines: a strikethrough cuts cleanly through the x-height, a replacement label sits in the leading above the struck words, and a margin note anchors its flag in the nearest margin with a dashed leader pointing back to the passage.

> **Figure: Annotation, underline, and mark layers over composed pages**
> Marks attach to document anchors and draw over the exact line rectangles without disturbing text composition.
>
> *Draw highlights, comments, or proof marks over the page without recalculating layout.*

```js
import { layoutAnnotations, paintAnnotations } from 'postext/annotate';

const shapes = layoutAnnotations(doc, [
  { id: 'c1', kind: 'highlight', range: { start: 41, end: 57 } },
  { id: 'c2', kind: 'replace', range: { start: 87, end: 92 }, text: 'young bees' },
  { id: 'c3', kind: 'note', range: { start: 110, end: 115 }, label: '3' },
]);
paintAnnotations(ctx, shapes, { pageIndex: 0, scale: 2 });
```

Marks are intentionally stateless: they carry no authorship or workflow metadata of their own. Your host application maps its domain records to a kind, colour, and label—turning a reviewer comment into a `note`, an accepted edit into a `replace`, or a fact-check item into a status-coloured `highlight`. The character ranges come from [anchors](Integration-Anchors-and-Edits) resolved against the active chapter text.

## The kinds

| Kind | Drawn as | Uses |
| --- | --- | --- |
| `highlight` | A translucent fill across each line fragment of the range (default opacity 0.35, set via `highlightOpacity`). | `range`, `color` |
| `underline` | A rule beneath the baseline; on vertical pages, a sideline along the right edge of the column. | `range`, `color` |
| `strike` | A rule drawn through the vertical centre of the letters. | `range`, `color` |
| `replace` | A strikethrough paired with `text` printed above the struck words on a paper-coloured label. | `range`, `text`, `color` |
| `insert` | An insertion caret below the line at `range.start`, paired with `text` above it. | `range.start`, `text`, `color` |
| `note` | A light tint over the range (opacity 0.18) plus a margin flag showing `label`, connected by a dashed leader. | `range`, `label`, `color` |
| `box` | A stroked outline around each fragment of the range. | `range`, `color` |

`ANNOTATION_KINDS` exports these seven names in the exact order shown above, paired with the `AnnotationKind` TypeScript union. When reading stored kinds from a database or external payload, validate them against `ANNOTATION_KINDS` before calling `layoutAnnotations`.

Each `Annotation` object accepts the following fields:

| Field | What it is |
| --- | --- |
| `id` | Your host identifier (a string). Returned by `annotationAt` and written to SVG elements as `data-annotation`. |
| `kind` | One of the values in `ANNOTATION_KINDS`. |
| `range` | A `TextRange` within the chapter's Markdown. An `insert` mark uses only `range.start` and ignores `range.end`. |
| `text` | The replacement string for `replace`, or the inserted string for `insert`. If omitted, `replace` draws a plain strike and `insert` draws a bare caret. Ignored by other kinds. |
| `label` | A short marker displayed inside a `note` flag (such as a number or initials). When omitted, the flag automatically numbers the note among the notes in that margin on that page, starting from 1 in input order. Ignored by other kinds. |
| `color` | Any valid CSS colour string. Defaults to the kind's built-in colour when omitted. |
| `chapter` | The chapter's position in the book containing this range—needed when a story pulls content across chapters (see [Text on the page](Integration-Text-on-the-Page#chapters-and-books)). |

The built-in defaults (`DEFAULT_ANNOTATION_COLORS`) are chosen to maintain at least a 3:1 contrast ratio on both white paper and dark paper (`#1e1e1e`):

| Kind | Default |
| --- | --- |
| `highlight` | `#c08300` |
| `underline` | `#2f6fd6` |
| `strike` | `#d6322b` |
| `replace` | `#d6322b` |
| `insert` | `#1f8a4c` |
| `note` | `#8a55d6` |
| `box` | `#2f6fd6` |

If your application overrides `color` to distinguish reviewers or editorial states, check that your palette holds sufficient contrast against your book's paper colour.

### How each kind is drawn

Proportions derive from the marked text's em size rather than total line height, keeping marks visually balanced even when leading is generous.

- **Strike:** cuts across lowercase letters at 0.27 em above the baseline (or straight down the middle of a vertical column). Stroke thickness is 7% of the line height, with a 1 px floor.
- **Underline:** sits 0.13 em below the baseline at 6% of the line height (minimum 1 px). On vertical pages it draws as a sideline on the right of the column, midway between the glyphs and the column edge.
- **Replace:** draws the strike plus the replacement label on the range's first page only, centred above the first fragment. The text renders at 0.62 em in `fontFamily` on a `paper`-coloured backing (opacity 0.94) framed by a hairline border in the mark's colour. Because standard leading rarely leaves full clearance for interlinear text, the label sits just above the letters and keeps the text legible even when it touches the descenders of the line above.
- **Insert:** places a wedge caret beneath the line at the point returned by [`caretRect`](Integration-Text-on-the-Page#a-caret-caretrect), scaled to the text's em. When `text` is supplied, it adds an interlinear label styled identically to `replace`.
- **Note:** tints every fragment of the range and places a margin flag on the range's first page. The flag prints white 600-weight text over the mark's colour at 0.78 em of the largest text annotated in that margin, linked by a dashed leader to the start of the range.
- **Box:** strokes an outline around each fragment, padded by 6% of the line height.
- **Highlight:** fills each fragment at `highlightOpacity`.

Collision avoidance runs automatically per page. Replacement and insertion labels along the same line nudge forward so later labels never obscure earlier ones. Margin note flags stay within the page bounds without colliding: each centres within the text area's margin (or insets 2 px from the trim edge if the margin is narrower than the flag), aligns vertically with its range, pushes past earlier flags, and shifts upward from the bottom edge if space runs out. Labels too wide for a side margin truncate with an ellipsis—or fall back to the note's sequence number if not even a single character fits—while the full label remains on the original annotation for popovers or sidebars.

## Layout options

Pass an optional `AnnotationLayoutOptions` object as the third argument to `layoutAnnotations(doc, annotations, options)`:

| Option | Default | What it does |
| --- | --- | --- |
| `fontFamily` | `'system-ui, sans-serif'` | CSS font family used for text inside marks (replacements, insertions, and margin flags). |
| `measure` | Browser canvas, in the document's language | Callback `(text, font) => number \| null` returning text width in px for Node or custom font-metric engines. Returning `null` (or running without a canvas) falls back to an estimate of 0.55 em per character. |
| `noteSide` | `'nearest'` | Chooses which margin receives note flags: the nearer margin, or explicitly the `'start'` or `'end'` margin of the line (left/right in LTR, right/left in RTL, head/foot in vertical layouts). |
| `highlightOpacity` | `0.35` | Fill opacity for `highlight` marks. Does not affect the tint used by `note` marks. |
| `paper` | `'#ffffff'` | Background fill colour for replacement and insertion labels. Match this to your page's paper colour on dark or tinted themes. |
| `ownChapter` | none | The chapter index represented by `doc` within a multi-chapter book. |
| `pages` | every page | Range `{ from, to }` (with `to` excluded) restricting layout to a slice of pages—helpful for stitched multi-chapter documents. |

The [viewer](Integration-Page-Viewer) accepts these same options (except `ownChapter` and `pages`) through its `marks` option, deriving `ownChapter` automatically from its `geometry` configuration.

## The shapes

`layoutAnnotations` produces one `AnnotationShape` for each page an annotation spans, preserving the input order:

```js
{
  id: 'c2', kind: 'replace', pageIndex: 0, color: '#d6322b',
  primitives: [ /* polygon | line | text, in painting order */ ],
  hitAreas:   [ /* polygons on the sheet */ ],
  bounds:     { x, y, width, height },
}
```

If an annotation's range does not appear on any rendered page—for example, it lies inside front matter, table cells, or a chapter outside this document—no shape is emitted. Sidebars listing all editorial records can diff the input IDs against the returned shape IDs and label missing items as "not on these pages".

Every `MarkPrimitive` uses page-pixel coordinates relative to the page sheet:

| Type | Fields |
| --- | --- |
| `polygon` | `points` (`FramePoint[]`), `fill?`, `stroke?`, `lineWidth?`, `opacity?`, `dash?` |
| `line` | `from`, `to`, `stroke`, `lineWidth`, `dash?`, `opacity?` |
| `text` | `at` (baseline alignment origin), `text`, `font` (CSS font shorthand), `fill`, `angle` (radians, rotated around `at`), `align` (`'left' \| 'center' \| 'right'`) |

You can feed these primitives into your own renderer (WebGL, a PDF generator, or a native drawing API), or hand them straight to either built-in painter below.

### On a canvas: `paintAnnotations`

`paintAnnotations(ctx, shapes, { pageIndex, scale })` draws shapes onto any 2D context whose origin sits at the page's top-left corner. Always paint the page first (`renderPage` or `renderPageToCanvas`), then layer the marks on top. Both page renderers reset the context to the identity transform, so pass the same `scale` you used for the page:

```js
import { renderPageToCanvas } from 'postext';
import { paintAnnotations } from 'postext/annotate';

const scale = 2;
renderPageToCanvas(doc.pages[3], doc, canvas, { scale });
paintAnnotations(canvas.getContext('2d'), shapes, { pageIndex: 3, scale });
```

- `pageIndex` filters to the shapes belonging to a single page. Omit it only if your shapes array already contains a single page; otherwise every shape paints onto the same canvas.
- `scale` converts page px to device px (defaults to `1`).
- The painter restores the context state cleanly when finished (transform, alpha, font, and stroke settings remain untouched).

Any object implementing the `MarkCanvas` surface works as `ctx`: `save`, `restore`, `beginPath`, `moveTo`, `lineTo`, `closePath`, `fill`, `stroke`, `fillText`, `translate`, `rotate`, `scale`, `setLineDash`, plus the properties `fillStyle`, `strokeStyle`, `lineWidth`, `globalAlpha`, `font`, `textAlign`, `lineCap`, and `lineJoin`. Browser `CanvasRenderingContext2D`, worker `OffscreenCanvasRenderingContext2D`, Node canvas contexts, and custom command-recording mocks all qualify.

### As SVG over an image: `annotationsSvg`

```js
import { annotationsSvg } from 'postext/annotate';

const svg = annotationsSvg(shapes, doc.pages[0], { pageIndex: 0 });
overlay.innerHTML = svg; // over an <img> of the page, same box
```

> **Runnable example: Postext · proofreading marks over a page image** — Lay highlight, replacement, strike, insertion, underline and note marks over a page image as SVG, and find the mark under a click. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/marks-svg))

`annotationsSvg(shapes, page, options)` takes the laid-out shapes, the page dimensions (`{ width, height }`—a `VDTPage` works directly), and `AnnotationsSvgOptions` (whose single field, `pageIndex`, selects that page's shapes). The output is a transparent `<svg>` with matching dimensions and a page-pixel `viewBox`, so it scales cleanly in lockstep with an underlying `<img>`. Coordinates round to two decimal places, and all IDs, colours, and strings are XML-escaped. Each mark wraps in `<g data-annotation="c2" data-kind="replace">`, ready for CSS styling or DOM queries:

```css
.page-overlay svg { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }
.page-overlay [data-annotation] { pointer-events: visiblePainted; cursor: pointer; }
```

SVG text elements carry `font-size`, `font-family`, and `font-weight` attributes, so ensure your chosen `fontFamily` is loaded in the host document. SVG overlays are ideal whenever pages are already rendered as static images—for instance, from `postext images`, a page cache, or a server generating review proofs for e-mail or reports (see [Server and pipelines](Integration-Server-and-Pipelines#page-images-with-marks)).

## Which mark is under a point: `annotationAt`

```js
import { annotationAt } from 'postext/annotate';

const ids = annotationAt(shapes, pageIndex, x, y); // ['c3', 'c1']: the one on top first
```

Pass `x` and `y` in page-pixel coordinates on `pageIndex` (the viewer's `clientToPage` converts pointer events for you). Hit testing checks generous target regions tailored to each mark kind:

| Kind | Hit areas |
| --- | --- |
| `highlight`, `note` | Every fragment of the range, plus a note's margin flag (excluding its dashed leader). |
| `underline`, `strike`, `replace` | Every fragment of the range, the rule expanded to at least 3 px on each side, and any replacement label. |
| `insert` | The caret wedge plus its label, if text is present. |
| `box` | The full interior enclosed by each outline. |

When multiple marks overlap under the pointer, `annotationAt` returns all matching IDs from topmost to bottommost, deduplicated so each mark appears at most once even if several of its hit areas overlap the point. Only shapes matching `pageIndex` are tested.

Although SVG elements can also capture DOM events via `event.target.closest('[data-annotation]')`, raw stroke geometry is unforgivingly thin—a strikethrough may be only 1–2 px tall. Using `annotationAt` matches clicks anywhere across the struck words and gives a much smoother interactive feel.

## Painting order

Marks render strictly in the order you pass them: later annotations paint above earlier ones and rank first in `annotationAt`. Inside each mark, primitives paint in sequence; a note's flag and leader belong to its own shape and paint at that note's slot in the list.

- Pass translucent fills (`highlight`, `note`) before opaque rules and labels (`strike`, `replace`, `insert`) so highlights never wash out struck words or labels.
- Place the currently focused or active record last so it sits cleanly on top and wins pointer hit tests.
- In the built-in viewer, layers stack in a fixed order over the page: text selection first, annotation marks second, and your custom [host layers](Integration-Page-Viewer#host-layers) on top.

## Right-to-left and vertical pages

No special flags are needed for bidirectional or vertical books. Every mark is computed in the local frame of its fragment—the quad returned by [`rangeRects`](Integration-Text-on-the-Page#where-a-range-lies-rangerects)—so the exact same API call adapts automatically across writing modes:

| Kind | Right to left | Vertical (`vertical-rl`) |
| --- | --- | --- |
| `highlight`, `box`, `note` tint | Fragments following line breaks; mixed-direction lines yield one fragment per directional run. | Fragments running vertically down each column. |
| `underline` | Rule beneath the baseline. | Sideline on the right of the column. |
| `strike` | Rule through the middle of the letters. | Rule down the centre of the column. |
| `replace`, `insert` text | Printed above the line, reading right-side up—never inverted. | Set upright, character beneath character, running down the right side of the column. |
| `note` flag | Placed in the nearer side margin; `noteSide: 'start'` targets the right margin. | Placed in the nearer head or foot margin; `'start'` targets the head margin, and labels are never truncated there. |

If a composed frame is rotated, marks inside it rotate along with the text. See [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md) for a working example applying one annotation list to both an Arabic page and a vertical Japanese page.

## Keeping shapes up to date

Laid-out shapes are tied to a specific `VDTDocument` and annotation list. Re-run `layoutAnnotations` whenever any of the following changes:

- **The document re-composes:** edited text, changed settings, newly loaded fonts, or a new page size. A fresh `VDTDocument` always requires fresh shapes, even if the currently visible page appears unchanged.
- **The annotation list changes:** adding, removing, recolouring, or relabelling any item. Always re-layout the entire list rather than patching one mark in isolation—margin flags stack together and interlinear labels push neighbours aside, so a single change can shift adjacent marks.
- **Layout options change:** updating `fontFamily`, `noteSide`, `paper`, `highlightOpacity`, or `measure`.
- **The mark font finishes loading:** if the initial pass measured labels using a fallback typeface.

You do *not* need to re-layout on zoom, scroll, or device-pixel-ratio changes: shapes live in page pixels, and `scale` is applied only at paint time.

When a new revision of the Markdown arrives, follow a strict three-step sequence: resolve your [anchors](Integration-Anchors-and-Edits) against the updated Markdown, re-compose the document, and then call `layoutAnnotations` with the resolved ranges. Laying out old ranges against a new composition shifts marks onto the wrong words. The [viewer](Integration-Page-Viewer) handles re-layout automatically on `setDocument` and `setAnnotations`, assuming the ranges you pass are already resolved.

### Costs

`layoutAnnotations` calls `rangeRects` once per mark (or `caretRect` for insertions), so runtime scales with both the number of marks and the document size (see [Costs](Integration-Text-on-the-Page#costs)). It then runs a lightweight pass to resolve label overlaps per page and stack margin flags. Painting itself takes only a few canvas calls per primitive. For heavily annotated long chapters, cache the returned shapes until one of the triggers above fires—and if you are handling hundreds of marks, pass `pages` to lay out only the pages currently in view.

## In the Cookbook

- [Proofreading marks: strike, replace and insert](https://postext.dev/en/cookbook/proofreading-marks-on-pages.md)
- [Notes in the margin, with a popover from page coordinates](https://postext.dev/en/cookbook/margin-notes-with-popovers.md)
- [Marks as SVG over page images, for a report](https://postext.dev/en/cookbook/marks-as-svg-over-pages.md)
- [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md)
- [Highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md)
