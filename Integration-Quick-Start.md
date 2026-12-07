# Integration: quick start

> From an empty project to laid-out pages in postext-viewer: installing from npm, JSR or esm.sh, loading fonts and pictures before painting, turning a selection into a highlight, storing it as an anchor with textAnchor and finding it again with resolveAnchor, in plain JavaScript, React and other frameworks, with the styles and a content security policy

*Generated from [`docs/integration-quick-start-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-quick-start-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-quick-start), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It builds one small example from the start. A chapter is laid out into pages and shown in a web page. A person selects some words and presses a button, and the words get a coloured mark. The example saves the mark so that it still finds its words after the text is corrected. It ends with the same example in React and in other web frameworks.

**One chapter of Markdown, laid out and shown as pages, with a highlight that a person makes on the page and that the host keeps in its own database.**

The example on this page does four things, in order: it lays a chapter out,
shows the pages in `postext-viewer`, turns a selection into a highlight, and
stores the highlight so that it finds its words again in a later version of
the text. Every name it uses is in `postext` 1.112.0 and `postext-viewer`
0.10.0.

## Install

The two packages are on npm and on JSR, with the same code and the same
version numbers. `postext` lays the text out and answers questions about the
pages; `postext-viewer` shows the pages and reports what a person does on
them. The viewer lists `postext` as a peer dependency, so install both.

```sh
npm install postext postext-viewer
```

| Package | npm | JSR |
| --- | --- | --- |
| The engine | `postext` | `@postext/postext` |
| The viewer | `postext-viewer` | `@postext/viewer` |

```sh
deno add jsr:@postext/postext jsr:@postext/viewer   # Deno
pnpm add jsr:@postext/postext jsr:@postext/viewer   # pnpm 10.9 or later
```

From JSR the import names are the JSR names: `postext/annotate` becomes
`@postext/postext/annotate`, `postext-viewer/react` becomes
`@postext/viewer/react`. The examples on these pages use the npm names. The
stylesheet file `postext-viewer/styles.css` is only on npm; the viewer adds
the same styles itself (see [Styles and a content security policy](#styles-and-a-content-security-policy)).

The engine keeps some state per copy of the module: the pictures registered
for painting, the fonts it has seen, its measurement caches. The host and
the viewer must use the same copy. `npx jsr add` and `bunx jsr add` install
`@postext/postext` under a second name (`@jsr/postext__postext`), which the
viewer imports, and that gives two copies. With npm and Bun, install the npm
packages; Deno and pnpm install one copy from JSR.

Without a bundler, import the modules from esm.sh. Pin both versions, and
pin the viewer's copy of the engine to the same one with `?deps=`, so that
the page loads one copy:

```js
import { buildDocument } from 'https://esm.sh/postext@1.112.0';
import { textAnchor, resolveAnchor } from 'https://esm.sh/postext@1.112.0/annotate';
import { createViewer } from 'https://esm.sh/postext-viewer@0.10.0?deps=postext@1.112.0';
```

## Show the pages

The page needs a container with a height, and the fonts the design names.
This example sets the body in EB Garamond and leaves the headings in the
engine's default heading family, Open Sans; both come from Google Fonts.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400;0,700;1,400&family=Open+Sans:wght@600;700&display=swap">

<div id="pages" style="height: 80vh"></div>
<button id="highlight" disabled>Highlight</button>
```

```js
import { buildDocument } from 'postext';
import { createViewer } from 'postext-viewer';

const markdown = '# The apiary\n\nThe keeper walked the hives at dawn, lifting each lid with care.';

const config = {
  page: { width: { value: 120, unit: 'mm' }, height: { value: 170, unit: 'mm' } },
  bodyText: { fontFamily: 'EB Garamond', fontSize: { value: 11, unit: 'pt' }, lineHeight: { value: 15, unit: 'pt' } },
};

// Postext measures text with the fonts the browser has loaded.
await Promise.all([
  document.fonts.load('16px "EB Garamond"'),
  document.fonts.load('italic 16px "EB Garamond"'),
  document.fonts.load('bold 16px "Open Sans"'),
]);

const doc = buildDocument({ markdown }, config);
const viewer = createViewer(document.getElementById('pages'), { document: doc, markdown });
```

`buildDocument` lays the text out and returns the document: its pages, each
line on them, and for every line the offsets of the Markdown it came from.
`createViewer` shows the pages in a scrolling column, fitted to the
container's width (`zoom: 'fit-width'`). It paints only the pages in view
and two on each side, so a long book costs a few pages of canvas.

Pass `markdown` to the viewer as well as the document. The viewer reads the
selected text from it, finds the word under a double click in it, and puts
it on the clipboard when the person copies.

### Fonts and pictures before painting

The layout measures every word with the faces the browser has loaded when it
runs. A face that is still loading is measured as a fallback font, and the
pages break their lines for that font. Load the faces first.

The example above names each face with `document.fonts.load`, as the pens of
these pages do. `prepareFonts({ markdown }, config)` of `postext` does the
same for every face the settings and the text ask for (body, headings,
lists, running heads, in each weight and slant), and
`buildDocumentWithFonts(content, config, options)` prepares the faces, lays
the text out, and lays it out again if the pages turned out to use a face
that was not there:

```js
import { buildDocumentWithFonts } from 'postext';

const doc = await buildDocumentWithFonts({ markdown }, config);
```

Pictures are painted from images the host registers under the `fileId` its
resources name. The layout reads a picture's size from its resource and
needs no image; the painting needs it, and paints a grey box marked "Image"
in its place without it. Register each picture before the viewer paints:

```js
import { registerResourceImage } from 'postext';

const bytes = await (await fetch('/media/hive.jpg')).blob();
registerResourceImage('hive.jpg', await createImageBitmap(bytes)); // the resource's bitmap.fileId
```

A picture or a face that arrives after the pages were painted needs
`viewer.repaint()`. A face that arrives after the layout needs a new layout
and `viewer.setDocument(doc, { markdown })`. [Loading books](Integration-Loading-Books#fonts-and-pictures)
has the whole story: font files the page does not declare, bundles that
carry their own fonts and pictures, and fonts in a layout worker.

> **Runnable example: Postext · an embeddable page viewer** — Select text on the pages, add a highlight or a note, and list them, with postext-viewer. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/viewer-basics))

