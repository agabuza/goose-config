# Install

This repository contains the shareable portion of `~/.config/goose`:
`config.yaml`, `permission.yaml`, active recipes, the DashScope custom-provider
definition, and the operational README.
The repository also tracks the automatic token-retrospective recipe and the
context/token-efficiency implementation note.

It intentionally excludes authentication tokens, session history, installed app
data, environment files, and local backup copies. Set required credentials (for
example `DASHSCOPE_API_KEY`) in your shell or secrets manager; never add them to
this repository.

To install into a fresh Goose setup, clone this repository and copy its tracked
files into `~/.config/goose`. Preserve any existing authentication material in
`~/.config/goose/chatgpt_codex/`.

The orchestrator **is** part of this repository since 2026-09-22, because
`ENS-WORKFLOW-001` (the delivery workflow of `agabuza/ensans-storefront`)
names its commands step by step. The commands below are generated from, and
must match exactly, `install-manifest.txt` (ENS-GSP-INSTALL-001 FR-008): the
same files, the same modes, the same destinations. A single
`sync-goose-config --install` performs all of them, so once a goose-config
PR merges, running that install is the next step in this project's own merge
flow:

```bash
install -Dm755 bin/gsp ~/.local/bin/gsp
install -Dm755 libexec/gsp-amendment ~/.local/libexec/gsp-amendment
install -Dm755 libexec/gsp-asbuilt ~/.local/libexec/gsp-asbuilt
install -Dm755 libexec/gsp-authors ~/.local/libexec/gsp-authors
install -Dm755 libexec/gsp-calibration ~/.local/libexec/gsp-calibration
install -Dm755 libexec/gsp-case ~/.local/libexec/gsp-case
install -Dm755 libexec/gsp-circuit ~/.local/libexec/gsp-circuit
install -Dm755 libexec/gsp-clean ~/.local/libexec/gsp-clean
install -Dm755 libexec/gsp-cockpit ~/.local/libexec/gsp-cockpit
install -Dm755 libexec/gsp-decide ~/.local/libexec/gsp-decide
install -Dm755 libexec/gsp-doctor ~/.local/libexec/gsp-doctor
install -Dm755 libexec/gsp-drift ~/.local/libexec/gsp-drift
install -Dm755 libexec/gsp-freeze ~/.local/libexec/gsp-freeze
install -Dm755 libexec/gsp-kill-class ~/.local/libexec/gsp-kill-class
install -Dm755 libexec/gsp-metrics ~/.local/libexec/gsp-metrics
install -Dm755 libexec/gsp-models ~/.local/libexec/gsp-models
install -Dm755 libexec/gsp-observe ~/.local/libexec/gsp-observe
install -Dm755 libexec/gsp-owner ~/.local/libexec/gsp-owner
install -Dm755 libexec/gsp-quota ~/.local/libexec/gsp-quota
install -Dm755 libexec/gsp-receipts ~/.local/libexec/gsp-receipts
install -Dm755 libexec/gsp-recipe-lint ~/.local/libexec/gsp-recipe-lint
install -Dm755 libexec/gsp-recipe-sync ~/.local/libexec/gsp-recipe-sync
install -Dm755 libexec/gsp-retro-ledger ~/.local/libexec/gsp-retro-ledger
install -Dm755 libexec/gsp-review-io ~/.local/libexec/gsp-review-io
install -Dm755 libexec/gsp-skeptic ~/.local/libexec/gsp-skeptic
install -Dm755 libexec/gsp-spec-index ~/.local/libexec/gsp-spec-index  # py3.9+
install -Dm755 libexec/gsp-status-prs ~/.local/libexec/gsp-status-prs
install -Dm755 libexec/gsp-telemetry ~/.local/libexec/gsp-telemetry
install -Dm755 libexec/gsp-tokens ~/.local/libexec/gsp-tokens
install -Dm755 libexec/gsp-usage ~/.local/libexec/gsp-usage
install -Dm755 libexec/gsp-verdict ~/.local/libexec/gsp-verdict
install -Dm644 libexec/metrics-thresholds.yaml \
  ~/.local/libexec/metrics-thresholds.yaml
install -Dm644 libexec/models.json ~/.local/libexec/models.json
install -Dm644 skills/gsp-operator/SKILL.md \
  ~/.claude/skills/gsp-operator/SKILL.md
install -Dm644 skills/gsp-operator/references/env-goose-config.md \
  ~/.claude/skills/gsp-operator/references/env-goose-config.md
install -Dm644 skills/gsp-operator/references/env-storefront.md \
  ~/.claude/skills/gsp-operator/references/env-storefront.md
install -Dm644 skills/gsp-operator/references/gotchas.md \
  ~/.claude/skills/gsp-operator/references/gotchas.md
install -Dm644 skills/gsp-operator/references/launch-and-wait.md \
  ~/.claude/skills/gsp-operator/references/launch-and-wait.md
install -Dm644 skills/gsp-operator/references/pointers.md \
  ~/.claude/skills/gsp-operator/references/pointers.md
install -Dm644 skills/gsp-operator/references/quota.md \
  ~/.claude/skills/gsp-operator/references/quota.md
install -Dm644 skills/gsp-operator/references/upstream-brainstorm.md \
  ~/.claude/skills/gsp-operator/references/upstream-brainstorm.md
install -Dm755 skills/gsp-operator/scripts/launch \
  ~/.claude/skills/gsp-operator/scripts/launch
install -Dm755 skills/gsp-operator/scripts/merge-gate \
  ~/.claude/skills/gsp-operator/scripts/merge-gate
install -Dm755 skills/gsp-operator/scripts/state-regen \
  ~/.claude/skills/gsp-operator/scripts/state-regen
install -Dm644 recipes/PROSE_RULE.md \
  ~/.config/goose/recipes/PROSE_RULE.md
install -Dm644 recipes/SEVERITY_RUBRIC.md \
  ~/.config/goose/recipes/SEVERITY_RUBRIC.md
install -Dm644 recipes/schemas/review-response.schema.json \
  ~/.config/goose/recipes/schemas/review-response.schema.json
install -Dm644 recipes/templates/spec-skeleton.md \
  ~/.config/goose/recipes/templates/spec-skeleton.md
```

