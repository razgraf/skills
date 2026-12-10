# harness

The lab app every project gets, written as rules. Values that differ per project are in `lab-rooms/profile.md`. Where this file says "the profile", read the answer there. If the profile has no answer, find it out, write it into the profile and then use it.

Keep the app to these files. Each one is small, and none is committed.

```
.lab/
  .gitignore              one line, *, so the folder ignores itself
  index.html              <title>Lab</title>, an empty favicon, the profile's fonts, #root, /main.tsx
  vite.config.mts         root, server, cache, aliases, one React, plugins, styles, public dir
  main.tsx                global styles, tool roots, providers, the registry, the header, the root page
  lab.css                 a lab-owned stylesheet, only when the CSS pipeline needs one
  parts/lab.tsx           the chrome every room repeats
  parts/showcase-download.tsx   the Download buttons under a showcase (recorder.md)
  parts/machine.tsx       the state diagram, only when a room has a state machine (state-machine.md)
  parts/guides.tsx        the grid launcher and overlay, only with GuideFrame on (setup.md)
  rooms/<name>.tsx        one per room, default export
  rooms/<name>.*          the room's companions: .showcase.tsx, .showcase.css, .css, .data.ts
  rooms/<name>/           a folder for a room that needs more modules
  shims/                  stand-ins for framework imports
  kit/                    the stageshow kit, copied from the stageshow skill
  scripts/record.mjs      films a showcase (recorder.md)
  scripts/<room>.mjs      a script one room owns, described in its spec
  recordings/             the films
  publish/, dist/         a published room (publish-artifact.md)
```

`.gitignore` is written first and checked on every run. Without it the whole folder shows up in git as untracked. A project set up before this rule also has `.lab/` in its root `.gitignore`. Leave that line alone.

`index.html` carries `<link rel="icon" href="data:,">`. Without it Chrome logs a 404 for the favicon, and a room is not allowed console errors.

## vite.config.mts

- `root` is the `.lab` folder as an absolute path, taken from the config file's own location. A literal `".lab"` resolves against the working directory.
- `server` sets `host: "127.0.0.1"`, the profile's `port`, `strictPort: true` and `fs.allow` on the workspace root, so rooms can import source from anywhere in the repo.
- `cacheDir` is `node_modules/.vite-lab` at the workspace root. A host that is itself a Vite app otherwise shares `node_modules/.vite` with the lab, and each server's start throws away the other's pre-bundled dependencies.
- `optimizeDeps.entries` is `index.html` alone, relative to `root`. Vite otherwise scans every HTML file under its root, finds `publish/<room>.html`, fails to resolve its `app.js` and skips dependency pre-bundling for the whole lab.
- Use `@vitejs/plugin-react`. It compiles JSX with the automatic runtime whatever the nearest `tsconfig.json` says. Vite applies the tsconfig closest to each source file, and Next.js 15 and older, like many shared packages, set `jsx` to `preserve` there. Without the plugin that reaches the browser as raw JSX and the page is blank.
- The lab never reads the host's framework config (`next.config.*`, `vite.config.*`). It takes single facts from the profile instead.
- The publish config spreads this one (`publish-artifact.md`), so the default export must be spreadable. `defineConfig` with an object is fine. A function is not.

The profile must answer each of these before a room can render:

- **Sources.** How a room imports a component. A package import the host already resolves (`@acme/ui/button`) gets an alias to its source file, so the room runs the current code and not a stale build. A path alias from `tsconfig.json` (`@/components/...`) gets the same alias here. A relative import needs nothing.
- **Global styles.** Which stylesheets `main.tsx` imports, in which order: tokens, reset, the app's globals.
- **CSS pipeline.** Whether component CSS needs PostCSS, a Tailwind plugin, Sass or another compiler, and where its config is. See "CSS pipeline" below.
- **SVG.** Whether components import `.svg` files as React components, and which plugin does that.
- **Public dir.** The folder that serves the paths components hand to images (`/logos/x.svg`). `publicDir: false` when there is none.
- **Shims.** Framework imports that have no meaning outside the framework, each aliased to a file in `shims/`. See "Shims" below.
- **Env.** What components read from `process.env` or `import.meta.env` at import, and the `define` that stands in for it. Take the names from the source. The stand-in is a placeholder, never a real value, and the lab never opens an `.env` file.
- **Providers.** The context providers a component needs to render at all, mounted in `main.tsx` around every room. `StrictMode` is not a provider. Leave it out.

