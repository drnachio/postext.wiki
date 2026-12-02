# Postext Configuration

> What a Postext configuration is, and where each group of settings is explained in the twenty pages of the reference

*Generated from [`docs/configuration-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-en.mdx) (updated 2026-11-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page opens the reference for every setting that controls how your pages look. One group of settings holds all the choices: page size, number of columns, fonts, text size, headings, boxes, colours and more. You only write the settings you want to change, because each one starts with a sensible value. The reference is split into twenty pages. The list on this page links every section, so jump to the part you need.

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

The reference is split into twenty pages. Each group below is one page, followed by the sections it holds.

**[Page and layout](Configuration-Page-and-Layout)**

- [Page](Configuration-Page-and-Layout#page) — size, margins, baseline grid, cut lines, [numbering](Configuration-Page-and-Layout#numbering), [binding](Configuration-Page-and-Layout#binding).
- [Layout](Configuration-Page-and-Layout#layout) — column count, gutters, rules, [vertical writing](Configuration-Page-and-Layout#vertical-writing).
- [Die-cuts](Special-Inks-and-Die-Cuts#die-cuts) — `dieCuts`: holes cut through one or more leaves, rounded corners and shaped books, with text kept clear of each hole. The guide is [Special inks and die-cuts](Special-Inks-and-Die-Cuts), which also covers the finishes of spot inks (`finish`) and the die line (`print.dieLine`).
- [Print covers](Print-Covers) — `production`: the versions a book is printed in, each with its binding, ISBN and spine, and the printer's binding and paper profiles; `cover`: the design of the cover sheet, its text boxes and its finishes.

**[Headers and footers](Configuration-Headers-and-Footers)**

- [Headers & footers](Configuration-Headers-and-Footers#headers--footers) — the text, rule, box and image elements of every page, with placeholders, parity, page roles and placement.

**[Body text](Configuration-Text)**

- [Body text](Configuration-Text#body-text) — typography, justification and line breaking, [blockquotes](Configuration-Text#blockquotes), [verse](Configuration-Text#verse), [tab stops](Configuration-Text#tab-stops) and [drop caps](Configuration-Text#drop-caps).

**[Hyphenation and language](Configuration-Hyphenation-and-Language)**

- [Hyphenation](Configuration-Hyphenation-and-Language#hyphenation) — hyphenation patterns, words kept whole, ragged text.
- [Document language](Configuration-Hyphenation-and-Language#document-language) — the top-level `locale`, which sets the hyphenation fallback, the built-in resource types, the continuation strings of tables and split callouts, and the language tagged in an accessible PDF; the [digits](Configuration-Hyphenation-and-Language#document-digits) (`numerals`) and the [text direction](Configuration-Hyphenation-and-Language#text-direction) (`direction`) it implies; and the [languages and scripts](Configuration-Hyphenation-and-Language#languages-and-scripts) Postext sets. The guide to right-to-left books is [Arabic layout](Arabic-Layout), and the one to Russian and the other Cyrillic languages [Cyrillic layout](Cyrillic-Layout).
- [Languages and scripts](Configuration-Hyphenation-and-Language#languages-and-scripts) — the writing systems Postext sets, and the pages that explain each.
- [Arabic text](Configuration-Hyphenation-and-Language#arabic-text) — shaping, kashida, vowel marks and digits of Arabic text.

**[Headings](Configuration-Headings)**

- [Headings](Configuration-Headings#headings) — shared defaults and H1–H6 overrides.

**[Widows, orphans and balancing](Configuration-Widows-Orphans-and-Balancing)**

- [Orphans, widows, runts, and keep-together rules](Configuration-Widows-Orphans-and-Balancing#orphans-widows-runts-and-keep-together-rules) — `bodyText` keys that keep lines and blocks together across a column break.
- [Column balancing](Configuration-Widows-Orphans-and-Balancing#column-balancing) — the levers that make every column end level, in editorial order.

**[Lists and maths](Configuration-Lists-and-Maths)**

- [Unordered lists](Configuration-Lists-and-Maths#unordered-lists) and [Ordered lists](Configuration-Lists-and-Maths#ordered-lists) — bullets, numbering, nesting.
- [Math](Configuration-Lists-and-Maths#math) — LaTeX rendering, scale, colour, margins.

**[Notes and references](Configuration-Notes-and-References)**

- [Footnotes](Configuration-Notes-and-References#footnotes) — `footnotes`: where the notes cited with `[^id]` go, how they are numbered and how they look.
- [Line numbers](Configuration-Notes-and-References#line-numbers) — `lineNumbers`: a number in the margin on every fifth line of verse, or of the text: what is counted, where the count starts again, and which side the numbers go on.
- [Cross-references](Configuration-Notes-and-References#cross-references) — `crossRefs`: the words printed around the number or the page of a `:ref`, and its default style.
- [Citations](Configuration-Notes-and-References#citations) — `citations`: the citation style, and the look of citations and of the bibliography.
- [Links in print](Configuration-Notes-and-References#links-in-print) — `links`: what a printed page shows of a link's address: nothing, the address in parentheses, or a note with the address and a QR code; and the colour and underline of links in the outputs you choose.
- [Table of contents](Configuration-Notes-and-References#table-of-contents) — what `:::toc` prints: entry typography, leaders, page numbers, author lines, part rows.
- [Back-of-book index](Configuration-Notes-and-References#back-of-book-index) — what `:::index` prints: entry typography, indents, page-number separators and ranges, letter groups, sorting language.

**[East Asian typography](Configuration-East-Asian-Typography)**

- [East Asian typography](Configuration-East-Asian-Typography#east-asian-typography) — `cjk`: the regional conventions and line breaking of Chinese, Japanese and Korean text, how their justified lines are spread, punctuation widths and hanging, the space between Han and Latin, the character grid, upright numbers in vertical text, and the marks, ruby, warichu notes and kanbun marks. The guides to all of it are [Chinese layout](Chinese-Layout) and [Japanese layout](Japanese-Layout).

**[Resources and tables](Configuration-Resources)**

- [Resource types](Configuration-Resources#resource-types) — typed numbering for figures, tables, and custom kinds.
- [Table style](Configuration-Resources#table-style) (with [named table styles](Configuration-Resources#named-table-styles)) and [Caption style](Configuration-Resources#caption-style) — typography and decoration for table resources and their captions.
- [Diagram style](Configuration-Resources#diagram-style) — recolouring embedded SVG diagrams in a single ink for spot-colour printing.
- [Score style](Configuration-Resources#score-style) — `scoreStyle` and `scoreStyles`: staff size, music font, spacing and bar numbers of every music score.
- [Video style](Configuration-Resources#video-style) — `videoStyle`: the play mark and the QR code printed over a video's poster, and what its players offer in the HTML viewer and in EPUB.

**[Styles and parts](Configuration-Styles)**

- [Paragraph styles](Configuration-Styles#paragraph-styles) — named styles for `:::paragraphs` containers: bibliographies, glossaries, notes.
- [Chip styles](Configuration-Styles#chip-styles) — `chipStyles`: named styles for the inline `:chip[…]`: the box of a word bank, a keyboard key, a tag.
- [Character styles](Configuration-Styles#character-styles) — `characterStyles`: named looks for a run of words written `:span[…]{style="id"}`: a face, a size, a colour, tracking, capitals, and a highlight style to go with them.
- [Highlight styles](Configuration-Styles#highlight-styles) — `markStyles`: named styles for the inline `:mark[…]`: the band behind a highlighted phrase that breaks across lines, and a line under or through it.
- [Code listings](Configuration-Styles#code-listings) — `codeStyle`: the face, box, tab width, long lines, line numbers and token colours of ```` ``` ```` listings, the syntax colouring and its highlighter hook, and inline code in a code face.
- [Parts](Configuration-Styles#parts) — part-divider pages for `:::part` containers: parity, body area, opener design, body typography.
- [Heading styles](Configuration-Styles#heading-styles) — named styles for `{style="…"}` headings: unnumbered chapters, front matter with its own running heads, geometry and palette.
- [Chapter styles](Configuration-Styles#chapter-styles) — `chapterStyles`: a whole design (page, typography, colours, running heads) that a chapter takes by naming it in its front matter (`chapterStyle:`), or that a part gives all its chapters (`:::part{style="…"}`).

**[Callout boxes](Configuration-Callout-Boxes)**

- [Callout styles](Configuration-Callout-Boxes#callout-styles) — boxed notes, tips and objectives for `:::callout` containers.

**[Exercise settings](Configuration-Exercises)**

- [Exercise styles](Configuration-Exercises#exercise-styles) — `exerciseStyles`: the number badge, instruction type, option labels, blanks, writing areas, grids, long division and answers' colour of `:::exercise` blocks. [Book settings](Configuration-Exercises#book-settings) — `exercises`: the teacher's edition, where solutions print, the shuffle seed and the screen editions. The guide is [Exercises](Exercises).

**[Comics settings](Configuration-Comics)**

- [Comics](Configuration-Comics#comics) — `comics`: the frame and gutters of comic pages, panel styles, lettering, balloon styles and the cast. The guide is [Comics](Comics).

**[Composed pages settings](Configuration-Composed-Pages)**

- [Page templates](Configuration-Composed-Pages#page-templates) — `pageTemplates`: the frames, groups and decoration of a composed page, inheritance between templates and recto/verso variants. [Label styles](Configuration-Composed-Pages#label-styles) — `labelStyles`: the look of the labels set at a picture's anchors. [Frame looks](Configuration-Composed-Pages#frame-looks) — `frameLooks`: named colours a piece of a composed page wears with `look="…"`. Every problem a template can have is listed in [Page template warnings](Configuration-Composed-Pages#page-template-warnings).

**[Fonts, colours and output](Configuration-Fonts-Colors-and-Viewers)**

- [Units and colors](Configuration-Fonts-Colors-and-Viewers#units-and-colors) + [Color palette](Configuration-Fonts-Colors-and-Viewers#color-palette) — `Dimension`, `ColorValue`, named colors.
- [Custom fonts](Configuration-Fonts-Colors-and-Viewers#custom-fonts) — declare user-uploaded font families alongside Google Fonts.
- [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles) — `figureStyle`: old-style, lining, tabular or proportional figures per text style, from the font's OpenType features.
- [HTML viewer](Configuration-Fonts-Colors-and-Viewers#html-viewer) — target column width and line-breaking for the HTML backend.
- [Canvas viewer](Configuration-Fonts-Colors-and-Viewers#canvas-viewer) — `canvasViewer`: the space between the two pages of a pair and between one row and the next in the Sandbox's Canvas.
- [PDF generation (config)](Configuration-Fonts-Colors-and-Viewers#pdf-generation-config) — outlines, accessible (tagged) output, forced colour space for the PDF backend.
- [Print production (config)](Configuration-Fonts-Colors-and-Viewers#print-production-config) — `print`: PDF/X-1a and PDF/X-4, the ICC output profiles, black (K-only greys, overprint, rich black), colours authored in CMYK, the preflight and the print preview.
- [Contrast check (config)](Configuration-Fonts-Colors-and-Viewers#contrast-check-config) — `contrast`: text against its ground at WCAG AA or AAA, on screen and on the paper of the output profile, and reversed text too fine for the press.
- [Content check (config)](Configuration-Fonts-Colors-and-Viewers#content-check-config) — `checks.contentInConfig`: flags texts in the design that hold the book's own text instead of placeholders, with an allow list for the title and the publisher.
- [Folio viewer (config)](Configuration-Fonts-Colors-and-Viewers#folio-viewer-config) — paper stock, binding, surface and light of the 3D book viewer.
- [Debug](Configuration-Fonts-Colors-and-Viewers#debug) — visual overlays and authoring warnings for the editor.

**[Programmatic usage](Programmatic-Usage)**

- [Programmatic use](Programmatic-Usage#programmatic-usage) — `buildDocument`, the warnings it reports, resolvers, caches.
- [Running layout in a Web Worker](Programmatic-Usage#running-layout-in-a-web-worker) — off-main-thread builds with cancellation.

**[PDF files](Programmatic-Usage-PDF)**

- [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs) — `postext-pdf`: font providers, CJK fonts, workers and print-ready files.

**[HTML, Folio, EPUB and SCORM](Programmatic-Usage-HTML-Folio-and-EPUB)**

- [Integrating the HTML viewer](Programmatic-Usage-HTML-Folio-and-EPUB#integrating-the-html-viewer) and [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs) — end-to-end recipes.
- [A 3D book (`postext-folio`)](Programmatic-Usage-HTML-Folio-and-EPUB#a-3d-book-postext-folio) — the laid-out document as a printed book lying open on a desk, with leaves the reader turns.
- [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub) — fixed-layout and reflowable EPUB 3 files from the same layout, and checking them with EPUBCheck.
- [SCORM packages](Programmatic-Usage-HTML-Folio-and-EPUB#scorm-packages-postext-scorm) — chapters and sections as SCOs for a learning management system, with exercises that report their scores.

**[.postext bundles](Programmatic-Usage-Bundles)**

- [Bundles (`.postext` files)](Programmatic-Usage-Bundles#bundles-postext-files) — a whole book in one file: creating, opening and building `.postext` archives from code.

---

[Configuration: page, numbering and layout](Configuration-Page-and-Layout) →
