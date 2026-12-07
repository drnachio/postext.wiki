# Integration: text on the page

> rangeRects, caretRect, caretAt, wordAt, blockAt and wordRangeAt: where a range of the Markdown is painted on the laid-out pages and which offset, word or block lies under a point, on justified, right-to-left, vertical and composed pages; the caret places of letters, chips, scripts and comic balloons; the types TextRange, TextRect, CaretLine, CaretHit and BlockHit; costs; and the pieces of postext/geometry a host uses to paint its own caret (moveCaret, caretNear, caretLineRange)

*Generated from [`docs/integration-geometry-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-geometry-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-geometry), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It shows how to find where some words of the text are drawn on a page, as boxes you can paint over. It also shows the other way round: which letter or word is under the point someone clicked. Both work on pages set right to left, in vertical columns and in turned frames. The numbers are positions in the Markdown text, so they match what the system stores. The last part shows how a program can draw and move its own text cursor on the pages.

**From a range of the Markdown to boxes on the page, and from a point on the page back to the Markdown.**

These calls read a laid-out document (a `VDTDocument` from `buildDocument`
or from the [layout worker](Integration-Loading-Books#layout-in-a-worker))
and place text with the same code the canvas, HTML and PDF renderers paint
it with: justified spaces, hyphens added at line ends, bidirectional lines,
right-to-left and vertical pages, drop caps, titles an opener band paints,
composed frames turned or scaled, comic balloons. They lay nothing out and
change nothing in the document.

Two units run through all of them:

- **Offsets** are UTF-16 indices into the chapter's Markdown file, front matter counted, as `sourceAt` and every `sourceStart` of the VDT count them. A range is `{ start, end }`, end excluded.
- **Coordinates** are page px on the sheet, from its top-left corner (the sheet includes the bleed when the page has cut lines). Multiply by the scale you painted the page at.

The six calls of this page are on the main entry (`import { rangeRects } from 'postext'`)
and on `postext/geometry`, which adds the
[pieces they are built from](#the-pieces-underneath).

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

A range gives one piece per run of a line painted side by side: a range that
breaks across two lines gives two pieces, across a page break two pieces on
two pages. On a line that mixes directions (an English name in an Arabic
sentence) the range shows as the pieces its characters are painted in, not
as one bar from its first character to its last. The pieces come in page
order and, within a page, in the order of the text. A reversed range is put
the right way round; an empty range gives no pieces.

Each piece has:

| Field | What it is |
| --- | --- |
| `pageIndex` | The page it is on. |
| `blockId` | The block it is in: a paragraph, a heading, a list item, a line of code, a balloon's id for comic lettering. A title an opener band paints gives the id of the block whose design draws it, or `band<n>` (n is the page index), which names no block of `doc.blocks`. |
| `rect` | Its axis-aligned bounds on the sheet: enough for a highlight on an upright page. |
| `quad` | Its four corners in the line's own order (top-left, top-right, bottom-right, bottom-left as the line runs). On a vertical page, in a turned frame or in a leaned balloon it is not a rectangle of the sheet: draw the polygon. |
| `baseline` | The baseline under the piece, from its start to its end in the line's frame. An underline follows it. |
| `upright` | Set (to `true`) when `rect` is the piece exactly. |
| `fontSize` | The text's em in px, for marks that set text of their own. |

To highlight a selection on a page painted with `renderPage`:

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

What gives pieces and what does not:

- Running text gives pieces: paragraphs, headings, list items, quotations, footnotes, code lines, the text inside a callout or an exercise. The box of a callout gives no piece of its own; the paragraphs in it give theirs.
- A range over front matter, over a resource's own text (a figure's caption, a table's cells) or over a chapter the document does not lay out gives no pieces. A range that covers a figure or a formula gives the pieces of the text around it.
- A heading an opener band paints keeps invisible lines under the band. Those are left out, and the band's title gives the pieces instead, at the characters the band paints.
- Comic lettering gives pieces in the balloon's own frame, turned and leaned with it.
- In the [editing layout](Integration-Editing-on-the-Page#what-is-typed-has-a-place-the-editing-layout), the spaces typed past the end of a line give a piece, and so does an empty line the range runs over (one space wide), as an editor shows a selected empty line.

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

`caretRect(doc, offset, options)` gives the line of a caret at a character
boundary, as a `CaretLine`: `from` is the top of the text line in its own
frame and `to` its foot. On a vertical page the caret lies across the
column; in a turned frame it is turned. It returns `null` when the pages
hold no text of the file the offset is in.

An offset where nothing is painted still gets a caret:

- An offset between two blocks (the blank line between two paragraphs) goes to the nearer block, the one before it on a tie.
- An offset inside the marks a box is written with (the line that opens an exercise or a callout, the arrow of a pair to join, the bar of a word bank) goes to the nearer end of the text before it or the text after it, inside the box. It never goes to text outside the box, however near that text is in the source.
- An offset in a heading an opener band paints goes to the band's title, at the character. The number and the label the design writes beside the title have no caret of their own.
- An offset in the script of a comic stands at the start edge of the character painted for it in a balloon. An offset of the script that paints no letter (a speaker's name, a `::panel` line) goes to the lettering of that comic nearest it, never to a paragraph beside the strip.

`options` takes the [chapter options](#chapters-and-books) and `affinity`.

### Affinity at a wrap

One offset can stand at two places. Where a line wraps at the offset, the
end of one line and the start of the next are the same offset; where the
direction of the text turns (the end of a left-to-right run, the start of
the right-to-left run after it), the two sides are painted apart. The
`affinity` says which side the caret stays with:

- `'upstream'`: with the character before the offset (the end of the line).
- `'downstream'`: with the character after it (the start of the next line).

Without `affinity`, `caretRect` answers the end of the line where a line
wraps at the offset, and the character after the offset where the direction
turns. Where a paragraph goes on in the next column or page, the offset
after the last character of the column stands at the end of that column's
last line. `caretAt` answers the side that was pressed, and `moveCaret` the
side a move came from, so a host that keeps the `affinity` of each caret
draws it where the person put it:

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
  // { start: 14, end: 78, pageIndex: 0, blockId: 'block-1' }: the paragraph's whole range
});
```

- `caretAt(doc, pageIndex, x, y, options)` gives the character boundary nearest the point, like a click in a text editor, as a `CaretHit`. It finds the nearest line of the block under the point, so a click in the gap between two lines still lands on one of them. In a margin it answers `null`; on a picture or a table it answers the offset of the directive that placed it, where no caret is drawn. `caretNear` gives a caret place for any point (see [below](#a-caret-the-host-paints)). On a composed page the frame painted on top wins. `affinity` is set on running text; it is absent for comic lettering and for a title a band paints.
- `wordAt(doc, pageIndex, x, y, markdown, options)` widens that offset to the word around it, with `Intl.Segmenter` in the document's language (`config.locale`, or `options.locale`), Chinese and Japanese words included. The word stays inside the block hit, and Markdown emphasis marks at its edges (`**`, `_`) are left out. It takes the Markdown, or a function `(chapter) => markdown` for text a story carried in from another chapter; it answers `null` between words or when the function gives `undefined`.
- `blockAt(doc, pageIndex, x, y, options)` gives the block and its whole source range, as a `BlockHit`: a paragraph to comment on as a whole. A paragraph split over pages answers with its whole range. A point on comic lettering gives an empty range at the offset.
- `wordRangeAt(markdown, offset, { locale, within })` does the word step on the Markdown alone, without a page. It answers the word that holds the offset or ends at it, else the one that starts at it, and `null` between words. `within` keeps the word inside a range (a block's).

A point on a drop cap lands before it, or after it on its right half. A
point on a mark hung past the end of a line (`cjk.hangingPunctuation`), which
stands outside its block's box, answers as a point on the line does: the
caret after the mark.

## Caret places

Every call of this page agrees on where a caret can stand. A host that draws
its own caret or selection gets the places the viewer uses. In postext 1.112.0:

- **Letters of a word.** Inside a word the caret stands at the edge of each letter, measured in the face, the size and the tracking the word is painted in, small capitals included. `caretAt` on the first half of a letter answers the offset before it, on its second half the one after. Kerning between two letters is taken off as the face sets it. Chinese and Japanese text, the labels of references and an environment without a canvas share a segment's width evenly over its characters.
- **Characters that print nothing.** A soft hyphen or a zero-width space takes no room: the offsets before it and after it stand at the same place. The hyphen a break adds at a line's end is no character of the source.
- **Chips.** A chip (`:chip[…]`) takes the caret among its letters, each at the edge where the page paints it, in the chip's face. `caretAt` on a letter answers the offset of that letter inside the brackets; the offsets before the chip and after it stand at the two sides of its box.
- **Words of a bank.** A word of an exercise's bank is a chip with no mark of its own around its letters: the place before its box is its first letter's, and the place after it its last letter's end. There is one stop at each edge, not two.
- **Exercises.** The text an exercise sets (its statement, its options, the two sides of a pair, the items to order or sort, the words of its bank) has a caret stop at every character, in the order the exercise prints them. What the layout writes (the number, the letters of the options, a blank) has none. What an exercise draws from its words (the grid of a crossword, an operation set in columns) is no place for a caret.
- **Scripts.** In a superscript or a subscript the caret takes the box of the script, so `caretRect` answers a line as tall as the script, at its height. Where a subscript is set under a superscript (`x~i~^2^`) the two begin at the same place along the line and each has its own stops; `caretAt` tells them apart by the height of the point.
- **Drop caps.** The caret beside a drop cap spans the initial.
- **Titles a design paints.** A title in an opener band, on a part's page or in a heading's own design takes the caret on its own line, at the character. In a script that joins its letters (Arabic, Syriac) each letter of such a title has a place of its own, measured in the form the letter takes inside its word.
- **Notes the layout writes.** The note of a printed link (`links.print: 'notes'`) and a citation set as a note take the source range of the paragraph that calls them, but their text is not in the source. A caret of that paragraph's text stays in the paragraph; the note answers only an offset no other text holds.
- **Comic balloons.** On a page that holds a comic strip, `caretAt` answers a balloon only for a point on the strip: the balloon under the point, or the lettering of the strip nearest it. Every other point of the page answers the text under it. `moveCaret` does not walk comic lettering.
- **Tables and ruby.** The cells of a table are not text of the chapter's Markdown and have no caret place. Ruby readings have none either.

The [editing page](Integration-Editing-on-the-Page#the-caret-and-its-keys)
shows how the viewer's caret uses these places.

## Chapters and books

A [book](Integration-Loading-Books#chapters-of-a-book) is laid out one
chapter at a time, and a page can carry text that a story brought in from
another chapter (`VDTBlock.sourceChapter`). The options say which Markdown
the offsets count in:

```js
rangeRects(doc, range, { chapter: 3, ownChapter: 2 });
caretAt(doc, page, x, y, { ownChapter: 2 }); // → { offset, chapter: 3, … } on carried text
```

- `ownChapter` is the position in the book of the chapter `doc` lays out. A `chapter` equal to it, or none, means the document's own file.
- `chapter` is the position of the chapter the offsets are in. Set it to reach carried text.
- `pages: { from, to }` limits the search to a run of pages, `to` excluded, for a document stitched from several chapters, where every chapter's offsets are present.

`caretAt`, `wordAt` and `blockAt` set `chapter` in their answer when the text
under the point belongs to another chapter; `affinity` is then absent.
Titles a band paints and comic lettering are read only for the document's
own file. `moveCaret` and `caretNear` pass over carried text.

## Writing modes and frames

Nothing changes in the calls. On a right-to-left page the quad runs from
right to left, so `quad[0]` is the right end of the piece. On a vertical
page (`layout.writingMode: 'vertical-rl'`) a piece is a column segment: its
quad runs top to bottom and its "top" is its right side, so an underline
along `quad[0]`–`quad[1]` is the sideline Chinese and Japanese use. In a
composed frame turned by 30° the quad is turned by 30°. A caret line lies
across the column on a vertical page and is turned with a turned frame.

Arrows follow the sheet in `moveCaret`: on a vertical page `up` and `down`
walk along the line and `left` and `right` change line; on a right-to-left
page `right` goes towards the start of the line.

## Types

All of these are exported from `postext` and from `postext/geometry`, except
`FramePoint`, which only `postext/geometry` exports.

| Type | Fields |
| --- | --- |
| `TextRange` | `start`, `end`: UTF-16 offsets of a chapter's Markdown, `end` excluded. |
| `FramePoint` | `x`, `y` in px. |
| `TextQuad` | Four `FramePoint`s: top-left, top-right, bottom-right, bottom-left of a piece as its line runs. |
| `TextRect` | `pageIndex`, `blockId`, `rect` (a `BoundingBox`: `x`, `y`, `width`, `height`), `quad`, `baseline` (two `FramePoint`s), `upright?`, `fontSize`. |
| `CaretLine` | `pageIndex`, `blockId`, `from`, `to`: the caret's line on the sheet, top of the text line to its foot. |
| `CaretAffinity` | `'upstream' \| 'downstream'`. |
| `CaretPosition` | `offset`, `affinity?`: a caret in the Markdown. |
| `CaretHit` | `offset`, `pageIndex`, `blockId`, `chapter?` (set only for carried text), `affinity?`. |
| `BlockHit` | `start`, `end`, `pageIndex`, `blockId`, `chapter?`. |
| `CaretMoved` | `offset`, `affinity`, `goal?`: where a move left the caret. |
| `CaretMove` | The name of a move (see [the table below](#moving-a-caret-movecaret)). |

The options types, and which call takes which:

| Type | Fields | Taken by |
| --- | --- | --- |
| `TextGeometryOptions` | `chapter?`, `ownChapter?`, `pages?: { from, to }` | `rangeRects` |
| `CaretRectOptions` | `TextGeometryOptions` and `affinity?` | `caretRect` |
| `{ ownChapter? }` | `ownChapter?` | `caretAt`, `blockAt`; `wordAt` adds `locale?` |
| `WordRangeOptions` | `locale?` (a BCP 47 tag), `within?` (a `TextRange`) | `wordRangeAt` |
| `CaretMoveOptions` | `ownChapter?`, `pages?`, `goal?`, `locale?`, `wordStop?: 'end' \| 'start'` | `moveCaret` |
| `CaretNearOptions` | `ownChapter?`, `markdown?` | `caretNear` |
| `CaretScope` and `markdown?` | `ownChapter?`, `pages?`, `markdown?` | `caretLineRange` |

## Costs

The calls read the document; they never lay it out again. What they cost:

- **The first caret call on a document** (`caretRect`, `caretAt`, `moveCaret`, `caretNear`, `caretLineRange`) builds an index of the text a caret walks: the blocks in reading order and the runs of each line. It is kept for that document object and released with it. Every later call on the same document reuses it. A new layout is a new document and builds its own index on its first call.
- **The placement of a line** (where each segment is painted) is kept for the line between the calls that ask for it.
- **Letters of a word** are measured with the canvas text measure, in the face the word is painted in. Each text measured is kept by face and language, so a book that sets the same words in the same faces measures each one once. Load the fonts before the first call, as before painting: a width measured in a fallback face is kept like any other.
- **`rangeRects`** reads every block of the document for each range, whatever the range's length. A host that draws hundreds of ranges at once (the hits of a search) draws those on the pages in view, and passes `pages` for a document stitched from several chapters.
- **`wordRangeAt`** segments 256 characters on each side of the offset, not the whole file.

In Node, Bun or Deno the calls run without a browser. The letters of a word
are measured where an `OffscreenCanvas` is present (see
[Server and pipelines](Integration-Server-and-Pipelines#node)); without one a
segment's width is shared evenly over its characters, so a caret inside a
word is close to its letter, not at its edge.

## The pieces underneath

`postext/geometry` exports what these calls are built from, for a host that
draws its own caret or hit-tests its own way. The viewer and the Sandbox's
canvas preview are built on them.

### A caret the host paints

Three calls give a caret that moves and lands like the viewer's. They are on
the main entry too.

- `moveCaret(doc, markdown, from, move, options)`: where a key takes the caret `from` (a `CaretPosition`). It answers a `CaretMoved`. A caret with nowhere to go (the start of the text) is answered where it stands.
- `caretNear(doc, pageIndex, x, y, options)`: the caret for a press anywhere on a page. On the text it is `caretAt`; off it (a margin, a picture, a table, under the last line of a column) it is the nearest place of the nearest line of that page. It answers `null` on a page without text of the document's own file. With `markdown`, an escape or a character reference before the caret counts whole in the offset.
- `caretLineRange(doc, at, options)`: the line the caret stands on, as a range from its first character to its last. With `markdown` it adds `text`, the line as it reads with its marks left out: what a screen reader is told when the caret changes line. `null` when the caret is on no line.

A page painted once, with a caret drawn over it, moved by a press and by the
arrow keys:

```js
import { buildDocument, renderPage, caretNear, caretRect, moveCaret } from 'postext';

const doc = buildDocument({ markdown }, config);
const page = doc.pages[0];
const scale = 2;
const image = renderPage(page, doc, { scale }); // painted once
const canvas = document.querySelector('#page');
canvas.width = image.width;
canvas.height = image.height;
canvas.style.width = `${page.width}px`;
canvas.tabIndex = 0;

let caret = { offset: 0, affinity: 'downstream' };
let goal; // the position across the line a run of up and down keeps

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
  goal = moved.goal; // set after up, down and lineEnd; absent after any other move
  paint();
});

paint();
```

The caret is kept as an offset and an affinity, never as a point: after a
new layout the same offset is drawn at its new place with `caretRect`. A
host that edits the text carries the offset through the edit with
`mapOffset` (see [Anchors and edits](Integration-Anchors-and-Edits#writing-changes-applyedits)).
The [two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md) recipe
draws a second writer's caret this way, in a layer of the viewer.

### Moving a caret: `moveCaret`

A caret moves through what is painted. The next character is the next one as
the line shows it (a right-to-left run walks leftwards). A line move goes to
the line above or below at the goal position, on into the next column, page
or frame in reading order. Markdown that paints nothing (`**`, a link's
address) is never a stop, and the side of a mark the caret came from is kept
in the offset answered: after a bold word the caret is inside the bold when
it walked through it, and outside when it came back from the text after it.

| Move | Goes to |
| --- | --- |
| `left`, `right`, `up`, `down` | As seen on the sheet: a character along the line or a line across it, whichever the page's writing mode makes of the arrow. |
| `wordLeft`, `wordRight`, `wordUp`, `wordDown` | As seen on the sheet: a word along the line; across it, the start or the end of the paragraph. |
| `next`, `previous` | A character in the order of the text. |
| `nextWord`, `previousWord` | A word in the order of the text, into the next paragraph when this one has no word left. |
| `lineStart`, `lineEnd` | The edges of the line as the page breaks it. |
| `lineBefore`, `lineAfter` | The line before or after in the order of the text, at the goal position. |
| `blockStart`, `blockEnd` | The start or the end of the paragraph; from there, the neighbour's. |
| `textStart`, `textEnd` | The first or the last place of the text on the pages. |

- `goal` is a position across the line in px from the start of its column. Hand back the `goal` the move before answered, so that a run of `up` and `down` keeps its position into the next column. After `lineEnd` it is `Infinity`, which keeps to the ends of the lines.
- `wordStop` says where a word move forwards stops: `'end'` of the word (the default, as macOS does) or `'start'` of the next one (as Windows does).
- `locale` is the language of the words; absent, the document's.
- The keys the viewer maps to these moves (Option or Ctrl for words, Command or Home and End for edges) are in the [editing page](Integration-Editing-on-the-Page#the-caret-and-its-keys).

### The other pieces

| Export | What it does |
| --- | --- |
| `caretBlocks(doc)` | The blocks whose text a caret walks, in reading order: titles a design paints in their heading's place, the pieces of a paragraph an exercise composes; not a heading hidden under a band, nor a box round other blocks. |
| `caretRuns(doc, block, line)` | The runs of a line a caret stands in, in the order of the text (`CaretRun`: `from`, `to` in the block's plain text, `reversed`, `marks` (the plain offsets a caret stops at), `left`, `right`, `x(plain)`, and `top`, `bottom` on a drop cap's or a script's run). Never empty. |
| `caretSpot(doc, offset, affinity?, scope?)`, `caretSpotNear(…)` | The place (`CaretSpot`: block, line, run, plain offset) an offset stands at; `caretSpotNear` falls back to the nearer edge of the nearest block. |
| `spotCaret(doc, spot)`, `spotOffset(block, plain, affinity, markdown?)` | A place as a `CaretLine` on the sheet; a place as a Markdown offset, by the side the caret stays with. |
| `chipTextAt(block, offset)` | The words of the chip an offset stands among, as written, with the Markdown offset of each character (`{ text, map }`), or `null`. What an input surface holds while a person writes among a chip's letters, so that an input method names a range of those words. |
| `placeLineSegments(block, line, mirrored, fold?, lang?)`, `xInPlaced(p, within)` | Each segment of a line where it is painted (`PlacedSegment`: `seg`, `x`, `width`, `plainStart`, `plainLen`, `reversed`, and `letters`, `printed`, `box` where they apply); the x of an offset in one. |
| `sourceToPlainIndex(block, offset)`, `plainRangeInLine(block, line, from, to, mirrored?, lang?)`, `xForPlainInLine(…)` | Markdown offsets against the block's painted (plain) text, and the x extents a plain range covers on a line. |
| `caretXInLine(…)`, `caretPlaceInLine(…)`, `lineHang(…)`, `lineCaretEnd(line)` | A caret's x and box on a line, the spaces that hang past a line's end in the editing layout, and the last plain offset a caret may stand at on a line. |
| `sourceHitAt(doc, pageIndex, x, y)`, `pixelToSourceOffset(…)` | The offset, block and chapter under a point given in the page's flow frame (`SourceHit`: `offset`, `blockId?`, `chapter?`). |
| `blockFrameMatrix(page, blockId)`, `intoBlockSpace`, `fromBlockSpace`, `blockPointShown` | A composed frame's matrix (`FrameAffine`, null for a block in no frame), points into and out of it, and whether a point of the frame is painted (false past the foot of an overflowing frame). |
| `toBalloonFrame`, `fromBalloonFrame`, `balloonTextAt`, `balloonTextNearest`, `balloonTextDistance`, `balloonTextRangeRects` | Comic lettering: a balloon's own frame, the offset under or nearest a point, and the rectangles a range covers in its words. |
| `bandTitleBlocks`, `bandCaretTitles`, `bandLineBoxes`, `bandPrefixX`, `bandCharAtX`, `bandSourceToPlain`, `bandPlainToSource`, `isHiddenUnderBand` | Titles a design paints: which band texts a page holds, their line boxes, and offsets against their characters. |
| `linkTargetAtPixel`, `findLinkLocation`, `refResourceIdAtPixel`, `pageTargetAtPixel`, `designImageFileIdAtPixel`, `findResourceLocation`, `resourceBlocksOnPage` | What else a point may hit: a link (`LinkTarget`: a resource, an anchor, a footnote, a page or a URL) and where it lands, a reference, a contents row's page, a design picture, where a resource was placed. |
| `documentShapingLanguage(doc)`, `measureInLanguage(lang, text, font)`, `isMirroredPage(doc, pageIndex)` | The language the document's text is measured in, a measure in that language (`null` without a canvas), and whether a page is set right to left in a mirrored frame. |

These pieces work in three spaces. The sheet is the page as painted. The
flow frame is the sheet turned so that lines run left to right and follow
each other downwards (`pageToFlow` and `flowToPage` of `postext` convert;
on an upright left-to-right page the two are the same). A block in a
composed frame has its own space inside the flow (`intoBlockSpace`). The
hit tests take flow-frame points, except `designImageFileIdAtPixel`, which
takes a point on the sheet. The six calls at the top of this page do these
conversions for you.

## In the Cookbook

- [Select on the page, read the Markdown range and text](https://postext.dev/en/cookbook/selection-as-markdown-range.md) and [Click on the page to find the source](https://postext.dev/en/cookbook/click-to-markdown-source.md): ranges and offsets from the viewer.
- [Highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md) and [Search results drawn on the pages](https://postext.dev/en/cookbook/search-results-on-pages.md): many ranges drawn at once.
- [Your own canvas: renderPage, rangeRects and caretAt](https://postext.dev/en/cookbook/own-canvas-page-view.md): a page view without the viewer.
- [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md): a second caret drawn by the host with `caretRect`.
