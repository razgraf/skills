![razgraf/skills](assets/skills-section.png)

# razgraf/skills

Agent skills for Claude Code, Cursor, Codex and any agent that supports the [Agent Skills](https://agentskills.io) format.

| Skill                      | What it does                                                                                                                                              |
| :------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [lab](skills/lab/SKILL.md) | A throwaway lab app for a React project, one room per component: every variant, live dials on the real component, notes for the agent and a short film. |

## Install

```bash
npx skills add razgraf/skills --skill lab
```

Options: `-g` installs for your user instead of the current project, `-a claude-code` targets one agent, `--list` shows the skills without installing.

Claude Code plugin marketplace:

```
/plugin marketplace add razgraf/skills
/plugin install lab@razgraf-skills
```

### What lab adds to a project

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

```
/lab setup
```

```
/lab button
```

```
I want a room that shows the old and the new empty state side by side. No dials.
```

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
