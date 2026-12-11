# Configuration: notes, line numbers, references, contents and index

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-notes-references-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-notes-references-en.mdx) (updated 2026-12-11). Read it on [postext.dev](https://postext.dev/en/docs/configuration-notes-references), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

> **Figure: How Postext links footnotes, margin notes, references, and indexes**
> In-text calls link automatically to footnotes, margin glosses, cross-references, and index page numbers.
>
> *Every note, callout, and index recalculates automatically whenever a single line changes.*

## Footnotes

Footnotes keep commentary and sources close to the text without cluttering the main prose. The `footnotes` property controls where notes cited with `[^id]` land, how they are numbered, and how their markers, rules, and typography look. For the Markdown syntax, see [Document format](Document-Format-Notes-and-References#footnotes).

```ts
interface FootnotesConfig {
  placement?: 'column' | 'chapterEnd' | 'spread'; // Foot of the citing column, end of chapter, or across a vertical spread.
  numbering?: 'chapter' | 'document' | 'page' | 'column' | 'spread'; // Reset per chapter, run continuously, or reset per page / column / spread.
  numberFormat?: string;      // decimal, lower-roman, circled-decimal (①)…
  symbols?: string[];         // Custom sequence used with numberFormat: 'symbols'.
  markerPosition?: 'auto' | 'superscript' | 'inline' | 'side' | 'right'; // Raised, on the baseline, beside a word, or right of a vertical line.
  markerSize?: Dimension;     // Size of inline, side, or right markers; em is relative to surrounding text.
  markerTemplate?: string;    // Pattern wrapping the number: '({n})' produces «(١)».
  noteNumberPosition?: 'auto' | 'superscript' | 'inline'; // Whether the note's own opening number is raised or on the baseline.
  numberGap?: 'en' | 'em';    // Fixed gap after the note's opening number.
  chapterEndAlign?: 'foot' | 'text';   // For chapterEnd: pin notes to the column foot or set directly below the text.
  fontSize?: Dimension;       // Note text size; em is relative to body size.
  lineHeight?: Dimension;     // Note leading; em is relative to note size.
  color?: ColorValue;         // Note color; defaults to body text color.
  textAlign?: TextAlign;      // Defaults to body alignment.
  wordBreak?: 'normal' | 'keep-all'; // Defaults to the document's cjk.wordBreak.
  hangingIndent?: Dimension;  // Indent for a note's turnover lines.
  firstLineIndent?: Dimension; // Indent for a note's first line, including its number.
  spaceBetween?: Dimension;   // Vertical gap between consecutive notes.
  spaceAbove?: Dimension;     // Gap between body text and the separator rule; em is relative to body size.
  spaceBelowRule?: Dimension; // Gap between the separator rule and the first note.
  separator?: {
    enabled?: boolean;        // Draw the separator rule.
    width?: number;           // Rule length as a fraction of column width.
    lineWidth?: Dimension;    // Rule stroke weight.
    color?: ColorValue;       // Defaults to note color.
  };
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `placement` | `'column' \| 'chapterEnd' \| 'spread'` | `'column'` (Japanese vertical books: `'chapterEnd'`) | `'column'` places each note at the foot of the column that cites it, beneath a short rule (in a single-column layout, the foot of the page). `'chapterEnd'` collects all notes for a chapter after its final block in citation order. `'spread'` (傍注, vertical text only) gathers notes from both pages of a spread at the end of its odd page (the left page in a right-bound book) under the rule: notes from the even page wait for the odd page unless placing them there would leave fewer than one line of body text, in which case they stay on the even page with any subsequent notes; if a chapter ends on an even page, waiting notes stay there too. In horizontal text, `'spread'` falls back to `'column'` with an `unknownConfigValue` warning. Since postext 1.16. |
| `numbering` | `'chapter' \| 'document' \| 'page' \| 'column' \| 'spread'` | `'chapter'` (Japanese horizontal books, and column-foot notes in Russian and languages sharing its conventions: `'page'`; with `placement: 'spread'`: `'spread'`; with `numberFormat: 'symbols'` at the column foot: `'page'`) | `'chapter'` restarts at 1 under every level-1 heading and at the start of each document. `'document'` runs continuously through the document and across chapter-by-chapter book builds (`continuationAfter` carries the last value as `continuation.footnoteNumber`). `'page'` restarts on each page and `'column'` in each column (following reading order across columns—the standard 页下注 convention in Chinese books); Postext builds, renumbers by final position, and rebuilds until numbers stabilize (up to three extra passes). Both apply only at the column foot—with `placement: 'chapterEnd'`, notes are always numbered by chapter. `'spread'` restarts on each spread (pages 2–3, 4–5…) in citation order for `placement: 'spread'`. |
| `numberFormat` | `string` | `'decimal'` | Formatting style for both in-text markers and note numbers, accepting any standard numbering spelling: `'decimal'`, `'lower-roman'`, `'lower-alpha'`, `'circled-decimal'` (or `'①'`), `'cjk-decimal'`, `'一'`, and so on. `circled-decimal` falls back to decimal past 50; unknown names fall back to decimal with an `unknownNumberFormat` warning. `'symbols'` (or `'*'`) cycles through `symbols` (* † ‡ § ‖ ¶), then doubles (** †† ‡‡…) and triples them, automatically defaulting to per-page numbering unless `numbering` is set explicitly. Since postext 1.19. |
| `symbols` | `string[]` | `['*', '†', '‡', '§', '‖', '¶']` (Russian and languages sharing its conventions: `['*']`) | Custom symbol sequence for `numberFormat: 'symbols'`, repeated in doubles and triples once exhausted. Note that Google Fonts and Fontsource Latin subsets include * † § ¶ (dagger in `latin-ext`) but omit ‡ and ‖, causing PDFs to render `.notdef` with a `missingGlyph` warning; omit those characters (`['*', '†', '§', '¶']`) or choose a typeface that carries them. Empty strings are stripped, and an empty array restores the default. Since postext 1.19. |
| `markerPosition` | `'auto' \| 'superscript' \| 'inline' \| 'side' \| 'right'` | `'auto'` | `'superscript'` raises both the in-text marker and the note's opening number at a reduced size. `'inline'` sets them on the baseline (in-text at `markerSize`, note number at note size); in vertical text, inline circled markers stand upright in their own cell. `'right'` aligns a reduced marker flush to the right edge of a vertical line, matching Japanese vertical （1） markers (falls back to superscript in horizontal text). `'side'` (合印) sets a compact marker beside the cited word on the ruby side, flush with its last character, taking zero line width so justification is unaffected (reported as `rubyExceedsLeading` if interline space is too tight). `'auto'` resolves to inline for `circled-decimal`, `'right'` in Japanese vertical books, and superscript otherwise. In all modes, markers stay attached to the preceding character and never open a line. |
| `markerSize` | `Dimension` | `1em`; `0.6em` for `'side'`, `0.7em` for `'right'` | Size of inline, side, or right markers, where `em` is relative to the surrounding text (`0.75em` is a typical reduction). Ignored for superscript markers. |
| `numberGap` | `'en' \| 'em'` | `'en'` (Japanese chapter-end notes: `'em'`) | Non-breaking, non-stretching space after a note's opening number: an en space, or a full note em (an ideographic space when the number or note contains CJK text). Since postext 1.16. |
| `markerTemplate` | `string` | `'{n}'` (Japanese vertical books: `'（{n}）'`) | Template wrapping both the in-text marker and the note number, substituting the formatted number (in the document's numeral system) for `{n}`. For example, `'({n})'` produces Arabic parenthesized markers like «(١)». Templates omitting `{n}` fall back to the default. |
| `noteNumberPosition` | `'auto' \| 'superscript' \| 'inline'` | `'auto'` | Controls whether the note's own opening number is raised or set on the baseline at note size. `'auto'` mirrors `markerPosition`. Arabic books typically raise the in-text marker while setting the note's own number inline. |
| `chapterEndAlign` | `'foot' \| 'text'` | `'foot'` | Used with `placement: 'chapterEnd'`. `'foot'` pins notes at the foot of the closing column (leaving spare vertical space between body text and notes, like column footnotes); `'text'` sets them immediately below the final paragraph. |
| `fontSize` | `Dimension` | `0.8em` | Font size for note text (`em` and `rem` are relative to body size). Notes inherit the body typeface and weights. |
| `lineHeight` | `Dimension` | `1.25em` | Leading for note text, where `em` is relative to note size. Notes sit off the baseline grid, stacking upward from the foot of the column while body text above stays locked to the grid. |
| `color` | `ColorValue` | body color | Text color for footnotes. |
| `textAlign` | `TextAlign` | body alignment | Paragraph alignment for footnotes. |
| `wordBreak` | `'normal' \| 'keep-all'` | `cjk.wordBreak` | Controls CJK line-breaking inside notes independently from body text (see [`cjk.wordBreak`](Configuration-East-Asian-Typography#east-asian-typography)). Setting `'keep-all'` keeps quoted CJK phrases (`看月光`) unbroken in English notes without manual word joiners, while body poems still break freely between characters; `'normal'` does the inverse when the document uses `'keep-all'`. Applies to column, chapter-end, and spread notes. Since postext 1.28. |
| `hangingIndent` | `Dimension` | `0` | Indent for second and subsequent lines of a note so turnover lines align cleanly past the note number. |
| `firstLineIndent` | `Dimension` | `0` (Russian and languages sharing its conventions: `1.5em`) | First-line indent for a note, including its opening number. Overridden if `hangingIndent` is set. Since postext 1.100; see [Notes counted by page](Cyrillic-Layout#notes-counted-by-page). |
| `spaceBetween` | `Dimension` | `0` | Extra vertical space between consecutive notes. |
| `spaceAbove` | `Dimension` | `0.5em` | Space between the last line of body text and the separator rule (`em` is relative to body size). With `placement: 'chapterEnd'` and `chapterEndAlign: 'text'`, `spaceAbove` + `spaceBelowRule` sets the total gap between body text and the first note. |
| `spaceBelowRule` | `Dimension` | `0.4em` | Space between the separator rule and the first note. |
| `separator.enabled` | `boolean` | `true` | Draws the rule above each column's footnotes. Setting `false` hides the rule while preserving the vertical spacing. |
| `separator.width` | `number` | `0.3` | Length of the rule as a fraction of the column width (0–1), drawn from the column's start edge. |
| `separator.lineWidth` | `Dimension` | `0.5pt` | Stroke thickness of the rule. |
| `separator.color` | `ColorValue` | note color | Stroke color of the rule. |

```ts
footnotes: {
  fontSize: { value: 7.5, unit: 'pt' },
  lineHeight: { value: 9.5, unit: 'pt' },
  hangingIndent: { value: 0.8, unit: 'em' },
  separator: { width: 0.25, lineWidth: { value: 0.4, unit: 'pt' } },
}
```

**Japanese defaults.** For Japanese documents (`locale: 'ja'`, since postext 1.16), any omitted footnote settings follow JLReq §4.2 automatically. Vertical books place notes at chapter end (`placement: 'chapterEnd'`, 後注), numbered per chapter, with `（{n}）` markers set flush right of the vertical line (`markerPosition: 'right'`, digits upright via `cjk.uprightDigits`), `numberGap: 'em'`, and a 2 em hanging indent. Horizontal books place notes at the foot of the page, numbered per page, with superscript markers. Both draw a rule spanning one-third of the measure (`separator.width: 1/3`). Explicit values always take precedence and are preserved when saving (`stripFootnotesDefaults` compares against the document's own defaults), while Chinese, Arabic, and Latin documents continue using standard defaults. Call `footnoteDocumentDefaults(locale, writingMode, placement?)` to inspect these resolved values. Place markers before sentence-final punctuation (`先生[^1]。`) so the marker stays bound to the preceding character and `。` never opens a line. See [Japanese layout › Notes](Japanese-Layout#notes).

How column-foot notes interact with pagination:

- **Citation and note stay together.** Before committing a line, the layout engine reserves the height of any footnotes cited on that line for the first time (plus the separator rule for the column's first note). If a line and its notes cannot fit, the line moves to the next column together with its paragraph under the usual orphan and widow rules. Because footnotes reduce the column's available text height, column balancing and chapter-closing bands measure only the body text.
- **Stacking and repeat citations.** Multiple notes in a column stack in citation order beneath a single rule. Citing the same note again later reuses its original number without duplicating the note text.
- **Bottom floats.** A bottom float placed after existing footnotes sits above them; footnotes cited after a bottom float sit above the float. On chapter-closing pages where page-wide floats pull up beneath the last text (`layout.hugClosingFloats`), column footnotes move up with the float and remain above it.
- **Callout boxes.** A footnote cited inside an inline, floated, or fixed box goes to the foot of that column if space allows, letting subsequent prose continue above it; if the column is full, the note moves to the foot of the column where prose resumes. A box closing a chapter keeps its footnotes on its own page.
- **Limits.** Footnotes never split across columns—a single note taller than a column will overflow. Markers inside captions, table cells, and headings are not processed and print literally.
- **Output and accessibility.** Canvas, HTML, and PDF renderers all paint the notes, markers, and separator rules. PDFs turn each marker into an internal link to its note; tagged PDFs emit each note as a `Note` structure element with a unique `/ID` registered in `/IDTree` for PDF/UA-1 compliance. In the VDT, notes appear as `VDTBlock` entries with `footnoteNote` set inside `page.floats`, and separator rules appear in `page.footnoteAreas`.
- **Warnings.** `undefinedFootnote` flags a citation with no matching definition (printing the number over an empty note), and `unusedFootnote` flags a definition that is never cited (omitted from output).

Helper exports follow the same resolve/strip pattern as other config sections:

```ts
import { DEFAULT_FOOTNOTES_CONFIG, resolveFootnotesConfig, stripFootnotesDefaults, footnoteDocumentDefaults } from 'postext';

resolveFootnotesConfig(config.footnotes, 'ja', 'vertical-rl'); // fills unset fields with Japanese vertical defaults
```

## Line numbers

Critical editions, poetry anthologies, legal statutes, and classroom texts often number every fifth line in the margin so readers can cite exact passages. The `lineNumbers` property enables margin line numbers for `:::verse` poems or across all body text. Disabled by default, line numbers paint cleanly on each line's baseline in their own size without ever disturbing line breaks or pagination. Since postext 1.23.

```ts
interface LineNumbersConfig {
  enabled?: boolean;        // Off by default.
  count?: 'verse' | 'all';  // Count only :::verse lines, or all body lines.
  interval?: number;        // Print multiples of N.
  numberFirst?: boolean;    // Also print the first counted line after each restart.
  restart?: 'document' | 'chapter' | 'section' | 'page' | 'poem'; // Counter reset boundary.
  startAt?: number;         // Starting number after each restart.
  position?: 'outer' | 'inner' | 'left' | 'right' | 'start' | 'end' | 'side';
  multiColumn?: 'each' | 'gutter' | 'outer-edges'; // Placement on multi-column pages.
  gap?: Dimension;          // Distance from text edge to number; em is relative to number size.
  align?: 'auto' | 'left' | 'right';
  fontFamily?: string;      // Defaults to body family.
  fontSize?: Dimension;     // em is relative to body size.
  fontWeight?: number;      // Defaults to body weight.
  italic?: boolean;
  color?: ColorValue;       // Defaults to body color.
  format?: string;          // decimal, lower-roman, arabic-indic, 一…
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `false` | Turns margin line numbering on. Vertical documents (`layout.writingMode: 'vertical-rl'`) do not support line numbers and emit a `lineNumbersUnsupported` warning if enabled. |
| `count` | `'verse' \| 'all'` | `'verse'` | `'verse'` counts logical lines inside `:::verse` blocks: wrapped turnover lines and blank stanza breaks are skipped, and classical Arabic poems count one line per bayt (skipping the second line of a staggered bayt). `'all'` counts every rendered line of body paragraphs, list items, blockquotes, and verse in reading order—page by page, column by column, top to bottom. |
| `interval` | `number` | `5` | Prints numbers that are multiples of this interval (5, 10, 15…). A poem starting at line 37 prints 40, 45, and so on. Individual poems can override this via `interval=N` on the fence. |
| `numberFirst` | `boolean` | `false` | Always prints the first counted line after each restart, even if it is not a multiple of `interval`. |
| `restart` | `'document' \| 'chapter' \| 'section' \| 'page' \| 'poem'` | `'poem'` with `count: 'verse'`, `'page'` with `count: 'all'` | Where the counter resets: never (`'document'`, running continuously across book chapters), at level-1 headings (`'chapter'`), at level-1 or level-2 headings (`'section'`), on every page (`'page'`), or at every `:::verse` block (`'poem'`). You can also reset the counter anywhere using `lineStart=N` on a poem fence or `lines=N` on a `:::numbering` directive. |
| `startAt` | `number` | `1` | Initial line number assigned after each restart. |
| `position` | `'outer' \| 'inner' \| 'left' \| 'right' \| 'start' \| 'end' \| 'side'` | `'outer'` | Margin side holding the numbers. `'outer'` sits away from the spine (right on odd pages, left on even pages; mirrored in right-bound books), while `'inner'` sits toward the spine. `'left'` and `'right'` stay fixed on every page. `'start'` and `'end'` follow reading direction (`'start'` is right in RTL books). `'side'` places numbers in the side column of a `'oneAndHalf'` layout with `layout.sideColumnRole: 'floats'`, flush against the edge next to body text (ignoring `gap`), falling back to `'outer'` on pages without a side column. |
| `multiColumn` | `'each' \| 'gutter' \| 'outer-edges'` | `'outer-edges'` | Placement on pages with two or more columns. `'outer-edges'` places the first column's numbers to its left, the last column's to its right, and inner columns per `'each'`. `'gutter'` places numbers inside column gutters (right of the first column, left of the others). `'each'` places every column's numbers on its `position` side. |
| `gap` | `Dimension` | `1em` | Horizontal clearance between the text column and the line number (`em` is relative to the number's own size). |
| `align` | `'auto' \| 'left' \| 'right'` | `'auto'` | `'auto'` aligns numbers toward the text (right-aligned in a left margin, left-aligned in a right margin). `'left'` and `'right'` align numbers within the width of the widest number on the page. |
| `fontFamily` | `string` | body family | Typeface for line numbers; loaded and embedded like any other font family. |
| `fontSize` | `Dimension` | `0.8em` | Size of line numbers (`em` is relative to body size). |
| `fontWeight` | `number` | body weight | Font weight for line numbers. |
| `italic` | `boolean` | `false` | Sets line numbers in italics. |
| `color` | `ColorValue` | body color | Color of line numbers; palette-linked colors automatically follow part and section palettes. |
| `format` | `string` | decimal | Formatting style using any of the [numbering format spellings](Configuration-Page-and-Layout#numbering-format-spellings) (`'lower-roman'`, `'arabic-indic'`, `'一'`…). Decimal output honors the document's `numerals` setting; unknown names fall back to decimal with an `unknownNumberFormat` warning. |

```ts
lineNumbers: {
  enabled: true,
  count: 'verse',
  interval: 5,
  restart: 'document',          // continuous numbering across the whole book
  position: 'outer',
  fontSize: { value: 0.75, unit: 'em' },
  italic: true,
}
```

What gets counted—and what does not:

- **Always excluded:** headings, captions, tables, figures, display math, design-slot text (openers, running heads), footnotes and chapter-end notes, tables of contents, index and bibliography entries, and blank pages.
- **Callouts and prose:** Callout text is skipped by default, as is prose under `count: 'verse'`—unless its paragraph style sets `lineNumbers: true`. Conversely, any paragraph style with `lineNumbers: false` is never counted (see [Paragraph styles](Configuration-Styles#paragraph-styles)).
- **Per-poem overrides:** A `:::verse` fence supports `numbered=false` (skip counting), `lineStart=N` (reset to N), and `interval=N`. Anywhere in the manuscript, `:::numbering{lines=N}` resets the next counted line to N. See [Document format › `:::verse`](Document-Format-Directives#verse) and [`:::numbering`](Document-Format-Directives#numbering).

In chapter-by-chapter book builds, `restart: 'document'` threads the counter between chapters via `continuation.lineNumber`. For verse, `continuationAfter` derives the count directly from the text; for `count: 'all'`, line counts depend on layout, so the host forwards `lastLineNumber` from the previous chapter's document (just as the Sandbox does).

When `position: 'side'` shares a side column with side boxes, captions, or figures, any overlapping line number is still painted without shifting either element, and the build emits a `lineNumberOverlap` warning pointing to the affected line.

**Output and accessibility.** Canvas, PDF, HTML, and fixed-layout EPUB render all configured line numbers. Tagged PDFs mark them as layout artifacts with empty `/ActualText` so copy-paste and text extraction flow cleanly across lines; HTML output applies `aria-hidden` and excludes them from selection and copy. Because reflowable EPUBs break lines dynamically on the reader's device, they keep line numbers only for verse, emitting an `aria-hidden` `pt-line-number` span in the stanza's start margin beside each numbered line. In the VDT, each page exposes `page.lineNumbers` (blocks flagged `artifact`) and `page.lineNumberMarks` (`number`, `label`, `columnIndex`, `blockId`, `lineIndex`), while the document records `lastLineNumber`.

**Current limitations:** vertical writing mode, cross-references resolving to line numbers, footnotes keyed to line numbers, and line numbering inside table cells, captions, or code blocks are not supported.

In the Sandbox, these controls live under **Line numbers** in the Design panel. Programmatic helpers resolve unset typography fields from the resolved body text:

```ts
import { DEFAULT_LINE_NUMBERS_CONFIG, resolveLineNumbersConfig, stripLineNumbersDefaults } from 'postext';

resolveLineNumbersConfig(config.lineNumbers, resolvedBodyText); // unset font, weight, and color inherit from body text
```

## Cross-references

Cross-references keep every mention of a chapter, section, figure, or page accurate as your manuscript evolves. The `crossRefs` property controls the phrasing wrapped around a [cross-reference](Document-Format-Notes-and-References#cross-references-and-anchors) number or page label, as well as the default style when a `:ref` omits `style=`.

Each template places `{n}` where the resolved number belongs; if `{n}` is omitted, Postext appends the number after a non-breaking space (`"§"` produces *§ 3.2*). Unset templates automatically follow the document language: *chapter / section / p.* in English, *capítulo / sección / pág.* in Spanish, `第{n}章` / `第{n}节` / `第{n}页` in Chinese, `第{n}章` / `{n}節` / `{n}ページ` in Japanese, `الفصل {n}` / `القسم {n}` / `ص {n}` in Arabic, and native equivalents for French, German, Italian, Portuguese, Catalan, Dutch, Greek, and Cyrillic languages (*глава / раздел / с.* in Russian).

```ts
interface CrossRefsConfig {
  chapter?: string;  // Phrase wrapping a level-1 heading's number: "chapter {n}".
  section?: string;  // Phrase wrapping any other heading's number: "section {n}".
  page?: string;     // Phrase wrapping a page number: "p. {n}".
  defaultStyle?: 'default' | 'number' | 'title' | 'page'; // Fallback when :ref omits style=.
  breakLabels?: boolean; // Allow multi-word reference labels to wrap at spaces.
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `chapter` | `string` | by language | Template for references to level-1 headings, such as `"chapter {n}"`. If the heading's own numbering template already includes a prefix word (such as `Chapter {1}` or `第{1:一}章`), it prints as is without duplicating the word. |
| `section` | `string` | by language | Template for references to level 2–6 headings, such as `"section {n}"` or `"§ {n}"`. |
| `page` | `string` | by language | Template for page references (`style=page`), such as `"p. {n}"` or `"page {n}"`. |
| `defaultStyle` | `'default' \| 'number' \| 'title' \| 'page'` | `'default'` | Output chosen when a `:ref` to a heading or anchor omits `style=`. Under `'default'`, numbered headings print their label and number, unnumbered headings print their title, and anchors print their text. Explicit `style=` attributes always win, and figure or table references are unaffected. |
| `breakLabels` | `boolean` | `true` | Allows lines to wrap at spaces inside word-based reference labels—including `[words]{#id}` anchors, heading or callout titles, and `text="…"` overrides (on figures and tables as well). Spaces justify naturally with the line, the entire phrase stays a single clickable link, and words inside the label are not hyphenated. Numbers, Roman numerals, and single letters stay glued to the preceding word (`Fig. 1a`, `plate IV`), while numeric or page labels (*section 3.2*, *p. 112*, *Fig. 1.7*, *Theorem 2*) never break even with a regular space in their template. Setting `false` treats every label as an unbreakable unit (matching postext 1.27 and earlier); configurations saved before `configVersion` 12 containing references automatically load with `false` so existing line breaks stay intact (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)). |

Cross-references inherit their color, weight, and slant from `bodyText.referenceColor`, `referenceBold`, and `referenceItalic`.

## Citations

Academic monographs, textbooks, and essays rely on strict citation conventions. The `citations` property selects your CSL citation style and controls how inline markers, note citations, and the generated bibliography are formatted. Formatting is powered by `postext-citeproc`; for the Markdown citation syntax, see [Citations and bibliography](Document-Format-Notes-and-References#citations-and-bibliography).

> [Switch between APA, Chicago, IEEE, or Vancouver in one setting (2/3)](https://youtu.be/0wfe_PCLIuo) · 3:48

```ts
interface CitationsConfig {
  style?: string;          // 'apa', 'ieee', 'chicago-notes-bibliography'… or 'custom'
  customStyle?: string;    // Full CSL XML string, used when style is 'custom'
  locale?: string;         // CSL locale; defaults to the document language
  link?: boolean;          // Link citations to their bibliography entries
  marker?: 'style' | 'brackets' | 'parentheses' | 'superscript' | 'corner';
  collapseRanges?: boolean;
  notes?: 'footnote' | 'warichu';
  numbering?: 'book' | 'chapter';
  hyphenateNames?: boolean; // false prevents hyphenating cited author surnames
  bibliography?: {
    title?: string;        // unset: localized default; '' or ' ': no title
    scope?: 'book' | 'chapter';
    auto?: boolean;
    fontSize?: Dimension;
    lineHeight?: Dimension;
    hangingIndent?: Dimension;
    entrySpacing?: Dimension;
    labelWidth?: Dimension;
    labelAlign?: 'left' | 'right';
    doi?: 'link' | 'text' | 'hide';
    includeUncited?: boolean;
    groupByLanguage?: boolean;
  };
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `style` | `string` | `'apa'` | A bundled CSL style ID (see [Styles](Document-Format-Notes-and-References#styles)) or `'custom'`. The style determines author/date formatting, sorting, punctuation, and whether citations render inline or as notes. |
| `customStyle` | `string` | — | Full contents of a custom `.csl` XML file, used when `style` is `'custom'`. In the Sandbox, you can upload a `.csl` file directly. |
| `locale` | `string` | document language | CSL locale used for localized terms and conjunctions (`en-US`, `es-ES`, `zh-CN`, `zh-TW`, `ja-JP`, `ru-RU`, `uk-UA`, `bg-BG`, `sr-Cyrl-RS`, `mn-MN`…). For example, a Japanese document defaults to `ja-JP`, joining two narrative authors with と and abbreviating more with ほか. |
| `link` | `boolean` | `true` | Links each in-text citation directly to its entry in the bibliography (PDF internal links, HTML anchors, and clickable navigation in the Sandbox). |
| `marker` | `'style' \| 'brackets' \| 'parentheses' \| 'superscript' \| 'corner'` | `'style'` | Marker enclosure for numbered citation styles: use the CSL style's native format, `[1]`, `(1)`, superscript, or `〔1〕` (set upright in vertical text). Any locator follows the number. |
| `collapseRanges` | `boolean` | `true` | Compresses consecutive citation numbers into ranges—`1–3` in standalone markers or `[2]–[4]` in IEEE. Set to `false` to list every number individually. |
| `notes` | `'footnote' \| 'warichu'` | `'footnote'` | How note-based styles render citations: as standard footnotes (governed by `footnotes` placement, numbering, and styling) or as inline two-row warichu notes (夹注). |
| `numbering` | `'book' \| 'chapter'` | `'book'` | Counts citations continuously across the book or resets per chapter (at each document and each level-1 heading after a citation). In `'chapter'` mode, numbered styles restart from 1 per chapter—works cited in multiple chapters get each chapter's number—and note styles give full citations on first mention in each chapter. Pairs naturally with `bibliography.scope: 'chapter'`. |
| `hyphenateNames` | `boolean` | `true` | Allows the hyphenation dictionary to break cited authors' names. Setting `false` protects the surnames of every author, editor, and translator in your bibliography—as well as single-string institutional names—wherever they appear capitalized in citations, body prose, or the bibliography, preventing awkward breaks like `(Lup-`. Compound names are protected part by part, and matching is case-sensitive (an author named Baker does not stop lowercase `baker` from hyphenating). See [Words kept whole](Configuration-Hyphenation-and-Language#words-kept-whole). |
| `bibliography.title` | `string` | by language | Bold paragraph heading inserted above the bibliography. Set to an empty or blank string to omit it—useful when you place your own Markdown heading above `:::bibliography`. |
| `bibliography.scope` | `'book' \| 'chapter'` | `'book'` | Prints a single bibliography for the entire book or separate bibliographies per chapter. In multi-chapter documents, each H1 starts a fresh chapter scope; with `auto: true`, chapters without an explicit `:::bibliography` append their list automatically at chapter end. |
| `bibliography.auto` | `boolean` | `true` | Automatically appends the bibliography at the end of the text (or final chapter for book-wide lists) when no `:::bibliography` directive is present. |
| `bibliography.fontSize` | `Dimension` | `0.9em` | Font size for bibliography entries (`em` is relative to body size). |
| `bibliography.lineHeight` | `Dimension` | body leading | Line height for bibliography entries. |
| `bibliography.hangingIndent` | `Dimension` | `2em` | Hanging indent applied to turnover lines of unnumbered bibliography entries. |
| `bibliography.entrySpacing` | `Dimension` | `0.3em` | Vertical spacing between bibliography entries. |
| `bibliography.labelWidth` | `Dimension` | longest label | Column width reserved for labels in numbered bibliographies: every entry's text begins at this offset on both its first and turnover lines so labels like `9.` and `10.` align cleanly, while staying part of the entry text. |
| `bibliography.labelAlign` | `'left' \| 'right'` | `'left'` | Horizontal alignment of numbered labels inside `labelWidth`: flush left, or flush right against the text column so `9.` and `10.` line up on their periods. |
| `bibliography.doi` | `'link' \| 'text' \| 'hide'` | `'link'` | Renders DOIs and URLs as clickable links, plain text, or omits them completely. |
| `bibliography.includeUncited` | `boolean` | `false` | Includes every work in your reference database even if never cited in prose (equivalent to `nocite: "@*"`). |
| `bibliography.groupByLanguage` | `boolean` | `false` | Lists Chinese, Japanese, and Korean works first, followed by entries in other scripts. Applies to author-date and author-page styles only; numbered bibliographies always preserve citation order. |

## Links in print

A Markdown link written `[text](https://…)` stays clickable across digital outputs—the Sandbox canvas, PDF, HTML, EPUB, SCORM, and Folio—but on paper, its destination disappears unless you surface it explicitly. The `links` property lets you reveal web addresses in print as parenthetical URLs, footnotes, or scannable QR codes without changing a single word of your Markdown. For link syntax, see [Document format](Document-Format-Notes-and-References#links-in-print). Since postext 1.65.

```ts
interface LinksConfig {
  print?: 'none' | 'inline' | 'notes'; // Hide URL, append in parentheses, or emit a footnote.
  show?: 'url' | 'qr' | 'both';        // For print: 'notes': what the footnote contains.
  urlDisplay?: 'full' | 'short';       // short omits https://, leading www., and trailing /.
  repeat?: 'every' | 'first';          // first reuses the earlier note when a URL repeats in a chapter.
  visibleUrls?: 'skip' | 'note';       // Handling for links whose visible text is already the URL.
  qr?: {
    size?: Dimension;                  // Side length of the QR code including its quiet zone.
    errorCorrection?: 'L' | 'M' | 'Q' | 'H';
    quietZone?: number;                // Light border modules around the code (0–8).
    color?: ColorValue;                // Defaults to footnote color.
    side?: 'start' | 'end';            // Side of the footnote where the QR code sits.
    gap?: Dimension;                   // Gap between QR code and note lines; em is relative to note size.
  };
  style?: LinkStyleConfig;             // Visual styling of link text (see below).
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `print` | `'none' \| 'inline' \| 'notes'` | `'none'` | `'none'` prints only the link text. `'inline'` appends the URL in parentheses right after the link text, matching surrounding emphasis; the URL itself remains clickable and wraps cleanly at URL break points. `'notes'` inserts a footnote marker after the link text and generates a footnote containing the URL, a QR code, or both (controlled by `show`). Link notes share numbering, placement, formatting, and styling with standard `[^id]` footnotes. |
| `show` | `'url' \| 'qr' \| 'both'` | `'url'` | Used with `print: 'notes'`: prints the URL, a scannable QR code, or both. When a QR code is present, note lines flow beside it and the note expands to at least the code's height. Vertical text always prints the URL without a QR code. |
| `urlDisplay` | `'full' \| 'short'` | `'full'` | Controls printed URL verbosity. `'short'` strips `https://` or `http://`, any leading `www.`, and a trailing `/` (`https://www.example.com/` prints as `example.com`), while preserving the full target behind the clickable link. |
| `repeat` | `'every' \| 'first'` | `'every'` | Used with `print: 'notes'`. `'every'` generates a fresh note for each link; `'first'` reuses the footnote number of the first mention within the same chapter (resetting at each level-1 heading) without duplicating the note. |
| `visibleUrls` | `'skip' \| 'note'` | `'skip'` | Controls links whose visible text already equals their URL, such as `[https://example.com](https://example.com)`. `'skip'` leaves them untouched—except under `show: 'qr'` or `'both'`, where a note is still created for the QR code. `'note'` processes them like any other link. |
| `qr.size` | `Dimension` | `15mm` | Side length of the QR code, quiet zone included, capped at 40 % of the column width. Keep individual modules at least 0.33 mm wide for reliable phone scanning—longer URLs produce denser grids and benefit from a larger size. |
| `qr.errorCorrection` | `'L' \| 'M' \| 'Q' \| 'H'` | `'M'` | Minimum QR error-correction level. The encoder automatically upgrades it whenever the URL leaves spare capacity at the same module count. |
| `qr.quietZone` | `number` | `1` | Width of the light border around the QR code, in modules (0–8). A single module is typically plenty on paper because the surrounding page margin and `qr.gap` extend the clear zone. |
| `qr.color` | `ColorValue` | note color | Color of the dark QR modules (defaults to `footnotes.color`). Keep high contrast against the paper background. |
| `qr.side` | `'start' \| 'end'` | `'end'` | Which side of the footnote lines the QR code sits on: line end (right in LTR text) or line start, aligned with the note's first line. |
| `qr.gap` | `Dimension` | `1em` | Horizontal space between the QR code and the footnote text (`em` is relative to note size). |

A typical print edition bridging readers to the web with compact URLs and QR codes:

```ts
links: {
  print: 'notes',
  show: 'both',
  urlDisplay: 'short',
  repeat: 'first',
  qr: { size: { value: 18, unit: 'mm' } },
}
```

- **Eligible links:** Only `http:` and `https:` links are expanded. `mailto:`, `tel:`, and internal book links print as written. Bare URLs are already visible in text and are left untouched. An autolink (`<https://…>`, read since postext 1.119) is a link whose text equals its URL, so `visibleUrls` applies to it.
- **Eligible contexts:** Paragraphs, list items, blockquotes, and callout boxes. Headings (which feed tables of contents and running heads) and bibliography entries (governed by `citations.bibliography.doi`) are left untouched. Links inside footnotes always print their URL in parentheses regardless of `print`, because a footnote cannot generate another footnote.
- **Single-source editions:** Keep `print: 'none'` in your digital config and enable `print: 'notes'` with `show: 'both'` in your print config—the Markdown stays identical across both editions.
- **PDF output:** QR codes render as crisp vectors wrapped in clickable links. In tagged PDFs, each code is emitted as a `Figure` inside a `Link` with the URL as alternative text.

### Link style

`links.style` colors and underlines clickable link text across chosen outputs. Because it only affects painting—never glyph widths or metrics—every output shares the exact same pagination and line breaks. A common pattern is coloring and underlining links in interactive formats (HTML, EPUB, SCORM) while letting paper rely on `print: 'notes'`. Since postext 1.68.

```ts
interface LinkStyleConfig {
  color?: ColorValue;                                  // Defaults to surrounding text color.
  underline?: 'none' | 'solid' | 'dotted' | 'dashed';
  underlineColor?: ColorValue;                         // Defaults to link color.
  outputs?: ('canvas' | 'folio' | 'pdf' | 'html' | 'epub' | 'scorm')[];
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `style.color` | `ColorValue` | text color | Color of link text. When unset, links keep the surrounding text color (including bold or italic color overrides). Palette-linked colors follow part and section palettes. |
| `style.underline` | `'none' \| 'solid' \| 'dotted' \| 'dashed'` | `'none'` | Underline style drawn beneath link text. |
| `style.underlineColor` | `ColorValue` | link color | Color of the underline, falling back to `style.color` and then surrounding text color. |
| `style.outputs` | `('canvas' \| 'folio' \| 'pdf' \| 'html' \| 'epub' \| 'scorm')[]` | `['html', 'epub', 'scorm']` | Outputs where link styling is painted: the Sandbox canvas, Folio, PDF, HTML viewer / `renderToHtml`, EPUB, and SCORM. Unlisted outputs set links in surrounding text style; an empty array disables styling everywhere. |

Combine print QR notes with styled digital links in one configuration:

```ts
links: {
  print: 'notes',
  show: 'qr',
  style: {
    color: { hex: '#1a5fb4', model: 'hex' },
    underline: 'solid',
  },
}
```

- **Scope:** Applies to every Markdown link (`http:`, `https:`, `mailto:`, `tel:`, and internal anchors). Citations linked to bibliography entries, `:ref` cross-references, and index page numbers retain their own dedicated colors.
- **Underline geometry:** Drawn 0.13 em below the baseline at 0.06 em thickness across both words and spaces, continuing cleanly across line breaks. Vertical text applies link color without underlines.
- **No weight or italic changes:** Bold and italic are intentionally excluded from `links.style` because changing character widths would break shared pagination across outputs.
- **Custom hosts:** Hosts rendering pages directly specify the target output via `renderPageToCanvas(page, doc, canvas, { output: 'folio' })` or `renderToHtml(doc, { output: 'epub' })` (the built-in PDF, EPUB, and SCORM writers pass their output automatically). Call `linkStyleFor(doc.config.links, output)` to resolve the active style or `undefined`.
- **Reflowable EPUB:** Without a configured style, links keep standard browser underlines in body text color. Including `'epub'` in `outputs` writes your link color and underline style into the EPUB stylesheet.

Programmatic helpers match the rest of the configuration API:

```ts
import { DEFAULT_LINKS_CONFIG, resolveLinksConfig, resolveLinkStyleConfig, linkStyleFor, stripLinksDefaults } from 'postext';
```

## Table of contents

The `toc` property styles everything generated by a `:::toc` directive (see [Document format](Document-Format-Directives#toc)). Because entries are built directly from the document's **outline**—every heading with its number and printed page label, plus every `:::part`—renaming a chapter, moving it across parts, or editing its author metadata updates the contents automatically.

Each entry lays out a dedicated number column, the heading title, an optional dot leader, and the right-aligned page label, followed optionally by a subtitle line. Part dividers render using your custom `parts.design` layout.

> [Automatic tables of contents and numbering without broken folios (1/4)](https://youtu.be/R000j4XgIpM) · 4:20

```ts
const config: PostextConfig = {
  toc: {
    levels: [{ level: 1, fontWeight: 700, color: { hex: '#00507b', model: 'hex' }, numberWidth: { value: 7.4, unit: 'mm' } }],
    unnumbered: { color: { hex: '#000000', model: 'hex' } },
    pageNumber: { fontWeight: 400, width: { value: 8, unit: 'mm' } },
    leader: { char: '.', gap: { value: 1, unit: 'mm' } },
    subtitle: { enabled: true, attr: 'author', italic: true, fontSize: { value: 8.5, unit: 'pt' } },
    parts: {
      height: { value: 23, unit: 'pt' },
      marginTop: { value: 11.5, unit: 'pt' },
      design: { elements: [/* a band box, 'SECTION {number}', '{titleText}', '{pageNumber}' */] },
    },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `levels` | `TocLevelConfig[]` | level 1 | Heading levels included in the contents and their entry typography: `fontFamily`, `fontSize`, `lineHeight` (defaults to body leading so entries lock to the baseline grid), `fontWeight`, `italic`, `color`, `indent` (for the whole entry), `numberWidth` / `numberGap` (column reserved before the title; numbers align right, and any label wider than `numberWidth`—such as `الفصل الحادي عشر` or `Chapter 12`—widens the column for that level automatically), `numberFontFamily`, `numberFontSize`, `numberFontWeight`, `numberColor`, `marginTop`, and `marginBottom`. Unset fields inherit from body text. Numbers sit on the baseline of the title's first line across canvas, HTML, and PDF regardless of typeface or size (prior to postext 1.4 they centered on x-height like bullets). Custom renderers can read this baseline from `bulletBaselineY` on the entry block, while `bulletY` retains the 1.4 em-box midpoint for backward compatibility. |
| `unnumbered` | `TocEntryStyleConfig` | — | Style overrides for headings with `numbered: false` (such as a preface). They omit the number column and start flush at the level's `indent`. |
| `pageNumber` | object | level-1 face, body weight | Controls `fontFamily`, `fontSize`, `fontWeight`, `italic`, `color`, and `width` (default `2em`) for the right-aligned page label column at the trailing edge. |
| `leader` | object | `{ enabled: true, char: '.', gap: 0.5em }` | Repeats `char` across the gap between the title and the page number (use `'. '` for open dot leaders), right-aligned so dots stack cleanly in vertical columns; `gap` sets the minimum clearance between the title and the first dot. Postext measures the full repeated run in its actual typeface—so fonts with wide kerning between periods never collide with page numbers (prior to postext 1.4, dot counts were estimated from a single character). Titles wrap early enough to protect the page number column, and leaders require at least three characters (fewer are suppressed so a lone dot never looks like a stray period). In tagged PDFs, leader dots are marked as artifacts and excluded from extracted text. Body text uses the same leaders on [tab stops](Configuration-Text#tab-stops). |
| `leader.color`, `fontFamily`, `fontSize`, `fontWeight` | `ColorValue`, `string`, `Dimension`, `number` | the page number's | Styles the leader independently from the page number (since postext 1.52)—ideal for delicate tinted dots. Omitted fields inherit from the page number on entry rows (with `fontSize` in `em` relative to that size) and also carry into a part row's `{leader}` unless overridden by `parts.leader`. |
| `subtitle` | object | `{ enabled: false, attr: 'author' }` | Adds a secondary line below each entry sourced from a heading attribute (`attr`, such as chapter authors), with its own `fontFamily`, `fontSize`, `fontWeight`, `italic` (default `true`), `color`, and extra `indent`. Inherits the entry's leading and never orphans away from its title. |
| `parts.enabled` | `boolean` | `true` | Includes part divider rows in the table of contents. |
| `parts.breakBefore` | `boolean` | `false` | Starts a fresh page before every part row after the first so each part lists its chapters on its own page. Inside a composed-page frame that can flow onward, breaks the frame there. Since postext 1.43. |
| `parts.design` | `DesignSlot` | empty | Custom design slot sized to column width × `height`. Supports `{number}`, `{numberDecimal}`, `{numberRoman}`…, `{titleText}`, and `{pageNumber}` (resolving to the part opener's page label, or—when `parts.page: false`—the first content page where that part's running heads begin; in chapter-by-chapter builds, a part fence closing a chapter points to the first content page of the following chapter). Palette-linked colors automatically resolve from each part's `palette`. If left empty, renders `{number} {titleText}` (joined by the H1 `numberSeparator`) and the page number in level-1 typography. Inside a single text element, `{leader}` draws the contents leader between preceding and following text (for example, `{number} {titleText}{leader}{pageNumber}`), expanding `auto` width to the container edge, truncating overly long titles rather than the page number, and leaving clean space when `leader.enabled: false`. Ignored outside part rows and in vertical layouts; leader dots are excluded from tagged PDF and HTML text extraction. |
| `parts.leader` | object | — | Typography overrides for a part row's `{leader}`: `color`, `fontFamily`, `fontSize` (`em` relative to the element's size), and `fontWeight`, layered field by field over `leader` and falling back to the text element itself. Since postext 1.52. If you want the page number in a separate element (for a distinct font or badge), split the row into three elements: the title anchored left, the page number anchored right, and a standalone `{leader}` element anchored `{ to: '#title', edge: 'right-of' }` with `width: { to: '#page', edge: 'left' }` so dots always stop `leader.gap` short of the page number. |
| `parts.height`, `marginTop`, `marginBottom` | `Dimension` | `2em`, `0`, `0` | Row height and vertical margins. Because `em` is relative to body font size, the default `2em` equals twice the body size—not two body lines (19 pt for 9.5/13.5 pt body text). To match two exact grid lines, specify the height in `pt` (such as `27pt`). |
| `groups.keepTogether` | `boolean` | `false` | Keeps each logical contents group intact in a single column or page—a head row (configured via `groups.head`) plus all entries beneath it up to the next equal or higher head. If a group will not fit, the entire block moves to the next column or page (pulling any preceding contents heading along with the first block). Groups taller than a full column split only once the head and at least `groups.minEntriesAfterHead` entries fit, repeating the head row in subsequent columns (`groups.continuation`) and emitting a `tocGroupSplit` warning (see [Warnings in the document](Programmatic-Usage#warnings-in-the-document)). Can be overridden per directive with `:::toc{keep="…"}` (see [Document format](Document-Format-Directives#toc)). Since postext 1.34. |
| `groups.head` | `'part'` \| `1`…`6` | `'part'` | Defines what starts a group: a part row (`'part'`, grouping a part with its chapters) or a heading level (`1` groups a chapter with its sections, requiring `levels` or `:::toc{levels="1-2"}` to include those sections). When set to a heading level, any part row immediately preceding the head moves with the group so it is never stranded at the foot of a column; higher-rank entries stand alone, and heads with no children form no group. Invalid values fall back to `'part'` with a warning. |
| `groups.minEntriesAfterHead` | `number` | `2` | Minimum entries that must remain beneath a group head before splitting across columns; if fewer fit, the entire group moves to the next column. Setting `0` allows a head to close a column alone. |
| `groups.continuation` | object | `{ enabled: true }` | Controls the repeated head row placed at the top of each continuation column when a group splits: prints the head's number and title followed by `mark` in italics, without leader or page number (in custom part rows, `mark` appends to `{titleText}` in the design's own typography and `{pageNumber}` is blank). `mark` defaults to the document language's continuation suffix: *(cont.)* in English, Spanish, Catalan, and Portuguese, *(suite)* in French, *(Forts.)* in German, *(segue)* in Italian, *（续）* in Chinese, *（続き）* in Japanese, *(تابع)* in Arabic, *(συνέχεια)* in Greek, and *(продолжение)* in Russian (wide opening characters set flush without a leading space). Repeated heads are excluded from EPUB navigation and reflowable TOCs. Set `enabled: false` to split without repeating heads. |
| `lists` | `Record<string, TocListConfig>` | — | The look of the lists of resources `:::toc{of="…"}` prints, by resource type ID. See [Lists of figures and tables](#lists-of-figures-and-tables) below. Since postext 1.119. |

### Lists of figures and tables

`toc.lists` styles the lists of figures, tables, and other numbered resources (see [Document format › Lists of figures and tables](Document-Format-Directives#lists-of-figures-and-tables)), one entry per resource type ID. Each entry takes the fields of a contents level (`fontFamily`, `fontSize`, `fontWeight`, `italic`, `color`, `lineHeight`, `indent`, `numberWidth`, `numberGap`, the `number…` typography, `marginTop`, `marginBottom`), and any field left unset falls back to the first contents level, except `numberWidth`, which defaults to `2.5em` so numbers like *10.12* fit. A type with no entry takes the same fallback. Two fields are the list's own:

- **`label`**: `'number'` (default) prints the number alone in the number column; `'prefixed'` prints the type's caption prefix before it (*Figure 1.2*), which usually wants a wider `numberWidth`.
- **`caption`**: `'full'` (default) prints the whole caption when the resource has no short caption (`listCaption`); `'sentence'` prints its first sentence.

```ts
const config: PostextConfig = {
  toc: {
    lists: {
      figure: { caption: 'sentence', fontSize: { value: 9, unit: 'pt' } },
      table: { label: 'prefixed', numberWidth: { value: 5.5, unit: 'em' } },
    },
  },
};
```

The page numbers, leader, and `keep` groups of the lists follow `toc.pageNumber`, `toc.leader`, and `toc.groups`, like the contents. In the Sandbox, **Headings & contents → Contents → Lists of resources** holds one card per type.

All page labels reflect the document's actual printed folios. In single-document builds, `buildDocument()` automatically runs extra layout passes (up to three) until table-of-contents page numbers stabilize. In chapter-by-chapter book builds, the host supplies the whole book's outline via `PostextContent.outline`—combining `contentOutline()` (headings and parts parsed from source) with `outlineFromDoc()` (live page labels from laid-out chapters)—and rebuilds the contents chapter whenever `outlineKey()` changes. Every heading outline entry includes both its formatted `number` and, for numbered headings, its raw numeric `counter` (after any `startAt` offset), ready for sidebar chapter lists in host applications.

## Back-of-book index

The `index` property controls everything generated by a `:::index` directive (see [Document format](Document-Format-Notes-and-References#back-of-book-index)). Terms marked with `:index[…]` and `:index{term="…"}` are automatically collated, grouped under script-appropriate headings—letters in alphabetic scripts, pinyin initials or stroke counts in Chinese, or gojūon rows in Japanese (see `groupBy`)—and paired with their exact page numbers. Sub-entries indent cleanly by level, while wrapped lines hang by `turnoverIndent` so they can never be mistaken for a sub-entry.

```ts
const config: PostextConfig = {
  headingStyles: [
    // Set the index in two columns under its own unnumbered heading.
    { id: 'index', numbered: false, layout: { layoutType: 'double', gutterWidth: { value: 6, unit: 'mm' } } },
  ],
  index: {
    fontSize: { value: 8.5, unit: 'pt' },
    lineHeight: { value: 11, unit: 'pt' },
    rangeFormat: 'chicago',
    groups: { fontFamily: 'Source Sans 3', fontWeight: 700, color: { hex: '#8a1c1c', model: 'hex' } },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily`, `fontSize`, `lineHeight`, `fontWeight`, `color` | — | the body text | Base typography for index entries. Every line in the index—including group headings—sets on `lineHeight` using its own tight rhythm rather than snapping to the body baseline grid. |
| `indent` | `Dimension` | `1em` | Indentation step added for each sub-entry level. |
| `turnoverIndent` | `Dimension` | `2em` | Additional hanging indent for wrapped continuation lines, measured beyond the entry's own level indent. |
| `entrySpacing` | `Dimension` | `0` | Extra vertical space inserted above each top-level main entry. |
| `separator`, `locatorSeparator`, `rangeSeparator` | `string` | `', '`, `', '`, `'–'`; the first two `'، '` in Arabic script | Punctuation placed between a term and its first page number, between separate page numbers, and between the bounds of a page range. |
| `mergeRanges` | `boolean` | `true` | Collapses consecutive pages within the same numbering format into ranges (`12, 13, 14` becomes `12–14`). Principal entries marked `main` are never merged into ranges. |
| `rangeFormat` | `'full' \| 'chicago'` | `'full'` | Formats the second number in a page range either in full (`234–237`) or elided according to *The Chicago Manual of Style* (§9.64): `71–72`, `100–104`, `101–8`, `321–28`, `1496–500`. Roman numerals are always printed in full. |
| `main` | `{ bold?, italic? }` | bold | Emphasis applied to principal page locators tagged with `main`. |
| `see` | `{ label?, alsoLabel?, italic?, separator? }` | by language, italic (upright in Arabic script and in Japanese) | Phrasing and styling for cross-references inside the index. Defaults automatically to the document language: *See* / *See also*, *Véase* / *Véase también*, *Voir* / *Voir aussi*, 见 / 另见 (見 / 另見 in Traditional Chinese), and so on. Chinese indexes set references flush after a full stop (`贾琏 12。见贾政`). |
| `see.separator` | `string` | `'. '` by language | Punctuation preceding a *See* / *See also* reference. Defaults by locale convention: a period in English, Spanish, and Arabic per *The Chicago Manual of Style* (`Firearms. See weapons`); a comma in French, Italian, German, Greek, and Cyrillic Slavic languages (`pierrier, voir éboulis`, `Geröllhalde, siehe Schutthalde`); a space in Portuguese (ABNT NBR 6034: `Aviação ver Aeronáutica`) and Catalan (IEC *Manual d'estil*); `'。'` in Chinese; and an ideographic space in Japanese. Uses the index's `locale` if set, otherwise the document's. Built-in labels adjust capitalization automatically—capitalized after `.`, `!`, or `?`, lowercase otherwise (`scree, see talus` with `', '`)—while custom labels print verbatim. |
| `locale` | `string` | the document's | BCP 47 locale tag passed to `Intl.Collator` to determine alphabetical sorting. For example, Spanish collates *ñ* after *n* under its own group heading while accents do not alter sort order. |
| `groupBy` | `'auto' \| 'letter' \| 'pinyin' \| 'stroke' \| 'gojuon' \| 'kana' \| 'none'` | `'auto'` | Controls how entries are grouped and collated. `'letter'` groups by initial letter. `'pinyin'` files Han characters under their Latin pinyin initial (贾宝玉 under `J`), placing Latin sort keys under the same letter after Han entries (so `sort="jia mu"` sorts at the end of `J`). `'stroke'` groups by first-character stroke count (`一畫`, `二畫`… or `一画`… in Simplified Chinese). `'gojuon'` files Japanese kana entries by gojūon row (あ行, か行…わ行) and `'kana'` by individual kana (sharing heads across hiragana and katakana) in JIS X 4061 order: sorted by reading (`yomi`, then ruby kana, then `sort`, then text), normalizing katakana to hiragana, small kana to full-size, ー to the preceding vowel, and ordering 清 before 濁 before 半濁; symbols come first, then numbers by numeric value, then Latin words, then kana (kanji entries lacking a reading emit `indexReadingMissing` and appear ungrouped at the end). `'none'` omits headings and separates symbols, numbers, and words using `groups.marginTop` only. `'auto'` selects gojūon for Japanese (`ja`, `ja-*`), pinyin for Simplified Chinese (`zh`, `zh-Hans`, `zh-CN`), stroke count for Traditional Chinese (`zh-Hant`, `zh-TW`, `zh-HK`), and letter otherwise. Entry sorting always matches the active grouping collation (so a `zh-Hant` index grouped by pinyin sorts by pinyin). When CLDR assigns the wrong reading to a polyphonic character (such as 重 as *zhòng* in 重阳 or 行 as *xíng* in 行业), pass a homophone `sort` key with an unambiguous reading (`sort="崇阳"`, `sort="航业"`). Environments lacking Chinese collation data render pinyin/stroke indexes without group heads. |
| `ignoreArticle` | `boolean` | `true` in Arabic | Ignores a leading Arabic definite article `ال` (or `ٱل`) when sorting and grouping—filing البصرة under ب between بدر and بغداد while printing it unchanged. `الله` retains its article, and explicit `sort` keys sort verbatim. Regardless of this flag, Arabic indexing always strips diacritical vowels and tatweel, files أ إ آ ٱ under ا, and normalizes ؤ to و, ئ and ى to ي, and ة to ه. |
| `groups.enabled` | `boolean` | `true` | Displays a heading above each group (`A`, `B`…, stroke count, `0–9` for numbers, `Symbols` for punctuation/symbols; `数字` / `數字` and `符号` / `符號` in Chinese). |
| `groups.fontFamily`, `fontSize`, `fontWeight`, `italic`, `color` | — | the entries', weight `700` | Typography for group headings, set on the index's `lineHeight` pitch. |
| `groups.marginTop` | `Dimension` | one line of the index | Space above each group (with or without a visible head); suppressed above the first group (which uses the heading's spacing) and at the top of a column. |
| `groups.splitMinEntries` | `number` | `2` | Minimum entries kept together at the foot of a column and carried to the top of the next when a column breaks inside a group. With `2`, no lone entry sits orphaned under a group head at a column foot or starts a column alone before the next group: 2- or 3-entry groups stay whole, and groups of 4+ split only with at least 2 entries on each side (counting each main or sub-entry block together with any heading or page-less parent above it; groups taller than a column break where necessary). Closing-band balancing obeys this rule too, so an unsplittable final group may leave columns slightly uneven. Setting `1` allows breaks between any two entries (matching postext 1.27 and earlier). Since postext 1.28; older documents printing an index automatically keep `1` via `pinLegacyIndexGroupSplit`. |
| `groups.symbolsLabel`, `numbersLabel` | `string` | by language; `'0–9'`, `'数字'` / `'數字'` in Chinese | Custom group headings for entries beginning with a symbol or a digit. |

Index page numbers flow through the same book outline pipeline as the table of contents. `computeOutline()` and `contentOutline()` extract every index mark as an `'indexMark'` entry (carrying `indexMark.path`, `sort`, `see`, `seeAlso`, `main`, `range`, and `index`), and `outlineFromDoc()` attaches each mark's final page label from `doc.indexMarks` (`{ sourceStart, pageIndex }`). In single-document builds, `buildDocument()` re-runs layout until page numbers settle. For chapter-by-chapter books, pass the full book outline as `PostextContent.outline` to the chapter containing `:::index`. Use `tocOutline()` and `indexOutline()` to slice the outline cleanly—allowing hosts like the Sandbox to rebuild the index chapter only when index marks shift and the contents chapter only when headings move—and check `contentOutline().hasIndex` to detect whether a chapter renders an index.

---

← [Configuration: lists and maths](Configuration-Lists-and-Maths) · [Configuration: East Asian typography](Configuration-East-Asian-Typography) →
