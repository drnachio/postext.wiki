# API Reference

This page documents the public surface of the **`postext`** package — the exports that come out of `import * as postext from 'postext'`. The list is kept in sync with [`packages/postext/src/__tests__/exports.test.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/__tests__/exports.test.ts), which will fail if an export is added or removed without updating the fixture.

For PDF rendering exports, see [[Packages]] under `postext-pdf`. For Sandbox exports, see [[Sandbox]].

---

## Top-level import: `postext`

### Pipeline

| Export | Kind | Purpose |
|---|---|---|
| `buildDocument(content, config, options?)` | function | The main layout entry point. Takes `PostextContent` + `PostextConfig`, runs the full pipeline, returns a converged `VDTDocument`. Supports cooperative cancellation via `options.signal`. |
| `BuildCancelledError` | class | Thrown by the pipeline when a build is aborted via its `AbortSignal`. |
| `BuildDocumentOptions` | type | Options bag: `signal?: AbortSignal`, plus reserved fields for measurement/math cache reuse. |
| `createLayout()` | function | React higher-order helper that wraps `buildDocument` + `renderToCanvas` for easy embedding. |

### Rendering — canvas backend

| Export | Purpose |
|---|---|
| `renderToCanvas(vdt, options?)` | Rasterises every page to a fresh `HTMLCanvasElement[]`. |
| `renderPage(vdt, pageIndex, options?)` | Returns a single canvas for one page — ideal for lazy `IntersectionObserver`-driven rendering. |
| `renderPageToCanvas(vdt, pageIndex, canvas, options?)` | Renders into a caller-owned canvas (reuse it to avoid reallocations). |
| `RenderPageOptions` | Options: `scale`, `pixelRatio`, `backgroundColor`, debug overlays. |

### Rendering — HTML backend

| Export | Purpose |
|---|---|
| `renderToHtml(vdt, options?)` | Emits a string of positioned `<div>` elements with editorial CSS. Pair with Shadow DOM for style isolation. |
| `renderToHtmlIndexed(vdt, options?)` | Same output plus a navigation index (`pages`, anchors, heading outline) for in-page TOC generation. |
| `RenderHtmlOptions`, `HtmlRenderIndex`, `HtmlRenderIndexPage` | Option and result types. |

### Parsing

| Export | Purpose |
|---|---|
| `parseMarkdown(source)` | Parses the Postext markdown dialect into typed `ContentBlock[]` (see [[Document Format\|Document-Format]]). |
| `parseMarkdownWithIssues(source)` | Same, plus a `ParseIssue[]` array for warnings (unclosed math, invalid markers, etc.). |
| `extractFrontmatter(source)` | Splits YAML frontmatter from body. Returns metadata, remaining markdown, and body offset. |
| `MATH_PLACEHOLDER` | Sentinel string used in the inline stream for math spans — useful when implementing a custom measurer. |

### Measurement

| Export | Purpose |
|---|---|
| `buildFontString(style)` | Builds the CSS font shorthand Pretext expects (`"16px/1.5 Inter"`). |
| `measureBlock(text, options)` | Measures a plain-text block via Pretext. |
| `measureRichBlock(spans, options)` | Measures bold/italic/math rich-text spans. |
| `measureGlyphWidth(char, font)` | Single-glyph width helper. |
| `createMeasurementCache()`, `cachedMeasureBlock`, `cachedMeasureRichBlock`, `clearMeasurementCache` | Persistent measurement cache (reuse across rebuilds for big wins). |
| `initHyphenator(locale)` | Pre-load a hyphenation pattern for a locale before the first build. |
| `hyphenateText`, `setHyphenationLocale` | Manual hyphenation helpers used by the adapters. |
| `MeasuredBlock`, `MeasureBlockOptions`, `MeasurementCache` | Types. |

### Utilities

| Export | Purpose |
|---|---|
| `dimensionToPx(dimension, dpi)` | Converts `{ value, unit }` to pixels given a DPI. |
| `dimensionsEqual(a, b)` | Structural equality for `Dimension`. |
| `colorsEqual(a, b)`, `resolveColorValue(colorish, palette)` | Color helpers for themes. |

### Math

| Export | Purpose |
|---|---|
| `initMathEngine(options?)` | Starts MathJax in the background. Resolves when the engine is ready. |
| `isMathReady()`, `onMathReady(cb)` | Readiness checks. |
| `renderMath(tex, options?)` | Returns a `MathRender` — viewBox, paths, baseline — ready to embed. |
| `placeholderRender(tex)` | Cheap synchronous placeholder used before the engine is ready. |
| `clearMathCache()` | Drops the rendered-formula cache (content-keyed). |
| `MathRender`, `MathPath`, `MathViewBox` | Types. |

### Defaults & resolvers

For every config section there is a `DEFAULT_*` object and a `resolve*Config(input)` function that fills in missing fields. The `strip*Defaults(config)` counterparts return the minimal config that differs from defaults — handy for persisting user edits compactly.

| Section | Defaults | Resolver | Stripper |
|---|---|---|---|
| Page | `DEFAULT_PAGE_CONFIG`, `DEFAULT_CUT_LINES`, `PAGE_SIZE_PRESETS` | `resolvePageConfig` | `stripPageDefaults` |
| Layout | `DEFAULT_LAYOUT_CONFIG`, `DEFAULT_COLUMN_RULE` | `resolveLayoutConfig` | `stripLayoutDefaults` |
| Body text | `DEFAULT_BODY_TEXT_CONFIG`, `DEFAULT_HYPHENATION_CONFIG` | `resolveBodyTextConfig` | `stripBodyTextDefaults` |
| Headings | `DEFAULT_HEADINGS_CONFIG` | `resolveHeadingsConfig` | `stripHeadingsDefaults` |
| Unordered lists | `DEFAULT_UNORDERED_LISTS_STATIC` | `resolveUnorderedListsConfig` | `stripUnorderedListsDefaults` |
| Ordered lists | `DEFAULT_ORDERED_LISTS_STATIC` | `resolveOrderedListsConfig` | `stripOrderedListsDefaults` |
| Math | `DEFAULT_MATH_CONFIG` | `resolveMathConfig` | `stripMathDefaults` |
| Debug | `DEFAULT_DEBUG_CONFIG` | `resolveDebugConfig` | `stripDebugDefaults` |
| HTML viewer | `DEFAULT_HTML_VIEWER_CONFIG` | `resolveHtmlViewerConfig` | `stripHtmlViewerDefaults` |
| PDF generation | `DEFAULT_PDF_GENERATION_CONFIG` | `resolvePdfGenerationConfig` | `stripPdfGenerationDefaults` |
| Whole config | — | — | `stripConfigDefaults` |

Additional helpers:

- `hyphenationEqual(a, b)` — structural equality for hyphenation config.
- `applyPaletteToConfig`, `applyPaletteToResolvedConfig` — apply a color palette across the whole config tree.
- `DEFAULT_COLOR_PALETTE`, `DEFAULT_MAIN_COLOR`, `DEFAULT_MAIN_COLOR_ID`, `DEFAULT_MAIN_COLOR_NAME`, `DEFAULT_MAIN_COLOR_HEX` — named defaults.
- `cloneDefaultColorPalette()`, `isDefaultColorPalette(palette)` — palette helpers.

---

## Types

### Content

`PostextContent`, `DocumentMetadata`, `PostextResource`, `PostextNote`.

### Configuration

`PostextConfig`, `PostextSectionOverride`, `ColumnConfig`, `ResourcePlacementConfig`, `TypographyConfig`, `ReferenceConfig`, `PlacementStrategy`, `ColorModel`, `ColorValue`, `ColorPaletteEntry`, `DimensionUnit`, `Dimension`, `PageSizePreset`, `PageMargins`, `BaselineGridConfig`, `CutLinesConfig`, `PageConfig`, `ResolvedPageConfig`, `LayoutType`, `ColumnRuleConfig`, `LayoutConfig`, `ResolvedLayoutConfig`, `TextAlign`, `HyphenationLocale`, `HyphenationConfig`, `ResolvedHyphenationConfig`, `BodyTextConfig`, `ResolvedBodyTextConfig`, `HeadingLevelConfig`, `ResolvedHeadingLevelConfig`, `HeadingsConfig`, `ResolvedHeadingsConfig`, `UnorderedListLevelConfig`, `ResolvedUnorderedListLevelConfig`, `UnorderedListsConfig`, `ResolvedUnorderedListsConfig`, `OrderedListLevelConfig`, `ResolvedOrderedListLevelConfig`, `OrderedListsConfig`, `ResolvedOrderedListsConfig`, `OrderedListNumberFormat`, `SyncIndicatorConfig`, `DebugConfig`, `ResolvedDebugConfig`, `WarningsToggleConfig`, `ResolvedWarningsToggleConfig`, `HtmlViewerConfig`, `ResolvedHtmlViewerConfig`, `MathConfig`, `ResolvedMathConfig`, `PdfColorSpace`, `PdfGenerationConfig`, `ResolvedPdfGenerationConfig`.

### Virtual Document Tree

`BoundingBox`, `VDTBlockType`, `VDTLineSegment`, `VDTLine`, `VDTBlock`, `VDTColumn`, `VDTFootnoteArea`, `VDTPage`, `VDTDocument`, `ResolvedConfig`.

### Parsing

`ContentBlock`, `ContentBlockType`, `InlineSpan`, `TextSpan`, `MathSpan`, `MathMeta`, `ListKind`, `ParseIssue`, `ParsedFrontmatter`.

See [[Architecture]] for how each type maps to a pipeline pass.

---

## Sub-path: `postext/worker`

Used from the **main thread** to drive an off-main-thread layout build.

| Export | Purpose |
|---|---|
| `createLayoutWorker(options?)` | Spawns a `Worker` from `postext/worker/entry`. Returns a typed handle with `registerFonts`, `build`, `dispose`. |
| `BuildCancelledError` | Re-exported so callers can identify cancelled builds. |

The worker exposes a narrow protocol:

```ts
const layout = createLayoutWorker();
await layout.registerFonts(fontPayloads);  // one-time font shipment
const vdt = await layout.build(content, config, { signal });
layout.dispose();
```

See [[Getting Started|Getting-Started]] for the full integration pattern and [Configuration → Running layout in a Web Worker](Configuration#running-layout-in-a-web-worker) for additional nuance around cache reuse.

---

## Sub-path: `postext/worker/entry`

The worker source itself. Bundle it as a `Worker` script (`new Worker(new URL('postext/worker/entry', import.meta.url), { type: 'module' })`) — `createLayoutWorker` does this for you when called without arguments.

---

## Stability

The API surface is covered by a snapshot test — adding, removing, or renaming any export **must** update [`exports.test.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/__tests__/exports.test.ts) in the same pull request. That test is the source of truth for what is "public"; anything not on that list is internal and may change without notice.
