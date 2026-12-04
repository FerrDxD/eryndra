# The seven revision patterns

A FIX block is written in audit language, often in Figma vocabulary. These are the translations, with the call shape that works. Each pattern ends with what you verify, so you do not need a second audit.

---

## A. "Nest the label in its rect" — wrap the rect

**Executable?** No. A rectangle is a sealed leaf: `can't contain children`, `auto layout needs a frame`, `is neither a frame nor a group`. This is the single most expensive discovery in a revision — a measured baseline burned six write calls probing it, one per hypothesis, each undone.

**Do this instead:** build a frame the size of the rect, put the rect inside as an `absolute` background child, put the label in as an auto-layout child, and center with the frame.

```jsonc
{ "command": "node.create", "params": {
  "type": "frame", "name": "Tombol-lanjut", "parent": 170, "width": 560, "height": 64,
  "props": { "layout": "horizontal", "gap": 0, "padding": 0, "mainAlign": "center", "crossAlign": "center",
             "sizingH": "fill", "sizingV": "fixed", "fill": "none" },
  "children": [
    { "type": "rectangle", "name": "Tombol-lanjut-bg", "width": 560, "height": 64,
      "props": { "absolute": true, "fill": { "$var": "HB/Color/accent-primary" }, "cornerRadius": 12 } },
    { "type": "text", "name": "Tombol-lanjut-teks",
      "props": { "characters": "Lanjut", "fontSize": 16, "sizingH": "hug", "textAutoResize": "height" } }
  ]
} }
```

Then move the original rect in as the background (`node.reparent` + `props:{absolute:true, width, height}`) or delete it and keep the copy — whichever the FIX block implies. Report which.

**Verify:** label offset = (frameWidth − labelWidth) / 2 on both axes. Read it from `node.get {id, fields:["absoluteBounds"]}` on the label and the frame. No screenshot needed for a centering fix.

---

## B. Flat siblings → one vertical stack

FIX wording: *"rebuild frame 2 as one vertical auto-layout frame, gap 16, padding 48"*.

```jsonc
{ "command": "node.set", "params": { "ids": [2], "layout": "vertical", "gap": 16, "padding": 48,
  "mainAlign": "min", "crossAlign": "min", "sizingH": "fixed", "sizingV": "fixed", "fill": "none" } }
```

Turning the root into an auto-layout frame does not fix overlapping children: they keep their absolute positions until they are re-parented or replaced. Two options, and the FIX decides which:

1. **FIX names a structure and ids** → create the section frames, `node.reparent` the ids into them. Existing `x`/`y` are discarded by the engine on re-parent into an auto-layout parent.
2. **FIX implies a rebuild** → create the whole tree with `node.create {children}` (pattern C), then `edit.delete` the replaced originals.

Never mix: a frame that is half absolute and half auto-layout produces the exact overlap the audit flagged.

**Then size the root to its content.** An auto-layout root is defined by its children, not by the brief's pixel size:

```jsonc
{ "command": "command.batch", "params": { "label": "root sizing", "commands": [
  { "command": "node.set", "params": { "ids": [2], "sizingV": "hug" } },
  { "command": "object.resizeToFit", "params": { "ids": [2] } }
] } }
```

A 1920×1080 root holding 1338px of content clips 258px — and the primary action lands off-screen. `layout.clipped` is a HIGH finding, and "the FIX named no height" does not excuse it: item 1 said *auto-layout root*, and an auto-layout root that clips itself is not one. If the brief genuinely pins the frame size, say so and name the clip; do not leave an invisible button behind.

**Verify:** `node.find {root:2}` count drops to the number of sections, each section's `layout.mode` is a string rather than an object with a null mode, and the root's `absoluteBounds.height` ≥ the sum of its children plus padding.

---

## C. Bullet rows

FIX wording: *"bullets 13–17 become one vertical frame: marker text + body per row, gap 8"*.

