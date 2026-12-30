# publish-artifact

How to turn one room into something a person opens from a link. There are two parts. The static build works for any agent. Publishing it as a Claude artifact needs Claude's Artifact tool, and no other agent has it.

Do either only when asked. The bundle carries the project's compiled component code out of the repo, so sharing it is the developer's call each time.

A published room is a snapshot. It shows the components as built. Build again after a component changes.

## Files

```
.lab/
  vite.publish.config.mts   the dev config plus a one-room production build
  publish/<room>.tsx        entry: global styles, providers, the one room, the dial root
  publish/<room>.html       the artifact's page, Claude only
  dist/<room>/              build output, replaced on every build
```

- **The config** spreads `vite.config.mts` and reads the room from a `LAB_ROOM` environment variable. It throws without one. It builds `publish/<room>.tsx` into `dist/<room>/` as one `app.js` and one `app.css`: a single chunk, no CSS code split, fixed file names, `base: "./"` and `emptyOutDir`. One script keeps lazy chunks from needing their own paths. The single-chunk option is `codeSplitting: false` on Vite 8 and `inlineDynamicImports` before it.
- **`publicDir: false`.** The dev config serves the product's whole public folder, and a build would copy all of it into `dist/`. Copy in only the files the room draws.
- **The entry** imports the profile's global styles, renders `LAB_GLOBAL_STYLE` and the room inside the profile's providers, as `main.tsx` does, without the registry. It applies the default theme itself, the way the profile says, before it renders. The header toggle does that in the lab, and a published room has no header.
- **The dial root** stays, as `<DialRoot productionEnabled />`. DialKit hides its root in a production build without that prop, and the playground loses its panel. Give it `defaultOpen={false}` under 720px, so the panel does not open over the subject on a phone.
- **Left out:** the room header, Agentation, GuideFrame and the Download buttons. None of them has a server or an agent behind it once published.
- **Dev-only stand-ins** get replaced. If the dev config points an import at a test fixture or anything that pulls in more than the room needs, alias it to a minimal shim ahead of the base aliases, and record the alias in the profile.
- **Theme.** Build in the profile's default theme unless the developer names another.

## Build

1. Give the room a phone layout first. At 400px wide, rows stack, nothing scrolls the body sideways and nothing covers the subject.
2. Build with `LAB_ROOM=<room> NODE_ENV=production`, running `vite build --config .lab/vite.publish.config.mts` from the workspace root.
3. Write `dist/<room>/index.html` as a whole document: `<!doctype html>`, charset and viewport metas, the title, the profile's fonts, `app.css`, `#root` and the module script. Write it after every build, because `emptyOutDir` removes it.
4. Delete emitted assets the room does not draw. A room with a showcase pulls in the whole stageshow kit, brand images included.
5. Check where the bundle reaches before it leaves the machine. List the hostnames in `app.js` and `app.css`, each cut at the first `/`, `?` or `#`, never whole URLs: a path or a query string can carry a key. Count the URLs that carry a query string with the step 6 search, without printing them. Expect what the room draws, the W3C namespace URLs and `react.dev/errors` that React carries, and the font import a tool's stylesheet brings. Anything else is a dependency the room should not have pulled in. Stop and tell the developer.
6. Check for secrets without reading one. Count the matches for key-shaped strings in the two files with a count-only search such as `grep -c`: a private key header, a `Bearer` value, a long random token after `key`, `secret` or `token`. Never print, quote or copy a match, and never open the bundle to look for one. When a count is not zero, stop, name the file and the pattern, and let the developer look themselves.
7. Check it once. Serve `dist/<room>/` with any static file server on a free port, open it at 1280 and at 400, and confirm no console errors and no sideways scroll. Stop the server after.

## Share it without Claude

After the build, `dist/<room>/` is a static site. Zip it, or put it on any static host the developer chooses. Never upload it anywhere on your own.

## Publish as a Claude artifact

Claude only.

- `publish/<room>.html` has no `<html>`, `<head>` or `<body>`. The Artifact tool wraps it. It holds a two to four word `<title>`, the font links, `app.css`, a `body` rule with the page background and a 16px side gutter, `#root` and `<script type="module" src="app.js">`.
- Publish `publish/<room>.html` with `app.js` and `app.css` as its files. To update, publish again to the same artifact, and the link stays the same.
- An artifact loads scripts and fonts only from a short list of hosts. A font or asset the room fetches from elsewhere will not load. Inline it into the build or leave it out.
- Publish only the images the room draws.

To share a film beside the link, download it from the local lab first.
