# recorder

How a room's showcase becomes a GIF or an MP4. All of this applies only when the profile has stageshow on. With it off, write none of these files.

The recorder is described here and not shipped. Write `scripts/record.mjs`, the Vite middleware and `parts/showcase-download.tsx` from these rules the first time a room has a showcase.

## What it needs

- The stageshow skill, installed by the developer, with `npm install` run once inside its folder. If the folder has no `node_modules`, ask before running it. Its `playwright-core` drives the browser, so the lab adds no browser dependency of its own.
- Google Chrome, or another Chromium given through `CHROME_PATH`.
- `ffmpeg` on the system path.

The script finds the stageshow folder at run time, in this order: the `STAGESHOW_DIR` environment variable, `.agents/skills/stageshow` and `.claude/skills/stageshow` at the workspace root, then the same two under the home folder. If your skill list shows it somewhere else inside the workspace, add that path as a candidate when you write the script. Never write an absolute home path into the script's candidates or the profile. It differs per developer.

## The kit

Copy the stageshow skill's `kit/` folder into `.lab/kit/` and import from `../kit`. Keep the folder name `kit`. Stageshow's film checks tell the kit's CSS from the room's by a `/kit/` path, and another name flags every kit rule.

- The kit's React and icon imports follow the "One React" rule in `harness.md`.
- Keep the kit's own CSS imports. They are scoped to its class names.
- Copy it unmodified. If a kit rule breaks a real component inside a stage, patch the copy, leave a comment where the rule was and record the patch in the profile's "Showcase" section, so the next copy repeats it.

## The scene

The room builds its scene by the stageshow skill's rules. Read that skill first. The lab adds four requirements:

- Real components go inside the stage in place of the kit's lookalikes, so the scene runs the current code.
- The stage takes its theme from `useLabTheme()`, so it follows the header toggle with the components inside it.
- Every beat calls `a.mark()`. A looping scene gives each beat its own name.
- A room with several showcases wraps each in an element with `data-showcase="<id>"`.
- Film the scene with stageshow's own gate at the room's width and at a phone width, and fix what it flags before handing over. Run it from the stageshow folder, as that skill describes: `node scripts/film.mjs "http://127.0.0.1:<port>/?room=<room>" --select ".<stage class>" --gate`, then again with `--width 390`. A fault the gate finds on a real component, such as a jump or an element appearing with no entrance, is a component fault. Report it. Don't hide it in the scene.

## Download buttons

`ShowcaseDownload` in `parts/showcase-download.tsx` goes under every stage. It takes `room` and an optional `showcase` id.

- Two plain buttons drawn with the lab chrome: "Download GIF" and "Download MP4".
- A click requests `/__record?room=<name>&format=gif|mp4`, plus `&showcase=<id>` when set, and saves the answer as `<file>.<format>`. `<file>` is `<room>-showcase`, or `<room>-<id>-showcase` with a showcase id. The script and the middleware use the same name.
- While it runs, the clicked button reads "Recording GIF" and the other is disabled. A recording takes about as long as two loops of the scene plus the encode. A failure prints the server's message beside the buttons in `--lab-danger`.
- It renders only under `import.meta.env.DEV`. A published room has no server to record with.

## The middleware

A small plugin in `vite.config.mts` adds `GET /__record` to the dev server.

- It checks `room` and `showcase` against `^[a-z0-9-]+$` and `format` against `gif` and `mp4`, and answers 400 otherwise. These values reach a command line, so never pass them unchecked.
- It allows one recording at a time and answers 409 while one runs.
- It runs `node .lab/scripts/record.mjs <room> [<id>]` with `execFile`, never through a shell.
- On success it streams `recordings/<file>.<format>` with its `Content-Type`. On failure it answers 500 with the script's own error line, not the Node version trailer a crash ends on.

Every download films again, so the file always shows the current code.

## scripts/record.mjs

`node .lab/scripts/record.mjs <room> [<showcase>]` writes `recordings/<file>.mp4` and `.gif`. It needs the lab server running. The port is a constant in the script, copied from the profile.

1. Open `?room=<room>` in Chrome through stageshow's `playwright-core`, at a 1280 by 900 viewport and a device scale factor of 2. Wait for the network to go idle.
2. Hide what is not the subject: the dial panel, the annotation toolbar, the guides overlay and any launcher the lab draws. Look up each one's root element in the running page and hide those selectors.
3. Find the stage, `[data-showcase="<id>"] .ss-stage` or the first `.ss-stage`. Scroll it to the centre of the viewport.
4. Watch `data-mark` changes inside that stage only, so another stage's beats cannot cut this film. Record each beat's name and time.
5. Capture frames until the range below is known, then cut and encode. Give up after 120 seconds without a range, with an error that asks whether the stage is on screen and its script calls `a.mark()`.

- **The beats are the timeline.** A name coming round again means a loop. The film is then exactly one loop, so the GIF repeats without a seam. Wait for two loops of beats, start the cut 500ms before the beat that follows the longest pause, and end it one period later. A play-once scene is cut from 900ms before its first beat to 3.5 seconds after its last, once 6 seconds pass with no new beat. A scene with no marks cannot be filmed.
- **Frames are clipped screenshots, not a screencast.** Take `Page.captureScreenshot` over CDP as JPEG, with a clip in document coordinates (the stage's box plus the scroll offset) at scale 2, as fast as Chrome returns them. A screencast films at 1x whatever the device scale factor.
- **Join frames by timestamp.** Use ffmpeg's concat demuxer and hold each frame until the next one's time. The MP4 is H.264 at 30fps with even dimensions. The GIF is at the stage's own width and 20fps, with a generated palette.
- **Never zoom the page to film larger.** CSS `zoom` changes what a component measures. Anything positioned from bounding rects breaks under it.
- Write frames to a temporary folder and remove it on every exit path.

## Walkthroughs

A screen recording of a whole room, as opposed to one stage, is a one-off script in a scratch folder, not part of `.lab/`. Drive Chrome the same way, capture with the CDP screencast, and join the frames into a constant 60fps MP4 with ffmpeg. Keep the dial panel in frame, scroll with an eased animation frame loop, and wait on the stage's last `data-mark` before stopping. Save the file to `.lab/recordings/`.
