# Programmatic usage: buildDocument, warnings, fonts and workers

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-programmatic-usage-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-programmatic-usage-en.mdx) (updated 2026-11-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-programmatic-usage), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Programmatic Usage

> **Recommended path: use the Web Worker.** In a browser, drive the layout through `createLayoutWorker()` from `postext/worker` rather than calling `buildDocument` on the main thread. The worker keeps the page responsive during a build, keeps text measurements cached between rebuilds, and cancels a build in flight when a newer one starts, so a keystroke never waits for the layout of older text. The recipe is in [Running layout in a Web Worker](#running-layout-in-a-web-worker). The rest of this section (direct `buildDocument`, resolvers, strippers, caches) still applies: the worker takes the same inputs and returns the same outputs. Call `buildDocument` on the main thread only for one-off exports, server-side rendering (Node) or tests.

### Installing

The libraries are on npm and on [JSR](https://jsr.io/@postext), with the same code and the same version numbers in both.

| Library | npm | JSR |
| --- | --- | --- |
| The engine | `postext` | `@postext/postext` |
| PDF | `postext-pdf` | `@postext/pdf` |
| EPUB 3 | `postext-epub` | `@postext/epub` |
| The 3D book viewer | `postext-folio` (with `three`) | `@postext/folio` |
| Citations | `postext-citeproc` | `@postext/citeproc` |
| SCORM | `postext-scorm` | `@postext/scorm` |

```bash
# From npm
npm install postext

# From JSR
deno add jsr:@postext/postext   # Deno
pnpm add jsr:@postext/postext   # pnpm 10.9 or later
npx jsr add @postext/postext    # npm
bunx jsr add @postext/postext   # Bun
```

From JSR, the import names are the JSR names: `import { buildDocument } from '@postext/postext'`, and `postext/worker` becomes `@postext/postext/worker`. The examples in these docs use the npm names. The ICC profiles (`postext/icc/*`) are only on npm.

- **Citations with npm and Bun.** `npx jsr add` and `bunx jsr add` install `@postext/postext` as an alias of `@jsr/postext__postext`, which `@postext/citeproc` also depends on, and the two names end up as two copies of the engine. `@postext/citeproc/register` registers the citation engine in the copy citeproc uses, so a document built with the other copy keeps its citations unformatted. Import the engine as `@jsr/postext__postext` there. Deno and pnpm install one copy and need nothing.
- **Outside a browser.** The engine measures text on an `OffscreenCanvas`. Node, Bun and Deno have none, so give them one before the first build, for instance from `@napi-rs/canvas`, and register the fonts the book sets text in:

```js
import { createCanvas, DOMMatrix, GlobalFonts, ImageData, Path2D } from '@napi-rs/canvas';

GlobalFonts.registerFromPath('fonts/EBGaramond-Regular.ttf', 'EB Garamond');
globalThis.OffscreenCanvas = class {
  constructor(width, height) {
    return createCanvas(Math.max(1, Math.ceil(width)), Math.max(1, Math.ceil(height)));
  }
};
globalThis.Path2D ??= Path2D;
globalThis.DOMMatrix ??= DOMMatrix;
globalThis.ImageData ??= ImageData;
```

`postext-folio` can be imported in Node, but the 3D book viewer itself needs a browser.

### Building a document

The `buildDocument` function runs the full layout pipeline and returns a Virtual Document Tree (VDT) with precise coordinates for every element. This is the lowest-level entry point; UI code should prefer the [Web Worker wrapper](#running-layout-in-a-web-worker), which calls `buildDocument` inside a dedicated worker thread with the same arguments.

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

`buildDocument` does not stop at a wrong reference or an unknown style: it sets a fallback and records what it did in `doc.contentWarnings`. The boxes the layout had to force are in `doc.warnings`, which keeps the shape it had in postext 1.4: every entry there is a `calloutOverflow` with its `pageIndex`, `columnIndex` and `overflowPx`. Each field is absent when there is nothing to report. Every entry has a `kind`. The content kinds carry the source range of the construct — `sourceStart` / `sourceEnd`, offsets in the markdown you passed, frontmatter included — and, when the construct landed on a page, its `pageIndex`.

| Kind | Raised when | What the output does |
| --- | --- | --- |
| `calloutOverflow` | A `:::callout` box fits no column and no cut can split it. A `span: 'side'` box taller than an empty side column is one too (since postext 1.25). | It is placed anyway, overflowing its column by `overflowPx` (on `pageIndex` / `columnIndex`). The one kind listed in `doc.warnings`; the kinds below are in `doc.contentWarnings`. |
| `invalidFrontmatter` | The front matter is not valid YAML (an unclosed quote, text after a quoted value). `message` is the parser's reason with its line and column. | The document is set without its metadata; the body after the closing `---` is laid out as usual. |
| `unknownResourceId` | A `::resource` embed (`usage: 'embed'`), an inline `:ref` (`'ref'`) or a table cell's image (`'cellImage'`) names an id no resource has. | The embed is left out, the reference prints `?` (or its `text=` label) with no number or link, the cell stays text-only. `inResource` names the resource whose caption, note or cell holds the reference. |
| `unknownDirective` | A `:::name` line whose name is neither a directive nor a container. | The line is set as text. |
| `malformedEmbed` | A `::name` line that is not a well-formed embed standing alone: `::resource` with an unquoted or single-quoted id or another attribute, or a line glued under a paragraph without a blank line. | The line is set as text. |
| `fullwidthMarkup` | A line holds markup typed with a Chinese or Japanese input method: a `：：：` fence, a `＃` heading, a `［＾…］` footnote marker, `｛…｝` attributes after a fence or heading, or `＊＊…＊＊` bold. `typed` is the markup as written, `ascii` the form to type. One per line. | The line is set as text; nothing is converted. |
| `attributeKeyInvalid` | An attribute key holds letters outside ASCII (`作者=曹雪芹`); points at the key. | The attribute is ignored. |
| `unknownParagraphStyle` | `:::paragraphs{style}` names no paragraph style. | The paragraphs are set as body text. |
| `chapterStyleUnknown`, `partStyleMidChapter` | [Chapter styles](Configuration-Styles#chapter-styles) | — |
| `unknownCalloutType` | `:::callout{type}` names none of the `calloutStyles` — only raised once some are configured. | The box takes the first callout style. |
| `columnsFlowUnknown` | `:::columns{flow}` is neither `snake` nor `parallel`; `value` is what it says. | The group takes the default: `parallel` with `breaks`, `snake` without. |
| `templateUnknown` | A composed page (`::::page{template}`) names no `pageTemplates` entry, or no template at all; `template` is the id as written and `fenceIndex` the page's place among the chapter's composed pages. | Its slots are not checked. Until templates are laid out, its content is set in the running text on pages of its own. |
| `slotUnknown` | Content of a composed page names a `slot` that is no frame of the page's template (`slot`, `template`, `fenceIndex`; `frame`, the flow frame that takes it). | The content goes to the template's flow frame. |
| `slotEmpty` | A frame of the template receives nothing on the page (`frame`, `template`, `fenceIndex`). Not raised for an `optional` frame, nor for one that only receives what another frame continues into it. | The frame stays empty. `postext check` lists it as a note. |
| `pageFenceLength` | A three-colon `:::page` carries `template=`. | It is read as a comic page; a composed page needs four colons. |
| `frameOverflow` | The content laid into a frame of a composed page does not fit it after the reflow ladder (the fixes the layout tries in turn), and the frame has no `next` frame left (`template`, `frame`, `fenceIndex`, `locale`; `overflowMm`, the height cut; `configPath`, the JSON pointer of the template frame, such as `/pageTemplates/0/frames/2`; `stepsTried`; `scale` and `imageScale`, where its text and pictures were left; `proposals`, each `{ kind, path, value }`). Raised by the layout, with the `pageIndex` of the page. | Paged output cuts what does not fit at the frame's foot; it stays in the document, the source map and the reflowable EPUB. |
| `frameContinuationLimit` | A frame's content went on to pages added after its composed page (`overflow.continueIn: 'next-page'` or `'template:<id>'`) as many times as a composed page may add pages, 16, and still does not fit (`template` and `frame` of the last added page, `fenceIndex`, `pages`, `overflowMm`, `configPath`). Raised by the layout, with the `pageIndex` of the last added page. | Paged output cuts the rest at the foot of that frame; it stays in the document, the source map and the reflowable EPUB. |
| `continueTargetMissing` | A frame's `overflow.continueIn: 'page:<id>'` names no page fence after the one its story is on (`template`, `frame`, `fenceIndex`, `target`, `before` when that fence comes earlier, `configPath`). Raised by the layout, with the `pageIndex` of the sending page. | The rest continues on a page added after the sending page, as with `'next-page'`. |
| `spreadMismatch` | A composed page's fence and its template disagree about spreads (`template`, `fenceIndex`; `fence`, the fence's `spread`; `templateSpread`, the template's). | The template decides: a spread template is laid over two facing pages, any other on one page. |
| `labelAnchorUnknown` | A `::label` of a `:::figure` names, with `at`, an anchor its figure's resource does not have (`resourceId`, `anchor`, `known`, the resource's anchors; `locale`). | The label is not drawn; the reflowable EPUB still lists it. |
| `anchorUnlabelled` | An anchor of the figure's resource names a label style, and no `::label` of the figure stands at it in this locale (`resourceId`, `anchor`, `style`, `locale`). A note. | Nothing is drawn at the anchor. |
| `labelOverflow` | A figure's label is still wider than its anchor's `width` at the smallest scale its label style allows (`resourceId`, `text`, `anchor`, `widthPct`, `scale`, `locale`). | The label is drawn at that scale and runs past its measure. |
| `labelOverlap` | The lines of two labels of one figure meet (`resourceId`, `text`, `anchor`, `with`, `withAnchor`, `withSymbol`, `count`, `locale`). The later label, in the order written, carries it. | Both labels are drawn where they are. |
| `figureWordsShared` | A `:::figure` gives words (`alt`, `caption`, `note`) to a resource that an earlier figure of the chapter already worded, and they differ (`resourceId`, `words`). | The pages show the first figure's words; the later figure's are left out. |
| `frameCovered` | Ink of a frame of a composed page lies under another frame painted over it (`template`, `frame`, `coveredBy`, `coveredByPath`, `fenceIndex`, `configPath`, `overlapMm2`, `text` or `picture`, `locale`; `proposals`: `layer`, `exclude`, `move`). Raised by the layout, with the `pageIndex` of the page. Since postext 1.48. | Both frames are painted as the template says; the covered ink is hidden. |
| `frameOutsideArea` | A frame of a composed page runs past the trim (its text), the bleed (its fill or pictures) or the frame or group it is anchored inside (`template`, `frame`, `fenceIndex`, `configPath`, `past`, `target`, `excessMm`, `sides`, `locale`; `proposals`: `maxHeight`, `minHeight`, `continueNextPage`, `move`). Raised by the layout. Since postext 1.48. | The frame is painted where it is; what runs past the trim is cut. |
| `folioMissing` | A composed page draws nothing of a folio or running head (`template`, `elementId`, `slot`: `'header'`, `'footer'` or `'decoration'`, `folio`, `side`, `drawnOn`, `siblings`) that `drawnOn` of the `siblings` other pages of its template and side draw: a `header` or `footer` text, or a decoration text reading `{pageNumber}`, a running name or `{attr.x}`. A page whose fence turns the element off (`when` / `unless`), or whose slot has no such element, is not counted; it takes two pages that draw it. Raised by the layout, with the `pageIndex`, pointing at the page fence. Since postext 1.53. | The page is printed without it. Set the attribute the element reads on that fence, or turn the element off there on purpose with `when` or `unless`. |
| `repeatOverflow` | A repeating grid of a composed page holds `max` items and the page gives it more (`template`, `group`, `frame`, `item`, `max`, `flowFrame`, `fenceIndex`). One per item over. Since postext 1.48. | The item goes to the flow frame, or after the page. |
| `moduleUnknown` | A `:::module` the page does not lay (`template`, `module`, `name`, `fenceIndex`; `reason`: `'unknown'`, `'notModule'`, `'noGroup'`). Since postext 1.48. | Its content goes to the flow frame. |
| `moduleAsPage` | A page fence names a module template (`template`, `fenceIndex`). Since postext 1.48. | The fence's content is set in the flow. |
| `moduleNested` | A `:::module` inside another module (`template`, `module`, `fenceIndex`). Since postext 1.48. | Its blocks are the outer module's. |
| `moduleNameRejected` | A module's `name` is taken on the page or holds a space, `.`, `#`, `[` or `]` (`template`, `module`, `name`, `used`, `reason`: `'taken'`, `'invalid'`, `fenceIndex`). Since postext 1.48. | The module is named `used` and its slots are addressed under that name. |
| `unknownChipStyle` | `:chip[…]{style}` names no chip style. | The chip takes the first chip style. |
| `unknownMarkStyle` | `:mark[…]{style}` names no highlight style. | The mark takes the first highlight style. |
| `undefinedFootnote` | A footnote marker `[^id]` that no `[^id]:` paragraph defines (`id` is the note's). | The number prints; the note is empty. |
| `unusedFootnote` | A footnote definition `[^id]:` that no marker cites. | The note is not set. |
| `indexMarkInvalid` | An index mark with no term: `:index{}`, or attributes without `term` on a mark with no bracketed text. | The mark indexes nothing. |
| `indexSeeUnknown` | A `see` or `seealso` target (`target`) that is no entry of its index (`index`, `''` for the main one). Points at the `:::index` line. | The cross-reference prints anyway. |
| `indexRangeUnclosed` | A `range="start"` mark with no matching `range="end"`, or the reverse (`missing` says which end is missing; `term` names the entry). Points at the `:::index` line. | The range prints its one page. |
| `unknownHeadingStyle` | A heading's `{style="…"}` names no heading style (`level` is the heading's). | The heading and its section keep the level's own settings. |
| `unknownTableStyle` | A table resource's `table.styleId` names no `tableStyles` entry. | The table is set in `tableStyle`. |
| `raggedTableGrid` | A table's grid is not rectangular once its merges are counted (see [Building table models](Configuration-Resources#building-table-models)). | Cells shift onto a merge or leave a hole. `reason` (`'spanOverlap'` / `'missingCells'`), `row` and `col` locate the first issue; `count` says how many there are. |
| `lineNumberOverlap` | With `lineNumbers.position: 'side'`, a line number overlaps a side box, a side caption or a figure in the side column. Points at the numbered line; `number` is the number as printed. | The number is painted anyway, and neither moves. |
| `dropCap` | A paragraph opened by a [drop cap](Configuration-Text#drop-caps) that it cannot take as configured. `reason`: `'shortParagraph'` (fewer lines than the initial sinks; `handling` is what `shortParagraph` did, `lines` the lines a shrunk initial spans), `'split'` (it breaks before the initial's last line, alone in a column too short), `'joiningScript'` (its first letter joins the next), `'verticalText'` or `'noLetter'` (it opens with a reference, a formula or a note mark). `text` is its first line. `'inBox'`: a `:::paragraphs` group or a paragraph style asks for one inside a `:::callout` box, where none is set. | The room is kept, the initial shrinks or is left out, as the warning says. |
| `codeOverflow` | A [code listing](Configuration-Styles#code-listings) has lines wider than its box. `mode` is what `codeStyle.overflow` did (`'wrap'`, `'shrink'`, `'clip'`), `lines` how many source lines were too wide, `scale` the size a shrunk listing was set at (a share of `fontSize`), `lang` the fence's language. Points at the listing. | The lines are turned over, set smaller or cut, as `mode` says. |
| `floatShrunk` | A floated picture was set smaller than its size to fit the room of its slot (`placement.shrink`). `resourceId` names it, `scale` is the share of its width it keeps, and `overflowPx`, when present, how far it still runs past the foot of the text block at its smallest scale (`placement.minScale`), on a fresh page where it had nowhere else to go. Points at the paragraph that first cites it. | The picture is printed at that scale; past the text block only when `overflowPx` says so. |
| `floatCropped` | A floated picture was cropped within its safe area (`Resource.safeArea`) to stay on the page that cites it, by `layout.pullFloatsToCitation`. `resourceId` names it, `share` is the share of its height cropped, `pageIndex` the page. Points at the paragraph that first cites it. | The picture is printed cropped, never past its safe area. `pullFloatsToCitation` is not recommended: `placement.citingPage` and `placement.shrink: 'slot'` keep a picture by its citation without cropping it. |
| `floatPinMissed` | A float set by hand (`placement.pin`) is not where its pin asks. `resourceId` names it, `pageIndex` is the page it went to and `requestedPage` the page the pin names. `reason`: `notTaken` (the slot could not hold it: too tall for the room left, taken, above its citation, or the chapter ended first), `tooFar` (more than `MAX_PIN_PAGE_OFFSET`, 3, pages after the citing one), `column` (that page has no such column) or `unsupported` (a resource set in the text, a side-column or turned float, a plate). Points at the paragraph that first cites it. | The float is placed as without the pin, on the page the pin names when a slot there holds it. Pins are not recommended: `placement.citingPage`, `position` and `shrink` keep a figure near its text in every edition. |
| `pictureBelowPrintSize` | A bitmap with a print size (its own `bitmap.resolution`, or a number in `layout.bitmapResolution`; not a resolution read from the file) set in a column that holds it at less than half that size, on a page whose text block is wider than the column. `resourceId` names it, `scale` is the share of its print width it keeps, `printWidthPx`, `widthPx` and `pageWidthPx` the print, column and text block widths. A picture narrowed by `placement.width`, shrunk to its slot, turned or set in a composed page's frame is not reported. Points at the paragraph that first cites it. Since postext 1.37. | The picture is printed at its column's width. A picture in the flow is never wider than its column and the default page has two (`layout.layoutType: 'double'`): set the page in one column, float it across the page (`placement.span: 'page'`), or raise its resolution if that size is the one wanted. |
| `emptyCaption` | A resource of a type with a caption prefix has no caption of its own, so its caption line prints the label and number alone. `resourceId` names it, `label` is the line printed. Information: reported once per resource, at the paragraph citing it or its embed. Since postext 1.52. | The label is printed. Write the caption, or keep the label alone if a numbered plate is meant. |
| `resourceMoved` | A resource set in the text (`position: 'here'`) was too tall for the room left in its column and moved on to the next whole. `resourceId` names it, `emptyPx` and `emptyMm` give the room it left empty, `pageIndex` the page. Reported when that room is two lines of the body grid or more; a picture with text wrap says it with `textWrap` `'moved'`. Points at the embed. Since postext 1.52. | The resource stands at the head of the next column. Make it smaller, move its `::resource` line, or float it (`placement.position: 'auto'`). |
| `textWrap` | A resource or a box set to wrap the text round it (`placement.wrap`, a box's `wrap`) that does not wrap as asked. `reason`: `'tooNarrow'` (the text beside it would be narrower than `layout.wrap.minTextWidth`), `'fewLines'` (it is shorter than `layout.wrap.minLinesBeside` lines), `'moved'` (an inline one too tall for the room left in its column moved on to the next, its anchor with it), `'verticalText'`, or `'noContour'` (a contour wrap round a picture whose shape is not known: an SVG with no `contour.points`, a bitmap with no transparency, or an alpha channel the host did not trace). `resourceId` names a resource, `box` a box's style. Points at the embed or the box. | The item takes its band whole, or stands in the next column, as the reason says; with `'noContour'` the text runs round the picture's box. Give the picture a polygon, use a PNG with transparency, or read it through `readBundle` or the Sandbox, which trace it. |
| `columnsTooNarrow` | The sub-columns of a `:::columns` group are narrower than six ems of their text: `columns` of them, `widthPx` each. Points at the group's fence. | The group is set as asked, with few words to a line. |
| `afterText` | A `span: 'side'` box, or a figure or table of the side column (`resourceId`), set on a page that holds no text: the text of its chapter, or of the document, ended while it still waited for room in the side column. One per box or float; points at the box (at the block citing the float), with its page. Since postext 1.25. | It stands in the side column of a page opened after the text, the boxes in the order of their fences. |
| `unplaced` | A box or a floated resource (`resourceId`) still waiting for a slot when the layout ended: the pages opened for it could not take it (a side box where those pages have no side column, say). Points at the box or at the block citing the resource; no page. Since postext 1.25. | It is on no page. Up to postext 1.24 it dropped out without a warning. |
| `paragraphCitedInNote` | A resource placed after the paragraph that cites it (`position: 'paragraph'`) that only footnotes cite, chapter-end notes included: no `:ref` in the running text, no `::resource` line, and no earlier chapter placed it. A note is set apart from the flow, so there is no paragraph to follow. `resourceId` names it. Points at its first `:ref` in a note; no page. | It is on no page. Cite it in the running text too, embed it with `::resource`, or give it a floating position. |
| `shortListSplit` | A list of `items` items, short by `bodyText.shortListMaxItems`, cut between two columns or pages. Under `bodyText.shortListSplit: 'warn'` every such list is reported; under `'avoid'`, only one no column could hold whole. One per list; points at the list, with the page of its first item. Since postext 1.28. | The list is cut where the column ends. |
| `stack`, `citationBreak`, `operatorBreak`, `wordTie` | Two lines in a row of a paragraph, in one column, that end (`edge: 'end'`) or start (`'start'`) on the same word or the same `bodyText.stackMinCharacters` characters (`stack`, 1.73); a line that starts with a numbered citation after a word, or a piece of one (`citationBreak`, 1.79); a line that ends or starts on a lone sign, `=` or `±` (`operatorBreak`, 1.79); two tied words parted (`wordTie`, 1.100). `text` is the repeat, citation or sign; `lines`, the two lines. `'warn'` (`bodyText.stacks`, `citationBreaks`, `operatorBreaks`, `wordTies`) reports all; `'avoid'`, those kept. | The lines are set as they are. |
| `hyphenLadder` | More than `max` lines in a row of a paragraph ending on a hyphen (`bodyText.hyphenation.maxConsecutive`): `lines` is how many, `text` the lines. Under `bodyText.hyphenation.ladders: 'warn'` every ladder is reported; under `'avoid'`, the ones the line breaker kept. One per ladder; points at its lines, with the page of the first. Since postext 1.74. | The lines are set as they are. |
| `lastWordDivided` | The last line of a paragraph holds only the rest of a word divided on the line before: `word` is the word as the two lines print it, hyphen included. Under `bodyText.hyphenation.lastWord: 'warn'` every one is reported; under `'avoid'`, the ones the line breaker kept. Points at the last two lines, with their page. Since postext 1.74. | The lines are set as they are. |
| `tocGroupSplit` | A block of the contents kept together (`toc.groups.keepTogether`, `:::toc{keep="…"}`), headed by `title`, set in `columns` columns: it is taller than a full column, or the column it starts in is short (under a page-span box, beside a float). One per block; points at the `:::toc` directive, with the page the block starts on. Since postext 1.34. | The block is cut; with `toc.groups.continuation` each column it goes on in opens with its head row and the continuation mark. |
| `openerFloat` | A float set on an opener page under `layout.openerFloats: 'warn'`: a figure, a table or a strip (`resourceId`), or a floated box. One per float; points at the block citing it (at the box), with its page. Since postext 1.28. | The float stands on the opener page; `'avoid'` moves it to the first slot after it. |
| `headingClaimsColumn` | An in-column heading (`span: 'column'`) whose design reserves the whole of its column, so the text after it starts in the next column or page (`level`, `element`: the design element that reaches lowest, absent when `minHeight` sets the height). One per heading; points at the heading, with its page. A page-span opener, a heading on a page of one column and a heading followed by an explicit break are not reported. Since postext 1.43. | The text after the heading starts in the next column or page. `reserve: false` on the element, a lower `minHeight` or `span: 'page'` clears it. |
| `fontFallback` | A face the text was set in (`family`, `weight`, `style`) that the font set could not give when the build ran: `reason: 'missing'`, no face of the family was loaded nor installed, or the one that answers for that weight and slant had not loaded yet; `'synthesized'`, the family has no face of that weight or slant and the browser takes it from another one, as it is or drawn bolder or slanted (a 600 set from the 700, a 700 italic asked of a family with only a 400 regular). Checked where there is a font set (`document.fonts`, a worker's `self.fonts`, or `BuildDocumentOptions.fontSet`), behind `debug.warnings.missingFont`. No page and no source range. | The text is measured and drawn with the fallback face, or with another face of the family, as it is or made bolder or slanted; its line breaks change once the face arrives. See [Loading fonts before layout](#loading-fonts-before-layout). |
| `glyphFallback` | Characters the text sets in a face (`family`, `weight`, `style`) that has no glyph for them: `characters` lists the first 24, each once, `count` says how many there are in all, and `supplier` names the family that drew them (a generic family such as `serif`), absent when a face the system picked drew them. One per face. In a browser or a worker the engine asks a probe face it declares in the font set (`installGlyphProbe`, which `prepareFonts` and the layout worker call); elsewhere it reads the `cmap` of the files registered with `registerFontCoverage`, as the command line does. Behind `debug.warnings.missingFont`. No page and no source range. Since postext 1.52. | The characters are drawn from another face, whose design and widths may not match the text face. Choose a family that covers them. |
| `glyphFallbackAt` | A block that sets characters its face has no glyph for: the place a `glyphFallback` does not give. One per block, face, page and family that draws them (at most 200 a document): `characters` lists them, `supplier` the family of the font list that draws them (the `symbolFont`), absent for those no family has. Points at the block, named by `blockId`. Characters the `symbolFont` draws are not reported as `glyphFallback`. | They are drawn from `supplier`; without it the PDF prints them as empty boxes. Name a `symbolFont` that covers them. |

The table lists the kinds any document can raise. The kinds of one feature are described with it: comics (`comicPanelCount`, `comicBalloonOverflow`…) on the [Comics](Comics) page, videos (`videoWithoutUrl`, `videoUrlInvalid`, `videoWithoutPoster`) under [Resources](Document-Format-Resources), citations and the index (`unknownCitationKey`, `referencesUnreadable`, `indexMark`…) under [Notes and references](Document-Format-Notes-and-References), Chinese, Japanese and Arabic text (`cjkLooseLine`, `rubyExceedsLeading`, `arabicMarksExceedLeading`…) on the pages of those scripts, and the line breaker's (`raggedLine`, `unbreakableWordOverflow`, `numberOverflow`, `wordDividedByCharacter`, `wordDividedBySyllable`) under [Justification](Hyphenation-and-Justification).

The warnings about a resource — its table style, its grid, a reference inside its caption, note or cells — point at the resource's first embed or reference in the text, and each is listed once per resource. Only the resources the document uses are checked: a chapter of a book reports the tables it cites, not every table the book holds.

```ts
import { buildDocument, formatWarning } from 'postext';

const doc = buildDocument({ markdown: 'See :ref{id="fig-map"}.\n\n:::sidebar\nNotes.' }, config);
for (const w of [...(doc.warnings ?? []), ...(doc.contentWarnings ?? []), ...(doc.configWarnings ?? [])]) console.warn(formatWarning(w));
// Unknown resource id "fig-map" in :ref — it prints "?" (or its text= label), with no number or link (page 1, offset 4)
// Unknown directive ":::sidebar" — the line is set as text (page 1, offset 25)

// Narrow on `kind` to read the fields of a kind.
const missing = (doc.contentWarnings ?? []).flatMap((w) => (w.kind === 'unknownResourceId' ? [w.resourceId] : []));
```

`formatWarning(w)` returns a one-line English description. A host that localises its messages switches on `kind` instead — and keeps a default branch, since minor releases may add kinds. `collectContentWarnings(markdown, config, resources)` returns the content warnings without laying anything out (the list the build adds, without `pageIndex`), for an editor that checks the text as it is typed. `collectHeadingDesignCuts(doc)` checks a finished layout for heading designs whose text runs past the foot of their page or column (`kind: 'headingDesignCut'`; see [Reserved height](Configuration-Headings#reserved-height)), which the layout itself does not report, and `formatWarning` describes its results as well. The Sandbox's **Checks** panel lists them all.

The renderers report what they cannot paint as asked through an `onWarning` option: `renderPageToCanvas`, `renderPage` and `renderToCanvas` (`RenderPageOptions`), `renderToHtml` and `renderToHtmlIndexed` (`RenderHtmlOptions`), and `renderToPdf` (`RenderToPdfOptions`, also through the PDF worker). The main render kind is `missingImage`: an image — a figure, a table cell's image, a callout icon, a design image — with nothing to draw is painted as a neutral placeholder and reported, once per `fileId` and render call, with its `pageIndex`, the `resourceId` when the painter knows it (figures and cell images), and in the PDF the `documentIndex` of a multi-document render. Nothing to draw means no `registerResourceImage` for the `fileId` on the canvas, no URL from `resourceImageUrl` in HTML, and no bytes from `resourceBytes` — or bytes that do not decode — in the PDF. A bitmap or SVG resource that names no `fileId` at all has nothing to ask for: it is drawn as a placeholder without a report. Two more kinds come from the hosts that embed fonts in SVG pictures (`registerSvgImage`, `registerBundleImages`, `bundleImageUrl`, `renderToHtml` with `inlineSvgFonts`, postext-epub; see [Fonts in SVG text](Configuration-Resources#fonts-in-svg-text)), with the picture's `fileId` and `resourceId`: `svgFontUnavailable` (`family`, `weight`, `style`), a family its text names with no face to embed, so the image sets that text in a fallback face; and `svgFontsTooLarge` (`bytes`, `maxBytes`), faces over the size cap, none embedded. Render warnings are not stored in the VDT: what a host can supply changes after the layout.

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

Each page can be rasterized independently. Use `renderPage(page, doc)` to obtain an `HTMLCanvasElement` for a given page number — the canvas is a bitmap sized exactly to the page dimensions in pixels (at the configured DPI), so you can display it, export it, or feed it into any image pipeline:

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

If you prefer to draw into a canvas you already own (for example one attached to the DOM with a specific layout), use `renderPageToCanvas(page, doc, canvas)` — it resizes and paints into the canvas you pass in, instead of creating a new one.

To render every page, iterate over `vdt.pages`:

```ts
const bitmaps = vdt.pages.map((page) => renderPage(page, vdt));
```

#### Live example: a page as an image

Everything above, running in the browser. The pen imports the latest `postext` release from a CDN, waits for the web fonts, lays out a short two-column document, paints its first page to a canvas and offers that bitmap as a PNG. Press *Run on CodePen* to load the editor and change the markdown or the configuration; the page repaints on every edit.

> **Runnable example: Postext · render a page to an image** — Lay out a markdown document with postext and rasterise its first page to a canvas / PNG. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/render-page))

### React

`postext/react` exports `createLayout(content, config?)`: a component that lays the document out once, when it mounts, and shows each page as a `<canvas>` inside a `<div>`.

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

- **Main thread, once.** The pages are painted at the document's resolution and scaled to the container's width. `content` and `config` are fixed when you call `createLayout`; create another component to show something else. For a live preview, build in the [Web Worker](#running-layout-in-a-web-worker) and paint with `renderPageToCanvas`, as in the React example there.
- **Fonts and images first.** Load the document's web fonts before the component mounts, and register its images with `registerResourceImage`. When the markdown contains a `$`, the component starts the [math engine](Configuration-Lists-and-Maths#starting-the-math-engine) itself.
- **React stays out of the main entry.** `postext` never imports React; only `postext/react` does. `createLayout` is still exported from `postext` so existing code keeps working, but it is deprecated: it loads `postext/react` when you call it, and the component suspends until that has arrived (React renders it again by itself). Import it from `postext/react`.
- **The deprecated component suspends.** Until `postext/react` has arrived, `createLayout` from `postext` needs a concurrent root (`createRoot`) or a `<Suspense>` boundary above it. In a legacy `ReactDOM.render` root, or in `renderToString`, with no boundary, React reports an error instead. `react` stays a required peer dependency, so that bundlers can resolve that lazy import.

### Resolving defaults

Resolver functions fill in default values for partial configuration objects. This is useful when you need a complete configuration for inspection or comparison:

```ts
import { resolvePageConfig, resolveBodyTextConfig } from 'postext';

const fullPage = resolvePageConfig({ sizePreset: '21x28' });
// => { sizePreset: '21x28', width: { value: 21, unit: 'cm' }, height: { value: 28, unit: 'cm' },
//      margins: { top: { value: 2, unit: 'cm' }, ... }, dpi: 300, cutLines: { enabled: false, ... }, ... }

const fullBody = resolveBodyTextConfig({ fontFamily: 'Inter' });
// => { fontFamily: 'Inter', fontSize: { value: 8, unit: 'pt' }, lineHeight: { value: 1.5, unit: 'em' }, ... }
```

Available resolvers, one per top-level section: `resolvePageConfig`, `resolveLayoutConfig`, `resolveBodyTextConfig`, `resolveHeadingsConfig`, `resolveHeadingStylesConfig`, `resolveTocConfig`, `resolvePartsConfig`, `resolveUnorderedListsConfig`, `resolveOrderedListsConfig`, `resolveMathConfig`, `resolveTableStyleConfig`, `resolveCaptionStyleConfig`, `resolveDiagramStyleConfig`, `resolveParagraphStylesConfig`, `resolveCalloutStylesConfig`, `resolveHeaderFooterConfig`, `resolveDebugConfig`, `resolveHtmlViewerConfig`, `resolvePdfGenerationConfig` — plus `resolveDesignSlot` for a single design slot. Color palettes are applied separately through `applyPaletteToConfig(config)`, `applyPaletteToResolvedConfig(resolved, palette)`, and `resolveColorValue(value, palette, fallback)` — see [Color Palette](Configuration-Fonts-Colors-and-Viewers#color-palette).

Resolvers whose defaults cascade from another section take that section, already resolved, as a further argument. `resolveUnorderedListsConfig` and `resolveOrderedListsConfig` take the resolved body text, because list defaults for `fontFamily` and `color` cascade from it; `resolveCalloutStylesConfig` takes the resolved body text, headings and unordered lists (see the example in [Callout styles](Configuration-Callout-Boxes#callout-styles)), and `resolveHeadingStylesConfig` the resolved page, body text and both list sections. Check the package's type declarations for the exact signature of each:

```ts
import { resolveBodyTextConfig, resolveUnorderedListsConfig } from 'postext';

const body = resolveBodyTextConfig({ fontFamily: 'Inter' });
const lists = resolveUnorderedListsConfig({ bulletChar: '—' }, body);
// => lists.fontFamily === 'Inter' (inherited)
```

Static default bundles — the values used when no cascade is involved — are exported too: `DEFAULT_PAGE_CONFIG`, `DEFAULT_CUT_LINES`, `DEFAULT_PAGE_NUMBERING`, `PAGE_SIZE_PRESETS`, `DEFAULT_LAYOUT_CONFIG`, `DEFAULT_COLUMN_RULE`, `DEFAULT_COLUMN_BALANCING`, `DEFAULT_BODY_TEXT_CONFIG`, `DEFAULT_HYPHENATION_CONFIG`, `DEFAULT_HEADINGS_CONFIG`, `DEFAULT_UNORDERED_LISTS_STATIC`, `DEFAULT_ORDERED_LISTS_STATIC`, `DEFAULT_PARAGRAPH_STYLES`, `DEFAULT_CALLOUT_STYLES`, `DEFAULT_CALLOUT_STYLE_STATIC`, `DEFAULT_PARTS_CONFIG`, `DEFAULT_HEADING_STYLES`, `DEFAULT_TOC_CONFIG`, `DEFAULT_MATH_CONFIG`, `DEFAULT_DIAGRAM_STYLE_CONFIG`, `DEFAULT_DEBUG_CONFIG`, `DEFAULT_HTML_VIEWER_CONFIG`, `DEFAULT_PDF_GENERATION_CONFIG`, `DEFAULT_COLOR_PALETTE`, `DEFAULT_MAIN_COLOR`, `DEFAULT_MAIN_COLOR_ID`, `DEFAULT_MAIN_COLOR_NAME`, `DEFAULT_MAIN_COLOR_HEX`, plus the header/footer element defaults (`DEFAULT_HEADER_FOOTER_SLOT`, `DEFAULT_HEADER_SLOT`, `DEFAULT_FOOTER_SLOT`, `DEFAULT_TEXT_ELEMENT`, `DEFAULT_RULE_ELEMENT`, `DEFAULT_BOX_ELEMENT`) and the locale-aware `defaultResourceTypes(locale)` (see [Resource types](Configuration-Resources#resource-types)).

### Stripping defaults

When persisting configuration (e.g., to localStorage or a file), use `stripConfigDefaults` to remove values that match the defaults. This keeps stored configurations minimal — only the intentional overrides are saved:

```ts
import { stripConfigDefaults } from 'postext';

const minimal = stripConfigDefaults(fullConfig);
// Only properties that differ from defaults remain
```

Individual strippers are also available, one per resolver: `stripPageDefaults`, `stripLayoutDefaults`, `stripBodyTextDefaults`, `stripHeadingsDefaults`, `stripHeadingStylesDefaults`, `stripTocDefaults`, `stripPartsDefaults`, `stripUnorderedListsDefaults`, `stripOrderedListsDefaults`, `stripMathDefaults`, `stripTableStyleDefaults`, `stripCaptionStyleDefaults`, `stripDiagramStyleDefaults`, `stripParagraphStylesDefaults`, `stripCalloutStylesDefaults`, `stripHeaderFooterDefaults`, `stripDesignSlotDefaults`, `stripDebugDefaults`, `stripHtmlViewerDefaults`, `stripPdfGenerationDefaults`.

Some defaults depend on the rest of the configuration: column balancing is off on a character grid and in vertical text, `bodyText.avoidWidows` is off on a character grid (and `bodyText.avoidOrphans` too in the `japan` region), and the footnotes, the captions and the index follow the document language. `stripConfigDefaults` compares each value with the default of the configuration it is given, so `headings.balancing.enabled: true` stays where balancing is off by default, and `false` is dropped there. `bodyText.avoidWidows: true` stays on a character grid in the same way. A stripper called on its own takes that context as arguments: `stripHeadingsDefaults(headings, balancingOnByDefault(config))`, `stripIndexDefaults(index, locale)`, `stripCaptionStyleDefaults(captionStyle, locale)`, `stripFootnotesDefaults(footnotes, locale, writingMode)`, `stripBodyTextDefaults(bodyText, locale, avoidWidowsByDefault(config), avoidOrphansByDefault(config))`.

A value that says "nothing" is kept wherever nothing is not the default. A heading style takes the document's header and footer when it sets none, so a style that empties them (`footer: { elements: [] }` on a cover) keeps the empty slot, and its `margins`, `layout` and `bodyStyle` are kept even when they are empty. A heading level set back to its default under headings-wide values that differ keeps the value. `calloutStyles: []` and `chipStyles: []` stay empty lists: left out, the built-in style would come back. In every case `resolveAllConfig(stripConfigDefaults(config))` resolves like `resolveAllConfig(config)`.

### Parsing

The engine exposes its markdown tokenizer and frontmatter reader. Use them to inspect a document before building it, or to feed other tooling with the same block structure Postext sees:

```ts
import { parseMarkdown, extractFrontmatter } from 'postext';

const source = '---\ntitle: Chapter One\n---\n\n# Opening\n\nThe story begins here.';

const { metadata, content } = extractFrontmatter(source);
// metadata.title === 'Chapter One'

const blocks = parseMarkdown(content);
// => [ { type: 'heading', level: 1, text: 'Opening', … },
//      { type: 'paragraph', text: 'The story begins here.', … } ]
```

See the [Document Format](Document-Format) page for the full list of markdown constructs Postext recognises.

### Source map of a laid-out document

`sourceAt(doc, pageIndex, x, y, options?)` returns what a point of a page shows, innermost first, each element with its stable `id`, its `source` (a range of the Markdown, a JSON pointer of the configuration, an attribute of the page fence, or a resource) and its `rect`. `elementsForSource(doc, start, end, options?)` returns what a range of the Markdown became, page by page, and `findElement(doc, id)` finds an element again after a relayout. They read what the layout stamped on the VDT and lay nothing out. `composedPagePaintKey(page)` says whether a composed page paints what it painted before. The source kinds, the ids and how a composed page is laid out again only where it changed are in [Composed pages › Source map](Composed-Pages#source-map).

### Loading fonts before layout

Layout measures text with the faces the font set has when it runs. `prepareFonts` loads every face a configuration and its text ask for before the first build: the body, headings, lists, callout titles and bodies, tables, design texts, running heads, contents, code and comic lettering, in each weight and slant the configuration sets (the four of the body family, since `**` and `*` set bold and italic in it). Each face is loaded for the characters the document sets, so a family served as `unicode-range` slices (Latin Extended, Greek, Arabic, the CJK slices of Google Fonts and Fontsource) brings the files the text needs.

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

- **Faces the page declares** (an `@font-face` rule, a `FontFace` already added) are loaded through the font set (`document.fonts.load`, or `self.fonts` in a worker). **Faces it does not declare** are asked of `resolve(family, weight, style, { text, codePoints })`, which answers with a file (bytes, or a URL), several files (the slices of a face), `{ source, unicodeRange, weight, style }` for a slice or a variable range, or `null`. The engine adds them as `FontFace`s once all have loaded, in the order of the configuration and of each answer (latin, then latin-ext, then greek when the resolver answers so), so the font set is the same whatever order the files arrive in. It also registers them with the font registry that [SVG pictures](Configuration-Resources#fonts-in-svg-text) and layout workers read. A resolver may declare the face itself (add a style sheet) and answer `null`.
- **The report** lists in `loaded` the faces a loaded face (or an installed family) answers for, in `missing` the ones still missing, and in `synthesized` the ones the browser would draw from another weight or slant; `added` counts the `FontFace`s added from the resolver's files. `timeoutMs` (10 000 by default) bounds the wait; a face still loading then counts as missing. Where there is no font set (Node), `prepareFonts` does nothing and reports every face loaded.
- **`buildDocumentWithFonts(content, config, options)`** prepares, builds with `buildDocumentAsync`, reads the faces the pages actually set text in, loads any the font set could not give (a weight only the pages reveal is asked of `resolve` even when another weight of the family would answer for it), and builds again (at most two extra builds). `withLoadedFonts(build, options)` does the same around any build function, for a book built chapter by chapter or a bundle (`buildBundle`) that returns several documents. `options.onFonts` receives the final report.
- **After the build**, every face the text was set in that the font set could not give is listed in `doc.contentWarnings` as `fontFallback` (see [Warnings in the document](#warnings-in-the-document)).

**Figure styles.** A style with a [`figureStyle`](Configuration-Fonts-Colors-and-Viewers#figure-styles) sets its text in a feature family: the base family's name with its OpenType features after `@` (`EB Garamond@onum`). `prepareFonts` and `resolve` are asked for the base family, and the engine declares the feature family's faces from the same files with the `featureSettings` descriptor. A layout worker's `FontPayload` takes an optional `featureSettings` for such a face, its `family` the feature family and its buffer the base family's file. `configFeatureFamilies(config)` lists the feature families a configuration sets text in. A host that sets text in faces it has no files of names the families that can take features with `setFigureStyleFamilies((family) => boolean)`; the others keep their own figures. `baseFontFamily` and `featureFamilyParts` take such a name apart, `withFigureStyle(fontFamily, figureStyle)` builds it, and `freezeFontFeatures(bytes, features)` returns a copy of a TrueType or OpenType file whose `cmap` maps the characters to the glyphs the features' single substitutions give, for a canvas that sets no features (Skia in Node).

Faces that arrive later are picked up on their own. For each font set, the engine records which faces of each family were loaded when it last looked; a build looks again at its start (only when the set grew or shrank, is loading, or finished loading a face) and drops what was measured in the families whose faces changed. `watchFonts(fontSet)` does the same as faces load, at most once per animation frame however many slices a burst brings, and `onFontsChanged(listener)` tells the host which families changed, so it can lay the pages out again:

```ts
import { watchFonts, onFontsChanged } from 'postext';

const stop = watchFonts();                         // document.fonts by default
const off = onFontsChanged((families) => relayout());
```

`prepareFonts` starts the watch on the set it loads into (`watch: false` leaves it off).

### Measurement cache

Text measurement is the expensive step in layout. Two kinds of cache keep it cheap:

- **A block cache you own.** `createMeasurementCache()` returns a `MeasurementCache` that remembers every measured paragraph, keyed by its text, fonts, width, line-breaking options and the active hyphenation dictionary. Pass it as the third argument of `buildDocument` (or `buildDocumentAsync`) to reuse measurements across the placement passes of a build and across builds: an editor that lays the document out on every keystroke then measures only the paragraphs that changed. Without one, every pass measures every block again. A paragraph read from the cache is the same as one measured afresh, so a build with a cache sets every line as a build without one does; in postext 1.4.1 a cached paragraph lost the mark of a runt last line, and runt tightening and column balancing could then break it differently. The cache carries the measurement generation it was filled under: when faces of a family arrive or leave, its next lookup drops the blocks set in that family, so a cache kept across font loads never serves fallback-measured lines.
- **Global width caches.** Word widths are cached per font string in module state that every build in the page shares, and pretext keeps a cache of its own. The engine drops the widths of a family when its faces change (at the start of a build, from `watchFonts`, from `prepareFonts` and `loadBundleFonts`); pretext's cache has no family index and is cleared whole.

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

For applications that measure text piece by piece, `cachedMeasureBlock(text, font, maxWidthPx, lineHeightPx, options, cache)` and `cachedMeasureRichBlock(spans, normalFont, boldFont, italicFont, boldItalicFont, maxWidthPx, lineHeightPx, options, cache)` take the arguments of `measureBlock` and `measureRichBlock` plus the cache, last.

### The line breaker (WebAssembly)

Paragraphs are broken into lines by Knuth–Plass. Since postext 1.33 the engine runs it in a line breaker written in Rust and compiled to WebAssembly (30 KB, inside the package). It chooses the same breaks as the TypeScript breaker, with the same arithmetic in the same order, and a whole book lays out about 15 % faster. Nothing has to be set up:

- In a worker, in Node and in Bun, the module is compiled on the first paragraph.
- On a page's main thread, where a browser compiles a module this size only asynchronously, it compiles in the background and the TypeScript breaker answers until then. `await initLineBreaker()` before the first layout puts it to work from the first paragraph; it resolves `false` where WebAssembly is unavailable.
- Where WebAssembly is missing, or a Content Security Policy refuses it (`script-src` without `'wasm-unsafe-eval'`), the TypeScript breaker answers every paragraph.

Both choose the same breaks, so which one answered never changes a layout. `useWasmLineBreaker(false)` keeps the TypeScript breaker, to compare the two.

```ts
import { initLineBreaker, buildDocument } from 'postext';

await initLineBreaker(); // optional: the first layout already uses it
const doc = buildDocument({ markdown }, config);
```

### Global state shared in one page

Some of Postext's state lives in module-level variables. Everything that imports `postext` in the same JavaScript realm shares it: a page and its scripts share one copy, while each iframe and each worker has its own. One document per page never notices. Several documents in one page — two live previews, a gallery of examples — do:

- **Resource images.** `registerResourceImage(fileId, image)` fills one registry keyed by `fileId`, which `renderPage` and `renderPageToCanvas` read. Two documents that both register `figure.svg` share that entry: the last registration wins, for both. Give file ids a per-document prefix, and call `unregisterResourceImage(fileId)` or `clearResourceImages()` when a document goes away. The rasters the canvas backend caches are keyed the same way and dropped with the image.
- **Text measurements.** Measured widths are cached per font string and text for the whole realm. When faces of a family arrive or leave, the engine drops that family's widths for every document (see [Loading fonts before layout](#loading-fonts-before-layout)); `clearMeasurementCache()` drops them all.
- **Resolved configurations.** Each configuration object is resolved once and the result is cached against that object. Every build first compares the object with the text it had when it was resolved (one `JSON.stringify`, about 0.1 ms for a 55 KB book configuration and 1.5 ms for a 240 KB one), so a configuration changed in place, at any depth (`config.bodyText.fontSize = …`, a palette colour), is resolved again. `invalidateConfig(config)` drops the resolution by hand. `stableStringify` and `hashString` give a content key that does not depend on key order, for hosts that cache layouts by configuration.
- **Hyphenation language.** Every build sets the process-wide hyphenation language to its document's `bodyText.hyphenation.locale`. The exported `hyphenateText(text)` and `layoutDesignSlot` use the language of the last build unless you pass one: call `hyphenateText(text, 'es')`.
- **Math engine.** There is one MathJax engine and one cache of rendered formulas for the realm; `initMathEngine()` starts it for everyone.
- **Line breaker.** There is one WebAssembly line breaker for the realm, compiled once; `useWasmLineBreaker(false)` turns it off for everyone.

The simplest isolation is a realm per document: an iframe per live example (a CodePen embed is one), or a [layout worker](#running-layout-in-a-web-worker) per document for the measurements and the hyphenation (images are still registered on the page).

### Word documents (`postext/word`)

The `postext/word` subpath writes and reads Word documents (`.docx`) without a DOM, in the browser, a Worker or Node. The Sandbox's Word dialogs and the command line's `docx` and `import-docx` are built on it (see [Command line › docx and import-docx](Command-Line#docx-and-import-docx) and [Sandbox › Word documents](Sandbox-Books-Word-and-Saving#word-documents)). Since postext 1.68.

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

- **`semanticDocx(options)`** resolves to the `.docx` bytes (a `Uint8Array`). It takes `chapters` (`{ id, title?, markdown }`), `config`, `resources` with `resourceBytes(fileId)` for the bytes of their pictures, `rasterizeSvg(svg, width, height)` for the PNG Word needs beside an SVG (without it an SVG is left out), `fonts` (a plan from `planWordFonts`), `title`, `author`, `date` (a fixed ISO date makes the bytes reproducible) and `onWarning` for what Word sets its own way (`{ code, message, chapter? }`). Equations need the TeX-to-Word converter, loaded on first use; without it they stay TeX, with a `mathUnavailable` warning. `design` chooses the look: `'book'` (the default) sets the text with the book's design as far as Word allows, and `'plain'` writes the content alone (A4, one column, Arial) in Word styles that name each part.
- **`facsimileDocx(options)`** takes `docs`, one `VDTDocument` per chapter in the order of `chapters` (the print chain the PDF is drawn from), and the same `resources`, `resourceBytes`, `rasterizeSvg`, `fonts`, `title`, `author`, `date` and `onWarning`. `onProgress(done, total)` counts the pages written. It writes the page facsimile: every line in a fixed text box, as the PDF prints it, for looking at the layout in desktop Word. `formattedDocx` is its old name, kept.
- **`planWordFonts(faces, options)`** turns the book's faces (`{ family, weight, style, files }`: WOFF2 or sfnt, any number of unicode-range slices) into the static TrueType faces Word embeds. `decompressWoff2` from `postext-pdf` reads WOFF2; `usedText` and `fontStrings` leave out the slices and faces the export does not use; `familySuffix` (default `' PTX'`) is added to every embedded family. Its `warnings` name the faces left out (`restricted`, `cff`, `variable`, `missing`, `merge-failed`) and those embedded for preview and print only (`preview-print`).
- **`isExportedDocx(bytes)`** says whether a file carries the export map, and never throws. `readExportMap(files)` reads the map itself from the unzipped parts (fflate's `unzipSync`): `exportId`, `variant`, `engine`, the chapters with their hashes, and the copy of the exported text.
- **`applyDocxEdits(bytes, { chapters, resources })`** is synchronous. It returns every chapter with the corrections applied (`chapters`), deep copies of the resources whose wording changed (`resources`), `edits`, `comments`, `variant` (`formatted`, `semantic` or `facsimile`), `writer`, `design`, `exportId` and `changed`. Each edit has `chapter`, or `resourceId` and `field` (`caption`, `note`, `alt`, `cell:<row>:<col>`); `start` and `end` in the current text; `before`, `after`; `kind` (`text`, `format`, `paragraph`, `tracked`); and `status` with its `reason`: `applied`, `conflict` (`changed-since-export`, `target-missing`, `no-snapshot`, `overlap`) or `rejected` (`generated`, `citation`, `citation-part`, `format-crosses-markup`, `format-partial`, `bookmarks-lost`, `resource-removed`). An edit inside a citation also has `citation` and `citationPart`. Each comment has its `author`, `text` and place (`start` is -1 for a comment on no exported text). A file that is not an exported `.docx` throws a `DocxReadError`. Chapter ids must be those of the export: an edit to an unknown chapter is reported, not applied.

Any other Word file is read into Markdown with a style template:

```ts
import { readDocx, parseTemplate, emptyTemplate, analyzeDocx, wordToPostext } from 'postext/word';

const word = readDocx(bytes);                                    // a Uint8Array or an ArrayBuffer
const template = parseTemplate(word.embeddedTemplate) ?? emptyTemplate();
const report = analyzeDocx(word, template, config);              // report.verdict, report.findings
const { chapters, pictures, tables } = wordToPostext(word, {
  template, config, chapters: 'split', existingIds: new Set(), untitledChapter: 'Untitled',
});
```

- **`readDocx(bytes)`** reads the file into a Word model: its styles, paragraphs, notes and pictures, the document's `title`, and the import template the file carries (`embeddedTemplate`, written by the Word exports of postext 1.67 and earlier). A file that is not a Word document throws a `DocxReadError`.
- **`wordToPostext(word, settings)`** turns the model into chapters (`{ title, markdown }`), pictures and tables. The template maps each Word style to a heading, a paragraph style, a box, a quotation or a caption of the configuration. `chapters: 'split'` opens a chapter at each level-1 heading, `'single'` keeps one. The pictures (`id`, `media.bytes`, `caption`, `alt`) and tables (`id`, `model`, `caption`) are the host's to store as resources; `skippedPictures` names the EMF, WMF and TIFF pictures left out.
- **`analyzeDocx(word, template, config)`** is the quality report the Sandbox shows before an import: the styles in use, how many paragraphs are styled, and findings such as `directFormatting`, `manualHeadings` and `typedNumbering`, each with a count and examples.
- **`wordStyleTracking(word, template, config)`** and **`applyStyleTracking(config, tracking)`** carry the character spacing of Word's styles onto the styles of the configuration that set none.

### `postext/review`

Language defaults and box-style merges: [WebMCP › postext/review](WebMCP#reviews-a-person-accepts-postextreview) (postext 1.102).

### InDesign packages (`postext-idml`)

The `postext-idml` package writes the laid-out pages as an InDesign Markup package (`.idml`), for a designer to finish the book in InDesign, and reads an `.idml` into a Postext book. Like Word's page facsimile, the export is built on the page display list, without a DOM. The command line's `idml` is built on it (see [Command line › idml](Command-Line#idml)). It is a package of its own since postext 1.76 (`npm install postext-idml`; on JSR, `@postext/idml`); 1.71–1.75 had it as the `postext/idml` subpath.

```ts
import { buildDocument } from 'postext';
import { idmlDocument } from 'postext-idml';

const docs = chapters.map((c) => buildDocument({ markdown: c.markdown, resources }, config));
const { bytes, links } = idmlDocument({ docs, resourceBytes, images: 'embed', title: 'Field notes' });
```

- **`idmlDocument(options)`** returns the package's bytes (`bytes`, a `Uint8Array`) and, with `images: 'link'`, the pictures to write beside it (`links`: `{ path, bytes }`, paths such as `Links/photo.jpg` relative to the `.idml`). It takes `docs` (one `VDTDocument` per chapter, in book order), `resourceBytes(fileId)` for the bytes of the pictures, `images` (`'embed'`, the default, or `'link'`), `title`, `fontStyleName(family, weight, italic)` for InDesign's name of a face (the default derives `Regular`, `Bold Italic`… from weight and slant; give the faces' own style names when they differ, such as `Roman`), `styleNames` for the paragraph styles of text outside composed frames (by role: `body`, `heading`, `list`…), `forms` (default `true`: chips with a form field become InDesign form fields) and `onWarning` (`{ code, message }`).
- `lineBreaks` is `'keep'` (the default) or `'reflow'`. With `'keep'` every line ends where Postext ended it, so InDesign shows the same lines as the PDF. With `'reflow'` InDesign's composer breaks the paragraphs again and the line breaks may differ. `spreads` is `'facing'` (two pages to a spread about the spine, the first one alone) or `'single'`; the default is `'facing'` for a book with facing-page margins (`page.margins.mirror`). `fontFile(family, weight, italic)` returns the font file of a face (TrueType or OpenType bytes): the package then names each face as the file's name table does, which is how InDesign finds it, and the result carries `fonts` (`{ path, bytes }`, to write as `Document fonts/<file>` beside the `.idml`). `inlineObjects: false` leaves inline maths, music and colour swatches out, with a `text.inline` warning.
- The pages stand at their trim size in spreads (`spreads`), in sections that carry the folio style (arabic or roman), with the bleed of the first page as the document's. Rules, boxes, paths and pictures become lines, rectangles, polygons and graphics frames; authored CMYK colours become process swatches, under their palette names when `colorPalette` names them.
- The text of each composed-page frame is one text frame with one story, under a paragraph style named after the frame's callout style; frames chained by `next` share one story through linked text frames, and a paragraph a frame break split stays one paragraph. Text outside composed frames is one text frame per block, at the place Postext set it. A frame whose text the fit shrank (`fit.shrinkText`) keeps the shrunk sizes and leading, and its indents, tab stops and paragraph spacing shrink with them (the frame's padding does not). A list item's marker opens its paragraph, followed by a tab, with a hanging indent. A paragraph keeps its indents (left, first-line and right, read from where Postext set its lines), its tab stops with their alignment and leaders, and the space after it; its paragraph style takes those of its first paragraph, and a frame's padding is the text frame's inset. A forced line break stays one. A chip's words stay in the text, its box (fill and outline) is a rectangle behind it, and an empty chip is room in thin spaces.
- A chip that carries a form field (`field="…"`, see [PDF output › Form fields](Programmatic-Usage-PDF#form-fields)) becomes an InDesign form field on its box, drawn with the chip's fill and outline: a text box for text and numbers (named after the field, at the chip's text size, with `multiline`, `readonly`, `required` and `tooltip`), a combo box for a choice (with its options) and a check box with its two appearances (ticked by default when its value says so). The field's words are left out of the text, which keeps the room. InDesign's form fields hold no default value, number format, calculation or alignment: these travel as the field's script labels (`postext:value`, `postext:format`, and `postext:calc` written as the `calc` attribute is, numbers and nested calculations included), with a `field.value` or `field.script` warning. `forms: false` writes such chips as any other chip, the value as text.
- A table is an InDesign table; a table's rounded frame is written square (`table.radius`). Inline maths, music and colour swatches are anchored inline objects in their line. Links are InDesign hyperlinks, to a URL or to a page. Right-to-left text is written in right-to-left stories (left to right under `lineBreaks: 'reflow'`, with a `text.rtl` warning). Vertical text goes in vertical stories; `text.vertical.*` warnings say what cannot. An SVG picture is placed as SVG, which InDesign 2020 and later read (`image.svg`).

In the other direction, `idmlToPostext` reads an `.idml` as the chapters, configuration and resources of a Postext book, with a report of what Postext has no equivalent for:

```ts
import { createBundle } from 'postext/bundle';
import { idmlToPostext, importBundleInput } from 'postext-idml';

const result = idmlToPostext(bytes, { layout: 'auto', linkBytes: (link) => pictures.get(link.name) });
console.log(result.report.verdict, result.report.findings);
const { bytes: book } = await createBundle(importBundleInput(result));
```

- **`idmlToPostext(bytes, options)`** is synchronous. `layout` is `'pages'` (composed pages that follow the source page for page), `'flow'` (a flowing book) or `'auto'` (the default; the result gives its `reason`). `linkBytes(link)` supplies a linked picture; links left without bytes are listed in `missingLinks`. The result holds `chapters`, `config`, `resources` with their `files`, the names of the `fonts` the book needs and `report`: a `verdict` (`faithful`, `approximate` or `lossy`) and `findings` with their `severity`, `message` and `count`. **`importBundleInput(result)`** is the input of `createBundle` from `postext/bundle`.
- Lines the source ends with forced line breaks stay the lines of the book (the importer turns on `bodyText.justifyHardBreaks`), so a book exported from Postext comes back with the same lines. A document made in InDesign is read with losses, which the report lists. To port an InDesign book, use the [agent skill](Agent-Skill) (see [InDesign](InDesign-Import-and-Export)). The command line takes `spreads` as `--spreads` since postext 1.78.
- **`readIdml(bytes)`** and **`inspectIdml(doc)`** are the typed reader on its own. **`openIdmlArchive(zip)`** reads a zipped package.

## Running layout in a Web Worker

**This is the recommended way to use Postext in the browser.** If you are building anything interactive — a live preview, an editor, a resize-aware viewer, or a sandbox-style playground — drive the pipeline through `createLayoutWorker()` from `postext/worker`. Do not call `buildDocument` directly on the main thread for UI code.

Calling `buildDocument` on the main thread runs the full pipeline — parse, measure, place, and every re-run of the placement pass the layout needs — on whichever thread invoked it. For a one-shot export that is fine. For an interactive UI it is the wrong thread: a 150 ms layout blocks input events, keystrokes queue up, and scroll stutters. The worker moves every one of those milliseconds to a background thread.

Postext ships a dedicated Web Worker entry point — `postext/worker` — that takes the pipeline off the main thread. It is the path we expect the majority of integrations to use: the sandbox's Canvas, HTML and PDF viewports all share the same `createLayoutWorker()` handle through a single `useLayoutWorker` hook (`packages/postext-sandbox/src/worker/useLayoutWorker.ts`) and drive it with last-wins cancellation — a new keystroke aborts the in-flight build before it even finishes.

At a glance, the canonical integration is:

1. **Create** a worker once per viewport with `createLayoutWorker()`.
2. **Register fonts** once per family by posting transferable `ArrayBuffer`s via `registerFonts(payloads)`.
3. **Build** with `build(content, config, { signal })`, passing a fresh `AbortSignal` every call so stale builds can be cancelled.
4. **Supersede** any previous build by aborting its signal *before* starting the next one — this is the last-wins pattern.
5. **Dispose** the worker when the component that owns it unmounts.

The same `VDTDocument` that comes back from `build(...)` feeds every downstream renderer: `renderPage`/`renderPageToCanvas` for canvas, `renderToHtmlIndexed` for HTML, and `renderToPdf` (from `postext-pdf`) for PDF. You build once in the worker and rasterise as many times as the UI needs on the main thread.

### What the worker gives you

- **Main thread stays free.** Parsing, measurement, and every placement pass all run inside the worker. The main thread is only touched when the finished `VDTDocument` is posted back.
- **Last-wins cancellation.** `build(content, config, { signal })` threads an `AbortSignal` into the worker. Aborting before completion raises an `AbortError` on the main side; inside the worker the pipeline throws a `BuildCancelledError` at the next per-block cancellation checkpoint and stops immediately.
- **Per-worker measurement cache.** The worker keeps a single `MeasurementCache` for its lifetime. Subsequent builds that share font, text, and width reuse the cached line measurements — typing a single character into a long document only re-measures blocks whose input actually changed.
- **Identical metrics to the main thread.** Fonts are shipped into the worker as transferable `ArrayBuffer`s and registered via `new FontFace(...)` on the worker's own `FontFaceSet`. The worker measures with the same canvas font metrics the main thread would use, so line breaks and column heights are byte-for-byte identical.
- **Math raster cache survives worker builds.** The math renderer ships a content-keyed raster cache alongside the identity-keyed one — structured-cloning a `MathRender` across the worker boundary would otherwise miss the identity cache on every rebuild.
- **The same lines as on the page.** A canvas made in a worker has no page to take a language from, and a font can give different glyphs depending on the language. The engine sets the document's language (`locale`) on every context it measures with, in the worker as on the page, so `build()` returns the lines `buildDocument` gives on a page in any language ([`bodyText.shapingLanguage: 'document'`](Configuration-Text#body-text), the default since postext 1.30). With `'host'`, which a configuration stored before 1.30 keeps, a worker measures with no language and a page with its own, as up to postext 1.28.

### Public API

The worker client lives at the `postext/worker` subpath and is a handful of names:

- **`createLayoutWorker(opts?): LayoutWorkerHandle`** — spawns a dedicated worker (or wraps one you pass in via `opts.worker`, or starts the worker entry at `opts.url`) and returns a typed handle. See [Loading the worker from a CDN](#loading-the-worker-from-a-cdn).
- **`LayoutWorkerHandle.registerFonts(faces: FontPayload[]): Promise<void>`** — ship font bytes into the worker. Buffers are transferred, so keep a fresh copy on the main thread if you need to re-send later.
- **`LayoutWorkerHandle.unregisterFonts(families: string[]): Promise<void>`** — drop the worker's faces of those families, so that the next `registerFonts` for a family takes effect instead of being matched against the face it already holds.
- **`LayoutWorkerHandle.build(content, config?, options?): Promise<VDTDocument>`** — run the pipeline. `options` is `{ signal?, onProgress?, onStats?, resourcesKey?, cacheKey?, tapesKey? }`. Aborting `signal` cancels the in-flight build. `onProgress({ pass, blocks, totalBlocks, pages })` is called as the placement advances; `onStats({ passes, totalMs, cached?, missingFonts? })` receives the finished build's pass timings. `resourcesKey` fingerprints `content.resources`: builds under one key send the list once. `cacheKey` is a fingerprint of the whole build: a build whose key the worker holds is answered from its last few documents. `tapesKey` names the chapter being edited, laid out from its build before ([Laying Out Again](Architecture#laying-out-again)).
- **`LayoutWorkerHandle.warm(content, config, { cacheKey, … }): Promise<void>`** — build into the worker's document cache without sending the document back, for a chapter the reader may open next; the next `build` with that `cacheKey` is answered from the cache.
- **`LayoutWorkerHandle.prepareFonts(content, config?, options?)`** — `prepareFonts` on the page, then the faces it found sent to the worker; see [Loading the worker from a CDN](#loading-the-worker-from-a-cdn).
- **`LayoutWorkerHandle.dispose(): void`** — terminate the worker and reject any pending builds with `AbortError`.
- **`FontPayload`** — `{ family, weight, style, unicodeRange?, buffer: ArrayBuffer }`. `weight` is a CSS weight string (`'700'`, `'bold'`); `registerFonts` also takes it as a number (`700`). The `buffer` is transferred to the worker when you call `registerFonts`.
- **`BuildCancelledError`** (re-exported from `postext`) — what `buildDocument` throws internally when `options.shouldCancel` returns `true`. You do not usually see this on the main thread: the worker protocol converts it to an `AbortError` before it reaches your code.

The package also publishes a `postext/worker/entry` path pointing at the compiled worker script. `createLayoutWorker()` resolves this URL automatically; you only need to reference it explicitly when your bundler requires a hand-constructed `new Worker(new URL(...), { type: 'module' })` call, or when you serve the entry yourself (`opts.url`).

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

Wrapped in a React component the shape is:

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

The pattern is always the same: **create once, register fonts once, build-with-AbortSignal many times, dispose on unmount.**

### Loading the worker from a CDN

A worker script must come from the page's own origin, so a copy of `postext/worker` served by a CDN cannot start the `layout.worker.js` file next to it. `createLayoutWorker()` handles that:

- **esm.sh, with no options.** When `postext/worker` was itself loaded from esm.sh (its module URL looks like `https://esm.sh/postext@1.5.0/es2022/worker.mjs`), the client starts the matching `https://esm.sh/postext@1.5.0/worker/entry` through a one-line, same-origin blob module that imports it. The same holds for imports that add `?deps=`, `?external=` or `?alias=`, and for the `https://esm.sh/*postext@1.5.0/worker` form. The worker always gets the plain build of that version, because a worker has no import map to resolve external dependencies with.
- **Any other server, with `url`.** Other CDNs, such as jsDelivr (`/+esm`) or unpkg, are not detected. `createLayoutWorker({ url })` starts the worker entry module at `url`: a same-origin URL directly, a URL on another origin through the same blob wrapper. That server must allow cross-origin requests (CORS).
- **Bundlers change nothing.** With Vite, webpack or Next.js, keep calling `createLayoutWorker()` with no options: they emit the worker as a chunk of your app.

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

**A worker does not see the page's fonts.** It has a font set of its own, holding only the faces sent with `registerFonts` and the fonts installed on the system. When a build sets text in a family the worker cannot find, that text is measured with a fallback font, so its line breaks will not match the page. The client then prints one console warning per family (`"EB Garamond" is not available inside the layout worker…`), and lists the families in `BuildStats.missingFonts`, which the `onStats` callback of `build` receives. The document itself carries the same faces as `fontFallback` content warnings.

`handle.prepareFonts(content, config, options)` runs [`prepareFonts`](#loading-fonts-before-layout) on the page and then sends the worker the files of every face it found that the font registry holds (the resolver's files, a bundle's faces, the page's readable `@font-face` rules), limited to the slices that hold the document's characters. When faces reach the worker, it drops the measurements of those families only and its cache of finished documents.

Faces may also reach the worker after a build: a weight the pages turn out to need, another `unicode-range` slice of a cut, a file uploaded again under the same family name. The next build measures with them. A worker's canvas would not do so on its own: in Chrome it resolves a font the first time a font shorthand is set and does not look at the font set again for that shorthand, so the text would keep the widths of the face that answered first. So once a face of a family has arrived late, the worker names that family twice in the shorthands it sets (`Geist, Geist`): to the canvas this is a new family list, but it gives the same font and the same widths. The documents it returns keep the font strings as the engine writes them, and a worker that has its faces before its first build sets every shorthand as written.

### Font payload collection (Fontsource / Google Fonts)

`registerFonts` takes raw font bytes. The main thread is the right place to fetch them, because a central cache lets multiple worker instances share the same bytes.

The sandbox's `collectFontPayloadsForFamilies` (`packages/postext-sandbox/src/controls/fonts/fontLoader.ts`) is a reference implementation. It:

1. Queries `https://api.fontsource.org/v1/fonts/{family-id}` for the weights and styles the family has.
2. Reads the family's subsets and their `unicode-range` from its package on jsDelivr (`@fontsource/{family-id}@5/400.css`), once per family. The files are then requested from the exact version that served that style sheet (jsDelivr's `x-jsd-version`), so a family never arrives from two versions of its package.
3. Downloads every file of the regular, bold, italic and bold italic faces of each family (`files/{family-id}-{subset}-{weight}-{style}.woff2`); `collectFontPayloadsForConfig(config, markdown)` takes the weights and styles a configuration asks for instead. They are static files, the ones the PDF embeds, so the worker measures with what the PDF draws. A variable file gives other advances between two of its masters, and a line a fraction of a pixel from its measure breaks elsewhere.
4. Returns a `FontPayload[]` where `buffer` is a fresh `ArrayBuffer` per call — important, because `registerFonts` transfers the buffer and leaves the sender-side copy detached.

The files of a face go in the order a Cookbook pen (a CodePen example) declares them, `latin` first and the script's own files last (`arabic`, the numbered slices of a Chinese or Japanese family), since, when two files hold the same character, the file added last answers for it. A family Fontsource has no files for is read from Google's CSS2 style sheet instead, which only returns WOFF2 to browser-like User-Agent strings.

Pair it with `getConfigFontFamilies(config)` to get the list of families a given `PostextConfig` will actually render (body, headings, list bullets, ordered-list numbers).

### Cooperative cancellation inside the engine

If you are driving `buildDocument` yourself — for example inside a custom worker — the pipeline exposes a `shouldCancel` hook you can use directly:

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

`shouldCancel` is called once per top-level block during placement. The hook is intentionally cooperative — it cannot stop pretext's own layout call mid-line, but it keeps the cancellation granularity small enough (milliseconds) that a fast-typing user never waits on a stale build.

### Driving PDF export from the worker

The PDF backend takes a ready `VDTDocument` and turns it into PDF bytes. It does **not** re-run layout. That means the canonical browser PDF flow pairs cleanly with the worker: build the VDT in the worker (off the main thread, cancellable, cache-reusing), then call `renderToPdf` on the main thread against the same VDT.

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

If you already maintain a worker handle for the live preview, reuse it for export instead of spinning up a second worker — the measurement cache inside the worker makes a PDF export that follows an on-screen preview essentially free.

For a long book, writing the PDF itself takes seconds too; `postext-pdf/worker` runs that step on a worker of its own (see [Rendering the PDF on a worker](Programmatic-Usage-PDF#rendering-the-pdf-on-a-worker)).

### When to use the worker, when not to

Use the worker for:

- **Live previews, editors, and playgrounds.** Anything where the document is rebuilt in response to user input.
- **Resize-aware HTML viewers** that re-run layout on every `ResizeObserver` tick.
- **In-browser PDF export** triggered from a UI that already has a live preview — reuse the existing worker handle so the export piggybacks on the measurement cache.
- **Multiple output tabs** that all need the same VDT (the sandbox's Canvas / HTML / PDF viewports share one worker handle per viewport mount).

Skip the worker for:

- **Server-side generation** — Node does not have a browser `FontFaceSet`, and you control the thread anyway.
- **Isolated one-shot exports** (a CLI, a headless export script, a Cloud Function) where no interactive UI exists to block. Calling `buildDocument` directly is simpler and avoids the cost of the initial font transfer.

---

← [Configuration: units, fonts, colours, viewers and debugging](Configuration-Fonts-Colors-and-Viewers) · [Programmatic usage: PDF files](Programmatic-Usage-PDF) →