Each alias and shim fixes one failure someone hit. The profile says which, so nobody deletes it later.

### CSS pipeline

Vite looks for a PostCSS config from `.lab` upward. In a monorepo the config usually sits in an app package, and Vite never finds it. The symptom is raw `@theme` or `@apply` reaching the browser and every component rendering unstyled. Set `css.postcss` to the folder that holds the config.

A utility framework that scans source for class names must cover two places:

- **The component roots.** Check that the components come out styled. Tailwind v4 through PostCSS scans from the working directory, which is the workspace root when the `lab` script runs, so it usually finds them. Its Vite plugin scans from Vite's root, which is `.lab`.
- **`.lab/rooms`**, only when a room uses the project's utility classes for its subject's layout. Tailwind skips gitignored folders, and `.lab/` is one. Add `lab.css`, a lab-owned stylesheet that imports the app's global stylesheet by relative path and names `./rooms` as a source. `main.tsx` then imports `lab.css` in place of the app's stylesheet. `lab.css` cannot import the framework by its bare name when the workspace root does not resolve that package.

Never edit the host's CSS config for the lab.

### Shims

- A link component becomes a plain `<a>` that drops the framework-only props and cancels the click, so a room never navigates away.
- An image component becomes an `<img>` that drops the optimizer's props.
- Navigation hooks return fixed values.
- A font loader has no shim. `index.html` loads the family another way and sets the CSS variable the loader would have set, to the family name alone. A loader may also append a generated fallback face. Leave that out, and compare text only after the font has loaded.

## One React

Every import of `react`, `react/jsx-runtime`, `react/jsx-dev-runtime`, `react-dom` and `react-dom/client` must resolve to one copy, the one the components under test use.

It fails in two ways:

- **Two copies.** A lab tool installed at the workspace root resolves its own React while the components resolve theirs. Hooks throw "Invalid hook call", or a context provider is invisible to its consumers.
- **No copy.** React lives only inside package folders, as in a pnpm workspace whose root does not depend on it. Files under `.lab/` cannot see it. The dev server prints `Failed to resolve import "react"` and the browser console stays clean.

The fix depends on the install layout:

- React resolvable from the workspace root: `resolve.dedupe` with `react` and `react-dom` is enough.
- React only inside a package's `node_modules`: alias each of the five specifiers to that copy's files. Write each `find` as an exact-match regex (`/^react$/`, `/^react\/jsx-runtime$/`). A string key `react` also rewrites `react/jsx-runtime` and stops the server. Take `react-dom` from the app package when the component package has none.

The same rule holds for any library that keeps module state and is imported both by the components and by lab files: an icon set, an animation library, a headless UI kit. Alias it to the components' copy. The profile records which copy and which method.

## main.tsx

In order:

1. Import the profile's global styles, then each tool's stylesheet.
2. Render one `<style>` with `LAB_GLOBAL_STYLE` from `parts/lab.tsx`.
3. Wrap everything in the profile's providers.
4. Render the room or the root page, then the tool roots (`setup.md`, "The tools").

`main.tsx` has no exports, so every edit to it re-runs the whole module. Keep the React root across hot updates: reuse the one stored on `import.meta.hot.data` and store it back after creating it. Without this, adding a room with the server running logs a `createRoot()` error on a container that already has a root.

### Registry

One `ROOMS` map, keyed by room name. Each entry carries `emoji`, `description` and a `lazy(() => import("./rooms/<name>"))` component. The three strings repeat the spec's frontmatter. Keep the entries in the order of the room index.

