# Project Structure

Postext is a **pnpm + Turborepo monorepo**. The layout engine, the PDF renderer, the interactive sandbox component, and the public docs site all live in this single repository and build together.

```
postext/
├── apps/
│   └── web/                      # Next.js 16 docs & live playground (postext.dev)
├── packages/
│   ├── postext/                  # Core layout engine (published to npm)
│   ├── postext-pdf/              # Browser-native PDF renderer
│   ├── postext-sandbox/          # Embeddable React editor/preview UI
│   └── typescript-config/        # Shared strict TSConfig presets
├── docs/                         # MDX source for the website (EN/ES)
├── turbo.json                    # Task pipeline
├── pnpm-workspace.yaml           # Workspace definition
└── package.json                  # Root scripts (delegate to turbo)
```

## Apps

| App | Purpose |
|---|---|
| [`apps/web`](https://github.com/drnachio/postext/tree/develop/apps/web) | Next.js 16 + Tailwind CSS 4 site published at [postext.dev](https://postext.dev). Hosts the documentation, legal pages, and the live sandbox. Uses `next-intl` for English/Spanish localisation and MDX for authoring docs. |

## Packages

| Package | Published as | Purpose |
|---|---|---|
| [`packages/postext`](https://github.com/drnachio/postext/tree/develop/packages/postext) | [`postext`](https://www.npmjs.com/package/postext) | The core layout engine. Semantic content in, layout geometry out. Zero DOM dependencies during layout. |
| [`packages/postext-pdf`](https://github.com/drnachio/postext/tree/develop/packages/postext-pdf) | `postext-pdf` | Browser-native PDF renderer consuming the same VDT as the canvas/HTML backends. Uses `pdf-lib`, `@pdf-lib/fontkit`, and `wawoff2` for font subsetting. |
| [`packages/postext-sandbox`](https://github.com/drnachio/postext/tree/develop/packages/postext-sandbox) | `postext-sandbox` | React component that packages the VS-Code-like editor, config panel, and synchronized canvas/HTML/PDF preview used on [postext.dev/sandbox](https://postext.dev). |
| `packages/typescript-config` | *(internal)* | Shared strict TypeScript configuration consumed by every workspace package. |

See [[Packages]] for per-package details and public entry points.

## Tech stack

- **Package manager:** pnpm 10
- **Task runner:** Turborepo 2.9
- **Language:** TypeScript 5.x, strict mode, **ESM-only**
- **Runtime:** Node.js ≥ 20 (for tooling); engine itself is **browser-only**
- **Framework for the docs site:** Next.js 16, Tailwind CSS 4, MDX, `next-intl`, Shiki
- **Layout primitives:** [`@chenglou/pretext`](https://github.com/chenglou/pretext), MathJax, Hypher, `gray-matter`
- **PDF primitives:** `pdf-lib`, `@pdf-lib/fontkit`, `wawoff2`

## Build pipeline

`turbo.json` declares the task graph for the workspace:

| Task | Depends on | Notes |
|---|---|---|
| `build` | `^build` | Dependents are built first. Output is cached. |
| `dev` | `^build` | Persistent, no cache. Runs the Next.js dev server + library watch builds. |
| `test` | — | Runs Vitest across all packages. |
| `check-types` | `^build` | TypeScript strict check. |
| `lint` | — | Per-package linters. |

Root scripts delegate to Turborepo:

```bash
pnpm dev          # library watch + apps/web Next.js dev server
pnpm build        # full build (postext compiles first)
pnpm test         # vitest
pnpm check-types  # strict tsc --noEmit
pnpm lint         # eslint
pnpm publish-postext   # publish the postext package to npm
```

## Documentation sources

All public documentation lives in two places:

1. **This wiki** — standalone reference, hosted by GitHub.
2. **`docs/*.mdx`** — the source that drives [postext.dev](https://postext.dev). Every page has an English and Spanish variant (`*-en.mdx` / `*-es.mdx`).

The wiki pages under [[Architecture]], [[Configuration]], [[Document Format|Document-Format]], [[Hyphenation and Justification|Hyphenation-and-Justification]], [[Sandbox]], [[Contributing]] and [[Introduction]] are direct ports of the MDX sources, with MDX-only components (illustrations) removed. For an illustrated rendering, read the live docs on the website.

## Contributing to the structure

If you add a new package or top-level folder, update:

1. `pnpm-workspace.yaml` — register the new workspace path.
2. `turbo.json` — if the package introduces a new task.
3. This page — keep the monorepo map accurate.
4. `README.md` — so external readers see the change.
