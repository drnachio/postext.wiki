# Integration: the page editor

> Turn a Postext viewer into a live Markdown page editor: createPageEditor options, events, and methods, the PageEditor React component, undo history (createHistory, groupOf), instant main-thread layout ahead (createLayoutAhead, ahead, partial canvas painting), saving strategies, multi-chapter books, and measured keystroke timings

*Generated from [`docs/integration-page-editor-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-page-editor-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-page-editor), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is for developers adding direct on-page editing to an application that stores book chapters as Markdown. You hand the ready-made editor a chapter and its design settings, and it emits updated Markdown on every keystroke so your app can save it wherever it keeps documents. Built-in undo and redo history plus instant main-thread layout ahead let most typed characters appear on the page before the next screen refresh. The guide closes with real keystroke timings measured across chapters of different lengths and layouts.

**`createPageEditor` turns a Postext viewer into a live, typeset Markdown editor: authors click and type directly on the laid-out pages, while Postext reflows every edit and hands the updated Markdown back to your application.**

```sh
npm install postext postext-viewer
```

```js
import { createPageEditor } from 'postext-viewer/editor';

const editor = await createPageEditor(document.getElementById('pages'), {
  markdown,
  config,
  fonts: { resolve: (family, weight, style) => fontFileUrl(family, weight, style) },
});

editor.on('change', ({ markdown }) => store.keep(markdown)); // persist in your own store
```

Those ten lines wire up a complete on-page editor for any Markdown-backed app: click-to-place caret, arrow navigation, typing, Enter and Backspace, accents and IME composition, copy/paste, bold and italic shortcuts, undo/redo history, and background Web Worker layout. Under the hood, it composes the primitives from [Editing on the page](Integration-Editing-on-the-Page)—an `editable` viewer, `applyEdit`, an undo stack, and `createLayoutAhead` from `postext`.

> **Runnable example: Postext · writing on the page** — Click on a page and write: a page editor over a chapter's Markdown, with postext-viewer. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/page-editor))

## Creating an editor

`createPageEditor(element, options)` returns a Promise that resolves to an editor handle. Before resolving, it loads fonts on the page and in its worker (unless you supply a custom `layout` function), runs the initial layout with `editing: true`, and mounts an `editable` viewer inside `element`. If font loading or the first layout fails, the Promise rejects and any worker created by the editor is automatically terminated.

Because the viewer fills its container, give `element` an explicit height (fixed pixels, a flex child, or a CSS grid track). Import the viewer's stylesheet the same way as for any viewer—see [The page viewer](Integration-Page-Viewer#look).

| Option | Default | What it does |
| --- | --- | --- |
| `markdown` | Required | The chapter's initial Markdown source. |
| `config` | Required | The chapter's design configuration. |
| `resources` | None | Figures and tables referenced by the chapter, in the same format as `buildDocument`. |
| `fonts` | None | Options forwarded to `prepareFonts` in `postext` (such as a `resolve` callback for undeclared faces or extra `faces` to load). The editor loads fonts on the page and transfers them to the worker before the first layout, after `setConfig`, and whenever the user types a character not previously seen in the chapter (in case it belongs to another font slice). Ignored when `layout` is provided. |
| `worker` | Editor starts its own | An existing layout worker from `createLayoutWorker` (`postext/worker`) that you want to share. Calling `destroy()` terminates an editor-owned worker, but leaves a host-provided worker running. |
| `layout` | None | `(content, config) => document` (sync or async): your own layout function in place of the built-in worker. `content` is `{ markdown, resources, editing: true }`. Synchronous returns render immediately. |
| `ahead` | `true` | Set to `false` to disable instant main-thread layout ahead so every keystroke waits for the full worker layout. See [Layout ahead](#layout-ahead). |
| `viewer` | None | Additional viewer options (zoom, labels, layers, `spread`, `composition`, `inputSurface`, etc.), excluding `document`, `markdown`, `editable`, and `controlledSelection`, which the editor manages itself. |
| `syntax` | `'text'` | How typed and pasted plain text is interpreted by `applyEdit`: `'text'` escapes Markdown syntax characters, while `'markdown'` inserts them verbatim. |
| `parse` | None | Custom Markdown parser options passed through to `applyEdit`'s `parse` parameter when your layout differs from defaults. |
| `onEdit` | None | Interceptor invoked before every edit, including undo and redo; calling `preventDefault()` cancels the edit and leaves the text unchanged. |
| `historyGroupMs` | 1000 | Maximum pause (in milliseconds) before consecutive typing or deleting starts a new undo step. See [History](#history). |
| `historyLimit` | 500 | Maximum number of undo steps retained; older entries are dropped first. |

The resolved editor handle exposes:

| Member | Description |
| --- | --- |
| `viewer` | The underlying `postext-viewer` instance (zoom, layers, marks, events). Note that `viewer.caret` reflects the pages currently painted, which may lag behind `editor.selection` by an edit while a worker layout is in flight. |
| `markdown` | The current Markdown string. |
| `selection` | Current selection in `markdown` as `{ anchor, focus, affinity }`, or `null` until a caret has been placed. |
| `canUndo`, `canRedo` | Booleans indicating whether an undo or redo step is available. |
| `apply(edit)` | Applies a programmatic edit using the same shape as user input: `{ inputType, range?, text?, dataTransfer? }`. Defaults `range` to the current selection. Returns `false` if nothing changed or if neither `range` nor a selection exists. |
| `undo()`, `redo()` | Steps backward or forward in undo history; returns `false` when nothing can be undone or redone. |
| `setMarkdown(markdown, options?)` | Replaces the document text (for loading a file or applying an external update). `selection` sets the new caret (if omitted, the current caret is remapped across the diff); `history` defaults to `'reset'` (clears history) or `'keep'` (pushes the change as an undoable step). |
| `setConfig(config, resources?)` | Re-lays out the current text with a new configuration (and optional new resources). Any newly required fonts load first. Undo history is preserved. |
| `settled()` | Returns a Promise that resolves once the rendered pages catch up with the latest text (or if layout errors or the editor is destroyed). |
| `on(type, handler)` | Subscribes to `change`, `layout`, or `error` events; returns an unsubscribe function. |
| `destroy()` | Unmounts the viewer, terminates an editor-owned worker, removes all listeners, and resolves any pending `settled()` promises. |

| Event | Payload | When it fires |
| --- | --- | --- |
| `change` | `markdown`, `selection`, `inputType`, `map` | Immediately after any text mutation—typing, undo/redo (`historyUndo`, `historyRedo`), or `setMarkdown` (`inputType: 'set'`)—inside the keystroke's own task, before layout runs. |
| `layout` | `document`, `markdown` | Once a layout finishes matching the latest text and the pages have painted it. |
| `error` | `error` | When font loading or layout fails. The current text is preserved, and the next edit retries layout automatically. |

Full TypeScript definitions (`PageEditorOptions`, `PageEditorEvents`, `PageEditorChange`) are documented in the [Viewer reference](Integration-Viewer-Reference#the-page-editor).

The editor's `markdown` string is always the source of truth, while the painted pages catch up asynchronously—at most an edit or two behind during fast typing. If a user clicks on pages that are still catching up, the editor automatically remaps the clicked caret position forward onto the current text.

### A toolbar and a caret from code

Toolbar buttons dispatch edits using the same `inputType` names as keyboard shortcuts. Return focus to the viewer afterward so the author can keep typing immediately:

```js
bold.addEventListener('click', () => {
  editor.apply({ inputType: 'formatBold' }); // toggles bold on the selection, just like ⌘B / Ctrl+B
  editor.viewer.element.focus();
});

// Insert a word at a specific Markdown offset
editor.apply({ inputType: 'insertText', range: { start: 120, end: 120 }, text: 'apiary' });

// Move the caret programmatically once pages reflect the text
editor.viewer.setCaret(120);
```

Copy and paste preserves inline formatting automatically: copying from a Postext page puts `text/markdown` on the clipboard, which the editor pastes as Markdown, while text copied from external apps pastes as escaped plain text.

### Refusing edits

Use `onEdit` to inspect or block edits before they take effect—for example, to protect locked regions of a chapter:

```js
const editor = await createPageEditor(el, {
  markdown,
  config,
  onEdit(e) {
    if (locked.some((r) => e.range.start < r.end && e.range.end > r.start)) e.preventDefault();
  },
});
```

Keep `locked` in sync as the document changes by remapping each range through every `change` event's `map` using `mapOffset(map, offset)` from `postext/annotate`.

### A worker or a layout of the host's

Share your own layout worker across multiple views, or supply a synchronous `layout` function for short documents:

```js
import { buildDocument } from 'postext';
import { createLayoutWorker } from 'postext/worker';

// Reuse a shared layout worker owned by your app
const worker = createLayoutWorker();
const editor = await createPageEditor(el, { markdown, config, fonts, worker });

// Or run layout synchronously on the main thread for short texts
const small = await createPageEditor(el, {
  markdown,
  config,
  layout: (content, config) => buildDocument(content, config),
});
```

With a shared `worker`, the editor assigns its own `tapesKey` so incremental builds reuse prior checkpoints. With a custom `layout` function, your application is responsible for loading fonts beforehand—and remember that synchronous main-thread layout blocks UI interaction for its duration.

### Other frameworks

Because `createPageEditor` is asynchronous, a component can unmount before the Promise resolves. Guard against that with a local flag when integrating with Vue, Svelte, Angular, or vanilla lifecycle hooks:

```js
let editor = null;
let gone = false;

// on mount (Vue's onMounted, Svelte's onMount, Angular's ngAfterViewInit)
createPageEditor(el, { markdown, config, fonts }).then((made) => {
  if (gone) made.destroy();
  else editor = made;
});

// on unmount (onBeforeUnmount, onDestroy, ngOnDestroy)
gone = true;
editor?.destroy();
```

## React

`<PageEditor>` lives in its own subpath, `postext-viewer/editor/react`, separate from `postext-viewer/react` so read-only apps using `<PostextViewer>` never bundle the layout worker:

```jsx
import { useRef, useState } from 'react';
import { PageEditor } from 'postext-viewer/editor/react';

function Chapter({ initial, config, fonts, onSave }) {
  const text = useRef(initial);
  const [words, setWords] = useState(0);
  return (
    <>
      <PageEditor
        markdown={initial}
        config={config}
        fonts={fonts}
        onChange={({ markdown }) => { text.current = markdown; onSave(markdown); }}
        onLayout={() => setWords(count(text.current))}
        style={{ height: '80vh' }}
      />
      <p>{words} words</p>
    </>
  );
}
```

Here, `count` and `onSave` are your application's own helpers.

`<PageEditor>` accepts every option of `createPageEditor` plus `className`, `style`, `onChange`, `onLayout`, `onError`, and `onReady(editor)` (called once the editor mounts and finishes its first layout). Passing a `ref` gives you the editor handle (`null` until ready). The wrapper element uses `position: relative` and requires an explicit height.

Keep four React patterns in mind:

- **One-time initialization.** The editor is created once using the initial render's options; later changes to `fonts`, `worker`, `layout`, `viewer`, `onEdit`, and other startup options are ignored. Event handlers (`onChange`, `onLayout`, `onError`) are read dynamically, so inline closures are safe.
- **Don't feed `onChange` back into `markdown` state.** Passing a new `markdown` prop that differs from the editor's current text calls `setMarkdown` and resets undo history. Treat `markdown` as the initial chapter value (or an external reload). Even though echoing `onChange` back produces an equal string and skips `setMarkdown`, the extra React render steals a frame from the keystroke—see [Saving](#saving).
- **Memoize `config` and `resources`.** Passing a new `config` or `resources` object reference triggers `setConfig`. Store them in state or `useMemo` so unrelated renders do not trigger unnecessary relayouts.
- **Update UI state in `onLayout`, not `onChange`.** Re-rendering React state (word counts, dirty badges) in `onLayout` keeps typing latency razor-sharp.

## History

The editor maintains its own undo and redo stack, wired to ⌘Z / Ctrl+Z, Shift+⌘Z / Shift+Ctrl+Z, Ctrl+Y, and the `undo()` / `redo()` methods. Every history entry records both the Markdown and the selection before and after the edit, restoring the exact caret position on undo.

Continuous bursts of typing or deleting coalesce into a single undo step. `groupOf(inputType)` maps each input type to its coalescing group:

| `inputType` | Group |
| --- | --- |
| `insertText` | `'type'` |
| `insertCompositionText`, `insertFromComposition` | `'compose'` |
| `deleteContentBackward` | `'back'` |
| `deleteContentForward` | `'forward'` |
| Everything else: Enter, line break, paste, cut, word/line deletion, bold, italic, `'set'` | `null` (always its own step) |

A new edit merges into the current step only when all four conditions hold:

- Both edits share the same non-`null` group.
- Nothing has been undone since that step.
- The edit starts from the exact text and caret position left by the previous edit.
- No more than `historyGroupMs` (default 1000 ms) has elapsed since the last edit in the step—except IME compositions, which stay in one step regardless of duration.

In practice, typing a phrase without pausing forms one step, a burst of Backspaces forms a second, and resuming typing starts a third. Committing an IME composition seals its step, while cancelling a composition back to its starting text leaves no entry at all. Moving the caret, undoing, or setting text externally also seals the open step.

Calling `setMarkdown(next)` resets history by default. Pass `setMarkdown(next, { history: 'keep' })` to record the replacement as a single undoable step—useful when applying an external or collaborative edit that the author should be able to undo past.

### A history for a host's own loop

If you wire up the editing loop yourself ([Editing on the page](Integration-Editing-on-the-Page)), import `createHistory` and `groupOf` directly from `postext-viewer/editor`:

```js
import { createHistory } from 'postext-viewer/editor';
import { applyEdit } from 'postext-viewer/markdown';

const history = createHistory({ groupMs: 1000, limit: 500 });
let text = markdown;

viewer.on('edit', (e) => {
  let next = null;
  if (e.inputType === 'historyUndo') next = history.undo();
  else if (e.inputType === 'historyRedo') next = history.redo();
  else {
    const done = applyEdit(text, e);
    if (!done) return;
    next = { markdown: done.markdown, selection: done.selection };
    history.push({ markdown: text, selection: e.selection }, next, e.composing ? 'insertCompositionText' : e.inputType, Date.now());
  }
  if (!next) return;
  text = next.markdown;
  viewer.setDocument(layOut(text), { markdown: text, caret: next.selection, reveal: 'caret' });
});

// Seal the current step whenever the author moves the caret manually.
viewer.on('caretchange', ({ source }) => {
  if (source !== 'api') history.seal();
});
```

`push(before, after, inputType, now)` records an edit; `undo()` and `redo()` return `{ markdown, selection }` (or `null`); `seal()` closes the active coalescing group; and `clear()` empties the stack. Both `createHistory` and `groupOf` are pure functions with no browser dependencies.

## Layout ahead

Re-laying out an entire chapter in a worker takes longer than a single 16 ms screen frame on all but the shortest chapters. Yet most keystrokes don't change pagination at all: typing or deleting a letter inside a paragraph usually leaves it with the exact same number of lines and height. For those edits, the page editor lays out just the affected paragraph synchronously on the main thread and paints it within the keystroke's own frame. The worker's full build follows right behind to confirm the result, and any worker result older than what is already painted is discarded.

This mechanism is powered by `createLayoutAhead` in `postext`. Crucially, it never approximates or guesses: it runs a minimal slice of the Markdown (the edited paragraph, its enclosing fences, and the preceding block) through the real layout engine, and accepts the forecast only when the pre-edit slice matches the document's existing lines identically and the post-edit slice keeps the same line count and height. Across automated checks on every showcase book, the user guide, and the Cookbook's composed recipes, no forecast ever diverged from the full build.

### What is laid out ahead

- **In-place character edits:** Typing or deleting a character that keeps the paragraph's line count and height re-lays out only that paragraph and repaints its bounding box. Even paragraphs stretched or tightened by a column-balancing lever are re-broken with that exact line-count adjustment intact.
- **Enter, line breaks, and paragraph joins** (Backspace at the start of a paragraph, Delete at the end of the previous one): When the affected paragraphs sit cleanly inside one column that still has room for what follows, those paragraphs re-lay out locally and the rest of the column shifts up or down.
- **Pastes and drops:** Handled by the same local-column path whenever they fit.
- **Edits that outgrow the paragraph or column:** An Enter or join that pushes lines across a column or page boundary (or pulls them back); a character that adds or removes a line, sits inside a balancing-lever paragraph that may shift, or alters how a column's final line ends; or any edit inside a heading (including trailing spaces) or an exercise (statement, options, matching pairs, or word bank). When the chapter's full build fits inside the time budget, these run as a full main-thread build matching the worker's output. The fast paragraph path is always attempted first, so ordinary keystrokes never pay the full-build cost.

A main-thread full build only runs if it can match the worker byte for byte. If a chapter contains math formulas or music notation, the worker initializes those engines up front; the main-thread forecast lazily initializes them the first time an edit would need them, falling back to the worker until they are ready.

### The time budget

Main-thread full builds run only when they fit inside a frame budget (14 ms by default, leaving headroom for painting inside the same 60 Hz frame). Postext measures full-build speed during browser idle time and permits a main-thread full build only when the median time per page (multiplied by the chapter's page count) fits within the budget. Builds taken before math or music engines initialize—and the build that initializes them—are excluded from timing so measurements start fresh once engines are warm. If a chapter initially exceeds the budget, Postext re-measures it periodically during idle time with exponential backoff, so a slow initial JIT pass does not permanently disable it. Any keystroke whose estimated build exceeds the budget is declined immediately and waits cleanly for the worker.

Idle calibration builds are also diffed against the currently rendered worker document. If the main thread produces any discrepancy against the worker, main-thread full builds are paused for that document and rechecked on each new document (and every two seconds while idle).

Because only changed pages repaint, the confirming worker layout that arrives afterward repaints nothing. Forecast whole builds also skip diagnostic-only passes (see [The document a forecast answers](#the-document-a-forecast-answers)).

### When a key waits

A keystroke waits for the worker whenever:

- the painted pages are already behind the text, a `setConfig` relayout is running, or new fonts are loading (for example, a newly typed character from another font slice); or
- the forecast declines it for one of the reasons below:

| `refused` | Reason |
| --- | --- |
| `'edit'` | The edit touches front matter or contains a carriage return. |
| `'paragraph'` | The edit is outside a normal flow paragraph, list item, or block quote—or is in a heading or exercise when whole builds are disabled (`budget: 0`). |
| `'lever'` | The edit is in a paragraph adjusted a line longer or shorter by column balancing and either does not reproduce identically alone or loses that adjustment after the edit; or it changes whether another paragraph can accept a balancing lever. Returned only when whole builds are disabled (`budget: 0`). |
| `'alone'` | The paragraph cannot be isolated identically—for example, it wraps around an image, sits in a composed-page frame, or depends on surrounding chapter state. |
| `'structure'` | The edit changes the block's Markdown structure (such as typing `#` or `-` at the start of a line), or splits/joins inside a list whose subsequent items renumber. |
| `'lines'` | The edit changes the paragraph's line count or line height when whole builds are disabled. |
| `'column'` | The edit changes how a column-ending line breaks or moves a footnote call to another column when whole builds are disabled. |
| `'pages'` | An Enter or join shifts lines across a column or page boundary, or sits on a page with floats, footnotes, or margin numbers when whole builds are disabled (`budget: 0`). |
| `'budget'` | The edit requires a whole build (column-crossing Enter/join, line-count change, heading, or exercise), and either no whole build has been timed yet, recent timings exceed the budget, the last idle check differed from the worker, or required math/music engines are not ready on the main thread. |

Edits in the final row run as main-thread whole builds whenever the budget allows; they return `'budget'` when over budget, and only return the narrower column or paragraph codes when whole builds are disabled (`budget: 0`).

Comic lettering and table cells are never laid out ahead.

### Before the first key

Whenever the author places the caret in a paragraph (and after each layout settles), the editor warms that paragraph during idle time by calling `ahead.edit` with a no-op edit. That pre-populates caches and calibrates whole-build timings so the very first keystroke is just as fast as every keystroke after it. The editor also requests the animation frame for painting before running layout ahead, ensuring the very next screen refresh picks up the newly painted letter.

Pass `ahead: false` to disable layout ahead entirely so every keystroke waits for the worker.

### Painting only what changed

A successful forecast returns both the updated `VDTDocument` and a list of dirty regions (`paint: [{ pageIndex, box }]`, in page coordinates). Passing `paint` to `viewer.setDocument` repaints only those regions on top of existing page bitmaps without diffing whole pages. To guarantee pixel-exact output with zero clipping artifacts, the page renders onto a reusable offscreen scratch canvas (one per browser tab) and copies each dirty region by whole pixels. In environments without DOM or `OffscreenCanvas`, dirty regions paint directly in place with a clip path.

After Enter or a paragraph join, most visual changes are simply unchanged lines shifting up or down a column—or sliding onto an adjacent page. Those regions include `from: { pageIndex, x, y }`, pointing to where the pixels stood before the edit. The viewer blits the existing pixels directly from the previous bitmap and repaints only the genuinely new content. If a vertical shift lands on a sub-pixel boundary, the fast blit lands within half a pixel and queues a crisp repaint on the next animation frame.

Custom renderers can use the exact same fast path via `paintPageAreas(page, document, canvas, areas, { scale, previous })` from `postext`, where `previous(i)` returns the prior bitmap for page `i`. Its `again` return field lists any sub-pixel-shifted regions (and their neighbors) to repaint cleanly afterward in a single `renderPageToCanvas` call with `regions`. Painters that skip pixel blitting simply paint regions with `from` like any other dirty box.

If your application custom-paints only certain pages—for instance, die-cut pages whose cutouts reveal content from other chapters—pair `paintPage` with `paintsPage(page, doc)`. The viewer invokes your `paintPage` for pages where `paintsPage` returns `true` (painting them whole and never blitting to or from them), while keeping partial dirty-region painting active on every other page. Without `paintsPage`, your custom painter paints every page in full.

```js
createViewer(element, {
  document,
  paintPage: paintWithOtherChapters,
  paintsPage: (page) => !!page.dieCut?.holes.length,
});
```

### A host with its own loop

If you drive `postext-viewer` with your own editing loop, you can wire up `createLayoutAhead` directly:

```js
import { createLayoutAhead } from 'postext';

const ahead = createLayoutAhead({ content: { editing: true }, config }); // build content minus Markdown
let shown = markdown; // text currently reflected on screen

viewer.on('edit', async (e) => {
  const before = markdown;
  const done = applyEdit(markdown, e);
  if (!done) return;
  markdown = done.markdown;
  if (shown === before && done.edits.length === 1) {
    const [{ start, end, text }] = done.edits;
    const guess = ahead.edit(viewer.document, before, { start, end, text });
    if (guess.document) {
      shown = markdown;
      viewer.setDocument(guess.document, { markdown, caret: done.selection, paint: guess.paint });
    }
  }
  if (shown !== markdown) viewer.setPendingSelection(done.selection);
  const doc = await worker.build({ markdown, editing: true }, config, { tapesKey: 'chapter-3' });
  if (markdown !== done.markdown) return; // a newer edit already has a build in flight
  shown = markdown;
  viewer.setDocument(doc, { markdown, caret: done.selection }); // confirms the forecast or paints the worker result
});
```

`createLayoutAhead({ content, config, cache, budget })` accepts everything `buildDocument` takes except `markdown` (`resources`, `continuation`, `editing`, etc.) along with `config`; recreate it whenever any of those change. `budget` sets the maximum milliseconds allowed for a main-thread whole build on edits that outgrow the paragraph (default `14`; set `0` to disable whole builds). Lower `budget` on slower devices or busy pages. Remember to warm the caret's paragraph with a no-op edit during idle time so initial whole-build calibration happens off the critical path.

`ahead.edit(document, markdown, { start, end, text })` takes the current `VDTDocument`, its matching `markdown`, and a single text splice, returning either `{ document, markdown, paint }` (plus `whole: true` when a whole build ran) or `{ document: null, refused }`.

`ahead.declines(document, markdown, edit)` performs a fast, zero-layout check and returns the refusal reason when the document alone rules out a forecast (or `undefined` otherwise). Use it before scheduling a `requestAnimationFrame`: requesting an unnecessary frame for a keystroke that must wait on the worker delays the worker's response by a frame.

### The document a forecast answers

The `VDTDocument` returned by `ahead.edit` is designed to paint the page immediately until the worker's confirming document arrives:

- **Structural sharing:** Every untouched page, block, and line is reused by reference; only edited blocks and their containing pages are newly allocated.
- **Updated source offsets:** In-body positions—anchors, index marks, and `tocEntry.headingSource`—shift accurately with the edit. Entries supplied via an external `outline` or carried from other chapters remain untouched.
- **Warnings deferred to the worker:** Whole forecast builds skip diagnostic checks (broken references, unknown styles, overfull lines, missing glyphs), leaving `contentWarnings` empty. Read warnings from the worker's document in the `layout` event instead.

## Saving

The editor owns the live Markdown buffer and notifies your app of every change; persisting it is up to you. Two events cleanly split data work from UI work:

- **`change`** fires synchronously inside the keystroke's task, before layout runs, carrying `{ markdown, selection, inputType, map }`. Use it to save the text (or schedule a debounced save) and remap your own offset-based metadata (comments, highlights, collaborator carets) via `mapOffset`.
- **`layout`** fires once the pages catch up and paint the text (for a forecasted keystroke, it fires when the confirming worker build arrives). Use it to update your own DOM—word counts, dirty indicators, or framework state.

```js
import { mapOffset } from 'postext/annotate';

let timer = 0;
editor.on('change', ({ markdown, map }) => {
  comments.forEach((c) => { c.start = mapOffset(map, c.start); c.end = mapOffset(map, c.end); }); // remap host annotations
  clearTimeout(timer);
  timer = setTimeout(() => api.saveChapter(chapterId, markdown), 800); // debounced backend save
});

editor.on('layout', ({ markdown }) => {
  status.textContent = `${count(markdown)} words`; // update UI in sync with painted pages
});
```

**Why keep DOM writes out of `change`?** Mutating your app's DOM inside `change` immediately schedules a browser paint frame, forcing the page-painting frame to wait until the next display tick. On a 4-page chapter, writing a word count inside `change` slows Enter and paragraph-joining Backspace from 6.7 ms and 6.0 ms medians to 13.9 ms and 13.2 ms ([Timings](#timings)). Moving that same update to `layout` makes it effectively free. The same rule applies to dirty flags, toolbar badges, and React `setState` calls: capture data in `change`, render UI in `layout`.

Read `editor.markdown` at any time—for instance, in a `beforeunload` save handler. Call `await editor.settled()` when you need the rendered pages to be completely up to date before taking a screenshot or exporting.

If your database stores highlights and comments by semantic anchors rather than raw offsets, see [Anchors and edits](Integration-Anchors-and-Edits).

## Chapters of a book

Each editor instance edits a single chapter. In a multi-chapter book ([Loading books](Integration-Loading-Books#chapters-of-a-book)), store one Markdown file per chapter and load whichever chapter the author is editing:

- **Switching chapters:** Call `setMarkdown(next)` (which resets undo history) plus `setConfig` if the new chapter uses different settings—or simply `destroy()` the editor and mount a fresh one.
- **Edit one chapter, not the whole book:** Keystroke latency scales with chapter length (see [Timings](#timings)), so never concatenate an entire book into one editor.
- **Preserving book numbering and TOC:** The editor's built-in worker lays out a chapter in isolation. To continue page, chapter, and figure numbering from preceding chapters—and supply the book's `outline`—pass a custom `layout` function:

```js
import { createLayoutWorker } from 'postext/worker';

const worker = createLayoutWorker();
await worker.prepareFonts({ markdown, editing: true }, config, fonts); // host loads fonts when using custom layout

const editor = await createPageEditor(el, {
  markdown,
  config,
  layout: (content, config) => worker.build({ ...content, continuation, outline }, config, { tapesKey: chapterId }),
});
```

Compute `continuation` by chaining `continuationAfter` across preceding chapters, and pass the book's `outline` alongside it. Always include `outline`: without it, Postext derives a chapter-local outline and runs an extra settling pass on every keystroke (4 passes instead of 3 on an 8-page chapter of the guide).

## Timings

All timings below were measured in Chrome 158 on an Apple M4 using the repository's end-to-end benchmark suite (`packages/postext-viewer/e2e`).

| Operation | Measured time |
| --- | --- |
| `setDocument` on a 27-page chapter with one changed page (excluding canvas paint) | 0.7 ms |
| Painting that single changed page | 1.1 ms |
| Diffing 27 whole pages (for hosts that rebuild complete documents without `tapesKey`) | 3.0 ms |
| Worker layout after a keystroke on a 5-page chapter (11,000 characters) | 20 ms |
| Worker layout after a keystroke on a 7-page chapter | 19 to 32 ms |
| Worker layout after a keystroke on a 39-page chapter | 83 to 110 ms |
| Page editor: Enter splitting a paragraph and Backspace rejoining it, keystroke to painted frame, on a 4-page chapter (waiting for worker) | 6.7 ms and 6.0 ms median |
| Same two keys on a 27-page chapter | 25.1 ms and 23.8 ms median |
| Same two keys on a 6-page chapter with a page-spanning box across columns | 11.2 ms and 10.5 ms median |
| Same two keys on the 4-page chapter while the host page runs a continuous animation frame on every refresh | 28.0 ms and 24.0 ms median |
| Page editor: Enter and rejoining Backspace laid out ahead with the default budget on the 7-page chapter (60 of each across 5 locations; 58 and 57 laid out ahead), keystroke to painted pages | 21.9 ms and 24.0 ms median, 38.8 ms and 34.1 ms p95 (vs. 28.4 and 28.7 median, 41.7 and 35.1 p95 waiting for worker) |
| Same two keys on a 4-page composed-pages chapter of the guide (27 and 33 of 40 laid out ahead) | 23.6 ms and 22.3 ms median (vs. 30.8 and 28.5 waiting for worker) |
| Same two keys on a 5-page composed magazine feature whose whole build exceeds the budget (all wait for worker) | 36.9 ms and 40.1 ms median (vs. 38.2 and 38.0 without layout ahead) |
| Page editor: 60 typed characters mid-chapter and one-fifth into the 7-page chapter, line-count changes handled by whole builds (59 and 58 of 60 laid out ahead; 58 and 57 when line-count keys wait for worker), keystroke to painted pages | 5.4 ms and 7.2 ms median, 15.4 ms and 18.4 ms p95 (vs. 5.9 and 6.9 median, 16.3 and 29.9 p95 when those keys wait) |
| Same test on a 3-page composed-pages chapter of the guide (60 of 60 laid out ahead at both locations; 57 when line-count keys wait) | 7.2 ms and 6.0 ms median, 19.9 ms and 18.5 ms p95 (vs. 7.2 and 7.6 median, 21.0 and 20.6 p95 when those keys wait) |
| Page editor: keystroke to painted frame on a 27-page chapter, for keys laid out ahead (194 of 200) | 8.3 ms median, 15.9 ms p95 |
| Same run, for the keys that waited for the worker (6 of 200) | 32.4 ms median, 59.8 ms p95 |
| Same run with `ahead: false` (all 200 keys) | 22.5 ms median, 37.9 ms p95 |
| Page editor: keystroke to painted frame on the 5-page composed magazine feature (every key waits for worker) | 27.9 ms median, 41.6 ms p95 |

The final four rows measure 200 real key events typed at 15 characters per second on a 60 Hz display: zero characters were dropped, and no frame ever rendered the caret separated from the last typed letter.

The benchmark chapters come directly from Postext's showcase books and guide: the 27-page chapter is from the English *Dream of the Red Chamber*; the 4-page and 6-page chapters are from the Spanish edition of *Señales 2020*; the 5-page chapter is the guide's first chapter; the 7-page chapter is its chapter on line-setting; the 3-page chapter is its chapter on composed pages (and the 39-page chapter repeats that text five times); and the 5-page composed feature is the Cookbook's threaded magazine layout. Run `node e2e/keys.mjs` inside `packages/postext-viewer` to reproduce these benchmarks locally.

If you drive the worker yourself without layout ahead, expect one chapter layout per keystroke—roughly one to two 60 Hz frames on an ordinary chapter, and more on very long ones. The page editor cuts that down to sub-frame latency via [Layout ahead](#layout-ahead), where even a main-thread whole build avoids worker serialization round-trips. In either setup, always lay out a single chapter rather than the whole book, and pass `tapesKey` so incremental builds start from checkpoints.

On a long chapter, after Enter or a paragraph join, the worker resumes from the page before the edit, stops at the first page whose output matches the previous build, and reuses all remaining pages untouched. On the 27-page chapter, those two keys paint in 21.3 ms one-fifth of the way in, 31.8 ms halfway through, and 22.5 ms four-fifths of the way in.

**Keep the surrounding page idle while typing.** When a keystroke waits on the worker, Chrome delays delivering the worker's response until after the next paint whenever the page requests a frame on every display tick—such as an active `requestAnimationFrame` loop or a continuous CSS animation. That alone adds a full frame of latency (28 ms vs. 7 ms in the table above). That is why the viewer blinks its caret with a timer (toggling the `pv-off` class) rather than a CSS animation, and why you should avoid writing to the DOM inside `change` ([Saving](#saving)).

For end-to-end application latency budgets built on these numbers, see [Production](Integration-Production#performance).

## In the Cookbook

- [Writing on the page](https://postext.dev/en/cookbook/writing-on-the-page.md): wiring a page editor to a custom formatting toolbar.
- [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md): syncing a collaborator's caret across edits with `setMarkdown(next, { history: 'keep' })`.
- [Edits of the page into your own model](https://postext.dev/en/cookbook/edits-into-your-own-model.md): applying viewer edits directly to your own document model without `createPageEditor`.
