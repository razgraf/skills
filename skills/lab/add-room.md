# add-room

How to write a room spec, `lab-rooms/rooms/<name>.md`. A spec is precise enough that another agent rebuilds the same room from it with `.lab/` deleted.

## Steps

1. Pick the kind (below). Never ask the developer for it.
2. For a `component` room, read the component's source, its types and its design frame if the project has one. List every closed-set prop, every boolean, every slot and every CSS custom property its styles read. Note whether it moves through states (`state-machine.md`, "When a room has one").
3. Write `rooms/<name>.md` with the frontmatter and the sections for its kind, in the order given here.
4. Add the room's line to the index in `lab-rooms/SKILL.md`.
5. Run `/lab <name>` once before handing over, so the spec is proven to build.

## Frontmatter

```yaml
---
name: button
emoji: 🔘
kind: component
source: packages/ui/src/button
description: The variant matrix, the playground dials and a checkout scene.
---
```

- `name` is the file name without `.md`: lowercase letters, digits and hyphens. It is also the registry key and the `room` value in the URL.
- `emoji` is one emoji that pictures the subject. No two rooms in a project share one. It appears in the index, on the root page and in the room header.
- `kind` is `component` or `freeform`. Leave it out for `component`.
- `source` is the path, from the workspace root, of what the room renders: a file, or the component's folder. A room with no single subject leaves it out and names its imports in the opening paragraph.
- `description` is one line. The index and the root page print it as written.

## Kinds

`component` is the default. One component, or a small family that shares its props, shown in three sections.

`freeform` is everything else: a screen assembled from several components, a layout experiment, a comparison of two implementations, a list of cases to retest by hand. It owes three things only: the header the harness draws, its registry entry and its checks.

Pick `freeform` when the developer describes their own layout ("use this layout", "two columns, old on the left"), rules out the playground or the matrix ("no dials", "just the one state"), or when the subject has no props to tune. Declining only the showcase keeps the room `component`. Its Showcase section then says "Skipped" and why. The spec then records what they asked for under "Layout", in enough detail to rebuild it. If a developer later asks a `freeform` room for the standard sections, change its kind.

A comparison imports both implementations from the project's source. If one of them does not exist yet, ask the developer where it goes and write it there. Never write an implementation under `.lab/`. The specs rebuild that folder, and the code would be lost.

## Sections, component

- **Opening paragraph.** The files the room writes under `.lab/rooms/`, the import the subject comes from, and the design source when there is one (a Figma node id, a screenshot in the repo).
- **Machine.** Only for a subject with states: the two tables from [state-machine.md](state-machine.md). The playground then carries the diagram under its stages.
- **Playground.** One DialKit panel in folders, kept short. "Which dials" below says what goes in. **Props** holds selects for closed sets, typed by the component's own unions, toggles for booleans and text fields for content. **Slots** covers what goes in a slot. **Tokens** holds sliders for the length custom properties the component's own CSS reads, each defaulting to its measured px value, and the motion durations and easings. Pick the control that fits the token: an angle for a rotation, a range for a pair such as a gradient's two stops, a vector for a scale on more than one axis, an anchor for a transform origin. Color tokens get a control only when the developer asks. The theme toggle checks them. A styling framework's shared theme variables (a global spacing unit, a type scale) are not the component's. Name them as not tuned. **Actions** has "Copy tokens". Under "Not dialled", list every prop and token left out of the panel. Name what the playground cannot tune, and why.
- **Matrix.** Numbered groups, one per axis. Cross two axes only where the design crosses them. Typical groups: sizes by shapes, colors, content or slot variants, states (disabled, loading, invalid), every element the component can render as, and one real usage from the product.
- **Showcase.** A short stageshow scene that closes the room: the component's best three or four combinations in a believable product screen, with the real component inside the stage. Only when the profile has stageshow on. Follow `recorder.md` for the Download buttons and the beats.
- **Checks.** Numbers to measure in the page, against the design's values when there is a design. Then the behaviour that only shows live: hover with a pointer, press, focus ring, reduced motion. To move a dial from a browser tool, focus its slider and press the arrow keys.