## From a selection to a mark

The viewer reports the selection as a range of the Markdown,
`{ start, end }`. The offsets count UTF-16 code units in the string the
document was laid out from, the front matter included. A range read from
the viewer can be cut out of the Markdown with `markdown.slice(start, end)`.

```js
let selected = null;
const button = document.getElementById('highlight');

viewer.on('selectionchange', ({ range, text }) => {
  selected = range; // null when nothing is selected
  button.disabled = !range;
});

let marks = [];

button.addEventListener('click', () => {
  if (!selected) return;
  marks = [...marks, { id: crypto.randomUUID(), kind: 'highlight', range: selected }];
  viewer.setAnnotations(marks);
  viewer.setSelection(null);
});
```

`selectionchange` fires while the person drags, and once more when the
selection is cleared. `select` fires once, when a selection is made: the
pointer is released, a word is double clicked, Shift and an arrow key move
its end. A host that opens a form for each selection listens to `select`.

A mark is `{ id, kind, range }`, with an optional `color`, `label` (the text
in a note's flag) or `text` (the new words of a `replace` or an `insert`).
The kinds are `highlight`, `underline`, `strike`, `replace`, `insert`,
`note` and `box`. `setAnnotations` replaces the whole list. The `id` is the
host's own: the viewer gives it back when the person presses the mark.

```js
viewer.on('annotationclick', ({ id }) => {
  openRecord(id); // the host's own code
});
```

Each mark is also a button in the keyboard's tab order, named after its kind
and its words, and Enter or Space on it fires `annotationclick` too.

## Keep the mark

A range is only right for the text it was read from. When the author
changes a sentence before it, its offsets point at other words. Store an
anchor instead: the range, the words it covered and up to 32 characters on
each side.

```js
import { textAnchor } from 'postext/annotate';

button.addEventListener('click', async () => {
  if (!selected) return;
  const anchor = textAnchor(markdown, selected);
  // { start, end, text: 'hives at dawn', before: '…', after: '…' }
  const saved = await api.saveHighlight({ chapterId, anchor }); // the host's own API
  marks = [...marks, { id: saved.id, kind: 'highlight', range: selected }];
  viewer.setAnnotations(marks);
  viewer.setSelection(null);
});
```

When the chapter is opened again, possibly in a later version, each anchor
is looked for in the Markdown as it is now:

```js
import { resolveAnchor } from 'postext/annotate';

const records = await api.listHighlights(chapterId); // the host's own API
const lost = [];
marks = [];
for (const record of records) {
  const found = resolveAnchor(markdown, record.anchor);
  if (found.status === 'exact' || found.status === 'moved') {
    marks.push({ id: record.id, kind: 'highlight', range: { start: found.start, end: found.end } });
  } else {
    lost.push({ record, found }); // 'ambiguous' (with candidates) or 'orphaned'
  }
}
viewer.setAnnotations(marks);
```

| Status | Means | The host |
| --- | --- | --- |
| `exact` | The words are where they were. | Shows the mark. |
| `moved` | The words are elsewhere, at the one place where they fit with their context. | Shows the mark, and may store the new offsets. |
| `ambiguous` | The words fit at several places and the context does not tell them apart. `candidates` lists them. | Asks the person, or shows the record without a mark. |
| `orphaned` | The words are no longer in the text. | Shows the record without a mark. |

A book has one Markdown file per chapter, and the offsets count in one of
them, so the host stores the chapter beside each anchor. When the host
itself changes the text, `applyEdits` writes the change and moves every
other anchor with it. [Anchors and edits](Integration-Anchors-and-Edits) has
both, and a storage schema.

## React

`postext-viewer/react` has the viewer as a component. Its props are the
viewer's options, and its events are props named `onSelect`,
`onSelectionChange`, `onAnnotationClick` and so on. `document`, `markdown`,
`annotations` and `selection` are applied to the live viewer when they
change; the handlers may be new functions on every render.

```jsx
import { useEffect, useState } from 'react';
import { buildDocumentWithFonts } from 'postext';
import { textAnchor, resolveAnchor } from 'postext/annotate';
import { PostextViewer } from 'postext-viewer/react';

function marksFrom(markdown, records) {
  return records.flatMap((record) => {
    const found = resolveAnchor(markdown, record.anchor);
    return found.status === 'exact' || found.status === 'moved'
      ? [{ id: record.id, kind: 'highlight', range: { start: found.start, end: found.end } }]
      : [];
  });
}

export function ChapterPages({ chapterId, markdown, config, records, onSave }) {
  const [doc, setDoc] = useState(null);
  const [range, setRange] = useState(null);
  const [marks, setMarks] = useState([]);

  // Fonts first, then the layout. A newer text makes the older result stale.
  useEffect(() => {
    let current = true;
    buildDocumentWithFonts({ markdown }, config).then((next) => {
      if (current) setDoc(next);
    });
    return () => {
      current = false;
    };
  }, [markdown, config]);

  useEffect(() => setMarks(marksFrom(markdown, records)), [markdown, records]);

  async function highlight() {
    const saved = await onSave({ chapterId, anchor: textAnchor(markdown, range) }); // the host's own API
    setMarks((list) => [...list, { id: saved.id, kind: 'highlight', range }]);
    setRange(null);
  }

  if (!doc) return <p>Laying out the pages…</p>;
  return (
    <>
      <button disabled={!range} onClick={highlight}>Highlight</button>
      <PostextViewer
        document={doc}
        markdown={markdown}
        annotations={marks}
        selection={range}
        onSelectionChange={(e) => setRange(e.range)}
        style={{ height: '80vh' }}
      />
    </>
  );
}
```

The component makes the viewer once, when it mounts, and destroys it when
it unmounts. Keep `config` the same object between renders (a constant, a
state, a `useMemo`): a new object each render lays the chapter out again. A
`ref` on the component is the viewer itself, with every method of
`createViewer`'s result (`goToPage`, `revealAnnotation`, `pageToClient`…).

`buildDocumentWithFonts` runs on the page's main thread. For a long chapter,
or one that changes as a person types, lay it out in a worker (see
[Layout in a worker](Integration-Loading-Books#layout-in-a-worker)).

## Other frameworks

The viewer is plain JavaScript and needs only an element. In Vue, Svelte,
Angular or any other framework, make it in the hook that runs once the
element is in the document, pass changes to it through its methods, and
destroy it in the hook that runs when the component goes away.
`viewer.destroy()` removes its elements, its listeners and its canvases.

```vue
<script setup>
import { onBeforeUnmount, onMounted, useTemplateRef, watch } from 'vue';
import { buildDocumentWithFonts } from 'postext';
import { createViewer } from 'postext-viewer';

const props = defineProps({ markdown: String, config: Object, marks: Array });
const emit = defineEmits(['select']);
const pages = useTemplateRef('pages');
// A plain variable: the viewer is not reactive state.
let viewer = null;

onMounted(async () => {
  const doc = await buildDocumentWithFonts({ markdown: props.markdown }, props.config);
  if (!pages.value) return; // unmounted while the layout ran
  viewer = createViewer(pages.value, { document: doc, markdown: props.markdown, annotations: props.marks });
  viewer.on('select', ({ range }) => emit('select', range));
});

watch(() => props.marks, (marks) => viewer?.setAnnotations(marks));
watch(() => [props.markdown, props.config], async () => {
  const doc = await buildDocumentWithFonts({ markdown: props.markdown }, props.config);
  viewer?.setDocument(doc, { markdown: props.markdown });
});

onBeforeUnmount(() => {
  viewer?.destroy();
  viewer = null;
});
</script>

<template>
  <div ref="pages" style="height: 80vh"></div>
</template>
```

The same three steps, by framework:

| Framework | Make the viewer in | Destroy it in |
| --- | --- | --- |
| Vue 3 | `onMounted` | `onBeforeUnmount` |
| Svelte | `onMount` | the function `onMount` returns |
| Angular | `ngAfterViewInit` | `ngOnDestroy` |
| Web component | `connectedCallback` | `disconnectedCallback` |

Keep the viewer out of the framework's reactive state. The viewer reports
its changes through its events, not through its properties, so a proxy
around it gains nothing.

## Styles and a content security policy

The viewer adds one small stylesheet to the document, in a `<style>` element,
the first time a viewer is made. The look is set with custom properties on
the container or any ancestor:

```css
#pages {
  --pv-background: #ecebe6;      /* behind the pages */
  --pv-selection: rgb(47 111 214 / .3);
  --pv-focus: #2f6fd6;           /* the focus ring of the viewer and of each mark */
}
```

The full list of properties and classes is in the [Viewer reference](Integration-Viewer-Reference#styles).

A page whose content security policy refuses inline styles has two ways:

- give the viewer the policy's nonce: `createViewer(el, { document: doc, markdown, nonce })`, and the `<style>` element carries it;
- or load the stylesheet as a file and tell the viewer not to add it: `import 'postext-viewer/styles.css'` (or a `<link>` to it), with `injectStyles: false`. The same text is the export `viewerStyles`, for a host that writes its own stylesheet.

The rest of the policy follows what the page loads:

| What | Directive | Why |
| --- | --- | --- |
| Modules from esm.sh | `script-src https://esm.sh` | The engine and the viewer are imported from there. |
| A layout worker started from esm.sh or another origin | `worker-src blob:` | `createLayoutWorker` starts a worker on another origin through a one-line module in a `blob:` URL that imports it. |
| The line breaker | `script-src 'wasm-unsafe-eval'` | Paragraphs are broken by a WebAssembly module. Without it the TypeScript breaker answers, with the same breaks. |
| Web fonts | `font-src`, `style-src` | The font files, and the stylesheet that declares them, from wherever the host serves them. |

The pages are painted on canvas elements; no text of the Markdown is ever
written into the page as HTML.

## Next steps

- To lay a whole book out, keep it laid out as people write, and run the layout off the page's main thread: [Loading books](Integration-Loading-Books).
- To read where a range lies on a page, or what is under a point, without the viewer: [Text on the page](Integration-Text-on-the-Page).
- To design the tables that keep comments and to write accepted changes into the text: [Anchors and edits](Integration-Anchors-and-Edits).
- For every kind of mark, as canvas or SVG: [Annotation marks](Integration-Annotation-Marks).
- For the viewer's zoom, facing pages, host layers, keyboard and labels: [The page viewer](Integration-Page-Viewer), and every option and event in the [Viewer reference](Integration-Viewer-Reference).
- For a reading app's highlighter and notebook: [Reading apps and other viewers](Integration-Reading-Apps).
- To let people write on the pages: [Editing on the page](Integration-Editing-on-the-Page) and [The page editor](Integration-Page-Editor).
- For page images, PDFs and checks on a server: [Server and pipelines](Integration-Server-and-Pipelines).
- Before going live: [Production](Integration-Production).

The Cookbook has a runnable version of each step, each with its own CodePen:
[a book in a page viewer](https://postext.dev/en/cookbook/book-in-a-page-viewer.md),
[a selection read as a Markdown range](https://postext.dev/en/cookbook/selection-as-markdown-range.md)
and [highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md).