The room comes from the `room` query parameter and renders inside `<Suspense fallback={null}>`. Two more parameters carry what the developer was looking at: `theme` ("Themes") and `state`, the current state of a room with a state machine (`state-machine.md`). A missing or unknown `room` renders the root page. A new room gets its entry here and nowhere else.

### Root page

A page titled "Lab" with one link per room: the emoji, the name and the description, each linking to `?room=<name>`. An unknown `room` adds one line above the list saying which name was not found. The root page has no header and no toggle. It takes its theme from the URL.

### Room header

`main.tsx` draws the header above every room. A room never draws its own.

- It is inline at the top of the page, in normal flow, with the same `max-width` as `.lab-page`. Not sticky and not fixed, so it scrolls away with the content and never covers the subject.
- A 1px `--lab-border` line closes it, as a `border-bottom`, with 16px above the line and 32px below, so the header reads as chrome and not as the room's first section.
- Left: the back link to the root page, an arrow-left line icon and the word "Lab", 6px apart. Then a divider, 1px wide and 16px tall in `--lab-border`, with 12px on each side. Then the emoji and the room name in semibold, 8px apart. Text is 14px.
- Every label and icon in the header is black in a light theme and white in a dark one: `#000000` or `#ffffff`, whatever the profile maps `--lab-text` to. Nothing in it is muted or tinted. Only the two lines, the border and the divider, use `--lab-border`.
- Right: the theme toggle, only when the profile lists more than one theme. It is a 28px square icon button with a 1px `--lab-border` border and an 8px radius, a sun in a light theme and a moon in a dark one. Its `aria-label` names the active theme ("Theme: light. Switch theme"). With more than two themes, print the theme's name beside the icon.
- The icons are inline SVGs, 16px, stroked in `currentColor` at 1.75. The header adds no icon dependency and never uses a text arrow.
- Hover is quiet, only under `@media (hover: hover)`, and never changes a text or icon color. The arrow slides 2px left over 150ms, and the toggle's background goes to `--lab-surface`. Both have a 2px `--lab-accent` focus ring, offset 2px.
- A published room has no header (`publish-artifact.md`).

### The dial panel's room

DialKit's panel is fixed at the top right, 16px from each edge and 280px wide, and as tall as the window lets it be. Left alone it covers the theme toggle, the right end of a playground stage and the round buttons in the bottom right corner. Find the panel's selectors in the running page, then:

- **Width.** On a window 1100px or wider, while a room's panel is open, give `body` a right padding of 312px (16 + 280 + 16).
- **Height.** Cap the panel so it ends 16px above the topmost round button. With Agentation and the grid launcher both on, that is `max-height: calc(100vh - 148px)`. DialKit sets the height inline, so the rule needs `!important`. The panel scrolls inside.
- **Narrow windows.** Under 1100px, mount `DialRoot` with `defaultOpen={false}`, so the subject is on screen first. The collapsed panel is a 42px bubble in the same corner. Give the header 42px of right padding while a panel exists, or the bubble covers the toggle.

## Chrome

Everything the lab draws around a subject uses these variables and no other color or font. They live in `LAB_GLOBAL_STYLE`.

| Variable | Default, light | Default, dark |
|---|---|---|
| `--lab-bg` | `#ffffff` | `#0b0b0c` |
| `--lab-surface` | `#f5f5f5` | `#161618` |
| `--lab-border` | `#e5e5e5` | `#2a2a2e` |
| `--lab-text` | `#000000` | `#ffffff` |
| `--lab-muted` | `#737373` | `#a1a1a1` |
| `--lab-accent` | `#2563eb` | `#60a5fa` |
| `--lab-danger` | `#dc2626` | `#f87171` |
| `--lab-font` | `ui-sans-serif, system-ui, sans-serif` | same |
| `--lab-mono` | `ui-monospace, SFMono-Regular, monospace` | same |
| `--lab-radius` | `12px` | same |