```jsonc
{ "command": "node.create", "params": {
  "type": "frame", "name": "Daftar-poin", "parent": 154,
  "props": { "layout": "vertical", "gap": 8, "padding": 0, "sizingH": "fill", "sizingV": "hug", "fill": "none" },
  "children": [
    { "type": "frame", "name": "Poin-1", "props": { "layout": "horizontal", "gap": 12, "crossAlign": "min", "sizingH": "fill", "sizingV": "hug", "fill": "none" },
      "children": [
        { "type": "text", "width": 12, "props": { "characters": "•", "fontSize": 16, "sizingH": "fixed", "textAutoResize": "height" } }
      ] }
  ]
} }
```

Then `node.reparent` the body texts (13–17) into their rows and set `sizingH:"fill"` on each, so the wrapped body takes the column width and the row grows with it.

A bullet marker may be **baked into the body text** (`"• Intro"`). Strip it into the marker column, or the list reads `• • Intro`. Items with no marker in the FIX (an intro line, a closing note) still get a marker column of width 0 — one structure for all rows keeps the bodies aligned, and an empty marker is invisible.

**Verify:** every row's height equals its body's height (±1px), and all bodies share one `x`.

---

## D. Badge fully inside a card

FIX wording: *"badge: one auto-layout frame (padding 24, label centered) placed fully inside card 6 (right edge ≤ 1580)"*.

```jsonc
{ "command": "node.create", "params": {
  "type": "frame", "name": "Lencana", "parent": 154,
  "props": { "layout": "horizontal", "padding": 24, "mainAlign": "center", "crossAlign": "center",
             "sizingH": "hug", "sizingV": "hug", "fill": { "$var": "HB/Color/state-danger" }, "cornerRadius": 16 }
} }
```

- The card is a rectangle, so "inside card 6" means **inside the card's content frame**, at a position whose right edge is within the card's box. Do the arithmetic from `node.get`: `frameRight ≤ cardRight − padding`.
- A badge that is a sibling of the card will always overhang once the card resizes. Nest it.
- `padding 24` on a badge means a 24px inset on all sides — the label is a child, never a sibling at the badge's own `y`.

**Verify:** badge `x + width` ≤ card `x + width`; label offset = (badgeWidth − labelWidth)/2 and (badgeHeight − labelHeight)/2.

---

## E. Variant set from two rectangles

FIX wording: *"one Button component (Variant Primary/Secondary), instances with sizingH fill so 18 and 20 share one width"*.

Rectangles cannot become components. The honest translation:

1. Keep the two rects as the **visual source** (fills, radius) but build two **frames** that will be the variant mains: `node.create {type:"frame", props:{layout:"horizontal", mainAlign:"center", crossAlign:"center", sizingH:"fill", sizingV:"fixed"}, children:[rectAbsolute, label]}` — pattern A twice.
2. `component.createMultiple {ids:[<frameA>, <frameB>]}`
3. `component.combineVariants {ids:[<compA>, <compB>]}`
4. Same batch: `node.set {ids:[<set>], name:"Button", stroke:"none", cornerRadius:0, layout:"horizontal", gap:20, padding:20, sizingH:"hug", sizingV:"hug"}` — the set arrives named `Component 1`, wearing a `#9747FF` stroke and a 5px radius, and **none of those three are named in a FIX block**. They are your side effects (rule 4b).
5. **Create the row if the FIX does not name one.** "18 and 20 share one width" needs a horizontal frame to share it in: `node.create {type:"frame", props:{layout:"horizontal", gap:12, sizingH:"fill", sizingV:"hug", fill:"none"}}`, then `instance.create {component:<set>, parent:<row>}` twice, `instance.setProperties` for `Variant`, `node.set {ids:[i1,i2], sizingH:"fill"}`. In a vertical root with no row, two `fill` instances become two full-width stacked buttons — the literal reading of a sentence whose purpose was a pair. List the row under `ADDED`.
6. **Move the set off the screen**: `object.moveToPage {ids:[<set>], page:<pageId>}` — `page` takes a **node id**, not a name. Use the page list from your start-of-run `inspect_document`: if a `_components` page exists, use its id; if the file has only the screen page, park the set outside every frame (x past the rightmost frame) and say so. A master set parented to the screen inflates the screen's node count and enters its bounds.

