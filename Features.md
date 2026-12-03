# Features

What Postext does today (`postext` 1.101), area by area, with a link to the page that explains each part. The packages named here are described in [[Packages]].

---

## Pages and columns

- Page size presets and custom sizes, mirrored margins, a page-wide baseline grid, crop marks and bleed. Each style decides whether it opens on the grid (`snapTopToGrid`), and a heading set off the grid can bring the text after it back (`regainGrid`). → [Page](Configuration-Page-and-Layout#page), [Baseline grid](Configuration-Page-and-Layout#baseline-grid), [Cut lines](Configuration-Page-and-Layout#cut-lines)
- Single, double and column-and-a-half layouts, with a column rule and a configurable gutter. In column-and-a-half, the side column can hold figures, tables and boxes (`sideColumnRole: 'floats'`), with side captions set level with their figure. → [Layout types](Configuration-Page-and-Layout#layout-types)
- `:::columns` changes the column count part-way down a page; `:::pagebreak` forces a break with parity control; `:::space` adds explicit vertical space; `:::paper` gives one leaf its own paper. → [Directives](Document-Format-Directives#directives)
- Figures in the foot stacks of neighbouring columns can line up across the page (`layout.alignFloatsAcrossColumns`), and a floated figure can wait until after the paragraph that cites it (`position: "paragraph"`). → [Layout](Configuration-Page-and-Layout#layout), [Placement](Document-Format-Resources#placement)
- Left- and right-bound books (`page.binding`), with the PDF asking viewers for right-to-left spreads. → [Binding](Configuration-Page-and-Layout#binding)
- Vertical writing (`layout.writingMode: 'vertical-rl'`) for Chinese and Japanese books. → [Vertical writing](Configuration-Page-and-Layout#vertical-writing)

## Composed pages

- Pages whose form is a template in the configuration (named frames, groups, decoration) and whose words come from the Markdown of a `::::page` fence, poured into the frames by slot name: textbooks, activity books, atlases, magazines. Frames grow, move, shrink their text and continue on other pages before warning. → [Composed pages](Composed-Pages), [Configuration](Configuration-Composed-Pages)
- Lines that join frames (straight, elbow, tree) and pointers into pictures, all following the text in every language; labels with leaders, keys and inline symbols on maps. → [Connectors](Configuration-Composed-Pages#connectors), [Figures with labels](Composed-Pages-Figures-with-Labels)
- Grids that lay one card per item, modules a series of books can share (stacked, in rows or in grids), named frame looks per item, cards grown out of their tabs, per-corner and per-side shapes, path elements, and furniture drawn only on the pages that ask for it. → [Grids](Configuration-Composed-Pages#grids-that-repeat-a-frame-set), [Modules](Configuration-Composed-Pages#modules)
- Checks for frames under other frames or past their box, with fixes the Sandbox applies in one click. → [Sandbox: composed pages](Sandbox-Composed-Pages)

## Running heads, folios and page numbering

- Header and footer designs made of text, rule, box and image elements, different on odd and even pages, with placeholders for the page number, chapter number and title, part title and document metadata. → [Headers & footers](Configuration-Headers-and-Footers#headers--footers)
- Page numbering in arabic, roman, letters, Chinese, Arabic-Indic and other styles, numbering resets with `:::numbering`, and PDF page labels that match the printed folios. → [Numbering](Configuration-Page-and-Layout#numbering)
- Parity-aware breaks before headings (`odd`, `even`, `always-odd`, …), with blank pages where needed. → [Break before](Configuration-Headings#break-before)

## Text and justification

- Knuth-Plass line breaking over the whole paragraph, with word-spacing bounds and loose-line debugging. → [[Hyphenation and Justification|Hyphenation-and-Justification]]
- TeX-pattern hyphenation in English, Spanish, French, German, Italian, Portuguese, Catalan (with the IEC rule for *l·l*) and Dutch; overlong words are divided by syllable, then by character. → [Hyphenation](Configuration-Hyphenation-and-Language#hyphenation)
- Composition rules, each `allow`, `warn` or `avoid` and off by default: hyphen ladders and a divided last word (`hyphenation.ladders`, `lastWord`), stacks of lines that end or start on the same word (`bodyText.stacks`), a numbered citation or an operator alone at a line's edge (`bodyText.citationBreaks`, `operatorBreaks`). `'avoid'` adds demerits in the line breaker, `'warn'` reports each case in the Checks panel. → [Hyphenation](Configuration-Hyphenation-and-Language#hyphenation), [Body text](Configuration-Text#body-text)
- `bodyText.justifyHardBreaks` justifies the line before a forced line break, as page-layout programs do, for books whose lines were decided elsewhere. → [Body text](Configuration-Text#body-text)
- Orphan, widow and runt control, and keep-together rules (a heading with its first lines, a colon with the list it introduces). → [Orphans, widows, runts, and keep-together rules](Configuration-Widows-Orphans-and-Balancing#orphans-widows-runts-and-keep-together-rules)
- Column balancing: columns on a page end level, closing pages of a chapter are evened out, and a chapter laid out alone gives the same pages as inside the whole book; `headings.balancing.fillShortColumns` fills a column the widow and orphan rules left a line short. → [Column balancing](Configuration-Widows-Orphans-and-Balancing#column-balancing)
- Inline formatting: bold, italic, small capitals, subscripts and superscripts, strikethrough (`~~text~~`), underline (`:underline[text]`, and `++text++` when `bodyText.plusUnderline` is on), links, inline colour swatches and inline chips (`:chip[…]{style=…}`). → [Inline formatting](Document-Format-Inline-Formatting#inline-formatting), [Strikethrough](Document-Format-Inline-Formatting#strikethrough), [Underline](Document-Format-Inline-Formatting#underline)
- Character styles: a named look for a run of words (`:span[…]{style="id"}`), and highlight styles that set a band or a line under it. → [Character styles](Configuration-Styles#character-styles), [Highlight styles](Configuration-Styles#highlight-styles)
- LaTeX maths, inline and display, drawn as SVG through MathJax in every output. → [Math](Configuration-Lists-and-Maths#math), [Mathematical formulas](Document-Format-Inline-Formatting#mathematical-formulas)
- Custom fonts (woff2, woff, ttf, otf) beside Google Fonts, with missing-font warnings, and a symbol font (`symbolFont`) for the characters the text faces lack, in every output. → [Custom fonts](Configuration-Fonts-Colors-and-Viewers#custom-fonts), [Symbol font](Configuration-Fonts-Colors-and-Viewers#symbol-font)
- Figure styles per text style (`figureStyle`): old-style figures for running prose, lining for headings, tabular for table columns, proportional elsewhere, through the font's OpenType features in every output; a face without them keeps its own figures. → [Figure styles](Configuration-Fonts-Colors-and-Viewers#figure-styles)
- A colour palette that re-inks the whole document from one place. → [Color Palette](Configuration-Fonts-Colors-and-Viewers#color-palette)
- Link style: a colour and an underline (solid, dotted or dashed) for Markdown links, chosen per output; HTML, EPUB and SCORM by default. → [Link style](Configuration-Notes-and-References#link-style)

## Headings, styles and parts

- Heading levels with numbering templates, spans (column or page), opener designs and drop caps. → [Headings](Configuration-Headings#headings)
- Named heading styles (`{style="front-matter"}`, appendices, hidden headings) that change running heads, page geometry, body type and palette for a whole section. → [Heading styles](Configuration-Styles#heading-styles), [Heading attributes](Document-Format#heading-attributes)
- `:::part` divider pages with their own design, and part palettes that recolour every chapter in the part. → [Parts](Configuration-Styles#parts)
- Chapter styles (`chapterStyles`): a chapter names one in its front matter (`chapterStyle: appendix`) and is laid out with its settings over the book's (columns, margins, type, styles, running heads). `:::part{style="…"}` sets every chapter of a part in one; `page=false` leaves out the part's divider page. → [Chapter styles](Configuration-Styles#chapter-styles), [A part in a chapter style](Configuration-Styles#a-part-in-a-chapter-style)
- Named paragraph styles for bibliographies, glossaries, notes and hanging-indent entries (`:::paragraphs{style=…}`). → [Paragraph styles](Configuration-Styles#paragraph-styles)
- Designs: the way a book looks, cut into the Design panel's groups and kept as a `.postext` file with no chapters, with its fonts and colour profile. A design can be tried on another book, applied to it, or applied as a chapter style. → [Design bundles](Programmatic-Usage-Bundles#design-bundles), [Designs in the Sandbox](Sandbox#designs)
- `:::verse` blocks for poetry, including Arabic verse set as two hemistichs. → [`:::verse`](Document-Format-Directives#verse)

## Figures, tables and boxes

- Bitmaps, SVGs, tables and videos declared once beside the text and called with `:ref{id=…}`. The first reference floats the resource to the first free band after it (column, page or side column); floats of one numbering sequence never overtake each other. → [Resources](Document-Format-Resources#resources), [Placement](Document-Format-Resources#placement)
- Pictures with a safe area: a photo may be cropped down to the region that must stay in view, or grow back to the whole picture, so it fills a short column or keeps an inline embed inside its column. → [Safe area](Document-Format-Resources#safe-area)
- A manual crop for any picture, in every output. → [Manual crop](Document-Format-Resources#manual-crop)
- Picture widths in mm, cm, in or pt, and full-page plates set to the content area, the trim or the bleed (`placement.plate`). → [Placement](Document-Format-Resources#placement)
- Videos (YouTube, Vimeo or your own MP4/WebM file), placed, captioned and numbered like pictures (Video 1.1). Print shows the poster frame with a play mark and a QR code that opens the video, and the PDF links the poster; the HTML viewer and EPUB play the video with the player options of the book's video style (no download button, loop, muted…). → [Videos](Document-Format-Videos#videos), [Video style](Configuration-Resources#video-style)
- Typed numbering (Figure, Table and your own types), localised for the document language, with reference and caption templates. → [Resource types](Configuration-Resources#resource-types)
- Tables: their own typography, named table styles, zebra rows, rounded frames, cell fills, cell images, in-cell lists, rotated and transposed tables, and tables that split between rows across pages with repeated headers and a *(cont.)* caption. → [Table style](Configuration-Resources#table-style), [Tables taller than the page](Configuration-Resources#tables-taller-than-the-page)
- Captions with their own style, side captions, notes and source lines. → [Caption style](Configuration-Resources#caption-style)
- Single-ink diagrams: SVGs recoloured to tints of one ink for spot-colour printing. → [Diagram style](Configuration-Resources#diagram-style)
- Music scores written as notation (ABC, MusicXML, MEI, Humdrum) and engraved by Verovio at the column's width, cut into systems that run on over columns and pages; numbered music examples (Example 2.3) as resources; staff size, music font and bar numbers in the score style. → [Music Notation](Music-Notation), [Score style](Configuration-Resources#score-style)
- `:::callout` boxes with named styles (fill, frame, title, icon marker column, their own type). Boxes nest, float to the top or bottom of a page, sit in the side column, and split across columns and pages; a box's body can hang its first line (`body.hangingIndent`). → [Callout styles](Configuration-Callout-Boxes#callout-styles)

## Exercises

- `:::exercise` blocks with the questions and their answers in the Markdown, in twelve kinds: choice, true or false, gaps and word banks, matching, sorting, ordering, scrambles, words to mark, open questions with ruled writing areas, word searches, crosswords and operations in columns. → [[Exercises]]
- Exercise styles for the number badge, options, blanks, writing areas and activity icons; solutions after the exercise, upside down, at the end of the chapter or of the book; a teacher's edition from the same text; checks for exercises without answers. → [Exercise styles](Configuration-Exercises#exercise-styles), [Solutions](Exercises#solutions)
- Exercises answered on screen in the HTML viewer and in both EPUB renditions (typing, ticking, dragging to join or sort, marking words), with limits for a test: checks per attempt, fresh starts, when the solution shows, a pass mark. → [Exercises in HTML and EPUB](Exercises#exercises-in-html-and-epub), [Assessment](Configuration-Exercises#assessment)

## Comics

- `:::page` cuts a comic page into panels with a split expression (slanted gutters, bleeds, spreads); the engine letters balloons, thoughts, captions and sound effects from the script in the book's language, so one set of pictures serves every edition. Strips for newspapers, right-to-left manga and Arabic editions, and Kindle Panel View in the fixed-layout EPUB. → [[Comics]], [Configuration](Configuration-Comics)

## Notes, references and apparatus

- Footnotes (`[^id]`) at the foot of the citing column, or gathered at the end of the chapter; numbered per chapter, through the book, per page or per column, in decimal, roman or circled numbers (①). → [Footnotes](Document-Format-Notes-and-References#footnotes), [Footnotes config](Configuration-Notes-and-References#footnotes)
- Cross-references to headings, figures, tables and anchors (`{#id}`), clickable in the PDF. → [Cross-references and anchors](Document-Format-Notes-and-References#cross-references-and-anchors)
- External links stay clickable in every output; on paper `links.print` sets the address in parentheses after the link text, or adds a numbered note, placed with the footnotes, that prints the address, a QR code that opens it, or both. → [Links in print](Configuration-Notes-and-References#links-in-print)
- Citations in Pandoc syntax (`[@garcia2020, p. 33]`) formatted in a CSL style (APA, Chicago, MLA, IEEE, Vancouver, ISO 690, GB/T 7714, OSCOLA…) with a generated bibliography; BibTeX input. Needs `postext-citeproc`. → [Citations and bibliography](Document-Format-Notes-and-References#citations-and-bibliography), [Citations config](Configuration-Notes-and-References#citations)
- A table of contents (`:::toc`) fed by the book's outline, with leaders and page labels. → [Table of contents](Configuration-Notes-and-References#table-of-contents)
- A back-of-book index from `:index[…]` marks, with sub-entries, sort keys, principal pages in bold and several indexes per book. → [Back-of-book index](Document-Format-Notes-and-References#back-of-book-index)

## Languages and scripts

- A document language (`locale`) that drives hyphenation, built-in strings, numerals, text direction and the language tagged in the PDF. → [Document language](Configuration-Hyphenation-and-Language#document-language), [Languages and scripts](Configuration-Hyphenation-and-Language#languages-and-scripts)
- Chinese (Simplified, Traditional, Hong Kong): line breaking, punctuation widths and hanging punctuation, Han–Latin spacing, the character grid, emphasis dots, proper-name and book-title marks, ruby (pinyin, zhuyin) and warichu, horizontal or vertical. → [[Chinese Layout|Chinese-Layout]], [East Asian typography](Configuration-East-Asian-Typography)
- Arabic (Modern Standard and Classical): the bidirectional algorithm, shaping through HarfBuzz in the PDF, kashida justification, vowel marks, Arabic-Indic digits and number words, right-bound books and classical verse. → [[Arabic Layout|Arabic-Layout]]
- Cyrillic (Russian, Ukrainian, Belarusian, Bulgarian, Serbian, Macedonian and six more languages): hyphenation, short words kept with the next one, dialogue dashes, notes counted by page with numbers or asterisks, table titles on two lines, lists and number words in each alphabet, GOST citations, Russian sheet formats and spines, letter-spaced emphasis, stepped verse and the letterforms of each language. → [[Cyrillic Layout|Cyrillic-Layout]]
- Books in several languages keep general settings that every edition reads and, per language, an override with only the fields that language sets differently, merged field by field (`configVersion` 21). → [General settings and per-language overrides](Programmatic-Usage-Bundles#general-settings-and-per-language-overrides)
- Japanese, vertical and horizontal, by JLReq and JIS X 4051: kinsoku, yakumono spacing with paragraph-start brackets, vertical forms and tate-chū-yoko, furigana (jukugo ruby, 1:2:1), sesame emphasis marks and side lines, kanbun kunten, Japanese counters (第一章), 行取り headings and 字下げ blocks, notes, a gojūon index with readings, SIST 02 citations and Aozora Bunko sources. → [[Japanese Layout|Japanese-Layout]]

## Output

- **Canvas**: any page as a bitmap, for previews and thumbnails. → [Rendering a page to a bitmap](Programmatic-Usage#rendering-a-page-to-a-bitmap)
- **HTML**: absolutely positioned markup, with an index so a viewer patches only the blocks that changed. → [Integrating the HTML viewer](Programmatic-Usage-HTML-Folio-and-EPUB#integrating-the-html-viewer)
- **PDF** (`postext-pdf`): outlines, clickable links, embedded fonts with kerning, vector SVG figures and PDF print masters, RGB, CMYK or grayscale, crop marks, and tagged PDF/UA-1 output checked with veraPDF. Runs on a worker for long books. → [Generating PDFs](Programmatic-Usage-PDF#generating-pdfs)
- **PDF forms**: a chip with a `field` becomes a fillable form field (text, number, check box, choice), with number formats and calculations; `pdfGeneration.forms` sets the currency and the field face. → [Form fields](Programmatic-Usage-PDF#form-fields)
- **EPUB 3** (`postext-epub`): a fixed-layout book that keeps every printed page with real text, or a reflowable book in semantic XHTML styled from the same configuration; checked with EPUBCheck. → [EPUB books](Programmatic-Usage-HTML-Folio-and-EPUB#epub-books-postext-epub)
- **SCORM** (`postext-scorm`): a book, or the chapters and sections picked from it, as a SCORM 1.2 or 2004 package for a learning management system, whose exercises send their score, completion and pass or fail to the LMS. → [SCORM packages](Programmatic-Usage-HTML-Folio-and-EPUB#scorm-packages-postext-scorm)
- **Print production**: PDF/X-1a and PDF/X-4 with an ICC output profile, black overprint and rich black, an ink limit and a preflight before the file is written. Spot colours on their own plates with an ink table, two-ink jobs with pictures as monotones or duotones, colours that overprint, tints of a palette entry, pictures with their own ICC profiles (TIFF and Photoshop originals included), and a check of a finished PDF against what a printer asks for. → [Print production](Configuration-Fonts-Colors-and-Viewers#print-production-config), [Spot colours](Programmatic-Usage-PDF#spot-colours), [Preflight](Programmatic-Usage-PDF#preflight)
- **Print covers**: each print version with its binding, ISBN and spine worked out from the pages and paper; the cover sheet of a paperback with flaps, a case, its dust jacket and endpapers, with bleed and fold marks; a design and a text for each sheet, text boxes that anchor to a panel or to each other, run on from one box into the next and grow or shrink with their text, the barcode on the outermost sheet, by default in the back's corner by the spine or where the design places it (`cover.barcode`), foil, spot varnish and an emboss on a technical plate, and a collection's catalogue on the endpapers; from the Sandbox's Cover panel, `postext cover` and `buildCover`. → [[Print covers|Print-Covers]], [Special inks and die-cuts](Special-Inks-and-Die-Cuts)
- **Word** (`postext/word`): any `.docx` read into Markdown chapters with its styles mapped and a quality report. A book exported as a semantic document (the content alone, in plain Word styles), a formatted one (the same editable text with the book's design and its fonts embedded) or a page facsimile; corrections made in an exported file, citations included, come back into the Markdown at the places they were made. → [Word documents](Programmatic-Usage#word-documents-postextword), [Correcting a book in Word](Sandbox-Books-Word-and-Saving#correcting-a-book-in-word)
- **InDesign** (`postext-idml`): the laid-out pages as an IDML package that InDesign opens with the lines of the PDF, and an IDML document, or a zipped InDesign package with its fonts and linked pictures, read as a new book, as composed pages or as a flowing book, with a report of what was lost. A picture that came from a TIFF or Photoshop file can be linked to that original in the export. → [[InDesign: import, export and porting|InDesign-Import-and-Export]]
- **Folio** (`postext-folio`): the book in 3D, with leaves that curl and cast shadows, turned by hand or by key; paper stocks, lighting and binding are configurable, and a book with a print cover closes on it, printed on the boards. → [A 3D book](Programmatic-Usage-HTML-Folio-and-EPUB#a-3d-book-postext-folio), [Folio viewer (config)](Configuration-Fonts-Colors-and-Viewers#folio-viewer-config)
- **Web Worker**: `postext/worker` runs layout off the main thread with last-wins cancellation, also loaded straight from esm.sh. → [Running layout in a Web Worker](Programmatic-Usage#running-layout-in-a-web-worker)
- **React**: `postext/react` shows a document's pages in a component. → [React](Programmatic-Usage#react)

## Books and bundles

- A book is a list of chapters. Each chapter is laid out as a continuation of the one before (page numbers, parity, counters, the open part), or the whole book is built at once. → [Books and chapters](Sandbox-Books-Word-and-Saving#books-and-chapters)
- `.postext` bundles carry a book's chapters, configuration, resources, fonts and its pagination, so an imported book opens already laid out. `postext/bundle` creates, opens and builds them from code. A bundle with no chapters is a design file. → [Bundles](Programmatic-Usage-Bundles#bundles-postext-files)
- Warnings for the document and the configuration (overflowing boxes, missing fonts, unknown placeholders, table grid problems…). → [Warnings in the document](Programmatic-Usage#warnings-in-the-document), [Configuration warnings](Configuration-Fonts-Colors-and-Viewers#configuration-warnings)

## Tools around the engine

- **Sandbox** at [postext.dev/en/sandbox](https://postext.dev/en/sandbox): a library of books, a markdown editor with source ↔ preview sync and find and replace over a chapter or the whole book, a Design panel for every setting (the general settings, one language's override or a chapter style, chosen in one row at its top) with an overview in groups, a page format gallery, margins and gutter dragged on the spread, the heading levels as a type ladder and read-backs of the body text (measure, leading, lines per page), a Designs page to try, save and share designs, a Resources panel, Canvas, PDF, Folio, HTML and EPUB previews, Word, InDesign and SCORM exports, a Checks panel, permalinks to any page, and a phone layout. → [[Sandbox]], [Find and replace](Sandbox#find-and-replace)
- **Cookbook**: 210 complete recipes, each a real publication set with Postext, with the code, the pages and the pitfalls. → [[Cookbook and Showcase|Cookbook-and-Showcase]]
- **Showcase books** in the Sandbox: magazines, textbooks, literary editions, an exhibition catalogue, a classic Chinese novel, Sōseki's *Kokoro* in Japanese (vertical), *One Thousand and One Nights* in Arabic and a *Pepper&Carrot* episode lettered in twelve languages. → [[Cookbook and Showcase|Cookbook-and-Showcase]]
- **The built-in guide**: a book about Postext set with Postext that covers every feature, in every language of the site and squared page by page in each edition: Chinese and Japanese vertical, Arabic right to left.
- **Agent skill** `postext-port`: teaches a coding agent to turn an existing publication (PDF, Word, EPUB, InDesign, LaTeX…) into a Postext project. → [[Agent Skill|Agent-Skill]]
- **Command line** `postext`: one self-contained executable per system that writes PDF, HTML, EPUB, page images, Word and InDesign from a bundle or a folder, imports Word and InDesign documents, writes design files and sets a book in another's design (`--design`), with JSON reports for scripts and agents. Installed with Homebrew, Scoop or `npx postext-cli`, or downloaded from the release. → [[Command Line|Command-Line]]
- **Python** `postext` on PyPI (`pip install postext`): every command of the command line as a function that returns its report. → [Python](Command-Line#python)
- **Website** in English, Spanish, Catalan, French, German, Italian, Brazilian Portuguese, Simplified Chinese, Japanese, Arabic, Greek and Russian, built to WCAG 2.2 AAA, with Markdown versions of every page for agents (`llms.txt`), the docs' videos in the language of each page, and 64 WebMCP tools for an agent in the browser. → [[WebMCP]]
