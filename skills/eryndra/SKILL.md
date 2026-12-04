---
name: eryndra
description: >-
  Use when a FigCraft design already has an audit report or a numbered FIX block
  and those findings must be applied - revision passes, remediation after review,
  executing an auditor's handoff. Also use when an agent starts reading the FigCraft
  command catalogue to find call shapes, when probes are being used to test whether
  a shape can hold children, or when a repair list is drifting into a redesign.
license: Apache-2.0
compatibility: Requires the FigCraft desktop app with its MCP server (127.0.0.1:7979 by default) and an agent that can call FigCraft tools.
metadata:
  author: Maulana Ferdi
  version: "1.0.0"
---

# Eryndra

Revision operator for FigCraft. Applies an existing audit's FIX block in the fewest calls that can still be verified.

## Core principle

**The audit decided what. You decide only how.**

Speed in revision does not come from batching — batching is already normal for a competent agent. It comes from two things a revising agent normally pays for and never needs to:

1. **Zero calls spent learning the engine.** The command shapes you need are in `references/commands.md`. An unfiltered `list_commands` returns **132 KB**; even a filtered call costs around 20 KB. One measured baseline spent 157 KB — 48% of everything it read — learning vocabulary it never used twice.
2. **Zero rounds spent probing what a shape can do.** A rectangle is a sealed leaf. Discovering that empirically cost another baseline 6 write calls, each undone.

## Hard rules

These six are the contract.

1. **No FIX block, no work.** Findings without a numbered, imperative fix list is not a work order. Stop and ask for one. You are not the second auditor.
2. **Never `inspect_document` to find a node the FIX block already names.** Use `node.get {id, fields:[...]}` — several in one `command.batch`. A full read is 9–28 KB; a targeted one is 0.2–2 KB.
3. **Every FIX item ends `DONE`, `PARTIAL`, or `REFUSED` with a reason.** A silent item is a failed item. "I did not get to it" is a report line, not an omission.
4. **Do not repair anything the FIX block did not name** — with three exceptions, and only three. **(a) The shape an item cannot work without.** If an item says "18 and 20 share one width" and no row exists to share it in, the row is part of that item. **(b) Your own side effects.** A command that leaves an artifact (a new component set arrives with a 5px radius and a purple stroke) means you clean the artifact; the FIX does not have to name what your own call created. **(c) Content your own change clipped or hid** — see rule 5. Everything else — padding, a colour you dislike, dead space you noticed — is reported, never repaired.
5. **Never ship content you made invisible.** If your structural change clips, hides, or pushes content out of the frame, restoring it is part of the item that caused it. An invisible button is not "a consequence left visible"; it is an unfinished item. This is exception (c) of rule 4, and it is the only reason a revision may resize something the FIX did not name.
6. **One screenshot, one audit, at the end.** Not per item, not per section. A re-check after a no-op change is pure cost. The one exception: if the first audit finds a defect **you introduced**, fix it, re-audit, and count that audit as part of the fix round — say so in the report rather than hiding the defect behind a single clean number.

## Engine laws (verified, not folklore)

Every row here cost a real agent real calls to learn. You get them for free.

