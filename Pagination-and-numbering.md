# Pagination and numbering

Postext numbers pages via a dedicated sequencer rather than leaning on the physical page index. This lets a document mix roman-numeral front matter, arabic chapters starting at 1, chapters opening on the right-hand page, and labelled appendices — with the PDF viewer's page indicator matching the printed labels.

This page is a short signpost — the canonical reference lives in the [`docs/`](https://github.com/drnachio/postext/tree/main/docs) pages linked below.

## Five knobs you actually turn

- **`page.pageNumbering`** — document-wide default: `{ format, startAt }`. Five formats: `'decimal'`, `'lower-roman'`, `'upper-roman'`, `'lower-alpha'`, `'upper-alpha'`.
- **`:::pagebreak`** (source-authored directive) — forces the next block to open on a new page. `:::pagebreak{parity="odd"}` / `{parity="even"}` pads with a blank page when needed.
- **`:::numbering{format="decimal" startAt=1}`** (source-authored directive) — at the next page boundary, switches format and/or restarts the counter. Both attributes are optional.
- **Heading `breakBefore`** (per level) — `{ enabled, parity }` forces a page break before every heading of that level, with the same parity semantics as `:::pagebreak`.
- **`{pageNumber}` placeholder** in headers/footers — resolves to the formatted label (`iv`, `1`, `AA`, …) from the active numbering sequence.

## What you get out

Every `VDTPage` carries:

- `pageNumberValue: number` — the raw counter.
- `pageLabel: string` — the formatted label rendered in headers/footers.
- `pageNumberFormat: NumeralStyle` — the active format at that page.
- `blankForParity?: true` — flags pages inserted to satisfy a parity constraint. They count as real pages in numbering and receive headers/footers normally.

The PDF backend emits a `/PageLabels` number tree so Preview / Acrobat show the same labels you see on screen. Alpha sequences past `Z` fall back to per-page `/P` prefix entries carrying the literal bijective labels (`AA`, `AB`, …).

## Canonical example: book with roman front matter

```md
---
title: "A Book With Front Matter"
---

# Preface

…

:::pagebreak{parity="odd"}
:::numbering{format="decimal" startAt=1}

# Chapter 1
```

With `headings.levels[0].breakBefore = { enabled: true, parity: 'odd' }`, every `# Chapter` opens on a right-hand page. Preface pages are labelled `i`, `ii`, `iii`, …; chapters restart at `1`.

## Read next

- [docs/configuration → Page → Numbering](https://postext.dev/en/docs/configuration#numbering) — full `page.pageNumbering` reference.
- [docs/configuration → Headings → Break before](https://postext.dev/en/docs/configuration#break-before) — per-level page-break control.
- [docs/document-format → Directives](https://postext.dev/en/docs/document-format#directives) — `:::pagebreak` and `:::numbering` syntax and worked examples.
- [docs/sandbox](https://postext.dev/en/docs/sandbox) — Numbering subsection and per-heading Break-before toggle in the sandbox UI.

## Not yet supported

- Named / composite sequences like `A-1..A-n` (alpha primitive only).
- Section-scoped headers/footers tied to numbering blocks.
- `{physicalPageNumber}` placeholder.
- Custom format functions, CJK numerals.
