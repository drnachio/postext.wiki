# Pagination and numbering

Postext numbers pages via a dedicated sequencer rather than leaning on the physical page index. This lets a document mix roman-numeral front matter, arabic chapters starting at 1, chapters opening on the right-hand page, labelled appendices, and deliberate end-of-chapter breathing space — with the PDF viewer's page indicator matching the printed labels.

This page is a short signpost — the canonical reference lives in the [`docs/`](https://github.com/drnachio/postext/tree/main/docs) pages linked below.

## Five knobs you actually turn

- **`page.pageNumbering`** — document-wide default: `{ format, startAt }`. Five formats: `'decimal'`, `'lower-roman'`, `'upper-roman'`, `'lower-alpha'`, `'upper-alpha'`.
- **`:::pagebreak`** (source-authored directive) — forces the next block to open on a new page. `:::pagebreak{parity="odd"}` / `{parity="even"}` adds a blank padding page when the natural next page would be on the wrong side. `{parity="always-odd"}` / `{parity="always-even"}` additionally guarantee at least one mandatory blank separator page between the preceding content and the new page.
- **`:::numbering{format="decimal" startAt=1}`** (source-authored directive) — at the next page boundary, switches format and/or restarts the counter. Both attributes are optional.
- **Heading `breakBefore`** (per level) — `{ enabled, parity }` forces a page break before every heading of that level. Parity accepts the same five values as the directive.
- **`{pageNumber}` placeholder** in headers/footers — resolves to the formatted label (`iv`, `1`, `AA`, …) from the active numbering sequence.

## What you get out

Every `VDTPage` carries:

- `pageNumberValue: number` — the raw counter.
- `pageLabel: string` — the formatted label rendered in headers/footers.
- `pageNumberFormat: NumeralStyle` — the active format at that page.
- `blankForParity?: true` — flags pages inserted to satisfy a parity constraint. These belong to the **upcoming** chapter in `{chapterTitle}` headers — the blank only exists because the next chapter wanted that side of the spread.
- `blankForForce?: true` — flags the mandatory leading separator page inserted by an `always-*` parity mode. These belong to the **previous** chapter — the gap is a deliberate end-of-chapter breath, not parity padding for the new one.

The PDF backend emits a `/PageLabels` number tree so Preview / Acrobat show the same labels you see on screen. Alpha sequences past `Z` fall back to per-page `/P` prefix entries carrying the literal bijective labels (`AA`, `AB`, …).

## Parity modes

| Mode | Behavior |
|---|---|
| `'any'` | No parity constraint. The break just opens a new page. |
| `'odd'` | Ensure the new page is odd (right-hand). A single blank is inserted only if the natural next page is even. |
| `'even'` | Same but for even (left-hand). |
| `'always-odd'` | Guarantee **at least one mandatory blank separator page** before landing on an odd page. The separator belongs to the previous chapter; any further parity padding belongs to the new chapter. |
| `'always-even'` | Same but for even. |

### Document-start exception

When the very first block of a document is a heading with `breakBefore` enabled — or the source opens with a `:::pagebreak` — parity enforcement is skipped while the first page is still empty. The heading lands on page 1 as written, without a spurious leading blank, regardless of the configured parity.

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

Swap `parity: 'odd'` for `parity: 'always-odd'` if you want a deliberate blank page between every chapter regardless of where the previous one ended — useful for luxury book design.

## Sandbox UI

- **Page → Numbering** subsection exposes `Format` + `Start at`.
- **Headings → H*n* → Break before** toggle, with a nested `Break parity` selector (5 options).
- The Markdown editor toolbar has dedicated buttons for inserting `:::pagebreak` and `:::numbering`.
- Warnings surface unknown directives, invalid parity / format / startAt values, parity cascades (>2 consecutive padding blanks, usually a misconfiguration) and PDF alpha overflow.

## Read next

- [docs/configuration → Page → Numbering](https://postext.dev/en/docs/configuration#numbering) — full `page.pageNumbering` reference.
- [docs/configuration → Headings → Break before](https://postext.dev/en/docs/configuration#break-before) — per-level page-break control.
- [docs/document-format → Directives](https://postext.dev/en/docs/document-format#directives) — `:::pagebreak` and `:::numbering` syntax and worked examples.
- [docs/sandbox](https://postext.dev/en/docs/sandbox) — Numbering subsection, Break-before toggle, and toolbar buttons in the sandbox UI.

## Not yet supported

- Named / composite sequences like `A-1..A-n` (alpha primitive only).
- Section-scoped headers/footers tied to numbering blocks.
- `{physicalPageNumber}` placeholder.
- Custom format functions, CJK numerals.
