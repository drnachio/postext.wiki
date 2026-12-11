# Integration: viewer reference

> Complete API reference for postext-viewer 0.10.0: createViewer options, events, methods, layers, accessibility labels, CSS custom properties, React components, the page editor, Markdown edit helpers, and undo history.

*Generated from [`docs/integration-viewer-reference-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-viewer-reference-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-viewer-reference), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is a complete technical reference for developers integrating the Postext page viewer. It lists every configuration option, event, method, CSS variable, and React prop exposed by the package. You will also find full specifications for the interactive page editor, Markdown edit helpers, and undo history. For a walkthrough of how these pieces fit together, start with the page viewer guide.

**Every public export in `postext-viewer` 0.10.0 (released with `postext` 1.112.0): parameters, return values, defaults, and update behavior.**

If you are getting started, read the [page viewer guide](Integration-Page-Viewer) first to see how these pieces fit together. Throughout this reference, character offsets and ranges are UTF-16 indices into the source Markdown string—including front matter—matching the conventions in [Text on the page](Integration-Text-on-the-Page). Coordinates in *page px* refer to the laid-out sheet (the same space `rangeRects` returns), while *CSS px* refer to the host viewport.

The package exposes five JavaScript entry points and one stylesheet:

| Entry | Exports |
| --- | --- |
| `postext-viewer` | `createViewer`, `DEFAULT_LABELS`, `viewerStyles`, and all core viewer types |
| `postext-viewer/react` | `PostextViewer` (component) and `PostextViewerProps` |
| `postext-viewer/editor` | `createPageEditor`, `createHistory`, `groupOf`, and the page editor and history types |
| `postext-viewer/editor/react` | `PageEditor` (component) and `PageEditorProps` |
| `postext-viewer/markdown` | `applyEdit`, `escapeText`, `escapeLine`, `MarkdownEdit`, `ApplyEditOptions`, and `AppliedEdit` |
| `postext-viewer/styles.css` | Standalone stylesheet for hosts that set `injectStyles: false` |

Only `postext-viewer/editor` spawns a layout worker (`postext/worker`). The `postext-viewer/markdown` entry is pure JavaScript and runs anywhere without a browser.

## Options

```ts
createViewer(container: HTMLElement, options: ViewerOptions): PostextViewer
```

The **Live** column shows how an option can be updated after initialization: **yes** means `setOptions` accepts it, a method name indicates a dedicated setter, and **no** means the option is read only once at creation. `setOptions` compares `render`, `labels`, `geometry`, and `marks` by value, and all other options by reference; passing an unchanged value is a no-op.

| Option | Type | Default | Live | What it does |
| --- | --- | --- | --- | --- |
| `document` | `VDTDocument` | required | `setDocument` | The laid-out document produced by `buildDocument` or a layout worker. |
| `markdown` | `string` | none | `setMarkdown`, `setDocument` | The source Markdown used to lay out the document. Required for double-click word selection, populating `text` on events, clipboard copy, caret navigation, and editing. |
| `annotations` | `readonly Annotation[]` | `[]` | `setAnnotations`, `setDocument` | Annotation marks from `postext/annotate`, painted in array order. |
| `zoom` | `ViewerZoom` | `'fit-width'` | `setZoom` | Scale in CSS px per page px, or a fitted mode: `'fit-width'` fits the widest page (minus `gap` on each side), and `'fit-page'` also fits the full height of the tallest page. Fitted modes automatically track container resizes. |
| `minZoom` | `number` | `0.1` | yes | Lower bound for zoom, including fitted zoom modes. |
| `maxZoom` | `number` | `8` | yes | Upper bound for zoom. |
| `gap` | `number` | `16` | yes | Spacing in CSS px between and around pages. |
| `trim` | `boolean` | `false` | yes | Crops each page to its trim box, hiding bleed, slug, and crop marks. Sheet coordinates remain unchanged. Toggling this repaints all visible pages. |
| `spread` | `'none' \| 'facing'` | `'none'` | yes | Single-column scrolling (`'none'`) or two-page book spreads (`'facing'`). Facing spreads place the opening page on the side dictated by `document.binding` and `document.pageIndexOffset`. |
| `selectable` | `boolean` | `true` | yes | Allows dragging to select text. Setting this to `false` also disables `caret` and `editable`. Takes effect on the next pointer press or keystroke. |
| `caret` | `boolean` | `false` | yes | Displays a text caret placed by clicking and moved with native platform keyboard shortcuts; triple-clicking selects a paragraph. Requires `markdown`. |
| `controlledSelection` | `boolean` | `false` | yes | Hands selection ownership to the host: the viewer never mutates selection internally, instead firing `selectionrequest` events for the host to apply via `setSelection`. |
| `editable` | `boolean` | `false` | yes | Enables direct text input on the pages: renders a caret, attaches an input surface, and emits user actions as `edit` events. The displayed text does not change until the host passes a newly laid-out document. |
| `composition` | `'steps' \| 'commit'` | `'steps'` | yes | Controls how IME, dead-key, and accent-menu compositions are reported. `'steps'` emits an `edit` event with `composing: true` on each intermediate update and a final event with `composing: false`. `'commit'` emits only the final committed edit while the viewer previews the in-progress text at the caret. |
| `inputSurface` | `'auto' \| 'element'` | `'auto'` | no (read when `editable` turns on) | Choose the browser text-input backend: `'auto'` uses `EditContext` where supported (Chrome and Edge 121+) and falls back to a hidden editable element; `'element'` always uses the hidden element. |
| `clickDistance` | `number` | `4` | yes | Maximum pointer travel in CSS px between press and release for a gesture to fire `click`. |
| `overscan` | `number` | `2` | yes | Number of extra pages rendered ahead of and behind the visible viewport. Pages outside this window release their canvases. |
| `render` | `Omit<RenderPageOptions, 'scale' \| 'trim'>` | none | yes | Forwarded to `renderPageToCanvas` (such as `singleInk`, `printPreview`, `finishes`, or `pageNegative`). Updating this repaints all pages. |
| `geometry` | `Pick<TextGeometryOptions, 'ownChapter'>` | none | yes | `{ ownChapter }` identifies this chapter's index in a multi-chapter book, distinguishing its text from text carried over by another chapter on the same page. Changing it recalculates marks and selection. |
| `marks` | `Omit<AnnotationLayoutOptions, 'ownChapter' \| 'pages'>` | none | yes | Forwarded to `layoutAnnotations`: `fontFamily`, `measure`, `noteSide`, `highlightOpacity`, and `paper`. |
| `layers` | `readonly ViewerLayer[]` | `[]` | `addLayer`, `removeLayer` | Custom host layers rendered bottom to top (see [Layers](#layers)). |
| `labels` | `Partial<Omit<ViewerLabels, 'kinds'>> & { kinds?: Partial<Record<AnnotationKind, string>> }` | `DEFAULT_LABELS` | yes | Accessible names and screen-reader announcements, merged shallowly with the defaults including `kinds` (see [Labels](#labels)). |
| `copyText` | `(range: TextRange, markdown: string) => string` | the selected Markdown | yes | Transforms the selection into the `text/plain` string written to the clipboard. When `editable` is enabled, the default copies readable plain text as `text/plain` and also writes raw Markdown as `text/markdown`. |
| `paintPage` | `(page: VDTPage, doc: VDTDocument, canvas: HTMLCanvasElement, options: RenderPageOptions) => void` | `renderPageToCanvas` | yes | Custom page renderer. Passing a new function repaints all pages. Pages painted by this callback always repaint in full on change and do not participate in incremental copy moves (see `paintsPage`). |
| `paintsPage` | `(page: VDTPage, doc: VDTDocument) => boolean` | every page | yes | Predicate deciding whether `paintPage` handles a given page (`true`) or leaves it to the viewer's built-in incremental renderer (`false`). Evaluated on each paint and ignored when `paintPage` is unset. Passing a new function repaints all pages. |
| `pageAttributes` | `(page: VDTPage, index: number) => Record<string, string \| number \| boolean \| null \| undefined> \| null \| undefined` | none | yes | Returns extra HTML attributes for each page element, re-evaluated on every new document with only changed attributes written. `class` appends class names; `null`, `undefined`, and `false` omit the attribute; `true` sets an empty attribute. Reserved viewer attributes (`data-page`, `data-cut`, `data-side`, `role`, `aria-label`, `style`) are ignored. |
| `landmark` | `boolean` | `true` | yes | Assigns `role="region"` and the `labels.viewer` accessible name to the viewer root. Setting `false` omits both. |
| `focusable` | `boolean` | `true` | yes | Includes the viewer root in the Tab order. When `false`, clicking still focuses the viewer and annotation buttons remain tabbable. |
| `zoomKeys` | `boolean` | `true` | yes | While the viewer has focus, Ctrl/Cmd + `+` or `=` zooms in by 1.25×, and Ctrl/Cmd + `−` zooms out by 0.8×. |
| `zoomWheel` | `boolean` | `false` | yes | Enables Ctrl/Cmd + wheel scrolling and trackpad pinch-to-zoom centered on the pointer. |
| `injectStyles` | `boolean` | `true` | no | Injects a single `<style id="postext-viewer-style">` element into the document. Set to `false` if you load `postext-viewer/styles.css` or `viewerStyles` yourself. |
| `nonce` | `string` | none | no | Sets the `nonce` attribute on the injected `<style>` element to satisfy strict Content Security Policies. |

`ViewerLiveOptions` is the type accepted by `setOptions`: a partial object containing the options marked **yes**.

`setOptions` performs only the minimal work needed for each change:
- `trim`, `gap`, `minZoom`, `maxZoom`, and `spread` reflow the page track while preserving the current scroll position.
- `labels`, `pageAttributes`, `landmark`, and `focusable` update DOM attributes and accessible names in place.
- `overscan` takes effect on the next frame.
- `controlledSelection`, `clickDistance`, `copyText`, `composition`, `zoomKeys`, and `zoomWheel` apply on the next user interaction.

### `SetDocumentOptions`

Passed as the second argument to `setDocument(document, options)`. All fields are applied atomically in a single layout and paint pass.

| Field | Type | When omitted | What it does |
| --- | --- | --- | --- |
| `markdown` | `string` | keeps existing Markdown | The source Markdown corresponding to the new document. |
| `selection` | `TextRange \| CaretInput \| null` | re-projects existing offsets onto the new pages | Sets the selection in the new Markdown (or clears it with `null`). Fires `selectionchange` if changed, never `select`. |
| `annotations` | `readonly Annotation[]` | re-lays out existing marks | Replaces the current annotation list. |
| `caret` | `CaretInput \| number \| null` | keeps existing offsets | Positions the caret in the new Markdown (also updating the selection), or hides it with `null`. Fires `caretchange` if changed. |
| `reveal` | `'keep' \| 'page' \| 'caret'` | `'keep'` | `'keep'` anchors the viewport to the same point on the same page—or tracks the top visible text when pages are inserted or removed earlier (requires both old and new Markdown). `'page'` aligns to the top of the most visible page. `'caret'` applies `'keep'` and then scrolls just enough to keep the caret line visible. |
| `keep` | `'equal' \| 'same' \| 'none'` | `'equal'` | Controls page canvas reuse. `'equal'` reuses pages that are reference-equal or visually identical (ignoring source-offset shifts). `'same'` reuses only reference-equal page objects. `'none'` repaints every page. |
| `paint` | `readonly LayoutAheadPaint[]` | none | Dirty rectangles returned by `createLayoutAhead` from `postext`: only those regions are repainted on the named pages, and untouched pages are kept without diffing. Regions with a `from` rect are blitted directly from the previous canvas. Ignored when `keep: 'none'`. |

For backward compatibility with 0.2, `setDocument(document, markdown?)` also accepts a bare Markdown string. Passing the same `VDTDocument` instance that is already displayed forces a full repaint of every page.

### `RevealOptions`

Accepted by `goToPage`, `revealRange`, `revealAnnotation`, and `revealOffset`.

| Field | Type | What it does |
| --- | --- | --- |
| `behavior` | `ScrollBehavior` | `'auto'` (default) for instant scrolling, or `'smooth'` for animated scrolling. |
| `block` | `'nearest' \| 'start' \| 'center'` | Vertical alignment within the viewport: `'nearest'` scrolls the minimum distance required (and does nothing if already visible), `'start'` aligns to the top, and `'center'` centers vertically. When omitted, scrolls the target a third of the way down the viewport regardless of current visibility. `goToPage` ignores this option and always aligns the page to the top. |
| `inline` | `'nearest' \| 'start' \| 'center'` | Horizontal alignment when pages are wider than the viewport. When omitted, horizontal scroll does not change. |

## Events

```ts
viewer.on<K extends keyof ViewerEvents>(type: K, handler: (event: ViewerEvents[K]) => void): () => void
```

`on` returns an unsubscribe function. Handlers run synchronously in registration order. Cancelable events implement `ViewerCancelable` (`preventDefault()` and `defaultPrevented`): the viewer runs its default action after all handlers return, unless at least one handler calls `preventDefault()`.

| Event | When it fires | Payload | Cancelable |
| --- | --- | --- | --- |
| `selectionchange` | Whenever the selection changes—during a drag, from a keystroke, or via `setSelection`, `setCaret`, or `setDocument`. | `ViewerSelectionEvent` | no |
| `select` | When a selection completes or is cleared: on pointer release, double-click word selection, keyboard selection, or host calls to `setSelection` and `setCaret` (with `source: 'api'`). | `ViewerSelectionEvent` | no |
| `caretchange` | Whenever the caret anchor, focus, or affinity changes via pointer, keyboard, `setCaret`, `setSelection`, or a new document. | `ViewerCaretEvent` | no |
| `selectionrequest` | When the user requests a new selection by pointer or keyboard, before the viewer updates anything. | `ViewerSelectionRequest` | yes: leaves the current selection unchanged |
| `pointerdown` | On any pointer button press over a page, before the viewer handles it. | `ViewerPressEvent` | yes: prevents starting a selection, placing the caret, or clearing selection on release |
| `dblclick` | On a double click over a page, before word selection runs. Fires on the second press when `caret` is enabled, or on the second release otherwise. | `ViewerDoubleClickEvent` | yes: prevents selecting the word |
| `click` | When a pointer press on a page is released within `clickDistance` of its starting point. | `ViewerPointerEvent` | no |
| `hover` | When the pointer enters a different page, block, or set of annotations. | `ViewerPointerEvent` | no |
| `annotationclick` | When an annotation's interactive button is clicked or activated with Enter or Space. | `{ id: string; annotation: Annotation; pageIndex: number; originalEvent: Event }` | no |
| `pagechange` | When the most visible page changes; also fires once on the initial frame. | `{ pageIndex: number }` | no |
| `zoomchange` | When the resolved zoom factor changes; also fires once on the initial frame. | `{ zoom: number; source: ViewerZoomSource }` | no |
| `scroll` | Whenever the viewport scrolls, whether by user action or API call. | `ViewerScrollEvent` | no |
| `render` | After a page finishes painting (skipped if painting throws). | `{ pageIndex: number }` | no |
| `documentchange` | After a new document is applied and the visible pages have finished painting. | `ViewerDocumentEvent` | no |
| `edit` | When the user types, deletes, pastes, cuts, composes, or triggers formatting, undo, or redo while `editable` is enabled. | `ViewerEditEvent` | yes: rejects the edit, leaves the clipboard untouched on cut, and ends an active composition |
| `error` | When page painting throws (leaving that page blank) or a layer callback throws on a page. Other pages and layers continue normally. | `ViewerErrorEvent` | no |

### `ViewerSelectionEvent`

| Field | Type | Meaning |
| --- | --- | --- |
| `range` | `TextRange \| null` | Normalized selection range (`start < end`), or `null` when collapsed or empty. |
| `text` | `string` | The Markdown substring covered by `range`, or `""` when `markdown` is not provided. |
| `rects` | `TextRect[]` | Visual highlight rectangles for the selection across pages, matching `rangeRects`. |
| `anchor`, `focus` | `number \| null` | Where the selection started and its active moving edge. Equal when collapsed to a caret; `null` when no position is active. |
| `source` | `ViewerSource` | Origin of the change: `'pointer'`, `'keyboard'`, or `'api'`. |
| `pageIndex` | `number` (optional) | Index of the page under the pointer when triggered by a pointer gesture over a page. |

### `ViewerSelectionRequest`

Cancelable. In the default mode, calling `preventDefault()` rejects the requested change. Under `controlledSelection`, the viewer never updates selection on its own; the host decides whether to apply the request by calling `setSelection({ anchor, focus, affinity })`.

| Field | Type | Meaning |
| --- | --- | --- |
| `anchor`, `focus` | `number \| null` | Requested selection bounds, or `null` to clear the selection completely (such as clicking outside text when `caret` is off). |
| `affinity` | `CaretAffinity` | Which visual line the caret attaches to at a soft line wrap. |
| `range` | `TextRange \| null` | Ordered selection range, or `null` when `anchor` and `focus` coincide. |
| `text` | `string` | The Markdown substring covered by the requested range. |
| `source` | `'pointer' \| 'keyboard'` | Input source that initiated the request. |
| `final` | `boolean` | `true` when the gesture finishes (pointer up, double-click, or keypress); `false` during an in-progress drag. |
| `pageIndex` | `number` (optional) | Index of the page under the pointer. |
| `originalEvent` | `Event` (optional) | Underlying DOM event. |

### `ViewerCaretEvent`

| Field | Type | Meaning |
| --- | --- | --- |
| `caret` | `ViewerCaret \| null` | `{ anchor, focus, affinity }`, or `null` when no caret is active. |
| `source` | `ViewerSource` | What triggered the caret update. |
| `rect` | `CaretLine \| null` | Rendered caret geometry in page px (as returned by `caretRect` at `focus`), or `null` if the offset does not land on any page. |

### `ViewerPointerEvent`

Payload for `click` and `hover`, and the base interface for `pointerdown` and `dblclick`.

| Field | Type | Meaning |
| --- | --- | --- |
| `pageIndex` | `number` | Zero-based index of the hit page. |
| `x`, `y` | `number` | Hit coordinates in page px. |
| `offset` | `number` (optional) | Nearest Markdown offset under the pointer when over laid-out text. |
| `chapter` | `number` (optional) | Chapter index the offset belongs to, when a page carries text from another chapter. |
| `blockId` | `string` (optional) | Identifier of the layout block under the pointer. |
| `annotations` | `string[]` | Annotation IDs under the pointer, ordered topmost first. |
| `nearestOffset` | `number` (optional, read-only) | Nearest text offset on the page even when clicking outside text—such as in a margin, gap, or image—matching where `caretNear` would place a caret. Computed lazily on read. |
| `nearestAffinity` | `CaretAffinity` (optional, read-only) | Line-wrap affinity corresponding to `nearestOffset`. |
| `originalEvent` | `MouseEvent \| PointerEvent` | Underlying DOM event. |

`ViewerPressEvent` (emitted by `pointerdown`) adds `clicks: number`—`1` for a single press, `2` for a double click, `3` for a triple click—counting presses within 500 ms and 5 CSS px of the previous one. `ViewerDoubleClickEvent` (emitted by `dblclick`) adds `range: TextRange | null`, holding the word range under the pointer when `markdown` is available. Both events are cancelable.

### `ViewerDocumentEvent`

| Field | Type | Meaning |
| --- | --- | --- |
| `document` | `VDTDocument` | The newly active document. |
| `kept` | `number[]` | Page indices whose containers, canvases, marks, and mounted layers were preserved untouched. |
| `repainted` | `number[]` | Page indices whose content changed. Visible pages paint immediately within the call; nearby overscan pages paint on subsequent frames (each firing `render`); distant pages paint when scrolled into range. |
| `added` | `number[]` | New page indices beyond the previous document's page count. |
| `removed` | `number[]` | Previous page indices that no longer exist in the new document. |

### `ViewerScrollEvent`, `ViewerErrorEvent` and `ViewerZoomSource`

| Field | Type | Meaning |
| --- | --- | --- |
| `scrollTop`, `scrollLeft` | `number` | Current scroll offsets of `scrollElement` in CSS px. |
| `position` | `ViewerScrollPosition` | `{ pageIndex, fraction }`: the page at the top of the viewport and how far down it is scrolled as a fraction of its height (negative inside the top gap). Invariant across zoom levels. |
| `set` | `boolean` | `true` when the scroll originated from writing `scrollPosition`, allowing synchronized dual-viewer setups to avoid feedback loops. |
| `pageIndex` (error) | `number` | Index of the page where the error occurred. |
| `error` (error) | `unknown` | The thrown value. |
| `layer` (error) | `string` (optional) | ID of the layer whose `paint`, `mount`, `update`, or cleanup callback threw. Omitted for page-painting errors, `pageAttributes`, or a `labels.page` callback. |

`ViewerZoomSource` is `'keyboard'` (zoom shortcuts), `'wheel'` (`zoomWheel`), `'api'` (`setZoom`, `setOptions`, a new document under a fitted zoom, or the initial frame), or `'resize'` (container resized under a fitted zoom).

### `ViewerEditEvent`

Cancelable. Matches the `MarkdownEdit` shape accepted by `applyEdit`. See [Editing on the page](Integration-Editing-on-the-Page#the-input-surface-and-the-edit-event) for a breakdown of each input type.

| Field | Type | Meaning |
| --- | --- | --- |
| `inputType` | `string` | Standard Input Events type: any type handled by [`applyEdit`](#postext-viewermarkdown), `historyUndo`, `historyRedo`, or any other value emitted by the browser. |
| `range` | `TextRange` | Markdown range replaced by the edit: the active selection, the deletion unit around the caret, or the current composition span. While the host is ahead of layout (`pending`), deletion ranges collapse to the caret. |
| `text` | `string` (optional) | Inserted or composed text; omitted for paste and drop events. |
| `dataTransfer` | `DataTransfer \| null` (optional) | Clipboard or drag payload. Read this synchronously inside the handler, as browsers clear it immediately afterward. |
| `composing` | `boolean` | `true` for intermediate IME composition updates that will be superseded by the next update. |
| `selection` | `ViewerCaret` | Selection state used to compute `range`—either the viewer's selection or the host's pending selection. |
| `pending` | `boolean` | `true` when the host has applied edits ahead of the rendered pages via `setPendingSelection`. |
| `originalEvent` | `Event` (optional) | Underlying browser event. |

## Methods and properties

`createViewer` returns a `PostextViewer` instance.

| Property | Type | Meaning |
| --- | --- | --- |
| `element` | `HTMLElement` | Root viewer element (`.postext-viewer`) mounted inside the container. |
| `document` | `VDTDocument` | Currently displayed document. |
| `markdown` | `string \| undefined` | Currently attached source Markdown. |
| `annotations` | `readonly Annotation[]` | Currently attached annotation marks. |
| `zoom` | `number` | Resolved zoom factor in CSS px per page px (including fitted zoom modes). |
| `pageIndex` | `number` | Index of the most visible page; in facing spreads, the first page of the pair. |
| `spread` | `'none' \| 'facing'` | Active page spread mode. |
| `selection` | `TextRange \| null` | Normalized selection range; inspect `caret` for selection direction. |
| `caret` | `ViewerCaret \| null` | Active anchor, focus, and affinity; `null` until positioned by pointer, keyboard, or API. |
| `editable` | `boolean` | Whether direct editing is currently active. |
| `scrollElement` | `HTMLElement` | The scrollable viewport element. |
| `scrollPosition` | `ViewerScrollPosition` (read/write) | Zoom-independent scroll position expressed as a page index and vertical fraction. Writing it scrolls immediately (and is a no-op if already at that position). Reading from one viewer and assigning to another of the same document keeps them aligned at any zoom level. |

| Method | Returns | What it does |
| --- | --- | --- |
| `setDocument(document, options?: SetDocumentOptions)` | `void` | Swaps in a newly laid-out document while reusing unchanged pages; see [`SetDocumentOptions`](#setdocumentoptions). |
| `setDocument(document, markdown?: string)` | `void` | Legacy 0.2 overload. Passing the currently displayed document forces a full repaint of every page. |
| `setMarkdown(markdown: string \| undefined)` | `void` | Updates the source Markdown without replacing the laid-out document. |
| `setAnnotations(annotations: readonly Annotation[])` | `void` | Replaces all annotations, refreshing marks and layer mounts on pages near the viewport. |
| `setZoom(zoom: ViewerZoom)` | `void` | Changes zoom while preserving the top viewport anchor, clamped between `minZoom` and `maxZoom`. |
| `goToPage(pageIndex: number, options?: RevealOptions)` | `void` | Scrolls the target page to the top of the viewport (with `gap` clearance). Out-of-bounds indices clamp to the first or last page. |
| `revealRange(range: TextRange, options?: RevealOptions)` | `boolean` | Scrolls the first line of `range` into view; returns `false` if the range does not appear on any page. |
| `revealAnnotation(id: string, options?: RevealOptions)` | `boolean` | Scrolls the specified annotation into view; returns `false` if not found on any page. |
| `revealOffset(offset: number, options?: RevealOptions & { affinity?: CaretAffinity })` | `boolean` | Scrolls the caret line for `offset` into view (falling back to the nearest line when outside text); returns `false` if the document contains no text. |
| `setSelection(range: TextRange \| CaretInput \| null, options?: { direction?: 'forward' \| 'backward'; silent?: boolean; reveal?: boolean })` | `void` | Sets the selection from a range or anchor/focus pair; passing `null` collapses the selection while keeping the caret at `focus`. `direction` chooses which end of a range becomes `focus` (default `'forward'`); `silent` suppresses events and announcements; `reveal` scrolls minimally to show `focus`. Emitted events carry `source: 'api'`. |
| `setCaret(caret: CaretInput \| number \| null, options?: { reveal?: boolean; silent?: boolean })` | `void` | Positions the caret or selects between an anchor and focus; passing `null` removes the caret. Scrolls minimally to reveal it unless `reveal` is `false`. |
| `setPendingSelection(selection: TextRange \| CaretInput \| null)` | `void` | Informs the viewer that the host has applied an edit while relayout is still in flight. Until the next `setDocument` (or passing `null`), subsequent edits compute ranges from this selection and caret navigation keys wait for layout to catch up. |
| `setOptions(options: ViewerLiveOptions)` | `void` | Updates any option marked **yes** in [Options](#options). |
| `repaint(pageIndex?: number)` | `void` | Repaints a single page in the render window—or the entire window if omitted—for instance after an image or font finishes loading, or when `paintPage` output changes. |
| `addLayer(layer: ViewerLayer)` | `() => void` | Adds a layer on top of existing layers (replacing any layer with the same `id`) and returns a removal function. |
| `removeLayer(id: string)` | `void` | Removes the named layer without disturbing mounts of other layers. |
| `refreshLayers()` | `void` | Notifies layers that host data changed: repaints canvas layers across the render window and invokes `update` on mounted DOM layers (remounting layers that omit `update`). |
| `rangeRects(range: TextRange)` | `TextRect[]` | Calls `rangeRects` from `postext` on the active document using the viewer's `geometry` option. |
| `pageToClient(pageIndex: number, x: number, y: number)` | `{ x, y } \| null` | Converts page px coordinates on a page to viewport client coordinates at the current zoom and scroll; returns `null` for an invalid page index. |
| `clientToPage(clientX: number, clientY: number)` | `{ pageIndex, x, y } \| null` | Converts viewport client coordinates to page index and page px; returns `null` outside any page. |
| `pageElement(pageIndex: number)` | `HTMLElement \| null` | Returns the page container element (`.pv-page`), useful for anchoring popovers or marginalia beside it. |
| `on(type, handler)` | `() => void` | Subscribes to a viewer event and returns an unsubscribe function. |
| `destroy()` | `void` | Unmounts the viewer DOM, releases all canvases, runs layer cleanups, and removes all event listeners. |

## Layers

A `ViewerLayer` lets the host draw custom canvas graphics or mount interactive DOM elements over every page in the active render window.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | Unique layer identifier; adding a layer with an existing ID replaces the previous one. |
| `paint` | `(ctx: CanvasRenderingContext2D, info: LayerPageInfo) => void` (optional) | Draws onto the page's overlay canvas in page px, above the selection and annotations. The canvas context is automatically saved before and restored after each call. |
| `mount` | `(element: HTMLElement, info: LayerPageInfo) => void \| (() => void)` (optional) | Populates a DOM overlay container positioned over the page. If it returns a cleanup function, that function runs when the page leaves the render window or the layer is removed. |
| `update` | `(element: HTMLElement, info: LayerPageInfo) => void` (optional) | Enables in-place updates so the layer mounts only once per page: page edits, new annotations or Markdown, `refreshLayers`, and zoom changes call `update` with the same container element. |
| `space` | `'page' \| 'screen'` (optional) | `'page'` (default): 1 CSS px inside the mount equals 1 page px, scaling automatically with zoom. `'screen'`: the mount matches the unscaled rendered box of the page on screen. |
| `passPointer` | `boolean` (optional) | `false` (default): pointer interactions over mounted layer elements belong solely to the layer and are ignored by the viewer. `true` forwards them to the viewer as well. |

Lifecycle callbacks by trigger:

| Trigger | Layer with `update` | Layer without `update` |
| --- | --- | --- |
| Page enters the render window | `mount` | `mount` |
| Page leaves the window, or layer is removed | cleanup | cleanup |
| `setDocument` changes the page | `update` | cleanup, then `mount` in a fresh element |
| `setDocument` keeps the page | no-op (or `update` if marks shifted) | no-op |
| `setAnnotations`, `setMarkdown`, `refreshLayers` | `update` | cleanup, then `mount` |
| Zoom changes | `update` | no-op |
| Another layer is added or removed | no-op | no-op |

`paint` runs whenever the page's overlay canvas redraws: on initial page render, when selection or annotations on that page change, and on `refreshLayers()`.

Each mounted layer container carries `data-layer="<id>"`, the `.pv-host` class (plus `.pv-screen` when `space: 'screen'`), and a live `--pv-zoom` custom property. It sits inside `.pv-page` above the annotation buttons and allows overflow past the page edges. The container itself has `pointer-events: none`; its direct children receive `pointer-events: auto` via a zero-specificity rule so your own `pointer-events: none` overrides still win.

### `LayerPageInfo`

| Field | Type | Meaning |
| --- | --- | --- |
| `pageIndex` | `number` | Zero-based page index. |
| `page` | `VDTPage` | Laid-out page object, with `width` and `height` in page px. |
| `document` | `VDTDocument` | Currently displayed document. |
| `zoom` | `number` | Current zoom factor in CSS px per page px. |
| `inset` | `number` | Sheet margin (in page px) cropped from each side when `trim` is active, or `0` otherwise. Sheet point `(x, y)` maps to `((x − inset) × zoom, (y − inset) × zoom)` relative to the page box origin. |
| `revision` | `number` | Increments whenever a new layout changes this page, and stays constant while the page is reused. Ideal as a cache key for expensive layer renders. |

## Labels

`ViewerLabels` defines every accessible name and live-region announcement used by the viewer. Placeholders in `{name}` syntax are interpolated automatically; unused placeholders are ignored.

| Key | Slots | `DEFAULT_LABELS` | Used for |
| --- | --- | --- | --- |
| `viewer` |  | Document pages | Accessible name of the viewer root when `landmark` is enabled. |
| `page` | `{n}`, `{count}`, `{label}` | Page {n} of {count} | Accessible name of each page: its 1-based position, total page count, and printed folio (`page.pageLabel`, such as "iv" or "12"). Also accepts a function `(page, index, count) => string`. |
| `selection` | `{count}`, `{text}` | {count} characters selected | Screen-reader announcement when text is selected; `{count}` is the UTF-16 length of the range. |
| `selectionCleared` |  | Selection cleared | Screen-reader announcement when the selection is cleared. |
| `annotation` | `{kind}`, `{text}` | {kind}: {text} | Accessible label for an annotation's focusable button. `{text}` resolves to the mark's `label`, falling back to its `text`, then the covered Markdown. |
| `caretLine` | `{text}` | {text} | Announcement when the caret moves onto a different line, reading the visible line text. |
| `input` |  | Page text | Accessible name of the editing input surface when `editable` is enabled. |
| `kinds.highlight` |  | Highlight | Display name substituted into `{kind}` for highlights. |
| `kinds.underline` |  | Underline | Display name for underlines. |
| `kinds.strike` |  | Deletion | Display name for strike-through deletions. |
| `kinds.replace` |  | Replacement | Display name for replacements. |
| `kinds.insert` |  | Insertion | Display name for insertions. |
| `kinds.note` |  | Note | Display name for notes. |
| `kinds.box` |  | Box | Display name for box annotations. |

`DEFAULT_LABELS` is exported so you can inspect or build localized label maps from it. If a custom `labels.page` callback throws, the viewer emits an `error` event and retains the page's previous label.

## Styles

By default (`injectStyles: true`), the viewer injects its stylesheet once per document. You can also import `postext-viewer/styles.css` directly or read the raw CSS string from `viewerStyles`. Override any custom property on `.postext-viewer` or an ancestor element:

| Custom property | Default | Controls |
| --- | --- | --- |
| `--pv-background` | `#e8e6e1` | Canvas backdrop surrounding the pages. |
| `--pv-page-background` | `#fff` | Paper surface behind each page and behind inline IME composition previews. |
| `--pv-page-shadow` | `0 1px 3px rgb(0 0 0/.18),0 4px 14px rgb(0 0 0/.1)` | Drop shadow around each page. |
| `--pv-selection` | `rgb(47 111 214/.3)` | Selection highlight fill (sampled when the overlay canvas paints). |
| `--pv-caret` | `#111` | Caret color and IME composition underline. |
| `--pv-caret-width` | `2px` | Caret stroke width. |
| `--pv-focus` | `#2f6fd6` | Focus ring for the viewer root and annotation buttons. |
| `--pv-zoom` | managed by viewer | Read-only custom property on every mounted layer holding the current zoom factor. |

DOM structure, classes, and data attributes:

| Selector | Role |
| --- | --- |
| `.postext-viewer` | Root element (`viewer.element`), carrying `role="region"` when `landmark` is enabled. Adds `.pv-focused` while focused and `.pv-composing` while an inline composition preview is visible. |
| `.pv-scroll` | Scrollable viewport container (`scrollElement`). |
| `.pv-track` | Inner layout track holding the page containers. |
| `.pv-page` | Individual page container with `role="img"` and `aria-label` from `labels.page`. Carries `data-page` (page index), `data-side` (`left` or `right` in facing spreads), `data-cut` (`holes`, `outline`, or both on die-cut pages without a rectangular backdrop), plus any entries from `pageAttributes`. |
| `.pv-page > canvas` | Page artwork canvas and annotation overlay canvas, both `aria-hidden`. |
| `.pv-overlay` | Page-space DOM overlay containing keyboard-accessible annotation buttons. |
| `.pv-mark` | Focusable `button` representing an annotation, with `data-annotation` set to the annotation ID. |
| `.pv-host`, `.pv-screen` | Host layer mount container inside `.pv-page` carrying `data-layer`; adds `.pv-screen` when `space: 'screen'`. |
| `.pv-caret` | Caret indicator. Toggles `.pv-off` during its 530 ms blink cycle (starting after 500 ms idle; disabled under reduced motion), `.pv-blink` while blinking, and `.pv-caret-range` (hidden) while a range is selected. Hidden whenever the viewer loses focus. |
| `.pv-input` | Hidden input surface anchored near the caret when `editable` is enabled. |
| `.pv-composition` | Inline preview element showing in-progress IME text under `composition: 'commit'`. |
| `.pv-live` | Screen-reader live region announcing selection changes and caret lines. |

## React props

`postext-viewer/react` exports the `PostextViewer` component, whose ref resolves to the underlying `PostextViewer` handle from the main entry. `PostextViewerProps` accepts every option from `ViewerOptions`, plus the following props:

| Prop | Type | Update behavior |
| --- | --- | --- |
| `document` | `VDTDocument` | Passed to `setDocument` alongside the `markdown`, `annotations`, and `selection` from the same render. |
| `markdown` | `string` | Calls `setMarkdown` whenever the value differs from the viewer's current Markdown. |
| `annotations` | `readonly Annotation[]` | Calls `setAnnotations` when the array reference changes. |
| `zoom` | `ViewerZoom` | Calls `setZoom` whenever the value changes. |
| `layers` | `readonly ViewerLayer[]` | Registered on mount; passing a new array removes the previous layers and adds the new ones. |
| `selection` | `TextRange \| CaretInput \| null` | Calls `setSelection` when it differs from the viewer's selection (silently when `controlledSelection` is enabled). |
| `className`, `style` | `string`, `CSSProperties` | Applied to the wrapper `div` (which defaults to `position: relative`). Always give the container an explicit height. |

All live options supported by `setOptions` are forwarded on each render using the same comparison rules—memoize `paintPage` so it does not trigger unnecessary repaints. Mount-only options (`inputSurface`, `injectStyles`, `nonce`) are read only on the first render. Event handler props may safely be inline functions recreated on each render:

| Prop | Event |
| --- | --- |
| `onSelectionChange` | `selectionchange` |
| `onSelect` | `select` |
| `onCaretChange` | `caretchange` |
| `onSelectionRequest` | `selectionrequest` |
| `onPointerDown` | `pointerdown` |
| `onDoubleClick` | `dblclick` |
| `onClick` | `click` |
| `onHover` | `hover` |
| `onAnnotationClick` | `annotationclick` |
| `onPageChange` | `pagechange` |
| `onZoomChange` | `zoomchange` |
| `onScroll` | `scroll` |
| `onRender` | `render` |
| `onDocumentChange` | `documentchange` |
| `onEdit` | `edit` |
| `onError` | `error` |

The viewer instance is created after the first render—so the ref is `null` until mounted—and destroyed automatically on unmount.

## The page editor

```ts
createPageEditor(container: HTMLElement, options: PageEditorOptions): Promise<PageEditor>
```

Exported from `postext-viewer/editor`. The returned promise resolves once fonts are ready and the initial layout is painted. If either step fails, the promise rejects and any worker created by the editor is automatically terminated. See [The page editor](Integration-Page-Editor) for a complete walkthrough.

### `PageEditorOptions`

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `markdown` | `string` | required | Initial Markdown content of the chapter. |
| `config` | `PostextConfig` | required | Document layout configuration. The host is responsible for making referenced font files available. |
| `resources` | `Resource[]` | none | Images and other chapter resources. |
| `fonts` | `PrepareFontsOptions` | none | Options forwarded to `prepareFonts` from `postext` (such as a font file `resolve` callback or extra `faces`). Prepared before the first layout, after `setConfig`, and whenever the user types a character not previously seen. Ignored when using a custom `layout` function. |
| `worker` | `LayoutWorkerHandle` | internal worker | Reuse an existing layout worker from `createLayoutWorker` (`postext/worker`). The editor isolates its builds with its own `tapesKey`. |
| `layout` | `(content: PostextContent, config: PostextConfig) => Promise<VDTDocument> \| VDTDocument` | none | Custom layout function used instead of a worker. Receives content configured for live editing (`editing: true`). |
| `ahead` | `boolean` | `true` | Enables optimistic main-thread relayout via `createLayoutAhead`: keystrokes that keep a paragraph's line breaks stable paint immediately and are then confirmed by the full layout. When `false`, every keystroke waits for the full layout. |
| `viewer` | `Omit<ViewerOptions, 'document' \| 'markdown' \| 'editable' \| 'controlledSelection'>` | none | Additional options forwarded to the underlying viewer. |
| `syntax` | `'text' \| 'markdown'` | `'text'` | Controls whether typed and pasted text is escaped as literal prose or inserted as raw Markdown (forwarded to `applyEdit`). |
| `parse` | `Omit<ParseOptions, 'editing'>` | none | Custom Markdown parser options when differing from defaults. |
| `onEdit` | `(event: ViewerEditEvent) => void` | none | Intercepts each edit before it is applied; call `preventDefault()` to cancel it. |
| `historyGroupMs` | `number` | `1000` | Idle threshold in milliseconds for coalescing consecutive typing or deletion edits into a single undo step. |
| `historyLimit` | `number` | `500` | Maximum number of undo steps retained. |

### The `PageEditor` handle

| Member | Type / Returns | What it is or does |
| --- | --- | --- |
| `viewer` | `PostextViewer` | Underlying viewer handle for controlling zoom, layers, scrolling, and viewer events. |
| `markdown` | `string` | Latest Markdown source—may be one or more edits ahead of the currently painted pages while relayout is in flight. |
| `selection` | `ViewerCaret \| null` | Current selection in `markdown`. |
| `canUndo`, `canRedo` | `boolean` | Whether an undo or redo step is available. |
| `setMarkdown(markdown, options?: { selection?: CaretInput \| number \| null; history?: 'reset' \| 'keep' })` | `void` | Replaces the document text. Clears undo history by default; pass `history: 'keep'` to push the replacement as an undoable step. |
| `setConfig(config, resources?)` | `void` | Re-typesets the current text with a new configuration or updated resources. |
| `apply(edit)` | `boolean` | Applies a programmatic edit as if the user triggered it (for example, a toolbar bold button: `{ inputType: 'formatBold' }`). Defaults to the current selection when `range` is omitted. Returns `false` if nothing changed. |
| `undo()`, `redo()` | `boolean` | Steps backward or forward in history; returns `false` when the stack is empty. |
| `settled()` | `Promise<void>` | Resolves once layout catches up and the rendered pages reflect the current `markdown`. |
| `on(type, handler)` | `() => void` | Subscribes to a `PageEditorEvents` event and returns an unsubscribe function. |
| `destroy()` | `void` | Destroys the viewer and terminates the layout worker if the editor created it. |

### `PageEditorEvents` and `PageEditorChange`

| Event | When it fires | Payload |
| --- | --- | --- |
| `change` | Immediately when text changes (edit, undo, redo, or `setMarkdown`), before relayout finishes. | `PageEditorChange` |
| `layout` | Whenever a layout pass catches up with the latest text. Perform host DOM updates synchronized with page geometry here rather than in `change`. | `{ document: VDTDocument; markdown: string }` |
| `error` | When a layout pass fails; the updated text is preserved and the next edit retries layout. | `{ error: unknown }` |

| `PageEditorChange` field | Type | Meaning |
| --- | --- | --- |
| `markdown` | `string` | Updated Markdown text after the change. |
| `selection` | `ViewerCaret \| null` | Updated selection after the change. |
| `inputType` | `string` | Triggering action: an Input Events type, `historyUndo`, `historyRedo`, or `set` for `setMarkdown`. |
| `map` | `OffsetMap` | Position map translating pre-edit offsets to post-edit offsets, ready for `mapOffset` from `postext/annotate` to keep annotations, anchors, and remote carets aligned. |

### The `<PageEditor>` component

`postext-viewer/editor/react` exports the `PageEditor` component, whose ref resolves to the `PageEditor` handle (`null` until the initial layout completes). `PageEditorProps` accepts every option from `PageEditorOptions`, plus:

| Prop | Type | Meaning |
| --- | --- | --- |
| `className`, `style` | `string`, `CSSProperties` | Applied to the wrapper `div` (which has `position: relative`). |
| `onChange` | `(change: PageEditorChange) => void` | Handler for the `change` event. |
| `onLayout` | `(event: { document, markdown }) => void` | Handler for the `layout` event. |
| `onError` | `(event: { error: unknown }) => void` | Handler for the `error` event as well as initialization failures. |
| `onReady` | `(editor: PageEditor) => void` | Called once the editor is initialized and the first pages are laid out. |

Passing a `markdown` prop that differs from the editor's current text calls `setMarkdown` and resets undo history—keep your controlled state synchronized inside `onChange` to avoid unintended resets. Changing `config` or `resources` calls `setConfig`. All other options are read only once at mount.

## postext-viewer/markdown

```ts
applyEdit(markdown: string, edit: MarkdownEdit, options?: ApplyEditOptions): AppliedEdit | null
escapeText(text: string): string
escapeLine(text: string): string
```

`applyEdit` applies a word-processor-style editing intent directly to chapter Markdown. It is a pure function with no browser dependencies and returns `null` when an edit is a no-op (such as Backspace at offset 0, or non-mutating input types like `historyUndo`). `escapeText` escapes inline Markdown syntax so arbitrary text reads literally within a line; `escapeLine` additionally escapes block-opening markers so a line stands safely as its own paragraph. See [Editing on the page](Integration-Editing-on-the-Page#edits-into-markdown-applyedit) for worked examples.

| Input type | What `applyEdit` does |
| --- | --- |
| `insertText`, `insertReplacementText`, `insertFromPaste`, `insertFromDrop`, `insertFromYank`, `insertCompositionText`, `insertFromComposition` | Replaces `range` with the supplied text, escaping characters that would otherwise parse as Markdown syntax (unless `syntax: 'markdown'`). Each line break in pasted text behaves like pressing Enter. |
| `insertParagraph` | Splits a paragraph in two; opens the next item in a list (or exits the list on an empty item); splits a heading while keeping only text before the caret in the heading; exits a callout box from a trailing empty paragraph. Inside a verse block, adds a new verse line—a second Enter on an empty trailing line starts a new stanza, and a third exits the poem. |
| `insertLineBreak` | Inserts a soft/hard line break without leaving the current block. |
| `deleteContentBackward`, `deleteContentForward`, `deleteWordBackward`, `deleteWordForward`, `deleteSoftLineBackward`, `deleteSoftLineForward`, `deleteHardLineBackward`, `deleteHardLineForward`, `deleteContent`, `deleteByCut`, `deleteByDrag` | Deletes `range`, keeps inline formatting markers properly balanced, and merges the remaining trailing block into the opening block. When `range` is collapsed, deletes the semantic unit named by `inputType`. Pressing Backspace at the start of a list item, heading, or blockquote first unwraps it into a paragraph before merging with the preceding block. |
| `formatBold`, `formatItalic` | Applies bold or italic formatting to `range`, or removes it if the entire range is already formatted that way. |

| Type and field | Type | Meaning |
| --- | --- | --- |
| `MarkdownEdit.inputType` | `string` | Input Events action name from the table above. |
| `MarkdownEdit.range` | `TextRange` | Markdown span replaced by the edit. |
| `MarkdownEdit.text` | `string` (optional) | Inserted, composed, or pasted text. |
| `MarkdownEdit.dataTransfer` | `Pick<DataTransfer, 'getData'> \| null` (optional) | Fallback source read for `text/plain` when `text` is omitted. |
| `ApplyEditOptions.syntax` | `'text' \| 'markdown'` | `'text'` (default) escapes typed text so it renders literally; `'markdown'` inserts raw Markdown verbatim. |
| `ApplyEditOptions.parse` | `Omit<ParseOptions, 'editing'>` | Parser options matching the host's layout configuration (`fences`, `indentedCode`, `scores`, `plusUnderline`). |
| `AppliedEdit.markdown` | `string` | Resulting Markdown after the edit. |
| `AppliedEdit.selection` | `{ anchor: number; focus: number; affinity: CaretAffinity }` | Post-edit caret state, ready to pass to `setDocument`'s `caret` option. |
| `AppliedEdit.edits` | `TextEdit[]` | Ordered list of low-level string replacements applied to the original Markdown. |
| `AppliedEdit.map` | `OffsetMap` | Offset mapping from pre-edit to post-edit Markdown, compatible with `mapOffset`. |

## History

```ts
createHistory(options?: { groupMs?: number; limit?: number }): History
groupOf(inputType: string): string | null
```

`postext-viewer/editor` also exports the standalone undo/redo engine used by `createPageEditor`, so custom hosts applying edits manually can get identical coalescing behavior. It is completely pure: you supply timestamps explicitly on each push.

```js
import { applyEdit } from 'postext-viewer/markdown';
import { createHistory } from 'postext-viewer/editor';

const history = createHistory({ groupMs: 1000, limit: 500 });

viewer.on('edit', (e) => {
  if (e.inputType === 'historyUndo' || e.inputType === 'historyRedo') {
    const state = e.inputType === 'historyUndo' ? history.undo() : history.redo();
    if (state) show(state.markdown, state.selection); // trigger your own relayout
    return;
  }
  const done = applyEdit(markdown, e);
  if (!done) return;
  history.push({ markdown, selection: viewer.caret }, { markdown: done.markdown, selection: done.selection }, e.inputType, performance.now());
  show(done.markdown, done.selection);
});
viewer.on('caretchange', ({ source }) => { if (source !== 'api') history.seal(); });
```

| Member | Type / Returns | What it does |
| --- | --- | --- |
| `push(before, after, inputType, now)` | `void` | Records a transition between two `HistoryState` snapshots, where `now` is a timestamp in milliseconds. |
| `undo()` | `HistoryState \| null` | Returns the previous snapshot to restore, or `null` if nothing can be undone. |
| `redo()` | `HistoryState \| null` | Returns the next undone snapshot to restore, or `null` if the redo stack is empty. |
| `canUndo`, `canRedo` | `boolean` | Whether an undo or redo step is available. |
| `seal()` | `void` | Closes the current coalescing group so the next edit starts a fresh undo step (for example, after caret movement or an external text update). |
| `clear()` | `void` | Empties both undo and redo stacks. |

`HistoryState` is `{ markdown: string; selection: ViewerCaret | null }`.

`groupOf` maps each `inputType` to its coalescing group: `insertText` maps to `'type'`, `insertCompositionText` and `insertFromComposition` map to `'compose'`, `deleteContentBackward` maps to `'back'`, `deleteContentForward` maps to `'forward'`, and all other input types return `null` (always starting their own step).

A new edit merges into the top undo step when all four conditions hold:
- It shares the same group as the previous edit.
- Its `before` text and caret match the previous step's `after` state.
- Nothing has been undone since that step.
- Elapsed time since the previous edit is at most `groupMs` (default `1000` ms).

IME compositions coalesce regardless of duration until `insertFromComposition` closes the step; a composition that ends back on its starting text leaves no history entry. Calling `undo()` seals the step it stepped back from. Once the stack exceeds `limit` (default `500`, minimum `1`), the oldest entries are dropped.

## Types

Every exported type grouped by entry point (**main** refers to `postext-viewer`). Types re-exported or referenced from `postext` (`TextRange`, `TextRect`, `CaretLine`, `CaretAffinity`, `VDTDocument`, `VDTPage`, `RenderPageOptions`, `TextGeometryOptions`, `LayoutAheadPaint`, `PostextConfig`, `PostextContent`, `Resource`, `ParseOptions`, `PrepareFontsOptions`) and `postext/annotate` (`Annotation`, `AnnotationKind`, `AnnotationLayoutOptions`, `OffsetMap`, `TextEdit`) are documented in [Text on the page](Integration-Text-on-the-Page), [Anchors and edits](Integration-Anchors-and-Edits), and [Annotation marks](Integration-Annotation-Marks); `LayoutWorkerHandle` comes from `postext/worker`.

| Type | Entry | Description |
| --- | --- | --- |
| `PostextViewer` | main | Viewer controller handle. |
| `ViewerOptions`, `ViewerLiveOptions`, `ViewerEditOptions` | main | Options for `createViewer`, `setOptions`, and editing configuration. |
| `ViewerEditing` | main | Editing slice of the viewer handle (`editable` and `setPendingSelection`). |
| `ViewerZoom` | main | `number \| 'fit-width' \| 'fit-page'`. |
| `ViewerLayer`, `LayerPageInfo` | main | Host overlay layer definition and per-page metadata. |
| `ViewerLabels` | main | Complete accessible label map with all keys required. |
| `ViewerEvents`, `ViewerEditEvents` | main | Event-name to payload maps. |
| `ViewerPointerEvent`, `ViewerPressEvent`, `ViewerDoubleClickEvent` | main | Pointer interaction event payloads. |
| `ViewerCancelable` | main | Mixin providing `preventDefault()` and `defaultPrevented`. |
| `ViewerSelectionEvent`, `ViewerSelectionRequest` | main | Selection event and selection-request payloads. |
| `ViewerSource` | main | `'pointer' \| 'keyboard' \| 'api'`. |
| `ViewerCaret` | main | `{ anchor: number; focus: number; affinity: CaretAffinity }`. |
| `CaretInput` | main | `{ anchor?: number; focus: number; affinity?: CaretAffinity }` (defaults `anchor` to `focus` and `affinity` to `'downstream'`). |
| `ViewerCaretEvent` | main | Payload for `caretchange`. |
| `ViewerDocumentEvent`, `SetDocumentOptions` | main | Document swap options and post-swap summary event. |
| `RevealOptions` | main | Scroll alignment options for reveal methods. |
| `ViewerScrollPosition`, `ViewerScrollEvent` | main | Zoom-independent scroll position and scroll event payload. |
| `ViewerZoomSource` | main | `'keyboard' \| 'wheel' \| 'api' \| 'resize'`. |
| `ViewerErrorEvent` | main | Payload for `error`. |
| `ViewerEditEvent` | main | Payload for `edit`. |
| `PostextViewerProps` | `/react` | Props for the React `PostextViewer` component. |
| `PageEditor`, `PageEditorOptions`, `PageEditorChange`, `PageEditorEvents` | `/editor` | Page editor handle, options, change snapshot, and event map. |
| `History`, `HistoryState` | `/editor` | Undo/redo controller and state snapshot. |
| `PageEditorProps` | `/editor/react` | Props for the React `PageEditor` component. |
| `MarkdownEdit`, `ApplyEditOptions`, `AppliedEdit` | `/markdown` | Input, options, and result types for `applyEdit`. |
