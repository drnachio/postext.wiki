# Configuration: resources, tables, captions, diagrams and videos

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-resources-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-resources-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-resources), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Resource types

A **resource type** is a customizable category — such as *Figure*, *Table*, *Diagram*, or *Listing* — that governs how all resources of that kind are numbered, captioned, placed, and referenced. Resource types live on `config.resourceTypes`, and you can manage them in the Sandbox under **Design → Figures & tables → Numbering & placement**.

When `config.resourceTypes` is omitted, Postext provides three built-in defaults: **Figure**, **Table**, and **Video**. Each maintains its own decimal counter formatted as `{h1}.{n}` (`{h1}-{n}` in Chinese, Japanese, and Arabic) that resets at every level-1 heading. Even if an older configuration omits a `video` type — for instance, a book saved before video resources existed — Postext automatically supplies the built-in Video type via `effectiveResourceTypes(config, resources)` (or standalone via `defaultVideoResourceType(locale)`). Default names follow the document language (`config.locale`, then `bodyText.hyphenation.locale`, falling back to English; see [Document language](Configuration-Hyphenation-and-Language#document-language)).

The exported helper `defaultResourceTypes(locale = 'en')` returns localized display names, short labels, and caption prefixes: *Figure*/*Fig.* and *Table*/*Tab.* in English; *Figura*/*Fig.* and *Tabla*/*Tabla* in Spanish; plus built-in localizations for French, German, Italian, Portuguese, Catalan, Dutch, Greek, the twelve Cyrillic-script languages, Simplified and Traditional Chinese, Japanese, and Arabic (see the full list in [Document language](Configuration-Hyphenation-and-Language#document-language)). Regional tags like `es-ES` resolve by primary language, and unsupported locales fall back to English. Every language resets on `h1` with decimal counters and uses `'{h1}.{n}'`, except Chinese, Japanese, and Arabic, which join chapter and item numbers with a hyphen (`'{h1}-{n}'`, producing 图1-1 or 図1-1). Each call returns fresh objects you can safely mutate:

```ts
import { defaultResourceTypes } from 'postext';

const types = defaultResourceTypes('es');
// => [{ id: 'figure', name: 'Figura', shortLabel: 'Fig.', captionPrefix: 'Figura',
//       numberingTemplate: '{h1}.{n}', resetOn: 'h1', counterFormat: 'decimal', … },
//     { id: 'table',  name: 'Tabla',  shortLabel: 'Tabla', captionPrefix: 'Tabla', … },
//     { id: 'video',  name: 'Vídeo',  shortLabel: 'Vídeo', captionPrefix: 'Vídeo', … }]
```

```ts
type ResourceCounterFormat =
  | 'decimal'
  | 'roman-lower'
  | 'roman-upper'
  | 'alpha-lower'
  | 'alpha-upper'
  | EastAsianNumeralStyle  // 'simp-chinese-informal', 'circled-decimal', 'hiragana'…
  | ArabicNumeralStyle;    // 'arabic-indic', 'persian', 'abjad'…

type ResourceCounterReset = 'never' | 'h1' | 'h2' | 'h3' | 'h4' | 'h5' | 'h6';

interface ResourcePlacement {
  position?: 'auto' | 'top' | 'bottom' | 'here'; // which free slot a float may take; 'here' = inline embed at the ::resource directive
  span?: 'column' | 'page' | 'side';             // one column, the full content width, or the float-only side column
  rotate?: 'ccw' | 'cw';                         // a quarter turn: a landscape table on a page of its own
  width?: number | Dimension;                    // fraction (0 < width < 1) of the slot, or a length in mm, cm, in or pt; default: the whole width
  align?: 'left' | 'center' | 'right' | 'start' | 'end'; // where a float narrower than its column sits; default 'left'
  captionSide?: boolean | 'inside';              // caption beside the figure, in the side column of a oneAndHalf layout (column floats and resources set in the text); 'inside': beside the picture, within its own slot
  columns?: number;                              // a 'column' float across this many adjacent columns (since 1.18)
  wrap?: 'none' | 'left' | 'right' | 'start' | 'end' | 'contour'; // text beside the resource, at that side of its column (since 1.24); 'contour' follows its shape
  wrapGap?: Dimension;                           // space between the wrapped resource and the text (since 1.24)
  shrink?: 'never' | 'page' | 'slot';            // scale a floated picture down to the room of its slot
  minScale?: number;                             // the smallest scale shrink sets it at; default 0.7
  captionMeasure?: 'slot' | 'body';              // caption and note as wide as the slot or as the picture
  citingPage?: boolean;                          // a top or auto float may head the page or column it is cited on
  plate?: boolean | 'content' | 'trim' | 'bleed'; // a full-page plate: in the content area (true), to the trim or the bleed
}

interface ResourceType {
  id: string;                          // stable id, referenced by Resource.typeId
  name: string;                        // singular display name, e.g. "Figure"
  namePlural?: string;                 // optional plural, e.g. "Figures"
  shortLabel: string;                  // compact label for inline refs, e.g. "Fig."
  numberingTemplate: string;           // "{h1}.{n}" or "{n}"
  resetOn: ResourceCounterReset;       // when the {n} counter resets
  counterFormat: ResourceCounterFormat;// how {n} is formatted
  captionPrefix: string;               // prepended to the caption, e.g. "Figure"
  defaultPlacement?: ResourcePlacement;// fallback placement for this type's resources
  captionStyle?: CaptionStyleConfig;   // partial caption style for this type's resources
}
```

Since postext 1.38, a resource type definition can omit optional fields. When `id` matches a built-in type (`figure`, `table`, or `video`), missing fields inherit from that localized built-in; otherwise `name` defaults to `id`, `shortLabel` and `captionPrefix` default to `name`, `numberingTemplate` defaults to `{h1}.{n}` (`{h1}-{n}` in Chinese, Japanese, and Arabic), `resetOn` defaults to `'h1'`, and `counterFormat` defaults to `'decimal'`. An unrecognized `resetOn` level falls back to `'h1'` and emits an `unknownConfigValue` warning. If you supply a custom `name` without a `shortLabel`, inline references use that `name` rather than the built-in abbreviation (matching pre-1.38 behavior): in English, `{ id: 'table', name: 'Table' }` cites as “Table 1”, not “Tab. 1”.

`ResourcePlacement` uses the exact same shape whether set on a type's `defaultPlacement` or on an individual resource's `placement`. When neither specifies a setting, Postext defaults to `position: 'auto'` and `span: 'column'`:

- **`position` & `span`**: `position` selects where a float may land — `'auto'` (default) picks the first open slot after the first reference, `'top'` and `'bottom'` restrict it to top or bottom bands, and `'here'` embeds it inline. `span` sets its horizontal extent: one `'column'`, the full `'page'` content width, or the float-only `'side'` column in a column-and-a-half layout.
- **`columns`** *(since postext 1.18)*: lets a `span: 'column'` float bridge multiple adjacent columns on a multi-column page (for instance, a photo spanning two of a five-column newspaper layout), matching their combined width plus gutters. It claims the top of a level run of empty columns, or the bottom of the citing column plus adjacent empty columns; requesting as many columns as the page has (or more) promotes it to a page-span float. Ignored for `'page'`/`'side'` spans, rotated resources, and inline (`'here'`) embeds; `captionSide` applies only to single-column floats.
- **`rotate` & `plate`**: `rotate` turns a resource 90° (`'ccw'` or `'cw'`) and places it on its own page-span float page. `plate` sets a picture alone on a full page — within the content area (`true` / `'content'`), to the `'trim'`, or to the `'bleed'`; set `plate: false` on a resource to opt out of its type's plate setting (see [Document format › Placement](Document-Format-Resources#placement)).
- **`width` & `align`**: `width` constrains a float to a fraction of its slot (`0 < width < 1`) or an explicit length (`{ value: 80, unit: 'mm' }`, in `mm`, `cm`, `in`, or `pt`). `align` positions floats or images narrower than their slot — including small bitmaps or images scaled down by `layout.fitFiguresToPage` — flush `'left'` (default), `'center'`, or `'right'`, while captions and notes keep the full slot measure (through postext 1.4, narrow images were always flush left). In right-to-left documents, `'left'` and `'right'` mirror with text flow, matching `'start'` and `'end'`.
- **`shrink`, `minScale`, `captionMeasure` & `citingPage`**: `shrink` (`'never'`, `'page'`, `'slot'`) and `minScale` (default `0.7`) scale a floated image down to fit its slot instead of deferring it, with `layout.floatShrink` setting the document default. `captionMeasure: 'body'` narrows the caption and note to match a narrow image's width. `citingPage` lets a `'top'` or `'auto'` float sit at the top of the page or column where it is cited (document default: `layout.floatsAtCitingPage`; height cap: `layout.maxTopFraction`). See [Document format › Placement](Document-Format-Resources#placement).
- **`wrap` & `wrapGap`** *(since postext 1.24)*: wraps body text alongside an inline embed or one-column float with `wrapGap` clearance (defaults in `layout.wrap`; see [Document format › Text wrap](Document-Format-Resources#text-wrap)). Setting `wrap: 'contour'` flows text around the image's silhouette defined by its `contour` (`points`, `alpha`, `threshold`, `margin`, or host-provided `traced`; see [Document format › Contour wrap](Document-Format-Resources#contour-wrap)).
- **`captionSide`**: setting `true` places the caption beside the figure in the float-only side column of a column-and-a-half layout (`layout.sideColumnRole: 'floats'`), aligned to the figure's top (or bottom for bottom floats). It applies to column floats and — since postext 1.28 — to unwrapped single-column inline embeds (`position: 'here'`), falling back below the figure whenever the side column is occupied or absent (`layout.inlineCaptionSide`, enabled by default; set `false` to restrict side captions to column floats).
- **`captionSide: 'inside'`** *(since postext 1.52)*: places the caption and note alongside a narrow picture *within its own slot* in any layout — single- or multi-column, page-span floats, inline embeds, callout boxes, or composed-page frames. The picture occupies `width` (defaulting to half the slot) on the side named by `align` (`'center'` acts as `'left'`), and the caption fills the remaining width after `layout.gutterWidth`, top-aligned with the picture. The combined block takes the taller of the two heights and moves as a unit if it won't fit at the column foot. If the caption band would be narrower than one-fifth of the slot, the caption falls back below the picture. Applies to pictures (bitmap, SVG, video); tables, rotated resources, and vertical pages keep captions above or below, and text wrapping is disabled.

| Property | Type | Description |
| --- | --- | --- |
| `id` | `string` | Stable identifier referenced by each resource's `typeId`. Set once when creating the type; deleting a type that resources still reference triggers a **dangling type** warning. |
| `name` | `string` | Singular display name used by `style="full"` inline references (e.g., `Figure 1.7`). |
| `namePlural` | `string` (optional) | Plural display name for UI labels and resource lists. |
| `shortLabel` | `string` | Compact abbreviation used by default inline references (e.g., `Fig. 1.7`). |
| `numberingTemplate` | `string` | Template for computing the resource number (see **Template tokens** below). Common patterns are `{h1}.{n}` (chapter-scoped, e.g., `2.3`) and `{n}` (continuous document-wide count). |
| `resetOn` | `ResourceCounterReset` | Controls when `{n}` resets: `'never'` maintains one continuous count across the document; `'h1'`–`'h6'` reset at every heading of that level (or higher). Match this to the heading token in your template — e.g., `{h1}.{n}` with `resetOn: 'h1'`. |
| `counterFormat` | `ResourceCounterFormat` | Numeral system for `{n}`: decimal (`1, 2, 3`), lower/upper Roman (`i, ii` / `I, II`), or lower/upper alphabetic (`a, b` / `A, B`). Page and list format spellings (`'lower-roman'`, `'arabic'`…; see [Numbering format spellings](Configuration-Page-and-Layout#numbering-format-spellings)) and East Asian / Arabic styles (`'simp-chinese-informal'` → 一, 二, 三; `'arabic-indic'` → ١, ٢, ٣) are also supported. Unrecognized values fall back to decimal and emit a warning. Heading tokens (`{h1}`…) render in decimal unless formatted inline. |
| `captionPrefix` | `string` | Prefix prepended to captions, followed by the computed number: `{captionPrefix} {number}. {caption text}` (e.g., **Figure 1.7. The original plan.**). With an empty `numberingTemplate`, the number is omitted: `{captionPrefix}. {caption text}`. Trailing spaces are stripped, and a prefix already ending in `.`, `:`, `!`, `?`, or `…` (including full-width forms) will not receive a duplicate period: **Pl. Lines at 0°**. |
| `defaultPlacement` | `ResourcePlacement` (optional) | Fallback placement for resources of this type that do not specify their own `placement`. Every `ResourcePlacement` field (`position`, `span`, `rotate`, `width`, `align`, `captionSide`, `columns`, `shrink`, `minScale`, `captionMeasure`, `wrap`, `wrapGap`, `citingPage`, `plate`) resolves independently; anything left unset falls back to the built-in default (`auto` / `column`, upright, full width, flush left, caption below). See [Numbering and references](#numbering-and-references) and [Document format › Resources](Document-Format-Resources#resources). |
| `captionStyle` | `CaptionStyleConfig` (optional) | Partial [caption style](#caption-style) override for this type. Only the keys you specify replace the global `captionStyle`; everything else inherits (overriding `color` also updates label and note colors unless set explicitly). Ideal for setting table captions *above* on a tinted bar while figure captions stay below. Palette references resolve automatically. |
| `snapToGrid` | `boolean` (optional) | Default `true`. Snaps following body text back onto the baseline grid after an inline figure or table of this type. Set `false` to preserve exact vertical spacing. Does not affect top or bottom column floats. |
| `snapTopToGrid` | `boolean` (optional) | Default `false`. Starts inline figures or tables of this type on a baseline grid line regardless of how the preceding block ended. Does not affect top/bottom floats, wrapped figures, or elements already at the top of a column. In the Sandbox: **Open on a grid line**. |

### Template tokens

`numberingTemplate` uses the same template engine as heading numbering (see [Headings](Configuration-Headings#headings)) and recognizes these tokens:

- `{n}` — the per-type counter formatted with `counterFormat`, incremented on each first reference and reset by `resetOn`.
- `{h1}` … `{h6}` — the active heading counters at the point of first reference, rendered in decimal by default (`{h1}` for level 1, `{h2}` for level 2, and so on).
- `{h1:A}`, `{h2:i}`, `{n:i}` *(since postext 1.28)* — append a colon and any heading format style (`1`, `01`, `A`, `a`, `I`, `i`, a format name such as `upper-roman`, a shorthand character such as `一` or `①`, or a spelled style such as `Words`) to format that token inline. On `{n}`, an inline suffix overrides `counterFormat`. Unknown styles fall back to decimal.

All other characters are literal (escape `{`, `}`, or `\` with a backslash). If a heading token has no active value yet (such as `{h1}` before the first level-1 heading), it collapses along with its adjacent separator so `{h1}.{n}` degrades cleanly to the bare counter.

An empty template (`''`) suppresses the number while still counting resources: a caption prints *Do. Lines at 0°* and `:ref` prints the label alone (*Do*). Through postext 1.4, this produced a stray space (*Do .Lines at 0°*) and a trailing no-break space on references.

| Template | With `h1 = 2`, counter = 3 | Notes |
| --- | --- | --- |
| `{n}` | `3` | Single continuous count. Pair with `resetOn: 'never'`. |
| `{h1}.{n}` | `2.3` | Chapter-scoped. Pair with `resetOn: 'h1'`. |
| `{h1}.{h2}.{n}` | `2.0.3` | Section-scoped. Pair with `resetOn: 'h2'`. |
| `{h1:A}.{n}` | `B.3` | Lettered, ideal for appendices. Pair with `resetOn: 'h1'`. |

**Appendices.** When appendices are lettered via a heading style (`numberingTemplate: 'Appendix {1:A}'`, with `startAt=1` on the first appendix), give their tables or figures a dedicated resource type: `{ ...table, id: 'table-a', numberingTemplate: '{h1:A}.{n}', resetOn: 'h1' }`. One type covers every appendix, printing *Table A.1*, *A.2*, and *B.1* in both captions and `:ref` links (whereas a bare `{h1}` would print decimal *Table 1.1*).

### Numbering and references

The number generated by a resource type drives both inline `:ref` labels and caption prefixes. `:ref{id}` is the primary way to include a resource: its first appearance in reading order **incorporates** the resource into the layout and floats it to the nearest open slot — the bottom of the referencing column, the top or bottom of the next empty column, or a band on the next page — following the resolved placement (`Resource.placement` → `ResourceType.defaultPlacement` → built-in `auto` / `column`, with `top` and `bottom` restricting eligible bands). The `::resource{id}` block directive is optional and only required when placing a resource inline with `placement.position: 'here'`. For the full Markdown syntax — including `:ref`'s `style` and `text` attributes and first-reference ordering — see [Document format › Resources](Document-Format-Resources#resources).

Conceptually, resource numbering mirrors heading numbering: both evaluate a `numberingTemplate`, except a resource's `{n}` advances on first reference rather than per heading, and `resetOn` anchors it back to the heading hierarchy.

### What is numbered

A resource receives a number only when referenced in body text — via `:ref` or `::resource` — strictly in order of first reference, regardless of placement (floated, inline, side-column, or rotated). Resources drawn solely by layout designs (such as chapter opener `image` elements, running heads, or part pages) or left unreferenced receive no number and never advance a counter. For example, in a photo essay where full-bleed opener images precede one cited float plate, that cited plate is numbered **I**; number decorative opener plates through their design attributes (such as `{attr.plate}`) and reserve the counter for cited figures.

In multi-chapter books laid out one chapter at a time (in the Sandbox, via `buildBundle`, or via `buildDocument` using `continuationAfter()`), only the **first reference in the book** counts: a resource retains the number assigned by the chapter that first references it, and only that chapter floats it. Subsequent chapters' `:ref` citations reuse that number without duplicating the float, and a later `::resource` directive for a floated resource acts purely as a cross-reference (inline `here` embeds still render where placed).

Cross-chapter references link directly to the figure whenever both appear in the same output (such as a combined book PDF). In a standalone chapter export (HTML or PDF), a reference to an earlier chapter's figure renders as plain text in the link color since the target is absent. If your host concatenates chapter HTML into a single page, pass all anchored IDs via `refTargets` to `renderToHtml` so cross-chapter links stay live:

```ts
import { anchoredResourceIds, buildBundle, renderToHtml } from 'postext';

const docs = buildBundle(bundle);
const refTargets = new Set(docs.flatMap((d) => [...anchoredResourceIds(d)]));
const html = docs.map((d) => renderToHtml(d, { refTargets })).join('');
```

**Changed in postext 1.5:** through postext 1.4, every chapter citing a figure floated another copy, and every `:ref` rendered as a hyperlink even when its target was absent from the output.

Note that `{h1}` tracks the running count of level-1 headings: every H1 increments it unless its heading style sets `numbered: false` (an empty `numberingTemplate` only hides the printed number; it does not pause the counter). Consequently, a standalone article whose sole H1 is the document title numbers figures `1.1`, `1.2`, … under the default `{h1}.{n}` template. To get plain sequential numbering (*Figure 1, 2, …*), choose either approach:

- Change the resource type to `{n}` with `resetOn: 'never'` (keeping `resetOn: 'h1'` would restart the counter at every H1).
- Assign a [heading style](Configuration-Styles#heading-styles) with `numbered: false` to the title and any other uncounted H1. An uncounted H1 leaves `{h1}` untouched — empty before the first counted H1 (collapsing `{h1}.{n}` to the bare counter) — and never triggers `resetOn: 'h1'`, so numbering flows seamlessly across it (after `# Introduction` and Figure 1.1, the first figure under an unnumbered `# Appendix` becomes 1.2, not 2.1).

```ts
// Figure 1, 2, 3… in a single-article document
resourceTypes: defaultResourceTypes('en').map((t) => ({ ...t, numberingTemplate: '{n}', resetOn: 'never' })),
```

## Table style

The `tableStyle` object defines the default typography, rules, shading, and pagination behavior of every table resource (unless a table selects a [named table style](#named-table-styles)). Header and body cells are styled independently, and any unset font family, size, or color inherits from resolved body text — so tables look harmonious out of the box even with no `tableStyle` configured.

```ts
const config: PostextConfig = {
  tableStyle: {
    headerBold: true,
    headerBackground: { hex: '#f0f0f0', model: 'hex' },
    borders: true,
    borderWidth: { value: 0.75, unit: 'pt' },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `bodyFontFamily` | `string` | body text font | Font family for body cells. |
| `bodyFontSize` | `Dimension` | body text size | Font size for body cells. |
| `bodyColor` | `ColorValue` | body text color | Text color for body cells. |
| `headerFontFamily` | `string` | body text font | Font family for header cells. |
| `figureStyle` | `FigureStyle` | those of the cells' family | Numeral style for all header and body cells — e.g., `'lining-tabular'` to align numeric columns vertically. When unset, cells using the body font inherit the body's figure style. Overridable per named table style. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `headerFontSize` | `Dimension` | body text size | Font size for header cells. |
| `headerColor` | `ColorValue` | body text color | Text color for header cells. |
| `headerBold` | `boolean` | `true` | Sets header cells in bold. |
| `headerItalic` | `boolean` | `false` | Sets header cells in italics. |
| `headerLetterSpacing` | `Dimension` | `0pt` | Tracking after every character in header cells (including spaces), matching CSS `letter-spacing`. Positive values open up all-caps headers (typically `0.05em`–`0.1em`); negative values tighten them. Values in `em` scale with `headerFontSize`. Line wrapping and alignment account for tracking across canvas, HTML, and PDF. Applies to all header rows and any cell marked `isHeader`. |
| `headerTextTransform` | `'none' \| 'uppercase'` | `'none'` | Transforms header cells to uppercase while preserving string length for 1:1 Sandbox source mapping — characters whose uppercase form expands (such as `ß`) remain unchanged. Inline resource references keep their original label. |
| `headerBackgroundEnabled` | `boolean` | `true` | Paints a background fill behind header rows. |
| `headerBackground` | `ColorValue` | `#f0f0f0` | Background fill color for header rows. |
| `bodyBackgroundEnabled` | `boolean` | `false` | Paints a background fill behind body rows. |
| `bodyBackground` | `ColorValue` | `#ffffff` | Background fill color for body rows (used only when `bodyBackgroundEnabled` is `true`). |
| `bodyAlternateBackgroundEnabled` | `boolean` | `false` | Enables zebra striping, tinting every second body row with `bodyAlternateBackground`. See [zebra rows](#zebra-rows). |
| `bodyAlternateBackground` | `ColorValue` | `#f2f2f2` | Fill color for alternating body rows (used only when `bodyAlternateBackgroundEnabled` is `true`). |
| `borders` | `boolean` | `true` | Draws table borders and rules. |
| `borderColor` | `ColorValue` | body text color | Stroke color for borders and rules. |
| `borderWidth` | `Dimension` | `0.75pt` | Border stroke width (≈1px at 96 DPI; scales with page DPI). Ignored by `'booktabs'`, which defines its own rule weights. |
| `cellPadding` | `Dimension` | `0.375em` | Inner padding applied to every cell. |
| `rules` | `'grid' \| 'horizontal' \| 'outer' \| 'none' \| 'booktabs'` | `'grid'` | Rule pattern drawn when `borders` is enabled: full cell grid, horizontal row rules only, outer frame only, no rules, or classic publication three-rule styling (see [booktabs rules](#booktabs-rules)). |
| `borderRadius` | `Dimension` | `0` | Corner radius for the table's outer frame (clamped to half the table's width and height). Rounds the outer stroke for `grid` and `outer` rules, clips cell and header fills (even with `rules: 'none'` or `borders: false`), and trims horizontal rules to the outer curve while keeping interior rules straight. Split tables round only the top corners of the first fragment and the bottom corners of the last. With `'booktabs'`, rules stay straight while fills remain clipped. |
| `heavyRuleWidth` | `Dimension` | `0.08em` | Booktabs: thickness of the top and bottom rules (`em` relative to body cell size). |
| `lightRuleWidth` | `Dimension` | `0.05em` | Booktabs: thickness of the header rule and group divider rules. |
| `spanRuleWidth` | `Dimension` | `0.03em` | Booktabs: thickness of rules under multi-column spanning header cells. |
| `spanRules` | `'trimmed' \| 'full' \| 'none'` | `'trimmed'` | Booktabs: style of rules beneath spanning header cells above the final header row — shortened at both ends by `spanRuleTrim`, full cell width, or omitted. |
| `spanRuleTrim` | `Dimension` | `0.5em` | Booktabs: inset trimmed from each end of a `'trimmed'` span rule. |
| `groupRules` | `boolean` | `false` | Booktabs: draws a light rule above every body row that opens a logical group. |
| `continuedFootRule` | `'bottom' \| 'light' \| 'none'` | `'light'` | Booktabs: rule drawn at the bottom of a split-table fragment that continues onto the next page. |
| `overflow` | `'split' \| 'clip' \| 'hide'` | `'split'` | Controls tables taller than the available page (or remaining column height for inline tables when `splitInline` is on): continue across pages, keep only rows that fit, or omit the table. See below. |
| `splitInline` | `boolean` | `true` | Extends `overflow` handling to inline (`position: 'here'`) tables: an inline table that exceeds the remaining column splits cleanly between rows and continues at the top of the next column. Setting `false` moves the entire table to the next column (matching postext 1.24 behavior; older stored configs whose chapters embed resources load with `false`). See [Tables taller than the page](#tables-taller-than-the-page). Since postext 1.25. |
| `continuedSuffix` | `string` | `'(cont.)'` | Italic suffix appended after a space to the caption of each continued table fragment. Suffixes starting with a Chinese or fullwidth character (such as `'（续）'`) sit flush with no space. |
| `continuesMarkerEnabled` | `boolean` | `true` | Displays a continuation notice below every fragment of a split table except the last. |
| `continuesMarker` | `string` | `'Continued'` / `'Continúa'` | Text for the continuation notice, set flush right below the fragment in the note typeface (see [caption style](#caption-style)). Localized automatically to the document language (see [Document language](Configuration-Hyphenation-and-Language#document-language)). |
| `hyphenation` | `boolean` | `false` | Breaks table cells as running text using the optimal line breaker, matching `captionStyle.hyphenation`. Because cells are ragged, words hyphenate only when `bodyText.hyphenation.ragged` is also enabled. When `false`, cells break greedily line by line without hyphenating words. Since postext 1.81. |

Border widths retain fractional precision: a `0.5pt` stroke renders as a crisp hairline in PDF and on screen rather than snapping up to a full pixel (minimum floor: 0.25px).

### Zebra rows

Alternating row fills help readers track long data tables across wide columns. Enable them with `bodyAlternateBackgroundEnabled` and pick a subtle tint with `bodyAlternateBackground`:

```ts
const config: PostextConfig = {
  tableStyle: {
    bodyBackgroundEnabled: true,
    bodyBackground: { hex: '#ffffff', model: 'hex' },
    bodyAlternateBackgroundEnabled: true,
    bodyAlternateBackground: { hex: '#eef3fa', model: 'hex' },
  },
};
```

Striping counts body rows starting right after the header rows (`TableModel.headerRowCount`, or leading all-header rows): row 0 takes `bodyBackground` (or stays transparent when `bodyBackgroundEnabled` is `false`), row 1 takes the alternate fill, and so on. Because parity follows the underlying table model rather than page slices, split tables preserve every row's stripe across page breaks, and vertically merged cells adopt the stripe of their first row. Header cells always keep the header fill, an explicit cell `background` overrides both, and palette-linked colors track palette updates. [Named table styles](#named-table-styles) can toggle zebra striping independently per style; in the Sandbox, find the *Zebra rows* toggle and swatch under **Body cells**.

In the VDT, alternate cells carry `alternate: true` and the table layout carries `bodyAlternateBackground`. `tableCellFill(table, cell)` resolves a cell's final fill (cell → header → alternate → body) uniformly across canvas, HTML, and PDF. To prevent hairline sub-pixel seams caused by anti-aliasing between adjacent fills, HTML and PDF render `tableCellFillRects(table)` (extending each fill slightly beneath the next overlapping cell), while canvas snaps cell fills to device pixels.

### Booktabs rules

Academic journals, monographs, and textbooks avoid vertical grid lines in favor of three horizontal rules: a heavy rule above the table, a light rule separating headers from data, a heavy rule closing the bottom, and short trimmed rules beneath multi-column header groups (the convention popularized by LaTeX's `booktabs` package: `\toprule`, `\midrule`, `\cmidrule`, `\bottomrule`). Enable it with `rules: 'booktabs'`:

```ts
const config: PostextConfig = {
  tableStyle: {
    rules: 'booktabs',
    borderColor: { hex: '#000000', model: 'hex' },
    headerBackgroundEnabled: false,
  },
};
```

- **Outer and header rules**: top and bottom rules use `heavyRuleWidth` (`0.08em`); the header divider uses `lightRuleWidth` (`0.05em`) and is omitted if the table has no header rows.
- **Spanning header rules**: multi-column header cells above the final header row receive a `spanRuleWidth` (`0.03em`) rule underneath. By default (`spanRules: 'trimmed'`), each end is shortened by `spanRuleTrim` (`0.5em`) so neighboring group rules don't fuse; use `'full'` for edge-to-edge rules or `'none'` to omit them.
- **Group divider rules**: setting `groupRules: true` inserts a light rule above every body row that acts as a section header (a full-width merged cell or a row of header cells), except when that row already sits right below the table's header rule.
- **Sizing and colors**: all rule weights resolve against `bodyFontSize`, so larger header text never thickens the rules, and a width of `0` hides that rule. Rules inherit `borderColor` (tracking palette changes and `:::part palette`) and turn off with `borders: false`. `borderWidth` is ignored, and `borderRadius` leaves rules straight while still clipping cell fills. Header backgrounds, zebra rows, and per-cell fills work normally underneath.
- **Split tables**: every continued fragment repeats header rows and opens with the heavy top rule and light header rule. Only the final fragment closes with the heavy bottom rule; intermediate fragments close according to `continuedFootRule` — `'light'` (default), `'bottom'`, or `'none'`.

Postext computes booktabs geometry once during layout, storing `strokes` (`{ x1, y1, x2, y2, widthPx }` relative to the table body's top-left corner) on the VDT table. Canvas, HTML, PDF, and fixed-layout EPUB stroke those exact coordinates (marked as layout artifacts in tagged PDFs), while reflowable EPUB translates them into CSS borders and background gradients for trimmed span rules. In the Sandbox, selecting **Booktabs** in *Rules* reveals these controls and hides *Border width* and *Corner radius*.

### Named table styles

Most publications use more than one table design — say, a navy rounded checklist, a lightweight outer-framed option box, and plain horizontal-rule data tables. Declare named variants in `tableStyles` and reference them on any table resource via `table.styleId`. Each variant inherits unset properties from `tableStyle` first and body text second, so you only declare what differs. Tables without a `styleId` (or with an unrecognized ID) fall back to `tableStyle`.

```ts
const config: PostextConfig = {
  tableStyle: {
    borderColor: { hex: '#163a76', model: 'hex' },
    borderWidth: { value: 1.3, unit: 'pt' },
    borderRadius: { value: 10, unit: 'pt' },
  },
  tableStyles: [
    {
      id: 'option',
      name: 'Option row',
      rules: 'outer',
      borderColor: { hex: '#7a9cc6', model: 'hex' },
      borderWidth: { value: 1, unit: 'pt' },
      borderRadius: { value: 8, unit: 'pt' },
      headerBackgroundEnabled: false,
    },
  ],
};

// In the resources: this table is set in the "option" style.
const resource: Resource = {
  id: 'choices', typeId: 'table', kind: 'table', createdAt: 0, updatedAt: 0,
  table: { model: { rows: [/* … */] }, styleId: 'option' },
};
```

Each entry accepts every `tableStyle` field (typography, fills, borders, rules, corner radius, padding, overflow, and continuation labels) plus `id` and an optional display `name` for editors (defaults to `id`). Programmatic helpers include `resolveTableStylesConfig(styles, tableStyle, resolvedBodyText, locale?)`, `pickTableStyle(resolved, styleId)`, and `stripTableStylesDefaults` (which drops unset fields while retaining explicit defaults that override a non-default `tableStyle`). In reflowable EPUB, each named style emits a `pt-table-<id>` class styled by the book's stylesheet.

### Tables taller than the page

When a floated table exceeds the height of a fresh page, Postext never squashes or clips it unexpectedly. Under the default `overflow: 'split'`, the engine breaks the table cleanly between rows and continues it across as many pages as needed:

- Every continuation repeats the table's header rows (`TableModel.headerRowCount`, or leading all-header rows when unset) and its caption with `continuedSuffix` in italics — e.g., *"Table 6-4. Title (cont.)"*.
- Every non-final fragment displays `continuesMarker` flush right below the table in the note typeface, while the table's `note` appears only beneath the final fragment.
- Breaks never slice through vertically merged cells (a `rowSpan` moves intact to the next fragment) and never leave a full-width group-header row stranded at the bottom of a page.
- Booktabs tables close each continuing fragment with `continuedFootRule` (see [booktabs rules](#booktabs-rules)).

> **Figure: How a tall table splits across two pages**
> When a table exceeds the available height, Postext adds a continuation notice, breaks the page, and repeats the header row automatically.
>
> *Long tables never cut off abruptly: headers repeat and readers get a clear continuation cue.*

**Where the first fragment ends.** When a table starts at the top of an empty column after its citation, it takes all rows that fit and continues in the next slot. If it owns the column to itself and would leave fewer than three lines of body room underneath, it absorbs that remainder so no awkward stub of text sits at the bottom. Conversely, when another float already shares the page (such as a page-wide figure at the top), the table stops at least three body lines short of the column foot so the column finishes with running text rather than floats alone. To let a long table run right to the bottom margin, cite it where its opening page holds no other float, or size its rows to the column.

The other two modes apply only when a table exceeds a full page (tables that fit are always placed intact): `'clip'` renders as many leading rows as fit and silently drops the remainder (keeping the note at the bottom), while `'hide'` omits the table completely.

**Inline tables (`position: 'here'`).** Since postext 1.25, inline tables embedded via `::resource` follow the same splitting behavior by default (`splitInline: true`). If an inline table won't fit the remaining column height, it breaks between rows — keeping the top float gap and at least its header rows plus two body rows on the first fragment (otherwise the entire table moves to the next column). Subsequent fragments start flush at the top of each following column at that column's width (adapting automatically in column-and-a-half layouts), and following text resumes right after the final fragment. Header repetition, continued captions, continuation markers, trailing notes, the three-row minimum tail, and merge/group-header protection work identically to floated tables. Tables with fewer than five body rows never split. Under `'clip'` or `'hide'`, an inline table taller than a full column is clipped at the column top or omitted, while shorter ones simply move whole to the next column. Any waiting page-wide float can still head a page opened by an inline table, with the table continuing underneath. Inline tables on vertical pages and tables inside callout boxes never split. Set `splitInline: false` to revert to postext 1.24 behavior (moving inline tables whole to the next column).

Default continuation strings adapt automatically to the document language (`locale`, falling back to the hyphenation locale): English `(cont.)` / `Continued`, Spanish `(cont.)` / `Continúa`, and localized pairs for French, German, Italian, Portuguese, Catalan, Dutch, Greek, the twelve Cyrillic-script languages, Chinese, Japanese, and Arabic (see [Document language](Configuration-Hyphenation-and-Language#document-language)).

Cell content supports inline Markdown, and line breaks (literal newlines or `\\`, as in captions and notes) start a new paragraph inside the cell. Paragraphs starting with a bullet/dash (`•`, `-`, `*`, `–`) or list number (`1.`, `1)`) followed by a space format as hanging list items using `unorderedLists.gap`, with two leading spaces adding a nesting level — so `• Ofrece elección\n• Acomoda a personas diestras y zurdas` renders as a clean two-item list. Lines containing only ordinary spaces are ignored, while a line with a no-break space (U+00A0) counts as a real blank line (matching CommonMark), making `1\n\u00A0` two lines tall. Trailing no-break spaces also retain their advance width — useful for nudging right-aligned numbers like `760\u00A0` above `(231)` (exact digit alignment depends on whether the font's space matches its parenthesis width). Through postext 1.4, both blank and trailing no-break spaces were stripped.

Relative column widths live on the table model rather than `tableStyle`: `TableModel.columnWidths` takes an optional array of positive weights normalized at layout time — `[2, 1, 1]` gives the first column 50% of the table width. Missing, mismatched-length, or non-positive arrays fall back to equal columns, and the Sandbox table editor keeps the array synchronized when you add or remove columns.

### Building table models

A `TableModel` stores cells in a dense row-major grid where `rows[r][c]` always occupies column `c`. Unlike HTML tables, which omit cells covered by a `colSpan` or `rowSpan`, Postext keeps covered placeholders in the grid with `hiddenBy` pointing to their primary cell. The pure helper functions exported from `postext` preserve this invariant automatically and return new models: `mergeCells(model, { start, end })`, `unmergeCell(model, at)`, `addRow`, `addColumn`, `removeRow`, `removeColumn`, `setCellContent`, `setCellImage`, `setCellBackground`, and `setAlignment`. Inserting or removing rows/columns expands, shifts, or shrinks merged blocks cleanly (retaining content in the new top-left cell if the original origin row/column is removed) while updating every `hiddenBy` pointer.

`transposeTable(model)` swaps rows and columns (backing the ⇄ button in the Sandbox table editor): every cell moves from `rows[r][c]` to `rows[c][r]` with its content, image, fill, and alignment intact; merged spans swap axes; header rows become header columns while leading all-header columns determine the new `headerRowCount`; and `columnWidths` is cleared. Even if rows within `headerRowCount` lack explicit `isHeader` flags (common in Word imports), they are treated as headers and marked `isHeader` after transposition, so transposing twice restores the original layout with explicit `isHeader` flags.

`parseTSV(text, options?)` constructs a rectangular `TableModel` directly from tab-separated spreadsheet data (splitting rows on newlines, columns on tabs, and padding ragged rows). Pass `{ headerRows: n }` to mark the leading `n` rows with `isHeader: true` and set `headerRowCount`, ensuring headers repeat across page breaks:

```ts
import { parseTSV, mergeCells } from 'postext';

let model = parseTSV('Part\tQty\tNote\nBolt\t4\tM6\nNut\t8\t', { headerRows: 1 });
// model.headerRowCount === 1; model.rows[0][0] is { content: 'Part', isHeader: true }
model = mergeCells(model, { start: { row: 2, col: 1 }, end: { row: 2, col: 2 } });
// rows[2][1] gets colSpan: 2; rows[2][2] stays in the grid with hiddenBy: { row: 2, col: 1 }
```

Use `tableGridIssues(model)` to validate hand-built or imported models. It returns an empty array for a valid grid, or a row-ordered list of structural errors: `spanOverlap` when a visible cell sits beneath another cell's `colSpan` / `rowSpan` (`coveredBy` identifies the overlapping cell — typically caused by omitting covered cells HTML-style), and `missingCells` when a row ends short of the table width without an active merge covering the gap:

```ts
import { tableGridIssues } from 'postext';

tableGridIssues({
  rows: [
    [{ content: 'A', colSpan: 2 }, { content: 'C' }],
    [{ content: '1' }, { content: '2' }, { content: '3' }],
  ],
});
// => [{ kind: 'spanOverlap', row: 0, col: 1, coveredBy: { row: 0, col: 0 } },
//     { kind: 'missingCells', row: 0, col: 2 }]
```

Any referenced table with grid issues also emits a `raggedTableGrid` entry in `doc.contentWarnings` (see [Warnings in the document](Programmatic-Usage#warnings-in-the-document)).

## Caption style

The `captionStyle` object styles captions across all resources (the `Figure 1. …` line beneath — or above — images, SVGs, tables, and videos). The numbered label and description share one typeface and size, while the label can take its own weight, italic styling, and color. Unset font family, size, and color inherit from body text.

You can place captions **above** a resource (standard for tables), wrap them in a full-width tinted **bar**, and configure a smaller **note** line (`Resource.note`, for credits or data sources) via the `note` sub-object. Any resource type can override individual caption fields via `ResourceType.captionStyle` (see [Resource types](#resource-types)). Since postext 1.82, reflowable EPUB applies per-type caption and note styles via a class on the figure or table wrapper (`pt-type-<id>`), and Word export keeps words in captions and notes unhyphenated unless `hyphenation` is enabled, matching print output.

```ts
const config: PostextConfig = {
  captionStyle: {
    align: 'center',
    labelBold: true,
    labelColor: { hex: '#295AA3', model: 'hex' },
    descriptionItalic: true,
    position: 'above',
    backgroundEnabled: true,
    padding: { value: 0.35, unit: 'em' },
    note: { italic: true, align: 'left' },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily` | `string` | body text font | Font family shared by the caption label and description. |
| `figureStyle` | `FigureStyle` | those of its family | Numeral style for the label and description. When unset, captions using the body font inherit the body's figure style. Overridable per resource type via `captionStyle`. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `fontSize` | `Dimension` | body text size | Font size shared by the caption label and description. |
| `color` | `ColorValue` | body text color | Text color for the caption description. |
| `align` | `'left' \| 'center' \| 'right' \| 'justify' \| 'start' \| 'end'` | `'left'` | Horizontal alignment for caption lines. `'justify'` stretches every line except the last to full measure. Inside a caption bar, lines align within the bar's padding; side captions align within their own band. |
| `hyphenation` | `boolean` | `false` | Enables full optimal line breaking (`bodyText.optimalLineBreaking`) and hyphenation for captions, matching a paragraph style with `hyphenation: true`. Hyphenates justified captions — and ragged captions when `bodyText.hyphenation.ragged` is enabled — using the document's dictionary and hyphen rules even if `bodyText.hyphenation.enabled` is off, honoring `bodyText.stacks`, `citationBreaks`, `operatorBreaks`, and justified word-spacing limits. The numbered label itself is never hyphenated. When `false`, captions break greedily line by line without dividing words. Since postext 1.81. |
| `lineHeight` | `Dimension` | the body's leading, in proportion | Line height for captions (`em` scales with the caption's own `fontSize`). Since postext 1.81. |
| `gap` | `Dimension` | `0.75em` | Vertical spacing between the resource body and its caption. |
| `labelBold` | `boolean` | `true` | Sets the numbered label (e.g., `Figure 1`) in bold. |
| `labelItalic` | `boolean` | `false` | Sets the numbered label in italics. |
| `labelColor` | `ColorValue` | caption `color` | Text color for the numbered label. |
| `descriptionItalic` | `boolean` | `false` | Sets the caption description in italics. |
| `position` | `'above' \| 'below'` | `'below'` | Places the caption above or below the resource. With `'above'`, the caption (and optional bar) prints first, the resource body shifts down by the caption height plus `gap`, and any note stays below the resource body. |
| `backgroundEnabled` | `boolean` | `false` | Paints a colored bar behind the caption, spanning the full block width with `padding` on all four sides. |
| `background` | `ColorValue` | main palette color | Fill color for the caption bar (used only when `backgroundEnabled` is `true`). |
| `padding` | `Dimension` | `0.35em` | Inner padding between the caption bar edges and text (ignored when the bar is disabled). |
| `note` | `object` | — | Styling for the optional resource note — see the sub-table below. |
| `labelNumberGap` | `string` | no-break space; `''` in a Japanese document | String inserted between the prefix and number in both captions and inline `:ref` links (e.g., *Figure 1.7*, *Fig. 1.7*). Chinese and Japanese set them solid: `''` produces 图1-1 (the default in Japanese documents: 図1-1). |
| `labelSeparator` | `string` | `'. '`; `'　'` in a Japanese document | Separator placed between the number and the description (e.g., *Figure 1.7. A caption*). Chinese and Japanese use an ideographic space `'　'` (图1-1　标题; default in Japanese: 図1-1　東京の地図, JLReq §4.3). Unnumbered labels keep their own rule: a period unless the prefix already ends with punctuation. |
| `labelLine` | `'inline' \| 'own'` | `'inline'`; `'own'` for tables in most languages written in Cyrillic | Setting `'own'` places the numbered label on its own line above the description without `labelSeparator` — matching Russian table convention where *Таблица 1* sits flush right above a centered title. Since postext 1.100; see [Captions and table titles](Cyrillic-Layout#captions-and-table-titles). |
| `labelAlign` | `'left' \| 'center' \| 'right'` | the caption's `align` | Horizontal alignment for the label when `labelLine` is `'own'`. |

The `note` sub-object styles `Resource.note` — a compact line for sources, credits, or remarks rendered beneath the resource. Notes inherit the caption's font family and support the same inline Markdown and `:ref` links as captions. A note sits beneath the caption when captions are below, or directly beneath the resource body when captions are above, and its height is included in the float block so everything moves together as one unit.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `note.fontSize` | `Dimension` | 0.85 × caption size | Font size for resource notes. |
| `note.color` | `ColorValue` | caption `color` | Text color for resource notes. |
| `note.italic` | `boolean` | `false` | Sets resource notes in italics. |
| `note.gap` | `Dimension` | `0.35em` | Vertical gap between the note and the caption or resource body above it. |
| `note.align` | `'left' \| 'center' \| 'right' \| 'justify' \| 'start' \| 'end'` | `'left'` | Horizontal alignment of note lines, behaving like `align` on the caption. |
| `note.hyphenation` | `boolean` | `false` | Enables optimal line breaking and hyphenation for notes, matching caption `hyphenation`. Since postext 1.81. |
| `note.lineHeight` | `Dimension` | the body's leading, in proportion | Line height for notes (`em` scales with `note.fontSize`). Since postext 1.81. |

Hosts that resolve per-type caption overrides outside the standard pipeline can call the exported helper `mergeCaptionStyle(resolvedCaptionStyle, override, palette?)`.

## Diagram style

The `diagramStyle` object controls how embedded SVG diagrams (`kind: 'svg'`) are colored and how their text labels load fonts. **Single-ink mode** maps every color in a diagram onto tonal tints of one ink — ideal for two-color or single-spot-ink print runs — while **inlined fonts** embed the document's font files directly inside SVG markup so labels render in the right typeface across canvas, HTML, and EPUB (see [Fonts in SVG text](#fonts-in-svg-text)).

```ts
const config: PostextConfig = {
  diagramStyle: {
    singleInk: true,
    inkColor: { hex: '#295AA3', model: 'hex' },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `singleInk` | `boolean` | `false` | Recolors every embedded SVG diagram into tints of a single ink. |
| `inkColor` | `ColorValue` | Main Color (`#295AA3`) | Target ink color. Palette-linked by default via `paletteId: 'main-color'`, so updating your primary swatch retints diagrams alongside headings and accents. |
| `inlineFonts` | `boolean` | `true` | Embeds referenced `font-family` faces as `@font-face` data URIs inside SVGs rendered as images (canvas, HTML, EPUB, and PDF raster fallbacks). Applied at render/export time only — never modifies stored source files. Opt out per diagram with `svg.inlineFonts: false` (since postext 1.25). |

### How single ink works

When `singleInk` is enabled, Postext remaps every color in an SVG to a tint of `inkColor` at strength **1 − relative luminance** (computed with Rec. 709 coefficients on gamma-encoded channels — fast and perceptually accurate for tint mapping). White stays paper white, black maps to 100% ink, pale fills stay airy regardless of their original hue, and dark strokes stay crisp and legible.

The exported `applySingleInkToSvg(svgText, inkHex)` function performs this recoloring directly on SVG markup with zero DOM dependency:

- **Color notations**: rewrites `#rgb`, `#rgba`, `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`, `hsl()`, and `hsla()` across presentation attributes, inline `style`, gradients, and `<defs>`. Supports integer, decimal, and percentage channels as well as comma and modern space/slash syntax — including Cairo's `rgb(11.37%, 20%, 50.59%)` and `rgb(51 102 153 / 50%)` — outputting tinted `rgb(…)` or `rgba(…)`.
- **`white` and `black` keywords**: rewritten only inside paint properties (`fill`, `stroke`, `stop-color`, `flood-color`, `color`, whether attributes or inline styles), never inside `<text>` content or labels.
- **Unchanged values**: `none`, `transparent`, `currentColor`, other CSS named colors (`red`, `steelblue`, …), and elements relying on SVG's implicit black default fill remain untouched. Assign an explicit color to any shape or text you want recolored.
- **Alpha preservation**: opacity channels (`#rgba`/`#rrggbbaa` nibbles and `rgba()`/`hsla()` alphas) are preserved intact, with percentage alphas normalized to numbers.
- **Invalid ink**: if `inkHex` cannot be parsed, the input SVG is returned unchanged.
- **One-pass guard**: output carries `data-postext-single-ink="#…"` on the root `<svg>`. Because luminance tinting is not idempotent (a second pass washes out black to roughly two-thirds strength), any SVG already carrying that attribute is returned untouched — guaranteeing a diagram is recolored at most once no matter whether your host or a backend processes it first. (Added in postext 1.5; SVGs pre-processed by 1.4 lack this marker.)

```ts
import { applySingleInkToSvg } from 'postext';

const recoloured = applySingleInkToSvg(svgText, '#295AA3');
applySingleInkToSvg(recoloured, '#295AA3') === recoloured; // true: never twice
```

Single ink stays consistent across all three rendering backends: the PDF backend recolors raw SVG bytes from `resourceBytes` before emitting vectors, while canvas and HTML can tint their SVGs on request (see [Single ink on canvas and in HTML](#single-ink-on-canvas-and-in-html)), keeping on-screen previews aligned with final print PDFs.

Config resolution and stripping follow the same conventions as other sections, accompanied by `DiagramStyleConfig` and `ResolvedDiagramStyleConfig`:

```ts
import {
  DEFAULT_DIAGRAM_STYLE_CONFIG,
  resolveDiagramStyleConfig,
  stripDiagramStyleDefaults,
  applySingleInkToSvg,
} from 'postext';
import type { DiagramStyleConfig, ResolvedDiagramStyleConfig } from 'postext';

const resolved = resolveDiagramStyleConfig(config.diagramStyle);
// => { singleInk: false, inkColor: { hex: '#295AA3', model: 'hex', paletteId: 'main-color' }, inlineFonts: true }

const minimal  = stripDiagramStyleDefaults(config.diagramStyle);
// => undefined when everything matches the defaults
```

**Spot inks inside an SVG.** In print PDFs, a vector SVG color separates onto a spot plate in exactly two situations:

1. **Explicit spot declaration**: a color followed by `icc-named-color(…, "PANTONE 185 C")`, or an element carrying `data-spot="PANTONE 185 C"` (with optional percentage `data-spot-tint="40"`), prints on that spot plate — using the palette's alternate if a matching spot color exists, or the SVG color's CMYK otherwise. If neither the palette nor an ink-table entry with `cmyk` defines that spot name, Postext still creates one shared plate for all SVGs naming it (with the SVG's CMYK as alternate) and emits a `spotInkUndefined` preflight warning.
2. **Exact palette match**: a color whose hex matches a palette spot swatch exactly prints on that swatch's plate at its configured tint.

All other colors stay in CMYK process — even pale hues that resemble a tint over white — preventing neutral drawing grays from accidentally jumping onto a spot plate. Colors resolve independently so one diagram can combine multiple spot inks and process colors. When `diagramStyle.singleInk` is enabled with a spot `inkColor`, single-ink mode takes precedence and separates the entire diagram onto tints of that plate. Because many vector editors strip spot names and export plain RGB hex, either register exact-matching hex spot swatches in your palette (one per tint) or annotate elements with `data-spot`.

### Single ink on canvas and in HTML

Unlike the PDF backend, canvas and HTML typically receive pre-decoded images (`registerResourceImage`) or image URLs (`resourceImageUrl`) rather than raw SVG text. When requested, both backends apply an equivalent tint pass:

- **Canvas** (`renderPage`, `renderPageToCanvas`, `renderToCanvas`): rasterizes every eligible SVG image (figures, table-cell images, design images, box icons, and markers) at its placed resolution and tints its pixels — whether registered as an `<img>` or an `ImageBitmap` — caching the tinted raster automatically. Bitmap images are never tinted.
- **HTML** (`renderToHtml`, `renderToHtmlIndexed`): applies `filter: url(#pt-ink-…)` to each SVG `<img>`, backed by an `feColorMatrix` inside a zero-size `<svg>` prepended to every page (included in `decorationHtml` for indexed output). Every page carries the filter while single ink is active — even pages without images — so incremental block patching never inserts an image referencing a missing filter.

**Avoiding double tinting.** Through postext 1.4, canvas and HTML painted images verbatim, so hosts called `applySingleInkToSvg` ahead of time. Bundle adapters and the Sandbox still recolor markup directly for exact parity with PDF vectors (see the comparison below). Three safeguards ensure no SVG is ever tinted twice across any backend:

- **Marked SVGs are skipped**: the PDF backend skips `resourceBytes` already carrying `data-postext-single-ink`, and canvas/HTML skip SVG `data:` URIs with that marker.
- **Opt-in during postext 1.x**: canvas tints an SVG registered without a flag only if the render call passes `singleInk: true` (`RenderPageOptions`), or always if registered via `registerResourceImage(id, img, { singleInk: true })`. HTML tints when `renderToHtml` receives `singleInk: true` or when its `resourceImageUrl` resolver carries `singleInk: true`. Existing 1.4 hosts that pre-recolor SVGs and register them without flags keep identical output. (The next major version will enable backend tinting by default.)
- **`singleInk: false` opts out explicitly**: because blob and HTTP URLs hide their underlying SVG text, register pre-recolored images with `singleInk: false` (just as `registerBundleImages` and the Sandbox do). `bundleImageUrl(bundle)` automatically attaches `singleInk: false`, while `bundleResourceBytes` supplies raw bundle bytes to the PDF backend so PDF recolors them once.

Both backends read image kinds from the VDT (figures and cell images store their resource kind; design images carry `imageKind: 'svg' | 'bitmap'`). For older VDTs predating `imageKind`, canvas treats registered vector sources as SVGs and HTML inspects `data:image/svg+xml` prefixes and `.svg` URL extensions.

Choose one path — either recolor the markup yourself *or* let the backends tint raw SVGs, never both:

```ts
import { applySingleInkToSvg, registerResourceImage, renderPage, renderToHtml } from 'postext';

// Raw SVG: tinted while diagramStyle.singleInk is on…
registerResourceImage('diagram.svg', rawImg, { singleInk: true });
// …or register it plainly and ask on each render.
registerResourceImage('diagram.svg', rawImg);
const canvas = renderPage(doc.pages[0], doc, { singleInk: true });

// Recoloured before decoding (as postext 1.4 hosts do): painted as given.
const inked = applySingleInkToSvg(svgText, ink);
registerResourceImage('diagram.svg', await decode(inked), { singleInk: false });

// The HTML backend with URLs to the raw markup.
const html = renderToHtml(doc, { resourceImageUrl: urlFor, singleInk: true });
```

`renderToHtml` inherits its default `singleInk` flag from the `resourceImageUrl` resolver, so `bundleImageUrl(bundle)` works with zero extra options.

For standard colors rewritten by the markup pass (hex, `rgb()`, `hsl()`, `white`, and `black`; see [How single ink works](#how-single-ink-works)), pixel tinting produces matching output including antialiased edges and gradients. The two diverge only where markup recoloring leaves colors untouched: other CSS named colors, `currentColor`, implicit-black shapes or text without an explicit `fill`, and embedded bitmaps inside an SVG are tinted on screen but remain unchanged in PDF. Give every SVG element an explicit hex, `rgb()`, or `hsl()` value to guarantee identical print and screen output. Note that cross-origin `<img>` elements loaded without CORS cannot be pixel-read on canvas and render untinted.

### Fonts in SVG text

When an SVG renders inside an `<img>` element (on canvas, in HTML, or in EPUB), browsers isolate it from the host page's stylesheets — meaning `<text font-family="IBM Plex Sans">` silently falls back to a generic system font. Since postext 1.25, Postext solves this automatically by injecting `@font-face` data-URI rules inside a `<style>` block right after the opening `<svg>` tag before decoding or serving the image. PDF output doesn't need this step because it draws SVG text directly using embedded PDF fonts (see [Resource bytes and print masters](Programmatic-Usage-PDF#resource-bytes-and-print-masters)).

Postext scans `font-family`, `font-weight`, `font-style`, and shorthand `font` across attributes, inline styles, inherited `<g>` groups, and embedded `<style>` rules. Generic families (`serif`, `sans-serif`, …), text inside `<title>` or `<desc>`, and families the SVG already declares via `@font-face` are skipped. For fallback stacks, Postext resolves the first available family. Single-ink recoloring runs first, followed by font inlining.

Font bytes come from a **provider** matching `postext-pdf`'s `PdfFontProvider` contract, so one provider powers both SVG and PDF rendering. Given a family, weight, style, and the exact characters used by the SVG, the provider returns one or more font files — automatically subsetting unicode-range font packs (such as Fontsource or Google Fonts) so a Latin-only diagram embeds only the `latin` slice. The default provider reads from Postext's font registry: `loadBundleFonts` registers bundle fonts automatically, and hosts can register extra faces with `registerFontBytes(family, weight, style, bytes, { unicodeRange })` or lazily via `registerFontUrl(…)`. Unregistered families fall back to readable `@font-face` rules on the host page's stylesheets (note that `FontFace` instances constructed from raw buffers in `document.fonts` don't expose their bytes back to JavaScript, so register those via `registerFontBytes` as well).

```ts
import { registerFontBytes, registerSvgImage, renderPage } from 'postext';

registerFontBytes('IBM Plex Sans', 700, 'normal', plexBoldWoff2);
await registerSvgImage('chart.svg', svgText);   // recoloured, fonts inlined, decoded, registered
const canvas = renderPage(doc.pages[0], doc);
```

How each backend handles SVG fonts:

- **Canvas**: `registerSvgImage(fileId, svgText, options)` applies single-ink recoloring (`inkHex`), inlines fonts (`fonts` provider, or `inlineFonts: false` to skip), decodes, registers the image as a vector source, and returns a per-face status report. `registerBundleImages(bundle)` runs this automatically for every SVG in a bundle (preferring bundle fonts first), and `prepareSvgMarkup(svgText, options)` returns processed SVG text for custom decoding pipelines.
- **HTML**: `bundleImageUrl(bundle)` serves SVG markup with bundle fonts already inlined. `renderToHtml(doc, { inlineSvgFonts: true })` (or `{ inlineSvgFonts: { fonts, maxBytes, withhold, standIn } }`) inlines registry fonts into SVG `data:` URIs returned by `resourceImageUrl`. Because `blob:` URLs cannot be read synchronously, inline fonts before creating object URLs.
- **EPUB**: `postext-epub` inlines faces from the book's `fonts`, then `svgFonts.provider`, before writing each SVG file (see [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub)).
- **PDF**: renders SVG text natively with embedded PDF fonts. An SVG `<style>` block containing only author-embedded `@font-face` rules no longer forces rasterization; when a diagram does require raster fallback (such as filters or complex gradients), Postext rasterizes it with fonts inlined from the PDF's `fontProvider`.

Low-level helpers are exported for custom workflows: `svgFontRequests(svgText)` extracts each text run's families, weight, style, and character set; `inlineSvgFonts(svgText, provider, options)` and `inlineSvgFontsSync(svgText, syncProvider, options)` return transformed markup; and `inlineSvgFontsDetailed` adds a status report per face (`inlined`, `declared`, `unavailable`, `withheld`, `tooLarge`, plus `standIn` when substituted).

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `maxBytes` | `number` | 2 MiB | Maximum raw font bytes embedded in a single SVG (before base64 encoding, which adds ~33%). If embedded faces would exceed this budget, none are inlined and `svgFontsTooLarge` is reported. |
| `formats` | `('woff2' \| 'woff' \| 'ttf' \| 'otf')[]` | all four | Allowed font file formats to embed; files in other formats are skipped. |
| `withhold` | `(family) => boolean` | none | Predicate identifying non-redistributable font families to omit from exported files. Text keeps its `font-family` reference (falling back on the reader's device), and `onWithheld(family)` is notified for each withheld family. |
| `standIn` | `(family) => string \| undefined` | none | Returns an open substitute family to embed under the name of a withheld family (since postext 1.43), preserving label references and measured widths. If no stand-in is returned — or the provider lacks a requested face of the stand-in — the family is omitted cleanly. |
| `onWarning` | `(warning) => void` | none | Callback invoked when a face is missing (`svgFontUnavailable`) or exceeds the byte budget (`svgFontsTooLarge`). |

**Opting out.** Set `diagramStyle.inlineFonts: false` to leave every SVG untouched globally, or `svg.inlineFonts: false` on a specific resource to preserve it byte-for-byte (for SVGs with embedded fonts or strict checksums). Bundles serialize the per-resource opt-out as `"inlineFonts": false` in `preset.json`.

**Font licensing.** Because font inlining embeds binary font files inside images that may be exported (HTML or EPUB), Postext performs it only at render/export time — never mutating stored resource bytes. Use `withhold` to exclude licensed fonts you cannot redistribute (both the EPUB writer and the Sandbox automatically withhold custom fonts marked `redistributable: false`). Since postext 1.43, pairing `withhold` with `standIn` embeds a metrically compatible open font under the original family name so exported labels preserve their laid-out widths.

## Score style

The `scoreStyle` object (`ScoreStyleConfig`) governs the engraving of music notation across both Markdown notation fences (```` ```abc ````, ```` ```musicxml ````, ```` ```mei ````, ```` ```humdrum ````) and `score` resources. Each score is engraved to match its column width and split into individual systems, allowing long musical passages to flow smoothly across columns and pages. See [Music notation](Music-Notation) for supported formats and Markdown syntax.

```ts
const config: PostextConfig = {
  scoreStyle: {
    staffSize: { value: 5.5, unit: 'mm' },
    musicFont: 'Leland',
    barNumbers: 'system',
    minSystemsAtBreak: 2,
  },
  scoreStyles: [
    { id: 'small', name: 'Small examples', staffSize: { value: 4.5, unit: 'mm' }, barNumbers: 'none' },
  ],
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Enables engraving of music notation fences. When `false`, fences render as ordinary code blocks. Documents saved before configuration version 20 that contain such fences default to `false`. |
| `staffSize` | `Dimension` | `{ value: 6, unit: 'mm' }` | Height of a five-line staff from bottom line to top line (the rastral size). |
| `musicFont` | `'Bravura' \| 'Leland' \| 'Petaluma' \| 'Leipzig' \| 'Gootville'` | `'Bravura'` | SMuFL notation font used for notes, clefs, dynamics, and musical symbols. |
| `textFont` | `string` | the body text font | Typeface for lyrics, tempo markings, and performance directions. Words wider in this face than in the engraver's default Times scale down automatically to fit their allotted space. |
| `spacing` | `number` | `1` | Horizontal note-spacing multiplier: values above `1` open up spacing and place fewer measures per system. |
| `barNumbers` | `'none' \| 'system' \| 'every'` | `'system'` | Controls measure numbers: at the start of every system, on every bar, or hidden. |
| `systemGap` | `Dimension` | `{ value: 3, unit: 'mm' }` | Vertical spacing between consecutive systems of a score. |
| `marginTop` | `Dimension` | `{ value: 6, unit: 'pt' }` | Space above an inline score. |
| `marginBottom` | `Dimension` | `{ value: 6, unit: 'pt' }` | Space below an inline score. |
| `color` | `ColorValue` | the body text colour | Ink color for staves, notation glyphs, and musical text. |
| `minSystemsAtBreak` | `number` | `1` | Minimum number of systems left at the bottom of a column or carried to the next when splitting a score. Scores with fewer than twice this count move intact. |

Define named variants in `scoreStyles` (`NamedScoreStyleConfig[]`) with the same properties plus an `id` and optional `name`. Select a variant via `style="…"` on a notation fence or `score.styleId` on a resource; any omitted field inherits from `scoreStyle`.

## Video style

The `videoStyle` object controls how [video resources](Document-Format-Videos#videos) bridge print and digital editions — configuring the play badge, scannable QR code, and clickable links on printed posters, as well as interactive player controls in HTML and EPUB.

```ts
const config: PostextConfig = {
  videoStyle: {
    playMark: { shape: 'rounded', position: 'top-left', size: { value: 10, unit: 'mm' } },
    qr: { position: 'bottom-right', size: { value: 20, unit: 'mm' }, errorCorrection: 'Q' },
    player: { download: false, privacy: true },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `playMark` | `VideoPlayMarkConfig` | see below | Play icon overlay rendered on the printed poster to signal that the figure is a video. |
| `qr` | `VideoQrConfig` | see below | QR code overlay printed on the poster, linking print readers to the video's YouTube/Vimeo page or hosted file URL. |
| `linkPoster` | `boolean` | `true` | Makes the poster clickable: adds a PDF link annotation over the poster, and wraps poster fallbacks in an `<a>` element in HTML and EPUB. |
| `html` | `'player'` · `'poster'` | `'player'` | Controls HTML rendering: embed an interactive video player, or display the static print poster with its overlays. |
| `player` | `VideoPlayerOptions` | see below | Document-wide default playback options; individual videos override specific keys via `video.player`. |

### Play mark

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Draws the play mark overlay on video posters. |
| `shape` | `'circle'` · `'rounded'` · `'triangle'` | `'circle'` | Badge silhouette: a circular disc with triangle, a rounded rectangle with triangle (1.45:1 aspect ratio), or a standalone triangle outlined in `background`. |
| `position` | `VideoOverlayPosition` | `'center'` | `'center'`, any corner (`'top-left'`, `'top-right'`, `'bottom-left'`, `'bottom-right'`), or edge midpoint (`'top'`, `'bottom'`, `'left'`, `'right'`). Positions are physical — `'top-right'` stays top-right in RTL books too. |
| `size` | `Dimension` | `12mm` | Mark height, automatically capped at 40% of the poster's shorter edge. |
| `inset` | `Dimension` | `4mm` | Margin from the poster edges when anchored to a corner or side. |
| `color` | `ColorValue` | white | Fill color of the play triangle. |
| `background` | `ColorValue` | Main Color | Fill color of the disc or rounded rectangle (or stroke outline for `'triangle'`). Palette-linked by default. |
| `backgroundOpacity` | `number` | `0.9` | Background opacity from `0` to `1`. |

### QR code

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Prints a QR code on the poster (skipped automatically for local video files without a production URL). |
| `position` | `VideoOverlayPosition` | `'bottom-right'` | Same physical positions as `playMark.position`; keep the play mark and QR code in different positions so they don't overlap. |
| `size` | `Dimension` | `18mm` | Outer square size including its quiet zone, capped at 45% of the poster's shorter edge. Phone cameras reliably scan modules ≥ 0.33 mm: a 30-character URL yields a 29-module code, giving comfortable 0.55 mm modules at 18 mm with a 2-module quiet zone. |
| `inset` | `Dimension` | `3mm` | Margin from the poster edges. |
| `errorCorrection` | `'L'` · `'M'` · `'Q'` · `'H'` | `'M'` | Damage tolerance (~7%, 15%, 25%, or 30%). Postext automatically upgrades the level whenever doing so fits inside the same QR version (module count). |
| `quietZone` | `number` | `2` | Light border around the modules in module units (0–8). Because the contrasting plate separates the code from the poster image, 2 modules suffice instead of the standard 4 required on unframed paper. |
| `color` | `ColorValue` | black | Module color. Keep dark modules on a light plate — most camera scanners reject inverted QR codes. |
| `background` | `ColorValue` | white | Backing plate color. |
| `radius` | `Dimension` | `1mm` | Corner radius of the backing plate. |

Postext generates QR codes natively (`encodeQr(text, level)` — UTF-8 byte mode, versions 1–40, lowest-penalty mask) and renders them as crisp vectors across every backend: a single module-run path on canvas, one `drawSvgPath` in PDF, and one `<path shape-rendering="crispEdges">` in HTML, guaranteeing razor-sharp edges at any print resolution.

### Player options

`VideoPlayerOptions` configures playback behavior globally in `videoStyle.player` or per resource in `video.player`. Self-hosted HTML5 video files honor every option; YouTube and Vimeo embeds honor every option their embed APIs expose.

| Property | Default | Honoured by | Description |
| --- | --- | --- | --- |
| `controls` | `true` | YouTube, Vimeo, files | Displays native player controls. |
| `download` | `true` | files | Shows the browser's download button (emits `controlslist="nodownload"` when `false`; hides UI only and does not restrict file access). YouTube and Vimeo never expose downloads. |
| `fullscreen` | `true` | YouTube, Vimeo, files | Enables fullscreen playback (`fs=0`, iframe `allowfullscreen`, `nofullscreen`). |
| `playbackRate` | `true` | Vimeo, files | Shows the playback speed selector (`speed=0`, `noplaybackrate`). |
| `pictureInPicture` | `true` | Vimeo, files | Enables Picture-in-Picture mode (`pip=0`, `disablepictureinpicture`). |
| `remotePlayback` | `true` | files | Allows casting to external screens (`disableremoteplayback`). |
| `autoplay` | `false` | YouTube, Vimeo, files | Starts playback automatically (always muted, per browser autoplay policy). |
| `muted` | `false` | YouTube, Vimeo, files | Starts with audio muted. |
| `loop` | `false` | YouTube, Vimeo, files | Replays continuously from the beginning when finished. |
| `exclusive` | `true` | Folio, HTML viewer, EPUB (where scripts run); files | Pauses other active videos when this one starts so only one plays at a time. Set `false` to let silent ambient loops play simultaneously on the same page. Since postext 1.18. |
| `preload` | `'metadata'` | files | Hints how much media the browser should buffer before play: `'none'`, `'metadata'`, or `'auto'`. |
| `privacy` | `true` | YouTube, Vimeo | Enables privacy-enhanced embeds (`youtube-nocookie.com` for YouTube; `dnt=1` for Vimeo). |

EPUB exports retain only schema-valid video attributes — `controls`, `autoplay`, `muted`, `loop`, `playsinline`, and `preload`, plus the `data-pt-alongside` attribute — leaving remaining player UI decisions to the reading system.

In HTML output, non-exclusive videos carry `data-pt-alongside`. Calling `coordinateVideoPlayback(root)` on the container returned by `renderToHtml` enforces mutual exclusion automatically — starting an exclusive video pauses all other active players, while starting an alongside video pauses only exclusive ones — and returns a cleanup function to detach listeners. Hosts using custom video components can apply the exact same logic with `playsAlongside(el)` and `videosToPause(started, videos, alongside)`.

In [Folio](Document-Format-Videos#videos-on-folios-pages), videos configured with `autoplay: true` and `exclusive: false` start muted automatically whenever their page enters view (allowing several silent clips to animate in parallel), pause when turned away, and repeat seamlessly when `loop` is enabled. When an EPUB chapter or page contains two or more videos with at least one exclusive, `postext-epub` bundles the same coordination script as `scripts/videos.js` (exported as `VIDEO_PLAYBACK_SCRIPT`) and marks the spine item `scripted`. Script-enabled reading systems enforce mutual exclusion within each document (though not across separate facing-page documents), while non-scripted readers — as well as YouTube and Vimeo iframes — play each video independently.

As with other configuration sections, resolvers, strippers, and TypeScript types (`VideoStyleConfig`, `ResolvedVideoStyleConfig`) are exported directly from `postext`:

```ts
import {
  DEFAULT_VIDEO_STYLE_CONFIG,
  DEFAULT_VIDEO_PLAYER_OPTIONS,
  resolveVideoStyleConfig,
  resolveVideoPlayerOptions,
  stripVideoStyleDefaults,
} from 'postext';

const resolved = resolveVideoStyleConfig(config.videoStyle);
const player = resolveVideoPlayerOptions(resource.video?.player, resolved.player);
const minimal = stripVideoStyleDefaults(config.videoStyle); // undefined when all defaults
```

---

← [Configuration: East Asian typography](Configuration-East-Asian-Typography) · [Configuration: paragraph, chip, code and heading styles, parts](Configuration-Styles) →
