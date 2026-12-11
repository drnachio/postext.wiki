# Configuration: lists and maths

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-lists-math-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-lists-math-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-lists-math), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Unordered Lists

The `unorderedLists` property controls how bulleted lists (`-`, `*`, `+`) and GitHub Flavored Markdown (GFM) task lists (`- [ ]`, `- [x]`) are typeset. Postext supports up to five levels of nesting, with independent typography and cascading indents at every depth.

### Unordered list defaults

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily` | `string` | inherits `bodyText.fontFamily` | Typeface used for list item text. |
| `color` | `ColorValue` | Main Color (`#295AA3`) | Colour of both item text and bullet markers, linked by default to the palette's `main-color` entry. |
| `fontWeight` | `number` | `700` | Weight for item text (100–900). Bullets inherit this weight unless overridden per level. |
| `italic` | `boolean` | `false` | Set item text in italic. |
| `bulletChar` | `string` | `'•'` | Glyph used as the bullet marker. |
| `bulletFontSize` | `Dimension` | `1 em` | Size of the bullet glyph. Relative units scale with the body font size. |
| `gap` | `Dimension` | `0.5 em` | Horizontal space between the bullet and the start of the item text. |
| `indent` | `Dimension` | `0 em` | Base indent for level 1. Deeper levels cascade automatically from their parent's text-start unless overridden (see below). |
| `bulletVerticalOffset` | `Dimension` | `0 em` | Vertical optical adjustment for the bullet marker. Negative values nudge it up; positive values nudge it down. |
| `marginTop` / `marginBottom` | `Dimension` | `1.5 em` | Vertical space before and after the list as a whole. |
| `itemSpacing` | `Dimension` | `0 em` | Extra vertical space added between items on top of the line height. When a sublist is nested inside an outer item, the outer list's spacing applies on both sides—before the sublist's first item and after its last. (Up to postext 1.4, the item following a nested list inherited the sublist's spacing.) |
| `snapTopToGrid` | `boolean` | `false` | Round the space above the list up so the first bullet lands on the baseline grid, treating `marginTop` as a minimum (just as text under a heading does). Because the end of a list snaps back to the grid either way, setting `snapTopToGrid: true` with `itemSpacing: 0` aligns every list item cleanly with text in an adjacent column. Off by default (matching postext 1.4 and earlier), where a non-integer-line `marginTop` leaves items off-grid until the list ends. Lists inside callout boxes are unaffected because box interiors do not use the baseline grid. |
| `hangingIndent` | `boolean` | `true` | When enabled, wrapped turnover lines align with the first character of the item text rather than underneath the bullet. |
| `levels` | `UnorderedListLevelConfig[]` | — | Per-depth overrides for levels 1–5. See below. |

### Task list extensions

GFM task items (`- [ ] …`, `- [x] …`) render as unordered list items with a checkbox replacing the bullet. Rather than relying on a font glyph that may vary across operating systems or be missing altogether, the engine draws the checkbox directly—a crisp square outline, filled with a tick when completed. This guarantees identical rendering across the Canvas, PDF, HTML, and EPUB outputs while remaining accessible to screen readers as `☐` or `☑`.

Each drawn box measures 0.6 em at the marker's font size (`bulletFontSize` or the level's `fontSize`), occupies that same width before `gap`, sits on the baseline of the item's first line, and inherits its stroke weight from `fontWeight` and its colour from `color`. The properties below apply only to task items:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `taskCheckboxChar` | `string` | `'☐'` | Marker for an unchecked task. The default value triggers the engine's vector-drawn box; any custom character is typeset in the list's font, which must contain that glyph. |
| `taskCheckedChar` | `string` | `'☑'` | Marker for a completed task. The default value triggers the engine's vector-drawn ticked box; any custom character is typeset in the list's font. |
| `taskBox` | `'drawn' \| 'character'` | `'drawn'` | Controls how the two default markers render. `'drawn'` uses the engine's built-in vector box. `'character'` typesets `☐` and `☑` as text in the list's font (the pre-1.28 behaviour, where missing glyphs fall back to a system font and shift the text start by that font's width). Configurations saved before `configVersion` 13 automatically read as `'character'` (`pinLegacyTaskBox`) to preserve existing line breaks. |
| `taskCompletedStrikethrough` | `boolean` | `true` | Draw a strikethrough line through completed task text. |
| `taskCompletedColor` | `ColorValue` | inherits item color | Optional colour for completed task text. When omitted, the regular item colour is used. |

### Unordered per-level overrides

Each entry in `levels` targets a specific nesting depth (`level: 1`–`5`) and can override any of the properties below:

| Property | Type | Description |
| --- | --- | --- |
| `bulletChar` | `string` | Bullet glyph for this depth. |
| `fontFamily` | `string` | Item typeface for this depth. |
| `fontSize` | `Dimension` | Bullet glyph size for this depth. |
| `color` | `ColorValue` | Item and bullet colour. |
| `fontWeight` | `number` | Item weight (100–900). |
| `italic` | `boolean` | Italic toggle for item text. |
| `indent` | `Dimension` | Explicit bullet indent for this depth. See the cascade rule below. |
| `verticalOffset` | `Dimension` | Vertical optical offset for the bullet at this depth. |

**How indents cascade.** Level 1 always starts at the list's base `indent` (default `0 em`, aligning bullets flush with the column margin). For levels 2–5, leaving `indent` undefined places each bullet directly under the *parent* level's text-start (`parent indent + bullet width + gap`). Provide an explicit `indent` on any level to break the cascade and pin that depth wherever your grid demands.

```ts
unorderedLists: {
  bulletChar: '—',
  gap: { value: 0.4, unit: 'em' },
  hangingIndent: true,
  levels: [
    { level: 2, bulletChar: '·' },
    { level: 3, bulletChar: '◦', color: { hex: '#666666', model: 'hex' } },
  ],
}
```

## Ordered Lists

The `orderedLists` property governs numbered lists (`1.`, `2)`, and so on) across up to five nesting levels. Each depth can carry its own numbering system, prefix, separator styling, and alignment.

### Ordered list defaults

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily` | `string` | inherits `bodyText.fontFamily` | Typeface used for item text and number markers. |
| `color` | `ColorValue` | Main Color (`#295AA3`) | Colour of item text and number markers, linked by default to the palette's `main-color` entry. |
| `fontWeight` | `number` | `700` | Weight for item text and number markers (100–900). |
| `italic` | `boolean` | `false` | Set item text in italic. |
| `numberFormat` | `OrderedListNumberFormat` | `'arabic'` | Numeral style: `'arabic'`, `'lower-alpha'`, `'upper-alpha'`, `'lower-roman'`, `'upper-roman'`, East Asian and Arabic-script formats (`'simp-chinese-informal'`, `'circled-decimal'`, `'arabic-indic'`, `'abjad'`…), and Cyrillic letters (`'lower-russian'`, `'upper-ukrainian'`…). Alias spellings used elsewhere in the configuration also work (`'decimal'`, `'roman-lower'`, `'i'`…; see [Numbering format spellings](Configuration-Page-and-Layout#numbering-format-spellings)). Unrecognised values fall back to Arabic numerals and trigger a warning. |
| `prefix` | `string` | `''` | Characters placed before the number, styled like the separator. Setting `prefix: '（'` and `separator: '）'` yields traditional Chinese markers such as （一）, （二）. When the separator uses its own styled run, the prefix is drawn in a matching run immediately before the number. |
| `separator` | `string` | `'.'` | Character placed between the number and the item text—most commonly `'.'` or `')'`. |
| `separatorFontFamily` | `string` | inherits `fontFamily` | Typeface for the separator. Whenever any separator property differs from the number's styling, the separator is typeset as its own run right after the aligned number—for example, `1` in Optima Bold black followed by `•` in DIN Pro Bold blue. |
| `separatorFontWeight` | `number` | inherits `fontWeight` | Weight of the separator (100–900). |
| `separatorItalic` | `boolean` | inherits `italic` | Set the separator in italic. |
| `separatorColor` | `ColorValue` | inherits `color` | Colour of the separator. Palette references are supported. |
| `separatorGap` | `Dimension` | `0 em` | Extra horizontal space between the number and the separator. Item text still starts `gap` after the separator. |
| `numberFontSize` | `Dimension` | `1 em` | Size of the number marker. |
| `gap` | `Dimension` | `0.5 em` | Horizontal space between the number (plus separator) and the item text. |
| `indent` | `Dimension` | `0 em` | Base indent for level 1; deeper levels cascade from their parent's text-start unless overridden. |
| `numberVerticalOffset` | `Dimension` | `0 em` | Vertical optical adjustment for the number marker. |
| `marginTop` / `marginBottom` | `Dimension` | `1.5 em` | Vertical space before and after the list as a whole. |
| `itemSpacing` | `Dimension` | `0 em` | Extra vertical space between items. Around a nested sublist, the outer list's spacing applies on both sides—before the sublist's first item and after its last. (Up to postext 1.4, the item after a nested list inherited the sublist's spacing.) |
| `snapTopToGrid` | `boolean` | `false` | Round the space above the list up so its first number sits on the baseline grid, treating `marginTop` as a minimum. Because the end of a list snaps back onto the grid either way, setting this to `true` with `itemSpacing: 0` aligns every item with the neighbouring column. Off by default (matching postext 1.4 and earlier), where a non-integer-line `marginTop` leaves items off-grid until the list ends. Lists inside callout boxes are unaffected. |
| `numberWidth` | `'run' \| 'level' \| 'item'` | `'run'` | Determines the width reserved for the number column (and therefore where item text starts). `'run'` measures the widest marker in the current contiguous run at that depth; an intervening figure, paragraph, or callout begins a new run, so `ii)` after a table may sit slightly further right than `i)` before it, and a 9-item list indents less than a 12-item list. `'level'` measures the widest marker at that depth across the entire document (or chapter in a book), keeping text starts uniform across interrupted and separate lists. `'item'` sizes each column to its own marker so text always starts exactly one `gap` after its label—matching Japanese statutory typography where 第九條 and 第十一條 share the same trailing gap while their text starts shift naturally. Turnover lines still follow `hangingIndent` (`false` returns to the list indent; `true` hangs under each item's own text start), while deeper levels keep a single shared indent per depth. (Since postext 1.28.) |
| `numberAlign` | `'end' \| 'start'` | `'end'` | Alignment of each number inside its reserved column. `'end'` aligns markers flush against the text so `9.` and `10.` line up neatly on their full stops. `'start'` aligns markers at the leading edge of the column (left in LTR, right in RTL, top in vertical text), so variable-length labels such as 第九條 and 第十一條 begin on the same vertical axis while keeping item text aligned to the width set by `numberWidth` (a separately styled separator follows immediately after its number). Under `numberWidth: 'item'`, the column matches the marker itself, so both values produce identical output. (Since postext 1.26.) |
| `hangingIndent` | `boolean` | `true` | Align wrapped lines with the first character of the item text rather than underneath the number. |
| `levels` | `OrderedListLevelConfig[]` | — | Per-depth overrides for levels 1–5. |

### Ordered per-level overrides

Each entry in `levels` can override `numberFormat`, `prefix`, `separator`, `fontFamily`, `fontSize`, `color`, `fontWeight`, `italic`, `indent`, `verticalOffset`, and every separator styling property (`separatorFontFamily`, `separatorFontWeight`, `separatorItalic`, `separatorColor`, `separatorGap`). Indents follow the same parent-cascade rule as unordered lists. If you do not specify a list-wide separator style, a level's separator inherits that level's own number styling.

**Right-aligned numbers by default.** In standard book typography, list numerals align on their decimal point or separator rather than on their left edge. Postext measures the widest formatted marker in each run and right-aligns narrower numbers inside that column—so in a ten-item list (`1.` through `10.`), single-digit numbers sit flush right and every period lines up cleanly.

```ts
orderedLists: {
  numberFormat: 'arabic',
  separator: '.',
  levels: [
    { level: 2, numberFormat: 'lower-alpha' },
    { level: 3, numberFormat: 'lower-roman', separator: ')' },
  ],
}
```

This configuration produces a classic three-level hierarchy:

```
1. First item
   a. Sub-item
      i) Deep note
   b. Sub-item
2. Second item
```

You can also express official multi-script conventions directly. For example, the five-level Chinese hierarchy defined by GB/T 15834—2011 (Annex B.3)—一、 → （一） → 1. → （1） → ①—takes just five lines:

```ts
orderedLists: {
  levels: [
    { level: 1, numberFormat: 'simp-chinese-informal', separator: '、' },
    { level: 2, numberFormat: 'simp-chinese-informal', prefix: '（', separator: '）' },
    { level: 3, numberFormat: 'arabic', separator: '.' },
    { level: 4, numberFormat: 'arabic', prefix: '（', separator: '）' },
    { level: 5, numberFormat: 'circled-decimal', separator: '' },
  ],
}
```

## Math

The `math` property configures how LaTeX formulas wrapped in `$...$` (inline) and `$$...$$` (display) delimiters are parsed and typeset. Postext renders formulas via MathJax (`mathjax-full`) in SVG mode—rasterising crisp equations onto the Canvas and embedding scalable vector glyphs directly into the PDF.

```ts
interface MathConfig {
  enabled?: boolean;        // Render LaTeX. When false, spans pass through as literal TeX.
  fontSizeScale?: number;   // Multiplier relative to surrounding text size (body size for display maths).
  color?: ColorValue;       // Formula colour; inherits body colour if omitted.
  marginTop?: Dimension;    // Space above display math blocks.
  marginBottom?: Dimension; // Minimum space below; baseline grid snap may enlarge it.
  indentAfterDisplay?: boolean; // Indent a paragraph that follows a display formula.
  keepWithLeadIn?: boolean; // Keep a display formula with the line that leads into it.
  equationNumbering?: {      // Number display formulas that carry a \label.
    enabled?: boolean;           // default true
    numberingTemplate?: string;  // '{n}'; '{h1}.{n}' numbers by chapter
    resetOn?: ResourceCounterReset; // 'never' | 'h1' … 'h6'
    counterFormat?: ResourceCounterFormat; // 'decimal'
    format?: string;             // '({n})': how the formula and \eqref print the number
  };
}
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | When `false`, `$...$` and `$$...$$` spans are still parsed (so unclosed-delimiter warnings still report) but render as literal TeX source. Useful for prose heavy with literal dollar signs or when disabling math rendering altogether. |
| `fontSizeScale` | `number` | `1.0` | Scale factor applied to the surrounding text size before rendering: one em of the formula's TeX font equals that size × `fontSizeScale`—using `bodyText.fontSize` for display equations and body inline maths, or the enclosing block's size inside headings, paragraph styles, captions, and callouts. `1.0` matches the surrounding prose; values between `0.9` and `1.1` are handy for optical balancing against a particular text typeface. **Changed in postext 1.5:** up to 1.4, formulas rendered roughly 13% larger (see below). |
| `color` | `ColorValue` | inherits body colour | Colour of rendered formulas. Omit to inherit `bodyText.color`, or set an explicit tint (for example, to echo a heading accent colour). |
| `marginTop` | `Dimension` | `0.8em` | Space above a display math block. Ignored for inline maths. |
| `marginBottom` | `Dimension` | `0.8em` | Space below a display math block. Treated as a **minimum** when grid snapping is active: the engine may expand it so the following line lands cleanly on a baseline grid line (whether or not `page.baselineGrid` is visibly drawn). |
| `indentAfterDisplay` | `boolean` | `true` | Controls whether a new paragraph after a display equation receives a first-line indent. Set to `false` to keep every post-display paragraph flush left—ideal for mathematical prose that continues a sentence ("where *L* is…"). Note that a display block written inside a single paragraph (with no blank lines around it) always continues flush left after its closing `$$` without starting a new paragraph (see [Mathematical formulas](Document-Format-Inline-Formatting#mathematical-formulas)). |
| `keepWithLeadIn` | `boolean` | `false` | Keeps a display formula in the same column as the line introducing it (the equivalent of TeX's predisplay penalty). When the formula cannot fit below the previous paragraph's final line, that lead-in line moves to the next column or page alongside the formula. If pulling that line away would leave fewer lines behind than `bodyText.widowMinLines` (or fewer than one when `bodyText.avoidWidows` is off), a paragraph starting in that column moves over whole—bringing any preceding headings guarded by `headings.keepWithNext` with it. A carried lead-in line stands alone at the top of the next column regardless of orphan rules. When `false`, only the equation breaks across, allowing the lead-in line to end the column or sit above a top float. |
| `snapToGrid` | `boolean` | `true` | Snaps the running text back onto the baseline grid after a display equation. Set to `false` to preserve exact vertical margins. In the Sandbox: **Snap back to the grid after formulas**. |
| `snapTopToGrid` | `boolean` | `false` | Starts every display equation on a baseline grid line by rounding its top spacing up, regardless of where the preceding block ended. In the Sandbox: **Open formulas on a grid line**. |
| `equationNumbering` | `{ enabled, numberingTemplate, resetOn, counterFormat, format }` | `true`, `'{n}'`, `'never'`, `'decimal'`, `'({n})'` | Controls automatic numbering for display formulas that include a `\label` (see *Numbered equations* below). `numberingTemplate`, `resetOn`, and `counterFormat` mirror resource counters: `'{h1}.{n}'` with `resetOn: 'h1'` produces (2.1), (2.2)… per chapter, while `'{h1}.{h2}.{n}'` with `'h2'` numbers by section. `format` wraps the rendered number on both the equation and `\eqref` (for instance, `'[{n}]'` renders [3]). Tokens accept a format suffix after a colon, such as `'{h1:A}.{n}'` for (A.1) in lettered appendices. Setting `enabled: false` disables numbering: `\label` tags are ignored and references print the equation's page number instead. |

```ts
math: {
  enabled: true,
  fontSizeScale: 1.0,
  color: { hex: '#295AA3', model: 'hex' },
  marginTop: { value: 1, unit: 'em' },
  marginBottom: { value: 1, unit: 'em' },
}
```

**Formula sizing change in postext 1.5.** MathJax reports formula bounding boxes in `ex` units, and one `ex` in its TeX font equals 0.442 em. Through postext 1.4, the engine approximated 1 ex as 0.5 em, causing formulas to render roughly 13% larger than `bodyText.fontSize × fontSizeScale`. Starting in 1.5, formulas match their documented size accurately, which can reflow pages containing maths.

If you maintain a configuration written in code for 1.4 and want to lock in the older formula size, pass it once through `pinLegacyMathSize` from `postext/bundle`:

```ts
import { pinLegacyMathSize } from 'postext/bundle';

config = pinLegacyMathSize(config); // keeps 1.4 formula sizing and display margins
```

Because version 1.5 also refined several other layout rules—heading breaks, inline figure spacing (in running text and callouts), inline marks in headings, drop-cap sizing, keep-with-next space after a colon introducing a list, fragment line rules inside split callouts, line breaks after dashes and compound hyphens, ragged-edge line breaking, paragraph splits below headings, and trailing space under `:::paragraphs` containers—you can run `migrateConfig` once with your manuscript's Markdown to pin whichever legacy rules that text actually exercises, formula size included (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)):

```ts
import { migrateConfig } from 'postext/bundle';

config = migrateConfig(config, undefined, { content: markdown }); // pins 1.4 rules exercised by this manuscript
```

Keep in mind that pinning preserves rule changes, not bugs. Version 1.5 also shipped layout bug fixes that apply unconditionally to both old and new configurations, so pages affected by any of the fixes below may still shift:

- Page-span headings without a custom design now measure across the full page width and use their own level's leading.
- Heading designs no longer reserve phantom space beneath a drop cap's baseline; drop caps inherit the section palette colour and render even on design text whose `overflow` is not `'wrap'` (which now wraps cleanly).
- Paragraphs inside callout boxes paint with the exact tracking they were measured with, split callouts preserve their icon column on every fragment, and callout lines that would stretch spaces beyond 3× fall back to ragged setting just like body text.
- The loose-paragraph adjustment never stretches a justified line beyond `maxWordSpacing`, and floated boxes honour a `marginBottom` (top band) or `marginTop` (bottom band) larger than the float gap.
- Centred or right-aligned tracked design text (running heads, opener titles) aligns purely on its glyph bounds without counting trailing tracking after the final character.
- Below a page-span opener, the second column now starts at the same baseline as text directly under the opener, even when a heading immediately follows the opener.
- Table-of-contents dot leaders stop cleanly before the page number even in fonts with wide kerning between consecutive dots.
- Running heads and heading-design `{titleText}` tokens reconstruct wrapped heading lines without inserting stray spaces after hyphens, dashes, or mid-word breaks (`MEDIOAMBIENTALES`, not `MEDIOAMBIENTALE S`; `thousand-colour`, not `thousand- colour`).
- Design text anchored to the middle or bottom of a heading band expands the band height as needed so it never climbs into preceding body text.
- Overlong words broken near an existing hyphen split cleanly after that hyphen without adding a duplicate hyphen, and the remainder keeps its natural break points (splitting URLs at slashes/dots and compounds at hyphens instead of dictionary syllables).
- Items following a nested sublist now take the outer list's `itemSpacing` rather than the nested list's.

Under the hood, `pinLegacyMathSize` multiplies `fontSizeScale` by 1.1312 (`0.5 ÷ 0.442`) and divides `em`-based display margins by the same factor. Scaling the font alone is not enough for display equations, because `em` margins scale with the formula's own font size and would otherwise grow by 13%, pushing subsequent prose downward. With default margins, the pinned values are:

```ts
math: {
  fontSizeScale: 1.131,
  marginTop: { value: 0.7072, unit: 'em' },
  marginBottom: { value: 0.7072, unit: 'em' },
} // matches 1.4 formula size and display spacing
```

When loading saved publications, Postext handles this automatically: `openBundle` and `readBundle` detect `.postext` bundles saved before 1.5 (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)), and the Sandbox does the same for stored books, working copies, and `postext-config.json` files (see **Sandbox → Persistence**). Each runs through `migrateConfig`, scaling `fontSizeScale` (from `1` if unset) by `1.1312` and dividing `em`/`rem` display margins by `1.1312` (turning the default `0.8 em` into `0.7072 em`). Margins in absolute page units (`pt`, `mm`, etc.) remain untouched, as do configurations with `enabled: false` or manuscripts without `$`. To upgrade a migrated book to modern sizing, simply reset **Formulas → Size scale**, *Display margin top*, and *Display margin bottom* in the Sandbox, or reset them in code:

```ts
math: { ...config.math, fontSizeScale: 1, marginTop: undefined, marginBottom: undefined } // modern size and margins
```

**Numbered equations.** Any numbered display equation spans the full available measure (the column width, or the interior width of its enclosing callout): the formula itself stays centred while its number sits flush right on the equation's baseline—and on every labelled row of a multi-line `align`.

Since postext 1.19, automatic numbering is triggered by `\label{eq:x}`: every labelled display formula—and every labelled row inside `align`, `gather`, `alignat`, `flalign`, or `eqnarray`—receives a sequential number from `equationNumbering` in reading order unless suppressed with `\nonumber` or `\notag`. Environments such as `equation` are not numbered automatically; an unlabelled equation carries no number. Use `\tag{…}` to print a custom label in parentheses or `\tag*{…}` to print it verbatim; neither advances the counter, and pairing a `\label` with a tag lets you cross-reference it normally. If a numbered equation exceeds the measure, it overflows to the right just like an unnumbered display block. (Up to postext 1.4, `\tag` formulas did not render; up to 1.18, only `\tag` produced numbers.)

In running prose, `\eqref{eq:x}` prints the formatted number such as `(3)` while `\ref{eq:x}` prints the bare numeral—matching `:ref{id="eq:x"}` and `@eq:x` (see [Cross-references](Document-Format-Notes-and-References#cross-references-and-anchors)). `\eqref` also works inside formulas as text. In multi-chapter books laid out chapter by chapter, equation counters continue seamlessly across files: `continuationAfter` passes the count through `LayoutContinuation.statementCounters` (`equation`), and the book outline stores each label's formatted number in `OutlineEntry.numberLabel` so cross-chapter references resolve cleanly.

```ts
math: {
  equationNumbering: { numberingTemplate: '{h1}.{n}', resetOn: 'h1' }, // (1.1), (1.2)… (2.1)
}
```

As with every other configuration section, Postext exports default constants along with resolver and stripper helpers:

```ts
import {
  DEFAULT_MATH_CONFIG,
  resolveMathConfig,
  stripMathDefaults,
} from 'postext';

const resolved = resolveMathConfig(config.math);
const minimal  = stripMathDefaults(config.math);
```

### Starting the math engine

To keep initial bundle loads light for books without formulas, MathJax is loaded lazily on demand. When running layout on the main thread, initialise it once before building any document containing maths:

```ts
import { buildDocument, initMathEngine, renderPage } from 'postext';

await initMathEngine(); // loads MathJax once; subsequent calls resolve immediately
const doc = buildDocument({ markdown: 'Euler: $e^{i\\pi}+1=0$.' }, config);
document.body.append(renderPage(doc.pages[0], doc));
```

- **Placeholders before initialisation.** If you lay out a document with maths before `initMathEngine()` finishes, each formula renders as an estimated-size grey placeholder box. If `initMathEngine()` has never been called at all, Postext logs a single console warning to remind you.
- **Automatic in the layout worker.** Builds running inside `postext/worker` call `initMathEngine()` automatically whenever the Markdown contains a `$`.
- **Progressive rendering in editors.** Use `isMathReady()` to check readiness, or register a callback with `onMathReady(fn)` (which fires immediately if already ready and returns an unsubscribe function). This lets interactive editors display placeholders immediately and trigger a crisp re-layout the moment MathJax arrives—with no warning logged while `initMathEngine()` is in flight.
- **Error recovery.** If MathJax fails to load, `initMathEngine()` rejects, and any subsequent call retries cleanly.
- **Zero-config across bundlers, Node, and CDNs.** MathJax ships inside `postext` as a single pre-bundled module (roughly 1.8 MB uncompressed, fetched only when `initMathEngine()` runs). A bare CDN import such as `import { initMathEngine } from 'https://esm.sh/postext'` works out of the box—no `?bundle` flag required—and `mathjax-full` is only a build-time dependency, not installed with `postext`. MathJax and its bundled `mhchem` chemistry parser are Apache-2.0 licensed, with notices shipped alongside the module at `dist/math/THIRD_PARTY_LICENSES.txt`.
- **One shared engine per realm.** The MathJax instance and its rendered-formula cache are shared across all imports of `postext` in the same JavaScript realm (see [Global state shared in one page](Programmatic-Usage#global-state-shared-in-one-page)).

For the Markdown syntax—inline `$...$`, display `$$...$$`, and escaping literal dollar signs—see [Document format](Document-Format-Inline-Formatting#mathematical-formulas).

---

← [Configuration: widows, orphans and column balancing](Configuration-Widows-Orphans-and-Balancing) · [Configuration: notes, line numbers, references, contents and index](Configuration-Notes-and-References) →
