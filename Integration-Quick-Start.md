# Integration: quick start

> Go from an empty project to typeset pages in postext-viewer: install from npm, JSR, or esm.sh, preload fonts and images, save user highlights as durable anchors, and integrate with React, Vue, and strict CSPs.

*Generated from [`docs/integration-quick-start-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-quick-start-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-quick-start), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This quick start walks developers through building a complete page-viewer example from scratch. You will lay out a Markdown chapter into typeset pages and render them inside a web page. When a reader selects words and clicks a button, your app highlights them and saves a durable anchor that survives future text edits. The guide finishes by showing the same integration in React, Vue, and other web frameworks, along with styling and Content Security Policy rules.

**Go from a Markdown chapter to interactive, typeset pages—complete with user highlights that survive edits and persist in your own database.**

In this walkthrough, you will build a complete integration in four steps: lay out a chapter, display its pages in `postext-viewer`, turn a reader's text selection into a highlight, and persist that highlight as a durable anchor so it stays attached even after the manuscript changes. Every API shown here is available in `postext` 1.112.0 and `postext-viewer` 0.10.0.

> **Figure: Core building blocks when integrating Postext in code**
> Start by calling buildDocument() to compute pages, then add the viewer, editor, or PDF exporter you need.
>
> *Start with the core and add only the packages your product requires.*

## Install

Both packages are published to npm and JSR with identical code and matching version numbers. `postext` computes the page layout and answers geometric queries about it; `postext-viewer` renders those pages and reports user interactions. Because `postext-viewer` declares `postext` as a peer dependency, install both together:

```sh
npm install postext postext-viewer
```

| Package | npm | JSR |
| --- | --- | --- |
| Layout engine | `postext` | `@postext/postext` |
| Page viewer | `postext-viewer` | `@postext/viewer` |

```sh
deno add jsr:@postext/postext jsr:@postext/viewer   # Deno
pnpm add jsr:@postext/postext jsr:@postext/viewer   # pnpm 10.9 or later
```

When installing from JSR, import using the JSR package names: `postext/annotate` becomes `@postext/postext/annotate`, and `postext-viewer/react` becomes `@postext/viewer/react`. All code examples in these docs use the npm names. Note that the standalone stylesheet `postext-viewer/styles.css` is published only on npm—the viewer injects the exact same CSS automatically by default (see [Styles and a content security policy](#styles-and-a-content-security-policy)).

**Keep a single copy of the engine.** `postext` holds module-level state—registered resource images, loaded font metadata, and measurement caches—so your application and `postext-viewer` must share the exact same module instance. Avoid `npx jsr add` and `bunx jsr add`, which install `@postext/postext` under a second alias (`@jsr/postext__postext`) that the viewer imports separately, creating two copies. Use the npm packages with npm and Bun; Deno and pnpm deduplicate JSR installs cleanly.

If you are working without a bundler, import directly from esm.sh. Pin both versions and pass `?deps=` on the viewer URL so the browser loads a single shared copy of `postext`:

```js
import { buildDocument } from 'https://esm.sh/postext@1.118.0';
import { textAnchor, resolveAnchor } from 'https://esm.sh/postext@1.118.0/annotate';
import { createViewer } from 'https://esm.sh/postext-viewer@1.118.0?deps=postext@1.118.0';
```

## Show the pages

To display typeset pages, you need a container element with an explicit height and the fonts your design specifies. This example sets body text in EB Garamond and keeps the engine's default heading typeface, Open Sans, loading both from Google Fonts:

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

// Postext measures text using the fonts the browser has loaded.
await Promise.all([
  document.fonts.load('16px "EB Garamond"'),
  document.fonts.load('italic 16px "EB Garamond"'),
  document.fonts.load('bold 16px "Open Sans"'),
]);

const doc = buildDocument({ markdown }, config);
const viewer = createViewer(document.getElementById('pages'), { document: doc, markdown });
```

`buildDocument` typesets the chapter and returns the full layout model: every page, every line on it, and the exact Markdown character offsets each line came from. `createViewer` displays those pages in a scrolling column fitted to the container width (`zoom: 'fit-width'`). It virtualizes rendering—painting only visible pages plus a two-page buffer on either side—so even a book-length manuscript uses only a handful of canvases.

Always pass `markdown` alongside `document`. The viewer uses the source string to extract selected text, detect word boundaries on double-click, and copy clean text to the clipboard.

### Fonts and pictures before painting

Postext measures every word against whatever fonts the browser has ready at layout time. If a web font is still downloading, layout measures a system fallback instead and computes line breaks for the wrong typeface. Always wait for your fonts first.

The snippet above loads specific faces manually with `document.fonts.load`, just like the interactive CodePens in these docs. For real documents where you do not want to list every weight and style by hand, `prepareFonts({ markdown }, config)` automatically loads every face required by your configuration and content (body, headings, lists, and running heads across every weight and slant). Even simpler, `buildDocumentWithFonts(content, config, options)` prepares the fonts, runs layout, and automatically re-lays out if any page ended up triggering an additional face:

```js
import { buildDocumentWithFonts } from 'postext';

const doc = await buildDocumentWithFonts({ markdown }, config);
```

Images work in two stages. Layout only needs dimensions from the document's resource metadata, so `buildDocument` runs without fetching bitmaps. Painting, however, needs the actual image registered under its resource `fileId`—otherwise the viewer draws a gray placeholder box labeled "Image". Register each image before painting:

```js
import { registerResourceImage } from 'postext';

const bytes = await (await fetch('/media/hive.jpg')).blob();
registerResourceImage('hive.jpg', await createImageBitmap(bytes)); // matches the resource's bitmap.fileId
```

If an image or font finishes loading after the viewer has already painted, call `viewer.repaint()`. If a font arrived after *layout* ran, re-run layout and pass the new result to `viewer.setDocument(doc, { markdown })`. For custom font files not declared in CSS, self-contained `.ptx` bundles, and off-thread worker fonts, see [Loading books](Integration-Loading-Books#fonts-and-pictures).

> **Runnable example: Postext · an embeddable page viewer** — Select text on the pages, add a highlight or a note, and list them, with postext-viewer. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/viewer-basics))

