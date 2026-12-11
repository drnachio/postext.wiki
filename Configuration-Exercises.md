# Configuration: exercises

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-exercises-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-exercises-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-exercises), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

> **Figure: How output changes with the configured edition variant**
> A single configuration switch decides whether exercises print blank for students or solved for teachers.
>
> *Flip one edition setting to switch from the student workbook to the teacher’s edition.*

## Exercise styles

The `exerciseStyles` array defines the named visual styles an exercise selects via `:::exercise{style="…"}`. Keeping visual design in `exerciseStyles` lets your questions and answers stay clean in Markdown (see [Exercises](Exercises)) while you restyle an entire textbook series in one place.

Postext ships with one built-in default style, `exercise`, so `:::exercise` blocks work out of the box with zero configuration. Declaring your own `exerciseStyles` replaces that default, and the first style in the array becomes the fallback for any exercise that omits `style`. Every field is optional, and locale-sensitive conventions—option labels, true/false letters, long-division notation, and default headings—adapt automatically to the document's language.

```ts
const config: PostextConfig = {
  exerciseStyles: [
    {
      id: 'activity',
      box: 'activity-frame',
      number: { shape: 'disc', background: { hex: '#2a5ea8', model: 'hex' } },
      instruction: { fontFamily: 'Source Sans 3' },
      options: { marker: 'circle' },
      blank: { look: 'dots', width: 'answer' },
      area: { kind: 'grid', lines: 4 },
      level: { glyph: '★', empty: '☆' },
      icons: { pair: { glyph: '👥' } },
    },
    { id: 'quiz', extends: 'activity', options: { layout: 'row', columns: 4 } },
  ],
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | — | Identifier referenced by `:::exercise{style="…"}`. An unrecognised ID falls back to the first declared style and emits an `exerciseUnknownStyle` warning. |
| `name` | `string` | `id` | Human-readable label shown in the editor UI. |
| `extends` | `string` | — | ID of a parent style to inherit from. Each nested group (`number`, `options`, `blank`, etc.) merges field by field, and `icons` merges by icon ID. |
| `box` | `string` | — | A [`calloutStyles`](Configuration-Callout-Boxes#callout-styles) ID defining the exercise container (background, border, accent stripe, padding, placement, and page-splitting rules). When omitted, the exercise flows inline without a frame and stays kept together on one page. |
| `number` | `object` | — | Exercise numbering and badge styling. See [Number](#number). |
| `instruction` | `object` | — | Typography of the opening instruction prompt. See [Instruction](#instruction). |
| `options` | `object` | — | Multiple-choice option labels, markers, and layout. See [Options](#options). |
| `blank` | `object` | — | Visual styling of `[[…]]` fill-in blanks. See [Blanks](#blanks). |
| `trueFalse` | `object` | — | True/false answer labels and placement. See [True or false](#true-or-false). |
| `match` | `object` | — | Two-column matching exercises. See [Match](#match). |
| `bank` | `object` | — | Word bank box and ordering. See [Word bank](#word-bank). |
| `area` | `object` | — | Ruled or gridded writing areas. See [Writing area](#writing-area). |
| `grid` | `object` | — | Cell styling for word searches, crosswords, and column arithmetic. See [Grids](#grids). |
| `arithmetic` | `object` | — | Columnar addition, subtraction, multiplication, and long division. See [Arithmetic](#arithmetic). |
| `level` | `object` | — | Difficulty indicators. See [Difficulty](#difficulty). |
| `icons` | `Record<string, ExerciseIcon>` | `{}` | Activity icons keyed by ID and invoked via a fence's `icon` attribute. See [Icons](#icons). |
| `answers` | `object` | — | Styling for solutions in teacher editions, worked examples, and answer keys. See [Answers](#answers). |
| `solutions` | `ExerciseSolutionsConfig` | — | Per-style overrides on top of the book's [`exercises.solutions`](#solutions) (only fields specified here are overridden). |
| `digital` | `object` | — | Feedback colours and attempt rules for interactive screen editions. See [Screen colours](#screen-colours). |
| `marginTop` | `Dimension` | `1em` | Vertical space above an unframed exercise (when `box` is unset). |
| `marginBottom` | `Dimension` | `1em` | Vertical space below an unframed exercise (when `box` is unset). |
| `itemSpacing` | `Dimension` | `0.25em` | Vertical space between individual items (options, sub-questions, statements, or pairs). |

### Number

`number` styles the exercise counter. By default, a bare number sets bold in the book's main colour followed by a full stop (`1.`). Giving it a `shape` switches it to white numerals inside a coloured disc, square, or rounded badge with no trailing punctuation.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `show` | `boolean` | `true` | Display the exercise number. The counter still increments when hidden. |
| `label` | `boolean \| string` | `false` | Optional word preceding the number: `true` uses the document language's default (Exercise, Ejercicio, Exercice, Übung, 练习, 練習, تمرين…), or pass a custom string such as `'Activity'`. |
| `shape` | `'none' \| 'disc' \| 'square' \| 'rounded'` | `'none'` | Badge shape drawn behind the numeral. |
| `color` | `ColorValue` | white on a shape, otherwise the main colour | Text colour of the number. |
| `background` | `ColorValue` | the main colour | Fill colour of the badge shape. |
| `fontFamily` | `string` | inherits surrounding text | Typeface for the number. |
| `fontSize` | `Dimension` | `1em` | Size of the number, where `1em` equals the instruction font size. |
| `fontWeight` | `number` | `700` | Weight (values of 600 or higher render bold). |
| `suffix` | `string` | `'.'` (empty on a shape) | Punctuation printed after a bare number and its label (for example, `'.'`, `')'`, or `'、'`). |
| `template` | `string` | `'{n}'` | Number format template: `{n}` is the exercise count, and `{h1}` / `{h2}` insert chapter and section numbers (for example, `'{h1}.{n}'` prints 3.4). |
| `resetOn` | `'never' \| 'h1' … 'h6'` | `'h1'` | Heading level that resets the counter back to 1; `'never'` numbers continuously across the book. |
| `counter` | `string` | `'exercise'` | Named counter sequence advanced by this style. Styles sharing a counter name increment together; a dedicated name such as `'review'` tracks its own independent sequence. |
| `format` | `ResourceCounterFormat` | `'decimal'` | Numeral style for `{n}`, supporting all resource counter formats: `'roman-upper'`, `'alpha-lower'`, `'simp-chinese-informal'` (一, 二), `'circled-decimal'` (①, ②), `'arabic-indic'`, and more. |

### Instruction

`instruction` styles the opening prompt paragraphs of an exercise. Any omitted property inherits from body text.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `bold` | `boolean` | `true` | Set the instruction text in bold. |
| `italic` | `boolean` | `false` | Set the instruction text in italic (the exercise number itself stays upright). |
| `color` | `ColorValue` | inherits body text | Instruction text colour, applied to bold spans as well. |
| `fontFamily` | `string` | inherits body text | Instruction typeface—pairing a crisp sans-serif prompt with serif body copy is a classic textbook convention. |
| `fontSize` | `Dimension` | inherits body text | Instruction font size. |

### Options

`options` controls how multiple-choice options (`- [ ] …`) are labelled, marked, and arranged.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `labels` | `ResourceCounterFormat \| 'none'` | by language | Sequence used to label options: defaults to `'alpha-lower'` (a, b, c) in Latin scripts, `'alpha-upper'` (A, B, C) in Chinese, `'katakana'` (ア, イ, ウ) in Japanese, and `'abjad'` (أ, ب, ج) in Arabic. Also accepts `'decimal'`, `'katakana-iroha'`, `'circled-decimal'`, and more; `'none'` omits labels entirely. |
| `prefix` | `string` | `''` | Character printed before the label—for example, `'('` to produce (a). |
| `suffix` | `string` | `')'` (`'.'` in Chinese; empty in Japanese) | Character printed after the label. |
| `marker` | `'none' \| 'box' \| 'circle'` | `'none'` | Draws a tickable square or circle before each option. With `'none'`, students circle the letter itself. |
| `layout` | `'stack' \| 'row'` | `'stack'` | `'stack'` places one option per line with hanging turnover lines; `'row'` arranges options side by side. A fence's `columns=n` attribute also triggers row layout. |
| `columns` | `number` | all options on one row | Number of options per row in `'row'` layout (up to 6). |
| `shuffle` | `boolean` | `false` | Deterministically shuffle option order across print, digital previews, and the answer key using `exercises.seed`. |
| `indent` | `Dimension` | `1em` | Indent from the text margin for option lists that have no question stem. |
| `bracket` | `boolean` | `false` | Appends an answer bracket `（　）` at the end of each question stem, following East Asian exam conventions. In teacher mode, the correct letter prints inside the bracket. |

### Blanks

`blank` controls how inline fill-in gaps (`[[…]]`) appear in the student edition—reserving writing space sized to the hidden answer as a solid rule, dotted line, box, or open gap.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `look` | `'line' \| 'dots' \| 'box' \| 'none'` | `'line'` | Visual cue for the gap: a ruled baseline, dotted line, enclosed box, or clean empty space. |
| `width` | `'answer' \| 'longest' \| Dimension` | `'longest'` | `'longest'` sizes every blank in the exercise to its longest answer so gap length never hints at the solution. `'answer'` sizes each blank to its own answer. Passing a `Dimension` sets a uniform fixed width. An explicit `{width=N}` on a gap always takes precedence. |
| `extra` | `Dimension` | `1.5em` | Extra handwriting breathing room added to the measured answer width (in whole ems). |
| `minWidth` | `Dimension` | `3em` | Minimum width for short answers so blanks stay legible and writable. |
| `color` | `ColorValue` | black | Colour of the blank line, dots, or box. When explicitly set, it also colours tickable option boxes/circles and word-bank chip frames (which otherwise use the main colour). |
| `weight` | `Dimension` | `0.6pt` | Stroke thickness of the blank rule or box. |

### True or false

`trueFalse` configures how true/false prompts display their response controls beside each statement.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `labels` | `[string, string]` | by language | Localized true/false pair: `['T', 'F']` in English; V / F in Spanish, Catalan, French, Italian, and Portuguese; R / F in German; √ / × in Chinese; ○ / × in Japanese; صح / خطأ in Arabic; Σ / Λ in Greek; В / Н in Russian; and corresponding letters in other Cyrillic Slavic languages. |
| `look` | `'boxes' \| 'bracket'` | `'boxes'` | `'boxes'` prints both labels with tickable checkboxes at the end of the line; `'bracket'` prints a single blank for writing the letter. |
| `place` | `'end' \| 'start'` | `'end'` | `'end'` aligns checkboxes or brackets flush with the end of the line; `'start'` places them before the statement, as in Brazilian workbooks (`( ) frase`). |

### Match

`match` styles two-column pairing exercises.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `look` | `'dots' \| 'letters'` | `'dots'` | `'dots'` places connection dots beside each item for drawing lines across; `'letters'` labels the right column with letters and prints an answer blank next to each left-hand item. |
| `gap` | `Dimension` | `4em` | Horizontal space separating the left and right columns. |
| `dotSize` | `Dimension` | `0.35em` | Diameter of the connection dots. |
| `color` | `ColorValue` | the main colour | Colour of the connection dots (and the default border colour of the word bank box). |

### Word bank

`bank` configures the word-bank box used by fill-in-the-blank exercises with `bank` or `::bank[…]`, as well as all sorting exercises. The box appears wherever you place `::bank`, or directly beneath the instruction by default.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `box` | `string` | a subtle frame in the match colour | A `calloutStyles` ID for the word-bank container. |
| `order` | `'shuffle' \| 'alpha' \| 'written'` | `'shuffle'` | Display order of words: seeded shuffle, alphabetical order using the document locale, or original authored order. |
| `separator` | `string` | an em space | Spacing or separator between chips (each word renders inside a lightly framed chip). |

### Writing area

`area` controls the handwriting space printed below open-ended questions, scrambled sentences, and inside sorting columns.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `'lines' \| 'dots' \| 'grid' \| 'seyes' \| 'tianzige' \| 'box' \| 'none'` | `'lines'` | Ruling style: horizontal lines, dotted guides, squared grid, French Seyès calligraphy ruling, Chinese 田字格 character squares, an open frame, or unruled blank space. Overridden by a fence's `area` attribute. |
| `lines` | `number` | `3` | Height of the writing area in lines. Overridden by a fence's `lines` attribute. |
| `spacing` | `Dimension` | 1.35× text line height (1.2× for grids) | Vertical distance between ruled lines. |
| `color` | `ColorValue` | a light grey | Colour of the ruling lines or grid. |
| `weight` | `Dimension` | `0.5pt` | Stroke weight of the ruling lines. |

### Grids

`grid` sets the cell geometry and lettering for word searches, crosswords, and columnar arithmetic.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `cell` | `Dimension` | `1.6em` | Width and height of one square cell. Columnar arithmetic scales this down to 0.8× automatically. |
| `fontFamily` | `string` | inherits body text | Typeface for grid letters and digits (also used for items in dotted matching exercises). |
| `fontSize` | `Dimension` | 0.58× cell side | Size of letters and digits inside cells, where `1em` equals the body text size. |
| `color` | `ColorValue` | inherits body text | Colour of grid letters and digits. |
| `rule` | `ColorValue` | a mid grey | Colour of cell borders. |
| `ruleWidth` | `Dimension` | `0.6pt` | Stroke width of cell borders. |
| `blocked` | `ColorValue` | — | Fill colour for unused crossword squares. When omitted, only active word cells are drawn. |
| `uppercase` | `boolean` | `true` | Convert word-search and crossword letters to uppercase using the document language's casing rules. |

### Arithmetic

`arithmetic` adapts columnar calculations and long division to regional classroom conventions.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `division` | `'bracket' \| 'potence' \| 'inline'` | by language | Long-division layout. `'bracket'` places the divisor left of the dividend under an overbar with the quotient on top (English, Chinese, Japanese, Arabic, and default fallback). `'potence'` places the divisor to the right inside an L-bracket with the quotient beneath (Spanish, Catalan, French, Italian, and Portuguese). `'inline'` sets `864 : 4 =` with the quotient inline and working steps underneath (German). |
| `columns` | `number` | `4` | Maximum operations arranged side by side per row (automatically reduced if the text measure is narrower). |
| `partialProducts` | `boolean` | `true` | For multi-digit multiplication, reserves one stepped row per non-zero multiplier digit followed by a second rule for the final total. Set to `false` to leave space for the final result only. |
| `working` | `'products' \| 'remainders'` | by language | Working rows reserved below long division. `'products'` reserves two rows per step (product and remainder); `'remainders'` reserves one row per step for mental subtraction (Spanish, Catalan, and Italian). Steps whose quotient digit is `0` take no row. |

### Difficulty

`level` configures the compact difficulty pips rendered after the exercise number whenever a fence specifies `level`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `glyph` | `string` | `'●'` | Filled symbol representing each reached level (for example, `'★'` or `'■'`). |
| `empty` | `string` | `'○'` | Unfilled symbol for remaining levels; set to `''` to print filled symbols only. |
| `max` | `number` | `3` | Maximum scale value (for instance, `level=2` with `max: 3` renders ●●○). |
| `color` | `ColorValue` | the main colour | Colour of the difficulty marks. |

### Icons

`icons` defines a lookup table of pedagogical activity icons (speaking, writing, pair work, audio, calculator) that any exercise can display after its number via `icon="pair"`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `glyph` | `string` | — | Character or emoji to render (such as `'✎'`, `'🎧'`, or a symbol from an icon font). |
| `fontFamily` | `string` | — | Typeface for an icon font glyph. |
| `color` | `ColorValue` | — | Icon colour. |
| `resourceId` | `string` | — | ID of a bitmap or SVG image resource to display instead of a glyph. |
| `alt` | `string` | — | Accessible description read by screen readers and embedded in tagged PDFs. |
| `size` | `number` | `0.75` | Icon height in ems of the instruction font (roughly cap height by default). Next to a shaped number badge (`number.shape`), an unsized icon matches the badge height and aligns on its band; a custom size centres vertically on that band. |

Icons set inline right after the exercise number, resting on the instruction baseline at `size` ems tall. If `resourceId` is set, Postext draws that image; otherwise it sets `glyph` in `fontFamily` using `color` (inheriting body text colour when unset), substituting `alt` for assistive technology.

### Answers

`answers` controls the visual appearance of filled-in answers wherever solutions are displayed: teacher editions, worked `example` items, circled or ticked choices, matching lines, and solved puzzle or arithmetic grids.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `color` | `ColorValue` | `#d6246e` (magenta red) | Overprint colour for answers, echoing traditional teacher's annotated editions. |
| `fontFamily` | `string` | inherits body text | Typeface for printed answers—a crisp handwriting font works especially well. |
| `italic` | `boolean` | `false` | Set answers inside fill-in blanks in italic. |

