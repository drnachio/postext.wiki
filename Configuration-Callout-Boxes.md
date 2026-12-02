# Configuration: callout boxes

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-callouts-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-callouts-en.mdx) (updated 2026-11-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-callouts), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Callout styles

The `calloutStyles` property declares the named box styles a document applies with a `:::callout{type="…"}` container — notes, tips, warnings, learning objectives, any content set apart from the running text in a tinted or bordered box. One neutral style, `note`, ships by default (light grey background, no border, no stripe, no icon, no title), so `:::callout` works without any configuration; declaring `calloutStyles` replaces that default list.

```ts
const config: PostextConfig = {
  calloutStyles: [
    { id: 'note', name: 'Note' },
    {
      id: 'objectives',
      name: 'Learning objectives',
      title: 'Objectives',
      stripe: { enabled: true, side: 'left' },
      icon: { kind: 'glyph', glyph: '✓' },
      titleStyle: { textTransform: 'uppercase' },
      lists: { bulletChar: '–' },
    },
    {
      id: 'warning',
      title: 'Warning',
      backgroundEnabled: false,
      border: { enabled: true, color: { hex: '#AA0000', model: 'hex' }, width: { value: 1, unit: 'pt' } },
      borderRadius: { value: 1, unit: 'mm' },
      titleStyle: { color: { hex: '#AA0000', model: 'hex' } },
    },
  ],
};
```

