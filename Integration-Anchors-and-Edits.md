# Integration: anchors and edits

> textAnchor and resolveAnchor keep a comment on its words while the Markdown is rewritten (exact, moved, ambiguous, orphaned); applyEdits and mapOffset write corrections into the Markdown and carry the other anchors along; the types TextAnchor, AnchorResolution, TextEdit, OffsetMap and EditResult, a storage schema for the host, and the policy for revisions the host did not make and for chapters of a book

*Generated from [`docs/integration-anchors-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-anchors-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-anchors), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers. A comment points at some words, but the author keeps changing the text, so the words move. The page shows how to save a comment with the words it covers and a few words on each side. Later the system finds those words again, or says plainly that it cannot. It also shows how to write corrections into the text so the other comments stay in place, and how to lay out the tables that keep all this in a database.

**Store an anchor, not an offset: the words of a comment and some context, found again in the next revision of the text.**

An offset is only good for the text it was taken from. If the author adds a
sentence at the top of the chapter, every comment below points 80 characters
too early. A content system has to carry its comments through each revision,
and `postext/annotate` gives it the calls to do so.

They are pure string work: no layout, no page and no DOM. A browser, a
worker and a server run the same search on the same text and find the same
place, so the host can resolve anchors where it stores them. Offsets are
UTF-16 indices into the chapter's Markdown file, front matter counted, as
[`rangeRects`](Integration-Text-on-the-Page) and the viewer's selection count them.

```js
import { textAnchor, resolveAnchor, applyEdits, mapOffset } from 'postext/annotate';
```

## Making an anchor: `textAnchor`

```js
import { textAnchor } from 'postext/annotate';

const range = { start: 32, end: 41 }; // from a selection in the viewer
const anchor = textAnchor(markdown, range);
// { start: 32, end: 41, text: 'the hives',
//   before: '# The apiary\n\nThe keeper walked ', after: ' at dawn, lifting each lid with ' }
```

The anchor keeps the range, the text it covered, and up to 32 characters on
each side (`DEFAULT_ANCHOR_CONTEXT`; `{ context: 64 }` for more, `0` for
none). It is plain JSON: store it in the comment's row as it is. A reversed
range is put the right way round, and offsets past the end of the file are
cut to it. A context never splits a surrogate pair, so emoji and the
characters outside the Basic Multilingual Plane survive a round trip through
a database.

An insertion point is an anchor with `start === end` and empty `text`: it is
found by its context alone.

## Finding it again: `resolveAnchor`

```js
import { resolveAnchor } from 'postext/annotate';

const found = resolveAnchor(newMarkdown, anchor);
switch (found.status) {
  case 'exact':     /* found.start, found.end: the same offsets, with the same text */ break;
  case 'moved':     /* found.start, found.end: the one place it fits */ break;
  case 'ambiguous': /* found.candidates: several places, ask a person */ break;
  case 'orphaned':  /* its text is gone */ break;
}
```

The search goes from strict to loose and stops at the first step that finds
the text:

1. In place: the text and its whole context are still at the stored offsets. `exact`.
2. The text with its whole context, anywhere in the file.
3. The same with shorter context, halved each time while it is at least `minContext` characters a side (default 4): with 32 characters, 16, 8 and 4.
4. The text alone (not for an insertion point).

At steps 2 to 4, one place gives `exact` when it is at the stored offsets
and `moved` when it is elsewhere. So `exact` means the same offsets and the
same text; the context round them may have changed (a word changed a few
characters after the range). Two or more places give `ambiguous` with the
candidates, and the search stops there. `resolveAnchor` never guesses
between two places that fit equally well: a comment on "the queen" in a
chapter where "the queen" appears six times stays ambiguous until the
context tells them apart. When no step finds the text, the answer is
`orphaned`.

`moved` does not say which step found the place. An anchor found by its text
alone, with none of its context, is `moved` like one found with all of it. A
host that wants only close matches compares the text round the new range
with `anchor.before` and `anchor.after` itself, and asks a person to look
when too little of it is still there. A higher `minContext` stops the
shorter-context steps sooner; the text-alone step is still tried for every anchor that has text.

What to do with each answer is the host's choice. Common ones:

| Status | A typical host |
| --- | --- |
| `exact` | Shows the comment, and stores `textAnchor(newMarkdown, found)` when the context changed. |
| `moved` | Shows it at the new range and stores the new anchor (`textAnchor(newMarkdown, found)`). |
| `ambiguous` | Lists it as "needs a place" with the candidates highlighted, and keeps the old anchor until a person picks one. |
| `orphaned` | Keeps it in the thread, marked as detached from the text, with the words it was made on (`anchor.text`). |

The [anchors through a revision](https://postext.dev/en/cookbook/anchors-through-a-revision.md)
recipe shows the four answers on two drafts of one chapter.

## Writing changes: `applyEdits`

When the host accepts corrections and writes them into the Markdown, the
anchors of the other comments move with the text, and no search is needed:

```js
import { applyEdits } from 'postext/annotate';

const edits = [
  { start: 87, end: 92, text: 'young bees' },  // replace "brood"
  { start: 140, end: 140, text: ' gently' },   // insert
];
const { markdown: next, map, anchors } = applyEdits(markdown, edits, storedAnchors);
// anchors[i] = { anchor, touched }: storedAnchors[i] with its offsets, text and context
// as they are in `next`; touched when an edit changed its own text
```

- Edits are given in offsets of the text before any of them; their order does not matter. Two insertions at one point go in in the order given.
- Overlapping edits throw a `RangeError`, and so does an edit outside the file. Two corrections that overlap need a person to choose, or must be applied one after the other (the second one's offsets carried through the first with `mapOffset`).
- An anchor before or after every edit keeps its words and moves by the length the edits added or removed.
- An anchor whose own text an edit changes is `touched`: it then covers the whole changed stretch, and its `text` is what is there now. The host decides whether the comment still applies.
- An insertion exactly at an anchor's edge stays outside it. An insertion point stays before text inserted at it.
- The carried anchors keep the context length they had (the longer of their two sides), remade on the new text.
- `anchors` may be left out; the answer then holds an empty list.

`map` turns any other offset of the old text into the new one:

```js
import { mapOffset } from 'postext/annotate';
mapOffset(map, 200);           // where offset 200 is now
mapOffset(map, 140, 'before'); // at an insertion point: before the inserted text
```

- At an insertion point, `'after'` (the default) puts the offset past the inserted text and `'before'` before it.
- An offset inside a replaced stretch, its first character included, goes to the replacement's end (`'after'`) or its start (`'before'`). An offset at the end of a replaced stretch goes to the end of the replacement.

Use it for the viewer's selection, a reader's place, a caret drawn by the
host, or offsets kept outside anchors. A `map` is good only for the text it
was made from: carry an offset through one map per revision, in order.

## Types

All of them are exported from `postext/annotate`.

| Name | What it is |
| --- | --- |
| `AnchorRange` | `{ start, end }`: a range of a Markdown file, `end` excluded. |
| `TextAnchor` | `AnchorRange` and `text` (the Markdown in the range when the anchor was made), `before` and `after` (up to `context` characters on each side). |
| `TextAnchorOptions` | `context?`: characters kept on each side. Default `DEFAULT_ANCHOR_CONTEXT`. |
| `DEFAULT_ANCHOR_CONTEXT` | The number `32`. |
| `AnchorResolution` | `{ status: 'exact', start, end }`, `{ status: 'moved', start, end }`, `{ status: 'ambiguous', candidates: AnchorRange[] }` or `{ status: 'orphaned' }`. A switch on `status` narrows it in TypeScript. |
| `ResolveAnchorOptions` | `minContext?`: the shortest context, per side, tried before the text alone. Default 4. |
| `TextEdit` | `AnchorRange` and `text`: replace `[start, end)` with `text`. An insertion when `start === end`, a deletion when `text` is empty. |
| `OffsetMap` | `{ steps }`: the edits applied, in order of the text, each `{ start, oldLength, newLength }`. Plain JSON: a host can store it beside the revision it leads to. |
| `OffsetBias` | `'before' \| 'after'`. |
| `CarriedAnchor` | `{ anchor: TextAnchor, touched: boolean }`. |
| `EditResult` | `{ markdown, map: OffsetMap, anchors: CarriedAnchor[] }`, the anchors in the order given. |

The signatures:

```ts
textAnchor(markdown: string, range: AnchorRange, options?: TextAnchorOptions): TextAnchor
resolveAnchor(markdown: string, anchor: TextAnchor, options?: ResolveAnchorOptions): AnchorResolution
applyEdits(markdown: string, edits: readonly TextEdit[], anchors?: readonly TextAnchor[]): EditResult
mapOffset(map: OffsetMap, offset: number, bias?: OffsetBias): number
```

## Costs

- `textAnchor` copies the range and its context: the anchor is the text's length plus up to twice the context.
- `resolveAnchor` checks the stored place first, which costs a few short comparisons. When the text moved, each later step is one `indexOf` pass over the file: with the default 32 characters, at most five passes (32, 16, 8 and 4 characters of context, then the text alone). It counts at most 64 places, so `candidates` holds at most 64 ranges.
- `applyEdits` builds the new text in one pass and carries each anchor through the edits.
- `mapOffset` walks the edits of the map up to the offset.

## Storing anchors

The host keeps its own records (a comment, a correction, a reader's note) and
stores the anchor next to each one, with the revision of the chapter it was
made on. A schema for a relational database, with the chapter's text kept by
revision:

```sql
create table chapter_revision (
  id          uuid primary key,
  chapter_id  uuid not null references chapter(id),
  parent_id   uuid references chapter_revision(id),  -- the revision it was made from
  markdown    text not null,                         -- exactly as passed to Postext
  edit_map    jsonb,                                 -- OffsetMap from parent_id, when the host made it
  made_by     text not null,                         -- 'host' (applyEdits) or 'outside' (an import, a merge)
  created_at  timestamptz not null default now()
);

create table chapter (
  id          uuid primary key,
  book_id     uuid not null,
  position    int not null,                          -- its place in the book, for ownChapter
  current_id  uuid references chapter_revision(id)
);

create table comment_anchor (
  comment_id  uuid primary key references comment(id), -- the host's own record
  chapter_id  uuid not null references chapter(id),
  revision_id uuid not null references chapter_revision(id), -- the anchor is valid on this one
  anchor      jsonb not null,      -- TextAnchor: { start, end, text, before, after }
  state       text not null default 'placed', -- placed | touched | ambiguous | detached
  candidates  jsonb                -- AnchorRange[] while ambiguous
);
create index on comment_anchor (chapter_id, revision_id);
```

The same fields fit a document store: one document per record with
`chapterId`, `revisionId`, `anchor`, `state` and `candidates`.

- Store the Markdown exactly as it was laid out and anchored. A host that changes line endings (CRLF to LF), trims the file or drops its front matter between the two moves every offset.
- `revision_id` says which text the stored offsets count in. An anchor whose `revision_id` is the chapter's current one is drawn as it is, with no search.
- Keep `anchor.text`: when an anchor is detached, it is all that is left of the words the comment was made on.
- Offsets are UTF-16 units. A server in a language that counts code points (Python) or bytes (Rust, Go) does not slice the stored Markdown with them; it resolves anchors with Postext (Node, Bun, Deno), or converts.

What the host does with each state:

| State | Set when | Then |
| --- | --- | --- |
| `placed` | `exact` or `moved`, or an anchor `applyEdits` carried untouched | Store `textAnchor(markdown, found)` and the current revision. Draw it. |
| `touched` | `applyEdits` answered `touched: true` | Store the carried anchor and the new revision. Draw it, and show the record as "the text changed under it" until a person keeps or closes it. |
| `ambiguous` | `ambiguous` | Keep the old anchor and its old revision; store `candidates`. When a person picks one, store `textAnchor(markdown, picked)` and the current revision. |
| `detached` | `orphaned` | Keep the old anchor and its old revision. Show the record beside the text with `anchor.text`. A person may place it again with a new selection. |

Keeping the old anchor for `ambiguous` and `detached` records matters: a
later revision may bring the words back (an undo, a reverted merge), and the
stored context still finds them there.

A correction the host accepts, written with its other anchors in one
transaction:

```js
import { applyEdits } from 'postext/annotate';

async function acceptCorrection(chapterId, correction) {
  const chapter = await db.chapters.get(chapterId);              // the host's own API
  const current = await db.revisions.get(chapter.currentId);
  const rows = await db.anchors.list({ chapterId, revisionId: current.id });

  const { markdown, map, anchors } = applyEdits(
    current.markdown,
    [{ start: correction.start, end: correction.end, text: correction.text }],
    rows.map((row) => row.anchor),
  );

  await db.transaction(async (tx) => {
    const revision = await tx.revisions.insert({
      chapterId, parentId: current.id, markdown, editMap: map, madeBy: 'host',
    });
    await tx.chapters.update(chapterId, { currentId: revision.id });
    for (const [i, row] of rows.entries()) {
      await tx.anchors.update(row.commentId, {
        revisionId: revision.id,
        anchor: anchors[i].anchor,
        state: anchors[i].touched ? 'touched' : row.state,
      });
    }
  });
  return markdown; // lay it out again, then lay the marks out again
}
```

Only the anchors on the current revision go through `applyEdits`. Anchors
left on older revisions (ambiguous or detached ones) keep their old text and
are resolved again when they are next shown.

The [applying accepted edits](https://postext.dev/en/cookbook/applying-accepted-edits.md) recipe
writes corrections this way.

## Revisions the host did not make

`applyEdits` is for changes the host writes. When the Markdown changed
elsewhere (an author's editor, a Git merge, an import, a translation tool),
there is no edit list: call `resolveAnchor` on every stored anchor against
the new text.

```js
import { resolveAnchor, textAnchor } from 'postext/annotate';

function reanchor(markdown, revisionId, rows) {
  return rows.map((row) => {
    if (row.revisionId === revisionId) return row;            // already on this text
    const found = resolveAnchor(markdown, row.anchor);
    switch (found.status) {
      case 'exact':
      case 'moved':
        return { ...row, revisionId, anchor: textAnchor(markdown, found), state: 'placed', candidates: null };
      case 'ambiguous':
        return { ...row, state: 'ambiguous', candidates: found.candidates };
      case 'orphaned':
        return { ...row, state: 'detached', candidates: null };
    }
  });
}
```

A policy for these revisions:

- **When to resolve.** On every new revision for a chapter with few anchors; on opening the chapter for one with many, which leaves rows of old revisions untouched until someone looks. Either way, a row says which revision its offsets count in.
- **From which text.** Resolve against the current text directly, from the anchor's stored words and context. An anchor several revisions behind is resolved in one step; it does not need the revisions in between.
- **Mixed histories.** When some revisions were the host's (with an `edit_map`) and some were not, an offset kept outside an anchor (a reader's place) can go through the maps of the host's revisions in order with `mapOffset`; at the first revision made outside, it becomes a search and needs an anchor. A host that may meet outside revisions stores anchors, not bare offsets, for everything it must find again.
- **A revision that changes a lot** (a chapter rewritten, translated or reordered) leaves many anchors `orphaned` or `ambiguous`. Show those as a list for a person to place again; do not move them to the nearest candidate in code.
- **Never drop a detached record.** The comment is the host's; the anchor only says where it is drawn.

## Across chapters

Anchors count in one chapter's Markdown. A host that keeps comments for a
whole book stores the chapter next to each anchor and resolves it against
that chapter's file.

- **Name chapters by id, not by position.** The geometry calls and the viewer take `chapter` and `ownChapter` as positions in the book (see [Text on the page](Integration-Text-on-the-Page#chapters-and-books)). Store the host's chapter id with the anchor and turn it into a position when the book is laid out, so that a chapter moved within the book keeps its comments.
- **Carried text.** When the viewer shows a chapter that carries text from another one, the `chapter` of `caretAt` and of the selection says which file the offsets are in. An anchor made there is stored with that chapter's id, not with the chapter on screen.
- **Text moved to another chapter.** Postext searches one file at a time: a paragraph cut from chapter 3 and pasted into chapter 5 leaves its anchors `orphaned` in chapter 3. A host that wants to find them can call `resolveAnchor` on the other chapters of the book and, when exactly one gives `exact` or `moved`, offer the move to a person.
- **Chapters split or joined.** Treat each new file as a revision of its own: resolve the anchors of the old chapters against each new one, and keep the rows that none of them place as detached.

## In the Cookbook

- [Anchors through a revision: moved, ambiguous, orphaned](https://postext.dev/en/cookbook/anchors-through-a-revision.md)
- [Applying accepted edits and carrying the other notes](https://postext.dev/en/cookbook/applying-accepted-edits.md)
- [Two carets on one page](https://postext.dev/en/cookbook/two-carets-on-one-page.md): a caret carried through every change with `mapOffset`.
- [Edits of the page into your own model](https://postext.dev/en/cookbook/edits-into-your-own-model.md)
