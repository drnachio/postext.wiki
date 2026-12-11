# Integration: the page viewer

> A practical guide to postext-viewer: embedding pages in your app, sizing and scrolling, canvas memory virtualization, options and events, incremental updates with setDocument, facing-page spreads, controlled selections, custom host layers, accessibility, theming, and React or framework integration.

*Generated from [`docs/integration-viewer-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-viewer-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-viewer), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is for developers embedding a Postext publication inside a web application. It introduces a ready-made page viewer that renders laid-out pages into any container with a single call. Readers can scroll, zoom, and select text, while your application receives the exact Markdown offsets of what they chose. You can also paint custom highlights, mount interactive controls over individual pages, and support keyboard and screen-reader users out of the box.

**`postext-viewer` renders laid-out pages in your web app and reports every interaction—selections, clicks, and annotation placements—in exact Markdown ranges.**

This guide explains how to embed the viewer in a host page and how each of its subsystems fits together. For a complete list of options, events, methods, and types, see the [Viewer reference](Integration-Viewer-Reference). If you are starting from an empty project, begin with the [Quick start](Integration-Quick-Start).

```sh
npm install postext postext-viewer
```

```js
import { buildDocument } from 'postext';
import { createViewer } from 'postext-viewer';

const doc = buildDocument({ markdown }, config);
const viewer = createViewer(document.getElementById('pages'), { document: doc, markdown });

viewer.on('select', ({ range, text }) => {
  if (range) console.log(range, text); // { start: 36, end: 49 } 'hives at dawn'
});
```

`createViewer(container, options)` appends a single root element to `container` and immediately returns a viewer handle. The initial pages are painted on the next animation frame, so any event listeners you attach right after `createViewer` still receive the first `render`, `zoomchange`, and `pagechange` events.

Under the hood, the viewer paints each page using `renderPageToCanvas` from `postext`. Just as with direct canvas rendering, load your fonts and register your images before painting (`document.fonts.load` and `registerResourceImage`, or `loadBundleFonts` and `registerBundleImages` for a bundle). If a font or image arrives later, call `viewer.repaint()` to redraw. See [Loading books](Integration-Loading-Books#fonts-and-pictures) for the full asset-loading flow.

By design, the viewer is stateless with respect to your domain data. Your host application owns the Markdown source, the annotation marks, and the meaning of every selection or click; the viewer simply displays what you give it and reports back what the reader did.

> **Runnable example: Postext · an embeddable page viewer** — Select text on the pages, add a highlight or a note, and list them, with postext-viewer. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/viewer-basics))

## Size and place

The viewer fills whatever container you give it. Its root element (`.postext-viewer`) uses `width: 100%` and `height: 100%`, with pages scrolling inside it—so the container itself must have a constrained height from your page layout. If the container is sized only by its contents, it collapses to zero height and nothing appears.

Three common layout patterns:

```css
/* A fixed region of the viewport */
#pages { height: 80vh; }

/* A toolbar above the pages, with the viewer filling the remaining height */
.proofs { display: flex; flex-direction: column; height: 100vh; }
.proofs > .toolbar { flex: none; }
.proofs > #pages { flex: 1; min-height: 0; }

/* A viewer alongside a side panel in a CSS grid */
.desk { display: grid; grid-template-columns: 1fr 320px; height: 100vh; }
.desk > #pages { min-height: 0; }
```

In flex columns and CSS grids, `min-height: 0` is essential: without it, the container expands to fit its contents and the viewer's internal scrollbar never activates.

The viewer automatically observes its container's dimensions. When `zoom` is `'fit-width'` (the default) or `'fit-page'`, resizing the container updates the zoom level, emits `zoomchange` with `source: 'resize'`, and keeps the text at the top of the viewport anchored in place. With a numeric zoom, pages keep their fixed scale and scroll horizontally if they are wider than the container. Specifically, `'fit-width'` scales to the widest page minus `gap` (16 CSS px by default) on each side, while `'fit-page'` also fits the full height of the tallest page.

Scrolling happens inside the viewer rather than on the host document, via `viewer.scrollElement`. Scroll chaining to the outer page is prevented at both ends (`overscroll-behavior: contain`). Use the `scroll` event and `scrollPosition` to track or restore the viewport position (see [the reference](Integration-Viewer-Reference#methods-and-properties)).

Give the viewer its own dedicated container—it appends its root element after any existing children. Call `viewer.destroy()` before removing the container from the DOM so the viewer can clean up its element, observers, and backing canvases.

## The painting window

Painting every page of a long book upfront would quickly exhaust a browser tab's memory budget. Instead, the viewer virtualizes rendering: it paints only the pages currently in view plus `overscan` pages (2 by default) on either side. As a page scrolls outside that window, the viewer releases its canvases and unmounts any host DOM layers attached to it. As a result, a 600-page book uses the same canvas memory as a 6-page chapter.

Each painted page allocates two backing canvases scaled by the screen's device pixel ratio: one for the page itself, and a second for annotation marks, the active selection, and any host `paint` layers. At 4 bytes per device pixel, a page displayed at 800 × 1,130 CSS px on a 2× display needs two 1,600 × 2,260 canvases—roughly 14.5 MB per canvas. With two pages visible and `overscan: 2`, six pages stay painted at once, totaling around 170 MB. Zooming in increases memory use with the square of the zoom factor.

If you need a tighter memory budget:

- Set `overscan: 1` or `0` to keep fewer off-screen pages warm. Pages will then paint as they enter the viewport, which may briefly show a blank page for a single frame during very fast scrolling.
- Use `zoom: 'fit-width'` inside a narrower pane to keep canvas dimensions modest, or lower `maxZoom` (8 by default) if your app allows deep zooming.
- Call `setOptions({ overscan })` at any time to adjust the window dynamically on a live viewer.

Painting is prioritized around what the reader is looking at. On each animation frame, visible pages paint first (starting with the page holding the end of the selection), followed by off-screen overscan pages for up to roughly 8 ms of frame budget; any remaining pages finish on subsequent frames. After a zoom change, visible pages repaint at the new scale immediately, and off-screen pages catch up on the following frames. In the repository's benchmarks (Chrome 158, Apple M4), repainting a modified page in a 27-page chapter takes 1.1 ms; see [timings](Integration-Page-Editor#timings) for the full breakdown.

## Options

`createViewer` accepts a single options object. The options you will configure most often are:

- `document` and `markdown`: the laid-out `VDTDocument` and the Markdown source it came from. You can omit `markdown` and still display pages, but double-clicking will not select words, events will report an empty `text` string, and copying will place nothing on the clipboard.
- `annotations`: annotation marks to paint over the pages, built with `postext/annotate` (see [Annotation marks](Integration-Annotation-Marks)).
- `zoom` (`'fit-width'`, `'fit-page'`, or a numeric ratio of CSS px per page px), `minZoom` and `maxZoom` (defaulting to `0.1` and `8`), `gap` (default `16`), and `trim` (crops bleed and crop marks visually while keeping all coordinates in full sheet space).
- `spread: 'facing'` to display two-page book openings (see [Facing pages](#facing-pages)).
- `selectable` (default `true`), `caret` (default `false`), and `controlledSelection` (default `false`): control how pointer drags, clicks, and keyboard shortcuts manipulate the selection.
- `editable`: lets readers type directly on the page, emitting `edit` events (see [Editing on the page](Integration-Editing-on-the-Page)).
- `layers`: custom canvas or DOM layers your host mounts over each page (see [Host layers](#host-layers)).
- `labels`: localized strings for ARIA names and screen-reader announcements.
- `render`, `marks`, and `geometry`: option bags forwarded to `renderPageToCanvas`, `layoutAnnotations`, and the geometry helpers. Pass `geometry: { ownChapter }` when viewing a single chapter whose edge pages share text with neighboring chapters (see [Chapters of a book](Integration-Loading-Books#chapters-of-a-book)).
- `injectStyles` and `nonce`: control how the viewer's stylesheet is loaded into the document (see [Look](#look)).

Most options can be updated on a live viewer with `viewer.setOptions(options)`, which performs only the minimum work required:

- Changing `render`, `paintPage`, or `paintsPage` repaints the active pages.
- Changing `trim`, `gap`, `minZoom`, `maxZoom`, or `spread` re-lays out the viewer while preserving the current scroll position.
- Changing `geometry` or `marks` re-lays out annotations and the active selection.

Passing an option with its existing value is a no-op, and `render`, `labels`, `geometry`, and `marks` are compared by value, so you can safely pass fresh object literals on each call. Dedicated methods handle the primary state updates (`setDocument`, `setMarkdown`, `setAnnotations`, `setZoom`, and `addLayer`). Three options—`inputSurface`, `injectStyles`, and `nonce`—are read only once when the viewer is created.

See the [reference](Integration-Viewer-Reference#options) for every option's type, default value, and whether `setOptions` supports it.

## Events

`viewer.on(type, handler)` subscribes to an event and returns an unsubscribe function. The events most host applications wire up are:

- `select`: fires when a selection completes (pointer release, double-click on a word, or Shift + arrow key) or is cleared. The payload includes `range` (or `null`), `text`, page `rects`, `anchor`, `focus`, and `source` (`'pointer'`, `'keyboard'`, or `'api'` when triggered by `setSelection`).
- `selectionchange`: fires on every selection update, including continuously during a pointer drag.
- `click` and `hover`: fire when a click releases within `clickDistance` (4 CSS px) or when the pointer moves onto a different block or set of marks. Both report the `page`, the point in page px, the Markdown `offset` directly underneath, `blockId`, the IDs of any marks under the pointer, and `nearestOffset` when clicking outside text.
- `annotationclick`: fires when an annotation mark is clicked or activated with Enter or Space from the keyboard. Includes the mark's `id` and full `mark` object.
- `pagechange` and `zoomchange`: keep toolbar page counters and zoom controls in sync.
- `documentchange`: reports how `setDocument` updated each page.
- `error`: fires if painting a page or running a host layer throws an exception. That page stays blank while all other pages and layers keep working, and you can retry it with `repaint(pageIndex)`.

Here is a complete host-side flow that turns a text selection into a persisted comment:

```js
import { textAnchor } from 'postext/annotate';

viewer.on('select', async ({ range, source }) => {
  if (!range || source === 'api') return; // nothing selected, or our own setSelection call
  const body = prompt('Comment');
  if (!body) return;
  const anchor = textAnchor(markdown, range);
  const saved = await api.createComment({ chapter, anchor, body }); // your backend API
  viewer.setAnnotations([...viewer.annotations, { id: saved.id, kind: 'note', range, label: String(saved.number) }]);
  viewer.setSelection(null);
});
viewer.on('annotationclick', ({ id }) => openThread(id)); // open your comment panel
```

Notice the guard on the first line: calling `viewer.setSelection(null)` emits `select` again with `range: null` and `source: 'api'`, and that check ignores it cleanly.

The [reference](Integration-Viewer-Reference#events) documents every event, its full payload shape, and which events can be cancelled via `preventDefault()`.

## A new layout

Whenever the document changes—after an edit, a config tweak, or a theme change—run layout again and pass the new document to `setDocument`. The viewer compares it page by page against what is already on screen:

```js
viewer.setDocument(doc, {
  markdown,          // the Markdown source it was laid out from
  caret: 418,        // or selection: { start, end }; omit to keep existing offsets
  annotations,       // omit to keep existing marks
  reveal: 'caret',   // 'keep' (default), 'page', or 'caret'
});
```

Unchanged pages keep their layout boxes, rendered canvases, annotation marks, and mounted host layers untouched. Changed pages render onto a fresh off-screen canvas and swap in atomically, so the previous frame remains visible until the new one is ready—with zero blank-frame flicker. Any `markdown`, selection, and `annotations` passed in the same call are applied together in a single paint pass.

Your scroll position stays anchored to the same point on the same page under the same screen pixel—and if pages were inserted or removed above the viewport, the viewer stays anchored to the text at the top of the view. Setting `reveal: 'caret'` then scrolls by the smallest amount needed to keep the caret's line visible; `reveal: 'page'` jumps to the top of the most visible page (matching the viewer's pre-0.3 behavior).

If you run layout in a Web Worker with a `tapesKey`, the worker returns the exact same page object references for untouched pages, allowing the viewer to reuse them without inspecting their contents (see [Layout in a worker](Integration-Loading-Books#layout-in-a-worker)). If your host rebuilds complete documents on every pass, the viewer falls back to structural content comparison—taking just 3.0 ms across 27 pages in the same benchmark suite. Pass `keep: 'same'` to skip content comparison, or `keep: 'none'` to repaint every page unconditionally. Listen to `documentchange` to inspect what happened to each page. If you use `createLayoutAhead` to pre-layout an edited paragraph, pass its dirty rectangles as `paint`: only those regions are repainted, and all other pages stay untouched without comparison.

The older two-argument signature, `setDocument(doc, markdown)`, remains supported; passing the same document reference that the viewer is already displaying forces a full repaint of every page.

## Facing pages

```js
createViewer(el, { document: doc, markdown, spread: 'facing', zoom: 'fit-page' });
```

Setting `spread: 'facing'` arranges pages into two-page book openings, joining each facing pair tightly at the spine with no gap between them. The first page sits alone on its binding side—for right-bound publications (such as Arabic or vertical Japanese books), the recto appears on the left. Chapters that begin mid-book (`pageIndexOffset`) pair their pages to match the full book's pagination, and an unmatched final page stands alone.

In facing-page mode, `'fit-width'` and `'fit-page'` fit an entire two-page spread, Page Up and Page Down step by opening rather than by single page, and each page element carries `data-side="left"` or `data-side="right"`. When `trim` is enabled, the trimmed page edges meet at the spine; otherwise, the full sheets meet. Selections, carets, `goToPage`, reveal helpers, and coordinate conversions all continue to work per page just as in single-column view. You can toggle `spread` live with `viewer.setOptions({ spread })` without losing the reader's place.

## The selection in the host's hands

Your application can intercept, filter, or fully control every pointer and keyboard selection. Before the viewer updates the selection, it emits a `selectionrequest` event with the requested `anchor`, `focus`, and `range`; calling `preventDefault()` cancels the change. With `controlledSelection: true`, the viewer never mutates the selection on its own and delegates every request to your listener:

```js
const viewer = createViewer(el, { document: doc, markdown, controlledSelection: true });
viewer.on('selectionrequest', (e) => {
  if (isLocked(e.focus)) return;      // host rule: block selection inside locked regions
  viewer.setSelection({ anchor: e.anchor, focus: e.focus, affinity: e.affinity });
});
```

Two lower-level events, `pointerdown` and `dblclick`, fire before the viewer handles a pointer gesture. Calling `preventDefault()` on `pointerdown` hands the gesture entirely to your host—the viewer neither starts a drag selection nor moves the caret. Calling `preventDefault()` on `dblclick` stops the viewer from auto-selecting the word under the cursor. Whenever you want to restore a selection programmatically without triggering `select` listeners, pass `{ silent: true }` to `setSelection(range, { silent: true })`.

## Host layers

Host layers let you render application-specific visuals and interactive UI directly on top of pages—comment pins, remote collaborator cursors, or translation-memory highlights:

```jsx
import { createRoot } from 'react-dom/client';

viewer.addLayer({
  id: 'pins',
  // Canvas layer drawn in page px, above annotation marks
  paint(ctx, { pageIndex, page }) {
    for (const c of commentsOn(pageIndex)) { // your host data
      ctx.fillStyle = c.color;
      ctx.beginPath();
      ctx.arc(page.width - 24, c.y, 7, 0, Math.PI * 2);
      ctx.fill();
    }
  },
  // DOM overlay sized in page px
  mount(el, { pageIndex }) {
    const root = createRoot(el);
    root.render(<Avatars page={pageIndex} />);
    return () => root.unmount();
  },
});
```

`mount` runs when a page enters the painting window, and the cleanup function it returns runs when the page leaves, ensuring a long book never mounts more than a handful of pages of host DOM at once. Call `refreshLayers()` whenever your underlying data changes to repaint canvas layers and refresh mounted DOM layers. `addLayer` returns a function that removes the layer, and adding a layer with an existing `id` cleanly replaces the previous one.

If you provide an `update(element, info)` callback alongside `mount`, the viewer mounts your layer only once per page. Whenever the page changes, marks update, `refreshLayers()` runs, or the zoom level changes, the viewer calls `update` with the same DOM element—preserving local component state and keyboard focus. Set `space: 'screen'` to mount a layer in screen CSS pixels instead of page pixels (ideal for fixed-size badges or popovers that should not scale with zoom), positioning items with `info.zoom` and `info.inset`. Pointer interactions inside a mounted layer belong to that layer by default, so the viewer will not begin a text selection unless you opt in with `passPointer: true`.

## Keyboard and screen readers

Accessibility is built into the viewer's DOM and keyboard handling:

- The viewer exposes a focusable region named by `labels.viewer`, and each page is labelled in sequence (for example, `"Page 3 of 41"`).
- **Page Up** and **Page Down** move one page (or one spread in facing-page mode); **Home** and **End** jump to the first and last pages; **Ctrl**/**⌘** + **+** and **−** zoom in by 1.25× and out by 0.8× (`zoomKeys`).
- When `caret` or `editable` is enabled, arrow and navigation keys move the caret like a native text editor; see [Editing on the page](Integration-Editing-on-the-Page#the-caret-and-its-keys).
- **Escape** collapses the active selection to its focus point; **Shift** + **←** and **→** adjust the selection one character at a time.
- Every annotation mark renders as a focusable button positioned over its text, announced with its kind and content (for example, `"Replacement: young bees"`), and included in the Tab order; pressing **Enter** or **Space** fires `annotationclick`.
- Selection changes are announced politely in an ARIA live region (for example, `"13 characters selected"`).

Use `labels` to localize every announcement and ARIA name:

```js
createViewer(el, {
  document: doc,
  markdown,
  labels: {
    viewer: 'Páginas del libro',
    page: 'Página {n} de {count}',
    selection: '{count} caracteres seleccionados',
    selectionCleared: 'Selección borrada',
    kinds: { replace: 'Sustitución', note: 'Nota' },
  },
});
```

If your host page already wraps the viewer in its own landmark region, pass `landmark: false`. If you manage focus order yourself, pass `focusable: false`—clicking still focuses the viewer, and annotation marks remain reachable via Tab. Pass `zoomKeys: false` to let the browser handle **Ctrl**/**⌘** + **+** and **−** natively, or enable `zoomWheel: true` to zoom smoothly around the cursor with **Ctrl**/**⌘** + wheel or a trackpad pinch. See [Production](Integration-Production#accessibility) for a host-page accessibility checklist.

## Look

The viewer ships with a minimal stylesheet that you can theme by setting CSS custom properties on its container or any ancestor:

| Property | Default |
| --- | --- |
| `--pv-background` | `#e8e6e1` |
| `--pv-page-background` | `#fff` |
| `--pv-page-shadow` | a soft two-layer shadow |
| `--pv-selection` | `rgb(47 111 214 / .3)` |
| `--pv-caret`, `--pv-caret-width` | `#111`, `2px` |
| `--pv-focus` | `#2f6fd6` |

The first time a viewer is created in a document, it injects its rules as a single `<style>` element. If your site enforces a Content Security Policy that requires a style nonce, pass it via `nonce`. If you prefer to bundle styles yourself, set `injectStyles: false` and import `postext-viewer/styles.css` (or inject the raw CSS string exported as `viewerStyles`). All element classes and data attributes set by the viewer—such as `pv-page`, `data-side`, and `pv-off` on an unrendered caret—are documented under [Styles](Integration-Viewer-Reference#styles).

To style individual pages dynamically (for example, dimming a locked page or highlighting pages with unresolved comments), pass a `pageAttributes(page, index)` callback. The classes and attributes it returns are applied to each page element and preserved across document updates.

## React

```jsx
import { useRef } from 'react';
import { PostextViewer } from 'postext-viewer/react';

function Proofs({ doc, markdown, marks, onComment }) {
  const viewer = useRef(null); // imperative viewer handle exposing every method
  return (
    <PostextViewer
      ref={viewer}
      document={doc}
      markdown={markdown}
      annotations={marks}
      onSelect={({ range, source }) => range && source !== 'api' && onComment(range)}
      onAnnotationClick={({ id }) => openThread(id)}
      style={{ height: '80vh' }}
    />
  );
}
```

Component props map directly to viewer options and events (`onSelect` for `select`, `onDoubleClick` for `dblclick`, and so on). When the `document` prop changes, the wrapper passes `document`, `markdown`, `annotations`, and `selection` from that render together in a single `setDocument` call. Other `setOptions`-compatible props—as well as `zoom` and `layers`—sync automatically when they change.

Event handlers can safely be inline functions created on every render. Keep `paintPage` and the `layers` array referentially stable (for instance with `useCallback` and `useMemo`), because a new `paintPage` function repaints the active pages and a new `layers` array remounts every layer. Creation-only options (`inputSurface`, `injectStyles`, `nonce`) are read from the initial render. For full on-page editing in React, use `<PageEditor>` from `postext-viewer/editor/react` (see [The page editor](Integration-Page-Editor#react)).

## Other frameworks

Because `postext-viewer` is built on standard DOM APIs, integrating it into any other framework follows the same pattern: instantiate the viewer once the container element mounts, push updated documents and marks from reactive state, and call `viewer.destroy()` on unmount. See [Quick start](Integration-Quick-Start#other-frameworks) for complete Vue, Svelte, and Angular examples.

## Without the viewer

If your application already owns its page surface—for example, a custom canvas pipeline, pre-rendered page images, or a 3D book view—you do not need `postext-viewer` at all. [Text on the page](Integration-Text-on-the-Page) and [Annotation marks](Integration-Annotation-Marks) expose the exact same geometry and annotation primitives as standalone functions, and [Reading apps and other viewers](Integration-Reading-Apps#in-a-viewer-of-your-own) shows how to wire them into a custom display.

## In the Cookbook

| Recipe | Shows |
| --- | --- |
| [A book in a page viewer: pages, zoom, navigation](https://postext.dev/en/cookbook/book-in-a-page-viewer.md) | A host toolbar with zoom and a page counter driven by `zoomchange` and `pagechange`, plus localized labels in two languages |
| [Select on the page, read the Markdown range and text](https://postext.dev/en/cookbook/selection-as-markdown-range.md) | Inspecting the `select` payload directly alongside the source Markdown |
| [Notes in the margin, with a popover from page coordinates](https://postext.dev/en/cookbook/margin-notes-with-popovers.md) | Margin note marks and a floating card positioned with `rangeRects` and `pageToClient` |
| [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md) | Rendering a collaborator's live caret using a custom host layer |