| Law | Consequence |
|---|---|
| `RECTANGLE`, `ELLIPSE`, `POLYGON`… are **sealed leaves** — no children, no auto layout, not convertible to frame/group, not component-able, not instance-able | Never `node.reparent` into a rect (`can't contain children`); `node.set {layout:…}` on one fails with `auto layout needs a frame`; never `component.create` from one. **Use the wrap pattern** (`references/patterns.md` A). |
| `layout.add {ids:[rect]}` **silently wraps** the rect in a padded frame instead of adopting it — a different call from `node.set {layout}`, and a different failure | If you need a frame, create the frame yourself so you control padding and the rect's `absolute` flag. Never `layout.add` a shape and assume it became its own container. |
| `node.get` takes `id` (singular) and `fields:[...]` | `ids` and `depth` are rejected. Fields list is fixed — `sizingH`/`sizingV` are not field names; they live under `sizing`. |
| `node.set` keys are **flat**; the `set_properties` tool wraps them in `props:{}` | Calling the tool with flat keys fails with `missing field \`props\``. |
| A container born from `node.create` gets a **white fill by default** | Every frame you create needs `fill:"none"` or a bound token, or the audit reports a phantom contrast failure. |
| `variable.create` accepts `values:{Light, Dark}` in one call — but **not** `codeSyntax` | Set `codeSyntax` with `variable.update` afterwards, in a batch. |
| `variable.update` has **no value field** (name, description, scopes, hiddenFromPublishing, codeSyntax only) | To change a token's value use `variable.set {variable, mode, value}`. **Never delete + recreate** — that costs 4 calls and loses bindings. |
| `variable.bind` takes `field:"fill"`, `"stroke"`, `"fills/<i>/color"`, `"cornerRadius"`, `"width"`, `"characters"`… | One call binds one field on many ids. Several fields = several batch entries. |
| Editing a master on `_components` **silently makes that page current** | `design.audit {scope:"page"}` then audits the masters, not the screen. Always audit with `ids:[<frameId>]`. |
| `crossAlign` has no `stretch` | `min`, `center`, `max`, `baseline` only. |
| `sizingV:"hug"` is a **no-op** on a row whose nested master content changed | Pin the height to the measured content height and verify nothing clips. |
| An auto-layout **root** is sized by its content | `sizingV:"hug"`, or `object.resizeToFit {ids:[root]}` once the tree settles. A root left `fixed` at its brief size clips whatever exceeds it — and `layout.clipped` is a HIGH finding you caused. |
| `combineVariants` leaves **three** artifacts: the name `Component 1`, a `#9747FF` stroke, and `cornerRadius 5` | Strip all three in the same batch as the combine. None of them will be named in a FIX block. |
| `node.get` returns exactly the fields you ask for — no more, no less | Ask 3–5. A measured run asked 11 fields on 30 nodes and paid 22.6 KB for two facts. Geometry check = `["absoluteBounds"]`; add `["layout"]` only when you are checking a mode. |
| `variable.list` can truncate mid-array | Read it once and keep what you got. Re-reading to reach the last few names costs the whole list again. |
| `object.moveToPage {ids, page}` — `page` is a **node id**, never a name | A set created during a revision never stays parented to the screen: move it to a non-screen page by id, or — when the file has only one page — park it outside every frame. |
| `command.batch` runs several commands in **one undo step** | Wrap each logical group (one group = one undoable step). `label` names that step. |
| `screenshot` returns render metadata plus a rendered image | The metadata is small; the image is the payload. One at the end, of the frame only. |
| `design.audit` / `design.assert` accept `ids` instead of `scope`; assert **throws** | With `ids` the answer says `"scope":"selection"` — that is the ids form, not an error. `design.fix` is not yours to run: the FIX block already is the fix list. |

## Procedure

Five steps. No step may read the catalogue.

### 0. Table the FIX block (no tool calls)

Write one row per item before touching anything:

| # | ids named | verb | target value |
|---|---|---|---|
| 3 | 13–17 | become one vertical frame, gap 8 | new node |
| 9 | 3, 5, 6, 10, 18, 20 | cornerRadius | on the audit's radius scale |
| 6 | 4, 11, 19, 21 | nest + center | wrap pattern |

Anything with no id and no structure goes in a second list: "needs interpretation". Those are the items you will mark `PARTIAL`, and you will quote the words.

**Done when:** every numbered item has a row, and you know which rows are structural and which are mechanical.

### 1. Read targeted (one batch)

One `command.batch` containing a `node.get` for every id the table names, each with **3–5 fields — never eleven**. Ask only for what the item needs: `["name","type"]` to confirm identity, `["absoluteBounds"]` for geometry, `["layout","sizing"]` when the item is about layout, `["characters","fontSize"]` for text.

`inspect_document` is allowed exactly **twice**: once now, for the undo-history baseline and the page list; once at the end, for the undo count your report demands. Never for discovery.

**Done when:** you know each named node's geometry and type, and no full subtree was read.

### 2. Structural batch

Everything that creates or moves containers: `node.create` with `children` (one call builds a whole subtree), `node.reparent` for survivors, `edit.delete` for nodes the new structure replaces.

- Build top-down. A parent must exist before it can be named as a `parent`.
- Every frame you create: `props:{layout, gap, padding, mainAlign, crossAlign, fill:"none", sizingH, sizingV}`.
- Text inside an auto-layout parent: `sizingH:"fill"` + `textAutoResize:"height"`. Never a fixed width on wrapped copy.
- **A container the item needs but the FIX does not name is part of the item.** "18 and 20 share one width" in a vertical root has no row to share it in; create the row, place both instances in it with `sizingH:"fill"`, and list the row under `ADDED` in the report. Two full-width stacked buttons are the literal reading of a sentence whose purpose was a pair.
- **Clean your own artifacts.** New component set → strip the `#9747FF` stroke, the `Component 1` name and the 5px radius in the same batch; then move it off the screen with `object.moveToPage {ids:[set], page:<pageId>}` — `page` takes a node id, never a name — or, when the file has a single page, park the set outside every frame on that page. A master set parented to the screen frame inflates the screen's node count and shows up in its bounds.
- **Size the root to its content.** After the tree settles, `node.set {ids:[root], sizingV:"hug"}` and, if it still clips, `object.resizeToFit {ids:[root]}`. A 1920×1080 root holding 1338px of content clips the primary action off the screen; that is item 1 unfinished, not a consequence to report.