## From a selection to a mark

When a reader drags across the page, the viewer reports the selection as a `{ start, end }` range in the source Markdown—counting UTF-16 code units from index 0, front matter included. You can extract the exact selected substring with `markdown.slice(start, end)`.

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

Pick the event that fits your UI: `selectionchange` fires continuously as the user drags and once more when the selection clears, whereas `select` fires once when a selection finishes (pointer release, word double-click, or `Shift` + arrow key). If you want to open a floating toolbar or comment popover after selection completes, listen to `select`.

Each annotation mark has `{ id, kind, range }`, plus optional `color`, `label` (shown on a note's flag), or `text` (replacement or inserted wording for `replace` and `insert`). Supported kinds are `highlight`, `underline`, `strike`, `replace`, `insert`, `note`, and `box`. Calling `setAnnotations` replaces the entire mark list. Use your own record ID for `id`—the viewer hands it right back when a user clicks the mark:

```js
viewer.on('annotationclick', ({ id }) => {
  openRecord(id); // your application's handler
});
```

Every mark is also placed in the keyboard tab order as an accessible button named after its kind and covered words, so pressing `Enter` or `Space` fires `annotationclick` too.

## Keep the mark

Raw `{ start, end }` offsets only stay valid until the text changes. Insert one sentence above a highlight and its offsets immediately point to the wrong words. Instead, save a **text anchor**—capturing the range, the highlighted text itself, and up to 32 characters of surrounding context on each side:

```js
import { textAnchor } from 'postext/annotate';

button.addEventListener('click', async () => {
  if (!selected) return;
  const anchor = textAnchor(markdown, selected);
  // { start, end, text: 'hives at dawn', before: '…', after: '…' }
  const saved = await api.saveHighlight({ chapterId, anchor }); // your backend API
  marks = [...marks, { id: saved.id, kind: 'highlight', range: selected }];
  viewer.setAnnotations(marks);
  viewer.setSelection(null);
});
```

The next time the chapter opens—even after edits—resolve each stored anchor against the current Markdown:

```js
import { resolveAnchor } from 'postext/annotate';

const records = await api.listHighlights(chapterId); // your backend API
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

| Status | What it means | Recommended response |
| --- | --- | --- |
| `exact` | The words are still at the same offsets. | Render the mark as is. |
| `moved` | The words shifted, and context pinpoints their single new location. | Render the mark at the new range, and optionally save the refreshed anchor. |
| `ambiguous` | The words match multiple spots and context cannot distinguish them; `candidates` lists every match. | Prompt the user to pick a location, or list the record without a mark on the page. |
| `orphaned` | The anchored words no longer exist in the chapter. | Show the record in your sidebar or thread without a page mark. |

Because multi-chapter books store one Markdown file per chapter, always save the chapter ID alongside each anchor. When your application applies text edits itself, `applyEdits` updates the Markdown and shifts every other anchor automatically in one pass. See [Anchors and edits](Integration-Anchors-and-Edits) for the full API and a ready-to-use database schema.

## React

`postext-viewer/react` wraps the viewer in a React component. Viewer options map directly to props, and viewer events map to `onSelect`, `onSelectionChange`, `onAnnotationClick`, and so on. Changes to `document`, `markdown`, `annotations`, and `selection` sync directly to the live viewer instance, and event handler props do not need to be memoized.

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

  // Load fonts first, then run layout; discard stale results if inputs change mid-flight.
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
    const saved = await onSave({ chapterId, anchor: textAnchor(markdown, range) }); // your backend API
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

`PostextViewer` creates one viewer instance on mount and destroys it on unmount. Keep `config` referentially stable across renders (as a module constant, state value, or `useMemo`)—passing a fresh object literal on every render re-triggers layout unnecessarily. Attach a `ref` to access every imperative viewer method directly (`goToPage`, `revealAnnotation`, `pageToClient`, and more).

Note that `buildDocumentWithFonts` executes on the main thread. For long manuscripts or live typing previews, offload typesetting to a Web Worker (see [Layout in a worker](Integration-Loading-Books#layout-in-a-worker)).

## Other frameworks

Because `postext-viewer` is framework-agnostic JavaScript that only needs a host DOM element, integrating it into Vue, Svelte, Angular, or custom elements follows the same three-step lifecycle: create the viewer once the container mounts, push updates through its methods, and call `viewer.destroy()` on teardown to clean up DOM nodes, event listeners, and canvases.

```vue
<script setup>
import { onBeforeUnmount, onMounted, useTemplateRef, watch } from 'vue';
import { buildDocumentWithFonts } from 'postext';
import { createViewer } from 'postext-viewer';

const props = defineProps({ markdown: String, config: Object, marks: Array });
const emit = defineEmits(['select']);
const pages = useTemplateRef('pages');
// Keep the viewer in a plain variable rather than reactive state.
let viewer = null;

onMounted(async () => {
  const doc = await buildDocumentWithFonts({ markdown: props.markdown }, props.config);
  if (!pages.value) return; // guard against unmount while layout was running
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

Here are the matching lifecycle hooks across frameworks:

| Framework | Create the viewer in | Destroy it in |
| --- | --- | --- |
| Vue 3 | `onMounted` | `onBeforeUnmount` |
| Svelte | `onMount` | the cleanup function returned by `onMount` |
| Angular | `ngAfterViewInit` | `ngOnDestroy` |
| Web component | `connectedCallback` | `disconnectedCallback` |

Always keep the viewer instance outside your framework's reactivity system. It communicates state changes via events rather than mutated properties, so wrapping it in a reactive proxy adds overhead with zero benefit.

## Styles and a content security policy

The first time a viewer initializes, it injects one lightweight `<style>` tag into the document. Customize its appearance by setting CSS custom properties on the container or any ancestor element:

```css
#pages {
  --pv-background: #ecebe6;      /* canvas backdrop behind the pages */
  --pv-selection: rgb(47 111 214 / .3);
  --pv-focus: #2f6fd6;           /* focus ring for the viewer and each mark */
}
```

For the complete list of CSS variables and class names, see the [Viewer reference](Integration-Viewer-Reference#styles).

If your Content Security Policy blocks inline `<style>` elements, you have two clean options:

- **Pass your CSP nonce**: call `createViewer(el, { document: doc, markdown, nonce })` and the viewer attaches that `nonce` attribute to its injected `<style>` element.
- **Load the stylesheet externally**: include `import 'postext-viewer/styles.css'` (or a `<link>` tag) and pass `injectStyles: false`. If you assemble stylesheets yourself, the exact CSS string is also exported as `viewerStyles`.

Depending on how you load Postext and its assets, configure the matching CSP directives:

| Feature | CSP directive | Why it is needed |
| --- | --- | --- |
| Modules loaded from esm.sh | `script-src https://esm.sh` | Allows importing the engine and viewer directly from esm.sh. |
| Cross-origin layout worker (e.g. esm.sh) | `worker-src blob:` | `createLayoutWorker` boots cross-origin workers via a one-line `blob:` module wrapper. |
| WebAssembly line breaker | `script-src 'wasm-unsafe-eval'` | Enables the fast WebAssembly Knuth–Plass breaker. Without this directive, Postext falls back automatically to the TypeScript implementation with identical line breaks. |
| Web fonts | `font-src`, `style-src` | Permits loading font files and font stylesheets from your font host. |

Because pages render strictly onto `<canvas>` elements, raw Markdown text is never injected into the DOM as HTML.

## Next steps

- Lay out full multi-chapter books, keep them updated during live editing, and run layout in a Web Worker: [Loading books](Integration-Loading-Books).
- Query page coordinates, bounding rectangles, and hit-testing directly without the viewer: [Text on the page](Integration-Text-on-the-Page).
- Design your annotation tables and write accepted edits back into Markdown: [Anchors and edits](Integration-Anchors-and-Edits).
- Explore every annotation mark kind in Canvas and SVG: [Annotation marks](Integration-Annotation-Marks).
- Configure zoom modes, facing-page spreads, custom host layers, keyboard shortcuts, and labels: [The page viewer](Integration-Page-Viewer) and the complete [Viewer reference](Integration-Viewer-Reference).
- Build a reading app with highlighters and notebooks: [Reading apps and other viewers](Integration-Reading-Apps).
- Let users edit directly on typeset pages: [Editing on the page](Integration-Editing-on-the-Page) and [The page editor](Integration-Page-Editor).
- Generate page images, print-ready PDFs, and automated checks on a server: [Server and pipelines](Integration-Server-and-Pipelines).
- Review deployment, caching, and performance checklists before launch: [Production](Integration-Production).

Want runnable code? The Cookbook includes standalone CodePen examples for each step:
[a book in a page viewer](https://postext.dev/en/cookbook/book-in-a-page-viewer.md),
[a selection read as a Markdown range](https://postext.dev/en/cookbook/selection-as-markdown-range.md),
and [highlights from a list of ranges](https://postext.dev/en/cookbook/highlights-from-ranges.md).
