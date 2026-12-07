# Integration: viewer reference

> The complete reference of postext-viewer 0.10.0: every option of createViewer with its type, default and whether setOptions changes it, every event and its payload, every method and property, ViewerLayer and LayerPageInfo, labels with DEFAULT_LABELS, CSS custom properties and classes, React props, the page editor, postext-viewer/markdown, createHistory and the exported types

*Generated from [`docs/integration-viewer-reference-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-viewer-reference-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-viewer-reference), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It is a complete list of what the page viewer offers to a program that uses it. Each setting, each message the viewer sends and each command it takes is listed with what it does. The guide on the page before explains how the parts work together.

**Every public name of `postext-viewer` 0.10.0, released with `postext` 1.112.0: what it takes, what it answers, its default, and when it applies.**

The [page viewer guide](Integration-Page-Viewer) explains how the parts
work together. Offsets and ranges on this page are UTF-16 offsets in the
Markdown file the document was laid out from, front matter counted, as
[Text on the page](Integration-Text-on-the-Page) counts them. Page px are
the sheet's pixels, as `rangeRects` gives them; CSS px are the host page's.

The package has five entries and a stylesheet:

| Entry | Exports |
| --- | --- |
| `postext-viewer` | `createViewer`, `DEFAULT_LABELS`, `viewerStyles`, and the types of the viewer |
| `postext-viewer/react` | `PostextViewer` (component), `PostextViewerProps` |
| `postext-viewer/editor` | `createPageEditor`, `createHistory`, `groupOf`, and the types of the page editor and its history |
| `postext-viewer/editor/react` | `PageEditor` (component), `PageEditorProps` |
| `postext-viewer/markdown` | `applyEdit`, `escapeText`, `escapeLine`, `MarkdownEdit`, `ApplyEditOptions`, `AppliedEdit` |
| `postext-viewer/styles.css` | The stylesheet, for a host that sets `injectStyles: false` |

`postext-viewer/editor` starts a layout worker (`postext/worker`); the other
entries do not. `postext-viewer/markdown` needs no browser.

## Options

```ts
createViewer(container: HTMLElement, options: ViewerOptions): PostextViewer
```

The "Live" column says how an option changes after the viewer is made:
"yes" for an option `setOptions` takes, the method that changes it, or
"no" for an option read once. `setOptions` compares `render`, `labels`,
`geometry` and `marks` by content, and the others by identity; an option
given with the value it has does nothing.

| Option | Type | Default | Live | What it does |
| --- | --- | --- | --- | --- |
| `document` | `VDTDocument` | required | `setDocument` | The laid-out document: `buildDocument`, or a worker's result. |
| `markdown` | `string` | none | `setMarkdown`, `setDocument` | The Markdown the document was laid out from. Needed for a word on double click, the `text` of the events, copying, the caret and editing. |
| `annotations` | `readonly Annotation[]` | `[]` | `setAnnotations`, `setDocument` | Marks from `postext/annotate`, painted in the order given. |
| `zoom` | `ViewerZoom` | `'fit-width'` | `setZoom` | CSS px per page px, or `'fit-width'` (the widest page, less `gap` on each side) or `'fit-page'` (the whole of the tallest page as well). A fitted zoom follows the viewer's size. |
| `minZoom` | `number` | `0.1` | yes | The lowest zoom; fitted zooms are held to it as well. |
| `maxZoom` | `number` | `8` | yes | The highest zoom. |
| `gap` | `number` | `16` | yes | CSS px between the pages and round them. |
| `trim` | `boolean` | `false` | yes | Show each page trimmed, without bleed, slug and crop marks. Coordinates stay the sheet's. A change paints every page again. |
| `spread` | `'none' \| 'facing'` | `'none'` | yes | A column of pages, or the book's openings: facing pages side by side, the first page on its side as the book is bound (`document.binding`) and where the document starts (`document.pageIndexOffset`). |
| `selectable` | `boolean` | `true` | yes | Whether a drag selects text. False also turns off `caret` and `editable`. Takes effect at the next press or key. |
| `caret` | `boolean` | `false` | yes | A caret on the page, placed by a click and moved by the keys as in the platform's text fields; a triple click takes a paragraph. Needs `markdown`. |
| `controlledSelection` | `boolean` | `false` | yes | The host holds the selection: the viewer never changes it itself, and each gesture arrives as `selectionrequest` for the host to answer with `setSelection`. |
| `editable` | `boolean` | `false` | yes | The pages take text: a caret is drawn, an input surface takes the keys, and what the person does is told as `edit` events. No text changes until the host gives the next document. |
| `composition` | `'steps' \| 'commit'` | `'steps'` | yes | What the host hears of an IME, a dead key or the accent menu. `'steps'`: each state is an `edit` with `composing: true`, and the end one more with `composing: false`. `'commit'`: only the end, as one edit; the viewer draws the composed text at the caret meanwhile. |
| `inputSurface` | `'auto' \| 'element'` | `'auto'` | no (read when `editable` turns on) | What takes the text: an `EditContext` where the browser has one (Chrome and Edge from 121), else an editable element out of sight. `'element'` always uses the element. |
| `clickDistance` | `number` | `4` | yes | How far, in CSS px, a press may be released from where it was made and still be a `click`. |
| `overscan` | `number` | `2` | yes | Pages painted beyond those in view, on each side. Pages further away hold no canvas. |
| `render` | `Omit<RenderPageOptions, 'scale' \| 'trim'>` | none | yes | Passed to `renderPageToCanvas` (`singleInk`, `printPreview`, `finishes`, `pageNegative`…). A change paints the pages again. |
| `geometry` | `Pick<TextGeometryOptions, 'ownChapter'>` | none | yes | `{ ownChapter }`: the position in the book of the chapter this document lays out, so that text another chapter carries onto its pages is told apart from its own. A change lays the marks and the selection out again. |
| `marks` | `Omit<AnnotationLayoutOptions, 'ownChapter' \| 'pages'>` | none | yes | Passed to `layoutAnnotations`: `fontFamily`, `measure`, `noteSide`, `highlightOpacity`, `paper`. |
| `layers` | `readonly ViewerLayer[]` | `[]` | `addLayer`, `removeLayer` | Host layers, bottom to top (see [Layers](#layers)). |
| `labels` | `Partial<Omit<ViewerLabels, 'kinds'>> & { kinds?: Partial<Record<AnnotationKind, string>> }` | `DEFAULT_LABELS` | yes | What the viewer names and announces. Merged over the defaults, `kinds` too (see [Labels](#labels)). |
| `copyText` | `(range: TextRange, markdown: string) => string` | the Markdown of the selection | yes | What a copy puts on the clipboard as `text/plain`. With `editable` the default is the text as it reads, and the Markdown goes as `text/markdown` as well. |
| `paintPage` | `(page: VDTPage, doc: VDTDocument, canvas: HTMLCanvasElement, options: RenderPageOptions) => void` | `renderPageToCanvas` | yes | The host's own painter for a page. A new function paints the pages again. |
| `pageAttributes` | `(page: VDTPage, index: number) => Record<string, string \| number \| boolean \| null \| undefined> \| null \| undefined` | none | yes | Attributes for a page's element, asked again at each new document; only what differs is written. `class` adds class names. `null`, `undefined` and `false` leave an attribute out, `true` sets it empty. The viewer's own (`data-page`, `data-cut`, `data-side`, `role`, `aria-label`, `style`) are ignored. |
| `landmark` | `boolean` | `true` | yes | The viewer's element is a `region` named by `labels.viewer`. False leaves it without a role and a name. |
| `focusable` | `boolean` | `true` | yes | The viewer is a stop of the Tab key. False leaves it out of the tab order; a press still gives it the focus, and the marks stay stops. |
| `zoomKeys` | `boolean` | `true` | yes | Ctrl or Cmd with + or = zooms in by 1.25, with − out by 0.8, while the viewer has the focus. |
| `zoomWheel` | `boolean` | `false` | yes | Ctrl or Cmd with the wheel, or a pinch on a trackpad, zooms about the pointer. |
| `injectStyles` | `boolean` | `true` | no | Add the stylesheet to the document as a `<style id="postext-viewer-style">`, once per document. False for a host that loads `postext-viewer/styles.css` or `viewerStyles` itself. |
| `nonce` | `string` | none | no | The `nonce` of that `<style>` element, for a Content Security Policy that asks for one. |

`ViewerLiveOptions` is the type `setOptions` takes: a partial of the
options marked "yes".

A change through `setOptions` does again only what it needs: `trim`,
`gap`, `minZoom`, `maxZoom` and `spread` lay the pages out again and keep
the place at the top of the view; `labels`, `pageAttributes`, `landmark`
and `focusable` name and dress the elements again; `overscan` applies at
the next frame; `controlledSelection`, `clickDistance`, `copyText`,
`composition`, `zoomKeys` and `zoomWheel` from the next gesture.

### `SetDocumentOptions`

The second argument of `setDocument(document, options)`. Everything is
applied in one pass and painted once.

| Field | Type | Absent | What it does |
| --- | --- | --- | --- |
| `markdown` | `string` | the Markdown stands | The Markdown the document was laid out from. |
| `selection` | `TextRange \| CaretInput \| null` | its offsets stand, placed again on the new pages | The selection in the new Markdown; `null` clears it. Fires `selectionchange` when it differs, never `select`. |
| `annotations` | `readonly Annotation[]` | the marks stand, laid out again | The marks. |
| `caret` | `CaretInput \| number \| null` | its offsets stand | The caret in the new Markdown; it sets the selection too. `null` takes it away. Fires `caretchange` when it differs. |
| `reveal` | `'keep' \| 'page' \| 'caret'` | `'keep'` | `'keep'`: the same point of the same page under the same pixel, or the text at the top of the view when pages were added or removed before it (this needs the Markdown before and after). `'page'`: the top of the page most in view. `'caret'`: `'keep'`, then the least scroll that shows the caret's line. |
| `keep` | `'equal' \| 'same' \| 'none'` | `'equal'` | Which pages are kept. `'equal'`: the same object as the page at its index before, or equal to it in content apart from its places in the source. `'same'`: the same objects only. `'none'`: every page is painted again. |
| `paint` | `readonly LayoutAheadPaint[]` | none | The areas that changed, as `createLayoutAhead` of `postext` gives them: the pages named are painted over in those areas, the others stand without a comparison. An area with `from` is copied from the painting before. Not with `keep: 'none'`. |

`setDocument(document, markdown?)` with a string is the call of 0.2. Given
the document the viewer already shows, it paints every page again.

### `RevealOptions`

Taken by `goToPage`, `revealRange`, `revealAnnotation` and `revealOffset`.

| Field | Type | What it does |
| --- | --- | --- |
| `behavior` | `ScrollBehavior` | `'auto'` (the default) or `'smooth'`. |
| `block` | `'nearest' \| 'start' \| 'center'` | Where the place stands down the view: `'nearest'` scrolls the least that shows it, not at all when it is in view; `'start'` at the top; `'center'` in the middle. Absent: a third of the way down, in view or not. `goToPage` ignores it and puts the page at the top. |
| `inline` | `'nearest' \| 'start' \| 'center'` | The same across the view, for pages wider than it. Absent: no scroll across. |

## Events

```ts
viewer.on<K extends keyof ViewerEvents>(type: K, handler: (event: ViewerEvents[K]) => void): () => void
```

`on` answers a function that removes the handler. Handlers run in the order
they were added, synchronously. A cancelable event has `preventDefault()`
and `defaultPrevented` (`ViewerCancelable`): the viewer acts after its
handlers ran, unless one refused.

| Event | When | Payload | Cancelable |
| --- | --- | --- | --- |
| `selectionchange` | The selection changed: during a drag, by a key, by `setSelection`, `setCaret` or `setDocument`. | `ViewerSelectionEvent` | no |
| `select` | A selection was made or cleared: the pointer released, a word double clicked, a key, or the host's `setSelection` and `setCaret` (`source: 'api'`). | `ViewerSelectionEvent` | no |
| `caretchange` | The anchor, the focus or the affinity changed: a press, a key, `setCaret`, `setSelection`, a new document. | `ViewerCaretEvent` | no |
| `selectionrequest` | The person asks for another selection, with the pointer or a key; nothing has changed yet. | `ViewerSelectionRequest` | yes: the selection stays as it is |
| `pointerdown` | A press on a page, of any button, before the viewer acts on it. | `ViewerPressEvent` | yes: no selection starts, no caret is placed, the click that ends it clears nothing |
| `dblclick` | A double click on a page, before the word is selected. With `caret` at the second press, without it at the second release. | `ViewerDoubleClickEvent` | yes: the word is not selected |
| `click` | A press on a page released within `clickDistance` of where it was made. | `ViewerPointerEvent` | no |
| `hover` | The pointer moved onto another page, another block or other marks. | `ViewerPointerEvent` | no |
| `annotationclick` | A mark was pressed: a click on its keyboard stop, or Enter or Space on it. | `{ id: string; annotation: Annotation; pageIndex: number; originalEvent: Event }` | no |
| `pagechange` | The page most in view changed; once on the first frame. | `{ pageIndex: number }` | no |
| `zoomchange` | The zoom changed; once on the first frame. | `{ zoom: number; source: ViewerZoomSource }` | no |
| `scroll` | The view was scrolled, by anything. | `ViewerScrollEvent` | no |
| `render` | A page was painted (not when its painting threw). | `{ pageIndex: number }` | no |
| `documentchange` | A new document was set; fired after the pages in view were painted. | `ViewerDocumentEvent` | no |
| `edit` | The person typed, deleted, pasted, cut, composed, or asked for a format or for undo or redo (`editable`). | `ViewerEditEvent` | yes: the host refused it; a cut leaves the clipboard alone and a composition ends |
| `error` | A page's painting threw (the page is left blank), or something of a layer's threw on a page. The other pages and layers go on. | `ViewerErrorEvent` | no |

### `ViewerSelectionEvent`

| Field | Type | Meaning |
| --- | --- | --- |
| `range` | `TextRange \| null` | The selection in order; `null` when nothing is selected. |
| `text` | `string` | The Markdown in the range; empty without `markdown`. |
| `rects` | `TextRect[]` | The range's pieces on the pages, as `rangeRects` gives them. |
| `anchor`, `focus` | `number \| null` | Where the selection started and the end that moves. The same offset when nothing is selected and the viewer holds a place; `null` when it holds none. |
| `source` | `ViewerSource` | `'pointer'`, `'keyboard'` or `'api'` (the host's calls). |
| `pageIndex` | `number` (optional) | The page under the pointer, for a change the pointer made over a page. |

### `ViewerSelectionRequest`

Cancelable. In the default mode `preventDefault()` refuses the request; with
`controlledSelection` nothing changes either way, and the host answers with
`setSelection({ anchor, focus, affinity })`.

| Field | Type | Meaning |
| --- | --- | --- |
| `anchor`, `focus` | `number \| null` | The selection asked for; `null` to hold no place at all (a click off the text in a viewer without a caret). |
| `affinity` | `CaretAffinity` | The side of the focus the caret stays with where a line wraps. |
| `range` | `TextRange \| null` | The two in order; `null` when they are the same place. |
| `text` | `string` | The Markdown in the range. |
| `source` | `'pointer' \| 'keyboard'` | What asked. |
| `final` | `boolean` | The gesture ended (pointer released, word double clicked, key pressed); false while a drag goes on. |
| `pageIndex` | `number` (optional) | The page under the pointer. |
| `originalEvent` | `Event` (optional) | The browser's event. |

### `ViewerCaretEvent`

| Field | Type | Meaning |
| --- | --- | --- |
| `caret` | `ViewerCaret \| null` | `{ anchor, focus, affinity }`; `null` when the viewer holds no place. |
| `source` | `ViewerSource` | What moved it. |
| `rect` | `CaretLine \| null` | Where the caret is drawn (`caretRect` at its focus), in page px; `null` when it is on no page. |

### `ViewerPointerEvent`

The payload of `click` and `hover`, and the base of `pointerdown` and `dblclick`.

| Field | Type | Meaning |
| --- | --- | --- |
| `pageIndex` | `number` | The page. |
| `x`, `y` | `number` | The point, in page px. |
| `offset` | `number` (optional) | The Markdown offset nearest the point, when there is text there. |
| `chapter` | `number` (optional) | The chapter the offset counts in, on a page that carries text of another chapter. |
| `blockId` | `string` (optional) | The block under the point. |
| `annotations` | `string[]` | Ids of the marks under the point, the top one first. |
| `nearestOffset` | `number` (optional, read-only) | The place in text nearest the point on its page, for a point off the text too (a margin, a gap, a picture): where a caret put there would stand (`caretNear`). Worked out when it is read. |
| `nearestAffinity` | `CaretAffinity` (optional, read-only) | The side of `nearestOffset` the point is on, where a line wraps. |
| `originalEvent` | `MouseEvent \| PointerEvent` | The browser's event. |

`ViewerPressEvent` (`pointerdown`) adds `clicks: number`: 1 for a press, 2
for the second of a double click, 3 for the third of a triple click, each
within half a second and 5 CSS px of the last. `ViewerDoubleClickEvent`
(`dblclick`) adds `range: TextRange | null`, the word there when the viewer
has the Markdown. Both are cancelable.

### `ViewerDocumentEvent`

| Field | Type | Meaning |
| --- | --- | --- |
| `document` | `VDTDocument` | The document now shown. |
| `kept` | `number[]` | Pages whose box, painting, marks and mounts stand. |
| `repainted` | `number[]` | Pages whose content changed. Those in view were painted within the call, the others near the view in the next frames, each with a `render`; the rest when they come near. |
| `added` | `number[]` | Pages past the count of the document before. |
| `removed` | `number[]` | Page indexes of the document before that this one does not reach. |

### `ViewerScrollEvent`, `ViewerErrorEvent` and `ViewerZoomSource`

| Field | Type | Meaning |
| --- | --- | --- |
| `scrollTop`, `scrollLeft` | `number` | The scroll of `scrollElement`, CSS px. |
| `position` | `ViewerScrollPosition` | `{ pageIndex, fraction }`: the page at the top of the view and how far down it, as a fraction of its height (below 0 in the gap above it). The same at any zoom. |
| `set` | `boolean` | True when this scroll answers `scrollPosition` being set: a host that keeps two views together passes on the others only. |
| `pageIndex` (error) | `number` | The page. |
| `error` (error) | `unknown` | What was thrown. |
| `layer` (error) | `string` (optional) | The layer whose `paint`, `mount`, `update` or clean-up threw; absent for the page's own painting, `pageAttributes` or a `labels.page` function. |

`ViewerZoomSource` is `'keyboard'` (the zoom keys), `'wheel'`
(`zoomWheel`), `'api'` (`setZoom`, `setOptions`, a new document under a
fitted zoom, the first frame) or `'resize'` (the viewer's box changed size
under a fitted zoom).

### `ViewerEditEvent`

Cancelable. It has the shape `applyEdit` takes. [Editing on the
page](Integration-Editing-on-the-Page#the-input-surface-and-the-edit-event)
explains each input.

| Field | Type | Meaning |
| --- | --- | --- |
| `inputType` | `string` | The Input Events name: those [`applyEdit`](#postext-viewermarkdown) writes, `historyUndo`, `historyRedo`, and whatever else the browser sends. |
| `range` | `TextRange` | The Markdown the edit replaces: the selection, the unit a delete takes from the caret, or what a composition has put so far. While the host is ahead (`pending`) a delete's range is the caret alone. |
| `text` | `string` (optional) | The text typed or composed; absent for a paste or a drop. |
| `dataTransfer` | `DataTransfer \| null` (optional) | The clipboard's or the drag's data. Read it inside the handler: the browser empties it afterwards. |
| `composing` | `boolean` | A state of a composition, to be replaced by the next. |
| `selection` | `ViewerCaret` | The selection the range was worked out from: the viewer's, or the host's own while it is ahead. |
| `pending` | `boolean` | The host's text is ahead of the pages (`setPendingSelection`). |
| `originalEvent` | `Event` (optional) | The browser's event. |

## Methods and properties

`createViewer` answers a `PostextViewer`.

| Property | Type | Meaning |
| --- | --- | --- |
| `element` | `HTMLElement` | The viewer's element (`.postext-viewer`) inside the container. |
| `document` | `VDTDocument` | The document shown. |
| `markdown` | `string \| undefined` | The Markdown held. |
| `annotations` | `readonly Annotation[]` | The marks held. |
| `zoom` | `number` | CSS px per page px, a fitted zoom resolved. |
| `pageIndex` | `number` | The page most in view; of two facing pages, the first. |
| `spread` | `'none' \| 'facing'` | How the pages stand. |
| `selection` | `TextRange \| null` | The selection in order; `caret` gives its direction. |
| `caret` | `ViewerCaret \| null` | The anchor, the focus and the affinity; `null` until a press, a key or the host places one. |
| `editable` | `boolean` | Whether the pages take text now. |
| `scrollElement` | `HTMLElement` | The element that scrolls. |
| `scrollPosition` | `ViewerScrollPosition` (read and write) | How far the view is scrolled, as a page and a fraction of it. Set it to scroll at once; nothing happens when the view is already there. Read from one viewer and set on another of the same document, at any zoom, both show the same place. |

| Method | Answers | What it does |
| --- | --- | --- |
| `setDocument(document, options?: SetDocumentOptions)` | `void` | Show a new layout, keeping the pages that did not change; see [`SetDocumentOptions`](#setdocumentoptions). |
| `setDocument(document, markdown?: string)` | `void` | The call of 0.2; the same document paints every page again. |
| `setMarkdown(markdown: string \| undefined)` | `void` | Change the Markdown without a new layout. |
| `setAnnotations(annotations: readonly Annotation[])` | `void` | Replace every mark. The marks and mounts of the pages near the view are made again. |
| `setZoom(zoom: ViewerZoom)` | `void` | Zoom, keeping the place at the top of the view. Held to `minZoom` and `maxZoom`. |
| `goToPage(pageIndex: number, options?: RevealOptions)` | `void` | Scroll a page to the top, `gap` above it. An index out of range goes to the first or the last page. |
| `revealRange(range: TextRange, options?: RevealOptions)` | `boolean` | Scroll the range's first line into view; false when it is on no page. |
| `revealAnnotation(id: string, options?: RevealOptions)` | `boolean` | Scroll a mark into view; false when it is on no page. |
| `revealOffset(offset: number, options?: RevealOptions & { affinity?: CaretAffinity })` | `boolean` | Scroll the line a caret at `offset` stands on into view (the nearest line for an offset outside the text); false when no page holds text. |
| `setSelection(range: TextRange \| CaretInput \| null, options?: { direction?: 'forward' \| 'backward'; silent?: boolean; reveal?: boolean })` | `void` | Select a range, or an anchor and a focus; `null` clears the selection, the caret staying at its focus. `direction`: which end of a range is the focus (`'forward'` by default). `silent`: no event, nothing announced. `reveal`: scroll the least that shows the focus. The events have `source: 'api'`. |
| `setCaret(caret: CaretInput \| number \| null, options?: { reveal?: boolean; silent?: boolean })` | `void` | Place the caret, or select between an anchor and a focus; `null` takes it away. Scrolls the least that shows it unless `reveal` is false. |
| `setPendingSelection(selection: TextRange \| CaretInput \| null)` | `void` | The host applied an edit and its layout is on its way: until the next `setDocument` (or `null` here), edits are told against this selection and the keys that move the caret wait for the pages. |
| `setOptions(options: ViewerLiveOptions)` | `void` | Change the options marked "yes" under [Options](#options). |
| `repaint(pageIndex?: number)` | `void` | Paint a page of the painting window again, or the whole window: a picture or a font that arrived, a `paintPage` whose result changed. |
| `addLayer(layer: ViewerLayer)` | `() => void` | Add a layer on top, replacing one with the same `id`; answers a function that removes it. |
| `removeLayer(id: string)` | `void` | Remove a layer; the mounts of the others stand. |
| `refreshLayers()` | `void` | The host's data changed: paint the layers again on the pages of the window, and call `update` on their mounts (layers without it are mounted again). |
| `rangeRects(range: TextRange)` | `TextRect[]` | `rangeRects` of `postext` on the document shown, with the viewer's `geometry`. |
| `pageToClient(pageIndex: number, x: number, y: number)` | `{ x, y } \| null` | A point of a page (page px) in viewport px, at the current zoom and scroll; `null` for a page that does not exist. |
| `clientToPage(clientX: number, clientY: number)` | `{ pageIndex, x, y } \| null` | A viewport point on a page, in page px; `null` off the pages. |
| `pageElement(pageIndex: number)` | `HTMLElement \| null` | A page's box (`.pv-page`), for placing things beside it. |
| `on(type, handler)` | `() => void` | Add an event handler; answers its removal. |
| `destroy()` | `void` | Remove the viewer's element, free every canvas, run the layers' clean-ups and drop every handler. |

## Layers

A `ViewerLayer` is the host's own drawing or DOM over each page of the
painting window.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | `string` | The layer's name; a layer added with the id of another replaces it. |
| `paint` | `(ctx: CanvasRenderingContext2D, info: LayerPageInfo) => void` (optional) | Draw on the marks canvas, in page px, above the selection and the marks. The context is saved before and restored after. |
| `mount` | `(element: HTMLElement, info: LayerPageInfo) => void \| (() => void)` (optional) | Build DOM in an element laid over the page. The function it answers runs when the page leaves the painting window, or the layer is removed. |
| `update` | `(element: HTMLElement, info: LayerPageInfo) => void` (optional) | With it the layer is mounted once per page: a changed page, new marks or Markdown, `refreshLayers` and a zoom call it with the same element. |
| `space` | `'page' \| 'screen'` (optional) | `'page'` (default): a CSS px in the mount is a page px, the mount scaled with the zoom. `'screen'`: the mount is the page's box as shown, nothing scaled. |
| `passPointer` | `boolean` (optional) | False (default): a press, a click, a double click or a move over what the layer mounted is the layer's, and the viewer acts on none of them. True hands them to the viewer as well. |

When each function runs, by what happened:

| What happened | Layer with `update` | Layer without `update` |
| --- | --- | --- |
| A page enters the painting window | `mount` | `mount` |
| A page leaves it, or the layer is removed | the clean-up | the clean-up |
| `setDocument` changed the page | `update` | the clean-up, then `mount` in a new element |
| `setDocument` kept the page | nothing, or `update` when its marks moved | nothing |
| `setAnnotations`, `setMarkdown`, `refreshLayers` | `update` | the clean-up, then `mount` |
| The zoom changed | `update` | nothing |
| Another layer was added or removed | nothing | nothing |

`paint` runs each time the page's marks canvas is painted: with the page,
after a change of the selection or the marks on it, and on
`refreshLayers`.

The element a layer mounts in carries `data-layer` with the layer's id, the
classes `pv-host` (and `pv-screen` for `space: 'screen'`), and the custom
property `--pv-zoom`, kept up to date. It is a child of the page's box,
above the marks' stops. The element itself lets the pointer through
(`pointer-events: none`); its children take it, through a rule of no
specificity, so a host's own `pointer-events: none` on them holds. Things
in it may stand past the page's edge.

### `LayerPageInfo`

| Field | Type | Meaning |
| --- | --- | --- |
| `pageIndex` | `number` | The page. |
| `page` | `VDTPage` | The page's layout, `width` and `height` in page px. |
| `document` | `VDTDocument` | The document shown. |
| `zoom` | `number` | CSS px per page px. |
| `inset` | `number` | Page px cut from each side with `trim`, else 0. A sheet point (x, y) stands at ((x − inset) × zoom, (y − inset) × zoom) from the corner of the page's box. |
| `revision` | `number` | Grows when a new layout changed the page; stands while it is kept. A layer that caches what it drew keys it by this. |

## Labels

`ViewerLabels` holds what the viewer names and announces. `{name}` slots
are filled in; a slot the label does not use is ignored.

| Key | Slots | `DEFAULT_LABELS` | Used for |
| --- | --- | --- | --- |
| `viewer` |  | Document pages | The viewer's accessible name (with `landmark`). |
| `page` | `{n}`, `{count}`, `{label}` | Page {n} of {count} | Each page's accessible name: its place, the number of pages, the label printed on it (`page.pageLabel`: "iv", "12"). Or a function `(page, index, count) => string`. |
| `selection` | `{count}`, `{text}` | {count} characters selected | Announced when text is selected; `{count}` is the range's length in UTF-16 units. |
| `selectionCleared` |  | Selection cleared | Announced when the selection is cleared. |
| `annotation` | `{kind}`, `{text}` | {kind}: {text} | A mark's keyboard stop. `{text}` is the mark's `label`, else its `text`, else the Markdown it covers. |
| `caretLine` | `{text}` | {text} | Announced when the caret comes to another line: the line as it reads. |
| `input` |  | Page text | The name of the surface that takes the text (`editable`). |
| `kinds.highlight` |  | Highlight | The kind's name, in `annotation`'s `{kind}`. |
| `kinds.underline` |  | Underline | The same. |
| `kinds.strike` |  | Deletion | The same. |
| `kinds.replace` |  | Replacement | The same. |
| `kinds.insert` |  | Insertion | The same. |
| `kinds.note` |  | Note | The same. |
| `kinds.box` |  | Box | The same. |

`DEFAULT_LABELS` is exported, for a host that builds its own from it. A
`labels.page` function that throws is told as `error` and the page keeps
its old name.

## Styles

The stylesheet is added once per document (`injectStyles`), and is also
the file `postext-viewer/styles.css` and the string `viewerStyles`. Set the
custom properties on `.postext-viewer` or any ancestor.

| Custom property | Default | Paints |
| --- | --- | --- |
| `--pv-background` | `#e8e6e1` | The area round the pages. |
| `--pv-page-background` | `#fff` | Behind each page, and behind the text being composed. |
| `--pv-page-shadow` | `0 1px 3px rgb(0 0 0/.18),0 4px 14px rgb(0 0 0/.1)` | Each page's shadow. |
| `--pv-selection` | `rgb(47 111 214/.3)` | The selection. Read when the marks are painted. |
| `--pv-caret` | `#111` | The caret, and the line under a composition. |
| `--pv-caret-width` | `2px` | The caret's width. |
| `--pv-focus` | `#2f6fd6` | The focus ring of the viewer and of the marks' stops. |
| `--pv-zoom` | set by the viewer | On every layer's mount: the current zoom, to read, not to set. |

The elements, their classes and attributes:

| Selector | What it is |
| --- | --- |
| `.postext-viewer` | The viewer's element (`viewer.element`), `role="region"` with `landmark`. Carries `.pv-focused` while it has the focus and `.pv-composing` while a composition is drawn at the caret. |
| `.pv-scroll` | The element that scrolls (`scrollElement`). |
| `.pv-track` | The scrolled area that holds the pages. |
| `.pv-page` | A page's box, `role="img"`, named by `labels.page`. Attributes: `data-page` (its index), `data-side` (`left` or `right` with facing pages), `data-cut` (`holes`, `outline` or both, on a die-cut page, which has no box behind it), and what `pageAttributes` adds. |
| `.pv-page > canvas` | The painting and the marks canvas, `aria-hidden`. |
| `.pv-overlay` | The DOM over a page, in page px, that holds the marks' stops. |
| `.pv-mark` | A mark's keyboard stop: a `button` with `data-annotation` set to the mark's id. |
| `.pv-host`, `.pv-screen` | A layer's mount, in the page's box, with `data-layer`; `.pv-screen` for `space: 'screen'`. |
| `.pv-caret` | The caret. `.pv-off` while a blink hides it (every 530 ms, after half a second still; never with reduced motion), `.pv-blink` while it blinks, `.pv-caret-range` (hidden) while text is selected. Hidden while the viewer has no focus. |
| `.pv-input` | The input surface (`editable`), out of sight at the caret. |
| `.pv-composition` | The composed text drawn at the caret (`composition: 'commit'`). |
| `.pv-live` | The live region that announces the selection and the caret's line. |

## React props

`postext-viewer/react` exports `PostextViewer`, a component whose ref is
the viewer's handle (`PostextViewer` of the main entry). Its props,
`PostextViewerProps`, are every option of `ViewerOptions` and:

| Prop | Type | How it applies |
| --- | --- | --- |
| `document` | `VDTDocument` | A new one goes to `setDocument` with the `markdown`, `annotations` and `selection` of the same render. |
| `markdown` | `string` | `setMarkdown` when it differs from the viewer's. |
| `annotations` | `readonly Annotation[]` | `setAnnotations` when it is another array. |
| `zoom` | `ViewerZoom` | `setZoom` when it changes. |
| `layers` | `readonly ViewerLayer[]` | Added; another array removes them and adds the new ones. |
| `selection` | `TextRange \| CaretInput \| null` | `setSelection` when it differs from the viewer's; without events under `controlledSelection`. |
| `className`, `style` | `string`, `CSSProperties` | On the container `div`, which has `position: relative`. Give it a height. |

The options `setOptions` takes go through it on every render, compared as
it compares them; give `paintPage` a stable function. The options read once
(`inputSurface`, `injectStyles`, `nonce`) are those of the first render.
Handlers may be new functions on each render.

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

The component makes the viewer after its first render, so the ref is
`null` until then, and destroys it on unmount.

## The page editor

```ts
createPageEditor(container: HTMLElement, options: PageEditorOptions): Promise<PageEditor>
```

`postext-viewer/editor`. The promise resolves once the fonts are prepared
and the first layout is shown; it rejects when either fails, and the
editor's own worker is then stopped. [The page
editor](Integration-Page-Editor) is the guide.

