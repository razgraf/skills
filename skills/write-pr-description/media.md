# Media mode

Screenshots and short demo videos for visual PRs. Run only when asked: "with screenshots", "with images", "with a demo", "with media". Never on your own.

The skill still never touches GitHub. It captures files locally, and the author drags them into the PR.

## 1. Decide what to capture

From the diff, list the visual changes worth showing: a new component, a redesigned screen, a changed flow. One or two placements for most PRs, at most five, where a table or a banner counts as one. If nothing in the diff is visual, say so and skip media mode.

For each change, pick the one source that shows it best:

| Source | Use when |
|---|---|
| **Lab room** | The project has a lab (see the `lab` skill's "Finding lab-rooms") and a room already covers the component. Best for a component with many variants or states: the matrix shows them in one image. |
| **Component in the app** | A new or restyled component inside a busy page. Capture the element, not the whole page. |
| **Page** | A redesigned screen or layout change, where the surroundings are the point. |

If a lab exists but no room covers the component, stop and ask whether to build one with `/lab <room>`. Never build a room without a yes. Without a lab, use the page or component.

Then pick the format:

- **Screenshot** for anything static: a layout, a component, a state.
- **Video** for anything that moves or takes steps: an animation, a transition, a flow of two or more actions. Follow the first Testing scenario that shows the change, if there is one.
- **GIF** for short motion that belongs in a table cell (the hover of each variant, a looping spinner), since a video can't sit in a table.

**Many states.** When a change has more than about four states, capture the three that best represent it and point to the rest instead of capturing them all: name the lab room and its run command, and offer to publish the room as an artifact by the `lab` skill's `publish-artifact.md`. Publish only on a yes, since it creates a shareable URL. Link it in the body once it exists.

**Visual decisions.** When a decision was between visual options (two treatments, an old and a new style), capture the rejected one too, from the lab or the commit history, for a side-by-side under Decisions. Only when the commits or the author say what was rejected.

## 2. Run the app

1. Reuse a running dev server when the process was started from this workspace. Otherwise start the project's dev command in the background (the `run` skill, or the lab's own command from `lab-rooms/profile.md`) and stop it when done.
2. If a capture needs something you can't get from the diff or the repo (a feature flag, a role, seed data), ask. If it needs a login, never ask for or type a credential. Open the browser headed and let the author sign in themselves, then continue in that session. If they'd rather not, skip that capture and keep its placeholder.
3. Use the `agent-browser` skill. Fall back to the session's browser tool only if agent-browser isn't installed.

## 3. Capture

- **Same size within a set.** Everything that will share a table uses the same viewport, theme and crop box, so cells line up and shrink evenly. Pick the box that fits the largest state, and pad the others to it rather than cropping each one tight.
- **Viewport.** 1440×900 for desktop. Add a 390-wide capture only when the change is responsive.
- **Theme.** The project's default. Add the other theme only when the diff touches theme tokens or dark styles.
- **Clean frame.** Wait for fonts, images and data to load. Close cookie banners and dev overlays. No hover or focus rings unless they are the change.
- **Zoom in on components.** When the PR is about one component, isolate it rather than showing the page. Read its box with `agent-browser get box @ref`. For a screenshot, crop to the box plus 24px of padding, taken at a device scale of 2 when the tool allows it, so small details stay sharp. The box is in CSS pixels, so multiply it by the device scale before cropping. For a video, record the page and crop it with `ffmpeg -vf "crop=w:h:x:y,scale=-2:720"` using the box grown by the same padding. Leave enough room around the component for anything it opens (a menu, a tooltip, a sheet). A lab room is already isolated, so crop it only to drop the lab chrome.
- **Touch cursor.** Recordings show no pointer. When a demo has clicks or taps, inject a cursor before recording with `agent-browser eval --stdin`: a fixed, `pointer-events: none` circle about 28px wide, translucent dark with a white ring, on the top z-index. Before each action, move it to the target's box center with a 300ms ease-out, then scale it down briefly on press. Remove it after recording. Never leave it in a screenshot.
- **Videos.** Record with `agent-browser record start <file>.webm`. Under 15 seconds, one flow per video, a short pause before and after each action so the viewer can follow. If `ffmpeg` is available, convert to MP4 (`-c:v libx264 -pix_fmt yuv420p -movflags +faststart`). Keep each file under 10 MB, the GitHub upload limit on free plans.
- **GIFs.** Record as a video, then convert with a generated palette: `ffmpeg -i in.webm -vf "fps=15,scale=480:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" -loop 0 out.gif`. Under 5 seconds and about 3 MB, looping cleanly.
- **Banner.** For a PR about several variants, build one wide image of all of them: the lab matrix cropped to the components, or the captures joined in a row with `magick a.png b.png c.png -background <page bg> -splice 32x0 +append -chop 32x0 banner.png`. Keep it wide and short, about 4:1. At most one, and never for a single-screen change.
- **Check every file.** Open each screenshot and look at it before using it. Retake anything blank, half-loaded, cut off or showing an error.