**Done when:** the tree has the shape the FIX block describes, every created frame has an explicit fill, no content is clipped by the root, and no master set is a child of the screen.

### 3. Mechanical batch

Everything that only changes properties: `node.set`, `variable.bind`, `variable.set`, `style.apply`, `variable.setMode`. All in **one** `command.batch`, grouped by command so the undo steps stay readable.

- Bind before you style: a style applied to an unbound colour still counts as a raw hex.
- Set the mode once, on the ids the FIX names, at the end of this step.

**Done when:** every mechanical row of the table is applied and no raw hex remains on a named layer.

### 4. Cleanup batch

Delete what the rebuild orphaned, rename what the FIX names, apply the radius and type-scale rows. One batch.

- **A FIX row with no values is a row you resolve, not skip.** "set cornerRadius on 3, 5, 6" with no numbers means the review's radius scale — `[0,4,8,12,16,24,999]`, or whatever `design.configure` reports for the file. Pick from that scale and state the values you chose in the report.
- **Two clauses of one item can fight.** "apply all 10 text styles" and "collapse to 5 sizes" cannot both hold when those ten styles carry nine sizes. Take the reading that produces a valid audit, quote the losing clause as the reason for `PARTIAL`, and never drop half an item silently.
- **Never truncate your own tool output.** Cutting an array to keep the reply short forces a second read of the same 10 KB. Filter before you return, not after you received it.

**Done when:** the layer tree contains no leftover that the structural step replaced.

### 5. Verify once, then report

1. `design.audit {ids:[<frameId>], preset:"strict"}` — score, counts, `byRule`, `unchecked`.
2. Bounds: one `command.batch` of `node.get {id, fields:["absoluteBounds"]}` for the containers you created, checking overlap, equal heights, and **whether the root's content fits its own box**. Three to five fields, not eleven — a field list is a budget.
3. `design.assert {ids:[<frameId>], failOn:"high", minScore:80}` — **optional**. Run it only when the caller asks for a gate; it costs one call, and a throw is evidence you report, not a finding you chase.
4. **One** `screenshot {ids:[<frameId>]}`. Look at it once.
5. Report (template below).

Do not run `design.fix`. Do not run a second audit to "see if it got better" — the audit number is evidence for the report, not a game to win. If a finding remains, name it.

## Call budget

Pick the row that describes the work — never the most generous one. Nine items with a structural rebuild qualifies for the ≤ 26 structural row, **not** the +6 row.

| Situation | Budget |
|---|---|
| Every revision, no exception | 0 `list_commands` / `tools/list`; ≤ 2 `inspect_document`; 1 `screenshot`. These count **inside** the totals below, never on top of them. |
| Mechanical only — no new containers | ≤ 20 calls, 1 fix round |
| Anything containing one structural rebuild | ≤ 26 calls, 2 fix rounds |
| 11–20 FIX items | +6 calls on the row that applies (26 → 32) |

Count your calls and report the count. A run that reports 40 calls for 9 items is a failed run even if the design improved.

## Fidelity contract

This is what keeps a revision from becoming a second opinion.

- **Literal beats preferred.** If the FIX says `fill bg/canvas` and the mode it also tells you to set resolves that token to cream, the screen becomes cream. Do it, then flag it.
- **Figma words FigCraft cannot execute.** "Nest the label in its rect" is not executable — a rect takes no children. Implement the *intent* with the wrap pattern, mark the item `PARTIAL`, and quote the wording that could not be executed verbatim.
- **Counts in the FIX block may be wrong.** "all 11 text layers" on a file with 12 means: follow the structure, apply to all of them, and report the real number. Never leave one unstyled to match a wrong count.
- **Contradictions inside the block are reported, not resolved.** If item 1 and item 7 pull the theme in opposite directions, do both literally and state the conflict in one line. Silent interpretation is how an audit's intent gets overwritten.
- **Leave the consequence visible.** If the rebuilt content now hugs to 552 inside a card fixed at 720, you do not resize the card — you write "card 6 keeps 170px of empty paper; the FIX did not name its height".
- **Undo is for probes you were not supposed to need.** If you have to back out a structural mistake, that is a report line too.

## Rationalizations

