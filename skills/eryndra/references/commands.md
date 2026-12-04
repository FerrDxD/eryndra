# Command shapes a revision needs

Verified against the engine's own catalogue. Read this instead of calling `list_commands` — one unfiltered catalogue call returns **132 KB**, and a single filtered read of it cost a measured baseline 157 KB across ten calls.

Nothing here is style advice. It is the exact parameter shape, so a call lands on the first try.

## Reading

```jsonc
// one layer, cheap
{ "command": "node.get", "params": { "id": 2, "fields": ["name","type","x","y","width","height","layout","fills","children"] } }

// find by attribute, returns {ids, total} only
{ "command": "node.find", "params": { "root": 2, "type": "TEXT", "limit": 200 } }

// which layer is on top at a point (stacking evidence)
{ "command": "select.layersAt", "params": { "x": 960, "y": 651 } }
```

Traps:

- `node.get` takes `id` **singular** and `fields`. `ids` and `depth` are rejected.
- The valid field list is fixed. `sizingH`/`sizingV` are **not** fields — they live under `sizing`. `absoluteBounds`, `childCount`, `boundVariables`, `textAutoResize`, `textStyleRanges`, `mainComponent`, `cornerRadius` are fields.
- **A field list is a budget: 3–5 fields.** One measured run asked 11 fields on 30 nodes and paid 22.6 KB for two facts. Geometry check → `["absoluteBounds"]`. Add `["layout"]` only when you are checking a mode. Identity check → `["name","type"]`.
- `node.find` never selects and never returns geometry. Use it to check a count, not to read a box.
- `inspect_document` returns the whole subtree: 9–28 KB. In a revision it is allowed exactly twice — the start baseline and the end undo count. Never for discovery.

## Building structure

```jsonc
{ "command": "node.create", "params": {
  "type": "frame",
  "name": "Daftar-poin",
  "parent": 153,
  "width": 900,
  "props": {
    "layout": "vertical", "gap": 8, "padding": 0,
    "sizingH": "fill", "sizingV": "hug",
    "fill": "none", "mainAlign": "min", "crossAlign": "min"
  },
  "children": [
    { "type": "text", "name": "Poin-1", "props": { "characters": "…", "fontSize": 16, "sizingH": "fill", "textAutoResize": "height" } },
    { "type": "rectangle", "width": 24, "height": 24, "props": { "absolute": true, "fill": { "$var": "HB/Color/accent-primary" }, "cornerRadius": 8 } }
  ]
} }
```

- `children` nests arbitrarily and the whole tree lands in **one undo step**. This is the only structural call you need.
- Child `x`/`y` are relative to the parent frame; inside an auto-layout parent they are ignored unless `props.absolute` is true.
- `props` is the same key set as `node.set` (below).
- **A frame born this way has a white fill.** Always pass `fill:"none"` or a token.
- `type` values: `rectangle`, `ellipse`, `polygon`, `star`, `line`, `arrow`, `vector`, `text`, `frame`, `section`, `component`, `slice`.

Moving and removing:

```jsonc
{ "command": "node.reparent", "params": { "ids": [7,8,9], "parent": 156, "index": 0 } }
{ "command": "edit.delete",   "params": { "ids": [153] } }
{ "command": "object.frameSelection", "params": { "ids": [3,4], "name": "Header" } }
{ "command": "layout.add", "params": { "ids": [155], "direction": "vertical" } }
```

- `node.reparent` into a **rectangle** fails: `can't contain children`. Rectangles are sealed leaves.
- `layout.add` on a rectangle **silently wraps it in a padded frame** rather than converting it. Create the frame yourself.
- `edit.delete` on a frame deletes its subtree.

## Properties

`node.set` is flat. The `set_properties` **tool** wraps every key in `props:{}`; the **command** does not.

```jsonc
{ "command": "node.set", "params": { "ids": [3,5,6], "cornerRadius": 8 } }
{ "command": "node.set", "params": { "ids": [10], "fills": [{ "color": { "$var": "HB/Color/state-danger" } }] } }
```

Keys a revision actually uses:

| Key | Values |
|---|---|
| `name` | string |
| `x`, `y`, `width`, `height` | px, relative to the parent frame |
| `fill` / `fills` | colour, `{$var: "collection/name"}` or id, `"none"`, or an array of paints |
| `stroke` / `strokes`, `strokeWeight`, `strokeAlign` | `inside` keeps height stable |
| `cornerRadius` | number or `[tl,tr,br,bl]` |
| `layout` | `null`, `"horizontal"`, `"vertical"`, `"grid"`, or `{…}` |
| `gap`, `padding` | `padding` takes a number or `[t,r,b,l]` |
| `mainAlign` | `min`, `center`, `max`, or `spaceBetween`/`spaceAround`/`spaceEvenly` |
| `crossAlign` | `min`, `center`, `max`, `baseline` — **no `stretch`** |
| `sizingH`, `sizingV` | `fixed`, `hug`, `fill` |
| `absolute` | `true` ignores auto layout, follows constraints |
| `minWidth`/`maxWidth`/`minHeight`/`maxHeight` | px, `null` clears |
| `clip` | bool |
| `characters`, `fontFamily`, `fontStyle`, `fontWeight`, `fontSize`, `lineHeight`, `letterSpacing`, `textAlign`, `textAutoResize`, `textCase` | text keys |

Traps:

- `lineHeight` is `"auto"`, a px number, or a percentage string `"150%"`. An object `{unit,value}` is rejected.
- `letterSpacing` is px or a percentage string.
- `sizingV:"hug"` is a no-op on a row whose nested master content changed. Pin the measured height instead, then verify nothing clips.

## Components

