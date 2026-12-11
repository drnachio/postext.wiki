# Postext Configuration

> How PostextConfig controls every aspect of your book, with a complete map to all twenty pages of the configuration reference

*Generated from [`docs/configuration-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-en.mdx) (updated 2026-12-11). Read it on [postext.dev](https://postext.dev/en/docs/configuration), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page opens the configuration reference for every setting that controls how your book looks and behaves. A single configuration object covers page size, columns, typography, headings, boxes, colours, and output options. Every setting starts with a sensible default, so you only write the ones you want to override. Use the twenty-page index below to jump straight to the section you need.

**One configuration object drives every typographic and layout decision in Postext.**

`PostextConfig` brings together trim size, column geometry, body typography, heading hierarchy, document language (`locale`), colour palettes, and export settings in a single declarative structure. Every property is optional—Postext ships with defaults rooted in traditional book typography, so you only specify what your publication needs to change.

```ts
import { buildDocument } from 'postext';

const document = buildDocument(content, {
  page: { sizePreset: '21x28', dpi: 300 },
  layout: { layoutType: 'double', gutterWidth: { value: 0.5, unit: 'cm' } },
  bodyText: { fontFamily: 'EB Garamond', fontSize: { value: 9, unit: 'pt' } }, // 9 pt overrides the 8 pt default
  headings: { fontFamily: 'Open Sans' },
});
```

To see how the engine turns this configuration into laid-out pages, read [Architecture](Architecture).

> **Figure: A single configuration produces all five Postext outputs**
> One PostextConfig computes document geometry (VDT) and feeds Canvas, HTML, print PDF, EPUB 3, and the Folio 3D viewer.
>
> *Configure the book once and Postext renders it identically on screen and in print.*

## Index

The configuration reference spans twenty focused pages. Each heading below opens one reference page, followed by the settings covered inside it.

**[Page and layout](Configuration-Page-and-Layout)**

- [Page](Configuration-Page-and-Layout#page) — trim size, margins, baseline grid, crop and cut lines, [numbering](Configuration-Page-and-Layout#numbering), and [binding](Configuration-Page-and-Layout#binding).
- [Layout](Configuration-Page-and-Layout#layout) — column count, gutters, column rules, and [vertical writing](Configuration-Page-and-Layout#vertical-writing).
- [Die-cuts](Special-Inks-and-Die-Cuts#die-cuts) — `dieCuts` for cutouts through one or more leaves, rounded corners, and shaped books, keeping text clear of every opening. See [Special inks and die-cuts](Special-Inks-and-Die-Cuts) for spot-ink finishes (`finish`) and die lines (`print.dieLine`).
- [Print covers](Print-Covers) — `production` for print editions (binding, ISBN, spine width, and printer binding and paper profiles) and `cover` for wraparound cover geometry, text boxes, and finishes.

**[Headers and footers](Configuration-Headers-and-Footers)**

- [Headers & footers](Configuration-Headers-and-Footers#headers--footers) — text, rules, boxes, and images placed on every page, controlled by placeholders, recto/verso parity, page roles, and placement.

**[Body text](Configuration-Text)**

- [Body text](Configuration-Text#body-text) — typography, justification and line breaking, [blockquotes](Configuration-Text#blockquotes), [verse](Configuration-Text#verse), [section breaks](Configuration-Text#section-breaks), [tab stops](Configuration-Text#tab-stops), and [drop caps](Configuration-Text#drop-caps).
- [Markdown reading](Configuration-Text#markdown-reading) — `markdown`: whether GitHub Flavored Markdown (pipe tables, images on their own line, thematic breaks, reference links, and autolinks) is read, and the reading kept by books made before postext 1.119.

**[Hyphenation and language](Configuration-Hyphenation-and-Language)**

- [Hyphenation](Configuration-Hyphenation-and-Language#hyphenation) — hyphenation dictionaries, protected words kept whole, and ragged-edge settings.
- [Document language](Configuration-Hyphenation-and-Language#document-language) — top-level `locale` driving fallback hyphenation, built-in resource labels, continuation strings for split tables and callouts, accessible PDF language tags, implied [digits](Configuration-Hyphenation-and-Language#document-digits) (`numerals`), and [text direction](Configuration-Hyphenation-and-Language#text-direction) (`direction`), plus the [languages and scripts](Configuration-Hyphenation-and-Language#languages-and-scripts) Postext supports. For script-specific guides, see [Arabic layout](Arabic-Layout) and [Cyrillic layout](Cyrillic-Layout).
- [Languages and scripts](Configuration-Hyphenation-and-Language#languages-and-scripts) — every writing system Postext sets, with links to dedicated guides for each.
- [Arabic text](Configuration-Hyphenation-and-Language#arabic-text) — contextual shaping, kashida justification, vowel marks, and numeral options for Arabic text.

**[Headings](Configuration-Headings)**

- [Headings](Configuration-Headings#headings) — shared heading defaults and level-by-level overrides for H1–H6.

**[Widows, orphans and balancing](Configuration-Widows-Orphans-and-Balancing)**

- [Orphans, widows, runts, and keep-together rules](Configuration-Widows-Orphans-and-Balancing#orphans-widows-runts-and-keep-together-rules) — `bodyText` rules that keep lines and related blocks together across column and page breaks.
- [Column balancing](Configuration-Widows-Orphans-and-Balancing#column-balancing) — editorial levers that bring column bottoms level, applied in priority order.

**[Lists and maths](Configuration-Lists-and-Maths)**

- [Unordered lists](Configuration-Lists-and-Maths#unordered-lists) and [Ordered lists](Configuration-Lists-and-Maths#ordered-lists) — bullet styles, numbering schemes, and nesting.
- [Math](Configuration-Lists-and-Maths#math) — LaTeX rendering, scale, colour, and vertical margins.

**[Notes and references](Configuration-Notes-and-References)**

- [Footnotes](Configuration-Notes-and-References#footnotes) — `footnotes`: placement, numbering, and styling for notes cited with `[^id]`.
- [Line numbers](Configuration-Notes-and-References#line-numbers) — `lineNumbers`: marginal line numbering (such as every fifth line of verse or prose), including counting scope, reset rules, and placement side.
- [Cross-references](Configuration-Notes-and-References#cross-references) — `crossRefs`: phrasing templates around numbers and page references in `:ref`, plus default styling.
- [Citations](Configuration-Notes-and-References#citations) — `citations`: citation format and typography for in-text citations and bibliographies.
- [Links in print](Configuration-Notes-and-References#links-in-print) — `links`: how URLs appear in print (hidden, inline in parentheses, or as a note with the address and a QR code), plus link colour and underlines per output.
- [Table of contents](Configuration-Notes-and-References#table-of-contents) — typography, dot leaders, page numbers, author lines, and part rows generated by `:::toc`.
- [Back-of-book index](Configuration-Notes-and-References#back-of-book-index) — entry typography, indents, page-number separators and ranges, letter groups, and sorting locale for `:::index`.

**[East Asian typography](Configuration-East-Asian-Typography)**

- [East Asian typography](Configuration-East-Asian-Typography#east-asian-typography) — `cjk`: regional conventions and line breaking for Chinese, Japanese, and Korean; justification spacing, punctuation widths and hanging, Han–Latin spacing, character grids, upright numbers in vertical text, emphasis marks, ruby, warichu notes, and kanbun marks. See [Chinese layout](Chinese-Layout) and [Japanese layout](Japanese-Layout) for full guides.

**[Resources and tables](Configuration-Resources)**

- [Resource types](Configuration-Resources#resource-types) — independent numbering sequences for figures, tables, and custom resource kinds.
- [Table style](Configuration-Resources#table-style) (with [named table styles](Configuration-Resources#named-table-styles)) and [Caption style](Configuration-Resources#caption-style) — typography, borders, and captions for tabular resources.
- [Diagram style](Configuration-Resources#diagram-style) — recolouring embedded SVG diagrams into a single ink for spot-colour printing.
- [Score style](Configuration-Resources#score-style) — `scoreStyle` and `scoreStyles`: staff size, music font, spacing, and bar numbers for music scores.
- [Video style](Configuration-Resources#video-style) — `videoStyle`: play badges and QR codes printed over video posters, plus player controls in the HTML viewer and EPUB.

**[Styles and parts](Configuration-Styles)**

- [Paragraph styles](Configuration-Styles#paragraph-styles) — named styles for `:::paragraphs` containers such as bibliographies, glossaries, and notes.
- [Chip styles](Configuration-Styles#chip-styles) — `chipStyles`: named styles for inline `:chip[…]` elements like word-bank pills, keyboard keys, and tags.
- [Character styles](Configuration-Styles#character-styles) — `characterStyles`: reusable inline formatting for `:span[…]{style="id"}` runs—typeface, size, colour, tracking, capitals, and optional paired highlight styles.
- [Highlight styles](Configuration-Styles#highlight-styles) — `markStyles`: named styles for inline `:mark[…]` highlights that break cleanly across lines, with underline and strikethrough options.
- [Code listings](Configuration-Styles#code-listings) — `codeStyle`: monospace typeface, box styling, tab width, long-line wrapping, line numbers, token colours, syntax-highlighting hooks, and inline code formatting for ```` ``` ```` blocks.
- [Parts](Configuration-Styles#parts) — part-divider pages for `:::part` containers: parity, body area, opener design, and body typography.
- [Heading styles](Configuration-Styles#heading-styles) — named styles for `{style="…"}` headings, such as unnumbered chapters or front matter with dedicated running heads, geometry, and colour palettes.
- [Chapter styles](Configuration-Styles#chapter-styles) — `chapterStyles`: complete design presets (page geometry, typography, colours, and running heads) applied per chapter in front matter (`chapterStyle:`) or across an entire part (`:::part{style="…"}`).

**[Callout boxes](Configuration-Callout-Boxes)**

- [Callout styles](Configuration-Callout-Boxes#callout-styles) — boxed notes, tips, and learning objectives for `:::callout` containers.

**[Exercise settings](Configuration-Exercises)**

- [Exercise styles](Configuration-Exercises#exercise-styles) — `exerciseStyles`: number badges, prompt typography, option labels, blanks, writing areas, grids, long division, and answer colours for `:::exercise` blocks. [Book settings](Configuration-Exercises#book-settings) — `exercises`: teacher's edition mode, solution placement, shuffle seed, and screen editions. See the [Exercises](Exercises) guide.

**[Comics settings](Configuration-Comics)**

- [Comics](Configuration-Comics#comics) — `comics`: page frames, panel gutters, panel styles, lettering, speech-balloon styles, and cast definitions. See the [Comics](Comics) guide.

**[Composed pages settings](Configuration-Composed-Pages)**

- [Page templates](Configuration-Composed-Pages#page-templates) — `pageTemplates`: frames, groups, page decoration, template inheritance, and recto/verso variants. [Label styles](Configuration-Composed-Pages#label-styles) — `labelStyles`: appearance of labels anchored to artwork. [Frame looks](Configuration-Composed-Pages#frame-looks) — `frameLooks`: reusable colour schemes applied to composed-page elements with `look="…"`. Template diagnostics are listed in [Page template warnings](Configuration-Composed-Pages#page-template-warnings).

**[Fonts, colours and output](Configuration-Fonts-Colors-and-Viewers)**

- [Units and colors](Configuration-Fonts-Colors-and-Viewers#units-and-colors) + [Color palette](Configuration-Fonts-Colors-and-Viewers#color-palette) — `Dimension`, `ColorValue`, and reusable named colours.
- [Custom fonts](Configuration-Fonts-Colors-and-Viewers#custom-fonts) — registering uploaded font families alongside Google Fonts.
- [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles) — `figureStyle`: old-style, lining, tabular, or proportional numerals configured per text style via OpenType features.
- [HTML viewer](Configuration-Fonts-Colors-and-Viewers#html-viewer) — target column width and line-breaking behaviour for the HTML backend.
- [Canvas viewer](Configuration-Fonts-Colors-and-Viewers#canvas-viewer) — `canvasViewer`: spacing between paired spread pages and between rows in the Sandbox Canvas.
- [PDF generation (config)](Configuration-Fonts-Colors-and-Viewers#pdf-generation-config) — document outlines, accessible tagged output, and colour-space overrides for the PDF backend.
- [Print production (config)](Configuration-Fonts-Colors-and-Viewers#print-production-config) — `print`: PDF/X-1a and PDF/X-4 standards, ICC output profiles, black handling (K-only greys, overprint, rich black), CMYK-authored colours, preflight checks, and print preview.
- [Contrast check (config)](Configuration-Fonts-Colors-and-Viewers#contrast-check-config) — `contrast`: WCAG AA or AAA contrast checks on screen and against the output profile's paper stock, plus detection of reversed text too fine for press.
- [Content check (config)](Configuration-Fonts-Colors-and-Viewers#content-check-config) — `checks.contentInConfig`: flags book prose stored inside design settings instead of placeholders, with an allowlist for the title and publisher.
- [Folio viewer (config)](Configuration-Fonts-Colors-and-Viewers#folio-viewer-config) — paper stock, binding, desk surface, and lighting for the 3D book viewer.
- [Debug](Configuration-Fonts-Colors-and-Viewers#debug) — visual layout overlays and authoring warnings for editors.

**[Programmatic usage](Programmatic-Usage)**

- [Programmatic use](Programmatic-Usage#programmatic-usage) — `buildDocument`, reported diagnostics, resource resolvers, and caches.
- [Running layout in a Web Worker](Programmatic-Usage#running-layout-in-a-web-worker) — off-main-thread layout builds with cancellation.

**[PDF files](Programmatic-Usage-PDF)**

- [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs) — `postext-pdf`: font providers, CJK fonts, workers, and print-ready PDF output.

**[HTML, Folio, EPUB and SCORM](Programmatic-Usage-HTML-Folio-and-EPUB)**

- [Integrating the HTML viewer](Programmatic-Usage-HTML-Folio-and-EPUB#integrating-the-html-viewer) and [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs) — end-to-end integration recipes.
- [A 3D book (`postext-folio`)](Programmatic-Usage-HTML-Folio-and-EPUB#a-3d-book-postext-folio) — presenting the laid-out publication as an open printed book on a desk with interactive page turns.
- [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub) — exporting fixed-layout and reflowable EPUB 3 files from one layout and validating them with EPUBCheck.
- [SCORM packages](Programmatic-Usage-HTML-Folio-and-EPUB#scorm-packages-postext-scorm) — packaging chapters and sections as SCOs for a learning management system, with exercises that report scores.

**[.postext bundles](Programmatic-Usage-Bundles)**

- [Bundles (`.postext` files)](Programmatic-Usage-Bundles#bundles-postext-files) — packaging a whole book in a single file: creating, opening, and building `.postext` archives from code.

---

[Configuration: page, numbering and layout](Configuration-Page-and-Layout) →