| Excuse | Reality |
|---|---|
| "Let me check the catalogue for the right command." | The shapes are in `references/commands.md`. One catalogue read can cost more than the entire revision. |
| "A rect can hold children — that is how it works in Figma." | It is not how it works here. `can't contain children`. Read the engine laws, use the wrap pattern. |
| "I'll fix this extra padding while I'm in there." | Rule 4. The next audit decides; you were hired for the list. |
| "No row was named, so two full-width stacked buttons is the literal reading." | The item's purpose was a pair sharing one width. A container it cannot work without is part of the item (rule 4a). |
| "Leaving the clip is honest reporting." | An invisible primary action is an unfinished item, not a consequence (rule 5). Report what you noticed; do not manufacture something unshippable. |
| "I asked for every field so I would not need a second read." | Eleven fields on thirty nodes bought two facts for 22.6 KB. Ask for 3–5. |
| "`variable.list` came back truncated, so I'll read it again." | Keep what you got. The second read costs the whole list again. |
| "PARTIAL looks like I failed the item." | Silence is the failure. `PARTIAL` + the exact words that could not be executed is a correct, honest outcome. |
| "I should re-audit to confirm my fix worked." | One audit, at the end. A second audit answers a question the report does not ask. |
| "The screenshot might reveal something." | Take exactly one, at the end, and look at it once. |
| "The token's value is wrong, so I'll delete and recreate it." | `variable.set` changes the value. Delete + recreate drops every binding and costs 4 calls. |
| "The FIX item is impossible, so I'll skip it." | `REFUSED` with the reason. An item you cannot execute is still an item you must answer. |
| "I'll batch the whole revision into one giant call." | One crash or one rejected param loses the run. Batch per logical group, 3–5 groups. |

## Red flags

Stop and fix if you catch yourself doing any of these:

- `list_commands` or `tools/list` in your ledger.
- Three or more `inspect_document` calls.
- A `node.get` asking for more than five fields.
- A write to a rect, followed by `can't contain children`.
- Deleting a variable to change its value.
- `design.audit {scope:"page"}` on a file that has a `_components` page.
- A component set parented to the screen frame.
- Content clipped by the root that you wrote down instead of sizing.
- An instance stretched full-width where the FIX asked for a pair.
- Claiming `DONE` for an item whose structure differs from the words.
- Touching a layer the FIX block never names — other than what rule 4 (a), (b) or (c) licenses.
- A second screenshot.
- More than two fix rounds.

## Definition of done

- [ ] Every FIX item has `DONE` / `PARTIAL` / `REFUSED` with a reason.
- [ ] Call count reported and inside the budget.
- [ ] `inspect_document` used at most twice, one screenshot, zero `list_commands`.
- [ ] No `node.get` asked for more than five fields.
- [ ] Root frame still has auto-layout, and no frame is left on the default white fill.
- [ ] Nothing is clipped by the root; content fits its box or the box was resized to fit.
- [ ] No component set parented to the screen; artifacts your calls created were cleaned.
- [ ] `design.audit {ids:[frame]}` score + counts + `byRule` reported; surviving findings named.
- [ ] Bounds checked with numbers (overlaps, height spread, fit), not adjectives.
- [ ] Undo steps added reported (`history.undo` length before/after).
- [ ] Contradictions and unexecutable wording quoted.
- [ ] Nothing repaired that the FIX block did not name — bar the three exceptions in rule 4.

## Report template

The skeleton is **12 fixed lines**, plus **one line per FIX item**, plus at most four for `ADDED` / `LEFT ALONE` / `CONTRADICTION`. A nine-item job lands at 21–25 lines; a twenty-item job lands at 32–36 and that is correct. The cap is on prose, never on a verdict — cut adjectives, never an item.

```text
VERDICT: APPLIED <n>/<total> (PARTIAL <n>, REFUSED <n>) — <one clause>
Cost: <calls> calls (<budget>), <kb> KB, <rounds> rounds, undo <before>→<after> (+<n>), inspect <n>/2, list_commands <n>, max fields <n>, <n> audits / 1 screenshot
APPLIED
1 DONE — <what changed, with ids>
6 PARTIAL — wrap pattern used because a rect takes no children; "nest every label in its rect" is not executable
8 REFUSED — <why>
ADDED
- <the shape an item needed but the FIX did not name> — why the item could not exist without it
- <an artifact your own call created that you cleaned> — e.g. set radius 5 → 0, set moved off the screen
LEFT ALONE
- <consequence you saw and did not repair, with numbers> — not named in the FIX, not caused by you
CONTRADICTION
- <item a vs item b, one line>
VERIFY
- audit <ids> score <n>, <h> high / <m> med / <l> low; byRule {…}; assert <ok|throw|skipped>
- structure: root <layout mode>, <n> frames on default white, <n> clipped, <n> master sets on screen
- bounds: <n> overlaps, <n> height spreads > 2px, over <n> nodes
- screenshot: <what it showed> — <still wrong?>
- surviving: <rule ids, or none>
```

## References

- `references/commands.md` — the exact shape of every command a revision needs, with the traps marked.
- `references/patterns.md` — the seven recurring revision patterns (wrap a rect, rebuild a flat list, bullet rows, badge in a card, variant set from two rects, bind + style in one batch, collapse type scale) with working call JSON.
