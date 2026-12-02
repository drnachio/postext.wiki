# Configuration: resources, tables, captions, diagrams and videos

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-resources-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-resources-en.mdx) (updated 2026-11-12). Read it on [postext.dev](https://postext.dev/en/docs/configuration-resources), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Resource types

A **resource type** is a user-definable category — *Figure*, *Table*, *Diagram*, *Listing*… — that drives how the resources of that kind are numbered, captioned, and referenced. The list lives on `config.resourceTypes`; the Sandbox edits it in **Design → Figures & tables → Numbering & placement**.

When `config.resourceTypes` is unset, Postext ships three built-in defaults: **Figure**, **Table** and **Video**, each numbered on its own as `{h1}.{n}` (`{h1}-{n}` in Chinese, Japanese and Arabic), resetting on every level-1 heading, with decimal counters. A list that has no `video` type — a book saved before videos existed — still numbers video resources typed `video`: the built-in Video type is added for them (`effectiveResourceTypes(config, resources)`), and `defaultVideoResourceType(locale)` returns it on its own. They are named in the document language: `config.locale`, else `bodyText.hyphenation.locale`, else English (see [Document language](Configuration-Hyphenation-and-Language#document-language)).

The built-in defaults are locale-aware. The exported `defaultResourceTypes(locale = 'en')` localizes the type names, short labels, and caption prefixes to the document's locale — English yields *Figure*/*Fig.* and *Table*/*Tab.*; Spanish yields *Figura*/*Fig.* and *Tabla*/*Tabla*; French, German, Italian, Portuguese, Catalan, Dutch, Greek, the twelve languages written in Cyrillic, Chinese (Simplified and Traditional), Japanese and Arabic have theirs too (the table in [Document language](Configuration-Hyphenation-and-Language#document-language) lists them). Regional tags such as `es-ES` resolve by language, and any locale without translations falls back to English. Every language resets on `h1` and counts in decimal. The template is `'{h1}.{n}'`, except in Chinese, Japanese and Arabic, which join the chapter number and the counter with a hyphen: `'{h1}-{n}'` (图1-1, 図1-1). Each call returns fresh objects, so you can mutate the result freely:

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

A type may leave fields out (since postext 1.38): the built-in type of the same id fills them (`figure`, `table`, `video`, in the document's language), else `name` falls back to the id, `shortLabel` and `captionPrefix` to `name`, `numberingTemplate` to `{h1}.{n}` (`{h1}-{n}` in Chinese, Japanese and Arabic), `resetOn` to `'h1'` and `counterFormat` to `'decimal'`. A `resetOn` that names no level counts as `'h1'` and is reported as `unknownConfigValue`. A type that gives its own `name` and no `shortLabel` is cited by that name, as before 1.38, not by the built-in short label: in an English document `{ id: 'table', name: 'Table' }` reads “Table 1”, not “Tab. 1”.

`ResourcePlacement` is the same shape a resource sets on its own `placement`. `position` picks the kind of free slot a float may take — `auto` (the default) takes the first one after the first reference, `top` / `bottom` restrict it to that kind of band, `here` embeds the resource inline. `span` sets the float's extent: one column, the full content width, or the float-only side column of a column-and-a-half layout. `rotate` turns the resource a quarter turn and makes it a page-span float on a page of its own. `width` narrows a float to a fraction of its column (or of the page for a page-span float) — a small table in a wide column, say. `align` says where such a narrower float sits — left by default, centre or right — and where a picture narrower than its slot sits in it: a bitmap smaller than the column, or an image `layout.fitFiguresToPage` shrank. The caption and the note keep the slot's measure. (Up to postext 1.4 such a picture was always set flush left.) `left` and `right` are sides of the text flow, mirrored on the pages of a right-to-left document; `start` and `end` name the same sides. `captionSide` sets the caption beside the figure in the float-only side column of a column-and-a-half layout (`layout.sideColumnRole: 'floats'`), level with the figure's top (its bottom for a bottom float); it applies to column floats and, since postext 1.28, to a resource set in the text (`position: 'here'`, one column wide, with no text wrapped round it), whose caption and note stand in the side column level with the top of its body where that column is free beside it, and under the body where it is not (`layout.inlineCaptionSide`, on by default; `false` keeps side captions to column floats); a page without such a column keeps the caption under the figure. When neither the resource nor its type sets a placement, the built-in default is `auto` / `column`. `shrink` (`'never'`, `'page'`, `'slot'`) and `minScale` (0.7 when unset) scale a floated picture down to the room of its slot instead of moving it on, and `captionMeasure: 'body'` sets the caption and note of a picture narrower than its slot at the picture's width (see [Document format › Placement](Document-Format-Resources#placement)); `layout.floatShrink` gives the document default for the first two. `wrap` sets an inline embed or a one-column float at one side of its column with the text running beside it, `wrapGap` clear of it; `layout.wrap` holds the defaults (see [Document format › Text wrap](Document-Format-Resources#text-wrap)). `wrap: 'contour'` runs the text round the picture's shape, read from the resource's `contour` (`points`, `alpha`, `threshold`, `margin`, and the host's `traced`; see [Document format › Contour wrap](Document-Format-Resources#contour-wrap)). `citingPage` lets a `top` or `auto` float head the page or column where its citing line lands instead of taking the first free slot after it; `layout.floatsAtCitingPage` gives the document default and `layout.maxTopFraction` the share of the column it may take (see [Document format › Placement](Document-Format-Resources#placement)).

`width` may also be a length (`{ value: 80, unit: 'mm' }`, or in `cm`, `in` or `pt`), measured against the slot the resource is set in, and `plate` sets a picture alone on a page of its own, in the content area or over the whole page; `plate: false` on a resource turns off its type's plate. See [Document format › Placement](Document-Format-Resources#placement).

`columns` (since postext 1.18) sets a `span: 'column'` float across that many adjacent columns on a page of several: a picture across two of a newspaper's five columns. Its measure is those columns and the gutters between them. It takes the head of a run of empty columns that start level, or the foot of the column that cites it and of the empty columns after it; as many columns as the page has, or more, make it a page-span float. It is ignored by `'page'` and `'side'` spans, by a turned resource (`rotate`) and by an inline (`here`) embed, and `captionSide` applies only to a float one column wide.

`captionSide: 'inside'` (since postext 1.52) sets the caption and note beside a narrow picture inside its own slot, in any layout: the column of a one- or two-column page, a page-span float, a resource set in the text, a box or a composed page's frame. The slot keeps its whole width; the picture takes `width` of it (half when `width` is not set) at the side `align` names (`'center'` reads as `'left'`), and the caption takes the rest after `layout.gutterWidth`, its first line level with the picture's top. The block is as tall as the taller of the two, so a long caption pushes the text after it down, and it moves on whole when the room left at the foot of a column cannot hold it. A caption band narrower than a fifth of the slot goes back under the picture. It applies to pictures (bitmap, SVG, video); a table, a turned resource and a resource on a vertical page keep their caption over or under them, and no text wraps round such a picture.

| Property | Type | Description |
| --- | --- | --- |
| `id` | `string` | Stable identifier referenced by each resource's `typeId`. Set once when the type is created; deleting a type that resources still reference raises a **dangling type** warning. |
| `name` | `string` | Singular display name. Used by the `style="full"` inline reference (e.g. `Figure 1.7`). |
| `namePlural` | `string` (optional) | Plural display name, for UI labels and lists of resources. |
| `shortLabel` | `string` | Compact abbreviation used by the default inline reference style (e.g. `Fig. 1.7`). |
| `numberingTemplate` | `string` | Template for the computed number. See **Template tokens** below. Common forms are `{h1}.{n}` (chapter-scoped, e.g. `2.3`) and `{n}` (a single running count). |
| `resetOn` | `ResourceCounterReset` | `'never'` gives one document-wide running count; `'h1'`..`'h6'` reset the `{n}` counter each time a heading of that level (or any ancestor) is encountered. Set this to match the heading level that appears in the template — e.g. `{h1}.{n}` with `resetOn: 'h1'`. |
| `counterFormat` | `ResourceCounterFormat` | How the `{n}` counter renders: decimal (`1, 2, 3`), lower/upper roman (`i, ii` / `I, II`), or lower/upper alpha (`a, b` / `A, B`). The page and list spellings are accepted as well (`'lower-roman'`, `'arabic'`…; see [Numbering format spellings](Configuration-Page-and-Layout#numbering-format-spellings)), and so are the East Asian and Arabic styles (`'simp-chinese-informal'` counts 一, 二, 三, `'arabic-indic'` ١, ٢, ٣); an unknown value counts in decimal and is reported. Heading tokens (`{h1}`…) always render as decimals. |
| `captionPrefix` | `string` | Text prepended to the figure/table caption. The computed number follows the prefix — a caption renders as `{captionPrefix} {number}. {caption text}`, e.g. **Figure 1.7. The original plan.** A type with an empty `numberingTemplate` has no number, and its caption reads `{captionPrefix}. {caption text}`. Spaces at the end of the prefix are dropped, and a prefix that already ends in `.`, `:`, `!`, `?` or `…` (or the full-width form of one) takes no second full stop: **Pl. Lines at 0°**. |
| `defaultPlacement` | `ResourcePlacement` (optional) | Placement used by resources of this type that do not set their own `placement`: every field of `ResourcePlacement` (`position`, `span`, `rotate`, `width`, `align`, `captionSide`, `columns`, `shrink`, `minScale`, `captionMeasure`, `wrap`, `wrapGap`, `citingPage`, `plate`), each resolved independently. When neither the resource nor the type sets a field, the built-in default applies: `auto` / `column`, upright, the whole width, left-aligned, caption under the figure. See [Numbering and references](#numbering-and-references) below for the resolution chain and [Document format › Resources](Document-Format-Resources#resources) for what each value does, including turned resources. |
| `captionStyle` | `CaptionStyleConfig` (optional) | Partial [caption style](#caption-style) override for resources of this type. Only the keys you set replace the global `captionStyle`; everything else is inherited (an overridden `color` also drives the label and note colours unless those are set explicitly). Typical use: tables captioned *above* on a coloured bar while figures keep their caption below. Palette references resolve like any other colour. |
| `snapToGrid` | `boolean` (optional) | Default `true`. Whether a figure or table of this type placed in the text sits on the baseline grid: the flow snaps back onto it under the resource. `false` keeps the exact space the resource leaves. Floats at the head or foot of a column are not affected. |
| `snapTopToGrid` | `boolean` (optional) | Default `false`. Open a figure or table of this type placed in the text on a grid line, however the block before it ended. Floats at the head or foot of a column, a figure the text wraps around and one at the top of a column are not affected. In the Sandbox: **Open on a grid line**. |

### Template tokens

`numberingTemplate` is rendered with the same engine as heading numbering (see [Headings](Configuration-Headings#headings)). It recognises two kinds of token:

- `{n}` — the per-type counter, formatted per `counterFormat`. This is the value that increments per resource and resets according to `resetOn`.
- `{h1}` … `{h6}` — the heading numbers in effect at the point of first reference, in decimal unless the token names a style. `{h1}` is the current level-1 heading number, `{h2}` the level-2, and so on.
- `{h1:A}`, `{h2:i}`, `{n:i}` — a token followed by a colon and a style is written in that style, any a heading template takes: `1`, `01`, `A`, `a`, `I`, `i`, a numbering-format name such as `upper-roman`, a one-character token such as `一` or `①`, or a spelled style such as `Words`. On `{n}` the style wins over `counterFormat` for that token. An unknown style counts in decimal. Since postext 1.28.

Any other text is literal. A backslash escapes a literal `{`, `}`, or `\`. When a heading token has no value in scope (e.g. `{h1}` before any level-1 heading), it collapses together with its adjacent separator — so `{h1}.{n}` degrades gracefully to the bare counter.

An empty template (`''`) prints no number, though the type still counts its resources: a caption reads *Do. Lines at 0°* and a `:ref` prints the label alone (*Do*). Up to postext 1.4 such a caption read *Do .Lines at 0°* and the reference ended in a no-break space.

| Template | With `h1 = 2`, counter = 3 | Notes |
| --- | --- | --- |
| `{n}` | `3` | A single running count. Pair with `resetOn: 'never'`. |
| `{h1}.{n}` | `2.3` | Chapter-scoped. Pair with `resetOn: 'h1'`. |
| `{h1}.{h2}.{n}` | `2.0.3` | Section-scoped. Pair with `resetOn: 'h2'`. |
| `{h1:A}.{n}` | `B.3` | Lettered, for the appendices. Pair with `resetOn: 'h1'`. |

**Appendices.** A book whose appendices are lettered by a heading style (`numberingTemplate: 'Appendix {1:A}'`, with `startAt=1` on the first one) gives their figures and tables a type of their own, `{ ...table, id: 'table-a', numberingTemplate: '{h1:A}.{n}', resetOn: 'h1' }`. One type serves every appendix: it prints *Table A.1*, *A.2* and *B.1*, in the caption and in `:ref`. A plain `{h1}` there prints the heading's number in decimal (*Table 1.1*).

### Numbering and references

The number a resource type produces is what `:ref` prints and what the caption prefix precedes. `:ref{id}` is the primary form: the first reference in reading order **incorporates** the resource, which floats to the first free slot after that reference — the bottom of the referencing column, the top or bottom of the next empty column, or a band of the next page (per its resolved placement — `position: 'auto' | 'top' | 'bottom' | 'here'` and `span: 'column' | 'page' | 'side'`, plus `rotate`, `width`, `align` and `captionSide`, resolved per resource, then the type's `defaultPlacement`, then the built-in `auto` / `column`; `'top'` / `'bottom'` restrict the search to that kind of slot). The `::resource{id}` block embed is optional and only needed for `placement.position: 'here'` — an inline, non-floating embed at an exact point in the flow. The full document-side grammar — both forms plus `:ref`'s `style` and `text` options — is documented in [Document format › Resources](Document-Format-Resources#resources), including how first-reference order drives the count.

This mirrors heading numbering: just as a heading level carries a `numberingTemplate`, a resource type carries one too — but the resource counter (`{n}`) advances per first-reference rather than per heading, and `resetOn` ties it back to the heading hierarchy.

### What is numbered

A resource is numbered when the text references it — with `:ref` or with a `::resource` embed — in the order of those first references, whatever its placement: floated, inline (`here`), in the side column or turned. A resource that only a design draws — an `image` element of a chapter opener, a running head or a part page — or that nothing references gets no number and does not advance its type's counter. So in a photo essay whose full-bleed plates are opener images and whose one smaller plate is a cited float, that float is plate **I**, however many plates the openers showed before it; number the opener plates in their design (an attribute such as `{attr.plate}`) and keep the counter for the plates the text cites.

In a book laid out chapter by chapter (the Sandbox, `buildBundle`, or `buildDocument` with the counters `continuationAfter()` hands on), the first reference in the whole book is the one that counts: a resource keeps the number it got in the chapter that first references it, and only that chapter places it. A later chapter's `:ref` prints that number and places nothing, and a `::resource` embed of a floated resource there is just another reference (an inline `here` embed is still set where it is written). Such a reference links to the figure where the figure is in the same output: a PDF of the whole book links it to the earlier chapter's page. A chapter rendered on its own, in HTML or PDF, sets it as plain text in the link colour, since its figure is not in that document. A host that joins the chapters' HTML on one page passes `renderToHtml` the resources the chapters anchor, as `refTargets`, and such a reference links to the earlier chapter's figure again:

```ts
import { anchoredResourceIds, buildBundle, renderToHtml } from 'postext';

const docs = buildBundle(bundle);
const refTargets = new Set(docs.flatMap((d) => [...anchoredResourceIds(d)]));
const html = docs.map((d) => renderToHtml(d, { refTargets })).join('');
```

**Changed in postext 1.5:** up to 1.4 every chapter that referenced a figure floated it again, and the HTML of every `:ref` was a link, whether its figure was on the page or not.

`{h1}` is the running count of level-1 headings: every H1 advances it unless its heading style sets `numbered: false` — an empty `numberingTemplate` hides the heading's number, it does not stop the count. An article whose only H1 is its title therefore numbers its figures `1.1`, `1.2`… with the built-in `{h1}.{n}` types. Two ways to print Figure 1, 2…:

- a type numbered `{n}` with `resetOn: 'never'` (with `resetOn: 'h1'` the count would start again at every H1);
- a [heading style](Configuration-Styles#heading-styles) with `numbered: false` on the title, and on any other H1 that should not count: such a heading does not advance `{h1}` but leaves it as it was — empty before the first counted H1, where `{h1}.{n}` collapses to the bare counter — and never triggers `resetOn: 'h1'`, so the count runs on across it. After `# Introduction` and its Figure 1.1, the first figure under an unnumbered `# Appendix` is 1.2, not 2.1.

```ts
// Figure 1, 2, 3… in a single-article document
resourceTypes: defaultResourceTypes('en').map((t) => ({ ...t, numberingTemplate: '{n}', resetOn: 'never' })),
```

## Table style

The `tableStyle` property controls the typography and decoration of table resources — every table's, unless it picks a [named table style](#named-table-styles). Body and header cells are styled independently. Font family, size, and colours inherit the resolved body text when unset, so a document with no `tableStyle` renders tables with body-text typography.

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
| `figureStyle` | `FigureStyle` | those of the cells' family | The figures of every cell, header and body: `'lining-tabular'` lines the digits of a column up. Unset, the cells take the body's figures with the body's family. A named table style can set its own. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `headerFontSize` | `Dimension` | body text size | Font size for header cells. |
| `headerColor` | `ColorValue` | body text color | Text color for header cells. |
| `headerBold` | `boolean` | `true` | Render header cells in bold. |
| `headerItalic` | `boolean` | `false` | Render header cells in italics. |
| `headerLetterSpacing` | `Dimension` | `0pt` | Tracking after every character of a header cell, spaces included, as CSS `letter-spacing`. Positive values spread the letters (a header in capitals usually wants `0.05em` to `0.1em`), negative values tighten them. An `em` is the header size. The header lines are measured with it, so they wrap, centre and align with the tracking, and canvas, HTML and PDF paint it the same. It applies to every header cell: the header rows and any cell marked `isHeader`. |
| `headerTextTransform` | `'none' \| 'uppercase'` | `'none'` | Set the header cells in capitals. The text keeps its length, so the Sandbox still maps each letter to the source: a letter whose capital is longer (`ß`) stays as it is. Resource references keep their label. |
| `headerBackgroundEnabled` | `boolean` | `true` | Paint a fill behind the header row. |
| `headerBackground` | `ColorValue` | `#f0f0f0` | Header row fill color. |
| `bodyBackgroundEnabled` | `boolean` | `false` | Paint a fill behind body rows. |
| `bodyBackground` | `ColorValue` | `#ffffff` | Body row fill color (only painted when enabled). |
| `bodyAlternateBackgroundEnabled` | `boolean` | `false` | Zebra rows: fill every second body row with `bodyAlternateBackground`. See [zebra rows](#zebra-rows). |
| `bodyAlternateBackground` | `ColorValue` | `#f2f2f2` | Fill of the alternate body rows (only painted when enabled). |
| `borders` | `boolean` | `true` | Draw cell borders. |
| `borderColor` | `ColorValue` | body text color | Border stroke color. |
| `borderWidth` | `Dimension` | `0.75pt` | Border stroke width (≈1px at 96 DPI; scales with page DPI). Not used by `'booktabs'`, which has widths of its own. |
| `cellPadding` | `Dimension` | `0.375em` | Inner padding of every cell. |
| `rules` | `'grid' \| 'horizontal' \| 'outer' \| 'none' \| 'booktabs'` | `'grid'` | Which rules to stroke when `borders` is on: the full cell grid, horizontal rules only (top and bottom edge of every row, no verticals), the outer frame only, none, or the three rules of a journal table (see [booktabs rules](#booktabs-rules)). |
| `borderRadius` | `Dimension` | `0` | Corner radius of the table's outer frame. The frame is stroked round (with `grid` or `outer` rules), the cell fills and the header background are clipped to it — also with `rules: 'none'` or borders off — and horizontal rules are trimmed to its outer contour; the inner rules stay straight. A table split across pages rounds the top corners of its first part and the bottom corners of its last. Clamped to half the table's width and height. `'booktabs'` rules stay straight (the fills are still clipped). |
| `heavyRuleWidth` | `Dimension` | `0.08em` | Booktabs: the rules above the table and under its last row. An `em` is the body cell size. |
| `lightRuleWidth` | `Dimension` | `0.05em` | Booktabs: the rule under the header rows, and the group rules. |
| `spanRuleWidth` | `Dimension` | `0.03em` | Booktabs: the rules under header cells that span several columns. |
| `spanRules` | `'trimmed' \| 'full' \| 'none'` | `'trimmed'` | Booktabs: the rules under header cells that span several columns, above the last header row: shortened at both ends by `spanRuleTrim`, across the whole cell, or none. |
| `spanRuleTrim` | `Dimension` | `0.5em` | Booktabs: how much a trimmed span rule is shortened at each end. |
| `groupRules` | `boolean` | `false` | Booktabs: a light rule above every body row that heads a group. |
| `continuedFootRule` | `'bottom' \| 'light' \| 'none'` | `'light'` | Booktabs: what closes a part of a split table that goes on overleaf. |
| `overflow` | `'split' \| 'clip' \| 'hide'` | `'split'` | What becomes of a table taller than the page: continue it on the following pages, keep only the rows that fit, or leave it out. With `splitInline`, also of a table set in the text that does not fit the rest of its column. See below. |
| `splitInline` | `boolean` | `true` | Apply `overflow` to tables placed `here` too: an inline table that does not fit the room left in its column is cut between rows and goes on at the head of the next column. `false` moves such a table whole to the next column, as up to postext 1.24; configurations stored by earlier versions whose chapters embed a resource are read with `false`. See [Tables taller than the page](#tables-taller-than-the-page). Since postext 1.25. |
| `continuedSuffix` | `string` | `'(cont.)'` | Appended, in italics, to the caption of every continued part of a split table, after a space; a suffix that opens with a Chinese or fullwidth character (`'（续）'`) is set solid against the caption. |
| `continuesMarkerEnabled` | `boolean` | `true` | Set a marker under every part that continues on the next page. |
| `continuesMarker` | `string` | `'Continued'` / `'Continúa'` | Text of that marker, set flush right under the part in the note typeface (see [caption style](#caption-style)). The default follows the document locale (listed per language under [Document language](Configuration-Hyphenation-and-Language#document-language)). |
| `hyphenation` | `boolean` | `false` | Set the cells as running text, as `captionStyle.hyphenation` sets a caption: each cell is broken whole on the optimal line breaker. Cells are ragged, so their words are divided only when `bodyText.hyphenation.ragged` is on. `false` breaks the cells line by line and divides no word. Since postext 1.81. |

Border widths are kept fractional: a `0.5pt` rule is stroked as a hairline in the PDF and on screen rather than being rounded up to a full pixel (the floor is 0.25px).

### Zebra rows

Long data tables are easier to follow across when every second row is tinted. `bodyAlternateBackgroundEnabled` turns the stripes on and `bodyAlternateBackground` sets their colour:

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

Rows are counted from the first row after the header rows (`TableModel.headerRowCount`, or the leading rows made of header cells): that row keeps `bodyBackground` — or no fill while `bodyBackgroundEnabled` is off — the next one takes the alternate fill, and so on. The count follows the table model, not the page, so a table split across pages keeps each row's stripe on every page, and a cell merged across rows takes the stripe of its first row. Header cells keep the header fill, a cell's own `background` wins over both, and a palette-linked colour follows the palette. A [named table style](#named-table-styles) sets the two fields like any other, so one style can be striped while the document's other tables are not; in the Sandbox they are the *Zebra rows* switch and its colour, under **Body cells**.

In the VDT the cells of the alternate rows carry `alternate: true`, and the table layout carries `bodyAlternateBackground`. `tableCellFill(table, cell)` returns the fill a cell is painted with — its own, the header's, the alternate or the body fill — which is what the canvas, HTML and PDF backends all paint. Neighbouring fills meet without a seam: a browser at a fractional pixel ratio or a PDF viewer anti-aliases each fill on its own and would let the page show through a hairline between two cells, so the HTML and PDF backends paint `tableCellFillRects(table)` — each cell's fill with a strip across every edge it shares with a cell painted after it, which that cell then covers — and the canvas snaps its fills to device pixels.

### Booktabs rules

Journal and textbook tables are usually set with three rules and no vertical lines: a heavy rule above the table, a light one under the header and a heavy one under the last row, with short rules under the heads that group several columns (the LaTeX `booktabs` package: `\toprule`, `\midrule`, `\cmidrule`, `\bottomrule`). `rules: 'booktabs'` draws that pattern:

```ts
const config: PostextConfig = {
  tableStyle: {
    rules: 'booktabs',
    borderColor: { hex: '#000000', model: 'hex' },
    headerBackgroundEnabled: false,
  },
};
```

- The rule above the table and the one under its last row are `heavyRuleWidth` thick (`0.08em`), the rule under the header rows `lightRuleWidth` (`0.05em`). A table without header rows has no header rule.
- A header cell that spans several columns above the last header row gets a rule `spanRuleWidth` thick (`0.03em`) under it. With `spanRules: 'trimmed'` (the default) the rule is shortened by `spanRuleTrim` (`0.5em`) at both ends, so the rules under two neighbouring heads do not touch; `'full'` runs it across the whole cell and `'none'` leaves it out.
- `groupRules: true` adds a light rule above every body row that heads a group (a single cell across the whole table, or a row of header cells), unless the row opens the table or a page, where the header rule already stands.
- The widths are resolved against the body cell size (`bodyFontSize`), so a larger header size does not thicken the header rule. A width of `0` drops that rule.
- The rules take `borderColor` (a palette-linked colour follows the palette and `:::part palette`), and `borders: false` turns them off. `borderWidth` does not apply, nor does `borderRadius`: the rules stay straight, while the cell fills are still clipped to the rounded frame. Header fills, zebra rows and a cell's own `background` work as with the other patterns, under the rules.
- A table split across pages repeats its header rows on every part, so every part opens with the heavy rule and the header rule. The heavy rule under the last row closes only the last part; a part that goes on overleaf ends with `continuedFootRule`: a light rule (`'light'`, the default), the heavy rule (`'bottom'`) or none (`'none'`).

The layout computes the rules once. The VDT table carries them as `strokes` (`{ x1, y1, x2, y2, widthPx }`, relative to the top-left corner of the table body), and the canvas, the HTML viewer, the PDF and the fixed-layout EPUB stroke exactly those; in a tagged PDF they are layout artifacts. The reflowable EPUB writes them as CSS borders on the table and its header, with the trimmed rules drawn as background lines. In the Sandbox, **Booktabs** in the *Rules* select shows these fields and hides *Border width* and *Corner radius*.

### Named table styles

A document rarely sets every table alike: a checklist in a navy grid with a rounded frame, an option row boxed by its outer frame only, a data table in plain horizontal rules. `tableStyles` declares named variants, and a table resource picks one with `table.styleId`. Every field a style leaves unset is read from `tableStyle` first and from the body text after that, so a style states only what sets its tables apart. A table without a `styleId`, or with an id that no style declares, keeps `tableStyle` — a document without `tableStyles` renders exactly as before.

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

Each entry takes every `tableStyle` field plus `id` (what `table.styleId` references) and an optional `name` for the editor (defaults to the id). Everything a style can set applies per table — typography, fills, borders, rules, corner radius, padding and the overflow behaviour with its continuation strings. `resolveTableStylesConfig(styles, tableStyle, resolvedBodyText, locale?)` returns the resolved list, `pickTableStyle(resolved, styleId)` the style a table is set in, and `stripTableStylesDefaults` drops the unset fields (it keeps a field equal to its built-in default, which still overrides a different `tableStyle` value). In a reflowable EPUB a named style is a class on the table (`pt-table-<id>`), styled by the book's stylesheet.

### Tables taller than the page

A floated table that does not fit the fresh page it is offered is not squeezed or overflowed: with `overflow: 'split'` (the default) the engine cuts it between rows at the last edge that fits the page and continues it on the following pages, as many as it takes. Every continued part repeats the table's header rows (`TableModel.headerRowCount`, or the leading rows made of header cells when it is unset) and carries the caption again with `continuedSuffix` after the description — "Table 6-4. Title *(cont.)*". Every part that goes on gets `continuesMarker` under it, flush right, in the note typeface; the table's note is held back for the last part. A cut never runs through a merged cell (a rowspan moves whole to the next part), and a row that heads the rows below it — a single cell across the whole table — is carried to the next part rather than left stranded at the foot of a page. A booktabs table closes each part that goes on with `continuedFootRule` (see [booktabs rules](#booktabs-rules)).

**Where the first part ends.** A table offered the head of an empty column after its reference takes the rows that fit there and continues in the next slot. It fills the column to its foot when it has the column to itself: a part that would leave fewer than three body lines under it takes those too, rather than leave a stub of text. When the column already holds another float band — a page-wide figure across the head of the page, say — the part stops at least three body lines short of the foot instead, the room for text that any float leaves when it shares a column with another, so the column ends with some text under the table rather than with floats alone. To have a long table run to the foot of its column, cite it where the page it starts on carries no other float (after the page of a page-wide figure, for instance), or fit its rows to the column.

`'clip'` keeps the leading rows that fit the page and drops the rest silently (the note still closes the part); `'hide'` leaves the table out altogether. Both apply only when the table is taller than a page: a table that fits is placed whole in any mode.

**Tables set in the text.** A table placed `here` (embedded with `::resource`) follows the same rules since postext 1.25 (`splitInline`, on by default). When it does not fit the room left in its column, it is cut between rows: the first part keeps the float gap above it and at least the header rows and two body rows (if fewer would fit, the whole table starts in the next column, as before), every later part opens the next column with no gap above it, laid out at that column's width (a one-and-a-half layout sets a part in the narrow column at its width), and the text after the `::resource` line follows the last part. The header repeat, the suffixed caption, the marker, the note on the last part, the three-row tail and the cuts that respect merged cells and group heads are those of a floated table. A table of fewer than five body rows is never cut. `'clip'` keeps the leading rows of an inline table taller than a column, set at the head of a column; `'hide'` leaves such a table out; a shorter one moves whole to the next column in either mode. A page an inline table opens keeps only its first part's room clear of the floats it takes, so a waiting page-wide figure heads that page and the table goes on under it. Inline tables on a vertical page, and tables inside a box, are not cut. `splitInline: false` moves an inline table whole to the next column, as up to postext 1.24.

The continuation strings default per document language (`locale`, else the hyphenation locale): English `(cont.)` / `Continued`, Spanish `(cont.)` / `Continúa`, and likewise in French, German, Italian, Portuguese, Catalan, Dutch, Greek, the twelve languages written in Cyrillic, Chinese, Japanese and Arabic (listed under [Document language](Configuration-Hyphenation-and-Language#document-language)).

Cell content is inline markdown, and a line break inside a cell — a newline, or `\\` as in captions and notes — starts a new paragraph. A paragraph that opens with a bullet or dash (`•`, `-`, `*`, `–`) or a number (`1.`, `1)`) followed by a space is set as a list item: the marker is painted as written, the text hangs off it by the document's `unorderedLists.gap`, wrapped lines align with the text, and two leading spaces nest a level. So a cell written as `• Ofrece elección\n• Acomoda a personas diestras y zurdas` comes out as a two-item list. A line of nothing but ordinary spaces adds nothing; a line holding a no-break space (U+00A0) is a line of the cell, as in CommonMark, so `1\n` followed by a no-break space makes the row two lines tall. A no-break space at the end of a cell's text keeps its width: `760` and a no-break space, right-aligned over `(231)`, end a space short of the edge, which brings the 0 close to the 1. The digits line up exactly only where the space is as wide as the bracket, and in most faces it is narrower. (Up to postext 1.4 both were dropped.)

Column widths belong to the table model, not the style: `TableModel.columnWidths` is an optional array of relative weights, one per column, normalised at layout time — `[2, 1, 1]` gives the first column half the width. A missing array, a wrong length, or a non-positive weight falls back to an equal split. The table editor keeps the array aligned when columns are added or removed.

### Building table models

A `TableModel` is a row-major grid, and every cell is laid out by its place in it: `rows[r][c]` sits in column `c`. A merged cell therefore keeps the cells it covers in the grid, each marked `hiddenBy` its primary cell — unlike an HTML table, which leaves them out. The model helpers exported from `postext` keep that shape; they are pure functions that return a new model: `mergeCells(model, { start, end })` and `unmergeCell(model, at)`, `addRow`, `addColumn`, `removeRow`, `removeColumn`, `setCellContent`, `setCellImage`, `setCellBackground` and `setAlignment`. The four row and column helpers keep merges whole: a row or column added inside a merged block widens it, one added before it moves it, one removed from it shrinks it — a block that loses its first row or column keeps its content in its new top-left cell — and every `hiddenBy` keeps pointing at its primary cell.

`transposeTable(model)` swaps rows and columns (the Sandbox table editor's ⇄ button): each cell moves from `rows[r][c]` to `rows[c][r]` with its content, image, fill and alignment; a merge keeps its cells with its spans swapped; the header rows become header columns and the leading all-header columns become `headerRowCount`; `columnWidths` is dropped. A row counted by `headerRowCount` whose cells do not say `isHeader` (as a Word import leaves them) is a header row all the same, and its cells are marked `isHeader` in their new column. Transposing twice gives the table back, with the cells of its header rows marked `isHeader`.

`parseTSV(text, options?)` builds a model from tab-separated text — a range pasted from a spreadsheet: rows split on line breaks, cells on tabs, and short rows are padded so the grid is rectangular. `headerRows` turns the leading rows into header rows: their cells get `isHeader` and the model `headerRowCount`, so a table split across pages repeats them.

```ts
import { parseTSV, mergeCells } from 'postext';

let model = parseTSV('Part\tQty\tNote\nBolt\t4\tM6\nNut\t8\t', { headerRows: 1 });
// model.headerRowCount === 1; model.rows[0][0] is { content: 'Part', isHeader: true }
model = mergeCells(model, { start: { row: 2, col: 1 }, end: { row: 2, col: 2 } });
// rows[2][1] gets colSpan: 2; rows[2][2] stays in the grid with hiddenBy: { row: 2, col: 1 }
```

`tableGridIssues(model)` checks the grid. It returns an empty list for a sound model, and otherwise every place where the grid breaks, in row order: `spanOverlap`, a visible cell under another cell's `colSpan` / `rowSpan` (`coveredBy` names that cell) — which is what happens when a covered cell is left out as in HTML, since every cell after it shifts onto the merge — and `missingCells`, a row that ends before the last column with no merge covering the rest, which leaves a hole.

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

A table the document uses whose grid has such issues is reported in `doc.contentWarnings` as `raggedTableGrid` (see [Warnings in the document](Programmatic-Usage#warnings-in-the-document)).

## Caption style

The `captionStyle` property controls resource captions (the `Figure 1 — …` line under — or above — images, SVGs, and tables). The numbered label and the description share the same typeface and size — an engine constraint — but the label can carry its own weight, italics, and color. Font family, size, and color inherit the body text when unset. The caption can sit **above** the resource (the usual convention for tables) and be set on a coloured **bar** spanning the block width; an optional smaller **note** (source line, credits — `Resource.note`) is styled through the `note` sub-object. A resource type can override any of these fields for its own resources via `ResourceType.captionStyle` (see [Resource types](#resource-types)). Since postext 1.82 the reflowable EPUB sets a type's captions and notes in its caption style as well, through a class on the box of the figure or table (`pt-type-<id>`), and the Word export keeps the words of a caption or note whole unless its `hyphenation` is on, as in print.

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
| `fontFamily` | `string` | body text font | Caption font family (label and description). |
| `figureStyle` | `FigureStyle` | those of its family | The figures of the label and the description. Unset, a caption in the body's family takes the body's figures. A resource type's `captionStyle` can set its own. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `fontSize` | `Dimension` | body text size | Caption font size (label and description). |
| `color` | `ColorValue` | body text color | Description text color. |
| `align` | `'left' \| 'center' \| 'right' \| 'justify' \| 'start' \| 'end'` | `'left'` | Horizontal alignment of the caption lines. `'justify'` spreads every line but the last to the full width. On a caption bar the lines align inside its padding; a side caption aligns within its own width. |
| `hyphenation` | `boolean` | `false` | Hyphenate the caption as a paragraph style with `hyphenation: true` does: when justified, and when ragged if `bodyText.hyphenation.ragged` is on, with the body's dictionary and hyphen rules, also when `bodyText.hyphenation.enabled` is off. The caption is then broken whole on the optimal line breaker (`bodyText.optimalLineBreaking`), within the body's word-spacing limits when justified, under the body's stack and line-edge rules (`bodyText.stacks`, `citationBreaks`, `operatorBreaks`). The numbered label is never divided. `false` breaks the caption line by line and divides no word. Since postext 1.81. |
| `lineHeight` | `Dimension` | the body's leading, in proportion | The caption's leading. `em` is relative to the caption's own size. Since postext 1.81. |
| `gap` | `Dimension` | `0.75em` | Vertical gap between the resource and its caption. |
| `labelBold` | `boolean` | `true` | Render the numbered label (e.g. `Figure 1`) in bold. |
| `labelItalic` | `boolean` | `false` | Render the numbered label in italics. |
| `labelColor` | `ColorValue` | caption `color` | Color of the numbered label. |
| `descriptionItalic` | `boolean` | `false` | Render the description text in italics. |
| `position` | `'above' \| 'below'` | `'below'` | Where the caption sits. With `'above'` the caption (and its bar) comes first and the resource body moves down by the caption height plus `gap`; the note then goes under the body. |
| `backgroundEnabled` | `boolean` | `false` | Paint a bar behind the caption. The bar spans the full block width and encloses the caption lines plus `padding` on every side. |
| `background` | `ColorValue` | main palette color | Bar fill color (only painted when enabled). |
| `padding` | `Dimension` | `0.35em` | Inner padding between the bar edge and the caption text. Ignored when the bar is off. |
| `note` | `object` | — | Styling of the resource note — see the sub-table below. |
| `labelNumberGap` | `string` | no-break space; `''` in a Japanese document | What stands between the label and the number, in the caption and in an inline `:ref`: *Figure 1.7*, *Fig. 1.7*. Chinese and Japanese set them solid: `''` gives 图1-1, and is the default in a Japanese document (図1-1). |
| `labelSeparator` | `string` | `'. '`; `'　'` in a Japanese document | What follows the number, before the description: *Figure 1.7. A caption*. Chinese captions take an ideographic space, `'　'` (图1-1　标题), and so do Japanese ones, by default (図1-1　東京の地図, JLReq §4.3). A label without a number keeps its own rule: a full stop, unless the prefix ends in one. |
| `labelLine` | `'inline' \| 'own'` | `'inline'`; `'own'` for tables in most languages written in Cyrillic | `'own'` sets the numbered label on a line of its own over the description, without the separator: Russian tables have *Таблица 1* at the right and the title centred under it. Since postext 1.100; see [Captions and table titles](Cyrillic-Layout#captions-and-table-titles). |
| `labelAlign` | `'left' \| 'center' \| 'right'` | the caption's `align` | Alignment of a label on a line of its own. |

The `note` sub-object styles `Resource.note`, a short run (source, credits, a remark) set under the resource in a smaller size. It accepts the same inline formatting and `:ref` marks as the caption and inherits the caption typeface. It is placed under the caption when the caption is below, and under the resource body when the caption is above; its height counts towards the block, so a resource with a note floats as one unit.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `note.fontSize` | `Dimension` | 0.85 × caption size | Note font size. |
| `note.color` | `ColorValue` | caption `color` | Note text color. |
| `note.italic` | `boolean` | `false` | Render the note in italics. |
| `note.gap` | `Dimension` | `0.35em` | Gap between the note and what precedes it (caption or body). |
| `note.align` | `'left' \| 'center' \| 'right' \| 'justify' \| 'start' \| 'end'` | `'left'` | Horizontal alignment of the note lines, as `align` for the caption. |
| `note.hyphenation` | `boolean` | `false` | Hyphenate the note, as `hyphenation` does for the caption. Since postext 1.81. |
| `note.lineHeight` | `Dimension` | the body's leading, in proportion | The note's leading. `em` is relative to the note's own size. Since postext 1.81. |

Per-type overrides are merged with `mergeCaptionStyle(resolvedCaptionStyle, override, palette?)`, exported for hosts that need the same resolution outside the pipeline.

## Diagram style

The `diagramStyle` property controls how embedded SVG diagrams (`kind: 'svg'` resources) are coloured and which fonts their text is set in. **Single-ink mode** is a recolouring pass that maps every colour in a diagram to a tint of one ink, so figures reproduce faithfully when the document is printed with a single spot colour. **Inlined fonts** embed in each SVG the faces its text names, so its labels are set in the document's fonts on the canvas, in HTML and in EPUB (see [Fonts in SVG text](#fonts-in-svg-text)).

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
| `singleInk` | `boolean` | `false` | Recolour every embedded SVG diagram to tints of a single ink. |
| `inkColor` | `ColorValue` | Main Color (`#295AA3`) | The ink. Defaults to the document's main palette colour (palette-linked via `paletteId: 'main-color'`), so swapping the palette swatch retints the diagrams along with headings and bold runs. |
| `inlineFonts` | `boolean` | `true` | Embed in each SVG the faces its text names (`font-family`) as `@font-face` data URIs before it is shown as an image: on the canvas, in HTML, in EPUB and in the PDF's raster fallback. Never written into the stored file. A resource opts out with `svg.inlineFonts: false` (since postext 1.25). |

### How single ink works

When `singleInk` is enabled, every colour in the SVG markup is rewritten to a tint of `inkColor` whose strength is **1 − relative luminance** (Rec. 709 coefficients applied to the gamma-encoded channels — a perceptual approximation that is plenty for tint mapping). The mapping preserves perceived value: white maps to paper white, black maps to the full ink, and light fills stay light regardless of their original hue. A pale yellow background becomes a pale tint of the ink; a dark stroke approaches the full ink.

The recolouring is performed by the exported `applySingleInkToSvg(svgText, inkHex)`, which operates DOM-free on the SVG markup as text:

- `#rgb` / `#rgba` / `#rrggbb` / `#rrggbbaa` hex literals, `rgb()` / `rgba()` functions and `hsl()` / `hsla()` functions are rewritten wherever they appear — presentation attributes, inline `style`, gradients, `<defs>`. The functions may use integer, decimal or percentage channels and the comma or the space syntax, so `rgb(11.37%, 20%, 50.59%)` (as Cairo writes it) and `rgb(51 102 153 / 50%)` are recoloured too. A tinted function is written back as `rgb(…)` or `rgba(…)`.
- The `white` and `black` keywords are replaced only where they appear as paint values (`fill`, `stroke`, `stop-color`, `flood-color`, `color` — as attributes or inline-style properties), never inside text content or labels.
- `none`, `transparent`, and `currentColor` are left untouched, and so are the other named colours (`red`, `steelblue`…) and the default black of a shape or text that sets no fill. Give such elements an explicit colour to have them recoloured.
- Alpha channels are preserved (`#rgba` / `#rrggbbaa` nibbles and `rgba(…)` alpha components ride along unchanged; a percentage alpha is written as a number).
- When `inkHex` cannot be parsed, the input is returned unchanged.
- The result carries `data-postext-single-ink="#…"` (the ink) on its root `<svg>`, and markup that already carries it is returned as it is, whatever ink it names. The mapping is not idempotent — a second pass lightens every colour, black coming out at about two thirds of the ink — so a picture is recoloured once, whichever of your code and the backends gets to it first. (The mark is new in postext 1.5; markup recoloured by 1.4 has none.)

```ts
import { applySingleInkToSvg } from 'postext';

const recoloured = applySingleInkToSvg(svgText, '#295AA3');
applySingleInkToSvg(recoloured, '#295AA3') === recoloured; // true: never twice
```

Single ink applies in all three backends: the PDF backend recolours the SVG bytes `resourceBytes` hands it before drawing them as vectors, and the canvas and HTML backends tint the SVG pictures they paint when you ask them to (see [Single ink on canvas and in HTML](#single-ink-on-canvas-and-in-html)), so the exported PDF matches the on-screen preview.

The resolver and the stripper work like those of the other sections, alongside the `DiagramStyleConfig` / `ResolvedDiagramStyleConfig` types:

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

**Spot inks inside an SVG.** In a print PDF a colour of a vector SVG prints on a spot ink in two cases only. When it names the ink: a colour followed by `icc-named-color(…, "PANTONE 185 C")`, or an element with `data-spot="PANTONE 185 C"` (and `data-spot-tint="40"`, percent), prints on that ink's plate, with the palette's alternate when the palette has a spot colour of that name, else with the colour's own CMYK. And when its hex is exactly that of a palette spot colour: it prints on that colour's ink at that colour's tint. Every other colour stays in process, even one that looks like a tint of an ink over white, so the greys of a drawing never move to a spot plate. Each colour is resolved on its own, so a diagram may mix several inks and process colours. `diagramStyle.singleInk` takes precedence: with a spot `inkColor`, the recoloured diagram prints in tints of that plate. An ink an SVG names that no palette colour defines (nor an entry of the ink table with `cmyk`) prints on a plate of its own, with the SVG colour's CMYK as alternate; every SVG that names it shares that plate, and the preflight warns (`spotInkUndefined`). Many programs export a swatch as a plain RGB colour and drop its name: give the palette a spot colour with exactly that `hex`, one per tint the drawing uses, or mark the elements with `data-spot`.

### Single ink on canvas and in HTML

The canvas and HTML backends receive pictures already decoded (`registerResourceImage`) or as URLs (`resourceImageUrl`), not SVG markup. On request they apply the same mapping to what they draw:

- **Canvas** (`renderPage`, `renderPageToCanvas`, `renderToCanvas`). Every SVG picture the tint applies to — a figure, the picture of a table cell, a design image, a box icon or marker — is rasterised at its placed size and its pixels tinted to the ink, whether it was registered as an `<img>` or as an `ImageBitmap`. The tinted bitmap is cached like any vector raster. A bitmap picture is never tinted.
- **HTML** (`renderToHtml`, `renderToHtmlIndexed`). Each SVG `<img>` gets `filter: url(#pt-ink-…)`, which points at an `feColorMatrix` carried by its page: a zero-size `<svg>` holding the `<filter>`, placed first in the page, and part of the page's `decorationHtml` in the indexed output. Every page carries it while single ink applies, whether or not it holds a picture, so a host that patches blocks one by one never brings in an image whose filter is missing.

**Never tinted twice.** Up to postext 1.4 the canvas and HTML backends painted pictures as given, so hosts recoloured the markup themselves with `applySingleInkToSvg` before handing it over. The bundle adapters and the Sandbox still do, because the markup pass gives exactly the PDF's colours (see the last paragraph below). A picture is therefore tinted once, by three rules that hold in all three backends:

- **Marked markup is left alone.** The PDF backend recolours `resourceBytes` with `applySingleInkToSvg`, so SVG bytes that were recoloured already are drawn as given. On canvas and in HTML, a picture loaded from an SVG data URI whose markup carries the mark is never tinted either.
- **Off unless asked, in postext 1.x.** The canvas tints an SVG picture registered without a flag of its own only when the render passes `singleInk: true` (`RenderPageOptions`), and one registered with `registerResourceImage(id, img, { singleInk: true })` in any render. The HTML backend tints when `renderToHtml` gets `singleInk: true`, or when its `resourceImageUrl` resolver carries `singleInk: true`. A host written for 1.4, which recolours the markup and registers the decoded picture with no flag, keeps its output. The next major release will tint by default.
- **`singleInk: false` is never tinted.** Behind a blob or network URL the markup cannot be read back, so a picture you recoloured yourself and decode that way is registered with `singleInk: false`, as `registerBundleImages` and the Sandbox do. `bundleImageUrl(bundle)` returns a resolver that carries `singleInk: false`, and `bundleResourceBytes` hands the PDF the bundle's own bytes, which the PDF backend recolours once.

Both backends know the kind of each picture from the VDT: a figure and a cell image carry their resource's kind, and a design image block carries `imageKind` (`'svg'` or `'bitmap'`), taken from its resource at layout. For a VDT built before `imageKind` existed, the canvas treats a design image registered as a vector source as an SVG, and the HTML backend one whose URL is an SVG data URI or ends in `.svg`.

Either recolour the markup yourself or let the backends tint the raw picture, not both:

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

`renderToHtml` takes its `singleInk` default from the resolver's own flag, so `bundleImageUrl(bundle)` needs no option.

For every colour the markup pass rewrites (hex, `rgb()` and `hsl()` values, `white` and `black`; see [How single ink works](#how-single-ink-works)), the pixel mapping gives the same result, antialiased edges and gradients included. The two differ where the markup pass leaves a colour alone: named colours other than `white` and `black`, `currentColor`, shapes and text with no fill (drawn in the default black), and bitmaps embedded in the SVG are tinted on screen but keep their colour in the PDF. Give every element of a diagram an explicit hex, `rgb()` or `hsl()` colour to get identical output. When the canvas cannot read the pixels back (an `<img>` from another origin, loaded without CORS), the picture is painted untinted.

### Fonts in SVG text

An SVG picture is shown through an image: an `<img>` on the canvas, in HTML and in EPUB. An image document cannot see the page's web fonts, so `<text font-family="IBM Plex Sans">` would fall back to a system face. Since postext 1.25 the engine embeds the faces the text names in the markup before the picture is decoded or handed out as a URL: one `@font-face` rule per font file, its bytes as a data URI, in a `<style>` right after the root `<svg>` tag. The PDF needs none of this: it sets SVG text as real text in its embedded fonts (see [Resource bytes and print masters](Programmatic-Usage-PDF#resource-bytes-and-print-masters)).

What the text asks for is read from `font-family`, `font-weight`, `font-style` and `font`, as attributes, in `style` attributes and inherited from enclosing groups; a `<style>` rule that names a family counts too. Generic families (`serif`, `sans-serif`…) and text in `<title>` or `<desc>` are left out, and a family the SVG declares itself with `@font-face` is left alone. A run falls through its `font-family` list to the first family that has a face. Recolouring for single ink comes first, then the fonts.

The faces come from a **provider** with the contract of postext-pdf's `PdfFontProvider`, so one provider serves both: it is called with the family, weight and style, and the characters the SVG sets in that face, and answers with one file or several. A family served as unicode-range slices (Fontsource, Google Fonts) is answered with the slices those characters need, so an SVG with Latin labels carries the `latin` file only. The default provider reads the engine's font registry: `loadBundleFonts` registers a bundle's faces there, and a host registers its own with `registerFontBytes(family, weight, style, bytes, { unicodeRange })`, or `registerFontUrl(…)` for a file fetched the first time an SVG needs it. A family that nothing registered is looked for in the `@font-face` rules of the page's readable style sheets. A `FontFace` added to `document.fonts` from bytes keeps no bytes, so the engine cannot read it back: register those faces too.

```ts
import { registerFontBytes, registerSvgImage, renderPage } from 'postext';

registerFontBytes('IBM Plex Sans', 700, 'normal', plexBoldWoff2);
await registerSvgImage('chart.svg', svgText);   // recoloured, fonts inlined, decoded, registered
const canvas = renderPage(doc.pages[0], doc);
```

Where it happens:

- **Canvas.** `registerSvgImage(fileId, svgText, options)` recolours (`inkHex`), inlines (`fonts`, a provider; `inlineFonts: false` skips it), decodes and registers the picture as a vector source, and resolves to what became of each face. `registerBundleImages(bundle)` does the same for a bundle's SVGs, from the bundle's own faces first. `prepareSvgMarkup(svgText, options)` returns the prepared markup for a host that decodes on its own.
- **HTML.** `bundleImageUrl(bundle)` serves SVG markup with the bundle's faces inlined. `renderToHtml(doc, { inlineSvgFonts: true })` inlines into the SVG `data:` URIs `resourceImageUrl` returns, from the faces the registry holds in memory (or `inlineSvgFonts: { fonts, maxBytes, withhold, standIn }`). An object URL cannot be read synchronously, so a host that serves blob URLs inlines before it makes them.
- **EPUB.** `postext-epub` inlines from the book's `fonts`, then `svgFonts.provider`, before it writes an SVG (see [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub)).
- **PDF.** SVG text is set as real text in the embedded fonts. A `<style>` that holds only `@font-face` rules (faces an author embedded) no longer makes the figure fall back to a raster. When a figure does fall back (a filter, a gradient), its raster is made with the faces inlined from the PDF's `fontProvider`.

The lower-level functions are exported too: `svgFontRequests(svgText)` lists each run's families, weight, style and characters; `inlineSvgFonts(svgText, provider, options)` and `inlineSvgFontsSync(svgText, syncProvider, options)` return the markup; `inlineSvgFontsDetailed` adds a report of each face (`inlined`, `declared`, `unavailable`, `withheld`, `tooLarge`); a face embedded from a stand-in names that family as `standIn`.

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `maxBytes` | `number` | 2 MiB | Most font bytes embedded in one SVG (before base64, which adds a third). Faces that together exceed it are not embedded at all, and `svgFontsTooLarge` is reported. |
| `formats` | `('woff2' \| 'woff' \| 'ttf' \| 'otf')[]` | all four | The file formats to embed; files of other formats are skipped. |
| `withhold` | `(family) => boolean` | none | Families to leave out of a file that leaves the app (not redistributable). Their reference stays and the reader falls back; `onWithheld(family)` is told of each. |
| `standIn` | `(family) => string \| undefined` | none | The open family whose face is embedded under the name of a family `withhold` names (since postext 1.43): the provider is asked for the stand-in, and the picture keeps its reference and its widths. A family without one, or whose stand-in the provider cannot supply for some face the SVG asks for, is left out entirely. |
| `onWarning` | `(warning) => void` | none | Told of a family with no face (`svgFontUnavailable`) and of the size cap (`svgFontsTooLarge`). |

**Opting out.** `diagramStyle.inlineFonts: false` leaves every SVG as stored; `svg.inlineFonts: false` on a resource leaves that one byte for byte as it is, for an SVG that carries its own faces or must not change. A bundle writes the resource's opt-out as `"inlineFonts": false` in its `preset.json`.

**Licences.** Inlining puts font files inside pictures that can leave the app (an HTML export, an EPUB). It happens when a picture is shown or exported, never in the stored resource bytes, and `withhold` keeps out the families a licence does not let you hand on: the EPUB writer withholds the faces marked `redistributable: false`, and the Sandbox the custom families marked so. Since postext 1.43 a family `withhold` names can have a stand-in (`standIn`): the open face is embedded under its name, so the picture's text keeps the width it was laid out with.

## Score style

The `scoreStyle` property (`ScoreStyleConfig`) sets the look of every music score: the notation fences (```` ```abc ````, ```` ```musicxml ````, ```` ```mei ````, ```` ```humdrum ````) and the `score` resources. A score is engraved at the width of its column and broken into systems, and each system is placed as a block of its own, so a long score runs on over columns and pages. See [Music notation](Music-Notation) for the formats and the Markdown.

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
| `enabled` | `boolean` | `true` | Read notation fences as scores. Off, they are code listings. Documents stored before configuration version 20 whose text has such a fence are given `false`. |
| `staffSize` | `Dimension` | `{ value: 6, unit: 'mm' }` | Height of a five-line staff, from the bottom line to the top one (the rastral size). |
| `musicFont` | `'Bravura' \| 'Leland' \| 'Petaluma' \| 'Leipzig' \| 'Gootville'` | `'Bravura'` | The SMuFL font of the notes, clefs and signs. |
| `textFont` | `string` | the body text font | Font of the lyrics, tempo marks and directions. A word wider in this font than in the engraver's Times is set smaller to fit its room. |
| `spacing` | `number` | `1` | Horizontal spacing of the notes: above 1 spreads them, so a system holds fewer bars. |
| `barNumbers` | `'none' \| 'system' \| 'every'` | `'system'` | Bar numbers at the start of each system, on every bar, or none. |
| `systemGap` | `Dimension` | `{ value: 3, unit: 'mm' }` | Space between two systems of a score. |
| `marginTop` | `Dimension` | `{ value: 6, unit: 'pt' }` | Space above a score set in the text. |
| `marginBottom` | `Dimension` | `{ value: 6, unit: 'pt' }` | Space below a score set in the text. |
| `color` | `ColorValue` | the body text colour | Ink of the notation and its words. |
| `minSystemsAtBreak` | `number` | `1` | Fewest systems a score leaves at the foot of a column, or carries to the next one. A score with fewer than twice this number moves whole. |

Named score styles (`scoreStyles`, `NamedScoreStyleConfig[]`) take the same fields plus an `id` and an optional `name`; a fence picks one with `style="…"` and a score resource with `score.styleId`. A field a named style leaves unset comes from `scoreStyle`.

## Video style

The `videoStyle` property sets how [video resources](Document-Format-Videos#videos) are printed — the play mark and the QR code over the poster, and whether the poster links to the video — and what their players offer in the HTML viewer and in EPUB.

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
| `playMark` | `VideoPlayMarkConfig` | see below | The mark printed on the poster to say it plays. |
| `qr` | `VideoQrConfig` | see below | The QR code printed on the poster: it opens the video's YouTube or Vimeo page, or a file's production address. |
| `linkPoster` | `boolean` | `true` | Make the poster a link to the video: a link annotation over it in the PDF, and an `<a>` around it in HTML and EPUB wherever the poster is shown. |
| `html` | `'player'` · `'poster'` | `'player'` | What the HTML output sets for a video: its player, or the printed poster with its overlays. |
| `player` | `VideoPlayerOptions` | see below | The player options of every video; a video's own `video.player` is laid over them. |

### Play mark

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Print the mark. |
| `shape` | `'circle'` · `'rounded'` · `'triangle'` | `'circle'` | A disc with a triangle, a rounded rectangle with a triangle (1.45 times as wide as it is tall), or the triangle alone, outlined in the background colour. |
| `position` | `VideoOverlayPosition` | `'center'` | `'center'`, a corner (`'top-left'`, `'top-right'`, `'bottom-left'`, `'bottom-right'`) or the middle of a side (`'top'`, `'bottom'`, `'left'`, `'right'`). The positions are physical: the top right corner is the top right corner in a right-to-left book too. |
| `size` | `Dimension` | `12mm` | Height of the mark; never more than 40% of the poster's shorter side. |
| `inset` | `Dimension` | `4mm` | Distance from the poster's edges at a corner or a side. |
| `color` | `ColorValue` | white | The triangle. |
| `background` | `ColorValue` | Main Color | The disc or rectangle behind it; the triangle's outline when it stands alone. Palette-linked by default. |
| `backgroundOpacity` | `number` | `0.9` | Opacity of the background, 0–1. |

### QR code

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Print the code. A file without a production address gets none. |
| `position` | `VideoOverlayPosition` | `'bottom-right'` | As for the play mark. Give the two different positions. |
| `size` | `Dimension` | `18mm` | Side of the code with its quiet zone; never more than 45% of the poster's shorter side. Phone cameras read modules of a third of a millimetre and up: a 30-character address makes a 29-module code, so 18 mm with a quiet zone of 2 gives modules of 0.55 mm. |
| `inset` | `Dimension` | `3mm` | Distance from the poster's edges. |
| `errorCorrection` | `'L'` · `'M'` · `'Q'` · `'H'` | `'M'` | How much of the code may be damaged or covered and still read: about 7%, 15%, 25% or 30%. Raised automatically as long as the code keeps the same number of modules. |
| `quietZone` | `number` | `2` | Light modules around the code, on its plate (0–8). The plate stands out from the poster, so the four modules the standard asks for on open paper are not needed. |
| `color` | `ColorValue` | black | The dark modules. Keep them dark on a light plate: most readers do not read inverted codes. |
| `background` | `ColorValue` | white | The plate. |
| `radius` | `Dimension` | `1mm` | Corner radius of the plate. |

The code is encoded by the engine itself (`encodeQr(text, level)`: byte mode, UTF-8, versions 1 to 40, the mask with the lowest penalty) and drawn as vectors: the canvas fills one path of module runs, the PDF one `drawSvgPath`, and HTML one `<path>` with `shape-rendering="crispEdges"`, so it stays sharp at any print size.

### Player options

`VideoPlayerOptions`, in `videoStyle.player` and in each video's `video.player`. The HTML5 player of a file honours them all; the YouTube and Vimeo players honour what their embed parameters allow.

| Property | Default | Honoured by | Description |
| --- | --- | --- | --- |
| `controls` | `true` | YouTube, Vimeo, files | Show the player's controls. |
| `download` | `true` | files | Offer the browser's download button (`controlslist="nodownload"` when off). It hides the button; it does not protect the file. YouTube and Vimeo never offer a download. |
| `fullscreen` | `true` | YouTube, Vimeo, files | Offer full screen (`fs=0`, the iframe's `allowfullscreen`, `nofullscreen`). |
| `playbackRate` | `true` | Vimeo, files | Offer the speed menu (`speed=0`, `noplaybackrate`). |
| `pictureInPicture` | `true` | Vimeo, files | Offer picture in picture (`pip=0`, `disablepictureinpicture`). |
| `remotePlayback` | `true` | files | Offer casting to another screen (`disableremoteplayback`). |
| `autoplay` | `false` | YouTube, Vimeo, files | Start playing on its own, always muted, as browsers require. |
| `muted` | `false` | YouTube, Vimeo, files | Start with the sound off. |
| `loop` | `false` | YouTube, Vimeo, files | Play again from the start at the end. |
| `exclusive` | `true` | Folio, HTML viewer, EPUB (where scripts run); files | Starting this video pauses the others on show, so one plays at a time. `false` lets it play alongside the others: the silent looping clips of a page, several running at once. Since postext 1.18. |
| `preload` | `'metadata'` | files | How much the browser loads before play: `'none'`, `'metadata'` or `'auto'`. |
| `privacy` | `true` | YouTube, Vimeo | Privacy-enhanced embeds: YouTube from `youtube-nocookie.com`, Vimeo with `dnt=1`. |

An EPUB keeps only the attributes its schema knows: a file plays with `controls`, `autoplay`, `muted`, `loop`, `playsinline` and `preload`, plus the `data-pt-alongside` mark, and the reading system decides the rest.

A video that is not exclusive carries `data-pt-alongside` in the HTML output. `coordinateVideoPlayback(root)` keeps the players under `root` (the element that holds the output of `renderToHtml`) to the rule: starting an exclusive video pauses every other one playing, and starting one that plays alongside pauses only the exclusive ones. It returns a function that stops listening. `playsAlongside(el)` and `videosToPause(started, videos, alongside)` give the same rule to a host with players of its own. In [Folio](Document-Format-Videos#videos-on-folios-pages) a video that plays on its own and alongside the others (`autoplay` with `exclusive: false`) starts, muted, each time its page comes into view and stops when the page is turned away, several at once, and `loop` plays it again from the start. An EPUB page or chapter with videos to coordinate (two or more, one of them exclusive) links the same rule as a small script, `scripts/videos.js` (the `VIDEO_PLAYBACK_SCRIPT` export), and the package declares that document `scripted`. A reading system that runs scripts keeps the videos of that document to the rule, though not those of a facing page, which is another document; one that does not run scripts plays each video on its own terms, as the YouTube and Vimeo players always do.

The resolver and the stripper work like those of the other sections, alongside the `VideoStyleConfig` / `ResolvedVideoStyleConfig` types:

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
