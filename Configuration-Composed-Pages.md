# Configuration: composed pages

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-composed-pages-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-composed-pages-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-composed-pages), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

> **Figure: Separation between configuration template and Markdown content**
> pageTemplates describes frames and styles; the Markdown simply states which text belongs in each slot.
>
> *Design a template once in pageTemplates and reuse it across as many chapters or languages as you need.*

## Page templates

A composed page separates structure from prose. Its geometry lives in a **template** inside your configuration, while its content comes from a four-colon Markdown fence (`::::page{template="…"}`).

Each template defines a set of named rectangles called **frames**, and your Markdown routes each piece of content into a frame by its slot name. Because coordinates never leak into Markdown and prose never leaks into configuration, you can redesign a textbook layout or translate it into ten languages without touching the other side. Define your book's templates in `pageTemplates`:

```ts
const config: PostextConfig = {
  calloutStyles: [{ id: 'caja-azul' }, { id: 'tab-titulo' }],
  pageTemplates: [
    {
      id: 'tema-cajas',
      decoration: {
        elements: [
          { kind: 'image', id: 'fondo', resourceId: '{attr.fondo}', decorative: true,
            placement: { anchor: { to: 'bleed', edge: 'top-left' }, size: { width: 'fill', height: 'fill' } } },
        ],
      },
      frames: [
        { name: 'titulo', takes: 'h1', style: 'tab-titulo' },
        { name: 'texto', flow: true },
        { name: 'dinero', style: 'caja-azul', padding: { right: { value: 62, unit: 'mm' } } },
        { name: 'dinero-fotos', layer: 2, width: { value: 60, unit: 'mm' },
          placement: { anchor: { to: '#dinero', edge: 'top-right' } } },
      ],
      groups: [
        { name: 'pagina', kind: 'stack', gap: { value: 6, unit: 'mm' }, frames: ['titulo', 'texto', 'dinero'] },
      ],
    },
  ],
};
```

