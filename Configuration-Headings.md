# Configuration: headings

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-headings-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-headings-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-headings), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Headings

The `headings` object controls typography, spacing, and page breaks across all six heading levels (H1–H6). Define your shared typographic voice in the top-level defaults first, then override only what changes for specific levels in `levels`.

### General defaults

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily` | `string` | `'Open Sans'` | Font family applied to all headings unless overridden per level. |
| `figureStyle` | `FigureStyle` | the font's own | Numeral style for all heading levels — for instance, `'lining'` numerals paired with old-style body text. Per-level `figureStyle` overrides this value. See [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles). |
| `lineHeight` | `Dimension` | `1.2 em` | Line height for headings, set tighter than running body text. |
| `color` | `ColorValue` | Main Color (`#295AA3`) | Heading text color. Linked to the default palette's `main-color` swatch, so changing that palette color updates every heading automatically. |
| `textAlign` | `'left' \| 'justify' \| 'center' \| 'right' \| 'start' \| 'end'` | `'left'` | Horizontal alignment shared by all heading levels (not configurable per level): flush left, justified, centered, or flush right. Justified headings set their final line flush left just like body paragraphs, so single-line headings appear left-aligned. Canvas, HTML, and PDF render alignment identically, including any number prefix. The default opener of a `span: 'page'` heading without an advanced design follows this setting as well (falling back to flush left when justified); an advanced design aligns each text element via its own `align` property. |
| `fontWeight` | `number` | `700` | Font weight for headings (100–900). |
| `marginTop` | `Dimension` | `1.5 em` | Space above headings. Automatically dropped when a heading starts at the top of a column (see `columnHeadSpace`). |
| `marginBottom` | `Dimension` | `0.5 em` | Space below headings. |
| `keepWithNext` | `boolean` | `true` | Prevents orphaned headings at the foot of a column or page. If fewer than `bodyText.widowMinLines` lines of the following block fit below the heading (or fewer than one line when `bodyText.avoidWidows` is `false`), the heading moves forward with its text. Works alongside `bodyText.keepColonWithList`: when a colon-terminated lead-in paragraph moves as a whole, any preceding heading at the foot of the column moves with it. Inside multi-column containers (a composed-page frame with `columns` or a `:::columns` block), a column never ends immediately after a heading either. |
| `keepWithNextSpread` | `boolean` | `false` | When `keepWithNext` is enabled, allows a heading to end the final text column of an even page because its following text opens the facing odd page on the same spread (JLReq §4.1.7). Spreads pair page 1 alone, then 2–3, 4–5, and so on (respecting `pageIndexOffset`), in both left- and right-bound books. Since postext 1.16. |
| `keepWithNextSplit` | `'rules' \| 'fill'` | `'rules'` | Controls how the paragraph below a heading splits when the heading sits near the bottom of a column and pushing the whole paragraph forward would strand the heading. With `'rules'`, the engine places as many lines as fit provided at least `bodyText.widowMinLines` stay under the heading and at least `bodyText.orphanMinLines` continue to the next column; if no split satisfies both, the heading moves with its paragraph and column balancing absorbs the leftover space. With `'fill'`, as many lines as fit stay behind regardless of how few spill over (so a four-line paragraph with room for three splits 3 + 1). Up to postext 1.4, all headings used `'fill'`, and configurations stored before `configVersion` 8 preserve that behavior (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)). Disabling `avoidWidows` or `avoidOrphans` relaxes the corresponding constraint. |
| `snapToGrid` | `boolean` | `true` | Snaps body flow back onto the baseline grid after a heading by rounding `marginBottom` up to a whole number of grid lines. When `false`, the exact margin is preserved and subsequent text may run off-grid until the next snap point (the end of a list, a `:::paragraphs` tail, or display math) — a common book convention for setting one and a half lines below subheadings. Per-level (`levels[].snapToGrid`) and heading-style overrides inherit from this default. |
| `regainGrid` | `boolean` | `false` | Active only when `snapToGrid` is `false`. Lets the heading keep its exact margins and leading while snapping the very next block (text, list, inline figure or table, or box) onto the next baseline grid line — regaining the grid immediately instead of drifting until a later snap point. Keep-with-next calculations account for this rounding, and column balancing can still add space above the heading. Overridable per level (`levels[].regainGrid`) or per heading style. In the Sandbox: **Regain the grid at the text**, beneath the grid switch. |
| `snapTopToGrid` | `boolean` | `false` | Starts the heading itself on a baseline grid line by rounding the space above it up to the next grid line, regardless of how the preceding block ended; `marginTop` then acts as a minimum. Overridable per level (`levels[].snapTopToGrid`) or per heading style. In the Sandbox: **Open headings on a grid line**. |
| `columnHeadSpace` | `'none' \| 'remainder'` | `'none'` | Determines how much top margin a grid-snapping heading keeps when it opens a column (either at the top of a page or immediately below a top-of-column figure or table). With `'none'`, all top margin is dropped so the heading sits flush with the top of adjacent columns; grid snapping then adds any needed fractional line below the heading, which can leave slightly more space under it than after a normal paragraph. With `'remainder'`, only whole grid lines are dropped and the fractional remainder stays above the heading — keeping the gap to the text below identical to mid-column headings without shifting any body lines. This works best in single-column books where there is no neighboring column top to compare against. Unrecognized values behave as `'none'`. Does not apply below a page-span opener, or to `span: 'page'`, `lineSpan`, hidden, or `advancedDesign` headings. Since postext 1.28. |
| `inlineMarks` | `boolean` | `true` | Parses inline Markdown formatting inside headings just like in paragraphs: `*italic*`, `**bold**`, `^superscript^`, `~subscript~`, `:smallcaps[…]`, and links. Italics invert the heading's slant (setting upright text inside an italic heading), and bold uses `bodyText.boldFontWeight` unless the heading's own weight is already heavier. Bold and italic runs appear in the table of contents, while running heads and PDF bookmarks stay plain text. When `false`, formatting markers are stripped and the heading renders uniformly, matching postext 1.4 behavior. The default opener of a `span: 'page'` heading without a design renders bold, italic, superscript, and subscript runs; an `advancedDesign` (opener band or in-column) renders `{titleText}` as plain text unless its text element sets `inlineMarks: true` (since postext 1.19). Stored configurations from earlier versions whose headings contain inline marks default to `false` (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)). |
| `balancing` | `ColumnBalancingConfig` | enabled (off in vertical text and on a character grid) | Vertical column balancing: distributes extra space above headings so columns align flush with the bottom margin. See [Column balancing](Configuration-Widows-Orphans-and-Balancing#column-balancing). |

For centered poetry titles or play acts without building a custom design slot:

```ts
headings: {
  textAlign: 'center',
  levels: [{ level: 2, textTransform: 'uppercase' }],
}
```

Supplying a partial `headings` object preserves every per-level default you do not override — including H1's chapter page break (see [Per-level overrides](#per-level-overrides)).

### Per-level overrides

Use the `levels` array to customize individual heading levels. By default, only `fontSize` (and H1's `breakBefore`, described below) varies by level — everything else inherits from the general heading defaults.

| Level | Default font size | Default `breakBefore` |
| --- | --- | --- |
| H1 | `18 pt` | `{ enabled: true, parity: 'always-odd' }` |
| H2 | `15 pt` | `{ enabled: false, parity: 'any' }` |
| H3 | `12 pt` | `{ enabled: false, parity: 'any' }` |
| H4 | `10 pt` | `{ enabled: false, parity: 'any' }` |
| H5 | `9 pt` | `{ enabled: false, parity: 'any' }` |
| H6 | `8 pt` | `{ enabled: false, parity: 'any' }` |

H1 defaults to traditional book conventions: every chapter opens on a fresh right-hand (odd) page, separated from the previous chapter by at least one blank page. If you are typesetting an article, report, or flatter publication, override `levels[0].breakBefore`.

Because `breakBefore` merges field by field over the level default, omitting it preserves the default break. Setting `{ parity: 'odd' }` on H1 keeps the break enabled and only relaxes the parity; setting `{ enabled: false }` lets chapters flow continuously:

```ts
headings: {
  fontFamily: 'Merriweather',                               // H1 still breaks to a fresh recto (always-odd)
  levels: [{ level: 1, breakBefore: { parity: 'odd' } }],    // …or: a recto, with no mandatory blank
}

headings: { levels: [{ level: 1, breakBefore: { enabled: false } }] } // chapters run on
```

**Changed in postext 1.5.** Through postext 1.4, passing any `headings` object disabled the H1 page break unless `levels[0].breakBefore` was restated, and partial `breakBefore` objects filled missing fields from the no-break default. As a result, code written for 1.4 that defines `headings` without an H1 break now starts every chapter on a fresh recto (inserting blank versos as needed). To restore continuous flow, add one entry to `levels`:

```ts
headings: { fontFamily: 'Merriweather', levels: [{ level: 1, breakBefore: { enabled: false } }] } // as 1.4 laid it out
```

When loading saved configurations, Postext detects older formats and preserves their original layout automatically — both in the Sandbox for previously saved books and configs (see **Sandbox → Persistence**) and in `openBundle` / `readBundle` for `.postext` bundles written by postext 1.4 or earlier (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)).

If you store configurations in your own backend, pass them through `migrateConfig(config)` from `postext/bundle`. It explicitly pins the 1.4 defaults:

- **Heading breaks** (`pinLegacyHeadingBreaks`): adds `enabled: false` to an H1 that had no break, and `parity: 'any'` wherever `enabled: true` omitted parity (on H1 and on heading styles). Call `pinLegacyHeadingBreaks(config)` directly if you only want to pin breaks.
- **Typography and layout defaults**: pins math sizing, spacing around inline figures (including inside boxes), heading inline marks, drop-cap sizing, spacing beneath colon-terminated list lead-ins, callout box splits, line breaks at closed-up dashes, line-by-line ragged text breaking, paragraph splits under headings, compound-word hyphen breaks, and trailing space below `:::paragraphs` containers.

Pass the book's Markdown as a third argument (`{ content }`) to pin only what the document actually uses — skipping the math pin when there is no `$`, the figure-gap pins when no line embeds a resource (or none inside a box), the heading-marks pin when no heading uses inline marks, the colon-line pin when no list follows a colon, the box-cut pin when there is no `:::callout`, the dash pin when no dash sits closed up between words, the heading-split pin when there are no headings, the container pin when there is no `:::paragraphs` block, and the compound-word pin when no hyphen joins two letters. The ragged-breaking pin applies only when the configuration sets some running text ragged, and the container pin only when it declares a paragraph style (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)).

Each entry in `levels` accepts the general properties — `fontSize`, `lineHeight`, `fontFamily`, `figureStyle`, `color`, `fontWeight`, `marginTop`, `marginBottom`, `snapToGrid` — plus these level-specific fields (all of which also work on a [heading style](Configuration-Styles#heading-styles)):

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `italic` | `boolean` | `false` | Sets the heading in italics, combined with `fontWeight`. |
| `textTransform` | `'none' \| 'uppercase'` | `'none'` | Transforms the heading title to uppercase while leaving numbering prefixes, chips, and `:ref` labels untouched. Preserves string length so the editor's source map stays 1:1 — characters whose uppercase form expands (such as `ß` → `SS`) remain unchanged. The transformed text also feeds the `{titleText}` placeholder in advanced designs and chapter openers. PDF bookmarks retain the original casing (*Author contributions* rather than *AUTHOR CONTRIBUTIONS*), matching CSS `text-transform` (through postext 1.4, bookmarks were uppercased). |
| `letterSpacing` | `Dimension` | `0` | Extra tracking after every glyph in the heading — including spaces and the numbering prefix — matching CSS `letter-spacing`. Positive values open up uppercase headings (`{ value: 0.12, unit: 'em' }` is a good starting point with `textTransform: 'uppercase'`), while negative values tighten large display sizes. Values in `em` scale with the level's `fontSize`. Line wrapping accounts for tracking, and canvas, HTML, and PDF render it identically without breaking font ligatures (such as fi or fl). Centered and right-aligned lines exclude trailing tracking after the final glyph so centered headings align cleanly with default `span: 'page'` openers. Ignored when `advancedDesign` is enabled (each design text element sets its own `letterSpacing`). Also supported on [heading styles](Configuration-Styles#heading-styles). Through postext 1.4, headings had no tracking and this key was silently ignored. |
| `lineSpan` | `number` | unset | Line allocation (行取り, JLReq §4.1.6): reserves a vertical band of this many body lines and centers the heading within it, replacing `marginTop` and `marginBottom` (`3` produces a 3行取り heading). When grid snapping is on, the band begins on a body line and following text stays aligned to the grid in both writing modes and with `cjk.grid`; wrapped headings that require more space expand to the next whole number of lines. Centering uses the optical ideographic center (baseline minus the face's ideographic center) per JLReq, not raw line boxes. Does not apply to page-span openers (`span: 'page'`), `advancedDesign` headings, hidden headings, or headings inside boxes. A heading style can set `0` to turn off its level's `lineSpan`. Since postext 1.16. |
| `indent` | `Dimension` | `0` | Indents the entire heading from the line start (字下げ). Values in `em` are measured against the **body** font size, following Japanese book convention (JLReq §4.1.3): `{ value: 6, unit: 'em' }` always equals 6字下げ regardless of the heading's size. Reduces the available measure accordingly, and centered headings center within the remaining width. Since postext 1.16. |
| `firstLineIndent` | `Dimension` | `0` | Indents only the first line of the heading, measured from `indent` in **body** ems. Wrapped lines return to `indent` (or the margin if `indent` is unset), matching GB/T 9704 style where every heading indents two character cells while wrapped lines sit flush with the margin (`{ value: 2, unit: 'em' }` equals two grid cells under `cjk.grid`). Numbered headings print their number after the indent, eliminating the need for ideographic spaces in the numbering template that would otherwise leak into the table of contents and PDF bookmarks. Works in vertical text (measured from the top of the line), with the CJK composer (opening brackets obey line-start rules just like paragraphs), and with Knuth–Plass; centered headings center their first line in the remaining width. Override per heading with `{firstLineIndent=N}`, or disable with `{firstLineIndent=0}`. Since postext 1.24. |
| `jidori` | `number` | unset | Fixed-width character distribution (字取り): if a single-line heading is narrower than this many of its **own** ems, its characters are evenly spaced to fill that exact width (for example, `3` spreads 序章 to 序　章). Wider titles and multi-line headings are left untouched. Override per heading with `{jidori=N}`, or disable with `{jidori=0}`. Since postext 1.16. |
| `dropCap` | `ParagraphDropCap \| false` | none | Adds a drop cap to the first body paragraph following any heading of this level (see [Drop caps](Configuration-Text#drop-caps)) — ideal for giving every chapter an opening initial in one place. Disable per heading with `{dropcap=false}`, or adjust line height with `{dropcap=2}`. Since postext 1.23. |
| `numberingTemplate` | `string` | `''` | Template for automatic heading numbers. Tokens `{1}` … `{6}` insert the running counter for that heading level, with optional format suffixes: `{1:I}` upper Roman, `{1:i}` lower Roman, `{1:A}` / `{1:a}` alphabetic, `{1:01}` zero-padded, `{1:words}` cardinal words (*twenty-one*), `{1:ordinal}` ordinal words (*twenty-first*), `{1:一}` Chinese numerals (or Japanese in Japanese documents: 第百一章), `{1:〇}` digit-by-digit, `{1:壹}` financial numerals, `{1:①}` circled, or any format listed in [Numbering format spellings](Configuration-Page-and-Layout#numbering-format-spellings). All other characters are literal (`'Chapter {1}. '`, `'{1}.{2}'`, `'第{1:一}回'` for 第一百二十回; escape literal braces with a backslash). Any token whose counter is still unset collapses along with its adjacent separator. Empty (default) disables numbering. The formatted number precedes the title in body flow, populates `{number}` in advanced designs (where it is not prepended to `{titleText}`), and appears in the table of contents. See [Spelled-out numbers](#spelled-out-numbers) and [Heading styles](Configuration-Styles#heading-styles). |
| `numberSeparator` | `string` | `' '` | Separator placed between the number and the title across column flow, default `span: 'page'` openers, running heads, and PDF bookmarks. The H1 separator also joins a part's number and title on default part pages and default part entries in the table of contents. Chinese chapter heads typically use an ideographic space (`'　'`: 第一回　甄士隱夢幻識通靈) or an empty string. The table of contents manages its own number column spacing via `toc.levels[].numberGap`. Overridable per [heading style](Configuration-Styles#heading-styles). When a title contains an explicit line break (`\\`), as in traditional Chinese couplet titles, single-line contexts (column headings, contents, running heads) join the halves with an ideographic space when both sides are Chinese or Japanese characters, and with a normal space otherwise. |
| `numberPosition` | `'before' \| 'replace'` | `'before'` | Controls how the generated number relates to the title. `'before'` places the number before the title, joined by `numberSeparator`. `'replace'` prints the generated number *as* the entire title and hides the Markdown title text — for example, `# Night` with `numberingTemplate: 'الليلة {1:ordinal-feminine}'` renders simply as الليلة الثانية. In `'replace'` mode, the table of contents lists the number as the entry title (without a separate number column), running heads (`{chapterTitle}`, `{titleText}`) and PDF bookmarks use the generated string, and `{number}` is empty. Applies only to numbered headings with a template; all others keep their written title. A [heading style](Configuration-Styles#heading-styles) can override this (for instance, setting `'before'` to preserve titles that the level would otherwise replace). |
| `breakBefore` | `HeadingBreakBeforeConfig` | H1: `{ enabled: true, parity: 'always-odd' }` H2–H6: `{ enabled: false, parity: 'any' }` | Starts every heading of this level on a new page. Setting `parity` to `'odd'` or `'even'` constrains which side of the spread the heading opens on, inserting a blank padding page when needed (counted in page numbering). `'always-odd'` and `'always-even'` also guarantee at least one mandatory blank separator page between the previous content and the new heading (the separator belongs to the outgoing chapter; any additional parity page belongs to the new one). When the heading is the very first block of an empty first page, parity enforcement is skipped so the document opens cleanly on page 1. Unset fields inherit the level default, so setting `{ parity: 'odd' }` on H1 keeps the break enabled. |
| `hidden` | `boolean` | `false` | Turns the heading into a structural marker that prints nothing and consumes zero space in columns or callout boxes — no text, margins, or opener band — while keeping all non-visual behavior. Its `breakBefore` still opens a new page, its style's section still activates, it still increments counters (unless `numbered: false`), and it still populates `:::toc`, `{chapterTitle}` running heads, and PDF bookmarks. Ideal for dedications, epigraphs, or colophons that belong in the table of contents and bookmarks without printing a visible title. Usually set on a [heading style](Configuration-Styles#heading-styles) rather than an entire level; override per heading with `{hidden="true"}` or `{hidden="false"}`. |

```ts
headings: {
  fontFamily: 'Merriweather',
  levels: [
    // Canonical book preset: chapters on a right-hand (odd) page.
    { level: 1, fontSize: { value: 24, unit: 'pt' }, breakBefore: { enabled: true, parity: 'odd' } },
    { level: 2, fontSize: { value: 18, unit: 'pt' }, italic: true },
  ]
}
```

You can also toggle `snapToGrid` per level (or per heading style). When omitted, a level inherits `headings.snapToGrid`; when set, it overrides it — letting you set H2 subheadings a line and a half above their text while keeping H3s tightly snapped to the baseline grid:

```ts
headings: {
  marginBottom: { value: 1.5, unit: 'em' },
  levels: [
    { level: 2, snapToGrid: false }, // exactly 1.5 em under every H2
    { level: 3 },                    // inherits headings.snapToGrid: true
  ],
}
```

### Break before

Page breaks and page numbering are independent: enabling `breakBefore` pushes a heading onto a new page, while numeric counters reset only when you explicitly place a `:::numbering` directive. Any blank parity pages are counted as real pages in the sequence and receive normal odd/even headers and footers.

Placing a manual `:::pagebreak` directly before a heading with `breakBefore` does not suppress the heading's own parity rule — Postext still enforces parity on the new page, which may insert an extra blank page. See [Heading styles](Configuration-Styles#heading-styles) if you need a heading that starts immediately after a manual break without re-applying parity.

#### Parity values

| Value | Behavior |
| --- | --- |
| `'any'` (default) | No parity constraint — the heading opens on the very next page. |
| `'odd'` | Opens on an odd (right-hand / recto) page, inserting a single blank page only when the natural next page is even. |
| `'even'` | Opens on an even (left-hand / verso) page, inserting a single blank page only when the natural next page is odd. |
| `'always-odd'` | Inserts **at least one mandatory blank separator page** after the previous content, then advances to an odd page. Ensures every chapter begins on a completely fresh spread. |
| `'always-even'` | Inserts at least one mandatory blank separator page, then advances to an even page. |

#### Blank-page ownership

Blank pages inserted by `breakBefore` inherit their `{chapterTitle}` running head according to *why* they exist:

- **Parity padding pages** (inserted by `'odd'`, `'even'`, or the parity adjustment of `'always-*'`) belong to the **upcoming** chapter. Their `{chapterTitle}` resolves to the new chapter's title, since the blank exists solely to land the new chapter on the right side of the spread.
- **Mandatory separator pages** (the leading blank guaranteed by `'always-odd'` or `'always-even'`) belong to the **previous** chapter. They act as a visual breath at the close of that chapter, so `{chapterTitle}` continues to display the outgoing chapter's title.

Styled-section running heads and palettes follow the exact same ownership rules on blank pages (see [Heading styles](Configuration-Styles#heading-styles)).

#### Document-start exception

When the very first block of a document is a heading with `breakBefore` enabled — or when the source begins with `:::pagebreak` — parity enforcement is skipped while page 1 is still empty. The heading lands cleanly on page 1 regardless of parity, preventing a stray leading blank before `# Chapter 1`. Once any content has been placed on a page, parity rules apply normally.

### Span and advanced design

For chapter openers, section dividers, or cover pages, a heading can break out of a single column to span the full page width — or hand off its rendering entirely to a free-composition design slot. Each heading level supports these layout and design fields:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `span` | `'column' \| 'page'` | `'column'` | Setting `'page'` promotes the heading to a full-width opener band spanning all columns above the body. Pair with `breakBefore.enabled: true` to ensure the opener always starts a fresh page. Without an `advancedDesign`, Postext renders a default opener across the full content width using the level's typography, leading, and inline marks (`headings.inlineMarks`), sized to fit every rendered line (including justified titles or forced `\\` breaks). Through postext 1.4, the band height was measured at single-column width instead, which could make a one-line wide title reserve two lines of vertical space. Subsequent columns on the page start cleanly beneath the opener band on the same baseline grid: plain text begins at `marginBottom` below the band (snapped to the grid when enabled), while a column opening with a heading, display equation, or TOC row aligns level with the first heading or display equation below the opener — ignoring hidden headings and without duplicating extra space added by [column balancing](Configuration-Widows-Orphans-and-Balancing#column-balancing). Through postext 1.4, secondary columns began flush at the band's bottom edge, which could push them off-grid or drop a leading heading's top margin. |
| `spanBreak` | `boolean` | `true` | Controls whether a `span: 'page'` heading forces a new page. With `true`, it opens the next page (respecting `breakBefore` parity). With `false` (and `breakBefore.enabled: false`), the opener appears mid-page like a page-span box: the columns above end level (balanced when `headings.balancing.trailing` is on), the opener spans the content width beneath them, and multi-column flow resumes below — ideal for starting a second article partway down a newsletter or bulletin page. If the remaining room cannot hold the opener plus the widow minimum of lines below it, it advances to the next page just like `true`. Preserves the page's existing role. Has no effect on `span: 'column'` headings. Also supported on heading styles. Since postext 1.19. |
| `advancedDesign` | `HeadingAdvancedDesignConfig` | `{ enabled: false, slot: { elements: [] } }` | Free-composition design slot for this level. When `enabled`, the slot's elements replace the default heading layout. Insert `{titleText}` in a text element to print the heading's title, and `{number}`, `{numberRoman}`, etc. for its formatted number. |
| `advancedDesign.minHeight` | `Dimension` | — | Minimum vertical space reserved in the flow. Postext reserves `max(design content bottom, minHeight)` plus the heading's `marginBottom` (from its heading style, its level, or `headings.marginBottom`; default 0.5 em), rounded up to the baseline grid when headings snap. This lets an opener push body text down — or claim an entire page — even when its visual elements are short or anchored to page/bleed edges. For a band of exact height `minHeight`, set `marginBottom` to `0` and choose a whole multiple of grid lines. Applies whenever `enabled` is `true`, even with an empty slot. See [Reserved height](#reserved-height) for how design content bottom is calculated. |

**Full-page openers.** When a heading's reserved height extends past the bottom of the column — such as a cover page whose `minHeight` matches the page height, or a full-bleed image reaching the trim edge — the opener claims the entire page automatically. Following text starts on the next page across all columns (including two-column and column-and-a-half layouts), so you don't need a `:::pagebreak` after a cover (though adding one is harmless and inserts no blank page).

Similarly, an in-column heading (`span: 'column'`) whose design exceeds its column height claims the rest of that column, starting following text at the top of the next column. In both cases, the heading block stretches to the bottom of the claimed column so elements anchored to the middle, bottom, or `'fill'` height lay out against the full claimed band (through postext 1.4, the block remained text-height tall and body text could overlap the design). For page furniture that shouldn't reserve body space — like a fore-edge color stripe or a bottom ornament — place it in the header or footer design anchored to `'page'` or `'bleed'` with `pages: 'opener'` instead.

Example — a minimalist chapter opener displaying "Chapter N" above the title:

```json
{
  "headings": {
    "levels": [
      {
        "level": 1,
        "span": "page",
        "breakBefore": { "enabled": true, "parity": "always-odd" },
        "advancedDesign": {
          "enabled": true,
          "slot": {
            "elements": [
              {
                "kind": "text",
                "id": "chapterLabel",
                "placement": {
                  "anchor": { "to": "container", "edge": "top" },
                  "offset": { "y": { "value": 48, "unit": "pt" } },
                  "size": { "width": "fill" }
                },
                "content": "Chapter {numberRoman}",
                "fontSize": { "value": 10, "unit": "pt" },
                "align": "center",
                "overflow": "ellipsis-end"
              },
              {
                "kind": "text",
                "id": "chapterTitle",
                "placement": {
                  "anchor": { "to": "#chapterLabel", "edge": "below" },
                  "offset": { "y": { "value": 12, "unit": "pt" } },
                  "size": { "width": "fill" }
                },
                "content": "{titleText}",
                "fontSize": { "value": 24, "unit": "pt" },
                "fontWeight": 700,
                "align": "center",
                "overflow": "wrap",
                "hyphenate": true
              }
            ]
          }
        }
      }
    ]
  }
}
```

Placeholders available inside a heading level's design slot:

- `{titleText}` — the heading's plain text without any numbering prefix. Forced breaks (`\\`) render as real line breaks in both opener bands and in-column designs (through postext 1.4, in-column designs collapsed them to a space even while measuring height with the break). When Postext reconstructs the title from wrapped lines, it restores the original text faithfully: explicit hyphens stay intact without trailing spaces, automatic hyphenation breaks rejoin cleanly, broken no-break spaces keep their no-break space (`Capítulo XVIII`, never `CapítuloXVIII`), and ordinary wraps restore a single space. Through postext 1.4, every wrap became a space, turning a hyphen-wrapped word into `Word- Book` and dropping forced breaks.
- `{number}` — the formatted number generated by the level's `numberingTemplate`.
- `{numberDecimal}`, `{numberRoman}`, `{numberRomanLower}`, `{numberAlpha}`, `{numberAlphaLower}` — the level's running counter in alternate numeral systems, whether or not a `numberingTemplate` is set (the third chapter resolves to `3`, `III`, `iii`, `C`, `c`). Empty on unnumbered headings (`numbered: false`).
- `{numberWords}`, `{numberWordsLower}`, `{numberOrdinalWords}`, `{numberOrdinalWordsLower}` — the counter spelled out in words, capitalized or lowercase: *Three* / *three*, *Third* / *third* (see [Spelled-out numbers](#spelled-out-numbers)).
- `{numberHan}` — the counter in Chinese numerals matching the script of `locale`, so an opener using `第{numberHan}回` prints 第十二回 for chapter 12 while the table of contents lists `12`.
- `{chapterNumber}`, `{chapterTitle}`, `{pageNumber}`, `{totalPages}`, `{bookTotalPages}`, `{title}`, `{subtitle}`, `{author}`, `{publishDate}` — shared document and page metadata placeholders.
- `{attr.<key>}` — an attribute attached to the heading line (`# Title {author="I. Zango Martín"}`), falling back to the current chapter's H1 attribute. Unset attributes resolve to an empty string without warning.
- `{boxText}`, `{boxText.<n>}` — reserved for callout box designs (see [Callout boxes › Box designs](Configuration-Callout-Boxes#box-designs)); these evaluate to empty strings inside heading designs.

`{chapterNumber}` matches what running heads print for the chapter: the H1's formatted number when a `numberingTemplate` is set, otherwise the running chapter ordinal (`1`, `2`, … across multi-chapter books), and empty for unnumbered chapters or an empty template (`''`). Each heading design reads its own chapter (H1 reads itself; lower levels read the preceding H1) — even when two chapters share a single page, where the page's running head shows the later chapter. Reserved opener height is measured using this exact value. Through postext 1.4, height measurement used the heading's number prefix (which was empty without a template) and designs read the page's final chapter, causing occasional height mismatches and wrong numbers on shared pages.

Counter placeholders persist across chapters laid out one at a time via `continuationAfter()`, and respect any `startAt` attribute on a heading (see **Document format → Heading attributes**). Here is an opener that prints *Chapter III* above a title numbered `3.` in the body and table of contents:

```ts
{
  level: 1,
  span: 'page',
  numberingTemplate: '{1}.',
  advancedDesign: {
    enabled: true,
    slot: { elements: [
      { kind: 'text', id: 'label', content: 'Chapter {numberRoman}', fontSize: { value: 10, unit: 'pt' }, overflow: 'ellipsis-end',
        placement: { anchor: { to: 'container', edge: 'top-left' }, size: { width: 'fill', height: 'auto' } } },
      { kind: 'text', id: 'title', content: '{titleText}', fontSize: { value: 24, unit: 'pt' }, overflow: 'wrap',
        placement: { anchor: { to: '#label', edge: 'below' }, size: { width: 'fill', height: 'auto' } } },
    ] },
  },
}
```

#### Reserved height

A heading with an `advancedDesign` reserves vertical space in the column just like any block, pushing following text beneath it. That height is the largest of three values, measured down from the top of the heading (or from the top of the content area for a page-opening opener):

1. The heading's own text height in the level's typography (the underlying text is hidden beneath the design, but its line count still establishes a floor).
2. The design content bottom — the lowest bottom edge of all reserving elements (explained below).
3. `advancedDesign.minHeight`.

Postext then appends `marginBottom` (from the heading style, level, or `headings.marginBottom`; default `0.5 em`) and rounds up to the baseline grid when headings snap. For page-span openers (`span: 'page'`), this band is reserved across every column. For in-column headings that fit within the column, the design lays out inside a box of that exact height.

**Which elements count.** Every element in the design — text, rules, boxes, and images — contributes to the reserved height (through postext 1.4, `image` elements were excluded unless `minHeight` held text off), with two exceptions:

- **Elements with `reserve: false`**: background decoration intended to sit behind body text.
- **Band-following elements**: elements anchored to the container's middle row (`left`, `center`, `right`) or bottom row (`bottom-left`, `bottom`, `bottom-right`), elements with `'fill'` height against the container (the default for boxes and vertical rules without an explicit height), and any element anchored to them. Because the container *is* the reserved band, these elements — such as an underline rule or tinted backdrop — follow the band's height rather than defining it. One safeguard applies to text: a bottom-anchored text element still enforces a minimum band height equal to its own height so it never spills upward over preceding text (for example, with `minHeight: 36mm` and a `bottom-left` title, the box is 36 mm + `marginBottom`, grid-snapped, with the title resting cleanly at the bottom; without `minHeight`, a multi-line title expands the band to fit). Through postext 1.4, bottom-anchored titles could paint upward over preceding text. Non-text band followers (boxes, rules, images) impose no floor, so a bottom-anchored panel can intentionally extend above the heading's top.

Elements anchored to `'page'` or `'bleed'` count according to how far they extend below the heading's top. A decorative top banner ending above the heading reserves nothing, whereas a full-bleed photo extending past it pushes body text below its lower edge. The same applies to low-placed accents like a bottom-right seal 25 mm above the page foot or a full-height margin stripe — without intervention, they reserve the entire page and push text to the next page. Mark decorative page-level accents with `reserve: false` (they still render and other elements can still anchor to them), and control body clearance via text elements or `minHeight`:

```json
{
  "kind": "image", "id": "seal", "resourceId": "seal", "reserve": false,
  "placement": {
    "anchor": { "to": "page", "edge": "bottom-right" },
    "offset": { "x": { "value": -25, "unit": "mm" }, "y": { "value": -25, "unit": "mm" } },
    "size": { "width": { "value": 30, "unit": "mm" } }
  }
}
```

Note that `reserve: false` does not cascade: a caption anchored to that seal still reserves space unless it also sets `reserve: false`.

**Painting order and clipping.** Page-span openers (`span: 'page'`) paint *before* the body text, so non-reserving decoration sits cleanly behind prose. In-column heading designs paint in document order — over blocks above them and under blocks below them — anywhere above the column foot, including into side margins, the top margin, the bleed, and adjacent columns. Both canvas and PDF clip an in-column design at the column bottom where flow ends (see **Taller than the column** below; through postext 1.4, canvas and PDF also clipped at the top of the column). For decoration anchored to the page foot, use a page-span opener or a footer design with `pages: 'opener'`.

**Taller than the column.** When reserved space reaches past the bottom of the column — from a page-tall `minHeight` or a full-height image or frame — the heading claims the remainder of the page (for an opener, across every column) or of its column (for an in-column heading), and following text begins on the next page or column. The heading block expands to the column foot rather than shrinking back to text height, giving band-following elements the full claimed room.

If a design's own text overflows even the full page or column (for instance, a long lead on a small screen page), canvas and PDF clip it at the trim or column edge. The Sandbox flags this in the **Checks** panel as *Heading design cut off*. Because full-page covers intentionally claim their page, layout itself raises no warning, but hosts can detect clipped design text programmatically with `collectHeadingDesignCuts(doc)` — which returns `{ kind: 'headingDesignCut', pageIndex, level, where, overflowPx, sourceStart, sourceEnd }` entries (`where: 'page'` for openers, `'column'` for in-column headings) — and format them with `formatWarning`. See **Full-page openers** under [Span and advanced design](#span-and-advanced-design).

**A heading that fills its column.** When an in-column heading (`span: 'column'`) claims the entire remaining column and pushes following text to the next column or page, Postext emits a `headingClaimsColumn` content warning with `level` and `element` (the id of the lowest-reaching element, or omitted if `minHeight` caused it). To fix it, add `reserve: false` to decorative elements, reduce `minHeight`, or switch to `span: 'page'` if the heading is meant to own the page. No warning is raised for intentional `span: 'page'` openers, single-column pages (where column and page are identical), or headings immediately followed by an explicit break (`:::pagebreak`, `breakBefore`, or a column break). Shown in the Sandbox **Checks** panel as *Heading design fills its column*. Since postext 1.43.

**Interaction with the side column.** In column-and-a-half layouts with a float side column (`sideColumnRole: 'floats'`), any reserving element of an in-column heading design that extends into the side column — such as a large chapter numeral anchored in the outer margin of a textbook — automatically deflects side floats. Every `span: 'side'` figure, table, or box placed after the heading stays at least one float gap clear of that element: it sits above the element if it fits, drops beneath it if not, or moves to the next page when space runs out.

Accordingly, a numeral at the top of the side column holds the entire side stack below it, while a margin section number mid-page leaves the top of the side column open for figures cited earlier. Floats already placed before the heading are never moved retroactively, so mid-page margin elements work best when figures are cited after the heading. Marking an element `reserve: false` leaves the side column untouched, and `span: 'page'` openers reserve across all columns automatically. Through postext 1.4, a side figure on such an opener could overlap the margin numeral.

**Covers.** Because a cover heading that fills the page (`minHeight` equal to page height, or a full-page image) claims the entire page automatically, subsequent content starts on the next page in both single- and multi-column layouts. A trailing `:::pagebreak` is optional and safe (page breaks on empty pages are no-ops), and is only necessary if your cover design stops short of the bottom margin:

```md
# Annual report 2026 {style="cover"}

:::pagebreak

# Letter from the chair
```

Watch for the same behavior on a table-of-contents page styled with a heading design: a full-bleed background box inside the heading design will reserve the entire column and push the first TOC entry onto the next page. Mark background boxes `reserve: false` — or, if you want a consistent backdrop across every page of a multi-page TOC, place the contents inside a [composed page](Composed-Pages) frame instead so the template's backdrop paints behind every page automatically.

#### In boxes and frames

Headings inside callout boxes or [composed page](Composed-Pages) frames render their `advancedDesign` (from either their level or their heading style) just as they do in main columns — placing tabs, bands, rules, and `{titleText}` in place of plain text. The design lays out against the heading's own box at the width of the box's text area, reserving `max(text height, design content bottom, minHeight)` (see [Reserved height](#reserved-height)) plus `marginBottom`. Because boxes have no baseline grid, that height is not grid-snapped. Elements anchored to the container with negative offsets can bleed cleanly over box padding or tabs (clipping occurs only if a frame itself overflows its height), while `'page'`- and `'bleed'`-anchored elements stay aligned to the page.

Inside a box, `span: 'page'` headings behave like in-column headings at the box's width — boxes never trigger page breaks, opener bands, or styled sections, so running heads, page roles, and chapter `{attr.…}` values remain governed by main-flow headings. A box never splits mid-heading across a break when drawn by an advanced design.

When a composed-page frame scales down via the reflow ladder (`fit.minScale`), heading designs scale proportionally with the text while page-anchored elements hold their page corner (with scaled offsets). Rotated frames rotate heading designs along with their content, split frames across spreads render their designs across both halves, and clicking a rendered design title navigates back to the heading's Markdown source (`sourceAt`). Through postext 1.36, headings in boxes fell back to plain text or overlapped content in column boxes. Since postext 1.37.

### Spelled-out numbers

Two `numberingTemplate` suffixes format heading counters as words in the document's language (from top-level `locale`, falling back to the hyphenation locale — see [Document language](Configuration-Hyphenation-and-Language#document-language)): `words` for cardinals and `ordinal` for ordinals. Just like `A` / `a` for letters, the capitalization of the suffix controls the casing of the output:

| Token | English (21) | Spanish (21) | Chinese (21) |
| --- | --- | --- | --- |
| `{1:words}` | twenty-one | veintiuno | 二十一 |
| `{1:Words}` | Twenty-one | Veintiuno | 二十一 |
| `{1:WORDS}` | TWENTY-ONE | VEINTIUNO | 二十一 |
| `{1:ordinal}` | twenty-first | vigesimoprimero | 第二十一 |
| `{1:Ordinal}` | Twenty-first | Vigesimoprimero | 第二十一 |
| `{1:ORDINAL}` | TWENTY-FIRST | VIGESIMOPRIMERO | 第二十一 |

Postext spells out numbers in 17 languages: English, Spanish, French, Italian, German, Catalan, Portuguese, Greek, Russian, Ukrainian, Belarusian, Bulgarian, Serbian, Macedonian, Chinese, Japanese, and Arabic. Any other locale falls back to English words (just like built-in table continuation labels). Numbers above a language's supported range fall back to digits.

- **English**: follows American usage (*one hundred five*, without *and*). Cardinals run up to 999 999.
- **Spanish**: defaults to masculine forms for *capítulo* / *libro* (*capítulo primero*, *tercero*, *veintiuno*), writing ordinals 13–29 as single words per RAE preference (*decimotercero*, *vigesimoprimero*). Cardinals run up to 999 999; ordinals up to 999.
- **French**: uses traditional spelling (*vingt et un*, *soixante et onze*, *quatre-vingts*, *deux cent un*) and *premier* for 1 (*Chapitre premier*, *vingt et unième*).
- **Italian**: joins compound numbers into single words (*ventuno*, *ventitré*, *duemilaventiquattro*; *primo*, *ventunesimo*).
- **Catalan & Portuguese**: Catalan follows IEC orthography (*vint-i-u*, *dos-cents*; *primer*, *cinquè*, *vint-i-unè*). Portuguese defaults to Brazilian spelling (*dezesseis*) unless `locale` specifies another region (`pt-PT`: *dezasseis*), with Latin ordinals (*vigésimo primeiro*). Both spell ordinals up to 999.
- **Romance gender modifiers**: append `-feminine` (`-f`) to agree with feminine nouns (`Parte {1:ordinal-f}` → Italian *Parte prima*; `{1:Ordinal-f} partie` → French *Première partie*; also *veintiuna*, *vint-i-una*, *duzentas*). Masculine (`-masculine` / `-m`) is the default.
- **German**: joins compound numbers (*einundzwanzig*, *hunderteins*; *erste*, *einundzwanzigste*), substituting *ss* for *ß* in Swiss German (`de-CH`) and in all-caps (`{1:WORDS}`). Cardinals are invariable (*Kapitel eins*) and lowercase by default (`Kapitel {1:words}` → *Kapitel eins*; use `{1:Words}` to capitalize sentence-initial words). Ordinals without a modifier take the weak post-article ending (*Das erste Kapitel*); before a bare noun, use `-masculine` (*Erster Teil*), `-feminine` (*Erste Lektion*), or `-neuter` (`-n`, *Erstes Kapitel*).
- **Greek**: uses monotonic neuter by default to match *κεφάλαιο* (*Κεφάλαιο πρώτο*, *είκοσι ένα*), dropping accents in uppercase (*ΕΙΚΟΣΤΟ ΠΡΩΤΟ*). Use `-feminine` or `-masculine` for *ενότητα* or *τόμος* (*πρώτη*, *πρώτος*). Ancient Greek (`grc`) shares these forms. Ordinals run up to 999.
- **Slavic languages**: default gender matches each language's word for chapter — feminine in Russian and Bulgarian (*Глава первая*, *Глава двадесет и първа*), masculine in Ukrainian and Belarusian (*Розділ перший*, *Раздзел першы*), and neuter in Serbian and Macedonian (*Поглавље прво*, *Поглавје прво*). Override with `-masculine`, `-feminine`, or `-neuter` for other nouns (*Том первый*). Cardinals run up to 999 999; ordinals up to 999.
- **Chinese & Japanese**: Chinese uses `simp-chinese-informal` or `trad-chinese-informal` matching the script of `locale` (一万 / 一萬), prefixing 第 for ordinals. Because Han characters are caseless, all three suffix casings produce the same output.
- **Arabic**: agrees in gender with `-feminine` (`-f`) or `-masculine` (`-m`, default), and supports `-classical` for traditional مائة hundreds (as in Bulaq and Egyptian editions) instead of modern مئة; modifiers combine (`{1:ordinal-f-classical}`). `{1:ordinal}` produces definite nominative ordinals (`الفصل {1:ordinal}` → *الفصل الأول*, *الفصل الحادي عشر*, *الفصل الحادي والعشرون*; `الليلة {1:ordinal-feminine}` → *الليلة الأولى*, *الليلة الحادية عشرة*, *الليلة الحادية والعشرون*, *الليلة المئتان*), using the classical "after" construction above 100 (*الليلة الخامسة والأربعون بعد الثلاثمئة*, *الليلة الحادية بعد الألف*). `{1:words}` outputs cardinals (واحد وعشرون; feminine إحدى عشرة, واحدة وعشرون). Ordinals run up to 9 999 and cardinals up to 99 999; Arabic is caseless, so suffix capitalization has no effect. (Other languages ignore `-classical`, and languages outside Romance/German/Greek/Slavic/Arabic ignore gender modifiers.) Note that design placeholders `{numberWords}` and `{numberOrdinalWords}` always use masculine forms; for a feminine Arabic opener, put the ordinal in the level's `numberingTemplate` and render it via `{number}`.

Inside an advanced design, `{numberWords}` / `{numberWordsLower}` and `{numberOrdinalWords}` / `{numberOrdinalWordsLower}` apply the exact same spelling rules — letting a chapter opener read *Chapter One* while the table of contents stays compact as `1`. Pair with `textTransform: 'uppercase'` for all-caps display labels:

```ts
// Spanish novel: "CAPÍTULO PRIMERO" above the title, "1." in the contents.
{ level: 1, numberingTemplate: '{1}.', span: 'page',
  advancedDesign: { enabled: true, slot: { elements: [
    { kind: 'text', id: 'n', content: 'Capítulo {numberOrdinalWordsLower}', textTransform: 'uppercase', /* … */ },
    { kind: 'text', id: 't', content: '{titleText}', /* … */ },
  ] } } }
```

---

← [Configuration: hyphenation and language](Configuration-Hyphenation-and-Language) · [Configuration: widows, orphans and column balancing](Configuration-Widows-Orphans-and-Balancing) →
