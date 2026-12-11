# Configuration: paragraph, chip, code and heading styles, parts

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-styles-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-styles-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-styles), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

> **Figure: Named styles for callouts, chips, characters, and paragraphs**
> Define styles once in configuration and apply them from Markdown with :chip, :span, or :::paragraphs.
>
> *Separate semantic intent in Markdown from visual styling defined in your configuration.*

## Paragraph styles

Books rarely consist of plain body text alone. Bibliographies need hanging indents, glossaries call for tighter leading, stage directions belong in italics, and cast lists look sharper in small capitals. The `paragraphStyles` property lets you define these named styles once in configuration and apply them to any group of paragraphs in Markdown using a `:::paragraphs{style="…"}` container.

Every typographic property is optional and inherits from `bodyText` when left unset, so each style only needs to declare what differs from running text.

```ts
const config: PostextConfig = {
  paragraphStyles: [
    {
      id: 'bibliography',
      name: 'Bibliography',
      fontSize: { value: 7, unit: 'pt' },
      lineHeight: { value: 1.2, unit: 'em' },
      hangingIndent: { value: 2, unit: 'em' },
      spaceBetween: { value: 0.25, unit: 'em' },
      marginTop: { value: 1, unit: 'em' },
      marginBottom: { value: 1, unit: 'em' },
    },
  ],
};
```

```md
## References

:::paragraphs{style="bibliography"}
Knuth, D. E. (1984). *The TeXbook*. Addison-Wesley.

Bringhurst, R. (2004). *The Elements of Typographic Style*. Hartley & Marks.
:::
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier referenced by `:::paragraphs{style="…"}`. |
| `name` | `string` | `id` | Human-readable label shown in editor UIs only. |
| `fontFamily` | `string` | body text font | Font family for the style. Weights are controlled by `fontWeight` and `boldFontWeight` below (inheriting from body text when unset). |
| `figureStyle` | `FigureStyle` | those of its family | Numeral style for the block — for example, `'lining-tabular'` for a list of dates or times. When unset, a style using the body font inherits the body's figure style; a style with its own `fontFamily` uses that font's default. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `fontSize` | `Dimension` | body text size | Font size. |
| `lineHeight` | `Dimension` | body line height | Leading. Relative units (`em` and `rem`) are resolved against the style's own font size, so an inherited `1.5em` tightens proportionally when you reduce `fontSize`. |
| `color` | `ColorValue` | body text colour | Base text colour. Bold and italic runs still inherit the body's emphasis colours unless you set `boldColor` or `italicColor` on the style. |
| `textAlign` | `'left' \| 'justify' \| 'center' \| 'right' \| 'start' \| 'end'` | body alignment | Horizontal alignment. Use `'center'` or `'right'` to set ragged blocks such as dedications or signature lines. In a right-to-left paragraph, `'left'` aligns to the start edge (the right). |
| `boldColor` | `ColorValue` | `bodyText.boldColor` | Colour of bold runs — useful for an author list where names take the house accent colour. |
| `italicColor` | `ColorValue` | `bodyText.italicColor` | Colour of italic (`*…*`) runs — or, in an `italic` style, of runs that toggle back to upright. This does not inherit from the style's `color`: if a coloured style should keep its italics in the same hue, set both properties. |
| `fontWeight` | `number` | `bodyText.fontWeight` | Weight for regular text (100–900), such as a semibold worksheet prompt or a light epigraph. |
| `boldFontWeight` | `number` | `bodyText.boldFontWeight` | Weight for bold (`**…**`) runs. |
| `italic` | `boolean` | `false` | Sets the paragraph in italics — ideal for stage directions or epigraphs. Any `*…*` run inside automatically flips back to upright, just as in a blockquote. |
| `smallCaps` | `boolean` | `false` | Sets the paragraph in small capitals: lowercase letters render as capitals at 70% size while capitals stay full size, drawn consistently across every backend (see [Small capitals](Document-Format-Inline-Formatting#small-capitals)). Useful for cast lists or glossary headwords. |
| `hyphenation` | `boolean` | body hyphenation | Enables hyphenation in justified lines using the document locale. |
| `indent` | `Dimension` | `0` | Base indent applied to every line from the left edge of the column (or enclosing box); `em` values use the style's own font size. Both `firstLineIndent` and `hangingIndent` are measured from this offset, so an indented line of verse can hang its turnover even deeper: `indent: 1.5em` with `hangingIndent: 2.5em` starts the line at 1.5 em and wraps turnovers to 4 em. Negative values are clamped to `0`. |
| `endIndent` | `Dimension` | `0` | Indent applied to every line from the end edge (the right edge in horizontal text, the foot in vertical text); `em` uses the style's own font size. Combined with `textAlign: 'end'`, this pulls a line back from the foot by a fixed number of characters — the Japanese 地からN字上げ convention for dates and signatures in letters. Since postext 1.16. |
| `firstLineIndent` | `Dimension` | body first-line indent | First-line indent, measured from `indent`. When a non-zero `hangingIndent` is also set, `firstLineIndent` only takes effect if declared explicitly on the style: the first line starts at `indent + firstLineIndent` and wrapped turnovers sit at `indent + hangingIndent` (letting verse start 1 em in while hanging turnovers to 3 em). An inherited body `firstLineIndent` yields to `hangingIndent` so the first line starts cleanly at `indent`, matching behaviour up to postext 1.22 (configurations saved before 1.22 have explicit first-line indents dropped on hanging styles). |
| `hangingIndent` | `Dimension` | `0` | Indent applied to every line after the first, measured from `indent` — the classic shape for bibliographies, glossaries, and verse turnovers. The first line starts at `indent` (or at `indent + firstLineIndent` if the style sets its own `firstLineIndent`). |
| `spaceBetween` | `Dimension` | `0` | Vertical gap between consecutive paragraphs inside the container. Set to `0` so entries sit flush against one another. |
| `marginTop` | `Dimension` | `0` | Space above the container's first paragraph. Like any standard top margin, it collapses with pending space above and disappears at the top of a column. |
| `marginBottom` | `Dimension` | `0` | Minimum space below the container's last paragraph. How it interacts with the following block's top margin is governed by `bodyText.paragraphContainerSpacing`. |
| `snapToGrid` | `boolean` | `true` | Snaps the text flow back onto the baseline grid after the container closes, treating the bottom spacing as a minimum. Set to `false` to keep the exact bottom margin — leaving following text off-grid until the next snapping block (a heading, list end, or display maths), which suits off-grid designs or groups with custom leading. Has no effect inside callout boxes, which do not use a baseline grid. |
| `snapTopToGrid` | `boolean` | `false` | Forces the container's first paragraph to open on a baseline grid line regardless of where the preceding block ended, treating `marginTop` as a minimum. When off, the container begins right where the previous block left off. In the Sandbox: **Open on a grid line**. |
| `containerSpacing` | `'collapse' \| 'add'` | unset | Overrides `bodyText.paragraphContainerSpacing` for containers using this style, both in running text and inside callout boxes. When unset, containers follow the document-level rule. Setting `'add'` ends the style's blocks on their own spacing without adding an extra line of body paragraph spacing, while the rest of the document stays on `'collapse'`. Since postext 1.28. |
| `textTransform` | `'none' \| 'uppercase'` | `'none'` | Case transformation for the block. `'uppercase'` renders paragraphs in capitals — including chip text and `:ref` labels — suitable for cast lists or stage cues. Each character maps one-to-one so the editor's source map stays exact (letters whose uppercase form expands, like `ß`, stay as written). Maths is untouched, and running heads that read the paragraph via a mark (`{firstMark.<em>style</em>}`) receive the original casing; apply `textTransform` on the design text itself if you want uppercase headers. |
| `letterSpacing` | `Dimension` | `0` | Tracking added after every character, matching CSS `letter-spacing`: positive values open up capitals (for instance, `{ value: 0.015, unit: 'em' }` for +15/1000 em), while negative values tighten display sizes. Relative `em` units use the style's own `fontSize`. Tracking is factored into line measurement, so line breaks reflect the adjusted width, justified lines add word spacing on top of it, and runt tightening (`bodyText.maxRuntTracking`) adjusts relative to this baseline. Rendered identically across canvas, HTML, PDF, and EPUB, and exported to Word as character spacing. Joining scripts (Arabic, Syriac, N'Ko) remain untracked and raise a `joiningScriptLetterSpacing` warning. Since postext 1.37. |
| `wordBreak` | `'normal' \| 'keep-all'` | `cjk.wordBreak` | Controls line breaking between Chinese, Japanese, and Korean characters (see `cjk.wordBreak`): use `'keep-all'` when quoting phrase-spaced kana in ordinary prose, or `'normal'` for the reverse. Applies both to full CJK paragraphs and to CJK passages quoted inside Latin text. Since postext 1.16. |
| `lineNumbers` | `boolean` | unset | Controls whether [line numbers](Configuration-Notes-and-References#line-numbers) count lines in this style. When unset, lines are counted if `lineNumbers.count` is `'all'` (or for poems set in the style when counting verse). Setting `true` includes the lines under `'verse'` mode and even inside callouts (which are normally excluded); `false` excludes them unconditionally. Since postext 1.23. |
| `tabStops` | `TabStop[]` | `bodyText.tabStops` | Custom tab stops for the style (see [Tab stops](Configuration-Text#tab-stops)), measured from the style's `indent`. Tab characters act as tabs whenever stops or an interval are defined on the style or inherited from the body. Leave unset to inherit the body's stops, or pass an empty array to clear them. Since postext 1.23. |
| `tabInterval` | `Dimension` | `bodyText.tabInterval` | Repeating interval for default tab stops beyond the last explicit entry in `tabStops`. Inherits from body text when unset. Since postext 1.23. |
| `dropCap` | `ParagraphDropCap` | none | Adds a drop cap to the first paragraph of each `:::paragraphs` block in this style — or to every paragraph when `each: true` (see [Drop caps](Configuration-Text#drop-caps)). Override per block on the fence with `{dropcap=false}` or set a custom line height with `{dropcap=2}`. Since postext 1.23. |

For a play script, you can style stage directions in italics and cast lists in centred small capitals:

```ts
paragraphStyles: [
  { id: 'direction', italic: true, fontSize: { value: 9, unit: 'pt' } },
  { id: 'cast', smallCaps: true, textAlign: 'center', fontWeight: 600 },
],
```

```md
:::paragraphs{style="direction"}
Elsinore. A platform before the castle. *Francisco* at his post.
:::
```

The stage direction prints in italics while the emphasized character name flips cleanly to upright. Font weights, `italic`, and `smallCaps` work identically inside callout boxes too.

In a book of verse, some lines start indented while any line too long for the measure wraps to a deeper turnover. Because `hangingIndent` counts from `indent`, you can align all turnovers cleanly down the page:

```ts
paragraphStyles: [
  { id: 'verse', textAlign: 'left', firstLineIndent: { value: 0, unit: 'em' }, hangingIndent: { value: 4, unit: 'em' } },
  { id: 'verse-indented', textAlign: 'left', indent: { value: 1.5, unit: 'em' }, hangingIndent: { value: 2.5, unit: 'em' } },
],
```

Lines in `verse-indented` begin at 1.5 em and wrap their turnovers to 4 em, lining up cleanly with turnovers in `verse`. Note that without an explicit `indent` (or an explicit style-level `firstLineIndent`), an inherited `firstLineIndent` is ignored once `hangingIndent` is set.

For a menu or price list, pair a flush-end tab stop with a dot leader:

```ts
paragraphStyles: [
  {
    id: 'menu',
    textAlign: 'left',
    firstLineIndent: { value: 0, unit: 'em' },
    tabStops: [{ position: 'end', align: 'end', leader: '. ' }],
  },
],
```

```md
:::paragraphs{style="menu"}
Onion soup :tab 8.50