```jsonc
// several frames -> components, in one call
{ "command": "component.createMultiple", "params": { "ids": [171, 172] } }
// then into one set
{ "command": "component.combineVariants", "params": { "ids": [<compA>, <compB>] } }
// tidy the set: it lands named "Component 1" with a #9747FF stroke, variants possibly stacked
{ "command": "node.set", "params": { "ids": [<set>], "name": "Button", "stroke": "none", "layout": "horizontal", "gap": 20, "padding": 20, "sizingH": "hug", "sizingV": "hug" } }
// instances
{ "command": "instance.create", "params": { "component": <set>, "parent": 170 } }
{ "command": "instance.setProperties", "params": { "ids": [174], "properties": { "Variant": "Primary", "Label": "Mulai" } } }
```

Traps:

- `combineVariants` refuses raw frames — components first. It also leaves **three** artifacts: the set named `Component 1`, a `#9747FF` stroke, and `cornerRadius 5`. Strip all three in the same batch.
- A **rectangle cannot become a component or an instance** (`is neither a frame nor a group`). If the FIX names rects as buttons, build frames, then make the variant mains out of those; the named rects become `REFUSED`/redesigned layers and you say so.
- Instances inherit the main's name. Rename in the same batch.
- A set created during a revision never becomes a child of the screen. `object.moveToPage {ids:[<set>], page:<pageId>}` — **`page` takes a node id, not a name**; a name is rejected because the engine wants a node id. The page list from your start-of-run `inspect_document` already tells you whether a `_components` page exists; when the file has only one page, park the set outside every frame (x beyond the rightmost frame) and say so. No extra call needed.
- `component.list` returns every component; use it once, at the start, if the FIX says "one Button component" and you need to know whether one exists.

## Sizing

```jsonc
{ "command": "node.set",           "params": { "ids": [2], "sizingV": "hug" } }
{ "command": "object.resizeToFit", "params": { "ids": [2] } }
{ "command": "object.moveToPage",  "params": { "ids": [171], "page": 1 } }
```

- An auto-layout **root** is sized by its content. Leave it `fixed` at the brief's height and everything past that height is clipped — `layout.clipped` is a HIGH finding, and the primary action can end up off-screen.
- `object.resizeToFit` grows frames, sections and components to their contents; the contents stay put. Use it when `sizingV:"hug"` does not take.

## Tokens

```jsonc
{ "command": "variable.create", "params": { "collection": "HB/Color", "name": "accent-primary", "type": "color", "values": { "Light": "#92400E", "Dark": "#F59E0B" } } }
{ "command": "variable.set",    "params": { "variable": "accent-primary", "mode": "Dark", "value": "#F59E0B" } }
{ "command": "variable.update", "params": { "variable": "accent-primary", "codeSyntax": { "WEB": "var(--accent-primary)" } } }
{ "command": "variable.bind",   "params": { "ids": [4,7,9], "field": "fill", "variable": "HB/Color/accent-primary" } }
{ "command": "variable.setMode","params": { "ids": [2,3,4], "collection": "HB/Color", "mode": "Light" } }
```

Traps:

- `variable.create` takes `values:{mode: value}` — both modes in one call — but **refuses `codeSyntax`**. That is a second call.
- `variable.update` has **no value field** (name, description, scopes, hiddenFromPublishing, codeSyntax only).
- To change a value: `variable.set`. **Never delete + recreate** — it drops every binding and costs four calls.
- `variable.bind` `field` accepts `fill`, `stroke`, `fills/<i>/color`, `strokes/<i>/color`, `cornerRadius`, `width`, `height`, `gap`, `paddingHorizontal`, `characters`, `fontSize`, `visible`, `opacity`… One field per call; several fields = several batch entries.
- `variable.list` returns every variable with both mode values — 5–12 KB, and it can **truncate mid-array**. Read it once, keep what you got, and bind by role from the names you have. Re-reading to reach the last few names costs the whole list again.

## Text styles

```jsonc
{ "command": "style.list", "params": {} }
{ "command": "style.apply", "params": { "ids": [13,14,15], "style": "body-lg" } }
{ "command": "style.create", "params": { "type": "text", "name": "h2", "from": <specimenNodeId> } }
```

- `style.apply` on a text layer may change `letterSpacing` (a style carries its own tracking). If the FIX also says "drop letterSpacing 4", expect the style's value, not 0 — report the value it landed on.
- Applying a style that carries weight 700 to a heading can leave a `type.weight` finding behind. That finding is a consequence of the FIX, not a defect you introduced: name it.

## Batch

```jsonc
{ "command": "command.batch", "params": {
  "label": "reradius + bind",
  "commands": [
    { "command": "node.set", "params": { "ids": [3], "cornerRadius": 8 } },
    { "command": "variable.bind", "params": { "ids": [3], "field": "fill", "variable": "HB/Color/bg-canvas" }, "as": "bind3" }
  ]
} }
```

- One undo step per batch. `label` is what the undo history shows — name it after the FIX group.
- `as` names a result so a later command in the same batch can use it.
- `onError` exists; leave it out. A silent partial batch is harder to repair than a failed one.

## Audit

```jsonc
{ "command": "design.audit",  "params": { "ids": [2], "preset": "strict" } }
{ "command": "design.assert", "params": { "ids": [2], "preset": "strict", "failOn": "medium", "minScore": 80 } }
{ "command": "design.configure", "params": { "preset": "strict", "grid": 4, "radii": [0,4,8,12,16,24,999] } }
```

- Use `ids`, not `scope:"page"`. A write to a master makes `_components` the current page; a page-scoped audit then grades the masters and reports findings that do not belong to the screen. With `ids` the answer says `"scope":"selection"` — that is the ids form.
- `design.assert` **throws** on failure. Catch it; a throw is evidence, not a finding.
- `design.fix` is not part of a revision. The FIX block is the fix list.
