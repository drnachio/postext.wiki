# Postext Wiki

**A programmable typesetter for the web.**

Postext is a browser-native layout engine that bridges centuries-old print typesetting craft and the modern web. It takes enriched markdown and applies professional editorial layout rules — column balancing, orphan/widow prevention, hyphenation, text flow around images, footnote placement — to produce publication-grade output for **canvas**, **HTML** and **PDF**.

Built on top of [`@chenglou/pretext`](https://github.com/chenglou/pretext) for DOM-free text measurement at 300–600× the speed of DOM reflow.

- **Repository:** [drnachio/postext](https://github.com/drnachio/postext)
- **Website & live docs:** [postext.dev](https://postext.dev)
- **Published package:** [`postext` on npm](https://www.npmjs.com/package/postext)
- **License:** MIT

---

## Start here

- [[Introduction]] — What Postext is, why it exists, and the problem it solves.
- [[Getting Started|Getting-Started]] — Install, first layout, worker integration.
- [[Sandbox]] — Interactive playground for experimenting with the engine.

## Authoring

- [[Document Format|Document-Format]] — The markdown subset Postext parses.
- [[Configuration]] — Complete reference for `PostextConfig`.
- [[Hyphenation and Justification|Hyphenation-and-Justification]] — Knuth-Plass line breaking, hyphenation, loose-line debugging.
- [[Pagination and numbering|Pagination-and-numbering]] — `pageNumbering`, `:::pagebreak` / `:::numbering` directives, heading `breakBefore`, and PDF page labels.

## Internals

- [[Architecture]] — VDT, seven-pass pipeline, convergence loop, backends.
- [[Project Structure|Project-Structure]] — Monorepo layout (apps & packages).
- [[Packages]] — `postext`, `postext-pdf`, `postext-sandbox`.
- [[API Reference|API-Reference]] — Public exports from the `postext` package.

## Community

- [[Development Setup|Development-Setup]] — Clone, build, test, lint.
- [[Contributing]] — How to join, areas where help is welcome, vision.
- [[Roadmap]] — Phased feature plan and current status.

---

## At a glance

```
  Enriched Markdown              Postext engine                   Output
  ─────────────────         ─────────────────────────         ─────────────
                            ┌────────────────────────┐
  # Heading                 │                        │         Canvas
  Paragraph text...         │  1. Parse & structure  │    ┌─► HTML
  More text with a     ───► │  2. Measure (pretext)  │ ───┤
  ![figure](ref) and        │  3. Apply layout rules │    └─► PDF
  a [^footnote].            │  4. Compute geometry   │
                            │                        │
                            └────────────────────────┘
                                      ▲
                              PostextConfig
                            (columns, rules, spacing)
```

```ts
import { buildDocument, renderToCanvas, renderToHtml } from 'postext';

const vdt = buildDocument(content, config);
const canvases = renderToCanvas(vdt);   // bitmap preview
const html     = renderToHtml(vdt);     // DOM output
// renderToPdf(vdt, { fontProvider }) lives in the postext-pdf package
```

One Virtual Document Tree, three renderers, pixel-perfect agreement across all of them.
