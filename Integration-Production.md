# Integration: production

> What a host needs before it ships Postext: measured timings for painting, layout and keys, memory of the painted pages and of the picture cache, a content security policy (nonce, worker-src blob:, wasm-unsafe-eval), what untrusted Markdown can and cannot do, an accessibility checklist, labels, right-to-left and vertical pages, releases on npm and JSR with configVersion and migrateConfig, Chrome-driven tests and a troubleshooting table

*Generated from [`docs/integration-production-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/integration-production-en.mdx) (updated 2026-12-07). Read it on [postext.dev](https://postext.dev/en/docs/integration-production), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This page is a checklist for developers before they put Postext in front of real users. It gives the times measured for showing and changing pages, and how much memory the pages take. It explains which security rules a web site needs and why a document written by a stranger cannot run code. It lists what the page viewer does for people who use a keyboard or a screen reader, and what the site must add. It ends with how new versions come out, how to test a site that uses Postext, and what to do when pages look wrong.

**A host that ships Postext has to plan for the time a layout takes, the memory painted pages hold, the page's content security policy, the people who read with a keyboard or a screen reader, and the releases it takes later. This page gives the numbers and the rules for each, and a table of problems with their causes.**

The numbers come from the repository's own measures. Each one says where it was measured. A host's pages, fonts and machines will give other numbers, so measure the host's own books with the same checks (see [Testing](#testing)).

## Performance

Three costs decide how a host feels: the layout (Markdown to pages), the painting (pages to pixels) and, while a person writes on the page, the time from a key to the frame that shows its letter.

| What | Measured | Where |
| --- | --- | --- |
| Painting one changed page in the viewer | 1.1 ms | Chrome 158, Apple M4, the viewer's checks (`packages/postext-viewer/e2e`), a 27-page chapter |
| `setDocument` with one page changed in a 27-page chapter, without the painting | 0.7 ms (the checks fail above 2 ms) | Same |
| Comparing 27 whole pages, for a host that builds whole documents | 3.0 ms | Same |
| Layout in the worker after a key, chapters of 5, 7 and 39 pages | 20 ms; 19 to 32 ms; 83 to 110 ms | Same |
| Page editor, a key to the frame that shows its letter, 27-page chapter, keys laid out ahead (194 of 200) | 8.3 ms median, 15.9 ms at the 95th percentile | Same, 200 characters at fifteen a second on a 60 Hz screen |
| The same, keys that waited for the worker (6 of 200) | 32.4 ms median, 59.8 ms at the 95th percentile | Same |
| The same with `ahead: false` | 22.5 ms median, 37.9 ms at the 95th percentile | Same |
| Page editor on five composed pages, where every key waits for the worker | 27.9 ms median, 41.6 ms at the 95th percentile | Same |
| Page editor, Enter and the key that joins the paragraphs again, 4-page and 27-page chapters | 6.7 and 6.0 ms; 25.1 and 23.8 ms (medians) | Same |
| The forecast of the lines a paragraph will take, laid out ahead of the worker | 0.8 to 3.5 ms median in Bun; 3.1 ms median in Chrome with the painting of the area, 27 pages | The showcase books, issue #1792 |
| Comparing a configuration with the one resolved before (one `JSON.stringify` per build) | 0.1 ms for 55 KB; 1.5 ms for 240 KB | [Global state shared in one page](Programmatic-Usage#global-state-shared-in-one-page) |
| The WebAssembly line breaker against the TypeScript one | A whole book about 15 % faster | [The line breaker](Programmatic-Usage#the-line-breaker-webassembly) |
| The command line | Starts in a few hundredths of a second; a 140-page illustrated novel, about 10 s | [Command line](Command-Line) |

The full table of the page editor, with the chapters it was measured on, is in [The page editor › Timings](Integration-Page-Editor#timings). `node e2e/keys.mjs` in `packages/postext-viewer` runs the key measures again, and the `layout-timing` workflow runs them on every pull request of the repository.

What these numbers mean for a host:

- **Lay out the chapter, not the book, while a person works.** Layout time grows with the length of what is laid out: 20 ms for 5 pages, 83 to 110 ms for 39. Each chapter of a book is laid out with the `continuation` and `outline` of the book (see [Chapters of a book](Integration-Loading-Books#chapters-of-a-book)). Leaving the `outline` out of an editing build costs a pass for the chapter's contents on every key: 4 passes against 3 on an eight-page chapter of the guide (#1813).
- **Lay out in a worker.** A layout of 100 ms on the page's thread is a frame the person sees drop. `createLayoutWorker` keeps the page responsive, and a `tapesKey` lets each build start from the one before (see [Layout in a worker](Integration-Loading-Books#layout-in-a-worker)).
- **Keep the page still while a person types.** A page that asks for a frame on every refresh of the screen (a `requestAnimationFrame` loop, a running CSS animation) makes Chrome hold the worker's answer until the next frame: Enter, waiting for the worker, took 28.0 ms against 6.7 ms on a still page. The viewer's caret blinks with a timer for this reason; with a CSS animation the same Enter took 28.2 ms against 9.6 ms (#1803).
- **Write to the host's DOM on `layout`, not on `change`.** A host's own DOM write in the page editor's `change` event cost 5 to 10 ms at the median and 7 to 18 ms at the 95th percentile in the measures of #1824; written in `layout`, it is painted in the frame of the pages.
- **Keep the configuration object.** A build compares the configuration with its text, so a configuration changed in place is resolved again. A host that rebuilds the object for every build pays the resolution every time.
- **Allow the line breaker.** A content security policy without `'wasm-unsafe-eval'` sends every paragraph to the TypeScript breaker. The pages are the same; the layout is slower.

## Memory

**Painted pages.** The viewer paints the pages in view and `overscan` pages on each side (2 by default). Each painted page holds two canvases the size it is shown at, times the screen's pixel ratio: one for the page, one for the marks, the selection and the host's `paint` layers. A canvas costs 4 bytes per device pixel:

```text
page canvas  = (shown width × pixel ratio) × (shown height × pixel ratio) × 4 bytes
marks canvas = the same size
painted pages = pages in view + 2 × overscan
```

A page shown 800 by 1,130 CSS px on a screen with a pixel ratio of 2 has two canvases of 1,600 by 2,260 device px, about 14.5 MB each. Two pages in view with `overscan: 2` paint six pages: about 170 MB. The cost grows with the square of the zoom. A page that leaves the painted window gives its canvases back (they are set to 0 by 0), with whatever the host's layers mounted on it. A new layout paints each changed page on a spare canvas and swaps it in, so while a page is painted again it briefly holds one more canvas. The length of the book does not count: a 600-page book in the viewer holds as much canvas memory as a 6-page chapter. See [The page viewer](Integration-Page-Viewer) for the painting window.

To spend less:

- `overscan: 1` or `0`. A page scrolled into view is then painted when it arrives, and a fast scroll can show it blank for a frame. `setOptions({ overscan })` changes it on a live viewer.
- A lower `maxZoom` (8 by default). At zoom 8 a page is 64 times the canvas it is at zoom 1.
- Browsers limit the size of one canvas and the canvas memory of a tab, and the limits differ between browsers and devices. Test the highest zoom the host offers on the smallest device it supports.

**Pictures.** The canvas painter keeps scaled copies of the pictures it draws in a cache of about 256 MB, shared by every page and viewer of the JavaScript realm. One scaled copy may take at most a quarter of the cache, and a picture over 8,192 device px on a side is drawn without a copy. The decoded pictures themselves stay registered until the host lets them go: `unregisterResourceImage(fileId)` for one, `clearResourceImages()` for all, when the host closes a book. `bundleImageUrl` makes object URLs, which the host frees with its `revoke()`.

**The worker.** The layout worker keeps the last 8 documents built, by `cacheKey`, so that a chapter opened again costs no layout; a change of fonts empties them. It keeps one set of tapes, for the last `tapesKey`. A chapter of fewer than 24 pages is laid out without tapes, since recording them costs more than it saves there. `dispose()` ends the worker and frees all of it.

**Long books in Node.** `buildBundle` keeps every chapter's document until the writers are done. For a long book on a small server, run the command line, or write one chapter at a time where the output allows it (page images, a check per chapter).

## Security

### What the viewer adds to the page

The viewer adds one `<style id="postext-viewer-style">` element to the document, the first time a viewer is made, and nothing else outside its container. It writes the pages as canvases and the names of pages and marks as attributes and text (`textContent`, `setAttribute`); it never writes HTML from a string. A page whose policy refuses inline styles has two ways:

- `nonce`: the viewer writes the policy's nonce on its `<style>` element.
- `injectStyles: false`, with the stylesheet loaded as a file (`postext-viewer/styles.css`, on npm only) or the export `viewerStyles` put into the host's own stylesheet.

Both options are read when the viewer is made.

### Untrusted Markdown

A host that shows Markdown written by people it does not trust can rely on these rules of the engine:

- **No HTML.** HTML in Markdown is not interpreted. A `<script>` or an `<img onerror>` in a chapter is set as literal text on the page (see [Document format › What is NOT supported](Document-Format#what-is-not-supported)). `renderToHtml` escapes the text it writes.
- **No pictures from addresses.** Markdown image syntax (an exclamation mark, the alternative text in brackets and an address) is removed. A picture is a resource the host supplies, called by its id, and an unknown id is reported as a warning. The engine fetches no address it reads in a chapter.
- **Links with safe schemes only.** A link is kept when its target is an `http:`, `https:`, `mailto:`, `tel:` or `ftp:` URL, or a relative one. Any other scheme, `javascript:` among them, sets the link's text with no link. The PDF links absolute URLs only, and the HTML output adds `rel="noopener noreferrer"`. The viewer opens no links: a host that wants them finds them with `linkTargetAtPixel` and decides what to do.
- **Bundles stay inside.** `openBundle` refuses a file whose path leaves the bundle.

What untrusted Markdown can still do is cost time and memory. A very long chapter takes long to lay out, and a chapter with a music score makes the layout worker load the music engine, about 12 MB of WebAssembly. A host that lays out what strangers write should do it in a worker, cancel a build that runs too long (the `signal` of `build`), limit the length it accepts, and run its own checks of size.

The settings are input too. They name font families and picture ids, and the engine loads neither: fonts and pictures are what the host gives it. A host that accepts settings from users should still check them against what it intends to allow.

### A content security policy

| Directive | Needed for |
| --- | --- |
| `style-src 'nonce-…'` | The viewer's `<style>` element, with the `nonce` option; or `injectStyles: false` and the stylesheet as a file. |
| `script-src 'wasm-unsafe-eval'` | The line breaker (WebAssembly, 30 KB inside the package; no request). Without it the TypeScript breaker answers, with the same breaks. The PDF writer's text shaper (HarfBuzz) and the music engine are WebAssembly too. |
| `worker-src blob:` | A layout worker started from esm.sh or another origin: `createLayoutWorker` starts it through a one-line module in a `blob:` URL that imports the worker. A worker served from the host's own origin needs `worker-src 'self'`. |
| `script-src https://esm.sh` | Modules imported from esm.sh, in the page and in the worker. |
| `img-src blob:` | SVG pictures, which are decoded through object URLs in an `<img>` (a `data:` URL where object URLs are missing), and the URLs `bundleImageUrl` makes. |
| `connect-src` | Only for a PDF made in the browser: `harfbuzz.wasm` comes from beside the module, or from jsDelivr and esm.sh when a CDN moved the module; a CMYK or PDF/X file fetches its output profile from jsDelivr unless the host passes `outputProfile` or `profileBaseUrl`. |
| `font-src` | Wherever the host serves its font files from. |

A policy for a host that serves everything itself and loads the worker from its own origin:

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
  nonce: 'R4nd0m', // the same value the server put in the header, new for every response
});
```

This list was put together from the code: the worker's `blob:` module, the WebAssembly modules, the object URLs of SVG pictures. A host should check its policy in the browsers it supports with the browser's console open, as a refused request is reported there.

## Accessibility

The pages are pictures of text painted on canvases. The viewer names them and makes them usable with a keyboard; it does not expose the text of a page to a screen reader. A host that serves people who read with one gives the text another way.

| The viewer does | The host adds |
| --- | --- |
| The container is a region named by `labels.viewer` ("Document pages"), and a stop of the Tab key. `landmark: false` drops the role and the name; `focusable: false` takes it out of the tab order. | A heading or a name for the area, and the viewer in the host's own landmark when there is one (then `landmark: false`). |
| Each page is an image named "Page 3 of 41" (`labels.page`). The canvases are hidden from assistive technology. | The text of the pages: the chapter as HTML, the accessible PDF or the EPUB, linked beside the viewer. `pageAttributes` can add attributes to each page, such as `aria-describedby` pointing at the host's text of that page. |
| Each mark is a `<button>` over its words, named "Replacement: young bees" (`labels.annotation`), in the tab order; Enter or Space fires `annotationclick`. | What a mark leads to: the host's comment, a dialog, a list of marks that can be read without the pages. |
| A live region announces the selection ("13 characters selected", "Selection cleared") and, with a caret, the text of the caret's line. | Announcements of what the host does: a mark saved, an edit refused. |
| Page Up, Page Down, Home and End move between pages; Ctrl or ⌘ with + and − zoom; Escape and Shift with the arrow keys change the selection; the caret moves as in a text field. | A way to make a mark without a pointer: a button that acts on the current selection. |
| A visible focus ring, 3 px in `--pv-focus`, on the viewer and on each mark. | A `--pv-focus` colour with enough contrast against the host's background. |
| With `prefers-reduced-motion`, no smooth scroll and no caret blink. | The same care in the host's own animations. |
| The editing surface is named "Page text" (`labels.input`). | Instructions for people who write on the page with assistive technology, and a plain text field as another way. |

The keys and the labels are described in [The page viewer › Keyboard and screen readers](Integration-Page-Viewer#keyboard-and-screen-readers), and every label with its English text in [Viewer reference › Labels](Integration-Viewer-Reference#labels).

A checklist before release:

- Reach every mark with Tab, and open it with Enter.
- Select text with Shift and the arrow keys, and hear the count in a screen reader.
- Zoom the browser to 200 % and check that the host's controls around the viewer still fit.
- Read the chapter's text without the pages, through what the host links.
- Check the labels in each language the host offers.
- Check the colours of the marks against the page. The default colours of `postext/annotate` (`DEFAULT_ANNOTATION_COLORS`) each have a contrast of at least 3:1 on white and on #1e1e1e; a host that sets its own should check them.

The PDF written by `postext-pdf` is tagged for PDF/UA-1 unless the settings turn it off (`accessible` of `renderToPdf`, `pdfGeneration.accessible` in the settings, `--accessible` and `--no-accessible` on the command line). It is a text version to offer beside the viewer.

## Languages and writing directions

**Labels.** Every word the viewer announces comes from `labels`, in English by default (`DEFAULT_LABELS`). Pass the host's language at creation, or later with `setOptions({ labels })`. `page` takes `{n}`, `{count}` and `{label}` (the page's printed number), or a function of the page. The viewer sets no `lang` or `dir` attribute: put `lang` on the container, or on an ancestor, in the language of the labels, so that a screen reader reads them with the right voice.

**Right to left.** The offsets are positions in the Markdown, which keeps the text in reading order, so marks, anchors and edits are the same calls on an Arabic or Hebrew page. The marks are laid out from the right on a right-to-left line. With a caret, the arrow keys follow the line on the screen: the right arrow goes to the right on a right-to-left line too.

**Vertical pages.** On a page set in vertical lines (`layout.writingMode: 'vertical-rl'`) the marks are laid out along the columns, and the up and down arrows move the caret along the column. The pages themselves still stand one below the other, and the scroll is vertical.

**Binding side.** With `spread: 'facing'` the viewer pairs the pages as the book is bound: a book bound on its right edge (`document.binding` is `'right'`, as in Arabic or vertical Japanese) puts its odd pages on the left of each opening, the other way from a book bound on the left. The first page of a chapter stands on the side its number gives (`document.pageIndexOffset`).

The settings that make a book right to left or vertical, and what the host keeps per language, are in [Loading books › Languages and writing directions](Integration-Loading-Books#languages-and-writing-directions). The Cookbook draws the same marks on an Arabic page and on a vertical Japanese page in [The same marks on right-to-left and vertical pages](https://postext.dev/en/cookbook/marks-on-rtl-and-vertical-pages.md).

## Versions

**One release for all.** The packages are released together from the repository's `main` branch. Each release raises every library by the same step: `postext`, `postext-pdf`, `postext-epub`, `postext-folio`, `postext-citeproc`, `postext-scorm`, `postext-idml` and `postext-viewer`. The step is minor or major when the merged pull request says so, and a patch otherwise. The command line (`postext-cli`), the Python package and the Rust crate take the version of `postext`. The release of 7 December 2026 was postext 1.112.0 with postext-viewer 0.10.0. The GitHub Release of each version carries the command-line executables; there is no changelog file, and the pull requests and issues linked from the release commit say what changed.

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

**What a version number says.**

- `postext` is at 1.x. A minor release adds; a patch fixes. A fix to the layout can move lines in a book laid out before, in any release, when it has no setting and no pin.
- `postext-viewer` is below 1.0. A minor release (0.10 to 0.11) may change a default, as 0.3 did for where `setDocument` keeps the view.
- The viewer asks for the engine release it was built with, or a later 1.x, as its peer dependency: postext-viewer 0.10.0 asks for `postext` `^1.112.0`. React (18 or later) is an optional peer, for `postext-viewer/react`.

Pin both packages to exact versions, and on a CDN pin the viewer's copy of the engine with `?deps=postext@1.112.0`, so that the page loads one copy of the engine (see [Quick start › Install](Integration-Quick-Start#install)). Take a new release on purpose: lay the stored books out with the old version and the new, and compare the page counts and where each heading lands. `postext info book.postext --pages --json` gives a bundle's pages from the command line.

**Settings across versions.** `CONFIG_VERSION` (22 in postext 1.112.0) names the rules a configuration is written for. When a release changes what a setting means, the number goes up, and `migrateConfig(config, configVersion, { content })` of `postext/bundle` writes into the older settings the values that keep the old result. Store the number with the settings, migrate once when it changes, and store the result under the new number: some pins multiply a value, so settings migrated twice would change twice. `openBundle` does it for a bundle. The details are in [Loading books › Engine upgrades](Integration-Loading-Books#engine-upgrades).

## Testing

The viewer is tested in Chrome by the repository (`packages/postext-viewer/e2e`, `pnpm e2e` in that package). A host can test its integration the same way. The ideas worth taking:

- **A real browser, a fixed screen.** Vite serves small pages, and Puppeteer drives the installed Chrome headless, with a viewport of 900 by 760 and a pixel ratio of 2 (`--force-device-scale-factor=2`). A pixel ratio of 2 finds the mistakes that a ratio of 1 hides.
- **A log of every event.** Each test page keeps the viewer, the Markdown and a log of every event on `window.e2e`. A test waits for the first `render` event, acts, and reads the log: the `select` event's `text`, the `pagechange` event's `pageIndex`.
- **Points from offsets.** A test does not guess pixels. It asks the viewer where a piece of text is (`viewer.rangeRects(range)`) and turns that into a point of the screen (`viewer.pageToClient`), then moves the mouse there.
- **What a person hears.** The checks read the names of pages and marks (`aria-label`) and the text of the live region (`.pv-live`).
- **The clipboard without permissions.** A `copy` is checked by dispatching a `ClipboardEvent` with a `DataTransfer` of its own and reading what the viewer put in it.
- **No blank frame.** A check records the screen with the DevTools protocol's screencast across ten new layouts and fails if any frame shows a blank page.
- **Timings as tests.** The cost of `setDocument` is a check that fails above 2 ms, and the key measures run on every pull request.

A drag that selects four words, and what the viewer reports:

```js
import assert from 'node:assert/strict';
import puppeteer from 'puppeteer-core';

