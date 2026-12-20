# Renard

Install Renard for Firefox from https://addons.mozilla.org/en-US/firefox/addon/renard-pixel-fox/!

![Renard's answer bubble open beside the fox on a dark page, answering "why 256 per token vector"](docs/screenshot.webp)

Pixel-art fox in the side margins of claude.ai, chatgpt.com, and any https site
you turn it on for. Click the fox to ask about the page. Between questions it
wanders and naps.

- Built-in Gemma on WebGPU, offline after a one-time download. No API key.
- Or an Anthropic, OpenAI, or Gemini key (Gemini has a free plan).
- Read chat (Read page on other sites) sends the conversation or page text with
  your question. Hidden text is dropped, and the bubble warns if the text has
  instructions aimed at AI assistants.
- Screenshot a region with the camera button, or paste/drop an image. API
  models only.
- Fox lines (`src/lines.json`) and animations are scripted. The model only
  writes answers.

Firefox is the main target. Chrome loads from source for now.

## Setup

Node.js 20+, Firefox 142+ or Chrome/Chromium 116+.

```sh
npm install
```

`postinstall` copies Transformers.js, ONNX Runtime Web (~28 MB), KaTeX, and
highlight.js into `src/vendor/` (git-ignored). To skip dependency install
scripts: `npm ci --ignore-scripts && npm run vendor`.

### Sprite sheet

Elthen's "2D Pixel Art Fox Sprites" can't be redistributed on its own, so it's
not in the repo. Download it from itch.io and save the sheet as
`src/assets/fox-sprite-sheet.png` (448×224, 32×32 frames, 14 columns × 7 rows, facing right).
Without it Renard shows a static placeholder fox.

Toolbar icons are original, drawn by `scripts/make-icons.mjs` (`npm run icons`)
and committed.

### Firefox

```sh
npm start
```

Opens Firefox through `web-ext` with live reload. To use your own profile
instead: `about:debugging#/runtime/this-firefox` → Load Temporary Add-on →
`src/manifest.json` (removed on restart). Firefox keeps the manifest from load
time. Click Reload on Renard's entry after pulling or editing, or new pages get
a stale script list and the fox can disappear.

Host access is optional for MV3 in Firefox. A `!` badge on the toolbar icon
means it's missing. Click Allow access in settings.

### Chrome

`src/manifest.json` targets Firefox, so build a Chrome copy:

```sh
npm run build:chrome
```

`chrome://extensions` → Developer mode → Load unpacked → `dist/chrome/`.
Rebuild and reload after edits. `npm run start:chrome` builds and opens a fresh
profile.

### First run

Settings opens on install with a skippable tour (Take the tour again replays
it). For an API, pick a provider, paste a key, and choose from the provider's
model list. Free Gemini keys: [Google AI Studio](https://aistudio.google.com/apikey).
Google may use free-plan data to improve its products. For no key, pick
Built-in and download Gemma.

## Built-in model

Gemma via Transformers.js on WebGPU. Weights download once from Hugging Face
into extension storage. Settings shows their size and can delete them.

| Model | Chrome | Firefox | Notes |
| :--- | :--- | :--- | :--- |
| Gemma 3 1B (default) | 0.8 GB | 0.9 GB | Quick, fine for short questions and summaries |
| Gemma 4 E2B | 3.1 GB | 3.6 GB | Noticeably smarter, needs ~5 GB free memory |

WebGPU: Chrome 116+, or Firefox 147+ on Apple Silicon Macs and Windows (not
Intel Macs or Linux yet). Firefox gets the larger `q4` builds since its WebGPU
rejects a shader in Chrome's `q4f16` builds.

Gemma 3 1B, Firefox, Apple Silicon: ~0.5 s to first token, ~8 tokens/s. Chrome
is faster. Read chat sends less context to the built-in model than to APIs.

## Usage

    Click the fox     open the bubble
    Enter             ask
    Shift+Enter       new line
    Esc or ✕          close the bubble
    Alt+Shift+F       open or close the bubble
    Alt+Shift+H       hide or show Renard

Expand button for a larger view. Drag a corner to resize. Drag the fox anywhere
and it returns to the nearest margin (side and height saved per site).

Toolbar menu:

- Show Renard: fox on or off for every tab
- On this site: per-site toggle, asks for access to just that site (https only)
- Open settings

Every website (settings → Sites) asks once for access to all websites and runs
on every https page. On this site then opts single sites out. Turning it off
stops Renard on sites you didn't add. Firefox gives the access back. Chrome
keeps it until removed in extension settings, since revoking it would also
revoke claude.ai and the provider APIs.
If the browser revokes it, the switch stays on and settings shows Allow access
until it's granted again.

Rebind shortcuts at `about:addons` → gear → Manage Extension Shortcuts, or
`chrome://extensions/shortcuts`. Alt is Option on macOS. Shortcuts work inside
text fields too, because Renard listens for them itself.

## Privacy

No Renard server. Questions go straight to the chosen provider, or stay local
with the built-in model. Page text is read only when you send with Read chat on.
Screenshots are taken only after a camera click and area pick. Neither is
stored.

API keys are stored unencrypted in IndexedDB on the extension's origin. Only the
background script reads them. Websites and Renard's page scripts can't open that
database. See [PRIVACY.md](PRIVACY.md).

## How it works

```
src/
  manifest.json          MV3, written for Firefox (the Chrome build swaps in a service worker)
  background/            API calls, settings, site scripts, badge (background.js lists its modules)
  shared/                constants, settings access, provider clients (providers/), prompt, image scaling
  engine/                built-in model (Transformers.js on WebGPU)
  content/               on-page UI: the fox, the bubble's outline, the screenshot picker (app.js lists its parts)
    adapters/            per-site chat reading, composer location, theme, and web.js for any other page
  bubble/                the bubble's contents in an extension frame, and the Markdown renderer
  popup/                 toolbar menu (show Renard, this site, settings)
  options/               settings page, one module per section
  lines.json             canned fox lines
  fonts/                 Silkscreen (SIL Open Font License)
  icons/                 toolbar icons (original fox head, from scripts/make-icons.mjs)
  vendor/                Transformers.js, ONNX Runtime Web, KaTeX, highlight.js (copied on npm install)
scripts/                 icon generator, engine vendoring, store packaging
test/                    unit tests (node --test)
```

### Page isolation

- Fox and bubble outline: closed Shadow DOM. The background script sends the
  sprite, fonts, and CSS as bytes, so there are no extension URLs for the
  page's CSP to block. Sprite is drawn on a canvas.
- `bubble/`: extension page in an iframe. Sites can't read or script it, and
  it's absent from `window.frames`.
- Content script ↔ frame: `MessageChannel`, accepted only with a one-time key
  from the background script, which pages can't reach. Keystrokes in the frame
  don't reach the page, so the frame handles Esc and shortcuts itself.

### Site adapters

- `content/adapters/` is the only site-specific code. Chat adapters read user
  and assistant turns, locate the message box for the bubble to avoid, and
  report the page theme. If messages aren't found, Renard says so and answers
  without the chat.
- `web.js` reads the largest main or article region on other sites.
- `adapters/text.js` skips buttons and anything `visibility.js` marks hidden,
  so a page can't hide instructions for the model.

Added sites get optional host access from the toolbar menu, then
`scripting.registerContentScripts` and injection into open tabs. Every website
is one registration for all https pages. Sites turned off from the menu get the
script but stay hidden. Firefox drops registrations on update, and the
background script rebuilds them at startup. Styles use constructed stylesheets
where supported, because some CSPs block inline styles.

### Models

- Each question opens a port to the background script, which makes the API
  call and streams the answer back. Closing the port cancels the request.
- `engine/`: Transformers.js on WebGPU, hosted in Firefox's background page or
  Chrome's offscreen document (service workers can't host it). Pings during
  answers and downloads keep Firefox from suspending the idle background page
  after ~30 s. Engine code ships in the package. Only weights are downloaded.
- `shared/providers/`: one file per provider, each calling the API with
  `fetch` and parsing the SSE stream. Anthropic Messages (`anthropic-version: 2026-10-21`), OpenAI Responses,
  Gemini `streamGenerateContent?alt=sse` with the key in `x-goog-api-key`,
  never the URL.

Optional fields (low effort, refusal fallbacks, reasoning effort, Gemini
thinking level) are sent when the model supports them. If the model rejects
one, the request is retried once without them.

### Screenshots

`content/region.js` dims the page and returns the dragged area.
`tabs.captureVisibleTab` grabs the tab, and `shared/image.js` crops and scales
to ≤1568 px on the long edge and ≤1.15 MP. Pasted and dropped images get the
same scaling in the frame. The image goes before the question text as an
Anthropic image block, OpenAI `input_image`, or Gemini `inlineData` part.

## Development

```sh
npm test              # unit tests
npm run lint          # web-ext lint (Mozilla's add-on linter)
npm run icons         # regenerate src/icons/
npm run build         # store zips in dist/
npm run test:firefox  # install the Firefox zip in a headless Firefox and walk the tour
npm run test:chrome   # the same in a headless Chrome
```

`test:firefox` and `test:chrome` need that browser installed (`FIREFOX_BIN` /
`CHROME_BIN` to override). They run `test/e2e/tour-suite.mjs` on fresh
profiles: install, skip, update from 0.1.3, replay, reduced motion, dark mode,
phone and short-window sizes. Stress cases cover spammed clicks and keys,
mid-step resizes, drags across the frame, replay spam, and finishing in one of
two settings tabs. Each scenario checks that no setting changed by accident and
the page is cleanly in or out of the tour. A last check opens the toolbar popup
in a tab. Screenshots go to `dist/e2e-shots/<browser>/`. The update scenario
needs `dist/renard-<browser>-0.1.3.zip` (or `--old` with a pre-0.1.4 zip) and is
skipped without it.

Release steps for AMO and the Chrome Web Store: [docs/publishing.md](docs/publishing.md).

Permanent Firefox install: sign as an unlisted add-on on addons.mozilla.org
(free, automatic), or use Developer Edition with
`xpinstall.signatures.required` set to `false`.

Never change the add-on ID `renard-companion@YeziShanYang`.

## License

Copyright (C) 2026 YeziShanYang. GPL-3.0-only. See [LICENSE](LICENSE).

- Fox art: "2D Pixel Art Fox Sprites" by Elthen, licensed separately, not in
  this repo.
- Silkscreen font by The Silkscreen Project Authors, SIL Open Font License
  (`src/fonts/OFL.txt`).
- Transformers.js by Hugging Face (Apache 2.0), ONNX Runtime Web by Microsoft
  (MIT), KaTeX (MIT), highlight.js (BSD 3-Clause), copied into `src/vendor/` on
  install.
- Gemma models: Google, downloaded from Hugging Face under each model's terms.