### `PageEditorOptions`

| Option | Type | Default | What it does |
| --- | --- | --- | --- |
| `markdown` | `string` | required | The chapter's Markdown. |
| `config` | `PostextConfig` | required | How it is set. Its fonts are the host's to load. |
| `resources` | `Resource[]` | none | The chapter's resources. |
| `fonts` | `PrepareFontsOptions` | none | What `prepareFonts` of `postext` takes (a `resolve` for font files, more `faces`). Prepared before the first layout, after `setConfig`, and when a character is typed that no text before had. Not used with `layout`. |
| `worker` | `LayoutWorkerHandle` | a worker of its own | A layout worker the host already runs (`createLayoutWorker` of `postext/worker`). The editor builds with a `tapesKey` of its own. |
| `layout` | `(content: PostextContent, config: PostextConfig) => Promise<VDTDocument> \| VDTDocument` | none | The host's own layout, in place of a worker. The content it gets asks for the editing layout (`editing: true`). |
| `ahead` | `boolean` | `true` | A key that leaves its paragraph on the same lines is laid out on the page's thread and shown at once (`createLayoutAhead`), then confirmed by the layout. False: every key waits for its layout. |
| `viewer` | `Omit<ViewerOptions, 'document' \| 'markdown' \| 'editable' \| 'controlledSelection'>` | none | The viewer's other options. |
| `syntax` | `'text' \| 'markdown'` | `'text'` | How typed and pasted text is read (`applyEdit`). |
| `parse` | `Omit<ParseOptions, 'editing'>` | none | How the layout reads the Markdown, where it differs from the defaults. |
| `onEdit` | `(event: ViewerEditEvent) => void` | none | Hears each edit before it is applied; `preventDefault()` refuses it. |
| `historyGroupMs` | `number` | `1000` | Typing and deleting stay one step of undo while no more than this passes between two edits, in ms. |
| `historyLimit` | `number` | `500` | The steps of undo kept. |

