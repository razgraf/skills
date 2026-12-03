![razgraf/skills](assets/skills-section.png)

# razgraf/skills

Agent skills for Claude Code, Cursor, Codex and any agent that supports the [Agent Skills](https://agentskills.io) format.

| Skill                      | What it does                                                                                        |
| :------------------------- | --------------------------------------------------------------------------------------------------- |
| [lab](skills/lab/SKILL.md) | Every variant and edge case of a component on one page, with live dials on the real thing. React. |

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

## lab

A design lab for your React components, built by your agent on request.

![A lab room: a dial drag on the real component, the Amounts matrix, then the one overflowing case on its own](assets/lab.gif)

Open a room yourself at [razgraf.com/lab/stream](https://www.razgraf.com/lab/stream). It is the room from the GIF, ported into the site as a route, with the dials, Agentation and the grid left on.

Every variant of a component on one page, the real component under live dials, and its edge cases side by side. Ask for a room and the agent builds it from your project's own source. No stories to write, nothing to maintain, nothing that ships.

### What you get

- **Matrix.** Every size, variant and state at rest, each labelled with its props. Disabled, loading, a label three times too long and the dark theme sit next to each other.
- **Playground.** Dials wired to the component's own CSS variables and props. Drag the radius from 8 to 12 and the real button changes. "Copy tokens" hands back the CSS.
- **Freeform rooms.** Old next to new, a half-built screen, a list of cases to retest. Describe the layout and you get it.
- **Tools and skills it builds on.** Refine values with Josh Puckett's [DialKit](https://github.com/joshpuckett/dialkit), leave notes on the page with Benji Taylor's [Agentation](https://agentation.com), measure against a grid with Dinil Thilakarathne's [GuideFrame](https://github.com/Dinil-Thilakarathne/guide-frame) and film a showcase with Benji Taylor's [stageshow](https://benji.org/stageshow). All four are optional.

### Try saying

```
/lab setup
```

```
/lab button
```

```
Show me every state of the date picker, including the ugly ones.
```

```
Put the old and the new pricing card side by side.
```

```
I'm designing a toast. Give me a room to explore it.
```

### How it works

`/lab setup` runs once per project. It reads the project, asks which tools to keep, lists what it will change and waits for your yes. Then it writes three things:

- a `lab-rooms` skill in the project's skills folder, with one spec per room and a profile of the project's wiring. Commit it.
- a `.lab/` folder with a standalone Vite app. It ignores itself with its own `.gitignore`, and the specs rebuild it.
- a `lab` script and a few devDependencies at the workspace root.

The lab runs its own Vite app and imports your components from source, so a room always shows the current code and the product's build never changes.

### Optional tools

All four are on by default, and setup asks which to skip.

| Tool | What it adds | Without it |
| :-- | :-- | :-- |
| [DialKit](https://github.com/joshpuckett/dialkit) | The playground's dial panel | No playground. The matrix stays. |
| [Agentation](https://agentation.com) | Click an element, write a note, hand the agent its selector | You describe changes in chat |
| [GuideFrame](https://github.com/Dinil-Thilakarathne/guide-frame) | A layout grid, rulers and guides over a room. Needs React 19. | Spacing is checked by measuring only |
| [stageshow](https://benji.org/stageshow) | A short scene of the component in use, saved as a GIF or MP4 | No showcase and no films |

Stageshow is a separate skill, and you install it yourself. The lab never installs a skill for you:

```bash
npx skills add benjitaylor/skills --skill stageshow
```

### Requirements

- React 18 or newer and Node 20.19 or newer.
- Films need Google Chrome and `ffmpeg`.
- Publishing a room as an artifact works in Claude only. Other agents get a static build of the room.

## Repository layout

```
skills/<name>/SKILL.md        one folder per skill (name must match the folder)
skills/<name>/                docs the skill loads on demand, beside SKILL.md or under references/
skills.sh.json                groups skills on skills.sh
.claude-plugin/marketplace.json  Claude Code plugin marketplace
assets/                       README banner, social preview image and the lab demo
```

## Adding a skill

1. Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter.
2. Add it to the table above, to `skills.sh.json` and to `.claude-plugin/marketplace.json`.
3. Test locally: `npx skills add ./ --list`, then `npx skills add ./ --skill <name>`.

## License

[MIT](LICENSE)