The `skills/gsp-operator/*` lines install the Claude Code operator
skill (ENS-GSP-SKILL-001 FR-016). It is user-level, so it is directory
independent: one copy under `~/.claude/skills/gsp-operator/` serves a
session started in any checkout. `sync-goose-config --check` reports a
hand-edited or absent installed skill file as a drift row like any
other manifest path (FR-018), and `--install` is the only thing that
writes there. A destination too long for 80 columns is written as a
shell continuation; the generated block and the manifest still have to
agree line for line.

The one `recipes/` line installs the house skeleton every drafting
recipe is handed (ENS-GSP-SPECQ-001 FR-007). It is the fourth and only
destination family rooted at `~/.config/goose` rather than at
`~/.local` or `~/.claude`, because `bin/gsp` resolves the skeleton from
the installed recipe directory `GOOSE_RECIPE_PATH` selects, and the
installed `gsp` has no repository beside it. `--check` reports a
missing or hand-edited installed skeleton as a drift row like any other
manifest path; the export direction still copies `*.yaml` only, so the
installed copy can never overwrite the authored one.

The `recipes/schemas/` line installs the canonical review-response
schema (ENS-GSP-VERD-001 FR-001). It is in the same destination family
and for the same reason: FR-018 generates a stripped `claude-acp`
rung's in-prompt shape statement from this document at strip time, so
the installed `gsp` has to be able to read it with no repository
beside it. The export direction copies `*.yaml` only, so the authored
copy stays the only one anyone edits.

The one `*.yaml` line installs the checked-in guardrail thresholds
(ENS-GSP-METRICS-001 FR-019). It is data, not a script, so it installs
644: FR-021 adds `*.yaml` to the mode rule's 644 class alongside `*.md`
and `*.json`, which is a one-clause amendment to ENS-GSP-INSTALL-001
FR-001 and adds no destination family, because `libexec/<name>` already
reaches it. `gsp metrics check` reads the installed copy and refuses to
exit 0 when it is missing, so a forgotten manifest line is a loud
failure rather than a check that passes with no rules.

`gsp-spec-index` is the deterministic spec index (2026-09-23): `gsp index`,
`gsp spec get`, `gsp decision status` and the resolved `reading` a review round
is handed all go through it. Run `tests/run` after installing to prove the
binaries agree.

`gsp` reads `DASHSCOPE_API_KEY` from the environment; Codex and Claude use
their own logins. `gsl` remains a
local convenience outside this export.