The profile may map any of them to a project token (`--lab-bg: var(--color-page, #ffffff)`), so the lab sits on the product's own ground. Keep the default as the fallback: the light value on `:root`, the dark value on the dark selector. Some build tools drop a theme variable nothing else uses, and the mapping would then resolve to nothing. A mapped variable follows the project's themes for free. An unmapped one takes the light or the dark column, by how the profile marks the active theme.

Chrome text is written as it should read. Never set `text-transform: uppercase` or `letter-spacing` on a label, a section title or anything else the lab draws, unless the developer asks for it. Section titles are sentence case, 13px semibold in `--lab-muted`.

Chrome is what the lab draws: labels, section titles, stages, the header. What a room renders as its subject is not chrome. A room that reproduces a product layout may use the product's own layout classes for it.

## Themes

The profile lists the project's themes, marks each as light or dark, and says how one is applied (a class or attribute on `<html>`, a provider prop, a media query) and which is the default.

- One theme: no toggle. Rooms render in it.
- More than one: the header toggle cycles them. It applies the theme the way the profile says and keeps it in the `theme` query parameter with `history.replaceState`, so a link reproduces what the developer saw.
- The back link and the root page's links keep the current `theme`. An unknown value falls back to the default.
- A theme that only follows `prefers-color-scheme` cannot be toggled from the page. Say so in the profile and leave the toggle out.

## parts/lab.tsx

The pieces every room repeats, so rooms hold only their subject.

- `LAB_GLOBAL_STYLE`, the lab's global CSS as a string. `main.tsx` and every publish entry render it.
  - `*, *::before, *::after { box-sizing: border-box }`, unless the profile's global styles already set it.
  - `body` with `margin: 0`, `padding: 24px`, `background: var(--lab-bg)`, `color: var(--lab-text)` and `font-family: var(--lab-font)`. Add the app's font-smoothing rules when it has them, or text renders heavier than in the product.
  - The `--lab-*` variables on `:root`, and their dark values on the selector the profile's dark themes use.
- `LAB_STYLE`, a CSS string a room renders as `<style>{LAB_STYLE + STYLE}</style>`, its own `STYLE` after. It holds `.lab-page` (a column with 40px between sections, at most 980px wide), `.lab-section` (and its `h2`), `.lab-row` (a label column beside its items), `.lab-label`, `.lab-items`, `.lab-cell`, `.lab-grid` (auto-fill columns), `.lab-stages` (stages side by side) and `.lab-stage` (a padded, centred box with `--lab-radius`, its background set by `data-ground`).
- `Section` is a titled `<section>`. `Row` is a label beside its items. `Cell` is a label above one item.
- `useLabTheme()` returns the active theme's name, read the way the profile applies it. A room passes it to anything that takes its theme as a prop, such as a stageshow stage.
- `measure(token)` returns a length custom property's px value by setting it as the width of a hidden probe. A computed custom property keeps its `calc()` and `var()` unresolved, so `getPropertyValue` cannot be parsed.
- `pick(value, options)` narrows a dial's string to a member of a union, falling back to the first.
- `copyTokens(tokens)` writes the changed custom properties as one block on the profile's selector, `:root` by default, to the console and the clipboard.

Grounds are the backgrounds a subject has to hold up on. `page` is always there. The profile may add more (a card surface, an inverse, a brand color), each with its background value.

## Running it

Setup adds a `lab` script to the workspace root's `package.json`, `vite --config .lab/vite.config.mts`. Run it with the project's package manager, from the workspace root, in the background. Then open the room.

- **A blank page means an error.** Read the browser console and the dev server's output before changing anything. Resolve and transform errors appear only in the server's output.
- Hooks throwing on the first render usually means two Reacts. See "One React".
- A component that renders but looks unstyled means a missing global stylesheet or a CSS pipeline the lab does not run.
- Reload before reading the console after an edit to `main.tsx`.
- `strictPort` makes the server refuse a taken port. If another process holds it, pick a free one and update the profile.
- To stop the server, kill the process listening on the profile's port.

When a fix for any of these is about the project and not about one room, write it into the profile in the same change.
