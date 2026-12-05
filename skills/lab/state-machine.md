# state-machine

For a subject that moves through states: an upload that starts, runs and ends, a form that validates and submits, a wizard. Its playground gets a diagram of those states, and the diagram is the control that moves the subject between them.

The modelling rules build on the `state-machine` skill in [Owl-Listener/designer-skills](https://github.com/Owl-Listener/designer-skills), MIT licensed.

## When a room has one

- The subject has three or more states, and an event takes it from one to the next: a click, a submit, a response, a timeout.
- Two states that flip are a toggle dial. Props that vary on their own, such as size, variant or disabled, are matrix axes.
- A value that changes inside one state, such as a progress percentage, is a dial.
- One machine per concern. When a subject has two, the room draws the one it is about and gives the other a dial.
- The diagram needs no tool. It is there with DialKit off.
- A `freeform` room for a page or a flow may carry one, at the top of the room.

The developer never has to ask for it. Leave it out when they say so, and record that in the spec.

## Model it

- **States.** The distinct modes the subject can be in: idle, loading, success, error.
- **Events.** What causes a move: click, submit, timeout, response.
- **Transitions.** On event X in state A, go to state B.
- **Guards.** A condition a transition needs: is valid, has permission.
- **Actions.** Side effects of a transition: start a request, show a toast.

1. Take the states from the source: a status union, a reducer, a machine config, the branches of the render. Use the source's names. For a component still being designed, agree the list with the developer first.
2. List the events.
3. Write the valid transitions. Start with the happy path, then add the failures and the ways back.
4. Mark the initial state and the final ones.
5. Note each guard and each action.
6. Check the model. Every state that is not final has a way out. Every state can be reached from the initial one. Every state looks different on screen. Two states that render the same are one state, or the spec says what tells them apart.
7. Look for impossible states the source allows, such as two booleans that can both be true (loading and error). Report them. Never fix the component from the lab.

## In the spec

A room with a machine has a **Machine** section after the opening paragraph: two tables, precise enough to redraw the diagram.

```markdown
## Machine

| State | Column, row | Reached by | Marks |
|---|---|---|---|
| idle | 0, 0 | `status="idle"` | initial |
| loading | 1, 0 | `status="loading"` | |
| success | 2, 0 | `status="success"`, `data={SAMPLE}` | final |
| error | 1, 1 | `status="error"`, `error={SAMPLE_ERROR}` | |

| From | Event | To | Guard | Action |
|---|---|---|---|---|
| idle | fetch | loading | | starts the request |
| loading | resolve | success | | |
| loading | reject | error | | |
| error | retry | loading | online | starts the request |
| success | refetch | loading | | starts the request |
```

Under the tables, one line: "Opens in: `success`", when the room should not open in the initial state.

Leave out a transition that stays in its own state. The diagram is for moving between states.

## Reaching a state

The diagram moves the subject the way a dial does, through the subject's own inputs. Try these in order:

1. **Props.** A state is a named set of props, plus the provider values and sample data it needs. The room keeps the sample data in its `.data.ts`.
2. **An initial-state prop**, such as `defaultOpen` or `initialStep`. Remount the subject with a new `key`. The transition into that state does not play, and the spec says so.
3. **By hand.** A state neither reaches is drawn dashed and is not a button. The spec's Checks say how a person gets there. Report it to the developer and stop. Never patch the component to open a way in.

- The lab performs no action. No request, no navigation, no toast outside the subject. A state that follows a response is reached by setting the props the response would have set.
- A prop the machine sets gets no dial.
- The playground keeps one mounted instance, so moving between states plays the subject's own transitions. The matrix shows the same states at rest, one cell per state in the machine's order.

## In the room

- The diagram sits in the playground section, right under the stages, in a box with a 1px `--lab-border` and `--lab-radius`. It scrolls sideways when it is wider than the page.
- The current state lives in the `state` query parameter, written with `history.replaceState`, like the theme. A link, a check or a film can open the room in any state.
- With no `state` in the URL, or an unknown one, the room opens in the state the spec's Machine section names under "Opens in". That is the state the component's defaults give, so the playground starts on something worth looking at and not on an empty loading screen. With none named, it opens in the initial state. The dot stays on the initial state either way.
- Clicking a state jumps to it from anywhere. That is a lab shortcut the product does not have.
- Clicking an event pill on an edge that leaves the current state takes that transition. Other pills are not buttons.
- A guard is printed after its event in square brackets, `retry [online]`. The lab takes the transition whatever the guard says.
- One line under the diagram prints the props the current state set, in `--lab-mono` and `--lab-muted`.
- States and live pills are real buttons: focusable, pressed with Enter or Space, with `aria-pressed` on the current state and a label that says what they do ("State: loading", "Event: resolve, to success"). The focus ring is 2px `--lab-accent`.

## Drawing it

No library. `Machine` in `parts/machine.tsx` draws one inline SVG from the spec's two tables, in `--lab-*` colors only.

### Grid

- A state is a pill, 32px tall. All states share one width, the widest label plus 32px and at least 96px. The label is 13px medium, centred.
- Columns are a state width plus a gap apart. The gap is the widest event pill plus 40px, at least 88px. Rows have 56px between them.
- 24px of padding around the grid, and 28px more above the first row for the initial dot.
- Measure text with a canvas `measureText` in the label's own font. Never guess a width from a character count.
- Place states by the spec. The happy path runs along row 0, left to right. A failure or a side branch goes one row down, under the state it leaves or one column on. Two states with transitions both ways sit in neighbouring cells.

### States

- At rest: `--lab-surface` fill, 1px `--lab-border`, `--lab-text` label.
- Current: 1.5px `--lab-accent` border, accent label, and a fill of the accent mixed into `--lab-bg` at 12%.
- Final: a second outline 4px outside the pill, so it reads as a double ring. Edges stop at the outer ring.
- Initial: an 8px dot in `--lab-text`, centred above the state and joined to it by a short arrow.
- By hand: dashed border, `--lab-bg` fill, `--lab-muted` label.

### Edges

An edge is a 1.5px path with no fill that ends in an SVG `<marker>` arrowhead. Route it by where its target sits:

| Target | Route |
|---|---|
| Same row, nothing between | A straight line, side to side. |
| Next column, another row | A cubic Bézier, side to side. Both control points are horizontal, half the column gap out from their own end. |
| Same row, a state between | An arc. It leaves and enters 16px in from the facing ends of the two pills, with control points 40px straight out. |
| Same column, nothing between | A straight vertical line, bottom to top or top to bottom. |
| Same column, a state between | A curve around it. Both ends on the right side going down, on the left going up, control points 40px out. |
| A further column, another row | An elbow. Along the source's row from its side to the target's column, a 16px rounded corner, then straight into the target's top or bottom. |

- **Arcs bend away from the other rows.** Over the top on the first row, under the bottom on the last. A one-row diagram sends forward arcs over and backward arcs under. The space above the first row already fits an arc. Add 24px under the last row when an arc runs there. A middle row has no free side, so place its states to need no arc.
- **Elbows need a clear run.** The source's row must be empty between the two columns and at the corner. If it is not, draw the mirror: out of the source's top or bottom, then along the target's row. If neither is clear, move a state.
- **Two states with transitions both ways get a lane each.** Side to side, the left-to-right edge moves 11px up and the other 11px down. Pull each end in to meet the pill's curved cap. In a column, the downward edge moves right by half its event pill's width plus 4px, and the upward one left by the same.

### Event pills

- One per edge, at the edge's midpoint: `t = 0.5` on a curve, the middle of a line, the middle of an elbow's long run.
- 20px tall, the label plus 16px wide, fully rounded. A `--lab-bg` fill so it covers the line under it, a 1px border in the edge's color, an 11px medium label.

### Color and order

- Edges that leave the current state are `--lab-accent`: the line, the arrowhead, the pill's border and its label. Every other edge is `--lab-border` with a `--lab-muted` label.
- Paint edges first, then pills, then states. Among edges, paint the accent ones last.
- A marker does not take its edge's color in every browser. Define one marker per color and use the matching one.
- Marker ids are shared by the whole document. Prefix them with `useId`, or a second diagram on the page borrows the first one's arrowheads.
- Color changes take 150ms. Nothing else in the diagram moves.

## parts/machine.tsx

- A room declares its machine as data, typed so the state names form a union: each state with its column, row and marks, each transition with `from`, `on`, `to` and an optional `guard`, and an optional `opens`. The props per state stay in the room's own file.
- `useMachine(machine)` returns the current state, `go(state)` and `send(event)`. It reads and writes the `state` query parameter.
- `Machine` takes the machine, the current state and those two callbacks, and draws the diagram.

## Checks

Add these to the room's checks:

- Each state button puts the subject in that state. Measure something that differs per state: a text, a width, an attribute.
- No event pill overlaps another pill or a state. Compare their `getBoundingClientRect` boxes.
- No edge crosses a state that is not one of its ends. Sample each path every 8px with `getPointAtLength` and test the points against the state boxes.
- `?state=<name>` opens the room in that state. An unknown name, or none, opens the "Opens in" state.

When a check finds an overlap, move a state in the spec's table and redraw. Never special-case one edge in the drawing code.
