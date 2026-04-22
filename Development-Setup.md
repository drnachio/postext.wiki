# Development Setup

This page documents the mechanical steps for working on the Postext codebase itself. If you just want to use the library, see [[Getting Started|Getting-Started]]. For why to contribute and where help is welcome, see [[Contributing]].

---

## Prerequisites

- [Node.js](https://nodejs.org/) ≥ 20
- [pnpm](https://pnpm.io/) ≥ 10

pnpm is required — the workspace uses pnpm-specific lockfile and workspace semantics. npm and yarn will not work at the root level.

---

## Clone and install

```bash
git clone https://github.com/drnachio/postext.git
cd postext
pnpm install
```

`pnpm install` links the workspace packages together, downloads external dependencies, and applies any patches declared in `patches/` (e.g. the `wawoff2` patch used by the PDF font pipeline).

---

## Useful commands

All root scripts delegate to Turborepo, which builds the dependency graph for you:

```bash
pnpm dev          # Start all packages in dev mode
                  # - postext: TypeScript watch
                  # - postext-pdf: TypeScript watch
                  # - postext-sandbox: TypeScript watch
                  # - apps/web: Next.js dev server (http://localhost:3000)

pnpm build        # Build all packages. Turbo ensures postext compiles
                  # before apps/web imports from it.

pnpm test         # Run Vitest across all packages.

pnpm check-types  # tsc --noEmit across all packages.

pnpm lint         # eslint across all packages.

pnpm publish-postext  # Publish the postext package to npm
                      # (maintainers only — runs from a clean build).
```

Run these from the repo root. Turborepo caches task outputs by content hash, so subsequent runs are near-instant when inputs have not changed.

### Targeting a single package

Turbo filters let you scope work:

```bash
pnpm --filter postext test
pnpm --filter postext-pdf build
pnpm --filter web dev
```

---

## Branches

- **`main`** — stable. Releases are cut from here.
- **`develop`** — default integration branch. Most PRs target `develop`.

Create feature branches from `develop`, and open PRs back into `develop`.

---

## Making changes

1. Fork the repository and create a branch from `develop`.
2. Make your changes. Follow existing code style — TypeScript strict mode is enforced and ESM-only.
3. Add or update tests for any new or changed behaviour.
4. Make sure every check passes locally before pushing:
   ```bash
   pnpm build && pnpm test && pnpm check-types && pnpm lint
   ```
5. Submit a pull request targeting `develop`.

### Code style

- **TypeScript strict mode** is enforced across the workspace.
- **ESM only** — no CommonJS.
- **No emojis in source files.** Public docs follow the same convention.
- Follow the pattern of the surrounding code. If you need to introduce a new abstraction, discuss it in an issue first.

### Commit messages

Imperative mood in the subject line:

- `add column balancing algorithm` ✅
- `added column balancing algorithm` ❌

Keep commits small and focused. Squash is acceptable on merge but not required.

### Pull requests

- Keep PRs focused — one logical change per PR.
- Include a clear description of **what** the change does and **why**.
- Link the related issue with `Closes #123` so it auto-closes on merge.
- Every CI check (`build`, `test`, `check-types`, `lint`) must pass.

---

## Tests

Tests live next to source under `packages/*/src/__tests__/` and use **Vitest**.

Key test files in the core package:

| File | Covers |
|---|---|
| `exports.test.ts` | The public API surface. Updating exports without updating this fixture will fail CI. |
| `knuthPlass.test.ts` | Line-breaking algorithm — badness scores, fitness classes, hyphenation penalties. |
| `orphanWidow.test.ts` | Paragraph split penalties. |
| `createLayout.test.tsx` | React component integration. |
| `math.test.ts` | MathJax integration. |
| `measureCache.test.ts` | Measurement caching correctness. |
| `numbering.test.ts` | Heading numbering (H1, H1.1, …). |
| `frontmatter.test.ts` | YAML extraction. |

Add a matching `foo.test.ts` alongside any non-trivial new file. Coverage is not enforced, but regressions are.

---

## Key source map

When navigating the codebase, these files are the load-bearing ones:

| File | Role |
|---|---|
| [`packages/postext/src/pipeline/build.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/pipeline/build.ts) | Main orchestrator — parsing → measurement → placement → convergence loop. |
| [`packages/postext/src/vdt.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/vdt.ts) | VDT data structures (`VDTDocument`, `VDTPage`, `VDTColumn`, `VDTBlock`, `VDTLine`). |
| [`packages/postext/src/types.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/types.ts) | Configuration and content types — source of truth for the public API surface. |
| [`packages/postext/src/knuthPlass/breakpoints.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/knuthPlass/breakpoints.ts) | Badness scoring for candidate line breaks. |
| [`packages/postext/src/pipeline/orphanWidow.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/pipeline/orphanWidow.ts) | Penalty-based split optimizer. |
| [`packages/postext/src/parse/blockParser.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/parse/blockParser.ts) | Markdown → content blocks. |
| [`packages/postext/src/measure/rich.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/measure/rich.ts) | Rich-text measurement via Pretext. |
| [`packages/postext/src/html-backend.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/html-backend.ts) | HTML renderer. |
| [`packages/postext/src/canvas-backend/blockRender.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/canvas-backend/blockRender.ts) | Canvas renderer. |
| [`packages/postext/src/worker/layout.worker.ts`](https://github.com/drnachio/postext/blob/develop/packages/postext/src/worker/layout.worker.ts) | Off-main-thread layout entry. |
| [`packages/postext/src/defaults/`](https://github.com/drnachio/postext/tree/develop/packages/postext/src/defaults) | Default config + resolvers per section. |
| [`packages/postext-pdf/src/pdf-backend/`](https://github.com/drnachio/postext/tree/develop/packages/postext-pdf/src/pdf-backend) | PDF backend consuming the VDT. |
| [`packages/postext-sandbox/src/`](https://github.com/drnachio/postext/tree/develop/packages/postext-sandbox/src) | React sandbox component. |

See [[Architecture]] for how these pieces connect.

---

## Where to ask

- **[Issues](https://github.com/drnachio/postext/issues)** — bugs and concrete tasks.
- **[Discussions](https://github.com/drnachio/postext/discussions)** — design questions, ideas, "how do I…" threads.
- **[Pull Requests](https://github.com/drnachio/postext/pulls)** — code review.

For anything that might turn into code, open an issue **before** you write the code. A five-minute conversation upfront often saves hours of review back-and-forth.
