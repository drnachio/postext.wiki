# Integration: the page viewer

> postext-viewer: an embeddable viewer that shows the pages, reports selections and presses as Markdown ranges and offsets, paints annotation marks, gives the host layers over each page, and converts between page and screen coordinates; with a React component

*Generated from [`docs/integration-viewer-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-viewer-en.mdx) (updated 2026-12-06). Read it on [postext.dev](https://postext.dev/en/docs/integration-viewer), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It shows a ready-made viewer that puts the pages of a book inside a web page with one call. People can scroll, zoom and select words, and the system learns which words of the text they chose. The system can draw its marks on the pages and place its own buttons over them. The viewer also works with the keyboard and with screen readers.

**`postext-viewer` shows the pages and speaks in Markdown ranges: what was selected, what was pressed, where a mark goes.**

```sh
npm install postext postext-viewer
```

```js
import { buildDocument } from 'postext';
import { createViewer } from 'postext-viewer';

const doc = buildDocument({ markdown }, config);
const viewer = createViewer(document.getElementById('pages'), { document: doc, markdown });

viewer.on('select', ({ range, text }) => {
  console.log(range, text); // { start: 52, end: 65 } 'hives at dawn'
});
```

The viewer fills its container: give the container a height. It shows the
pages in a scrolling column and paints with `renderPageToCanvas` at the size
they are shown, times the screen's pixel ratio. Only the pages in view and
two on each side are painted (`overscan`); pages further away give their
memory back, so a 600-page book costs a few pages of canvas.

As for `renderPage`, load the fonts and register the images the document
uses before the viewer paints (`document.fonts.load`, `registerResourceImage`).

> **Runnable example: Postext · an embeddable page viewer** — Select text on the pages, add a highlight or a note, and list them, with postext-viewer. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/viewer-basics))

## Options

| Option | Default | What it does |
| --- | --- | --- |
| `document` |  | The laid-out document. |
| `markdown` |  | The Markdown it was laid out from: needed for words on double click, the selected text and copying. |
| `annotations` | `[]` | Marks from `postext/annotate`. |
| `zoom` | `'fit-width'` | A number (CSS px per page px), `'fit-width'` or `'fit-page'`. |
| `minZoom`, `maxZoom` | 0.1, 8 | Bounds of a numeric zoom. |
| `gap` | 16 | CSS px between and round the pages. |
| `trim` | `false` | Show pages trimmed, without bleed and crop marks. Coordinates stay the sheet's. |
| `spread` | `'none'` | `'facing'` shows the book's openings, two pages side by side (see [Facing pages](#facing-pages)). |
| `selectable` | `true` | Whether a drag selects text. |
| `caret` | `false` | A caret on the page, moved by a click and by the keys of the platform's text fields (see [Editing on the page](Integration-Editing-on-the-Page#the-caret-and-its-keys)). |
| `editable`, `composition`, `inputSurface` | `false`, `'steps'`, `'auto'` | The pages take text, told as `edit` events (see [Editing on the page](Integration-Editing-on-the-Page)). |
| `controlledSelection` | `false` | The host holds the selection (see [below](#the-selection-in-the-hosts-hands)). |
| `clickDistance` | 4 | How far, in CSS px, a press may be released from where it was made and still be a `click`. |
| `overscan` | 2 | Pages painted beyond those in view, on each side. |
| `render` |  | Options for `renderPageToCanvas` (`singleInk`, `printPreview`, `finishes`…). |
| `geometry` |  | `{ ownChapter }` for a chapter of a book (see [Text on the page](Integration-Text-on-the-Page#chapters-and-books)). |
| `marks` |  | Options for `layoutAnnotations` (`fontFamily`, `noteSide`, `paper`…). |
| `layers` | `[]` | Host layers, bottom to top. |
| `labels` | English | What the viewer announces and names, for the host's language. |
| `copyText` | the Markdown | `(range, markdown) => string`: what a copy puts on the clipboard. |
| `paintPage` | `renderPageToCanvas` | `(page, doc, canvas, options)`: the host's own painter for a page. |
| `pageAttributes` |  | `(page, index)` answers attributes for a page's element (`class`, `data-…`), kept across documents. |
| `landmark`, `focusable` | `true` | The viewer is a named region and a stop of the Tab key. False for a host that puts it inside a landmark or a focus order of its own. |
| `zoomKeys`, `zoomWheel` | `true`, `false` | Ctrl or ⌘ with + and − zoom while the viewer has the focus; Ctrl or ⌘ with the wheel, or a pinch, zooms about the pointer. |
| `injectStyles`, `nonce` | `true` | The viewer adds its stylesheet in a `<style>` element, with that nonce. False for a host that loads `postext-viewer/styles.css` itself. |

`viewer.setOptions(options)` changes most of them on a live viewer and does
again only what the change needs: `selectable`, `caret`, `editable`,
`composition`, `controlledSelection`, `clickDistance`, `render`,
`paintPage`, `labels`, `geometry`, `marks`, `trim`, `gap`, `overscan`,
`copyText`, `minZoom`, `maxZoom`, `pageAttributes`, `landmark`, `focusable`,
`zoomKeys`, `zoomWheel` and `spread`.

## Events

`viewer.on(type, handler)` returns a function that removes the handler.

| Event | When | Carries |
| --- | --- | --- |
| `selectionchange` | The selection changed, during a drag too. | `range` (or `null`), `text`, `rects` |
| `select` | A selection was made: pointer released, word double clicked, Shift + arrow. | the same |
| `caretchange` | The caret moved: a press, a key, `setCaret`, a new document. | `caret` (`anchor`, `focus`, `affinity`, or `null`), `source`, `rect` |
| `selectionrequest` | The person asks for another selection; nothing has changed yet. | `anchor`, `focus`, `affinity`, `range`, `text`, `source`, `final`, `preventDefault()` |
| `pointerdown`, `dblclick` | A press and a double click, before the viewer acts on them. | the same as `click`, with `clicks` and `preventDefault()`; a double click also has the word's `range` |
| `click` | A press on a page, released within `clickDistance`. | `pageIndex`, `x`, `y` (page px), `offset`, `nearestOffset` (for a point off the text), `chapter`, `blockId`, `annotations` (ids, top first), `originalEvent` |
| `hover` | The pointer moved onto another block or other marks. | the same as `click` |
| `annotationclick` | A mark was pressed, with the pointer or the keyboard. | `id`, `annotation`, `pageIndex`, `originalEvent` |
| `pagechange` | The page most in view changed. | `pageIndex` |
| `zoomchange` | The zoom changed. | `zoom`, `source` (`'keyboard'`, `'wheel'`, `'api'`, `'resize'`) |
| `scroll` | The view was scrolled, by anything. | `scrollTop`, `scrollLeft`, `position`, `set` (true when it answers `scrollPosition` being set) |
| `render` | A page was painted. | `pageIndex` |
| `documentchange` | A new document was set. | `document`, and page indexes `kept`, `repainted`, `added`, `removed` |
| `edit` | The person typed, deleted, pasted or asked for a format (`editable`). | see [Editing on the page](Integration-Editing-on-the-Page#the-input-surface-and-the-edit-event) |
| `error` | A page's painting or a layer threw; the other pages and layers go on. | `pageIndex`, `error`, `layer` |

The first pages are painted on the frame after `createViewer`, so handlers
added right after it hear the first `render` and `pagechange`.

A selection turned into a comment, the whole host side:

```js
viewer.on('select', async ({ range }) => {
  if (!range) return;
  const body = prompt('Comment');
  if (!body) return;
  const anchor = textAnchor(markdown, range);
  const saved = await api.createComment({ chapter, anchor, body }); // the host's own API
  viewer.setAnnotations([...viewer.annotations, { id: saved.id, kind: 'note', range, label: String(saved.number) }]);
  viewer.setSelection(null);
});
viewer.on('annotationclick', ({ id }) => openThread(id));
```

## Methods

| Method | What it does |
| --- | --- |
| `setDocument(doc, options?)` | Show a new layout, keeping the pages that did not change (see [A new layout](#a-new-layout)). `setDocument(doc, markdown?)` works as before. |
| `setMarkdown(md)` | Change the Markdown without a new layout. |
| `setAnnotations(list)`, `annotations` | Replace the marks. |
| `setSelection(range, options?)`, `selection` | Select a range, or an anchor and a focus, from code; `null` clears. `direction` says which end moves, `silent` emits no event. |
| `setCaret(offset)`, `caret` | Place the caret, or select between an anchor and a focus; `null` takes it away. |
| `setOptions(options)` | Change options on the live viewer. |
| `setZoom(zoom)`, `zoom` | Zoom, keeping the place in view. |
| `goToPage(i)`, `pageIndex` | Scroll to a page. |
| `revealRange(range)`, `revealAnnotation(id)`, `revealOffset(offset)` | Scroll a range, a mark or a place of the text into view. False when it is on no page. `{ block: 'nearest' }` scrolls only when it is out of view; `'start'` and `'center'` say where it stands. |
| `scrollPosition`, `scrollElement` | How far the view is scrolled, as a page and a fraction of it: read it from one viewer and set it on another, at any zoom. And the element that scrolls. |
| `repaint(pageIndex?)` | Paint a page, or every painted page, again: a picture or a font that arrived late. |
| `rangeRects(range)` | `rangeRects` on the document shown. |
| `pageToClient(page, x, y)`, `clientToPage(x, y)` | Page px to viewport px and back, for placing popovers. |
| `pageElement(i)` | A page's element. |
| `addLayer(layer)`, `removeLayer(id)`, `refreshLayers()` | Host layers. |
| `destroy()` | Remove the viewer and free its canvases. |

## A new layout

After an edit the host lays the text out again and hands the document over.
The viewer compares it with the one it shows, page by page:

```js
viewer.setDocument(doc, {
  markdown,          // the text it was laid out from
  caret: 418,        // or selection: { start, end }; absent, the offsets stand
  annotations,       // absent, the marks stand
  reveal: 'caret',   // 'keep' (the default), 'page' or 'caret'
});
```

A page that did not change keeps its box, its painting, its marks and what
the host's layers mounted on it. A page that changed is painted to a buffer
and swapped in, so the old painting shows until the new one is ready and no
frame is blank. The Markdown, the selection and the marks given with the
document are applied in the same pass and painted once.

The scroll stays where it was: the same point of the same page under the
same pixel, and when pages were added or removed above the view, the text
that was at its top. `reveal: 'caret'` then scrolls by the least that shows
the caret's line; `'page'` goes to the top of the page most in view, as the
viewer did before 0.3.

A worker build with a `tapesKey` answers with the same page objects for the
pages an edit did not touch, and the viewer keeps those without looking
inside. A host that builds whole documents gets the same result from a
comparison of contents (3 ms for 27 pages); `keep: 'same'` skips that
comparison and `keep: 'none'` paints every page again. `documentchange`
says what became of each page.

## Facing pages

```js
createViewer(el, { document: doc, markdown, spread: 'facing', zoom: 'fit-page' });
```

`spread: 'facing'` shows the book's openings, the two facing pages side by
side with no space at the spine. The first page stands alone on its side as
the book is bound: in a book bound on its right edge (Arabic, vertical
Japanese) the recto is the left page. A document that starts in the middle
of a book (`pageIndexOffset`) pairs its pages as the book does. `'fit-width'`
and `'fit-page'` fit an opening, Page Up and Page Down go by openings, and
each page's element carries `data-side`. `viewer.setOptions({ spread })`
changes it on a live viewer, keeping the place in view.

## The selection in the host's hands

A host may refuse or own what the pointer and the keys ask for. Each change
of the selection is first a `selectionrequest`; `preventDefault()` refuses
it. With `controlledSelection: true` the viewer never changes the selection
itself, and the host answers each request:

```js
const viewer = createViewer(el, { document: doc, markdown, controlledSelection: true });
viewer.on('selectionrequest', (e) => {
  if (isLocked(e.focus)) return;      // nothing is selected
  viewer.setSelection({ anchor: e.anchor, focus: e.focus, affinity: e.affinity });
});
```

`pointerdown` and `dblclick` arrive before the viewer acts on a press, and
`preventDefault()` on them makes the press the host's alone.

## Host layers

A layer draws what the host owns over the pages: comment pins, a
collaborator's cursor, the boxes of a translation memory match.

```js
viewer.addLayer({
  id: 'pins',
  // On a canvas in page px, above the marks
  paint(ctx, { pageIndex, page }) {
    for (const c of commentsOn(pageIndex)) {
      ctx.fillStyle = c.color;
      ctx.beginPath();
      ctx.arc(page.width - 24, c.y, 7, 0, Math.PI * 2);
      ctx.fill();
    }
  },
  // DOM over the page; its CSS px are page px
  mount(el, { pageIndex }) {
    const root = createRoot(el);
    root.render(<Avatars page={pageIndex} />);
    return () => root.unmount();
  },
});
```

`mount` runs when a page enters the painted window and its return value when
it leaves, so a long book never has more than a few pages of host DOM.
`refreshLayers()` paints and mounts the layers again after the host's data
changed.

A layer with an `update(element, info)` function is mounted once per page:
where the viewer would mount it again (a page that changed, new marks,
`refreshLayers()`, a zoom) it calls `update` with the same element, and what
the layer built there keeps its state and the keyboard focus.
`space: 'screen'` gives a mount whose CSS px are screen px, for marks of a
fixed size. A press on what a layer mounted is the layer's own, and the
viewer starts no selection from it unless the layer says `passPointer: true`.

## Keyboard and screen readers

- The viewer is a focusable region named by `labels.viewer`; each page is named "Page 3 of 41".
- Page Up and Page Down go a page back and forward, Home and End to the first and last page; Ctrl or ⌘ with + and − zoom (`zoomKeys`).
- With `caret` or `editable` the keys move the caret as in a text field; see [Editing on the page](Integration-Editing-on-the-Page#the-caret-and-its-keys).
- Escape clears the selection; Shift + ← and → move its end a character.
- Each mark is a button over its words, with a name such as "Replacement: young bees", in the tab order; Enter or Space fires `annotationclick`.
- A selection is announced in a live region ("13 characters selected").

`labels` translates all of it:

```js
createViewer(el, {
  document: doc,
  labels: {
    viewer: 'Páginas del libro',
    page: 'Página {n} de {count}',
    selection: '{count} caracteres seleccionados',
    selectionCleared: 'Selección borrada',
    kinds: { replace: 'Sustitución', note: 'Nota' },
  },
});
```

## Look

The viewer adds one small stylesheet. Set these custom properties on the
container or any ancestor:

| Property | Default |
| --- | --- |
| `--pv-background` | `#e8e6e1` |
| `--pv-page-background` | `#fff` |
| `--pv-page-shadow` | a soft two-layer shadow |
| `--pv-selection` | `rgb(47 111 214 / .3)` |
| `--pv-caret`, `--pv-caret-width` | `#111`, `2px` |
| `--pv-focus` | `#2f6fd6` |

## React

```jsx
import { PostextViewer } from 'postext-viewer/react';

function Proofs({ doc, markdown, marks, onComment }) {
  const viewer = useRef(null);
  return (
    <PostextViewer
      ref={viewer}
      document={doc}
      markdown={markdown}
      annotations={marks}
      onSelect={({ range }) => range && onComment(range)}
      onAnnotationClick={({ id }) => openThread(id)}
      style={{ height: '80vh' }}
    />
  );
}
```

Props follow the options and the events (`onSelect`, `onSelectionChange`,
`onCaretChange`, `onSelectionRequest`, `onPointerDown`, `onDoubleClick`,
`onClick`, `onHover`, `onAnnotationClick`, `onPageChange`, `onZoomChange`,
`onScroll`, `onRender`, `onDocumentChange`, `onEdit`, `onError`).
`document`, `markdown`, `annotations`, `zoom`, `layers`, `selection` and the
options `setOptions` takes are applied to the live viewer when they change;
handlers may be new functions on each render. The ref is the viewer's
handle, with every method above. The page editor's component is
`<PageEditor>` of `postext-viewer/editor/react`.

## Without the viewer

A host with its own page display (a canvas it already paints, page images, a
3D book) does not need the viewer: [Text on the page](Integration-Text-on-the-Page)
and [Annotation marks](Integration-Annotation-Marks) give the same geometry and
marks as calls.
