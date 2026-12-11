# Configuration: callout boxes

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-callouts-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-callouts-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-callouts), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

> **Figure: Parts of a callout box and inline named styles**
> A callout combines a side rule, header tab, and body; named styles also cover chips, character spans, and paragraph blocks.
>
> *Visual anatomy of a callout alongside reusable chip, character, and paragraph styles.*

## Callout styles

Callouts pull notes, tips, warnings, learning objectives, theorems, or sidebars out of the running prose and frame them visually. You define named box styles under `calloutStyles` and apply them in Markdown with `:::callout{type="…"}`.

Postext ships with one built-in neutral style, `note` (a soft grey fill with no border, stripe, icon, or title), so `:::callout` works out of the box with zero setup. As soon as you declare `calloutStyles` in your config, your list replaces that built-in default.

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
| `id` | `string` | — | Identifier matched by `:::callout{type="…"}`. If a fence omits `type` or names an unknown id, Postext falls back to the first configured style (and the Sandbox flags unknown ids). |
| `name` | `string` | `id` | Display label shown in the editor UI only. |
| `extends` | `string` | — | Id of another callout style to inherit from; every unset field falls back to that parent. See [Styles based on another](#styles-based-on-another). |
| `title` | `string` | `''` | Default heading text (empty omits the title). Overridable per box via the fence's `title` attribute. |
| `span` | `'column' \| 'page' \| 'side'` | `'column'` | Horizontal width: the current column, the full content width, or the float-only side column of a 1.5-column layout (`layout.sideColumnRole: 'floats'`), where the box leaves the main flow and stacks beside the text it interrupts. Overridable per fence with `span`. In multi-column layouts, a `'page'` box acts as a *span block*, splitting the page into horizontal column bands (see the container section below). If a side box cannot fit on its page, it moves to the next page's side column; if the chapter or document ends first, remaining side boxes spill onto trailing side-column pages in fence order and the build emits an `afterText` warning (up to postext 1.24, boxes beyond the first trailing page were dropped). |
| `columns` | `number` | `1` | Number of adjacent columns spanned by a floated box (`placement` set to `'auto'`, `'top'`, or `'bottom'` with `span: 'column'`), mirroring `placement.columns` on figures—for example, a sidebar spanning three of a newspaper's five columns. Values equal to or greater than the page's column count make the box page-wide. Inline boxes (`'here'`) stay within one column. Overridable per fence with `columns`. Since postext 1.18. |
| `placement` | `'here' \| 'auto' \| 'top' \| 'bottom' \| 'fixed'` | `'here'` | Controls how the box sits on the page. `'here'` keeps it inline in text flow. `'top'`, `'bottom'`, and `'auto'` **float** it like a figure (`'auto'` picks whichever band opens first, top or bottom): the box leaves the flow and claims the first open band at or after its reference (the foot of the current page, or the head/foot of the next), while surrounding prose fills in smoothly. `'fixed'` pins it to page coordinates via `fixed` below, outside column flow. Overridable per fence with `placement`. |
| `sideAtColumnEnd` | `'before' \| 'after'` | `'before'` | Where a side box (`span: 'side'`) lands when the text immediately after its fence breaks to the next column or page (because space ran out, or widow/orphan or keep-with-next rules moved it). `'before'` keeps the box on the current page beside the preceding text, sliding up from the column foot if needed—ideal for glosses written after the passage they explain. `'after'` aligns the box with the first line of the following text on the next page—ideal for line numbers or marginal headings written ahead of their text. When text continues in the same column, both modes align the box with its fence. A trailing side box at chapter end always stays with the preceding text, and consecutive side boxes preserve their order. (Up to postext 1.4, all side boxes behaved as `'before'`, which remains the default.) |
| `fixed` | `{ anchor?, offset? }` | `{ anchor: { to: 'container', edge: 'bottom-left' } }` | Placement for a `'fixed'` box: an `ElementAnchor` (`to`: `'container'` for the content area, mirrored on even pages; `'page'` for the trim box; `'bleed'` for the bleed box; and `edge` for one of the nine anchor edges) plus an optional `offset` (`x` / `y` dimensions). |
| `floatBarrier` | `boolean` | `false` | Turns the box into a float barrier: every figure or table cited earlier is flushed before the box—into open slots on the current page, or onto intermediate pages if needed—so no float drifts past a chapter-closing summary box. Chapter openers, `:::part` breaks, and document end always act as barriers. |
| In multi-column layouts, a `span: 'page'` box cuts a horizontal band beneath the preceding text. If a full-width figure was referenced earlier, it takes that cut first: the columns above level off, the figure sits right below them, and the box follows underneath (or moves to the next page if it won't fit). If the figure itself is too tall for the remaining height, it opens the next page with the box below it, while the preceding column band still closes level. A splittable box (`keepTogether: false`) opens right beneath the levelled text and figure with whatever content fits and continues onto the next page. |  |  |  |
| `width` | `'fill' \| 'auto'` | `'fill'` | `'fill'` spans the full available width; `'auto'` shrink-wraps the title alone (useful for pill badges) and ignores child content. |
| `backgroundEnabled` / `background` | `boolean` / `ColorValue` | `true` / `#f4f4f4` | Toggles and sets the box's background fill color. |
| `border` | `{ enabled, color, width, sides }` | `false`, `#cccccc`, `0.5pt` | Box outline, stroked inside the box edge just like a box design element (see [Box elements](Configuration-Headers-and-Footers#box-elements)). Since postext 1.48, `sides` lets you override `{ enabled?, color?, width? }` individually for `top`, `right`, `bottom`, and `left`—for instance, a single top rule or a heavier bottom border (see [Corners, sides and joined tabs](#corners-sides-and-joined-tabs)). |
| `borderRadius` | `Dimension \| { topLeft?, topRight?, bottomRight?, bottomLeft? }` | `0` | Corner radius for the fill and border (clamped to half the box's width and height). An accent stripe clips cleanly to the rounded frame, just as CSS clips `border-left` to `border-radius`. A detached `label` tab stays square unless joined or given its own radius. Since postext 1.48, accepts per-corner values (omitted corners remain square)—for example, rounding only the top two corners. |
| `padding` | `{ top, right, bottom, left }` | `0.75em` each | Inner margin between the box frame and its content. `em` values resolve relative to the callout body font size. |
| `stripe` | `{ enabled, side, width, color }` | `false`, `'left'`, `1.5em`, main color | Solid accent bar along one edge. Side stripes (`'left'` / `'right'`) narrow the inner text area; a `'top'` stripe pushes content downward. `'left'` and `'right'` follow the document's body flow (so `'left'` sits on the right edge in an RTL book), whereas `'start'` and `'end'` follow the box's own direction—letting `:::callout{dir=ltr}` inside an Arabic book place a `'start'` stripe on the physical left. When `borderRadius` is set, the stripe's outer corners curve with the frame (up to postext 1.4 they remained square and poked past the curve). |
| `icon` | `{ kind, glyph, resourceId, fontFamily, fontWeight, size, width, color, align, position, cornerSide, shape, strokeWidth, tint }` | `'none'`, headings font, `400`, `1.5em`, main color, `'top'`, `'inline'`, `'right'` | Displays a font glyph (`kind: 'glyph'`), a bitmap/SVG image (`kind: 'resource'` + `resourceId`), or—since postext 1.52—a built-in vector shape (`kind: 'shape'`, with `shape: 'ring'` default or `'dot'`, diameter `size`, color `color`, and ring thickness `strokeWidth` defaulting to one-eighth of `size`; requires no font or image and renders identically everywhere). With a side stripe, the icon centers over the stripe; otherwise it reserves its own column (`size` + `titleStyle.gap`). `align: 'center'` centers it vertically against the content. Resource images fit inside a `size` square preserving aspect ratio—or inside `width` × `size` when `width` is set (useful for wide icon strips); an icon taller than the content expands the box height (and centers the content when `align: 'center'`). `position: 'corner'` hangs the icon as a corner badge halfway outside the border without shrinking the body column; wide icons center on the corner by their rendered width, and on the left corner the title automatically clears the badge's inner half (up to postext 1.4, corner badges positioned by height, causing wide strips to overlap the title). `cornerSide` chooses the corner: `'right'` / `'left'`, mirrored-margin `'outer'` / `'inner'` (outer = right on recto, left on verso), or box-directional `'start'` / `'end'`. Setting `tint` recolors a resource image in a single color—`true` uses `color`, or pass a specific `ColorValue` (palette colors stay linked to the active palette). Icons require neither a title nor a label tab. |
| `marker` | `{ kind, glyph, resourceId, fontFamily, fontWeight, size, color, align, gap, rule, shape, strokeWidth, tint }` | `'none'`, headings font, `400`, `1.5em`, main color, `'center'`, `0.5em`, rule off (`0.5pt`, main color, length `0`) | An external icon placed *outside* the left edge of the box, optionally separated by a vertical `rule`—useful for cues like a pointer hand beside a self-assessment badge. The overall layout becomes `[marker][rule][gap][box]`, as tall as the tallest element, aligned vertically via `align`. `rule.length` sets a minimum height (the rule always spans at least the box height). Supports `kind: 'shape'`, `shape`, `strokeWidth`, and `tint` just like `icon`. |
| `titleStyle` | `{ fontFamily, fontSize, fontWeight, italic, color, textTransform, gap, letterSpacing, indent, lineHeight }` | headings font, body size, `700`, `false`, main color, `'none'`, `0.5em`, `0`, `0`, `1.2em` | Typography for the box title. `gap` sets both the space below the title and the gutter beside an inline icon column. `lineHeight` sets title leading (`em` relative to the title's own size, baseline at 0.8 of line height as in running text): matching body leading (e.g., `12pt` on a 12 pt grid) keeps boxes an exact multiple of grid lines and lands titles on the baseline grid, whereas the default `1.2em` adds a fractional line. `textTransform: 'uppercase'` preserves string length. `letterSpacing` tracks the title (Canvas `letterSpacing` / PDF `Tc`); negative values tighten it accurately during measurement, while joining-script titles (such as Arabic) remain untracked. `indent` offsets the title from the inner edge; when a corner badge hangs on the title's side (left corner), it reserves its inner half plus `gap` first so the title always clears it, and `indent` adds beyond that. |
| `body` | `{ fontFamily, fontSize, lineHeight, color, boldColor, italicColor, fontWeight, boldFontWeight, italic, smallCaps, letterSpacing, textAlign, hyphenation, paragraphSpacing, firstLineIndent, hangingIndent, tabStops, tabInterval }` | inherits `bodyText`; `italic` / `smallCaps` `false` | Typography for paragraphs and list items inside the box. Unset fields inherit from `bodyText`. `italicColor` colors italic spans (great for colored italic pull quotes); `fontWeight` and `boldFontWeight` control regular and bold weights; `italic` sets the box body in italics (toggling `*…*` spans back upright); `smallCaps` enables small capitals; `tabStops` and `tabInterval` override document tab stops inside the box (see [Tab stops](Configuration-Text#tab-stops)). Since postext 1.42, `letterSpacing` tracks box paragraphs and list items (`em` relative to body size; negative tightens and affects line breaks), and carries over to frames using this style (paragraphs inside `:::paragraphs` keep their own style's tracking). Since postext 1.71, `hangingIndent` hangs box paragraphs: a length indents turnover lines directly (like a paragraph style's `hangingIndent`), while `true` interprets `firstLineIndent` as the turnover indent (like `bodyText.hangingIndent`). See [Typography inside a box](#typography-inside-a-box). |
| `lists` | `{ bulletChar, color, indent, gap, itemSpacing, bulletFontSize, bulletFontWeight, bulletFontFamily, marginTop, marginBottom }` | inherits `unorderedLists` | Typography for lists inside the box (`color`, `indent`, `gap`, and `itemSpacing` also apply to ordered lists). `bulletFontSize` and `bulletFontWeight` style bullet glyphs in the box's body face, while `bulletFontFamily` picks a dedicated symbol font; left unset, any custom font from `unorderedLists.fontFamily` or a level's `fontFamily` carries over into the box. `marginTop` and `marginBottom` override document list margins for both unordered and ordered lists inside the box. |
| `label` | `{ fontFamily, fontSize, fontWeight, color, background, position, height, paddingX, offset, inset, icon, rule, joined, fillet, borderRadius, ownBackground }` | unset (no tab) | Renders a tab along the box edge showing the fence's `label` attribute (such as "BOX 1-1"). It anchors at `position` (`'top-right'`, `'top-left'`, `'top-start'`, `'top-end'`, or—since postext 1.48—`'bottom-right'`, `'bottom-left'`, `'bottom-start'`, `'bottom-end'` along the box foot), inset by `inset`, protruding by `offset` outside the edge (counted in the block's height above `marginTop` so column heads preserve it), sized to `height` with horizontal `paddingX`. Optionally adds an `icon` and a `rule` (`{ enabled, color, width }`) running from the far corner to the tab. Defaults: headings font, body size, `700`, white on main color, `1.4em` tall, `0.6em` padding, zero offset/inset, and a `1em`-wide icon `0.3em` away. Detached tabs have square corners unless `borderRadius` is set; with `joined: true` (since postext 1.48), the tab and box merge into one continuous outline with inner corners rounded by `fillet`. Tab icons support image resources (default `placement: 'beside'` outside the tab, or `'inside'` since postext 1.42 before the text), single-color recoloring via `icon.tint` (`true` for label text color since postext 1.43, or a custom color since postext 1.52; SVGs preserve sharp vectors, bitmaps mask at 50% alpha, and print masters `svg.pdfFileId` are skipped because embedded PDF pages cannot be recolored; opaque images tint to solid rectangles), font glyphs (`icon.kind: 'glyph'` since postext 1.48; see [A glyph on the tab](#a-glyph-on-the-tab)), and drawn shapes (`icon: { kind: 'shape', shape: 'ring' }` or `'dot'` since postext 1.52, sized via `scale` and colored via `color`, inside or beside the tab). |
| `columnGap` | `Dimension` | `1.5em` | Gutter width between columns inside a nested `:::columns` group (see the container section below). |
| `marginTop` / `marginBottom` | `Dimension` | `0.75em` / `0.75em` | Vertical spacing above the box (collapses with the preceding block's bottom margin) and minimum space below it (exact space when `snapToGrid: false`). Floated boxes (`'top'`, `'bottom'`, `'auto'`) keep at least the standard one-line float gap against body text; a larger `marginBottom` increases the gap under top floats, and a larger `marginTop` increases the gap over bottom floats, rounded up to the grid with the float band (up to postext 1.4, floated boxes ignored their margins). |
| `snapToGrid` | `boolean` | `true` | When `true`, text resuming after the box snaps back onto the baseline grid, rounding `marginBottom` up to whole grid lines. When `false`, the box keeps its exact `marginBottom`—collapsing cleanly with the next block's `marginTop` so stacked boxes sit exactly `max(marginBottom, marginTop)` apart—and following prose stays off-grid until the next snap point (such as a heading or list end), mirroring `headings.snapToGrid: false`. Designed for box-heavy layouts like worksheets and forms. Applies only to in-flow boxes; multi-column page-span, floated, fixed, and side boxes always honor the grid. Column balancing still shifts a column-closing box down to the final grid line. |
| `snapTopToGrid` | `boolean` | `false` | Aligns the top edge of an in-flow box onto the next baseline grid line regardless of where the preceding block ended, counting that rounded space when fitting the column. Off by default; floated, fixed, and side boxes already live in grid-aligned bands. In the Sandbox: **Open on a grid line**. |
| `keepTogether` | `boolean` | `true` | When `true`, the box moves whole to the next column or page if it doesn't fit the remaining space. Only a box taller than an entire empty column (or full page for `span: 'page'`) breaks automatically using the `false` rules instead of overflowing—staying inline even if configured as a float, with any trailing fragment that fits a column moving whole. When `false`, any box may split between child blocks or inside paragraphs and list items: the deepest fitting cut closes the current column (or page for `span: 'page'`, flush with the column foot) and the remainder continues in a fresh box at the top of the next column—keeping frame, stripe, and any inline-icon column gutter so text measure never shifts, while omitting icon and title unless `repeatTitle` is set. Splitting inside a list item keeps the bullet on the opening fragment. All fragments share the fence's `contentIndex` and `containerId`, tagging `callout.part` and `callout.continued`. Ideal for long closing summaries paired with `headings.balancing.beforeSpan`, or notes that should never push a figure onto the next page. Nested callouts behave as single child blocks and only split internally if their own style allows it (by their own `splitMinLines`). Since postext 1.39, split cuts honor standard prose rules just like composed-page frames: headings never dangle at the bottom of a fragment (`headings.keepWithNext`), splits between list items keep at least two items per side (`bodyText.avoidOrphansInLists` / `avoidWidowsInLists`; one when off), and short lists up to `bodyText.shortListMaxItems` under `shortListSplit: 'avoid'` stay intact—moving the cut before the heading/list or inside an item when necessary. |
| `splitMinLines` | `number` | `2` | Minimum text lines required on each side of a split (when `keepTogether: false` or when an indivisible box exceeds a full column). Applies to text only: a fragment holding a figure, table, display formula, or nested box is always valid regardless of line count, so an image box can leave a single figure behind. Splitting inside a paragraph or list item counts every line on both sides (treating figures and formulas as one line) and also enforces at least `layout.boxChildSplitMinLines` lines of that specific paragraph or item on each side (`2` by default, capped at `splitMinLines` if lower). With the defaults, two- and three-line items never split, four-line items split only 2+2, and no fragment strands a single line; if no valid cut exists, the box moves whole. (Before postext 1.5, mid-paragraph cuts only checked the fragment's total line count, allowing a two-line item to split 1+1 whenever surrounding lines satisfied the minimum.) |
| `repeatTitle` | `boolean` | `false` | Repeats the box title—plus `continuedSuffix` (e.g., "Key points (cont.)")—at the top of every continuation fragment using `titleStyle`. Ignored if the box has no title. See [Marks on a split box](#marks-on-a-split-box). |
| `continuedSuffix` | `string` | `'(cont.)'` | Suffix appended to repeated titles, localized automatically to the document language (`locale`, falling back to hyphenation locale) and formatted just like split-table continuations. |
| `continuesMarkerEnabled` | `boolean` | `false` | Prints `continuesMarker` inside the bottom of every non-final fragment of a split box. |
| `continuesMarker` | `string` | `'Continued'` | Label shown under continued fragments (such as "(MORE)" in a screenplay), set in the box's body font and size. Automatically localized by default—`'Continúa'` in Spanish, `'À suivre'` in French. |
| `continuesMarkerAlign` | `'left' \| 'center' \| 'right'` | `'right'` | Horizontal alignment of the continuation marker inside the box's inner width. |
| `continuesMarkerItalic` | `boolean` | `true` | Sets the continuation marker in italics. |
| `numbering` | `{ label, counter, numberingTemplate, resetOn, counterFormat, placement, bold, italic, suffix }` | unset | Turns boxes of this style into automatically numbered statements such as theorems, lemmas, and definitions. See [Numbered statements and proofs](#numbered-statements-and-proofs). |
| `endMark` | `string` | `''` | Symbol set flush right at the close of the box's final line—such as `'∎'` or `'□'` ending a proof. Sits on the last line when it fits after a space, or drops to its own line otherwise; if the box ends with an unnumbered display equation, the mark becomes that equation's tag. With math enabled, square QED symbols (∎ □ ■ ▪ ◻ ▫) render from TeX's own font so Latin-only web fonts never miss them; with math off, they use the box's body face. |
| `design` | `{ enabled, slot, minHeight, setsContent }` | unset | Draws a custom design band (text, images, rules, boxes) across the box's inner width below the title, with access to the box's own text and attributes. See [Box designs](#box-designs). |

### Corners, sides and joined tabs

Callout boxes don't have to be uniform rectangles. Since postext 1.48, a style can round selected corners, draw borders on individual sides, and fuse its label tab seamlessly into the box frame—the kind of textbook card whose tab and body share one continuous vector outline, with no background image required.

```ts
calloutStyles: [
  // Rounded at the top only, with a top rule and a heavier bottom border.
  { id: 'ficha', background: { model: 'hex', hex: '#fff4d6' },
    borderRadius: { topLeft: { value: 3, unit: 'mm' }, topRight: { value: 3, unit: 'mm' } },
    border: { enabled: false, color: { model: 'hex', hex: '#c58b00' }, width: { value: 0.75, unit: 'pt' },
      sides: { top: { enabled: true }, bottom: { enabled: true, width: { value: 2, unit: 'pt' } } } } },
  // A card whose tab grows seamlessly out of its top edge.
  { id: 'tarjeta', background: { model: 'hex', hex: '#ffffff' }, borderRadius: { value: 3, unit: 'mm' },
    border: { enabled: true, color: { model: 'hex', hex: '#2a6f97' }, width: { value: 1, unit: 'pt' } },
    label: { position: 'top-left', inset: { value: 4, unit: 'mm' }, joined: true, fillet: { value: 2, unit: 'mm' },
      color: { model: 'hex', hex: '#2a6f97' } } },
]
```

- **Per-corner radii.** Pass either a single `Dimension` for all four corners or `{ topLeft, topRight, bottomRight, bottomLeft }` (referring to physical page corners; omitted corners stay square). Adjacent radii are scaled down proportionally so they never overlap along a short edge.
- **Per-side borders.** `border.sides.top`, `right`, `bottom`, and `left` each accept `{ enabled, color, width }`, inheriting any omitted field from the top-level `border`. To border just the top edge, either set `border.enabled: false` with `sides.top.enabled: true`, or keep `enabled: true` and disable the other three sides. Inner stroke curves track each side's width smoothly across corners, matching CSS border rendering.
- **Joined tabs.** Setting `label.joined: true` merges the tab and the box into a single silhouette sharing one fill (the box's `background`; `label.background` is ignored) and one continuous border. The tab sits flush against the edge with `offset: 0` (non-zero offsets emit `unknownConfigValue` and clamp to `0`). Its outer corners inherit the radius of the corner it hugs, while the concave inner corners where tab meets box curve by `fillet` (defaulting to that same radius). When `inset` is under half a pixel, the tab rises straight from the side edge. Because the tab shares the box fill, make sure `label.color` contrasts cleanly against the box background—or set `label.ownBackground: true` to paint `label.background` inside the tab beneath the shared border (great for a white tab atop a tinted card, or a colored tab on an unfilled box).
- **Tab corner radii.** `label.borderRadius` gives the tab its own corner radii (one length or `{ topLeft, topRight, bottomRight, bottomLeft }` in physical corners). Detached tabs stay square unless this is set. On joined tabs, it controls the two outer corners (`topLeft` / `topRight` on top tabs, `bottomLeft` / `bottomRight` on bottom tabs; unset falls back to the box's corner radius) while `fillet` continues governing the inner joints.
- **Bottom tabs.** Use `position: 'bottom-right'`, `'bottom-left'`, `'bottom-start'`, or `'bottom-end'` to hang a plain or joined tab beneath the box—mirroring top tabs with `offset` below the foot and `rule` along the bottom edge. (Side tabs are not supported; tab text always runs horizontally.)

All renderers support these shapes: Canvas and PDF draw native vector paths, while the HTML viewer and fixed-layout EPUB emit per-corner and per-side CSS. Reflowable EPUB preserves corner radii and per-side borders in CSS and falls back gracefully to a standard detached tab for joined tabs. Both frame overrides (`look.border.color`) and part palettes recolor every active side automatically. Styles with uniform corners and borders lay out identically to previous versions.

### A glyph on the tab

Since postext 1.48, `label.icon` can display a font character (`kind: 'glyph'`, e.g., `glyph: '◉'`) instead of an image file. No image resource is needed, and the glyph inherits the label's text color automatically—making a single style adapt cleanly across color themes.

```ts
label: {
  position: 'top-left', background: { model: 'hex', hex: '#0885bf' }, color: { model: 'hex', hex: '#ffffff' },
  icon: { kind: 'glyph', glyph: '◉', placement: 'inside', scale: 1.1 },
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `'resource' \| 'glyph'` | see description | Defaults to `'resource'` when `resourceId` is provided, or `'glyph'` when only `glyph` is set. When specified explicitly, `kind` takes precedence (e.g., `kind: 'glyph'` ignores `resourceId`). |
| `glyph` | `string` | none | The character rendered as the icon (for example, `'◉'`, `'★'`, or `'✎'`). |
| `fontFamily`, `fontWeight` | `string`, `number` | the label's | Typeface and weight for the glyph—falling back to the label's font, then the headings font at weight `700`. Missing characters use browser fallback on screen and trigger a `missingGlyph` warning in PDF export. |
| `scale` | `number` | `1` | Glyph size relative to the tab's text size. At `1`, it aligns with the label's baseline; at other scales, it centers vertically inside the tab. |
| `color` | `ColorValue` | the label's `color` | Glyph color. Left unset, it follows the tab text color—and frame overrides via `look.label.color` recolor both together. |
| `placement`, `gap` | `'beside' \| 'inside'`, `Dimension` | `'beside'`, `0.3em` | Matches image placement: `'inside'` places the glyph inside the tab ahead of the text (widening the tab by the glyph and gap); `'beside'` places it outside the tab edge. Image-only fields (`width`, `tint`) are ignored. |

Tab glyphs are treated as purely decorative across accessible outputs: marked as layout artifacts in tagged PDFs, hidden from assistive technology in HTML, and omitted from box titles in reflowable EPUB so screen readers announce only the label text.

### Styles based on another

When a book repeats the same box design in multiple spots—say, fixed badges pinned to different pages—you don't need to duplicate its visual properties. Since postext 1.39, `extends` lets a style inherit every unset field from another entry in `calloutStyles`. Nested objects (`padding`, `border`, `titleStyle`, `fixed`, and so on) merge key by key so a child can tweak a single padding side or `fixed.offset` without rewriting the whole object, while atomic values like colors and lengths replace wholesale. `id` and `name` are never inherited, and inheritance chains can be arbitrarily deep.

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

Update `caja` once and every derived box picks up the change while staying pinned where it belongs. Pointing `extends` at a nonexistent id emits `calloutStyleExtendsUnknown` (suggesting the closest matching id and falling back to built-in defaults), and circular chains emit `calloutStyleExtendsCycle` (treating involved styles as standalone until the cycle is broken).

In the Sandbox, use the **Based on** control in a box style to link a parent; deleting a parent automatically materializes its settings into any children so existing boxes never shift. Under **Frame styles**, merging styles with **Compare the look only** preserves placement-specific variants as thin child styles whenever **Keep each box where it stands** (the default) is checked.

### The `:::callout` container

Open a callout with `:::callout{type="<id>"}` and close it with a bare `:::` line. The fence supports up to six attributes: `type` (selects the style id), `title` (overrides the style's default title), `span`, `placement`, `columns` (override the style's placement fields), and `label` (prints on the style's label tab—ignored unless the style configures `label`).

Everything inside the fence—optional title, paragraphs, lists, blockquotes, formulas, and resource embeds—renders with the style's `body` and `lists` typography, while headings retain their document styles. Child margins collapse just like running prose. The interior leaves the baseline grid, and following prose snaps back onto the grid with at least `marginBottom` below (the grid wins; `marginBottom` acts as a floor, matching figures and tables). Setting `snapToGrid: false` keeps the exact `marginBottom` instead, leaving following prose off-grid until the next heading or list end. A heading placed immediately before a callout stays glued to it.

Layout behavior and limits in this version:

- **Keeping boxes together vs. splitting.** A callout moves whole to the next column or page unless its style sets `keepTogether: false`—including skipping an empty column shortened by float bands or a band cap whenever a full column can hold it. A box taller than a full column splits automatically using the `keepTogether: false` rules. Only an unsplittable box (such as an oversized figure/table or a `splitMinLines` constraint no cut can satisfy) stays put and overflows, recording a `calloutOverflow` warning in `VDTDocument.warnings` (surfaced in the Sandbox). Since postext 1.25, a `:::columns` group inside a splittable box splits cleanly across its sub-columns; it stays whole—and can overflow—only when `layout.flowColumns: false` or inside a nested box. When a box splits, the fitting part closes the current column (at whole blocks or mid-paragraph down to `splitMinLines` per side; a figure, table, or display formula satisfies a side on its own) and the remainder resumes at the next column or page without the icon, without the title unless `repeatTitle` is set, and optionally with a continuation marker underneath (see [Marks on a split box](#marks-on-a-split-box)).
- **Floats yield to unbreakable boxes.** If a `keepTogether` callout follows immediately after a figure reference, the figure won't steal a float slot that would push the box out of the current column band (either the referencing column or a subsequent empty column that would otherwise hold it). Instead, the figure defers to its next slot—typically the next page—so the box stays smoothly in flow.
- **Full-width span blocks (`span: 'page'`).** In multi-column layouts, a `span: 'page'` box becomes a full-width **span block**, slicing the page into horizontal column bands: columns above close cleanly at the cut line, the box spans the content width, and a fresh band of columns opens underneath. At any naturally level point (top of a page, right below a `span: 'page'` chapter opener, another span block, or a top float band), it drops right in. Arriving mid-page with uneven columns, Postext levels the columns above it the way a compositor would—re-running placement with every column shortened to the same grid height while preserving orphan, widow, and keep-with-next rules—then places the box and resumes columns below. If the cut wouldn't leave room for the box plus the widow minimum of body lines beneath it (or no valid cut converges after a few passes), the box moves to the top of the next page. Text above respects the cut strictly: a paragraph that can't open in a few spare lines beneath a figure moves to the next column (leaving the figure alone), if a block would still cross the cut the cut steps down one line rather than trailing the block, and a split box opening the band cuts cleanly at the line too. With `headings.balancing.beforeSpan` enabled (the default), the band left behind levels off like a chapter end and a splittable box (`keepTogether: false`) fills the remainder of the page before continuing on the next; with `beforeSpan: false`, the page balances normally without forcing a break. Headings directly ahead of a span block do not travel with it. In single-column layouts, `span: 'page'` behaves as a standard inline block.
- **Fixed boxes (`placement: 'fixed'`).** Fixed boxes step outside the text flow (`width: 'auto'` shrink-wraps the title; `'fill'` takes the width of the column beneath the anchor) and pin to their originating page using `fixed.anchor` and `fixed.offset` (defaulting to the bottom-left of the content area). Any text columns beneath the box yield that vertical zone (trimmed from the bottom, or from the top if the column is still empty) just like a float band; if that zone is already occupied by text, a float, or a span block, the box moves to the next page. When a fixed box closes a chapter—followed by a chapter opener, `:::part`, float-barrier box, or document end—Postext levels the columns above it first (`headings.balancing.trailing`) so the closing page finishes cleanly over the badge. Fixed boxes live in `page.floats` and render outside column clips in every backend.
- **Floated boxes (`placement: 'top' | 'bottom'`).** Floated boxes leave the flow where written and claim the first open top or bottom band at or after their reference—at single-column width (`span: 'column'`) or page width (`span: 'page'`)—while surrounding prose fills the vacated space. Like fixed boxes, they live in `page.floats`. A floated box heading a new page takes priority ahead of waiting figures; if an earlier-cited figure still fits underneath it, Postext pairs them on a gallery page even when fewer than three lines of prose remain. Side boxes (`span: 'side'`) never float—they always stack beside text. Since postext 1.18, setting `columns` above `1` on a `span: 'column'` floated box (in style or fence, such as `:::callout{placement="top" columns="2"}`) spans that many adjacent columns at the head of level empty columns or across the foot of the current and following empty columns.
- **Shrink-wrapped titles (`width: 'auto'`).** Sizes the box to its title alone and ignores any child content.
- **Nested callouts.** Placing one `:::callout` inside another creates an independent child box styled with its own background, border, radii, padding, stripe, title, icon, marker, label, and typography at its parent's full inner width. Its vertical margins collapse with adjacent siblings, while `span`, `placement`, `floatBarrier`, and `snapToGrid` are ignored (nested boxes always flow inline). Callouts nest to any depth and work inside `:::columns` groups (staying intact within a single sub-column). When a parent box splits, the cut may land before, after, or inside a nested box (if the nested style permits splitting); every fragment redraws all enclosing frames, and continued nested boxes drop their title and icon just like top-level continuations.
- **Multi-column box interiors (`:::columns`).** A `:::columns{count=N}` … `:::` block divides its children into `N` equal-width columns separated by `columnGap` (overridable per group via `gap`, with optional gutter lines via `rule`). Postext balances column heights across block and line boundaries (a split paragraph or list item resumes at the top of the next column without repeating its bullet), sizes the group to its tallest column, and restores full width underneath. Splittable boxes (`keepTogether: false`, or taller than a column) also split inside `:::columns` groups—flowing column by column for snake groups or stream by stream for parallel (`breaks`) groups (since postext 1.25; see [Document format › `:::columns`](Document-Format-Directives#columns)). Great for two-column key-point summaries or side-by-side tables.
- **Label tabs (`label`).** Passing `label="BOX 1-1"` (e.g., `:::callout{type="box" label="BOX 1-1" title="The octet rule"}`) prints that text in the style's label tab; ignored if the style defines no `label`.

In the Virtual Document Tree, a callout appears as a `type: 'callout'` frame block (carrying its background, stripe, icon, and title on `designOverlay`) followed by its child blocks in the same column, all tagged with the fence's `containerId`. Nested boxes add their own `type: 'callout'` frame and children sharing the top-level `containerId` (so placement and column balancing still treat the whole structure as one unit) plus a `calloutPath` array listing enclosing container ids from outermost to innermost. Tagged PDF maps each nested box to a nested `Div`. Icon resources resolve through the standard image pipeline—the Canvas image registry, HTML's `resourceImageUrl`, and PDF's `resourceBytes`. Reflowable EPUB emits icons first inside the box (hidden from assistive technology) and floats them over side stripes, into icon columns, or onto top corners (or inline along vertical lines in vertical books); tinted `#rrggbb` SVGs are embedded as recolored SVG copies, while bitmaps retain their original colors.

```ts
const resolved = resolveCalloutStylesConfig(config.calloutStyles, resolvedBodyText, resolvedHeadings, resolvedUnorderedLists, config.locale);
// => fills every inherited field from the resolved sections;
//    the optional locale selects localized continuation strings

const minimal  = stripCalloutStylesDefaults(config.calloutStyles);
// => returns undefined for the built-in `note` default; drops static defaults
```

### Numbered statements and proofs

Since postext 1.19, adding `numbering` to a callout style turns it into an automatically numbered statement environment—just like LaTeX's `amsthm` for theorems, lemmas, corollaries, and definitions. Each box prints its label and counter (**Theorem 2.** at the start of its first paragraph), appending any fence `title` in parentheses: `:::callout{type="theorem" title="Bradley–Terry"}` renders as **Theorem 2** (Bradley–Terry)**.** Give the fence an id (`{#thm:main}`) to target it with cross-references: `:ref{id="thm:main"}` prints "Theorem 2", while `\ref{thm:main}` or `style=number` prints "2".

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | — | Prefix word printed before the number, such as `'Theorem'`, `'Lemma'`, or `'Definición'`. |
| `counter` | `string \| false` | the style's `id` | Counter sequence incremented by this style. Multiple styles naming the same counter share one sequence—just like `\newtheorem{lemma}[theorem]` (Theorem 1, Lemma 2, Theorem 3). Pass `'equation'` to share numbering with labelled equations, or `false` to print an unnumbered label (such as a proof's *Proof.*). |
| `numberingTemplate` / `resetOn` / `counterFormat` | `string` / `ResourceCounterReset` / `ResourceCounterFormat` | `'{n}'` / `'never'` / `'decimal'` | Works identically to resource numbering: `'{h1}.{n}'` with `resetOn: 'h1'` produces Theorem 2.1, 2.2… per chapter; `'{h1}.{h2}.{n}'` with `'h2'` resets per section. Shared counters advance together regardless of individual templates. Tokens support format suffixes after a colon—for example, `'{h1:A}.{n}'` renders *Theorem A.1* in lettered appendices. |
| `placement` | `'runIn' \| 'title'` | `'runIn'` | `'runIn'` prepends the label directly onto the box's opening paragraph (creating one if the box begins with a list, formula, or nested box); `'title'` promotes it to the box's title line in `titleStyle` ("Theorem 2 (Bradley–Terry)"). |
| `bold` / `italic` | `boolean` | `true` / `false` | Font styling for the run-in label and suffix, independent of box body styling—so an upright bold label stays upright even inside an italic theorem body (`body.italic: true`). Parenthetical titles always set upright in regular weight. |
| `suffix` | `string` | `'.'` | Punctuation appended after the run-in label (and parenthetical title, if present). |

A proof style simply pairs an unnumbered italic label with a QED `endMark`:

```ts
calloutStyles: [
  { id: 'theorem', numbering: { label: 'Theorem' }, body: { italic: true } },
  { id: 'lemma', numbering: { label: 'Lemma', counter: 'theorem' }, body: { italic: true } },
  { id: 'definition', numbering: { label: 'Definition' } },
  { id: 'proof', backgroundEnabled: false, endMark: '□',
    numbering: { label: 'Proof', counter: false, bold: false, italic: true } },
]
```

In multi-chapter books built chapter by chapter, counters carry over seamlessly via `LayoutContinuation.statementCounters` (populated by `continuationAfter`), and the book outline stores each numbered box's label in `OutlineEntry.numberLabel` so cross-chapter references resolve accurately.

### Typography inside a box

A callout's `body` and `lists` properties override running-text typography inside the box, while specialized elements inherit their document-wide styles:

- **Paragraphs** use the box's `body` settings (font family, size, leading, color, emphasis colors, weights, `italic`, `smallCaps`, alignment, hyphenation, indents, and paragraph spacing), falling back to `bodyText` for any unset field. Inherited emphasis colors keep their palette links, so bold text, italics, and `:ref` labels adapt whenever `colorPalette` changes. (Up to postext 1.4, bold text inside boxes stayed fixed at `#295AA3` regardless of the active Main Color.)
- **Unordered lists** layer the box's `lists` settings (bullet character, color, glyph size/weight/family, indent, gap, item spacing, and margins) over `unorderedLists`, with item copy set in the box's body style. Setting `lists.bulletChar` or `lists.color` to a value different from `unorderedLists` overrides every nesting level; repeating the document value or omitting it preserves per-level styling from `unorderedLists.levels` (keeping nested dashes intact).
- **Ordered lists** inherit `lists.indent`, `gap`, and `itemSpacing`, plus `lists.color` whenever explicitly specified—even if it matches the document's bullet color (omitting `lists.color` keeps `orderedLists.color`; up to postext 1.4, setting `lists.color` equal to `unorderedLists.color` had no effect on numbers). Number font, size, and separator always come from global `orderedLists`, because `lists` configures bullet glyphs only.
- **`:::paragraphs` blocks inside a box** apply their named paragraph style (including inside nested boxes). Unset fields inherit from the document's `bodyText`, not from the enclosing box's `body` (so box-level italics or small caps won't bleed in).
- **`:::columns` groups** inherit the box's body and list typography across every column, separated by `columnGap`.
- **Blockquotes** use the box's body face, size, weights, and small caps (staying italic and grey as in running text). **Headings** keep document heading styles, and **display formulas** keep document math settings.
- **Figures and tables** keep document caption and table styles constrained to the box's inner width, matching regular and bold weights to the box's `body` weights.
- **Chips** keep their chip style, resolving `em` units against the box's body font size.
- **`:::space`** measures vertical space in the box's body lines (see [`:::space`](Document-Format-Directives#space) for collapse rules).
- **Nested callouts** apply their own full style while ignoring `span`, `placement`, `floatBarrier`, and `snapToGrid`.

**Hanging notes.** Table footnotes, numbered legends, and source notes often hang a short marker out at the box's inner edge while aligning the text—and every wrapped turnover line—a fixed distance inward. Since postext 1.71, `body.hangingIndent` handles this across every paragraph of a box (or composed-page frame using that style):

- **A `Dimension` length** indents every line after the first by that exact distance from the inner edge, matching a paragraph style's `hangingIndent` (see [Paragraph styles](Configuration-Styles#paragraph-styles)). The first line starts flush at the edge—or at `body.firstLineIndent` if explicitly set on the box (any first-line indent inherited from `bodyText` is suppressed).
- **`true`** reinterprets `body.firstLineIndent` as the indent for turnover lines, matching `bodyText.hangingIndent`; `false` disables hanging inside a document whose body text hangs. Left unset, the box inherits `bodyText.hangingIndent`.

Pair `hangingIndent` with a matching tab stop so text after any marker snaps straight to the turnover column regardless of marker width:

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

Write each note as its own paragraph, separating the marker from its text with a literal tab or `:tab` (escape leading asterisks with `\*` so Markdown doesn't parse them as bullet items). Because Postext measures hanging indents directly during line breaking, Canvas, PDF, display lists, EPUB (via `padding-inline-start` and negative `text-indent`), and Word export all match. List items keep their own hang (`lists.indent` and `lists.gap`), and `:::paragraphs` blocks keep their own paragraph style's hang. Negative `firstLineIndent` values clamp to `0` so text never spills into box padding. Blockquotes inside a box inherit the hang when `hangingIndent` is `true`, whereas an explicit length applies only to the box's own paragraphs.

### Marks on a split box

By default, when a callout breaks across columns or pages (`keepTogether: false`, or a box taller than one column), continuation fragments omit the title and icon without signaling the split. Two options add traditional editorial continuation cues:

- **`repeatTitle: true`** reprints the box title plus `continuedSuffix` (default `"Key points (cont.)"`) at the head of every continuation fragment using `titleStyle`—so pairing it with `textTransform: 'uppercase'` yields screenplay cues like `"HAMLET (CONT'D)"`. The icon and label tab remain on the opening fragment only.
- **`continuesMarkerEnabled: true`** adds `continuesMarker` (localized by default: `"Continued"` in English, `"Continúa"` in Spanish) inside the bottom of every continued fragment in the box's body font and size—italic unless `continuesMarkerItalic: false`, and flush right unless `continuesMarkerAlign` is `'left'` or `'center'`. The line breaker reserves space for the marker when choosing where to split.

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

Here the page-ending fragment closes with `(MORE)` and the next page opens with `HAMLET (CONT'D)`. Both markers are treated as pagination furniture: tagged as PDF artifacts, hidden from assistive technology in HTML, and stored on `designOverlay` with `artifact: true` in the VDT so screen readers never read the title twice.

### Box designs

Since postext 1.45, `design` lets you attach a full heading-style design band (text, images, rules, and nested boxes; see [Span and advanced design](Configuration-Headings#span-and-advanced-design)) across the inner width of a callout directly beneath its title. Normal child content resumes underneath the band separated by `titleStyle.gap`. If a box splits across columns or pages, its design band renders on the first fragment only.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Active automatically once `design` is configured; set `false` to keep the definition in config without drawing it. |
| `slot` | `DesignSlot` | — | Design elements anchored against the band: `anchor.to: 'container'` targets the inner band below the title (`'page'` and `'bleed'` anchors are ignored inside boxes). |
| `minHeight` | `Dimension` | unset | Minimum height of the band. When omitted, the band shrinks to fit its elements (excluding elements with `reserve: false` or anchored to the middle or bottom of the band). |
| `setsContent` | `boolean` | `false` | When `true`, the design itself renders the box's prose (typically via `{boxText}`) and the box suppresses normal body rendering below the band. Boxes with `setsContent: true` never split—they always move whole. |

Text elements inside a box design support these placeholders:

- `{titleText}`: The rendered box title (fence `title` attribute, falling back to the style's `title`).
- `{boxText}`: The box's body as plain text, one paragraph or list item per line (blank items omitted).
- `{boxText.<n>}`: The `n`-th paragraph or list item (1-based; empty if the box has fewer items).
- `{attr.<key>}`: Any custom attribute written on the fence beyond Postext's built-in attributes—for instance, `:::callout{type="card" kicker="Note"}` populates `{attr.kicker}` with `Note` (missing attributes expand to empty).
- Standard document placeholders: `{title}`, `{subtitle}`, `{author}`, and `{publishDate}`.

Image `resourceId` fields accept the same placeholders so each box can pull in its own asset. (`{boxText}` is exclusive to box designs; heading designs expand it to nothing.)

Pairing `setsContent: true` with `{boxText}` lets one reusable style generate structured cards or exercises straight from simple Markdown. In a handwriting workbook, for example, each callout holds a single practice word: the design prints the model word on the left, then repeats dotted tracing copies across the row (`dotted` and `repeat`; see [Inline marks and outlines](Configuration-Headers-and-Footers#inline-marks-and-outlines)):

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

The first box sets *cat* followed by a row of dotted *cat* tracing guides; the second does the same for *sun*, without repeating the raw Markdown underneath. Edit the word in Markdown and both the model and every dotted copy update automatically. If you leave `setsContent: false`, the design can still read `{boxText}` while the box also renders its normal body below the band.

In the VDT, band elements appear as design blocks on the callout frame's `designOverlay`, alongside the title.

---

← [Configuration: paragraph, chip, code and heading styles, parts](Configuration-Styles) · [Configuration: exercises](Configuration-Exercises) →
