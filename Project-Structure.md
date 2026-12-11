# Project Structure

Postext is a **pnpm + Turborepo monorepo**. The engine, its output packages, the Sandbox, the website, the Cookbook and the agent skill live in one repository and build together.

```
postext/
├── apps/
│   └── web/                  # Next.js site: landing, docs, Sandbox, Cookbook, glossary (postext.dev)
├── packages/
│   ├── postext/              # Layout engine (npm: postext)
│   ├── postext-pdf/          # PDF writer (npm: postext-pdf)
│   ├── postext-epub/         # EPUB 3 writer (npm: postext-epub)
│   ├── postext-scorm/        # SCORM 1.2 / 2004 packages (npm: postext-scorm)
│   ├── postext-folio/        # 3D book viewer (npm: postext-folio)
│   ├── postext-citeproc/     # CSL citations (npm: postext-citeproc)
│   ├── postext-idml/         # InDesign (IDML) export and import (npm: postext-idml)
│   ├── postext-viewer/       # Embeddable page viewer & page editor (npm: postext-viewer)
│   ├── postext-sandbox/      # Standalone Sandbox React component (npm: postext-sandbox)
│   ├── postext-cli/          # Command line, self-contained executables (npm: postext-cli)
│   ├── postext-python/       # Python wrapper over the command line (PyPI: postext)
│   ├── postext-rust/         # Rust crate over the command line (crates.io: postext)
│   └── typescript-config/    # Shared strict TSConfig presets
├── docs/                     # MDX docs, <topic>-<locale>.mdx in twelve locales
│   └── examples/             # Runnable examples embedded in the docs as CodePens
├── cookbook/                 # Cookbook recipes, one folder each, plus registries and the pen kit
├── plugins/postext/          # Agent skill postext-port (Claude Code plugin and skills.sh)
├── rust/                     # Knuth-Plass line breaker in Rust, compiled to WebAssembly
├── .claude-plugin/           # Claude Code plugin marketplace manifest
├── scripts/presets/          # Showcase book pipelines and the layout regeneration used by releases
├── scripts/                  # Also the source-size gate and the settings coverage check
├── patches/                  # pnpm patches (wawoff2)
├── .github/workflows/        # CI, Release (npm, JSR, PyPI, Homebrew, Scoop), Python, showcase layouts
├── turbo.json                # Task pipeline
└── pnpm-workspace.yaml       # Workspace definition
```

## Apps

