# Roadmap

The roadmap is organised around four phases, mirroring the structure in the [README](https://github.com/drnachio/postext/blob/develop/README.md). Items marked ✅ are shipping today; items marked ⬜ are planned.

Because the project is community-driven, the order within a phase is negotiable — if a contributor shows up with deep expertise in a particular area, that area gets priority.

---

## Phase 1 — Foundation

- ✅ Core layout data structures (columns, blocks, inline resources, break points)
- ✅ Integration with [`@chenglou/pretext`](https://github.com/chenglou/pretext) for text measurement
- ✅ Enriched markdown input format definition and parser
- ✅ Basic single-column layout with paragraph placement
- ✅ Configuration file schema (first draft)

## Phase 2 — Editorial layout

- ✅ Multi-column layout engine
- ⬜ Column balancing algorithm
- ⬜ Resource placement within columns (images, figures, tables)
- ⬜ Text flow around obstacles (using pretext's `layoutNextLine`)
- ✅ Orphan and widow prevention
- ⬜ Keep-together rules (headings + first paragraph, figures + captions)

## Phase 3 — Professional typography

- ✅ Hyphenation dictionary integration (Hypher + TeX patterns, eight locales)
- ⬜ Footnote and endnote systems
- ⬜ Pull quotes and margin notes
- ✅ Fine-grained spacing rules (configurable spacing scale)
- ✅ Rag optimization (Knuth-Plass demerits)
- ⬜ Configuration file format finalization

## Phase 4 — Output targets

- ✅ Web renderer (HTML/CSS with precise positioning)
- ✅ PDF renderer (`postext-pdf`)
- ✅ Interactive playground in `apps/web` (and the `postext-sandbox` package)
- ✅ Visual configuration editor
- ✅ Asynchronous layout worker with last-wins cancellation

---

## Not on the roadmap

These are deliberate scope decisions — see [Architecture → Non-Goals](Architecture#non-goals) for the reasoning:

- **Server-side rendering.** The engine depends on canvas font metrics and stays browser-only for the foreseeable future.
- **WYSIWYG editing.** Postext is a layout engine, not an editor. It can render the output of an editor, but it does not implement cursor, selection, or input handling.
- **CSS `column-count` wrapper.** Postext replaces CSS multi-column layout; it does not delegate to it.
- **Responsive breakpoint management.** Consumers decide when to re-lay-out.
- **Collaborative editing.** Layout is stateless — collaboration belongs in a higher layer.
- **Font loading or management.** Fonts must already be available when measurement runs.

---

## How to influence the roadmap

- Vote on existing [issues](https://github.com/drnachio/postext/issues) with a reaction — 👍 counts.
- Open an issue describing the outcome you need. Concrete problems beat abstract wishes.
- Start a [discussion](https://github.com/drnachio/postext/discussions) if the idea is still fuzzy.

Implementation PRs for unchecked items are very welcome — see [[Contributing]] and [[Development Setup|Development-Setup]] before starting.
