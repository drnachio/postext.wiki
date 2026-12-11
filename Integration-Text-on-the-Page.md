# Integration: text on the page

> Mapping Markdown offsets to page geometry and back with rangeRects, caretRect, caretAt, wordAt, blockAt, and wordRangeAt—across justified, right-to-left, vertical, and composed layouts, plus caret placement rules, TypeScript types, performance notes, and low-level postext/geometry primitives (moveCaret, caretNear, caretLineRange)

*Generated from [`docs/integration-geometry-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-geometry-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-geometry), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is for developers who need to map between Markdown source text and pixel coordinates on laid-out pages. It shows how to turn any range of characters into highlightable boxes on the page, and how to resolve a mouse click back to the exact character, word, or paragraph underneath. Every helper works seamlessly on right-to-left pages, vertical columns, and rotated composed frames, using standard Markdown offsets so they match what your database stores. The final section introduces the lower-level geometry primitives for building a custom caret or hit-testing layer.

**Map any Markdown range to exact pixel boxes on the page, and resolve any click on the page back to the exact Markdown character, word, or block.**

Every function on this page reads a laid-out `VDTDocument` (from `buildDocument` or the [layout worker](Integration-Loading-Books#layout-in-a-worker)) using the exact same positioning code that drives the canvas, HTML, and PDF renderers. That means it accounts for justified word spacing, soft line-end hyphens, bidirectional runs, right-to-left and vertical pages, drop caps, opener-band titles, rotated or scaled composed frames, and comic balloons. None of these calls trigger a relayout or mutate the document.

> **Figure: Exact mapping between source text and page coordinates**
> Postext maps every Markdown offset to its exact boxes on the page for hit-testing, selection, and persistent highlights.
>
> *Every word knows its exact page and pixel, and every click resolves back to the exact Markdown character.*

Two coordinate conventions apply throughout:

- **Offsets** are UTF-16 code-unit indices into the chapter's Markdown string, front matter included—matching `sourceAt` and every `sourceStart` in the VDT. A range `{ start, end }` is half-open (`end` excluded).
- **Coordinates** are page pixels measured from the top-left corner of the sheet (including bleed when crop marks are enabled). Multiply by your rendering scale when drawing onto a scaled canvas.

All six core functions are exported from the main `postext` entry point (`import { rangeRects } from 'postext'`) as well as from `postext/geometry`, which also exports the [lower-level building blocks](#the-pieces-underneath).

## Where a range lies: `rangeRects`

```js
import { buildDocument, renderPage, rangeRects } from 'postext';

const markdown = '# The apiary\n\nThe keeper walked the hives at dawn, lifting each lid with care.';
const doc = buildDocument({ markdown }, config);

const start = markdown.indexOf('the hives');
const pieces = rangeRects(doc, { start, end: start + 'the hives at dawn'.length });
// [{ pageIndex: 0, blockId: 'block-1', rect: { x, y, width, height }, quad: [p0, p1, p2, p3],
//    baseline: [left, right], upright: true, fontSize: 13.3 }, …]
```

`rangeRects` returns one piece per visually contiguous run on a line: a selection spanning two lines produces two pieces, and one crossing a page break produces pieces on both pages. On bidirectional lines (for example, an English name inside an Arabic sentence), it returns separate pieces for each visual run rather than one spanning box. Pieces arrive sorted by page index and then in reading order. Reversed ranges (`start > end`) are normalized automatically; empty ranges return `[]`.

Each piece contains:

| Field | Meaning |
| --- | --- |
| `pageIndex` | 0-based page index where the piece appears. |
| `blockId` | ID of the enclosing block (paragraph, heading, list item, code line, or balloon ID for comic lettering). Titles painted by an opener band report the ID of the block whose design draws them, or `band<n>` (where *n* is the page index), which does not correspond to a block in `doc.blocks`. |
| `rect` | Axis-aligned bounding box in sheet coordinates—sufficient for simple highlights on upright pages. |
| `quad` | Four corners ordered along the line (top-left, top-right, bottom-right, bottom-left in line space). On vertical pages, rotated frames, or tilted comic balloons, draw this polygon rather than `rect`. |
| `baseline` | Two endpoints tracing the text baseline beneath the piece, ideal for underlines and squiggles. |
| `upright` | `true` when `rect` matches the piece exactly without rotation or skew. |
| `fontSize` | Computed em size in px, useful when scaling annotations or margin badges relative to the text. |

Drawing a highlight overlay onto a canvas rendered with `renderPage`:

```js
const scale = 2;
const canvas = renderPage(doc.pages[0], doc, { scale });
const ctx = canvas.getContext('2d');
ctx.setTransform(scale, 0, 0, scale, 0, 0);
ctx.fillStyle = 'rgb(47 111 214 / 0.3)';
for (const piece of pieces.filter((p) => p.pageIndex === 0)) {
  ctx.beginPath();
  piece.quad.forEach((p, i) => (i ? ctx.lineTo(p.x, p.y) : ctx.moveTo(p.x, p.y)));
  ctx.fill();
}
```

> **Runnable example: Postext · the word under a click** — Click a word on a page painted with renderPageToCanvas: wordAt gives its Markdown range and rangeRects highlights it. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/geometry-highlight))

What produces pieces—and what does not:

- **Included:** Running text blocks—paragraphs, headings, list items, block quotes, footnotes, code lines, and text inside callouts or exercises. A callout frame itself emits no piece; the paragraphs inside it do.
- **Excluded:** Front matter, resource-owned text (figure captions, table cells), and text belonging to chapters not present in `doc`. A range spanning a figure or display formula returns pieces for the surrounding text only.
- **Opener-band titles:** Headings hidden beneath an opener band are skipped; instead, the visible title painted by the band produces pieces at its rendered characters.
- **Comic lettering:** Balloon text returns pieces transformed into the balloon's rotated and tilted frame.
- **Editing layout:** When built with `editing: true` ([the editing layout](Integration-Editing-on-the-Page#what-is-typed-has-a-place-the-editing-layout)), trailing spaces typed past a line end emit pieces, and a selected empty paragraph emits a one-space-wide piece so empty-line selections stay visible.

## A caret: `caretRect`

```js
import { caretRect } from 'postext';

const line = caretRect(doc, 41);
// { pageIndex: 0, blockId: 'block-1', from: { x, y }, to: { x, y } }
ctx.beginPath();
ctx.moveTo(line.from.x, line.from.y);
ctx.lineTo(line.to.x, line.to.y);
ctx.stroke();
```

`caretRect(doc, offset, options)` returns a `CaretLine` describing where a text cursor stands at `offset`: `from` is the top edge of the line in its local orientation, and `to` is the bottom edge. On vertical pages the caret runs horizontally across the column; in rotated frames it rotates with the text. It returns `null` if the document contains no laid-out text from that chapter.

Even offsets that do not correspond directly to a painted glyph resolve cleanly:

- **Between blocks** (such as the blank line separating two paragraphs): snaps to the closer block, breaking ties toward the earlier block.
- **Inside container syntax** (opening fences of an exercise or callout, matching-pair arrows, or word-bank bars): snaps to the nearer text boundary inside the same container, never jumping outside the box even if outer text is closer in the Markdown.
- **Opener-band headings**: places the caret on the band's painted title at the corresponding character. Design-generated numbers and labels beside the title have no caret stops.
- **Comic scripts**: places the caret at the leading edge of the painted character in its balloon. Non-printed script lines (speaker names, `::panel` directives) snap to the nearest lettering in that same comic, never to prose outside the strip.

`options` accepts the [chapter options](#chapters-and-books) plus `affinity`.

### Affinity at a wrap

A single character offset can correspond to two distinct visual positions: at a soft line wrap, the end of one line and the start of the next share the same offset; at a directional boundary between left-to-right and right-to-left runs, the two sides sit apart. Pass `affinity` to choose which side the caret belongs to:

- `'upstream'`: associate with the character before the offset (end of the wrapped line).
- `'downstream'`: associate with the character after the offset (start of the next line).

When `affinity` is omitted, `caretRect` places the caret at the end of the line at a soft wrap, and with the following character at a directional boundary. Where a paragraph breaks across columns or pages, the offset after the final character of the column stands at the end of that column's last line. Hard breaks (forced line breaks or verse newlines) do not wrap: the offset after the break always sits at the start of the next line—even in the next column or page—regardless of `affinity`. Both `caretAt` and `moveCaret` return the appropriate `affinity`, so storing it alongside the offset keeps the caret exactly where the user placed it:

```js
const hit = caretAt(doc, pageIndex, x, y);
const line = caretRect(doc, hit.offset, { affinity: hit.affinity });
```

## What is under a point: `caretAt`, `wordAt`, `blockAt`

```js
import { caretAt, wordAt, blockAt } from 'postext';

canvas.addEventListener('click', (e) => {
  const r = canvas.getBoundingClientRect();
  const x = (e.clientX - r.left) * (doc.pages[0].width / r.width);
  const y = (e.clientY - r.top) * (doc.pages[0].height / r.height);

  const hit = caretAt(doc, 0, x, y);
  // { offset: 54, pageIndex: 0, blockId: 'block-1', affinity: 'downstream' }, or null off the text
  const word = wordAt(doc, 0, x, y, markdown);
  // { start: 51, end: 58, pageIndex: 0, blockId: 'block-1' }: "lifting"
  const block = blockAt(doc, 0, x, y);
  // { start: 14, end: 78, pageIndex: 0, blockId: 'block-1' }: the paragraph's full range
});
```

- `caretAt(doc, pageIndex, x, y, options)` resolves a sheet coordinate to the nearest character boundary inside the hit block, returning a `CaretHit` (just like clicking in a word processor). Clicks in the leading gap between two lines still resolve to the closer line. Clicks in margins return `null`; clicks on figures or tables return the offset of the placing directive (where no caret renders). For a click anywhere on the page that always snaps to the nearest text, use `caretNear` ([below](#a-caret-the-host-paints)). On composed pages with overlapping frames, the topmost painted frame wins. `affinity` is included on running text and omitted on comic lettering and band-painted titles.
- `wordAt(doc, pageIndex, x, y, markdown, options)` expands the hit offset to the enclosing word using `Intl.Segmenter` in the document's language (`config.locale`, overridable via `options.locale`), supporting Chinese and Japanese word segmentation as well. Results stay bounded within the hit block, stripping surrounding Markdown emphasis markers (`**`, `_`). Pass either a Markdown string or a `(chapter) => markdown` resolver for pages carrying cross-chapter stories; returns `null` between words or if the resolver returns `undefined`.
- `blockAt(doc, pageIndex, x, y, options)` returns a `BlockHit` covering the entire source range of the clicked block—handy for paragraph-level comments. Paragraphs split across pages still return their full range. Clicking comic lettering returns an empty range at the hit offset.
- `wordRangeAt(markdown, offset, { locale, within })` performs the same word lookup directly on Markdown without a laid-out document. It returns the word containing or ending at `offset` (or starting at it if none), and `null` between words. Pass `within` to clamp the result to a block range.

Clicking a drop cap resolves to the offset before the initial on its left half and after it on its right half. Clicking hanging punctuation (`cjk.hangingPunctuation`), which protrudes past the column edge, resolves to the caret right after the hung mark.

## Caret places

Every geometry call shares a single model of valid caret stops, so a custom caret or selection layer stays completely consistent with the built-in viewer. As of postext 1.112.0:

- **Inside words.** Caret stops sit on each letter's rendered boundary, measured in the actual font, size, and tracking (small caps included), honoring kerning pairs. Clicking the first half of a glyph resolves before it; clicking the second half resolves after it. CJK runs, reference labels, and environments without a canvas divide segment width evenly across characters.
- **Zero-width characters.** Soft hyphens and zero-width spaces occupy zero width, so the offsets before and after them share a coordinate. Hyphens inserted automatically at line breaks have no source offset.
- **Chips.** Inline chips (`:chip[…]`) accept caret stops between every rendered character inside the brackets, measured in the chip's font, with stops before and after the chip at the outer edges of its box.
- **Word-bank items.** Exercise word-bank entries have no wrapper syntax around their letters: the stop before the box coincides with the first letter, and the stop after coincides with the end of the last letter—one stop per edge, not two.
- **Exercises.** Editable exercise text (statements, options, matching pairs, ordering/sorting items, word-bank words) has a caret stop at every character in printed order. Generated labels (exercise numbers, option letters, fill-in blanks) and drawn widgets (crossword grids, column arithmetic) have no caret stops.
- **Superscripts and subscripts.** Carets match the script's own vertical bounds and baseline shift, so `caretRect` returns a line matching the script's height and position. When a subscript sits beneath a superscript (`x~i~^2^`), both share the same horizontal origin and maintain independent stops; `caretAt` distinguishes them vertically.
- **Drop caps.** The caret beside a drop cap spans the full height of the initial.
- **Design-painted titles.** Titles rendered in opener bands, part pages, or custom heading designs place carets directly on the painted characters. In joining scripts (Arabic, Syriac), letter widths are measured in their contextual word forms. Under `editing: true`, trailing spaces typed at the end of a title hang past its last line with a caret stop after each one. A box title declared on its opening line (`:::callout{title="…"}`) is source text as well: it places a caret stop at each letter, and arrow-key navigation walks through it right after the text preceding the box and before the box's first line.
- **Generated notes.** Printed link notes (`links.print: 'notes'`) and citation notes inherit the calling paragraph's source range, even though their formatted text is generated. Carets stay inside the paragraph; the note only matches if no other text claims the offset.
- **Comic balloons.** On pages with comic strips, `caretAt` targets a balloon only when the click lands on the strip (hitting the balloon directly or the strip's nearest lettering). Points elsewhere on the page hit normal page text. `moveCaret` skips comic lettering.
- **Tables and ruby.** Table cells live outside the chapter's running Markdown and have no caret stops, and ruby annotations do not accept carets either.

See [the editing guide](Integration-Editing-on-the-Page#the-caret-and-its-keys) for how the viewer's keyboard navigation builds on these stops.

## Chapters and books

Because a [multi-chapter book](Integration-Loading-Books#chapters-of-a-book) lays out one chapter per document—and composed pages can pull story text from another chapter (`VDTBlock.sourceChapter`)—pass chapter options whenever offsets could cross chapter boundaries:

```js
rangeRects(doc, range, { chapter: 3, ownChapter: 2 });
caretAt(doc, page, x, y, { ownChapter: 2 }); // → { offset, chapter: 3, … } on carried text
```

- `ownChapter`: 0-based index of the chapter `doc` represents. When `chapter` matches `ownChapter` (or is omitted), queries target the document's own Markdown.
- `chapter`: 0-based index of the chapter that `range` or `offset` belongs to. Specify this to locate text carried in from another chapter.
- `pages: { from, to }`: restricts scanning to a half-open slice of pages (`to` excluded)—useful when several chapters are stitched into one document.

When a click lands on carried text, `caretAt`, `wordAt`, and `blockAt` populate `chapter` on the result (and omit `affinity`). Band-painted titles and comic lettering only apply to the document's own chapter, and `moveCaret` and `caretNear` skip carried text.

## Writing modes and frames

Every call works identically across scripts and page orientations—no special-casing required.

- **Right-to-left pages:** `quad` runs right to left, so `quad[0]` is the visual right edge of the run.
- **Vertical pages (`layout.writingMode: 'vertical-rl'`):** Each piece represents a vertical column segment whose `quad` runs top to bottom with its "top" edge on the right—so tracing `quad[0]`–`quad[1]` draws the traditional East Asian sideline. Caret lines run horizontally across the column.
- **Rotated composed frames:** A frame rotated by 30° returns quads and caret lines rotated by 30°.

`moveCaret` maps arrow keys visually to the page: on a vertical page, `up` and `down` step along the line while `left` and `right` switch lines; on a right-to-left page, `right` steps toward the logical start of the line.

## Types

All types below are exported from both `postext` and `postext/geometry`, except `FramePoint`, which is exported from `postext/geometry` only.

| Type | Fields |
| --- | --- |
| `TextRange` | `start`, `end`: UTF-16 offsets in a chapter's Markdown (`end` excluded). |
| `FramePoint` | `x`, `y` in page px. |
| `TextQuad` | Four `FramePoint`s ordered top-left, top-right, bottom-right, bottom-left in line space. |
| `TextRect` | `pageIndex`, `blockId`, `rect` (`BoundingBox`: `x`, `y`, `width`, `height`), `quad`, `baseline` (two `FramePoint`s), `upright?`, `fontSize`. |
| `CaretLine` | `pageIndex`, `blockId`, `from`, `to`: caret segment in sheet coordinates, from top edge to bottom edge of the text line. |
| `CaretAffinity` | `'upstream' \| 'downstream'`. |
| `CaretPosition` | `offset`, `affinity?`: a logical caret position in Markdown. |
| `CaretHit` | `offset`, `pageIndex`, `blockId`, `chapter?` (present only on carried text), `affinity?`. |
| `BlockHit` | `start`, `end`, `pageIndex`, `blockId`, `chapter?`. |
| `CaretMoved` | `offset`, `affinity`, `goal?`: resulting position after a caret move. |
| `CaretMove` | Named navigation action (see [the table below](#moving-a-caret-movecaret)). |

Options types and the functions that accept them:

| Type | Fields | Accepted by |
| --- | --- | --- |
| `TextGeometryOptions` | `chapter?`, `ownChapter?`, `pages?: { from, to }` | `rangeRects` |
| `CaretRectOptions` | `TextGeometryOptions` plus `affinity?` | `caretRect` |
| `{ ownChapter? }` | `ownChapter?` | `caretAt`, `blockAt`; `wordAt` also accepts `locale?` |
| `WordRangeOptions` | `locale?` (BCP 47 tag), `within?` (`TextRange`) | `wordRangeAt` |
| `CaretMoveOptions` | `ownChapter?`, `pages?`, `goal?`, `locale?`, `wordStop?: 'end' \| 'start'` | `moveCaret` |
| `CaretNearOptions` | `ownChapter?`, `markdown?` | `caretNear` |
| `CaretScope` and `markdown?` | `ownChapter?`, `pages?`, `markdown?` | `caretLineRange` |

## Costs

Geometry queries inspect the laid-out VDT directly and never trigger relayout. Keep these performance characteristics in mind:

- **First caret query per document:** Calling `caretRect`, `caretAt`, `moveCaret`, `caretNear`, or `caretLineRange` for the first time on a `VDTDocument` builds an internal reading-order index of blocks and line runs. The index is cached on that document instance (and garbage-collected with it), so subsequent calls are fast. A fresh layout produces a new document object and builds a new index on first use.
- **Line segment placement:** Computed segment positions for a line are cached across repeated queries on the same line.
- **Intra-word letter measurement:** Individual character positions use canvas text measurement in the word's font, cached by font face and language—repeated words measure once. Make sure web fonts are loaded before your first query, just as before painting, so fallback metrics do not get cached.
- **`rangeRects`:** Scans every block in the document per call, regardless of range length. When rendering hundreds of search highlights, filter to visible pages or pass `pages: { from, to }` for stitched multi-chapter documents.
- **`wordRangeAt`:** Only segments a 256-character window on either side of `offset`, never the entire file.

All functions run in headless Node, Bun, and Deno as well. Where `OffscreenCanvas` is available (see [Server and pipelines](Integration-Server-and-Pipelines#node)), intra-word positions are measured with real glyphs; without one, segment width is distributed evenly across characters, placing carets close to—though not strictly flush with—proportional letter edges.

## The pieces underneath

`postext/geometry` exposes the primitives that power the built-in viewer and the Sandbox's canvas preview, giving you everything needed to render a custom caret or implement custom hit-testing.

### A caret the host paints

Three high-level helpers—also re-exported from the main `postext` entry—reproduce the viewer's exact caret behavior:

- `moveCaret(doc, markdown, from, move, options)`: computes where a keyboard action moves the caret `from` (`CaretPosition`), returning a `CaretMoved`. At document boundaries where no further movement is possible, it returns the current position unchanged.
- `caretNear(doc, pageIndex, x, y, options)`: resolves a click anywhere on the page to a valid caret position. Over text it matches `caretAt`; in margins, over figures or tables, or below the bottom of a column, it snaps to the closest point on the nearest line of that page. Returns `null` if the page holds no text from the chapter's own Markdown. Passing `markdown` ensures escaped characters and character references count as whole units.
- `caretLineRange(doc, at, options)`: returns the source range from the first to the last character of the caret's current line (or `null` if not on a line). Passing `markdown` adds a `text` property containing the stripped plain text of the line—ready to pass to a screen reader when the caret moves lines.

Here is a minimal custom canvas page with a click-to-place and arrow-navigable caret:

```js
import { buildDocument, renderPage, caretNear, caretRect, moveCaret } from 'postext';

const doc = buildDocument({ markdown }, config);
const page = doc.pages[0];
const scale = 2;
const image = renderPage(page, doc, { scale }); // render the page once
const canvas = document.querySelector('#page');
canvas.width = image.width;
canvas.height = image.height;
canvas.style.width = `${page.width}px`;
canvas.tabIndex = 0;

let caret = { offset: 0, affinity: 'downstream' };
let goal; // horizontal position preserved across consecutive up/down moves

function paint() {
  const ctx = canvas.getContext('2d');
  ctx.setTransform(1, 0, 0, 1, 0, 0);
  ctx.drawImage(image, 0, 0);
  const line = caretRect(doc, caret.offset, { affinity: caret.affinity });
  if (!line || line.pageIndex !== 0) return;
  ctx.setTransform(scale, 0, 0, scale, 0, 0);
  ctx.strokeStyle = '#1a1a1a';
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.moveTo(line.from.x, line.from.y);
  ctx.lineTo(line.to.x, line.to.y);
  ctx.stroke();
}

canvas.addEventListener('pointerdown', (e) => {
  const r = canvas.getBoundingClientRect();
  const x = (e.clientX - r.left) * (page.width / r.width);
  const y = (e.clientY - r.top) * (page.height / r.height);
  const hit = caretNear(doc, 0, x, y, { markdown });
  if (hit) caret = { offset: hit.offset, affinity: hit.affinity ?? 'downstream' };
  goal = undefined;
  paint();
});

const MOVES = { ArrowLeft: 'left', ArrowRight: 'right', ArrowUp: 'up', ArrowDown: 'down', Home: 'lineStart', End: 'lineEnd' };
canvas.addEventListener('keydown', (e) => {
  const move = MOVES[e.key];
  if (!move) return;
  e.preventDefault();
  const moved = moveCaret(doc, markdown, caret, move, { goal });
  caret = { offset: moved.offset, affinity: moved.affinity };
  goal = moved.goal; // populated after up, down, and lineEnd; undefined after other moves
  paint();
});

paint();
```

Always store a caret as `{ offset, affinity }`, never as pixel coordinates: after a relayout, `caretRect` immediately computes its new screen position. When edits occur, remap offsets using `mapOffset` (see [Anchors and edits](Integration-Anchors-and-Edits#writing-changes-applyedits)). The [two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md) Cookbook recipe uses this pattern to render a collaborator's cursor in a viewer overlay.

### Moving a caret: `moveCaret`

`moveCaret` navigates through the painted text rather than raw Markdown syntax. Stepping forward advances visually along the line (moving left inside a right-to-left run); vertical moves jump to the adjacent line at the saved `goal` position, continuing cleanly across columns, pages, and composed frames in reading order. Invisible syntax (`**`, link URLs) never traps the caret, and `moveCaret` preserves which side of a formatting marker you arrived from: stepping right through a bold word leaves the caret inside the bold markers, whereas stepping left from the following word places it outside.

| Move | Destination |
| --- | --- |
| `left`, `right`, `up`, `down` | Visual movement on the sheet: one character along the line or one line across it, automatically adapted to the page's writing mode. |
| `wordLeft`, `wordRight`, `wordUp`, `wordDown` | Visual word/paragraph movement: one word along the line, or to the start/end of the paragraph across lines. |
| `next`, `previous` | One character forward or backward in logical text order. |
| `nextWord`, `previousWord` | One word forward or backward in logical text order, crossing into the adjacent paragraph when needed. |
| `lineStart`, `lineEnd` | Start or end of the current wrapped line. |
| `lineBefore`, `lineAfter` | Previous or next line in logical text order, aiming for `goal`. |
| `blockStart`, `blockEnd` | Start or end of the current paragraph; if already there, jumps to the adjacent paragraph. |
| `textStart`, `textEnd` | Very first or very last caret stop in the document. |

- `goal`: distance in px from the start of the column. Pass the `goal` returned by the previous move back into consecutive `up` and `down` calls so the caret keeps its visual column across short lines and column breaks. After `lineEnd`, `goal` becomes `Infinity`, pinning subsequent vertical moves to line ends.
- `wordStop`: where forward word jumps land—`'end'` of the current word (default, macOS style) or `'start'` of the next word (Windows style).
- `locale`: BCP 47 language tag for word segmentation; defaults to the document's locale.
- See [the editing page](Integration-Editing-on-the-Page#the-caret-and-its-keys) for the viewer's default keyboard shortcuts (Option/Ctrl for words, Command or Home/End for line edges).

### The other pieces

| Export | What it does |
| --- | --- |
| `caretBlocks(doc)` | Returns all blocks a caret can walk in reading order: includes design-painted titles in their heading slots and individual text pieces composed by exercises; excludes headings hidden beneath opener bands and container frames wrapping other blocks. |
| `caretRuns(doc, block, line)` | Returns the caret-navigable runs of a line in logical order (`CaretRun`: `from`, `to` in block plain text, `reversed`, `marks` listing valid plain-text caret stops, `left`, `right`, `x(plain)`, plus `top` and `bottom` on drop-cap or script runs). Never empty. |
| `caretSpot(doc, offset, affinity?, scope?)`, `caretSpotNear(…)` | Resolves a Markdown offset to a structured `CaretSpot` (`blockIndex` in `caretBlocks`, `lineIndex`, `block`, `line`, `runs`, `run`, `plain`). `caretSpotNear` falls back to the nearer edge of the closest block. |
| `spotCaret(doc, spot)`, `spotOffset(block, plain, affinity, markdown?)` | Converts a `CaretSpot` to a sheet-space `CaretLine`, or converts a block plain-text index back to a Markdown offset respecting `affinity`. |
| `findCaretBlockIdx(doc, offset, pages?)`, `findCarriedCaretBlockIdx(doc, offset, chapter, pageIndex)` | Finds the index in `doc.blocks` owning a caret: between blocks (such as a blank line or unlaid-out text), picks the nearer block and breaks ties toward the earlier one so typing after a paragraph appends to it. Pass `pages` (`{ from, to }`, `to` excluded) to scope stitched books; `findCarriedCaretBlockIdx` locates a carried-story block on a specific page (returning -1 if absent). |
| `chipTextAt(block, offset)` | Returns the raw words of the chip enclosing `offset` along with a per-character Markdown offset map (`{ text, map }`), or `null`. Used by input surfaces so IMEs can target character ranges inside a chip. |
| `placeLineSegments(block, line, mirrored, fold?, lang?)`, `xInPlaced(p, within)`, `segmentInBlockLine(…)`, `segmentInResourceLines(…)` | Computes exact paint positions for every segment on a line (`PlacedSegment`: `seg`, `x`, `width`, `plainStart`, `plainLen`, `reversed`, plus optional `letters`, `printed`, `box`); resolves an intra-segment x coordinate; or hit-tests a segment by x in body lines, captions, or table cells. |
| `segmentPlainLength(seg, dropTrailingHyphen, dropLeadingHyphen?)`, `addsHyphen(line)`, `opensWithRepeatedHyphen(line, i)`, `foldRefRuns(segs)` | Counts how many plain-text characters a `VDTSegment` represents: cross-references and footnote calls count as 1 regardless of displayed text, while break-inserted hyphens, repeated compound hyphens, and Arabic kashida tatweels count as 0. `foldRefRuns` merges multi-run reference labels (such as small-caps prefixes) into one segment. |
| `segmentGraphemeStarts(seg)`, `xWithinSegment(seg, within, plainLen, rendered)`, `offsetWithinSegment(seg, dx, plainLen, rendered)`, `warichuOffset(seg, dx, dy)` | Intra-segment helpers: grapheme cluster start indices (`null` when every UTF-16 unit is a single untracked grapheme), offset-to-x and x-to-offset mapping by grapheme, and 2D hit-testing inside two-row warichu inline notes. |
| `sourceToPlainIndex(block, offset)`, `plainRangeInLine(block, line, from, to, mirrored?, lang?)`, `xForPlainInLine(…)` | Maps Markdown offsets to a block's rendered plain-text indices and computes the horizontal extents of a plain-text range on a line. |
| `caretXInLine(…)`, `caretPlaceInLine(…)`, `lineHang(…)`, `lineCaretEnd(line)`, `lineEndSpaceAdvance(…)`, `spaceWidth(font, fallback)` | Line-level caret metrics in block space: caret x and vertical bounds (`CaretPlace`: `x` plus `CaretBox` `top`/`bottom`, honoring superscripts and subscripts), hanging trailing spaces in editing layouts (`LineHang`: starting `x`, signed `step`, `count`), maximum valid plain offset on a line, signed advance of a line-end space, and width of a space in a CSS font string. |
| `sourceHitAt(doc, pageIndex, x, y)`, `pixelToSourceOffset(…)` | Resolves a flow-frame point to its offset, block ID, and optional chapter (`SourceHit`: `offset`, `blockId?`, `chapter?`). |
| `blockFrameMatrix(page, blockId)`, `intoBlockSpace`, `fromBlockSpace`, `blockPointShown` | Accept a page or any `ComposedPageLike` object. Return a composed frame's affine transform (`FrameAffine`, or `null` outside a frame), convert points into or out of frame coordinates, and check whether a frame point is visible (`false` past the clip boundary of an overflowing frame). |
| `toBalloonFrame`, `fromBalloonFrame`, `balloonTextAt`, `balloonTextNearest`, `balloonTextDistance`, `balloonTextRangeRects` | Comic-lettering geometry: convert to and from balloon space, hit-test or snap offsets inside balloons, and compute range boxes (`BalloonTextRect` in balloon space). Accept `BalloonTextOptions`: `measure` (`TextMeasure`: `(text, font) => number \| null`, defaulting to `measureIn(lang)`), `lang` (`documentShapingLanguage`), and `slop` (tolerance past line ends). |
| `bandTitleBlocks`, `bandCaretTitles`, `bandTitleOwner`, `mirrorsSource`, `bandLineBoxes`, `bandLineEnd`, `bandPrefixX`, `bandCharAtX`, `bandSourceToPlain`, `bandPlainToSource`, `isHiddenUnderBand` | Helpers for design-painted opener and heading titles: enumerate band texts on a page (`BandCaretTitle`), find the owning composed block, distinguish source-backed text from generated numbers, read line boxes (`BandLineBox`), and convert between source and plain indices. |
| `linkTargetAtPixel`, `findLinkLocation`, `refResourceIdAtPixel`, `pageTargetAtPixel`, `designImageFileIdAtPixel`, `findResourceLocation`, `resourceBlocksOnPage` | Non-text hit-testing: links (`LinkTarget` for resources, anchors, footnotes, pages, or URLs) and their destinations, cross-references, table-of-contents page numbers, decorative design images, and placed resource locations. |
| `documentShapingLanguage(doc)`, `measureInLanguage(lang, text, font)`, `isMirroredPage(doc, pageIndex)` | Returns the document's active shaping language, measures text in that language (`null` without a canvas), and checks whether a page uses right-to-left mirrored flow coordinates. |

These low-level helpers operate across three coordinate spaces:

1. **Sheet space** is the page exactly as painted.
2. **Flow space** rotates or mirrors the sheet so lines always run left to right and progress downward (convert with `pageToFlow` and `flowToPage` from `postext`; on standard upright LTR pages, sheet space and flow space are identical).
3. **Block space** is the local coordinate frame of a block inside a composed frame (`intoBlockSpace`).

Low-level hit-test helpers expect flow-space coordinates—with the exception of `designImageFileIdAtPixel`, which takes sheet coordinates directly. The six high-level calls at the top of this page handle all coordinate conversions for you automatically.

## In the Cookbook

- [Select on the page, read the Markdown range and text](https://postext.dev/en/cookbook/selection-as-markdown-range.md) and [Click on the page to find the source](https://postext.dev/en/cookbook/click-to-markdown-source.md): reading ranges and offsets from the viewer.
- [Highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md) and [Search results drawn on the pages](https://postext.dev/en/cookbook/search-results-on-pages.md): rendering many highlight boxes efficiently.
- [Your own canvas: renderPage, rangeRects and caretAt](https://postext.dev/en/cookbook/own-canvas-page-view.md): building a standalone canvas page view without `postext-viewer`.
- [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md): rendering a collaborator's caret with `caretRect`.
