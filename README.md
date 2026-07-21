<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-brightgreen.svg" alt="Version">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">
  <img src="https://img.shields.io/badge/Mode-Interactive_Wizard-green.svg" alt="Interactive Wizard">
</p>

# claude-harness-builder

**English** | [한국어](README_KO.md)

Try asking Claude Code:

```
Set up a harness for this project
Make sure Claude can never read or write .env and certificate files
Don't let the turn end until the tests actually pass
Keep an audit log of every file edit Claude makes
```

claude-harness-builder is an interactive wizard plugin that answers these requests
by building a harness out of **Claude Code's native features — not mere prompts**.

Writing "don't do X" in CLAUDE.md or a skill only expresses a hope that the model
remembers and complies — it gets lost as context grows, and nothing is enforced.
This wizard leans on the native mechanisms Claude Code provides:

- **hooks** — inspect, block, and record every tool call with deterministic scripts (independent of the model's intent)
- **permissions** — the hard `allow`/`ask`/`deny` wall at the settings layer (holds even when a hook is bypassed)
- **custom commands** — slash commands that lock side-effectful procedures to user-only invocation
- **CLAUDE.md rules** — the guidance layer paired with the enforcement layers above

The result is a harness enforced by **structure, not rules**. A 6-step wizard walks
you through each layer, turns policies you describe in natural language into real
hook scripts and settings, and applies every write only after a diff confirmation.

## Key features

- **Interactive 6-step wizard** — scope → permissions → rules → hooks → commands →
  summary; every step driven by checkboxes/choices and every write applied only
  after a diff confirmation
- **7 hook events covered** — SessionStart, UserPromptSubmit, PermissionRequest,
  PreToolUse, PostToolUse, Stop/StopFailure, SessionEnd — each with a proven
  template and 2–3 canned policies
- **Natural language → hook** — describe the policy you want and it becomes a
  script, with the safety scaffolding (kill switch, re-entry guard,
  fail-open/closed) kept intact
- **Merge-first, resumable** — existing settings.json/CLAUDE.md are merged, never
  clobbered; progress is saved so interrupted runs resume and re-runs are idempotent

## Workflow

```
Step 0: Intro — agentic-loop diagram and intervention points
    ↓
Step 1: Scope (project / local / user)
    ↓
Step 2: settings.json — merge permission presets
    ↓
Step 3: CLAUDE.md — generate a rules skeleton
    ↓
Step 4: Hooks — checkbox selection, then per-hook step-by-step setup
    ↓
Step 5: Commands — learn by example, generate from description
    ↓
Step 6: Summary — verification checklist · kill switches · rollback
```

| Step | Phase | What it does |
|------|-------|--------------|
| 0 | Intro | Shows the agentic-loop diagram and where each hook event intervenes |
| 1 | Scope | Choose where the harness lives (project / local / user) |
| 2 | Settings | Permission presets (deny secrets, deny destructive bash, allow dev commands, ask before network) merged into settings.json |
| 3 | CLAUDE.md | Rules skeleton generated from repo evidence, appended under markers |
| 4 | Hooks | Checkbox selection over 7 hook events, then per-hook step-by-step: explain → example → pick or describe a policy → confirm → apply |
| 5 | Commands | Explains custom commands with a `/commit`-style example, then generates commands from your description |
| 6 | Summary | Applied-files table, verification checklist, kill switches, rollback |

### The agentic loop and its intervention points

The wizard is organized around where Claude Code lets you intervene:

- **SessionStart / UserPromptSubmit** — inject context before the loop runs
- **PermissionRequest / PreToolUse / PostToolUse** — inspect, block, or audit every tool call
- **Stop / StopFailure** — gate the end of a turn ("did tests actually pass?")
- **SessionEnd** — cleanup when the session closes

Plus the two cross-cutting layers that are not events: **permissions**
(`allow`/`ask`/`deny` — the hard fail-safe wall) and **CLAUDE.md rules** (which guide the
model before hooks must act). The wizard builds them in that order on purpose: rules
guide, permissions gate, hooks enforce.

## Installation

### Via marketplace

```shell
/plugin marketplace add cawcaw253/claude-harness-builder
/plugin install claude-harness-builder@cawcaw253
```

### Direct installation as a skill

The skill is self-contained — you can copy it straight into a project (or your home
directory) without installing the plugin:

```shell
# one project only → /harness-builder
cp -r skills/wizard /path/to/project/.claude/skills/harness-builder

# every project → /harness-builder
cp -r skills/wizard ~/.claude/skills/harness-builder
```

The command name comes from the directory name, so the copy above is invoked as
`/harness-builder`.

## Usage

Trigger in Claude Code with prompts like:

```
/claude-harness-builder:wizard
Set up a harness for this project
Add guardrails to this repo
Configure settings.json permissions and hooks
```

You can also jump straight to a phase:

```
/claude-harness-builder:wizard hooks       # jump to the hooks phase
/claude-harness-builder:wizard settings    # permissions only
```

## Try these prompts

Copy any prompt below into Claude Code after installing:

**Team-shared guardrails**
```
Set up a harness for this project. The whole team should share it, so use
project scope, with secret-file protection and destructive-command blocking
as the baseline.
```

**Just secret protection, fast**
```
/claude-harness-builder:wizard hooks
Make sure Claude can never read or write .env and certificate files.
Shell-redirect bypasses need to be blocked too.
```

**Test gate**
```
Create a Stop gate that verifies the tests actually pass when Claude says
it is done. If the tests are broken, the turn must not end.
```

**Audit log**
```
I want a JSONL audit log of every file edit and git command Claude runs.
Set it up as a PostToolUse hook.
```

## Safety principles

Every artifact the wizard generates follows a fixed set of rules
(see [`skills/wizard/references/artifact-rules.md`](skills/wizard/references/artifact-rules.md)):

- **Confirm before write** — nothing is written without showing the exact content/diff first
- **Merge, never clobber** — existing settings.json / CLAUDE.md content is preserved
- **Kill switch** — every generated hook has a `HARNESS_DISABLE_*` env-var escape hatch
- **Fail-open vs fail-closed** — convenience hooks degrade silently; enforcement hooks never silently allow
- **Stop-hook re-entry guard** — generated Stop gates cannot deadlock a session; StopFailure only warns
- **Shell-bypass coverage** — file-protection rules also block the equivalent shell redirects
- **Paired enforcement** — every hook red line is proposed together with its `permissions.deny` backstop
- **Resumable** — progress is saved to `.claude/.harness-builder-state.json`; interrupted runs resume, re-runs are idempotent

## Structure

```
claude-harness-builder/
├── .claude-plugin/
│   ├── plugin.json               # Plugin manifest
│   └── marketplace.json          # Marketplace catalog (this repo is its own marketplace)
├── README.md                     # English documentation (default)
├── README_KO.md                  # Korean documentation
└── skills/
    └── wizard/                   # /claude-harness-builder:wizard
        ├── SKILL.md              # Wizard orchestrator: contract, state protocol, phase dispatch
        ├── references/           # Per-phase playbooks, loaded on phase entry only
        │   ├── agentic-loop.md   # Step 0: loop diagram + three layers of intervention
        │   ├── phase-settings.md # Step 2: permission presets + merge algorithm
        │   ├── phase-claude-md.md# Step 3: CLAUDE.md skeleton + append-under-marker strategy
        │   ├── phase-hooks.md    # Step 4: checkbox call shape + per-hook protocol
        │   ├── hooks-catalog.md  # 7 hook events: role, canned policies, safe tests, pitfalls
        │   ├── artifact-rules.md # 12 generation rules every script must satisfy
        │   └── phase-commands.md # Step 5: teach-by-example + generate from description
        └── templates/
            └── hooks/            # Script templates with {{PLACEHOLDER}} substitution
                ├── session-start-context.sh
                ├── prompt-keyword-trigger.sh
                ├── pretooluse-guard.sh
                ├── pretooluse-rules.json
                ├── posttooluse-audit.sh
                └── stop-gate.sh  # Stop + StopFailure in one script
```

## Output

Files the wizard generates in the host project:

```
your-project/
├── .claude/
│   ├── settings.json             # permission presets + hook registrations (merged)
│   ├── hooks/                    # generated hook scripts (chmod +x)
│   │   ├── pretooluse-guard.sh
│   │   ├── pretooluse-rules.json
│   │   └── stop-gate.sh
│   ├── commands/                 # custom commands generated from your description
│   │   └── <your-command>.md
│   └── .harness-builder-state.json   # wizard progress (for resume)
└── CLAUDE.md                     # rules skeleton appended under markers
```

## Local testing / validation

```shell
claude plugin validate .
/plugin marketplace add ./claude-harness-builder
```

On every push/PR to main, CI validates the JSON manifests, the semver version,
the hook templates (syntax + shellcheck), and the plugin structure
(`claude plugin validate`).

## Updates

The plugin is versioned with the `version` field in `.claude-plugin/plugin.json`
(semver). Commits pushed without a version bump are not delivered to users — a release
happens when the version string changes. Refresh with
`/plugin marketplace update cawcaw253`.

## FAQ

<details>
<summary><b>Q1. I already have settings.json and CLAUDE.md — won't they get overwritten?</b></summary>

**A.** No. The wizard's core rule is "merge, never clobber". Permission arrays are
merged as a union that preserves existing entries, and CLAUDE.md is only appended
to inside a `<!-- harness-builder -->` marker block. Every write shows a diff and
asks for approval first, and if a file contains invalid JSON the wizard stops
without touching it.
</details>

<details>
<summary><b>Q2. What if a generated hook breaks my session — how do I turn it off?</b></summary>

**A.** There are three layers of escape hatches: ① a `HARNESS_DISABLE_*` env-var
kill switch per hook, ② `disableAllHooks: true` in `settings.local.json` to turn
everything off, ③ per-file rollback commands printed by the Step 6 summary. Stop
gates also always include the `stop_hook_active` re-entry guard, making deadlocks
structurally impossible.
</details>

<details>
<summary><b>Q3. Are hooks alone enough for security?</b></summary>

**A.** No. Hook matching is best-effort, so the wizard proposes every enforcement
policy **paired** with a `permissions.deny` rule — if a hook is bypassed, the
permission layer still holds. File-protection rules are generated to also block
shell-redirect bypasses (`echo x > .env`). This layered design is why Step 2
(permissions) comes before Step 4 (hooks).
</details>

## References

- Hooks: https://code.claude.com/docs/en/hooks
- Settings: https://code.claude.com/docs/en/settings
- Skills: https://code.claude.com/docs/en/skills
- Plugins: https://code.claude.com/docs/en/plugins
- Marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

## License

MIT
