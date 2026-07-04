# CLAUDE.md

Guidance for Claude Code / AI agents working in this repo.

## What this is
**Eleven Sound** — a generative polyrhythm **music + visual** web app (Web Audio API + canvas), inspired by the *Lucid Rhythms* YouTube channel. Lệch-pha rings; each time a "ball" crosses a line it plays a note. Includes a node-graph editor, presets, a random generator, and video+audio recording to WebM.

The whole app is **one self-contained file: `eleven-sound.html`** (~2k lines: `<style>` + HTML + one `<script>`).

## Core rule: keep it a single file
Do **not** split into separate JS/CSS modules or add a build step. Reasons:
- The app must run by double-clicking the file (`file://`), no server. ES-module imports are blocked over `file://`.
- The "Full app" recording rasterizes the DOM via an SVG `<foreignObject>` that embeds the inline `<style>`; external stylesheets would break it (CORS + cssRules).

Navigate the big file with `grep` to locate, then read a small window — don't read the whole file. Token cost tracks what you read, not file size.

## How to run / test
- **Run:** open `eleven-sound.html` in a real browser (Chrome/Edge/Firefox). Not the VS Code embedded preview (it eats the Tab key).
- **Verify (no audio needed):** headless smoke test with `puppeteer-core` driving Edge:
  - `executablePath: '/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge'`, `headless:'new'`, arg `--autoplay-policy=no-user-gesture-required`.
  - Load `file://…/eleven-sound.html`, drive the UI, assert structurally (oscillator counts, node `state`, canvas pixels, produced Blob size). Put throwaway scripts in the scratchpad, not the repo.
  - Always run a headless check before committing.

## Conventions
- **UI text is English** (buttons, labels, hint, tooltips). The node **Info popup docs stay Vietnamese** on purpose.
- Preset value `lucid`, `buildLucid`, and *Lucid Rhythms* homage comments credit the inspiration — keep them; they are not the app name.
- Commit on a feature branch; the human pushes / opens the PR. Commit message trailer:
  `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`
- The maintainer writes in Vietnamese — reply in Vietnamese.

## Architecture pointers (all in `eleven-sound.html`)
- **Audio bus** (`bus`, `async init`): master → warmth filters → compressor → destination, plus a reverb send (procedural IR convolver) and `recDest` (MediaStreamAudioDestinationNode) tapped for recording. Per-note voices `playPluck/playMarimba/playBell/playBass`, drones `startPad/startSub`.
- **Node graph:** `DEFS` registry (sources/processors/sinks), `evalGraph` topological eval each tick; audio scheduled on a `setInterval` lookahead clock so it keeps running when the tab is hidden. `PALETTE_GROUPS` feeds the Tab palette.
- **Viewport (`vp`):** two canvases — `#vpBg` (nebula/stars) + `#vpCanvas` (rings/balls/particles, additive). `vp.draw` uses `FILL` to keep foreground airy.
- **Wires:** drawn on a `#wireFx` canvas each rAF (smooth animated dashes); SVG `#wires` keeps only invisible `.hit` paths for click-to-disconnect.
- **Recorder:** realtime `MediaRecorder` → WebM. Modes: `viewport` (composite the two canvases, with aspect sizes 16:9/1:1/9:16 via `fitRect` cover+contain) and `app` (foreignObject DOM snapshot + live canvases composited). `uiDirty` gates re-snapshotting.
- **Simple/Pro mode:** `body.simple` hides the editor (keeps Play/Preset/Record/Random); persisted in `localStorage.elevenMode`.

## Known issue
`autoArrange()` leaves exactly one overlapping node pair on **random** graphs (hand-authored presets are fine). Pre-existing layout quirk; not yet fixed.