```md
:::callout{type="objectives"}
- Describe the parts of the lantern.
- Trim the wick at dusk.
:::

:::callout{type="warning" title="Do not touch the lens"}
The glass stays hot for an hour after the flame is out.
:::
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | — | Identifier selected by `:::callout{type="…"}`. A fence with an unknown or missing `type` uses the first configured style (the sandbox flags unknown types). |
| `name` | `string` | `id` | Human-readable name (editor UI only). |
| `extends` | `string` | — | The id of another style this one is based on: every field it leaves unset comes from that style. See [Styles based on another](#styles-based-on-another). |
| `title` | `string` | `''` | Default title text; empty means no title. The fence `title` attribute overrides it per instance. |
| `span` | `'column' \| 'page' \| 'side'` | `'column'` | Horizontal extent: the column, the full content width, or the float-only side column of a one-and-a-half layout (`layout.sideColumnRole: 'floats'`) — the box then leaves the flow and stacks in that column beside the text it interrupts. Overridable per instance with the `span` attribute. In multi-column layouts a `'page'` box becomes a *span block*: it splits the page into column bands and sits in its own full-width column (see the container section below). A side box that its page's side column cannot hold moves to the side column of the next page; if the chapter (or the document) ends first, each box still waiting is set in the side column of a page after the text, in the order of their fences, and the build reports it (`afterText`; up to postext 1.24 the boxes after the first such page were dropped). |
| `columns` | `number` | `1` | How many adjacent columns a floated box (`placement` `'auto'`, `'top'` or `'bottom'`, with `span: 'column'`) takes, as `placement.columns` does for a figure: a story's box across three of a newspaper's five columns. As many columns as the page has, or more, make it a page-wide box. A box set in the flow (`'here'`) keeps to its column. Overridable per instance with the `columns` attribute. Since postext 1.18. |
| `placement` | `'here' \| 'auto' \| 'top' \| 'bottom' \| 'fixed'` | `'here'` | Where the box goes. `'here'` sets it inline in the flow; `'top'` / `'bottom'` **float** it like a resource (`'auto'` takes whichever band is free first, head or foot) — it leaves the flow where it occurs and takes the first free band at or after that point (the foot of the current page, or the head / foot of the next page the flow opens), and the text after it fills the page around it; `'fixed'` anchors it at page coordinates through `fixed` below, out of the column flow. See the container section for the details. Overridable per instance with the `placement` attribute. |
| `sideAtColumnEnd` | `'before' \| 'after'` | `'before'` | Where a side box (`span: 'side'`) stands when the text after its fence does not go on in the same column: the column has no room left for it, or the break rules send it on (a paragraph the widow and orphan rules move whole, a heading kept with its text). `'before'` keeps it at its fence, on that page, beside the text before it, sliding up from the column's foot when it does not fit below the fence: the place for a gloss written after the passage it explains. `'after'` sets it level with the first line of the text after the fence, in the side column of the page where that text goes on: the place for a line number or a marginal heading written before its line. When the text goes on in the same column, both set the box at its fence. A box with nothing after it in its chapter stays with the text before it either way, and side boxes fenced one after another keep their order. Up to postext 1.4 every side box behaved as `'before'`, which stays the default: a style for glosses keeps its boxes on the page of the passage they explain. |
| `fixed` | `{ anchor?, offset? }` | `{ anchor: { to: 'container', edge: 'bottom-left' } }` | Position of a `'fixed'` box: an `ElementAnchor` (`to`: `'container'` = the page content area, mirrored on even pages; `'page'` = the trim box; `'bleed'` = the bleed box; `edge`: one of the nine container edges) plus an optional `offset` (`x` / `y` dimensions). |
| `floatBarrier` | `boolean` | `false` | Make the box a float barrier: every figure or table referenced before it is placed before it — in the page's free slots, else on pages opened ahead of the box — so no float escapes past a chapter's closing box (a "key points" summary, typically). Chapter openers, `:::part` and the end of the document are always barriers. |
| A `span: 'page'` box on a multi-column page cuts the band under the text it follows; a full-width figure referenced before it takes that cut first — the text is levelled, the figure sits right where it ended, and the box goes on below it (or to the next page when it no longer fits). A figure too tall to follow the levelled text opens the next page instead, with the box after it, and the band it left still ends level. A splittable box (`keepTogether: false`) opens under the text and figure with as many items as fit, the rest continuing on the next page. |  |  |  |
| `width` | `'fill' \| 'auto'` | `'fill'` | `'fill'` spans the available width; `'auto'` shrink-wraps the title (badge use) and ignores the children. |
| `backgroundEnabled` / `background` | `boolean` / `ColorValue` | `true` / `#f4f4f4` | Box fill. |
| `border` | `{ enabled, color, width, sides }` | `false`, `#cccccc`, `0.5pt` | Box outline, stroked inside the box edge as a box element's border is (see [Box elements](Configuration-Headers-and-Footers#box-elements)). Since postext 1.48, `sides` gives each side (`top`, `right`, `bottom`, `left`) its own `{ enabled?, color?, width? }` over the whole border's values: a rule over the box only, a heavier foot (see [Corners, sides and joined tabs](#corners-sides-and-joined-tabs)). |
| `borderRadius` | `Dimension \| { topLeft?, topRight?, bottomRight?, bottomLeft? }` | `0` | Corner radius of the background / border (clamped to half the box's width and height). The stripe follows it: on a rounded box the stripe is clipped to the rounded frame, as CSS clips a `border-left` to `border-radius`. The `label` tab keeps square corners, unless it is joined to the box. Since postext 1.48 it takes one radius per corner, a corner left out of the object being square: a box rounded on its two top corners only. |
| `padding` | `{ top, right, bottom, left }` | `0.75em` each | Inset between the box edge and its content. `em` values are relative to the callout body size. |
| `stripe` | `{ enabled, side, width, color }` | `false`, `'left'`, `1.5em`, main colour | Solid band along one edge. A `'left'` / `'right'` stripe narrows the content; a `'top'` stripe pushes it down. `'left'` and `'right'` are sides of the body flow (in a right-to-left book `'left'` is the sheet's right); `'start'` and `'end'` follow the box's own direction, so a `:::callout{dir=ltr}` in an Arabic book puts a `'start'` stripe on its left. On a box with a `borderRadius` its outer corners are rounded with the frame's (up to postext 1.4 they stayed square and stuck out past the rounding). |
| `icon` | `{ kind, glyph, resourceId, fontFamily, fontWeight, size, width, color, align, position, cornerSide, shape, strokeWidth, tint }` | `'none'`, headings font, `400`, `1.5em`, main colour, `'top'`, `'inline'`, `'right'` | A text glyph (`kind: 'glyph'`) or a bitmap / SVG resource (`kind: 'resource'` + `resourceId`) beside the content. With a side stripe the icon is centred over the stripe; otherwise it reserves its own column (`size` + `titleStyle.gap`). `align: 'center'` centres it vertically on the content. A resource image is fitted inside the square keeping its aspect ratio — or inside a `width` × `size` box when `width` is set (a wide strip of icons); an icon taller than the content grows the box to fit it (and, with `align: 'center'`, centres the content on it). `position: 'corner'` hangs the icon on a top corner as a badge, half of it past the border, taking no room from the content; a wide icon (`width`) is centred on the corner by the width it is drawn at, and on the left corner the title starts past its inner half (up to postext 1.4 it was placed by its height, so a wide strip hung past the box and over the title); `cornerSide` picks the corner — `'right'` / `'left'`; `'outer'` / `'inner'`, which follow the page parity of mirrored margins (outer = right on a recto, left on a verso); or `'start'` / `'end'`, which follow the box's own direction, as a stripe's do. Since postext 1.52 `kind: 'shape'` draws the icon instead: a `shape: 'ring'` (default) or `'dot'` `size` across in `color`, the ring's line `strokeWidth` wide (an eighth of `size` by default), with no font or picture needed and the same in every output. `tint` paints a resource picture in one colour: `true` in `color`, or a colour of its own (a palette colour follows the palette), so one ring picture serves every colour of a book. An icon needs no label or title: a box with an `icon` and no `label` shows it in its column or, with `position: 'corner'`, as a badge on its corner. |
| `marker` | `{ kind, glyph, resourceId, fontFamily, fontWeight, size, color, align, gap, rule, shape, strokeWidth, tint }` | `'none'`, headings font, `400`, `1.5em`, main colour, `'center'`, `0.5em`, rule off (`0.5pt`, main colour, length `0`) | A second icon drawn *outside* the box, in a column on its left, with an optional vertical `rule` between it and the box — the "tap here" hand beside a self-assessment badge. The frame becomes `[marker][rule][gap][box]` and as tall as the tallest of the three; `align` centres them on each other or top-aligns them. `rule.length` is a minimum: the rule always spans at least the box height. The marker takes `kind: 'shape'`, `shape`, `strokeWidth` and `tint` as the icon does. |
| `titleStyle` | `{ fontFamily, fontSize, fontWeight, italic, color, textTransform, gap, letterSpacing, indent, lineHeight }` | headings font, body size, `700`, `false`, main colour, `'none'`, `0.5em`, `0`, `0`, `1.2em` | Title typography. `gap` is the space between the title and the first child (and the icon column gap). `lineHeight` is the leading of the title's lines, `em` counting the title's own size; the baseline sits 0.8 of it down each line, as in running text, so a title on the body leading (`lineHeight: 12pt` over a 12 pt grid) keeps a box a whole number of lines and its title on the grid, where the default 1.2 em adds a fraction of a line to every box. `textTransform: 'uppercase'` is length-preserving. `letterSpacing` tracks the title (canvas `letterSpacing` / PDF `Tc`); `indent` pushes it right of the box's inner edge. A corner badge hanging on the title's side (the left corner) reserves its own room first — the badge's inner half plus `gap` — so the title clears it whichever page it lands on; `indent` only adds beyond that. A negative `letterSpacing` tightens the title and the box measures it that way; a title in a joining script (Arabic) stays untracked. |
| `body` | `{ fontFamily, fontSize, lineHeight, color, boldColor, italicColor, fontWeight, boldFontWeight, italic, smallCaps, letterSpacing, textAlign, hyphenation, paragraphSpacing, firstLineIndent, hangingIndent, tabStops, tabInterval }` | inherits `bodyText`; `italic` / `smallCaps` `false` | Typography of the paragraphs and list items inside the box. Every field inherits the body text when unset; `italicColor` sets the colour of italic runs (a pull quote in italics in the box's colour). `fontWeight` / `boldFontWeight` set the weights of the regular and bold runs; `italic` sets the box in italics, with `*…*` runs turning upright; `smallCaps` sets it in small capitals; `tabStops` and `tabInterval` replace the body's inside the box (see [Tab stops](Configuration-Text#tab-stops)). See [Typography inside a box](#typography-inside-a-box) for what else the box's text takes. Since postext 1.42, `letterSpacing` tracks the box's paragraphs and list items. In `em` it counts the body size and a negative value tightens. It is measured into the lines, so a box set a few per cent tight breaks where the source's lines do; a paragraph in a `:::paragraphs` fence keeps its style's own tracking. A frame of this style takes it too. Since postext 1.71, `hangingIndent` hangs the box's paragraphs (see [Typography inside a box](#typography-inside-a-box)): a length sets the turnovers that far in, as a paragraph style's `hangingIndent`, and `true` reads `firstLineIndent` as the indent of every line but the first, as `bodyText.hangingIndent` does. |
| `lists` | `{ bulletChar, color, indent, gap, itemSpacing, bulletFontSize, bulletFontWeight, bulletFontFamily, marginTop, marginBottom }` | inherits `unorderedLists` | List typography inside the box (`color`, `indent`, `gap` and `itemSpacing` also apply to ordered lists). `bulletFontSize` / `bulletFontWeight` set the bullet glyph in the box's body face at that size and weight (a heavy coloured bullet). `bulletFontFamily` sets the bullets in a face of their own, such as a symbol face. Unset, a list with a face of its own (`unorderedLists.fontFamily` or a level's `fontFamily`) keeps it for its bullets in the box too. `marginTop` / `marginBottom` set the space above and below the box's lists, ordered ones too; unset, the document's list margins apply. |
| `label` | `{ fontFamily, fontSize, fontWeight, color, background, position, height, paddingX, offset, inset, icon, rule, joined, fillet, borderRadius, ownBackground }` | unset (no tab) | A tab on the box's top edge that prints the fence's `label` attribute — the number of a numbered box ("BOX 1-1"). It hugs the `position` corner (`'top-right'` / `'top-left'`, or `'top-start'` / `'top-end'` in the box's own direction, as a stripe's `'start'` / `'end'`), inset by `inset`, rises `offset` above the box top (that room is part of the block, on top of `marginTop`, so the tab keeps it at a column head too), is `height` tall with `paddingX` on each side of the text, and may carry an `icon` resource beside it (`{ resourceId, width, gap }`, on the side away from the corner) and a `rule` (`{ enabled, color, width }`) along the top edge from the far corner up to it. Defaults: headings font, body size, `700`, white on the main colour, `1.4em` tall, `0.6em` padding, no offset or inset, a picture `1em` wide and `0.3em` away. The tab is its own shape standing on the frame, so it keeps square corners whatever the box's `borderRadius`; with `joined: true` (since postext 1.48) the tab and the box are one outline instead, and `fillet` rounds the inside corners where they meet. The `bottom-right`, `bottom-left`, `bottom-start` and `bottom-end` positions (since postext 1.48) hang the tab from the box's foot, its `rule` along the foot. Since postext 1.48 the icon can also be a character of a font, `icon.kind: 'glyph'` (see [A glyph on the tab](#a-glyph-on-the-tab)). Since postext 1.42, `icon.placement: 'inside'` sets the picture in the tab, at its start before the words (the right end in a box set right to left), `gap` away from them: the tab is as wide as the picture, the gap, the words and the padding, and the picture, fitted to `icon.width` and the tab's height, is centred on it. The picture keeps its own colours, so a white ring on a coloured tab and a coloured ring on a white one are two resources, one in each style. `'beside'`, the default, sets the picture outside the tab's edge. Since postext 1.43, `icon.tint: true` paints the picture in the tab's `color` instead of its own colours: only its shape is painted, in the colour of the words, so one ring serves every tint of a book. A picture with no transparency becomes a plain rectangle. In the PDF an SVG keeps its edges and a bitmap is cut where it is half transparent; a print master (`svg.pdfFileId`) is not used, since a PDF page cannot be recoloured. Since postext 1.52 the tab's icon can be drawn too, `icon: { kind: 'shape', shape: 'ring' }` (or `'dot'`), as large as a glyph at `scale` of the words' size, in its `color` (the words' by default), beside or inside the tab; and `icon.tint` takes a colour of its own as well as `true`, so a coloured ring stands before black words. |
| `columnGap` | `Dimension` | `1.5em` | Gap between the columns of a `:::columns` group inside the box (see the container section below). |
| `marginTop` / `marginBottom` | `Dimension` | `0.75em` / `0.75em` | Space above the box (collapses with the previous block's margin) and minimum space below it (the exact space with `snapToGrid: false`). A floated box (`placement: 'top'`, `'bottom'` or `'auto'`) keeps the float gap, one body line, between its band and the text; a `marginBottom` wider than that sets the space under a box in a top band, and a wider `marginTop` the space over a box in a bottom band, rounded up to the grid with the band. Up to postext 1.4 a floated box ignored its margins. |
| `snapToGrid` | `boolean` | `true` | When `true` the flow after the box snaps back to the baseline grid, so the space under it is `marginBottom` rounded up to whole grid lines. When `false` the box keeps its exact `marginBottom`, which collapses with the next block's top margin — two consecutive boxes of such a style sit exactly `max(marginBottom, marginTop)` apart — and the text after it may sit off the grid until the next snap point (a heading, the end of a list), as after a heading with `headings.snapToGrid: false`. Meant for documents made of stacked boxes (worksheets, forms). It applies to boxes in the flow; page-span boxes in a multi-column layout, floated, fixed and side boxes keep the grid, since column bands and float zones are laid out on it. The column-balancing levers are unchanged: a box closing a column is still pushed down to the column's last grid slot. |
| `snapTopToGrid` | `boolean` | `false` | Open the box on a grid line: the space above it is rounded up to the next one, however the block before it ended, and the box is fitted to the column with that space counted. Off by default. It applies to boxes in the flow; floated, fixed and side boxes sit in bands already laid out on the grid. In the Sandbox: **Open on a grid line**. |
| `keepTogether` | `boolean` | `true` | When `true` the box is kept whole: a callout that does not fit the remaining space moves whole to the next column or page. Only a box taller than an empty, full column — a whole page for a `span: 'page'` box — cannot be kept whole: it splits by the `false` rules below instead of overflowing, starting where it occurs, and a continuation that fits a column then moves on whole; a floated box (`placement: 'top' \| 'bottom' \| 'auto'`) that tall does not float but stays in the flow where it occurs. When `false` any box may break between its child blocks or between the lines of a paragraph or list item: the deepest cut that fits closes the current column (or, for a `span: 'page'` box, the page, flush with the bottom of the columns) and the rest continues at the top of the next one in a box of its own — same frame and stripe, no icon, and no title unless `repeatTitle` repeats it — splitting again if it is still too tall. Every fragment keeps empty the column that an inline icon takes in the first part, so the box has one measure on every page. A cut inside a list item leaves its bullet with the head. Every fragment's frame shares the fence's `contentIndex` / `containerId` and records `callout.part` / `callout.continued`. Use it on a long closing "key points" box together with `headings.balancing.beforeSpan`, or on a note style whose boxes must never push a figure off the page. A nested box (a `:::callout` inside another) is one child of its parent: a cut may fall before or after it, and inside it only when its own style allows splitting (`keepTogether: false`, or taller than a full column), by its own `splitMinLines`. Since postext 1.39 the cut follows the running text's rules, as a composed page's frame does: a heading never ends a fragment (`headings.keepWithNext`), a cut between the items of a list leaves at least two items on each side (`bodyText.avoidOrphansInLists` / `avoidWidowsInLists`; one when off), and a list of up to `bodyText.shortListMaxItems` items under `shortListSplit: 'avoid'` is not cut between its items. When no cut allows it, the fragment ends before the heading or the list, or inside one of its items. |
| `splitMinLines` | `number` | `2` | Fewest text lines a fragment of a split box (`keepTogether: false`, or a keep-together box taller than a full column) keeps on either side of the cut. It guards text only: a side holding at least one figure, table, display formula or nested box is acceptable whatever its line count, so a box of pictures may leave a single one on a page. A cut inside a paragraph or list item still counts every line on each side (a figure or formula there as one line), and it also leaves at least `layout.boxChildSplitMinLines` lines of that paragraph or item on each side (two by default, or `splitMinLines` when that is lower, so 1 allows one). With the defaults a two- or three-line item is never split and a four-line one splits only two and two. With the default no box breaks leaving a lone text line at the foot of a column or at the head of the next; when no cut satisfies the minimum the box moves whole. (Before postext 1.5 a cut inside a paragraph checked only the lines of the whole side, so a two-line item could split one and one when other lines of the box made up the minimum.) |
| `repeatTitle` | `boolean` | `false` | Repeat the title at the head of every continuation of a split box, followed by `continuedSuffix` ("Key points (cont.)"). The repeat takes the title style. A box without a title repeats nothing. See [Marks on a split box](#marks-on-a-split-box). |
| `continuedSuffix` | `string` | `'(cont.)'` | Text after the repeated title, in the document language (`locale`, else the hyphenation locale), like a split table's, and joined to the title as a table's is. |
| `continuesMarkerEnabled` | `boolean` | `false` | Set `continuesMarker` under the last line of every part of a split box that goes on, inside the box. |
| `continuesMarker` | `string` | `'Continued'` | Text of that marker (a screenplay's "(MORE)"), in the box's body face and size. The default is in the document language, like a split table's: `'Continúa'` in Spanish, `'À suivre'` in French. |
| `continuesMarkerAlign` | `'left' \| 'center' \| 'right'` | `'right'` | Where the marker sits in the box's inner width. |
| `continuesMarkerItalic` | `boolean` | `true` | Set the marker in italics. |
| `numbering` | `{ label, counter, numberingTemplate, resetOn, counterFormat, placement, bold, italic, suffix }` | unset | Count the boxes of this style as numbered statements: theorems, lemmas, definitions. See [Numbered statements and proofs](#numbered-statements-and-proofs). |
| `endMark` | `string` | `''` | A mark set flush right at the end of the box's last line, as a proof ends with `'∎'` or `'□'`: on the last line when it fits after a space, else on a line of its own. A box that ends in a display formula with no number takes it as the formula's tag. With maths on, the squares (∎ □ ■ ▪ ◻ ▫) are drawn from TeX's own glyphs, so a face without them (Fontsource's latin files) still prints them; with maths off they are set in the box's body face. |
| `design` | `{ enabled, slot, minHeight, setsContent }` | unset | A design in a band under the box title, across the inner width: the elements of a heading design (texts, pictures, rules, boxes), which can print the box's own content. See [Box designs](#box-designs). |

### Corners, sides and joined tabs

A box need not be a rectangle with four equal corners and one border. Since postext 1.48 a style can round some corners and not others, draw its border on some sides only, and grow its tab out of the box as one shape: the card of a textbook whose title tab and body are a single outline, drawn by the style rather than painted into a picture behind the page.

```ts
calloutStyles: [
  // Rounded at the top only, a rule over the box and a heavier foot.
  { id: 'ficha', background: { model: 'hex', hex: '#fff4d6' },
    borderRadius: { topLeft: { value: 3, unit: 'mm' }, topRight: { value: 3, unit: 'mm' } },
    border: { enabled: false, color: { model: 'hex', hex: '#c58b00' }, width: { value: 0.75, unit: 'pt' },
      sides: { top: { enabled: true }, bottom: { enabled: true, width: { value: 2, unit: 'pt' } } } } },
  // A card whose tab grows out of its top edge.
  { id: 'tarjeta', background: { model: 'hex', hex: '#ffffff' }, borderRadius: { value: 3, unit: 'mm' },
    border: { enabled: true, color: { model: 'hex', hex: '#2a6f97' }, width: { value: 1, unit: 'pt' } },
    label: { position: 'top-left', inset: { value: 4, unit: 'mm' }, joined: true, fillet: { value: 2, unit: 'mm' },
      color: { model: 'hex', hex: '#2a6f97' } } },
]
```

- **Corners.** `borderRadius` is one length for the four corners, or `{ topLeft, topRight, bottomRight, bottomLeft }`. A corner left out of the object is square. The corners are those of the sheet. Two corners never take more than the side between them; each gives way in proportion.
- **Sides.** `border.sides.top`, `right`, `bottom` and `left` take `enabled`, `color` and `width`, and each field left out is the whole border's. A box with a border on its top only is `border: { enabled: false, sides: { top: { enabled: true } } }`, or `enabled: true` with the three other sides turned off. A side's inner edge follows its width, so a rounded corner between a thin side and a thick one curves as CSS draws it.
- **Joined tab.** With `label.joined: true` the tab and the box are one outline, one fill (the box's `background`; the tab's own `background` is not painted) and one border running round the tab. The tab stands on the edge, outside the box by its height: its `offset` must be `0` (another value is reported as `unknownConfigValue` and read as `0`). Its outer corners take the radius of the box corner it hugs, and the inside corners where it meets the box are rounded by `fillet` (default: that radius). A tab set flush with the box's side (an `inset` under half a pixel) runs straight up from that side. Give the words a colour that reads on the box's fill (`label.color`), since the tab no longer has a fill of its own. With `label.ownBackground: true` a joined tab is painted in the label's own `background`, over the box's fill and under the border, so a white tab can stand on a tinted box, or a coloured tab on a box with no fill.
- **Tab corners.** `label.borderRadius` gives the tab corners of its own: one length, or `{ topLeft, topRight, bottomRight, bottomLeft }` on the sheet's corners, as the box's `borderRadius`. A tab apart from the box is square unless it sets them. A joined tab rounds its two outer corners with it (`topLeft` and `topRight` for a tab at the head, `bottomLeft` and `bottomRight` at the foot); unset, they take the box corner's radius. The fillets keep `fillet` either way.
- **Bottom tabs.** `position: 'bottom-right'`, `'bottom-left'`, `'bottom-start'` or `'bottom-end'` hangs the tab from the box's foot, plain or joined: it is the top tab turned over, `offset` below the foot, the `rule` along the foot. There are no side tabs: the words of a tab run across.

Every output draws these shapes: the canvas and the PDF as vector outlines, the HTML viewer and the fixed-layout EPUB with CSS per corner and per side. The reflowable EPUB writes the corners and sides in its CSS and sets a joined tab as a plain tab. A frame's `look.border.color` recolours every side, and a part palette recolours each one. A style whose corners and sides are all alike lays out as it did before.

### A glyph on the tab

`label.icon` can set a character of a font instead of a picture: `kind: 'glyph'` with `glyph: '◉'`. The tab needs no picture resource, and the glyph takes the colour of the words unless it sets its own, so one style serves every tint of a book. Since postext 1.48.

```ts
label: {
  position: 'top-left', background: { model: 'hex', hex: '#0885bf' }, color: { model: 'hex', hex: '#ffffff' },
  icon: { kind: 'glyph', glyph: '◉', placement: 'inside', scale: 1.1 },
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `'resource' \| 'glyph'` | see description | `'resource'` when `resourceId` is set, `'glyph'` when only `glyph` is. Written, `kind` wins: `kind: 'glyph'` sets the glyph whatever `resourceId` says. |
| `glyph` | `string` | none | The character set as the icon (`'◉'`, `'★'`, `'✎'`). |
| `fontFamily`, `fontWeight` | `string`, `number` | the label's | The face and weight of the glyph: the label's own, else the headings face and `700`. A face that lacks the character falls back as the browser does; the PDF reports `missingGlyph`. |
| `scale` | `number` | `1` | The glyph's size as a factor of the tab's text size. At `1` it shares the words' baseline; at other sizes it stays centred on the tab. |
| `color` | `ColorValue` | the label's `color` | The glyph's colour. Unset, it follows the words, and a frame's `look.label.color` recolours both. |
| `placement`, `gap` | `'beside' \| 'inside'`, `Dimension` | `'beside'`, `0.3em` | As for a picture: `'inside'` sets the glyph in the tab before the words, the tab growing by its width and the gap; `'beside'` sets it past the tab's edge. A picture's `width` and `tint` do not apply. |

The glyph is decoration: a layout artifact in a tagged PDF, hidden from assistive technology in the HTML, and left out of the box's title in the reflowable EPUB, so the tab is read by its words alone.

### Styles based on another

`extends` names another style of `calloutStyles`, and every field the style leaves unset comes from it. Objects such as `padding`, `border`, `titleStyle` or `fixed` are merged key by key, so a style can change one side of the padding or the `fixed.offset` alone; a colour or a length is taken whole; `id` and `name` are never inherited. A parent may itself be based on another. A book whose boxes stand at many places keeps one style for their look and a thin style per place:

```ts
calloutStyles: [
  {
    id: 'caja',
    background: { model: 'hex', hex: '#dff0fa' },
    padding: { top: { value: 3, unit: 'mm' }, right: { value: 4, unit: 'mm' }, bottom: { value: 3, unit: 'mm' }, left: { value: 4, unit: 'mm' } },
  },
  { id: 'caja-p5', extends: 'caja', placement: 'fixed', fixed: { offset: { x: { value: 12, unit: 'mm' }, y: { value: -40, unit: 'mm' } } } },
  { id: 'caja-p9', extends: 'caja', placement: 'fixed', fixed: { anchor: { to: 'container', edge: 'top-right' } } },
]
```

Change the look of `caja` and every box follows, each where it stands. An `extends` that names no style raises `calloutStyleExtendsUnknown` (the warning suggests the closest id, and the style stands alone with the built-in values), and styles based on each other in a loop raise `calloutStyleExtendsCycle` (they stand alone until one of them is based on a style outside the loop). In the Sandbox the **Based on** field of a box style sets it; deleting a style that others are based on writes its settings into them, so their boxes do not change. In the **Frame styles** section, merging with **Compare the look only** keeps a style whose boxes stand elsewhere as such a thin style when **Keep each box where it stands** is on (the default), so no box moves. Since postext 1.39.

### The `:::callout` container

A `:::callout{type="<id>"}` line opens the box and a bare `:::` line closes it. The fence accepts five attributes — `type` (the style id), `title` (overrides the style's title), `span`, `placement` and `columns` (override the style's values) — and the content in between is laid out inside the box: an optional title, then the paragraphs, lists, blockquotes, formulas or resource embeds, each typeset with the style's `body` / `lists` typography (headings keep their usual styles). Margins between children collapse as in the running text; the interior leaves the baseline grid, and the flow snaps back onto it after the box with at least `marginBottom` below (the grid wins; the margin is a minimum — the same convention resources follow). A style with `snapToGrid: false` keeps the exact `marginBottom` instead, and the text after the box stays off the grid until the next heading or list end. A heading immediately before a callout keeps with it.

Limits in this version:

- A callout is kept whole unless its style sets `keepTogether: false`. When it does not fit the remaining column space it moves whole to the next column or page — also out of an empty column that float bands or a band cap have cut short, as long as a full column would hold it. A box taller than a full column splits instead, like a splittable one; only one that no cut can split (a figure or table taller than the column, or a `splitMinLines` no cut satisfies) is placed anyway and overflows; the layout then records a `calloutOverflow` warning (`VDTDocument.warnings`), which the sandbox lists. A `:::columns` group is cut like the box around it, between its sub-columns (since postext 1.25); it stays whole, and can overflow the same way, only with `layout.flowColumns: false` or inside a nested box. A splittable box leaves the part that fits behind — whole children, or the lines of a paragraph down to `splitMinLines` on each side (a figure, table or display formula alone is enough for a side) — and continues in a box without icon on the next column or page, without the title unless the style repeats it, and optionally with a marker under the part it leaves (see [Marks on a split box](#marks-on-a-split-box)).
- Floats yield to an unbreakable box. When the block right after a figure's reference is a `keepTogether` callout, the figure does not take a slot that would leave the box no column of the current band to land in (the referencing column, or an empty one after it, that held the box before the float): it moves on to its next slot, usually the next page, and the box stays in flow — as a compositor would set it, rather than pushing the box off the page and leaving the column with the figure alone.
- `span: 'page'` in a multi-column layout makes the box a **span block**: it is laid out at the full content width and splits the page into column bands — the text columns above it are closed at the cut line, the box takes its own full-width column, and a fresh band of text columns opens below it, so the flow continues under the box in every column. Where the columns are *level* — at the top of a page, right below a `span: 'page'` opener heading, right below another span block, or right below a top float band — the box simply cuts there. Arriving mid-page, with the columns uneven, it is set the way a compositor would: the text above it is cut level across all columns (the engine re-runs placement with the band's columns shortened to the same number of grid lines, so the text overflows from column to column naturally and every orphan, widow and keep-with-next rule still applies), the box spans the page, and the columns resume below it. The cut takes a couple of extra placement passes; when the cut line would leave no room for the box plus the widow minimum of body lines below it, or no arrangement fits after a few attempts, the box moves to the top of the next page. The text above keeps to the cut: a paragraph that cannot start in the few lines that a column under a figure has left above the cut goes on to the next column (the figure then stands alone in its column), and when a block would still run past the cut, the cut is taken a line lower rather than where that block ends. A split box that opens the band is cut there too, so its rest never runs past the cut. With `headings.balancing.beforeSpan` (the default) the band it leaves is cut level behind it — like a chapter's closing band — and, when the style allows splitting (`keepTogether: false`), the part of the box that fits under the levelled columns closes the page and the rest opens the next one; with `beforeSpan: false` the page it leaves is simply balanced as usual, without forcing a page break. A heading right before a span block does not travel with it. In single-column layouts `span: 'page'` is simply inline.
- `placement: 'fixed'` takes the box out of the flow: it is laid out (`width: 'auto'` shrink-wraps the title; `'fill'` takes the width of the text column under the anchor point) and pinned to the page where it occurs in the flow at the position `fixed.anchor` / `fixed.offset` describe — the bottom-left corner of the content area by default. The text columns it covers give up that zone (cut from the bottom, or from the top when the column is still empty), exactly like a float band; when the zone already holds text, a float or a span block, the box moves to the next page. A fixed box that closes the chapter (the next block is a chapter opener, a `:::part`, a float-barrier box or the end of the document) first levels the columns above it (`headings.balancing.trailing`), so a short closing page ends level with the badge beneath. Frame and children live in `page.floats` and render outside the column clip in every backend.
- `placement: 'top' | 'bottom'` **floats** the box like a resource: it leaves the flow where it occurs and takes the first free band after that point — the foot of the current page (`'bottom'`), or the head / foot of the next page the flow opens — at the column width (`span: 'column'`) or the full content width (`span: 'page'`); the text after it fills the page it left. Its frame and children go to `page.floats`, as a fixed box does. A floated box heading a fresh page is set before the figures waiting for that page, and a figure cited on an earlier page that then fits under it takes the rest of that page even when fewer than three text lines would remain (a gallery page: box plus figure, no text between them). A `span: 'side'` box never floats: it stacks beside the text whatever its placement. With `columns` above 1 (in the style or as the fence's attribute, since postext 1.18) a `span: 'column'` box takes that many adjacent columns: the head of a run of empty columns that start level, or the foot of the current column and of the empty ones after it, as in `:::callout{placement="top" columns="2"}`.
- `width: 'auto'` shrink-wraps the title only; children are ignored.
- A `:::callout` nested inside another callout is a box of its own: it is laid out with its own style (background, border, radius, padding, stripe, title, icon, marker, label, typography) at the full inner width of its parent and stacks as one child of it, its `marginTop` / `marginBottom` collapsing with its neighbours. Its `span` and `placement` (fence or style) are ignored — a nested box always flows inside its parent — and so are `floatBarrier` and `snapToGrid`. Boxes nest to any depth and may sit inside a `:::columns` group (each one whole, in one column). When the parent splits, the cut falls before or after a nested box, or inside it when the nested style allows splitting; every fragment redraws the frames it cuts through, and a nested box continued from the previous fragment drops its title and icon, like a top-level continuation.
- A `:::columns{count=N}` … `:::` group among the children lays those children out in `N` columns of equal width, `columnGap` apart, inside the box: the run is cut at the block or line boundaries that level the columns best (a paragraph or list item cut mid-way continues at the head of the next column without its bullet), every column starts at the group's top and the group is as tall as its tallest column; the children after it return to the full width. A box that splits (`keepTogether: false`, or taller than a column) cuts inside a group too, between its columns: a snake group fills its columns in turn and goes on in the next fragment, a parallel one (`breaks`) goes on stream by stream (since postext 1.25; see [Document format › `:::columns`](Document-Format-Directives#columns)). A `gap` on the fence replaces `columnGap` for that group, and `rule` draws a rule down each gutter. Use it for a two-column summary of key points, or the tables of a wide box set side by side.
- The fence's sixth attribute, `label`, prints on the style's label tab (see `label` above) — `:::callout{type="box" label="BOX 1-1" title="The octet rule"}`; without a `label` style the attribute is ignored.

In the VDT the box is a `type: 'callout'` frame block whose decoration (background, stripe, icon, title) lives on `designOverlay`, followed by its child blocks in the same column; the frame and every child carry the fence's `containerId`. A nested box is a `type: 'callout'` frame of its own among the children, followed by its blocks; they keep the top-level fence's `containerId` (placement and balancing still see one unit) and add `calloutPath`, the container ids of the nested fences around them, outermost first (a nested frame's own id is the last entry). The tagged PDF gives each nested box a `Div` inside its parent's. Icon images resolve like resource images: the canvas image registry, the HTML `resourceImageUrl` option and the PDF `resourceBytes` provider. The reflowable EPUB writes the icon first in its box, hidden from assistive technology, and floats it where the page draws it: over a side stripe, in a column of its own or on a top corner; a vertical book places it along its lines. A picture painted in one colour (`tint`, a `#rrggbb` colour) goes into the book as a copy of the SVG in that colour; a bitmap keeps its own colours there.

```ts
const resolved = resolveCalloutStylesConfig(config.calloutStyles, resolvedBodyText, resolvedHeadings, resolvedUnorderedLists, config.locale);
// => every inherited field filled from the resolved sections; the optional
//    locale picks the language of the continuation strings

const minimal  = stripCalloutStylesDefaults(config.calloutStyles);
// => undefined for the built-in `note` default; static defaults dropped
```

### Numbered statements and proofs

A style with `numbering` counts its boxes, as LaTeX's `amsthm` counts theorem environments (since postext 1.19). Each box prints its label and number — "**Theorem 2.**" opening its first paragraph — and the fence's `title` follows the number in parentheses: `:::callout{type="theorem" title="Bradley–Terry"}` opens with "**Theorem 2** (Bradley–Terry)**.**". A box opened with an identifier (`{#thm:main}`) is a target of cross-references, which print "Theorem 2" (`:ref{id="thm:main"}`), and `\ref{thm:main}` or `style=number` prints 2.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | — | The word before the number: `'Theorem'`, `'Lemma'`, `'Definición'`. |
| `counter` | `string \| false` | the style's `id` | The counter the boxes advance. Styles that name one counter share it, as `\newtheorem{lemma}[theorem]` does: Theorem 1, Lemma 2, Theorem 3. `'equation'` counts with the labelled equations. `false` prints the label with no number (a proof's "*Proof.*"). |
| `numberingTemplate` / `resetOn` / `counterFormat` | `string` / `ResourceCounterReset` / `ResourceCounterFormat` | `'{n}'` / `'never'` / `'decimal'` | As a resource type's: `'{h1}.{n}'` with `resetOn: 'h1'` numbers Theorem 2.1, 2.2… by chapter; `'{h1}.{h2}.{n}'` with `'h2'` by section. A counter shared by several styles counts on whatever their templates print. A token takes a style after a colon, as a resource type's does: `'{h1:A}.{n}'` prints *Theorem A.1* in a lettered appendix. |
| `placement` | `'runIn' \| 'title'` | `'runIn'` | `'runIn'` opens the box's first paragraph with the label (a box that opens with a list, a formula or another box gets a paragraph for it); `'title'` makes the label the box's title, in its `titleStyle`: "Theorem 2 (Bradley–Terry)". |
| `bold` / `italic` | `boolean` | `true` / `false` | The face of the run-in label and its suffix, whatever the box's body: an italic body (`body.italic`) keeps an upright label upright. The title in parentheses is set upright in the regular weight. |
| `suffix` | `string` | `'.'` | Set after the run-in label and its title. |

A proof is a style with an unnumbered label and an end mark:

```ts
calloutStyles: [
  { id: 'theorem', numbering: { label: 'Theorem' }, body: { italic: true } },
  { id: 'lemma', numbering: { label: 'Lemma', counter: 'theorem' }, body: { italic: true } },
  { id: 'definition', numbering: { label: 'Definition' } },
  { id: 'proof', backgroundEnabled: false, endMark: '□',
    numbering: { label: 'Proof', counter: false, bold: false, italic: true } },
]
```

In a book laid out chapter by chapter the counters go on from the previous chapter (`LayoutContinuation.statementCounters`, which `continuationAfter` fills), and the book outline gives each numbered box's anchor its label (`OutlineEntry.numberLabel`), so a reference from another chapter prints it.

### Typography inside a box

A box sets its content with its own `body` and `lists` typography; everything else keeps the document's styles:

- **Paragraphs** take the box's `body`: face, size, leading, colour, emphasis colours, weights, `italic`, `smallCaps`, alignment, hyphenation, indent and paragraph spacing. A field left unset inherits `bodyText`. An inherited emphasis colour keeps its palette link, so bold, italics and `:ref` labels in a box change with `colorPalette` as they do outside it. (Up to postext 1.4 bold in a box stayed `#295AA3` whatever the Main Color was.)
- **Bullet lists** take the box's `lists` (bullet character, colour, glyph size, weight and face, indent, gap, item spacing, margins) over `unorderedLists`, and their text is the box's body text. A `lists.bulletChar` or `lists.color` that differs from the document's (`unorderedLists`) replaces the bullet or colour of every level; one that repeats it, or is left unset, leaves each level its own (`unorderedLists.levels`), so nested dashes survive in the box.
- **Ordered lists** take `lists.indent`, `gap` and `itemSpacing`, and `lists.color` whenever the style sets it — also when it is the document's bullet colour; a style that leaves it unset keeps the numbers in `orderedLists.color`. (Up to postext 1.4 the colour reached the numbers only when it differed from `unorderedLists.color`, so setting it to that very colour did nothing.) The number itself — its face, size and separator — comes from the global `orderedLists`, since `lists` has bullet fields only: style a box's numbers there.
- **`:::paragraphs` inside a box** use their paragraph style, in nested boxes too. The fields the style leaves unset inherit the document's `bodyText`, not the box's `body` (nor its italics or small capitals).
- **`:::columns` groups** have no style of their own: every column shares the box's body and list typography, and `columnGap` sets the gap between them.
- **Blockquotes** take the box's body face, size and weights (italic and grey, as in the running text), and its small capitals. **Headings** keep the heading styles; **display formulas** the math settings.
- **Figures and tables** keep the document's caption and table styles, at the box's inner width; their regular and bold weights follow the box's `body` weights.
- **Chips** keep their chip style; an `em` size is read against the box's body size.
- **`:::space`** is measured in the box's body lines (see [`:::space`](Document-Format-Directives#space) for where it is dropped).
- **A nested box** takes its own style in full; its `span`, `placement`, `floatBarrier` and `snapToGrid` are ignored.

**Hanging notes.** Notes under a table, a numbered legend or a list of sources hang their marker in front of the text: the marker at the box's inner edge, the text and every turnover line a little further in. `body.hangingIndent` (since postext 1.71) does it for every paragraph of a box or a frame of that style:

- **A length** sets every line but the first that far from the box's inner edge, as a paragraph style's `hangingIndent` (see [Paragraph styles](Configuration-Styles#paragraph-styles)). The first line starts at the edge, or at `body.firstLineIndent` when the style sets it itself; a first-line indent inherited from `bodyText` gives way.
- **`true`** reads `body.firstLineIndent` as the indent of every line but the first, as `bodyText.hangingIndent` does in the running text; `false` sets the box unhung in a book whose body text hangs. Unset, the box takes `bodyText.hangingIndent`.

A tab stop at the same length takes the text after the marker to the turnovers' edge, whatever the marker's width:

```ts
calloutStyles: [{
  id: 'notes',
  padding: { top: { value: 0, unit: 'mm' }, right: { value: 0, unit: 'mm' }, bottom: { value: 0, unit: 'mm' }, left: { value: 0, unit: 'mm' } },
  body: {
    fontSize: { value: 7, unit: 'pt' },
    hangingIndent: { value: 4.5, unit: 'mm' },
    tabStops: [{ position: { value: 4.5, unit: 'mm' } }],
  },
}],
```

```markdown
:::callout{type="notes"}
\*	Prices include delivery within the city.

\*\*	Members pay half; the reduction is not added to other offers and runs until the end of the season.
:::
```

Each note is a paragraph of its own; the tab between marker and text can be a tab character or `:tab`. The asterisk is escaped, because `*` and a tab at the start of a line open a list item. The lines are measured that way, so the canvas, the PDF, the display list and the EPUB (as `padding-inline-start` with a negative `text-indent`) set them alike, and a Word export writes the same hang. List items keep their own hang (`lists.indent`, `lists.gap`), and a paragraph in a `:::paragraphs` fence keeps its style's. A negative `firstLineIndent` still counts as `0`: the first line cannot start in the box's padding. A blockquote inside a box hangs with the box when `hangingIndent` is `true`; with a length, only the box's own paragraphs hang.

### Marks on a split box

When a box splits across columns or pages (`keepTogether: false`, or a box taller than a column), each part after the first opens without the title and the icon, and by default nothing tells the reader that the box goes on. Two options add the marks a book or a script uses:

- **`repeatTitle: true`** repeats the title at the head of every continuation, followed by `continuedSuffix` — "Key points (cont.)" by default. The repeat takes the title style, so with `textTransform: 'uppercase'` it gives a screenplay's "HAMLET (CONT'D)". The icon and the label tab stay on the first part.
- **`continuesMarkerEnabled: true`** sets `continuesMarker` — "Continued", or "Continúa" in a Spanish document — under the last line of every part that goes on, inside the box, in the box's body face and size: italic unless `continuesMarkerItalic` is `false`, flush right unless `continuesMarkerAlign` says `'left'` or `'center'`. The marker takes room in the part it closes, and the cut is chosen so that it fits.

```ts
calloutStyles: [{
  id: 'speech',
  keepTogether: false,
  titleStyle: { textTransform: 'uppercase' },
  repeatTitle: true,
  continuedSuffix: "(CONT'D)",
  continuesMarkerEnabled: true,
  continuesMarker: '(MORE)',
  continuesMarkerAlign: 'center',
  continuesMarkerItalic: false,
}],
```

```md
:::callout{type="speech" title="Hamlet"}
A speech long enough to run over the foot of the page…
:::
```

The part that closes the page ends with "(MORE)", and the next page opens with "HAMLET (CONT'D)". Both are pagination furniture: in an accessible PDF they are artifacts and in the HTML they are hidden from assistive technology, so the title is read once. In the VDT they are `designOverlay` text blocks flagged `artifact: true`.

### Box designs

`design` lays out the elements of a heading design (texts, pictures, rules, boxes; see [Span and advanced design](Configuration-Headings#span-and-advanced-design)) in a band under the box title, across the box's inner width. The box's content follows the band, with the title's gap between them. A box split across columns or pages draws the band on its first part only. Since postext 1.45.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | A design is on once set; `false` keeps it in the style without drawing the band. |
| `slot` | `DesignSlot` | — | The elements, laid out against the band: `anchor.to: 'container'` is the band, from under the title across the inner width. The `'page'` and `'bleed'` anchors are not read in a box. |
| `minHeight` | `Dimension` | unset | The least height of the band. Without it the band is as tall as its elements reach; elements with `reserve: false`, and those anchored to the middle or the foot of the band, do not count. |
| `setsContent` | `boolean` | `false` | The design prints the box's content (`{boxText}`), and the box does not set it again under the band. A box whose design sets its content never splits: it moves whole to the next column or page. |

The texts of the design read these placeholders:

- `{titleText}`: the title the box prints, the fence's `title` or else the style's.
- `{boxText}`: the box's content as plain text, one paragraph or list item per line. Blank ones are left out.
- `{boxText.<n>}`: the `n`-th paragraph or list item, counted from 1; empty when the box has fewer.
- `{attr.<key>}`: an attribute written on the fence. Any name serves, besides the ones the fence reads itself: `:::callout{type="card" kicker="Note"}` gives `{attr.kicker}` the value `Note`. A missing attribute prints nothing.
- the document's `{title}`, `{subtitle}`, `{author}` and `{publishDate}`.

A picture's `resourceId` takes the same placeholders, so each box can draw a resource of its own. Only a box design reads `{boxText}`; a heading design prints nothing for it.

With `setsContent: true` one style serves every box of the same shape, each with its own words. In a handwriting workbook each practice row is a box whose content is the word to copy: the design prints the word in a school face, then sets it again in dots to trace (`dotted`), as many times as the row holds (`repeat`; see [Inline marks and outlines](Configuration-Headers-and-Footers#inline-marks-and-outlines)).

```ts
calloutStyles: [{
  id: 'practice',
  backgroundEnabled: false,
  border: { enabled: true, color: { hex: '#9aa6b2', model: 'hex' }, width: { value: 0.5, unit: 'pt' } },
  design: {
    setsContent: true,
    minHeight: { value: 16, unit: 'mm' },
    slot: { elements: [
      { kind: 'text', id: 'model', content: '{boxText}', fontFamily: 'Playwrite GB S', fontSize: { value: 26, unit: 'pt' },
        placement: { anchor: { to: 'container', edge: 'top-left' } } },
      { kind: 'text', id: 'copies', content: '{boxText}', fontFamily: 'Playwrite GB S', fontWeight: 100, fontSize: { value: 26, unit: 'pt' },
        dotted: {}, repeat: { gap: { value: 8, unit: 'mm' } },
        placement: { anchor: { to: '#model', edge: 'right-of' }, offset: { x: { value: 8, unit: 'mm' } } } },
    ] },
  },
}],
```

```md
:::callout{type="practice"}
cat
:::

:::callout{type="practice"}
sun
:::
```

The first row prints *cat* followed by a row of dotted copies of *cat*, the second the same with *sun*, and neither word is set again under its band. Changing the word in the Markdown changes the model and every copy. With `setsContent` left `false` the design reads `{boxText}` all the same, and the content is set under the band.

In the VDT the band's elements are design blocks on the frame's `designOverlay`, beside the title.

---

← [Configuration: paragraph, chip, code and heading styles, parts](Configuration-Styles) · [Configuration: exercises](Configuration-Exercises) →