Without DialKit the room has no playground, unless it has a state machine. Then the playground is the stages and the diagram. Without stageshow it has no showcase, unless the profile carries the project's own showcase rules. The matrix and the checks never depend on a tool.

## Which dials

A panel with thirty controls gets scrolled past. Open with the few that matter and offer the rest.

- **Budget.** Eight dials or fewer across all folders, not counting "Copy tokens". An animation gets three or four: its duration, its easing or spring, and the distance or scale it moves by.
- **What goes in first.** What the developer named or just changed. Then what changes the subject most: its main variant and size, and the tokens the design is still settling, such as radius, padding and gap. Content gets a text field only when its length is the point of the room.
- **What stays out.** A boolean or a closed set the matrix already shows in full. A token nobody is deciding. A prop the state machine sets.
- **Write down the rest.** "Not dialled" in the spec lists what was left out, so a rebuild does not add it back and the developer can pick from it.
- **Ask at the end.** When you hand the room over, name two or three of the dials you left out and ask whether to add them. One line, not a questionnaire.
- **The developer's word wins.** "Dial everything", or a list of their own, replaces the budget. Record it in the spec.

## Sections, freeform

- **Opening paragraph.** The files the room writes and what it is for.
- **Layout.** What the room renders, top to bottom, in the developer's terms. Record what they excluded as well as what they asked for, so a rebuild does not add it back.
- **Checks.** As above. A room with nothing measurable says what a person should look at.

A `freeform` room may use dials, a stage or the parts in `parts/lab.tsx` when its layout calls for them. None is required. A room that reproduces a product layout may use the product's own layout classes for it. The CSS pipeline must then scan `.lab/rooms` (`harness.md`, "CSS pipeline").

## Decisions every room follows

Apply these unless the developer or the profile says otherwise.

- The lab is generated code. Specs describe it and never ship it.
- A dial sets a custom property the component reads. With no custom property it sets a prop. With neither, the value is reported as hard-coded, and the spec's Playground section says so by name.
- Section order for a `component` room is playground, matrix, showcase. The panel and its subject share the first screen. A state diagram belongs to the playground and sits under its stages.
- Use the width. A matrix group with many short rows goes in two columns, each label above its row. A group of one-off cells goes in a grid of labelled cells. One label column beside a single stack of rows wastes the page.
- The playground shows its subject once per ground the profile lists, side by side, so a contrast problem shows on every ground at once.
- A value that lives in JavaScript, such as a spring or a keyframe array, is not a custom property. If the component takes it as a prop, dial the prop. If not, give the playground a `replay` toggle that keeps the animation playing, and tune by editing the source while the page hot-reloads.
- The stage cursor in a showcase is drawn and fires no events. Pointer events dispatched from the scene's script reach JavaScript handlers only. They never set CSS `:hover`, `:active` or `:focus-visible`. A component that styles those states in CSS cannot show them in a scene. Drive the scene through props, and list the state under Checks as one to try by hand.
- A room skips its showcase when its subject has nothing to play: a set of static icons, or one part of something still being built. The spec says so.
- A room that mirrors a design set shows one frame per variant, in the set's order and labelled with the variant's name, then the states the design does not draw.
- A room never edits its subject's source. A fault found in the lab is reported, and fixed in the component only when the developer asks.
- The design file is read-only.

Project-wide decisions belong in the profile's "Decisions" section, in this same form.

## Keeping this current

The spec is the room. When the developer changes something while a room is open:

- A change to one room goes into that room's spec, in the section it belongs to.
- A change that the next room should follow goes into `lab-rooms/profile.md`, under "Decisions". Bring existing specs in line when the change contradicts them.
- A change to wiring (an alias, a shim, a provider, a port) goes into the profile's wiring sections.
- Nothing goes into the `lab` skill.

A renamed room renames its spec, its index line, its registry key and its files under `.lab/rooms/` together. A deleted room loses all four.
