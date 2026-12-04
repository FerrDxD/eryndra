# eryndra

**A revision operator.** When a FigCraft design already has an audit's numbered
`FIX` block, eryndra applies it — and nothing else.

The operator exists because applying a fix list by hand drifts: the builder both
executes and re-decides, and taste quietly replaces the auditor's judgement.
Eryndra's contract is fidelity — every item ends `DONE`, `PARTIAL`, or `REFUSED`
with a reason, and wording the engine cannot execute is quoted, never paraphrased.

What makes it fast is what it refuses to do: **zero discovery cost.** The command
shapes live in `references/commands.md`, so a revision spends no calls reading a
catalogue, and no calls probing whether a shape can hold children.

<p align="center">
  <img src="assets/eryndra-banner.jpg" alt="Eryndra - Revision Operator" width="100%">
</p>

| File | Goes to | What it is |
|---|---|---|
| `skills/eryndra/SKILL.md` | `<config>/skills/eryndra/SKILL.md` | The skill: six hard rules, engine laws, procedure, budget, report |
| `skills/eryndra/references/commands.md` | `…/references/commands.md` | Every command shape, the tool-vs-command split, the keys that are not fields |
| `skills/eryndra/references/patterns.md` | `…/references/patterns.md` | Seven patterns (A–G) for the structural rebuilds a FIX block names |
| `agents/agetha.md` | `<config>/agents/agetha.md` | The revision agent profile |

## Install

### Any agent — the skill

```bash
npx skills add FerrDxD/eryndra             # install the skill
npx skills add FerrDxD/eryndra --list      # inspect before installing
npx skills add FerrDxD/eryndra -a codex    # target one agent
```

The CLI copies the whole skill folder, so `references/` travels with `SKILL.md`.

> **Heads up:** `npx skills add` installs the skill only. The `agents/agetha.md`
> revision profile travels with the OpenCode bundled installer below and the Claude
> Code plugin route — on Codex, Gemini CLI, and Cursor you get the skill without
> Agetha.

### Agetha alone

```bash
npx . --agent-only          # or: node bin/install.js --agent-only
```

Installs `agents/agetha.md` only, with the same rules: refuses to overwrite (exit
`2`, then `--force` with a `.bak`), and `--verify` / `--uninstall` work on that scope.

### OpenCode — bundled installer

```bash
npx .                       # or: node bin/install.js
```

Installs the skill **and** the Agetha agent into an OpenCode config directory.
Flags: `--force`, `--verify`, `--uninstall`, `--agent-only`, `--dest <dir>`.

Destination: `$OPENCODE_CONFIG_DIR`, else `$XDG_CONFIG_HOME/opencode`, else
`~/.config/opencode` — the same layout on Windows and Unix. OpenCode picks skills up
live; a new agent may need `/reload`.

### Claude Code — native plugin

```
/plugin install eryndra@eryndra
```

`.claude-plugin/plugin.json` declares both the skill and the agent.

## Manual install

Copy `skills/eryndra/` into the skills directory your agent reads:

| Agent | Path |
|---|---|
| OpenCode | `~/.config/opencode/skills/eryndra/` |
| Codex | `~/.agents/skills/eryndra/` (or repo `.agents/skills/`) |
| Gemini CLI | `~/.gemini/skills/eryndra/` or `~/.agents/skills/eryndra/` (or workspace `.gemini/skills/`, `.agents/skills/`) |
| Claude Code | `~/.claude/skills/eryndra/` |

For any other agent, prefer `npx skills add` — it knows the right path.

## Requirements

- Node ≥ 22.20 for `npx skills`; Node ≥ 16 for the bundled installer.
- The skill installs without FigCraft, but applying a FIX block needs it: the
  FigCraft desktop app with its MCP server (127.0.0.1:7979 by default).
- Agetha has `edit` and `shell` denied — all work goes through FigCraft MCP.

## What the skill contains

- **The six hard rules** — no FIX block no work; never discover a node the FIX
  names; every item gets a verdict; never repair what the FIX did not name (with
  three exceptions); never ship content you made invisible; one audit and one
  screenshot at the end.
- **Engine laws, already paid for** — rectangles are sealed leaves; `node.get` is
  not `get_node`; `design.assert` fails by throwing; `object.moveToPage` takes a
  page id; `createSet` leaves three artifacts; pin the document on every call.
- **Seven patterns (A–G)** — wrap a rect, flatten to a stack, bullet rows, badge in
  a card, a variant set from rects, bind + style in one batch, collapse type.
- **A call budget** — ≤ 20 calls and one fix round for mechanical work, ≤ 26 and two
  rounds for a structural rebuild; a run that needs more is reading, not applying.
- **A bounded report** — ≤ 25 lines, with the `ADDED` and `LEFT ALONE` lines that
  keep the decision traceable.

## Repository layout

```
skills/eryndra/SKILL.md        the skill
skills/eryndra/references/     commands · patterns
agents/agetha.md               the revision agent (OpenCode + Claude Code plugin)
bin/install.js                 OpenCode installer (no dependencies)
plugin.json                    agent-plugin manifest
.claude-plugin/                Claude Code plugin + marketplace
.codex-plugin/                 Codex plugin manifest
.agents/plugins/               Codex marketplace registration
```

## Verify an install

```bash
node bin/install.js --verify
```

Prints `OK`/`DIFFERS`/`MISSING` per file with a short hash, and exits `1` if
anything is out of sync.

## License

Apache 2.0. See `LICENSE`.