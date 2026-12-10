![razgraf/skills](assets/skills-section.png)

# razgraf/skills

Agent skills for Claude Code, Cursor, Codex and any agent that supports the [Agent Skills](https://agentskills.io) format.

| Skill                                                          | What it does                                                                                                                                                                             |
| :------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [lab](skills/lab/SKILL.md)&nbsp;⚛️                                   | Every variant and edge case of a component on one page, with live dials on the real thing. React. [Read&nbsp;more&nbsp;↓](#lab)                                                          |
| [write&#8209;pr&#8209;description](skills/write-pr-description/SKILL.md)&nbsp;📝 | A pull request title and description drafted from your local diff and written for the reviewer. [Read&nbsp;more&nbsp;↓](#write-pr-description) |
| [deal&#8209;check&#8209;ro](skills/deal-check-ro/SKILL.md)&nbsp;🛍️ | Paste a product link from a Romanian store (eMAG, Altex, PC Garage…) and get historical lows, a price history chart and current prices per store. [Read&nbsp;more&nbsp;↓](#deal-check-ro) |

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

<a id="lab"></a>

## 1. lab ⚛️

A design lab for your React components, built by your agent on request.

![A lab room: a dial drag on the real component, the Amounts matrix, then the one overflowing case on its own](assets/lab.gif)

Open a room yourself at [razgraf.com/lab/stream](https://www.razgraf.com/lab/stream). It is the room from the GIF, ported into the site as a route, with the dials, Agentation and the grid left on.

Every variant of a component on one page, the real component under live dials, and its edge cases side by side. Ask for a room and the agent builds it from your project's own source. No stories to write, nothing to maintain, nothing that ships.

### What you get

#### Playground

The real component next to its dials, with a diagram of its states underneath. The dials are wired to the component's own CSS variables and props, and "Copy tokens" hands back the CSS. Click a state or an event in the diagram and the component moves there, so you can watch the transition between two states and not only each one at rest.

<img src="assets/lab-playground.webp" alt="The playground: two stream cards, the state diagram with streaming-debt current, and the dial panel" width="560" />

#### Matrix

Every size, variant and state at rest, each labelled with its props. They sit side by side, so a difference between two states shows without clicking through them.

<img src="assets/lab-matrix.webp" alt="The matrix: six Flow statuses in a grid, each labelled with its status prop" width="440" />

#### Edge cases

The values a design file never draws: zero, the largest number that fits, a number far too long. The amount in the top right overflows its card, and the room is where that got caught.

<img src="assets/lab-edge-cases.webp" alt="Edge cases: amounts from zero to ten digits, where the longest overflows its card" width="440" />

#### Showcase

A short stageshow scene of the component in use, inside a believable product screen with a drawn cursor. Download it as a GIF or an MP4 and drop it in a pull request.

<img src="assets/lab-showcase.webp" alt="The showcase: a stream page where a cursor presses Resume, with Download GIF and Download MP4 under it" width="560" />

#### Tools

Josh Puckett's [DialKit](https://github.com/joshpuckett/dialkit) is the dial panel. With Benji Taylor's [Agentation](https://agentation.com) you click an element and write a note, and the agent gets the component it belongs to. Dinil Thilakarathne's [GuideFrame](https://github.com/Dinil-Thilakarathne/guide-frame) lays rulers and a grid over the room. Benji Taylor's [stageshow](https://benji.org/stageshow) plays the showcase. All four are optional.

<img src="assets/lab-tools.webp" alt="The tools: rulers along the edges, an Agentation note on the Flow card, and the dial panel" width="560" />

#### Freeform rooms

Old next to new, a half-built screen, a list of cases to retest. Describe the layout and you get it.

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
Walk me through the upload card's states: start, in progress, done, failed.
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

| Tool                                                             | What it adds                                                  | Without it                           |
| :--------------------------------------------------------------- | :------------------------------------------------------------ | :----------------------------------- |
| [DialKit](https://github.com/joshpuckett/dialkit)                | The playground's dial panel                                   | No playground. The matrix stays.     |
| [Agentation](https://agentation.com)                             | Click an element, write a note, hand the agent its selector   | You describe changes in chat         |
| [GuideFrame](https://github.com/Dinil-Thilakarathne/guide-frame) | A layout grid, rulers and guides over a room. Needs React 19. | Spacing is checked by measuring only |
| [stageshow](https://benji.org/stageshow)                         | A short scene of the component in use, saved as a GIF or MP4  | No showcase and no films             |

Stageshow is a separate skill, and you install it yourself. The lab never installs a skill for you:

```bash
npx skills add benjitaylor/skills --skill stageshow
```

### Requirements

- React 18 or newer and Node 20.19 or newer.
- Films need Google Chrome and `ffmpeg`.
- Publishing a room as an artifact works in Claude only. Other agents get a static build of the room.

### Credits

Apart from the people who crafted the tools bundled with this skill, thanks to [Owl-Listener](https://github.com/Owl-Listener/designer-skills/blob/main/interaction-design/skills/state-machine/SKILL.md) for the state machine wording.

<a id="write-pr-description"></a>

## 2. write-pr-description 📝

A pull request title and description, drafted from your local diff and written for the reviewer.

<img src="skills/write-pr-description/assets/example.webp" alt="An example pull request on GitHub with a banner of three card states, the goal, decisions, a folder tree, technical details and testing steps" width="560" />

The body opens with why the change exists and gets more detailed as it goes, so a reviewer can stop at any heading and still have a correct picture. The agent never invents the motivation. What the commits and your own words don't say, it asks about.

### What you get

- **Title.** Conventional Commits, sentence case.
- **Overview.** "In order to X, this PR does Y", then the shape of the change.
- **Decisions.** What was chosen, what was ruled out and anything the reviewer should weigh in on.
- **Visual.** A folder tree or a mermaid diagram, only when the PR adds modules or moves boundaries.
- **Technical details.** Mechanisms, constraints and gotchas the code doesn't make plain.
- **Testing.** Numbered steps to check the change by hand.

A bug fix gets a Before and After shape. The draft opens as an HTML page with a copy button for the title and one for the markdown body.

### Try saying

```
/write-pr-description
```

```
Write the PR description for this branch, with screenshots.
```

```
Draft the PR against develop and sweep the new comments first.
```

### How it works

- Local git only. It never runs `gh` and never touches the pull request, so you paste the result yourself.
- On a stacked branch it diffs against the closest ancestor branch, so each PR describes its own layer.
- Ask for screenshots or a demo and it runs the app, captures images, videos or GIFs to a local folder and leaves a placeholder in the body where each file goes. You drag them in on GitHub.
- The comment sweep is optional. It reads the comments the diff adds and flags the ones that only restate the code.

### Requirements

- git.
- Screenshots and demos need a browser tool ([agent-browser](https://agent-browser.dev) works best), and `ffmpeg` for videos and GIFs.

<a id="deal-check-ro"></a>

## 3. deal-check-ro 🛍️

Paste a product link from a Romanian store (eMAG, Altex, PC Garage…) and get historical lows, a price history chart and current prices per store.

> [!IMPORTANT]
> This skill is for **personal, non-commercial use only** and will not be unable to provide reliable results every time due to known rate limiting / ToS of online retailers.

### Try saying

```
E bun prețul? https://altex.ro/.. — sortează după magazine populare
```

### Personal use and fair use

The skill is built to be a polite client: it follows robots.txt, never gets around challenge pages or captchas, keeps requests to the pages one product needs, and doesn't fetch amazon.de (whose robots.txt opts out of AI agents).

## License

[MIT](LICENSE)
