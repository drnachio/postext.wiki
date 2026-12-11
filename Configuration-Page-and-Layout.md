# Configuration: page, numbering and layout

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-page-layout-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-page-layout-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-page-layout), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Page

The `page` object defines the physical sheet — its trim dimensions, margins, binding edge, baseline grid, print marks, and numbering — before any text is set on it.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `sizePreset` | `PageSizePreset` | `'17x24'` | Predefined trim size. Set to `'custom'` to supply explicit width and height. |
| `width` | `Dimension` | `17 cm` | Page width. Inherited from `sizePreset` when omitted; an explicit value always takes precedence (use `sizePreset: 'custom'` for bespoke formats). |
| `height` | `Dimension` | `24 cm` | Page height. Inherited from `sizePreset` when omitted; an explicit value always takes precedence. |
| `margins` | `PageMargins` | `2 cm` top and bottom, `1.5 cm` left and right | Space between the trimmed edge and the content area, configured independently for each side (`top`, `bottom`, `left`, `right`). Setting `mirror: true` enables facing-page margins: `left` becomes the inner (spine) margin and `right` becomes the outer (fore-edge) margin. Odd pages (starting at page 1) apply them as written while even pages swap left and right, shifting columns, float bands, headers, footers, and opener bands across the spread. Defaults to `mirror: false`. See below. |
| `backgroundColor` | `ColorValue` | `transparent` | Page background colour. |
| `dpi` | `number` | `300` | Layout pixel density (pixels per inch) used to convert physical units (cm, mm, in, pt) into layout pixels. A bitmap without its own resolution maps one image pixel to one layout pixel, printing at this ppi — keep `300` for print, or specify image resolution via `Resource.bitmap.resolution` or `layout.bitmapResolution` (see [Document format › Bitmap size](Document-Format-Resources#bitmap-size)). [Preflight](Programmatic-Usage-PDF#preflight) checks every image's effective resolution. |
| `cutLines` | `CutLinesConfig` | disabled | Draws print crop marks at the trim corners and expands the sheet to include a bleed area. See below. |
| `baselineGrid` | `BaselineGridConfig` | disabled | Overlays the baseline grid on rendered pages to inspect vertical rhythm. The engine snaps to the grid whether or not the lines are visible; set `pdfGeneration.baselineGrid: false` to hide them in PDF output. See below. |
| `pageNumbering` | `PageNumberingConfig` | `format: 'decimal'`, `startAt: 1` | Default numbering format and starting page number. See [Numbering](#numbering). |
| `binding` | `'auto' \| 'left' \| 'right'` | `'auto'` | Edge along which the book is bound. `'auto'` resolves to `'right'` when `layout.writingMode` is `'vertical-rl'`, when the document runs right to left ([`direction`](Configuration-Hyphenation-and-Language#text-direction)), or when its [`comics`](Configuration-Comics#comics) section reads right to left (manga, or Japanese and Traditional Chinese comic editions); otherwise it resolves to `'left'`. Right-bound books open on a left page and mirror margins accordingly. Applies book-wide and cannot be overridden by a heading style's `layout`. See [Binding](#binding). |

### Mirrored margins

Bound books are experienced as two-page spreads, where the spine (gutter) margin normally needs different proportions from the outer fore-edge. Setting `margins.mirror: true` turns the four side values into facing-page margins:

```json
{
  "page": {
    "margins": {
      "top": { "value": 2, "unit": "cm" },
      "bottom": { "value": 2.5, "unit": "cm" },
      "left": { "value": 2.2, "unit": "cm" },
      "right": { "value": 1.4, "unit": "cm" },
      "mirror": true
    }
  }
}
```

Here, every odd page gets 2.2 cm on the left (the spine) and 1.4 cm on the right (the fore-edge); every even page swaps them to 1.4 cm on the left and 2.2 cm on the right. Because every laid-out `VDTPage` carries its own computed `contentArea`, everything anchored to it — columns, full-width float bands, header and footer containers, and `span: 'page'` opener bands — shifts across the spread automatically. Design elements anchored to `'page'` or `'bleed'` stay put because they measure from the physical sheet rather than the margins.

### Binding

"Vertically set Chinese documents are bound on the right-hand side, and horizontally set documents are bound on the left-hand side" ([clreq §7.1.1.1](https://www.w3.org/TR/clreq/#x7-1-1-1-basic-elements-of-page-formatting)). Setting `page.binding: 'right'` adapts the entire book geometry for right-edge binding:

- **Recto and verso.** Page 1 remains odd and remains the recto, so `breakBefore.parity`, `:::pagebreak{parity}`, parity-filtered design elements, and page counts keep their exact meaning. What flips is which side of the spread the recto occupies: in a right-bound book it sits on the left, so a chapter opening on a new recto starts on a left-hand page ([clreq §7.1.3.3](https://www.w3.org/TR/clreq/#x7-1-3-3-how-to-handle-headings-with-new-recto-and-page-break)).
- **Mirrored geometry.** With `margins.mirror`, `left` still represents the inner (spine) margin, except now odd pages swap instead of even ones: page 1 places its inner margin on the right, and page 2 places it on the left. Side columns (`oneAndHalf`) positioned at `'outer'` or `'inner'`, spine-facing rotated floats, part-page margins, and box corner icons at `'outer'` / `'inner'` all follow this same rule.
- **Viewer behaviour.** The engine records `VDTDocument.binding: 'right'` on the laid-out document so host viewers never have to inspect the raw configuration. The Sandbox displays spreads as `[3 | 2]` with page 1 standing alone to the left of the spine, the HTML viewer flows pages right to left (opening at the right edge, with the left arrow advancing forward), and `renderToHtml` in `multi` mode arranges the row right to left.
- **PDF viewer hints.** Exported PDFs include `/ViewerPreferences << /Direction /R2L >>` and `/PageLayout /TwoPageRight` (page 1 solo, followed by spreads), whether tagged or untagged. Acrobat and Foxit honour both; Chrome's built-in PDF viewer ignores them.

Running heads and folios do not flip automatically: a template that places page numbers at the outer corners needs its odd and even elements positioned explicitly for right-edge binding using `parity`.

Right-to-left scripts (Arabic, Persian, Hebrew, and others) are also right-bound: `'auto'` selects `'right'` whenever [`direction`](Configuration-Hyphenation-and-Language#text-direction) resolves to `'rtl'`. In addition to right binding, RTL books mirror their text flow — column 1 is on the right, and indents, list markers, floats, and notes align to the right — while header and footer slots remain physical. See [Arabic layout](Arabic-Layout#page-order-and-right-binding).

Right-to-left comics bind on the right as well: `'auto'` resolves to `'right'` whenever the configuration includes a `comics` section whose reading direction resolves to `'rtl'` (manga with `comics.artDirection: 'rtl'`, or Japanese and Traditional Chinese editions of Western comics). That section governs the entire book rather than individual `:::page` blocks. See [Comics](Comics#reading-direction).

### Page size presets

| Preset | Width | Height | Common use |
| --- | --- | --- | --- |
| `'11x17'` | 11 cm | 17 cm | Pocket books |
| `'12x19'` | 12 cm | 19 cm | Standard paperback |
| `'17x24'` | 17 cm | 24 cm | Technical books, textbooks |
| `'21x28'` | 21 cm | 28 cm | Magazines, reports (near A4) |
| `'broadsheet'` | 375 mm | 597 mm | Broadsheet newspapers |
| `'berliner'` | 315 mm | 470 mm | Berliner newspapers |
| `'tabloid'` | 280 mm | 430 mm | Tabloid newspapers |
| `'compact'` | 297 mm | 420 mm | Compact newspapers (a broadsheet folded in half) |
| `'70x90/32'` | 107 mm | 165 mm | Pocket books (sheet 70 × 90 cm, 32 leaves) |
| `'84x108/32'` | 130 mm | 200 mm | Novels |
| `'60x90/16'` | 145 mm | 215 mm | Textbooks, essays |
| `'70x108/16'` | 170 mm | 260 mm | Reference books |
| `'84x108/16'` | 205 mm | 260 mm | Illustrated books, magazines |
| `'60x84/8'` | 205 mm | 290 mm | Albums, magazines |

> **Figure: Page size presets**
> The four built-in page size presets drawn to scale: pocket 11×17, paperback 12×19, textbook 17×24 and near-A4 21×28 cm.
>
> *The presets drawn to scale.*

The six traditional Russian sheet formats (since postext 1.100) match the trimmed page sizes of GOST 5773. Neither those formats nor the four newspaper presets (new in postext 1.18) appear in the scale diagram — a broadsheet alone covers nearly four times the area of a 21 × 28 cm page. Newspaper presets pair naturally with the [`'multiple'` layout](#layout-types), typically six columns on a broadsheet and five on a tabloid.

### Baseline grid

A baseline grid anchors the vertical rhythm of a book: horizontal lines spaced one body line-height apart, measured down from the top of the content area. Postext snaps text to this grid automatically whether or not the lines are drawn — headings, list ends, boxes, figures, and display equations return subsequent body text to the grid (unless their own `snapToGrid` option is disabled), keeping baselines locked across neighbouring columns.

Setting `enabled: true` simply paints those guide lines on the canvas, PDF, and Sandbox previews so you can verify alignment; toggling it never moves a single glyph. The grid draws only across the vertical span occupied by actual text — from the first line to the last — leaving float bands, blank parity pages, and empty tail space clean.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `false` | Draws visible grid lines on the canvas and in PDF output. Purely visual; layout behaviour does not change. |
| `color` | `ColorValue` | `#cccccc` | Grid line colour. |
| `lineWidth` | `Dimension` | `0.5 pt` | Grid line thickness. |

Each block style controls whether its own top edge snaps onto the grid via `snapTopToGrid` (off by default). It is available on `headings` (globally, per level, or per heading style), `bodyText`, `paragraphStyles[]`, `calloutStyles[]`, lists, `math`, and `resourceTypes[]`. When enabled, the space above the block rounds up to the next grid line regardless of where the preceding block ended. The very top of a column always begins on the grid.

```ts
page: {
  baselineGrid: { enabled: true, color: { hex: '#e0e0e0', model: 'hex' } }
}
```

### Cut lines

When preparing a publication for commercial print, `cutLines` expands the physical sheet to include a bleed allowance and draws hairline crop marks at all four trim corners. Exported PDFs also embed exact `TrimBox` and `BleedBox` geometry on every page (a [PDF/X](Configuration-Fonts-Colors-and-Viewers#pdfx-1a-and-pdfx-4) export always includes both boxes even with `cutLines` off). In the Sandbox, these controls live under **Export › Print preparation**.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `false` | Expands the sheet with bleed and draws corner crop marks. |
| `bleed` | `Dimension` | `3 mm` | Bleed allowance extending beyond the trimmed page edge. |
| `markLength` | `Dimension` | `5 mm` | Length of each crop mark stroke. |
| `markOffset` | `Dimension` | `3 mm` | Distance between the trim edge and the inner end of each crop mark. Marks never intrude into the bleed: if `bleed` is wider than `markOffset`, marks start at the bleed edge instead. |
| `markWidth` | `Dimension` | `0.25 pt` | Stroke weight of the crop marks. |
| `color` | `ColorValue` | `#000000` | Crop mark colour in the screen canvas preview. Exported PDFs always paint marks in registration colour (see below). |
| `foldMarks` | `Dimension[]` | none | Fold or score positions along a cover sheet, measured from the left trim edge. Draws short vertical marks above and below the sheet outside the bleed in the same style as crop marks. Set automatically by `coverPage`. |

Enabling cut lines enlarges the sheet by `bleed + markOffset + markLength` on all four sides, centring the trimmed page inside. Each trim corner receives two perpendicular marks of length `markLength`, aligned with the meeting edges and starting at `max(markOffset, bleed)` outside the trim so no mark ever touches live bleed artwork. With the defaults (3 mm bleed, 3 mm offset, 5 mm mark length), marks extend from 3 mm to 8 mm outside the trim, framed by a 3 mm clear margin around the outer sheet edge. Programmatically, `cropMarkSegments(page, doc.config.page, doc.trimOffset)` returns the eight mark segments in page pixels — the exact coordinates used by the canvas and PDF renderers. The optional third argument supplies the trim offset inside the sheet (matching the PDF `TrimBox`); omitted, it is derived from `cutLines`.

Nothing except the marks prints outside the bleed. All page artwork — including design elements anchored to `'page'` or `'bleed'` — is clipped to the bleed box across canvas, PDF, and HTML outputs, matching standard DTP prepress exports: an element extending past the bleed stops cleanly at the bleed edge rather than colliding with the crop marks. (Up to postext 1.4, such elements painted across the marks all the way to the sheet edge.)

In PDF output (`postext-pdf`), each page's `MediaBox` equals the full expanded sheet, while `TrimBox` marks the finished page and `BleedBox` marks trim plus bleed for imposition and preflight tools. Crop marks are painted in registration colour (the `/All` separation) so they appear on every ink plate regardless of the PDF colour space (RGB, grayscale, or CMYK) — avoiding the trap of plain black printing on only the K plate or as unintended rich black. The `color` property affects the canvas preview only.

### Numbering

`page.pageNumbering` sets the document-wide numbering format and starting value. To switch formats or restart the counter mid-book — for instance, lowercase Roman numerals for front matter switching to decimal `1` at Chapter 1 — insert a `:::numbering` directive in the Markdown (see **Document format → Directives**).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `format` | `'decimal' \| 'lower-roman' \| 'upper-roman' \| 'lower-alpha' \| 'upper-alpha'`, or an East Asian style | `'decimal'` | Numbering system used for page labels. East Asian, Arabic, and Cyrillic styles (such as `'trad-chinese-informal'` for 一, 二, 三) are listed under [Numbering format spellings](#numbering-format-spellings). |
| `startAt` | `number` | `1` | Starting numeric value assigned to the first page regardless of format: `format: 'lower-roman', startAt: 1` produces `i, ii, iii, …`; `format: 'decimal', startAt: 17` produces `17, 18, 19, …`. |

Each laid-out `VDTPage` stores its resolved `pageLabel`, which populates the `{pageNumber}` placeholder in headers and footers. Exported PDFs emit a `/PageLabels` number tree so Preview and Acrobat display matching page indicators and honour "Go to page" jumps. Numbering styles that the PDF specification lacks native codes for (Chinese numerals, circled digits, fullwidth digits) are written out explicitly per page so PDF viewers still show 一, 二, 三.

#### Numbering format spellings

Three configuration areas accept numbering formats, each with its own historical naming convention: page labels (`page.pageNumbering.format` and `:::numbering{format=…}`) use `lower-roman`, ordered lists (`orderedLists.numberFormat`) use `arabic` for decimal, and resource types (`counterFormat`) use `roman-lower`. All three accept every spelling in the table below, so a format copied from one setting works cleanly in the others. Named styles are case-insensitive; single-character shorthands are case-sensitive (`i` and `I` differ).

| Format | Prints | Accepted spellings |
| --- | --- | --- |
| Decimal | `1, 2, 3` | `decimal`, `arabic`, `1` |
| Lower roman | `i, ii, iii` | `lower-roman`, `roman-lower`, `i` |
| Upper roman | `I, II, III` | `upper-roman`, `roman-upper`, `I` |
| Lower alpha | `a, b, c` | `lower-alpha`, `alpha-lower`, `lower-latin`, `a` |
| Upper alpha | `A, B, C` | `upper-alpha`, `alpha-upper`, `upper-latin`, `A` |
| Chinese numerals, Simplified | 一, 十二, 一百零一 | `simp-chinese-informal`, `一` in a Simplified document |
| Chinese numerals, Traditional | 一, 十二, 一萬 | `trad-chinese-informal`, `cjk-ideographic`, `一` in a Traditional document |
| Chinese financial numerals, Simplified | 壹, 壹拾贰, 壹佰贰拾 | `simp-chinese-formal`, `壹` in a Simplified document |
| Chinese financial numerals, Traditional | 壹, 壹拾貳, 壹佰貳拾 | `trad-chinese-formal`, `壹` in a Traditional document |
| Chinese digits | 一二〇, 二〇二六 | `cjk-decimal`, `〇` |
| Heavenly stems | 甲, 乙, 丙 … 癸 | `cjk-heavenly-stem`, `甲` |
| Earthly branches | 子, 丑, 寅 … 亥 | `cjk-earthly-branch`, `子` |
| Japanese numerals | 一, 十二, 百一, 一万一 | `japanese-informal`, `一` in a Japanese document |
| Japanese formal numerals | 壱, 壱拾弐, 壱百 | `japanese-formal`, `壱` |
| Hiragana, gojūon order | あ, い, う … ん, ああ | `hiragana`, `あ` |
| Katakana, gojūon order | ア, イ, ウ … ン, アア | `katakana`, `ア` |
| Hiragana, iroha order | い, ろ, は … す, いい | `hiragana-iroha`, `い` |
| Katakana, iroha order | イ, ロ, ハ … ス, イイ | `katakana-iroha`, `イ` |
| Circled | ①, ②, ③ … ㊿ | `circled-decimal`, `①` |
| Fullwidth digits | １, ２, ３ | `fullwidth-decimal`, `１` |
| Arabic-Indic digits | ١, ٢, ٣ … ١٠ | `arabic-indic`, `١` |
| Persian digits | ۱, ۲, ۳ … ۱۰ | `persian`, `urdu`, `۱` |
| Arabic letters, abjad order | أ, ب, ج, د, هـ … غ, أأ | `abjad`, `أبجد` |
| Arabic letters, alphabetical order | أ, ب, ت, ث … ي, أأ | `hijai`, `arabic-alpha`, `arabic-alphabetic`, `أبتث` |
| Abjad numerals | ا, ب … يا (11), غتمو (1446) | `arabic-abjad` |
| Abjad numerals, Maghrebi values | ص (60), ض (90), ش (1000) | `arabic-abjad-maghrebi`, `maghrebi-abjad` |
| Cyrillic letters | а, б, в… я, аа | `lower-russian`, `lower-ukrainian`, `lower-belorussian`, `lower-bulgarian`, `lower-serbian`, `lower-macedonian`; `а`, that of the document's language |
| Cyrillic capitals | А, Б, В… Я, АА | `upper-russian`, `upper-ukrainian`, `upper-belorussian`, `upper-bulgarian`, `upper-serbian`, `upper-macedonian`; `А` |

**Chinese styles** follow [CSS Counter Styles](https://www.w3.org/TR/css-counter-styles-3/#limited-chinese) naming across all three settings. Informal Chinese numerals omit the leading 一 for 10–19 (十二, but 一百一十), collapse internal runs of zeros to a single 零 (一百零一, 一千零五十), and use 万 / 萬 for 10⁴ and 亿 / 億 for 10⁸ (一万零一十). Only `cjk-decimal` uses 〇 digit by digit, matching the year format in GB/T 15835—2011 (二〇二六). Heavenly stems stop at 10, earthly branches at 12, and circled digits at 50, falling back to decimal digits past their range. The shorthands `一` and `壹` follow the document's `locale`: Traditional for `zh-Hant`, `zh-TW`, and `zh-HK`; Simplified otherwise. (Older editions occasionally wrote 101 as 一百一 without 零; Postext does not emit that form.)

**Japanese styles** (since postext 1.16) also adopt CSS Counter Styles names. `japanese-informal` writes 十 without a leading 一 and omits 零 for empty places (百一, 千十); `japanese-formal` uses the formal *daiji* numerals 壱 弐 参 拾 百 阡, keeping 壱 before every unit (壱拾, 壱百). Where the CSS specification stops at 9,999, Postext extends both series in four-digit groups using 万 億 兆 (formal 萬 億 兆), keeping 一 before a unit within each group (一万一 for 10,001; 一億一万 for 100,010,000). In a Japanese document (`ja`, `ja-JP`, etc.), `一` resolves to `japanese-informal`, so `第{1:一}章` prints 第百一章 in Japanese and 第一百零一章 in Chinese; `壹` remains Chinese formal numerals. The kana series match the CSS lists — 48 characters in gojūon order (including ゐ and ゑ) and 47 in iroha order — doubling past the end (ああ, いい) and falling back to `0` for zero. Positional kanji digits for years and folios (二〇二六) use `cjk-decimal`.

**Arabic styles** keep CSS names where defined (`arabic-indic`, `persian`; `urdu` and `maghrebi-abjad` from the W3C *Ready-made Counter Styles* map to `persian` and `arabic-abjad-maghrebi`), while `arabic` retains its historical meaning of European digits. `arabic-abjad` formats additive Classical Arabic and manuscript foliation numerals highest-value first: 11 is يا, 1446 is غتمو, and multiples of a thousand precede غ (2000 بغ, 1002 غب), falling back to digits past 999,999. Because the W3C note uses `arabic-abjad` for a 28-letter list where 11 is ك, Postext names that 28-letter abjad list series `abjad` (أ، ب، ج، د، هـ) and the alphabetical order `hijai` (أ، ب، ت، ث). Both write the first letter with a hamza (أ) and a standalone heh with a tatweel (هـ) to prevent confusion with the digits ١ and ٥, doubling past 28 like `lower-alpha` (أأ, أب). Maghrebi values follow the traditional mnemonic صعفض قرست ثخذ ظغش (ص = 60, ض = 90; note that the W3C draft swaps ص and ض). Because a bare أ cannot distinguish the two letter orders, their shorthand tokens use the first four letters: `{1:أبجد}` and `{1:أبتث}`. To configure the digits used across the whole document, see [`numerals`](Configuration-Hyphenation-and-Language#document-digits).

**Cyrillic styles** (since postext 1.100) follow the W3C *Ready-made Counter Styles*, omitting the letters each language excludes from lists (Russian drops ё, й, ъ, ы, ь). The single-letter tokens `а` and `А` are Cyrillic characters, distinct from Latin `a` and `A`.

**TypeScript and normalization.** Cross-setting aliases are intended for untyped JSON presets and plain JavaScript. TypeScript's `PostextConfig` accepts only each property's canonical spelling (the form the Sandbox writes and `doc.config` resolves to, including the East Asian names), so using an alias in TypeScript requires a cast.

```js
// JavaScript or a JSON preset (in TypeScript, each setting's own spelling)
orderedLists: { numberFormat: 'decimal' },          // same as 'arabic'
page: { pageNumbering: { format: 'roman-lower' } }, // same as 'lower-roman'
resourceTypes: [{ id: 'plate', counterFormat: 'upper-roman', … }], // same as 'roman-upper'
```

During resolution (`doc.config`), list and page formats normalize to their canonical spelling (`'decimal'` → `'arabic'` in `orderedLists`; `'roman-lower'` → `'lower-roman'` in `page.pageNumbering`), and `stripConfigDefaults` omits any alias that resolves to the default. The Sandbox UI always displays each setting's canonical name. Unrecognized values (`roman`, `01`, or a typo) fall back safely to decimal rather than printing `undefined` and raise a [configuration warning](Configuration-Fonts-Colors-and-Viewers#configuration-warnings). Heading numbering templates accept all of these names after the colon (`{1:roman-upper}` equals `{1:I}`), alongside zero-padded forms like `{1:01}`.

## Layout

The `layout` object governs how the content area is subdivided into columns, how figures and callouts behave within those columns, and whether text runs horizontally or vertically.

> **Figure: Columns, gutter, and margin**
> A page divided into three columns: each column is the content area for text, gutters are the vertical gaps between columns, and the margin is the blank edge between the page boundary and the first column.
>
> *Columns hold text. Gutters separate them. Margins frame the content.*

> **Figure: Margin system**
> A page with independent top, right, bottom, and left margins surrounding the content area.
>
> *Each side of the page can have its own margin.*

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `layoutType` | `'single' \| 'double' \| 'oneAndHalf' \| 'multiple'` | `'double'` | Column arrangement. See [Layout types](#layout-types) below. |
| `columnCount` | `number` | `3` | Number of equal columns for a `'multiple'` layout — an integer from 3 to 8. Non-integer or out-of-range values are clamped and reported as a warning (see [Layout types](#layout-types)). A heading style using `'multiple'` inherits the document count unless it specifies its own. Since postext 1.18. |
| `gutterWidth` | `Dimension` | `0.75 cm` | Horizontal space separating columns. Applies to multi-column layouts only. |
| `sideColumnPercent` | `number` | `33` | Width of the side column in a `'oneAndHalf'` layout, expressed as a percentage of the content width. Any value that leaves both columns usable width is honoured as written; extreme values are clamped and reported (see [Layout types](#layout-types)). |
| `sideColumnRole` | `'text' \| 'floats'` | `'text'` | Role of the side column in a `'oneAndHalf'` layout: either regular body text flowing after the main column (`'text'`), or a dedicated margin channel reserved exclusively for resources and callouts with `span: 'side'` (`'floats'`). With `'text'`, a paragraph crossing from one column into the other re-breaks to fit the new column's width (up to postext 1.4, it retained the starting column's measure and clipped). |
| `sideColumnSide` | `'right' \| 'left' \| 'outer' \| 'inner'` | `'right'` | Which edge of the content area holds the side column in a `'oneAndHalf'` layout. With mirrored margins, `'outer'` and `'inner'` follow page parity (right on recto, left on verso). |
| `columnRule` | `ColumnRuleConfig` | disabled | Optional hairline rule drawn down the centre of each gutter. See [Column rule](#column-rule) below. |
| `fitFiguresToPage` | `boolean` | `false` | Automatically scales down any figure (bitmap or SVG) whose image, caption, and note exceed the content-area height (images with a `Resource.safeArea` crop at full width first, scaling only if still too tall). Also shrinks an inline figure that narrowly misses the remaining column height — down to half its width while keeping the caption at full column measure — so it stays with its surrounding text. Shrunk images align per `placement.align`. Enabled by default in the HTML viewer (where pages match viewport height); off for print layouts sized around their figures. |
| `bitmapResolution` | `'document' \| 'file' \| number` | `'document'` | Determines the natural print size of bitmaps that omit `bitmap.resolution`. `'document'` interprets pixels at `page.dpi`; an explicit number sets a fixed ppi for all such images (at `300`, a 2400 px bitmap prints 203.2 mm wide regardless of `page.dpi`); `'file'` reads the image's embedded resolution (`bitmap.fileResolution`), treating 72 and 96 ppi as unset and falling back to `page.dpi`. Column width still caps images, and smaller bitmaps are never upscaled. See [Document format › Bitmap size](Document-Format-Resources#bitmap-size). Since postext 1.24. |
| `floatShrink` | `FloatShrinkConfig` | `mode: 'never'` | Document-wide default for a floated image's `placement.shrink` (`mode`: `'never'`, `'page'`, or `'slot'`) and `placement.minScale` (`minScale`, defaulting to 0.7): scales the image proportionally to fit its actual available slot rather than deferring it (see [Document format › Placement](Document-Format-Resources#placement)). Overridden by a resource type's `defaultPlacement` and then by the resource's own placement. Unlike `fitFiguresToPage` (which caps against the full content area), `floatShrink` measures the real band left beneath an opener, beside other floats, or above footnotes. Since postext 1.24. |
| `wrap` | `TextWrapConfig` | `minTextWidth: 12em`, `minLinesBeside: 2`, `defaultWidth: 0.45` | Controls text running alongside a narrow figure or box (`placement.wrap` or a box's `wrap`): `gap` sets the clearance between item and text (one body line by default); `minTextWidth` sets the narrowest permissible text measure as a length or column fraction (narrower gaps force the item to take the full band and emit a `textWrap` warning); `minLinesBeside` sets the fewest lines worth wrapping beside it; and `defaultWidth` sets the column fraction used when the item omits `width`. See [Document format › Text wrap](Document-Format-Resources#text-wrap). Since postext 1.24. |
| `floatsAtCitingPage` | `boolean` | `false` | Document-wide default for `placement.citingPage`. When enabled, a `'top'` or `'auto'` float may claim the head of the page (for page-span floats) or column (for column floats) containing its first citation rather than waiting for the next free slot, pushing the text above the citation down underneath it (see [Document format › Placement](Document-Format-Resources#placement)). Overridden by the resource type's `defaultPlacement` and the resource's own placement. Since postext 1.25. |
| `maxTopFraction` | `number` | `0.7` | Maximum fraction of a column's height (0 to 1) that top floats may occupy on the citing page or column — counting floats already placed there — so room always remains for body text (analogous to LaTeX's `\topfraction`). Floats exceeding this cap move to their usual next slot. Since postext 1.25. |
| `hugClosingFloats` | `boolean` | `true` | On the final page of a chapter or document, pulls page-wide figures and tables sitting below the last band of text up to one float gap beneath it, preserving their order so no awkward white chasm sits between the final paragraph and trailing floats. Set to `false` to keep `position: 'bottom'` floats anchored to the page foot on closing pages just as on every other page (useful for datasheets with a fixed bottom silhouette). Ignored on pages with a side column. |
| `footFloatRow` | `boolean` | `false` | Arranges bottom floats across multi-column pages in a shared horizontal row (a compositor's foot band): when a column already holds a bottom float, the next cited figure or table claims the foot of the next empty column instead of stacking vertically, aligning the first line of its caption with its neighbour's. Pictures with a safe area crop within it to match their neighbour's height (each crop is reported in Checks). A float in a row stays anchored; any later bottom float in that column stacks above it. On pages with three or more columns, the row continues across subsequent empty columns. In the Sandbox: *Floats at the foot in a row* under Layout. |
| `alignFloatsAcrossColumns` | `boolean` | `false` | Aligns single-column figures sharing the top or bottom band of a multi-column page: bottom floats align their first caption lines (leaving any slack below the shorter caption), while top floats align their image bottoms (leaving slack above the shorter image). A figure filling a column from the top with no text beneath it aligns its caption with neighbouring foot captions. Applies only to upright, unsplit, single-column figures — multi-column, rotated, side-captioned, split-table, and manually pinned (`placement.pin`) figures stay put. Offsets are recalculated after the final pass so a figure that moved pages retains no phantom padding, adding at most two passes at the start and two at the end. Pairs naturally with `footFloatRow`. In the Sandbox: *Line up figures across columns* under Layout. |
| `pullFloatsToCitation` | `boolean` | `false` | Not recommended. Attempts to force a float that missed its citing page by four body lines or fewer (at its best slot width) back onto that page. Runs in two guarded stages, keeping a change only if the float lands on its citing page without adding pages, delaying other floats, breaking column balance, or displacing a `floatsAtCitingPage` head float: first, paragraphs above the citation are tightened by just enough lines via narrower word spacing (never letter-spacing); second, if the float still misses and has a [safe area](Document-Format-Resources#safe-area), it is cropped within that safe area and emits a `floatCropped` warning. Subsequent passes (including column balancing) preserve pulled floats. Because this overrides rule-based placement by tightening prose and cropping artwork, prefer `floatsAtCitingPage` / [`placement.citingPage`](Document-Format-Resources#placement) and `placement.shrink: 'slot'` instead. In the Sandbox: *Pull figures to their citation's page* under Layout. |
| `inlineResourceGap` | `'around' \| 'above'` | `'around'` | Controls where an inline resource (`placement.position: 'here'` embedded via `::resource`) inserts a one-line float gap. `'around'` adds the gap both above and below, returning subsequent text to the baseline grid underneath; adjacent headings, lists, boxes, or inline resources collapse their own top spacing against it (the larger spacing wins). `'above'` adds space above only, letting following text resume on the very next grid line — anywhere from zero to one full line below — matching postext 1.4. Legacy bundles saved before 1.5 whose chapters embed a resource automatically read as `'above'` so pages do not reflow (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)); programmatic 1.4 configs can set `'above'` directly or call `pinLegacyInlineGap` from `postext/bundle`. |
| `inlineResourceGapInBoxes` | `boolean` | `true` | Whether an inline resource inside a callout box (`:::callout`) applies the `inlineResourceGap` spacing (measured in one line of the box's text): above the resource, and below it as well when `'around'` is set (collapsing against the next block's top space). At the very top or bottom of a box — or of a split-box fragment — the box padding supplies separation so no extra gap is added. `false` sets inline resources flush against surrounding box text, matching postext 1.4. Legacy bundles with boxed resources read as `false` (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)); in code, use `pinLegacyBoxResourceGap` from `postext/bundle`. |
| `inlineCaptionSide` | `boolean` | `true` | Allows inline resources (`position: 'here'`) to honour `placement.captionSide` just like column floats. In a `'oneAndHalf'` layout with `sideColumnRole: 'floats'`, the caption and note move into the side column level with the top of the figure whenever that space is free, reducing the main-column height to the figure alone; if the side channel is occupied (or absent), the caption stays underneath. `false` restricts side captions to column floats, matching postext 1.27 and earlier. Since postext 1.28. Legacy `'oneAndHalf'` configs with embedded resources read as `false`; in code, use `pinLegacyInlineCaptionSide` from `postext/bundle`. |
| `boxChildSplitMinLines` | `number` | `2` | Minimum number of lines (integer ≥ 1) of a paragraph or list item that must remain on each side when a callout box splits across columns or pages (`splitMinLines` under [Callout styles](Configuration-Callout-Boxes#callout-styles) still enforces the minimum total box lines on each side). At the default `2`, a split never orphans a single line of a paragraph or list item at the column foot or head; a box style with a lower `splitMinLines` takes precedence. Setting `1` restores postext 1.4 behaviour. Legacy configs containing `:::callout` read as `1` (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)); in code, use `pinLegacyBoxChildCut` from `postext/bundle`. |
| `flowColumns` | `boolean` | `true` | Enables `:::columns` blocks directly in body text — setting their contents in sub-columns of the current column (or across the whole page with `span="page"`) — and allows column groups inside text or boxes to split cleanly across column and page breaks (see [Document format › `:::columns`](Document-Format-Directives#columns)). `false` ignores `:::columns` outside boxes and keeps groups unsplit, matching postext 1.24. Legacy configs containing `:::columns` read as `false`; in code, use `pinLegacyFlowColumns` from `postext/bundle`. Styled sections inherit the document value. Since postext 1.25. |
| `floatsUnderOpener` | `boolean` | `true` | Below a page-wide opener (`span: 'page'`) spanning two or more columns, opens the head of the first column immediately under the opener band as a valid slot for a `'top'` or `'auto'` float, level with the other column heads. A floated box or embedded resource immediately after the opener lands there (and can span multiple columns with `columns`), with body text starting beneath it; floats cited later in running text still follow their citation. `false` disables that slot so floats start from the second column onward, matching postext 1.24. Legacy configs with page-wide headings read as `false`; in code, use `pinLegacyOpenerHeadFloats` from `postext/bundle`. Styled sections inherit the document value. Since postext 1.25. |
| `openerFloats` | `'allow' \| 'warn' \| 'avoid'` | `'allow'` | Controls whether floating elements may land on opener pages — pages opened by a part, by a heading with its own page break (`breakBefore` or a page-opening `span: 'page'` heading), or on page 1 when the document starts with a heading. Applies to floating figures, tables, comic strips, and top/bottom floated `:::callout` boxes (whether column-, page-, or side-spanning), but not inline (`'here'`) resources, `'fixed'` boxes, or `span: 'side'` boxes. `'allow'` treats opener pages normally; `'warn'` lays them out identically while emitting an `openerFloat` warning (see [Warnings in the document](Programmatic-Usage#warnings-in-the-document)); `'avoid'` defers floats to the next free slot after the opener page so the opening spread stays clean. Styled sections inherit the document value. Since postext 1.28. |
| `writingMode` | `'horizontal-tb' \| 'vertical-rl'` | `'horizontal-tb'` | Line progression direction. `'vertical-rl'` sets Chinese and Japanese prose vertically: characters run top to bottom, and successive columns progress right to left. A heading style's `layout` inherits the book's writing mode unless it specifies its own, making it easy to follow a vertical book with a horizontal appendix. See [Vertical writing](#vertical-writing). |

### Vertical writing

When `writingMode: 'vertical-rl'` is enabled, Postext treats the page as a horizontal layout rotated 90° clockwise. Text flows inside a coordinate frame whose width equals the sheet's height, where each "line" becomes a vertical column read from right to left. Because the entire composition engine — Knuth–Plass line breaking, justification, floats, footnotes, and keep-together constraints — runs natively inside that frame, every page-level feature maps cleanly onto the vertical sheet:

- **Tiers (栏).** Layout columns become horizontal tiers stacked top to bottom and filled from the upper right. `layoutType: 'double'` produces two stacked tiers separated by `gutterWidth`, with any `columnRule` drawn horizontally between them. Following [clreq §7.1.3.4](https://www.w3.org/TR/clreq/#x7-1-3-4-handling-of-spaces-just-before-the-new-recto-page-breaks-and-new-edges), tiers are not balanced at chapter ends unless `headings.balancing.enabled` is explicitly turned on.
- **Flow edges.** The "top" of the flow is the sheet's **right** edge where reading begins: top floats sit on the right, bottom floats on the left, page-span openers form a vertical band down the right edge, and footnotes gather at the left end of each tier. Design elements anchored to the top of the page (heading designs, fixed boxes) anchor to the right edge. For `sideColumnSide`, `'left'` maps to the top tier and `'right'` to the bottom tier, while `'outer'` and `'inner'` map to `'right'` and `'left'`.
- **Margins and page furniture.** Flow margins rotate with the frame (the sheet's right margin is the flow's top; the sheet's top margin is the flow's left), while `page.margins` keeps its physical sheet names. Running heads, folios, crop marks, and page backgrounds stay horizontal on the sheet, following clreq conventions for vertical books.
- **Upright figures, tables, and design art.** Figures and tables stand upright on the sheet. A figure scales to fill its tier height (leaving room for its caption) up to the page width, consuming its resulting width along the horizontal flow. Captions and table cells are measured and set horizontally; tall tables split across rows to fit the tier. `placement.align` positions a figure at the top (`'left'`), middle, or bottom of its tier. `placement.rotate` is ignored inside vertical text and emits a `rotateIgnoredVertical` warning (a horizontal section with `writingMode: 'horizontal-tb'` still honours it). Design artwork (opener or part-page illustrations) also stands upright, with width and height swapped in flow space so `size.width` controls how far the artwork extends down the column and its physical width follows proportionally.
- **Character orientation and vertical punctuation.** Han characters, kana, and fullwidth forms stand upright in 1 em cells; Latin runs, numbers, inline formulas, chips, and swatches rotate sideways with their horizontal advance widths. Pause and stop marks stay upright: mainland fonts position 、。，． in the top-right corner of the cell and ！？：； in the right half, whereas Taiwan and Hong Kong fonts centre them (`cjk.region`). Brackets take vertical forms, and mainland quotation marks “ ” ‘ ’ map to 『』「」. Dashes, ellipses, and wave dashes use the font's vertical alternates when present (Noto CJK maps — via `vert` + `fwid` to a centred vertical rule) or rotate centred on the column axis. A Chinese 破折号 (`——`) sets as a single unbroken rule by rotating and stretching each dash just as in horizontal text (see [Punctuation widths](Configuration-East-Asian-Typography#punctuation-widths)). Numbers of one or two digits stand upright in a single cell (*tate-chū-yoko*) unless embedded inside a Latin sentence (see [Numbers in vertical text](Configuration-East-Asian-Typography#numbers-in-vertical-text)). The interpunct (`·`) occupies half a cell in mainland text and a full cell in Taiwan/Hong Kong text. Symbols classified upright by Unicode (`×`, `©`, `±`, `§`, `℃`, `①`) stand in their own cells even inside numeric expressions (`3×4` sets `3` and `4` sideways with an upright `×` between them), while an apostrophe or interpunct inside a Latin word (`don’t`, `l·l`) rotates with the word. Latin paragraphs in a vertical flow follow these same rules.
- **Metrics, punctuation rules, and character grid.** Measurement matches painting: upright characters advance by one cell down the column, sideways runs by their horizontal width, and horizontal sheet elements (running heads, folios, captions, table cells) horizontally. [Punctuation widths](Configuration-East-Asian-Typography#punctuation-widths), [hanging punctuation](Configuration-East-Asian-Typography#hanging-punctuation), and [Han–Latin spacing](Configuration-East-Asian-Typography#space-between-han-and-latin) all rotate into the vertical axis — Kaiming `、` takes half a cell, `」「` compresses to 1.5 cells, line-initial brackets trim half a cell upward, hung `。` drops below the column foot, Han–Latin spacing adds 0.25 em above and below sideways words, and `：；？！` hold a full cell in every region. The [character grid](Configuration-East-Asian-Typography#character-grid) counts characters down each column (`charsPerLine`) and columns across the page (`linesPerPage`), with `layoutType: 'double'` producing two whole-character tiers separated by a whole-em gutter.

**Geometry for host integrations.** A vertical `VDTPage` exposes a `flow` property whose `contentArea`, columns, blocks, lines, floats, footnote areas, opener band, and block overlays use flow coordinates, while `width`, `height`, `header`, and `footer` remain in sheet coordinates. Use `flowToPage`, `pageToFlow`, `flowRectToPage`, and `pageRectToFlow` to convert between coordinate spaces, and `verticalOrientation(char, region)` to query glyph orientation. `flow.centralBaselines` records each family's vertical optical axis — the ink centre of 中 (0.38 em above the baseline in Noto Serif and Noto Sans, SC and TC alike). Each vertical line places its baseline at half its line height plus this central baseline below the top of its line box (compared with 0.8× line height horizontally), centring columns precisely on their pitch so inter-column rules fall squarely between them. Vertical design text uses the same centring.

**Vertical font alternates in browser hosts.** Browser renderers paint vertical pages natively on canvas. To use a font's genuine OpenType vertical punctuation alternates, call `loadVerticalAlternates(family, faces)` once per family with the face sources (URLs or bytes) and descriptors. It registers a twin face with vertical alternates enabled and verifies that the browser actually applies the feature on canvas (Chrome 140+) by comparing rendered ink of `「（《` against a control face; if they differ, the twin stays active and subsequent weights/styles merge into it. The Sandbox does this automatically for every family in a vertical book. When no twin is supported, Postext falls back cleanly by rotating brackets about their em box and positioning mainland marks to match Noto Serif SC (`、。，．` within 0.07 em; `！？：；` within 0.02 em). PDF and HTML renderers produce the same page; see [Vertical text in the PDF](Programmatic-Usage-PDF#vertical-text-in-the-pdf) and [How the HTML output differs from canvas and PDF](Programmatic-Usage-HTML-Folio-and-EPUB#how-the-html-output-differs-from-canvas-and-pdf).

Verified cell by cell against HarfBuzz (`vert`) in Noto Serif TC and SC, every glyph in `「賈雨村」云云，宜乎？故曰！；：、。“引”‘單’……` lands within 0.02 em of HarfBuzz on canvas and in PDF, and within 0.05 em in HTML (where Chrome centres rotated glyphs on ascent/descent midpoint, 0.05 em above Noto's em-box centre). `flow.dashAdvances` supplies per-family horizontal em advances for stretched dashes (`— – ― ⸺ ⸻ －`) so metric-free renderers like HTML match canvas and PDF. Running heads and folios can also be set vertically; see [Vertical text elements](Configuration-Headers-and-Footers#vertical-text-elements).

### Column rule

Draws a thin vertical rule down the centre of each gutter to visually separate columns.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `false` | Draws a rule between columns. |
| `color` | `ColorValue` | `#cccccc` | Rule stroke colour. |
| `lineWidth` | `Dimension` | `0.5 pt` | Rule stroke thickness. |

Below a page-span heading (`span: 'page'`), the rule begins where the column text starts underneath the opener band — whether painted by the default opener or a custom heading design. (Up to postext 1.4, the rule extended upward through the opener band.)

A heading style can define its own `columnRule` inside its `layout` (see [Heading styles](Configuration-Styles#heading-styles)). Any property left unset falls back to the document's rule, so a section that only alters its column count keeps the book's rule automatically. (Up to postext 1.4, heading-style column rules were ignored in favour of the document's.)

### Layout types

- **`'single'`** — A single column spanning the full content width. Ideal for narrow trim sizes, novels, or prose that calls for generous uninterrupted lines.

- **`'double'`** — Two equal-width columns. The classic editorial and textbook grid, keeping line measure comfortably inside the 40–50 character sweet spot on wider sheets.

- **`'oneAndHalf'`** — An asymmetric two-column grid combining a wide main column with a narrower side column controlled by `sideColumnPercent` (typically 25–40% for margin notes and small figures, or 10–15% for a slim channel holding line numbers or marginal markers). The side column takes `sideColumnPercent`% of the content width and the main column takes the remainder after subtracting the gutter — at 50%, the side column is one gutter wider than the main column.

  Any value that leaves both columns at least 1% of the content width is used verbatim; extreme values (0 or less, or wide enough to squeeze the main column behind the gutter) clamp to the nearest valid width, and non-numeric values fall back to `33`. When clamping occurs, `doc.configWarnings` records `{ kind: 'sideColumnPercentClamped', path: 'layout.sideColumnPercent', value, used }`, surfaced in the Sandbox's **Checks** panel (for a heading style's own `layout`, the path identifies the style, e.g. `headingStyles[2].layout.sideColumnPercent`, evaluated against that style's margins). `collectConfigWarnings(config)` reports the same list without running layout. Non-`oneAndHalf` layouts ignore `sideColumnPercent` completely.

  Setting `sideColumnRole: 'floats'` turns the side column into a dedicated margin channel that body text never enters, holding only figures, tables, and callouts with `span: 'side'`. Side figures and tables stack from the top of the channel on the page that first cites them (even if the citation appears lower down), overflowing onto the next page if space runs out. Side callouts align beside the paragraph they interrupt — sliding upward just enough to stay above the channel foot if needed, or deferring to the next page. When text after a box's fence breaks onto the next page, the box stays beside the preceding text by default; setting `sideAtColumnEnd: 'after'` on its style aligns it instead with the first line after the fence on the next page (essential for line numbers and marginal headings). Heading design elements occupying the channel — such as an outer-margin chapter numeral — reserve their space cleanly (see [Reserved height](Configuration-Headings#reserved-height)). Page-wide (`span: 'page'`) floats and boxes still bridge both columns, and column floats (and, since postext 1.28, inline `position: 'here'` resources via `inlineCaptionSide`) with `placement.captionSide` place their captions neatly in the channel beside the artwork. Pair `sideColumnRole: 'floats'` with mirrored margins and `sideColumnSide: 'outer'` to build a classic textbook outer-margin column.

- **`'multiple'`** — Three to eight equal columns configured via `columnCount` (default `3`), built for newspapers and multi-column magazines (since postext 1.18). Each column measures `(content width − (n − 1) × gutterWidth) / n`. Prose flows across all columns just as in a two-column layout: column rules draw in every gutter, column balancing levels all columns at chapter ends and above page-wide boxes, footnotes work in every column, and page-wide headings, figures, and boxes span the entire grid. Figures and floated boxes can also span a subset of columns via `placement.columns` (see [Resource types](Configuration-Resources#resource-types)) or a callout style's `columns`.

  A `columnCount` outside `3`–`8` or not an integer rounds and clamps to the nearest valid integer (non-numeric values default to `3`), emitting `{ kind: 'columnCountClamped', path: 'layout.columnCount', value, used }` in `configWarnings` (or `headingStyles[1].layout.columnCount` inside a heading style). Other layout types ignore `columnCount`. A heading style set to `'multiple'` inherits the document's `columnCount` unless it overrides it — letting a five-column newspaper switch effortlessly to four columns for its opinion pages.

---

← [Configuration](Configuration) · [Configuration: headers and footers](Configuration-Headers-and-Footers) →