Grilled sea bream with fennel and lemon :tab 21.00
:::
```

The dot leader stops half an em before the price (`leaderGap`). If a dish name is too long for a single line, it wraps naturally and puts the leader and price on the final line — pulling the last word down with the price whenever there isn't room for both on the same line.

### The `:::paragraphs` container

Wrap any run of paragraphs between an opening `:::paragraphs{style="<id>"}` fence and a bare `:::` closing line. Every paragraph inside takes the named style, while headings, lists, and other block elements retain their own styling. Containers can be nested inside other fenced containers. If you reference an unknown `style` id, layout won't fail: the paragraphs simply render as standard body text, and the Sandbox flags the missing id for you.

The fence also accepts inline overrides — `align` (`start`, `end`, `left`, `right`, `center`, `justify`), `indent`, and `endIndent` (bare numbers are treated as `em`) — with or without a named `style`. With a style, they override that style's values; without one, they layer over the enclosing container's style or the surrounding text style (body, part, styled section, or callout box). For example, `:::paragraphs{align=end}` sets a block flush against the line end (地付き), and `:::paragraphs{align=end endIndent=1}` pulls it back by one character. Since postext 1.16.

**Baseline grid and pagination.** Inside a styled container, paragraphs temporarily step off the baseline grid — a 7 pt bibliography entry at 1.2 em leading can't lock onto an 8 pt / 1.5 em body grid — and the final paragraph snaps the flow back onto the grid once the container ends. Just like headings, the grid takes precedence and the configured space below acts as a minimum. Entries break across columns and pages with the same orphan and widow rules as body paragraphs, and a heading right above the container stays attached to its first entry.

**Spacing below a container.** By default (`'collapse'`), the space below a container is the largest of three values: the style's `spaceBetween`, its `marginBottom`, and the surrounding text's paragraph spacing (one line when `bodyText.paragraphSpacing` is enabled). That space then collapses with the next block's top margin just as it does between ordinary paragraphs — so a heading after a bibliography sits at its own `marginTop` (unless the bibliography's space is larger), and a following body paragraph keeps its normal paragraph spacing.

After the last line, the flow snaps back onto the baseline grid first; any remaining spacing not absorbed by the snap is rounded up in whole grid lines so the following text lands cleanly on the grid. Two options let you change this:

- **Additive spacing (`'add'`).** Up to postext 1.4, the container's bottom space was placed directly below the last line before snapping, the next block's top margin was added on top, and body paragraph spacing was omitted. Set `bodyText.paragraphContainerSpacing: 'add'` to preserve that model (configurations saved before 1.4 load with it automatically). Note that a container ending on a list always follows the 1.4 behaviour under either mode: the list keeps its own bottom space, followed by `marginBottom` collapsing with the next block.
- **Per-style override (`containerSpacing`).** Set `containerSpacing` on an individual style to mix modes within one book — for instance, `'add'` on a callout statistic or reference list so it finishes on its exact margin (both in running text and inside boxes) while the rest of the document uses `'collapse'`, or `'collapse'` inside an `'add'` document. Containers without a style follow the document setting.
- **Staying off-grid (`snapToGrid: false`).** Disables the post-container grid snap entirely, placing the next block at the exact spacing below and staying off-grid until the next snapping element.

**Inside callout boxes.** Inside a `:::callout`, `marginTop` and `marginBottom` collapse with adjacent blocks the same way (negative margins pull neighbours closer), and a container at the very top of a box drops its top margin just as it would at the top of a column. Because boxes have no baseline grid, the space after the last paragraph is simply the largest of `marginBottom`, `spaceBetween`, the box's `body.paragraphSpacing` (omitted under `'add'`), and the next block's top margin — unless a negative `marginBottom` pulls the next block up. (Up to postext 1.4, containers inside callouts ignored both margins.)

Since postext 1.52, any typography fields left unset on a paragraph style inherit from the enclosing box's body text rather than the document's. That lets a single style that only sets `textAlign: 'center'` adapt automatically to a sans-serif box in one chapter and a serif box in another, while any fields explicitly declared on the style stay fixed. To keep the pre-1.52 behaviour where unset fields always pull from the document body, set `bodyText.paragraphStylesInBoxes: 'document'`.

```ts
const resolved = resolveParagraphStylesConfig(config.paragraphStyles, resolvedBodyText);
// => fills every unset field from the resolved body text

const minimal  = stripParagraphStylesDefaults(config.paragraphStyles);
// => returns undefined when empty; drops zero margins and redundant `name === id`
```

## Chip styles

Inline badges — word-bank terms, keyboard shortcuts, compact tags, or fill-in-the-blank boxes — help readers scan exercises and technical manuals at a glance. The `chipStyles` property defines named styles for the inline `:chip[text]{style="…"}` directive (see the document format reference for its full syntax and line-breaking rules).

One built-in style, `chip`, ships out of the box (a pale blue fill with a hairline border in your main palette colour, gentle corner rounding, and text matching the surrounding line), so `:chip[…]` works with zero configuration. Declaring `chipStyles` replaces that default list. A chip with no `style` attribute — or an unrecognised id — falls back to the first declared style, and the Sandbox flags unknown ids.

```ts
const config: PostextConfig = {
  chipStyles: [
    { id: 'chip', name: 'Word bank' },
    {
      id: 'key',
      name: 'Keyboard key',
      background: { hex: '#fff4d6', model: 'hex' },
      borderColor: { hex: '#8a6d1f', model: 'hex' },
      borderRadius: { value: 2, unit: 'pt' },
      bold: true,
    },
  ],
};
```

```md
Classify: :chip[battery] :chip[cable] :chip[switch]

Press :chip[Ctrl]{style="key"} + :chip[C]{style="key"}.
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier referenced by `:chip[…]{style="…"}`. |
| `name` | `string` | `id` | Human-readable label shown in editor UIs only. |
| `backgroundEnabled` | `boolean` | `true` | Whether to paint the box fill. |
| `background` | `ColorValue` | `#e8eef7` | Box fill colour (palette-linkable). |
| `borderColor` | `ColorValue` | main palette colour | Border colour. |
| `borderWidth` | `Dimension` | `0.5pt` | Border width; set to `0` to draw no border. Stroked inside the box edge. |
| `borderRadius` | `Dimension` | `0.3em` | Corner radius, clamped to half the box height (a large value produces a full pill). |
| `paddingX` | `Dimension` | `0.3em` | Horizontal space between the border and text on both sides. Included in the chip's advance width. |
| `paddingY` | `Dimension` | `0.1em` | Vertical space above and below the text band. Paints outside the line box so it never alters line height. |
| `paddingTop`, `paddingBottom` | `Dimension` | `paddingY` | Individual top or bottom padding overriding `paddingY`. Because the text band spans 0.8 em above the baseline and 0.25 em below it, its geometric midpoint sits at 0.275 em — slightly below the visual centre of a capital letter (roughly 0.35 em in most typefaces), which can make capitals or numerals look high inside a pill (`borderRadius: 1em`). Adding twice the difference to the top centres them visually: for example, `paddingTop: 0.2em` and `paddingBottom: 0.05em` for a face with 0.7 em cap height. |
| `fontFamily` | `string` | surrounding text | Font family for the chip text. Weights inherit from the surrounding text. |
| `fontSize` | `Dimension` | surrounding text | Size of the chip text; `em` values are relative to the surrounding text. |
| `color` | `ColorValue` | surrounding text | Text colour inside the chip. When unset, bold and italic runs retain the surrounding emphasis colours. |
| `bold` | `boolean` | `false` | Renders chip text in bold on top of any inline markup inside it. |
| `italic` | `boolean` | `false` | Renders chip text in italics on top of any inline markup inside it. |
| `gap` | `Dimension` | `0.25em` | Minimum clearance kept between the chip border and a neighbouring word or chip across a word space. If a space is narrower, the difference is built into the chip's advance so justification never collapses it. No gap is added at line edges or next to attached punctuation. |
| `dotted` | `{ spacing?, size? }` | — | Renders the chip's characters as traceable rows of dots, matching [`dotted`](Configuration-Headers-and-Footers#inline-marks-and-outlines) on design text, with `em` values relative to the chip's font size. Disable the fill, border, and padding to create an inline tracing word such as `:chip[gato]{style="dots"}`. |
| `underline` | `'solid' \| 'dotted' \| 'dashed'` | — | Draws only a bottom rule — `borderWidth` thick in `borderColor` — instead of a full box outline, ideal for write-in blanks. Leave unset for a full border. |
| `minWidth` | `Dimension` | — | Minimum total box width, including padding and border; shorter text is centred inside. Useful for exercise blanks and checkboxes. Leave unset to size the box tightly to its text. |

