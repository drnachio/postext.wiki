# Integration: editing on the page

> Enable direct on-page editing with postext-viewer: editing layout (PostextContent.editing), caret navigation and geometry, the input surface and edit events, IME compositions, clipboard, setPendingSelection, applyEdit, custom host models, and browser behavior.

*Generated from [`docs/integration-editing-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-editing-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/integration-editing), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is for developers integrating direct text editing onto laid-out pages inside their own application. Readers click directly on a rendered page, see a blinking caret, and type just as they would in a word processor. The viewer translates keystrokes into structured Markdown edits while your application updates its own document and supplies the next layout. The page details how spaces, empty lines, accented characters, IME compositions, and clipboard actions work, along with browser-specific behavior.

**Click directly onto a typeset page and start typing. The viewer translates keystrokes into Markdown edit intents; your host updates its source document and hands back the next layout.**

```sh
npm install postext postext-viewer
```

```js
import { buildDocument } from 'postext';
import { createViewer } from 'postext-viewer';
import { applyEdit } from 'postext-viewer/markdown';

let markdown = chapter; // owned by the host
const layOut = (md) => buildDocument({ markdown: md, editing: true }, config);

const viewer = createViewer(document.getElementById('pages'), {
  document: layOut(markdown),
  markdown,
  editable: true,
});

viewer.on('edit', (e) => {
  const done = applyEdit(markdown, e);
  if (!done) return; // no-op, or undo/redo handled by the host
  markdown = done.markdown;
  viewer.setDocument(layOut(markdown), { markdown, caret: done.selection, reveal: 'caret' });
});
```

That feedback loop is the entire architecture: the viewer reports every user action as a range in the Markdown, `applyEdit` applies it to your string, and you feed the freshly built document back into the viewer with the updated caret position. The viewer never mutates your text directly.

If your app already stores chapters as Markdown and wants this entire loop wired up out of the box—complete with a background layout worker, undo history, and keyboard handling—use [the page editor](Integration-Page-Editor). This page documents the lower-level primitives underneath it.

## Three ways in

Choose the integration layer that best matches how your application stores documents:

| What your host stores | What you use | What you write |
| --- | --- | --- |
| Markdown, and you want a turnkey editor | [`createPageEditor`](Integration-Page-Editor) or `<PageEditor>` | Persistence and surrounding UI chrome |
| Markdown, with your own layout loop, worker, or undo stack | The viewer with `editable`, plus [`applyEdit`](#edits-into-markdown-applyedit) | Re-layout after each edit and undo history ([`createHistory`](Integration-Page-Editor#history) is available as a helper) |
| A custom tree, database rows, or collaborative CRDT | The viewer with `editable` and its [`edit` events](#the-input-surface-and-the-edit-event) | Translating edits into model operations and serializing Markdown back out |

All three paths rely on the same editing layout mode, covered next.

## What is typed has a place: the editing layout

Standard print typesetting discards invisible characters that have no ink on paper: trailing spaces at the end of a paragraph, consecutive spaces, or empty paragraphs. While editing, however, a writer expects the caret to advance the instant they press Space or Enter. Building a document with `editing: true` preserves every editable position:

```js
const doc = buildDocument({ markdown, editing: true }, config);
// or on a background worker
const doc = await worker.build({ markdown, editing: true }, config, { tapesKey: 'chapter-3' });
```

`editing` lives alongside `markdown` on `PostextContent` (`PostextContent.editing`), and the resulting document exposes `doc.editing === true`. The layout worker caches print and editing builds under separate internal keys, so you do not need to encode `editing` in your `cacheKey` and you can toggle it freely between builds sharing a `tapesKey`.

When `editing: true` is active:

- Every space in a paragraph, heading, list item, or quotation retains its source offset and advance width, so consecutive spaces inside a line take up visible space.
- Trailing spaces at the end of a line—at the end of a paragraph, before a forced break, or at a soft wrap—hang past the measure. Line breaking and justification ignore them, so tapping Space at the end of a paragraph never shifts earlier lines. `VDTLine.hangingSpaces` reports the count and hanging width.
- On a heading with an attribute block (`# Title {lead="…"}`), the single space immediately preceding `{` acts as the delimiter. Any earlier trailing spaces belong to the title and hang just as they would in an unattributed heading; print drops them.
- Trailing spaces at the end of footnotes, verse lines (`:::verse`), exercise statements and options, matching pairs, and the final word of a word bank also hang with a caret stop after them. Because a word bank shuffles its items, its trailing spaces hang at the end of its line. Print drops them.
- Empty paragraphs produce a real caret-bearing line, as do empty lines after a trailing forced break and empty lines of verse. Empty exercise parts (statement paragraphs, options, matching pairs, and word-bank chips) likewise receive a box and a caret stop.
- Geometry queries (`caretRect`, `caretAt`, `rangeRects`, and `blockAt`) cover all of these positions.

Nothing else changes. A manuscript without trailing spaces or empty blocks lays out pixel-for-pixel identically to print; always build print, PDF, and EPUB exports without `editing: true`.

### Empty paragraphs

In Markdown, paragraphs are separated by a blank line (`\n\n`), and the slot between consecutive separators can be empty. Pressing Enter at the end of a paragraph inserts two newlines, giving the new empty paragraph its own source offset:

| Markdown | Blocks with `editing` |
| --- | --- |
| `One\n\nTwo` | One, Two |
| `One\n\n\n\nTwo` | One, an empty paragraph, Two |
| `One\n\n\n\n\n\nTwo` | One, two empty paragraphs, Two |
| `One\n\n` at the end of the text | One, an empty paragraph |
| An empty text | One empty paragraph |

An empty list item (`- ` with nothing following it) renders its marker and an empty line; blank lines between items remain item separators rather than empty paragraphs. An empty blockquote line (`>`) lays out as an empty line inside the quotation.

### Empty parts of an exercise

Pressing Enter inside an exercise creates an empty slot ready for new input. Under `editing: true`, each slot renders in place with its own caret stop on a new line or chip:

- **Statement paragraphs.** An empty paragraph following the statement (`2N + 1` blank lines, as in body prose) renders as a blank line in the statement's paragraph style.
- **Options.** An empty option (`- [ ] `) keeps its line, placing the caret right where text starts after the checkbox and option letter. Empty true/false statements and empty ordering items behave the same way.
- **Matching pairs.** An item without an arrow yet—whether empty (`- `) or partially typed (`- PDF`)—represents a pair in progress whose text is the left side. It renders on its own row below all completed pairs (whether drawn with lines or set in text rows), with the caret at the start of its text. Because the right column is shuffled, the previous pair's right half could sit on any row; placing the new row below all existing rows preserves column order until the arrow is typed. A pair with an empty left or right side (`- -> `, `- PDF ->`, `- -> The printer`) holds its column slot with a caret at the text origin—including an empty left side, which print treats as a distractor with no left row.
- **Word-bank items.** An empty bank slot (`::bank[margin |  | column]` or `::bank[margin | column | ]`) renders as an empty chip after the preceding word (or first if none precedes it) with a caret inside. Its offset sits after the space following the preceding bar, or immediately after the bar when no space follows.

Print output remains unchanged and omits empty bank items and blank matching items. Any edit that inserts or deletes one of these triggers a full-chapter layout, just like every other edit inside an exercise.

### Spaces where a block begins

Leading spaces at the start of a paragraph, heading, list item, or quotation are also preserved under `editing: true`, with one caret stop per character. Typing a space at the beginning of a paragraph (or inside an empty paragraph) visibly shifts both text and caret by one space width of the block's font, placing the caret after the last leading space and before the first letter. In right-to-left paragraphs, this leading run sits on the right.

In print mode, those spaces are treated as Markdown indentation and stripped. Only ASCII space, tab, and ideographic space (U+3000) count as indentation; all other space characters count as content everywhere, both in print and editing modes.

| Source | Print | With `editing` |
| --- | --- | --- |
| A paragraph written `␠two` | `two` | `␠two`, the space with its own offset |
| A paragraph of three spaces between two others | Nothing | A paragraph of three spaces |
| `#␠␠Title`, `-␠␠item`, `>␠␠quoted` | `Title`, `item`, `quoted` | `␠Title`, `␠item`, `␠quoted` (the marker consumes one space) |
| A no-break space (U+00A0), em space (U+2003), or thin space (U+2009) at the start or end of a block | Printed | Printed |
| An ideographic space (U+3000) at the start of a paragraph | Dropped: the design's paragraph indent sets it | Typed text, with its own width and caret stop |

In short, an ordinary leading space is preserved while editing, whereas a leading space intended to survive into print should be a no-break space. If a tab appears among opening spaces, everything up through the last tab counts as indentation and any spaces after it count as typed text. (Prior to postext 1.107, editing layouts stripped leading block spaces, and no-break spaces at block edges were dropped in both modes.)

### Spaces after a forced break

Leading spaces on the line immediately following a forced line break are preserved as typed text under `editing: true`, each with its own offset, width, and caret stop; print treats them as part of the break.

| Source | Read with `editing` |
| --- | --- |
| A paragraph `a\`, then a line `␠b` | `a`, the break, a space, `b` |
| `a\\␠␠b`, including in headings or list items | `a`, the break, one space, `b` |
| `a\\␠b` | `a`, the break, `b`, matching print |

After a line-ending `\`, every leading space on the next line is editable text. After inline `\\`, the first space terminates the break (just as in print), and only subsequent spaces count as text—so documents without extra spaces after breaks lay out identically in both modes. A space-only line between two breaks displays each space individually. (Prior to postext 1.108, editing layouts dropped these spaces.)

### Lines a forced break opens

Under `editing: true`, every forced break produces its own line across paragraphs, quotations, list items, inline headings, design-painted titles (including chapter-opener bands), and exercise statements, options, true/false items, and both sides of matching pairs. Mid-text, following words start on the next line; at the end of text, the break opens an empty line holding the caret, carrying any layout-generated trailing elements (such as statement point badges or subsequent inline options) onto that line.

- Inline headings break at `\\` while editing (print collapses it to a space).
- A reference, footnote call, or citation preceding a break stays before the break.
- Spaces typed before a break hang past the line end just like paragraph-end spaces so they never trigger an unintended wrap; inside boxed matching pairs they travel with the break, as in titles.
- A break at the boundary of a matching pair's side—adjacent to the arrow or at the item start—stays on that side: a leading break opens an empty line before its words, and a trailing break on the left side opens an empty line after them, each with its own caret stop.
- In row-formatted matching pairs (`match.look: 'letters'` on horizontal pages), text after a break on the right side starts on the next line aligned to the right column, while a trailing break opens its empty line at the row's start.
- Scrambled-order or grid exercises (jumbled pieces, word searches, crossword answers) have no line breaks, and `:::verse` already sets each line literally.

### Empty lines of verse

In `:::verse`, every source line becomes a line of poetry and every blank line ends a stanza. To represent a deliberately empty line inside a stanza, write a lone backslash `\` on its line. Similarly, a single trailing backslash at the end of a verse line terminates it without printing—so `One\` renders as `One`:

```md
:::verse
\
The hour I first believed
\
And grace my fears relieved

\
:::
```

This poem contains two stanzas: first an empty line, a text line, an empty line, and a text line; then a stanza consisting of a single empty line.

- An empty verse line belongs to its stanza with no text, preserves any leading indent (`+ \` creates an empty stepped line), and is excluded from line numbering.
- Its caret sits at the backslash. On a line ending with a backslash, the caret after its text also stands before that backslash, so typing `x` produces `x\` (which renders as `x`).
- When a stanza's final line ends in a backslash, its text ends at that backslash (`breakEnd`), while the block's full range still extends past it—and in the poem's final stanza, all the way through the closing `:::`, matching stanzas that end in text. (Prior to postext 1.114.5, such a stanza ended at the backslash, leaving an empty final line and closing fence outside any block.)
- Two or more trailing backslashes are literal text, and a blank or whitespace-only line ends the stanza as usual.
- Print and editing modes interpret this identically, so empty verse lines print too.

When handling Enter (or Shift + Enter, identical in verse), a host inserts a newline at the caret, placing `\` *before* the newline if no text precedes the caret on that line, and *after* the newline if nothing (not even a trailing `\`) follows the caret. The caret moves right after the newline:

| Caret position | What the host inserts | Resulting lines |
| --- | --- | --- |
| At the end of `One` | Newline + `\` | `One`, followed by an empty line with the caret |
| At the end of `One\`, before its backslash | Newline | `One`, followed by an empty line with the caret |
| At the start of `Two` | `\` + newline | An empty line, followed by `Two` with the caret |
| On an empty line, before its backslash | `\` + newline | Two empty lines, caret on the second |
| Inside a line | Newline | The line split in two |

Pressing Backspace at the start of a verse line removes the preceding newline—and the trailing backslash of the line above if present. Inserting a new single-empty-line stanza writes a blank line plus `\` after the stanza's last line. (Prior to postext 1.114, trailing backslashes in verse printed literally and empty verse lines were unsupported.)

### Titles a design paints

Design-painted titles—chapter opener bands, part pages, and custom-designed headings—also preserve leading spaces and post-break spaces in both horizontal and vertical writing modes. In justified design text, these spaces stay at their natural width so only inter-word spaces stretch. CJK titles set by the CJK composer preserve them too; drop caps exclude them.

If a title grows too tall for its opener band—for example, after pressing Backspace at the start of a chapter's opening paragraph—editing mode renders the entire title at its designed font size with valid caret positions on every line, expanding the band (and overflowing past the page foot if taller than the page). Design text configured to truncate in print (`overflow: 'ellipsis-end'` or `'clip'`) wraps within its box while editing, while still emitting `designTextTruncated`. Inline references (`:ref{…}`) and footnote calls inside titles act as atomic stops with caret positions before and after the label. Print behavior is unchanged. (Prior to postext 1.114, titles containing references lost internal caret positions and collapsed carets to the band edge.)

### What the option leaves out

- **Table cells.** Tables are stored as structured resources rather than chapter Markdown, so the page caret does not enter table cells.
- **Multi-chapter documents (`PostextContent.chapters`).** Full books built in one pass with multiple chapter styles ignore `editing: true`; lay out the chapter currently being edited on its own.

## The caret and its keys

Passing `caret: true` draws a caret on any viewer; `editable: true` enables it automatically. Both require `markdown` and are inactive when `selectable: false`. Clicking places the caret, Shift + click or dragging extends the selection, double-clicking selects a word, and triple-clicking selects a paragraph; dragging after a double or triple click extends by words or paragraphs.

Arrow keys always follow visual directions on the page: in right-to-left text, ← advances forward through the text; in vertical text, ↑ and ↓ move along the line while ← and → move across lines.

| Keys | Movement |
| --- | --- |
| ← → ↑ ↓ | One character along the line or one line across, visually across columns, pages, RTL, and vertical text. Consecutive ↑ / ↓ presses preserve horizontal (or vertical) goal position. With an active selection, an inline arrow collapses to the selection edge on that side. |
| Option (macOS) or Ctrl (Windows, Linux) + ← → | Move by word. Forward movement stops at word ends on macOS and at next-word starts on Windows and Linux, matching OS conventions. |
| Option or Ctrl + ↑ ↓ | Jump to the start or end of the current paragraph; pressing again moves into the preceding or following paragraph. |
| ⌘ + ← → (macOS), Home, End | Jump to the visual start or end of the wrapped line. |
| ⌘ + ↑ ↓ (macOS), Ctrl + Home / End (Windows, Linux) | Jump to the start or end of the entire chapter. |
| Page Up, Page Down | Scroll by one viewport (or one facing spread). |
| Shift + any navigation key | Extend the current selection. |
| ⌘ A or Ctrl A | Select the entire chapter. |
| Escape | Collapse the selection to its focus. |

If a user presses a navigation key before clicking anywhere, the caret starts at the first valid position on the visible page. OS-reserved shortcuts (Ctrl + arrows on macOS, Alt or the Windows key elsewhere) are left untouched.

Read the current state via `viewer.caret`, which returns `{ anchor, focus, affinity }` in Markdown offsets. `affinity` disambiguates soft-wrap boundaries (`'upstream'` for the end of the upper line, `'downstream'` for the start of the next). Move the caret programmatically with `setCaret(offset)` or `setCaret({ anchor, focus })`, and listen to `caretchange` for `{ caret, source, rect }` (matching `caretRect`). The viewer scrolls the minimum distance needed to keep the caret's line visible, and announces line changes to screen readers via `labels.caretLine`.

The caret is visible only when the viewer has focus and the selection is collapsed. It blinks via a timer (not a CSS animation), toggles the `.pv-off` class during off-phases, and stays solid when the user prefers reduced motion. Customize its appearance with `--pv-caret` and `--pv-caret-width`.

### Where the caret stands

Every Markdown offset maps to a visual caret position, and advancing monotonically through offsets never moves the caret backward along a line. Offsets inside invisible markup (`**`, link URLs) collapse to the position of the nearest painted character. These geometry guarantees hold in both print and editing layouts:

- **Inside words.** Carets sit on each glyph boundary measured in the exact face, size, tracking, and capitalization rendered. `caretAt` maps the first half of a glyph to the offset before it and the second half to the offset after it. Invisible soft hyphens and zero-width spaces occupy zero width, so offsets before and after them share a position.
- **Superscripts and subscripts.** The caret matches the script's reduced height and vertical offset. When a subscript stacks beneath a superscript (`x~i~^2^`), both share the same horizontal start and maintain distinct stops; `caretAt` separates them by vertical coordinate.
- **Default `affinity`.** When `affinity` is omitted, `caretRect` returns the `'downstream'` position everywhere except at soft line wraps, where it returns the upstream line end. Across column or page breaks, the offset after a column's last character stands at the end of that column's last line.
- **Design-painted titles.** Carets track individual characters on the title's lines and navigate like normal paragraphs, skipping auto-generated numbers and labels. In joining scripts (Arabic, Syriac), every letter has its own shaped stop, and ligatures subdivide evenly across their component letters.
- **Inline chips (`:chip[…]`).** Carets step between painted letters inside the chip, while offsets immediately before and after it stand at the outer edges of its box. RTL chips read from right to left.
- **Exercises.** Every author-written character—statements, options, both sides of matching pairs, ordering/sorting items, and word-bank entries—has a caret stop in rendered order. Auto-generated elements (exercise numbers, option letters, blanks) and derived graphics (crossword/word-search grids, column arithmetic) have no stops. Inside a word bank, the offset before a word's first letter sits inside its chip box; empty parts have one stop at their text origin.
- **Structural markup.** Offsets inside container syntax (exercise fences, matching arrows, word-bank pipes, closing `:::`) paint nothing; `caretRect` snaps to the nearer of the preceding text's end or the following text's start inside the box.
- **Zero-width inline marks.** Non-printing directives like `:index{…}` at the beginning or end of a paragraph anchor to the start of its first line or the end of its last line.
- **Auto-generated notes.** Notes created by the layout (such as links printed as footnotes) never hijack caret offsets belonging to the calling paragraph.
- **Hanging punctuation.** Marks pushed outside the text block (`cjk.hangingPunctuation`) still hit-test cleanly, mapping points on them to the trailing caret stop.
- **Comic pages.** `caretAt` resolves into speech balloons only for points inside a comic strip (hitting the balloon under the pointer or the nearest lettering); points outside the strip resolve against surrounding page text, and offsets inside balloon text always place their carets inside the balloon.

These behaviors come directly from the engine's layout geometry—the same APIs available if you draw your own caret overlay ([Text on the page](Integration-Text-on-the-Page)).

### A host that agrees to every move

If your application needs to approve or constrain caret moves (for locked chapters or shared collaborative selections), listen to `selectionrequest` or enable `controlledSelection` and respond via `setSelection`. See [the page viewer](Integration-Page-Viewer#the-selection-in-the-hosts-hands).

## The input surface and the `edit` event

```js
const viewer = createViewer(el, { document: doc, markdown, editable: true });

viewer.on('edit', (e) => {
  // e.inputType: 'insertText', e.range: { start: 412, end: 412 }, e.text: 'a'
});
```

When `editable` is enabled, the viewer maintains keyboard focus inside a hidden input surface positioned directly at the caret, ensuring OS IME candidate windows, accent popovers, and dictation bubbles appear right where the user is typing. The surface mirrors the plain text of the caret's current paragraph (or chip text when inside a chip) so IME reconversion, predictive keyboards, and screen readers have live context. Its accessible name defaults to `'Page text'` (`labels.input`), and calling `viewer.element.focus()` delegates focus into it.

You can toggle editability dynamically via `setOptions({ editable: false })` without re-rendering pages, and inspect the current state with `viewer.editable`.

Remember: the viewer never edits your text. It emits an `edit` event describing the user's intent, and the page updates only when your host passes in the next laid-out document.

| Field | Description |
| --- | --- |
| `inputType` | Standard Input Events action name: `insertText`, `insertReplacementText` (spellcheck replacement), `insertParagraph`, `insertLineBreak`, `insertFromPaste`, `insertFromDrop`, `insertCompositionText`, `insertFromComposition`, `deleteContentBackward`, `deleteWordBackward`, `deleteSoftLineBackward` (and their `Forward` counterparts), `deleteByCut`, `formatBold`, `formatItalic`, `historyUndo`, `historyRedo`, plus any other type emitted by the browser. |
| `range` | The Markdown slice to replace: the active selection; for a collapsed delete, the target unit (character, word, or visual line); or the current in-progress composition range. |
| `text` | Inserted or composed text. Omitted for deletions, formatting, history actions, pastes, and drops. |
| `dataTransfer` | Clipboard or drag-and-drop payload for paste and drop events. Read it synchronously inside your listener—the browser clears it once the event finishes. |
| `composing` | `true` while an IME or dead-key composition is in progress and subsequent updates will replace this range. |
| `selection`, `pending` | The selection used to compute `range`, and whether it came from a host-supplied pending selection (see [A layout slower than a key](#a-layout-slower-than-a-key)). |
| `originalEvent` | The underlying DOM event, when present. |
| `preventDefault()`, `defaultPrevented` | Rejects the edit: prevents a cut from modifying the clipboard and cancels an active composition. |

The event object matches `applyEdit`'s expected input directly, so Markdown-backed hosts can forward `e` verbatim.

### The keys that edit

| Keys | `inputType` |
| --- | --- |
| Enter; Shift + Enter | `insertParagraph`; `insertLineBreak` |
| Backspace; Delete | `deleteContentBackward`; `deleteContentForward` |
| Option (macOS) or Ctrl (Windows, Linux) + Backspace or Delete | `deleteWordBackward`, `deleteWordForward` |
| ⌘ + Backspace or Delete (macOS) | `deleteSoftLineBackward`, `deleteSoftLineForward` |
| ⌘ B, ⌘ I (macOS); Ctrl B, Ctrl I | `formatBold`, `formatItalic` |
| ⌘ Z, Shift ⌘ Z (macOS); Ctrl Z, Shift Ctrl Z or Ctrl Y | `historyUndo`, `historyRedo` |

Browsers do not consistently fire native input events for bold, italic, undo, redo, or Enter/Backspace when the hidden element has no surrounding text. The viewer synthesizes those from keydowns so your host receives identical `edit` events across every browser.

### Compositions

IMEs, dead keys, and accent menus build characters over several intermediate states. With `composition: 'steps'` (the default), every intermediate step emits an `edit` event with `composing: true`: the first replaces the selection, each update replaces the previous step's text, and the final commit fires `insertFromComposition` with `composing: false`. Users see the underlined composition laid out live in place.

With `composition: 'commit'`, the viewer renders the in-progress text in its own overlay (`.pv-composition`) and emits only a single `edit` event when composition finishes. Choose `'commit'` for collaborative or remote-synced editors so half-composed syllables never broadcast to other authors. You can switch `composition` on a live viewer at any time.

### The clipboard

Copy and cut write both plain text (`text/plain`) and Markdown (`text/markdown`) to the clipboard; customize the plain-text payload via the viewer's `copyText` option. Cut fires `deleteByCut` first—calling `e.preventDefault()` leaves the clipboard untouched.

Paste arrives as `insertFromPaste` carrying the clipboard's `dataTransfer`. Because text copied from Postext pages includes `text/markdown`, your host can preserve rich formatting on paste:

```js
viewer.on('edit', (e) => {
  const copied = e.inputType === 'insertFromPaste' ? e.dataTransfer?.getData('text/markdown') : '';
  const done = copied
    ? applyEdit(markdown, { inputType: e.inputType, range: e.range, text: copied }, { syntax: 'markdown' })
    : applyEdit(markdown, e);
  // … continue as in the first example
});
```

### A layout slower than a key

When layout runs asynchronously in a Web Worker, your host's Markdown moves ahead of the rendered pages between edits. Tell the viewer about the new caret position immediately with `setPendingSelection(selection)`. Until the next `setDocument` (or `setPendingSelection(null)`):

- Subsequent edits compute their ranges against that pending selection and set `pending: true`.
- Collapsed deletes report only the caret offset (since visual line boundaries from stale pages may be outdated), letting `applyEdit` derive the deleted unit directly from the latest Markdown.
- Caret-navigation keys wait for the fresh layout before moving.

This keeps rapid bursts of typing strictly ordered without dropped characters:

```js
import { createLayoutWorker } from 'postext/worker';
import { createViewer } from 'postext-viewer';
import { applyEdit } from 'postext-viewer/markdown';

const worker = createLayoutWorker();
const layOut = (md) => worker.build({ markdown: md, editing: true }, config, { tapesKey: 'chapter-3' });

let markdown = chapter; // owned by the host
const viewer = createViewer(el, { document: await layOut(markdown), markdown, editable: true });

let asked = 0;
viewer.on('edit', async (e) => {
  const done = applyEdit(markdown, e);
  if (!done) return;
  markdown = done.markdown;
  viewer.setPendingSelection(done.selection); // host text is now ahead of the rendered pages
  const mine = ++asked;
  const doc = await layOut(markdown);
  if (mine !== asked) return; // a newer layout is already in flight
  viewer.setDocument(doc, { markdown, caret: done.selection, reveal: 'caret' });
});
```

If you run `buildDocument` synchronously on the main thread, you do not need `setPendingSelection`. Reusing the same `tapesKey` lets the worker build incrementally from the previous layout (see [Loading books](Integration-Loading-Books#layout-in-a-worker)), and [the page viewer](Integration-Page-Viewer#a-new-layout) explains how updated documents swap in without flashing a blank frame.

## Edits into Markdown: `applyEdit`

```js
import { applyEdit } from 'postext-viewer/markdown';

const done = applyEdit(markdown, edit, options);
// done: { markdown, selection, edits, map }, or null
```

`applyEdit(markdown, edit, options?)` transforms an `edit` intent into updated Markdown with word-processor ergonomics. It is a pure string function requiring neither a viewer nor a browser, and returns:

- `markdown`: the updated Markdown string.
- `selection`: `{ anchor, focus, affinity }`, ready to pass straight to `setDocument`'s `caret` option.
- `edits`: ordered replacement ranges describing the exact diff against the prior Markdown.
- `map`: an offset map you can pass to `mapOffset` from `postext/annotate` to keep comments, highlights, and remote carets anchored ([Anchors and edits](Integration-Anchors-and-Edits)).

It returns `null` when nothing changes—for example, Backspace at offset 0, or non-mutating intents like `historyUndo` and `historyRedo`.

`edit` accepts `{ inputType, range, text?, dataTransfer? }`, matching the viewer's event shape. Your own toolbar buttons can invoke it the same way:
`applyEdit(markdown, { inputType: 'formatBold', range: { start: 40, end: 52 } })`.

| Option | Behavior |
| --- | --- |
| `syntax` | `'text'` (default): treats typed and pasted characters literally, escaping any sequence Markdown would parse as syntax. `'markdown'`: writes raw Markdown directly for power users authoring syntax by hand. |
| `parse` | Parser overrides matching your layout config where it differs from defaults (`fences`, `indentedCode`, `scores`, `plusUnderline`). Editing layout mode is always assumed. |

Internally, `applyEdit` parses your document with the Postext engine's own parser and re-parses the output to verify that block structure matches what a writer expects.

### Enter and the line break

| Caret location | What Enter does |
| --- | --- |
| Paragraph | Splits it in two; at the end, opens a new empty paragraph |
| Heading | Keeps text before the caret in the heading and moves the rest into a new paragraph |
| List item | Starts the next item (preserving numbering); on an empty item, exits the list |
| Quotation | Splits the quotation; on an empty line, turns it into a normal paragraph |
| Final empty paragraph of a box | Exits the box |
| Code listing | Inserts a newline |
| Inside a chip | Opens a new paragraph after the chip |
| Inside an exercise word bank | No-op |

Leading spaces that would otherwise start the newly created block after Enter are trimmed (matching indentation rules). Pressing Enter at the first character of a paragraph beginning with an index mark places the new empty paragraph before that mark.

Shift + Enter (`insertLineBreak`) inserts an in-block forced line break: a trailing `\` in paragraphs and quotations, `\\ ` in single-line blocks like headings and list items, or a raw newline in code listings. The caret lands right after the break so typing Space starts the new line cleanly.

### Enter in a poem

Inside `:::verse`, `applyEdit` implements the conventions from [Empty lines of verse](#empty-lines-of-verse):

- Enter inserts a newline at the caret, adding `\` before it at line starts or on empty lines, and after it at line ends. At the start of a line, the new empty line is inserted ahead of any indent or step marker so the existing line keeps its indentation; mid-line, trailing spaces after the caret are trimmed.
- A second Enter on an empty final line of a stanza inserts a blank line before it, starting a new stanza with that empty line.
- A third Enter on a single-empty-line final stanza removes that stanza and opens an empty paragraph after the poem (or replaces the entire poem if it was the poem's sole line).
- Shift + Enter always inserts a plain verse line—even on an empty final line.
- Backspace at the start of a line removes the preceding newline along with any trailing backslash on the line above and any indent/step marker on the current line; on an empty line it deletes the line. At the start of a stanza, Backspace removes the blank line and merges the stanza into the previous one without altering its lines. Delete at the end of a stanza merges the next stanza up. Neither key deletes past the poem's fences.

### Deleting

Deletion removes the target range, keeps surrounding inline syntax cleanly balanced, and merges the remaining tail block into the starting block. When given a collapsed range (for example, while `pending: true`), `applyEdit` resolves the unit named by `inputType` directly from the Markdown: one user-perceived grapheme cluster, a word plus intervening spaces, or up to a line break or block boundary.

At the start of a block with no selection, Backspace first converts a list item, heading, or quotation into a plain paragraph, and on the next press merges that paragraph into the preceding text block. Delete at the end of a block pulls the next block up. Pressing Enter and then Backspace at the end of a callout box's final paragraph keeps the closing fence intact beneath the text.

### Formats and pasted text

`formatBold` and `formatItalic` wrap the selected range in emphasis syntax—or unwrap it if the entire range already carries that format. Pasted text is escaped as plain text unless `{ syntax: 'markdown' }` is specified; line breaks inside pasted text behave like Enter, and multi-paragraph pastes inserted between paragraphs become full paragraphs.

### Escapes

Under the default `syntax: 'text'`, `applyEdit` guarantees WYSIWYG behavior: typing `*` renders a literal asterisk, and starting a paragraph with `# ` or `1. ` keeps it a paragraph. Backslashes are inserted only where Postext's parser would otherwise recognize markup, verified by re-parsing the result:

| Typed | Written to Markdown | Reason |
| --- | --- | --- |
| `*b*` inside a line | `\*b\*` | Would otherwise parse as italics |
| `[a](b)` | `\[a\](b)` | Would otherwise parse as a link; an escaped bracket prevents link parsing |
| `# x`, `- x`, `> x` at paragraph start | `\# x`, `\- x`, `\> x` | Would otherwise start a heading, list item, or blockquote |
| `1. x` at paragraph start | `1\. x` | Would otherwise start an ordered list item |
| `:index[x]` | `\:index\[x\]` | A colon before a letter would open an inline directive |
| `![x](y)` | `!\[x\](y)` | Would otherwise parse as an image |
| Trailing backslash at the end of a paragraph | `end\\\` when another paragraph follows | The pair represents the literal backslash, and the third prevents a forced break |

Surrounding escapes automatically update as adjacent characters change: typing `a` after `end\\\` simplifies it to `end\a`, and deleting characters so markup slides next to a backslash escapes it automatically. If your host assembles Markdown directly, use the exported helpers `escapeText(text)` (for inline spans) and `escapeLine(text)` (for standalone paragraphs). See [Document format](Document-Format#authoring-conventions) for the engine's escape grammar; escaping for brackets, directive colons, image bangs, and backslashes was added in postext 1.106.

### Chips and the words of a bank

Inside `:chip[…]` spans and `::bank[…]` exercise word banks, edits flow smoothly inside the brackets character by character:

- Typed, pasted, and composed characters insert at the caret with standard escaping (including closing brackets). Multi-line pastes flatten to a single line with spaces replacing line breaks.
- Typing over selected letters replaces them in place, so selecting all text inside a chip and typing preserves the chip's box and style.
- Chip edges are not separate characters: Backspace right after a chip deletes its final letter, Backspace at its first letter deletes what precedes the chip, and Delete mirrors both directions. Deleting a chip's last remaining letter removes the entire chip, brackets, and attributes.
- Word-bank entries stay isolated from one another: deleting at the start of a word is a no-op, deleting a word's last letter removes that entry and its adjacent bar, and typing `|` inside a bank splits the word into two entries.
- `formatBold` and `formatItalic` are ignored on selections strictly inside a chip, and wrap the entire chip when a selection crosses its boundary.

### Limits

- Backspace never deletes an image, table, or formula block sitting between two paragraphs; remove resource blocks through your host's own controls.
- A backslash right before a soft newline inside a paragraph is parsed as a hard break. In titles, captions, and table cells, `\\` always acts as a line break, so a literal backslash cannot precede markup there.
- Formatting actions beyond bold and italic are handled by the host via its own Markdown edits.

## The page editor

If your host stores documents as Markdown, `createPageEditor` (`postext-viewer/editor`) and `<PageEditor>` (`postext-viewer/editor/react`) bundle this entire stack—editable viewer, layout worker, `applyEdit`, undo history, and optimistic key handling—behind a high-level API. See [The page editor](Integration-Page-Editor) for options, events, saving flows, and measured latency numbers.

## What stays in the host

Following the rest of the [integration API](Integration), Postext provides the typesetting and editing mechanics while leaving product state firmly in your host:

- **Document ownership.** The viewer never mutates your source. Even the higher-level page editor only holds the Markdown you pass in and reports changes back out.
- **Permissions and read-only states.** Postext has no built-in role system. Veto individual actions with `preventDefault()` (in `onEdit` or the viewer's `edit` listener), or disable editing outright with `setOptions({ editable: false })`.
- **Undo and redo.** `historyUndo` and `historyRedo` arrive as regular `edit` events. The page editor resolves them against its own stack; custom-model hosts wire them to their model's undo manager.
- **Comments, tracked changes, and saving.** Render strikethroughs, margin notes, and suggestions as [marks](Integration-Annotation-Marks) driven from your own data store.

## A tree or a shared document as the model

Applications backed by a structured node tree or database rows keep their own canonical model. Serialize the model to Markdown while recording each node's starting offset, then map incoming `edit` ranges back through that index:

```js
viewer.on('edit', (e) => {
  const from = locate(e.range.start); // { node, offset } in your host model
  const to = locate(e.range.end);
  if (!mayEdit(from.node, to.node)) return e.preventDefault();
  model.replace(from, to, e); // split, merge, or mutate nodes in your model
  const markdown = write(model);
  viewer.setDocument(layOut(markdown), { markdown, caret: caretOf(model), reveal: 'caret' });
});
```

Within any node storing inline Markdown, you can still call `applyEdit` on that single node's string to get escaping, bold/italic toggling, and delete-unit resolution for free. Pair custom models with `composition: 'commit'` so each composed word lands as one atomic model operation.

For multi-user collaboration (CRDTs or operational transformation), keep the shared document as the source of truth and treat the page editor as a live view. Broadcast local edits from `change` (or from `onEdit` if your host applies them itself), and feed remote updates in via `setMarkdown(next, { history: 'keep' })` so the local caret rides across remote changes intact. Every `change` event includes a `map` so collaborators' carets track cleanly with `mapOffset` and render via `caretRect` on a [host layer](Integration-Page-Viewer#host-layers).

## Browsers

| Browser | Input surface | Behavioral notes |
| --- | --- | --- |
| Chrome and Edge 121+ | `EditContext` (no hidden editable DOM node) | Text arrives directly from the context without DOM input events; the viewer feeds caret and composition bounds back to the browser so IME popups track accurately. |
| Firefox | Offscreen editable element positioned at the caret | Mirrors the caret's paragraph; native input events are intercepted and emitted as `edit` events instead of mutating the element. |
| Safari | Offscreen editable element | Fires extra composition input events after composition has already ended; the viewer filters out redundant trailing events. |

Because no browser fires consistent native input events for bold, italic, undo, redo, or Enter/Backspace in an empty mirror element, the viewer synthesizes those from key events so all three engines deliver an identical stream of `edit` events.

Set `inputSurface: 'element'` to force the hidden-element path everywhere (`'auto'` is the default). Chrome 158 was verified on both paths with keyboard input, dead keys, a Japanese IME, and clipboard operations; Firefox 158 was verified across pointer selection, typing, Enter, Backspace, and arrow navigation. Safari's event-ordering quirks are covered by unit tests, though Safari itself was not driven end to end.

## In the Cookbook

- [Writing on the page](https://postext.dev/en/cookbook/writing-on-the-page.md): a page editor paired with a custom host toolbar.
- [Edits of the page into your own model](https://postext.dev/en/cookbook/edits-into-your-own-model.md): storing a document as database rows.
- [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md): tracking a collaborator's caret across live edits.
