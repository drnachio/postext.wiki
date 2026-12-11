# Configuration: hyphenation and language

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-language-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-language-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-language), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Hyphenation

When text is justified (`textAlign: 'justify'`), hyphenation keeps word spacing even by dividing long words at syllable boundaries instead of stretching the line into wide gaps. Postext uses TeX/Liang hyphenation patterns to find natural break points; see [Hyphenation & Justification](Hyphenation-and-Justification) for the full typographic background.

Ragged text stays unhyphenated by default and only breaks words when you explicitly opt in (see [Ragged text](#ragged-text) below).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enabled` | `boolean` | `true` | Enables or disables automatic hyphenation. |
| `locale` | `LocaleTag` | top-level `locale`, else `'en-us'` | Language rules used to locate syllable boundaries: any supported locale below, or any BCP 47 tag (such as `'es-ES'` or `'pt-BR'`). |
| `ragged` | `boolean` | `false` | Also hyphenates ragged text (left-, right-, or center-aligned) whenever leaving a word whole would exceed `zone`. See [Ragged text](#ragged-text). |
| `zone` | `Dimension` | `3em` | Hyphenation zone for ragged text: an overflowing word is divided only if moving it whole to the next line would leave a gap wider than this value. Values in `em` scale with the text's own font size. Ignored for justified text. |
| `compounds` | `boolean` | `true` | Allows the dictionary to hyphenate inside hyphenated compounds (`af-ter-dinner`). Setting `false` keeps each part whole and only permits breaks at the existing hyphen (`after-` · `dinner`), matching TeX. Explicit soft hyphens still break, and compounds wider than the measure are still divided. Applies to body text, headings, lists, blockquotes, and boxes; captions, notes, table cells, and the table of contents still hyphenate compounds. See [Compound words](Hyphenation-and-Justification#compound-words). |
| `exceptions` | `string[]` | none | Words the dictionary must keep whole or only divide at specified points: `'Alice'` never breaks, while `'You-Tube'` breaks only at its hyphen. See [Words kept whole](#words-kept-whole). |
| `exceptionsByLanguage` | `Record<string, string[]>` | none | Per-language exception lists keyed by locale tag. Each list follows the same rules as `exceptions`, applies only to text hyphenated with that language's dictionary (the document's, a chapter style's, or a language-tagged passage since postext 1.82), and overrides matching entries in `exceptions`. Added in postext 1.81. See [Words kept whole](#words-kept-whole). |
| `capitalized` | `boolean` | `true` | Allows hyphenating capitalized words like any other word. Setting `false` keeps every word beginning with a capital letter whole (`Alice`, `Ámsterdam`, `UNESCO`), including sentence-initial words. See [Words kept whole](#words-kept-whole). |
| `minWordLength` | `number` | language default | Minimum word length, in letters, eligible for hyphenation. When unset, uses the hyphenation language's default returned by `hyphenationLanguageLimits(locale)`. |
| `leftMin` | `number` | language default | Minimum number of letters left before a hyphen at the start of a word. When unset, uses the language's default. |
| `rightMin` | `number` | language default | Minimum number of letters carried to the next line after a hyphen. When unset, uses the language's default. All three limits apply to apostrophe contractions and elisions as well (such as French, Italian, and Catalan). |
| `fewerHyphens` | `number` | `0` | Balances spacing against hyphen frequency on a scale from `0` (best word spacing) to `10` (fewest hyphens). Each step adds 50 to every hyphen penalty—including hard hyphens—so the line breaker hyphenates only when it meaningfully improves spacing. `0` preserves the standard weight. Optimal line breaking only. |
| `ladders` | `'allow' \| 'warn' \| 'avoid'` | `'allow'` | Controls hyphen ladders—more than `maxConsecutive` consecutive lines ending in a hyphen within a paragraph. `'allow'` leaves the layout unchanged. `'warn'` keeps the layout and emits a `hyphenLadder` content warning (shown under Review in the Sandbox). `'avoid'` adds `ladderPenalty` to each line beyond the limit so the breaker chooses an alternative whenever spacing permits, and warns on any ladder that remains. Covers body text, lists, and quotations (not captions or table cells). Optimal line breaking only. |
| `maxConsecutive` | `number` | `1` | Maximum consecutive hyphenated lines allowed by `ladders`. At `1`, no two hyphenated lines may appear back to back. |
| `ladderPenalty` | `number` | `30000` | Extra paragraph demerits added for each line past `maxConsecutive` when `ladders: 'avoid'` is active, on top of `consecutiveHyphenDemerit` (3000 for two consecutive hyphens). The default outweighs normal spacing trade-offs; lower values allow occasional ladders to keep lines tighter, and `0` disables the penalty. |
| `lastWord` | `'allow' \| 'warn' \| 'avoid'` | `'allow'` | Controls hyphenating the final word of a paragraph—where the penultimate line ends with a hyphen and the final line contains only the remainder of that word with no spaces. `'warn'` emits a `lastWordDivided` warning. `'avoid'` adds `lastWordPenalty` to the paragraph's demerits so the breaker keeps the word intact whenever spacing permits, and warns on any that stay split. For short final lines in general, use `bodyText.avoidRunts`. Optimal line breaking only. |
| `lastWordPenalty` | `number` | `30000` | Extra demerits applied to a divided final word under `lastWord: 'avoid'`. Setting `0` allows all of them. |

**Supported locales:** `'en-us'` (English), `'es'` (Spanish), `'fr'` (French), `'de'` (German), `'it'` (Italian), `'pt'` (Portuguese), `'ca'` (Catalan), `'nl'` (Dutch), `'el'` (Greek, monotonic), `'grc'` (Greek, polytonic), `'ru'` (Russian), `'uk'` (Ukrainian), `'be'` (Belarusian), `'bg'` (Bulgarian), `'sr'` (Serbian), `'mk'` (Macedonian), `'kk'` (Kazakh), `'ky'` (Kyrgyz), `'tt'` (Tatar), `'ba'` (Bashkir), `'tg'` (Tajik), and `'mn'` (Mongolian). The last twelve cover Cyrillic scripts (added in postext 1.100; see [Cyrillic layout](Cyrillic-Layout)); tags written in another script (`sr-Latn`, `kk-Latn`) do not have bundled patterns.

When selecting patterns, Postext ignores letter case, `_` separators, and region, script, or variant subtags (with the sole exception of the Greek `polyton` variant):

- `'es-ES'`, `'es-MX'`, and `'es_419'` all map to `'es'`, and `'pt-BR'` maps to `'pt'`.
- Every English tag (`'en'`, `'en-GB'`) maps to `'en-us'`, the only English pattern set bundled, so British prose receives American breaks.
- Greek tags (`'el'`, `'el-GR'`, `'el-CY'`) use monotonic patterns, while `'el-polyton'` maps to `'grc'` for polytonic accents (as in Ancient Greek). A polytonic word quoted inside an `el` document—such as a line of Homer in a modern book—automatically uses `'grc'`.
- Unsupported alphabetic languages (`'sv'`, `'pl'`, `'fi'`, and so on) fall back to `'en-us'`, which can produce inaccurate breaks. Postext logs a one-time `console.warn` per tag and surfaces the issue in the Sandbox's Checks panel. Set `enabled: false` for these documents to prevent bad breaks and silence the warning.
- Chinese, Japanese, and Korean (`zh`, `ja`, `ko`, regardless of region or script) do not use hyphenation patterns and emit no warning: they lay out unhyphenated by default. To hyphenate embedded Latin words inside a CJK book, set `enabled: true` and specify the Latin language in `locale` (for instance, `'en-us'`). Setting `enabled: true` without a `locale`, or with a CJK `locale`, leaves hyphenation off and logs a one-time console notice.

You can inspect locale resolution programmatically: `matchHyphenationLocale(tag)` returns the bundled locale a tag maps to (or `undefined` if unsupported), and `HYPHENATION_LOCALES` lists all bundled locales. In the resolved configuration (`doc.config.bodyText.hyphenation`), `locale` holds the pattern set actually used, while `tag` preserves your original tag when they differ. For PDF output, the document language comes from top-level `locale`, falling back to this tag only when `locale` is unset (see [Document language](#document-language)).

```ts
import { matchHyphenationLocale } from 'postext';

matchHyphenationLocale('es-MX'); // 'es'
matchHyphenationLocale('en-GB'); // 'en-us'
matchHyphenationLocale('sv');    // undefined: falls back to 'en-us' with a console warning
```

By default, words shorter than 5 letters are never hyphenated—except in Catalan, where 4-letter words may break (`ca-sa`). Every break leaves at least 2 letters before the hyphen, and carries at least 3 letters to the next line in English and French (`read-ing`), 4 in Portuguese (`ca-misa`), and 2 in all other supported languages (`pa-red`, `Ta-fel`, `πε-τρέ-λαιο`). In English, French, and Italian, apostrophes do not count toward these minimums (preventing breaks like `is-n't`), and in French and Italian the consonants before an elision stay attached to the following word (`dell’ac-qua`, never `del-l’acqua`).

### Words kept whole

A pattern dictionary treats proper nouns like ordinary words and will happily break `Al-ice`, `Áms-ter-dam`, or `You-Tu-be`. Postext gives you three ways to protect words from unwanted breaks; all three leave dictionary behavior untouched by default.

**Custom exception lists (`hyphenation.exceptions`).** Just like TeX's `\hyphenation{…}`, this array lists words that override the dictionary. An entry with no hyphens is never divided; an entry containing hyphens may break only at those exact points (`'You-Tube'` permits `You-` · `Tube` and nothing else). Matching runs on contiguous letter sequences regardless of surrounding punctuation—so `'Alice'` covers `(Alice,` and `Alice’s`—and matches hyphenated compounds part by part (`Blender-based` matches `'Blender'`). Inflected forms count as distinct words and need their own entries. Lowercase entries match any capitalization (`'blender'` protects `Blender` and `BLENDER`), whereas entries starting with a capital letter match only capitalized occurrences (`'Rose'` protects the proper name while letting `rose` hyphenate normally). Entries may contain only letters and hyphens; other entries are ignored.

**Importing and exporting lists in the Sandbox.** Since postext 1.81, clicking **Import** below the exception list merges words from a file into the currently selected list. Postext accepts plain text (one word per line or separated by commas, semicolons, or spaces, with `#`, `%`, or `//` comments), `.tex` files (reading only their `\hyphenation{…}` blocks, so you can upload a full LaTeX source), a JSON array, or a JSON object keyed by language tag—where `"*"` or `""` populates the all-languages list and each language key fills its corresponding list regardless of the active selection. Break points may be written as `-`, soft hyphens, hyphenation points (`‧`), `=`, or `~` (with a leading `~` preventing breaks, as in some desktop layout tools); Catalan middle dots (`l·l`) stay intact. Duplicate words adopt the imported form. A status message next to the buttons—also announced to screen readers—reports how many words were added, updated, or skipped (such as entries with digits or symbols, or lists for languages without patterns). **Export** downloads the active list (`hyphenation-exceptions.txt`, or `hyphenation-exceptions-es.txt` for Spanish) with a header comment and one word per line, ready to import into another book. The CLI reads these same formats via `--hyphenation-exceptions` (see [Command line](Command-Line)).

**Per-language lists (`hyphenation.exceptionsByLanguage`).** Added in postext 1.81, this map holds language-specific exception lists keyed by locale tag, such as `{ es: ['ca-mi-no'], en: ['Alice'] }`. Each list follows the same matching rules as `exceptions`, applies only to text hyphenated with that language's dictionary—whether from the document locale, a chapter style's `bodyText.hyphenation.locale` (see [Chapter styles](Configuration-Styles#chapter-styles)), or a language-tagged passage—and takes precedence over the same word in `exceptions`. Tags sharing a dictionary share one list (`en` and `en-GB` both map to English). Languages without bundled patterns (Swedish, Arabic, Japanese) have no dedicated list, so place any exceptions for them in `exceptions`.

Since postext 1.82 (previously, passages inherited the surrounding dictionary), passages marked with a language switch to that language's dictionary and exception list. This applies to blocks inside language-tagged containers (`:::paragraphs{lang=fr}`, `:::callout{lang=fr}`, `:::verse{lang=fr}`) and inline isolates (`:ltr[…]{lang=fr}`), down to any nested tag that changes the language again. A passage matching the surrounding language keeps the surrounding dictionary, even when that language has no bundled patterns (a Swedish book falling back to English patterns retains them inside a `sv` passage). A passage in a different unsupported language (Swedish inside a Spanish book) is left unhyphenated rather than broken with the wrong rules, unless a word exceeds the full measure. Running heads and other design text keep the chapter's dictionary. In the Sandbox, the **Exception list** selector above the input switches between *All languages* and individual languages used in the book (its editions, chapter styles, open-chapter passages, and existing lists); it appears only when more than one list exists.

In multilingual books that combine shared settings with per-edition overrides (see [General settings and per-language overrides](Programmatic-Usage-Bundles#general-settings-and-per-language-overrides)), put words that apply to a single edition in that edition's `exceptions` (in the Sandbox, switch the Design panel to that edition and edit the all-languages list). Put `exceptionsByLanguage` in the general settings to maintain every language's exceptions in one place—useful both across editions and when a chapter style sets a chapter in a secondary language. When editing a single edition's settings, the selector offers that edition's language only once it already has a list.

**Protecting capitalized words (`hyphenation.capitalized: false`).** Turning this off keeps every word starting with a capital letter intact—proper nouns, acronyms, and sentence-opening words alike. It mirrors InDesign's "Hyphenate Capitalized Words" option disabled and TeX's `\uchyph=0`. Explicit hyphenation points in `exceptions` still take effect. Because German capitalizes all nouns, disabling `capitalized` leaves very few breakable words in German prose; prefer `exceptions` or `citations.hyphenateNames` instead.

**Protecting cited author names (`citations.hyphenateNames: false`).** Keeps the surnames of cited authors whole everywhere they appear—in citations, running prose, and the bibliography. See [Citations](Configuration-Notes-and-References#citations).

```ts
const config: PostextConfig = {
  locale: 'es',
  bodyText: {
    hyphenation: { exceptions: ['Ámsterdam', 'Blender', 'You-Tube'] },
  },
};
```

All three mechanisms apply everywhere dictionary hyphenation runs: body text, headings, lists, boxes, captions, table cells, footnotes, running heads, and other design text (broader than `compounds`, which captions, notes, cells, and the table of contents ignore). Two rules always remain in force:

- An explicit soft hyphen in the source controls that specific word, and a leading soft hyphen keeps a single occurrence whole without adding it to a list (see [Where a line never breaks](Hyphenation-and-Justification#where-a-line-never-breaks)).
- A word wider than the entire measure is still divided—at its `exceptions` points if defined, or by the dictionary otherwise.

Keep an eye on word spacing when disabling `capitalized` in narrow justified columns, since fewer break points leave the line breaker fewer ways to balance lines. Reflowable EPUB delegates hyphenation to the reading system, which does not read these settings.

### Ragged text

By default, Postext hyphenates only justified text. When `textAlign` is `'left'`, or in left-, center-, or right-aligned paragraph styles, words stay whole no matter how uneven the margin becomes—breaking only at explicit soft hyphens (U+00AD). Set `hyphenation.ragged: true` to enable hyphenation in ragged text.

Because ragged lines are never stretched to fill the measure, breaking every overflowing word would litter the margin with hyphens. The **hyphenation zone** prevents that, working just like a desktop single-line composer: when a word will not fit, Postext checks how wide a gap moving it whole to the next line would leave. If that gap exceeds `zone`, the word breaks at the last syllable that fits; otherwise, the whole word moves down. Values in `em` scale with the paragraph's font size. The default `3em` breaks only words that would leave a conspicuously short line. A wider zone produces fewer hyphens and a more uneven rag; `0` hyphenates every overflowing word. Under line-by-line breaking, no more than two consecutive lines end with a dictionary hyphen. Hard hyphens (`enseñanza-aprendizaje`), URL break points, explicit soft hyphens, and overlong words still break normally—`zone` and the two-line cap govern only dictionary hyphenation.

This option is document-wide. It covers ragged body text, ragged blockquotes, and any ragged paragraph style or callout body whose own `hyphenation` flag is enabled (which defaults to `bodyText.hyphenation.enabled`, so setting `hyphenation: false` on a style keeps its words whole). Headings, captions, notes, table cells, and the table of contents are never ragged-hyphenated; only words wider than the full measure break there. Design text—running heads, openers, part pages—follows each element's own `hyphenate` flag (enabled on built-in full-page openers and part pages) using the document's dictionary. Justified text ignores `ragged` and `zone`.

```ts
const config: PostextConfig = {
  locale: 'es',
  bodyText: {
    textAlign: 'left',
    // Slightly tighter rag than the 3em default.
    hyphenation: { ragged: true, zone: { value: 2, unit: 'em' } },
  },
};
```

With `optimalRagged` enabled (the default), ragged running text uses Knuth-Plass breaking while honoring `zone`: a word is eligible to break only when moving it whole would leave more than `zone` empty. Consecutive hyphenated lines are not strictly forbidden, but they carry the same penalty as in justified text, so a third in a row is rare. Setting `optimalRagged: false` or `optimalLineBreaking: false` falls back to greedy line-by-line filling (the pre-1.4 behavior).

Enabling ragged hyphenation routes plain paragraphs through the rich-text line breaker (the same breaker always used for paragraphs containing bold, italics, links, or math), so a few non-hyphen line breaks may shift slightly. Besides spaces and dictionary syllables, that breaker breaks after hard hyphens or closed dashes between words (`largas—separadas`; with `breakAfterDashes`, any closed dash including `riddles.—I` and `riddles—*and*`), at URL joints, and between ideographs, while keeping multi-run words together (`**Nota**:`, `(*véase*`). When ragged hyphenation is off, plain ragged paragraphs still use Knuth-Plass under `optimalRagged`—breaking at spaces, after hard hyphens between letters (`meta-` · `analyses`), and (with `breakAfterDashes`) after closed dashes. Under line-by-line breaking, they go through pretext's breaker, which differs in three ways: it can break before a closing aside dash or after an opening one (`él` · `— y`), it can break after a slash when hyphenating (`km/` · `h`), and it cuts overlong words at any character without a hyphen rather than trying a syllable first.

In the Sandbox, toggle **Hyphenate ragged text** beneath paragraph alignment in the Body text section, with the zone control right below it. When the body is justified, the same toggle lives in the justification settings so you can control ragged paragraph styles and callout boxes.

## Document language

The top-level `locale` tells Postext the primary language of the publication. It accepts the same values as `hyphenation.locale` and serves as its fallback—so setting `locale: 'es'` is all a Spanish book needs for Spanish hyphenation. It also selects built-in continuation labels for split tables and callouts (`(cont.)` / *Continued* vs. *Continúa*; see [Tables taller than the page](Configuration-Resources#tables-taller-than-the-page) and [Marks on a split box](Configuration-Callout-Boxes#marks-on-a-split-box)), spelled-out heading numbers (*Chapter One* vs. *Capítulo uno*; see [Spelled-out numbers](Configuration-Headings#spelled-out-numbers)), and the language metadata tagged into accessible PDFs. When unset, the engine defaults to `'en-us'`; the Sandbox defaults to the UI language and exposes the setting under **Design › Writing system**.

`locale` also determines the default resource types. Whenever `resourceTypes` is omitted, `buildDocument` builds labels via `defaultResourceTypes(locale)`, so `locale: 'de'` automatically produces *Abbildung 1.1* and *Tabelle 1.1*. If `locale` is unset, `hyphenation.locale` fills in for both resource types and table continuation strings. An explicit `resourceTypes` list always takes precedence. Older versions defaulted to English resource labels unless you called `defaultResourceTypes(locale)` manually; if you set a non-English `locale` but want English labels, pass `resourceTypes: defaultResourceTypes('en')`. Sandbox books and bundles store their own `resourceTypes` list, so existing projects remain unaffected.

Any BCP 47 tag works here, just as in `hyphenation.locale`—`'de-AT'` selects German strings. Built-in strings ship for every hyphenation language (with Ancient Greek `grc` sharing modern Greek strings), Simplified and Traditional Chinese, Japanese, and Arabic. Any other language falls back to English strings.

For Chinese, Postext accepts `zh`, `zh-Hans`, `zh-Hant`, `zh-CN`, `zh-SG`, `zh-TW`, `zh-HK`, `zh-MO`, and full forms like `zh-Hant-TW`, in any letter case with `-` or `_`. Strings follow the script resolved via `Intl.Locale(tag).maximize()`: `zh`, `zh-CN`, and `zh-SG` use Simplified, while `zh-TW`, `zh-HK`, and `zh-MO` use Traditional. Region-dependent typographic defaults follow [clreq §1.2](https://www.w3.org/TR/clreq/#x1-2-basic-features-of-chinese-script): `CN`, `SG`, and `MY` map to mainland defaults, `TW` to Taiwan, and `HK`/`MO` to Hong Kong; tags without a region follow their script (`zh-Hant` maps to Taiwan, `zh` and `zh-Hans` to the mainland).

Japanese accepts `ja`, `ja-JP`, `ja-Jpan`, and any other `ja` tag (`isJapaneseLanguage(tag)`). Since postext 1.16, Japanese has its own strings and its own typographic region (`japan`) following JLReq (see [Japanese layout](Japanese-Layout)). Any string table lacking a Japanese entry falls back to English, never Chinese. Helper functions `localeScript(tag)`, `cjkRegionOf(tag)`, `stringsKeyOf(tag)`, and `sameContentLocale(a, b)` expose these rules, and `DOCUMENT_LANGUAGES` lists all languages with built-in strings in their native names (with Ελληνικά and Ἀρχαία ἑλληνικά after the other hyphenation languages, 日本語 between the Chinese entries, and العربية), matching the Sandbox's Document language menu.

| Language | Figure: name, plural, short label | Table: name, plural, short label | Table continuation: `continuedSuffix`, `continuesMarker` |
| --- | --- | --- | --- |
| English (`en`) | Figure, Figures, Fig. | Table, Tables, Tab. | (cont.), Continued |
| Spanish (`es`) | Figura, Figuras, Fig. | Tabla, Tablas, Tabla | (cont.), Continúa |
| French (`fr`) | Figure, Figures, Fig. | Tableau, Tableaux, Tabl. | (suite), À suivre |
| German (`de`) | Abbildung, Abbildungen, Abb. | Tabelle, Tabellen, Tab. | (Forts.), Wird fortgesetzt |
| Italian (`it`) | Figura, Figure, Fig. | Tabella, Tabelle, Tab. | (segue), Continua |
| Portuguese (`pt`) | Figura, Figuras, Fig. | Tabela, Tabelas, Tab. | (cont.), Continua |
| Catalan (`ca`) | Figura, Figures, Fig. | Taula, Taules, Taula | (cont.), Continua |
| Dutch (`nl`) | Figuur, Figuren, Fig. | Tabel, Tabellen, Tab. | (vervolg), Wordt vervolgd |
| Greek (`el`, `grc`) | Εικόνα, Εικόνες, Εικ. | Πίνακας, Πίνακες, Πίν. | (συνέχεια), Συνεχίζεται |
| Russian (`ru`) | Рисунок, Рисунки, Рис. | Таблица, Таблицы, Табл. | (продолжение), Продолжение на след. стр. |
| Ukrainian (`uk`) | Рисунок, Рисунки, Рис. | Таблиця, Таблиці, Табл. | (продовження), Продовження на наст. стор. |
| Belarusian (`be`) | Малюнак, Малюнкі, Мал. | Табліца, Табліцы, Табл. | (працяг), Працяг далей |
| Bulgarian (`bg`) | Фигура, Фигури, Фиг. | Таблица, Таблици, Табл. | (продължение), Следва |
| Serbian (`sr`) | Слика, Слике, Сл. | Табела, Табеле, Таб. | (наставак), Наставља се |
| Macedonian (`mk`) | Слика, Слики, Сл. | Табела, Табели, Таб. | (продолжение), Продолжува |
| Kazakh (`kk`) | Сурет, Суреттер, Сурет | Кесте, Кестелер, Кесте | (жалғасы), Жалғасы бар |
| Kyrgyz (`ky`) | Сүрөт, Сүрөттөр, Сүрөт | Таблица, Таблицалар, Табл. | (уландысы), Уландысы бар |
| Tatar (`tt`) | Рәсем, Рәсемнәр, Рәс. | Таблица, Таблицалар, Табл. | (дәвамы), Дәвамы бар |
| Bashkir (`ba`) | Һүрәт, Һүрәттәр, Һүр. | Таблица, Таблицалар, Табл. | (дауамы), Дауамы бар |
| Tajik (`tg`) | Расм, Расмҳо, Расм | Ҷадвал, Ҷадвалҳо, Ҷадв. | (давом), Давом дорад |
| Mongolian (`mn`) | Зураг, Зургууд, Зураг | Хүснэгт, Хүснэгтүүд, Хүснэгт | (үргэлжлэл), Үргэлжлэл бий |
| Chinese, Simplified (`zh-Hans`, `zh`, `zh-CN`) | 图, 图, 图 | 表, 表, 表 | （续）, 接下页 |
| Chinese, Traditional (`zh-Hant`, `zh-TW`, `zh-HK`) | 圖, 圖, 圖 | 表, 表, 表 | （續）, 接下頁 |
| Japanese (`ja`, `ja-JP`) | 図, 図, 図 | 表, 表, 表 | （続き）, 次ページへ続く |
| Arabic (`ar`, `ar-EG`, `ar-MA`…) | شكل, أشكال, شكل | جدول, جداول, جدول | (تابع), يتبع |

Caption prefixes use the resource type's name (*Figure 1.1.*). The third built-in type, `video`, is labeled *Video* in English, German, Italian, and Dutch; *Vídeo* in Spanish, Portuguese, and Catalan; *Vidéo* in French; Βίντεο in Greek; 视频 in Simplified Chinese; 影片 in Traditional Chinese; 動画 in Japanese; and فيديو in Arabic.

Beyond figure and table labels, `locale` also adapts numbering, cross-references, bibliographies, and index conventions:

- **Chinese** numbers resources within each chapter using a hyphen (`{h1}-{n}`, e.g., 图 1-1); pairing `labelNumberGap: ''` with `labelSeparator: '　'` formats captions as 图1-1　标题 (see [Caption style](Configuration-Resources#caption-style)). Index labels use 见, 另见, 符号, and 数字 in Simplified, and 見, 另見, 符號, and 數字 in Traditional.
- **Japanese** uses the same `{h1}-{n}` numbering and sets captions as 図1-1　題 automatically without extra caption settings. Cross-references format as 第3章, 2.3節, and 12ページ; bibliographies are titled 参考文献; and the index labels symbols and numbers 記号 and 数字, formatting cross-references upright with an arrow (`→夏目漱石` for *see*, and `→夏目漱石、森鷗外も見よ` after page numbers for *see also*).
- **Arabic** numbers resources with `{h1}-{n}` (شكل 2-3), formats cross-references as الفصل 3, القسم 2-1, and ص 12, titles bibliographies المراجع, and uses انظر / انظر أيضًا, رموز, and أرقام in the index with Arabic commas and semicolons (، ؛).
- **Greek** formats cross-references as κεφάλαιο 3, ενότητα 2.1, and σ. 12, and uses Βλ., Βλ. επίσης, and Σύμβολα in the index.
- **Russian and Cyrillic** languages follow local conventions as well: Russian writes глава 3, раздел 2.1, and с. 12, with См., См. также, and Символы in the index (each Cyrillic language carries its own set). Figure captions open with the abbreviation in Russian (*Рис. 1*), Ukrainian (*Рис.*), Belarusian (*Мал.*), and Bulgarian (*Фиг.*).

For rendering, CJK documents declare their full locale tag on the HTML root (`lang` on `.pt-doc`, preserving tags like `zh-Hant-TW`) and on the 2D canvas (`ctx.lang` in Chrome 136+), ensuring browsers pick the right regional glyph variants for unified Han code points (which differ between Taiwanese and Japanese fonts). Since postext 1.30, all other documents declare their shaping language as well under the default [`bodyText.shapingLanguage: 'document'`](Configuration-Text#body-text); switching to `'host'` omits `lang` on non-CJK documents and paints canvases in the host page's language. PDF output always sets `/Lang` from `locale`—script and region included—whether or not the PDF is tagged. Right-to-left documents (Arabic, Persian, Urdu, Hebrew, and others) declare their language too, guiding OpenType `locl` glyph forms and font fallback.

```ts
const config: PostextConfig = {
  locale: 'es',
  bodyText: { textAlign: 'justify', hyphenation: { enabled: true } }, // hyphenates in Spanish
};
```

### Document digits

The top-level `numerals` option controls the digit system for every number Postext generates: page numbers and labels in the table of contents, index, and cross-references; ordered-list and footnote markers; heading and chapter counters (`{chapterNumber}`); figure numbers and references (`{h1}`, `{n}`); `{totalPages}`, `{bookTotalPages}`, and `{numberDecimal}`.

- `'latn'` writes Western Arabic digits `0–9`.
- `'arab'` writes Arabic-Indic digits `٠–٩`.
- `'arabext'` writes Persian (Extended Arabic-Indic) digits `۰–۹`.

Only decimal formats change (`decimal`, list `arabic`, or unconfigured defaults). Any explicitly requested numbering style is preserved: `lower-roman` stays `i, ii, iii`, and an explicit `arabic-indic` counter inside a Latin document still renders `١, ٢, ٣`. Postext never alters digits written in your prose.

With the default `'auto'`, Postext selects digits from `locale` via `defaultNumeralsFor(tag)`:

- `'arab'` for bare `ar` and Arabic locales outside the Maghreb (`ar-EG`, `ar-SA`, `ar-AE`, and so on). Although CLDR defaults bare `ar` and `ar-AE` to `latn`, Mashriq and Gulf book publishing uses `٠–٩`, and Postext follows editorial convention.
- `'latn'` for Maghreb Arabic (`ar-MA`, `ar-DZ`, `ar-TN`, `ar-LY`, `ar-MR`, `ar-EH`).
- `'arabext'` for Persian (`fa`), Pashto (`ps`), and Indian Urdu (`ur-IN`).
- `'latn'` for all other locales, including Pakistani Urdu.

A locale tag that explicitly specifies a numbering system (`ar-MA-u-nu-arab`) always wins. Pages numbered in non-Latin digits record `arabic-indic` or `persian` in `pageNumberFormat` so PDF page labels match. An unrecognized `numerals` value falls back to the language default and emits an `unknownNumerals` warning.

Numbers you type in markup are parsed in all three digit systems: a list item starting with `٣.` begins at 3, and attributes like `{startAt=٥}`, `:::numbering{startAt=٥}`, `:::space{lines=٢}`, and `:::part{number="٣"}` (for `{numberDecimal}`) read those digits directly.

```ts
const config: PostextConfig = { locale: 'ar' };                     // ١، ٢، ٣
const maghreb: PostextConfig = { locale: 'ar-MA' };                 // 1, 2, 3
const forced: PostextConfig = { locale: 'ar', numerals: 'latn' };   // 1, 2, 3
```

### Text direction

The top-level `direction` option sets the document's base writing direction: `'ltr'`, `'rtl'`, or `'auto'` (the default). Under `'auto'`, Postext resolves to `'rtl'` whenever `locale` uses a right-to-left script (Arabic, Persian, Urdu, Hebrew, Syriac, Thaana, N'Ko, Adlam, and others, checked via `directionOf(tag)`) and `'ltr'` otherwise.

A right-to-left publication lays out in a mirrored frame: lines begin on the right, the first column sits on the right, indents, list markers, floats, footnotes, and boxes anchor to the right, and [`page.binding: 'auto'`](Configuration-Page-and-Layout#binding) binds the book on the right. Resolved configs include `direction: 'rtl'` only for RTL documents, leaving LTR configs unchanged. Invalid values fall back to `'auto'` and emit `unknownConfigValue`. Within every line, the Unicode Bidirectional Algorithm (UAX #9) orders mixed runs naturally, so an Arabic quotation inside an English paragraph reads right to left in place.

Within a chapter, headings and `:::` containers accept `{dir=ltr}` or `{dir=rtl}`, inline runs can be isolated with `:ltr[…]` and `:rtl[…]` (see [Text direction in the markup](Document-Format-Inline-Formatting#text-direction-in-the-markup)), and table resources accept `table.direction`. A block whose direction opposes the document keeps its own starting edge—its indent, list markers, and the flush edge of its final line all move to the side where its text begins.

Alignment settings refer to logical sides of the text or body flow rather than physical sides of the paper, so an English book template adapts cleanly when switched to Arabic. You can also write `'start'` and `'end'` explicitly:

| Setting | `'left'` / `'right'` | `'start'` / `'end'` |
| --- | --- | --- |
| `textAlign` for body, headings, paragraph styles, parts, footnotes, and callout bodies; caption and caption-note `align` | Logical sides of the text: `'left'` means the line-start edge (the right edge in an Arabic paragraph, where a justified paragraph's last line aligns). | Synonyms for `'left'` and `'right'`. Resolved configs normalize to `'left'` / `'right'`; saved configs keep what you wrote. |
| Table cell `align` | Logical sides of the cell text, interpreted in the table's direction (`table.direction`). | Synonyms, interpreted in the table's direction. |
| `placement.align` (floats, narrow figures) | Logical sides of the body flow: in a right-to-left book, `'left'` is the physical right side of the sheet. | Synonyms. |
| Callout `stripe.side`, `icon.cornerSide`, `labelTab.position` (`'top-start'`, `'top-end'`) | Sides of the body flow, staying consistent across every box on the page. | Follow the box's own direction (so a `:::callout{dir=ltr}` inside an Arabic book starts on the sheet's physical left). |
| Header and footer slots; sheet-anchored design elements | Physical sides of the sheet. | Text elements only: the start and end of that element's own `direction`. |

`placement.rotate` always remains physical on mirrored pages: a clockwise rotation still turns clockwise on the sheet. Integrators inspecting layout output will find the mirrored frame on each page (`VDTPage.flow` with `direction: 'rtl'`, `pageIsMirrored(page)`) and visual run order in `VDTLine.order`, with `flowToPage` and `pageToFlow` converting between flow and physical sheet coordinates. See [Arabic layout](Arabic-Layout#direction-and-the-bidirectional-algorithm).

```ts
const arabic: PostextConfig = { locale: 'ar' };                        // right to left, bound on the right
const english: PostextConfig = { locale: 'en', direction: 'rtl' };     // forced; rarely needed
```

## Languages and scripts

Postext typesets left-to-right alphabetic scripts, right-to-left scripts, and horizontal or vertical Chinese and Japanese. See [Chinese layout](Chinese-Layout) and [Japanese layout](Japanese-Layout) for in-depth CJK guidance, and [East Asian typography](Configuration-East-Asian-Typography#east-asian-typography), [Vertical writing](Configuration-Page-and-Layout#vertical-writing), and [Binding](Configuration-Page-and-Layout#binding) for their configuration keys. Here is what each writing system receives out of the box:

- **Chinese** switches to the CJK composer whenever a paragraph contains more CJK characters than word spaces. Lines break between characters following `cjk.lineBreak` kinsoku rules (no line opens with 。, 、, 」, or ー, and none ends with 「 or （) while keeping ——, ……, numbers with signs, and Latin words intact; justified lines distribute space between characters across the measure. Punctuation compression, hanging punctuation, Han–Latin spacing, character grids, emphasis dots, proper-name and book-title marks, ruby, and warichu notes all adapt to the `locale` region, both horizontally and vertically (`layout.writingMode: 'vertical-rl'`). A Latin paragraph quoting a few CJK characters stays in optimal line breaking and can break beside them; quoting a CJK bracket, middle dot, or fullwidth sign in Latin text (〈h〉, ％) does not trigger CJK mode.
- **Japanese** uses the same composer with dedicated rules added in postext 1.16, following the W3C *Requirements for Japanese Text Layout* (JLReq) and JIS X 4051. Any `ja` locale activates the `japan` region, whose `auto` defaults enable JLReq kinsoku levels (small kana and ー never open a line), fullwidth punctuation with pair compression, an em space after ？！, opening brackets placed in the second half of paragraph indents, sesame emphasis marks, 『』 book titles, 1:2:1 furigana spacing, Japanese counters, notes, and reading-order index sorting. Earlier versions fell back to mainland Chinese defaults.
- **Korean** uses the CJK composer without hyphenation and currently applies mainland Chinese defaults (dedicated KLREQ rules are not yet implemented). Korean text breaks both at word spaces and between syllables.
- **Greek** hyphenates with monotonic (`el`) or polytonic (`grc`) patterns that keep digraphs and diphthongs intact (`ευ-χα-ρι-στώ`, `δια-δι-κα-σία`). All-caps text—in paragraphs, headings, chips, box titles, running heads, design text, cross-references, labels, and comic lettering—drops tonos, breathings, grave, circumflex, and iota subscript while retaining dialytika (*Καλημέρα* → ΚΑΛΗΜΕΡΑ, *αϋπνία* → ΑΫΠΝΙΑ, *Μοῦσα* → ΜΟΥΣΑ). Citations recognize Greek locators (`σ.`, `σσ.`, `κεφ.`, `εικ.`, `τόμ.`, `σημ.`).
- **Russian and other Cyrillic languages** (Ukrainian, Belarusian, Bulgarian, Serbian, Macedonian, Kazakh, Kyrgyz, Tatar, Bashkir, Tajik, Mongolian) include dedicated hyphenation patterns and regional editorial conventions: keeping short words, initials, and numbers attached to neighboring words, per-page footnote numbering, standalone table titles, letter numbering and spelled-out numbers, and rising spines. See [Cyrillic layout](Cyrillic-Layout) for language-by-language details.
- **Arabic and other right-to-left scripts** (Persian, Urdu, Hebrew, and others) lay out right to left—see [Arabic layout](Arabic-Layout) for the full picture. The document [`direction`](#text-direction) derives from `locale`, the Unicode Bidirectional Algorithm orders embedded Latin text and numbers, binding and first columns move to the right, and generated numbers adopt regional [digits](#document-digits). Words containing Arabic-script letters are never hyphenated, letter-spaced, or split mid-word, and justified Arabic lines stretch using both word spaces and kashidas. Vowel marks, emphasis, footnotes, and Arabic strings are detailed under [Arabic text](#arabic-text). Persian, Urdu, and Hebrew receive RTL direction, appropriate digits, and whole-word protection, though they do not yet ship with built-in UI/caption strings.

In summary, Postext ships hyphenation patterns for 21 languages (`en-us`, `es`, `fr`, `de`, `it`, `pt`, `ca`, `nl`, monotonic `el`, polytonic `grc`, and the twelve Cyrillic locales `ru`, `uk`, `be`, `bg`, `sr`, `mk`, `kk`, `ky`, `tt`, `ba`, `tg`, `mn`), and built-in resource types and continuation strings for all of those plus Chinese, Japanese, and Arabic. Chinese, Japanese, Korean, and right-to-left languages lay out without hyphenation. Any other language falls back to US English patterns (with a console warning) and English strings—for those documents, set `hyphenation.enabled: false` and supply localized `resourceTypes` and `tableStyle` continuation strings.

## Arabic text

The following options refine Arabic-script typography and have no effect on other scripts. For a complete guide to Arabic books—covering direction, binding, digits, verse, contents, and indexing—see [Arabic layout](Arabic-Layout).

- **Vowel marks and leading.** Vocalization marks (fatḥa, kasra, shadda, tanwīn, dagger alef, and Qurʾānic signs) stack above and below letters inside the existing leading without expanding line height. Each vocalized line tracks its vertical ink bounds in `VDTLine.markInk`, and column clipping expands on the first and last lines so marks are never sliced off. When a mark above one word collides with descenders or marks below the word directly above it, Postext emits an `arabicMarksExceedLeading` warning in the Sandbox's Checks panel (comparing only vertically aligned words). As a rule of thumb, partially vocalized prose works well around `1.7–1.85em` `lineHeight`, and fully vocalized verse around `1.9–2.1em`.
- **Emphasis.** Traditional Arabic typography does not use slanted italics. When `locale` uses Arabic script, `bodyText.emphasis: 'auto'` (the default) renders `*…*` in bold. Setting `'color'` sets emphasized text upright in `italicColor`, while `'overline'` draws a rule above the words (the traditional *khaṭṭ fawqī*). This applies to paragraphs, lists, blockquotes, paragraph styles, callout bodies, notes, and headings; captions, table cells, the table of contents, and the index keep their own italic settings. Regardless of mode, Postext never synthetically slants Arabic letters—in mixed italic runs, Arabic words stay upright while Latin words italicize normally. Blockquotes also default to upright in Arabic documents.
- **Tashkīl.** Setting `bodyText.tashkil: 'strip'` removes vocalization and Qurʾānic marks at layout time—ideal for producing an unvocalized edition from a vocalized manuscript. It strips fatḥa, ḍamma, kasra, tanwīn, sukūn, shadda, dagger alef (هٰذا becomes هذا), and code points U+0656–U+065F and U+06D6–U+06ED. `'strip-vowels'` keeps shadda intact, matching most modern print editions. Hamza and madda are always preserved (أ, إ, and آ remain distinct letters even when composed with combining marks). Your source Markdown stays untouched, and every rendered character still maps accurately back to its source offset.
- **Footnotes.** Set `footnotes.markerTemplate: '({n})'` for parenthesized markers like «(١)» in document digits, `numbering: 'page'` to reset numbering on every page, and `noteNumberPosition: 'inline'` to set footnote numbers inline on the baseline. Separator rules and note numbers align to the column start (the right side in RTL books).
- **Whole words.** Any word containing an Arabic-script letter is never hyphenated, broken mid-word, or letter-spaced—whether in an Arabic book or quoted inside another language. Applying `letterSpacing` to Arabic text emits `joiningScriptLetterSpacing`, and a word wider than its measure overflows rather than splitting and emits `unbreakableWordOverflow`. See [Arabic layout](Arabic-Layout#shaping-and-whole-words).
- **Kashida and verse.** Justified Arabic lines stretch gracefully using kashidas alongside word spaces (`bodyText.kashida`; see [Kashida in Arabic text](Hyphenation-and-Justification#kashida-in-arabic-text)). Classical poetry sets one *bayt* per line across two equal-width hemistichs with `:::verse` (see [`:::verse`](Document-Format-Directives#verse)).
- **Index.** Arabic indexes sort alphabetically while ignoring the definite article ال (`index.ignoreArticle`), vowel marks, and hamza seats. See [Back-of-book index](Configuration-Notes-and-References#back-of-book-index).

---

← [Configuration: body text](Configuration-Text) · [Configuration: headings](Configuration-Headings) →
