[English](../en/README.md) | [한국어](../ko/README.md)

# claude-harness-builder

An interactive wizard plugin for [Claude Code](https://code.claude.com) that **builds a
harness in your project**: settings.json permission presets, a CLAUDE.md rules skeleton,
enforcement hooks generated from ready-made templates, and custom slash commands created
from your own description.

Invoke `/claude-harness-builder:wizard` — or just ask *"set up a harness for this
project"* — and a 6-step wizard walks you through every layer, confirming before each
write.

## What it builds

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

## Safety principles

Every artifact the wizard generates follows a fixed set of rules
(see [`skills/wizard/references/artifact-rules.md`](../../skills/wizard/references/artifact-rules.md)):

- **Confirm before write** — nothing is written without showing the exact content/diff first
- **Merge, never clobber** — existing settings.json / CLAUDE.md content is preserved
- **Kill switch** — every generated hook has a `HARNESS_DISABLE_*` env-var escape hatch
- **Fail-open vs fail-closed** — convenience hooks degrade silently; enforcement hooks never silently allow
- **Stop-hook re-entry guard** — generated Stop gates cannot deadlock a session; StopFailure only warns
- **Shell-bypass coverage** — file-protection rules also block the equivalent shell redirects
- **Paired enforcement** — every hook red line is proposed together with its `permissions.deny` backstop
- **Resumable** — progress is saved to `.claude/.harness-builder-state.json`; interrupted runs resume, re-runs are idempotent

## Installation

```shell
/plugin marketplace add cawcaw253/claude-harness-builder
/plugin install claude-harness-builder@cawcaw253
```

Then run:

```shell
/claude-harness-builder:wizard
```

### Use without installing as a plugin

The skill is self-contained — you can copy it straight into a project (or your home
directory) instead:

```shell
# one project only → /harness-builder
cp -r skills/wizard /path/to/project/.claude/skills/harness-builder

# every project → /harness-builder
cp -r skills/wizard ~/.claude/skills/harness-builder
```

The command name comes from the directory name, so the copy above is invoked as
`/harness-builder`.

## Structure

```
claude-harness-builder/
├── .claude-plugin/
│   ├── plugin.json               # Plugin manifest
│   └── marketplace.json          # Marketplace catalog (this repo is its own marketplace)
├── docs/
│   ├── en/                       # English documentation
│   │   └── README.md
│   └── ko/                       # Korean documentation
│       └── README.md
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

## Local testing / validation

```shell
claude plugin validate .
/plugin marketplace add ./claude-harness-builder
```

## Updates

The plugin is versioned with the `version` field in `.claude-plugin/plugin.json`
(semver). Commits pushed without a version bump are not delivered to users — a release
happens when the version string changes. Refresh with
`/plugin marketplace update cawcaw253`.

## Related

- [cawcaw253/claude-plugins](https://github.com/cawcaw253/claude-plugins) — the
  `harness-plugin` there *explains* the harness (agentic loop, settings scopes, hooks,
  rules, commands, workflows, memory); this plugin *builds* one. They are independent —
  neither requires the other.

## References

- Hooks: https://code.claude.com/docs/en/hooks
- Settings: https://code.claude.com/docs/en/settings
- Skills: https://code.claude.com/docs/en/skills
- Plugins: https://code.claude.com/docs/en/plugins
- Marketplaces: https://code.claude.com/docs/en/plugin-marketplaces

## License

MIT
