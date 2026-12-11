# Integration: production

> Production readiness checklist for hosting Postext: measured layout, paint, and typing latencies, canvas and image-cache memory budgets, Content Security Policy directives, untrusted Markdown boundaries, accessibility, RTL and vertical pages, versioning and config migration, browser testing, and troubleshooting.

*Generated from [`docs/integration-production-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-production-en.mdx) (updated 2026-12-11). Read it on [postext.dev](https://postext.dev/en/docs/integration-production), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide is a pre-launch checklist for teams shipping Postext to real users. It shares measured timings for page rendering and live typing, explains how much memory painted pages and image caches use, and shows how to configure a strict Content Security Policy. You will also learn how the engine sandboxes untrusted Markdown, what the viewer already handles for keyboard and screen-reader users, and what your application still needs to provide. The page wraps up with versioning, end-to-end browser testing, and a troubleshooting table for common integration issues.

**Shipping Postext in production means planning for five things: layout and typing latency, canvas memory, your Content Security Policy, accessibility for keyboard and screen-reader users, and future engine upgrades. This guide gives you real benchmarks, concrete rules, and a troubleshooting reference for each.**

All timings below come from the Postext repository's own benchmark suite, with the test environment noted beside each figure. Because real performance depends on your books, fonts, and target hardware, run the same measurements against your own content before launch (see [Testing](#testing)).

## Performance

Three costs shape how responsive your application feels: **layout** (turning Markdown into positioned pages), **painting** (drawing those pages onto pixels), and—when users edit directly on the page—**keystroke-to-paint latency** (the delay between pressing a key and seeing the character appear).

| Operation | Measured | Environment |
| --- | --- | --- |
| Painting one changed page in the viewer | 1.1 ms | Chrome 158, Apple M4, viewer E2E suite (`packages/postext-viewer/e2e`), 27-page chapter |
| `setDocument` with one changed page in a 27-page chapter (excluding paint) | 0.7 ms (CI fails above 2 ms) | Same |
| Diffing all 27 pages for a host that rebuilds entire documents | 3.0 ms | Same |
| Worker layout after a keystroke (5-, 7-, and 39-page chapters) | 20 ms; 19–32 ms; 83–110 ms | Same |
| Page editor: keystroke to rendered frame on a 27-page chapter, speculative lookahead hit (194 of 200 keys) | 8.3 ms median, 15.9 ms p95 | Same, 200 characters typed at 15 chars/s on a 60 Hz display |
| Same test, keys waiting for the worker (6 of 200 keys) | 32.4 ms median, 59.8 ms p95 | Same |
| Same test with `ahead: false` | 22.5 ms median, 37.9 ms p95 | Same |
| Page editor on five composed pages (every key waits for the worker) | 27.9 ms median, 41.6 ms p95 | Same |
| Page editor: Enter and Backspace-join on 4-page and 27-page chapters | 6.7 ms and 6.0 ms; 25.1 ms and 23.8 ms (medians) | Same |
| Paragraph line-count forecast computed ahead of the worker | 0.8–3.5 ms median in Bun; 3.1 ms median in Chrome including area repaint (27 pages) | Showcase books, issue #1792 |
| Checking whether a configuration changed since the last build (one `JSON.stringify` per build) | 0.1 ms for 55 KB; 1.5 ms for 240 KB | [Global state shared in one page](Programmatic-Usage#global-state-shared-in-one-page) |
| WebAssembly line breaker vs. TypeScript fallback | Full book ~15% faster | [The line breaker](Programmatic-Usage#the-line-breaker-webassembly) |
| Command-line tool | Starts in a few hundredths of a second; 140-page illustrated novel in ~10 s | [Command line](Command-Line) |

For the full page-editor benchmark breakdown—including the test chapters—see [The page editor › Timings](Integration-Page-Editor#timings). You can re-run the keystroke suite locally with `node e2e/keys.mjs` inside `packages/postext-viewer`; the repository's `layout-timing` workflow runs it automatically on every pull request.

What these numbers mean for your architecture:

- **Lay out one chapter at a time during editing, not the entire book.** Layout time scales with page count: 20 ms for 5 pages versus 83–110 ms for 39. Pass the book's `continuation` and `outline` so each chapter lays out independently with accurate numbering and references (see [Chapters of a book](Integration-Loading-Books#chapters-of-a-book)). Omitting `outline` forces an extra table-of-contents pass on every keystroke—4 passes instead of 3 on an 8-page chapter of the guide (#1813).
- **Run layout in a Web Worker.** A 100 ms layout pass on the main thread visibly drops frames. Use `createLayoutWorker` to keep the UI smooth, and pass a stable `tapesKey` so incremental builds can reuse work from the previous pass (see [Layout in a worker](Integration-Loading-Books#layout-in-a-worker)).
- **Avoid continuous animations while the user types.** An active `requestAnimationFrame` loop or running CSS animation causes Chrome to defer worker messages until the next frame boundary: pressing Enter while waiting for the worker jumped from 6.7 ms on an idle page to 28.0 ms. This is why the viewer blinks its caret on a timer rather than a CSS animation, which otherwise pushed Enter latency from 9.6 ms to 28.2 ms (#1803).
- **Apply host DOM updates in `layout`, not in `change`.** Writing to the host DOM inside the page editor's `change` handler added 5–10 ms at the median and 7–18 ms at p95 in the benchmarks for #1824. Deferring those updates to `layout` lets the browser paint them in the same frame as the updated pages.
- **Reuse your configuration object.** Each build compares the incoming configuration against the last resolved copy by serializing it, so mutating a config in place triggers re-resolution. Rebuilding the object from scratch on every edit forces you to pay that cost repeatedly.
- **Permit WebAssembly in your CSP.** Without `'wasm-unsafe-eval'`, Postext falls back to the pure TypeScript line breaker. The typographic output is identical, but layout takes roughly 15% longer.

## Memory

**Painted pages.** The viewer renders only the pages currently in view plus `overscan` pages on either side (`2` by default). Each painted page holds two `<canvas>` elements sized to its displayed CSS dimensions multiplied by `devicePixelRatio`: one for the page content and one for annotation marks, text selection, and custom `paint` layers. At 4 bytes per device pixel:

```text
page canvas   = (displayed width × pixel ratio) × (displayed height × pixel ratio) × 4 bytes
marks canvas  = same size
painted pages = visible pages + 2 × overscan
```

For example, a page displayed at 800 × 1,130 CSS px on a 2× Retina display creates two 1,600 × 2,260 device-pixel canvases—about 14.5 MB each. Showing two pages with `overscan: 2` paints six pages in total, using roughly 170 MB. Memory grows with the square of the zoom level. Whenever a page scrolls outside the painted window, the viewer shrinks its canvases to 0 × 0 to release their backing memory and unmounts any host layers attached to it. During a re-layout, changed pages paint onto a spare canvas before swapping in, so a page briefly holds one extra canvas while redrawing. Crucially, total book length does not affect canvas memory: a 600-page book uses no more canvas memory than a 6-page chapter. See [The page viewer](Integration-Page-Viewer) for details on the painting window.

To keep memory usage down:

- Lower `overscan` to `1` or `0`. Pages entering the viewport paint on demand, which may flash blank for a frame during fast scrolling. You can adjust this live via `setOptions({ overscan })`.
- Cap `maxZoom` (default `8`). At 8× zoom, a page canvas consumes 64 times the memory it uses at 1×.
- Remember that browsers enforce per-canvas dimension limits and per-tab memory caps that vary across devices. Always test your maximum zoom level on the smallest device you support.

**Images.** The canvas renderer caches scaled bitmaps in a ~256 MB pool shared across all pages and viewers in the same JavaScript realm. No single scaled image may exceed a quarter of the cache, and any image larger than 8,192 device pixels on a side is drawn directly without caching. Decoded source images remain registered until you explicitly free them: call `unregisterResourceImage(fileId)` for an individual asset or `clearResourceImages()` when closing a book. Likewise, always call `revoke()` on object URLs created with `bundleImageUrl`.

**The layout worker.** The worker caches the last 8 built documents by `cacheKey` so switching back to a recently viewed chapter requires zero layout time; changing registered fonts clears this cache. It also retains one set of incremental layout tapes for the most recent `tapesKey` (chapters shorter than 24 pages skip tapes because recording them costs more than it saves). Call `dispose()` to terminate the worker and reclaim all of its memory.

**Long books in Node.** `buildBundle` holds every chapter's laid-out document in memory until all exporters finish. When generating a large book on a memory-constrained server, use the CLI or process one chapter at a time wherever the target format permits (such as page images or per-chapter checks).

## Security

### What the viewer adds to the page

The first time you instantiate a viewer, it injects a single `<style id="postext-viewer-style">` element into the document and touches nothing else outside its container. Pages render onto `<canvas>` elements, and all labels for pages and marks are written through `textContent` and `setAttribute`—the viewer never parses HTML strings. If your Content Security Policy blocks inline styles, you have two options:

- Pass `nonce` so the viewer stamps your CSP nonce onto its `<style>` element.
- Set `injectStyles: false` and load the stylesheet yourself, either from `postext-viewer/styles.css` (npm only) or by bundling the exported `viewerStyles` string into your own CSS file.

Both options are read once when the viewer is created.

### Untrusted Markdown

When rendering Markdown authored by untrusted users, you can rely on these built-in boundaries:

- **No HTML execution.** Raw HTML inside Markdown is never parsed or executed. Tags like `<script>` or `<img onerror>` render as literal text on the page (see [Document format › What is NOT supported](Document-Format#what-is-not-supported)), and `renderToHtml` escapes all text output.
- **No remote image fetches.** An image written in Markdown (`![alt](url)`) is set only when it stands alone on its line and its address names a resource your host registered; otherwise it is left out with a warning (see [Images on their own line](Document-Format#images-on-their-own-line)). Images can only come from resources registered by your host via their `fileId`; unknown IDs emit a warning rather than triggering a network request. The engine never fetches URLs found in a chapter.
- **Safe link schemes only.** Links are kept only for `http:`, `https:`, `mailto:`, `tel:`, `ftp:`, and relative URLs. Any other scheme—including `javascript:`—renders its visible label as plain text with no link. PDF output emits clickable annotations for absolute URLs only, and HTML output adds `rel="noopener noreferrer"`. The viewer itself never navigates on click: if you want clickable links, query `linkTargetAtPixel` and handle navigation in your own code.
- **Bundle path containment.** `openBundle` rejects any archive entry whose path escapes the bundle root.

Untrusted Markdown can still consume CPU and memory. A huge chapter takes longer to lay out, and including a music score causes the layout worker to load the music engine (~12 MB of WebAssembly). Whenever you process user-submitted content, run layout inside a worker, enforce timeouts with the `signal` option on `build`, cap input length, and validate total payload sizes before layout.

Treat configuration objects as untrusted input as well. Although settings only reference font families and resource IDs—and the engine never loads either on its own—you should still validate user-supplied configs against the options your application intends to permit.

### A content security policy

| Directive | Why it is needed |
| --- | --- |
| `style-src 'nonce-…'` | Allows the viewer's injected `<style>` element when using the `nonce` option; alternatively, set `injectStyles: false` and serve the stylesheet as an external file. |
| `script-src 'wasm-unsafe-eval'` | Enables the WebAssembly line breaker (30 KB bundled inside the package; makes no network requests). Without it, Postext silently falls back to the TypeScript breaker with identical line breaks. The PDF writer's HarfBuzz text shaper and the music engine also use WebAssembly. |
| `worker-src blob:` | Required when loading the layout worker from esm.sh or another cross-origin host: `createLayoutWorker` boots it via a one-line `blob:` module that imports the worker script. If you self-host the worker on your own origin, `worker-src 'self'` is enough. |
| `script-src https://esm.sh` | Allows importing Postext modules from esm.sh in both the page and the worker. |
| `img-src blob:` | Needed to decode SVG figures via object URLs in an `<img>` (falling back to `data:` URLs if object URLs are unavailable) and to display URLs returned by `bundleImageUrl`. |
| `connect-src` | Needed only when generating PDFs in the browser: `harfbuzz.wasm` loads from beside the module (or from jsDelivr / esm.sh if a CDN relocated it), and CMYK or PDF/X exports fetch their ICC output profile from jsDelivr unless you provide `outputProfile` or `profileBaseUrl`. |
| `font-src` | Must include whichever origin serves your font files. |

Here is a baseline policy for a self-hosted application that serves its own assets and worker:

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'wasm-unsafe-eval';
  worker-src 'self' blob:;
  style-src 'self' 'nonce-R4nd0m';
  img-src 'self' blob:;
  font-src 'self';
  connect-src 'self'
```

```js
import { createViewer } from 'postext-viewer';

const viewer = createViewer(document.getElementById('pages'), {
  document: doc,
  markdown,
  nonce: 'R4nd0m', // Must match the response header's nonce, generated fresh per request
});
```

These directives are derived directly from the runtime's `blob:` worker loader, WebAssembly modules, and SVG object URLs. Always verify your final policy in every browser you support with DevTools open—blocked requests appear immediately in the console.

## Accessibility

Because pages are rendered onto `<canvas>` elements, the viewer provides keyboard navigation, accessible names, and live announcements, but it does **not** expose the full body text of a page to screen readers. If your audience includes screen-reader users, pair the viewer with an accessible text representation of the document.

| Built into the viewer | Your host should add |
| --- | --- |
| Exposes the container as a region labelled by `labels.viewer` ("Document pages") and makes it focusable via Tab. Set `landmark: false` to omit the role and label, or `focusable: false` to remove it from the tab order. | A clear heading or label for the reading area; if the viewer already sits inside your own landmark, pass `landmark: false`. |
| Labels each page as an image such as "Page 3 of 41" (`labels.page`) and hides the raw canvases from assistive technology. | An accessible text alternative beside the viewer—such as HTML, tagged PDF, or EPUB. You can also use `pageAttributes` to attach attributes like `aria-describedby` pointing to your own per-page text. |
| Renders each mark as a tab-focusable `<button>` positioned over its text, labelled e.g. "Replacement: young bees" (`labels.annotation`); Enter or Space fires `annotationclick`. | The destination for that mark: your comment thread, popover dialog, or a standalone list of annotations readable outside the canvas. |
| Uses an ARIA live region to announce text selection ("13 characters selected", "Selection cleared") and, when a caret is active, the current line's text. | Status announcements for host actions, such as saving an annotation or rejecting an invalid edit. |
| Supports Page Up, Page Down, Home, and End for page navigation; Ctrl/⌘ with + and − for zoom; Escape and Shift+Arrow keys for selection; and standard text-field caret movement. | A keyboard-accessible way to create an annotation from the current selection without requiring a mouse. |
| Draws a visible 3 px focus ring using `--pv-focus` on both the viewer container and individual marks. | A `--pv-focus` color with strong contrast against your page background. |
| Respects `prefers-reduced-motion` by disabling smooth scrolling and caret blinking. | The same reduced-motion behavior in your own UI animations. |
| Labels the inline editing surface "Page text" (`labels.input`). | Clear guidance for assistive-technology users editing on the canvas, plus a plain-text editor fallback. |

Full keyboard shortcuts and ARIA details live in [The page viewer › Keyboard and screen readers](Integration-Page-Viewer#keyboard-and-screen-readers), and every default English label is listed in [Viewer reference › Labels](Integration-Viewer-Reference#labels).

Before releasing, run through this quick audit:

- Tab to every annotation mark and activate it with Enter.
- Select text with Shift and the arrow keys and confirm your screen reader announces the character count.
- Zoom the browser to 200% and verify that toolbars and controls around the viewer remain usable.
- Read the chapter without the canvas using the accessible alternative your host provides.
- Verify localized `labels` in every language your application supports.
- Check annotation colors against your page background. The defaults in `postext/annotate` (`DEFAULT_ANNOTATION_COLORS`) all meet at least 3:1 contrast on both white and `#1e1e1e`; verify any custom palette you supply.

Note that `postext-pdf` produces PDF/UA-1 tagged documents by default (controlled via `accessible` in `renderToPdf`, `pdfGeneration.accessible` in config, or `--accessible` / `--no-accessible` on the CLI), giving you an accessible text format you can offer right alongside the viewer.

## Languages and writing directions

**Labels.** Every string announced by the viewer comes from `labels`, which defaults to English (`DEFAULT_LABELS`). Supply localized strings when creating the viewer or update them at runtime with `setOptions({ labels })`. The `page` label accepts `{n}`, `{count}`, and `{label}` (the printed folio), or a callback receiving the page object. Because the viewer sets neither `lang` nor `dir`, place a `lang` attribute matching your labels on the container or an ancestor so screen readers choose the right voice.

**Right-to-left scripts.** Character offsets always index the underlying Markdown in logical reading order, so marks, anchors, and edits work identically on Arabic and Hebrew pages. Visually, marks lay out from right to left along RTL lines, while caret arrow keys follow visual screen direction—pressing Right moves visually to the right on RTL lines too.

**Vertical pages.** When a book is typeset vertically (`layout.writingMode: 'vertical-rl'`), marks align along the vertical columns and Up/Down arrows move the caret along each column. Pages themselves still stack top-to-bottom with vertical scrolling.

**Binding side.** In `spread: 'facing'` mode, the viewer pairs pages according to the book's binding edge. A right-bound book (`document.binding === 'right'`, standard for Arabic and vertical Japanese) places odd pages on the left side of each spread, mirroring a left-bound book. A chapter's opening page automatically lands on whichever side its starting page number dictates (`document.pageIndexOffset`).

For configuring RTL and vertical books—and what metadata a host should store per language—see [Loading books › Languages and writing directions](Integration-Loading-Books#languages-and-writing-directions). You can also see identical annotation code running across Arabic and vertical Japanese pages in the Cookbook recipe [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md).

## Versions

**Synchronized releases.** All Postext packages ship together from the repository's `main` branch. Every release advances all libraries by the same SemVer step: `postext`, `postext-pdf`, `postext-epub`, `postext-folio`, `postext-citeproc`, `postext-scorm`, `postext-idml`, and `postext-viewer`. Releases bump minor or major when the merged PR specifies it, and patch otherwise. The CLI (`postext-cli`), Python package, and Rust crate track `postext`'s version number. For reference, the 7 December 2026 release shipped `postext` 1.112.0 alongside `postext-viewer` 0.10.0. Prebuilt CLI binaries are attached to each GitHub Release; rather than maintaining a separate changelog file, each release commit links directly to the pull requests and issues it includes.

| npm | JSR |
| --- | --- |
| `postext` | `@postext/postext` |
| `postext-viewer` | `@postext/viewer` |
| `postext-pdf` | `@postext/pdf` |
| `postext-epub` | `@postext/epub` |
| `postext-folio` | `@postext/folio` |
| `postext-citeproc` | `@postext/citeproc` |
| `postext-scorm` | `@postext/scorm` |
| `postext-idml` | `@postext/idml` |
| `postext-cli` | (npm only; also Homebrew, Scoop, PyPI `postext`, crates.io `postext`) |

**Reading version numbers:**

- `postext` is on `1.x`: minor releases add capabilities and patch releases fix bugs. Note that any layout bug fix—even in a patch release—can shift line breaks in existing books unless pinned by a config migration.
- `postext-viewer` is still pre-`1.0`: minor releases (such as `0.10` to `0.11`) may change defaults, as `0.3` did for scroll preservation in `setDocument`.
- The viewer declares the matching engine release (or a newer `1.x`) as a peer dependency: `postext-viewer` 0.10.0 requires `postext` `^1.112.0`. React 18+ is an optional peer dependency for `postext-viewer/react`.

Pin both packages to exact versions in your lockfile, and when loading from a CDN, pass `?deps=postext@1.112.0` so the browser never loads two copies of the engine (see [Quick start › Install](Integration-Quick-Start#install)). Treat upgrades deliberately: lay out your stored books with both the old and new versions and diff page counts and heading positions (`postext info book.postext --pages --json` reports pagination straight from the CLI).

**Migrating stored configurations.** `CONFIG_VERSION` (`22` in `postext` 1.112.0) records which schema and layout semantics a configuration targets. Whenever a release alters what a setting means, `CONFIG_VERSION` increments and `migrateConfig(config, configVersion, { content })` from `postext/bundle` fills in compatibility values that preserve the older layout. Always store `configVersion` alongside each book's config, migrate once when upgrading, and persist the migrated config with the new version number—some compatibility pins scale a value multiplicatively, so migrating twice would double-apply the adjustment. `openBundle` runs this migration automatically for `.postext` archives. See [Loading books › Engine upgrades](Integration-Loading-Books#engine-upgrades) for the full upgrade flow.

## Testing

The Postext repository tests the viewer in headless Chrome (`packages/postext-viewer/e2e`, run with `pnpm e2e`). You can adopt the same patterns to verify your own host integration:

- **Drive a real browser at 2× DPR.** Serve minimal harness pages via Vite and control an installed Chrome binary with Puppeteer using a fixed 900 × 760 viewport and `--force-device-scale-factor=2`. Testing at 2× catches subpixel and scaling bugs that a 1× display hides.
- **Record every viewer event.** Expose the viewer instance, Markdown source, and an event log on `window.e2e`. Wait for the first `render` event, drive user interactions, and assert directly against logged payloads such as `select.text` or `pagechange.pageIndex`.
- **Derive click coordinates from Markdown offsets.** Avoid brittle hardcoded pixel coordinates. Ask the viewer where a target span sits (`viewer.rangeRects(range)`), convert that box to viewport coordinates with `viewer.pageToClient`, and move the mouse there.
- **Assert on assistive output.** Inspect `aria-label` attributes on pages and mark buttons alongside the text inside the `.pv-live` live region.
- **Test copy without clipboard permissions.** Dispatch a synthetic `ClipboardEvent` backed by a fresh `DataTransfer` object and inspect what the viewer writes to it.
- **Guard against blank flashes.** Capture frames over the Chrome DevTools Protocol screencast across ten consecutive re-layouts and fail the test if any frame paints blank.
- **Treat latency budgets as assertions.** Fail tests if `setDocument` exceeds 2 ms, and run keystroke latency benchmarks on pull requests.

Here is a complete drag-selection test that verifies both the `select` event and the screen-reader announcement:

```js
import assert from 'node:assert/strict';
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.launch({
  executablePath: process.env.CHROME, // Path to the installed Chrome binary
  headless: true,
  args: ['--force-device-scale-factor=2'],
});
const page = await browser.newPage();
await page.setViewport({ width: 900, height: 760, deviceScaleFactor: 2 });
await page.goto('http://localhost:5173/reader.html'); // Your host's test harness page
// The harness exposes window.e2e = { viewer, log: [], at(text) } and pushes every event into log.
await page.waitForFunction(() => window.e2e?.log.some((l) => l.type === 'render'));

/** Resolve the viewport coordinates at the start or end of a text phrase. */
const pointOf = (text, side) => page.evaluate((t, s) => {
  const { viewer, at } = window.e2e;
  const r = viewer.rangeRects(at(t))[0]; // at(): host helper returning the Markdown range for a phrase
  const x = s === 'start' ? r.rect.x + 0.5 : r.rect.x + r.rect.width - 0.5;
  return viewer.pageToClient(r.pageIndex, x, r.rect.y + r.rect.height / 2);
}, text, side);

const a = await pointOf('hives at dawn', 'start');
const b = await pointOf('hives at dawn', 'end');
await page.mouse.move(a.x, a.y);
await page.mouse.down();
await page.mouse.move(b.x, b.y, { steps: 8 });
await page.mouse.up();

const select = await page.evaluate(() => window.e2e.log.find((l) => l.type === 'select')?.event);
assert.equal(select?.text, 'hives at dawn');
assert.match(await page.$eval('.pv-live', (e) => e.textContent), /13 characters selected/);
await browser.close();
```

Beyond the viewer itself, test your own host logic: confirm that anchors saved before an edit still resolve (`resolveAnchor` returns `exact` or `moved`), that annotations follow text changes accurately, and that your CI pipeline blocks broken chapters (see [Checks in a pipeline](Integration-Server-and-Pipelines#checks-in-a-pipeline)).

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| The viewer renders nothing and logs no error. | Its container has 0 px height. The viewer sizes itself with `height: 100%`, so an unsized wrapper collapses. | Give the container an explicit height, or place it inside a flex or grid parent that assigns one. |
| A single page stays blank. | Painting threw an exception (inside `paintPage` or a custom host layer). The viewer leaves that page blank and emits an `error` event carrying `pageIndex`, `error`, and (for layers) `layer`. | Listen for `error`, fix the underlying exception, and call `viewer.repaint(pageIndex)`. |
| Text appears in the wrong font, or line breaks look off once the real font arrives. | Layout ran before fonts finished loading, so Postext measured a fallback face. In a worker, page fonts are not shared automatically; the console logs `"…" is not available inside the layout worker` and build stats include `missingFonts`. | Await `prepareFonts` (or `loadBundleFonts`) before the first layout, pass faces to the worker with `registerFonts`, and re-run layout. If fonts load after painting, call `viewer.repaint()`. |
| Grey placeholder boxes appear instead of images. | No decoded image is registered for the figure's `fileId`. The renderer draws a placeholder and reports `missingImage` to `onWarning`. | Call `registerResourceImage` or `registerBundleImages` before painting (pass `render: { onWarning }` to the viewer to see missing IDs), then call `viewer.repaint()`. |
| Annotations or selections are shifted by a few characters. | Your host computed offsets against a modified string—stripped of front matter, normalized for line endings, or indexed in UTF-8 bytes or Unicode code points. Postext offsets are UTF-16 string indices into the raw chapter file including front matter (an emoji counts as 2). | Keep the exact chapter text passed to layout and index it with standard JavaScript string offsets. Store the anchored text alongside each mark (see [Anchors and edits](Integration-Anchors-and-Edits)). |
| Chapters with Windows line endings lose lists, code blocks, or boxes. | Versions before `postext` 1.104.1 parsed CRLF line endings differently from LF (#1785). | Upgrade to 1.104.1 or later, where CRLF parses identically to LF (each `\r` still counts toward UTF-16 offsets). |
| Marks land on the wrong words after an edit. | Calling `setDocument` without updated `annotations` leaves marks at their old offsets, which now refer to shifted text. | Remap every mark through the edit with `mapOffset(change.map, offset)` (returned by both the page editor's `change` event and `applyEdits`) and pass the updated array to `setDocument`. |
| Pages do not reflect updated images or resources. | The worker received the same `resourcesKey` as before and reused its cached resources. | Change `resourcesKey` whenever resources change, or omit it. |
| Pages keep showing a stale layout after text or config edits. | `cacheKey` did not change with the chapter text or settings, so the worker returned its cached document. | Derive `cacheKey` from every layout input (text, config, resources, continuation), or omit it. Unlike `cacheKey`, `tapesKey` identifies the chapter and should stay constant across edits. |
| The layout worker fails to start when loaded from a CDN. | Browsers restrict workers to same-origin scripts. With esm.sh, Postext boots the worker via a `blob:` module—which fails if CSP blocks `worker-src blob:` or if another CDN omits CORS headers. | Allow `worker-src blob:`; for other CDNs, pass `url` to `createLayoutWorker` with proper CORS headers, or self-host the worker (see [Loading the worker from a CDN](Programmatic-Usage#loading-the-worker-from-a-cdn)). |
| Registered images still draw as placeholders. | Two copies of `postext` are loaded in the same page (for example, a CDN import missing `?deps=` or a JSR alias). Resource registries and caches are scoped per module instance. | Deduplicate to a single engine copy: pin `?deps=postext@…` on esm.sh or install via npm (see [Quick start › Install](Integration-Quick-Start#install)). |
| The viewer renders unstyled and the console reports a CSP style violation. | Your Content Security Policy blocks inline `<style>` injection. | Pass `nonce` to `createViewer`, or set `injectStyles: false` and load the stylesheet externally. |
| Double-click word selection, copy, and caret navigation do nothing. | The viewer was initialized without `markdown`. | Pass `markdown` alongside `document`, and include the updated string in every `setDocument` call when text changes. |
| In Node: `document is not defined`. | `renderPage`, `loadBundleFonts`, and `registerBundleImages` rely on browser DOM APIs. | Use `renderPageToCanvas` with a Skia canvas, and register fonts and images directly with Skia (see [Server and pipelines › Node](Integration-Server-and-Pipelines#node)). |
| In Node: `renderToPdf` throws `failed to load font(s)`. | The configuration references a font family not bundled inside the `.postext` file. | Supply a `fallback` callback to `bundleFontProvider` that returns the missing face's bytes as a `Uint8Array`. |