const browser = await puppeteer.launch({
  executablePath: process.env.CHROME, // the installed Chrome
  headless: true,
  args: ['--force-device-scale-factor=2'],
});
const page = await browser.newPage();
await page.setViewport({ width: 900, height: 760, deviceScaleFactor: 2 });
await page.goto('http://localhost:5173/reader.html'); // the host's own test page
// The test page sets window.e2e = { viewer, log: [], at(text) } and pushes every event into log.
await page.waitForFunction(() => window.e2e?.log.some((l) => l.type === 'render'));

/** The point of the screen at the start or the end of a text. */
const pointOf = (text, side) => page.evaluate((t, s) => {
  const { viewer, at } = window.e2e;
  const r = viewer.rangeRects(at(t))[0]; // at(): the host's helper, the Markdown range of a text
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

Beyond the viewer, a host tests what is its own: that an anchor stored before a revision is found after it (`resolveAnchor` returns `exact` or `moved`), that its marks follow an edit, and that its checks in a pipeline fail on a broken chapter (see [Checks in a pipeline](Integration-Server-and-Pipelines#checks-in-a-pipeline)).

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| The viewer shows nothing, with no error. | The container has no height. The viewer fills its container (`height: 100%`), and a container with no height of its own is 0 px tall. | Give the container a height, or place it in a flex or grid parent that gives it one. |
| One page stays blank. | Its painting threw (a `paintPage` or a host layer, for example). The viewer leaves the page blank and fires `error` with `pageIndex`, `error` and, for a layer, `layer`. | Listen to `error`, fix the cause, and call `viewer.repaint(pageIndex)`. |
| Text in the wrong font, or lines that break oddly once the right font shows. | The fonts were not loaded before the layout, so the text was measured in a fallback. In a worker: the worker does not share the page's fonts; the console shows `"…" is not available inside the layout worker` and the build's stats list `missingFonts`. | Await `prepareFonts` (or `loadBundleFonts`) before the first layout; send the faces to the worker with `registerFonts`; lay out again. Fonts that arrive after the painting need `viewer.repaint()`. |
| Grey boxes where pictures should be. | No image is registered for the picture's `fileId`. The painter draws a placeholder and reports `missingImage` to `onWarning`. | `registerResourceImage` or `registerBundleImages` before painting; in the viewer, `render: { onWarning }` shows which. Then `viewer.repaint()`. |
| Marks or selections a few characters off. | The host counts offsets in another text: without the front matter, after a change of line endings, in bytes, or in code points. Offsets are UTF-16 positions in the chapter's file as it is stored, front matter included; an emoji counts 2. | Keep the chapter's text exactly as laid out, and count with JavaScript string indices. Store the text a mark was made on with its anchor (see [Anchors and edits](Integration-Anchors-and-Edits)). |
| A chapter with Windows line endings loses its lists, code blocks and boxes. | Before postext 1.104.1, Markdown with CRLF line endings was not parsed the same way as the same Markdown with LF line endings (#1785). | Update. Since 1.104.1 CRLF is read as LF; each `\r` still counts in the offsets. |
| Marks move to the wrong words after an edit. | `setDocument` without `annotations` keeps the marks at their old offsets, which now point at other text. | Move each mark through the edit with `mapOffset(change.map, offset)` (the page editor's `change` and `applyEdits` both return a `map`) and pass the new marks with the new document. |
| The pages do not change after the host changed the pictures or resources. | The worker build was given the same `resourcesKey` as before, so the worker kept the resources it had. | Change `resourcesKey` whenever the resources change, or leave it out. |
| Pages still show an old layout after the text or the settings changed. | A `cacheKey` that does not change with the chapter's text and settings: the worker answers a build with a key it holds from its cache, with the document built before. | Build `cacheKey` from everything the layout reads (the text, the settings, the resources, the continuation), or leave it out. `tapesKey` is different: it names the chapter and stays the same across its edits. |
| The layout worker does not start when the engine comes from a CDN. | A browser starts a worker only from the page's own origin. From esm.sh the client starts it through a `blob:` module; the policy refuses `blob:` in `worker-src`, or another CDN does not send CORS headers. | Add `worker-src blob:`; from another CDN, pass `url` to `createLayoutWorker` and serve it with CORS, or serve the worker from the host's origin (see [Loading the worker from a CDN](Programmatic-Usage#loading-the-worker-from-a-cdn)). |
| Pictures registered by the host are painted as placeholders, though the code registers them. | Two copies of the engine are loaded (a CDN without `?deps=`, or a JSR install that adds a second name). Pictures and caches are kept per copy. | Load one copy: pin `?deps=postext@…` on esm.sh, or install the npm packages (see [Quick start › Install](Integration-Quick-Start#install)). |
| The viewer has no style, and the console reports a refused style. | The page's policy refuses inline styles. | Pass `nonce`, or `injectStyles: false` with the stylesheet as a file. |
| Double click, copy and the caret do nothing. | The viewer was given no `markdown`. | Pass `markdown` with the document, and with each `setDocument` when the text changes. |
| In Node: `document is not defined`. | `renderPage`, `loadBundleFonts` and `registerBundleImages` use the browser's DOM. | Use `renderPageToCanvas` on a Skia canvas, and register fonts and pictures with Skia (see [Server and pipelines › Node](Integration-Server-and-Pipelines#node)). |
| In Node: `renderToPdf` fails with `failed to load font(s)`. | The settings name a family the bundle does not carry. | Pass a `fallback` to `bundleFontProvider` that returns the face's bytes as a `Uint8Array`. |
