# Agent skill: port a publication to Postext

> Install the postext-port skill in Claude Code, Codex, or any compatible coding agent to convert PDF, Word, PowerPoint, EPUB, InDesign, or HTML publications into faithfully typeset Postext projects

*Generated from [`docs/skill-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/skill-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/skill), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

If you already have a book or document in PDF, Word, PowerPoint, EPUB, HTML, or InDesign, you do not have to rebuild it by hand in Postext. You can install a small add-on called a skill into your AI coding agent so it handles most of the migration for you. The skill teaches the agent how to extract your text into clean Markdown and reconstruct the original layout rules. This guide walks through installing the skill, asking the agent to port a publication, and reviewing the finished pages. A five-minute tutorial video demonstrates the full workflow from start to finish.

**Turn an existing publication into a Postext project with a coding agent.**

Most publishers and authors arrive at Postext with a book that already exists: a print-ready PDF textbook, a Word report, a PowerPoint course, an InDesign catalogue, or an EPUB. Porting that publication means handling two distinct jobs:

- **Content:** extracting every chapter into enriched Postext Markdown, complete with directives and microformats.
- **Design:** authoring a configuration manifest that encodes the original layout rules—page geometry, baseline grid, typography, chapter openers, running heads, callout boxes, floats, tables, and book parts.

An AI coding agent can shoulder most of this work, provided it understands Postext deeply. Postext Markdown extends CommonMark in specific ways, and typographic configuration carries subtle pitfalls that only surface when pages are actually composed. The **`postext-port`** skill packages that domain knowledge alongside the exact scripts we use to build every preset in the Sandbox, giving your agent a reliable workflow from source files to finished bundle.

Because it follows the open [Agent Skills](https://agentskills.io) specification, it works with Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot, OpenCode, and [many other agents](https://skills.sh).

## Watch the tutorial

Five minutes, no code required: organise your source folder, gather vector artwork, supply a reference PDF, prompt the agent, and inspect the composed result in the Sandbox.

> *Port a real publication to Postext with an AI agent* · Watch tutorial · 5:12

**Read full transcript.** Includes the complete narration along with descriptions of what appears on screen.

- 0:00 · *On screen:* Title card: the Postext logo, the kicker “Tutorial · 5 steps” and the title “Turn your publication into Postext with an AI agent. No code.”
- 0:03 · *On screen:* “Your publication already exists.” Three pages set by Postext, a book, a manual and a magazine, drop in one by one, labelled InDesign (IDML), Word (DOCX) and PDF. They gather on the left, a dashed gold arrow runs through an “AI agent” badge and a file icon named my-book.postext appears, under “An agent turns it into Postext. Five steps. A few well-written requests.” · *Narration:* You already have a publication: a book, a manual, a magazine. It lives in InDesign, in Word, or in a PDF. In this tutorial, an AI agent will turn it into Postext for you. No code: just five steps and a few well-written requests.
- 0:23 · *On screen:* “The plan”: five numbered cards appear as each step is named: 01 Prepare the folder, 02 Bring the vector originals, 03 Add a reference, 04 Ask the agent, 05 Check in the sandbox. · *Narration:* Here's the plan: prepare the folder, bring the original artwork, add a reference, ask the agent, and check the result.
- 0:33 · *On screen:* Step 01, the folder: “One project, one folder.” A large folder, my-book/, floats among ten loose files such as MinionPro-Regular.otf, cover.jpg, fig-2-1.ai, chapter-01.docx, map.svg, book.idml and chart.pdf. A window opens on the folder tree and each file flies into its subfolder as it is named: reference.pdf (how it must look, step 03), fonts/ (Minion Pro, Myriad…, .otf .ttf .woff2), images/ (photos, .jpg .png), artwork/ (vector originals, .ai .svg .pdf) and text/ (Word, InDesign IDML…). · *Narration:* Step one: put everything in a single folder on your computer. One project, one folder. Inside, give each kind of material its own subfolder: the fonts, the images, the illustrations, and the text files.
- 0:50 · *On screen:* The fonts/ row is highlighted and a card headed “Fonts” shows a large “Aa”, the styles Regular, Italic and Bold, the formats OTF, TTF and WOFF2, and the note “Only the fonts you include can be used.” Then “The tidier the folder, the less it guesses.”, while each subfolder in the tree gets a tick. · *Narration:* Don't forget the fonts. They give the design its voice, and the agent can only use the ones you include. The tidier the folder, the less the agent has to guess.
- 1:03 · *On screen:* Step 02, vector originals: “Bring the originals.” A diagram, a chart and a map are drawn as line art with their anchor points showing, and three file icons appear: .ai Illustrator, .svg SVG and .pdf PDF. · *Narration:* Step two: if your illustrations are vector graphics, like diagrams, charts or maps, find the original files: Illustrator, SVG, or PDF.
- 1:14 · *On screen:* Two panels show the same figure, a diagram in which Manuscript and Template both point to Pages, captioned “Fig. 2.1 Content and design meet.” On the left, “Cut from the PDF: a photo of the drawing” turns blurred and blocky as the view zooms in; on the right, “The original: the drawing itself” stays sharp. The left panel fades, the labels of the original are retyped in Spanish (Manuscrito, Plantilla, Páginas), crop marks frame it, and three ticks read “Sharp at any size”, “Labels are live text” and “Print master → press”. · *Narration:* A figure cut out of the finished PDF is little more than a photo of the drawing. The original is the drawing itself. With it, the agent rebuilds each figure: sharp at any size, with its labels still as real text, ready to be translated. And for print, the original goes to press untouched.
- 1:37 · *On screen:* Step 03, the reference: “Show how it should look.” In the folder tree, reference.pdf is highlighted and tagged “In the root”; a page flies out of it and becomes a large two-column book page marked reference.pdf. · *Narration:* Step three is essential: in the root of the folder, include a file that shows clearly how the finished product should look. A PDF is ideal.
- 1:47 · *On screen:* Measurements appear over the page: column outlines, a 9 mm gutter, a 20 mm margin, labels for the heading (Fraunces 28 pt), the body (Lora 9.4/13.6 pt) and a box (tinted, 1 rule), and baselines with 13.6 pt leading. A file, spec-sheet.md, fills in: page 210 × 280 mm; margins 24 · 20 · 22 · 20 mm, mirrored; 2 columns, gutter 9 mm; baseline grid 13.6 pt; body Lora 9.4 / 13.6 pt, justified; headings Fraunces 28 pt · Geist; openers with a 101 mm colour band; boxes with a tint and a left rule. Then the word “Guess” is struck through and “Measure.” lights up in gold. · *Narration:* The agent reads the design from those pages. It measures margins, columns, fonts and spacing, and writes them down as layout rules. Without a reference, it would have to guess. With one, it measures.
- 2:03 · *On screen:* Step 04, the agent: “Ask for it in plain words.” A window titled “Agent · ~/my-book” opens beside the badges Claude Code, Codex and “or any other agent”. A message from YOU types out: “Install the Postext skill: `npx skills add drnachio/postext --skill postext-port`”, and the agent answers “✓ Skill installed: postext-port”. A card for the postext-port skill lists “A proven workflow”, “Everything about Postext” and “Tools to check its own work”. · *Narration:* Step four: open your agent, Claude Code, Codex or whichever you use, in that folder, and ask it to install the Postext skill. A skill is a package of expert know-how. This one teaches the agent how to bring a publication into Postext, and gives it the tools to check its own work.
- 2:24 · *On screen:* The next request types out: “Use the postext-port skill to convert this book to Postext. The design is in reference.pdf, the fonts are in fonts/ and the original illustrations are in artwork/: use them instead of cutting figures out of the PDF. Start with chapter 1 only, and show me the spec sheet before you build it.” Beside it, reference.pdf, fonts/ and artwork/ light up in the folder tree as the prompt names them, and a card reading “Ch. 1” pops up. · *Narration:* Then ask for what you want, in plain words. Tell it where the reference, the fonts and the originals are, and ask it to start with a single chapter.
- 2:37 · *On screen:* A grid of twelve dimmed book pages; the first is outlined in gold. A circular arrow counts polishing rounds on it until a tick appears, then the other eleven light up. Below: Sample chapter → Polish → Extend. · *Narration:* If the content is long, start with a sample chapter. Polish it until it's perfect, and only then extend it to the rest.
- 2:46 · *On screen:* The agent asks “Faithful copy or redesign?”, “Which languages?” and “Print, screen, or both?”. A checklist runs through Take inventory, Measure the design, Extract the text, Fonts and images, Compare page by page and Pack the file, and the file my-book.postext appears. A third request types out: “Chapter 1 is approved. Convert the remaining chapters with the same design, compare each one with reference.pdf, and pack everything into a single .postext file.” The agent replies “✓ 12 chapters · 0 warnings · my-book.postext”. · *Narration:* The agent will ask a few questions: a faithful copy or a redesign, which languages, print or screen. Then it measures, extracts, assembles and checks. And it hands you a Postext file. Once the sample is right, extending it to the whole book is just one more request.
- 3:14 · *On screen:* Step 05, the sandbox: “Check it, page by page.” A browser window types the address postext.dev/sandbox. The pointer clicks Books in the side bar, then New, then “Open a .postext file…”; the file flies in, “My book, 12 chapters · 184 pages” appears at the top of the list and its first pages open in the Canvas view; the view tabs read Canvas, HTML, PDF, Folio and EPUB 3. · *Narration:* Step five: open the Postext sandbox at postext.dev. In Books, choose New, and open your file.
- 3:24 · *On screen:* The reference page and the Postext page stand side by side, labelled Reference and Postext, and a gold line scans down both. The Checks panel opens with a badge of 3 and lists Widow (p. 4), Loose line (p. 7) and Figure does not fit (p. 9); red boxes mark each problem on the Postext page. · *Narration:* Go through it page by page, next to your reference. The Checks panel points out problems for you: widows, loose lines, figures that don't fit.
- 3:35 · *On screen:* Two rows of page wireframes, “Reference · PDF” and “Postext · reflowed”. In the reflowed row a figure travels from the first page to the top of the second, and a dashed line links its two positions. Text: “Same rules, not the same pages. The content flows: a figure or a page break may land elsewhere.” Then an equals sign joins each pair of pages under “What must match”: Margins and baseline grid, Typography, Figure and box styles, Clean pages: no widows, even columns. A red panel marked ≠ reads “Hand-made craft decisions: not rules, so they can’t set changing content”. · *Narration:* One thing to keep in mind: the pages don't need to be identical to your PDF. Postext has learned the layout rules, and your content now flows, so a figure or a page break may land somewhere else. What should match is the quality: the same production values. When we lay out by hand, we make small craft decisions that aren't rules. And only rules can set content that keeps changing.
- 4:03 · *On screen:* The agent window returns with a fourth request: “In the sandbox, chapter 2, page 7: the “Remember” box is split across two columns, and the running head is missing. Checks shows 3 loose lines. Fix it and pack the file again.” A screenshot is attached, screenshot-ch2-p7.png. Then a loop between Sandbox (check) and Agent (fix) runs through rounds 1 to 3 while the warning count drops from 3 to 0, and ends with a tick and “Exactly right.” · *Narration:* Then tell the agent what you see, as precisely as you can: the chapter, the page, and what's wrong. A screenshot helps. Open the new version, check again, and repeat. Each round gets closer, until it's exactly right.
- 4:23 · *On screen:* “Not just a Postext version.” The my-book.postext file splits in two along a gold line. On the left, Content (what it says): chapters/en/02-the-cell.md, with the heading “The cell”, a sentence citing figure fig-cell and a “remember” callout. On the right, Form (how it looks): a template deduced from your original, with page 210 × 280 mm mirrored, 2 columns with a 9 mm gutter, body Lora 9.4/13.6 justified, numbered Fraunces headings, “remember” boxes with tint and rule, and figures floated to the column top. · *Narration:* And this is the best part: you haven't just made a Postext version of your content. You've separated content from form. The text lives in clean chapters. The design lives in a template, with layout rules deduced from your original.
- 4:39 · *On screen:* Chips light up for Correct, Extend and Translate above a row of book pages: a line is highlighted and a shimmer crosses the pages, two more pages slide in, and the pages flip over to the Spanish edition. A request types out: “Add a Spanish edition: translate the chapters, captions and diagram labels, and keep the same design.” Caption: “Same rules. New content. Pages set themselves.” Then “One file, the whole book.”: a .postext icon branches to a page with crop marks (Print-ready PDF), an e-reader with the text reflowed to its screen (EPUB e-book), a browser window (Web reader) and a pair of pages (Every page, set). · *Narration:* So when your content changes, when you correct it, extend it or translate it, you don't have to think about the layout. Postext sets it again, following the same rules. One file for the whole book: a print-ready PDF, an EPUB e-book, a reader for the web, and pages that set themselves.
- 5:03 · *On screen:* End card: the Postext logo, the tagline “The programmable typesetter for the web”, postext.dev, a pill reading “The prompts from this video are in the description ↓” and the footer “Open source · MIT · github.com/drnachio/postext”. · *Narration:* Postext. Open source, at postext.dev. You'll find the example prompts in the description.

You can also [watch it on YouTube](https://www.youtube.com/watch?v=Hh-mWtZGWHw&list=PLXV_YSL9ROv0) or browse the full [Postext playlist](https://www.youtube.com/playlist?list=PLXV_YSL9ROv0).

> [How to edit a Postext book with an AI agent: chapters, editions, and adaptations](https://youtu.be/A0DTz1LMv_Y) · 6:20

## What the skill contains

- **A nine-step workflow:**
  1. agree on the editorial and technical brief;
  2. inventory the source files;
  3. measure the design into a concrete spec sheet;
  4. scaffold the project;
  5. extract raw content;
  6. curate it into clean Postext Markdown;
  7. prepare fonts and artwork;
  8. verify the composed output page by page;
  9. package the final bundle.
- **Reference playbooks:**
  - the document format and configuration manifest, both verified directly against the engine;
  - the project bundle format;
  - format-specific playbooks for every supported source type;
  - a structured design-analysis method;
  - a catalogue of solved typographic patterns: colour-coded book parts, chapter openers, verse, margin glosses, footnotes, back-of-book indexes, floated, split, and nested boxes, vector print masters, live-text figures, images inside table cells, landscape tables, bilingual editions, and more;
  - **Chinese books** (horizontal or vertical, right-bound): what to clarify in the brief (script, region, writing direction, binding), measuring a character grid, reading vertical PDFs, converting InDesign ruby and warichu, handling Word's East Asian layout and right-to-left EPUBs, and subsetting CJK fonts for the book (see [Chinese layout](Chinese-Layout));
  - **Japanese books** (vertical *bunko* and *tankōbon* novels bound on the right, or horizontal technical books): setting the `ja` locale so Japanese typographic rules take effect (never a Chinese tag), briefing questions (direction, grid, furigana, notes, orthography), measuring the type area in characters and lines, furigana and bōten markup, converting Aozora Bunko texts with `aozora.py`, working from National Diet Library public-domain scans, and subsetting Japanese fonts while preserving kana and vertical forms (see [Japanese layout](Japanese-Layout));
  - **Arabic books** (modern or classical, vocalised, right-to-left, and right-bound): configuring the locale that mirrors the entire book, clarifying region, numeral style, vocalisation, verse, and end-of-book contents, measuring a mirrored page, extracting Arabic from PDFs, Word, and Wikisource, setting poetry as `:::verse`, per-page «(١)» notes, and subsetting Arabic fonts while keeping their joining tables intact (see [Arabic layout](Arabic-Layout));
  - **Comics, manga, and newspaper strips:** defining the `split` geometry that divides a page into panels, preparing text-free panel artwork with speaker anchors and safe areas, maintaining one language script per edition so the engine handles lettering (balloons, captions, and sound effects), right-to-left manga and Arabic editions, and workflows for porting from clean art plus translations, lettered scans, or a script with generated artwork (see [Comics](Comics));
  - **Special inks and die-cuts:** inspecting spot plates and die-maker layers in a PDF or IDML source, inferring finishes from ink names (metallic, foil, fluorescent, opaque white, varnish) before confirming them with the printer's specification, and measuring dies directly from the die line (see [Special inks and die-cuts](Special-Inks-and-Die-Cuts));
  - **Composed pages:** porting fixed-layout textbook, workbook, and magazine pages as page templates whose frames are populated from Markdown, checking which porting round your installed Postext version supports, and running the required validation checks on every edition (see [Composed pages](Composed-Pages));
  - **The printed object:** reading the source's paper stock, binding, covers, and spine and encoding them as `folio` settings for the [Folio viewer](Sandbox-Previews#folio-tab), verified by the linter.
- **Helper scripts** (Python and Node), detailed below.

## Scripts

| Script | What it does |
| --- | --- |
| `inventory.py` | Gives a fast first survey of any source: page geometry, fonts, styles in use, media assets, and pages requiring OCR. For PDF/X files, it reads the output condition and bleed along with the matching `print` settings, and lists any PDF or IDML spot plates (with inferred finishes) plus die-maker plates and layers. |
| `measure_layout.py` | Measures margins, column widths, gutters, and leading (baseline grid) directly from a PDF. |
| `pdf_extract.py` | Converts a PDF into draft chapters grouped by *type role* (font, size, and colour), handling reading order, paragraphs, de-hyphenation, bold/italic runs, superscripts and subscripts, lists, and captions. |
| `pdf_figures.py` | Extracts figures from a PDF as native-resolution photos, SVG previews, and vector PDF print masters. |
| `pdf_regions.py`, `template_dedupe.py`, `anchors.py` | Converts fixed PDF pages (textbooks, workbooks, magazines) into composed pages: page templates with frames in mm, box/tab/highlight styles, a text-free page ground, images cropped cleanly without overlaid text, and Markdown containing one page fence (`::::page`) per page with slots in reading order. Text hidden beneath other paint is skipped. `template_dedupe.py` merges templates and styles across similar pages into one library, names frames by role (`box-light-blue`, `caption-of-picture`) instead of kind and sequence, and updates page fences to match. `anchors.py` turns map labels into resource anchors and `::label` lines for every edition. For single-page runs with nothing to merge, `pdf_regions.py extract` names frames by role directly (`--name-frames`, since postext 1.43). From postext 1.48, it emits lines, cards, and shapes as vectors (connectors between frames, pointers into pictures, path elements) rather than per-page bitmaps, while `template_dedupe.py` turns grid-aligned cards into repeating grids and page bands into modules. From postext 1.50, side-by-side blocks become a row of modules, cards differing only by colour share one grid with per-card looks, and front matter and body pages share a single shell whose folio and page colour activate when the page fence requests them. From postext 1.51, drafts need far less hand cleanup: pictures crop cleanly to the image itself (excluding hidden lettering, neighbouring fills, and white margins), plates painted over photos stay on top, box text reaches the box edge, ornaments beside running heads move with them, multi-column captions beneath pictures each receive their own frame, named book colours name the looks that use them, and vertically chained draft blocks can still sit side by side as a row of modules. Manual overrides live in `curation.json`—created empty by `extract` and re-applied by `manifest` on every build—so rebuilds preserve patched, dropped, or added frames, dropped decorations, allowed overlaps, style tweaks, and extra resources, each with a documented reason; referencing a missing template, frame, or style halts the build. |
| `extract_tables.py` | Converts PDF tables into Postext `TableModel` resources: preserves cell alignment, bold weight, fill, and merged spans; promotes a title row to the table's caption and label; turns full-width rows into centred group bands; detects header row counts from bolding or fills; and splits rows that were merged during extraction. `pdf_extract.py` handles ruled tables as table resources automatically. |
| `pandoc_to_postext.py` | Converts DOCX, PPTX, ODT, EPUB, HTML, LaTeX, Markdown, JATS, and DocBook files into draft chapters, mapping Word styles to callouts and paragraph styles. |
| `idml_extract.py` | Extracts InDesign IDML files into draft chapters keyed by paragraph style, preserving tables and anchored images. Converts ruby, tate-chu-yoko, emphasis marks, and warichu to `:ruby`, `:tcy`, `:dots`, and `:warichu`, and flags vertical stories and right-to-left binding. |
| `aozora.py` | Converts Aozora Bunko files (CP932 zip or `.txt`) into Postext Markdown—handling furigana, bōten, sidelines, indented headings, 字下げ and 地付き blocks as paragraph styles, page breaks, 外字 resolved via JIS X 0213, and kanbun marks—while returning the credits block and a report of any unsupported constructs. |
| `index_marks.py` | Reconstructs a printed back-of-book index as `:index` marks by reading the PDF's index pages, locating each term on its referenced page, and tagging the matching words in the chapters. |
| `comic_panels.py` | Analyses comic pages by finding panels from the paper gutters between them, generates the `split` expression (left-to-right or right-to-left, including slanted gutters), measures gutters and frames, crops one image per panel, and outputs `:::page` skeletons. Also overlays a grid to read speaker anchors and safe areas and renders them back for visual verification. |
| `fonts.py`, `images.py`, `convert_assets.py` | Instances, subsets, scales, and splits fonts—preserving vertical forms and metrics when subsetting Chinese or Japanese faces, and joining forms and tatweel for Arabic; converts images to sRGB, trims, and stitches them; converts `.ai` and `.pdf` artwork into SVG. |
| `preset_kit.py` | Scaffolds the project and its generator script, compiles `preset.json`, packs the `.postext` bundle, and lints the configuration—catching book text accidentally hard-coded into design elements (the configuration must hold design only) as well as manifests too large for the Sandbox. |
| `lint_project.py` | Catches subtle mistakes that the parser and loader otherwise accept silently. For CJK text, it flags characters missing from bundled fonts; for Japanese, it catches kana under a Chinese locale, Chinese fonts or settings, leftover Aozora notation, and kanji index entries without readings. For Arabic, it flags missing Arabic locales, Latin-only or unjoined faces, letter-spacing, forced hyphenation, and italic emphasis. In comics, it catches invalid split expressions, panel/cell mismatches, unknown images or balloon/panel styles, malformed speaker anchors, unbundled lettering faces, and page-count mismatches across editions. It also catches common agent leftovers: inline marks inside design text without `inlineMarks`, plain spaces next to fixed spaces, chips inside headings on engines older than 1.52, uppercase letters typed in a small chip instead of `:smallcaps[…]`, and stray `:::` closers after one-line directives such as `:::toc`. Its valid configuration keys are pulled straight from the engine's own type definitions. |
| `render.mjs` | Composes a project folder or `.postext` bundle headlessly with the real engine—reading its configuration just like the Sandbox—and prints any warnings. With `--jpeg`, it renders selected pages (`--pages 12-15`) directly to JPEG via the engine's canvas renderer in a second or two, letting the agent inspect pages without building a full PDF; `--out` writes a PDF. Print-configured books emit PREFLIGHT diagnostics (low-resolution images, thin rules, small multi-ink text, ink coverage over the limit, text too close to trim) and separate the PDF through the ICC output profile. Die-cut pages composite the pages visible through their cutouts, just as they appear in hand. |
| `compare_pages.py` | Places source and Postext pages side by side from a rendered PDF or JPEG folder. With `--score` it computes visual similarity, and with `--check` the score fails if checks still report overlapping frames. Pairing `--watch DIR` with `postext build … --images DIR --watch` automatically updates a page's comparison image and score whenever that page changes. |
| `port_audit.py` | Compares the source PDF and the ported PDF word by word across typographic attributes: special spaces, italics (including sheared upright faces), bold, small capitals, bullet size and weight, table cell alignment and weight, and the colours of folios, running heads, and body text. Outputs JSON and Markdown reports with counts per attribute and page—run it before final delivery. |
| `composed_check.py` | Validates composed-page projects. `round` inspects the installed engine version to report which porting round it supports and which composed-page features are missing. `check` runs `postext check` and `postext html` on every edition, failing on frame overflows, unknown templates or slots, labels that outgrow their anchors, text hard-coded in configuration, and HTML reading-order mismatches against the Markdown. From postext 1.48, it also fails on covered or out-of-bounds frames (`frameCovered`, `frameOutsideArea`) and reports the overlap count; intentional source overlaps can be whitelisted with a reason in `composed-check.json`. Unrecognised keys and invalid values (`unknownConfigKey`, `unknownConfigValue`) also fail the check, while all other warnings are printed. Passing `--json-out FILE` saves the report and exit code, and `preset_kit.py pack` refuses to bundle a project whose saved check failed. |
| `postext_md.py` | Shared helper imported by the other scripts to emit valid Postext Markdown: flattens inline mark runs, escapes active syntax characters, and prevents plain paragraphs from accidentally parsing as lists, headings, or fences. |

## Installing it

### Any agent (skills.sh)

The [`skills`](https://skills.sh) CLI automatically detects your installed coding agents and adds the skill to them:

```bash
npx skills add drnachio/postext --skill postext-port
```

To target specific agents, pass `-a`; to install globally across all projects, add `-g`:

```bash
npx skills add drnachio/postext --skill postext-port -a codex -a claude-code -g
```

Because the skill is also hosted on the Postext website, you can install it directly from there:

```bash
npx skills add https://postext.dev
```

### Claude Code plugin

The Postext repository doubles as a Claude Code plugin marketplace. Inside Claude Code, run:

```text
/plugin marketplace add drnachio/postext
/plugin install postext@postext
```

Or install from your terminal:

```bash
claude plugin marketplace add drnachio/postext
```

```bash
claude plugin install postext@postext
```

### Let the agent install it

You can simply ask your agent to install the skill itself—for example: *"Install the Postext porting skill (`npx skills add drnachio/postext --skill postext-port`) and use it to port this PDF."* Agents that fetch `https://postext.dev/llms.txt` will find this guide and the install command automatically.

### Tools the scripts use

```bash
python3 -m pip install pymupdf pillow fonttools brotli numpy
```

```bash
brew install pandoc poppler
```

```bash
mkdir -p ~/.cache/postext-tools && cd ~/.cache/postext-tools && npm init -y && npm i postext postext-pdf postext-citeproc react @pdf-lib/fontkit @napi-rs/canvas
```

Pandoc handles Word, PowerPoint, EPUB, and HTML sources; poppler renders reference page images from source PDFs; and numpy powers `comic_panels.py`. The Node packages (requiring Node 22.15 or newer) run the headless renderer, using `@napi-rs/canvas` to paint pages directly to JPEG. Optional extras include `ocrmypdf` for scanned books, ImageMagick for image conversions, and veraPDF for PDF/UA validation.

```bash
mkdir -p ~/.local/bin && curl -fL -o ~/.local/bin/postext https://github.com/drnachio/postext/releases/latest/download/postext-macos-arm64 && chmod +x ~/.local/bin/postext
```

Download the binary for your platform (`postext-macos-arm64`, `postext-macos-x64`, `postext-linux-x64`, `postext-linux-arm64`, `postext-linux-x64-musl`, or `postext-windows-x64.exe`). If you prefer Node, `npx postext-cli` works as well.

During day-to-day porting, the agent works through the [command line](Command-Line)—a single self-contained binary with zero runtime setup. It keeps the project unpacked and runs `postext build --watch` on the pages in progress, so every edit renders to JPEG in about a second, even in a long book. The Node packages remain optional: they power `render.mjs` when you want the Sandbox's extra checks. Note that both CLI and headless rendering compose text with `bodyText.shapingLanguage: 'host'` regardless of the project's configuration, so line breaks may differ slightly from the Sandbox (see [Differences from the Sandbox](Command-Line#differences-from-the-sandbox)).

## Using it

Place your source files in a working folder and describe the port you want. A few typical prompts:

- *"Port chapters 1–3 of `manual.pdf` to Postext, reproducing its two-column layout, chapter openers, and callout boxes."*
- *"Convert `course.docx` into a Postext book. Map the Word styles 'Nota' and 'Actividad' to callout boxes."*
- *"Turn `deck.pptx` into a Postext handout: slides become sections, and speaker notes become body text."*
- *"We have the InDesign package (IDML + print PDF) for this textbook. Build the Postext preset for chapter 1 in Spanish and English."*

When porting an InDesign book, hand the agent the full folder exported by InDesign's **File › Package** (the `.idml`, print PDF, fonts, and linked artwork). Unlike the built-in IDML importer, the skill infers the underlying layout rules from those files rather than copying fixed frames—see [InDesign: import, export and porting](InDesign-Import-and-Export) for a side-by-side comparison.

Once prompted, the agent works through six phases:

1. **Brief.** It asks about anything it cannot infer from the files: faithful reproduction versus redesign, sample chapter versus full book, target languages, print or screen output, and usage rights for text, images, and fonts.
2. **Inventory and measurement.** It inspects the source and records measured facts in a spec sheet: trim size, margins, columns, leading, type roles, colour palette, openers, running heads, box families, and float behaviour. It also classifies every page as either flowing text or a composed page (boxes, labels, and maps placed at fixed coordinates). On Postext 1.35 or newer, it groups similar composed pages into shared page templates so the layout stays exact while text remains editable and translatable. On older versions, if more than a third of the book consists of composed pages, it pauses to ask whether you prioritise exact layout fidelity or editable, translatable text.
3. **Project scaffolding.** It creates `my-book/` along with a `build_preset.py` generator that stores the measured spec as constants and outputs `preset.json`.
4. **Content curation.** It runs the appropriate extractor to produce draft chapters, then edits them into idiomatic Postext Markdown—adding callouts, paragraph styles, parts, heading attributes for openers, `:ref` citations, and table or figure resources.
5. **Visual verification.** It lints the project and leaves `postext build --watch` running against the unpacked folder. After each tweak to a chapter or setting, it inspects the updated JPEG—repainted roughly a second later—iterating until page breaks, figures, and boxes match the source page by page. At each milestone it runs full validation (`postext check` and the linter), saving full PDF builds for print preflight rather than every preview cycle.
6. **Delivery.** It configures paper stock, binding, and covers for the Folio viewer and packages everything into `my-book.postext`.

To inspect the finished book, open it in the [Sandbox](https://postext.dev/en/sandbox.md) via **Books → New → Open a .postext file…**. The import loads the chapters and labels matching the Sandbox's active language. If you run Postext locally and want to browse a whole directory of projects, point `POSTEXT_PRIVATE_PRESETS_DIR` at that folder (see [Sandbox](Sandbox)).

### Loading the result from code

A `.postext` bundle is not limited to the Sandbox. From your own application, the `postext` package opens it with `openBundle`, composes the book with `buildBundle`, and renders pages to canvas, HTML, or PDF (see [Bundles](Programmatic-Usage-Bundles#bundles-postext-files)). You can feed a ported book straight into an automated pipeline—and whenever the output needs manual polish, export it back to a `.postext` file with `createBundle`, refine it visually in the Sandbox, and reload the updated bundle. The skill's headless `render.mjs` script accepts both packed `.postext` files and unpacked project folders.

## What to expect

- **Extractors draft; the agent curates.** Raw extraction is only a starting point. Plan for a careful chapter-by-chapter review pass against the original pages—that curation step is where publication-grade quality comes from.
- **All prose stays in Markdown.** Configuration defines design rules, while every word of the publication lives in chapter Markdown, making edits and translations straightforward. On Postext 1.35 or later, composed pages use templates whose frames pull content from chapter Markdown: boxes expand automatically for longer translations and push subsequent boxes down, and since 1.37 map annotations live in Markdown as labels. On older versions, fixed pages rely on pinned boxes, text-free background plates, and SVG figures with live labels. The agent's delivery report notes which strategy and Postext version it used. If Postext genuinely cannot express a layout without hard-coding prose into configuration, the agent stops, drafts an issue describing the gap, and checks with you—it never patches the engine for a single book.
- **One bundle for every language.** Translations live as parallel chapter sets inside the same `.postext` file, each with its own captions and figure labels, verified independently with `postext check`.
- **Licensing remains your decision.** The agent asks before copying images or fonts whose rights are unclear. Commercial or restricted fonts are flagged `redistributable: false` so exported bundles omit them.
- **Typographic fidelity where it counts.** The target is an authentic match on grid, typography, openers, boxes, figure placement, and overall page flow (within one page per chapter)—not byte-for-byte identical line endings.

## Where it lives

The skill source lives in the main repository at [`plugins/postext/skills/postext-port`](https://github.com/drnachio/postext/tree/main/plugins/postext/skills/postext-port). It distills every pattern encountered while building Postext's public and private Sandbox presets. If your port uncovers a layout case the skill does not yet handle, please open an issue or pull request so future ports benefit too.
