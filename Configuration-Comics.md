# Configuration: comics

Part of the [Configuration](Configuration) reference.

*Generated from [`docs/configuration-comics-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/configuration-comics-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/configuration-comics), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## Comics

The `comics` object controls everything specific to comic pages (`:::page`), strips (`:::strip`), and spreads: the page frame and panel gutters, panel borders and fills, book-wide lettering conventions, balloon styles, and the cast of characters.

Only documents that actually contain comic blocks read this section. Regular prose books ignore it completely, and a comic document with no `comics` block automatically inherits sensible defaults for its document language. To learn the markup for writing pages, panels, and dialogue, see the [Comics](Comics) guide.

```ts
const config: PostextConfig = {
  comics: {
    readingDirection: 'auto',
    gutter: { horizontal: { value: 5, unit: 'mm' }, vertical: { value: 2.5, unit: 'mm' } },
    panel: { borderWidth: { value: 0.8, unit: 'pt' }, borderStyle: 'rough' },
    panelStyles: [{ id: 'night', background: { hex: '#14142b', model: 'hex' }, borderColor: { hex: '#ffffff', model: 'hex' } }],
    lettering: { fontSize: { value: 8.5, unit: 'pt' }, textTransform: 'uppercase' },
    balloonStyles: [{ id: 'eerie', shape: 'wavy', italic: true }],
    cast: [{ id: 'maya', name: 'Maya' }, { id: 'tomas', name: 'Grandpa Tomás' }],
  },
};
```

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `readingDirection` | `'auto' \| 'ltr' \| 'rtl'` | `'auto'` | The order in which panels read across each tier. `'auto'` reads right-to-left in RTL documents, vertical documents, Japanese, and Traditional Chinese, and otherwise follows `artDirection` (including Simplified Chinese and Korean). A page's own `direction` attribute overrides this setting. When `page.binding` is `'auto'`, a book with right-to-left comics is automatically bound on the right. |
| `artDirection` | `'ltr' \| 'rtl'` | `'ltr'` | The reading direction the artwork was drawn for—use `'rtl'` for manga. |
| `mirrorArt` | `boolean` | `false` | Flips panel artwork horizontally on pages whose reading direction opposes `artDirection`. Set `mirror=false` on an individual panel to keep its artwork unflipped. |
| `frame.margins` | `PageMargins` | the page margins | Dedicated margins for comic pages (`top`, `bottom`, `left`, `right`, `mirror`). Panels are cut from the frame inside these margins; when omitted, they use the page's normal text area. |
| `gutter.horizontal` | `Dimension` | `4mm` | Space between horizontal tiers (rows of panels). Overridden by a page's `gutter` attribute. |
| `gutter.vertical` | `Dimension` | `2mm` | Space between side-by-side panels within the same tier. |
| `panel` | `PanelStyleConfig` | see below | Default style applied to every panel. |
| `panelStyles` | `NamedPanelStyleConfig[]` | `[]` | Named panel styles applied via `:::page{style=…}` or `::panel{style=…}`. Each entry requires an `id`, accepts an optional `name` (for editor UIs only), and supports every panel style field; omitted fields inherit from `panel`. |
| `lettering` | `LetteringConfig` | see below | Book-wide typeface, size, and typographic rules shared by all balloons. |
| `balloonStyles` | `BalloonStyleConfig[]` | the nine built-in styles | Balloon style definitions by ID. The nine built-in styles are always available: reusing a built-in `id` customizes that style, while a new `id` defines a custom style inheriting from `speech`. |
| `cast` | `ComicCastMember[]` | `[]` | Character definitions for the book (see [Cast](#cast)). |
| `runningHeads` | `boolean` | `false` | Prints running heads and folios on comic pages. When `false`, comic pages show only panels, though their page numbers still advance. |
| `viewerLeaf` | `ComicViewerLeafConfig` | unset | For host environments whose pages are not print leaves: lays comic pages onto a virtual print leaf (`width`, `height`, `margins`) scaled to `fitWidth` px (and at most `fitHeight` px tall) at the top of the page. Set automatically by the Sandbox HTML viewer and never saved with a document. |

### Panel styles

`comics.panel` sets the baseline appearance for every panel in the book, while each entry in `comics.panelStyles` defines a reusable variant—for flashbacks, night sequences, or borderless bleeds—inheriting any fields you leave unset.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `borderWidth` | `Dimension` | `1pt` | Stroke thickness along the panel outline; set `0` to draw no border. |
| `borderColor` | `ColorValue` | black | Panel border color (can link to a palette entry). |
| `borderRadius` | `Dimension` | `0` | Corner radius for rectangular panels, clamped to half the shorter side. Panels sliced by slanted gutters always keep sharp corners. |
| `borderStyle` | `'solid' \| 'rough' \| 'none'` | `'solid'` | Draws a crisp geometric border, a subtly hand-drawn wobbly line (seeded per panel so builds stay deterministic), or no border at all. |
| `background` | `ColorValue` | white | Background fill behind the artwork—visible inside empty panels and in the letterbox bands around images fitted with `contain`. |
| `fit` | `'cover' \| 'contain'` | `'cover'` | `cover` scales and crops the image to fill the panel without cutting into its safe area; `contain` shows the entire image uncropped. |
| `bleed` | `boolean` | `false` | Extends panels in this style past the page frame to the trim edge and bleed zone on every side that meets the frame. |

### Lettering

Consistent lettering scale is what makes a comic page read effortlessly. `comics.lettering` defines one baseline text size and house style for the entire book: individual balloon styles can scale it proportionally via `fontScale`, and Postext never shrinks text to cram it into a tight balloon.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fontFamily` | `string` | by language | Base lettering typeface. When unset, Postext selects a language-appropriate default via `defaultComicFont(locale)`: `Comic Neue` for Latin scripts, `Zen Antique` for Japanese, `Noto Sans SC` for Simplified Chinese, `LXGW WenKai TC` for Traditional Chinese, `Playpen Sans Arabic` for Arabic, Persian, and Urdu, and `Comic Relief` for Greek and Cyrillic. |
| `fontSize` | `Dimension` | `7.5pt` | Baseline size of balloon text. Printed comics are typically lettered between 7 and 9 pt. |
| `lineHeight` | `number` | `1.15` | Line spacing as a multiple of `fontSize`. When left at the default, vertical, Chinese, and Japanese balloons automatically widen to 1.5, and Arabic balloons to 1.45. |
| `color` | `ColorValue` | black | Default text color for all balloons. |
| `bold`, `italic` | `boolean` | `false` | Renders all lettering in bold or italic. Chinese, Japanese, and Arabic lettering is never slanted. |
| `letterSpacing` | `Dimension` | `0` | Extra tracking between letters; `em` values are relative to the balloon's font size. Never applied to Arabic, and never breaks existing ligatures. |
| `writingMode` | `'auto' \| 'horizontal' \| 'vertical'` | `'auto'` | `'auto'` sets Japanese, Traditional Chinese, and vertical documents in vertical columns, and everything else horizontally. Individual script lines can override this with the `vertical` or `horizontal` flag (see [Comics › Lettering](Comics#lettering)). |
| `textTransform` | `'none' \| 'uppercase'` | `'none'` | Sets dialogue in all caps—the classic look of American and European comics. Unicameral scripts without case are unaffected. |
| `dropFinalStop` | `'auto' \| boolean` | `'auto'` | Omits a trailing period at the end of a balloon (such as `。` in manga). `'auto'` enables this for Japanese and Chinese only. |
| `doubleDash` | `boolean` | `false` | Renders em dashes as `--`, following traditional American comic lettering practice. |
| `inset` | `Dimension` | `1.5mm` | Clearance kept between a balloon and its panel border. Captions set flush against the border (`butt: true`) ignore this margin. |
| `joinSameSpeaker` | `'butt' \| 'connector' \| 'none'` | `'butt'` | Controls how consecutive balloons from the same speaker connect: merged directly into one outline (`'butt'`), linked by a narrow bridge (`'connector'`), or kept separate (`'none'`). A script line can override this with `join` or `join=false`. |
| `maxColumnChars` | `number` | `8` | Maximum number of characters per column in vertical lettering. Sound effects wrap after five characters. |
| `strictPlacement` | `boolean` | `true` | Prevents reshaped balloons from splitting Chinese words to squeeze into a panel. Any split that breaks a word kept intact in the balloon's preferred shape carries a higher penalty than reading order, so layout moves the balloon or reorders candidates first. Japanese lettering (broken by phrases) is unaffected. Set `false` to restore Postext 1.27 behavior; documents containing comics saved prior to 1.28 default to `false`. |

### Balloon styles

Each entry in `comics.balloonStyles` overlays one of the nine built-in styles (`speech`, `thought`, `whisper`, `shout`, `radio`, `caption`, `inner`, `note`, `sfx`) when you reuse its `id`, or extends `speech` when you introduce a new `id`. The defaults below belong to `speech`; see the [Comics page](Comics#balloon-styles) for how each built-in style varies from it. All `em` lengths scale relative to the balloon's own text size.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Identifier referenced in script lines, such as `ben{whisper}: …` or `style=whisper`. |
| `name` | `string` | `id` | Human-readable label shown in editor interfaces only. |
| `shape` | `'oval' \| 'rounded' \| 'rectangle' \| 'cloud' \| 'burst' \| 'wavy' \| 'electric' \| 'none'` | `'oval'` | Outline drawn around the text. `'none'` places lettering directly over the artwork. |
| `fill` | `ColorValue` | white | Interior fill color of the balloon. |
| `stroke` | `ColorValue` | black | Stroke color of the balloon outline. |
| `strokeWidth` | `Dimension` | `0.6pt` | Thickness of the balloon outline. |
| `dash` | `boolean` | `false` | Draws a dashed outline, commonly used for whispers. |
| `double` | `boolean` | `false` | Draws a double-lined outline. |
| `wobble` | `number` | `0` | Hand-drawn irregularity along the outline, from 0 to 1. Seeded from the balloon so builds remain identical. |
| `roundness` | `number` | `2.2` | Superellipse exponent for oval balloons: 2 produces a true ellipse, while higher values square off the sides. |
| `burstPoints` | `number` | `14` | Number of spikes on a burst balloon; `0` derives the spike count automatically from the perimeter. |
| `burstDepth` | `number` | `0.22` | Depth of a burst's spikes, expressed as a fraction of the balloon body's radius. |
| `padding` | `Dimension` | `0.55em` | Breathing room between the text block and the balloon outline. |
| `aspect` | `number` | `1.6` | Target width-to-height ratio that the line breaker aims for in horizontal lettering. |
| `tail` | `'curved' \| 'wedge' \| 'bubbles' \| 'zigzag' \| 'none'` | `'curved'` | Pointer style connecting the balloon to its speaker. |
| `tailWidth` | `Dimension` | `0.9em` | Width of the tail where it joins the balloon outline. |
| `tailReach` | `number` | `0.55` | How far the tail extends toward the speaker, as a fraction of the distance from the outline to the target anchor. |
| `target` | `'mouth' \| 'head'` | `'mouth'` | Which speaker anchor the tail aims at: `'mouth'` for spoken dialogue or `'head'` for thought balloons. |
| `position` | `'auto' \| 'top-start' \| 'top-end' \| 'bottom-start' \| 'bottom-end' \| 'top' \| 'bottom'` | `'auto'` | Default placement when a script line does not pin coordinates: positioned automatically by the letterer, or anchored to a specific panel corner or edge. |
| `butt` | `boolean` | `false` | Sets a corner- or edge-anchored balloon flush against the panel border—standard for narrative captions. |
| `fontFamily` | `string` | the lettering face | Typeface for this style. The built-in `sfx` style automatically selects a language-appropriate display face via `defaultComicSfxFont(locale)`: `Bangers` for Latin scripts, `Dela Gothic One` for Japanese, Greek, and Cyrillic, `ZCOOL KuaiLe` for Simplified Chinese, `LXGW WenKai TC` for Traditional Chinese, and `Lalezar` for Arabic. |
| `fontScale` | `number` | `1` | Size multiplier relative to `comics.lettering.fontSize`. |
| `bold`, `italic` | `boolean` | the lettering's | Overrides bold or italic styling for this balloon type. |
| `color` | `ColorValue` | the lettering's | Text color for this style. |
| `textTransform` | `'none' \| 'uppercase'` | the lettering's | Sets all capitals for this style. |
| `letterSpacing` | `Dimension` | the lettering's | Extra tracking between letters for this style. |
| `align` | `'center' \| 'start'` | `'center'` | Horizontal alignment of lines inside the balloon. |
| `halo` | `Dimension` | none | Thickness of a protective outline stroked behind the letters so sound effects and unboxed text stay legible over detailed art. |
| `haloColor` | `ColorValue` | white | Color of the text halo. |
| `rotate` | `number` | `0` | Clockwise rotation in degrees. Overridden by a script line's own `rotate` attribute. |
| `skew` | `number` | `0` | Slant angle in degrees, applied before `rotate`: positive leans forward like italic, negative leans back. To match perspective on an angled sign or book cover, align the top edge with `rotate` and the vertical sides with `skew`. Overridden by a line's `skew` attribute. |

### Cast

Registering your characters in `comics.cast` connects each speaker key in your script to a display name—used in HTML output, reflowable EPUBs, and editor interfaces—and lets you give specific characters their own signature balloon style, color, fill, or typeface.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | required | Speaker key used in comic scripts and artwork anchor definitions. |
| `name` | `string` | `id` | Display name printed before the character's dialogue in HTML and reflowable EPUB exports, and shown in editors. |
| `balloonStyle` | `string` | `speech` | Default balloon style for lines by this character that do not specify one explicitly. |
| `color` | `ColorValue` | the style's | Default text color for this character's balloons. |
| `fill` | `ColorValue` | the style's | Default background fill for this character's balloons. |
| `fontFamily` | `string` | the style's | Default typeface for this character's balloons. |

Style overrides cascade from most specific to most general: a script line's own `color` and `font` override the cast entry, and the cast entry overrides the balloon style. Every comic color accepts a palette entry, so linked colors update automatically whenever you change the book's palette.

```ts
const resolved = resolveComicsConfig(config.comics, 'ja');
// => every field populated; Zen Antique and Dela Gothic One selected as faces

const minimal = stripComicsDefaults(config.comics, 'ja');
// => undefined when every value matches the locale defaults

const shout = pickBalloonStyle(resolved, 'shout'); // built-in shout merged with book overrides
const night = pickPanelStyle(resolved, 'night');   // named panel style, falling back to default panel
```

---

← [Configuration: exercises](Configuration-Exercises) · [Configuration: composed pages](Configuration-Composed-Pages) →
