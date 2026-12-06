# Integration: editing on the page

> Writing on the laid-out page with postext-viewer: the editing layout, a caret and its keys, an input surface for the keyboard, IMEs and the clipboard, edits reported as ranges of the Markdown, applyEdit, and a page editor for hosts that keep Markdown

*Generated from [`docs/integration-editing-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-editing-en.mdx) (updated 2026-12-06). Read it on [postext.dev](https://postext.dev/en/docs/integration-editing), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. It explains how people can write straight on the pages of a book shown inside another program, as they would in a word processor. They click on a page, a blinking line shows where they are, and what they type appears there. The program that shows the pages keeps the text and decides who may change it. The page also says how fast this works and what each web browser does differently.

**A person clicks into a page of the book and writes there. The viewer takes the keys and says what was meant as an edit of the Markdown; the host keeps the text.**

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

editor.on('change', ({ markdown }) => save(markdown)); // the host's own storage
```

That is a whole editor for a host whose document is Markdown: a caret where
the person clicks, the arrow keys, typing, Enter, Backspace, accents and
IMEs, the clipboard, bold and italic, undo and redo, with the layout done on
a worker.

> **Runnable example: Postext · writing on the page** — Click on a page and write: a page editor over a chapter's Markdown, with postext-viewer. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/page-editor))

## Three ways in

A host takes as much as its own model allows.

| The host keeps | It uses | It writes itself |
| --- | --- | --- |
| Markdown, and wants an editor | [`createPageEditor`](#the-page-editor) | Saving, and what it shows round the pages |
| Markdown, with a loop of its own (its worker, its history) | The viewer with `editable`, and [`applyEdit`](#edits-into-markdown-applyedit) | The layout after each edit and the undo history |
| A tree, rows of a database, a shared document | The viewer with `editable` and its [`edit` events](#the-input-surface-and-the-edit-event) | Each edit as an operation on its model, and the Markdown from the model |

## What is typed has a place: the editing layout

A book's layout drops what print does not show: the space at the end of a
paragraph, the second of two spaces, an empty paragraph. A person who types
them expects the caret to move. A document laid out for editing keeps them:

```js
const doc = buildDocument({ markdown, editing: true }, config);
// or, on a worker
const doc = await worker.build({ markdown, editing: true }, config, { tapesKey: 'chapter-3' });
```

With `editing: true` trailing and repeated spaces take room, an empty
paragraph is a line the caret can stand on, and so is the line after a
forced break at a paragraph's end. Every geometry call answers for them
(`caretRect`, `caretAt`, `rangeRects`). Nothing else moves: the same text
without those spaces lays out as it prints, and the output for print, PDF
and EPUB is built without the option.

In Markdown an empty paragraph is two more line feeds: `One\n\n\n\nTwo` is
One, an empty paragraph and Two, and a text that ends in `\n\n` ends in an
empty paragraph. Table cells are a resource's text and take no caret.

## The caret and its keys

`caret: true` draws a caret on the pages of any viewer; `editable: true`
includes it. A click places it, a drag selects from it, a double click takes
a word and a triple click a paragraph.

| Keys | Move |
| --- | --- |
| ← → ↑ ↓ | A character or a line, as the eye sees them: across columns and pages, in right-to-left and vertical text too. A run of ↑ and ↓ keeps its column. |
| Option (macOS) or Ctrl + ← →, ↑ ↓ | A word; a paragraph |
| ⌘ + ← → (macOS), Home, End | The edges of the line as the page breaks it |
| Page Up, Page Down | A view |
| Shift with any of them | Extends the selection |
| Select all; Escape | The whole text; the selection collapses to the caret |

`viewer.caret` is `{ anchor, focus, affinity }`, offsets in the Markdown;
`setCaret(offset)` places it from code and `caretchange` reports each move.
`affinity` says which line the caret stays with where a line wraps at its
offset. The viewer scrolls by the least that keeps the caret's line in view.
`--pv-caret` and `--pv-caret-width` set its look.

A host that must agree to every move (a locked chapter, a selection shared
with others) listens to `selectionrequest`, or sets `controlledSelection`
and answers each request with `setSelection`; see
[the page viewer](Integration-Page-Viewer#the-selection-in-the-hosts-hands).

## The input surface and the `edit` event

```js
const viewer = createViewer(el, { document: doc, markdown, editable: true });

viewer.on('edit', (e) => {
  // e.inputType: 'insertText', e.range: { start: 412, end: 412 }, e.text: 'a'
});
```

With `editable` the viewer holds the keyboard's focus in an input surface it
keeps at the caret, so the IME's window, the accent menu and the
dictation bubble open where the person is writing. The surface holds the text
of the caret's paragraph as it reads, which is what an IME reconverts from, a
keyboard predicts from and a screen reader speaks; `labels.input` names it.

The viewer changes nothing of the text. It says what the person did, and
the pages change when the host hands over the next document.

| Field | What it holds |
| --- | --- |
| `inputType` | The name the Input Events specification gives the edit: `insertText`, `insertParagraph`, `insertLineBreak`, `insertFromPaste`, `insertCompositionText`, `insertFromComposition`, `deleteContentBackward`, `deleteWordBackward`, `deleteSoftLineBackward` and their `Forward` twins, `deleteByCut`, `formatBold`, `formatItalic`, `historyUndo`, `historyRedo` |
| `range` | The Markdown the edit replaces: the selection, or from the caret the unit a delete takes (a character, a word, the line as the page breaks it) |
| `text` | The text typed or composed |
| `dataTransfer` | The clipboard's data, for a paste. Read it inside the listener. |
| `composing` | A composition is under way and this is a state of it |
| `selection`, `pending` | The selection the range was worked out from, and whether it was the host's own (see below) |
| `preventDefault()` | The host refuses the edit: a cut then leaves the clipboard alone and a composition is ended |

**Compositions.** An IME, a dead key and the accent menu compose text in
steps. With `composition: 'steps'` (the default) each state arrives as an
`edit` with `composing: true`: the first replaces the selection, each later
one replaces what the one before put, and the last is
`insertFromComposition`. The page then shows the composed text laid out
where it will stand, underlined. With `composition: 'commit'` only the end
is told, as one edit, and meanwhile the viewer draws the composed text at
the caret itself. A host that shares its text with other writers takes
`'commit'`, so that a half-composed word never reaches them.

**The clipboard.** A copy and a cut write the selection as it reads
(`text/plain`) and as Markdown (`text/markdown`). A cut is told first as
`deleteByCut`. A paste arrives with the clipboard's `dataTransfer`.

**A layout slower than a key.** A host whose layout runs on a worker has
applied the edit to its text before the pages show it. It tells the viewer
so with `setPendingSelection(selection)`, the selection in its own text.
Until the next `setDocument`, edits are told against that selection with
`pending: true`, a collapsed delete carries the caret alone (the unit is not
known from pages that are behind, and `applyEdit` takes it from the text),
and the keys that move the caret wait for the pages they move on. Keys typed
in a burst keep their order this way.

## Edits into Markdown: `applyEdit`

```js
import { applyEdit } from 'postext-viewer/markdown';

viewer.on('edit', (e) => {
  const done = applyEdit(markdown, e);
  if (!done) return; // nothing to change
  markdown = done.markdown;
  const doc = buildDocument({ markdown, editing: true }, config);
  viewer.setDocument(doc, { markdown, caret: done.selection, reveal: 'caret' });
});
```

`applyEdit(markdown, edit, options?)` writes an edit into Markdown as a word
processor would and answers `{ markdown, selection, edits, map }`, or null
when the edit changes nothing. `edits` are the replacements made, and `map`
carries any other offset of the old text into the new one with `mapOffset`
([Anchors and edits](Integration-Anchors-and-Edits)).

| Where the caret is | What Enter does |
| --- | --- |
| A paragraph | Cuts it in two |
| A heading | The heading keeps what is before the caret; a paragraph takes the rest |
| A list item | Opens the next item; an empty item leaves the list |
| A quotation | Cuts it in two; an empty one becomes a paragraph |
| The last, empty paragraph of a box | Leaves the box |
| A code listing | Adds a line |

Typed text is escaped, so an asterisk typed is an asterisk on the page and a
line that begins with `#` or `1.` stays a paragraph (`escapeText` and
`escapeLine` do it for a host's own insertions). A Backspace at the start of
a paragraph joins it to the one before. `formatBold` and `formatItalic` wrap
the selection in their marks, or take them off a selection that has them. A
paste is plain text unless `{ syntax: 'markdown' }` says the text is
Markdown.

Limits to know of: a space typed at the start of a line is indentation to
the parser; a Backspace does not remove a picture, a table or a formula that
stands between two paragraphs.

## The page editor

`createPageEditor(element, options)` resolves to the editor once the first
layout is on the page.

| Option | What it does |
| --- | --- |
| `markdown`, `config`, `resources` | The chapter, its design and its pictures and tables |
| `fonts` | The options of `prepareFonts`, with the resolver that answers each face's files. The editor loads them for the page, sends them to the worker, and asks again when a character is typed that no text before had (its file may be another range of the family). |
| `viewer` | Options for the viewer: zoom, labels, layers, `spread`, `composition` |
| `worker` | A layout worker the host already runs; by default the editor starts one and ends it |
| `layout` | `(content, config) => document`, or a promise of one: the host's own layout in place of a worker |
| `ahead` | `false` makes every key wait for its layout. By default a key that leaves its paragraph on the same lines is laid out on the page's own thread and shown at once, and the worker's layout of the same text confirms it. |
| `onEdit` | Hears each edit before it is applied; `preventDefault()` refuses it |
| `historyGroupMs`, `historyLimit` | How long a pause ends a run of typing as one step of undo, and how many steps are kept |

The editor's handle: `viewer` (the viewer itself, for marks, layers and
zoom), `markdown`, `selection`, `canUndo`, `canRedo`, `apply(edit)` for the
host's own buttons, `undo()`, `redo()`, `setMarkdown(markdown, options?)`,
`setConfig(config, resources?)`, `settled()` (a promise for the pages having
caught up with the text), `destroy()`, and the events `change`
(`markdown`, `selection`, `inputType`, `map`), `layout` and `error`.

```js
bold.addEventListener('click', () => {
  editor.apply({ inputType: 'formatBold' }); // the selection, as ⌘B or Ctrl+B
  editor.viewer.element.focus();
});
```

The text is always the editor's and the pages follow it, an edit or two
behind while a layout is on its way; a run of typing is one step of undo.
A copy from a page pasted back keeps its marks, since it carries its Markdown.

In React, `<PageEditor>` lives in `postext-viewer/editor/react`, apart from
`postext-viewer/react`, so that a host of `<PostextViewer>` alone loads no
layout worker:

```jsx
import { PageEditor } from 'postext-viewer/editor/react';

<PageEditor markdown={initial} config={config} fonts={fonts}
  onChange={({ markdown }) => save(markdown)} style={{ height: '80vh' }} />
```

## What stays in the host

As in the rest of the [integration API](Integration), Postext gives
the mechanics and keeps no records.

- **The document.** The viewer never changes the text. Even the page editor
  only holds the Markdown the host gave it and reports each change.
- **Who may edit, and what.** There are no roles here. A host refuses an
  edit with `preventDefault()` (in `onEdit` or on the viewer's `edit`), and
  turns writing off for a reader with `setOptions({ editable: false })`.
- **Undo.** `historyUndo` and `historyRedo` are edits like the others. The
  page editor answers them from its own history; a host with a model of its
  own answers them from that model's history.
- **Suggestions, comments, saving.** A struck word, a note in the margin and
  a tracked change are [marks](Integration-Annotation-Marks) the host draws
  from its own records.

## A tree or a shared document as the model

A host whose document is a tree of nodes or rows of a database keeps it. It
writes the Markdown from the model, remembers where each node's text starts
in it, and reads each `edit` back through that table:

```js
viewer.on('edit', (e) => {
  const from = locate(e.range.start); // { node, offset } in the host's model
  const to = locate(e.range.end);
  if (!mayEdit(from.node, to.node)) return e.preventDefault();
  model.replace(from, to, e); // split, join or change nodes: the host's own operations
  const markdown = write(model);
  viewer.setDocument(layOut(markdown), { markdown, caret: caretOf(model), reveal: 'caret' });
});
```

Inside a node whose text is inline Markdown, `applyEdit` on that node's text
does the escaping, the formats and the unit of a delete. Take
`composition: 'commit'` so that each composed word is one operation.

For a document several people write (a CRDT, operational transforms), the
shared document stays the truth and the page editor is its view. Local
edits go out from `change`, or from `onEdit` when the host applies them
itself. Remote edits come in with `setMarkdown(next, { history: 'keep' })`,
which carries the local caret across the change. Every `change` has a `map`,
so the other writers' carets follow with `mapOffset` and a
[host layer](Integration-Page-Viewer#host-layers) draws them with
`caretRect`.

## Timings

Measured in Chrome 158 on an Apple M4, with the checks of the repository
(`packages/postext-viewer/e2e`).

| What | Time |
| --- | --- |
| `setDocument` on a 27-page chapter with one page changed, without the painting | 0.7 ms |
| Painting the changed page | 1.1 ms |
| Comparing 27 whole pages, for a host that builds whole documents | 3.0 ms |
| Layout on the worker after a key, a 5-page chapter of 11,000 characters | 20 ms |
| The same on a 7-page chapter | 19 to 32 ms |
| The same on a 39-page chapter | 83 to 110 ms |
| The page editor, from a key to the frame that shows its letter, on a 27-page chapter: the keys laid out ahead (169 of 200) | 7.0 ms at the median, 14.3 ms at the 95th percentile |
| The same for the keys that waited for the worker (31 of 200) | 26.4 ms at the median, 46.2 ms at the 95th percentile |
| The same for every key with `ahead: false` | 26.5 ms at the median, 35.3 ms at the 95th percentile |

The last three rows are 200 characters typed at fifteen a second with real
key events, on a 60 Hz screen: none was lost, and no frame showed the caret
away from the last letter typed.

A host that applies the edits itself has one layout of the chapter between
a key and its letter: two or three frames at 60 Hz on a chapter of ordinary
length, more on a very long one. The page editor shortens that for the keys
that leave their paragraph on the same lines, which are most of them. It
lays the paragraph out on the page's thread with `createLayoutAhead` of
`postext`, paints its area, and lets the worker's layout confirm it. A key
that adds or takes a line, Enter, a heading, and a paragraph the engine
balances against its column wait for the worker. In either case, lay out
the chapter being written and not the whole book, and give the worker's
builds a `tapesKey` so that it starts each one from the last.

## Browsers

| Browser | The surface | What differs |
| --- | --- | --- |
| Chrome and Edge, from 121 | An `EditContext`: no editable element on the page | Text arrives from the context with no input event; the viewer tells the browser where the caret and the composed text are, for the IME's window. |
| Firefox | An editable element out of sight, at the caret | The element holds the caret's paragraph, and the browser's input events are told as edits in place of being applied to it. |
| Safari | The same element | It sends a composition's input events after the composition has ended; the viewer drops what says nothing new. |

No browser sends an input event for each of bold, italic, undo and redo, nor
for an Enter or a Backspace the element has nothing to act on. The viewer
tells those from the keys, so a host hears the same list of edits in the
three browsers.

`inputSurface: 'element'` asks for the element everywhere. Chrome 158 was checked on both
paths with keys, dead keys, a Japanese IME and the clipboard. Firefox 158
was checked with a pointer and keys: placing the caret, typing, Enter,
Backspace and the arrows. Safari's order of events is covered by the
package's tests of the sorting, and Safari itself was not driven.

## In the Cookbook

- [Writing on the page](https://postext.dev/en/cookbook/writing-on-the-page.md): a page editor with a host's toolbar.
- [Edits of the page into your own model](https://postext.dev/en/cookbook/edits-into-your-own-model.md): rows of a database kept as the document.
- [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md): another writer's caret carried through every edit.
