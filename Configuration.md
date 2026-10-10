# Postext Configuration

> Complete reference for all Postext layout configuration options

*Generated from [`docs/configuration-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-en.mdx) (updated 2026-10-07). Read it on [postext.dev](https://postext.dev/en/docs/configuration), where it is also available in Spanish, Catalan, Chinese, Arabic and Japanese. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page lists every setting that controls how your pages look. One group of settings holds all the choices: page size, number of columns, fonts, text size, headings, boxes, colours and more. You only write the settings you want to change, because each one starts with a sensible value. The page is a reference, so jump to the part you need. The last sections show programmers how to make web pages, PDF files and EPUB e-books from code.

## Pages of this reference

- [Page, layout, headers and footers](Configuration-Page-and-Layout) — Page, Layout, Headers & footers
- [Body text, headings, lists and maths](Configuration-Text) — Body text, Headings, Unordered Lists, Ordered Lists, Math
- [Notes, line numbers, references, contents and index](Configuration-Notes-and-References) — Footnotes, Line numbers, Cross-references, Citations, Table of contents, Back-of-book index
- [East Asian typography](Configuration-East-Asian-Typography) — East Asian typography
- [Resources, tables, captions, diagrams and videos](Configuration-Resources) — Resource types, Table style, Caption style, Diagram style, Video style
- [Paragraph, chip, code, callout and heading styles, parts](Configuration-Styles) — Paragraph styles, Chip styles, Code listings, Callout styles, Parts, Heading styles
- [Comics](Configuration-Comics) — Comics
- [Units, fonts, colours, viewers and debugging](Configuration-Fonts-Colors-and-Viewers) — Units and colors, Custom fonts, Color Palette, HTML Viewer, PDF generation (config), Print production (config), Folio viewer (config), Debug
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

For an overview of how the engine processes this configuration, see the [Architecture](https://postext.dev/en/docs/architecture.md) page.

## Index

This reference is long. These are the main blocks:

- [Page](https://postext.dev/en/docs/configuration.md#page) — size, margins, baseline grid, cut lines, [binding](https://postext.dev/en/docs/configuration.md#binding).
- [Layout](https://postext.dev/en/docs/configuration.md#layout) — column count, gutters, rules, [vertical writing](https://postext.dev/en/docs/configuration.md#vertical-writing).
- [Headers & footers](https://postext.dev/en/docs/configuration.md#headers--footers) — per-page text and rule elements with placeholders, parity, and alignment.
- [Body text](https://postext.dev/en/docs/configuration.md#body-text) — typography, hyphenation, tab stops, orphans and widows.
- [Document language](https://postext.dev/en/docs/configuration.md#document-language) — the top-level `locale`: hyphenation fallback, built-in resource types and the continuation strings of tables and split callouts, the language tagged into an accessible PDF; the [digits](https://postext.dev/en/docs/configuration.md#document-digits) (`numerals`) and the [text direction](https://postext.dev/en/docs/configuration.md#text-direction) (`direction`) it implies; and the [languages and scripts](https://postext.dev/en/docs/configuration.md#languages-and-scripts) Postext sets. The guide to right-to-left books is [Arabic layout](https://postext.dev/en/docs/arabic-layout.md).
- [East Asian typography](https://postext.dev/en/docs/configuration.md#east-asian-typography) — `cjk`: the regional conventions and line breaking of Chinese, Japanese and Korean text, how their justified lines are spread, punctuation widths and hanging, the space between Han and Latin, the character grid, upright numbers in vertical text, and the marks, ruby, warichu notes and kanbun marks. The guides to all of it are [Chinese layout](https://postext.dev/en/docs/chinese-layout.md) and [Japanese layout](https://postext.dev/en/docs/japanese-layout.md).
- [Headings](https://postext.dev/en/docs/configuration.md#headings) — shared defaults and H1–H6 overrides.
- [Unordered lists](https://postext.dev/en/docs/configuration.md#unordered-lists) and [Ordered lists](https://postext.dev/en/docs/configuration.md#ordered-lists) — bullets, numbering, nesting.
- [Math](https://postext.dev/en/docs/configuration.md#math) — LaTeX rendering, scale, colour, margins.
- [Line numbers](https://postext.dev/en/docs/configuration.md#line-numbers) — `lineNumbers`: the number of every fifth line of verse, or of the text, in the margin; what is counted, where the count starts again, which side the numbers stand on.
- [Resource types](https://postext.dev/en/docs/configuration.md#resource-types) — typed numbering for figures, tables, and custom kinds.
- [Table style](https://postext.dev/en/docs/configuration.md#table-style) (with [named table styles](https://postext.dev/en/docs/configuration.md#named-table-styles)) and [Caption style](https://postext.dev/en/docs/configuration.md#caption-style) — typography and decoration for table resources and their captions.
- [Diagram style](https://postext.dev/en/docs/configuration.md#diagram-style) — single-ink recolouring of embedded SVG diagrams for spot-colour printing.
- [Paragraph styles](https://postext.dev/en/docs/configuration.md#paragraph-styles) — named styles for `:::paragraphs` containers: bibliographies, glossaries, notes.
- [Callout styles](https://postext.dev/en/docs/configuration.md#callout-styles) — boxed notes, tips and objectives for `:::callout` containers.
- [Code listings](https://postext.dev/en/docs/configuration.md#code-listings) — `codeStyle`: the face, box, tab width, long lines, line numbers and token colours of ```` ``` ```` listings, the syntax colouring and its highlighter hook, and inline code in a code face.
- [Parts](https://postext.dev/en/docs/configuration.md#parts) — part-divider pages for `:::part` containers: parity, body area, opener design, body typography.
- [Heading styles](https://postext.dev/en/docs/configuration.md#heading-styles) — named styles for `{style="…"}` headings: unnumbered chapters, front matter with its own running heads, geometry and palette.
- [Table of contents](https://postext.dev/en/docs/configuration.md#table-of-contents) — what `:::toc` prints: entry typography, leaders, page numbers, author lines, part rows.
- [Back-of-book index](https://postext.dev/en/docs/configuration.md#back-of-book-index) — what `:::index` prints: entry typography, indents, page-number separators and ranges, letter groups, sorting language.
- [Comics](https://postext.dev/en/docs/configuration.md#comics) — `comics`: the frame and gutters of comic pages, panel styles, lettering, balloon styles and the cast. The guide is [Comics](https://postext.dev/en/docs/comics.md).
- [Units and colors](https://postext.dev/en/docs/configuration.md#units-and-colors) + [Color palette](https://postext.dev/en/docs/configuration.md#color-palette) — `Dimension`, `ColorValue`, named colors.
- [Custom fonts](https://postext.dev/en/docs/configuration.md#custom-fonts) — declare user-uploaded font families alongside Google Fonts.
- [HTML viewer](https://postext.dev/en/docs/configuration.md#html-viewer) — target column width and line-breaking for the HTML backend.
- [PDF generation (config)](https://postext.dev/en/docs/configuration.md#pdf-generation-config) — outlines, accessible (tagged) output, forced colour space for the PDF backend.
- [Print production (config)](https://postext.dev/en/docs/configuration.md#print-production-config) — `print`: PDF/X-1a and PDF/X-4, the ICC output profiles, black (K-only greys, overprint, rich black), colours authored in CMYK, the preflight and the print preview.
- [Folio viewer (config)](https://postext.dev/en/docs/configuration.md#folio-viewer-config) — paper stock, binding, surface and light of the 3D book viewer.
- [Debug](https://postext.dev/en/docs/configuration.md#debug) — visual overlays and authoring warnings for the editor.
- [Programmatic use](https://postext.dev/en/docs/configuration.md#programmatic-usage) — `buildDocument`, the warnings it reports, resolvers, caches.
- [Running layout in a Web Worker](https://postext.dev/en/docs/configuration.md#running-layout-in-a-web-worker) — off-main-thread builds with cancellation.
- [Integrating the HTML viewer](https://postext.dev/en/docs/configuration.md#integrating-the-html-viewer) and [Generating PDFs](https://postext.dev/en/docs/configuration.md#generating-pdfs) — end-to-end recipes.
- [EPUB books](https://postext.dev/en/docs/configuration.md#epub-books-postext-epub) — fixed-layout and reflowable EPUB 3 files from the same layout, and checking them with EPUBCheck.

---

[Configuration: page, layout, headers and footers](Configuration-Page-and-Layout) →
