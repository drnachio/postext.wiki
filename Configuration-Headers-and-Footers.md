# Configuration: headers and footers

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-headers-footers-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-headers-footers-en.mdx) (updated 2026-12-11). Read it on [postext.dev](https://postext.dev/en/docs/configuration-headers-footers), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Headers & footers

The `header` and `footer` properties control the running furniture at the top and bottom of every page. Both render **inside your existing page margins** — they never claim extra vertical space and never shrink the main text block.

> **Figure: Header and footer zones on even and odd pages**
> Even pages typically show the folio on the left and the book title; odd pages show the chapter and the outer-edge folio.
>
> *Headers and footers adapt automatically to even pages, odd pages, and chapter openings.*

**Container frame.** When an element anchors to `'container'`, it sits inside the margin band spanning the content-area width:
- The **header container** stretches from the **trim top** down to the top edge of the body.
- The **footer container** stretches from the bottom edge of the body down to the **trim bottom**.

That means `top-*` header anchors and `bottom-*` footer anchors measure from the trim edge, whereas `bottom-*` header anchors and `top-*` footer anchors measure from the body edge. Neither container includes bleed or crop-mark space, so running heads stay in the exact same position on the trimmed sheet whether `page.cutLines` is enabled or not. To extend into the outer margins or across the trim edge, anchor to `'page'` (the trim box) or `'bleed'` instead.

Every header and footer slot uses Postext's unified **design slot** model: each element defines a `placement` with an `anchor` (relative to a frame or to another element via `#id`), an optional `offset`, and an optional `size`. Legacy flat fields (`align`, `marginFromBody`, `marginFromEdge`, and `width: 'full'`) are still accepted and automatically migrated into `placement`.

A slot accepts five element kinds — **text**, **rule**, **box**, **image**, and **path** (composed-page decorations also support **connectors**; see [Configuration › Composed pages](Configuration-Composed-Pages#connectors)). Array order determines paint order (first item paints at the bottom, last item on top), independent of anchoring: an element can anchor to one declared *later* in the array (`anchor.to: '#ttl'`), letting a background box paint behind a title while staying sized and aligned to it.

**Built-in defaults.** Leaving `header` or `footer` `undefined` gives you sensible book typography out of the box:

- **Default header:** `{title}` flush right on odd pages, `{chapterTitle}` flush left on even pages, and a full-width rule — all set in the palette's main color, Open Sans 8 pt / 600, `marginFromBody` `16pt` (text) and `13pt` (rule).
- **Default footer:** `{pageNumber}` centered on every page in the palette's main color, Open Sans 8 pt / 600, `marginFromBody` `16pt`.

To disable the defaults completely, pass an explicit empty array: `header: { elements: [] }` or `footer: { elements: [] }`. Only `undefined` activates the built-in defaults.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `elements` | `HeaderFooterElement[]` | built-in defaults when `undefined`; `[]` disables | Ordered array of text, rule, box, image, and path elements painted back to front. |

### Text elements

Text elements render a template string with live placeholder substitution (`{name}`). Double braces (`{{` and `}}`) output literal braces.

The default values in the table below apply to text elements you create yourself. The built-in header and footer described above are pre-styled presets (Open Sans 8 pt / 600 in the palette's main color) rather than these raw element defaults.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `'text'` | — | Element discriminator. |
| `id` | `string` | — | Unique identifier within the slot so sibling elements can anchor to it via `anchor.to: '#id'`. Auto-assigned in the Sandbox. |
| `content` | `string` | `''` | Template string supporting all placeholders listed below, plus `{attr.<key>}` for custom attributes written on the active chapter's H1 line (`# Title {author="I. Zango"}`); missing attributes silently resolve to an empty string. A newline — or literal `\n` inside the template or an attribute value — always forces a line break regardless of `overflow`. Text substituted from document content (a heading title or front-matter field) prints literally, breaking only on genuine line breaks such as a title break. |
| `align` | `'left' \| 'center' \| 'right' \| 'justify' \| 'start' \| 'end'` | `'center'` | Horizontal alignment inside the element's box. `'justify'` expands word spaces on every wrapped line except the last line of each paragraph (including lines alongside a drop cap); with `hyphenate` enabled, overflowing words are also hyphenated to fill the measure. Paragraph-final lines, single-word lines, and unwrapped text remain flush left, and consecutive blank lines separate paragraphs. Canvas and PDF position each word directly, while HTML adjusts `word-spacing`. `'start'` and `'end'` follow the text's `direction` (right and left in RTL). `'left'` and `'right'` refer to the box's physical sides — except inside flow-mirrored slots on an RTL page (such as opener bands and heading designs), where they behave as start and end just like body text. |
| `direction` | `'ltr' \| 'rtl' \| 'auto'` | the document's | Base text direction, governing neutral character placement, run ordering, and the meaning of `'start'` and `'end'`. `'auto'` inspects the first strong directional letter in the resolved text and falls back to the document's [`direction`](Configuration-Hyphenation-and-Language#text-direction). Arabic and Hebrew runs always flow right to left regardless of base direction. Any element containing Arabic letters disables `letterSpacing` across the entire element and never splits words during wrapping or truncation; an oversized word overflows and triggers an `unbreakableWordOverflow` warning. |
| `parity` | `'all' \| 'odd' \| 'even'` | `'all'` | Restricts visibility by page-number parity (page 1 is odd). |
| `pages` | `'all' \| 'body' \| 'opener' \| 'part' \| 'blank' \| 'comic' \| 'composed' \| 'plate'` | `'all'` | Restricts visibility by page *role*, combined with `parity`. After layout, each page is classified as `'blank'` (parity/separator padding or empty), `'part'` (part divider), `'opener'` (first block is a page-spanning or break-before heading, i.e., a chapter opening), `'comic'` (a `:::page` comic page), `'composed'` (a composed page, or its template's custom `role`), or `'body'` (all other pages). For example, `pages: 'body'` suppresses running heads on chapter openers, while `pages: 'opener'` places a special footer only there. Full-page trim/bleed plates (`placement.plate: 'trim' \| 'bleed'`) are classified as `'plate'` and draw only elements whose `pages` explicitly includes `'plate'` (ignoring `'all'`). |
| `when`, `unless` | `string` | — | For running heads and composed-page template decorations: show the element only when the composed page's fence sets the named attribute (`when`), or hide it when set (`unless`). Supported on every element kind. See [Drawn when the page says](Configuration-Composed-Pages#drawn-when-the-page-says). Since postext 1.50. |
| `fontFamily` | `string` | `'EB Garamond'` | Font family name. |
| `figureStyle` | `FigureStyle` | the font's own | Numeral style for the element — for instance, `'oldstyle'` folios to match old-style body text. Because design elements choose their own family, body-text figure settings are not inherited. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `fontSize` | `Dimension` | `8 pt` | Font size. |
| `fontWeight` | `number` | `400` | Font weight (100–900). |
| `italic` | `boolean` | `false` | Renders the text in italic when `true`. |
| `color` | `ColorValue` | `#000000` | Text color. |
| `overflow` | `'wrap' \| 'ellipsis-start' \| 'ellipsis-middle' \| 'ellipsis-end' \| 'clip'` | `'wrap'` in heading, part, and box designs; `'ellipsis-end'` elsewhere | Controls what happens when text exceeds the available width: `'wrap'` flows onto multiple lines; the ellipsis modes truncate each line with `…` at the start, middle, or end; `'clip'` crops cleanly at the box boundary with no ellipsis. Explicit line breaks in content always apply first, and ellipsis/clip modes operate on each line independently. Slot defaults match typical usage: heading designs (`advancedDesign.slot`), part pages (`parts.design`, `parts.versoDesign`), and [box designs](Configuration-Callout-Boxes#box-designs) (`calloutStyles[].design`) default to `'wrap'`, while running heads, folios, and fixed-height TOC part rows (`toc.parts.design`) default to `'ellipsis-end'`. Any ellipsized or visibly clipped line emits a `designTextTruncated` warning (once per element and page, or once per element and chapter for headers/footers). Configs saved before postext 1.24 (`configVersion` 9 or older) default to `'ellipsis-end'` everywhere to preserve pagination. Elements with a `dropCap` always wrap (though `'clip'` still clips against a fixed height). Both `'ellipsis-end'` and `'ellipsis-start'` cut cleanly at word boundaries — *The history of…* rather than *The history of th…* — stripping trailing spaces and joining punctuation (commas, colons, dashes, slashes, opening brackets). A word is cut mid-word only when breaking at a word boundary would preserve less than half the available measure (e.g., a single long word or URL: *http://exampl…*, not *http…*). No-break spaces and no-break hyphens (U+2011, as in *MS‑DOS*) never split; `'ellipsis-middle'` cuts anywhere while trimming adjacent spaces. (Through postext 1.4, all modes cut strictly at the last fitting character, spaces included.) |
| `verticalAlign` | `'top' \| 'middle' \| 'bottom'` | `'middle'` | Vertical positioning when the box is taller than its text (via fixed `placement.size.height` or a stretched anchor). When text is taller than a fixed box — such as an oversized display numeral or tight `lineHeight` — overflow extends outward from the aligned edge just like CSS flex alignment: `'bottom'` pins the last line to the bottom and overflows upward, `'middle'` overflows symmetrically, and `'top'` overflows downward. A `dropCap` moves with its text lines. (Through postext 1.4, overflowing lines and drop caps always pinned to the top.) |
| `lineHeight` | `number \| Dimension` | `1.2` | Line spacing. Accepts either a unitless multiple of `fontSize` or a `Dimension`: `em` / `rem` acts as the same multiple, while absolute lengths (`pt`, `mm`, `px`…) fix the baseline-to-baseline distance — e.g. `{ value: 15.5, unit: 'pt' }` sets 15.5 pt leading regardless of font size. Zero, negative, or malformed values fall back to the default. (Through postext 1.4, passing a `Dimension` made design height unmeasurable, causing openers to reserve zero height and overlap the body.) |
| `letterSpacing` | `Dimension` | `0` | Tracking: extra horizontal advance added after every character, spaces included, matching CSS `letter-spacing`. Measured box widths adjust accordingly so auto-width elements stay snug, and OpenType ligatures are preserved across canvas, HTML, EPUB, and PDF (through postext 1.27, canvas and HTML dropped ligatures in tracked text, causing width drift). Hebrew runs track like Latin; only elements containing Arabic letters ignore tracking. Trailing tracking after the final character on a line is excluded from alignment and auto-width sizing, so centered titles sit optically centered and right-aligned or justified lines kiss the right edge cleanly (through postext 1.4, trailing tracking shifted alignment and right-anchored siblings). Negative values tighten display type — e.g. `{ value: -0.3, unit: 'pt' }` on a 36 pt title — consistently across canvas, HTML, and PDF (through postext 1.4, negative values were silently clamped to `0`). |
| `textTransform` | `'none' \| 'uppercase'` | `'none'` | Transforms letter casing on the resolved text, placeholders included (handy for all-caps running heads or TOC part titles). |
| `box` | `ElementBoxStyle` | — | Optional background fill and border drawn directly behind the text: supports `backgroundColor`, `borderColor`, `borderWidth`, `borderRadius`, and per-side `padding` that expands the box around the text (see [Box elements](#box-elements)). |
| `dropCap` | `{ lines, fontFamily, fontWeight, fontSize, color, gap }` | — | Sets the opening letter large beside the first `lines` lines (default `2`) with its own typeface, weight, color, and `gap`. The drop cap sits on the baseline of its last spanned line; when `fontSize` is omitted, Postext computes a size that aligns its top with the first line's capitals (body size plus `lines` − 1 leadings, assuming a 0.72 cap-height ratio — set an explicit `fontSize` for faces with unusually tall or short capitals). A drop cap always wraps regardless of `overflow` (though `'clip'` still clips at a fixed box height), and palette-linked colors follow part and section palettes. Inside heading designs, a drop cap's descender area below its baseline does not inflate reserved height, so give descending letters like Q or J extra heading `marginBottom` if needed. (Through postext 1.4, the default size spanned full line boxes and rose above the first line, non-`'wrap'` overflow dropped the cap silently, part/section palettes did not recolor it, and deep caps could push body text down a grid line; legacy bundles pin the 1.4 size as an explicit `fontSize` — see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier).) For drop caps inside body paragraphs, use paragraph and heading styles instead (see [Drop caps](Configuration-Text#drop-caps)), which measure exact font cap heights. |
| `paragraphIndent` | `Dimension` | `0` | First-line indent applied to every paragraph after the first. Newlines — or literal `\n` inside attribute values — separate paragraphs (consecutive newlines count as one). |
| `hyphenate` | `boolean` | `false` | When `true` on wrapping text (`overflow: 'wrap'` or a `dropCap`), splits words that still overflow a line at syllable boundaries using the document's active hyphenation locale, inserting a soft hyphen. With `align: 'justify'`, also hyphenates words to tighten loose lines. |
| `inlineMarks` | `boolean` | `false` | Parses resolved text (including placeholder values) for inline Markdown: `**bold**`, `*italic*`, `^superscript^`, and `~subscript~`. When `false`, syntax markers print literally. Since postext 1.19, enabling this in a heading design lets `{titleText}` preserve the heading's own emphasis and sub/superscripts (such as `*Pneumocystis*` or `CO~2~`) while safely escaping other literal characters. See [Inline marks and outlines](#inline-marks-and-outlines). |
| `stroke` | `{ width, color?, hollow? }` | — | Draws a stroke around each glyph: `width` (a `Dimension` centered on glyph edges), `color` (defaults to the text color; drop caps inherit their own color), and `hollow` (`true` paints only the outline with no fill). See [Inline marks and outlines](#inline-marks-and-outlines). |
| `dotted` | `{ spacing?, size? }` | — | Renders letters as traceable rows of dots along the centerline of each stroke (ideal for handwriting workbooks): `spacing` between dots (default `0.1em`) and dot `size` (default `0.05em`), both relative to font size. Does not alter layout; unsupported on vertical text. See [Inline marks and outlines](#inline-marks-and-outlines). |
| `repeat` | `{ gap?, count? }` | — | Repeats a single-line text horizontally across the available width, separated by `gap` (default `1em`), up to `count` copies or as many whole copies as fit — useful for handwriting practice rows. All copies align as a single line starting from the text direction's start edge. Wrapping text, vertical text, and drop caps render once. |
| `writingMode` | `'horizontal-tb' \| 'vertical-rl'` | `'horizontal-tb'` | `'vertical-rl'` sets text top-to-bottom with columns advancing right-to-left and upright CJK characters — ideal for fore-edge running heads or vertical titles beside horizontal chapters. See [Vertical text elements](#vertical-text-elements). |
| `reserve` | `boolean` | `true` | Heading and box designs only: controls whether this element contributes to the vertical height reserved in the text flow (or in a box design's `calloutStyles[].design` band). Set `false` for decorative elements meant to sit behind or outside the flow (a corner seal, frame, or margin band). See [Reserved height](Configuration-Headings#reserved-height). Ignored in headers, footers, and part pages. |
| `marginFromBody` | `Dimension` | `6 pt` | Legacy flat field: distance from the element's body-facing edge to the body edge, independent of other elements. Automatically migrated to `placement.offset.y`. |
| `marginFromEdge` | `Dimension` | `0 pt` | Legacy flat field: horizontal inset from the aligned content edge when `align` is `'left'` or `'right'`. Automatically migrated to `placement.offset.x`. |
| `placement` | `ElementPlacement` | derived from `align` + `marginFromBody` + `marginFromEdge` | Unified placement configuration (see below). Takes precedence over legacy flat fields whenever set. |

Available placeholders:

- `{pageNumber}` — 1-based page number of the current page.
- `{totalPages}` — total pages in the current document. When a book is built chapter by chapter (as in the Sandbox or `buildBundle`), each chapter is its own document, so this reflects that chapter's page count.
- `{bookTotalPages}` — total physical pages across the entire book, blank pages included. Equals `{totalPages}` for a standalone document. See [Book page count](#book-page-count) below.
- `{title}`, `{subtitle}`, `{author}`, `{publishDate}` — values read from `content.metadata`. Missing or empty fields resolve to an empty string (and surface a warning in the Sandbox).
- `{chapterTitle}` — title of the most recent H1 on or before the current page. H1s whose [heading style](Configuration-Styles#heading-styles) sets `runningChapter: false` (such as a full-page plate or map) are skipped.
- `{chapterNumber}` — number of that active chapter: its formatted H1 number when the level or heading style defines a `numberingTemplate`, otherwise its ordinal (`1`, `2`…), or empty for unnumbered chapters.
- `{chapterTitleAtTop}`, `{chapterNumberAtTop}` — title and number of the chapter active at the very top of the page, which differs from `{chapterTitle}` and `{chapterNumber}` when a new chapter begins partway down a page. See [Chapter at the top of the page](#chapter-at-the-top-of-the-page) below.
- `{partTitle}`, `{partNumber}` — title and number of the active part (the most recent `:::part` page on or before the current page; parity blank pages immediately preceding a part divider already belong to that part). Empty before the first part.
- `{firstMark.<key>}`, `{lastMark.<key>}` — first and last guide word on the page, drawn from heading levels (`h1`–`h6`) or bold headwords in a paragraph style. See [Guide words](#guide-words-first-and-last-mark) below.

#### Book page count

`{bookTotalPages}` prints the total physical page count across the entire publication — the second number in "page 12 of 348" — counting blank pages just like `{totalPages}`, summed over every chapter:

- **Standalone document** (`buildDocument` without `continuation`): the single document is the entire book, so `{bookTotalPages}` equals `{totalPages}`.
- **`buildBundle`**: lays out all chapters once, totals their page counts, and runs a quick second pass with the final total so every chapter displays the exact same count. Because the total never alters page breaks, one extra pass settles it — and configs that don't use `{bookTotalPages}` pay zero overhead.
- **Sandbox**: passes the book total to every chapter once all chapters have been paginated (until then, each chapter shows the running count up to its own end). Whole-book PDF export detects any chapter whose count changed and re-runs it automatically with the final total.
- **Custom chapter hosts**: pass the final total as `continuation.bookPageCount` on every chapter (including chapter 1). Without it, `{bookTotalPages}` falls back to `continuation.pageIndexOffset` plus the current chapter's pages, which is accurate only for the final chapter.

```ts
footer: {
  elements: [{
    kind: 'text', id: 'folio', content: '{pageNumber} / {bookTotalPages}',
    fontSize: { value: 8, unit: 'pt' },
    placement: { anchor: { to: 'container', edge: 'top' }, size: { width: 'auto', height: 'auto' } },
  }],
}
```

Use `configUsesPlaceholder(config, 'bookTotalPages')` to check whether your configuration actually references the total before doing an extra counting pass.

#### Guide words: first and last mark

Dictionaries print the first and last headword of each page in the running head ("Aback – Anchor"), and reference works often print the first and last section on the spread. `{firstMark.<key>}` and `{lastMark.<key>}` generate those guide words automatically. The `<key>` specifies what creates a mark:

- **`h1`–`h6`**: any heading at that level, using its title text without the heading number.
- **A paragraph style ID** (such as `entry`): any paragraph inside a `:::paragraphs{style="entry"}` container. Postext extracts the paragraph's opening bold run as the headword and strips trailing punctuation (`**Aback.** Said of…` records `Aback`); paragraphs that do not begin with bold text emit no mark.

`{firstMark.<key>}` returns the first mark that *starts* on the page, and `{lastMark.<key>}` returns the last. If an entry spans across an entire page without any new mark starting there, both placeholders repeat the active mark carried forward from earlier pages. Pages before the first mark print nothing (and in chapter-by-chapter builds, marks reset at each chapter boundary). A heading or entry split across a page break marks only the page where it begins. Keys accept letters, digits, `_`, and `-` starting with a letter or `_`; unrecognized keys print nothing.

```md
:::paragraphs{style="entry"}
**Aback.** Said of the sails when pressed back against the mast.

**Abaft.** Towards the stern, or behind a given point.
:::
```

```ts
header: {
  elements: [{
    kind: 'text', id: 'guide', content: '{firstMark.entry} – {lastMark.entry}',
    fontSize: { value: 8, unit: 'pt' },
    placement: { anchor: { to: 'container', edge: 'bottom' }, size: { width: 'auto', height: 'auto' } },
  }],
}
```

Guide words belong strictly to running heads: they resolve in header and footer slots (including per-heading-style `header` and `footer` overrides), print nothing inside heading, part, or TOC designs, and trigger unknown-placeholder warnings in the Checks panel if used in heading or part designs. To place the first headword on versos and the last on rectos, pair two elements with `parity: 'even'` and `parity: 'odd'`. An H1 whose heading style sets `runningChapter: false` does not emit an `h1` mark.

#### Chapter at the top of the page

`{chapterTitle}` and `{chapterNumber}` always report the *most recent* chapter started on or before the current page. In books with run-on chapters — where a new chapter starts partway down a page rather than on a fresh leaf — that puts the *new* chapter's title in the running head above text still finishing the *previous* chapter.

`{chapterTitleAtTop}` and `{chapterNumberAtTop}` solve this by reporting whichever chapter is active at the top of the page, following classic novel and reference-book convention:

- If a page begins directly with a chapter's H1, it reports that new chapter.
- On any other page, it reports the chapter continuing from the previous page — even if a new chapter starts lower down.
- Blank pages follow [Blank-page ownership](Configuration-Headings#blank-page-ownership): parity blanks belong to the following page (keeping the outgoing chapter if that next page opens with a chapter's tail rather than a new H1), while `always-*` separator blanks belong to the preceding page.
- H1s with `runningChapter: false` are skipped.

```ts
header: {
  elements: [{
    kind: 'text', id: 'chapter', content: '{chapterTitleAtTop}', parity: 'odd', pages: 'body',
    fontSize: { value: 8, unit: 'pt' },
    placement: { anchor: { to: 'container', edge: 'bottom-right' }, size: { width: 'auto', height: 'auto' } },
  }],
}
```

Like guide words, these placeholders resolve only in header and footer slots and print nothing in heading, part, or TOC designs. `{attr.<key>}` always reads attributes from the last chapter started on or before the page.

#### Edge-implied alignment

When a text element anchors to another element by `#id`, the chosen anchor edge implies a natural default alignment for wrapped lines:

- `right-of` and `align-left` imply `align: 'left'`, so wrapped lines expand rightward away from the anchor.
- `left-of` and `align-right` imply `align: 'right'`, keeping wrapped lines tucked snugly against the anchor target.

The Sandbox heading editor applies these implied alignments automatically whenever you change an anchor's edge or target, ensuring multi-line titles stay cleanly aligned to related elements (for example, lining up the "P" of a wrapped "Postext" directly under the "I" of "Introduction").

#### Inline marks and outlines

By default, a text element renders its resolved string in a single uniform style, printing characters like `**` or `^` literally. Setting `inlineMarks: true` enables inline Markdown parsing — matching body-text rules (see **Document format → Inline formatting**):

- `**bold**` (or `__bold__`) switches to weight 700 (or keeps the element's `fontWeight` if already heavier); `*italic*` (or `_italic_`) toggles italic slant (setting emphasized words upright inside an italic element); `***both***` applies both.
- `^superscript^` and `~subscript~` scale to 58% of `fontSize`, raised by 0.33× and lowered by 0.15× respectively; adjacent sub/superscripts (`T~0~^2^`) stack cleanly just as in body text.
- Backslash escapes (`\*`, `\_`, `\^`, `\~`) print literal characters; links retain their display text and inline code backticks are stripped.

Inline marks run *after* placeholder substitution, so dynamic values — such as an author byline in a chapter attribute — can carry superscript affiliations cleanly. Wrapping, justification, ellipsis truncation, `dropCap`, and `paragraphIndent` all work seamlessly across formatted runs while preserving the element's text color.

```json
{ "kind": "text", "id": "authors", "content": "{attr.authors}", "inlineMarks": true, "overflow": "wrap",
  "fontSize": { "value": 11, "unit": "pt" },
  "placement": { "anchor": { "to": "#title", "edge": "below" }, "offset": { "y": { "value": 6, "unit": "pt" } } } }
```

```md
# Snow cover and river flow {authors="Ana Ruiz^1^, Luis Gil^2^ and Marta Sanz^1,3^"}
```

**Outlines (`stroke`).** Draws a stroke centered along glyph edges (`width` splits half inside, half outside without altering measured text width). `color` defaults to the text color, and `hollow: true` omits the interior fill for outlined display numerals or titles floating over photography. Outlines render identically over the fill on canvas, in HTML (`-webkit-text-stroke`), and in PDF (text render mode 2, or mode 1 when hollow).

```json
{ "kind": "text", "id": "year", "content": "1863", "fontFamily": "Bitter", "fontSize": { "value": 120, "unit": "pt" }, "fontWeight": 700,
  "color": { "hex": "#1d3557", "model": "hex" },
  "stroke": { "width": { "value": 1.5, "unit": "pt" }, "hollow": true },
  "placement": { "anchor": { "to": "page", "edge": "bottom-right" }, "offset": { "x": { "value": -15, "unit": "mm" }, "y": { "value": -20, "unit": "mm" } } } }
```

**Traceable dots (`dotted`).** Converts letters into evenly spaced rows of dots running along the centerline of each stroke — built for handwriting workbooks. Layout metrics stay identical to filled text; the browser rasterizes the glyphs onto a small offscreen canvas and places dots `spacing` apart along stroke centers, preserving cursive joins and Arabic contextual forms while rendering tiny diacritics (an `i` dot, accent, or vowel sign) as single dots. Any weight works, though the lightest available weight produces the cleanest dot rows. Dots inherit the text color and replace both fill and `stroke`, rendering identically on canvas, in HTML (an SVG overlay above transparent selectable text), and in PDF (where invisible text in render mode 3 sits underneath so the document remains searchable, copyable, and tagged).

**Repeating practice lines (`repeat`).** Repeats a single-line string across the element's width until filled. Paired with `content: "{boxText}"` and `width: "fill"` inside a box style, it generates a full row of dotted practice copies from whatever word the author writes in Markdown — edit the word once, and every copy updates automatically.

```json
{ "kind": "text", "id": "copies", "content": "{boxText}", "fontFamily": "Playwrite ES", "fontWeight": 100,
  "fontSize": { "value": 20, "unit": "pt" }, "color": { "hex": "#4d5b76", "model": "hex" },
  "dotted": { "size": { "value": 0.06, "unit": "em" } },
  "repeat": { "gap": { "value": 8, "unit": "mm" } },
  "placement": { "anchor": { "to": "container", "edge": "top-left" }, "size": { "width": "fill" } } }
```

For PDF export, make sure your font provider supplies bold and italic faces for any family using `inlineMarks`, as each weight and slant embeds its matching font file.

#### Text defaults and anchoring traps

Hand-authored text elements start from defaults that can occasionally catch you off guard:

- **`overflow` depends on the slot.** Heading designs, part pages, and box designs wrap long titles by default; running heads, folios, and TOC part rows truncate to one line with `…`. Explicitly set `overflow: 'wrap'` on multi-line headers (such as an address or byline), and watch for `designTextTruncated` warnings. Explicit newlines (or `\n` in templates/attributes) always start a new line first, with ellipsis truncation applied per line.
- **`align` defaults to `'center'` and `verticalAlign` to `'middle'`.** An auto-width box shrink-wraps its widest line, centering shorter lines relative to it — set `align: 'left'` for a flush-left stack (elements anchored to another `#id` infer edge alignment automatically; see above).
- **Base styling is independent of body text.** Unless overridden, every new text element starts in EB Garamond, 8 pt, black, `lineHeight: 1.2` (either a unitless multiplier or a `Dimension`).

**Watch out for auto-width clamping.** When `placement.size.width` is omitted or `'auto'`, Postext sizes the box to fit its text — clamped to the available room between its anchor point (including `offset`) and the container edge it grows toward (or twice the distance to the nearer edge for centered `top` / `bottom` anchors). Moving *away* from the growth edge costs nothing (for instance, a `top-left` running head with a negative `x` offset hanging into the left margin loses no width because it grows rightward). Moving *toward* the growth edge shrinks available room proportionally, and pushing past it leaves zero width — causing ellipsis modes to vanish and `'wrap'` to stack one character per line (for example, a `top-right` anchor shifted left by more than the container width, or a centered `top` anchor shifted sideways by more than half that width).

Three clean fixes whenever auto-width clamping bites:
- specify an explicit `size.width` (fixed widths are never clamped);
- anchor to `'page'` or `'bleed'` to expand the reference frame beyond the text column;
- anchor to the opposite edge of the container.

Finally, remember how container frames stack vertically: a header container spans from the trim top to the body top (`top-*` measures from trim, `bottom-*` from body), while a footer container spans from the body bottom to the trim bottom (the reverse). Headers and footers paint *above* body text without pushing it, so oversized offsets can overlap your prose. Opener bands work the opposite way — they paint *behind* body text and reserve vertical room in the flow according to [Reserved height](Configuration-Headings#reserved-height).

### Vertical text elements

Setting `writingMode: 'vertical-rl'` lets you typeset vertical East Asian text inside otherwise horizontal slots — including page-fixed running heads and folios on any book, or decorative vertical titles on horizontal pages. Conceptually, Postext lays the text out in a horizontal frame rotated 90° clockwise and places the rotated rectangle on the page:

- **Dimensions:** the element's placement stays right where you anchor it, with `size.height` governing line length (`'auto'` fits text length; `'fill'` runs to the container edge), `size.width` governing column stack width, and `size.maxWidth` capping individual line length.
- **Alignment & padding:** `align` positions text along each vertical column (`'left'` = top), `verticalAlign` positions columns horizontally across the box (`'top'` = right edge, where the first line starts), and `box.padding` stays on its declared physical sides.
- **Vertical glyph rules:** characters measure and render identically to a vertical page — upright 1 em Han glyphs, vertical punctuation forms, rotated Latin words, and tate-chū-yoko upright digits (`cjk.uprightDigits`) — landing on the exact same coordinates across canvas, PDF, and HTML.
- **Orientation inline marks:** with `inlineMarks: true`, `:tcy[3.0]` packs `3.0` into a single horizontal cell (`第:tcy[3.0]回`), `:upright[GDP]` stacks letters upright, and `:sideways[…]` rotates a run without allowing internal line breaks. Horizontal elements ignore these marks.
- **Limitations:** `dropCap` is ignored on vertical elements. On pages whose main flow is already vertical (such as vertical-book openers, part pages, or box titles), text naturally runs downward and `writingMode` is a no-op.

Traditional vertical Chinese and Japanese books place running heads and folios in three standard positions ([clreq §7.2](https://www.w3.org/TR/clreq/#x7-2-page-headers-footers-etc); [JLREQ §2.6](https://www.w3.org/TR/jlreq/#running_heads_and_page_numbers)):

| Convention | Where | How to set it |
| --- | --- | --- |
| Horizontal head and foot | Above and below the type area, just like horizontal books — the most common modern convention. | Standard horizontal header and footer elements. |
| Fore-edge (中缝 style, Taiwan 邊峰) | Running down the outer margin: chapter or book title starting ~4 characters below the top of the type area, and folio ending ~5 characters above the foot, in Chinese numerals at ~80% of body size. | Two vertical elements anchored to `'outer'` (see example below). |
| Outer foot corner | Folio set horizontally at the outer bottom corner (traditional Taiwan 中式 style). | Horizontal footer elements at `'bottom-left'` for `parity: 'odd'` and `'bottom-right'` for `parity: 'even'` in a right-bound book (reversed for left-bound books). |

Here is the fore-edge vertical preset that the Sandbox inserts via **Header › Fore-edge heads (vertical)**, shown for a 10 pt body (automatically scaled to 80% of body size in the Sandbox):

```json
{
  "page": { "pageNumbering": { "format": "trad-chinese-informal" } },
  "header": { "elements": [
    { "kind": "text", "id": "head", "content": "{chapterTitle}", "writingMode": "vertical-rl",
      "fontSize": { "value": 8, "unit": "pt" }, "overflow": "clip", "align": "left",
      "placement": { "anchor": { "to": "outer", "edge": "top" }, "offset": { "y": { "value": 4, "unit": "em" } } } },
    { "kind": "text", "id": "folio", "content": "{pageNumber}", "writingMode": "vertical-rl",
      "fontSize": { "value": 8, "unit": "pt" }, "overflow": "clip", "align": "left",
      "placement": { "anchor": { "to": "outer", "edge": "bottom" }, "offset": { "y": { "value": -5, "unit": "em" } } } }
  ] }
}
```

Because `anchor.to: 'outer'` (see [Element placement](#element-placement)) always targets the outer fore-edge margin of each spread, the exact same two elements sit on the left edge of rectos and the right edge of versos in a right-bound book (`page.binding`). `{pageNumber}` honors the configured numbering format — `trad-chinese-informal` renders page 103 as 一百零三, while `cjk-decimal` renders 一〇三. Standard visibility filters still apply (e.g. `pages: 'body'` hides heads on chapter openers), and decorative separators like a fish-tail ornament (︻) or thin rule can anchor right alongside them.

In the VDT output, vertical text blocks include a `vertical` descriptor (`VDTDesignTextBlock.vertical`, carrying region, upright-digit settings, and per-family central axis), with lines expressed in the block's rotated coordinate frame (`xOffset` downward from top, `baselineY` leftward from the right edge) and formatted runs carrying `tcy` or `orientation` flags just like vertical body segments.

### Rule elements

Rule elements draw a straight hairline or bar — either horizontally across the slot or vertically down it.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `'rule'` | — | Element discriminator. |
| `id` | `string` | — | Unique identifier within the slot for `anchor.to: '#id'` references. |
| `direction` | `'horizontal' \| 'vertical'` | `'horizontal'` | A horizontal rule spans `placement.size.width` (`'fill'` extends to the container edge) with height `thickness`. A vertical rule spans `placement.size.height` (`'fill'` or omitted extends to the container edge) with width `thickness` — ideal for a divider between a running head and a folio. |
| `color` | `ColorValue` | `#000000` | Stroke color. |
| `thickness` | `Dimension` | `0.5 pt` | Line thickness. Omitting it draws at the 0.5 pt default (through postext 1.4, omitting `thickness` drew nothing). |
| `width` | `Dimension \| 'full'` | `'full'` | Legacy flat field: `'full'` spans the content area; a `Dimension` sets a fixed length positioned by `align`. |
| `align` | `'left' \| 'center' \| 'right'` | `'center'` | Legacy horizontal alignment when `width` is not `'full'`. |
| `marginFromBody` | `Dimension` | `6 pt` | Legacy flat field: distance from the rule's body-facing edge to the body edge, independent of other elements. |
| `marginFromEdge` | `Dimension` | `0 pt` | Legacy flat field: horizontal inset from the aligned content edge when `width` is a fixed `Dimension` and `align` is `'left'` or `'right'`. |
| `parity` | `'all' \| 'odd' \| 'even'` | `'all'` | Page-number parity filter. |
| `pages` | `'all' \| 'body' \| 'opener' \| 'part' \| 'blank' \| 'comic' \| 'composed' \| 'plate'` | `'all'` | Page-role filter (see the text-element `pages` property above). |
| `reserve` | `boolean` | `true` | Heading designs only: whether the rule contributes to the heading's reserved vertical height (see [Reserved height](Configuration-Headings#reserved-height)). |
| `placement` | `ElementPlacement` | derived from `align` + `marginFromBody` + `marginFromEdge` | Unified placement (see [Element placement](#element-placement)). Use `size.width` / `size.height` for rule length; `width: 'fill'` replaces legacy `'full'`. |

### Box elements

Box elements draw rectangles and rounded shapes inside a slot — handy for background bands behind chapter openers, accent cards, or tinted footers. Box elements always use `placement` (there is no legacy flat shorthand), with fill, stroke, and corner radius grouped inside `style` (`ElementBoxStyle`), as shown in the examples under [Element placement](#element-placement).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `'box'` | — | Element discriminator. |
| `id` | `string` | — | Unique identifier within the slot so siblings can anchor to it via `anchor.to: '#id'`. Auto-assigned in the Sandbox. |
| `style.backgroundColor` | `ColorValue` | `transparent` | Fill color. Leave `transparent` for a border-only frame. |
| `style.borderColor` | `ColorValue` | `transparent` | Border stroke color. |
| `style.borderWidth` | `Dimension` | `0 pt` | Border thickness. Strokes render strictly *inside* the box's bounding rectangle so outer dimensions and outer corner radii remain exact (a stroke as thick as the box fills it cleanly). Renders identically on canvas, HTML, and PDF (through postext 1.4, canvas and PDF centered strokes on the box edge). |
| `style.borderRadius` | `Dimension \| { topLeft?, topRight?, bottomRight?, bottomLeft? }` | `0 pt` | Corner radius, clamped at render time to half the shorter side. Since postext 1.48, pass an object to round individual corners (omitted corners stay square — handy for a tab or header band rounded only along its top edge). |
| `style.borderSides` | `{ top?, right?, bottom?, left? }` | every side | Per-side border overrides, each taking `{ enabled?, color?, width? }` on top of `borderColor` and `borderWidth`. Any side with a color and width is drawn unless `enabled: false` — for example, a bottom-only accent rule uses `borderSides: { top: { enabled: false }, right: { enabled: false }, left: { enabled: false } }`. Since postext 1.48. |
| `placement` | `ElementPlacement` | — | Required. See [Element placement](#element-placement) below. |
| `parity` | `'all' \| 'odd' \| 'even'` | `'all'` | Page-number parity filter. |
| `pages` | `'all' \| 'body' \| 'opener' \| 'part' \| 'blank' \| 'comic' \| 'composed' \| 'plate'` | `'all'` | Page-role filter (see the text-element `pages` property above). |
| `reserve` | `boolean` | `true` | Heading designs only: whether the box contributes to the heading's reserved vertical height (see [Reserved height](Configuration-Headings#reserved-height)). |

### Image elements

An `image` element places any bitmap or SVG resource from your document into a slot — a publisher's colophon on a title page, a crest in a running head, or a photographic banner behind a chapter opener. Sizing follows `placement.size`: leave either `width` or `height` as `'auto'` (the default) to preserve the image's natural aspect ratio, or set both to fit or crop inside an exact box. Missing or non-image resources draw nothing.

```ts
{
  kind: 'image', id: 'logo', resourceId: 'logo-publisher',
  placement: { anchor: { to: 'page', edge: 'top-left' }, offset: { x: { value: 64, unit: 'mm' }, y: { value: 233, unit: 'mm' } }, size: { width: { value: 83, unit: 'mm' }, height: 'auto' } },
}
```

Since postext 1.8, `resourceId` supports the exact same placeholders as text elements, allowing a single reusable design to swap artwork dynamically per chapter or page. For instance, setting `resourceId: '{attr.vignette}'` in a heading style lets `# Chapter I {style="opener" vignette="log"}` render `log` and `# Chapter II {style="opener" vignette="wig"}` render `wig` without duplicating the style. Header and footer images resolve active chapter attributes too, as well as numeric placeholders like `'map-{chapterNumber}'`. If a placeholder resolves to an empty string (such as a chapter without that attribute), nothing is drawn.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | — | Unique identifier so sibling elements can anchor to it via `#id`. |
| `resourceId` | `string` | — | ID of a bitmap or SVG `Resource` in the document. Supports placeholders — including `{attr.<key>}` — resolved per heading, part, box, or page. |
| `decorative` | `boolean` | `false` | Marks the image as purely decorative (such as an ornament or divider band), suppressing alt text in HTML and tagged PDF even if the underlying resource defines one (see below). |
| `fit` | `'contain' \| 'cover'` | `'contain'` | Applies when both `width` and `height` are set: `'contain'` scales the full image to fit centered inside the box, while `'cover'` fills the entire box and crops overflow (ideal for full-bleed photos). Cover crops always preserve the resource's safe area (see [Resources](Document-Format-Resources)); if the box's aspect ratio cannot enclose the safe area while filling, Postext shows the tightest window containing the safe area and leaves one side unfilled. Ignored if either dimension is `'auto'`. Since postext 1.38. (Since postext 1.39, upright images inside vertical-book heading designs crop in sheet orientation rather than falling back to contain.) |
| `focus` | `{ x: number; y: number }` | — | Normalized focal point (0–1) centered by a `'cover'` crop — e.g. `{ x: 0.5, y: 0.3 }` to keep a portrait's eyes in the upper third while still honoring the safe area. When omitted, Postext trims margins around the safe area proportionally (or centers the image). Since postext 1.39, the Sandbox's **Focus point** picker previews the active crop frame directly and lets you click or nudge with arrow keys. |
| `placement` | `ElementPlacement` | — | Anchor, offset, and size (see [Element placement](#element-placement)). Setting a side to `'fill'` extends it to the container edge. |
| `parity`, `pages` | as above | `'all'` | Page parity and page role filters. |
| `reserve` | `boolean` | `true` | Heading designs only: whether the image contributes to the heading's reserved vertical height (see [Reserved height](Configuration-Headings#reserved-height)). |

The PDF backend embeds the image just like a figure (using an SVG's PDF print master when present), while the HTML viewer resolves it through `resourceImageUrl`.

**Accessibility and tagging.** A design image counts as meaningful content whenever its underlying resource carries a description — using `altText`, or falling back to its plain-text caption (with chips read by label and `:ref` by its `text` if set). Postext writes that string into `VDTDesignImageBlock.altText`, emits it as `<img alt="...">` in HTML, and tags it as a `Figure` with `/Alt` in accessible PDFs immediately after its slot's text (for example, a chapter plate right after the chapter heading). Images without a description, or those marked `decorative: true`, are emitted as presentation-only (`alt=""`, `role="presentation"`, and PDF artifact). Because header and footer images repeat on every page, they are always treated as page furniture regardless of resource metadata (no `altText` in VDT, `alt=""` with `role="presentation"` in HTML, and PDF artifact).

### Path elements

Since postext 1.48, `path` elements let you draw custom vector geometry that rectangles and hairlines cannot express — a spine bar with a diagonal cut, a notched title ribbon, directional chevrons beside a running head, or a callout tail. Paths use standard SVG path syntax written in normalized box coordinates by default (`viewBox: [1, 1]`), so shapes scale and follow dynamically whenever anchored targets resize across translations: a ribbon sized to `{ to: '#title', edge: 'right' }` automatically tracks the title's length in every language. Supported in every design slot: running heads, heading and part designs, TOC part rows, box designs, and composed-page decorations.

```ts
{
  kind: 'path', id: 'ribbon',
  d: 'M0 0 H1 L0.94 0.5 L1 1 H0 Z',
  fill: { hex: '#c0392b', model: 'hex' },
  placement: { anchor: { to: '#title', edge: 'align-left' }, size: { width: { to: '#title', edge: 'right' }, height: { value: 9, unit: 'mm' } } },
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `kind`, `id` | `'path'`, `string` | — | Element discriminator and unique identifier for sibling anchors. |
| `d` | `string` | — | SVG path commands (`M L H V C S Q T A Z`, absolute or relative) in `viewBox` units. Malformed path data (missing initial move, unknown command, or too few arguments) draws nothing and emits an `unknownConfigValue` warning, though the element's bounding box still resolves for siblings anchored to it. |
| `viewBox` | `[number, number]` | `[1, 1]` | Coordinate space width and height for `d`. At the default `[1, 1]`, `1` equals 100% of the box's width or height; set an explicit canvas such as `[24, 24]` when pasting icons from a vector editor. |
| `preserveAspectRatio` | `'none' \| 'meet'` | `'none'` | `'none'` stretches the path independently on each axis to fill the box; `'meet'` scales uniformly and centers inside the box so icons never distort. |
| `fill`, `stroke` | `ColorValue` | black fill | Fill and outline colors. Omitting both fills the path solid black (matching SVG defaults); specifying only `stroke` leaves the interior unfilled. Palette-linked colors adapt automatically to page and part palettes. |
| `width`, `dash` | `Dimension`, `Dimension[]` | `0.5pt`, solid | Stroke thickness and dash pattern expressed in true page lengths — never stretched when the box scales, keeping line weights crisp and even. |
| `placement` | `ElementPlacement` | — | Positioned and sized just like a box element (see [Element placement](#element-placement)): omitted or `'fill'` dimensions extend to the container edge. |
| `parity`, `pages`, `pin`, `reserve` | as box elements | `'all'`, `false`, `true` | Page visibility filters, template-frame pinning (for composed-page decorations), and whether the path contributes to a heading's reserved height. |

Paths render as true vectors across canvas, PDF, HTML viewer, and fixed-layout EPUB, are marked as layout artifacts in tagged PDFs, and are omitted alongside other page furniture in reflowable EPUBs. Hit-testing responds strictly on painted ink rather than empty bounding space. Unknown properties emit `unknownConfigKey`. Path rotation is not yet supported in this release.

### Clickable links

Every placed design element (`text`, `image`, `box`, `rule`, and `path`) accepts an optional `link` property that turns the element into a clickable link across HTML, fixed-layout EPUB, PDF, and interactive viewers (Sandbox, `postext-viewer`, and Folio).

```ts
footer: {
  elements: [{
    kind: 'text', id: 'folio', content: '{pageNumber}', link: '#toc',
    fontSize: { value: 8, unit: 'pt' },
    placement: { anchor: { to: 'container', edge: 'top' }, size: { width: 'auto', height: 'auto' } },
  }],
}
```

- **External URLs:** accepts `https:`, `http:`, `mailto:`, `tel:`, and `ftp:` (plus relative URLs in HTML). Unsafe schemes such as `javascript:`, `data:`, or `file:` are rejected and reported as `unknownConfigValue`.
- **Internal destinations:** prefix any anchor ID with `#` (`#sec-intro`, `#box-safety`, `#ref-key`, or a resource ID such as `#fig-map`). Writing `link: '#toc'` automatically links to the first `:::toc` block in the document or book unless you define an explicit `{#toc}` anchor (such as `# Contents {#toc}`), which takes precedence.
- **Placeholders:** `link` supports the same template placeholders as `content` — for example, `link: '{attr.url}'` or `link: '#{attr.section}'` on a chapter opener or composed page. An empty expansion emits no link.
- **Image inheritance:** a `DesignImageElement` without its own `link` inherits `Resource.link` from the image resource it displays; setting `link` on the element overrides it.
- **Outputs & accessibility:** HTML and fixed-layout EPUB wrap the element in `<a class="pt-design-link">` without shifting coordinates; PDF emits a `/Link` annotation (URI action or internal `/Dest`) and wraps linked content text or figures in a `Link` structure element when `accessible: true`. In the Sandbox, edit **Link** inside any slot element card.

### Element placement

`ElementPlacement` is Postext's unified layout model shared by every element kind (`text`, `rule`, `box`, `image`, `path`) across every design slot — headers, footers, heading designs, part dividers, callout box designs, and composed-page decorations. It breaks positioning into three clean pieces:

```ts
interface ElementPlacement {
  /** What this element anchors to and which edge of that target. */
  anchor: {
    to: 'container' | 'page' | 'bleed' | 'outer' | `#${string}`; // container = the slot; page = trim box; bleed = trim box + bleed; outer = the outer margin (header, footer); #id = another element
    edge: AnchorEdge;
    /** The point along the side `edge` names, on '#id': 'start' | 'center' | 'end' | 0…1. */
    at?: 'start' | 'center' | 'end' | number;
  };
  /** Distance from the anchor point. */
  offset?: { x?: Dimension; y?: Dimension };
  /** Optional fixed width / height. Width also accepts 'fill' (span the slot).
   *  `maxWidth` caps an 'auto' width (text): the element still shrink-wraps its
   *  content, so elements anchored to it stay attached, but a long text wraps or
   *  ellipsizes there — a running head can reserve room for the label hanging
   *  off it instead of squeezing that label out. */
  size?: { width?: Size; height?: Size; maxWidth?: Size; minHeight?: Size }; // Size: Dimension | 'fill' | 'auto' | { to, edge }
}
```

`AnchorEdge` accepts two families of edges:

- **Frame edges** (when `anchor.to` is `'container'`, `'page'`, `'bleed'`, or `'outer'`): `top`, `top-left`, `top-right`, `bottom`, `bottom-left`, `bottom-right`, `left`, `right`, and `center`.
- **Element-relative edges** (when `anchor.to` is `'#someId'`): `right-of`, `left-of`, `below`, `above`, `align-top`, `align-bottom`, `align-left`, and `align-right`.

Each element-relative edge snaps one corner of your element directly to a corner of the target element before `offset` is applied:

- `right-of` / `left-of`: aligns top edges side-by-side (`right-of` puts your top-left corner on the target's top-right corner; `left-of` puts your top-right on its top-left).
- `below` / `above`: aligns left edges stacked vertically (`below` puts your top-left on the target's bottom-left; `above` puts your bottom-left on its top-left).
- `align-top` and `align-left`: both pin your top-left corner onto the target's top-left corner (lining up top and left edges together).
- `align-bottom`: pins your bottom-left corner to the target's bottom-left corner.
- `align-right`: pins your top-right corner to the target's top-right corner.

Mixing edge families (for example, passing an element-relative edge with `'container'`, `'page'`, or `'bleed'`, or a frame edge with `'#id'`) falls back to the top-left corner.

**Positioning along a side (`at`).** Since postext 1.48, anchors targeting `'#id'` (another element, or a frame/group on a composed page) accept `at` to pick a point along the anchored side: `'start'`, `'center'`, `'end'`, or a fraction from `0` to `1`. Your element centers on that point along the side while holding its edge flush across it — so `below` with `at: 'center'` hangs a tick mark directly beneath the center of a card, and `right-of` with `at: 0.5` sets a marker halfway down its side. Horizontal sides (`top`, `bottom`, `below`, `above`, `align-top`, `align-bottom`, and corner edges read along their side) start where the page's lines start (on the right in RTL); vertical sides (`left`, `right`, `right-of`, `left-of`, `align-left`, `align-right`, `start`, `end`) start at the top. Numbers outside `0`–`1` clamp to the nearest end; unrecognized keywords — or using `at` on `'container'`, `'page'`, `'bleed'`, `'outer'`, or `center` — emit `unknownConfigValue` and are ignored. Omitting `at` preserves the default corner behavior.

```json
{ "kind": "rule", "id": "tick", "direction": "vertical", "placement": { "anchor": { "to": "#card", "edge": "below", "at": "center" }, "size": { "height": { "value": 4, "unit": "mm" } } } }
```

**Logical start and end edges.** Since postext 1.39, `top-start`, `start`, `bottom-start`, `top-end`, `end`, and `bottom-end` (for frame anchors) plus `align-start` and `align-end` (for `'#id'` anchors) reference the reading-flow start and end instead of physical left and right. On a left-to-right page, `top-start` equals `top-left`; on a right-to-left or vertical page (where lines progress from right to left), it equals `top-right`. With logical edges, `offset.x` also flows from start toward end — meaning positive `x` shifts *left* on RTL pages, mirroring the entire design automatically. Because running heads and template decorations sit on the physical sheet, a `top-start` kicker sits over the title frame identically in both Spanish and Arabic editions. Inside flow-mirrored spaces (composed-page frames and heading designs), `start` always maps to `left` because the flow itself is already mirrored. In the Sandbox slot editor, **Start** and **End** appear in both the **Alignment** dropdown and edge pickers. (Through postext 1.38, these keywords resolved as `top-left`.)

**Trim box (`'page'`) and bleed (`'bleed'`).** Anchoring to `'page'` targets the physical **trim box** after cutting; anchoring to `'bleed'` expands that box outward by `cutLines.bleed` on every side (identical to `'page'` when cut lines are off). Both frames also act as the reference for `size: 'fill'` and auto-width clamping, letting full-bleed color bands run cleanly edge to edge across margins:

```json
{ "kind": "box", "id": "band", "placement": { "anchor": { "to": "bleed", "edge": "top-left" }, "size": { "width": "fill", "height": { "value": 6, "unit": "cm" } } }, "style": { "backgroundColor": { "hex": "#1d3557", "model": "hex" } } }
```

**Sizing to another box's edge (`{ to, edge }`).** Since postext 1.38, any `size` dimension can stretch dynamically to an edge of another frame or element: `{ to, edge }`, where `to` is `'container'`, `'page'`, `'bleed'`, `'outer'`, or `'#id'` (including composed-page frames and groups) and `edge` is `'top'` / `'bottom'` for heights, `'left'` / `'right'` for widths, or `'center'` on either axis (since postext 1.48). That lets you span a banner from one frame's left edge to the midpoint of its neighbor, run a vertical divider down to the middle of the row below, or stretch a tinted ground from the bottom of a band all the way to the bleed edge so it tracks the band automatically whenever the band moves. Length is measured from the element's anchor point along its growth direction (an edge behind the anchor evaluates to `0`; a perpendicular edge or missing target falls back to `'fill'`):

```json
{ "kind": "box", "id": "ground", "placement": { "anchor": { "to": "#band", "edge": "below" }, "size": { "width": "fill", "height": { "to": "bleed", "edge": "bottom" } } }, "style": { "backgroundColor": { "hex": "#f6efe0", "model": "hex" } } }
```

**Minimum height floor (`minHeight`).** Since postext 1.64, `size.minHeight` sets a floor on fixed or edge-sized heights: the element stays at least that tall while still expanding smoothly if its target edge pushes downward. For example, a chapter-opener band sized to a spacer below the lead (`#leadPad`) maintains its classic height for short titles and grows gracefully for multi-line titles, carrying any elements anchored beneath it along. Ignored when `height` is `'auto'` or `'fill'`.

```json
{ "kind": "box", "id": "band", "placement": { "anchor": { "to": "bleed", "edge": "top-left" }, "size": { "width": "fill", "height": { "to": "#leadPad", "edge": "bottom" }, "minHeight": { "value": 101, "unit": "mm" } } }, "style": { "backgroundColor": { "hex": "#2b4acb", "model": "hex" } } }
```

When crop marks are active, anything painted past the bleed boundary is automatically clipped (see [Cut lines](Configuration-Page-and-Layout#cut-lines)).

**Outer margin (`'outer'`).** Available in header and footer slots, `anchor.to: 'outer'` targets the page's **fore-edge margin** — spanning horizontally from the outer edge of the type area to the trim edge, and vertically from the top of the type area to its foot. It sits on the right of rectos and left of versos in left-bound books (and reversed in right-bound books per `page.binding`), so a single definition handles both sides of a spread — perfect for vertical fore-edge running heads (see [Vertical text elements](#vertical-text-elements)). In other slots it behaves like `'container'`. Text offsets here support `em` units relative to the element's own `fontSize` (for instance, `{ "y": { "value": 4, "unit": "em" } }` drops four characters below the top of the type area).

**Interaction with heading reserved height.** Inside a heading's advanced design slot, `'page'`- and `'bleed'`-anchored elements only increase the heading's reserved height if they extend below the heading's top edge (so a top-of-page banner sits behind the opener, while a band reaching beneath it pushes body text down). Set `advancedDesign.minHeight` to guarantee a fixed opener band height, or `reserve: false` on decorative elements that should never push prose. See [Reserved height](Configuration-Headings#reserved-height) for the complete rules.

Every element carries a stable `id` (auto-generated by the Sandbox or authored by hand). Before measuring, the engine resolves element-to-element anchors as a dependency graph, letting you chain labels, rules, and backdrops cleanly without hard-coded page coordinates.

Legacy flat fields (`align`, `marginFromBody`, `marginFromEdge`) remain fully supported and are normalized into `placement` during config resolution so existing configurations continue working without modification.

---

← [Configuration: page, numbering and layout](Configuration-Page-and-Layout) · [Configuration: body text](Configuration-Text) →
