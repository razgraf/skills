![razgraf/skills](assets/skills-section.png)

# razgraf/skills

Agent skills for Claude Code, Cursor, Codex and any agent that supports the [Agent Skills](https://agentskills.io) format.

| Skill                                                      | What it does                                                                                                                                      |
| :--------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [deal&#8209;check&#8209;ro](skills/deal-check-ro/SKILL.md) | Paste a product link from a Romanian store (eMAG, Altex, PC Garage…) and get historical lows, a price history chart and current prices per store. |
| [lab](skills/lab/SKILL.md)                                 | A throwaway lab app for a React project, one room per component: every variant, live dials on the real component, notes for the agent and a short film.  |

## Install

```bash
npx skills add razgraf/skills --skill deal-check-ro
npx skills add razgraf/skills --skill lab
```

Options: `-g` installs for your user instead of the current project, `-a claude-code` targets one agent, `--list` shows the skills without installing.

Claude Code plugin marketplace:

```
/plugin marketplace add razgraf/skills
/plugin install deal-check-ro@razgraf-skills
/plugin install lab@razgraf-skills
```

### deal-check-ro: optional browser support

Price history charts need a real browser. deal-check-ro uses [agent-browser](https://github.com/vercel-labs/agent-browser) when it's installed:

```bash
npm i -g agent-browser
npx skills add vercel-labs/agent-browser
```

If Chrome, Chromium, Brave or Edge is installed, the skill launches it with an empty, throwaway profile, so your cookies and logins are never touched. Otherwise run `agent-browser install` once to download Chromium.

Without a browser the skill still reports current offers and 30/90-day changes from istoric-preturi.info, pricy.ro, eMAG and CEL. compari.ro, Altex, PC Garage and Flanco block automated access, headless browsers included, so the skill skips them and takes their prices from istoric-preturi. Name one as an extra site to have it tried anyway.

### lab: what it adds to a project

`/lab setup` runs once per project. It reads the project, asks which tools to keep and writes three things:

- a `lab-rooms` skill in the project's skills folder, with one spec per room and a profile of the project's wiring. Commit it.
- a `.lab/` folder with a standalone Vite app. It is gitignored, and the specs rebuild it.
- a `lab` script and a few devDependencies at the workspace root.

The lab works with any React 18+ host (Next.js, Remix, Vite, a monorepo), because it runs its own Vite app and imports the project's components from source. Four tools are optional and on by default: [DialKit](https://github.com/joshpuckett/dialkit) for live dials, [Agentation](https://agentation.com) for in-page notes, [GuideFrame](https://github.com/Dinil-Thilakarathne/guide-frame) for a grid and rulers (React 19) and the [stageshow](https://benji.org/stageshow) skill for showcase scenes and films. Stageshow is a separate skill:

```bash
npx skills add benjitaylor/skills --skill stageshow
```

Films also need Google Chrome and `ffmpeg`. Publishing a room as an artifact works in Claude only. Other agents get a static build of the room.

## Usage

### deal-check-ro

```
Is this a good price? https://www.emag.ro/telefon-mobil-apple-iphone-17-256gb-5g-black-mg6j4zd-a/pd/DGX9FV3BM/
```

```
E bun prețul? https://altex.ro/telefon-apple-iphone-17-5g-256gb-black/cpd/MG6J4ZDA/ — sortează după magazine populare
```

```
Is this a good price? https://www.emag.ro/.../pd/DGX9FV3BM/ Also check vexio.ro and compari.ro
```

### lab

```
/lab setup
```

```
/lab button
```

```
I want a room that shows the old and the new empty state side by side. No dials.
```

## Personal use and fair use

deal-check-ro is for **personal, non-commercial use only**. It reads public pages from third-party sites (istoric-preturi.info, pricy.ro, retailers and any site you ask it to check). You are responsible for respecting each site's terms of service and its policies on automated and AI access. Sites can restrict, change or stop providing this data at any time. Prices are indicative; check the store before buying. This project isn't affiliated with any of these sites.

The skill is built to be a polite client: it follows robots.txt, never gets around challenge pages or captchas, keeps requests to the pages one product needs, and doesn't fetch amazon.de (whose robots.txt opts out of AI agents).

## Repository layout

```
skills/<name>/SKILL.md        one folder per skill (name must match the folder)
skills/<name>/                docs the skill loads on demand, beside SKILL.md or under references/
skills.sh.json                groups skills on skills.sh
.claude-plugin/marketplace.json  Claude Code plugin marketplace
assets/                       README banner and social preview image
```

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter.
2. Add it to the table above, to `skills.sh.json` and to `.claude-plugin/marketplace.json`.
3. Test locally: `npx skills add ./ --list`, then `npx skills add ./ --skill <name>`.

## License

[MIT](LICENSE)
