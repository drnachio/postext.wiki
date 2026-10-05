# Postext Configuration

> Complete reference for all Postext layout configuration options

*Generated from [`docs/configuration-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-en.mdx) (updated 2026-10-04). Read it on [postext.dev](https://postext.dev/en/docs/configuration), where it is also available in Spanish, Catalan, Chinese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page lists every setting that controls how your pages look. One group of settings holds all the choices: page size, number of columns, fonts, text size, headings, boxes, colours and more. You only write the settings you want to change, because each one starts with a sensible value. The page is a reference, so jump to the part you need. The last sections show programmers how to make web pages, PDF files and EPUB e-books from code.

## Pages of this reference

- [Page, layout, headers and footers](Configuration-Page-and-Layout) — Page, Layout, Headers & footers
- [Body text, headings, lists and maths](Configuration-Text) — Body text, Headings, Unordered Lists, Ordered Lists, Math
- [Notes, references, contents and index](Configuration-Notes-and-References) — Footnotes, Cross-references, Citations, Table of contents, Back-of-book index
- [East Asian typography](Configuration-East-Asian-Typography) — East Asian typography
- [Resources, tables, captions, diagrams and videos](Configuration-Resources) — Resource types, Table style, Caption style, Diagram style, Video style
- [Paragraph, chip, callout and heading styles, parts](Configuration-Styles) — Paragraph styles, Chip styles, Callout styles, Parts, Heading styles
- [Units, fonts, colours, viewers and debugging](Configuration-Fonts-Colors-and-Viewers) — Units and colors, Custom fonts, Color Palette, HTML Viewer, PDF generation (config), Folio viewer (config), Debug
- [Programmatic usage: workers, HTML, PDF, Folio, EPUB and bundles](Programmatic-Usage) — Programmatic Usage, Running layout in a Web Worker, Integrating the HTML viewer, Generating PDFs, A 3D book (postext-folio), EPUB books (postext-epub), Bundles (.postext files)

**Every layout decision in Postext is driven by a single configuration object.**

`PostextConfig` controls page dimensions, column layout, body text typography, heading styles, the document language (`locale`), and more. Every property is optional — Postext ships with sensible defaults inspired by traditional book typography. You only need to specify what you want to change.

```ts
import { buildDocument } from 'postext';

const document = buildDocument(content, {
  page: { sizePreset: '21x28', dpi: 300 },
  layout: { layoutType: 'double', gutterWidth: { value: 0.5, unit: 'cm' } },
  bodyText: { fontFamily: 'EB Garamond', fontSize: { value: 9, unit: 'pt' } }, // 9 pt overrides the 8 pt default
  headings: { fontFamily: 'Open Sans' },
});
```

For an overview of how the engine processes this configuration, see the [Architecture](Architecture) page.

## Index

This reference is long. These are the main blocks:

- [Page](Configuration-Page-and-Layout#page) — size, margins, baseline grid, cut lines, [binding](Configuration-Page-and-Layout#binding).
- [Layout](Configuration-Page-and-Layout#layout) — column count, gutters, rules, [vertical writing](Configuration-Page-and-Layout#vertical-writing).
- [Headers & footers](Configuration-Page-and-Layout#headers--footers) — per-page text and rule elements with placeholders, parity, and alignment.
- [Body text](Configuration-Text#body-text) — typography, hyphenation, orphans and widows.
- [Document language](Configuration-Text#document-language) — the top-level `locale`: hyphenation fallback, built-in resource types and the continuation strings of tables and split callouts, the language tagged into an accessible PDF; the [digits](Configuration-Text#document-digits) (`numerals`) and the [text direction](Configuration-Text#text-direction) (`direction`) it implies; and the [languages and scripts](Configuration-Text#languages-and-scripts) Postext sets. The guide to right-to-left books is [Arabic layout](Arabic-Layout).
- [East Asian typography](Configuration-East-Asian-Typography#east-asian-typography) — `cjk`: the regional conventions and line breaking of Chinese, Japanese and Korean text, how their justified lines are spread, punctuation widths and hanging, the space between Han and Latin, the character grid, upright numbers in vertical text, and the marks, ruby, warichu notes and kanbun marks. The guides to all of it are [Chinese layout](Chinese-Layout) and [Japanese layout](Japanese-Layout).
- [Headings](Configuration-Text#headings) — shared defaults and H1–H6 overrides.
- [Unordered lists](Configuration-Text#unordered-lists) and [Ordered lists](Configuration-Text#ordered-lists) — bullets, numbering, nesting.
- [Math](Configuration-Text#math) — LaTeX rendering, scale, colour, margins.
- [Resource types](Configuration-Resources#resource-types) — typed numbering for figures, tables, and custom kinds.
- [Table style](Configuration-Resources#table-style) (with [named table styles](Configuration-Resources#named-table-styles)) and [Caption style](Configuration-Resources#caption-style) — typography and decoration for table resources and their captions.
- [Diagram style](Configuration-Resources#diagram-style) — single-ink recolouring of embedded SVG diagrams for spot-colour printing.
- [Paragraph styles](Configuration-Styles#paragraph-styles) — named styles for `:::paragraphs` containers: bibliographies, glossaries, notes.
- [Callout styles](Configuration-Styles#callout-styles) — boxed notes, tips and objectives for `:::callout` containers.
- [Parts](Configuration-Styles#parts) — part-divider pages for `:::part` containers: parity, body area, opener design, body typography.
- [Heading styles](Configuration-Styles#heading-styles) — named styles for `{style="…"}` headings: unnumbered chapters, front matter with its own running heads, geometry and palette.
- [Table of contents](Configuration-Notes-and-References#table-of-contents) — what `:::toc` prints: entry typography, leaders, page numbers, author lines, part rows.
- [Back-of-book index](Configuration-Notes-and-References#back-of-book-index) — what `:::index` prints: entry typography, indents, page-number separators and ranges, letter groups, sorting language.
- [Units and colors](Configuration-Fonts-Colors-and-Viewers#units-and-colors) + [Color palette](Configuration-Fonts-Colors-and-Viewers#color-palette) — `Dimension`, `ColorValue`, named colors.
- [Custom fonts](Configuration-Fonts-Colors-and-Viewers#custom-fonts) — declare user-uploaded font families alongside Google Fonts.
- [HTML viewer](Configuration-Fonts-Colors-and-Viewers#html-viewer) — target column width and line-breaking for the HTML backend.
- [PDF generation (config)](Configuration-Fonts-Colors-and-Viewers#pdf-generation-config) — outlines, accessible (tagged) output, forced colour space for the PDF backend.
- [Folio viewer (config)](Configuration-Fonts-Colors-and-Viewers#folio-viewer-config) — paper stock, binding, surface and light of the 3D book viewer.
- [Debug](Configuration-Fonts-Colors-and-Viewers#debug) — visual overlays and authoring warnings for the editor.
- [Programmatic use](Programmatic-Usage#programmatic-usage) — `buildDocument`, the warnings it reports, resolvers, caches.
- [Running layout in a Web Worker](Programmatic-Usage#running-layout-in-a-web-worker) — off-main-thread builds with cancellation.
- [Integrating the HTML viewer](Programmatic-Usage#integrating-the-html-viewer) and [Generating PDFs](Programmatic-Usage#generating-pdfs) — end-to-end recipes.
- [EPUB books](Programmatic-Usage#epub-books-postext-epub) — fixed-layout and reflowable EPUB 3 files from the same layout, and checking them with EPUBCheck.

---

[Configuration: page, layout, headers and footers](Configuration-Page-and-Layout) →