### The `PageEditor` handle

| Member | Type or answer | What it is or does |
| --- | --- | --- |
| `viewer` | `PostextViewer` | The viewer the pages are in: its zoom, layers and events. |
| `markdown` | `string` | The text as it is now, which may be an edit ahead of the pages. |
| `selection` | `ViewerCaret \| null` | The selection in `markdown`. |
| `canUndo`, `canRedo` | `boolean` | Whether there is a step to undo or redo. |
| `setMarkdown(markdown, options?: { selection?: CaretInput \| number \| null; history?: 'reset' \| 'keep' })` | `void` | Replace the text. The history starts again, unless `history: 'keep'` records the change as a step. |
| `setConfig(config, resources?)` | `void` | Set the same text again with another design or other resources. |
| `apply(edit)` | `boolean` | Apply an edit as if the person had made it (a toolbar's bold: `{ inputType: 'formatBold' }`); without a `range`, the selection. False when it changes nothing. |
| `undo()`, `redo()` | `boolean` | A step back or forward; false when there is none. |
| `settled()` | `Promise<void>` | Resolves once the pages show the text as it is now. |
| `on(type, handler)` | `() => void` | Add a handler of `PageEditorEvents`. |
| `destroy()` | `void` | Destroy the viewer, and the worker when it is the editor's own. |

### `PageEditorEvents` and `PageEditorChange`

| Event | When | Payload |
| --- | --- | --- |
| `change` | The text changed: an edit, an undo or a redo, `setMarkdown`. Fired before the layout of it. | `PageEditorChange` |
| `layout` | The pages show the text: after each layout that catches up with it. Write to the host page's own DOM here, not on `change`. | `{ document: VDTDocument; markdown: string }` |
| `error` | A layout failed; the text is kept and the next edit lays out again. | `{ error: unknown }` |

| `PageEditorChange` field | Type | Meaning |
| --- | --- | --- |
| `markdown` | `string` | The text after the change. |
| `selection` | `ViewerCaret \| null` | The selection after it. |
| `inputType` | `string` | What changed it: an input's name, `historyUndo`, `historyRedo`, or `set` for `setMarkdown`. |
| `map` | `OffsetMap` | Where the offsets of the text before went, for `mapOffset` of `postext/annotate`: annotations, anchors, other carets. |

### The `<PageEditor>` component

`postext-viewer/editor/react` exports `PageEditor`, whose ref is the
`PageEditor` handle (`null` until the first layout is shown). Its props,
`PageEditorProps`, are every option of `PageEditorOptions` and:

| Prop | Type | Meaning |
| --- | --- | --- |
| `className`, `style` | `string`, `CSSProperties` | On the container `div`, which has `position: relative`. |
| `onChange` | `(change: PageEditorChange) => void` | The `change` event. |
| `onLayout` | `(event: { document, markdown }) => void` | The `layout` event. |
| `onError` | `(event: { error: unknown }) => void` | The `error` event, and a failure to make the editor. |
| `onReady` | `(editor: PageEditor) => void` | The editor is made and its first pages are laid out. |

A `markdown` prop that differs from the editor's text replaces it (the
history starts again); keep the prop in step from `onChange`. A new
`config` or `resources` goes to `setConfig`. The other options are read
once, when the editor is made.

