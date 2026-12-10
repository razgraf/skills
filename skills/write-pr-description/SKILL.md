---
name: write-pr-description
description: Draft a pull request title and description for the current branch or a given PR, rendered in chat as an HTML page with copy buttons. Local git only, never runs gh. Use when asked to write, draft, or update a PR title, PR description, or PR body, optionally with screenshots or demo videos of visual changes, and optionally to run a pre-flight comment sweep over the diff.
license: MIT
compatibility: Needs git. Screenshots and demos also need a browser tool (agent-browser works best), and ffmpeg for videos and GIFs. The lab and unslop skills are optional.
metadata:
  author: razgraf
  version: "1.0.0"
---

# Write PR description

Drafts a PR title and body from the local diff and intent, then renders them in chat for copying. Output only: it never runs `gh` or touches the PR on GitHub.

An example body as it reads on GitHub: a banner, the goal, decisions, a folder tree, technical details and testing.

![An example pull request on GitHub with a banner of three card states, the goal, decisions, a folder tree, technical details and testing steps](https://raw.githubusercontent.com/razgraf/skills/main/skills/write-pr-description/assets/example.webp)

## Write for the reviewer (read this first)

This is the governing rule; everything below serves it. Write for a reviewer who knows the codebase architecture but has **not** read the diff. Their time is the scarce resource. Give them the framing they can't get from the code, then get out of the way.

**Default to short.** Match length to the change: a one-line fix needs a sentence, a new system needs the fuller treatment. Long and structured is not more valuable; it buries the framing under scaffolding.

**Order it coarse to granular.** Inverted pyramid, most important first. A reader can stop at any point and leave with a correct, coherent picture:

- **Goal and motivation.** Why this change, why now, what was wrong or missing before. Always first. Only a media banner may sit above it (see [media.md](media.md)).
- **The higher-level change.** The shape of the solution: behavior and structure, not a restatement of the diff.
- **Decisions.** The approach picked, what was ruled out and why, anything unsure.
- **Technical details.** How it works, constraints, gotchas, snippets. In its own section (see [Body](#body)).
- **Testing.** Optional. How the reviewer checks it by hand. Always last (see [Testing](#testing)).

**Do not:**

- Restate the diff. No file-by-file walkthrough, no narrating what a function does.
- Add tables or lists that mirror the code: signature tables, changed-file inventories, glossaries of self-explanatory names.
- Pad with ceremony. Structure that exists to look thorough is noise.

**Never invent the *why*.** Motivation and trade-offs come only from the commits, or from what the author tells or pastes in (an existing PR body, an issue). If they don't say it, leave it out of the draft and ask (see [Gaps](#gaps)). A confident, fabricated rationale is worse than none.

## Workflow

1. **Find the base.** Use the branch the user names. Otherwise, for stacked branches, pick the closest other local branch whose tip is an ancestor of `HEAD` (`git branch --merged HEAD`, then the one with the fewest commits in `git rev-list --count <branch>..HEAD`). Fall back to the repo's default branch (`git symbolic-ref refs/remotes/origin/HEAD`). If more than one candidate fits, ask. Diff against that base so a stacked PR only shows its own layer: `git diff <base>...HEAD`, `git log <base>..HEAD`.
2. **Collect intent.** Read the commit messages, plus anything the user pasted (an existing PR body, an issue). These are the only sources for the *why*.
3. **Draft** the title and body following the rules below.
4. **Capture media**, only when asked for screenshots, images, demos or media. Follow [media.md](media.md).
5. **Render** with the template (see [Output](#output)).
6. **List gaps** in chat after the render, if any.

Never run `gh`, not even read-only commands like `gh pr view`. Use local `git` only. Media mode runs the app and a browser locally, but still never uploads anything. If something is only on GitHub (an existing PR body, a linked issue), ask the user to paste it.

## Title

Conventional Commits, sentence case, no trailing period:

```
<type>(<scope>): <description>
```

Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`. Scope is optional: a noun for the affected area, following the target repo's existing PR titles.

## Body

The body has two parts:

1. **Overview.** What was done and why, the decisions, and the visual (mermaid or folder tree) last. A reviewer who stops here has the full picture.
2. **`### Technical details`.** How it was done: mechanisms, constraints, gotchas, snippets. Only when there is real technical information to explain. Omit the heading otherwise.
3. **`### Testing`.** Optional. How the reviewer verifies the change by hand. See [Testing](#testing).

Keep the split strict. A decision bullet says what was chosen and why in a sentence; the mechanism behind it ("CI typechecks without Next's generated files, so ...") moves to Technical details.

### Default shape

````md
In order to X, this PR does Y.

<optional: the higher-level change, in a sentence or two>

<only in media mode: placement per media.md>

### Decisions

- **<what was chosen>.** <why, and what was ruled out>
- **<anything unsure>.** <what the reviewer should weigh in on>

<optional: visual, see Visual>

### Technical details

- <how something works, a constraint, a gotcha>

```ts
<optional: minimal snippet>
```

### Testing

<optional, see Testing>
````

**Intro.** "In order to X, this PR does Y."

- X is the **real driving case**: the concrete thing someone was trying to do, not a renaming of Y. "In order to carry undo history across editor rebuilds, this adds an API to carry undo history across editor rebuilds" is circular. Push X up a level to the actual goal.
- Name the real case, not a hypothetical. Inventing example scenarios to illustrate the why means reverse-engineering a justification from the code.
- A technical constraint ("config is fixed at construction time") explains a mechanism, not why anyone cares. Keep going until a reader can picture what stopped working or became possible.
- Be specific. No "improve user experience".
- If Y is a list of things, end the sentence with a colon and put each item on its own bullet (see [Rules](#rules)).

**Decisions.** A first-class section, not an afterthought. Each bullet leads with the decision in bold, then the reason or the alternative ruled out, in one or two sentences. Include open questions you want the reviewer to weigh. A decision you don't surface is one the reviewer can't catch. Omit the section only when there was genuinely nothing to decide.

**Technical details.** For a reviewer who wants the how. Bullets, each one a mechanism, constraint or non-obvious consequence the code doesn't make plain. Snippets go here, kept minimal. Still no file-by-file walkthrough.

### Bug fix and improvement shape

```md
This PR fixes a bug where <symptom>.

### Before

<what the code did and why that produced the symptom>

### After

<what the code does now>

### Decisions

<optional: approach chosen over another, a follow-up left out>

### Technical details

<optional>

### Testing

<optional>
```

- **Intro.** One sentence. Bug: "This PR fixes a bug where X", X being the observable symptom, not the cause or fix. Improvement: "This PR improves X so that Y", Y being what someone can now do.
- **Before.** The old behavior and the mechanism behind it. Name the function or path at fault: this is the cause the reviewer checks the fix against.
- **After.** What the code does now, at the same level of detail as Before.
- **Decisions** and **Technical details.** Only when Before/After don't carry it. Most small fixes skip both.

### Release notes

Only for user-facing changes. Imperative mood ("Add ...", "Fix ..."). Omit for internal work: CI, tooling, tests, refactors. Goes in the overview, after Decisions and before the visual.

```md
### Release notes

- Fix <symptom>
```

### Extra sections (rare)

Gate on reviewer *need*, not PR size. A concepts table, a usage example or a FAQ earns its place only when a reviewer can't follow the change without it, and every row must say something the code doesn't. These go above `### Decisions`.

### Visual

When the PR adds many folders or modules, or changes the architecture (new packages, moved boundaries, new dependency edges), close the overview with one visual, right before `### Technical details`. No heading, no caption. Skip it for changes that stay inside existing files and boundaries.

Pick one:

- **Folder tree** when the point is *where things live*: new folders, a new layout or tier.
- **Mermaid** when the point is *how pieces connect*: dependencies, data flow, which app wraps which package.

Both stay light. Run the `unslop` skill over any text in them, when it is installed.

**Folder tree.** A `text` code fence in `tree` style. Only paths the PR adds or moves, plus the parents needed to place them. Collapse untouched siblings to `…`. A comment of two or three words at most, and only where a name isn't self-explanatory.

```text
packages/ui/src
├── atoms
│   ├── LinkExternal
│   └── LinkInternal
├── organisms
│   └── Nav
└── …
```

**Mermaid.**

- `flowchart LR`, with a `subgraph` per package or app.
- Nodes are short paths or names (`organisms/Nav`, `layout.tsx`), never sentences. Edges are bare arrows unless a label is the point.
- Only the pieces this PR adds or rewires, plus the one or two existing nodes they hang off. Aim for under about 15 nodes.

```mermaid
flowchart LR
  subgraph web["apps/web"]
    layout["layout.tsx"] --> appNav["Nav"]
  end

  subgraph ui["packages/ui"]
    nav["organisms/Nav"]
    link["atoms/LinkInternal"]
  end

  appNav --> nav
  nav --> link
```

### Testing

Optional, always the last section. Tells the reviewer exactly how to check the change by hand. Pick the form by what the PR changes:

- **Visual or behavioral** (new components, redesigns, user flows, UX): numbered scenarios the reviewer can follow step by step in the running app. Each one names where to go, what to do and what to expect.

  ```md
  ### Testing

  1. Visit `/settings/billing` and click **Upgrade**. The plan picker opens with the current plan selected.
  2. Pick **Pro** and confirm. The badge in the header switches to **Pro** without a reload.
  3. Resize below 640px. The picker becomes a bottom sheet.
  ```

  Cover the main path first, then the edge cases the diff handles: empty, loading, error, long content, dark theme, mobile. One scenario per behavior, no more.

- **Refactors and internal code**: one or two lines at most. Point at where to look (a directory, the new folder structure) or at the visual above, not at steps.

  ```md
  ### Testing

  No behavior change. Start at `packages/ui/src/organisms` and follow the folder tree above.
  ```

Write steps only from what the diff and commits show: real routes, labels, flags and seed data. If you can't tell how to reach a screen (the route, a feature flag, a role, test data), leave that step out and ask (see [Gaps](#gaps)). Omit the section when there is nothing to check by hand, such as a docs, CI or dependency-only change.

## Rules

- Sentence case everywhere: title, headings, bullets.
- Any list of three or more items in prose becomes bullets. Write "This PR adds:" followed by one `- ` line per item, not "This PR adds A, B, C and D". This holds in the intro and everywhere else in the body. Two items can stay inline.
- No Linear or issue IDs in the title or body.
- No AI attribution unless the PR is about AI tooling.
- Every behavior claim ("X now does Y", a count, a schedule) must be true of the final diff, not an earlier draft.

## Output

Never paste the title or body into chat. Render them with [`template.html`](template.html):

1. Copy the template to the scratchpad (e.g. `<scratchpad>/pr-<n>.html`).
2. Replace the placeholders:
   - `{{TITLE}}` — the title, HTML-escaped.
   - `{{BODY_HTML}}` — the body rendered as HTML (`<p>`, `<h3>`, `<ul>`, `<pre><code>`, `<code>`, `<b>`) for reading. Show a mermaid diagram or folder tree as its source in `<pre><code>`.
   - `{{BODY_MARKDOWN}}` — the raw markdown body. It sits in a `<script type="text/plain">` block, so code fences and `<`, `>`, `&` need no escaping. Only a literal `</script` would break it; write it as `<\/script` if it ever appears.
3. Show it: if `html_preview` / `html_render` are available, call `html_preview` with the file path, then `html_render`. Otherwise give the user the file's absolute path.

The title button copies the title text; the body button copies the raw markdown.

## Gaps

After the render, list in chat anything the draft left out for lack of a source, as short questions:

- Motivation not stated in the commits or anything the user pasted ("What prompted this, a specific bug or request?")
- Alternatives that look considered but aren't explained
- Whether the change is user-facing (decides Release notes)
- How to reach a changed screen or state for Testing (route, feature flag, role, seed data)

Skip this when there are no gaps. Re-render once the user answers.

## Comment sweep (optional)

Run on request, or before opening a PR. A check on the diff, not the description.

```bash
git diff <base>...HEAD -U0 | grep -nE '^\+\s*(//|/\*|\*|#)'
```

Judge the output against the target repo's own comment rules (its `AGENTS.md`, `CLAUDE.md` or contributing guide). Without one, use this test:

> **A good comment names a failure mode, not a mechanism.**

- A block that only describes what the code does is cuttable in full. A block that says "otherwise X" keeps that sentence and loses the rest.
- Expect length, not category, to be the defect. Most blocks needing edits name a real force at two or three times the necessary length: trim, don't delete.
- Leave alone, or trim at most: diagrams, case lists that are the specification, provenance ("we tried X and it did Y"), invariants, and public API doc comments.

**Stale neighbours.** Also read the unchanged comments, docs and test names near each change: a doc comment above a function whose behavior changed, a log message that now covers more calls, a docs page teaching the old pattern. Check each claim against the new code and fix or flag it.

Report findings to the user; don't edit files unless asked.