Save everything to `<scratchpad>/pr-media/`, named by what it shows in sentence case: `GMP.png`, `Fee tooltip.png`, `Upgrade flow.mp4`. GitHub turns the file name into the image's alt text on upload, so the name is what screen readers and broken images show. No dates, numbers or "screenshot". Names must be unique.

## 4. Put it in the body

Each file goes where it proves something, not in one gallery. A placeholder stands in for each file until the author uploads it:

```md
<!-- drop Fee tooltip.png here, width 320 -->
```

HTML comments keep the body clean on GitHub if a file never gets dropped in. In `{{BODY_HTML}}`, render each placeholder as the file's absolute path in `<code>`.

**Placement.**

- **Banner.** The very first line of the body, above the intro, with no caption. The intro then reads as the caption.
- **Next to its claim.** An image or video follows the paragraph or bullet it shows, with one line of caption only when that text doesn't already say what to look at. A list of changes that each have media becomes short paragraphs, one per change, each followed by its file.
- **`### Preview`.** Only for a set that no single sentence owns, such as the states of one screen. Right after the intro.
- **Decisions.** A visual decision gets a two-column table, chosen first, under its bullet:

  ```md
  | Thermal print (chosen) | Dithered |
  | --- | --- |
  | <!-- drop Identicon thermal.png here --> | <!-- drop Identicon dithered.png here --> |
  ```

**Size.** GitHub inserts each upload as `<img width height>` at its full size. Say the width to set in the placeholder:

| Shows | Width |
| --- | --- |
| A page, a flow video, the banner | none, full width |
| A cell in a table | none, the table sizes it |
| A small detail: a tooltip, an underline, a badge, an icon | 240 to 400 |

**Tables for sets.** When several captures show the same kind of thing (variants, sizes, states, themes, breakpoints), put them in one table instead of stacking them. One column per variant with a header row naming it. A second axis for rows only when there is one, such as light and dark. At most three columns for pages and five for cropped components, since GitHub shrinks images to fit:

```md
| Default | Loading | Error |
| --- | --- | --- |
| <!-- drop Button default.png here --> | <!-- drop Button loading.png here --> | <!-- drop Button error.png here --> |
```

Keep videos out of tables. GitHub only plays an uploaded video when it sits on its own line. Use a GIF for motion in a cell.

**Secondary sets.** Mobile, the other theme or extra states go collapsed, so the body stays short:

```md
<details>
<summary>Mobile</summary>

| Default | Error |
| --- | --- |
| <!-- drop Button default mobile.png here --> | <!-- drop Button error mobile.png here --> |

</details>
```

Keep the blank lines inside `<details>`, or GitHub won't render the table.

**Many states.** After the representative three, one line: "Every state: [<room> lab](<artifact url>), or run `<command>`." Drop the link when nothing was published.

## 5. Hand over

After the render, show each screenshot inline in chat with markdown image syntax and its absolute path, and list each video's absolute path. Tell the author to drag each file onto its placeholder in the GitHub editor. Close any browser session and dev server you started.
