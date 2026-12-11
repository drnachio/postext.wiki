# Document format: inline formatting and formulas

> Inline markup and LaTeX math: emphasis, links, chips, character styles, highlights, small capitals, tab stops, vertical and East Asian marks, text direction, and mathematical formulas

*Generated from [`docs/document-format-inline-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/document-format-inline-en.mdx) (updated 2026-12-11). Read it on [postext.dev](https://postext.dev/en/docs/document-format-inline), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page explains the inline marks you place inside a line of text. You will see how to style words with bold, italic, small capitals, underlines, highlights, chips, links, and tab stops. It also covers specialized marks for Chinese and Japanese typesetting—such as ruby readings and inline commentary—and controls for switching text direction mid-sentence. The final section walks through writing inline and display mathematical formulas with LaTeX.

## Inline formatting

Inline markup works inside any text block—headings, paragraphs, blockquotes, and list items alike. Inside headings, it is governed by `headings.inlineMarks` (enabled by default): italic, bold, superscripts, subscripts, small capitals, and links render just as they do in body text, and an italic span inside an already-italic heading flips upright to preserve contrast. When `headings.inlineMarks` is off, those markers are stripped and the heading prints in its plain heading style—the legacy behavior retained for configurations saved by postext 1.4 or earlier whose headings contain markup (see [Configuration › Headings](Configuration-Headings#headings)). Custom heading designs using `{titleText}` always render plain text unless inline marks are enabled on that text element.

> **Figure: Inline formatting at a glance**
> Markdown beside its rendered result for bold, italic, bold italic, inline code and links.
>
> *Markdown on the left, rendered result on the right.*

| Markup | Syntax | Notes |
| --- | --- | --- |
| Bold | `**bold**` or `__bold__` | Set using `bodyText.boldFontWeight`. An optional `bodyText.boldColor` overrides the body text color for bold spans. |
| Italic | `*italic*` or `_italic_` | Set in the italic cut of the active font family, with an optional `bodyText.italicColor` override. Following CommonMark, underscores trigger emphasis only at word boundaries: underscores inside identifiers or filenames (`snake_case_name`, `SR_AIR_EN.pdf`) stay literal for both italic and `__bold__`. For intraword emphasis, use asterisks (`un*believ*able`). Because Chinese, Japanese, and Korean do not separate words with spaces, CJK characters do not block underscores: `中文_斜体_中文` and `中文__粗体__中文` render italic and bold. Unmatched `__` pairs never degrade into italic, so `foo__bar__baz` stays literal. |
| Bold italic | `***both***` or `___both___` | Combines bold weight and italic style. |
| Superscript | `^text^` | Set at 58% of the current text size and raised by one third of an em—ideal for exponents (`10^-8^`) and ion charges (`Na^+^`). The content must begin and end with a non-space character; lone carets in prose stay literal, as do emoticons like `^_^` and `^o^` (while ordinals like `n.^o^` and `1^o^` still render as superscripts). |
| Subscript | `~text~` | Set at 58% of the text size and lowered by 0.15 em so it clears the descender line—ideal for chemical formulas (`H~2~O`, `p<em>K</em>~a~`). A tilde between two digits denotes a range and stays literal (`3~5 days`, `需要3~5天`), as does one between two Chinese words (`周一~周五`, `北京~上海`); a subscript can still close before a Chinese character (`F~合~等于`). Combines freely with bold and italic (`**H~2~O**`). An adjacent subscript and superscript with nothing between them stack vertically like mathematical indices: `*T*~0~^2^` places the 2 directly above the 0 regardless of order, lowering the subscript to 0.25 em and occupying the width of the wider script. Put a space, letter, or invisible word joiner (U+2060) between them to set them sequentially instead. Stacked pairs never split across a line break; an overlong word breaks before the pair. |
| Strikethrough | `~~text~~` | Draws a horizontal line through the text without shifting spacing—useful for showing an old price beside a new one (`~~€ 165~~ € 129`). Requires two tildes on each side (a single pair is a subscript). See [Strikethrough](#strikethrough) below. |
| Underline | `:underline[text]` | Draws a rule beneath the text without shifting spacing—useful for emphasizing form instructions (`Please :underline[sign all pages].`). When `bodyText.plusUnderline` is enabled, `++text++` underlines as well. See [Underline](#underline) below. |
| Small caps | `:smallcaps[text]` | Sets lowercase letters as capitals at 70% of the text size—ideal for speaker names in plays or acronyms in running prose. Accepts nested and enclosing inline marks; see [Small capitals](#small-capitals). |
| Orientation in vertical text | `:tcy[12]`, `:upright[GDP]`, `:sideways[12]` | Controls glyph orientation in vertical typesetting: tate-chu-yoko (one upright horizontal cell), stacked upright letters, or a sideways rotated run. Ignored in horizontal text; see [Orientation in vertical text](#orientation-in-vertical-text). |
| Chinese marks | `:dots[不可]`, `:name[賈寶玉]`, `:book[石頭記]` | Emphasis dots (着重号), proper-name lines (专名号), and book-title marks (书名号: 《》 or a wavy line, per `cjk.bookTitleMark`). Underlying text stays intact for search and copy; see [Chinese marks, ruby and warichu](#chinese-marks-ruby-and-warichu). |
| Ruby | `:ruby[紅樓]{rt="hóng lóu"}` or `{紅樓\|hóng\|lóu}` | Places pinyin, furigana, or zhuyin readings above or beside base characters. The compact brace syntax activates only when the base contains Han, kana, or bopomofo characters, so expressions like `{x\|x>0}` remain literal text. |
| Warichu | `:warichu[note]{open="〔" close="〕"}` | Sets inline commentary in two half-size rows within the line (双行夹注), flowing smoothly across line and page breaks. |
| Japanese marks | `:sideline[見事]`, `:kunten[學]{okuri="ビテ"}` | Draws side lines (傍線) and classical kanbun marks (訓点: return marks and okurigana) beside characters while preserving the base text; see [Chinese marks, ruby and warichu](#chinese-marks-ruby-and-warichu). |
| Text direction | `:ltr[…]`, `:rtl[…]` | Wraps a phrase in a directional isolate—for example, an English title inside an Arabic paragraph or an Arabic phrase inside English prose. See [Text direction in the markup](#text-direction-in-the-markup). |
| Inline code | `` `code` `` | Strips the backticks and prints the inner characters literally, preventing `:ref{…}`, chips, math, links, or emphasis markers inside from being parsed—handy whenever you document markup syntax. Renders in the body face by default, or in your monospace code face as an unbreakable unit when `codeStyle.inline` is configured (see [Configuration › Code listings](Configuration-Styles#code-listings)). For multi-line snippets, use a [code block](Document-Format#code-blocks). |
| Escape | `\*`, `\_`, `\^`, `\~`, `` \` ``, `\$`, `\@`, `\[`, `\]`, `\!`, `\:`, `\\` | Prefix any markup delimiter with a backslash to print the literal character—such as a footnote asterisk (`\* pOH = −log [OH^−^]`), a literal caret, a currency dollar sign that should not start math, or a literal `@` that should not trigger a citation. Works in body text, chips, captions, table cells, and notes. (Up to postext 1.4, captions, cells, notes, and chips printed the backslash in `\$`.) Brackets, exclamation marks before brackets, directive colons, and backslashes can be escaped the same way; see [Authoring conventions](Document-Format#authoring-conventions). |
| No-break space | the character itself: U+00A0, U+202F, U+2007 | Binds adjacent words so a line never breaks between them—essential for numbers and units (37 °C), page references (p. 12), and thousands separators (225 000). No-break space (U+00A0), narrow no-break space (U+202F), and figure space (U+2007) all prevent breaks across body text, captions, table cells, boxes, and running heads, and keep fixed widths while justification stretches regular word spaces only. Because many fonts omit U+202F and U+2007, Postext synthesizes them consistently across canvas, HTML, and PDF as half a word space and one digit width respectively; U+00A0 is present in nearly every font and is the safest default. If a glued run exceeds the full line width, it breaks at its last no-break space rather than mid-word. Use a word joiner (U+2060) to glue characters with zero width. Leading and trailing no-break spaces are preserved as text in paragraphs, headings, and list items—only regular spaces and tabs are trimmed there (up to postext 1.107, no-break spaces were trimmed too). Always insert the Unicode character itself; HTML entities such as ` ` print literally. See [Where a line never breaks](Hyphenation-and-Justification#where-a-line-never-breaks). |
| Soft hyphen | the character itself: U+00AD | Marks an optional hyphenation point that prints a hyphen only when a line breaks there. Recognized strictly between two letters or digits, including supplementary Unicode characters (such as 𝒜 or CJK Extension Han characters). Adding a soft hyphen disables automatic dictionary hyphenation for that word, making your soft hyphens its only allowed breaks; placing one before the first letter prevents that occurrence from hyphenating at all. Next to brackets, quotes, or punctuation it has no effect. See [Where a line never breaks](Hyphenation-and-Justification#where-a-line-never-breaks). |
| Link | `[text](https://…)` | Renders the link text identically to unlinked prose while making it interactive in HTML and PDF outputs. See [Links](#links). |
| Image | `![alt](src)` | An image inside a line of text is **stripped** and raises a `gfmInlineImage` warning. An image alone on its line becomes a picture resource when it names a picture of the book (see [Images on their own line](Document-Format#images-on-their-own-line)); to control its placement, declare it in `PostextContent.resources` and cite it with `:ref`. |
| Chip | `:chip[text]` | Draws a boxed, indivisible run of text inline—great for word banks, keyboard shortcuts, and tags. Styled via `chipStyles`; see [Inline chips](#inline-chips). |
| Highlight | `:mark[text]` | Paints a tinted band behind normal flowing text that breaks, hyphenates, and justifies naturally. Styled via `markStyles`; see [Highlight marks](#highlight-marks). |
| Character style | `:span[some words]{style="id"}` | Applies a named entry from `characterStyles`—customizing font family, size, color, tracking, capitalization, or an associated highlight style. Unlike a chip, it flows, wraps, and hyphenates with surrounding prose. See [Character styles](#character-styles). |
| Tab | `:tab`, `:tab{at=120mm align=end leader="."}` | Advances subsequent text to the next tab stop—either defined in the paragraph style or inline via attributes. Literal tab characters act as tabs only when the style defines tab stops. See [Tabs and tab stops](#tabs-and-tab-stops). |
| Inline math | `$…$` | Embeds a LaTeX expression inline (for example, `$e^{i\pi}+1=0$`), typeset with MathJax as crisp vector paths on every backend. Use `\\$` for a literal dollar sign. Scaling, display blocks (`$$ … $$`), and error handling are detailed under [Mathematical formulas](#mathematical-formulas). |

Marks that link or point elsewhere are covered alongside their targets: footnote markers `[^id]` in [Footnotes](Document-Format-Notes-and-References#footnotes); `:ref{…}`, `:anchor{#id}`, `[text]{#id}`, and pandoc-crossref's `@sec:…` in [Cross-references and anchors](Document-Format-Notes-and-References#cross-references-and-anchors); citations `[@key]` and `@key` in [Citing](Document-Format-Notes-and-References#citing); and index marks `:index[…]` in [Index marks](Document-Format-Notes-and-References#index-marks). Color swatches (`:swatch{color="…"}`) appear alongside table fills in [Resources](Document-Format-Resources#resources), and forced line breaks inside paragraphs are covered in [Line breaks](Document-Format-Directives#line-breaks).

### Links

Adding a Markdown link `[text](url)` never perturbs your typography: the visible words keep the exact same line breaks, spacing, and color they would have without the link, while carrying the destination URL to interactive outputs:

- **HTML** (`renderToHtml`): wraps each linked run on a line in `<a href="…" rel="noopener noreferrer">`, inheriting the surrounding text color with no underline.
- **PDF** (`postext-pdf`): emits a clickable URI link annotation for each linked run on a line. In tagged PDFs, it becomes a semantic `Link` structure element containing the linked text.
- **Canvas**: renders as plain text, since a static bitmap has no clickable surface.

```markdown
Read the [configuration guide](https://postext.dev/en/docs/configuration "Configuration")
or write to [the team](mailto:team@example.com).
```

- **Titles and angle brackets.** Optional link titles (`[text](https://example.com "Title")`) are parsed and ignored. Wrapping a destination in angle brackets allows spaces, which are encoded as `%20` (`[text](<https://example.com/a b>)`).
- **Allowed URL schemes.** Only safe targets become active links: `http:`, `https:`, `mailto:`, `tel:`, `ftp:`, and relative URLs (`../guide`, `#top`). Unsafe schemes (`javascript:`, `data:`, `file:`, and others) render the visible words as plain text with no link. PDF annotations link absolute URLs only.
- **Parentheses and escaping.** Balanced parentheses inside URLs work just as in CommonMark: `[photo](https://commons.wikimedia.org/wiki/File:Bike_(Unsplash).jpg)` captures the entire URL. Backslashes escape individual characters (`\(`, `\_`). If parentheses are unbalanced, the URL terminates at the first `)` and no link is created—percent-encode lone parentheses as `%28` or `%29`. Spaces also terminate a URL unless it is wrapped in angle brackets.
- **Adjacent punctuation.** Punctuation attached directly to the link shares its clickable box: in `see [the site](https://example.com).`, the trailing period is part of the link target.
- **Emphasis.** Links can contain bold or italic spans (`[**bold** words](…)`) and can sit inside emphasis (`**[words](…)**`).
- **Where links work.** Paragraphs, list items, blockquotes, callouts, captions, notes, table cells, and headings (when `headings.inlineMarks` is enabled, the default). Running heads, PDF outlines, table-of-contents entries derived from headings, and `:chip[…]` labels keep the plain text without the link.
- **Reference links and autolinks.** Reference-style links (`[text][id]` with a `[id]: url` definition line) and autolinks (`<https://…>`) become ordinary links since postext 1.119 (see [Reference links and autolinks](Document-Format#reference-links-and-autolinks)); under `markdown.compat: 'none'` they print as written.

In the VDT, each linked segment carries its target on `VDTLineSegment.href`. Internally, the parser stores links as character ranges in `InlineSpan.links` without splitting spans—which guarantees that adding or removing a link can never alter line breaking.

To make running headers, footers, page numbers (such as `#toc`), or figures clickable without inline text links, set `link` on design elements or on image resources (see [Headers & footers › Clickable links](Configuration-Headers-and-Footers#clickable-links) and [Resources](Document-Format-Resources)).

### Inline chips

`:chip[text]` wraps a short phrase in a rounded, tinted badge that travels inside the line—ideal for textbook word banks, classification exercises, keyboard shortcuts, or metadata tags. Append `{style="key"}` to select a named style from `chipStyles` (see the configuration reference). If you omit `style` or pass an unknown ID, Postext falls back to the first configured chip style (or a built-in default `chip` style when none are configured; the Sandbox flags unknown IDs as warnings).

```markdown
Classify: :chip[battery] :chip[cable] :chip[switch] :chip[bulb]

Press :chip[Ctrl]{style="key"} + :chip[C]{style="key"} to copy.
```

- **Indivisible unit.** A chip never wraps or hyphenates internally; lines break only at spaces outside the chip. A chip wider than the column overflows rather than splitting.
- **Width and spacing.** A chip's horizontal advance equals its text width plus left and right padding and border width. Justification stretches only regular word spaces outside the chip. The style's `gap` sets the minimum breathing room between a chip and an adjacent word or neighboring chip across a space, expanding narrow spaces when needed (ignored at line edges and before attached punctuation like `:chip[a],`).
- **Baseline-safe height.** The box spans 0.8 em above and 0.25 em below the baseline at the chip's font size, plus vertical padding and border. Because vertical padding paints outside the line box, chips never disturb your baseline grid. If a chip is taller than the line pitch and collides with a chip on an adjacent line, the Sandbox warns (`"Chips touch the next line"`) so you can trim padding, stroke width, or font size.
- **Rich text and dotted tracing.** Chips accept inner inline marks (`:chip[**bold** word]`, `:chip[x^2^]`) and outer emphasis (`**:chip[a]**`), and styles can specify font family, size, color, bold, and italic. Escape a literal closing bracket with `\]`. Cross-references, color swatches, and math stay literal inside chips, while `\$` prints a dollar sign (up to postext 1.4, it printed the backslash as well). A chip style with `dotted` enabled draws letterforms as traceable dots for early-learner worksheets; disabling fill, outline, and padding turns it into a bare dotted word inline: `:chip[cat]{style="dots"}` (see [Chip styles](Configuration-Styles#chip-styles)).
- **Blank boxes.** A chip containing only spaces (`:chip[ ]`, including no-break spaces) paints an empty box—perfect for fill-in-the-blank answers or end marks—whose width comes from horizontal padding and outline and whose height matches a text chip. Control the width with `paddingX` (`:chip[ ]{style="blank"}`). A completely empty `:chip[]` is left as literal text.
- **Where chips work.** Paragraphs, list items, blockquotes, callouts, table cells, captions, notes, and headings (`## :chip[///]{style="mark"} Title`, since postext 1.52). Table-of-contents rows, running heads, PDF bookmarks, and EPUB navigation strip the chip and keep the plain title. Chapter openers and custom heading designs that render `{titleText}` paint chips too whenever inline marks are active (`inlineMarks: true`, as on the default opener), using the document's chip styles at the element's size.
- **Accessible text in every output.** Canvas, HTML, and PDF draw the box while keeping the words as genuine text—selectable in HTML and extractable in reading order in PDF (tagged PDFs mark the box itself as a layout artifact so screen readers read the words seamlessly as part of the paragraph).

Add a `field` attribute to turn a chip into an interactive fillable form field in PDF output (see [PDF output › Form fields](Programmatic-Usage-PDF#form-fields)).

### Character styles

When you want a recurring typographic role inside running prose—such as drug names, UI labels, or technical terms—without boxing the words like a chip, use `:span[some words]{style="id"}`. It applies the matching entry from `characterStyles` (see [Configuration › Character styles](Configuration-Styles#character-styles)), letting you control font family, size, weight, color, tracking, capitalization, and an optional highlight band or rule.

```markdown
The :span[first line of treatment]{style="marker"} is :span[metformin]{style="drug"}.

A :span[run with **bold** and a :span[nested style]{style="accent"}]{style="marker"} inside.
```

- **Flows naturally with the line.** Unlike a chip, styled words break across lines, hyphenate, and justify just like ordinary text. If the style includes a background band or rule, it continues seamlessly across spaces inside the run without bleeding into outer spaces, and splits cleanly across wrapped lines.
- **Syntax and escaping.** Specify the style with `style="drug"` or unquoted `style=drug`. Omitting `style` or naming an unknown ID sets the text plain (and raises an `unknownCharacterStyle` warning for unknown IDs). Use `\]` for a literal closing bracket. Note that `[words]|id|` is not valid Postext syntax and prints verbatim.
- **Nesting.** Spans accept standard inline markup and nested `:span` directives, with the innermost style taking precedence.
- **Where character styles work.** Paragraphs, list items, blockquotes, callouts, footnotes, captions, notes, table cells, and headings while `headings.inlineMarks` is on (when off, the text prints plain).
- **Clean plain text.** Search, tables of contents, running heads, and index anchors see only the underlying words. Even when a character style transforms text to uppercase, copying from the PDF preserves the original casing as typed.
- **One tool per job.** Use `:underline[…]` for standalone underlines, `~~…~~` for strikethroughs, and `:mark[…]` for standalone highlights. When a character style adds a band or rule via its `mark` property, it reuses the exact same highlight-style engine as `:mark[…]`.

### Highlight marks

`:mark[text]` paints a tinted highlighter band behind words—just like key phrases in a study guide or textbook—without turning them into a rigid box. Marked words break across lines, hyphenate, and justify normally while the band tracks each wrapped fragment. Pass `{style="key"}` to choose a style from `markStyles`; omitting `style` or passing an unknown ID falls back to the first style (or a built-in pale yellow `mark` style when none are configured; the Sandbox flags unknown IDs).

```markdown
The sun warms the sea and :mark[water rises into the air as vapour, where it cools and forms clouds].

- :mark[Evaporation]{style="key"}: water turns into vapour.
```

- **Clean line-break geometry.** Multi-word highlights wrap freely across lines, painting a separate band on each line. By default, horizontal padding and rounded corners appear only at the true opening and closing ends of the phrase; intermediate break edges stay crisp and square. Set `decorationBreak: 'clone'` on the mark style to give every wrapped line its own padded, rounded band—great for multi-line headings set on colored ribbons.
- **Zero layout shift.** The band sits behind the glyphs (0.8 em above to 0.25 em below the baseline, expanded by vertical padding), and its horizontal padding tucks into adjacent word spaces. Line breaks never move, so adding highlights to a finished book never causes repagination.
- **Nested markup and punctuation.** Marked text accepts inner inline marks (`:mark[the **key** word]`), links, chips, and cross-references, supports nested brackets (`:mark[see [the map]]`), escapes literal brackets with `\]`, and can span soft line breaks in the source. Trailing punctuation outside the brackets (`:mark[land].`) stays outside the band, though a style's text color applies to the entire word carrying it. Nested `:mark` directives flatten to plain text.
- **Where highlights work.** Paragraphs, inline headings, list items, blockquotes, callouts, footnotes, table cells, captions, and notes—across LTR, RTL, Chinese, and Japanese layouts. Canvas, PDF, and HTML all render the band (tagged PDFs mark it as a layout artifact so the words remain cleanly in the paragraph). Custom heading designs such as chapter openers omit the band. In vertical writing mode, the band runs vertically down the column with the characters, including in the HTML viewer.

### Strikethrough

`~~text~~` draws a crisp horizontal rule through deleted or superseded text—for example, striking an old price beside a sale price or showing editorial deletions—using standard GitHub Flavored Markdown syntax.

```markdown
Widget A: ~~€ 165~~ € 129.

The meeting moves ~~to Tuesday~~ to Thursday.
```

- **Syntax.** Wrap the phrase in exactly two tildes on each side, with neither a space nor a tilde touching the inner edges. Single tildes continue to produce subscripts (`H~2~O`), even inside struck text (`~~H~2~O~~`). Escape literal double tildes as `\~\~`. Struck spans accept inner inline marks, links, chips, and cross-references, and may cross a soft line break in the source (but not a blank line).
- **Zero layout shift.** The line paints over the glyphs without altering line breaks. Wrapped runs receive a strike rule on each line, adjacent struck runs keep separate rules, and trailing punctuation outside the tildes (`~~165~~.`) stays unstruck.
- **Font-authentic positioning.** Rather than guessing, Postext reads each font's own `yStrikeoutPosition` and `yStrikeoutSize` metrics from its OS/2 table (whenever font files are supplied via `prepareFonts`, the layout worker, or the CLI) and paints the rule in the text's color—adjusting seamlessly per font face if a bold word or secondary typeface sits inside the run. When font tables are unavailable or omit strikeout metrics, it defaults to 0.28 em above the baseline (roughly mid-x-height) and 0.05 em thick. In Chinese and Japanese text—and on vertical pages—the line centers along the character axis. Inner superscripts and subscripts do not deflect the line.
- **Where strikethrough works.** Paragraphs, headings (when `headings.inlineMarks` is enabled), list items, blockquotes, callouts, footnotes, table cells, captions, notes, and inside chips (`:chip[~~old~~ new]`, or `~~:chip[old]~~` to strike the chip's label). Canvas, PDF, and HTML draw the rule from layout coordinates; tagged PDFs mark it as a layout artifact while keeping the underlying text extractable. HTML and reflowable EPUB also wrap the words in `<s>`, and Word export applies native strikethrough. Completed task-list items use their own setting (`taskCompletedStrikethrough`).

### Underline

`:underline[text]` places a clean rule beneath important phrases—such as mandatory instructions on a form or key deadlines in a letter.

```markdown
Please :underline[sign all pages] and return the form.

The offer is valid :underline[until 30 June].
```

- **Syntax.** Everything inside the brackets is underlined, including nested inline marks, links, chips, and cross-references (`:underline[**now**, with [the form](https://example.org)]`). Spans may cross a soft line break in the source, cannot cross a blank line, and cannot be empty. Use `\]` for a literal closing bracket; inside inline code, the directive stays literal.
- **The `++text++` shorthand.** Enabling `bodyText.plusUnderline` (see [Body text](Configuration-Text#body-text)) activates Pandoc / `markdown-it-ins` syntax so `++text++` also underlines. It is off by default so plus signs remain literal text. When enabled, any pair of double plus signs around non-space, non-plus text creates an underline—so `use ++i rather than i++ here` underlines `i rather than i`, and `C++-Kurs und C++-Buch` underlines `-Kurs und C`. Escape literal pairs as `\+\+` (or `\++`) wherever another `++` follows in the same paragraph. A `++` followed by a space never opens a span (`C++ and`, `1 ++ 2`), and inline code and code blocks are never affected. The Sandbox editor highlights `++text++` only while the setting is enabled.
- **Zero layout shift.** Like strikethrough, underlines never shift line breaks. Multi-line spans receive a rule on each line, and punctuation glued outside the brackets (`:underline[Friday].`) stays un-underlined.
- **Font-authentic positioning.** Postext reads `underlinePosition` and `underlineThickness` from each font's `post` table (using the same font files as strikethrough) and draws the rule in the text's color per face. Without font table metrics, it falls back to 0.12 em below the baseline and 0.05 em thick. In Chinese and Japanese text, `:underline[…]` automatically renders as a solid side line (`:sideline[…]`) in its standard position (below characters horizontally, to their right vertically). Combining strikethrough and underline (`~~:underline[text]~~`) draws both lines cleanly.
- **Interaction with link underlines.** When `links.style` underlines links, `:underline[[the form](https://example.org)]` avoids double-underlining by yielding to the link style in outputs where link underlining applies, while drawing the regular underline in other outputs.
- **Where underlines work.** Everywhere strikethrough works, including chip labels (`:chip[:underline[new]]`). Canvas, PDF, and HTML draw the exact positioned rule; tagged PDFs mark it as a layout artifact; HTML and reflowable EPUB wrap the words in `<u>`; and Word export applies native underlining.

### Small capitals

`:smallcaps[text]` sets text in small capitals—a classic typographic device for character names in plays, acronyms in running prose, or opening lead-ins at the start of a chapter. Lowercase letters render as uppercase glyphs scaled to 70% of the current size, while capitals, numerals, and punctuation remain full height—so `:smallcaps[Hamlet]` sets a full-height H followed by small-capital AMLET.

```markdown
Enter :smallcaps[Hamlet] and :smallcaps[Horatio], reading.

The :smallcaps[unesco] report and the :smallcaps[who] guidelines.
```

- **Consistent across every backend.** Postext synthesizes small capitals directly from the font's uppercase glyphs across canvas, HTML, and PDF so text metrics and line breaks match identically everywhere. OpenType true small caps (`smcp`) are not invoked automatically; if you prefer true drawn small caps, assign a dedicated small-caps family (such as a font ending in "SC") through a paragraph or character style.
- **Nested markup.** Accepts inner inline marks (`:smallcaps[**Ophelia**]`) and enclosing emphasis (`*:smallcaps[Act I]*`); escape a closing bracket with `\]`. Cross-references and chips inside inherit small capitals (with references staying single clickable links in HTML and PDF), while math formulas are unaffected.
- **Hyphenation.** Words wrap and hyphenate normally, with the hyphenation dictionary reading each word in its original case.
- **Where small capitals work.** Paragraphs, list items, blockquotes, callouts, table cells, captions, notes, and headings while `headings.inlineMarks` is enabled (when off, the directive is stripped and the heading prints as typed).
- **Whole paragraphs.** To set an entire paragraph or callout body in small capitals, enable `smallCaps: true` on its paragraph or callout style (see [Paragraph styles](Configuration-Styles#paragraph-styles)).
- **Copied text.** Because letters are emitted in their painted uppercase form across canvas, HTML, and PDF, copying `:smallcaps[Hamlet]` yields `"HAMLET"`.

### Tabs and tab stops

Tab stops align text to exact horizontal positions on the line—perfect for restaurant menus with dotted leaders leading to flush-right prices, cast lists pairing roles with actors, or exam papers setting point values at the outer margin. Insert `:tab` wherever a jump occurs; surrounding spaces are absorbed automatically.

You can define reusable stops in your configuration—via `bodyText.tabStops` for all paragraphs, list items, and blockquotes, `tabStops` on a paragraph style inside `:::paragraphs`, or `body.tabStops` on a callout style (see [Configuration › Tab stops](Configuration-Text#tab-stops)). Here is a menu whose prices align flush to the end of the line behind dotted leaders:

```ts
paragraphStyles: [
  { id: 'menu', firstLineIndent: { value: 0, unit: 'em' }, tabStops: [{ position: 'end', align: 'end', leader: '. ' }] },
],
```

```markdown
:::paragraphs{style="menu"}
Onion soup :tab 8.50

Grilled sea bream with fennel and lemon :tab 21.00
:::
```

For one-off alignments—such as a fill-in rule to the end of a form line, or a single decimal-aligned total—pass stop attributes directly on `:tab{…}` without needing a custom style:

```markdown
Name and surname :tab{at=end leader=rule}

Total due :tab{at=80% align=decimal} 1,234.50
```

| Attribute | Meaning |
| --- | --- |
| `at` | Stop position measured from the start edge of the measure: a length (`120mm`, `4cm`, `2em`; bare numbers are in points), `end` for the far edge of the measure, or a percentage (`60%`). If omitted, `:tab{…}` advances through the style's configured stops just like bare `:tab`. |
| `align` | `start` (default): following text begins at the stop. `end`: following text (up to the next tab or paragraph end) ends flush at the stop. `center`: centers the run over the stop. `decimal`: aligns the run's decimal separator on the stop (runs without one end flush at the stop). |
| `leader` | Short text repeated across the gap before the stop—such as `"."`, `". "`, `"·"`, `"_"`, or `"-"`—set in the paragraph's font and color. Use `rule` to draw a continuous baseline rule for form blanks. Default: none. |
| `gap` | Clearance kept between the leader and adjacent text on either side. Default: `0.5em` of the paragraph size (bare numbers are in points). |
| `decimal` | Character a `decimal` stop aligns on. Defaults to the document language's separator: `.` in English, Chinese, Japanese, and Arabic; `,` in Spanish, Catalan, Portuguese, French, German, and others. |

- **Advancing between stops.** Each `:tab` jumps to the first stop past the current horizontal position, considering only stops after the one consumed by the previous tab on that line—so the second tab naturally targets the second stop. Once past the last explicit stop, `tabInterval` generates repeating stops across the measure; without `tabInterval`, an extra tab collapses to a regular word space.
- **Literal tab characters.** A raw tab character (`U+0009`) acts as a tab stop only inside paragraphs whose style defines `tabStops` or `tabInterval`. Everywhere else it collapses to a regular space, keeping legacy documents that used tabs for spacing intact. Consecutive tab characters advance across multiple stops. Because leading whitespace on a source line is trimmed, write `:tab` explicitly when you want a line to begin at a tab stop.
- **When `:tab` stays literal.** `:tab` followed immediately by a letter (`3:table`), as well as `:tab` inside inline code, math formulas, link URLs, or directive attributes, prints literally.
- **Where tabs work.** Paragraphs, list items, blockquotes, callout boxes, and `:::paragraphs` groups. Headings, captions, table cells, and design text (openers, running heads) do not support tab stops.
- **Overflow past the stop.** If text preceding a tab has already crossed every remaining stop on the line, an `end`, `center`, or `decimal` stop pulls the last word before the tab onto the next line along with the tabbed run—narrowing the first line much like a long table-of-contents title wraps to keep its page number aligned. A `start` stop breaks immediately before the tab so the tabbed text starts at the stop on the new line. A tab at the very start of a line with no reachable stop occupies zero width.
- **Leaders.** Leaders fill the space up to the stop and align flush to its right edge so dot columns stay vertically crisp across lines regardless of leading text width. `gap` keeps breathing room on both sides (omitted at line starts or when nothing follows). A leader renders only when at least three repetitions fit; narrower gaps stay blank, matching table-of-contents conventions.
- **Line breaking and writing direction.** Paragraphs containing tabs are composed line by line rather than with Knuth–Plass. In justified paragraphs, only spaces after a line's final tab stretch, and the last line stays flush (see [Justification › Tabbed lines](Hyphenation-and-Justification#tabbed-lines)). Centered or right-aligned paragraphs measure tabbed lines from the start edge so stop coordinates stay meaningful. In right-to-left text, stops measure from the right margin with `end` at the left (see [Arabic layout](Arabic-Layout#contents-and-index)). In vertical text, tabs become word spaces and `:tab` emits a `tabInVerticalText` warning.
- **Outputs and plain text.** Plain text preserves a `\t` character at each tab while omitting leaders from copy, search, and source maps. Canvas, the HTML viewer, and fixed-layout EPUB draw leaders visually (hidden from screen readers in HTML), and tagged PDFs mark them as layout artifacts so extracted text reads cleanly as `Onion soup 8.50`. In reflowable EPUB, each tabbed line renders as a flex-like row where `end`, `center`, `decimal`, or leader stops push the trailing segment to the far edge (using a dotted or solid border for leaders) and `start` stops preserve the preceding column's printed width. Word export writes native Word tabs, and Word import maps body-text tabs back to `:tab` with their configured stop positions (see [Sandbox › Word documents](Sandbox-Books-Word-and-Saving#word-documents)).

### Orientation in vertical text

In vertical layout (`layout.writingMode: 'vertical-rl'`), Chinese and Japanese characters stand upright down the column, Latin words and long numbers rotate sideways along the reading axis, and short numbers of up to two digits automatically set upright in a single horizontal cell unless they sit inside a Latin phrase (see [Configuration › Numbers in vertical text](Configuration-East-Asian-Typography#numbers-in-vertical-text)). Three inline directives let you override orientation explicitly:

```markdown
第:tcy[120]回，:upright[GDP]增長:sideways[12]倍。
```

- **`:tcy[…]` (tate-chu-yoko, 縱中橫)** sets a short run horizontally inside a single 1 em upright cell, condensing slightly if wider—ideal for `:tcy[120]`, `:tcy[3.0]`, or `:tcy[A+]`. Up to about four characters remain comfortable to read.
- **`:upright[…]`** stands each character upright in its own vertical cell with Latin letters centered—ideal for acronyms read letter by letter down the column. Lines never break inside it.
- **`:sideways[…]`** rotates the entire run along the vertical line, including CJK characters or two-digit numbers you intentionally want turned on their side.
- **Nesting and horizontal mode.** All three directives preserve their underlying text, accept inner inline marks (`:tcy[**12**]`), links (`:sideways[[iPhone](https://…)]`), and nested orientation directives (innermost wins, so `:tcy[:upright[AB]]` sets A and B upright). Use `\]` for a literal closing bracket. In horizontal text, all three are transparent no-ops.
- **Special inline objects.** Cross-references, footnote markers, formulas, chips, and color swatches keep their own rules inside orientation spans: `:sideways[iPhone[^1]]` rotates *iPhone* while leaving the footnote marker upright, and a cross-reference number follows `cjk.uprightDigits` like any short numeral.
- **Design text elements.** Vertical design text elements with `inlineMarks: true` honor these directives as well (see [Configuration › Vertical text elements](Configuration-Headers-and-Footers#vertical-text-elements)).
- **Spacing and line breaking.** Both a `:tcy` cell and each `:upright` character behave like CJK ideographs for breaking and justification, and never trigger automatic Han–Latin spacing beside them.

### Chinese marks, ruby and warichu

Traditional Chinese and Japanese publishing marks emphasis between lines rather than with italic or underlining, annotates difficult characters with phonetic readings, and folds inline commentary right into the line. Postext provides seven inline directives for these traditions—see [Chinese layout](Chinese-Layout) and [Japanese layout](Japanese-Layout) for their typographic background. Every directive keeps its base text intact for search, tables of contents, index anchors, and copy-paste, and composes cleanly inside and around other inline markup (escape literal closing brackets with `\]`).

```markdown
此事:dots[不可]輕忽。:name[賈寶玉]與:name[林黛玉]讀:book[西廂記]。

{滿紙|mǎn|zhǐ}荒唐言，:ruby[一把]{rt="yì bǎ"}辛酸淚！:ruby[都]{rt="ㄉㄡ"}云作者痴。

寶玉:warichu[甲戌側批：此是第一首標題詩。]{open="〔" close="〕"}道：……

{東京|とう|きょう}の:ruby[紫陽花]{rt="あじさい"}は*とんと*:sideline[見事]だ。:book[こころ]を読む。

:kunten[學]{okuri="ビテ"}而:kunten[時]{okuri="ニ"}:kunten[習]{kaeri="二" okuri="フ"}:kunten[之]{kaeri="一" okuri="ヲ"}。
```

- **`:dots[text]`** places an emphasis mark (着重号) under each character in horizontal text or to its right in vertical text, skipping punctuation and spaces. Customize with `style="dot|circle|sesame"` (default `dot`), `fill="open"` for hollow shapes, and `pos="over|under"` to flip sides. Under `cjk.emphasis: 'dots'` (the default for Chinese and Japanese documents), standard Markdown `*…*` automatically applies emphasis dots to CJK characters while keeping Latin words italic. Omitted attributes inherit `cjk.emphasisMark` (dots below in Chinese; sesame marks above/right in Japanese).
- **`:name[text]`** draws the proper-name line (专名号) beneath horizontal text or to the left of vertical text. **`:book[text]`** marks book titles (书名号) according to `cjk.bookTitleMark`: guillemet brackets `《》` (nesting `〈〉`), the wavy underline traditional in classical and Taiwan editions, or nothing—defaulting to brackets on the mainland and in Japan, and a wavy line in Taiwan and Hong Kong. Japanese documents use `『』` and nested `「」` (`cjk.bookTitleBrackets`). A single Markdown source can thus render both a modern mainland edition and a traditional edition simply by switching configuration. Adjacent names or titles automatically keep a slight break between their lines.
- **`:ruby[base]{rt="…"}`** attaches phonetic readings above the base (pinyin or furigana) or to the right of each character (zhuyin, automatic for bopomofo). When the number of readings—split on spaces or `|`—matches the character count, each character gets its own reading and lines can break between characters (mono ruby). Passing `group` (or supplying a mismatched count) centers a single unbreakable reading over the entire base. Use `pos="over|under|right"` to choose placement, `mode=mono|group|jukugo` to control distribution (`mode=group` equals `group`), and `align=center|jis|start` to align short readings.
  - **Compact syntax:** `{紅樓|hóng|lóu}` (per character) and `{紅樓|hónglóu}` (group) work identically whenever the base contains Han, kana, or bopomofo characters outside math, code, and attributes—leaving math-like `{x|x>0}` untouched. Escape with `{紅|hóng}` or `{紅\|hóng}` to print literal braces.
  - **Edge alignment and Japanese jukugo ruby:** Bases at the start or end of a line flush-align together with their ruby. In Japanese documents, multi-character per-character ruby (`{東京|とう|きょう}` or `rt="とう|きょう"`) defaults to *jukugo ruby*: readings belong to each character, may overhang neighboring kanji in the word, allow line breaks between characters, and follow `cjk.ruby.align` and `cjk.ruby.overhang`. A single reading (`{紫陽花|あじさい}`, like Aozora's `《》`) renders as group ruby; pass `mode=mono` to prevent overhang across characters.
- **`:sideline[text]`** draws a continuous side line (傍線) along the text—including spaces and punctuation—below horizontal lines or to the right of vertical columns. Configure with `style="solid|double|wavy|dotted"` (default `solid`) and `pos="over|under"` (where `over` is right and `under` is left in vertical mode; `position=` is accepted as an alias). Works in any script, including English.
- **`:warichu[note]`** sets inline commentary (双行夹注) in two half-size sub-lines inside the current line, reading top-to-bottom horizontally (or right-to-left vertically). Long notes fill the remaining measure and flow seamlessly onto the next line, column, or page, keeping at least `cjk.warichu.minChars` (default 2) characters on each side of a break. Wrap with full-size brackets via `open` and `close`, or configure default size, color, and brackets in `cjk.warichu` (default `（）` in Japanese documents). Latin warichu breaks cleanly at word boundaries.
- **`:kunten[字]{kaeri="…" okuri="…" tate}`** attaches classical kanbun reading marks (訓点) to the final character inside the brackets: `kaeri` sets return marks (`レ`, `一 二 三`, `上 中 下`, `甲 乙 丙`, `天 地 人`, plus combinations `一レ`, `上レ`, `甲レ`, `天レ`; dedicated Unicode points `㆑ ㆒ …` work identically), `okuri` sets okurigana (stripping Aozora parentheses like `（ヲ）`), and the boolean flag `tate` adds a connecting tatesen bar to the next character. Character order never changes; marks render at half size per `cjk.kunten`, and copied text yields `學ビテ而時ニ習フ之ヲ` (preserving okurigana while omitting return marks). Ruby nests cleanly inside for double-read characters: `:kunten[:ruby[未]{rt="ザル" pos=under}]{kaeri="レ" okuri="ダ"}`.

**Preserving the baseline grid.** All East Asian marks and readings sit inside the line's leading so your baseline pitch never wobbles. When a paragraph's leading is too tight to accommodate them—or when marks beneath one line collide with ruby above the next, even across consecutive paragraphs—Postext emits `cjkMarksExceedLeading`, `rubyExceedsLeading`, or `kuntenExceedsLeading` warnings; simply give annotated passages a paragraph style with more generous leading. Marks, ruby, and warichu render across paragraphs, headings, list items, blockquotes, boxes, captions, table cells, and notes (all checked for leading clearance), while running heads and custom designs omit them. Under `cjk.bookTitleMark: 'brackets'`, title brackets `《》` behave as real text punctuation and stay visible in captions, cells, notes, contents rows, PDF bookmarks, and index entries. See [Configuration › Marks, ruby and warichu](Configuration-East-Asian-Typography#marks-ruby-and-warichu).

### Text direction in the markup

A document inherits its base writing direction from `locale` (right to left for Arabic, Persian, Urdu, and Hebrew, or as overridden by `direction`). When a multilingual book mixes scripts—an English quote inside an Arabic chapter, or an Arabic phrase inside an English book—you can switch direction at either the block or inline level:

- **Blocks and containers (`{dir=ltr}` / `{dir=rtl}`).** Add `{dir=ltr}` or `{dir=rtl}` to any heading or container: `# Introduction {dir=ltr}`, `:::paragraphs{dir=ltr}`, or `:::callout{dir=rtl}`. Every nested block inherits that direction until an inner container or heading overrides it. Because plain paragraphs, lists, and blockquotes cannot carry attributes directly, wrap them in `:::paragraphs{dir=…}`. Unrecognized values are ignored. Pairing `lang` on a container (`:::paragraphs{dir=ltr lang=en}`) switches both language and direction: ordered lists use that language's numerals and text hyphenates with that language's dictionary (since postext 1.82; see [Words kept whole](Configuration-Hyphenation-and-Language#words-kept-whole)).
- **Inline runs (`:ltr[…]` / `:rtl[…]`).** Wrap short phrases in `:ltr[…]` or `:rtl[…]` to isolate them cleanly using Unicode Bidirectional Algorithm isolates (`LRI…PDI` and `RLI…PDI`): the phrase orders internally while appearing as a single neutral character to the surrounding sentence. Adding `{lang=…}` tags the run's language in HTML and PDF and selects its hyphenation dictionary (since postext 1.82). Footnote markers, `:ref` links, and formulas stay inside the isolate, and isolates nest freely.

```markdown
:::paragraphs{dir=ltr}
The opening of the *Nights* in Lane's translation.
:::

ترجمها :ltr[Edward William Lane]{lang=en} سنة ١٨٣٩.
```

Blocks set opposite the document's base direction flip their start edge automatically: first-line indents, list markers, and the ragged end of the last line all align to the block's own reading edge. Always use an inline isolate when a foreign title ends in neutral punctuation—such as a period or closing parenthesis—that would otherwise jump to the wrong side under bidirectional reordering. Raw Unicode directional controls (`U+2066–2069`, `U+202A–202E`, `U+200E`, `U+200F`, `U+061C`) are honored too, and the Sandbox editor automatically sets each line's editing direction from its first strong letter. See [Arabic layout](Arabic-Layout#direction-and-the-bidirectional-algorithm).

## Mathematical formulas

Mathematical typesetting is built directly into Postext's document format. Write `$…$` for inline math and `$$…$$` for display equations; Postext renders every expression with [MathJax](https://www.mathjax.org/) into pure SVG vector paths. Because the same vector outlines drive canvas, HTML, and PDF alike, on-screen previews match print output pixel for pixel and PDF equations stay razor-sharp at any magnification.

- **Inline math (`$…$`).** Works inside any text block (paragraphs, headings, blockquotes, and list items). Each expression enters the line as an indivisible box that Knuth–Plass treats like a single unbreakable word. If a tall inline formula would collide with neighboring lines, Postext scales it down uniformly to protect the baseline grid—for tall integrals, matrices, or stacked fractions, prefer display mode.
- **Display math (`$$…$$`).** Write either on a single line (`$$\int_0^1 x^2\,dx$$`) or fenced across multiple lines with `$$` on its own opening and closing lines. Display equations center on the column, respect `math.marginTop` and `math.marginBottom`, and snap back onto the baseline grid using the same grid-correction logic headings use so the prose beneath resumes right on rhythm.
- **Paragraph continuity around display equations.** A standalone `$$…$$` display interrupts a paragraph even without a blank line above it: the preceding text leads smoothly into the equation, and text starting immediately beneath the closing `$$` (with no blank line) continues the same paragraph flush left—matching TeX's classic `"where …"` continuation. Separating the display with a blank line above (or placing it after a list, blockquote, or heading) starts a fresh, normally indented paragraph afterward regardless of blank lines below (set `math.indentAfterDisplay: false` to keep post-display paragraphs flush everywhere). Only a standalone display triggers paragraph interruption—either a single formula alone on its line or a multi-line `$$` fence closed before the next blank line; a line like `$$a$$ and $$b$$` stays literal text. Enable `math.keepWithLeadIn` to prevent a column break between an introductory line and its equation. (Up to postext 1.4, a `$$…$$` line without a preceding blank line stayed inline and printed literally.)
- **Equation numbering.** Place `\label{eq:x}` inside a display formula to number it automatically in reading order: (1), (2), and so on. Numbered formulas span the full column (or callout inner width), centering the equation with the number flush right. Inside `align`, `gather`, `alignat`, `flalign`, or `eqnarray`, every labeled row receives its own number unless suppressed with `\nonumber` or `\notag`. Unlabeled `$$…$$` formulas remain unnumbered. `\tag{…}` assigns a custom uncounted label (`\tag*{…}` omits parentheses), and a `\label` beside it binds to that custom tag. Customize numbering style, chapter/section prefixes (`2.3`), and reset rules in [`math.equationNumbering`](Configuration-Lists-and-Maths#math). Always place `\label` at the top level of the formula or row—never inside `aligned`, `split`, or `cases`.
- **Cross-referencing equations.** Use `\eqref{eq:x}` in prose to print the formatted number `(3)` or `\ref{eq:x}` for the bare number `3`; both become live links just like any [cross-reference](Document-Format-Notes-and-References#cross-references-and-anchors). `Eq.~\eqref{eq:x}` turns `~` into a no-break space just as LaTeX does. `:ref{id="eq:x"}` and `@eq:x` also print `(3)`. Inside another formula, `\eqref` and `\ref` print the resolved number as plain text (without a link). References to missing labels print *?* and appear in the Checks panel.
- **Escaping and unclosed math.** Prefix a literal currency dollar sign with a backslash (`\$`). Unmatched `$` or `$$` delimiters emit an `unclosedMath` diagnostic in the Sandbox's Checks panel with a click-to-source link.
- **Captions, notes, and table cells.** Inline math works in captions, notes, and table cells too (since postext 1.19), scaling to the surrounding snippet size and respecting table cell alignment. In these contexts, `$` follows Pandoc's strict rule—no space after the opening `$`, no space before the closing `$`, and no digit immediately following the closing `$`—so price ranges like *$5 to $10* stay plain text, while `\$` still escapes consistently everywhere. Chip labels do not parse math. (Up to postext 1.18, `$` printed literally in captions, notes, and cells.)
- **Russian mathematical operators** (since postext 1.100): `\tg`, `\ctg`, `\cosec`, `\arctg`, `\arcctg`, `\arcsec`, `\arccosec`, `\sh`, `\ch`, `\th`, and `\cth` render upright like `\sin`.
- **Error handling.** Invalid TeX (undefined macros or syntax errors rejected by MathJax) raises an `invalidMath` warning and paints a compact red placeholder box so page geometry never collapses.
- **Configuration.** The `math` config section controls `enabled`, `fontSizeScale` (relative to surrounding text size—at `1.0`, one em matches the body or local text size; since postext 1.5 this renders roughly 13% smaller than 1.4, while bundles and Sandbox books saved in 1.4 retain their original scale—see [Formula size](Configuration-Lists-and-Maths#math)), `color` (inherits body color when unset), and display vertical margins.
- **Initializing MathJax.** MathJax loads lazily on demand. The Sandbox and layout worker initialize it automatically; when calling `buildDocument` directly in your own code, call `await initMathEngine()` beforehand so formulas render instead of appearing as grey placeholders (see [Starting the math engine](Configuration-Lists-and-Maths#starting-the-math-engine)).

```md
The Euler identity $e^{i\pi}+1=0$ links the five fundamental constants.

$$
\int_0^{\infty} e^{-x^2}\,dx = \frac{\sqrt{\pi}}{2}
$$
```

A display equation interrupting a sentence, with the continuation set flush left underneath:

```md
For a pendulum of length $L$ the period is
$$T_0 = 2\pi\sqrt{L/g}$$
where $g$ is the acceleration of free fall.
```

Numbered multi-line equations with an `\eqref` reference:

```md
The energy is conserved,
$$
\begin{align}
E &= T + V \label{eq:energy} \\
  &= \tfrac12 m v^2 + m g h \nonumber
\end{align}
$$
and Eq.~\eqref{eq:energy} holds at every instant.
```

**Theorems, lemmas, and proofs.** Give a callout style a `numbering` rule to create LaTeX `amsthm`-style theorem environments. Each box opens with its bold label and counter (**Theorem 2.**), placing an optional `title` in parentheses after the number (**Theorem 2** (Bradley–Terry).), and any `:ref` to its `{#id}` resolves to `"Theorem 2"` (or bare `2` with `\ref{thm:x}` or `style=number`). Styles that share a counter name increment together—so a lemma following Theorem 2 becomes Lemma 3. Adding `endMark` to a proof style places a QED symbol (`∎` or `□`) flush right on the proof's final line. See [Numbered statements and proofs](Configuration-Callout-Boxes#numbered-statements-and-proofs) for full configuration details.

```md
:::callout{type="theorem" #thm:main title="Bradley–Terry"}
Every reward class holds one reparameterised reward.
:::

:::callout{type="proof"}
Apply the projection of \eqref{eq:projection} to any member of the class.
:::

By :ref{id="thm:main"}, the objective is unchanged.
```
