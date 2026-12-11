# Programmatic usage: buildDocument, warnings, fonts and workers

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-programmatic-usage-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-programmatic-usage-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-programmatic-usage), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Programmatic Usage

> **Recommended path: use the Web Worker.** In a browser, drive layout through `createLayoutWorker()` from `postext/worker` instead of calling `buildDocument` on the main thread. The worker keeps your interface responsive during builds, caches text measurements between edits, and processes builds in order—cancelling any in-flight build whose `signal` you abort so a new keystroke never waits on stale text. See [Running layout in a Web Worker](#running-layout-in-a-web-worker) for the full setup. Everything else on this page (direct `buildDocument` calls, resolvers, strippers, caches) still applies, because the worker accepts the same inputs and returns the same outputs. Reserve main-thread `buildDocument` calls for one-off exports, server-side rendering in Node, or automated tests.

### Installing

Postext publishes identical code and version numbers on both npm and [JSR](https://jsr.io/@postext):

| Library | npm | JSR |
| --- | --- | --- |
| The engine | `postext` | `@postext/postext` |
| PDF | `postext-pdf` | `@postext/pdf` |
| EPUB 3 | `postext-epub` | `@postext/epub` |
| The 3D book viewer | `postext-folio` (with `three`) | `@postext/folio` |
| Citations | `postext-citeproc` | `@postext/citeproc` |
| SCORM | `postext-scorm` | `@postext/scorm` |
| The Sandbox (React; see [Standalone usage](Sandbox-Agents-Embedding-and-Presets#standalone-usage)) | `postext-sandbox` | `@postext/sandbox` |

```bash
# From npm
npm install postext

# From JSR
deno add jsr:@postext/postext   # Deno
pnpm add jsr:@postext/postext   # pnpm 10.9 or later
npx jsr add @postext/postext    # npm
bunx jsr add @postext/postext   # Bun
```

When installing from JSR, import using the JSR package names: `import { buildDocument } from '@postext/postext'`, and `postext/worker` becomes `@postext/postext/worker`. Examples throughout these docs use the npm names. Note that the ICC color profiles (`postext/icc/*`) are published only on npm.

- **Citations with npm and Bun.** Running `npx jsr add` or `bunx jsr add` installs `@postext/postext` as an alias for `@jsr/postext__postext`. Because `@postext/citeproc` also depends on `@jsr/postext__postext`, npm and Bun can end up loading two separate copies of the engine. When that happens, `@postext/citeproc/register` registers the citation engine only in citeproc's copy, leaving citations unformatted in documents built with the other copy. To avoid this under npm or Bun, import the engine directly from `@jsr/postext__postext`. Deno and pnpm deduplicate the package automatically and need no workaround.
- **Running outside a browser.** Postext measures text from the font files with HarfBuzz. Node, Bun, and Deno have no canvas: call `measureWithFontFiles()` from `postext/shaping` once before the first build, then hand it the fonts your book uses, with `loadBundleFonts(bundle)` for a bundle or `noteMeasuredFace` for single files (see [Server and pipelines](Integration-Server-and-Pipelines#node)):

```js
import { readFile } from 'node:fs/promises';
import { measureWithFontFiles, noteMeasuredFace } from 'postext/shaping';

await measureWithFontFiles();
noteMeasuredFace('EB Garamond', 400, 'normal', new Uint8Array(await readFile('fonts/EBGaramond-Regular.ttf')));
```

You can import `postext-folio` in Node without error, though the 3D book viewer itself requires a browser to render.

### Building a document

`buildDocument` runs the complete typesetting pipeline and returns a Virtual Document Tree (VDT) holding exact coordinates for every element on every page. It is the lowest-level entry point into the engine. In interactive browser apps, prefer the [Web Worker wrapper](#running-layout-in-a-web-worker), which takes the same arguments and runs `buildDocument` off the main thread.

```ts
import { buildDocument } from 'postext';

const content = {
  markdown: '# Chapter One\n\nThe story begins here...',
};

const config = {
  page: { sizePreset: '17x24' },
  layout: { layoutType: 'double' },
  bodyText: { fontFamily: 'EB Garamond', fontSize: { value: 9, unit: 'pt' } }, // 9 pt overrides the 8 pt default
};

// Build the layout — produces a VDT with one entry per page in `vdt.pages`
const vdt = buildDocument(content, config);
console.log(`Document has ${vdt.pages.length} pages`);
```

### Warnings in the document

`buildDocument` never aborts over a broken reference, an unknown style, or a tight column. Instead, it falls back gracefully and records what happened in `doc.contentWarnings` so your editor, CI check, or preflight report can surface the issue. Forced box overflows live separately in `doc.warnings` to preserve the shape introduced in postext 1.4: every entry there is a `calloutOverflow` carrying `pageIndex`, `columnIndex`, and `overflowPx`.

Both arrays are omitted when empty. Every warning has a `kind` discriminator, and content warnings also include the Markdown source range (`sourceStart` and `sourceEnd`, measured as character offsets in the input string including frontmatter) plus `pageIndex` whenever the construct landed on a page.

| Kind | Raised when | What the output does |
| --- | --- | --- |
| `calloutOverflow` | A `:::callout` box is too tall for any column and cannot be split across columns. A `span: 'side'` box taller than an empty side column raises this too (since postext 1.25). | Placed anyway, overflowing its column by `overflowPx` (at `pageIndex` / `columnIndex`). This is the only kind in `doc.warnings`; all kinds below live in `doc.contentWarnings`. |
| `invalidFrontmatter` | The YAML frontmatter fails to parse (for example, an unclosed quote or stray text after a quoted value). `message` holds the parser's reason along with its line and column. | The document is typeset without frontmatter metadata; the body after the closing `---` lays out normally. |
| `unknownResourceId` | A `::resource` embed (`usage: 'embed'`), inline `:ref` (`'ref'`), or table-cell image (`'cellImage'`) references an ID that matches no declared resource. | The embed is skipped, the reference prints `?` (or its `text=` label) without a number or link, and the table cell renders text only. `inResource` names the resource when the reference appears inside a caption, note, or cell. |
| `unknownDirective` | A `:::name` line uses a name that is neither a built-in directive nor a known container. | The line is set as ordinary text. |
| `malformedEmbed` | A `::name` line is not a valid standalone embed—for example, a `::resource` with an unquoted or single-quoted ID, an unsupported attribute, or a line placed directly beneath a paragraph without a blank line. | The line is set as ordinary text. |
| `fullwidthMarkup` | A line contains markup typed with a Chinese or Japanese input method: a fullwidth `：：：` fence, `＃` heading, `［＾…］` footnote marker, `｛…｝` attributes after a fence or heading, or `＊＊…＊＊` bold. `typed` holds the characters as written and `ascii` holds the ASCII equivalent. Reported at most once per line. | The line is set as ordinary text; nothing is auto-converted. |
| `attributeKeyInvalid` | An attribute key contains non-ASCII letters (such as `作者=曹雪芹`); points directly at the key. | The attribute is ignored. |
| `unknownParagraphStyle` | `:::paragraphs{style}` references a paragraph style that does not exist in the configuration. | The paragraphs are set using the default body text style. |
| `chapterStyleUnknown`, `partStyleMidChapter` | See [Chapter styles](Configuration-Styles#chapter-styles). | — |
| `unknownCalloutType` | `:::callout{type}` does not match any entry in `calloutStyles` (raised only when at least one callout style is configured). | The box falls back to the first configured callout style. |
| `columnsFlowUnknown` | `:::columns{flow}` is neither `snake` nor `parallel`; `value` records the unknown value. | Falls back to the default: `parallel` when column breaks are present, `snake` otherwise. |
| `templateUnknown` | A composed page (`::::page{template}`) omits its template or names an ID not found in `pageTemplates`. `template` is the ID as written and `fenceIndex` is the page's index among the chapter's composed pages. | Slots are not validated. Until a valid template is configured, the content flows as regular text on its own pages. |
| `slotUnknown` | Content inside a composed page targets a `slot` that does not match any frame on the page's template (`slot`, `template`, `fenceIndex`; `frame` names the fallback flow frame). | The content is routed to the template's flow frame. |
| `slotEmpty` | A frame on the template receives no content on that page (`frame`, `template`, `fenceIndex`). Not raised for `optional` frames or frames fed solely by continuation from another frame. | The frame stays blank. `postext check` reports this as a note. |
| `pageFenceLength` | A three-colon `:::page` fence carries a `template=` attribute. | Parsed as a comic page instead; composed pages require four colons (`::::page`). |
| `frameOverflow` | Content placed into a composed-page frame still overflows after exhausting the reflow ladder (the automatic fitting adjustments tried in sequence), with no `next` frame remaining (`template`, `frame`, `fenceIndex`, `locale`; `overflowMm` for the clipped height; `configPath` for the template frame's JSON pointer, such as `/pageTemplates/0/frames/2`; `stepsTried`; `scale` and `imageScale` showing where text and pictures settled; and `proposals`, each `{ kind, path, value }`). Raised during layout with the page's `pageIndex`. | Paged outputs clip the excess at the bottom of the frame, while the full content remains intact in the document model, source map, and reflowable EPUB. |
| `frameContinuationLimit` | Overflowing frame content spawned continuation pages (`overflow.continueIn: 'next-page'` or `'template:<id>'`) up to the per-page cap of 16 added pages and still did not fit (`template` and `frame` of the last added page, `fenceIndex`, `pages`, `overflowMm`, `configPath`). Raised during layout with the `pageIndex` of the last added page. | Paged outputs clip the remaining content at the foot of that frame; it stays intact in the document model, source map, and reflowable EPUB. |
| `continueTargetMissing` | A frame's `overflow.continueIn: 'page:<id>'` points to no page fence after the current story's page (`template`, `frame`, `fenceIndex`, `target`, `before` when the named fence appears earlier, `configPath`). Raised during layout with the sending page's `pageIndex`. | The overflow continues onto a newly inserted page after the sending page, behaving like `'next-page'`. |
| `spreadMismatch` | A composed page's fence and its template disagree on whether the page is a spread (`template`, `fenceIndex`; `fence` holds the fence's `spread` and `templateSpread` holds the template's). | The template wins: a spread template lays out across two facing pages, and any other template lays out on a single page. |
| `labelAnchorUnknown` | A `::label` inside a `:::figure` specifies an `at` anchor that does not exist on the figure's resource (`resourceId`, `anchor`, `known` listing the resource's anchors, `locale`). | The label is omitted from paged outputs, though it still appears in the reflowable EPUB. |
| `anchorUnlabelled` | An anchor on a figure's resource specifies a label style, yet no `::label` in the figure targets it for this locale (`resourceId`, `anchor`, `style`, `locale`). Informational note. | Nothing is drawn at that anchor. |
| `labelOverflow` | A figure label remains wider than its anchor's `width` even at the smallest scale allowed by its label style (`resourceId`, `text`, `anchor`, `widthPct`, `scale`, `locale`). | The label is drawn at that minimum scale and extends past its measure. |
| `labelOverlap` | Two labels on the same figure collide (`resourceId`, `text`, `anchor`, `with`, `withAnchor`, `withSymbol`, `count`, `locale`). Attached to the label written later in the source. | Both labels are drawn in place without shifting. |
| `figureWordsShared` | A `:::figure` defines wording (`alt`, `caption`, or `note`) for a resource already worded by an earlier figure in the same chapter, and the two differ (`resourceId`, `words`). | Pages display the first figure's wording; the later figure's wording is ignored. |
| `frameCovered` | Ink inside a composed-page frame is obscured by another frame painted on top of it (`template`, `frame`, `coveredBy`, `coveredByPath`, `fenceIndex`, `configPath`, `overlapMm2`, `text` or `picture`, `locale`; `proposals`: `layer`, `exclude`, `move`). Raised during layout with `pageIndex`. Since postext 1.48. | Both frames paint as defined in the template; the covered ink stays hidden underneath. |
| `frameOutsideArea` | A composed-page frame extends past the trim box (for text), the bleed box (for fills or pictures), or the parent frame or group it is anchored inside (`template`, `frame`, `fenceIndex`, `configPath`, `past`, `target`, `excessMm`, `sides`, `locale`; `proposals`: `maxHeight`, `minHeight`, `continueNextPage`, `move`). Raised during layout. Since postext 1.48. | The frame paints in place; anything extending past the trim edge is clipped on print. |
| `folioMissing` | A composed page omits a folio or running head (`template`, `elementId`, `slot`: `'header'`, `'footer'`, or `'decoration'`, `folio`, `side`, `drawnOn`, `siblings`) that appears on `drawnOn` of the `siblings` other pages sharing the same template and side—specifically a `header` or `footer` text element, or a decoration reading `{pageNumber}`, a running name, or `{attr.x}`. Pages whose fence disables the element via `when` / `unless`, or whose slot has no matching element, are excluded; at least two sibling pages must draw the element to trigger this warning. Raised during layout with `pageIndex`, pointing at the page fence. Since postext 1.53. | The page prints without the missing folio or running head. Set the expected attribute on the page fence, or suppress the element intentionally with `when` or `unless`. |
| `repeatOverflow` | A repeating grid on a composed page has a limit of `max` items, and the page supplies more (`template`, `group`, `frame`, `item`, `max`, `flowFrame`, `fenceIndex`). Raised once per extra item. Since postext 1.48. | Overflowing items fall back to the flow frame, or flow after the page. |
| `moduleUnknown` | A `:::module` cannot be placed on the page (`template`, `module`, `name`, `fenceIndex`; `reason`: `'unknown'`, `'notModule'`, or `'noGroup'`). Since postext 1.48. | Its content routes to the flow frame. |
| `moduleAsPage` | A page fence references a module template instead of a page template (`template`, `fenceIndex`). Since postext 1.48. | The fence's content is set in the regular flow. |
| `moduleNested` | A `:::module` is nested inside another module (`template`, `module`, `fenceIndex`). Since postext 1.48. | Its blocks are absorbed into the outer module. |
| `moduleNameRejected` | A module's `name` is already taken on the page or contains a space, `.`, `#`, `[`, or `]` (`template`, `module`, `name`, `used`, `reason`: `'taken'` or `'invalid'`, `fenceIndex`). Since postext 1.48. | The module is assigned the fallback name `used`, and its slots are addressed under that name. |
| `unknownChipStyle` | `:chip[…]{style}` names a style not defined in `chipStyles`. | Falls back to the first chip style. |
| `unknownMarkStyle` | `:mark[…]{style}` names a style not defined in `markStyles`. | Falls back to the first highlight style. |
| `undefinedFootnote` | A footnote marker `[^id]` has no matching `[^id]:` definition (`id` holds the missing identifier). | The footnote number still prints, while the note body is empty. |
| `unusedFootnote` | A footnote definition `[^id]:` is never cited by any marker in the text. | The note is omitted from the output. |
| `indexMarkInvalid` | An index mark specifies no term: either `:index{}` or an attribute block without `term` on a mark that has no bracketed text. | The mark produces no index entry. |
| `indexSeeUnknown` | A `see` or `seealso` cross-reference (`target`) points to a term that does not exist in its index (`index`, or `''` for the main index). Points at the `:::index` directive. | The cross-reference prints as written anyway. |
| `indexRangeUnclosed` | A `range="start"` mark has no matching `range="end"`, or vice versa (`missing` indicates which end is absent; `term` names the entry). Points at the `:::index` directive. | The entry prints only the single page where the mark appears. |
| `unknownHeadingStyle` | A heading's `{style="…"}` names a style not found in `headingStyles` (`level` gives the heading level). | The heading and its section retain the default settings for that heading level. |
| `unknownTableStyle` | A table resource's `table.styleId` does not match any entry in `tableStyles`. | The table falls back to the base `tableStyle`. |
| `raggedTableGrid` | A table's grid is not rectangular once row and column spans are accounted for (see [Building table models](Configuration-Resources#building-table-models)). | Cells either collide with a merged region or leave empty holes. `reason` (`'spanOverlap'` or `'missingCells'`), `row`, and `col` pinpoint the first defect, and `count` reports the total. |
| `lineNumberOverlap` | With `lineNumbers.position: 'side'`, a line number collides with a side box, side caption, or figure in the side column. Points at the numbered line; `number` is the printed line number. | The line number paints in place without moving either element. |
| `dropCap` | A paragraph opens with a [drop cap](Configuration-Text#drop-caps) that cannot be set as configured. `reason` is one of: `'shortParagraph'` (fewer lines than the initial's drop depth; `handling` records what `shortParagraph` did and `lines` gives the shrunk span), `'split'` (the paragraph breaks before the initial's last line because the column is too short), `'joiningScript'` (the opening letter joins its neighbour), `'verticalText'`, `'noLetter'` (opens with a reference, formula, or footnote mark), or `'inBox'` (a `:::paragraphs` group or paragraph style requests a drop cap inside a `:::callout` box, where drop caps are suppressed). `text` holds the first line. | Space is reserved, the initial shrinks, or the drop cap is skipped, according to the warning details. |
| `codeOverflow` | A [code listing](Configuration-Styles#code-listings) contains lines wider than its container. `mode` records what `codeStyle.overflow` did (`'wrap'`, `'shrink'`, or `'clip'`), `lines` counts the overflowing source lines, `scale` gives the shrunk font multiplier (as a share of `fontSize`), and `lang` names the fence's language. Points at the listing. | Overflowing lines wrap, scale down, or clip according to `mode`. |
| `floatShrunk` | A floated picture had to be scaled down to fit its slot (`placement.shrink`). `resourceId` names the resource, `scale` is the fraction of its natural width kept, and `overflowPx` (when present) records how far it still extends past the foot of the text block even at `placement.minScale` on a fresh page. Points at the first citing paragraph. | The picture prints at that reduced scale, extending past the text block only when `overflowPx` is present. |
| `floatCropped` | A floated picture was cropped within its safe area (`Resource.safeArea`) by `layout.pullFloatsToCitation` so it could remain on its citing page. `resourceId` names the resource, `share` is the fraction of its height cropped, and `pageIndex` is the page. Points at the first citing paragraph. | The picture prints cropped, never cutting into its safe area. `pullFloatsToCitation` is discouraged: use `placement.citingPage` and `placement.shrink: 'slot'` to keep figures near their citations without cropping. |
| `floatPinMissed` | A manually pinned float (`placement.pin`) could not land on its requested page. `resourceId` names it, `pageIndex` is where it landed, and `requestedPage` is the pinned target. `reason` is `notTaken` (too tall for the remaining space, slot already occupied, above its citation, or the chapter ended first), `tooFar` (more than `MAX_PIN_PAGE_OFFSET`, 3 pages after the citation), `column` (no such column on that page), or `unsupported` (an inline resource, side-column or rotated float, or full-page plate). Points at the first citing paragraph. | The float falls back to normal placement—still using the requested page if an open slot can hold it. Manual pins are discouraged: prefer `placement.citingPage`, `position`, and `shrink` so figures stay near their text across editions. |
| `pictureBelowPrintSize` | A bitmap with an explicit print size (via its own `bitmap.resolution` or a numeric `layout.bitmapResolution`, not EXIF metadata) lands in a column narrower than half its print width on a page whose text block is wider than that column. `resourceId` names it; `scale` is the kept share of its print width; `printWidthPx`, `widthPx`, and `pageWidthPx` give the print, column, and text-block widths. Pictures narrowed by `placement.width`, shrunk to fit a slot, rotated, or placed in composed-page frames are excluded. Points at the first citing paragraph. Since postext 1.37. | The picture prints at the column's width. Because flow figures never exceed their column and the default layout has two columns (`layout.layoutType: 'double'`), switch to a single column, span the page (`placement.span: 'page'`), or raise the bitmap's resolution if the smaller size is intentional. |
| `emptyCaption` | A resource whose type defines a caption prefix has no caption text of its own, so its caption prints only the label and number. `resourceId` names the resource and `label` holds the printed line. Informational: reported once per resource, at the citing paragraph or embed. Since postext 1.52. | The bare label prints as-is. Add caption text, or leave it bare if you intend a numbered plate. |
| `resourceMoved` | An inline resource (`position: 'here'`) was too tall for the space remaining in its column and jumped to the top of the next column. `resourceId` names it, `emptyPx` and `emptyMm` measure the gap left behind, and `pageIndex` gives the page. Reported whenever the gap is at least two body-grid lines; wrapped pictures report this as `textWrap` with reason `'moved'` instead. Points at the embed. Since postext 1.52. | The resource sits at the head of the next column. Reduce its height, relocate the `::resource` embed, or allow it to float (`placement.position: 'auto'`). |
| `textWrap` | A resource or box configured for text wrapping (`placement.wrap` or a box's `wrap`) could not wrap as requested. `reason` is `'tooNarrow'` (adjacent text would fall below `layout.wrap.minTextWidth`), `'fewLines'` (shorter than `layout.wrap.minLinesBeside` lines), `'moved'` (an inline item too tall for the remaining column moved to the next column along with its anchor), `'verticalText'`, or `'noContour'` (contour wrap requested on a picture without a known silhouette—an SVG without `contour.points`, an opaque bitmap, or an alpha channel the host did not trace). `resourceId` names a resource and `box` names a box style. Points at the embed or box. | The element claims the full column width or moves to the next column, depending on the reason; with `'noContour'`, text wraps around the rectangular bounding box. Supply a contour polygon, use a transparent PNG, or load through `readBundle` or the Sandbox so alpha contours are traced automatically. |
| `columnsTooNarrow` | The sub-columns inside a `:::columns` block are narrower than six ems of their body size (`columns` gives the count and `widthPx` each column's width). Points at the group's opening fence. | The columns render as configured, with very few words per line. |
| `afterText` | A `span: 'side'` box or a side-column float (`resourceId`) landed on a trailing page with no body text because the chapter or document finished while it was still waiting for space in the side column. Reported once per box or float; points at the box (or citing block) with its page. Since postext 1.25. | Placed in the side column of a trailing page added after the text, with boxes ordered by their fences. |
| `unplaced` | A box or floated resource (`resourceId`) was still waiting for a slot when layout finished because even trailing pages could not hold it (for example, a side box on pages with no side column). Points at the box or citing block; carries no page. Since postext 1.25. | Omitted from the rendered pages. Up to postext 1.24, such items disappeared silently without a warning. |
| `paragraphCitedInNote` | A resource configured for after-paragraph placement (`position: 'paragraph'`) is cited exclusively inside footnotes (including chapter-end notes), with no `:ref` in running text, no `::resource` embed, and no placement in an earlier chapter. Because notes sit outside the main flow, there is no body paragraph for the resource to follow. `resourceId` names it; points at its first `:ref` inside a note, with no page. | Omitted from the pages. Cite the resource in the running text as well, embed it with `::resource`, or give it a floating placement. |
| `shortListSplit` | A list of `items` items—considered short under `bodyText.shortListMaxItems`—was split across two columns or pages. Under `bodyText.shortListSplit: 'warn'`, every split short list is reported; under `'avoid'`, only lists too tall to fit whole in any column. Reported once per list, pointing at the list with the page of its first item. Since postext 1.28. | The list splits at the column break. |
| `stack`, `citationBreak`, `operatorBreak`, `wordTie` | Line-craft warnings: two consecutive lines in the same column starting (`edge: 'start'`) or ending (`'end'`) with the same word or the same `bodyText.stackMinCharacters` characters (`stack`, 1.73); a line starting with a numbered citation after a word, or splitting one (`citationBreak`, 1.79); a line starting or ending on a lone operator sign such as `=` or `±` (`operatorBreak`, 1.79); or two tied words separated across a break (`wordTie`, 1.100). `text` holds the repeated text, citation, or sign, and `lines` holds the two lines. `'warn'` (on `bodyText.stacks`, `citationBreaks`, `operatorBreaks`, `wordTies`) reports every occurrence; `'avoid'` reports only those the line breaker had to keep. | The lines render as broken. |
| `hyphenLadder` | More than `max` consecutive lines in a paragraph end with a hyphen (`bodyText.hyphenation.maxConsecutive`): `lines` gives the count and `text` holds the lines. Under `bodyText.hyphenation.ladders: 'warn'`, every ladder is reported; under `'avoid'`, only ladders the line breaker could not eliminate. Reported once per ladder, pointing at its lines with the page of the first. Since postext 1.74. | The lines render as broken. |
| `lastWordDivided` | The final line of a paragraph consists solely of the remainder of a word hyphenated on the preceding line: `word` is the word as printed across both lines, hyphen included. Under `bodyText.hyphenation.lastWord: 'warn'`, every occurrence is reported; under `'avoid'`, only those the line breaker had to keep. Points at the last two lines with their page. Since postext 1.74. | The lines render as broken. |
| `tocGroupSplit` | A table-of-contents group marked to stay together (`toc.groups.keepTogether` or `:::toc{keep="…"}`), headed by `title` across `columns` columns, had to break—either because it is taller than a full column or because its starting column was shortened by a page-span box or adjacent float. Reported once per group, pointing at the `:::toc` directive with its starting page. Since postext 1.34. | The group splits across columns; when `toc.groups.continuation` is configured, each subsequent column opens with the group's header row and continuation mark. |
| `listCaptionMissing`, `listCaptionLonger` | A resource listed by `:::toc{of}` lacks a caption (`resourceId`), or its `listCaption` is longer. Since postext 1.119. | Number and page alone, or the short caption. |
| `openerFloat` | A float—a figure, table, strip (`resourceId`), or floated box—landed on a chapter opener page under `layout.openerFloats: 'warn'`. Reported once per float, pointing at the citing block (or the box) with its page. Since postext 1.28. | The float stays on the opener page; setting `'avoid'` moves it to the first available slot afterward. |
| `headingClaimsColumn` | An in-column heading (`span: 'column'`) reserves the entire height of its column, pushing the body text that follows into the next column or page (`level` gives the heading level; `element` names the lowest-reaching design element, omitted when `minHeight` sets the height). Reported once per heading with its page. Page-span openers, headings on single-column pages, and headings followed by explicit breaks are excluded. Since postext 1.43. | Subsequent text begins in the next column or page. Set `reserve: false` on the element, lower `minHeight`, or switch to `span: 'page'` to clear it. |
| `fontFallback` | Text was set in a face (`family`, `weight`, `style`) that the active font set could not supply at build time. `reason: 'missing'` means no matching face was loaded or installed (or it had not finished loading); `'synthesized'` means the family lacks that weight or slant, so the browser substituted another cut or synthesized faux bold/italic (for example, rendering 600 from 700, or 700 italic from a family with only 400 regular). Checked whenever a font set is available (`document.fonts`, a worker's `self.fonts`, or `BuildDocumentOptions.fontSet`) and controlled by `debug.warnings.missingFont`. Carries no page or source range. | Text is measured and painted with the fallback or synthesized face; line breaks will shift once the true face loads. See [Loading fonts before layout](#loading-fonts-before-layout). |
| `glyphFallback` | A face (`family`, `weight`, `style`) lacked glyphs for certain characters in the text: `characters` lists the first 24 distinct missing characters, `count` gives the total, and `supplier` names the fallback family that drew them (such as generic `serif`), omitted when the OS supplied a system font. Reported once per face. In browsers and workers, the engine probes coverage using a sentinel font declared in the font set (`installGlyphProbe`, called automatically by `prepareFonts` and the layout worker); elsewhere it inspects the `cmap` tables of files registered with `registerFontCoverage`, as the CLI does. Controlled by `debug.warnings.missingFont`. Carries no page or source range. Since postext 1.52. | Missing characters render from another font whose metrics and proportions may clash with the body face. Choose a family that covers the required script or add a `symbolFont`. |
| `glyphFallbackAt` | Pinpoints a specific block containing characters missing from its face—supplying the location that `glyphFallback` omits. Reported once per block, face, page, and supplying family (capped at 200 per document): `characters` lists the missing glyphs and `supplier` names the fallback family from the font stack (such as `symbolFont`), omitted when no configured family covers them. Points at the block identified by `blockId`. Characters supplied by `symbolFont` are not reported as `glyphFallback`. | Drawn from `supplier`; if none is available, the PDF prints empty boxes (tofu). Configure a `symbolFont` that covers these glyphs. |

The table above covers warnings any document can trigger. Feature-specific warning kinds are documented alongside their features: comics (`comicPanelCount`, `comicBalloonOverflow`, and others) on [Comics](Comics), videos (`videoWithoutUrl`, `videoUrlInvalid`, `videoWithoutPoster`) under [Resources](Document-Format-Resources), citations and indexes (`unknownCitationKey`, `referencesUnreadable`, `indexMark`, and others) under [Notes and references](Document-Format-Notes-and-References), Chinese, Japanese, and Arabic text (`cjkLooseLine`, `rubyExceedsLeading`, `arabicMarksExceedLeading`, and others) on each script's guide, and line-breaking diagnostics (`raggedLine`, `unbreakableWordOverflow`, `numberOverflow`, `wordDividedByCharacter`, `wordDividedBySyllable`) under [Justification](Hyphenation-and-Justification).

Resource warnings—such as an unknown table style, a ragged table grid, or a broken reference inside a caption, note, or cell—point to the resource's first embed or reference in the text and are reported once per resource. Only resources actually referenced by the document are checked, so building a single chapter flags only the tables that chapter cites rather than every table in the book.

```ts
import { buildDocument, formatWarning } from 'postext';

const doc = buildDocument({ markdown: 'See :ref{id="fig-map"}.\n\n:::sidebar\nNotes.' }, config);
for (const w of [...(doc.warnings ?? []), ...(doc.contentWarnings ?? []), ...(doc.configWarnings ?? [])]) console.warn(formatWarning(w));
// Unknown resource id "fig-map" in :ref — it prints "?" (or its text= label), with no number or link (page 1, offset 4)
// Unknown directive ":::sidebar" — the line is set as text (page 1, offset 25)

// Narrow on `kind` to read the fields of a kind.
const missing = (doc.contentWarnings ?? []).flatMap((w) => (w.kind === 'unknownResourceId' ? [w.resourceId] : []));
```

`formatWarning(w)` produces a concise, one-line English message for any warning. If your application localizes diagnostics, switch on `w.kind` and keep a default branch, since minor releases may introduce new kinds.

Two helpers let you run targeted checks outside a full render:

- `collectContentWarnings(markdown, config, resources)` gathers content warnings without running layout (returning the same diagnostics without `pageIndex`)—handy for linting text as the author types.
- `collectHeadingDesignCuts(doc)` inspects a finished VDT for heading designs whose text clips past the bottom of their page or column (`kind: 'headingDesignCut'`; see [Reserved height](Configuration-Headings#reserved-height)). Layout itself does not emit this warning, and `formatWarning` formats its entries too.

The Sandbox's **Checks** panel surfaces every one of these diagnostics.

Renderers report paint-time problems separately via an `onWarning` callback on `renderPageToCanvas`, `renderPage`, and `renderToCanvas` (`RenderPageOptions`), `renderToHtml` and `renderToHtmlIndexed` (`RenderHtmlOptions`), and `renderToPdf` (`RenderToPdfOptions`, including through the PDF worker). Render warnings are not stored in the VDT because what a host can supply—such as registered image assets or embedded SVG fonts—can change after layout completes:

- **`missingImage`**: an image (figure, table-cell image, callout icon, or design image) had no drawable asset and painted as a neutral placeholder. Reported once per `fileId` per render call, carrying `pageIndex`, `resourceId` (when known, as for figures and cell images), and `documentIndex` in multi-document PDF renders. "No drawable asset" means no `registerResourceImage` entry for canvas, no URL returned by `resourceImageUrl` for HTML, or no decodable bytes from `resourceBytes` for PDF. A bitmap or SVG resource with no `fileId` at all paints as a placeholder silently without warning.
- **`svgFontUnavailable`** (`family`, `weight`, `style`) and **`svgFontsTooLarge`** (`bytes`, `maxBytes`): emitted by hosts that inline fonts into SVG pictures (`registerSvgImage`, `registerBundleImages`, `bundleImageUrl`, `renderToHtml` with `inlineSvgFonts`, and `postext-epub`; see [Fonts in SVG text](Configuration-Resources#fonts-in-svg-text)), carrying `fileId` and `resourceId`. `svgFontUnavailable` means a font named by the SVG had no embeddable face (falling back to another font), while `svgFontsTooLarge` means the faces exceeded the size cap and none were embedded.

```ts
import { buildDocument, renderPage, type RenderWarning, type Resource } from 'postext';

const map: Resource = {
  id: 'fig-map', typeId: 'figure', kind: 'bitmap', caption: 'The route.', createdAt: 0, updatedAt: 0,
  bitmap: { fileId: 'map-file', format: 'png', width: 1200, height: 800 },
};
const doc = buildDocument({ markdown: 'See :ref{id="fig-map"}.', resources: [map] }, config);

const warnings: RenderWarning[] = [];
const canvas = renderPage(doc.pages[0], doc, { onWarning: (w) => warnings.push(w) });
// Until 'map-file' is registered with registerResourceImage:
// [{ kind: 'missingImage', fileId: 'map-file', resourceId: 'fig-map', pageIndex: 0 }]
```

### Rendering a page to a bitmap

Every page can be rasterized on its own. Call `renderPage(page, doc)` to get an `HTMLCanvasElement` sized to the page's exact pixel dimensions at the configured DPI—ready to mount in the DOM, export as PNG, or hand off to an image pipeline:

```ts
import { buildDocument, renderPage } from 'postext';

const vdt = buildDocument(content, config);

// Render page 3 (zero-indexed) to a bitmap canvas
const pageNumber = 2;
const page = vdt.pages[pageNumber];
if (!page) throw new Error(`Page ${pageNumber} does not exist`);

const canvas = renderPage(page, vdt);
// canvas.width / canvas.height are the page bitmap size in pixels

// Show it in the DOM
document.body.appendChild(canvas);

// …or export it as a PNG data URL
const pngDataUrl = canvas.toDataURL('image/png');

// …or get a Blob for download / upload
canvas.toBlob((blob) => {
  if (blob) saveAs(blob, `page-${pageNumber + 1}.png`);
}, 'image/png');

// …or grab raw RGBA pixels
const ctx = canvas.getContext('2d')!;
const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
```

If you already own a canvas element (for example, one mounted inside a custom viewer layout), call `renderPageToCanvas(page, doc, canvas)` instead: it resizes and paints directly into your canvas rather than allocating a new one.

To rasterize an entire document, map over `vdt.pages`:

```ts
const bitmaps = vdt.pages.map((page) => renderPage(page, vdt));
```

#### Live example: a page as an image

Here is the same flow running live in the browser. The pen imports the latest `postext` release from a CDN, waits for web fonts to load, lays out a short two-column document, paints its first page to a canvas, and offers that bitmap as a PNG download. Click *Run on CodePen* to edit the Markdown or configuration and watch the page repaint on every change.

> **Runnable example: Postext · render a page to an image** — Lay out a markdown document with postext and rasterise its first page to a canvas / PNG. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/render-page))

### React

`postext/react` exports `createLayout(content, config?)`, which returns a React component that lays out the document once on mount and renders each page as a `<canvas>` inside a wrapper `<div>`:

```tsx
import { createLayout } from 'postext/react';

const Article = createLayout(
  { markdown: '# Hello\n\nThe first paragraph of the article.' },
  { page: { sizePreset: '17x24' } },
);

export function ArticlePage() {
  return <Article className="pages" style={{ maxWidth: 480 }} />;
}
```

- **Static, main-thread layout.** Pages render at the document's configured DPI and scale visually to fit the container's width. Because `content` and `config` are captured when `createLayout` is called, create a new component if you need to display different content. For live, editable previews, run layout in the [Web Worker](#running-layout-in-a-web-worker) and paint via `renderPageToCanvas`, as shown in the React example below.
- **Load fonts and images beforehand.** Ensure the document's web fonts are loaded before the component mounts, and register any images with `registerResourceImage`. If the Markdown contains `$`, the component initializes the [math engine](Configuration-Lists-and-Maths#starting-the-math-engine) automatically.
- **Keep React out of the main entry.** The core `postext` entry never imports React—only `postext/react` does. `createLayout` remains exported from `postext` for backwards compatibility, but it is deprecated: calling it lazy-loads `postext/react` and suspends until the chunk arrives (React re-renders automatically). Always import `createLayout` from `postext/react` in new code.
- **Suspense requirement for the deprecated export.** Because the deprecated `postext` export suspends while loading `postext/react`, it requires a concurrent root (`createRoot`) or an enclosing `<Suspense>` boundary. Under a legacy `ReactDOM.render` root or `renderToString` without a boundary, React will throw. `react` remains a peer dependency so bundlers can resolve that lazy import cleanly.

### Resolving defaults

Postext configurations can be sparse—you only specify what you want to override. When you need a fully hydrated object for inspection, UI forms, or diffing, pass your partial section to its resolver function:

```ts
import { resolvePageConfig, resolveBodyTextConfig } from 'postext';

const fullPage = resolvePageConfig({ sizePreset: '21x28' });
// => { sizePreset: '21x28', width: { value: 21, unit: 'cm' }, height: { value: 28, unit: 'cm' },
//      margins: { top: { value: 2, unit: 'cm' }, ... }, dpi: 300, cutLines: { enabled: false, ... }, ... }

const fullBody = resolveBodyTextConfig({ fontFamily: 'Inter' });
// => { fontFamily: 'Inter', fontSize: { value: 8, unit: 'pt' }, lineHeight: { value: 1.5, unit: 'em' }, ... }
```

Every top-level configuration section has its own resolver: `resolvePageConfig`, `resolveLayoutConfig`, `resolveBodyTextConfig`, `resolveHeadingsConfig`, `resolveHeadingStylesConfig`, `resolveTocConfig`, `resolvePartsConfig`, `resolveUnorderedListsConfig`, `resolveOrderedListsConfig`, `resolveMathConfig`, `resolveTableStyleConfig`, `resolveCaptionStyleConfig`, `resolveDiagramStyleConfig`, `resolveParagraphStylesConfig`, `resolveCalloutStylesConfig`, `resolveHeaderFooterConfig`, `resolveDebugConfig`, `resolveHtmlViewerConfig`, and `resolvePdfGenerationConfig`—plus `resolveDesignSlot` for an individual header, footer, or opener slot. Color palettes are resolved separately with `applyPaletteToConfig(config)`, `applyPaletteToResolvedConfig(resolved, palette)`, and `resolveColorValue(value, palette, fallback)` (see [Color Palette](Configuration-Fonts-Colors-and-Viewers#color-palette)).

When a section inherits defaults from another section, pass those already-resolved parent sections as extra arguments. For example, `resolveUnorderedListsConfig` and `resolveOrderedListsConfig` accept the resolved body text so `fontFamily` and `color` cascade naturally; `resolveCalloutStylesConfig` takes resolved body text, headings, and unordered lists (see [Callout styles](Configuration-Callout-Boxes#callout-styles)); and `resolveHeadingStylesConfig` takes resolved page, body text, and both list sections. Check the package's TypeScript declarations for exact signatures:

```ts
import { resolveBodyTextConfig, resolveUnorderedListsConfig } from 'postext';

const body = resolveBodyTextConfig({ fontFamily: 'Inter' });
const lists = resolveUnorderedListsConfig({ bulletChar: '—' }, body);
// => lists.fontFamily === 'Inter' (inherited)
```

Static default constants—the base values before any cascade—are exported alongside the resolvers: `DEFAULT_PAGE_CONFIG`, `DEFAULT_CUT_LINES`, `DEFAULT_PAGE_NUMBERING`, `PAGE_SIZE_PRESETS`, `DEFAULT_LAYOUT_CONFIG`, `DEFAULT_COLUMN_RULE`, `DEFAULT_COLUMN_BALANCING`, `DEFAULT_BODY_TEXT_CONFIG`, `DEFAULT_HYPHENATION_CONFIG`, `DEFAULT_HEADINGS_CONFIG`, `DEFAULT_UNORDERED_LISTS_STATIC`, `DEFAULT_ORDERED_LISTS_STATIC`, `DEFAULT_PARAGRAPH_STYLES`, `DEFAULT_CALLOUT_STYLES`, `DEFAULT_CALLOUT_STYLE_STATIC`, `DEFAULT_PARTS_CONFIG`, `DEFAULT_HEADING_STYLES`, `DEFAULT_TOC_CONFIG`, `DEFAULT_MATH_CONFIG`, `DEFAULT_DIAGRAM_STYLE_CONFIG`, `DEFAULT_DEBUG_CONFIG`, `DEFAULT_HTML_VIEWER_CONFIG`, `DEFAULT_PDF_GENERATION_CONFIG`, `DEFAULT_COLOR_PALETTE`, `DEFAULT_MAIN_COLOR`, `DEFAULT_MAIN_COLOR_ID`, `DEFAULT_MAIN_COLOR_NAME`, and `DEFAULT_MAIN_COLOR_HEX`. You can also import header/footer slot defaults (`DEFAULT_HEADER_FOOTER_SLOT`, `DEFAULT_HEADER_SLOT`, `DEFAULT_FOOTER_SLOT`, `DEFAULT_TEXT_ELEMENT`, `DEFAULT_RULE_ELEMENT`, `DEFAULT_BOX_ELEMENT`) and the locale-aware `defaultResourceTypes(locale)` (see [Resource types](Configuration-Resources#resource-types)).

### Stripping defaults

Before saving a configuration to `localStorage`, a database, or a project file, run it through `stripConfigDefaults` to drop every property that already matches its default. The result is compact, readable, and stores only intentional overrides:

```ts
import { stripConfigDefaults } from 'postext';

const minimal = stripConfigDefaults(fullConfig);
// Only properties that differ from defaults remain
```

Section-level strippers mirror the resolvers one for one: `stripPageDefaults`, `stripLayoutDefaults`, `stripBodyTextDefaults`, `stripHeadingsDefaults`, `stripHeadingStylesDefaults`, `stripTocDefaults`, `stripPartsDefaults`, `stripUnorderedListsDefaults`, `stripOrderedListsDefaults`, `stripMathDefaults`, `stripTableStyleDefaults`, `stripCaptionStyleDefaults`, `stripDiagramStyleDefaults`, `stripParagraphStylesDefaults`, `stripCalloutStylesDefaults`, `stripHeaderFooterDefaults`, `stripDesignSlotDefaults`, `stripDebugDefaults`, `stripHtmlViewerDefaults`, and `stripPdfGenerationDefaults`.

Because several defaults depend on context, `stripConfigDefaults` evaluates each value against the effective defaults for the configuration you pass. For instance, column balancing defaults to off on a character grid and in vertical text; `bodyText.avoidWidows` defaults to off on a character grid (and `bodyText.avoidOrphans` too in the `japan` region); and footnotes, captions, and indexes adapt to the document language. Accordingly, `headings.balancing.enabled: true` is preserved where balancing defaults to off, while `false` is stripped; `bodyText.avoidWidows: true` is preserved on a character grid in the same way. When calling a section stripper directly, pass that context explicitly: `stripHeadingsDefaults(headings, balancingOnByDefault(config))`, `stripIndexDefaults(index, locale)`, `stripCaptionStyleDefaults(captionStyle, locale)`, `stripFootnotesDefaults(footnotes, locale, writingMode)`, and `stripBodyTextDefaults(bodyText, locale, avoidWidowsByDefault(config), avoidOrphansByDefault(config))`.

Explicitly empty values are preserved whenever "empty" differs from the inherited default. A heading style inherits the document's header and footer when omitted, so an explicit empty slot (such as `footer: { elements: [] }` on a cover) is kept—and so are empty `margins`, `layout`, and `bodyStyle` overrides. Likewise, resetting a single heading level back to its base default under customized document-wide heading settings stays intact, and `calloutStyles: []` or `chipStyles: []` remain empty arrays because omitting them would restore the built-in styles. In every case, `resolveAllConfig(stripConfigDefaults(config))` round-trips identically to `resolveAllConfig(config)`.

### Parsing

Postext exports its Markdown parser and frontmatter reader directly. Use them to inspect structure before running layout, or to drive companion tools with the exact block model Postext uses:

```ts
import { parseMarkdown, extractFrontmatter } from 'postext';

const source = '---\ntitle: Chapter One\n---\n\n# Opening\n\nThe story begins here.';

const { metadata, content } = extractFrontmatter(source);
// metadata.title === 'Chapter One'

const blocks = parseMarkdown(content);
// => [ { type: 'heading', level: 1, text: 'Opening', … },
//      { type: 'paragraph', text: 'The story begins here.', … } ]
```

See [Document Format](Document-Format) for every Markdown construct Postext recognizes.

### Source map of a laid-out document

Once a document is laid out, three query helpers let editors, inspectors, and click-to-source viewers map between page coordinates and source inputs without re-running layout:

- **`sourceAt(doc, pageIndex, x, y, options?)`** returns the elements at a given point on a page, ordered innermost first. Each entry carries a stable `id`, its bounding `rect`, and its `source` (a Markdown offset range, a configuration JSON pointer, a page-fence attribute, or a resource).
- **`elementsForSource(doc, start, end, options?)`** maps a Markdown character range to the rendered elements it produced, page by page.
- **`findElement(doc, id)`** locates an element again after a relayout using its stable ID.

All three read metadata stamped onto the VDT during layout. For incremental repaints, `composedPagePaintKey(page)` tells you whether a composed page's visual output matches its previous build. For the full taxonomy of source kinds, stable IDs, and partial relayout on composed pages, see [Composed pages › Source map](Composed-Pages#source-map).

### How text is measured

Postext measures each word from its face's font file with HarfBuzz, compiled to WebAssembly, the same way on the page, in a layout worker, in Node, and in the command line. A book therefore breaks into the same lines in every browser and on every operating system. Up to 1.118 the browser's canvas measured on the page and in the worker, and the command line measured with Skia; each used its own font engine, so a line could break one word earlier on one machine than on another.

- **The engine needs each face's file.** `prepareFonts`, `buildDocumentWithFonts`, and `withLoadedFonts` hand it every file they can find: the files your `resolve` returns, those registered with `registerFontBytes` or `registerFontUrl`, a bundle's faces (`loadBundleFonts`), and the page's own `@font-face` rules when the style sheet can be read (a sheet served from another origin without CORS cannot). A face added only as a `FontFace` built in script gives the engine no file, so register its bytes or URL as well.
- **A face with no file** is still measured by the canvas and listed in the report's `measuredByCanvas`. Its lines can differ from one browser to another.
- **`buildDocument` on its own** measures the way the last of these calls set up. Called before any of them, it measures with the canvas.
- **HarfBuzz's binary** (`harfbuzz.wasm`, 440 KB) loads once: from beside the `postext/shaping` module, then from the harfbuzzjs release on jsDelivr. Pass `harfbuzzWasm` (a URL, or the bytes) to load it from elsewhere. If it cannot load, the page measures with the canvas and says why on the console.
- **`measure: 'canvas'`** (an option of `prepareFonts`, `buildDocumentWithFonts`, `loadBundleFonts`, and `createLayoutWorker`) keeps the browser's canvas, as up to 1.118. It stays for one release.

### Loading fonts before layout

Typesetting depends on accurate glyph metrics from the moment layout begins. If a typeface has not finished loading when `buildDocument` runs, canvas text measurement silently falls back to a system font and produces wrong line breaks.

`prepareFonts` prevents that by loading every face your configuration and text need before the first build—covering body text, headings, lists, callout titles and bodies, tables, design text, running heads, tables of contents, code blocks, and comic lettering across every configured weight and style (including all four cuts of the body family, since `**` and `*` introduce bold and italic). Each face is loaded for the specific characters present in your document, so families split into `unicode-range` subsets (Latin Extended, Greek, Arabic, or the CJK slices on Google Fonts and Fontsource) fetch only the slices your text actually uses.

```ts
import { prepareFonts, buildDocument, buildDocumentWithFonts } from 'postext';

// The host's files: the PDF font provider's contract, so one function serves both.
async function resolve(family: string, weight: number, style: 'normal' | 'italic') {
  const id = family.toLowerCase().replace(/\s+/g, '-');
  return `https://cdn.jsdelivr.net/npm/@fontsource/${id}@5/files/${id}-latin-${weight}-${style}.woff2`;
}

const report = await prepareFonts(content, config, { resolve });
// report.loaded, report.missing, report.synthesized: { family, weight, style }[]
const doc = buildDocument(content, config);

// Or in one call: prepare, build, load any face the pages used that was not there, build again.
const same = await buildDocumentWithFonts(content, config, { resolve });
```

- **Declared vs. resolved faces.** Faces already declared on the page (via `@font-face` rules or previously added `FontFace` objects) are loaded through the active font set (`document.fonts.load`, or `self.fonts` inside a worker). Undeclared faces are requested from `resolve(family, weight, style, { text, codePoints })`, which may return a single file (bytes or URL), an array of files (subset slices), `{ source, unicodeRange, weight, style }` descriptors for a slice or variable axis range, or `null`. Once all downloads finish, the engine adds the `FontFace` instances in deterministic order—following the configuration order and each resolver response's slice order (for example, `latin`, then `latin-ext`, then `greek`)—so font matching never depends on network arrival order. Loaded files are also registered in the shared font registry used by [SVG pictures](Configuration-Resources#fonts-in-svg-text) and layout workers. A resolver can alternatively inject a stylesheet itself and return `null`.
- **The font report.** `prepareFonts` returns a report breaking faces down into `loaded` (answered by a loaded or installed face), `missing` (unavailable), and `synthesized` (cuts the browser would fake from another weight or slant), along with `added` (the count of `FontFace` objects added from your resolver). `timeoutMs` (default `10_000`) caps how long to wait; any face still pending when it expires counts as missing. Outside browsers where no font set exists (such as Node), `prepareFonts` is a no-op and reports every face as loaded.
- **One-shot load and build.** `buildDocumentWithFonts(content, config, options)` prepares fonts, runs `buildDocumentAsync`, inspects the faces actually used on the laid-out pages, loads any newly discovered face (requesting weights that only emerge during layout from `resolve` even if another weight could stand in), and rebuilds—up to two extra passes. `withLoadedFonts(build, options)` wraps any custom build function the same way, making it easy to handle chapter-by-chapter books or `buildBundle`. Pass `options.onFonts` to receive the final font report.
- **Post-build verification.** Any face that remained unavailable during layout is recorded in `doc.contentWarnings` as `fontFallback` (see [Warnings in the document](#warnings-in-the-document)).

**Figure styles.** A text style with a [`figureStyle`](Configuration-Fonts-Colors-and-Viewers#figure-styles) renders through a *feature family*—the base family name followed by `@` and its OpenType feature tags (such as `EB Garamond@onum`). `prepareFonts` and `resolve` look up the base family, and the engine registers the feature family from those same font files using the `featureSettings` descriptor. In a layout worker, `FontPayload` accepts an optional `featureSettings` field with `family` set to the feature family name and `buffer` holding the base font bytes. Several utilities help manage feature families:

- `configFeatureFamilies(config)` lists every feature family a configuration uses.
- `setFigureStyleFamilies((family) => boolean)` tells the engine which families support OpenType figure features when the host does not supply raw font files (other families keep their default figures).
- `baseFontFamily`, `featureFamilyParts`, and `withFigureStyle(fontFamily, figureStyle)` parse and construct feature family names.
- `freezeFontFeatures(bytes, features)` returns a copy of a TrueType or OpenType font whose `cmap` bakes single-substitution features directly into character mappings—useful for canvases that ignore OpenType `font-feature-settings`, such as Skia in Node.

**Late-arriving fonts.** Fonts that finish loading after a build are detected automatically. For each font set, Postext snapshots which faces were loaded per family; at the start of every build (only when the set has changed size, is actively loading, or has finished loading a face), it evicts cached measurements for any family whose loaded faces changed. To trigger relayouts reactively in a live UI, pair `watchFonts(fontSet)`—which coalesces bursts of arriving slices to at most once per animation frame—with `onFontsChanged(listener)`:

```ts
import { watchFonts, onFontsChanged } from 'postext';

const stop = watchFonts();                         // document.fonts by default
const off = onFontsChanged((families) => relayout());
```

`prepareFonts` starts watching its target font set automatically unless you pass `watch: false`.

### Measurement cache

Measuring text is the most expensive step in typesetting. Postext uses two layers of caching to keep incremental rebuilds fast:

- **A block cache you manage.** `createMeasurementCache()` returns a `MeasurementCache` storing measured paragraphs keyed by text, fonts, column width, line-breaking options, and active hyphenation dictionary. Pass it as the third argument to `buildDocument` (or `buildDocumentAsync`) to reuse measurements across placement passes and across consecutive builds—so typing in an editor only re-measures paragraphs that actually changed. Without a cache, every pass re-measures every block from scratch. Cached paragraphs behave identically to freshly measured ones (fixing a postext 1.4.1 bug where cached paragraphs lost their runt-last-line flag, causing runt tightening and column balancing to diverge). Each cache also tracks the font generation under which it was populated: whenever faces of a family load or unload, the next lookup drops blocks set in that family so fallback measurements never linger.
- **Global width caches.** Individual word widths are cached per font string in module-level state shared across builds in the same realm, and pretext maintains its own internal cache. Whenever a family's faces change (at build start, or via `watchFonts`, `prepareFonts`, or `loadBundleFonts`), the engine evicts that family's word widths and clears pretext's cache (which is not indexed by family).

```ts
import { buildDocument, createMeasurementCache, evictFontFamilies, clearMeasurementCache } from 'postext';

const cache = createMeasurementCache();
let doc = buildDocument(content, config, cache);

// A face of "EB Garamond" was added to document.fonts: the next build sees it,
// with the same cache, and measures that family again.
doc = buildDocument(content, config, cache);

// A host that changes faces the engine cannot see (a font set of its own) says so:
evictFontFamilies(['EB Garamond']);   // that family's widths and cached blocks
clearMeasurementCache();              // every family
```

If your application measures text blocks directly, `cachedMeasureBlock(text, font, maxWidthPx, lineHeightPx, options, cache)` and `cachedMeasureRichBlock(spans, normalFont, boldFont, italicFont, boldItalicFont, maxWidthPx, lineHeightPx, options, cache)` take the same arguments as `measureBlock` and `measureRichBlock` with `cache` appended at the end.

### The line breaker (WebAssembly)

Postext breaks paragraphs into lines using Knuth–Plass optimal line breaking. Since postext 1.33, the engine runs a Rust implementation compiled to WebAssembly (30 KB, bundled inside the package). It executes the exact same arithmetic in the exact same order as the TypeScript fallback, producing identical line breaks while laying out a full book roughly 15% faster—with zero configuration required:

- In Web Workers, Node, and Bun, the WASM module compiles synchronously on the first paragraph.
- On a browser's main thread—where browsers disallow synchronous compilation for modules of this size—it compiles asynchronously in the background while the TypeScript breaker handles any immediate calls. Call `await initLineBreaker()` before your first layout to use WebAssembly from paragraph one; it resolves to `false` if WebAssembly is unavailable.
- In environments without WebAssembly, or under a strict Content Security Policy (`script-src` without `'wasm-unsafe-eval'`), Postext transparently falls back to the TypeScript breaker.

Because both implementations produce identical breaks, switching between them never alters a layout. Call `useWasmLineBreaker(false)` if you want to pin the TypeScript implementation for comparison or benchmarking.

```ts
import { initLineBreaker, buildDocument } from 'postext';

await initLineBreaker(); // optional: the first layout already uses it
const doc = buildDocument({ markdown }, config);
```

### Global state shared in one page

A handful of Postext caches and registries live in module-level state, shared by everything that imports `postext` inside the same JavaScript realm. A page and its scripts share one realm, whereas every `<iframe>` and every Web Worker has its own. Single-document apps never notice this, but pages hosting multiple documents at once—such as side-by-side previews or a gallery of live examples—should keep these shared resources in mind:

- **Resource images.** `registerResourceImage(fileId, image)` writes to a single map keyed by `fileId`, read by `renderPage` and `renderPageToCanvas`. If two documents both register `figure.svg`, the second registration overwrites the first for both. Namespace `fileId`s per document and call `unregisterResourceImage(fileId)` or `clearResourceImages()` on cleanup; cached canvas rasters share the same key and are evicted alongside the image.
- **Text measurements.** Word widths are cached per font string and text across the realm. When faces of a family load or unload, the engine clears that family's widths for all documents (see [Loading fonts before layout](#loading-fonts-before-layout)); `clearMeasurementCache()` wipes everything.
- **Resolved configurations.** Each configuration object is resolved once and cached against its object reference. Before reusing that cache, every build checks whether the object mutated in place by comparing its serialized form (one `JSON.stringify`—around 0.1 ms for a 55 KB book config and 1.5 ms for a 240 KB one), so deep mutations like `config.bodyText.fontSize = …` or palette edits trigger re-resolution automatically. Call `invalidateConfig(config)` to force eviction manually. Hosts caching layouts by configuration can use `stableStringify` and `hashString` to build key-order-independent cache keys.
- **Hyphenation language.** Each build sets the realm-wide hyphenation language to its document's `bodyText.hyphenation.locale`. Standalone calls to `hyphenateText(text)` and `layoutDesignSlot` inherit the last build's language unless you pass a locale explicitly—prefer `hyphenateText(text, 'es')`.
- **Math engine.** One MathJax instance and rendered-formula cache serve the entire realm; `initMathEngine()` initializes it once for all documents.
- **Line breaker.** One compiled WebAssembly line breaker serves the realm; `useWasmLineBreaker(false)` disables it globally.

For complete isolation, give each document its own realm: put each live example inside an `<iframe>` (as CodePen embeds do), or run a dedicated [layout worker](#running-layout-in-a-web-worker) per document to isolate measurements and hyphenation state (while keeping resource image IDs namespaced on the page).

### Word documents (`postext/word`)

The `postext/word` subpath reads and writes Microsoft Word (`.docx`) files with no DOM required—working identically in the browser, inside a Web Worker, or in Node. Both the Sandbox's Word dialogs and the CLI's `docx` and `import-docx` commands are built on it (see [Command line › docx and import-docx](Command-Line#docx-and-import-docx) and [Sandbox › Word documents](Sandbox-Books-Word-and-Saving#word-documents)). Available since postext 1.68.

```ts
import { buildDocument } from 'postext';
import { semanticDocx, facsimileDocx, planWordFonts, isExportedDocx, applyDocxEdits } from 'postext/word';
import { decompressWoff2 } from 'postext-pdf';

const chapters = [{ id: 'ch1', title: 'Field notes', markdown }];   // the same ids at export and import

// Formatted: flowing text with the book's design, its faces embedded.
const fonts = await planWordFonts(faces, { decompressWoff2 });   // faces: { family, weight, style, files }[]
const formatted = await semanticDocx({ chapters, config, resources, resourceBytes, fonts, title: 'Field notes' });

// Semantic: the same text as content only, in plain Word styles.
const semantic = await semanticDocx({ chapters, config, resources, resourceBytes, design: 'plain', title: 'Field notes' });

// Page facsimile: the laid-out pages, every line in a fixed text box.
const docs = chapters.map((c) => buildDocument({ markdown: c.markdown, resources }, config));
const facsimile = await facsimileDocx({ docs, chapters, resources, resourceBytes, fonts });

// The corrected file, merged into the book as it is now.
if (isExportedDocx(edited)) {
  const result = applyDocxEdits(edited, { chapters: current, resources });
  for (const e of result.edits) console.log(e.status, e.reason ?? '', e.before, '→', e.after);
  if (result.changed) save(result.chapters, result.resources);
}
```

- **`semanticDocx(options)`** generates a flowing `.docx` file as a `Uint8Array`. It accepts `chapters` (`{ id, title?, markdown }`), `config`, `resources` paired with `resourceBytes(fileId)`, `rasterizeSvg(svg, width, height)` for the PNG fallback Word expects alongside an SVG (without it, SVGs are skipped), `fonts` (prepared by `planWordFonts`), `title`, `author`, `date` (pass a fixed ISO date for reproducible output), and `onWarning` (`{ code, message, chapter? }`) for constructs Word handles differently. Equations require the TeX-to-Word converter, which loads on first use; if unavailable, equations remain raw TeX and raise a `mathUnavailable` warning. Set `design: 'book'` (the default) to carry your book's visual styling into Word as closely as Word allows, or `design: 'plain'` for clean structural content (A4, single column, Arial) using named Word styles.
- **`facsimileDocx(options)`** takes `docs`—one `VDTDocument` per chapter matching the order of `chapters`, the same laid-out chain used for PDF—along with `resources`, `resourceBytes`, `rasterizeSvg`, `fonts`, `title`, `author`, `date`, `onWarning`, and `onProgress(done, total)` to track page output. It writes a page-exact facsimile with every line positioned in a fixed text box, mirroring the PDF for layout review in desktop Word. The older alias `formattedDocx` remains exported.
- **`planWordFonts(faces, options)`** prepares the book's fonts (`{ family, weight, style, files }`, accepting WOFF2 or sfnt across any number of `unicode-range` slices) into the static TrueType faces Word can embed. Pass `decompressWoff2` from `postext-pdf` to decode WOFF2; pass `usedText` and `fontStrings` to drop unused slices and faces; `familySuffix` (default `' PTX'`) disambiguates embedded family names. Its `warnings` array reports skipped faces (`restricted`, `cff`, `variable`, `missing`, `merge-failed`) and faces embedded only for preview and print (`preview-print`).
- **`isExportedDocx(bytes)`** checks whether a `.docx` file contains Postext's round-trip export map without throwing. `readExportMap(files)` extracts the map itself from unzipped entries (via fflate's `unzipSync`), returning `exportId`, `variant`, `engine`, chapter hashes, and the exported text snapshot.
- **`applyDocxEdits(bytes, { chapters, resources })`** synchronously merges edits made in Word back into your current chapters and resources. It returns updated `chapters`, deep copies of any modified `resources`, plus `edits`, `comments`, `variant` (`formatted`, `semantic`, or `facsimile`), `writer`, `design`, `exportId`, and `changed`. Each edit identifies its target (`chapter`, or `resourceId` with `field` set to `caption`, `note`, `alt`, or `cell:<row>:<col>`), `start` and `end` offsets in the current text, `before` and `after`, `kind` (`text`, `format`, `paragraph`, `tracked`), and `status` with `reason`: `applied`, `conflict` (`changed-since-export`, `target-missing`, `no-snapshot`, `overlap`), or `rejected` (`generated`, `citation`, `citation-part`, `format-crosses-markup`, `format-partial`, `bookmarks-lost`, `resource-removed`). Citation edits also include `citation` and `citationPart`. Each comment includes `author`, `text`, and its location (`start` is `-1` when unanchored to exported text). Passing a file that was not exported by Postext throws `DocxReadError`, and chapter IDs must match those used at export (edits to unknown chapters are reported rather than applied).

To import any arbitrary Word document into Postext Markdown, map its Word styles with an import template:

```ts
import { readDocx, parseTemplate, emptyTemplate, analyzeDocx, wordToPostext } from 'postext/word';

const word = readDocx(bytes);                                    // a Uint8Array or an ArrayBuffer
const template = parseTemplate(word.embeddedTemplate) ?? emptyTemplate();
const report = analyzeDocx(word, template, config);              // report.verdict, report.findings
const { chapters, pictures, tables } = wordToPostext(word, {
  template, config, chapters: 'split', existingIds: new Set(), untitledChapter: 'Untitled',
});
```

- **`readDocx(bytes)`** parses a `.docx` archive into a structured Word model containing styles, paragraphs, notes, pictures, `title`, and any `embeddedTemplate` carried by files exported from postext 1.67 or earlier. Non-Word inputs throw `DocxReadError`.
- **`wordToPostext(word, settings)`** converts the Word model into chapters (`{ title, markdown }`), pictures, and tables. The template maps each Word style to a Postext heading, paragraph style, callout box, quotation, or caption. Set `chapters: 'split'` to open a new chapter at every level-1 heading, or `'single'` to keep one chapter. Returned pictures (`id`, `media.bytes`, `caption`, `alt`) and tables (`id`, `model`, `caption`) are ready for your host to persist as resources; `skippedPictures` lists any unsupported EMF, WMF, or TIFF images that were omitted.
- **`analyzeDocx(word, template, config)`** generates the pre-import quality report shown in the Sandbox: active styles, styled-paragraph coverage, and structural findings such as `directFormatting`, `manualHeadings`, and `typedNumbering` with counts and examples.
- **`wordStyleTracking(word, template, config)`** and **`applyStyleTracking(config, tracking)`** transfer character spacing from Word styles onto matching Postext styles that do not set tracking of their own.

### `postext/review`

For reviewing language defaults and box-style merges programmatically, see [WebMCP › postext/review](WebMCP#reviews-a-person-accepts-postextreview) (since postext 1.102).

### InDesign packages (`postext-idml`)

The `postext-idml` package bridges Postext and Adobe InDesign: it exports laid-out pages as an InDesign Markup package (`.idml`) for finishing in InDesign, and imports `.idml` files back into a Postext book. Like Word's page facsimile, export works straight from the page display list with no DOM required. The CLI's `idml` command is built on this package (see [Command line › idml](Command-Line#idml)). Since postext 1.76 it ships as a standalone package (`npm install postext-idml`, or `@postext/idml` on JSR); versions 1.71–1.75 exposed it as the `postext/idml` subpath.

```ts
import { buildDocument } from 'postext';
import { idmlDocument } from 'postext-idml';

const docs = chapters.map((c) => buildDocument({ markdown: c.markdown, resources }, config));
const { bytes, links } = idmlDocument({ docs, resourceBytes, images: 'embed', title: 'Field notes' });
```

- **`idmlDocument(options)`** returns the package `bytes` (`Uint8Array`) and, when `images: 'link'` is chosen, the sidecar image files (`links`: `{ path, bytes }`, with relative paths like `Links/photo.jpg`). Pass `docs` (one `VDTDocument` per chapter in book order), `resourceBytes(fileId)`, `images` (`'embed'` by default, or `'link'`), `title`, `fontStyleName(family, weight, italic)` to override InDesign's face style names when they differ from standard weight/slant names (such as `Roman`), `styleNames` to name paragraph styles for non-frame text by role (`body`, `heading`, `list`, and so on), `forms` (default `true`, converting field-backed chips into interactive InDesign form fields), and `onWarning` (`{ code, message }`).
- **Line breaks, spreads, fonts, and inline objects.** Set `lineBreaks: 'keep'` (the default) to preserve every Postext line break verbatim so InDesign matches the PDF line for line, or `'reflow'` to let InDesign's own composer re-break paragraphs. `spreads` selects `'facing'` (two-page spreads around the spine with a single opening page) or `'single'`, defaulting to `'facing'` whenever `page.margins.mirror` is enabled (the CLI exposes this as `--spreads` since postext 1.78). Supply `fontFile(family, weight, italic)` returning TrueType or OpenType bytes to name faces from their internal font tables (matching how InDesign resolves fonts) and receive a `fonts` array (`{ path, bytes }`) ready to write beside the `.idml` in `Document fonts/<file>`. Set `inlineObjects: false` to omit inline math, music, and color swatches with a `text.inline` warning.
- **Page geometry and color.** Pages are created at their trim size inside spreads (`spreads`), grouped into sections preserving Arabic or Roman folio numbering, using the first page's bleed for the document bleed. Rules, boxes, vector paths, and images map to native InDesign lines, rectangles, polygons, and graphics frames. Authored CMYK colors become process swatches carrying their `colorPalette` names.
- **Stories, frames, and typography.** Each composed-page frame becomes a single text frame with its own story styled after the frame's callout style; frames linked via `next` share a single threaded story, keeping split paragraphs intact as one paragraph. Text outside composed frames becomes one positioned text frame per block. When `fit.shrinkText` scaled a frame's text, its shrunk sizes, leading, indents, tab stops, and paragraph spacing carry over while frame padding stays unscaled. List items retain their marker, tab, and hanging indent; paragraphs retain left, first-line, and right indents, tab stops with alignment and leaders, space after, and forced line breaks; frame padding becomes text-frame inset. Chips keep their text inline over a background rectangle, and empty chips hold space with thin spaces.
- **Interactive form fields.** Chips carrying `field="…"` (see [PDF output › Form fields](Programmatic-Usage-PDF#form-fields)) export as native InDesign form fields styled with the chip's fill and stroke: text boxes for text and numbers (carrying field name, font size, `multiline`, `readonly`, `required`, and `tooltip`), combo boxes for choices with their options, and check boxes with checked/unchecked appearances. The field label is omitted from flow text while keeping its space. Because InDesign form fields cannot natively store default values, number formats, calculations, or alignment, Postext preserves them in script labels (`postext:value`, `postext:format`, and `postext:calc`, supporting numbers and nested calculations) alongside `field.value` or `field.script` warnings. Pass `forms: false` to export form chips as static chips with plain text values.
- **Tables, links, scripts, and SVGs.** Tables export as native InDesign tables (with rounded frames flattened to square, raising `table.radius`). Inline math, music, and color swatches become anchored inline objects; links become InDesign hyperlinks to URLs or pages. Right-to-left text exports in RTL stories (falling back to LTR under `lineBreaks: 'reflow'` with a `text.rtl` warning). Vertical text exports in vertical stories, with `text.vertical.*` warnings flagging unsupported constructs. SVGs are placed directly as SVG, supported by InDesign 2020 and later (`image.svg`).

In the reverse direction, `idmlToPostext` converts an `.idml` package into Postext chapters, configuration, and resources, paired with a fidelity report listing any constructs Postext cannot represent:

```ts
import { createBundle } from 'postext/bundle';
import { idmlToPostext, importBundleInput } from 'postext-idml';

const result = idmlToPostext(bytes, { layout: 'auto', linkBytes: (link) => pictures.get(link.name) });
console.log(result.report.verdict, result.report.findings);
const { bytes: book } = await createBundle(importBundleInput(result));
```

- **`idmlToPostext(bytes, options)`** runs synchronously. Choose `layout: 'pages'` for page-by-page composed pages, `'flow'` for a reflowable book, or `'auto'` (the default, with `reason` explaining the choice). Provide `linkBytes(link)` to resolve external linked assets; unresolved links appear in `missingLinks`. The returned object contains `chapters`, `config`, `resources` (with `files`), required `fonts`, and `report`—a `verdict` (`faithful`, `approximate`, or `lossy`) plus `findings` carrying `severity`, `message`, and `count`. Pass the result to **`importBundleInput(result)`** to feed `createBundle` from `postext/bundle`.
- Forced line breaks in the source remain preserved by enabling `bodyText.justifyHardBreaks`, so books exported from Postext round-trip with identical line breaks. Documents authored directly in InDesign import with expected losses documented in the report; for full InDesign-to-Postext porting workflows, use the [agent skill](Agent-Skill) (see [InDesign](InDesign-Import-and-Export)).
- For lower-level inspection, **`readIdml(bytes)`** and **`inspectIdml(doc)`** expose the typed IDML reader directly, and **`openIdmlArchive(zip)`** reads an unzipped archive.

## Running layout in a Web Worker

**This is the recommended way to run Postext in the browser.** Whenever you are building an interactive experience—a live preview, an editor, a resize-aware viewer, or a playground—drive layout through `createLayoutWorker()` from `postext/worker` instead of blocking the main thread with `buildDocument`.

Postext ships a dedicated Web Worker entry point (`postext/worker`) that moves the entire layout pipeline off the main thread. This is the architecture used by the Postext Sandbox itself: its Canvas, HTML, and PDF viewports share a single `createLayoutWorker()` handle through a `useLayoutWorker` hook (`packages/postext-sandbox/src/worker/useLayoutWorker.ts`) using last-wins cancellation, so every keystroke aborts any stale in-flight build immediately.

Here is the canonical five-step lifecycle:

1. **Create** one worker per viewport with `createLayoutWorker()`.
2. **Register fonts** once per family by transferring `ArrayBuffer`s through `registerFonts(payloads)`.
3. **Build** via `build(content, config, { signal })`, passing a fresh `AbortSignal` each time so superseded builds can be cancelled cleanly.
4. **Supersede** any running build by aborting its signal *before* launching the next one (last-wins cancellation).
5. **Dispose** the worker when its owning component unmounts.

The `VDTDocument` returned by `build(...)` feeds every renderer directly: `renderPage` / `renderPageToCanvas` for canvas, `renderToHtmlIndexed` for HTML, and `renderToPdf` (from `postext-pdf`) for PDF. You lay out once in the worker and render on the main thread as often as the UI needs.

### What the worker gives you

- **A responsive main thread.** Parsing, text measurement, and every layout pass run inside the worker. The main thread only wakes up when the completed `VDTDocument` arrives.
- **Last-wins cancellation.** `build(content, config, { signal })` wires an `AbortSignal` directly into the worker. Aborting rejects the main-thread promise with `AbortError`, while inside the worker the pipeline throws `BuildCancelledError` at the very next block checkpoint and stops immediately.
- **Persistent measurement caching.** The worker owns a single `MeasurementCache` for its entire lifetime. Rebuilds sharing font, text, and width reuse cached line metrics, so editing one paragraph in a long book only re-measures the blocks whose inputs actually changed.
- **Exact main-thread metrics.** Fonts transfer into the worker as zero-copy `ArrayBuffer`s and register on the worker's `FontFaceSet` via `new FontFace(...)`. Because the worker measures from those same font files with HarfBuzz, as the main thread does, line breaks and column heights match the main thread byte for byte.
- **Worker-safe math raster caching.** The math renderer maintains a content-keyed raster cache alongside its object-identity cache, preventing cache misses after `MathRender` objects are structured-cloned across the worker boundary.
- **Consistent shaping language across threads.** A worker's canvas has no DOM page to inherit a language from, yet OpenType fonts can select different glyphs depending on language. Postext applies the document's `locale` to every measurement canvas in both workers and pages, ensuring `build()` matches main-thread `buildDocument` in every language ([`bodyText.shapingLanguage: 'document'`](Configuration-Text#body-text), the default since postext 1.30). Configurations saved before 1.30 retain `'host'`, matching the pre-1.29 behavior where workers measured without a page language.

### Public API

The `postext/worker` subpath exposes a compact, typed client API:

- **`createLayoutWorker(opts?): LayoutWorkerHandle`** — spawns a dedicated worker (or wraps an existing `opts.worker`, or loads the entry module from `opts.url`) and returns a typed handle. See [Loading the worker from a CDN](#loading-the-worker-from-a-cdn).
  - `opts.measure`: `'harfbuzz'` (the default) measures from the font files sent with `registerFonts`, as described in [How text is measured](#how-text-is-measured); `'canvas'` measures with the worker's canvas, as up to 1.118. `opts.harfbuzzWasm` says where HarfBuzz's binary is. The stats of every build report `measure` and, in `measuredByCanvas`, the families that had no file.
- **`LayoutWorkerHandle.registerFonts(faces: FontPayload[]): Promise<void>`** — transfers font bytes into the worker. Because `ArrayBuffer`s are transferred, clone them first if the main thread needs to re-send them later.
- **`LayoutWorkerHandle.unregisterFonts(families: string[]): Promise<void>`** — removes the worker's registered faces for those families so a subsequent `registerFonts` call replaces them cleanly instead of matching stale entries.
- **`LayoutWorkerHandle.build(content, config?, options?): Promise<VDTDocument>`** — runs layout inside the worker. `options` accepts `{ signal?, onProgress?, onStats?, resourcesKey?, cacheKey?, tapesKey? }`. Builds execute sequentially in order; aborting `signal` cancels a running build or removes a queued one.
  - `onProgress({ pass, blocks, totalBlocks, pages })` fires as layout advances.
  - `onStats({ passes, totalMs, cached?, missingFonts?, tapes?, pagesSent? })` reports per-pass timing, cache hits, missing fonts, incremental tape reuse (`tapes`), and patched page count (`pagesSent`).
  - `resourcesKey` fingerprints `content.resources` so repeated builds sharing the same key transmit the resource list only once.
  - `cacheKey` fingerprints the full build so matching requests return immediately from the worker's recent-documents cache.
  - `tapesKey` identifies the active chapter for incremental relayout against its previous build (see [Laying Out Again](Architecture#laying-out-again)).
- **`LayoutWorkerHandle.warm(content, config, { cacheKey, … }): Promise<void>`** — pre-builds a document into the worker's cache without transferring the result back, letting you pre-warm the next chapter so a subsequent `build` with the same `cacheKey` resolves instantaneously.
- **`LayoutWorkerHandle.prepareFonts(content, config?, options?)`** — runs `prepareFonts` on the page and forwards the discovered font files straight into the worker; see [Loading the worker from a CDN](#loading-the-worker-from-a-cdn).
- **`LayoutWorkerHandle.dispose(): void`** — terminates the worker immediately and rejects any in-flight or queued builds with `AbortError`.
- **`FontPayload`** — `{ family, weight, style, unicodeRange?, featureSettings?, buffer: ArrayBuffer }`. `weight` accepts either a CSS weight string (`'700'`, `'bold'`) or a number (`700`) in `registerFonts`. `buffer` is transferred on send; `featureSettings` tags a feature family's face (see Figure styles) and is populated automatically by `prepareFonts`.
- **`BuildCancelledError`** (re-exported from `postext`) — the internal error thrown by `buildDocument` when `options.shouldCancel` returns `true`. Main-thread callers using the worker rarely catch it directly because the worker bridge translates it into a standard `AbortError`.

The package also publishes `postext/worker/entry` pointing to the compiled worker script. `createLayoutWorker()` resolves this entry automatically; you only need to reference it explicitly if your bundler requires a manual `new Worker(new URL(...), { type: 'module' })` call or if you host the worker script yourself via `opts.url`.

### Minimal integration

```ts
import { createLayoutWorker } from 'postext/worker';
import type { FontPayload, LayoutWorkerHandle } from 'postext/worker';
import type { PostextConfig, VDTDocument } from 'postext';

// 1. Create the worker once and keep the handle for the lifetime of your viewport.
const layout: LayoutWorkerHandle = createLayoutWorker();

// 2. Register fonts once per family (transferable ArrayBuffers).
//    getConfigFontFamilies(config) is a helper that lists the families your config will render.
const payloads: FontPayload[] = await collectFontPayloadsForFamilies([
  'EB Garamond',
  'Open Sans',
]);
await layout.registerFonts(payloads);

// 3. Drive builds with last-wins cancellation: abort the previous signal
//    before starting a new build. A stale build is thrown away inside the worker.
let pending: AbortController | null = null;

async function rebuild(
  markdown: string,
  config: PostextConfig,
): Promise<VDTDocument | null> {
  pending?.abort();
  pending = new AbortController();
  try {
    return await layout.build({ markdown }, config, { signal: pending.signal });
  } catch (err) {
    if ((err as { name?: string } | null)?.name === 'AbortError') return null;
    throw err;
  }
}

// 4. Dispose when the component that owns the worker unmounts.
//    Pending builds reject with AbortError.
layout.dispose();
```

In a React component, the same lifecycle looks like this:

```tsx
import { useEffect, useRef } from 'react';
import { createLayoutWorker } from 'postext/worker';
import type { LayoutWorkerHandle } from 'postext/worker';
import { renderPageToCanvas } from 'postext';
import type { PostextConfig } from 'postext';

export function CanvasPreview({
  markdown,
  config,
}: {
  markdown: string;
  config: PostextConfig;
}) {
  const canvasRef = useRef<HTMLCanvasElement | null>(null);
  const workerRef = useRef<LayoutWorkerHandle | null>(null);
  const pendingRef = useRef<AbortController | null>(null);

  // Mount: spin up the worker and ship the fonts once.
  useEffect(() => {
    const handle = createLayoutWorker();
    workerRef.current = handle;
    (async () => {
      const payloads = await collectFontPayloadsForFamilies(
        getConfigFontFamilies(config),
      );
      await handle.registerFonts(payloads);
    })();
    return () => {
      pendingRef.current?.abort();
      handle.dispose();
    };
  }, []); // fonts registered once; re-register only when the family set changes

  // Every keystroke or config change: supersede the in-flight build and kick a new one.
  useEffect(() => {
    const handle = workerRef.current;
    if (!handle) return;
    pendingRef.current?.abort();
    const ac = new AbortController();
    pendingRef.current = ac;
    (async () => {
      try {
        const vdt = await handle.build({ markdown }, config, { signal: ac.signal });
        const canvas = canvasRef.current;
        if (!canvas || !vdt.pages[0]) return;
        renderPageToCanvas(vdt.pages[0], vdt, canvas); // rasterise on the main thread
      } catch (err) {
        if ((err as { name?: string } | null)?.name !== 'AbortError') throw err;
      }
    })();
  }, [markdown, config]);

  return <canvas ref={canvasRef} />;
}
```

The rule of thumb never changes: **create once, register fonts once, build with `AbortSignal` many times, and dispose on unmount.**

### Loading the worker from a CDN

Browsers enforce the same-origin policy on `new Worker(url)`, which means a copy of `postext/worker` imported from a CDN cannot directly spawn a cross-origin `layout.worker.js` file beside it. `createLayoutWorker()` bridges this gap automatically:

- **esm.sh works with zero configuration.** When `postext/worker` itself was imported from `esm.sh` (for example, `https://esm.sh/postext@1.5.0/es2022/worker.mjs`), the client spawns the matching `https://esm.sh/postext@1.5.0/worker/entry` via a tiny same-origin blob module that imports it. This works even when your import URL includes `?deps=`, `?external=`, `?alias=`, or the `https://esm.sh/*postext@1.5.0/worker` form. The worker always loads the self-contained build for that version, since workers have no import map to resolve externalized dependencies.
- **Any other CDN or host via `url`.** Other CDNs such as jsDelivr (`/+esm`) or unpkg are not auto-detected. Pass `createLayoutWorker({ url })` pointing to the worker entry module: same-origin URLs load directly, while cross-origin URLs load through the same blob wrapper (the remote server must send CORS headers).
- **Bundlers require no changes.** Under Vite, webpack, or Next.js, call `createLayoutWorker()` with no arguments—your bundler emits the worker as a local asset chunk automatically.

```js
import { createLayoutWorker } from 'https://esm.sh/postext/worker';

const layout = createLayoutWorker();
const face = async (weight, style) => ({
  family: 'EB Garamond',
  weight,
  style,
  buffer: await (await fetch(`https://cdn.jsdelivr.net/npm/@fontsource/eb-garamond@5/files/eb-garamond-latin-${weight}-${style}.woff2`)).arrayBuffer(),
});
await layout.registerFonts(await Promise.all([face(400, 'normal'), face(700, 'normal'), face(400, 'italic')]));
const doc = await layout.build({ markdown }, { bodyText: { fontFamily: 'EB Garamond' } });
```

**Remember that a worker cannot see the page's fonts.** Each worker maintains its own `FontFaceSet` containing only system fonts and faces sent through `registerFonts`. If a build lays out text in a family the worker lacks, it measures against a fallback font and line breaks will diverge from the page. When that happens, the client logs one console warning per missing family (`"EB Garamond" is not available inside the layout worker…`), reports those names in `BuildStats.missingFonts` via `onStats`, and records matching `fontFallback` warnings on the returned VDT.

To keep page and worker fonts in sync effortlessly, call `handle.prepareFonts(content, config, options)`: it runs [`prepareFonts`](#loading-fonts-before-layout) on the page and sends the worker every font file in the registry (resolver files, bundle faces, and readable `@font-face` rules), trimmed to the `unicode-range` slices your document actually uses. When those faces arrive, the worker evicts only the cached measurements for those families plus its finished-document cache.

You can also register additional faces *after* an initial build—for example, a newly discovered weight, an extra `unicode-range` slice, or a re-uploaded font file under the same family name—and the next build will measure with them accurately. Internally, Chrome caches a worker canvas's font resolution on first use for any given CSS `font` shorthand and ignores later additions to `self.fonts`. To work around that, once a family receives a late face, the worker doubles the family name in its internal measurement shorthand (`Geist, Geist`), forcing Chrome to re-resolve the font cleanly without changing metrics. The returned VDT keeps the original clean font strings, and workers that receive all faces before their first build never need the workaround.

### Font payload collection (Fontsource / Google Fonts)

Because `registerFonts` accepts raw font bytes, fetching those files on the main thread lets a shared cache serve multiple worker instances without redownloading anything.

The Sandbox's `collectFontPayloadsForFamilies` (`packages/postext-sandbox/src/controls/fonts/fontLoader.ts`) provides a battle-tested reference implementation:

1. Queries `https://api.fontsource.org/v1/fonts/{family-id}` to discover available weights and styles.
2. Fetches the family's subsets and `unicode-range` definitions once from `@fontsource/{family-id}@5/400.css` on jsDelivr, pinning subsequent file downloads to the exact package version returned in jsDelivr's `x-jsd-version` header so slices never mix across versions.
3. Downloads every subset file for regular, bold, italic, and bold italic (`files/{family-id}-{subset}-{weight}-{style}.woff2`); `collectFontPayloadsForConfig(config, markdown)` narrows this to only the weights and styles your configuration requests. Using static files rather than variable fonts ensures the worker measures the exact same font files that `postext-pdf` embeds—variable fonts can produce slightly different glyph advances between masters, shifting tight line breaks.
4. Returns a `FontPayload[]` with a fresh `ArrayBuffer` per entry, since `registerFonts` transfers each buffer and detaches the caller's copy.

Slices are ordered identically to Cookbook CodePen examples—`latin` first and script-specific subsets last (`arabic`, or numbered CJK slices)—because when two subsets cover the same code point, the last registered face takes precedence. Families missing from Fontsource fall back to Google Fonts' CSS2 stylesheet (which serves WOFF2 only to browser-like `User-Agent` strings).

Pair this loader with `getConfigFontFamilies(config)` to extract the exact set of font families your `PostextConfig` needs (body text, headings, unordered-list bullets, and ordered-list numbers).

### Cooperative cancellation inside the engine

If you drive `buildDocument` directly inside your own custom worker or scheduler, pass a `shouldCancel` callback to stop stale work early:

```ts
import { buildDocument, BuildCancelledError } from 'postext';

let superseded = false;
try {
  const vdt = buildDocument(content, config, cache, {
    shouldCancel: () => superseded,
  });
} catch (err) {
  if (err instanceof BuildCancelledError) return; // a newer build took over
  throw err;
}
```

The engine checks `shouldCancel` once per top-level block during placement. Cancellation is cooperative—it will not interrupt pretext mid-line—but checking per block keeps stop latency down to a few milliseconds so rapid typing never stalls behind stale layouts.

### Driving PDF export from the worker

`postext-pdf` turns an already laid-out `VDTDocument` directly into PDF bytes without running layout again. That makes browser PDF export a natural extension of the worker workflow: build the VDT off the main thread in the worker (with cancellation and measurement caching), then pass that VDT to `renderToPdf`:

```ts
import type { LayoutWorkerHandle } from 'postext/worker';
import { renderToPdf } from 'postext-pdf';
import type { PostextConfig } from 'postext';
import { createPdfFontProvider } from './pdfFontProvider';

const fontProvider = createPdfFontProvider();

export async function exportPdf(
  layout: LayoutWorkerHandle,
  markdown: string,
  config: PostextConfig,
): Promise<Uint8Array> {
  // 1. Build the VDT in the worker — UI stays responsive during the layout passes.
  const vdt = await layout.build({ markdown }, config);

  // 2. Rasterise to PDF on the main thread. renderToPdf is fast once the VDT exists
  //    because it is walking precomputed coordinates, not remeasuring text.
  return renderToPdf(vdt, {
    fontProvider,
    // pdfGeneration config on `vdt.config` is honoured automatically.
  });
}
```

If your UI already maintains a layout worker for a live preview, reuse that same handle for PDF export rather than spinning up a new one: its warm measurement cache makes re-building for export practically instant.

For long books where PDF serialization itself takes several seconds, move PDF generation off the main thread too with `postext-pdf/worker` (see [Rendering the PDF on a worker](Programmatic-Usage-PDF#rendering-the-pdf-on-a-worker)).

### When to use the worker, when not to

**Use the worker for:**

- **Live previews, editors, and playgrounds** — anywhere layout reruns in response to user input.
- **Resize-aware HTML viewers** that reflow pages on `ResizeObserver` events.
- **In-browser PDF exports** triggered from a UI that already runs a live preview, reusing the worker's warm measurement cache.
- **Multi-view interfaces** sharing one VDT across Canvas, HTML, and PDF tabs (just as the Sandbox shares one worker handle per mounted viewport).

**Skip the worker for:**

- **Server-side generation** — Node has no browser `FontFaceSet`, and you already manage concurrency on the server.
- **One-shot headless exports** (CLIs, batch scripts, or Cloud Functions) with no interactive UI to keep responsive. Calling `buildDocument` directly is simpler and skips font-transfer overhead.

---

← [Configuration: units, fonts, colours, viewers and debugging](Configuration-Fonts-Colors-and-Viewers) · [Programmatic usage: PDF files](Programmatic-Usage-PDF) →
