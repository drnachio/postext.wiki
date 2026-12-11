# Sandbox: agents, embedding and presets

> WebMCP tools for browser AI agents, embedding PostextSandbox in a React app with its props and CSS tokens, and the preset bundle format

*Generated from [`docs/sandbox-embedding-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/sandbox-embedding-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/sandbox-embedding), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is for developers embedding the Sandbox and teams connecting AI assistants to it. Browser-based assistants can inspect pages and edit your book directly through built-in WebMCP tools. You can drop the Sandbox into your own React app as a single component, styled with a small set of CSS variables. The appendix documents the folder and manifest structure used by sample books and exported bundles.

## Agents: WebMCP

Instead of clicking through panels or scraping the DOM, an AI assistant running in the browser can work directly on your book through [WebMCP](https://webmachinelearning.github.io/webmcp/) (`document.modelContext`). No setup is required: the Sandbox registers its tools automatically while it is on screen, and the rest of this site exposes its own site-wide tools on every page (searching the docs and the Cookbook, reading any page as Markdown, opening a recipe in the Sandbox, and switching language or theme).

The toolset mirrors the iterative loop a typographer works through by eye — make an adjustment, inspect the typeset page, and refine:

- **See** — `sandbox_get_state`, `sandbox_render_page`, `sandbox_inspect_pages`, `sandbox_inspect_point`, `sandbox_inspect_comic`, `sandbox_get_warnings`. Inspect the book's chapters, page ranges, and live UI state (current selection, notices, or pending prompts). Render any page — or a close-up crop of it — as JPEG, PNG, or WebP at a chosen width, optionally with print preview enabled. Read structured page geometry (blocks, lines, column fullness, loose lines, hyphenated line endings), query whatever sits at a given coordinate (source line, link destination, or table cell), inspect comic panels and balloons, and retrieve Checks warnings for any chapter or the whole book regardless of which chapter or viewer is currently active.
- **Change** — `sandbox_set_config`, `sandbox_get_config`, `sandbox_find_setting`, `sandbox_rename_design_item`, `sandbox_remove_design_item`, `sandbox_language_defaults`, `sandbox_print_profile`, `sandbox_save_layout_as_template`, `sandbox_edit_text`, `sandbox_write_text`, `sandbox_read_text`, `sandbox_search_text`, `sandbox_replace_text`, `sandbox_select_text`, `sandbox_undo_text`, `sandbox_manage_chapters`, `sandbox_save_resource`, `sandbox_save_font`, `sandbox_edit_comic`, `sandbox_import_word`, `sandbox_apply_word_edits`. Read or update any setting by path (`bodyText.fontSize`, `page.margins.top`, `headings.levels[level=2].fontSize`, `header.elements[id=titleOdd].italic`), edit Markdown with exact find-and-replace and undo, manage chapters, save images, SVGs, videos, formatted tables, and fonts, adjust comic panels and balloons, or import a Word file with mapped styles. Every mutating call returns the before and after values alongside updated page counts for every chapter; configuration changes also report the engine's resolved value and any cascading changes, and reject invalid values without altering the book. In a multilingual book, `scope` selects whether a setting applies to the shared configuration across all languages or only to the active edition.
- **Show** — `sandbox_set_view`, `sandbox_go_to_page`, `sandbox_run_viewer`. Switch the viewer tab, side panel, chapter-vs-book scope, zoom, fit mode, facing-page view, reader type scale, print preview, on-page guides, or the Folio magnifying glass. Navigate directly by page number, text passage, anchor, or EPUB table-of-contents entry; rebuild the PDF or EPUB, trigger printing, or play an embedded video.
- **Keep** — `sandbox_list_books`, `sandbox_open_book`, `sandbox_save_book`, `sandbox_import_book`, `sandbox_import_chapters`, `sandbox_import_idml`, `sandbox_export`, `sandbox_word_templates`, `sandbox_answer`. Browse sample books and local projects with their covers; import `.postext` archives or InDesign IDML documents; export the active book — or any saved book in the background — to PDF, EPUB, HTML, `.postext`, Word, IDML, Markdown, or JSON configuration; manage Word import templates; and reply to open Sandbox confirmation prompts.
- **Designs** — `sandbox_list_designs`, `sandbox_save_design`, `sandbox_try_design`, `sandbox_end_design_trial`, `sandbox_apply_design`, `sandbox_import_design`, `sandbox_export_design`, `sandbox_delete_design`. Browse the Design panel gallery, save designs, preview them temporarily before keeping or discarding them, apply them immediately or as a chapter style, and import or export design bundles.

Any tool that modifies the book waits for layout to settle before returning, so the next rendered page always reflects the edit — even if a different viewer tab is currently visible. Destructive or irreversible actions (deleting a chapter, resource, or project; restoring the original preset; importing a Word document over existing text; or replacing your saved copy of a book) are marked as consequential so the browser can ask for your confirmation first. Everything runs locally in your browser: agents have no access beyond what the Sandbox itself can reach.

Because WebMCP is still a draft specification, Chrome exposes it as an origin trial and behind `chrome://flags/#enable-webmcp-testing`. In browsers without native WebMCP support, the exact same tools are exposed on `window.postextWebMcp` (`listTools()`, `executeTool(name, args)`) for agents that can execute scripts in the page. When embedding the Sandbox in your own app, pass `webmcp={false}` to disable tool registration (see [Props](#props)).

For task examples and full call signatures, see [WebMCP](WebMCP).

## Hosted Sandbox in a frame

To offer the Sandbox inside your own site without building it, show the hosted page in an `iframe` and add `embed=1` to its address. The interface language comes from the path (`/en/sandbox`, `/pt/sandbox`…), and the fragment keys described under [Persistence](Sandbox-Books-Word-and-Saving#persistence) work after the query, for example `?embed=1#preset=postext-guide&lang=pt-BR`:

```html
<iframe
  src="https://postext.dev/en/sandbox?embed=1"
  title="Postext Sandbox"
  allow="clipboard-read; clipboard-write"
  style="width: 100%; height: 100dvh; border: 0"
></iframe>
```

- **`embed=1`** (also `embed` or `embed=true`) hides the cookie banner, stores nothing about consent and leaves the visit out of the site's page-view counts: the notice belongs to the page that hosts the frame. The mark lasts for the frame's session, so a link followed inside the frame keeps it; `embed=0` turns it off.
- **Without `embed=1`** the banner shows in the frame and its buttons work: the choice goes into a partitioned cookie kept for your site only or, where the browser blocks cookies in frames, into the frame's local storage.
- **Storage.** Books, fonts and drafts saved in the frame live in the browser's storage for postext.dev under your site. Browsers keep a framed site's storage apart for each embedding site, so it is not shared with what the same reader keeps at postext.dev itself.
- **Permissions.** `clipboard-read; clipboard-write` lets copy and paste work in the editor and the table editor. An `iframe` with a `sandbox` attribute needs at least `allow-scripts allow-same-origin allow-downloads allow-popups allow-modals`: scripts and same origin for the Sandbox and its storage, downloads for exports, popups for links that open a new tab, and modals for the table editor's paste prompts.

> **Runnable example: Postext · the hosted Sandbox in a frame** — Show postext.dev's Sandbox in an iframe with embed=1 and switch its language from the host page. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/sandbox-frame))

For a Sandbox on your own origin, with your own theme and props, see [Standalone usage](#standalone-usage).

## Standalone usage

The Sandbox is also a React component, `PostextSandbox`, published on npm as `postext-sandbox` and on JSR as `@postext/sandbox` (since postext-sandbox 0.1.0). It runs on your own origin: the books a reader saves stay in your site's storage, and it takes your colours, your language and your props. Its peer dependencies are React and React DOM 18 or later and `postext`.

### Installing

```bash
npm install postext-sandbox postext react react-dom
pnpm add postext-sandbox postext react react-dom
yarn add postext-sandbox postext react react-dom
bun add postext-sandbox postext react react-dom
```

From JSR, import `@postext/sandbox` in place of `postext-sandbox`:

```bash
deno add jsr:@postext/sandbox   # Deno
pnpm add jsr:@postext/sandbox   # pnpm 10.9 or later
npx jsr add @postext/sandbox    # npm
bunx jsr add @postext/sandbox   # Bun
```

JSR publishes modules only, so the stylesheet and the guide file described below come from the npm package or its CDN copy (`https://cdn.jsdelivr.net/npm/postext-sandbox/dist/styles.css`).

### A first Sandbox

```tsx
import { PostextSandbox } from 'postext-sandbox';
import 'postext-sandbox/styles.css';

export function Editor() {
  return (
    <div style={{ height: '100dvh' }}>
      <PostextSandbox locale="pt" />
    </div>
  );
}
```

The Sandbox fills its container, so give the container a height. In the Next.js App Router, put it in a client component (`'use client'`); it renders on the server without a browser API and starts its workers once it is on screen.

> **Runnable example: Postext · the Sandbox in a React page** — Install postext-sandbox from npm through esm.sh and show the Sandbox in Portuguese. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/sandbox-react))

### Language

`locale` sets the interface language and the edition of the built-in guide that opens first. The package carries the interface in the twelve languages of this site: `en`, `es`, `ca`, `zh-Hans`, `ja`, `ar`, `pt-BR`, `fr`, `de`, `it`, `el` and `ru`. A locale is matched by its full tag first and then by its language, so `pt` opens `pt-BR`, `zh` opens `zh-Hans` and `es-MX` opens `es`; a language the Sandbox does not have falls back to English. Each translation is a chunk of its own, loaded when it is first needed; the container stays empty (`aria-busy="true"`) for that moment. For Arabic, set `dir="rtl"` on the page's `<html>` element.

`labels` replaces the built-in translation. To change a few strings and keep the rest, spread a language's labels and override what you need:

```tsx
import labels from 'postext-sandbox/labels/pt-BR';

<PostextSandbox locale="pt" labels={{ ...labels, presetPostextGuideName: 'Guia do Postext' }} />;
```

The package also exports `loadSandboxLabels(locale)`, a promise of a language's full labels, `sandboxLabelLocale(locale)`, the language a locale opens, and `SANDBOX_LABEL_LOCALES`, the list above.

> **Runnable example: Postext · a host page around the Sandbox** — A language picker and a theme switch of the host's own, a starting book, the site's brand colour and the words of the book counted as the reader types. ([source](https://github.com/drnachio/postext/tree/main/docs/examples/sandbox-host))

### Styles

The Sandbox is styled with Tailwind CSS classes that read a set of CSS custom properties. There are two ways to provide them.

- **The ready stylesheet.** `import 'postext-sandbox/styles.css'` (or a `<link>` to the CDN copy) brings everything the Sandbox uses: the classes, a reset limited to the Sandbox's own elements and the default colours, light and dark. Nothing in it reaches your page outside the Sandbox, and your page's styles for plain elements (`button`, `input`, `body` fonts) do not reach the Sandbox's controls.
- **Your own Tailwind 4 build.** If your app already uses Tailwind 4, import the package's theme and let Tailwind scan the package for the classes it uses:

```css
@import "tailwindcss";
@import "postext-sandbox/theme.css";
@source "../node_modules/postext-sandbox/dist";
```

Adjust the `@source` path to where `node_modules` lies from your stylesheet. On this route the Sandbox shares your Tailwind reset and your theme, and Tailwind's classes sit in cascade layers: a rule of yours for a plain element outside any layer (`button { … }`) wins over them, so keep such rules in `@layer base`.

Either way, the colours are custom properties you can set on `:root` to match your site; the stylesheet's own values have no specificity, so a plain `:root` rule wins. Dark mode follows a `dark` class on `<html>` (or any ancestor of the Sandbox), with values of its own under `:root.dark`:

```css
:root {
  --brand: #0a7d5a;
  --brand-hover: #086a4c;
}
:root.dark {
  --brand: #5fd3a8;
  --brand-hover: #82e0bd;
}
```

- `--background`, `--foreground`: page background and main text.
- `--surface`: raised panels; `--surface-2`: hovered rows and highlighted options.
- `--slate`: secondary and muted text.
- `--rule`: hairlines and dividers; `--rule-strong`: stronger dividers on hovered controls.
- `--brand`: the accent of active panel marks, focus rings, switches and selected options; `--brand-hover`: the accent on hover; `--brand-soft`: the translucent fill behind selected options; `--brand-contrast`: the knob of an active switch.
- `--destructive`: destructive actions and errors.
- `--accent-blue`: links and secondary accents.
- `--font-sans`: the interface font; `--font-mono`: the Markdown editor's font.
- `--font-display`, `--brand-blue`, `--brand-gilt`: the typeface and colours of the logo in the activity bar.

On this site `--brand` is blue in light mode and gilt in dark mode. Earlier versions read `--gilt` and `--gilt-hover`; those are no longer used.

### What the Sandbox loads

- **The guide.** The built-in guide is one `.postext` file holding its twelve editions. By default the Sandbox fetches the copy of its own release from jsDelivr. To serve it yourself, pass `guideBundleUrl`: with Vite, `import guideBundleUrl from 'postext-sandbox/guide.postext?url'`; with webpack or Next.js, copy `node_modules/postext-sandbox/assets/postext-guide.postext` to your public folder and pass its path. A file on another origin needs CORS.
- **Fonts.** The faces a book names come from Google Fonts or, where Google Fonts lacks them, from Fontsource on jsDelivr.
- **Print profiles.** ICC output profiles come from `outputProfileBaseUrl`, by default the npm CDN copy of `postext/icc/`.
- **Designs.** The Designs gallery lists the files you pass in `designUrls`, besides the reader's own.
- **Workers.** Layout, PDF, EPUB, export, search and PDF reading each run on a module worker. Vite, webpack 5 and Next.js find them in the package and emit them with your build, with no configuration. Loaded from esm.sh, the Sandbox starts the same workers from the CDN.
- **Storage.** Books, drafts, fonts and settings are kept in IndexedDB and local storage under your origin.

### Props

| Prop | Type | Description |
| --- | --- | --- |
| `initialMarkdown` | `string` | Initial Markdown content for a fresh session. |
| `initialConfig` | `PostextConfig` | Initial layout configuration. |
| `className` | `string` | CSS class applied to the root container, in place of the default `h-full w-full`. |
| `locale` | `string` | Interface language (defaults to `'en'`), matched as described under [Language](#language). It also selects the guide edition that opens first, the localized default resource types and example resources (a preset or file in a specific language keeps its own language's resource types), and the fallback hyphenation locale for previews when the configuration does not specify one. |
| `labels` | `Partial<SandboxLabels>` | Interface strings, merged over the English defaults. When given, the built-in translation for `locale` is not loaded: spread a language's labels (`postext-sandbox/labels/<tag>`) to override only some strings. |
| `guideBundleUrl` | `string` | URL of the `.postext` file holding the built-in guide. Defaults to the copy of this release on jsDelivr; see [What the Sandbox loads](#what-the-sandbox-loads). |
| `presetSources` | `{ url: string; private?: boolean }[]` | Remote preset libraries, queried in order after the built-in preset. Each `url` is a base URL serving an `index.json` (see [Preset bundle format](#preset-bundle-format)). Setting `private: true` marks presets from that source as private and allows their `default` flag to auto-load on first visit. Unreachable sources fail quietly and contribute nothing. |
| `hashBundles` | `Record<string, (id: string, lang: string \| null) => string \| string[] \| null>` | Maps host-defined URL fragment keys to downloadable books: for example, ``{ recipe: (slug, lang) => `/cookbook/${slug}/${lang}/${slug}.postext` }`` opens that bundle for `#recipe=<slug>&lang=es`. Return a same-origin URL to a `.postext` file, an array of fallback URLs tried in order (first response wins), or `null` for an unknown id. The first visit imports the file as a local project linked to that key (`recipe:<slug>:<lang>`); subsequent visits ask whether to open your saved copy or replace it with the freshly published file, then rewrite the fragment to `#project=<id>`. |
| `hashBundleEditions` | `Record<string, (id: string) => string[] \| null \| Promise<string[] \| null>>` | Lists the published languages for each `hashBundles` key, where each language corresponds to the same link with `lang=`. Books opened through that link display those editions in the Canvas editions rail and in **Side by side**; picking one navigates to that language's link. The website uses this to list the languages a Cookbook recipe is available in. Return `null` when the editions are unknown (since postext 1.44). |
| `outputProfileBaseUrl` | `string` | Base URL for fetching print ICC output profiles at `<base>/<id>.icc` (matching the `icc/` directory of the `postext` package). Defaults to the npm CDN copy at `https://cdn.jsdelivr.net/npm/postext/icc/`; the website serves them locally from `/icc/`. |
| `designUrls` | `readonly string[]` | Same-origin URLs of `.postext` design files shipped in the Design panel's **Designs** gallery, loaded the same way as a user-imported design. The website passes the four bundles published under `public/designs/`. When omitted, the gallery lists only your saved designs and sample-book designs. |
| `onConfigChange` | `(config) => void` | Called whenever the layout configuration changes. |
| `onMarkdownChange` | `(markdown) => void` | Called whenever the Markdown content changes. |
| `webmcp` | `boolean` | Registers the Sandbox's [WebMCP tools](#agents-webmcp) for browser agents while mounted. Defaults to `true`. |
| `themeToggle` | `ReactNode` | Custom theme-toggle control rendered at the bottom of the activity bar. |
| `languageSwitcher` | `ReactNode` | Custom language-switcher control rendered at the bottom of the activity bar. |
| `homeUrl` | `string` | When provided, renders the default home logo link at the top of the activity bar pointing to this URL. |
| `homeLink` | `ReactNode` | Custom element for the home slot, replacing the default logo link (takes precedence over `homeUrl`). |

## Preset bundle format

A preset source is a static directory served over HTTP whose root contains an `index.json` catalogue pointing to individual preset folders. Each folder holds a `preset.json` manifest alongside the Markdown chapters, resources, and font files it references. The `scripts/presets/` tooling in the repository scaffolds bundles in this exact structure, and a `.postext` file exported from the Sandbox is simply one such preset directory packed into a zip archive (minus `index.json`).

```
<presets-root>/
  index.json
  <preset-dir>/
    preset.json
    chapters/              one .md per chapter, in order (a version 1 manifest names a single document instead)
    resources/             figures: .svg / .png / .jpg / .jpeg / .webp / .gif (+ optional .pdf print masters)
    fonts/                 .otf / .ttf / .woff2 single faces
```

### `index.json`

```jsonc
{
  "version": 1,
  "presets": [
    {
      "id": "acme-journal",          // stable id, [a-z0-9-]
      "dir": "acme-journal",         // directory name relative to index.json
      "name": "Acme Journal",
      "description": "Two-column journal article",   // optional
      "locale": "en",                 // optional
      "default": true,                // optional, at most one
      "locales": ["en", "es"],        // optional: every locale the bundle carries
      "openLocale": "en",             // optional: the locale it opens in when none is asked for
      "thumbnail": "thumbnail.jpg",   // optional: preview shown in the picker
      "license": "CC BY 4.0",         // optional: shown as a tag
      "credits": "Text and images: ESO",  // optional: one line under the description
      "tags": ["magazine", "two-column"], // optional
      "binding": "left"               // optional: the edge the website's shelf draws the spine on ("right" for a right-bound book)
    }
  ]
}
```

### `preset.json`

```jsonc
{
  "version": 2,
  "id": "acme-journal",
  "name": "Acme Journal",
  "description": "Two-column journal article",       // optional
  "locale": "en",                                     // optional
  "default": true,                                    // optional
  "configVersion": 22,                                // optional: the configuration rules `config` is written for
  // The same optional showcase fields as the index entry:
  // "locales", "openLocale", "thumbnail", "license", "credits", "tags"

  // The book's chapters, in order — or one list per locale
  "chapters": [
    { "title": "Introduction", "file": "chapters/01-introduction.md" },
    { "title": "Methods", "file": "chapters/02-methods.md" }
  ],
  // "chapters": { "en": [ … ], "es": [ … ] },
  // Version 1 manifests use a single document instead and are still accepted:
  // "version": 1, "markdown": "article.md"  (or a locale → file map)

  // Optional PostextConfig JSON (page, margins, columns, typography...).
  // Do NOT put customFonts here: fonts come from the `fonts` array below.
  "config": { },

  "resources": [
    {
      "id": "fig-1-1",                 // referenced from markdown (:ref)
      "typeId": "figure",              // resource type id (figure, table, ...)
      "kind": "svg",                   // "svg" | "bitmap" | "table"
      "file": "resources/fig-1-1.svg", // svg/bitmap only, relative to preset.json
      "width": 240.5,                  // optional, pt (svg) / px (bitmap)
      "resolution": 300,               // optional, bitmap only: ppi at its natural print size
      "pdfFile": "resources/fig-1-1.pdf", // optional, svg only: vector print master (see notes)
      "height": 180,                   // optional
      "caption": "Caption text",
      "altText": "Accessible description",            // optional
      "safeArea": { "x": 0.18, "y": 0.25, "width": 0.5, "height": 0.6 }, // optional, svg/bitmap only: the part always shown, in fractions of the picture
      "placement": { "position": "top", "span": "column" },  // optional
      "note": "Source: ...",                          // optional
      "table": { "model": { "rows": [[{ "content": "A", "isHeader": true }]], "headerRowCount": 1 } }
                                                      // kind "table" only
    }
  ],

  "fonts": [
    {
      "name": "Some Family",           // family name used by the config
      "fallback": "Source Serif 4",    // optional: an open family of similar width for faces the bundle leaves out
      "variants": [
        { "weight": 400, "style": "normal", "file": "fonts/SomeFamily-Regular.otf" },
        { "weight": 400, "style": "italic", "file": "fonts/SomeFamily-Italic.otf" },
        { "weight": 700, "style": "normal", "file": "fonts/SomeFamily-Bold.otf" }
      ]
    }
  ]
}
```

Key manifest details and loading behavior:

- **Identity and showcase metadata.** `id` in `preset.json` must match its `index.json` entry. Once the preset loads, its manifest values for `description`, `locale`, `default`, `locales`, `openLocale`, `license`, `credits`, and `tags` take precedence over the index entry. Set `openLocale` (which must appear in `locales`) whenever the original edition is not in the reader's UI language — for example, the 紅樓夢 showcase sets `openLocale: "zh-Hant"` so English readers still open the Chinese original first rather than the translation; the home page's shelf honours it too. Without `openLocale`, the Sandbox picks the UI language. In the Books picker, `locales` (or `locale`) and `license` appear as tags, `credits` prints beneath the description, and `thumbnail` (a small cover image relative to the preset directory) replaces the row's checkmark column and carries over as the cover if the user chooses **Make my own copy**. The public showcase presets in `apps/web/public/presets/` exercise every field and include a `CREDITS.md` documenting each text and image source.
- **Configuration version (`configVersion`).** Optional field declaring which engine rule set `config` and `localized` overrides target. Every exporter stamps it with the engine's `CONFIG_VERSION` (`21` in this release); use `21` when authoring a manifest by hand for current rules. A manifest without `configVersion` is treated as written by postext 1.4 or earlier, pinning its legacy rules so pages do not reflow: heading breaks, maths size, inline figure spacing (in body text and in boxes), heading marks, drop caps, room under a colon line, box cuts, breaks at dashes and compound hyphens, ragged text breaking, splits under a heading, and spacing under paragraph containers (see *Heading breaks saved by postext 1.4 or earlier*, *Maths size saved before postext 1.5*, *Inline figures saved before postext 1.5*, *Inline figures in boxes saved before postext 1.5*, *Heading marks and drop caps saved before postext 1.5*, *Lists after a colon saved before postext 1.5*, *Box cuts saved before postext 1.5*, *Dashes and ragged text saved before postext 1.5*, *Compounds saved before postext 1.5*, *Splits under a heading saved before postext 1.5* and *Paragraph containers saved before postext 1.5* under [Persistence](Sandbox-Books-Word-and-Saving#persistence)). Prerelease manifests stamped `3`–`7` receive only the pins introduced after their stamp (`3` gets maths size, inline gap, and the rule-6, rule-7, and rule-8 pins; `4` gets inline gap and rules 6–8; `5` gets rules 6–8; `6` gets rules 7–8; `7` gets rule 8 alone). Manifests stamped `8`–`20` (postext 1.5–1.57) receive the pins introduced after their stamp (see [Bundles written by postext 1.4 or earlier](Programmatic-Usage-Bundles#bundles-written-by-postext-14-or-earlier)), and anything stamped `20` or lower replaces shared top-level keys whole with `localized` overrides rather than merging field by field.
- **Initial view (`view`).** Optional hint controlling how the Sandbox opens the bundle. Setting `{ "canvasScope": "book" }` displays the entire book continuously on the canvas (see [Books and chapters](Sandbox-Books-Word-and-Saving#books-and-chapters)); when omitted, the canvas opens one chapter at a time. Exported books preserve this setting, though books with more than 200 chapters always open one chapter at a time regardless of the manifest.
- **Partial-book continuation (`start`).** Optional starting counters for a bundle representing a slice of a larger book — for example, `{ "pageIndexOffset": 57, "pageNumbering": { "startAt": 58 }, "headings": { "h1": 3 } }` starts on page 58 (an even page) at chapter 4. It corresponds to the first chapter's `continuation` option in `buildDocument`: the Sandbox lays the book out from that offset, preserves it in project storage, and writes it back on export (no UI panel edits it). Each `localized` entry may carry its own `start` for that edition.
- **Per-language overrides (`localized`).** Holds locale-specific adjustments for multilingual bundles, such as `{ "es": { "config": { … }, "resources": [ { "id": "fig-1", "caption": "…", "note": "…", "altText": "…" } ] } }`. When chapters load for a locale, its `config` overrides merge field by field over the shared `config` under `configVersion` 21 (see [General settings and per-language overrides](Programmatic-Usage-Bundles#general-settings-and-per-language-overrides)), and its `resources` entries merge captions, notes, alt text, and table cells by `id`; locales without an entry inherit the shared wording. A localized entry can also specify its own `view` — for instance, 紅樓夢 opens its Chinese editions in whole-book mode while opening Joly's English translation, which is much heavier to paint whole, one chapter at a time (`"en": { "view": { "canvasScope": "chapter" } }`).
- **Chapter lists (`chapters` and `markdown`).** Version 2 manifests provide `chapters` as either an ordered array of `{ title, file }` objects or a map from locale tag to chapter list; version 1 manifests with a single `markdown` file (or locale-to-file map) remain supported, though the Sandbox always exports version 2. When choosing a locale, the Sandbox matches in order: exact tag (case-insensitive), same language and script (`zh-TW` matches `zh-Hant` before `zh-Hans`), same language in another script (`zh-TW` falls back to bare `zh`), the preset's own `locale`, and finally the first entry. Only that locale's chapter files are fetched. If a chapter omits `title`, the Sandbox derives it from the file's first level-1 heading.
- **Resource dimensions and resolution.** `width` and `height` are optional for `svg` and `bitmap` resources; when omitted, they are read directly from the file on load. Bitmaps may also record `resolution` (their natural print ppi) and `fileResolution` (the resolution declared inside the image file, read on load when `layout.bitmapResolution` is `'file'`).
- **Vector PDF print masters (`pdfFile`).** Available on `svg` resources to point to a single-page PDF of the same artwork (typically the original Illustrator or vector export). The PDF exporter embeds that page verbatim — preserving fonts, gradients, and colour spaces — while the canvas and HTML previews continue using the SVG. Single-ink mode ignores `pdfFile` because recolouring operates on SVG markup, and a missing PDF simply drops the print master without dropping the figure. Editing the SVG source in the resource detail panel detaches the print master (since it no longer matches the edited markup) so subsequent PDF exports use the edited SVG; use **Restore the original…** in the Books panel to recover it. SVGs without a print master emit as native PDF vector paths whenever they stay within the PDF backend's supported subset (basic shapes, paths, groups, `use`, clip paths, solid fills and strokes, opacity, and `text` / `tspan` runs in loaded custom or Google fonts), and rasterise at 600 dpi otherwise.
- **Fonts inside SVG text.** SVG `text` elements render in your book's real fonts across every output. Previews and EPUBs embed the referenced faces directly inside the SVG (because an `<img>` cannot inherit page fonts), using uploaded custom families or the matching Fontsource slices for Google fonts; PDF export emits selectable text runs in the same embedded faces. Match the `font-family` string to the exact name shown in the Fonts panel. Individual resources can opt out by setting `"inlineFonts": false` (`svg.inlineFonts`).
- **Protected SVG editing.** By default, the Sandbox's SVG source editor only permits editing inside tinted text nodes so you can translate or correct labels without breaking geometry. Clicking the lock button in the editor header unlocks the full markup (coordinates, colours, structure); locking it again rescans the text nodes.
- **Tables (`table.model`).** Uses Postext's `TableModel`: `rows` is a row-major array of cells (`content`, plus optional `colSpan`, `rowSpan`, `isHeader`, `align`, and `verticalAlign`), `headerRowCount` specifies how many leading rows repeat as headers, and `columnWidths` supplies optional relative column weights. `table.styleId` optionally references one of `config.tableStyles`.
- **Fonts and non-redistributable stand-ins.** Font files persist in IndexedDB under IDs derived from the preset ID and file path, and their families are appended to `config.customFonts` when the preset loads. A missing or malformed `index.json` simply yields no presets rather than throwing an error. When a bundle cannot redistribute a licensed family, list it with `"redistributable": false`, an empty `variants` array, and a `"fallback"` naming an open family of comparable width (since postext 1.42): the Sandbox, CLI, and embedded hosts substitute that stand-in family so line breaks stay close instead of falling back to the default body face.
- **Live reload via `fingerprint.json`.** `<preset-dir>/fingerprint.json` is optional and, on the development route, **virtual**: when absent on disk, `GET` returns `{ "fingerprint": "<sha1 hex>", "files": <n> }` hashed from file metadata (relative path, mtime, and size up to four levels deep, skipping dotfiles and `node_modules`) with `Cache-Control: no-store`. The Sandbox polls this endpoint to pick up local bundle edits automatically (see [Books panel](Sandbox#books-panel)). Static hosts can publish a real `fingerprint.json` with the same shape, or omit it to disable polling.
