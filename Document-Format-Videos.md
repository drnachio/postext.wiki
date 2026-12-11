# Document format: videos

> Embed YouTube, Vimeo, self-hosted video files, and HLS streams: output behavior across print and digital formats, poster frames, player options, VDT data, bundles, and playback on Folio's 3D pages

*Generated from [`docs/document-format-videos-en.mdx`](https://github.com/drnachio/postext/blob/develop/docs/document-format-videos-en.mdx) (updated 2026-12-10). Read it on [postext.dev](https://postext.dev/en/docs/document-format-videos), where it is also available in Spanish, Catalan, Portuguese, French, German, Italian, Greek, Russian, Chinese, Japanese and Arabic. To change this page, edit the MDX and run `pnpm wiki` in `apps/web`.*

## In short

This guide explains how to include videos from YouTube, Vimeo, self-hosted files, or HLS streams in a Postext publication. You cite a video in your manuscript just like an image, and it receives its own numbering sequence alongside figures and tables. In print and PDF, Postext renders a poster frame with a play mark and a QR code that links to the video, while HTML and EPUB editions play it directly. In the 3D Folio viewer, self-hosted videos play right on the paper surface and keep running even as the page turns.

In Postext, a video behaves like any other floating resource: you declare it once, cite it in your manuscript, and let the engine place it in the first available slot after its reference. For general rules on citations, numbering, placement, and text wrap, see [Document format: pictures and tables](Document-Format-Resources). Everything below is specific to video.

> [Video inside your books: a QR code on paper and a native player on screen](https://youtu.be/FLlRGWCrnJE) · 4:07

## Videos

A **video** resource (`kind: 'video'`) can point to YouTube or Vimeo, or to your own media — either a local file bundled with the book (MP4, WebM) or a remote URL serving a video file or an **HLS stream** (an `.m3u8` playlist).

Videos are placed, captioned, floated, and cited just like images, with their own numbering sequence: the built-in `video` type prints *Video 1.1*, *Video 1.2*… alongside *Figure 1.1* and *Table 1.1* (see [Configuration › Resource types](Configuration-Resources#resource-types)). Each output format renders the video in the way that suits the medium best:

| Output | What it shows |
| --- | --- |
| Canvas, PDF | The video's **poster** frame overlaid with a play mark and a QR code that opens the video ([Configuration › Video style](Configuration-Resources#video-style)). In PDF output, the poster itself is also a clickable link to the video. |
| Folio | The printed poster at rest. Clicking it plays the video **directly on the page**, and playback continues smoothly as the leaf turns (see [Videos on Folio's pages](#videos-on-folios-pages) below). YouTube and Vimeo embeds remain posters in 3D view. |
| HTML viewer | An interactive **player**: YouTube's or Vimeo's embed, or the browser's native HTML5 player for files and direct URLs. HLS streams play natively in Safari and recent Chrome; in other browsers, the host can attach a library such as hls.js (as the Sandbox does). Setting `videoStyle.html: 'poster'` displays the static poster instead. |
| EPUB | Self-hosted files play in the reading system's native player, either packed inside the EPUB or streamed from their production URL. Because EPUB specifications disallow third-party web players and HLS playlists, YouTube, Vimeo, and HLS streams render as linked posters. On reading systems that run scripts, videos on the same page or chapter honor `player.exclusive`: starting one pauses any other video that cannot play alongside it. |

```ts
const talk: Resource = {
  id: 'keeper-talk', typeId: 'video', kind: 'video',
  caption: 'The keeper explains the lamp.',
  altText: 'A lighthouse keeper beside the lamp',
  createdAt: 0, updatedAt: 0,
  video: {
    source: 'youtube',                        // 'youtube' | 'vimeo' | 'file'
    url: 'https://youtu.be/aqz-KE-bpKQ',
    poster: { fileId: 'talk.jpg', format: 'jpeg', width: 1280, height: 720 },
    start: 30,                                // plays from 0:30; the printed link starts there too
  },
};
```

Cite a video in your Markdown just as you would a figure: `:ref{id="keeper-talk"}` prints *Video 1.1* and floats the video to the first available slot after the reference, while `::resource{id="keeper-talk"}` with `placement.position: 'here'` sets it inline.

The fields of `Resource.video` (`ResourceVideo`) are:

| Field | Type | Meaning |
| --- | --- | --- |
| `source` | `'youtube'` · `'vimeo'` · `'file'` | Where the video comes from: YouTube, Vimeo, or your own media (`'file'`), whether uploaded or hosted at a URL. |
| `url` | `string` | For YouTube or Vimeo, the video URL in any standard form (watch page, `youtu.be`, Shorts, embed URL, `youtube-nocookie.com`; Vimeo page, channel URL, or unlisted link with its privacy hash). For a `'file'` source, its **production URL** where published editions will find it — if no local file is attached, the video streams directly from this address (an MP4, WebM, or HLS `…/master.m3u8`). |
| `fileId`, `format` | `string` | For uploaded media, the out-of-band file identifier (stored like a bitmap) and its format: `'mp4'`, `'webm'`, `'ogv'`, `'mov'`, or `'hls'`. If `format` is omitted, Postext infers it from the URL extension (`.m3u8` resolves to `'hls'`), defaulting to `'mp4'`. |
| `poster` | `{ fileId, format, width, height }` | The bitmap image used as the poster frame. |
| `width`, `height`, `duration` | `number` | Frame dimensions in pixels (used to preserve aspect ratio when no poster is supplied) and total duration in seconds. |
| `posterTime` | `number` | Timestamp in seconds of the frame captured from a video file as its poster, saved so you can re-open and adjust it later. |
| `start`, `end` | `number` | Playback range in seconds. Both the printed QR code and the PDF link jump directly to `start`. |
| `player` | `VideoPlayerOptions` | Per-video player overrides layered on top of `videoStyle.player`. |

**Poster frames.** A video's poster fills the full width of its slot (or the `placement.width` fraction of it) while preserving its aspect ratio, regardless of pixel resolution — a small screen-captured frame scales up to fit the slot rather than printing tiny. Like any bitmap, a poster can define a [safe area](Document-Format-Resources#safe-area) and respect `placement.align`. If a video has no poster, Postext draws a dark placeholder in the video's aspect ratio (defaulting to 16:9) with the usual overlays and emits a `videoWithoutPoster` content warning. In the Sandbox, pasting a YouTube or Vimeo URL fetches the poster automatically; for local video files, you scrub to pick any frame you want.

**URLs and links.** The printed QR code and PDF hyperlink open the canonical watch page (`https://youtu.be/<id>` or `https://vimeo.com/<id>`) at `start`. Because local files have no watch page, print outputs link to their production `url` — the same URL used to stream a remote-only MP4, WebM, or HLS video. If no URL is provided, print output omits both the QR code and the link (raising `videoWithoutUrl`), and HTML or EPUB outputs without an embedded file fall back to the poster. If a YouTube or Vimeo URL cannot be parsed as a valid video on that platform, Postext raises `videoUrlInvalid` and displays the poster instead of a broken player.

**Player configuration.** Playback options — controls, download button, fullscreen, playback speed menu, picture-in-picture, casting, autoplay, muted start, looping, preloading, and privacy-enhanced embeds — can be set book-wide in `videoStyle.player` and overridden per clip in `video.player`. Each player honors every option its platform supports (see [Configuration › Video style](Configuration-Resources#video-style)).

In the HTML backend, pass a `resourceVideoUrl(fileId)` resolver to turn bundled file IDs into playable URLs (just like `resourceImageUrl` for images); if none is returned, it falls back to the production URL. The `videos: { files, streams, hls }` option overrides `videoStyle.html` per source type (`hls` follows `files` unless set explicitly) — the EPUB writer uses this to control which clips become embedded players versus linked posters. Any `<video>` element playing an HLS URL carries a `data-pt-hls` attribute so hosts can wire up an HLS player in browsers without native support (Safari and recent Chrome play HLS natively). In right-to-left books, both the player and poster overlays are unmirrored like images so QR codes remain scannable.

**In the VDT.** A video's layout block has `kind: 'video'`, its poster stored in `fileId` / `format` (rendered like a bitmap), and a `video` (`VDTResourceVideo`) payload containing:
- `link`: the destination URL for readers;
- `embedUrl`: the YouTube or Vimeo embed URL with player options applied;
- `fileId` and `mimeType`: the local file reference and media type (`application/vnd.apple.mpegurl` for HLS);
- `start` / `end`, resolved `player`, `linkPoster`, and `html`;
- `playMark` and `qr` overlays (QR modules encoded as rows of `'0'` and `'1'`), with rectangles relative to the body's top-left corner.

If you are building a custom renderer, `postext` exports the underlying helpers directly: `parseVideoUrl`, `videoWatchUrl`, `resourceVideoLink`, `videoEmbedUrl`, `videoEmbedAllow`, `videoElementAttributes`, `mediaFragment`, `videoMimeType`, `videoFormatOfUrl`, `resourceVideoFormat`, `isHlsMimeType`, `HLS_MIME_TYPE`, `youtubePosterUrls`, `encodeQr`, `layoutVideo`, `playMarkTriangle`, and `qrModuleRuns`.

**In `.postext` bundles.** A bundle stores both the video file (`resources/<id>.mp4`) and its poster (`resources/<id>.poster.jpg`). In `preset.json`, the resource entry records those paths under `file` and `poster`, stores the poster's `width` and `height`, and keeps the remaining settings in `video` without file IDs. Pass `bundleVideoUrl(bundle)` as your `resourceVideoUrl` resolver to serve clips directly from an opened bundle. A video streamed solely from a remote URL has no `file` entry — only its poster is packaged. In multilingual bundles, each language can supply its own `poster` and `video` (for example, a dubbed or subtitled cut at a separate URL) under `localized[…].resources`.

### Videos on Folio's pages

In the [3D book viewer](Programmatic-Usage-HTML-Folio-and-EPUB#a-3d-book-postext-folio), self-hosted and direct-stream videos play right on the printed page. Clicking the poster starts playback regardless of the current pointer tool (page turning, camera orbiting, or text selection). Because the page shader paints each video frame directly onto the paper mesh, the video bends and curls naturally with the leaf as it turns and keeps playing throughout the motion.

Clicking a playing video pauses it, clicking again resumes it, and pressing Space or Enter toggles the first video on the open spread. Starting a second video stops the first (returning it to its poster); playback also stops when the book settles on a spread where the video is no longer visible, or when it reaches `end`. Hovering over a playable video switches the cursor to a hand, while dragging from inside the frame still turns the page or orbits the view. A video configured with `video.player.autoplay` starts automatically the first time the book settles on its spread — even during incremental layout — and will not auto-replay later in that viewer session.

Setting `video.player.exclusive: false` (since postext 1.18) allows a video to play alongside others: starting it stops only exclusive videos, so several non-exclusive clips can run simultaneously on a spread (starting an exclusive video still stops them all). When paired with `autoplay`, a non-exclusive video starts muted every time the reader opens its spread and stops when they turn away — ideal for silent ambient loops (`loop: true`) that wake up whenever the page comes into view.

- **Supported sources.** Folio plays uploaded files (resolved via the `videoUrl` callback, such as an object URL in the Sandbox) and direct URLs for MP4, WebM, and HLS streams. Where the browser supports Media Source Extensions, HLS streams run through [hls.js](https://github.com/video-dev/hls.js) — an optional peer dependency of `postext-folio` lazy-loaded on first play — capped to the quality variant closest to the video's on-screen size so a small figure never downloads a 4K stream; browsers without MSE fall back to native HLS. Requests append a `pt-cors` query parameter to avoid reusing non-CORS responses cached by another player. YouTube and Vimeo rely on iframes that WebGL cannot sample as textures, so clicking their posters simply turns the page as usual.
- **Cross-origin access (CORS).** WebGL can draw a remote video onto a page texture only if its server permits cross-origin reads (`Access-Control-Allow-Origin`). Otherwise, the frame stays on its poster and `onVideo` reports `error`.
- **Audio and autoplay.** Click-to-play starts with sound enabled (falling back to muted only if the browser blocks audio). An autoplaying video plays with sound once the reader has interacted with the page (turning to the spread counts); before any gesture, it begins muted, and the reader's first click unmutes it rather than pausing. Use `video.player.muted`, `loop`, and `start` / `end` to control initial sound, looping, and trim points.
- **Orientation and cropping.** Video frames follow the layout faithfully: rotated with rotated resources, upright on vertical pages, unmirrored in right-to-left books, and cropped identically whenever the poster defines a [safe area](Document-Format-Resources#safe-area).
- **Fallback rendering.** When WebGL2 is unavailable or the reader prefers reduced motion, Folio overlays a standard HTML `<video>` element over the page instead.

```ts
const book = createFolioFromDocument(container, doc, {
  // Resolve an uploaded video's fileId to a playable URL (e.g. an object URL).
  videoUrl: (fileId) => urls.get(fileId),
  onVideo: ({ resourceId, state }) => console.log(resourceId, state), // playing | paused | stopped | error
});
book.stopVideo();
```

Pass `videos: false` to disable on-page video playback altogether. Hosts building custom controls can trigger playback programmatically with `toggleVideoAt({ page, x, y })` and locate every interactive video region on a page with `pageVideoSpots(page, doc)`.

Two Cookbook recipes show videos in practice: Nº 131, [A film club programme with QR codes on the posters](https://postext.dev/en/cookbook/film-club-video-qr.md), formats each film as a title card with a play mark and QR code, and Nº 132, [A lab sheet whose clips play on screen and in the EPUB](https://postext.dev/en/cookbook/pendulum-lab-video-players.md), configures HTML player options and bundles clips into a fixed-layout EPUB.
