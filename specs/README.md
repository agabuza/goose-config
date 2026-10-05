# Specs

The specification corpus for `agabuza/goose-config`. Read through
`libexec/gsp-spec-index` (`gsp spec ...` / `gsp reading ...`), never by
scanning line ranges by hand.

## 1. What this is

This repository is the shareable Goose configuration: `bin/gsp`, recipes,
`config.yaml`, and the sync tooling that keeps an installed
`~/.config/goose` and this repo in step. It is not the storefront project
that `bin/gsp` orchestrates against — that project's specifications live
in `agabuza/ensans-storefront` under ENS-WORKFLOW-001, and this corpus does
not feed `bin/gsp`'s `constitution_text()` (which reads `$GSP_MAIN`, the
storefront checkout, by default). This corpus governs changes to the
orchestrator's own code.

## 2. Document map

| ID | Status | Version |
|---|---|---|
| ENS-GSP-HARD-001 | Proposed — blocked by FR-027 | 1.0.1 |
| ENS-GSP-TELE-001 | Proposed — OD-GSP-TELE-001-001 accepted | 1.0.4 |
| ENS-GSP-CALIB-001 | Proposed — OD-GSP-CALIB-001-001 open | 1.0.1 |
| ENS-GSP-INSTALL-001 | Proposed — owner question open | 1.0.1 |

`ENS-GSP-HARD-001`: `specs/GSP_HARDENING_PHASE0_SPECIFICATION.md`.
`ENS-GSP-TELE-001`: `specs/GSP_TELEMETRY_MODEL_REGISTRY_SPECIFICATION.md` —
a `libexec/models.json` model registry and a decision-grade `gsp usage`
(costs, tiers, width-safe columns, per-role stats).
`ENS-GSP-CALIB-001`: `specs/GSP_CALIBRATED_TURN_CAPS_SPECIFICATION.md` —
per-role `--max-turns` caps that track each role's own recent traffic
instead of ENS-GSP-HARD-001's fixed floors alone, and a capped review
round that marks itself PARTIAL instead of claiming READY.
`ENS-GSP-INSTALL-001`: `specs/GSP_INSTALL_DRIFT_SPECIFICATION.md` — a
provenance stamp and drift banner so a merged goose-config PR that
nobody has installed is visible at `gsp` command start, plus an
`install` that actually copies every helper `gsp` needs.

## 3. House rules

The constitution `gsp` passes to every role working in this repository:

1. The gate is `bash tests/run`. In addition, every recipe under
   `recipes/` must parse as YAML, no line added or modified by a change
   may exceed 80 columns, and no file's execute mode may change unless
   the change explicitly adds a new executable script. There is no pnpm
   and no Node project here, and `gsp gates` (which targets pnpm in the
   separate `GSP_MAIN` checkout) does not apply to this repo.
2. Bash stays `set -euo pipefail`-clean. New logic that needs real data
   structures (parsing, comparison, anything beyond string/line
   plumbing) goes into Python under `libexec/`, with a test for it under
   `tests/`.
3. Every recipe a change touches bumps its own `version:` field.
4. No secrets, keys or tokens are committed. The `.gitignore` rules
   stand; extend them if a new local-only path appears, never narrow
   them.
5. Nothing merges without the owner. ENS-WORKFLOW-001 §5 (the
   reviewer/fixer merge gate) applies here exactly as it does in the
   storefront repo: this corpus produces PRs to be read and merged by a
   human, never by an agent.
6. Behaviour visible to the storefront workflow (ENS-WORKFLOW-001, in
   `agabuza/ensans-storefront`) is out of scope for specifications in
   this repository. A change here may harden how `gsp` runs that
   workflow; it may not redefine the workflow itself.

## 8. Register

| ID | Status | Version | Notes |
|---|---|---|---|
| ENS-GSP-HARD-001 | Proposed — FR-027 blocked | 1.0.1 | Phase 0 hardening. |
| ENS-GSP-TELE-001 | Proposed — OD accepted | 1.0.4 | Registry, `usage`. |
| ENS-GSP-CALIB-001 | Proposed — OD open | 1.0.1 | Calibrated turn caps. |
| ENS-GSP-INSTALL-001 | Proposed — owner question | 1.0.1 | Install drift (#65). |

| Decision | Status | Scope | Notes |
|---|---|---|---|
| OD-GSP-HARD-001-001 | Proposed | ENS-GSP-HARD-001 FR-005 | Timeout defaults. |
| OD-GSP-TELE-001-001 | Accepted | ENS-GSP-TELE-001 FR-014 | Cost-known def. |
| OD-GSP-CALIB-001-001 | Proposed | ENS-GSP-CALIB-001 §6 | Capped-rate target. |
| Owner | Open | ENS-GSP-INSTALL-001 | Confirm drafting instruction. |

- **OD-GSP-HARD-001-001** — title: Confirm FR-005 timeout defaults;
  status: proposed; decided_by: owner; date: 2026-09-30; scope:
  ENS-GSP-HARD-001 FR-005; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects the proposed timeout defaults. This record
  blocks implementation under FR-027.
- **OD-GSP-TELE-001-001** — title: Confirm "known cost" excludes a
  registry-computed estimate; status: accepted; decided_by: owner;
  date: 2026-10-01; scope: ENS-GSP-TELE-001 FR-014; supersedes: none;
  ruling: `usage_ledger.cost IS NOT NULL` is the sole definition of
  "known cost"; a `libexec/models.json` rate may be displayed, labelled
  as an estimate, but is never counted toward cost coverage;
  revisit_when: `gsp usage` ever derives a cost from a registry rate
  instead of `usage_ledger.cost`. No longer blocks MERGE of the
  implementing PR (ENS-GSP-TELE-001 §7 item 9).
- **Owner** — 2026-10-05: confirm the stated 2026-10-01/2026-10-05
  instruction allowing implementation drafting before this spec merges;
  default kept: drafting MAY begin, but MERGE remains subject to house
  rule 5.
- **OD-GSP-CALIB-001-001** — title: Confirm the success-metric target
  capped-rate; status: proposed; decided_by: owner; date: 2026-10-05;
  scope: ENS-GSP-CALIB-001 §6; supersedes: none; proposal: <=10%
  combined Spec Reviewer + PR Reviewer capped-rate over a comparable
  7-day window after install, down from the 32.4% baseline measured
  2026-09-28..10-05; revisit_when: the owner confirms, raises, or
  lowers this target. Blocks MERGE of the implementing PR only
  (ENS-GSP-CALIB-001 §7 item 9), never its drafting, per the owner's
  2026-10-05 standing instruction.