### Screen colours

`digital` customises feedback colours for interactive HTML, EPUB, and SCORM editions, and lets a specific style override the book's attempt limits (see [Assessment](#assessment)).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `correctColor` | `ColorValue` | green (`#1e8e3e`) | Highlight colour for a correct response. |
| `wrongColor` | `ColorValue` | red (`#c5221f`) | Highlight colour for an incorrect response. |
| `maxChecks`, `reset`, `maxResets`, `showSolution` |  | inherits book settings | Per-style attempt rules—for example, giving a graded exam style stricter limits than everyday practice exercises. See [Assessment](#assessment). |

## Book settings

The top-level `exercises` object controls book-wide behaviour: switching between student and teacher editions, placing answer keys, seeding deterministic shuffles, and configuring digital interactivity. If a publication omits both `exercises` and `exerciseStyles`, layout and output hashing remain completely untouched.

```ts
const config: PostextConfig = {
  exercises: {
    edition: 'student',
    solutions: { placement: 'chapterEnd', layout: 'key' },
    seed: 3,
    digital: { check: 'instant' },
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `edition` | `'student' \| 'teacher'` | `'student'` | Flip to `'teacher'` to overprint every answer directly in place using the `answers` colour—generating a teacher's edition from the exact same manuscript. |
| `solutions` | `ExerciseSolutionsConfig` | — | Controls where and how answer keys appear. See [Solutions](#solutions). |
| `seed` | `number` | `1` | Deterministic seed driving every shuffle across the book: multiple-choice options, matching columns, ordering items, scrambled sentences, word banks, and word-search filler letters. Change the seed to generate an alternate exam form while keeping print, digital, and answer keys perfectly aligned. |
| `digital` | `object` | — | Interactivity and assessment settings for HTML, EPUB, and SCORM outputs. See [Screen editions](#screen-editions). |

### Solutions

Configure printed answer keys book-wide via `exercises.solutions`, or override individual fields per exercise style via `exerciseStyles[].solutions`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `placement` | `'none' \| 'after' \| 'inverted' \| 'chapterEnd' \| 'directive'` | `'none'` | `'none'` omits printed solutions. `'after'` prints them immediately below each exercise in smaller type. `'inverted'` prints them upside down right after each exercise. `'chapterEnd'` collects them at the end of the chapter under `heading`. `'directive'` outputs them wherever a `:::solutions` fence appears. |
| `box` | `string` | frameless smaller-type block | A `calloutStyles` ID used to frame inline solutions and chapter-end solution lists. |
| `heading` | `string` | by language | Heading above chapter-end solutions (defaults to Solutions, Soluciones, Solucions, Corrigés, Lösungen, Soluzioni, Gabarito, 参考答案, 解答, الحلول). A `:::solutions{title="…"}` directive overrides this per placement. |
| `layout` | `'key' \| 'full'` | `'full'` | `'key'` prints concise answers only (`1 b · 2 water`). `'full'` prints the key followed by the exercise's full `:::solution` explanation. |

### Screen editions

`exercises.digital` governs how exercises work when readers interact with them in the HTML viewer, EPUB books, and SCORM packages.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `interactive` | `boolean` | `true` | Enable interactive inputs so learners can answer directly on screen. Set to `false` to display static print-style exercises. |
| `persist` | `boolean` | `true` | Save learner responses locally in the browser per book. |
| `check` | `'button' \| 'instant'` | `'button'` | `'button'` checks answers when the learner clicks Check; `'instant'` grades each entry as soon as it is entered. |
| `maxChecks` | `number` | `0` | Maximum Check clicks allowed per attempt (`0` means unlimited). See [Assessment](#assessment). |
| `reset` | `boolean` | `true` | Show a Try again button that clears answers and starts a fresh attempt. |
| `maxResets` | `number` | `0` | Maximum number of resets allowed (`0` means unlimited). |
| `showSolution` | `'always' \| 'afterCheck' \| 'noChecksLeft' \| 'never'` | `'always'` | Controls when the toolbar reveals the solution button. |
| `passingScore` | `number` | `0` | Minimum percentage of graded items required to pass in SCORM reporting (`0` disables pass/fail thresholds). |

You can tailor screen editions independently from print via `htmlViewer.overrides`, which accepts both `exercises` and `exerciseStyles` and merges them before web layout runs. For instance, you can keep chapter-end answer keys in the printed book while hiding them in the interactive web reader, or drop ruled handwriting lines that screen readers do not need:

```ts
const config: PostextConfig = {
  htmlViewer: {
    overrides: {
      exercises: { solutions: { placement: 'none' } },
      exerciseStyles: [{ id: 'exercise', area: { kind: 'none' }, blank: { minWidth: { value: 6, unit: 'em' } } }],
    },
  },
};
```

### Assessment

Out of the box, exercises behave as low-stakes practice: learners can check as many times as they want, reset freely, and inspect solutions at any moment. Four settings turn practice into formal assessment—configurable book-wide under `exercises.digital` or selectively per style under `exerciseStyles[].digital` (which takes precedence for exercises using that style):

```ts
const config: PostextConfig = {
  exercises: { digital: { passingScore: 60 } },
  exerciseStyles: [
    { id: 'exercise' },
    { id: 'test', extends: 'exercise', digital: { maxChecks: 1, maxResets: 1, showSolution: 'noChecksLeft' } },
  ],
};
```

- **`maxChecks`** caps how many times a learner can click **Check** in a single attempt. The button displays the remaining count (`Check (2 left)`); once exhausted, it switches to `No checks left`, locks the inputs, and keeps the final score visible on the toolbar.
- **`reset`** and **`maxResets`**: Clicking **Try again** clears current responses and begins a new attempt with a fresh check allowance. Setting `maxResets: 1` allows one reset (two attempts total) and shows remaining resets on the button; setting `reset: false` hides the button altogether.
- **`showSolution`** controls when the solution becomes accessible: `'always'`, `'afterCheck'` (after at least one check), `'noChecksLeft'` (once checks are spent or every answer is correct), or `'never'`. Whenever `maxChecks` is active, revealing the solution automatically closes the current attempt.
- **`passingScore`** defines the percentage threshold a SCORM package uses to report passed vs. failed to an LMS (see [SCORM packages](Programmatic-Usage-HTML-Folio-and-EPUB#scorm-packages-postext-scorm)).

All button labels localize automatically to the document language. When `check: 'instant'` is active, there is no Check button so `maxChecks` does not apply, though the other assessment settings still take effect. Used checks and resets persist alongside learner answers: inside an LMS, SCORM stores them on the platform so limits follow the learner across devices; in standalone HTML or EPUB, they live in browser storage (clearing site storage resets them).

---

← [Configuration: callout boxes](Configuration-Callout-Boxes) · [Configuration: comics](Configuration-Comics) →