Then report items 5 as **PARTIAL** if the FIX named rects, because the rects were rebuilt rather than converted — and quote the wording.

**Verify:** both instances have the same `width` (±2px) and the same `height`. A 1px difference means one variant carries an outside stroke: set `strokeAlign:"inside"`.

---

## F. Bind, style, and set the mode — one batch

```jsonc
{ "command": "command.batch", "params": {
  "label": "bind + style + mode",
  "commands": [
    { "command": "variable.bind", "params": { "ids": [2,3], "field": "fill", "variable": "HB/Color/bg-canvas" } },
    { "command": "variable.bind", "params": { "ids": [8,11], "field": "fill", "variable": "HB/Color/text-fg" } },
    { "command": "style.apply",   "params": { "ids": [8,11], "style": "h1" } },
    { "command": "style.apply",   "params": { "ids": [13,14,15,16,17], "style": "body-lg" } },
    { "command": "variable.setMode","params": { "ids": [2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21], "collection": "HB/Color", "mode": "Light" } }
  ]
} }
```

- Bind first, style second: a style applied over a raw hex still leaves a `token.hardcoded-color` finding.
- One bind call per field per id group. Nine groups is nine entries, not nine calls.
- Set the mode **on the ids the FIX names**, at the end of the batch. Setting it on the page changes the whole document.
- Count the text layers yourself. A FIX block that says "11 text layers" on a file with 12 is a wrong count, not an instruction — style all of them and report the real number.

**Verify:** `design.audit {ids:[frame]}` shows `token.hardcoded-color` gone, and `boundVariables` is non-empty on the nodes you bound.

---

## G. Collapse the type scale

FIX wording: *"collapse type to 5 sizes and apply the file's 10 text styles"*.

1. `style.list` once. Map each role to a style name.
2. Apply styles (pattern F). The style carries size, weight, line-height and tracking — that is the collapse.
3. Re-check the distinct sizes: `node.find {root, type:"TEXT"}` gives ids; a single `command.batch` of `node.get {id, fields:["fontSize"]}` gives the numbers. Do not screenshot to read a font size.

**Verify:** distinct `fontSize` values across the frame ≤ 5, and `type.sizes` is absent from `byRule`.

If applying a style introduces `type.weight` (a heading style at 700), that finding is the file's own style talking, not your work. Name it as a surviving finding and do not fight it — the FIX told you to apply that style.

**When the two clauses fight.** "All 10 text styles" and "5 sizes" are compatible only if those ten styles carry at most five sizes. Count them from `style.list` before you apply anything. If they do not fit, take the clause that produces a valid audit: apply the styles by role, keep the size budget, and mark the item `PARTIAL` quoting the clause you could not honour. The wrong move is to drop styles to hit a number and say `DONE` — a style is a semantic role, a size is a rendered pixel, and the audit counts pixels.

## Radius with no values

FIX wording: *"set cornerRadius on 3, 5, 6, 10, 18, 20"* — and no numbers anywhere.

That is not a missing instruction, it is the review's scale. `design.configure` reports what the file uses; the default strict scale is `[0,4,8,12,16,24,999]`. Choose from it by role — pills take 999, cards and buttons take 12–16, chips take 8 — and **state the values you picked in the report**. A radius invented off-scale comes back as `radius.off-scale` in your own verification, which is a round you did not need to spend.

---

## Ordering

Structural patterns first (A, B, C, D, E), mechanical second (F, G), cleanup last. Every structural call changes ids that the mechanical calls name, and the mechanical step is the one that can be done in a single batch — if you run it first, you will re-run it.