| App | Purpose |
|---|---|
| [`apps/web`](https://github.com/drnachio/postext/tree/develop/apps/web) | Next.js 16 + Tailwind CSS 4 site at [postext.dev](https://postext.dev), in twelve languages: English, Spanish, Catalan, French, German, Italian, Brazilian Portuguese, Greek, Russian, Simplified Chinese, Japanese and Arabic (`next-intl`). Hosts the docs (68 chapters rendered from `docs/`, with 804 localized SVG illustrations), the Sandbox, the Cookbook (232 recipes rendered from `cookbook/`), the glossary, the accessibility statement, Markdown versions of every page (`/<locale>/<page>.md`, `llms.txt`, `llms-full.txt`), IndexNow (`scripts/seo/indexnow.ts`), CJK font slicing (`scripts/fonts/cjk.ts`), and the showcase bundles (`public/presets`). Scripts: `scripts/cookbook` (the `pnpm cookbook` tool) and `scripts/wiki` (this wiki's generator). |

## Packages

| Package | Published as | Purpose |
|---|---|---|
| [`packages/postext`](https://github.com/drnachio/postext/tree/develop/packages/postext) | `postext` | Semantic content in, layout geometry out; canvas and HTML renderers, worker, bundles, React. |
| [`packages/postext-pdf`](https://github.com/drnachio/postext/tree/develop/packages/postext-pdf) | `postext-pdf` | PDF from the same layout. |
| [`packages/postext-epub`](https://github.com/drnachio/postext/tree/develop/packages/postext-epub) | `postext-epub` | EPUB 3, fixed layout or reflowable. |
| [`packages/postext-scorm`](https://github.com/drnachio/postext/tree/develop/packages/postext-scorm) | `postext-scorm` | SCORM packages for learning platforms, from the EPUB writer's content. |
| [`packages/postext-folio`](https://github.com/drnachio/postext/tree/develop/packages/postext-folio) | `postext-folio` | 3D book viewer. |
| [`packages/postext-citeproc`](https://github.com/drnachio/postext/tree/develop/packages/postext-citeproc) | `postext-citeproc` | Citation engine with bundled CSL styles and locales. |
| [`packages/postext-idml`](https://github.com/drnachio/postext/tree/develop/packages/postext-idml) | `postext-idml` | IDML export from the page display list, the typed IDML reader and the importer; `corpus/` holds the generators of the documents made in InDesign that its tests read. |
| [`packages/postext-viewer`](https://github.com/drnachio/postext/tree/develop/packages/postext-viewer) | `postext-viewer` | Embeddable page viewer and on-page Markdown editor (`<PostextViewer>`, `<PageEditor>`) for CMS & review hosts. |
| [`packages/postext-sandbox`](https://github.com/drnachio/postext/tree/develop/packages/postext-sandbox) | `postext-sandbox` | Standalone Sandbox UI (`<PostextSandbox />`): library, editor, Design panel, previews, checks, storage. |
| [`packages/postext-cli`](https://github.com/drnachio/postext/tree/develop/packages/postext-cli) | `postext-cli` | The `postext` command line, compiled with Bun into one executable per system. |
| [`packages/postext-python`](https://github.com/drnachio/postext/tree/develop/packages/postext-python) | `postext` on PyPI | The command line as a Python library; pure Python, tested with pytest. |
| [`packages/postext-rust`](https://github.com/drnachio/postext/tree/develop/packages/postext-rust) | `postext` on crates.io | The command line as a Rust crate with typed builders. |
| `packages/typescript-config` | *(internal)* | Shared TypeScript configuration. |

See [[Packages]] for entry points and [[API Reference|API-Reference]] for exports.

## Inside the engine

The main folders of [`packages/postext/src`](https://github.com/drnachio/postext/tree/develop/packages/postext/src):

| Folder | Role |
|---|---|
| `parse/` | Markdown, directives, inline marks, citations and index marks to content blocks. |
| `measure/` | Text measurement through Pretext, rich text, hyphenation hooks, the measurement cache. |
| `knuthPlass/` | Line breaking. |
| `pipeline/` | `build.ts` (the orchestrator, over `build/`) and the passes in folders by topic: `blocks/`, `floats/`, `columns/`, `callouts/`, `references/` (footnotes, citations, link notes), `resources/`, `pages/`, `sections/`, `composedPages/`. |
| `defaults/` | Defaults, resolvers and strippers for each configuration section. |
| `design/` | Header, footer and opener design slots. |
| `table/` | Table models and editing helpers. |
| `math/` | MathJax integration. |
| `citations/` | The citation engine registry and BibTeX reader. |
| `exercises/` | `:::exercise` blocks: the model, their expansion into boxes, chips and drawings, and the runtime that makes them answerable in HTML and EPUB. |
| `canvas-backend/`, `html-backend/` | The two built-in renderers. |
| `paint/` | What every renderer paints the same way: column clips and rules, crop marks, line ink, a link note's QR code, and the page display list (`paint/displayList/`) the page-faithful writers draw from. |
| `designs/` | Designs: the parts of a book's design, extracted, applied and taken back. |
| `writer/` | `postext/writer`, the helpers shared with writers outside the engine. |
| `checks/` | Configuration warnings, contrast, loose lines and print preflight. |
| `composed/`, `comics/`, `music/`, `word/` | Composed pages, comic pages, music notation (Verovio) and Word import and export. |
| `bundle/` | `.postext` files. |
| `worker/` | The layout worker and its client. |
| `react/` | `postext/react`. |
| `types.ts`, `vdt.ts` | Configuration and content types (in `types/`, by topic) and the Virtual Document Tree (in `vdt/`), re-exported from one module each. |

## Tech stack

- **Package manager:** pnpm (the version is pinned in `package.json`)
- **Task runner:** Turborepo 2.11
- **Language:** TypeScript, strict, ESM only
- **Tests:** Vitest in every package and in `apps/web`
- **Site:** Next.js 16, Tailwind CSS 4, MDX, `next-intl`, Shiki, `@base-ui/react` for the Sandbox controls
- **Engine:** [`@chenglou/pretext`](https://github.com/chenglou/pretext), Hypher and TeX patterns, MathJax, `gray-matter`, `fflate`
- **PDF:** `pdf-lib`, `@pdf-lib/fontkit`, `wawoff2`, HarfBuzz (for Arabic shaping)
- **Line breaking:** Knuth-Plass in TypeScript and in Rust compiled to WebAssembly (`rust/`), kept identical by CI
- **Command line:** Bun, Skia through `@napi-rs/canvas`; Python packaging with Hatchling
- **3D:** three.js

## Build pipeline

| Task | Depends on | Notes |
|---|---|---|
| `build` | `^build` | Packages build before the site. Cached. |
| `dev` | `^build` | Library watchers plus the Next.js dev server. Not cached. |
| `test` | `^build` | Vitest. |
| `check-types` | `^build` | `tsc --noEmit`. |
| `lint` | — | ESLint. |

## Documentation sources

- **`docs/*.mdx`** drive the docs at [postext.dev/en/docs](https://postext.dev/en/docs), one file per topic and locale (`configuration-en.mdx`, `configuration-es.mdx`, …).
- **This wiki**: the doc pages are generated from the English MDX (see [Updating the wiki](Development-Setup#updating-the-wiki)); Home, Features, Getting Started, Packages, API Reference, this page, Development Setup, Roadmap and Cookbook and Showcase are written by hand.
- **Package READMEs** are what npm shows.

## Adding a package or a top-level folder

1. Register it in `pnpm-workspace.yaml` (anything under `apps/` or `packages/` already is).
2. Add tasks to `turbo.json` if it brings new ones.
3. If it is published, add its bump, build, test and publish steps to the Release workflow (`.github/workflows/release.yml`), and its JSR settings if it goes there too.
4. Update this page, [[Packages]] and the root `README.md`.