## postext-viewer/markdown

```ts
applyEdit(markdown: string, edit: MarkdownEdit, options?: ApplyEditOptions): AppliedEdit | null
escapeText(text: string): string
escapeLine(text: string): string
```

`applyEdit` writes an edit into a chapter's Markdown, as a word processor
would take it. It answers `null` when the edit changes nothing: a
Backspace at the start of the text, or an input that is no change of the
text, such as `historyUndo`. It is a pure function and needs no browser.
`escapeText` writes text as Markdown that reads as that text inside a line;
`escapeLine` writes a line as a paragraph of its own, its opening marker
escaped as well. [Editing on the
page](Integration-Editing-on-the-Page#edits-into-markdown-applyedit) gives
examples.

| Input | What `applyEdit` does |
| --- | --- |
| `insertText`, `insertReplacementText`, `insertFromPaste`, `insertFromDrop`, `insertFromYank`, `insertCompositionText`, `insertFromComposition` | Replaces the range with the text, escaped where Markdown would read syntax (unless `syntax: 'markdown'`). Each line end of a pasted text is an Enter. |
| `insertParagraph` | Cuts a paragraph in two; in a list opens the next item, and an empty item leaves the list; a heading keeps what is before the caret; an empty paragraph that ends a box leaves it. |
| `insertLineBreak` | A break that stays in the block. |
| `deleteContentBackward`, `deleteContentForward`, `deleteWordBackward`, `deleteWordForward`, `deleteSoftLineBackward`, `deleteSoftLineForward`, `deleteHardLineBackward`, `deleteHardLineForward`, `deleteContent`, `deleteByCut`, `deleteByDrag` | Removes the range, marks left closed, and joins what is left of its last block to its first. A range that is the caret alone takes the unit the input names. A Backspace that takes no text turns a list item, a heading or a quotation into a paragraph, then joins it to the block before. |
| `formatBold`, `formatItalic` | Puts the mark on the range, or takes it off when all of it has it. |

| Type and field | Type | Meaning |
| --- | --- | --- |
| `MarkdownEdit.inputType` | `string` | The input's name, as above. |
| `MarkdownEdit.range` | `TextRange` | The Markdown the edit replaces. |
| `MarkdownEdit.text` | `string` (optional) | The text typed, composed or pasted. |
| `MarkdownEdit.dataTransfer` | `Pick<DataTransfer, 'getData'> \| null` (optional) | Read for its `text/plain` when `text` is absent. |
| `ApplyEditOptions.syntax` | `'text' \| 'markdown'` | `'text'` (default): typed text is escaped so it reads as typed. `'markdown'`: written as it comes. |
| `ApplyEditOptions.parse` | `Omit<ParseOptions, 'editing'>` | How the host's layout reads the Markdown (`fences`, `indentedCode`, `scores`, `plusUnderline`). |
| `AppliedEdit.markdown` | `string` | The Markdown after the edit. |
| `AppliedEdit.selection` | `{ anchor: number; focus: number; affinity: CaretAffinity }` | Where the caret stands afterwards, as `setDocument`'s `caret` takes it. |
| `AppliedEdit.edits` | `TextEdit[]` | The change as replacements of the Markdown before it, in order. |
| `AppliedEdit.map` | `OffsetMap` | Where the offsets of the Markdown before went, for `mapOffset`. |

## History

```ts
createHistory(options?: { groupMs?: number; limit?: number }): History
groupOf(inputType: string): string | null
```

`postext-viewer/editor` exports the history the page editor uses, for a
host that applies edits itself and wants the same undo. It is pure: the
host passes the time.

```js
import { applyEdit } from 'postext-viewer/markdown';
import { createHistory } from 'postext-viewer/editor';

const history = createHistory({ groupMs: 1000, limit: 500 });

viewer.on('edit', (e) => {
  if (e.inputType === 'historyUndo' || e.inputType === 'historyRedo') {
    const state = e.inputType === 'historyUndo' ? history.undo() : history.redo();
    if (state) show(state.markdown, state.selection); // the host's own relayout
    return;
  }
  const done = applyEdit(markdown, e);
  if (!done) return;
  history.push({ markdown, selection: viewer.caret }, { markdown: done.markdown, selection: done.selection }, e.inputType, performance.now());
  show(done.markdown, done.selection);
});
viewer.on('caretchange', ({ source }) => { if (source !== 'api') history.seal(); });
```

| Member | Type or answer | What it does |
| --- | --- | --- |
| `push(before, after, inputType, now)` | `void` | Record a change from one `HistoryState` to another. `now` is a time in ms. |
| `undo()` | `HistoryState \| null` | The state to go back to; `null` when there is none. |
| `redo()` | `HistoryState \| null` | The state an undo left; `null` when nothing was undone. |
| `canUndo`, `canRedo` | `boolean` | Whether there is a step. |
| `seal()` | `void` | The next change starts a step of its own: the caret was moved, the text was set from outside. |
| `clear()` | `void` | Forget every step. |

`HistoryState` is `{ markdown: string; selection: ViewerCaret | null }`.

`groupOf` names the kind of step an input joins: `insertText` is
`'type'`, `insertCompositionText` and `insertFromComposition` are
`'compose'`, `deleteContentBackward` is `'back'`, `deleteContentForward` is
`'forward'`, and any other input is `null`, a step of its own. A change
joins the last step when both have the same kind, it starts from the text
and the caret the last one left, nothing was undone since, and no more
than `groupMs` (1000) passed since the last change. A composition joins
however long it takes, and `insertFromComposition` ends its step. A
composition that ends on the text it started from leaves no step. An undo
seals the step it went back over. Past `limit` (500, at least 1) steps the
oldest go.

## Types

Every exported type, by entry ("main" is `postext-viewer`). Types from `postext` (`TextRange`,
`TextRect`, `CaretLine`, `CaretAffinity`, `VDTDocument`, `VDTPage`,
`RenderPageOptions`, `TextGeometryOptions`, `LayoutAheadPaint`,
`PostextConfig`, `PostextContent`, `Resource`, `ParseOptions`,
`PrepareFontsOptions`) and from `postext/annotate` (`Annotation`,
`AnnotationKind`, `AnnotationLayoutOptions`, `OffsetMap`, `TextEdit`) are
described in [Text on the page](Integration-Text-on-the-Page), [Anchors
and edits](Integration-Anchors-and-Edits) and [Annotation
marks](Integration-Annotation-Marks); `LayoutWorkerHandle` comes from
`postext/worker`.

| Type | Entry | What it is |
| --- | --- | --- |
| `PostextViewer` | main | The viewer's handle. |
| `ViewerOptions`, `ViewerLiveOptions`, `ViewerEditOptions` | main | What `createViewer` and `setOptions` take; the editing options. |
| `ViewerEditing` | main | `editable` and `setPendingSelection` of the handle. |
| `ViewerZoom` | main | `number \| 'fit-width' \| 'fit-page'`. |
| `ViewerLayer`, `LayerPageInfo` | main | A host layer and what it is told. |
| `ViewerLabels` | main | The labels, all keys present. |
| `ViewerEvents`, `ViewerEditEvents` | main | Event names to payloads. |
| `ViewerPointerEvent`, `ViewerPressEvent`, `ViewerDoubleClickEvent` | main | Payloads of the pointer events. |
| `ViewerCancelable` | main | `preventDefault()` and `defaultPrevented`. |
| `ViewerSelectionEvent`, `ViewerSelectionRequest` | main | Payloads of the selection events. |
| `ViewerSource` | main | `'pointer' \| 'keyboard' \| 'api'`. |
| `ViewerCaret` | main | `{ anchor: number; focus: number; affinity: CaretAffinity }`. |
| `CaretInput` | main | `{ anchor?: number; focus: number; affinity?: CaretAffinity }`: the anchor is the focus when absent, the affinity `'downstream'`. |
| `ViewerCaretEvent` | main | Payload of `caretchange`. |
| `ViewerDocumentEvent`, `SetDocumentOptions` | main | A new layout and what it did. |
| `RevealOptions` | main | How the reveal calls scroll. |
| `ViewerScrollPosition`, `ViewerScrollEvent` | main | Where the view is. |
| `ViewerZoomSource` | main | `'keyboard' \| 'wheel' \| 'api' \| 'resize'`. |
| `ViewerErrorEvent` | main | Payload of `error`. |
| `ViewerEditEvent` | main | Payload of `edit`. |
| `PostextViewerProps` | `/react` | The component's props. |
| `PageEditor`, `PageEditorOptions`, `PageEditorChange`, `PageEditorEvents` | `/editor` | The page editor. |
| `History`, `HistoryState` | `/editor` | The history. |
| `PageEditorProps` | `/editor/react` | The component's props. |
| `MarkdownEdit`, `ApplyEditOptions`, `AppliedEdit` | `/markdown` | What `applyEdit` takes and answers. |