At minimum, a template only needs an `id` and a single frame—which then fills the page's content area. Every other property is optional:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier referenced by a page fence (`template="tema-cajas"`). Must be unique across templates; any duplicate id is ignored. |
| `name` | `string` | the id | Human-readable label displayed in the Sandbox. Ignored by the layout engine. |
| `extends` | `string` | none | The `id` of a parent template to inherit from. See [Inheritance and variants](#inheritance-and-variants). |
| `area` | `'content' \| 'trim' \| 'bleed'` | `'content'` | Reference rectangle for frame positioning. `'content'` uses the page's content area (mirrored on left and right pages just like running text); `'trim'` uses the trimmed page; `'bleed'` includes the bleed area. |
| `grid` | `{ columns, rows, columnGap?, rowGap? }` | none | Divides the template area into a cell grid so frames and groups can be placed by cell coordinates (`grid: { col: 2, row: 1, cols: 2 }`, 1-based) instead of explicit `placement`. Gaps default to `0`. |
| `frames` | `FrameConfig[]` | `[]` | The template's frames in declaration order, which determines both measurement order and tie-breaking. See [Frames](#frames). |
| `groups` | `FrameGroupConfig[]` | `[]` | Stacks, rows, and grids of frames that share and negotiate space together. See [Groups](#groups). |
| `decoration` | `DesignSlot` | none | Background images, rules, and boxes rendered with the page, using the same element model as [headers and footers](Configuration-Headers-and-Footers#headers--footers). Text elements accept placeholders only (`{pageNumber}`, `{chapterTitle}`, and `{attr.x}` for page-fence attributes). Elements anchored to a frame or group (`'#dinero'`) move with it automatically. Decoration is positioned after frames and never displaces text. Since postext 1.42, `{headingNumber}` outputs the counter of the first numbered heading placed in a frame with `takes`, and `{headingNumber.titulo}` targets the frame named `titulo`, formatted in the document's numeral system—so a topic badge reads its number directly from the heading instead of repeating it in the fence. Decoration paints beneath frames (only frames with a negative `layer` paint beneath decoration); clicking a decorative text element that overlaps empty space inside a frame targets that element rather than the frame. Since postext 1.48, decoration also supports [path elements](Configuration-Headers-and-Footers#path-elements) (bars, ribbons, chevrons), [connectors](#connectors) linking frames, and [cut elements](Special-Inks-and-Die-Cuts#cut-elements-in-a-page-template) for die-cut shapes. |
| `header`, `footer` | `DesignSlot \| false` | inherited | Running head and folio for the page. When omitted, the page inherits the chapter's header and footer; set to `false` to suppress them. |
| `spread` | `boolean` | `false` | Treats the template as a two-page facing spread laid out as one continuous sheet (see [Composed pages › Spreads](Composed-Pages#spreads)). Spreads always begin on a verso (left page in LTR books, right page in RTL books), inserting a blank page beforehand if necessary. The page fence should also set the `spread` flag; if they disagree, the template wins and raises `spreadMismatch`. |
| `gutter` | `Dimension` | `0` | On a spread, the width of a spine-centered exclusion band that frames avoid unless they set `crossGutter: true`. A frame crossing this band is trimmed at the band's edge on the side holding its center, and a frame starting inside it shifts clear. With `0`, the band collapses to the spine line itself. |
| `variants` | `{ recto?, verso? }` | none | Page-side overrides for right-hand (`recto`) or left-hand (`verso`) pages, structured like a partial template. Because `recto` and `verso` refer to physical sides, both LTR and RTL books work predictably. |
| `overflowTemplate` | `string` | this template | Template used for continuation pages created when a frame overflows via `overflow.continueIn: 'next-page'`. When omitted, Postext reuses the current template with only the continuing frames populated (empty frames collapse). Naming a spread template makes the continuation a spread. See [Composed pages › When the text continues](Composed-Pages#when-the-text-continues). |
| `bodyStyle` | `string` | none | Paragraph style for the page's text, analogous to heading styles. Currently parsed and validated, but not yet applied during layout. |
| `palette` | `string` | none | Page-level color palette override, matching heading styles and parts: comma-separated `entry=#hex` pairs (for example, `tint=#f6c3d0`). Every frame and decoration color linked to that palette entry (or matching its hex value) adopts the override, and a page fence's `palette` attribute takes precedence on top. Applied since postext 1.42 (parsed and ignored in earlier versions). |
| `role` | `string` | `'composed'` | Page role exposed to design elements with a `pages` filter. Setting `'module'` turns the template into a reusable module—a block of frames stacked inside a page's modules group rather than a standalone page (see [Modules](#modules)). Since postext 1.48. |
| `width` | `Dimension \| { percent } \| 'fill'` | `'fill'` | For modules only: sets the module's width inside a modules row or stack as a fixed length, a percentage of the group's width, or `'fill'` (an equal share of whatever space the row's other modules leave). In a grid, the module automatically fills its column. Since postext 1.50. |
| `grow` | `number` | `0` · `'fill'`: `1` | For modules only: relative share of leftover horizontal space in a modules row. A `'fill'` module defaults to at least `1`. Since postext 1.51. |
| `shrink` | `number` | `0` | For modules with an explicit `width`: relative proportion of width the module yields when a modules row exceeds the group's width. Since postext 1.51. |

### Frames

A frame is a named rectangle that holds typeset content. Its `name` is the slot your Markdown targets, and it must be unique across both frames and groups in the same template (since anchors address both with `#name`).

If the template defines a `grid`, a frame is placed using its `grid` cell; otherwise it uses `placement`, following the same rules as a design element: an anchor (`'container'` for the template area, `'page'`, `'bleed'`, or `'#name'` for another frame or group), an edge, an offset, and a size. Anchoring one frame to another keeps them linked—when the target moves or grows, anchored frames follow. If neither `grid` nor `placement` is set, the frame starts at the top-left corner of the template area, spans its full width, and grows vertically to fit its content. For how content flows, chains, and clips across frames, see [Composed pages › How the page is set](Composed-Pages#how-the-page-is-set).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | required | Slot identifier referenced from Markdown. |
| `placement` | `ElementPlacement` | the whole area | Anchor, edge, offset, and size, following [element placement](Configuration-Headers-and-Footers#element-placement) rules. Ignored when the frame is positioned via `grid`. |
| `grid` | `{ col, row, cols?, rows? }` | none | 1-based cell coordinates within the template grid, spanning `cols` × `rows` cells (each defaults to `1`). Cells outside the grid bounds are clamped inside. Ignored when the template has no grid. |
| `width`, `height` | `Dimension \| { percent } \| 'auto' \| 'fill'` | `'fill'`, `'auto'` | A fixed length, a percentage of the template area (0–100), `'auto'` (shrink-wrapped to content), or `'fill'` (stretching to the opposite edge from the frame's anchor). When omitted, the frame checks `placement.size`, then defaults to full width and content height. Since postext 1.42, `width: 'auto'` sizes the frame to its longest line plus padding—capped at available anchor space or `maxWidth` (wrapping longer text there) and floored at `minWidth`. Lines are measured flush left, so a centered title fits tightly around its words. The frame starts at its anchor edge, and anchored siblings follow along, making `'auto'` ideal for tabs or callout headers that must hug their title in any language. Invalid values (such as a negative length or unknown unit) fall back to the default. |
| `minWidth`, `maxWidth`, `minHeight`, `maxHeight` | `Dimension` | none | Size bounds for `'auto'` or `'fill'` dimensions, as well as for group space negotiation. When a minimum exceeds a maximum, the minimum wins; a fixed size outside the bounds is clamped between them (`frameMinMax` warns in both cases). |
| `style` | `string` | frameless | A [callout style](Configuration-Callout-Boxes#callout-styles) id. Frames inherit their visual styling—background, border, padding, stripe, icon, label tab, and title—from callout styles. Tab labels come from Markdown (`:::frame{slot="dinero" label="El dinero"}`). Callout properties that control running-text placement (`placement`, `span`, `columns`, `width`, `fixed`, and so on) do not apply to frames. |
| `padding` | `{ top?, right?, bottom?, left? }` | the style's | Per-side padding overrides on top of the callout style—useful, for instance, when reserving space for images overlaid on a box. |
| `layer` | `number` | `1` | Stacking order for painting. Page decoration sits at layer `0`; negative layers paint beneath decoration. |
| `rotate` | `number` | `0` | Clockwise rotation in degrees. Both the frame box and its content rotate together. |
| `verticalAlign` | `'top' \| 'middle' \| 'bottom' \| 'justify'` | `'top'` | Vertical positioning of content when the frame is taller than its content. |
| `columns`, `columnGap` | `number`, `Dimension` | `1`, the style's | Multi-column layout inside the frame. Headings never sit orphaned at the bottom of a column; under `headings.keepWithNext`, they move to the next column with the text they introduce (since postext 1.46). |
| `exclude` | `'none' \| 'push'` | `'none'` | Set to `'push'` to make text in overlapping frames wrap around this frame's bounds. |
| `wrap` | `'box' \| 'contour'` | `'box'` | When `exclude: 'push'` is active, controls the wrap shape for other frames' text. `'contour'` wraps around the silhouette of images inside the frame (using their polygon or alpha channel; see [Contour wrap](Document-Format-Resources#contour-wrap)). Rotated frames and images without a known contour fall back to rectangular box wrapping. |
| `flow` | `boolean` | `false` | Marks this frame as the default destination for page content that does not specify a slot. |
| `takes` | `'h1'` … `'h6'`, `'toc'` | none | Captures the first unslotted heading of the specified level—so a page title can be written simply as `# Title` at the top of the fence. With `'toc'`, it captures the page's unslotted `:::toc` block and typesets it using the table-of-contents rules (since postext 1.42; see [Composed pages](Composed-Pages)). |
| `next` | `string` | none | Chains overflow to another frame by name on the same page. |
| `overflow.continueIn` | `string` | none | Destination for overflowing content: `'#frame'` (another frame on the same page, like `next`), `'next-page'` (the matching frame on a newly inserted page using `overflowTemplate`), `'template:<id>'` (a new page of that template, targeting its same-named frame or else its flow frame), or `'page:<id>'` (a frame on a later `::::page{id=…}` fence—either the frame named by `'page:<id>#<frame>'` or one left empty by that page's own content; `<id>` may use `{attr.name}` from the fence; see [Composed pages › Jumping to a later page](Composed-Pages#jumping-to-a-later-page)). A frame on a continuation page without its own rule inherits the rule that sent the content (or `'next-page'` after a jump), up to 16 added pages. Jump targets may live in later chapter files of the book (since postext 1.41). |
| `overflow.mark` | `string \| false` | the language's | Continuation label appended when content breaks to another page. When omitted, uses the frame style's `continuesMarker` localized to the document language («Continued», «Continúa», «À suivre»…, matching split tables). Pass a custom string (with `{page}` for the destination page number), or `false` to suppress it. Same-page chains via `next` never display a mark. |
| `overflow.fromMark` | `string` | none | Back-reference label placed at the top of the continued fragment on the destination page, where `{page}` resolves to the originating page number (for example, `"Continued from page {page}"`). If both frames define `fromMark`, the receiving frame's value wins. |
| `fit.shrinkText` | `boolean` | `true` | Allows the engine to scale down the frame's text in 2.5 % steps when earlier reflow steps cannot make the content fit (see [When content does not fit](#when-content-does-not-fit)). |
| `fit.minScale` | `number` | `0.9` | Minimum allowed text scale, between `0` (exclusive) and `1` (values above 1 clamp to 1). Font size, leading, and vertical spacing scale proportionally together. |
| `fit.scaleImages`, `fit.imageMinScale` | `boolean`, `number` | `true`, `0.8` | Controls whether images in this frame and its group siblings may scale down to resolve overflow, and sets the floor scale. |
| `fit.preferContinue` | `boolean` | `true` | When `overflow.continueIn` targets another page, continues onto that page before shrinking images or text—preserving consistent typography across pages. Set to `false` to shrink content first and spill onto another page only if shrinking isn't enough. |
| `pin` | `boolean` | `false` | Locks the frame to its exact template coordinates and size so it never shifts or resizes—ideal for boxes aligned to fixed artwork. Surrounding group frames flow around it. |
| `grow`, `shrink`, `priority` | `number` | `0` | Controls how the frame negotiates space inside a group: `grow` claims leftover space, `shrink` yields space when tight, and lower `priority` frames yield first. |
| `growWith` | `'children' \| string[]` | — | Expands the frame automatically to enclose its nested inner frames (see [Composed-page books](Composed-Page-Books), step 6). |
| `optional` | `boolean` | `false` | Suppresses warnings when a page's Markdown provides no content for this frame. |
| `crossGutter` | `boolean` | `false` | Allows a frame on a spread to bridge the spine gutter. Its text belongs to the page holding the frame's center, while the facing page paints its overlapping half. |
| `rules` | `{ every?, color?, width?, inset? }` | — | Draws horizontal writing rules across the frame's content box—one along the bottom of each line slot that fits inside the frame's height. `every` sets the line pitch (`'line'` by default, matching the frame's text leading, or an explicit length); `color` defaults to mid gray; `width` sets rule thickness (default `0.5 pt`); `inset` adds horizontal breathing room at both ends (or per side via `{ left, right }`). See Ruled frames below. Since postext 1.38. |
| `look` | `{ background?, border?, stripe?, icon?, marker?, titleStyle?, body?, label? }` | — | Overrides visual properties of the frame's callout style using the same keys and nesting: colors (`background`, `border.color`, `stripe.color`, `icon.color`, `marker.color`, `marker.rule.color`, `titleStyle.color`, `body.color`, `body.boldColor`, `body.italicColor`, `label.color`, `label.background`, `label.rule.color`) and text tracking (`body.letterSpacing`). Setting `background` also enables the style's fill; tab colors apply only when the style defines a tab. In child templates, `look` merges key by key over the parent frame. This lets a book reuse a single box geometry across many color tints—either directly here or via a palette-linked fill overridden by `palette`. Individual Markdown blocks can also apply a named override (see [Frame looks](#frame-looks)). Since postext 1.42. |
| `writingMode`, `direction` | `'horizontal-tb' \| 'vertical-rl'`, `'ltr' \| 'rtl'` | the page's | Overrides the page's writing mode or text direction for a single frame—for example, a vertical sidebar on a horizontal page, a horizontal card on a vertical page, or an RTL quotation inside an LTR book. A frame whose writing mode differs from the page's is laid out rotated a quarter turn: lines run vertically along the box's height and stack across its width, with `height: 'auto'` computing the minimum height needed to fit those lines in that width. Text renders identically to a native page of that mode. Setting `direction` changes the frame's story direction just like a `{dir=…}` block (inner blocks with their own `dir` keep it). Since postext 1.39. Since postext 1.40, vertical frames also work on RTL pages (laid out like LTR vertical frames, placed in the mirrored flow, and painted unmirrored); images inside a vertical frame on a horizontal page stand upright with their captions, using the remaining width across the box; and reflowable EPUB exports alternate-mode frames as boxes carrying that writing mode and line length in body ems. Since postext 1.42, images in a vertical frame on a vertical page likewise stand upright with their captions. |
| `overlap` | `'check' \| 'allow'` | `'check'` | Set to `'allow'` to opt this frame out of overlap checks: neither `frameCovered` (whether this frame sits above or below the other) nor `frameOutsideArea` is raised for it. Useful for intentional art overlays or badges that hang halfway off a card. See [Overlap, repeat and module warnings](#overlap-repeat-and-module-warnings). Since postext 1.48. |
| `remove` | `boolean` | `false` | Used inside a child template (`extends`) or a `recto`/`verso` variant to remove an inherited frame by name. |

**Ruled frames.** Activity books and workbooks often need lined answer spaces. Adding `rules` to a frame draws horizontal guidelines that automatically track the frame's height, letting the Markdown control how many lines appear. An empty fixed-height frame draws as many lines as fit; an `'auto'` frame containing `:::space{lines=4}` draws exactly four; and a frame that expands with text adds lines as it grows. Rules render above the frame's background and behind its text across Canvas, HTML, PDF, and fixed-layout EPUB. In the Sandbox, toggle them under **Look** in the frame inspector.

```ts
frames: [
  { name: 'pregunta', style: 'actividad' },
  { name: 'respuesta', rules: { color: { hex: '#93bcd8', model: 'hex' }, width: { value: 0.75, unit: 'pt' } } },
],
groups: [{ name: 'actividad', kind: 'stack', gap: { value: 3, unit: 'mm' }, frames: ['pregunta', 'respuesta'] }],
```

```markdown
:::frame{slot="respuesta"}

:::space{lines=4}

:::
```

### Groups

A group coordinates a set of frames—stacking them vertically (`'stack'`), lining them up horizontally (`'row'`), or arranging them in cells (`'grid'`)—so they share space and move as a unit. Inside a group, each frame's individual position along the group's primary axis is ignored; the group positions its members sequentially with `gap` between them. Whenever one frame grows, following frames shift cleanly out of the way. Other frames and decorative elements can also anchor directly to a group's bounding box (`'#pagina'`).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `string` | required | Unique identifier across all frames and groups in the template. |
| `kind` | `'stack' \| 'row' \| 'grid'` | `'stack'` | Layout direction: vertical stack, start-to-end row, or multi-column grid (`'grid'` since postext 1.48; see [Grids that repeat a frame set](#grids-that-repeat-a-frame-set)). |
| `frames` | `string[]` | `[]` | Ordered list of member frame names. Each frame can belong to at most one group; unknown or already-assigned names are skipped. Repeating grids use `repeat.frames` instead. |
| `columns` | `number` | `1` | For grids: number of equal-width columns. |
| `columnGap`, `rowGap` | `Dimension` | the group's `gap` | For grids: horizontal spacing between columns and vertical spacing between rows. |
| `rowAlign` | `'start' \| 'center' \| 'end' \| 'stretch'` | `'stretch'` | Aligns cells (in a grid) or modules (in a modules row or grid) that are shorter than their row. With `'stretch'`, a grid cell's main frame stretches to the row height (up to `maxHeight`) whenever its height is `'auto'` or `'fill'`. In a modules row or grid, `'stretch'` lays the shorter module in a full-row-height container so its background and `'fill'` frames reach the bottom—and since postext 1.51, its bottom-anchored `'auto'` frames stretch too (excluding shrink-to-fit `width: 'auto'` frames). |
| `repeat` | `{ frames, max? }` | none | For grids: defines a frame set that repeats once per matching item in the Markdown. The first frame in `frames` serves as the cell's main frame; optional `max` caps the number of cards, sending extras to the flow frame (`repeatOverflow`). |
| `modules` | `boolean` | `false` | Accepts the page's `:::module` blocks in Markdown order, separated by `gap`—stacked vertically (`'stack'`), side by side (`'row'`), or across `columns` (`'grid'`, since postext 1.50). Ignores `frames`. See [Modules](#modules). Since postext 1.48. |
| `overflow.continueIn` | `'next-page' \| 'template:<id>'` | none | For modules groups: sends any module that doesn't fit onto a continuation page as an intact block. When omitted, the overflowing module clips at the group's bottom and its frames climb the reflow ladder. |
| `within` | `string` | none | Nests this modules group inside another modules group by name (arbitrary nesting depth since postext 1.51). Each contiguous run of matching modules renders where its first module appears—as rows inside a stack, or as a cell inside a row or grid. Since postext 1.50. |
| `templates` | `string[]` | none | For a nested (`within`) modules group: lists the module template ids it claims. When omitted, matches all modules (or only those claimed by its nested child groups, if any). A module goes to the first matching group, falling back to the page's top-level modules group. |
| `gap` | `Dimension` | `0` | Spacing between adjacent frames or modules in the group. |
| `placement`, `grid` | as frames | its frames' box | Explicit bounding box for the group. When omitted, the group starts at its first frame's position and extends as far as its members need. |
| `align` | `'start' \| 'center' \| 'end' \| 'space-between'` | `'start'` | Distributes leftover space inside the group when no member has `grow`. |
| `remove` | `boolean` | `false` | Used inside a child template (`extends`) or a variant to remove an inherited group by name. |

### How groups share space

Each frame starts with a declared height—either a fixed `height` or `'auto'` (sized to its content, bounded by `minHeight` and `maxHeight`). When adapting an existing print layout, set each box's drawn height as its `minHeight`: short copy preserves the original box proportions, while longer translations expand smoothly downward. In every pass, Postext evaluates the template twice—first as declared, then adapted to the actual content—recording every adjustment in the [reflow log](Composed-Pages#reflow-log).

**Stack.** Frames stack vertically at their heights, separated by `gap`. Each member retains its own horizontal position and width while the stack controls vertical placement.

- **Unbounded stacks** (no explicit `placement` or `grid`) start at their first frame's position—whether from `placement` or a template `grid` cell—and extend downward to the bottom of the template area. When one frame expands, every frame beneath it shifts down by the same amount.
- **Bounded stacks** (with an explicit group box) distribute space inside that rectangle. If the frames exceed the box, frames with `shrink > 0` yield space first, starting with the lowest `priority` (sharing proportionally to `shrink` within the same priority) and never shrinking below `minHeight`. Leftover space goes to frames with `grow > 0` (proportionally, up to `maxHeight`); if no frame grows, `align` positions the stack (`'end'` at the bottom, `'center'`, or `'space-between'`). Group members without their own `placement` use the group's box as their reference area.
- **Last-resort yielding.** If the stack still overflows after `shrink` is exhausted, frames closest to the bottom yield first down to their `minHeight`. Fixed-height frames hold their exact height—ensuring an empty answer box or image slot beneath a growing callout stays intact while the callout's text yields instead. No frame extends past the group's bottom edge: any overflowing frame climbs the reflow ladder (see [When content does not fit](#when-content-does-not-fit)), and whatever still doesn't fit clips at the boundary and reports `frameOverflow`. A frame forced below its `minHeight` or fixed height is reported even if empty.
- A frame with `height: 'fill'` requests its `minHeight` and claims spare space as if it had `grow: 1`.

**Row.** Frames sit side by side from left to right at their declared widths, sharing a common row height. In a bounded row, that height is the group box's height; in an unbounded row, it is the tallest explicit `height` or `minHeight` among its members (ignoring `'auto'`-only frames), or the tallest member's content height if none declare a height (fixed-height frames keep their own height).

If a frame's text overflows the row's height, it automatically negotiates extra width—first claiming any spare row width, then borrowing width from siblings with `shrink > 0` (lowest `priority` first, never squeezing a sibling narrower than its own text can fit). The frame takes the smallest whole-millimeter increase that makes its text fit. If even all available width isn't enough, it takes none, and an unbounded row grows taller instead. This lets cards with `height: 'auto'` and a `minHeight` rebalance widths at their target height, expanding vertically only when no card has width to spare. Leftover width goes to frames with `grow > 0`, and then to `align`.

**Pins.** Setting `pin: true` freezes a frame at its template coordinates and dimensions even if its anchor moves or grows—essential for boxes that must align precisely with background artwork. Inside a group, other frames flow around a pinned frame while preserving `gap` on both sides; an external pinned frame that overlaps a group's path behaves the same way.

**Decoration.** Decorative elements anchored to a frame (`anchor: { to: '#dinero' }`) track that frame as it grows or shifts. Set `pin: true` on a decorative element to anchor it to the frame's original template position instead.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `pin` (decoration element) | `boolean` | `false` | On composed-page decoration: keeps an element anchored to a frame locked at that frame's original template position, ignoring content growth or group reflow. Ignored on headers, footers, and heading designs. |

Here are three stacked textbook callout boxes, each preserving its drawn minimum height while expanding smoothly when its copy grows:

```ts
frames: [
  { name: 'dinero', style: 'caja-azul', width: { value: 186, unit: 'mm' }, minHeight: { value: 36, unit: 'mm' },
    placement: { anchor: { to: '#texto', edge: 'below' }, offset: { y: { value: 9, unit: 'mm' } } } },
  { name: 'dinero-fotos', layer: 2, width: { value: 58, unit: 'mm' },
    placement: { anchor: { to: '#dinero', edge: 'top-right' } } },
  { name: 'gasto', style: 'caja-verde', width: { value: 186, unit: 'mm' }, minHeight: { value: 62, unit: 'mm' } },
  { name: 'ahorro', style: 'caja-amarilla', width: { value: 186, unit: 'mm' }, minHeight: { value: 30, unit: 'mm' } },
],
groups: [{ name: 'cajas', kind: 'stack', frames: ['dinero', 'gasto', 'ahorro'], gap: { value: 12, unit: 'mm' } }],
```

Space negotiation is completely deterministic and page-local: given the same content, template, and typography, Postext always measures in the same order and produces the exact same page. Editing one composed page never disturbs any other page, provided its content stays on that page.

**Holding frames at the bottom of a card (since postext 1.42).** When a lower frame is merely anchored below the text above it, a shorter or longer translation shifts that lower frame up or down while the card background stays fixed. To pin lower elements—such as a map or diagram—firmly to the bottom of a card, place all of the card's frames inside a bounded stack matching the card's height:

- Give the upper text frame `grow: 1` and `shrink: 1` so it absorbs spare space and yields when tight.
- Give the bottom-pinned frame a `minHeight`.

With shorter text, the upper frame expands and the bottom frame stays anchored in place. With longer text, the bottom frame holds its `minHeight` while the upper text scales down—and if it still overflows, Postext raises `frameOverflow` and records `textScaled` and `overflow` in the reflow log for the upper frame. (By contrast, anchoring a frame to `bottom-left` of the container also holds it in place, but creates no relationship with the frames above it: longer text simply runs over it without squeezing or reporting an overlap.)

```json
{
  "frames": [
    { "name": "texto", "grow": 1, "shrink": 1 },
    { "name": "mapa", "minHeight": { "value": 60, "unit": "mm" } }
  ],
  "groups": [{
    "name": "tarjeta", "frames": ["texto", "mapa"], "gap": { "value": 4, "unit": "mm" },
    "placement": {
      "anchor": { "to": "container", "edge": "top-left" },
      "size": { "width": "fill", "height": { "value": 140, "unit": "mm" } }
    }
  }]
}
```

Because a growing frame stretches to fill all leftover vertical room regardless of how little text it holds, giving it a visible background fill would paint that entire stretch. Instead, paint the card background in the template's `decoration` and leave the growing text frame unstyled.

### Grids that repeat a frame set

Photo galleries, activity cards, and captioned portrait grids all repeat the same card layout over and over. Instead of duplicating frame definitions for every card, define the frames of a single card once (the **frame set**) and attach `repeat` to a `'grid'` group. Postext then instantiates one card per matching item in your Markdown—so adding a card in a new edition or translation requires zero template changes. Since postext 1.48.

```ts
frames: [
  { name: 'titulo', takes: 'h1' },
  { name: 'foto', style: 'marco', placement: { anchor: { to: '#titulo', edge: 'below' }, offset: { y: { value: 6, unit: 'mm' } } } },
  { name: 'pie', style: 'pastilla', width: 'auto', layer: 2, overlap: 'allow',
    placement: { anchor: { to: '#foto', edge: 'bottom' }, offset: { y: { value: 4, unit: 'mm' } } } },
],
groups: [{
  name: 'fotos', kind: 'grid', columns: 3,
  columnGap: { value: 6, unit: 'mm' }, rowGap: { value: 10, unit: 'mm' },
  repeat: { frames: ['foto', 'pie'] },
}],
```

- **The frame set.** The first frame listed in `repeat.frames` is the cell's **main** frame: it spans the cell width and follows its own height rule (`'auto'` fits its content, clamped between `minHeight` and `maxHeight`). All other frames in the set keep their template placement anchored to the main frame or to one another—in the example above, the caption pill hangs from the bottom of the photo. Any frame in the set anchored to an outside frame stays where that external anchor puts it.
- **Items.** Each `:::frame{slot="foto"}` block in the page creates a new card (blocks targeting a repeated slot are never merged). Nested blocks targeting sibling frames of the set (`:::frame{slot="pie"}`, `::resource{… slot="pie"}`) route into that card's companion frames, while everything else fills the main frame. See [Composed pages › Repeated slots](Composed-Pages#repeated-slots).
- **Instance names.** Generated frames are numbered from 1 as `<frame>[n]`—for example, `foto[2]` and `pie[2]` for the second card. Warnings, the reflow log, source maps, and the Sandbox all use these names. Frame ids take the form `cp<n>:foto[2]`, decoration elements and connectors can target `'#foto[2]'`, a connector's `to: '#foto[*]'` targets every card on the page, and anchoring to bare `'#foto'` targets the grid's overall box.
- **Cells and row alignment.** Cells populate rows from the inline start edge (so RTL pages fill right to left). Each row matches the height of its tallest cell, including elements overhanging above or below the main frame (such as tabs or pills); `rowAlign` aligns shorter cells. The grid uses its own `placement` or `grid` cell if specified; otherwise it starts at the main frame's template position and runs to the right and bottom edges of the template area.
- **Overflow.** If a row extends past the bottom of the grid, it clips there: each card climbs the reflow ladder independently, and the last clipped card reports `frameOverflow`. Setting `overflow.continueIn` (`'next-page'` or `'template:<id>'`) on the main frame continues the grid **by whole rows** onto an added page whose template repeats the same frame set. A single cell taller than the entire grid warns instead of looping indefinitely.
- **Item cap (`max`).** Items beyond `repeat.max` spill into the page's flow frame (or after the page if none exists), raising `repeatOverflow` for each extra item.

A `'grid'` group without `repeat` simply places its listed `frames` sequentially into grid cells in order. Listing a repeated-set frame inside another group skips it there (`groupFrameTwice`), and referencing a nonexistent frame raises `groupFrameUnknown`. `grow` and `shrink` do not apply to grid rows, and `redistribute` does not apply to grid cards.

### Modules

Textbook and magazine pages often assemble recurring building blocks in different combinations—a callout paired with a photo, a three-node concept tree, a four-photo grid beneath a subhead. Creating a separate page template for every permutation quickly becomes unmanageable.

A **module** solves this by letting you design each reusable block once: define a template with `role: 'module'` containing its own frames, groups, and decoration (including connectors), without creating a standalone page. A page template then declares a group with `modules: true`, and the page's Markdown chooses which modules to place and in what order (see [Composed pages › Modules in a page](Composed-Pages#modules-in-a-page)). Since postext 1.48.

```ts
pageTemplates: [
  { id: 'tema', frames: [{ name: 'titulo', takes: 'h1' }],
    groups: [{ name: 'cuerpo', modules: true, gap: { value: 8, unit: 'mm' },
      placement: { anchor: { to: '#titulo', edge: 'below' }, offset: { y: { value: 6, unit: 'mm' } },
        size: { width: 'fill', height: 'fill' } } }] },
  { id: 'arbol', role: 'module',
    frames: [
      { name: 'raiz', style: 'nodo', width: { value: 56, unit: 'mm' }, placement: { anchor: { to: 'container', edge: 'top' } } },
      { name: 'izq', style: 'nodo', width: { value: 56, unit: 'mm' },
        placement: { anchor: { to: '#raiz', edge: 'below' }, offset: { x: { value: -44, unit: 'mm' }, y: { value: 10, unit: 'mm' } } } },
      { name: 'der', style: 'nodo', width: { value: 56, unit: 'mm' },
        placement: { anchor: { to: '#raiz', edge: 'below' }, offset: { x: { value: 44, unit: 'mm' }, y: { value: 10, unit: 'mm' } } } },
    ],
    decoration: { elements: [
      { kind: 'connector', id: 'ramas', routing: 'tree', from: { to: '#raiz' }, to: [{ to: '#izq' }, { to: '#der' }] },
    ] } },
],
```

- **Allowed properties.** A module may contain `frames`, `groups` (including repeating grids), `decoration`, and connectors. Page-level properties (`area`, `header`, `footer`, `variants`, `spread`, `gutter`, and `overflowTemplate`) do not apply to modules; setting any of them reports `unknownConfigValue` and is ignored. `extends` works between modules (extending a module automatically produces a module).
- **Bounding box.** A module spans the width of its group and grows to the height of its frames; a stack group places modules from top to bottom separated by `gap`. Inside a module, `'container'` refers to the module's own box—for frame sizing (`'fill'` and percentages) and decoration alike—so a background box sized to `{ to: 'container', edge: 'bottom' }` wraps the entire module regardless of how tall its copy becomes.
- **Scoped naming.** Every frame, group, and decorative element inside a module is scoped by the module's instance name as `<name>.<frame>`—using the explicit `name="ramas"` from Markdown, or `<template>[n]` counted per template on that page (for example, `arbol[2].raiz`). Internal anchors, `next`, `continueIn: '#x'`, and connectors are rewritten automatically to stay within that instance, so two identical trees on the same page never cross-wire. Full frame ids read `cp0:arbol[2].raiz`.
- **Overflow.** If a module extends past the bottom of its group, it clips there and its frames climb the reflow ladder, raising `frameOverflow` once for the group. Adding `overflow.continueIn` (`'next-page'` or `'template:<id>'`) to the modules group pushes the first non-fitting module—and every module after it—**intact** onto the added page under the same names, starting at the top of that page's modules group. In a modules row or grid, entire rows move together so side-by-side modules are never split across pages.
- **Side-by-side layouts.** Set `kind: 'row'` on a modules group to lay modules from inline start to end—each using its template's `width` (fixed length, `{ percent: 48 }`, or `'fill'` for an equal share of remaining width), with the row matching its tallest module. Set `kind: 'grid'` to place modules across `columns` equal columns, row by row. Use `rowAlign` to position modules shorter than their row. Rows follow the inline reading direction, starting on the right on RTL pages. Since postext 1.50.
- **Nested sub-groups in a stack.** A modules group with `within: '<stack>'` lives inside the page's modules stack and claims the module types listed in `templates`: each contiguous run of matching modules in Markdown automatically renders as a row or grid right where its first module appears. In the snippet below, two `aviso` blocks followed by four `tarjeta` blocks produce a two-box row above a 2 × 2 card grid, while the Markdown remains a flat sequence of `:::module` blocks.
- **Arbitrary nesting.** Since postext 1.51, `within` can target any modules group to any depth. For instance, placing a row `banda` inside `cuerpo` and a vertical stack `columna` inside `banda` lets a box sit beside a two-card column. Any page frame anchored to `#banda` is positioned once the modules resolve.
- **Flexible rows.** Since postext 1.51, leftover horizontal space in a modules row distributes according to each module's `grow`, and rows wider than their group yield space according to `shrink`.
- **Current limitations.** Nesting a `:::module` inside another module (`moduleNested`) and using template `grid` cells inside a module are not yet supported.

```ts
groups: [
  { name: 'cuerpo', modules: true, gap: { value: 8, unit: 'mm' } },
  { name: 'par', modules: true, within: 'cuerpo', kind: 'row', templates: ['aviso'], gap: { value: 6, unit: 'mm' } },
  { name: 'tarjetas', modules: true, within: 'cuerpo', kind: 'grid', columns: 2, templates: ['tarjeta'], gap: { value: 6, unit: 'mm' } },
],
```

### When content does not fit

When a frame's content outgrows the space its group allocates, Postext walks up the [reflow ladder](Composed-Pages#when-it-still-does-not-fit) in order and stops at the first rung that resolves the overflow:

1. Claim free space up to `maxHeight`.
2. Push or yield space among group siblings.
3. Scale down images inside the frame and group.
4. Squeeze sibling frames down to their minimum heights.
5. Scale down the frame's text.
6. Continue onto another frame or page.

These frame options control how far each rung can go:

- `maxHeight` on a fixed-height frame lets the frame expand up to that ceiling before any scaling occurs.
- `minHeight` on sibling frames sets how much space they can yield (no frame ever shrinks below what its own content needs).
- `fit.scaleImages` and `fit.imageMinScale` control whether images in the frame and its group can shrink, and down to what scale (`0.8`, or 80 %, by default).
- `fit.shrinkText` and `fit.minScale` control whether text can shrink, and down to what scale (`0.9`, or 90 %, by default). Font size, leading, and spacing scale together while the frame box keeps its dimensions.
- `overflow.continueIn` specifies where remaining content spills if earlier steps aren't enough: another frame or another page (`'next-page'`, `'template:<id>'`, or `'page:<id>'`), resuming at full type size after `overflow.mark`. By default (`fit.preferContinue: true`), a frame configured to continue on another page spills there *before* shrinking images or text, preserving uniform type size across pages; set `fit.preferContinue: false` to shrink first and spill only as a last resort.

Scaling steps down in 2.5 % increments and selects the largest step that fits—so text that runs one line long sets at 97.5 % rather than jumping straight to the floor. To lock a box's type size, set `fit: { shrinkText: false }`; to prevent images from shrinking across a group, set `fit: { scaleImages: false }` on the group's frames:

```ts
{ name: 'recuadro', style: 'recuadro', height: { value: 63, unit: 'mm' }, maxHeight: { value: 75, unit: 'mm' },
  fit: { minScale: 0.85, imageMinScale: 0.9 } }
```

Any content that still cannot fit triggers `frameOverflow`, complete with the rungs attempted and actionable adjustment proposals; see [The warning and its proposals](Composed-Pages#the-warning-and-its-proposals).

### Inheritance and variants

Most books share a handful of base page grids with small per-section variations. With `extends`, a template inherits from a parent template (which may itself extend another) and overrides only what differs:

- Scalar and top-level fields such as `area`, `header`, and `overflowTemplate` replace the parent's value. `grid` merges key by key. `spread`, `gutter`, and `role` are inherited as well, whereas `id`, `name`, and `extends` belong solely to the child template.
- `frames` and `groups` merge **by name**: matching an inherited name overrides only the keys you specify while keeping the rest (`fit`, `overflow`, and `padding` merge key by key; `placement` replaces wholesale). Add `remove: true` to drop an inherited frame or group, or introduce a new name to append it after the inherited entries.
- `decoration.elements` merge by `id` in the same way; elements with a new `id` (or no `id`) are appended. Since postext 1.42, `{ id: 'head-even', remove: true }` in a child template or variant removes the inherited element with that `id` (unknown ids are no-ops, and a replacement element with the same `id` may follow immediately in the same array).

`variants.recto` and `variants.verso` follow the exact same merge rules for right-hand and left-hand pages. Variants apply after the full `extends` chain resolves, starting from the root template's variant down to the child's. Because spreads occupy both sides at once, variants do not apply to spreads. A decoration element inside a variant whose `parity` contradicts that side is never drawn (`unknownConfigValue`).

```ts
pageTemplates: [
  { id: 'tema', frames: [{ name: 'texto', flow: true }, { name: 'margen', width: { value: 30, unit: 'mm' },
      placement: { anchor: { to: 'container', edge: 'top-left' } } }],
    variants: { recto: { frames: [{ name: 'margen', placement: { anchor: { to: 'container', edge: 'top-right' } } }] } } },
  { id: 'tema-sin-margen', extends: 'tema', frames: [{ name: 'margen', remove: true }] },
]
```

When the Sandbox saves a template, explicit values that happen to match defaults are preserved—so a child template or variant can reliably reset an inherited property back to its default.

Programmatically, call `resolvePageTemplate(config, id, { parity })` to inspect a fully merged template (with its `extends` chain flattened, side variant applied, defaults populated, and references resolved), and call `validatePageTemplates(config)` to retrieve configuration warnings.

### Drawn when the page says

Decorative elements—along with elements inside a template's `header` or `footer`—can opt in or out per page using `when` and `unless`, each naming a page-fence attribute. Setting `when: 'folio'` renders the element only when the page fence includes `folio`; setting `unless: 'frontmatter'` hides it whenever the fence includes `frontmatter`. An attribute counts as set whether written as a bare flag (`::::page{template="pagina" frontmatter}`) or given any value other than `false`. This lets a single template handle both front-matter pages (no folio, no accent band) and body pages, driven purely by the Markdown. Since postext 1.50.

```ts
decoration: { elements: [
  { kind: 'box', id: 'band', unless: 'frontmatter',
    placement: { anchor: { to: 'page', edge: 'top-left' }, size: { width: 'fill', height: { value: 12, unit: 'mm' } } },
    style: { backgroundColor: { hex: '#2a6f97' } } },
  { kind: 'text', id: 'folio', when: 'folio', content: '{pageNumber}',
    placement: { anchor: { to: 'page', edge: 'bottom-center' }, offset: { y: { value: -8, unit: 'mm' } } } },
] }
```

- Any element anchored to or sized relative to a suppressed element is suppressed automatically too.
- When both `when` and `unless` are present, the element renders only when the `when` attribute is set and the `unless` attribute is not.
- Document-level and section-level running heads honor `when` and `unless` as well. Standard flowing pages have no page fence, so no attributes are set on them. Heading, part, and callout box designs ignore these keys.
- Passing a non-string, an empty string, or using `when`/`unless` in a heading, part, or box design raises `unknownConfigValue` and is ignored. `postext check` also flags `conditionNeverMet` when a `when`/`unless` condition or `{attr.x}` placeholder references an attribute no page fence ever sets.
- After layout, `folioMissing` warns when a page lacks a folio or running head that most pages of the same template and side display—excluding pages whose fence explicitly turns it off. Since postext 1.53.
- In the Sandbox, running-head and decoration cards expose **Drawn when the page says** and **Not drawn when the page says** pickers pre-populated with the attributes used in your book's fences.

### What the layout applies

The layout engine applies frame placement and sizing (grids, anchors, `min`/`max` bounds, `verticalAlign`), callout `style` and `padding`, `columns`, `rules`, `layer`, `rotate`, `exclude` (and `wrap`), `flow`, `takes`, `next`, `overflow.continueIn` (`"#frame"`, `"next-page"`, `"template:<id>"`, `"page:<id>"`) along with `overflow.mark` and `overflow.fromMark`, and `fit` scaling (see [When content does not fit](#when-content-does-not-fit)). It also applies group space negotiation (`grow`, `shrink`, `priority`, `pin`, `gap`, `align`; see [How groups share space](#how-groups-share-space)) and template-level `area`, `grid`, `decoration`, `header`, `footer`, `variants`, `spread`, and `overflowTemplate`.

Feature rollout milestones:

- **Since postext 1.39**: frame-level `writingMode` and `direction`.
- **Since postext 1.42**: template `palette`, frame `look`, and shrink-to-fit `width: 'auto'`.
- **Since postext 1.48**: `'grid'` groups and `repeat`, module groups and module templates, decorative connectors and path elements, and frame `overlap`.

Parsed and validated, but not yet applied during layout: template-level `bodyStyle`.

### Spreads

In a spread template (`spread: true`), every coordinate spans the combined double-page sheet with the spine running down the center. `area`, `grid`, anchors to `container`, `page`, and `bleed`, and `'fill'` dimensions all operate on the full spread width. `bleed` extends past the top, bottom, and outer edges—never into the spine. Here is a double-page textbook timeline expressed as a single spread template:

```ts
pageTemplates: [{
  id: 'linea-tiempo',
  spread: true,
  gutter: { value: 10, unit: 'mm' },
  grid: { columns: 6, rows: 12, columnGap: { value: 12, unit: 'mm' }, rowGap: { value: 3, unit: 'mm' } },
  frames: [
    { name: 'titulo', takes: 'h1', style: 'tab-titulo' },
    { name: 'texto', flow: true, width: { value: 196, unit: 'mm' },
      placement: { anchor: { to: '#titulo', edge: 'below' } } },
    { name: 'recuadro', style: 'recuadro', grid: { col: 4, row: 1, cols: 3, rows: 4 }, height: 'auto' },
    { name: 'banda-1', style: 'banda', grid: { col: 1, row: 5, cols: 3 }, height: { value: 8, unit: 'mm' } },
    { name: 'banda-2', style: 'banda', crossGutter: true, width: 'fill', height: { value: 8, unit: 'mm' },
      placement: { anchor: { to: '#banda-1', edge: 'right-of' }, offset: { x: { value: 2, unit: 'mm' } } } },
    { name: 'era-1', style: 'era', grid: { col: 1, row: 6, rows: 2 }, height: 'auto' },
    // … era-2 to era-6, one grid column each, and the notes under the strip
    { name: 'tira', crossGutter: true, grid: { col: 1, row: 8, cols: 6, rows: 3 } },
  ],
}]
```

Setting `columnGap` wider than `gutter` keeps every column of a symmetric grid naturally clear of the spine so nothing gets shifted. The second band and the image strip opt in to `crossGutter: true` to run continuously across the fold—each is read as belonging to the page holding its center and painted across both pages. All copy, including the era tab labels, stays cleanly in Markdown.

In vertical (`vertical-rl`) books, a spread operates in the pages' vertical flow coordinate system, just like single composed pages: the top of each page sits along the right edge and lines run downward, so template `x` runs down the sheet while `y` progresses from the right edge toward the left. The sheet orders the right page followed by the left along `y`, placing the spine across the template; `gutter`, `crossGutter`, and the page split all follow that axis, while decoration still lays across the physical sheet and splits at the spine. Because a horizontal timeline template would come out rotated on a vertical book, author vertical templates in the vertical flow frame (since postext 1.38). Any card that should read horizontally across a vertical spread can set `writingMode: 'horizontal-tb'` to stand upright (since postext 1.39).

### Connectors

A connector is a decorative vector line that links frames—ideal for tree branches, org charts, timeline ticks, flowchart arrows, or callout pointers aimed at a specific spot on a map. Because connectors resolve *after* frames settle into their final boxes, lines stay attached automatically even when text expands, translations run longer, or a group shifts its frames. Every output draws them as crisp vectors, eliminating the need for pre-rendered line art. Connectors belong inside a page template's or module's `decoration`; placing one in a running head or heading design (which has no frames to link) raises `unknownConfigValue` and is skipped. Since postext 1.48.

```ts
decoration: {
  elements: [
    { kind: 'connector', id: 'ramas', routing: 'tree', radius: { value: 2, unit: 'mm' },
      width: { value: 1.25, unit: 'pt' }, from: { to: '#raiz' }, to: [{ to: '#a' }, { to: '#b' }], endCap: 'arrow' },
  ],
},
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `kind`, `id` | `'connector'`, `string` | required | Element type (`'connector'`) and unique id, matching other decoration elements. |
| `from` | `ConnectorEnd` | required | Starting endpoint of the line (or the parent node in a tree). |
| `to` | `ConnectorEnd \| ConnectorEnd[]` | required | Destination endpoint, or an array of endpoints (one line per target, or the children of a tree). Use `'#card[*]'` to connect to every instance of a [repeating grid](#grids-that-repeat-a-frame-set) on the page. |
| `routing` | `'straight' \| 'elbow' \| 'tree'` | `'elbow'` | Path geometry: `'straight'` draws a direct segment; `'elbow'` draws orthogonal segments (a Z-bend between facing sides or an L-bend between perpendicular sides); `'tree'` draws a trunk from `from` to a shared crossbar with individual drops to each child. |
| `trunk` | `number` | `0.5` | Position of an elbow's middle segment or a tree's crossbar between endpoints: `0` sits at `from`, `1` at the nearest `to`. Setting `trunk: 0` on a tree omits the crossbar and drops lines straight from the parent's edge to each child—useful for timeline ticks. |
| `radius` | `Dimension` | `0` | Corner radius for rounding bends in `'elbow'` and `'tree'` connectors. |
| `color` | `ColorValue` | the main color | Stroke color. Palette-linked colors inherit template, page-fence, and part palette overrides just like rules. Including an alpha channel (`#rrggbbaa`) makes the line and its caps translucent so underlying imagery shows through (since postext 1.49). |
| `opacity` | `number` | `1` | Stroke and cap opacity from `0` to `1`, multiplied with the color's own alpha. Kept separate from `color` so palette-linked colors stay linked. You can build a cased line by stacking two connectors—a wider pale stroke at `opacity: 0.6` beneath a dashed stroke. Since postext 1.49. |
| `width`, `dash` | `Dimension`, `Dimension[]` | `0.75pt`, solid | Stroke weight and optional dash pattern (alternating on/off lengths). |
| `startCap`, `endCap` | `'none' \| 'dot' \| 'arrow' \| 'ring' \| 'bar'` | `'none'` | Terminal markers at `from` and every `to`: a filled `'dot'` centered on the endpoint, an `'arrow'` whose tip touches the endpoint, a hollow stroked `'ring'` centered on the endpoint (with the line stopping at its rim), or a perpendicular `'bar'` matching the line width (`'ring'` and `'bar'` since postext 1.49). |
| `capSize` | `Dimension` | 3 × `width` | Diameter of a dot or ring, or length of an arrowhead or bar. |
| `over` | `boolean` | `true` with an `anchor` end, else `false` | Controls whether the connector paints above all frames (`true`) or with decoration beneath them (`false`). When omitted, connectors targeting an image `anchor` paint above frames so pointers stay visible over artwork, while frame-to-frame connectors stay behind. |
| `pin` | `boolean` | `false` | Connects the frames' original template boxes rather than their final reflowed positions. |
| `parity`, `pages`, `when`, `unless` | as other elements | `'all'` | Conditional page filters determining which pages render the connector. |

Each endpoint (`ConnectorEnd`) identifies a target box and attachment point:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `to` | `'#name'` | required | Target frame, group, repeating-grid instance (`'#foto[2]'`), or decoration element. |
| `side` | `'top' \| 'bottom' \| 'left' \| 'right' \| 'start' \| 'end'` | side facing the other end | Box edge where the line attaches. `start` and `end` respect the page's inline reading direction. When omitted, Postext picks the side facing the opposite box across the larger gap; tree children automatically face their parent. |
| `at` | `'start' \| 'center' \| 'end' \| number` | `'center'` | Position along that edge—named or as a fraction from `0` to `1`. Horizontal edges start from the inline start side; vertical edges start from the top. |
| `gap` | `Dimension` | `0` | Stand-off distance between the box edge (or anchor point) and the end of the line. |
| `anchor` | `string` | none | Targets a named anchor on the image inside the frame instead of the frame's edge—automatically tracking crop, safe area, and scale just like picture labels. When set, `at` is ignored and `side` controls the approach direction (defaulting to the direction of the opposite endpoint). |

**Missing endpoints.** If an endpoint targets a frame that isn't present on the page (collapsed, empty and optional, an index beyond the page's repeated items, or an image anchor cropped out), Postext silently omits that endpoint—a tree keeps its remaining children and logs `connectorDropped` in the reflow log. If no `from` or `to` endpoint remains, nothing is drawn.

**Painting and outputs.** Connectors render as crisp vector paths on Canvas, in PDF (marked as layout artifacts in tagged PDFs), in the HTML viewer, and in fixed-layout EPUB; reflowable EPUB omits them along with other page decoration. By default, connectors with an `anchor` endpoint paint above all frames so callout pointers never disappear behind artwork, while frame-to-frame connectors paint beneath frames; override this explicitly with `over: true` or `over: false`. Across a spread, a connector linking frames on facing pages spans the spine and splits cleanly at the gutter like other decoration; on RTL pages, `start` and `end` mirror with the text flow.

```ts
frames: [
  { name: 'mapa', width: { value: 118, unit: 'mm' } },
  { name: 'nota', style: 'nota', width: { value: 44, unit: 'mm' } },
],
decoration: { elements: [
  { kind: 'connector', id: 'a-lago', from: { to: '#nota', side: 'end' },
    to: { to: '#mapa', anchor: 'lago', gap: { value: 1.2, unit: 'mm' } }, endCap: 'dot' },
] },
```

**Validation.** A connector endpoint referencing an unknown target raises `frameAnchorUnknown` (at `…/from/to` or `…/to/<k>/to`) and is omitted; wildcard `[*]` is valid only inside `to` on a repeated frame. Naming an image `anchor` that doesn't exist raises `labelAnchorUnknown` with the connector's id. Invalid values for `routing`, `startCap`, `endCap`, or `side`, an `at` outside `0–1`, or an `opacity` outside `0–1` (clamped at runtime) all raise `unknownConfigValue`.

## Frame looks

When a grid of photo cards needs color-coded pills or a textbook reuses one box shape in a dozen tints, you don't need a dozen separate callout styles or templates. Define reusable color and tracking presets in `frameLooks`, then apply them by id in Markdown. Since postext 1.50.

```ts
frameLooks: [
  { id: 'rojo', name: 'Red pill', background: { hex: '#e63946', model: 'hex' }, body: { color: { hex: '#ffffff', model: 'hex' } } },
  { id: 'verde', background: { hex: '#6a994e', model: 'hex' } },
  { id: 'marino', border: { color: { hex: '#264653', model: 'hex' } } },
]
```

| Field | Meaning |
| --- | --- |
| `id` | Required. Identifier passed to `look="…"` in Markdown. If two entries share an id, the first wins. |
| `name` | Display name used only in the Sandbox UI. |
| Frame `look` fields | Supports the same keys and nesting as a frame's inline `look`: `background`, `border.color`, `stripe.color`, `icon.color`, `marker.color`, `marker.rule.color`, `titleStyle.color`, `body.color`, `body.boldColor`, `body.italicColor`, `body.letterSpacing`, `label.color`, `label.background`, and `label.rule.color` (see [Frames](#frames)). Setting `background` also enables the style's fill; tab colors apply only when the style defines a tab. |

- **Usage.** Apply a look in Markdown with `:::frame{slot="…" look="<id>"}`. Inside a repeating grid, the card's main frame and any nested companion `:::frame` can each specify their own look (see [Composed pages › Frame looks](Composed-Pages#frame-looks)).
- **Cascade order.** A named look merges key by key on top of the frame's callout style and the template frame's own `look`—so a look that sets only `background` preserves the template's text color. It affects only that block, plus any frames its content overflows into via chains or continuation pages.
- **Palettes.** Palette-linked colors inside a frame look respond to part and page `palette` overrides just like every other color in the configuration.
- **Validation.** Missing `id` entries are ignored with `unknownConfigValue`, and unrecognized keys at any depth raise `unknownConfigKey` with a closest-match suggestion. Referencing an unknown id in Markdown preserves the frame's default colors and raises `lookUnknown`.

In the Sandbox, edit looks under **Design › Boxes › Frame looks** (which also shows how many blocks reference each look), or click the editor's **Frame look** toolbar button to insert `look="…"` on the active block.

## Label styles

`labelStyles` defines typographic and visual styles for labels placed directly on images—such as seas and cities on a map or callouts on an anatomical diagram. Each label attaches to an anchor point stored on the image resource (the same anchor system used for comic speakers) and inherits the style named on the anchor or the label itself. In the Sandbox, manage them under **Design › Figures & tables › Label styles** (since postext 1.42); renaming a style there automatically updates every anchor and `::label` line that references it (since postext 1.43).

```ts
labelStyles: [
  { id: 'mar', fontStyle: 'italic', textTransform: 'uppercase', letterSpacing: 0.12,
    color: { hex: '#2b6ca3', model: 'hex' } },
  { id: 'ciudad', fontWeight: 600, halo: { color: { hex: '#ffffff', model: 'hex' }, width: { value: 0.6, unit: 'pt' } } },
]
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier referenced by image anchors and `::label` lines. |
| `name` | `string` | the id | Display name shown in the Sandbox. |
| `paragraphStyle` | `string` | none | Optional base paragraph style whose typography the label inherits; any explicit fields below override it. |
| `fontFamily`, `fontSize`, `fontWeight` | `string`, `Dimension`, `number` | body text | Font family, size, and weight for the label. |
| `fontStyle` | `'normal' \| 'italic'` | `'normal'` | Upright or italic styling. |
| `color` | `ColorValue` | body text | Text color. |
| `textTransform` | `'none' \| 'uppercase'` | `'none'` | Letter casing—useful for setting sea or country names in all caps on maps. |
| `letterSpacing` | `number` | `0` | Additional letter tracking, measured in ems. |
| `halo` | `{ color, width }` | none | Protective outline stroked behind glyphs so labels stay legible over detailed artwork. |
| `background`, `padding` | `ColorValue`, `Dimension` | none | Background plate behind the label text and its surrounding padding. |
| `minScale` | `number` | `0.85` | Minimum scale factor allowed when shrinking a label to fit its assigned width. |
| `writingMode` | `'horizontal-tb' \| 'vertical-rl'` | `'horizontal-tb'` | Sets labels in this style vertically—upright glyphs stacked top to bottom, columns progressing right to left, as on Chinese or Japanese maps. An anchor's own `writingMode` takes precedence. |
| `overlap` | `'check' \| 'allow'` | `'check'` | Set to `'allow'` to exclude labels of this style from `labelOverlap` checks—useful for dense maps where names intentionally touch. An anchor's own `overlap` takes precedence. Since postext 1.42. |
| `align` | `'start' \| 'center' \| 'end'` | matches anchor box | Horizontal alignment of lines inside a multi-line label, where `start` and `end` follow the label's text direction. Defaults to the anchor's `align` (centered by default), or `start` inside a legend. Since postext 1.48. |
| `border`, `radius` | `{ color, width }`, `Dimension` | none | Border stroke and corner radius around the label's plate (its text box expanded by `padding`), with or without a `background`—ideal for framed map keys. Since postext 1.48. |
| `kind` | `'legend'` | none | Formats the label as a map key: each line becomes a row, and any leading `:icon` sits in a shared column sized to the widest symbol so every label aligns cleanly on a vertical edge. Rows without a leading icon stay flush. Not supported in vertical labels. Since postext 1.48. |
| `leader` | `{ color?, opacity?, width?, dash?, startCap?, endCap?, capSize?, routing? }` | none | Default style for leader lines connecting an offset label (`labelAt`) back to its anchor point: defaults to the label's color, `0.75pt` width, `endCap: 'dot'` at the point, no `startCap`, `capSize` of 3× width, and `routing: 'straight'` (or `'elbow'` to exit the box perpendicularly before turning toward the point). Any label with `labelAt` whose style defines `leader` draws one automatically. Since postext 1.48. Since postext 1.49, `startCap` and `endCap` accept all connector cap types (including `'ring'` and `'bar'`), and `opacity` (0–1) or an alpha hex color makes the line translucent. |

A label without a style—or whose style omits typography fields—falls back to the body text's font family, size, weight, and color. Multi-line labels use 1.15× their font size for leading, or the inherited paragraph style's leading when `paragraphStyle` is set. Inheriting a `paragraphStyle` also brings in its italics and capitalization; explicit `fontStyle: 'normal'` or `textTransform: 'none'` clears those inherited settings (since postext 1.40), while omitting them lets the paragraph style carry through. When a label scales down to fit its measure, its halo scales proportionally.

### Label fields of an anchor

Each image anchor (`Resource.anchors`, shared with comic speaker pins) accepts optional label-positioning fields. Because all coordinates and widths are stored as fractions of the full image, labels remain accurately positioned across translations and arbitrary crops. Comics ignore these fields.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `number` | natural width | Maximum label width as a fraction of the image's width; longer labels wrap across multiple lines inside this measure. |
| `align` | `'start' \| 'center' \| 'end'` | `'center'` | Horizontal edge of the label box anchored to the point. |
| `verticalAlign` | `'top' \| 'middle' \| 'bottom'` | `'middle'` | Vertical edge of the label box anchored to the point. |
| `rotate` | `number` | `0` | Clockwise rotation in degrees around the anchor point—useful for river names following a curve. |
| `style` | `string` | none | Default `labelStyles` id for this anchor. A `::label` that specifies its own style overrides it. |
| `writingMode` | `'horizontal-tb' \| 'vertical-rl'` | `'horizontal-tb'` | Set to `'vertical-rl'` for vertical map or book-spine lettering. In vertical mode, `width` measures a fraction of the image's height, `align` runs along the column (`start` at top), and `verticalAlign` runs across columns (`top` at the rightmost column). |
| `overlap` | `'check' \| 'allow'` | `'check'` | Set to `'allow'` when the label at this anchor intentionally touches neighbors, suppressing `labelOverlap` for any pair containing it. Takes precedence over the style's `overlap`. Since postext 1.42. |
| `gutter` | `'keep' \| 'cross'` | `'keep'` | When a figure spans a spread's spine, `'keep'` nudges the label clear of the gutter band toward the side holding its anchor point; `'cross'` leaves it centered over the fold (for titles spanning both pages). Since postext 1.43. |
| `labelAt` | `{ x: number; y: number }` | at the anchor point | Offsets the label away from its anchor point using normalized image coordinates—for example, placing an island's name in open water with a leader pointing back to the island. `align`, `verticalAlign`, and `rotate` position the label around `labelAt`, while leaders and connectors terminate at the original anchor point. Since postext 1.48. |
| `leader` | `boolean \| LeaderStyle` | see below | Controls the leader line connecting the label box to the anchor point: `true` uses the label style's `leader` settings, an object overrides specific fields, and `false` disables it. When omitted, offset labels draw a leader automatically whenever their style defines `leader`. A `leader` attribute on the Markdown `::label` takes precedence. Since postext 1.48. |

`start` and `end` follow the label's text direction (so `start` is the right edge in Arabic). When a single map serves both LTR and RTL editions, centering labels above or below their anchor point gives the most balanced results across languages. A label with a `width` wraps between words; if a single word exceeds that measure, the entire label scales down as far as its style's `minScale`. For details on how labels render, see [Composed pages](Composed-Pages).

Leader lines exit from the midpoint of the label box side (using the plate if present, otherwise the text bounds) facing the target point across the larger gap—ensuring the line never cuts through the label text, even when rotated. If the target point falls inside the label box, or if the leader would be shorter than its end cap, no line is drawn. Leaders paint beneath labels as part of the figure across every label-supporting output, tracking cropping, scaling, mirroring, and spreads automatically.

```ts
anchors: [
  { id: 'peaks', x: 0.42, y: 0.8, labelAt: { x: 0.62, y: 0.6 }, style: 'name', leader: true },
  { id: 'lake', x: 0.531, y: 0.865, labelAt: { x: 0.76, y: 0.93 }, style: 'name', leader: { routing: 'elbow' } },
],
```

## Page template warnings

While Postext ignores unrecognized keys in most configuration sections, page templates and label styles are strictly validated so layout mistakes surface early. Every issue appears as a configuration warning in `postext check` and the Sandbox's **Checks** panel, carrying a JSON Pointer `path` straight to the offending field—such as `/pageTemplates/3/frames/2/style`, `/pageTemplates/0/variants/recto/frames/1/next`, or `/resources/4/anchors/0/style`. For inherited properties, the pointer identifies the parent template that defined them. Whenever a warning flags a missing id or name, it also suggests the closest existing match.

Misspelled keys on a template, frame, group, grid, `fit`, `overflow`, variant, or label style raise `unknownConfigKey`. Out-of-range enum values (`area`, `verticalAlign`, `exclude`, `wrap`, `takes`, `kind`, `align`, `writingMode`, `direction`, `fontStyle`, `textTransform`, `overlap`, `rowAlign`, connector `routing`/caps/`side`, or leader caps/`routing`) raise `unknownConfigValue` and fall back to their defaults. A template without an `id`, or a frame or group without a `name`, is ignored with `unknownConfigValue`. `frameLooks` follows the same rules: entries missing an `id` are ignored, and unrecognized keys raise `unknownConfigKey`.

| Warning | Cause | Fix |
| --- | --- | --- |
| `templateDuplicate` | Two templates share the same `id`. The first definition wins and the duplicate is ignored. | Rename one template or remove the duplicate. |
| `templateExtendsCycle` | An `extends` chain loops back on itself (`a → b → a`). Every template in the cycle—and any template extending them—is dropped and unavailable to pages. | Remove `extends` from one template to break the cycle. |
| `templateExtendsUnknown` | `extends` references an id that doesn't exist. The template loads standalone without inheriting anything. | Fix the parent id (check the warning's suggestion) or define the missing parent template. |
| `frameDuplicate` | Two frames or two groups share a `name` within the same list, or a group shares a frame's name. The later entry is ignored, and anchors resolve to the frame. | Give every frame and group a unique name. To override an inherited frame, include a single entry with its name. |
| `frameStyleUnknown` | A frame's `style` doesn't match any entry in `calloutStyles`. The frame renders without box styling. | Correct the style id or define it in `calloutStyles`. |
| `frameAnchorUnknown` | A frame, group, or decoration element anchors to a `'#name'` that doesn't exist in the template, or anchors form a circular dependency (including through an unplaced group whose box derives from its frames). The anchor falls back to `'container'`. A connector endpoint naming a missing target raises the same warning and is omitted. | Anchor to an existing frame or group, or break the cycle by anchoring one member to the template area. |
| `frameMinMax` | A minimum exceeds its maximum (`minHeight 40mm > maxHeight 30mm`), or a fixed `width`/`height` falls outside those bounds. The minimum takes precedence, fixed sizes clamp inside the bounds, and `used` reports the effective value. Cross-unit lengths compare at page resolution, with ems evaluated at the body text size. | Ensure minimums never exceed maximums, or remove bounds that conflict with a fixed dimension. |
| `groupFrameUnknown` | A group's `frames` list names a frame not present in the template (for example, one dropped by a child template or variant). The group skips it. | Correct the frame name or remove it from the group. |
| `groupFrameTwice` | A frame appears in two different groups or twice in the same group. Each frame can belong to only one group, so the later reference is skipped. | List the frame in the single group that should control its flow. |
| `frameChainLoop` | Frames form a circular continuation chain via `next` or `overflow.continueIn: '#frame'` (`a → b → a`). The closing link is dropped so the chain ends cleanly at the preceding frame. | Remove `next` from the last frame in the chain, or route it to another page instead. |
| `overflowTargetUnknown` | `next` targets a nonexistent frame; `overflow.continueIn` names an unknown frame (`'#x'`) or template (`'template:x'`) or uses an unrecognized syntax outside `'#frame'`, `'next-page'`, `'template:<id>'`, and `'page:<id>'`; or `overflowTemplate` names an unknown template. Overflowing content will not continue there. | Fix the target name or id, or use one of the four supported target forms. |
| `labelStyleUnknown` | An image anchor references a `style` missing from `labelStyles`. The warning identifies the resource, and labels at that anchor fall back to default styling. | Fix the anchor's style id or add the missing entry to `labelStyles`. |

Connectors raised the configuration schema version to **16** (postext 1.48), up from **15** when page templates were introduced. Older bundles remain fully compatible with unchanged semantics; conversely, an older Postext version reading a v16 bundle skips unrecognized connector elements with `unknownConfigValue`.

### Overlap, repeat and module warnings

Unlike static template checks, these warnings arise during layout or from page Markdown, so each one identifies a specific page. They surface in `postext check` (with structured fields under `data` in `--json` output), the Sandbox's **Checks** panel, and the document's `contentWarnings`. Added in postext 1.48 (`lookUnknown` since postext 1.50).

| Warning | Cause | Fix |
| --- | --- | --- |
| `frameCovered` | Visible ink of one frame (text lines, tab/title, or images) sits underneath another frame painted above it—either at a higher `layer` or later in template order on the same layer. Frames obscure content wherever they are opaque (fills, tabs, images, text lines); a bare border covers nothing, and text placed over an image is not flagged. Reported once per overlapping pair with the covering frame (`coveredBy`), obscured area (`overlapMm2`), and the first obscured words or image. See [Composed pages › frameCovered](Composed-Pages#framecovered). | Apply one of the suggested fixes: lower the covering frame's `layer`, add `exclude: 'push'` so text wraps around it, or apply the calculated `move`. For intentional overlays (such as artwork above text), set `overlap: 'allow'` on either frame. |
| `frameOutsideArea` | A frame extends beyond its allowed boundary: text past the trim box, fills or images past bleed, or any part spilling outside a parent frame or group it is anchored inside (a 9-point anchor on `'#name'` inside that box). Reports which boundary was crossed (`past`) and by how much (`excessMm`). See [Composed pages › frameOutsideArea](Composed-Pages#frameoutsidearea). | Apply a suggested fix: add `maxHeight` to the overflowing frame, raise `minHeight` on its enclosing frame, use `overflow.continueIn: 'next-page'` with a shorter height, or apply a `move`. For badges intentionally overhanging a card edge, set `overlap: 'allow'`. |
| `repeatOverflow` | A repeating grid defines `repeat.max` and the page supplies more items than that cap. Reported once per excess item at its `slot="…"`; extra items spill to the flow frame (`flowFrame`) or after the page. | Increase or remove `max`, or move the extra items to another page. |
| `lookUnknown` | A `:::frame` block sets `look="…"` to an id not found in `frameLooks` (see [Frame looks](#frame-looks)). The frame retains its callout style and template colors. Points to the attribute value and provides the closest match in `suggestion`. | Correct the id in Markdown or add the missing look to `frameLooks`. |
| `moduleUnknown` | A `:::module{template="…"}` block cannot be placed because the id doesn't exist (`reason: 'unknown'`), points to a regular page template rather than a module (`'notModule'`), or the enclosing page template has no modules group (`'noGroup'`). Its content falls back to the flow frame. | Fix the template id, add `role: 'module'` to the template, or add a group with `modules: true` to the page template. |
| `moduleAsPage` | A page fence references a module template directly. Modules can only live inside a page's modules group, never as standalone pages; the content falls back to running flow just like an unknown template. | Use a page template on the `::::page` fence and place the module inside it via `:::module`. |
| `moduleNested` | A `:::module` block appears inside another module. Nested modules aren't supported, so the inner blocks merge into the outer module. | Close the outer module first, or model the inner structure as frames inside the outer module. |
| `moduleNameRejected` | A module's `name="…"` duplicates another module on the same page (`reason: 'taken'`) or contains disallowed characters—spaces, `.`, `#`, `[`, or `]` (`'invalid'`). Postext assigns the generated name reported in `used` (`<template>[n]`) and scopes its frames under that name. | Give each module on the page a distinct name using only letters, digits, and hyphens. |

**`connectorDropped` (reflow log).** Whenever a connector endpoint targets a frame missing from the rendered page (collapsed, empty and optional, an index past the page's repeated items, or a cropped image anchor), Postext omits that endpoint and logs a note in the page's [reflow log](Composed-Pages#reflow-log)—for example, «connector ramas left out izq (not on the page)». It is informational rather than a warning, making it easy to distinguish an intentionally omitted branch from a broken template. To keep the endpoint visible, supply content for that frame or point the connector only at frames present on the page.

---

← [Configuration: comics](Configuration-Comics) · [Configuration: units, fonts, colours, viewers and debugging](Configuration-Fonts-Colors-and-Viewers) →