**Box sizing and line collisions.** All box-geometry `em` lengths (`paddingX`, `paddingY`, `borderRadius`, `borderWidth`, `gap`) are measured against the chip's own font size. The box covers a vertical band from 0.8 em above the baseline to 0.25 em below it, expanded by `paddingY` and `borderWidth`. Because chips paint outside the line box, they never disturb leading or break the baseline grid.

If a chip grows taller than the line pitch, two chips on adjacent lines may touch. When that happens, the Sandbox raises a *"Chips touch the next line"* warning with the exact overlap in points so you can trim `paddingY`, `borderWidth`, or `fontSize`. A tall chip with no chip directly above or below it is not flagged.

**Interactive form fields.** Adding a `field` attribute to a chip turns it into a fillable form field in PDF output and an InDesign form field in IDML export. The chip style defines its appearance, while `minWidth` sets the space reserved for typing (see [PDF output › Form fields](Programmatic-Usage-PDF#form-fields)).

**VDT representation.** In the VDT, a chip appears as a line segment with `kind: 'chip'` whose `chip` object stores its text runs (with font string and width), box geometry (`boxWidth`, `ascent`, `descent`, `paddingX`, `borderWidth`, `borderRadius`, and gap margins), and colours. Its `text` field holds a single-character placeholder so plain-text offsets and source maps count each chip as one character.

```ts
const resolved = resolveChipStylesConfig(config.chipStyles);
// => returns the built-in `chip` style when unset, with all defaults filled

const minimal  = stripChipStylesDefaults(config.chipStyles);
// => returns undefined for the built-in default; strips static defaults

const style = pickChipStyle(resolved, 'key');
// => returns the `key` style, or falls back to the first declared style
```

## Character styles

When a book repeatedly distinguishes specific phrases — drug names in a medical manual, UI labels, key terms, or crossed-out distractors — defining named character styles keeps your Markdown semantic and your typography consistent. The `characterStyles` property declares those styles, which you apply inline using `:span[some words]{style="id"}` (the only syntax for character styles).

A character style controls typography: typeface, size, weight, slant, colour, tracking, capitals, and small capitals. Background bands and lines (underlines or strike-throughs) live in [highlight styles](#highlight-styles), which a character style can attach via `mark`. Unlike chips, styled character runs wrap cleanly across line breaks and hyphenate just like surrounding text.

No character styles ship by default; they exist only once you declare them. If a `:span` references an unknown id, the text renders normally and the Review panel flags *Unknown character style*.

```ts
const config: PostextConfig = {
  markStyles: [
    { id: 'mark' },
    {
      id: 'pen',
      name: 'Marker pen',
      background: { hex: '#ffe14d', model: 'hex' },
      opacity: 70,
      paddingTop: { value: -0.35, unit: 'em' },
      rough: 30,
    },
    { id: 'struck', backgroundEnabled: false, line: { position: 'through', color: { hex: '#b23a2a', model: 'hex' } } },
  ],
  characterStyles: [
    { id: 'marker', name: 'Marker', mark: 'pen' },
    {
      id: 'drug',
      name: 'Drug name',
      fontFamily: 'Source Sans 3',
      fontWeight: 600,
      color: { hex: '#1f4e79', model: 'hex' },
      letterSpacing: { value: 0.02, unit: 'em' },
    },
    { id: 'wrong', name: 'Wrong answer', mark: 'struck' },
  ],
};
```

```md
The :span[first line of treatment]{style="marker"} is :span[metformin]{style="drug"}, never :span[insulin first]{style="wrong"}.
```

All properties except `id` are optional and inherit from the surrounding text when omitted:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier used in `:span[…]{style="id"}`. May contain letters, digits, `-`, and `_`. |
| `name` | `string` | `id` | Human-readable label shown in editor UIs only. |
| `fontFamily` | `string` | surrounding text | Font family for the span. |
| `fontSize` | `Dimension` | surrounding text | Font size; `em` is relative to the surrounding text. Increasing size never changes line leading, so the baseline grid stays intact — a substantially larger size may touch the line above. |
| `fontWeight` | `number` | surrounding text | Weight for regular text inside the span (100–900, rounded to the nearest hundred); nested bold runs remain bold. |
| `italic` | `boolean` | `false` | Renders the span in italics. |
| `color` | `ColorValue` | surrounding text | Text colour for the span, including bold and italic runs inside it. Paint-only — it never affects line breaking. If a highlight style (either via `mark` or a surrounding `:mark[…]`) specifies its own text colour, that colour takes precedence. |
| `letterSpacing` | `Dimension` | none | Tracking added after every character (`em` relative to surrounding text; negative values tighten). Included in line measurement, so line breaks match painted widths exactly. |
| `textTransform` | `'none' \| 'uppercase'` | `'none'` | Setting `uppercase` converts text according to the document's language rules (for example, Turkish *i* becomes *İ*, and Greek capitals drop their accents). The underlying text stays intact: search and source maps read the original casing, and PDFs attach `/ActualText` so copying preserves what you typed. HTML and EPUB outputs contain the uppercased characters directly. |
| `smallCaps` | `boolean` | `false` | Renders the span in small capitals, matching `:smallcaps[…]`. |
| `mark` | `string` | none | Id of a [highlight style](#highlight-styles) painted alongside the span (band, line, and text colour). If the referenced id does not exist, it is dropped and no highlight is drawn. |

- **One mechanism for each job.** Character styles shape the letters; highlight styles draw bands and rules behind or across them, using the exact same engine as `:mark[…]`. For one-off formatting, keep using `:underline[…]`, `~~…~~`, and `:mark[…]`; reserve character styles for named looks your book reuses. Note that the bracket-and-bar syntax found in some other tools (`[words]|id|`) is not Postext syntax and prints literally.
- **Nesting.** A span can contain other inline markup (`:span[a **bold** word]{style="marker"}`, links, cross-references, or maths) as well as nested spans, where the innermost style wins (`:span[a :span[b]{style="drug"} c]{style="marker"}`). Spans cannot cross paragraph boundaries.
- **Where they apply.** Character styles work in paragraphs, list items, quotations, callouts, footnotes, captions, notes, table cells, and headings (whenever `headings.inlineMarks` is enabled). Running heads, tables of contents, and index entries strip the style and use the plain words. In vertical CJK text, the span flows like surrounding text and any attached highlight line runs along the right side of the characters as a side line.
- **Output formats.** Canvas, PDF, HTML, and vector exports (SVG, IDML) render any attached highlight using the same geometry as `:mark[…]`. EPUB outputs each character style as a CSS class (`pt-cs-<id>`) carrying its font, size, weight, slant, colour, tracking, and small capitals — without highlights, matching `:mark[…]`. Word exports create matching Word character styles named *Postext Style: …* (mapping highlight bands to shading and lines to Word's closest underline or strike-through), and Word import maps any character style matching a book style — or *Postext Style: …* in any supported UI language — right back to `:span`.

In the VDT, styled segments carry `charStyle: { id, style }`; their resolved font and tracking already appear in `fontString` and `tracking`, their colour in `color`, and uppercased segments keep the original letters in `sourceText`.

```ts
const resolved = resolveCharacterStylesConfig(config.characterStyles, new Set(['pen', 'struck']));
// => fills defaults and drops any `mark` referencing a missing highlight style

const minimal  = stripCharacterStylesDefaults(config.characterStyles);
// => drops static defaults; returns undefined for an empty list

const style = pickCharacterStyle(resolved, 'drug');
// => returns the `drug` style, or undefined if not declared
```

## Highlight styles

Textbooks, study guides, and annotated editions often need more than a single yellow marker — key definitions in pale green, warnings in soft coral, or hand-drawn highlighter strokes and coloured underlines. The `markStyles` property defines named styles for both `:mark[text]{style="…"}` and the `mark` property of character styles (see the document format reference for syntax and line-breaking rules).

One default style, `mark`, ships built in — a pale yellow band with square ends extending slightly past the phrase while leaving text colour unchanged — so `:mark[…]` works immediately. Declaring `markStyles` replaces that built-in list. Any `:mark` without a `style` attribute, or with an unknown id, falls back to the first style in the list (and the Sandbox flags unknown ids).

```ts
const config: PostextConfig = {
  markStyles: [
    { id: 'mark', name: 'Key idea' },
    {
      id: 'key',
      name: 'Definition',
      background: { hex: '#cdebd5', model: 'hex' },
      color: { hex: '#14532d', model: 'hex' },
    },
  ],
};
```

```md
The sun warms the sea and :mark[water rises into the air as vapour].

- :mark[Evaporation]{style="key"}: water turns into vapour.
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier referenced by `:mark[…]{style="…"}`. |
| `name` | `string` | `id` | Human-readable label shown in editor UIs only. |
| `background` | `ColorValue` | `#fff0a0` | Highlight band colour (palette-linkable). |
| `color` | `ColorValue` | surrounding text | Colour of the highlighted words. |
| `borderRadius` | `Dimension` | `0` | Corner radius at both ends of the band, clamped to half its height. Square ends (`0`) are the print convention. Up to postext 1.51 the default was `0.2em`; legacy configurations saved then whose text uses marks automatically receive `0.2em` on styles that omit `borderRadius`. |
| `paddingX` | `Dimension` | `0.15em` | Horizontal overhang extending the band past the first and last letters into adjacent space. |
| `paddingY` | `Dimension` | `0.05em` | Vertical padding above and below the text band. |
| `paddingTop`, `paddingBottom` | `Dimension` | `paddingY` | Individual top or bottom padding overriding `paddingY`. Negative values are supported: a negative `paddingTop` lowers the top edge into the letters (around `-0.35em` highlights just the lower half, like a swipe of a marker pen), while a negative `paddingBottom` lifts the bottom edge above descenders. If the resulting height collapses to zero or less, no band is painted. |
| `backgroundEnabled` | `boolean` | `true` | Whether to paint the background band. Set to `false` to keep only the highlight's `line` and text `color` — handy for custom underlines or strike-throughs. |
| `opacity` | `number` | `100` | Band opacity as a percentage (0–100). Because the band paints behind the glyphs, the letters always stay crisp at full colour. See the transparency note below. |
| `rough` | `number` | `0` | Hand-drawn roughness (0–100): `0` paints crisp straight edges, while higher values add subtle organic wobble along the top and bottom and slanted ends like a felt-tip highlighter. The wobble uses a deterministic seed derived from the mark and its position, so canvas, PDF, HTML, and vector exports render identically every time. Word exports always draw a clean band. |
| `line` | `MarkLineConfig` | none | Optional rule drawn under or through the highlighted text (see table below). |
| `decorationBreak` | `'slice' \| 'clone'` | `'slice'` | Controls how the band behaves when a highlighted phrase wraps onto multiple lines, matching CSS `box-decoration-break`. `'slice'` treats it as one continuous band cut squarely at line breaks, applying padding and rounded corners only at the true start and end. `'clone'` gives each wrapped line segment its own complete band with `paddingX` and rounded corners on both sides — ideal for display headings set on per-line colour bars. Line layout is identical either way. |

Properties of `line` (all `em` lengths are relative to the marked text's font size):

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `position` | `'under' \| 'through'` | `'under'` | Places the rule under the text (at the font's underline position) or through it (at the font's strikeout position). In CJK text, a strikeout runs along the centre axis of the em box; in vertical writing mode, an underline runs down the right side of the characters as a side line. |
| `style` | `'solid' \| 'double' \| 'dotted' \| 'dashed' \| 'wavy'` | `'solid'` | Line style. A double rule offsets its second stroke away from the glyphs; dot, dash, and wave geometry scales with the line thickness and font size. |
| `color` | `ColorValue` | marked text colour | Stroke colour of the rule. |
| `thickness` | `Dimension` | font's default | Stroke width; when unset, uses the typeface's built-in underline or strikeout thickness. |

Highlight lines continue cleanly across word spaces inside the phrase and stop neatly at the final character before a line wrap. Because they share the exact geometry used by `:underline[…]` and `~~…~~`, rules align consistently across the page.

**Transparency and print profiles.** Bands with `opacity` below 100% render as true translucency on canvas, in HTML, in digital PDFs, and in PDF/X-4. Because PDF/X-1a forbids live transparency, bands there are flattened as a tint over white paper (staying on the ink's own plate when using a spot colour). Word, SVG, and IDML exports flatten over white the same way — keep in mind that over a tinted page background or an image, a flattened tint will look different from live translucency.

**Layout and VDT representation.** All `em` lengths (`paddingX`, `paddingY`, `paddingTop`, `paddingBottom`, `borderRadius`) scale with the marked text's font size. Because the band adds zero horizontal or vertical width, adding or removing a highlight never reflows a paragraph — padding simply extends into neighbouring word spaces and leading.

In the VDT, marked segments carry `mark` (`{ style, id, start?, end?, from?, to? }`), each line stores its background bands in `highlights` (`{ x, y, width, height, color, radiusLeft, radiusRight, opacity?, rough?, seed? }`, relative to `bbox.x` and the baseline) painted beneath the text, and highlight rules are placed in `marks` with `markLine` set so renderers paint them on top.

```ts
const resolved = resolveMarkStylesConfig(config.markStyles);
// => returns the built-in `mark` style when unset, with all defaults filled

const minimal  = stripMarkStylesDefaults(config.markStyles);
// => returns undefined for the built-in default; strips static defaults

const style = pickMarkStyle(resolved, 'key');
// => returns the `key` style, or falls back to the first declared style
```

## Code listings

Technical books, tutorials, and API guides need source code that preserves exact indentation, aligns columns cleanly, and breaks gracefully across pages. The `codeStyle` property styles both fenced code blocks (```` ``` ```` and `~~~`, see [Document format › Code blocks](Document-Format#code-blocks)) and optional monospaced inline code.

Each listing is typeset line by line in a framed box using a monospaced typeface: lines are never hyphenated or justified, every space retains its exact width, and tabs advance to the next tab stop. Because code boxes share the same layout machinery as `:::callout`, long listings split cleanly between lines across columns and pages — giving each continuation its own framed box — and code blocks nested inside callouts work out of the box. Every property is optional. Since postext 1.23.

```ts
const config: PostextConfig = {
  codeStyle: {
    fontFamily: 'JetBrains Mono',
    fontSize: { value: 0.8, unit: 'em' },
    background: { hex: '#0e1116', model: 'hex' },
    color: { hex: '#d3d9df', model: 'hex' },
    padding: { top: { value: 4, unit: 'mm' }, right: { value: 5, unit: 'mm' }, bottom: { value: 4, unit: 'mm' }, left: { value: 5, unit: 'mm' } },
    borderRadius: { value: 2, unit: 'pt' },
    lineNumbers: true,
    tokens: {
      keyword: { color: { hex: '#f2b134', model: 'hex' }, bold: true },
      string: { color: { hex: '#3ddc84', model: 'hex' } },
      comment: { color: { hex: '#8a939d', model: 'hex' }, italic: true },
    },
    inline: { background: { hex: '#eef1f4', model: 'hex' } },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `blocks` | `boolean` | `true` | Parses fenced blocks as code listings. Setting `false` treats fences and their contents as ordinary Markdown (matching postext 1.22); configurations stored before 1.23 whose manuscripts contain fences load with `false` automatically (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)). |
| `indentedCode` | `boolean` | `false` | Also treats any run of lines indented by four columns (four spaces or a tab) after a blank line as a code listing, stripping four columns of indentation. Off by default because Postext manuscripts frequently use spaces for visual indentation and nested list items. |
| `fontFamily` | `string` | `'Source Code Pro'` | Typeface for code listings. Choose a monospaced face so columns stay aligned; for listings with Chinese or Japanese comments, pick a face with kanji support (such as BIZ UDGothic) where full-width characters occupy two cells cleanly. |
| `fontSize` | `Dimension` | `0.85em` | Font size for listings; `em` is relative to body text size. |
| `fontWeight` / `boldFontWeight` | `number` | `400` / `700` | Weights for regular code and bold syntax tokens. |
| `lineHeight` | `Dimension` | body grid line | Leading for code lines; `em` is relative to the code font size. When unset, code lines lock to the body baseline grid. |
| `snapToGrid` | `boolean` | `true` | Snaps the text following a listing back onto the baseline grid. Set to `false` to keep the exact `marginBottom`, matching callout behaviour. |
| `color` | `ColorValue` | body text colour | Default text colour for code and for syntax tokens without a colour of their own. |
| `backgroundEnabled` / `background` | `boolean` / `ColorValue` | `true` / `#f4f4f4` | Toggles and sets the box background fill. |
| `border` | `{ enabled, color, width }` | off, `#cccccc`, `0.5pt` | Optional box outline. |
| `borderRadius` | `Dimension` | `0` | Corner radius for the box; split continuation boxes preserve the same radius as callouts do. |
| `padding` | `{ top, right, bottom, left }` | `0.6em` each | Inner box padding; `em` is relative to the code font size. |
| `marginTop` / `marginBottom` | `Dimension` | `0.75em` | Vertical spacing above and below the listing box. |
| `span` | `'column' \| 'page'` | `'column'` | Controls whether listings stay within a single column or span all columns of a multi-column page, just like a `span: 'page'` callout. Individual fences can override this with `span=page`. |
| `tabSize` | `number` | `4` | Tab stop width in character cells (full-width characters count as two cells). Real tab characters are preserved so copied code keeps its original tabs. |
| `overflow` | `'wrap' \| 'shrink' \| 'clip'` | `'wrap'` | How to handle lines wider than the box. `'wrap'` breaks after the last fitting space or punctuation mark (falling back to a character break if needed) and indents the continuation by `wrapIndent` cells behind `wrapMarker`; split pages avoid starting with a wrapped continuation whenever another cut fits. `'shrink'` scales down the entire listing until its widest line fits (never below `minFontScale`), wrapping anything that still overflows. `'clip'` truncates characters past the inner box edge. Every triggered mode emits a `codeOverflow` warning. |
| `wrapIndent` | `number` | `2` | Indentation of wrapped continuation lines, measured in character cells. |
| `wrapMarker` | `string` | `'»'` | Glyph placed in the wrap indent, tinted in `lineNumberColor`. Excluded from copied text and marked as a PDF artifact. Set to `''` to hide it. (Avoid `↪`, which is absent from most monospaced fonts and renders as a missing-glyph box.) |
| `minFontScale` | `number` | `0.8` | Minimum scale factor applied to `fontSize` when `overflow: 'shrink'` is active. |
| `lineNumbers` | `boolean` | `false` | Displays line numbers in a left gutter before the code. Individual fences can override this with `lineNumbers`, `lineNumbers=false`, and `start=N`. Wrapped continuations stay unnumbered. Numbers live outside the text stream: the HTML viewer excludes them from selection and assistive technology, and tagged PDFs mark them as artifacts. |
| `lineNumberColor` | `ColorValue` | `#8a8a8a` | Colour for gutter line numbers and wrap markers. |
| `lineNumberGap` | `Dimension` | `1em` | Horizontal gap between the widest line number and the code column; `em` is relative to the code font size. |
| `highlightBackground` | `ColorValue` | `#fff4c2` | Full-width tint band painted behind lines singled out by a fence's `highlight="3,5-7"` attribute. |
| `keepTogether` | `boolean` | `false` | Matches callout behaviour: `false` splits tall listings between lines across columns or pages, while `true` moves the entire listing to the next column/page and only splits if it exceeds a full column's height. |
| `splitMinLines` | `number` | `2` | Minimum number of code lines kept on each side of a page or column split, preventing single-line orphans or widows. |
| `repeatTitle` | `boolean` | `false` | Repeats the listing's title at the top of each continuation box with the localised "(cont.)" suffix. |
| `continuesMarkerEnabled` / `continuesMarker` | `boolean` / `string` | `false` / "Continued" | Prints a continuation indicator below the final line of each split part that continues onto the next column or page. |
| `titleStyle` | `CalloutTitleStyleConfig` | code face, bold, 0.9× size | Typography and layout for the title bar printed when a fence specifies `title` (see [Callout styles](Configuration-Callout-Boxes#callout-styles) for available fields). |
| `label` | `CalloutLabelConfig` | none | When configured, renders the listing's title as a label tab sitting on the top edge of the box (inheriting the code font and size unless overridden). |
| `highlight` | `'builtin' \| 'none'` | `'builtin'` | Enables syntax colouring via the built-in tokenizer (and any custom registered highlighter). Set to `'none'` to render all code in plain `color`. |
| `tokens` | `Partial<Record<CodeTokenKind, { color?, bold?, italic? }>>` | a quiet palette | Per-token styling merged selectively onto the default palette (see table below). Palette-linked token colours automatically track `colorPalette` and part palettes. |
| `inline` | `InlineCodeStyleConfig` | unset | Styles backtick inline code in a code typeface (see [Inline code](#inline-code) below). When unset, inline code stays in the surrounding text face, matching pre-1.23 behaviour. |

### Syntax colouring

Postext includes a lightweight built-in tokenizer covering `js` and `ts` (`javascript`, `jsx`, `typescript`, `tsx`), `json`, `python`, `bash` (`sh`, `zsh`, `shell`), `console` (terminal transcripts), `css`, `html` and `xml` (`svg`), `markdown`, and `sql`. Listings with another language tag — or none at all — render in plain `color`.

Because the tokenizer scans the full block rather than one line at a time, multi-line strings and block comments stay highlighted accurately across line breaks. In `console` listings, any line beginning with a shell prompt (`$ `, `% `, `# `, `> `, `>>> `, or `PS …> `) is tagged `prompt` while all other lines are tagged `output`.

| Kind | Default | What it names |
| --- | --- | --- |
| `keyword` | `#8b2c8f` | Reserved keywords: `const`, `def`, `if`, `SELECT`, HTML tag names, and CSS at-rules. |
| `string` | `#3d7a2a` | Quoted strings, template literals, and attribute values. |
| `number` | `#985f00` | Numeric literals, boolean/null constants (`true`, `None`, `null`), colours, and entities. |
| `comment` | `#7a7f87`, italic | Single-line and block comments. |
| `function` | `#2b5fb4` | Function calls (identifiers followed by a parenthesis) and shell builtins. |
| `type` | `#99540a` | Type annotations, capitalised class names, and CSS selectors. |
| `operator` | code base colour | Operators, shell pipes, and redirections. |
| `punctuation` | code base colour | Brackets, braces, and separators. |
| `variable` | `#b23b2e` | Shell variables, JSON keys, CSS properties, HTML attributes, and `self`. |
| `meta` | `#985f00` | Decorators, CLI flags (`-l`, `--all`), and doctype declarations. |
| `prompt` | code base colour, bold | User-typed commands in a `console` session. |
| `output` | `#5c6168` | Program output in a `console` session. |

If you need languages beyond the built-in set — or want to plug in Shiki, Prism, or highlight.js — call `registerCodeHighlighter` at runtime. Because Postext configurations stay pure serialisable data, highlighters are registered on the engine rather than inside `codeStyle`:

```ts
import { registerCodeHighlighter } from 'postext';

// fn(code, lang) returns one array of runs per line whose texts concatenate back to that line.
registerCodeHighlighter('rust', (code) => code.split('\n').map((line) => [
  { text: line, token: line.trimStart().startsWith('//') ? 'comment' : undefined },
]));
registerCodeHighlighter('*', null); // remove a wildcard fallback highlighter
```

Precedence runs from most specific to most general: a language-specific highlighter beats a wildcard `'*'` highlighter, which in turn overrides the built-in tokenizer. Each returned run can supply either a `token` kind (styled via `tokens`) or a direct CSS hex `color`. If a highlighter returns `undefined`, throws an error, or returns runs that don't concatenate back to the original source lines, the engine safely skips it. Register your highlighters before calling layout — and if your host lays out inside a web worker (as the Sandbox does), register them inside that worker.

### Inline code

Configuring `codeStyle.inline` formats backtick spans in a monospaced typeface with an optional tinted chip-like box. Unlike chips, inline code can wrap cleanly at internal spaces or after a hyphen between a letter/digit and a letter — splitting the box cleanly with no extra marker. Spaces inside inline code always keep the code font's natural width and never stretch during justification. When `codeStyle.inline` is omitted, inline code renders in the surrounding text font.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily` | `string` | `codeStyle.fontFamily` | Typeface for inline code. |
| `fontSize` | `Dimension` | `0.9em` | Size of inline code; `em` is relative to the surrounding text. |
| `color` | `ColorValue` | surrounding text | Text colour for inline code. |
| `bold` / `italic` | `boolean` | `false` | Applies bold or italic on top of surrounding emphasis (inline code inside bold text stays bold). |
| `background` | `ColorValue` | none | Background fill painted behind the code span. |
| `borderColor` / `borderWidth` | `ColorValue` / `Dimension` | none / `0.5pt` | Optional border colour and thickness. |
| `borderRadius` | `Dimension` | `0.2em` | Corner radius; `em` is relative to the inline code font size. |
| `paddingX` / `paddingY` | `Dimension` | `0.2em` with fill or border, else `0` / `0.1em` | Padding inside the box; vertical padding paints outside the line box so leading stays unaffected. |
| `otherScripts` | `'text' \| 'code'` | `'text'` | Which font renders Arabic, Hebrew, or CJK characters inside inline code: `'text'` borrows the surrounding text font (recommended since few monospaced fonts include those scripts), while `'code'` keeps them in the code font when it has full glyph coverage. |

### How a listing is set

- **One line per source line.** Code lines are measured directly from the code font's advances rather than through the paragraph line-breaker, preserving every space run and leading indent. In right-to-left books, listings still read left to right — anchored from the far side of the box like a left-to-right quotation, with line numbers in the left gutter. In vertical books, listings follow the vertical flow (with Latin characters turned sideways) and omit line numbers.
- **Splitting across columns and pages.** Any listing taller than the remaining space breaks cleanly between lines into separate framed boxes, respecting `splitMinLines` on each side and avoiding splitting away a wrapped line's continuation whenever another break fits.
- **Outputs.** Canvas, the HTML viewer, and PDF render listings identically to layout. The HTML viewer preserves whitespace (`white-space: pre`) so copying grabs exact indentation and newlines without line numbers or wrap markers. Tagged PDFs wrap each listing in a `Code` structure element with real space glyphs and tag gutter numbers and wrap markers as artifacts. Reflowable EPUB exports `<pre><code class="language-…">` styled with `codeStyle` colours, while fixed-layout EPUB matches print.
- **Font loading.** Both the Sandbox and `configFontFamilies` automatically load the configured code face (regular and bold, upright and italic) whenever a manuscript contains a code fence or `codeStyle` is configured, and PDF export embeds every face used.

## Parts

Long books often group related chapters into named parts, each introduced by a dedicated divider page such as *"Part I — Foundations"*. The `parts` property controls how a `:::part{number="…" title="…"}` container lays out those dividers.

A part always claims a page of its own. Opening the container breaks to a fresh page matching `breakBefore.parity`, switches that page to a single column sized by `parts.margins`, overlays your `design` across the full page, and breaks again after the closing `:::` so the next chapter starts fresh. Paired with the default H1 break settings, this yields the classic bookbinding rhythm: recto part divider, blank verso, and chapter opener on the following recto.

```ts
const config: PostextConfig = {
  parts: {
    breakBefore: { parity: 'odd' },
    breakAfter: { enabled: true, parity: 'any' },
    margins: { top: { value: 9, unit: 'cm' }, left: { value: 3, unit: 'cm' }, right: { value: 3, unit: 'cm' } },
    design: {
      elements: [
        {
          kind: 'text', id: 'number', content: 'Part {numberRoman}',
          fontSize: { value: 12, unit: 'pt' }, fontWeight: 600, align: 'left',
          placement: { anchor: { to: 'page', edge: 'top-left' }, offset: { x: { value: 3, unit: 'cm' }, y: { value: 5, unit: 'cm' } }, size: { width: 'auto', height: 'auto' } },
        },
        {
          kind: 'text', id: 'title', content: '{titleText}',
          fontSize: { value: 28, unit: 'pt' }, fontWeight: 700, align: 'left', overflow: 'wrap',
          placement: { anchor: { to: '#number', edge: 'below' }, size: { width: { value: 15, unit: 'cm' }, height: 'auto' } },
        },
      ],
    },
    bodyStyle: { fontSize: { value: 11, unit: 'pt' }, numberColor: { hex: '#AA0000', model: 'hex' } },
  },
};
```

```md
:::part{number="I" title="Foundations"}
1. The lantern and its parts
2. Trimming the wick
3. Reading the weather
:::

# The lantern and its parts
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `page` | `boolean` | `true` | Controls whether `:::part` generates a divider page. When `false`, no divider page is created and the container's body is skipped, while the part's number, title, and palette still apply from the following content onward with no forced page break — ideal for screen editions via `htmlViewer.overrides.parts.page: false`. |
| `breakBefore.parity` | `HeadingBreakParity` | `'odd'` | Page parity on which the part opens. Follows the same values and blank-page ownership rules as heading [breakBefore](Configuration-Headings#break-before): a blank page added to reach parity belongs to the new part (so `{partTitle}` already reflects it), whereas the mandatory separator blank of `'always-*'` belongs to the preceding content. |
| `breakAfter.enabled` | `boolean` | `true` | Starts content after the closing fence on a new page. Set to `false` to continue immediately in the part page's single column. |
| `breakAfter.parity` | `HeadingBreakParity` | `'any'` | Parity for the page following the part. Leaving this at `'any'` lets the next chapter's own `breakBefore.parity` decide whether a blank verso is inserted. The break only fires when another block follows, so a part at the very end of a book never leaves a trailing blank page. |
| `margins` | `PageMargins` | page margins | Defines the single-column body area for blocks inside the fence. Unset sides inherit from `page.margins`, and `mirror` swaps inner and outer margins on even pages just as body pages do. |
| `design` | `DesignSlot` | empty | Visual design for the part opener. Its container is the full page **trim box**, so container anchors match `'page'` anchors and `'bleed'` extends to the bleed edge when crop marks are enabled. Because the design is purely decorative and does not push body text down, increase `margins.top` to leave clear room for it. When left empty, Postext synthesises a default `{number} {titleText}` element at the top-left of the body area using H1 typography and the H1 `numberSeparator`. |
| `versoDesign` | `DesignSlot` | empty | Optional design painted on the blank verso immediately after a part page (the back of the divider leaf), using the same trim-box container and placeholders as `design`. Leave empty for a plain blank verso. Only paints when a parity break actually leaves that verso empty — see [The verso design](#the-verso-design) below. |
| `bodyStyle.fontFamily`, `fontSize`, `lineHeight`, `color`, `textAlign` | as in `bodyText` | inherit `bodyText` | Typography for paragraphs, blockquotes, and list items inside the part container. Font weights, emphasis colours, and hyphenation inherit from `bodyText`. |
| `bodyStyle.bulletColor` | `ColorValue` | `unorderedLists.color` | Bullet colour for unordered lists inside the part. |
| `bodyStyle.numberColor` | `ColorValue` | `orderedLists.color` | Number colour for ordered lists inside the part. Ordered list numbers inside parts are always rendered in the body's bold weight so a chapter list reads naturally like a mini table of contents. |
| `bodyStyle.unorderedLists` | `UnorderedListsConfig` | — | Partial overrides layered over the document's `unorderedLists` inside the part (applied after `bulletColor`). List-wide settings cascade to levels that inherit them; entries in `levels` affect only their specific level. |
| `bodyStyle.orderedLists` | `OrderedListsConfig` | — | Partial overrides layered over the document's `orderedLists` inside the part (applied after `numberColor` and bold numbering) — for instance, setting `separator` to `'•'` with its own `separatorFontFamily` and `separatorColor` for an opener's chapter list. |

### Part design placeholders

A part's design slot resolves the standard heading placeholders using the part's own attributes:

- `{titleText}` — the `title` attribute from the fence.
- `{number}` — the raw `number` attribute exactly as written.
- `{numberDecimal}`, `{numberRoman}`, `{numberRomanLower}`, `{numberAlpha}`, `{numberAlphaLower}` — reformatted versions of `number`. Postext parses Arabic digits, Roman numerals, and Chinese numerals even when framed by words (`"IV"`, `"iv"`, `"4"`, `"４"`, `"四"`, `"卷四"`, and `"第四卷"` all yield `{numberDecimal}` = `4`), resolving to `''` for anything unrecognisable.
- `{partTitle}`, `{partNumber}`, `{chapterTitle}`, `{chapterNumber}` (referring to the chapter preceding the part), `{pageNumber}`, `{totalPages}`, `{bookTotalPages}`, document metadata placeholders, and `{attr.<key>}` (from the current chapter's H1 attributes).

### The verso design

Use `versoDesign` to decorate the back of a part-divider leaf — a full-bleed colour wash, an epigraph frame, or subtle brand artwork — whenever that verso page is left blank.

A part container does not force a blank verso on its own because `breakAfter.parity` defaults to `'any'`. To trigger `versoDesign`, either the next chapter or the part itself must require a recto:

- **Through the next chapter's heading.** With the default H1 `breakBefore` (`'always-odd'`, or `'odd'` after a recto part page), the next chapter advances to the next recto, leaving the verso blank for `versoDesign` to paint.
- **Through `parts.breakAfter: { enabled: true, parity: 'odd' }`.** The part itself guarantees the next recto regardless of heading settings — handy when chapters are normally allowed to open on either side (`breakBefore.parity: 'any'` or `breakBefore.enabled: false`).

If neither requests a recto, the next chapter begins right on the verso and `versoDesign` is skipped; if `breakAfter.enabled` is `false`, content simply continues on the part page itself. The blank verso inherits the part's palette, so `palette="band=#…"` on the `:::part` fence automatically recolours it.

```ts
parts: {
  breakBefore: { parity: 'odd' },
  breakAfter: { enabled: true, parity: 'odd' },   // guarantees a blank verso to decorate
  versoDesign: {
    elements: [{
      kind: 'box', id: 'field',
      style: { backgroundColor: { hex: '#b07d2b', model: 'hex', paletteId: 'band' } },
      placement: { anchor: { to: 'page', edge: 'top-left' }, size: { width: 'fill', height: 'fill' } },
    }],
  },
}
```

**When a part closes a chapter file.** In multi-chapter books laid out one chapter at a time (in the Sandbox or via `buildBundle`), a `:::part` container can stand alone as its own chapter file or appear at the very end of one. When the part page is the final page of that file, the following chapter automatically honours the part's remaining obligations — applying `breakAfter` before its first block and painting `versoDesign` on its opening blank verso — producing the exact same pagination as a single-file book.

Only non-placing directives (`:::numbering`, `:::space`) may trail the closing fence; any visible content belongs to the current chapter and absorbs the break there. An empty chapter file placed immediately after a part becomes that blank verso itself. Custom hosts orchestrating chapters manually get this state from `continuationAfter()`, which returns `afterPartPage: true` when a chapter ends on a part; pass it into the next chapter's `continuation`.

### The `:::part` container

Open a part with `:::part{number="…" title="…"}` and close it with a bare `:::` line. Both `number` and `title` are optional and default to `''`. Any Markdown placed inside the fence — typically an introductory summary or numbered chapter list — flows in the part page's single column using `bodyStyle` starting at `margins.top`, overflowing onto standard pages if it runs longer than one page.

An empty container (`:::part{…}` immediately followed by `:::`) is the most common pattern and still produces a full divider page; consecutive parts never merge onto one page, and a nested `:::part` is flattened into its outer part. Each part page carries `role: 'part'` (with `VDTPage.partInfo` holding the number and title), letting headers and footers target or skip it via `pages: 'part'` or `pages: 'body'`. PDF exports also add the part as a top-level outline node above its chapters.

**Per-part behaviour attributes.** Two additional attributes tune how a part affects surrounding chapters:

- **`style="<id>"`** applies one of the book's chapter styles to every chapter in the part (see *A part in a chapter style* below).
- **`page=false`** (also `no`, `0`, or `off`) suppresses the divider page for this single part — matching `parts.page: false` locally. Its body is omitted, and its number, title, palette, and chapter style take effect from the next block onward with no page break, which is useful for back matter that shouldn't have a standalone divider. Note that this attribute can only disable a divider page; if `parts.page` is already `false`, no fence can re-enable one.

**Section palettes (`palette`).** Give any part its own colour identity with `palette="<id>=<hex>[, <id>=<hex>…]"`, such as `:::part{number="II" title="…" palette="band=#f6c297"}`. Pairs can be separated by commas, semicolons, or spaces; use `=` or `:` between id and colour, with or without a leading `#`.

From the part page onward — right up to the next part — every design colour linked to an overridden palette id (in headers, footers, chapter-opener bands, part designs, and verso designs) switches to the part's colour without needing duplicate templates. The text flow follows automatically: any flow colour matching the base value of an overridden palette entry switches too, covering headings, bold/italic/reference colours, list bullets and numbers, caption labels and bars, table text/rules/fills (header, body, zebra rows, and individual cell fills), callout boxes (background, border, stripe, title), and chips (fill, border, text). Inline swatches always preserve their literal written colour.

Because a part remains active after its fence closes, `{partTitle}`, `{partNumber}`, and its palette persist into every following chapter — including standalone chapter builds via `continuation.part` reported by `continuationAfter()` — so later chapters display the same running heads and section colours as the first.

**When two palette entries share the same base colour.** Even if two entries start with the same hex value (say `#1a1a1a`), overriding only one — or giving them different values in a part — still keeps them distinct in most places because Postext tracks which setting produced each colour:

- **Block text roles:** body text colour, bold, italic, and reference colours, list markers (bullets or numbers), and number separators are all distinguished. If `bodyText.color` links to `ink` and `bodyText.boldColor` links to `accent` (both `#1a1a1a`), then `palette="accent=#b8413d"` recolours bold words without touching body text; linking `unorderedLists.color` to `accent` recolours only bullets.
- **Headings:** each heading level and each heading style with its own colour is tracked independently.
- **Tables of contents:** entry text, numbers, page numbers, and subtitles are each tracked separately.
- **Callouts:** within each callout style, fills (background, stripe, label tab), borders, rules (marker and label), and text (title, icon, marker glyph, label) are all kept distinct.
- **Tables, chips, and captions:** every colour of each named table style (separate from `tableStyle`), chip style, and per-resource caption style (separate from `captionStyle`) is resolved independently, and individual cell fills follow their own palette links.

The only remaining case resolved purely by value is when two different settings control the same block-text role — for example, `bodyText.color`, `bodyText.blockquote.color`, a paragraph style's `color`, and a callout style's `body.color`. If two of those link to different palette entries that share an identical base hex and a part diverges them, the overridden value wins (or the last one written if both are overridden). Give such entries distinct base colours if you want them to diverge cleanly.

```ts
const resolved = resolvePartsConfig(config.parts, resolvedPage, resolvedBodyText, resolvedUnorderedLists, resolvedOrderedLists);
// => fills margins from page config and bodyStyle from body and list configs

const minimal = stripPartsDefaults(config.parts);
// => returns undefined when only static defaults remain
```

## Heading styles

Not every top-level section in a book behaves like a regular chapter. Front matter might run in a single wide column with Roman folios and steel-blue rules inside an otherwise two-column manual; an appendix needs lettered numbering; a full-bleed map or plate shouldn't hijack the running header. The `headingStyles` property declares named styles applied to any heading via `# Title {style="<id>"}`.

A heading style operates at two levels at once:

1. **The heading itself:** overrides any level setting except `level` — typeface, size, colour, `breakBefore`, `span`, `advancedDesign`, `textTransform`, `hidden`, `numberingTemplate`, and more.
2. **The section it opens:** sets custom running heads, margins, column layout, body typography, and palette for every page until the next heading of the same or higher level (or any heading when `sectionEnd: 'heading'` is set).

```ts
const config: PostextConfig = {
  headingStyles: [
    {
      id: 'front-matter',
      numbered: false,
      breakBefore: { enabled: true, parity: 'odd' },
      span: 'page',
      advancedDesign: { enabled: true, minHeight: { value: 52, unit: 'mm' }, slot: { elements: [/* bands, `{titleText}` */] } },
      header: { elements: [/* folio | rule | `{title}. {subtitle}` */] },
      margins: { left: { value: 50, unit: 'mm' }, right: { value: 17, unit: 'mm' } },
      layout: { layoutType: 'single' },
      bodyStyle: { fontSize: { value: 10.5, unit: 'pt' }, textAlign: 'justify' },
      palette: { band: '#547396' },
    },
  ],
};
```

```md
# Preface {style="front-matter"}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | — | Identifier referenced by `{style="…"}` on a heading line. Unknown ids leave the heading styled normally. |
| `name` | `string` | `id` | Human-readable label shown in editor UIs only. |
| `numbered` | `boolean` | `true` | Controls whether the heading increments its level counter (feeding `numberingTemplate`, resource counters such as `{h1}`, the `{chapterNumber}` ordinal, and TOC numbers). Set to `false` for prefaces, contributor lists, or indexes so the first real chapter still starts at 1 and `{chapterNumber}` stays blank on unnumbered pages. |
| `toc` | `boolean` | `true` | Whether `:::toc` includes headings of this style. Individual headings can override this with `{toc="false"}` or `{toc="true"}`. |
| `runningChapter` | `boolean` | `true` | Controls whether a level-1 heading updates the running chapter tracked by `{chapterTitle}`, `{chapterNumber}`, `{attr.<key>}`, and their `…AtTop` variants. Set to `false` for plates, maps, or inserts styled as H1 mid-chapter: running heads skip right over it (even on its own page), keep naming the interrupted chapter, and set no `h1` guide word. The heading still counts if `numbered` is true (and its own design can still read its own `{chapterNumber}`) and still appears in `:::toc` if `toc` is true; pairing `runningChapter: false` with `toc: false` also omits it from PDF bookmarks. Ignored on levels other than H1. Leave at `true` for prefaces or prologues with `numbered: false`, which are genuine chapters of their own. Note that this option only affects chapter placeholders — the style still opens its own section, so pages up to the next H1 inherit this style's headers, margins, columns, body style, and palette (falling back to document defaults rather than the interrupted section's). In chapter-by-chapter builds, running heads do not carry across files, so a plate opening a file shows blank chapter placeholders until the first chapter heading. |
| `sectionEnd` | `'level' \| 'heading'` | `'level'` | Determines when the section opened by this style ends. `'level'` closes at the next heading of the same or higher level; `'heading'` closes at the very next heading of any level. Ideal for a cover or title page set as the book's sole level-1 heading above level-2 chapters so its blank headers, margins, and palette stop at the first chapter instead of leaking across the book. Does not alter the heading's own design, numbering, or running chapter. See the example below. Since postext 1.45. |
| level fields | as in `headings.levels[]` | level defaults | Any of `fontFamily`, `figureStyle`, `fontSize`, `lineHeight`, `fontWeight`, `italic`, `color`, `marginTop`, `marginBottom`, `snapToGrid`, `regainGrid`, `snapTopToGrid`, `numberSeparator`, `numberPosition`, `breakBefore`, `span`, `spanBreak`, `advancedDesign`, `textTransform`, `letterSpacing`, `lineSpan`, `indent`, `firstLineIndent`, `jidori`, `dropCap`, and `hidden` override the corresponding level setting (set `dropCap: false` to disable a level's drop cap). `breakBefore` merges field by field: setting only `parity` keeps the level's `enabled` flag, and setting only `enabled: true` keeps its parity (up to postext 1.4, omitted fields reset to the no-break default). A `figureStyle` set here applies to the font family of the level where the style is used (see [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles)). |
| `numberingTemplate` | `string` | level template | Replaces the level's numbering template using the same tokens as [`levels[].numberingTemplate`](Configuration-Headings#per-level-overrides). Because the underlying counter is still shared with the level, an appendix template like `'Appendix {1:A}'` following five chapters would print *Appendix F* unless you reset the count with `{startAt=1}` on the first appendix. Setting `''` suppresses the printed number while still incrementing the counter (omitting even the default chapter ordinal in `:::toc` and `{chapterNumber}`). The formatted number appears in the flow, `{number}` design placeholders, `:::toc`, and `{chapterNumber}`. |
| `header`, `footer` | `DesignSlot` | document slots | Replaces the document's `header` or `footer` on every page in this section (element-level `parity` and `pages` filters still apply). Pass an empty slot (`{ elements: [] }`) to suppress running heads entirely. |
| `margins` | `PageMargins` | page margins | Overrides the body margins for the section; unset sides inherit from `page.margins`, including `mirror`. Because geometry applies to whole pages opened by the section, pair this with `breakBefore`. |
| `layout` | `LayoutConfig` | `layout` | Overrides column layout (`layoutType`, `gutterWidth`, and so on) — for example, setting a single wide column for a preface inside a two-column book. Its `columnRule` paints on section pages, inheriting any unset sub-fields from the document's `layout.columnRule` so changing column count alone preserves your rule (see [Column rule](Configuration-Page-and-Layout#column-rule)). |
| `bodyStyle` | `PartsBodyStyleConfig` | inherit `bodyText` | Overrides typography for paragraphs, blockquotes, and lists throughout the section — accepting the exact same fields as [`parts.bodyStyle`](#parts). |
| `palette` | `Record<string, string>` | `{}` | Section-scoped palette overrides (id → hex) layered over the current part's palette, using the exact same rules and reach as a part's `palette` attribute: both design slots (headers, footers, opener bands) and matching flow colours (headings, emphasis, references, list markers, captions, tables, callouts, and chips, including the shared-base-colour disambiguation rules in [The `:::part` container](#the-part-container)) switch automatically while inline swatches keep their literal colours. Paper colour follows too: if `page.backgroundColor` links to an overridden entry (or matches its base value when unlinked), section pages take the new paper tint — handy for salmon financial pages in a newspaper. Since postext 1.18. When `page.backgroundColor` is explicitly linked to a palette entry, it follows only that entry and ignores overrides to other entries that happen to share the same base hex (since postext 1.82.1). |

**Ending a section cleanly.** Normally, a styled section ends at the next heading of the same or higher level: an unstyled `#` restores document defaults, while another styled `#` starts its own section. Any parity blanks belonging to the section inherit its styling.

When a book has only one level-1 heading (such as a cover page) followed by level-2 chapters, set `sectionEnd: 'heading'` so the section closes as soon as the first chapter opens:

```ts
headingStyles: [
  { id: 'cover', numbered: false, toc: false, header: { elements: [] }, footer: { elements: [] }, sectionEnd: 'heading' },
],
```

```md
# The Lighthouse Keeper {style="cover"}

## The lamp room

…
```

Here the cover prints without headers or footers, and document running heads return cleanly from *The lamp room* onward. With the default `'level'`, the cover section would remain active until another level-1 heading appeared — stripping running heads from the entire book.

**Manual page breaks vs. `breakBefore`.** A heading style inherits its level's `breakBefore` (level 1 defaults to `{ enabled: true, parity: 'always-odd' }`), and the heading enforces it even immediately after a `:::pagebreak`. First the manual break advances to a new page; then the heading enforces its parity rule on top of it — adding a blank verso if `'odd'` lands on an even page, or making the manual break redundant under `'always-odd'`.

If a styled heading should land right on the page opened by a manual `:::pagebreak` (such as a contents page right after a title page), turn off `breakBefore`:

```ts
headingStyles: [
  // Starts directly on the page opened by a preceding `:::pagebreak`.
  { id: 'contents', numbered: false, toc: false, breakBefore: { enabled: false } },
],
```

Conversely, if you simply want the heading on a fresh page without enforcing recto/verso parity, set `breakBefore: { parity: 'any' }` and skip the manual `:::pagebreak`.

**Which section owns a page.** Running heads and palettes are resolved per page, taking the section active after the *last* section change on that page. If two short sections begin on the same page — such as brief alphabetical letters in a dictionary — the page adopts the later section's headers and palette; if a styled section ends mid-page at an unstyled heading, the page reverts to document defaults. `{chapterTitle}` follows the same rule, showing the last chapter opened on the page.

Blank pages follow the same ownership rules as [chapter titles](Configuration-Headings#blank-page-ownership): a parity blank (`blankForParity`) belongs to the upcoming section, while a forced separator blank (`blankForForce`, from `'always-odd'` or `'always-even'`) belongs to the preceding section. A part divider always closes any open section.

```md
# A {style="letter"}

Aardvark, abacus.

# B {style="letter"}

Babble, badger… (runs on to the next page)
```

Because both `A` and `B` open on page 1, page 1 uses the `B` section's running heads (any thumb tab displays `"B"`, and no page displays `"A"`). Add `breakBefore` to the style whenever each section needs its own page and tab.

**Appendices, silent dedications, and mid-chapter plates.** You can combine `numberingTemplate`, `hidden`, `numbered`, `toc`, and `runningChapter` to handle common front- and back-matter patterns cleanly:

```ts
headingStyles: [
  { id: 'appendix', numberingTemplate: 'Appendix {1:A}' },
  { id: 'silent', hidden: true, numbered: false },
],
```

```md
# Dedication {style="silent"}

For M., who read every draft.

# Method

…

# Survey instrument {style="appendix" startAt=1}

# Raw data {style="appendix"}
```

With `numberingTemplate: '{1}.'` on level 1, chapters print as *1.*, *2.*…, while the appendices print as *Appendix A* and *Appendix B*. The dedication opens its own page via level 1's `breakBefore`, prints only its body text, and still appears as *Dedication* in `:::toc`, `{chapterTitle}`, and the PDF outline (add `toc: false` to omit it from the contents). A mid-chapter plate or map needs the inverse: `runningChapter: false` (typically with `numbered: false` and `toc: false`) so running heads keep naming the chapter it interrupts.

```ts
const resolved = resolveHeadingStylesConfig(config.headingStyles, resolvedPage, resolvedBodyText, resolvedUnorderedLists, resolvedOrderedLists);
// => normalises level overrides and fills margins and bodyStyle from document defaults

const minimal = stripHeadingStylesDefaults(config.headingStyles);
// => returns undefined when no styles remain
```

## Chapter styles

Some publications vary their layout substantially from one chapter to the next — two-column appendices set in tighter type, a colour-coded reference section, or a glossary with dedicated running heads. Define those variations as **chapter styles**, then opt any chapter into a style in its YAML front matter:

```ts
interface ChapterStyleConfig {
  id: string;              // Identifier referenced in a chapter's front matter.
  name?: string;           // Human-readable label shown in the UI.
  config: ConfigOverride;  // Configuration settings overridden by this style.
}
```

```ts
chapterStyles: [
  {
    id: 'appendix',
    name: 'Appendix',
    config: {
      layout: { layoutType: 'double' },
      page: { margins: { left: { value: 15, unit: 'mm' }, right: { value: 15, unit: 'mm' } } },
      bodyText: { fontSize: { value: 9, unit: 'pt' } },
      header: { elements: [] },
    },
  },
],
```

```markdown
---
chapterStyle: appendix
---
# Appendix A
```

**How overrides merge.** A chapter style's `config` layers on top of the book's base configuration using the same rules as a language layer (see `mergeConfigLayers`): objects merge key by key, colours and dimensions replace whole, arrays of named styles merge entry by entry on `id`, and `null` removes an inherited book setting. Anything a style omits stays inherited from the book.

That lets chapters freely vary columns, margins, typography, paragraph/heading/callout styles, colours, inks, running heads, and folio formats. Truly book-wide settings — trim size, resolution, crop marks and binding on `page`, document language and writing direction, numerals, registered fonts and symbol font, resource types, print production, PDF generation, viewers, and preflight checks — remain locked to the book. If a chapter style sets any of those, Postext ignores them and reports a `chapterStyleBookSetting` configuration warning (in the Sandbox, editing one of those controls updates the book directly).

**Pagination and outputs.** Page numbers, heading counters, footnotes, and tables of contents flow continuously across chapter styles without interruption. Every output honours them: canvas, PDF, EPUB, HTML, multi-chapter bundles (`buildBundle`), and standalone chapters laid out via `buildDocument` (since the engine reads `chapterStyle:` directly from the chapter's front matter). In multi-chapter books, only the first chapter's front matter defines book metadata; subsequent chapters ignore other front-matter keys except `chapterStyle:`. Heading `{style="…"}` sections continue to layer cleanly on top of a chapter's style.

Word export supports chapter styles too. In formatted `.docx` output, each chapter becomes a Word section carrying its style's margins, columns, and folio format; any paragraph or character style altered by the chapter style gets a dedicated variant named after it (such as *Normal (Appendix)*) so round-tripping through Word preserves both `chapterStyle:` and `:::part` lines intact. Semantic `.docx` exports keep their plain A4 page and only split styles whose visual design diverges. The Sandbox's whole-book HTML viewer also renders each chapter in its style, and hosts laying out a full book in one document can supply chapter boundaries via `content.chapters` so the engine groups consecutive chapters sharing a style and breaks to a fresh page when the style changes.

**Working with chapter styles in the Sandbox.** Use the chapter style switcher at the top of the Design panel (next to the language switcher in multilingual books) to choose whether you're editing the base book or a specific chapter style. While editing a style, the panel previews it layered over the book and saves only your diffs into the style; controls directly below let you rename or delete the style, return to the book, or pick **New chapter style**. Any overridden field displays a marker with a quick menu to reset it to the book's value or promote it back into the book.

Assign styles to individual chapters from their menu in the Chapters panel, which writes the `chapterStyle:` line and badges the chapter row with the style name (chapters inheriting a style from their part display that style on their row with *"The part's style: …"* at the top of the menu). In multilingual books, chapter styles live in whichever layer the panel is currently editing — shared across all languages or scoped to the active edition.

### A part in a chapter style

To apply a single chapter style across an entire part without tagging every chapter's front matter, add `style` to the opening `:::part` fence. That style applies to the chapter opened by the fence and every subsequent chapter until the next part:

```markdown
:::part{number="IV" title="Appendices" style="appendix"}
:::

# Appendix A
```

A chapter's own `chapterStyle:` front matter always overrides its part's style, and a part without `style` returns chapters to the book's base configuration.

Place a styled `:::part` fence at the top of the chapter that opens the part, before its heading. Placing it mid-chapter after body text has started emits a `partStyleMidChapter` warning and defers the style until the following chapter. Standalone chapter builds inherit their part's style through `continuation.part.style` (returned by `continuationAfter()`), just like part titles and palettes.

If `chapterStyle:` or a part references an id not declared in `chapterStyles`, Postext raises a `chapterStyleUnknown` warning and falls back to the book's base settings. Note that the mid-chapter `::section{style="…"}` directive from postext 1.78 is no longer supported: its content stays in the current chapter's style and raises `partStyleMidChapter` — split that passage into its own chapter inside a styled part or give it a `chapterStyle:` header instead.

---

← [Configuration: resources, tables, captions, diagrams and videos](Configuration-Resources) · [Configuration: callout boxes](Configuration-Callout-Boxes) →
