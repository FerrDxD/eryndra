# Contributing to eryndra

Thanks for helping. This is a small repo with a few coupled surfaces: the portable
skill, its two references, the Agetha agent, the OpenCode installer, and install
manifests for other hosts. A change in one usually needs a matching change in
another.

## Before you start

- Node.js ≥ 16 for `bin/install.js`; Node.js ≥ 22.20 for `npx skills`.
- No dependencies, no build step, no network access at runtime.
- Work from a clone; keep `main` as the default branch.
- **Commit identity:** let the global git config apply
  (`FerrDxD <kaptengaming67@gmail.com>`). Do not set a repo-local `user.name` /
  `user.email` — commits made with an unlinked email are not attributed to the
  GitHub account and disappear from the contributors list.
- **Do not run `bin/install.js` before `package.json` exists** in the repo root.
  Without it, Node resolves the nearest `package.json` above it; when that file has
  `"type": "module"` the installer is loaded as an ES module and dies with
  `ReferenceError: require is not defined`. The repo's own `package.json` is what
  pins CommonJS.
- **Never edit a payload file through PowerShell.** Windows PowerShell 5.1 reads and
  writes non-ASCII as ANSI: it adds a BOM that breaks the installer's shebang and
  double-encodes em-dashes into `â€"`. Use a byte-safe copy (`Copy-Item`, or Python
  with `encoding="utf-8", newline=""`), then verify with Python — the console
  renders the same bytes as garbage.

## Where things live

| Path | Change it when |
|---|---|
| `skills/eryndra/SKILL.md` | Hard rules, engine laws, procedure, call budget, DoD. Source of truth. |
| `skills/eryndra/references/commands.md` | Command shapes, the tool-vs-command split, traps. |
| `skills/eryndra/references/patterns.md` | The structural patterns a FIX block names. |
| `agents/agetha.md` | The OpenCode revision agent profile (read-only at the shell level). |
| `bin/install.js` | Installer behaviour or its `SKILL_PAYLOAD` / `AGENT_PAYLOAD` lists. |
| `.claude-plugin/` | Claude Code marketplace + plugin manifests. |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin + marketplace manifests. |
| `plugin.json` | Root plugin manifest for other plugin hosts. |
| `package.json` | npm metadata, `files`, version. |
| `README.md` | User-facing install instructions. |

## Skill authoring rules

- `SKILL.md` must keep valid YAML frontmatter. `name` matches the folder name;
  `description` is 1–1024 characters and is a **pure trigger**: it starts with
  "Use when…" and never summarizes the skill's workflow, because an agent that
  reads a workflow summary follows it instead of reading the skill.
- If `description` spans lines, use a folded scalar (`>-`). An unquoted
  `description: … drifting: into a redesign …` is a YAML parse error and
  `npx skills add` skips the skill entirely.
- Keep the skill host-neutral: host packaging belongs in manifests or the installer.
- Keep `SKILL.md` under ~500 lines; move detail into `references/`, one level deep.
- Follow the existing style: imperative steps, hard rules and rationalizations, and
  an evidence-based verification section.
- Every engine law in `references/commands.md` cost a real agent real calls. Add one
  only with the observation that produced it, and a correction to a law is a changelog
  entry, not a silent edit — the doc's authority is that it was verified.
- When adding or removing a file under `skills/eryndra/`, update all three:
  `SKILL_PAYLOAD` in `bin/install.js`, `files` in `package.json`, and the repository
  layout block in `README.md`.

## Versioning

Bump in lockstep when skill content or install behaviour changes:

- `package.json` → `version`
- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`
- `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`
- `plugin.json`
- `skills/eryndra/SKILL.md` → `metadata.version`

## Checks before opening a PR

```bash
npm test                                   # installer dry-run
node bin/install.js --verify --dest <temp> # installed files match the package
node bin/install.js --agent-only --dry-run # agent-only scope still works
npx skills add . --list                    # discoverable by the skills CLI
npm pack --dry-run                         # manifests + skill are in the package
git diff --check                           # no whitespace errors
```

Also parse every JSON manifest, keep `SKILL.md` frontmatter valid, and confirm the
installer's payload list matches the files on disk. No generated files or secrets
(`node_modules/`, `.smoke*/`, `*.bak`, `__pycache__/`, `*.pyc`, `skills-lock.json`, `.env`).

## Commits and PRs

- Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`,
  `perf:`. One logical change per commit.
- Do not rewrite or force-push `main` without explicit approval.
- In the PR description, name the install surface affected (universal skills CLI,
  Codex, Gemini CLI, Claude Code, OpenCode) and the checks you ran.

## License

By contributing you agree that your changes are licensed under Apache 2.0. See
`LICENSE`.