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
| ENS-GSP-CALIB-001 | Proposed — OD-GSP-CALIB-001-001 accepted | 1.0.2 |
| ENS-GSP-CONT-001 | Proposed — both ODs accepted | 1.0.1 |
| ENS-GSP-VERD-001 | Proposed — merge blocked by OD-GSP-VERD-001-001 | 1.0.3 |
| ENS-GSP-HYG-001 | Proposed — merge blocked by four OD rows | 1.0.3 |
| ENS-GSP-PROV-001 | Proposed — merge blocked by one OD row | 1.0.3 |
| ENS-GSP-INSTALL-001 | Proposed — OD proposed | 1.0.3 |
| ENS-GSP-LADR-001 | Proposed — ADOPT accepted; builds on merge | 1.0.3 |
| ENS-GSP-AMEND-001 | Proposed | 1.0.4 |

`ENS-GSP-HARD-001`: `specs/GSP_HARDENING_PHASE0_SPECIFICATION.md`.
`ENS-GSP-TELE-001`: `specs/GSP_TELEMETRY_MODEL_REGISTRY_SPECIFICATION.md` —
a `libexec/models.json` model registry and a decision-grade `gsp usage`
(costs, tiers, width-safe columns, per-role stats).
`ENS-GSP-CALIB-001`: `specs/GSP_CALIBRATED_TURN_CAPS_SPECIFICATION.md` —
per-role `--max-turns` caps that track each role's own recent traffic
instead of ENS-GSP-HARD-001's fixed floors alone, and a capped review
round that marks itself PARTIAL instead of claiming READY.
`ENS-GSP-CONT-001`: `specs/GSP_REVIEW_LOOP_CONTINUITY_SPECIFICATION.md` — a
per-PR case file with stable finding ids, a persistent round cap, and a
review clone that fetches its base ref fresh every round.
`ENS-GSP-VERD-001`: `specs/GSP_STRUCTURED_VERDICTS_SPECIFICATION.md` — a
shared `response.json_schema` for pr-review, spec-review, spec-verify and
ready, so a round's verdict is read from validated JSON, never grepped from
prose, and the posted markdown is rendered from that same JSON.
`ENS-GSP-INSTALL-001`: `specs/GSP_INSTALL_DRIFT_SPECIFICATION.md` — a
provenance stamp and drift banner so a merged goose-config PR that
nobody has installed is visible at `gsp` command start, plus an
`install` that actually copies every helper `gsp` needs.
`ENS-GSP-HYG-001`: `specs/GSP_RECIPE_HYGIENE_SPECIFICATION.md` — deletes
six unreachable `*-dashscope` recipe forks, adds a `tests/run` recipe
lint, reorders `pr-review`/`spec-review` for a cache-friendly prefix, and
removes `config.yaml`'s provider-level fallback so `gsp`'s ladder is the
only routing authority.
`ENS-GSP-PROV-001`: `specs/GSP_PROVENANCE_CACHE_JANITOR_SPECIFICATION.md` —
`Spec-PR`/`Spec` provenance lines in every impl PR body, `gsp receipts`
rebuilt from GitHub by default, and `gsp clean --locks --states --ledgers`
for coordination litter.
`ENS-GSP-LADR-001`: `specs/GSP_LADDER_CORRECTNESS_SPECIFICATION.md` — read
before changing `goose_run` success classification, artifact post-conditions,
or `gsp probe`; it specifies error-only fallback and bounded parallel probing.
`ENS-GSP-AMEND-001`:
`specs/GSP_POST_READY_AMENDMENT_ROUNDS_SPECIFICATION.md` — a light,
STANDARD-tier AMENDMENT round for a PR whose last READY head (#52's
`ready_ack`) is an ancestor of its new head, escalating to a full round
on a large delta or a new file; `gsp decide <pr>` batches a PR's open
owner decisions into one packet.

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
| ENS-GSP-CALIB-001 | Proposed — OD accepted | 1.0.2 | Calibrated turn caps. |
| ENS-GSP-CONT-001 | Proposed — ODs accepted | 1.0.1 | Case file, cap. |
| ENS-GSP-VERD-001 | Proposed — OD blocks merge | 1.0.3 | JSON verdicts. |
| ENS-GSP-HYG-001 | Proposed — 4 ODs block merge | 1.0.3 | Dead forks, lint. |
| ENS-GSP-PROV-001 | Proposed — 1 OD blocks merge | 1.0.3 | Receipts, janitor. |
| ENS-GSP-INSTALL-001 | Proposed — OD proposed | 1.0.3 | Install drift (#65). |
| ENS-GSP-LADR-001 | Proposed — adopted | 1.0.3 | Error-only; probe cap. |
| ENS-GSP-AMEND-001 | Proposed | 1.0.4 | Post-READY amendment rounds. |

| Decision | Status | Scope | Notes |
|---|---|---|---|
| OD-GSP-HARD-001-001 | Proposed | ENS-GSP-HARD-001 FR-005 | Timeout defaults. |
| OD-GSP-TELE-001-001 | Accepted | ENS-GSP-TELE-001 FR-014 | Cost-known def. |
| OD-GSP-CALIB-001-001 | Accepted | ENS-GSP-CALIB-001 §6 | Capped-rate target. |
| OD-GSP-CONT-001-001 | Accepted | ENS-GSP-CONT-001 FR-012 | New-scope + cap. |
| OD-GSP-CONT-001-002 | Accepted | ENS-GSP-CONT-001 FR-004 | Agent wontfix. |
| OD-GSP-VERD-001-001 | Proposed | ENS-GSP-VERD-001 FR-007 | verify enum map. |
| OD-GSP-HYG-001-001 | Proposed | ENS-GSP-HYG-001 §3 | Reorder scope. |
| OD-GSP-HYG-001-002 | Proposed | ENS-GSP-HYG-001 FR-006 | Lint allowlist. |
| OD-GSP-HYG-001-003 | Proposed | ENS-GSP-HYG-001 FR-004 | Model-name rule. |
| OD-GSP-HYG-001-004 | Proposed | ENS-GSP-HYG-001 FR-001 | 7th orphan file. |
| OD-GSP-PROV-001-001 | Proposed | ENS-GSP-PROV-001 FR-007 | Roadmap line? |
| OD-GSP-INSTALL-001-001 | Proposed | ENS-GSP-INSTALL-001 §0 | Drafting gate. |
| ENS-GSP-LADR-001-ADOPT | Accepted | ENS-GSP-LADR-001 §0.4 | Owner adoption. |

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
- **OD-GSP-INSTALL-001-001** — title: Confirm the 2026-10-01/2026-10-05
  instruction allowing implementation drafting before this spec merges;
  status: proposed; decided_by: spec-author, under the owner's
  2026-10-01/2026-10-05 standing instructions; date: 2026-10-05; scope:
  ENS-GSP-INSTALL-001 §0; supersedes: none; ruling (kept default):
  drafting MAY begin under that instruction, but MERGE remains subject
  to house rule 5; revisit_when: the owner confirms, changes, or rejects
  the instruction.
- **OD-GSP-CALIB-001-001** — title: Confirm the success-metric target
  capped-rate; status: accepted; decided_by: owner; date: 2026-10-05;
  scope: ENS-GSP-CALIB-001 §6; supersedes: none; ruling: the target is
  <=10% combined Spec Reviewer + PR Reviewer capped-rate over a
  comparable 7-day window after install, down from the 32.4% baseline
  measured 2026-09-28..10-05; revisit_when: the first post-install
  measurement misses the target. No longer blocks MERGE of the
  implementing PR (ENS-GSP-CALIB-001 §7 item 9).
- **OD-GSP-CONT-001-001** — title: Does a new-scope finding count toward
  the round cap, or earn a grace round?; status: accepted; decided_by:
  owner; date: 2026-10-05; scope: ENS-GSP-CONT-001 FR-012; supersedes:
  none; ruling: a `new_scope: true` finding counts toward FR-010's
  round-cap total like any other open item (the interim default);
  revisit_when: the cap repeatedly stops PRs on late new-scope findings.
  No longer blocks MERGE of the implementing PR (ENS-GSP-CONT-001 §7
  item 10).
- **OD-GSP-CONT-001-002** — title: Can a reviewer-agent's acceptance alone
  close a disputed BLOCKER/MAJOR as `wontfix`?; status: accepted;
  decided_by: owner; date: 2026-10-05; scope: ENS-GSP-CONT-001 FR-004;
  supersedes: none; ruling: yes — the reviewer-agent's acceptance of a
  fixer's refusal is sufficient, alone, to set a BLOCKER/MAJOR finding to
  the terminal `wontfix` (the interim default, today's practice);
  revisit_when: issue #26's owner-state flow exists. No longer blocks
  MERGE of the implementing PR (ENS-GSP-CONT-001 §7 item 10).
- **OD-GSP-VERD-001-001** — title: Does `spec-verify`'s shared `verdict`
  field reuse READY/NOT READY, or keep its own CLEAN/DRIFT vocabulary?;
  status: proposed; decided_by: spec-author, under the orchestrator's
  2026-10-01 standing instruction to build the high-impact backlog without
  waiting on merge; date: 2026-10-01; scope: ENS-GSP-VERD-001 FR-007;
  supersedes: none; revisit_when: the owner confirms, changes, or rejects
  mapping `spec-verify`'s existing `CLEAN`/`DRIFT: <n>` verdict onto the
  shared `READY`/`NOT READY` enum (the interim default: `CLEAN` -> `READY`,
  any `DRIFTED`/`UNSUPPORTED` claim -> `NOT READY`, with the original
  per-claim vocabulary preserved unchanged inside `coverage[]`) rather than
  giving `spec-verify` its own enum at that field. This record blocks MERGE
  of the implementing PR only (ENS-GSP-VERD-001 §7 item 11); drafting and
  building it may proceed unblocked, per the standing instruction.
- **OD-GSP-HYG-001-001** — title: Does "review/author recipes" reach
  beyond pr-review and spec-review?; status: proposed; decided_by:
  spec-author, under the orchestrator's 2026-10-01 standing instruction to
  build the high-impact backlog without waiting on merge; date: 2026-10-01;
  scope: ENS-GSP-HYG-001 §3; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects scoping the cache-friendly reorder to
  `recipes/pr-review.yaml` and `recipes/spec-review.yaml` only (the interim
  default), leaving `spec-author.yaml` (already above the 85% target) and
  `pr-fix.yaml` (no baseline cache-read figure exists for it) for a future
  unit. This record blocks MERGE of the implementing PR only
  (ENS-GSP-HYG-001 §7 item 10); drafting and building it may proceed
  unblocked, per the standing instruction.
- **OD-GSP-HYG-001-002** — title: How much of the "no `{{ }}` before the
  final section" lint applies today?; status: proposed; decided_by:
  spec-author, under the orchestrator's 2026-10-01 standing instruction to
  build the high-impact backlog without waiting on merge; date: 2026-10-01;
  scope: ENS-GSP-HYG-001 FR-006; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects the interim fixed exception list
  (`impl.yaml`, `pr-fix.yaml`, `retro.yaml`, `spec-author.yaml`,
  `ui-check-code-aware.yaml`) that lets five pre-existing recipes keep an
  early `{{ }}` interpolation this lint would otherwise fail on
  introduction, versus requiring all five rewritten now. This record
  blocks MERGE of the implementing PR only (ENS-GSP-HYG-001 §7 item 10);
  drafting and building it may proceed unblocked, per the standing
  instruction.
- **OD-GSP-HYG-001-003** — title: What counts as "naming a model other
  than the pinned one"?; status: proposed; decided_by: spec-author, under
  the orchestrator's 2026-10-01 standing instruction to build the
  high-impact backlog without waiting on merge; date: 2026-10-01; scope:
  ENS-GSP-HYG-001 FR-004; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects the interim rule permitting a second model
  name only when led by `escalate(s/ing)`, `fallback`, or `override(s)` in
  the same sentence — the carve-out that lets `docs.yaml`, `pr-fix.yaml`,
  `spec-write.yaml` and `spec-draft.yaml` keep their existing, intentional
  escalation text. This record blocks MERGE of the implementing PR only
  (ENS-GSP-HYG-001 §7 item 10); drafting and building it may proceed
  unblocked, per the standing instruction.
- **OD-GSP-HYG-001-004** — title: Does `ui-check-code-aware.yaml` belong
  in this unit's deletion list?; status: proposed; decided_by: spec-author,
  under the orchestrator's 2026-10-01 standing instruction to build the
  high-impact backlog without waiting on merge; date: 2026-10-01; scope:
  ENS-GSP-HYG-001 FR-001; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects leaving this file in place (the interim
  default) despite it being unreachable from `bin/gsp` exactly like the
  six named recipes, solely because its name does not match the
  `*-dashscope` pattern the problem statement and issue #31 both name.
  This record blocks MERGE of the implementing PR only (ENS-GSP-HYG-001
  §7 item 10); drafting and building it may proceed unblocked, per the
  standing instruction.
- **OD-GSP-PROV-001-001** — title: Does `roadmap_pr`/`roadmap_section`
  need its own PR-body line so it survives cache deletion too?; status:
  proposed; decided_by: spec-author, under the orchestrator's 2026-10-01
  standing instruction to build the high-impact backlog without waiting on
  merge; date: 2026-10-01; scope: ENS-GSP-PROV-001 FR-007; supersedes: none;
  revisit_when: the owner confirms, changes, or rejects adding a third PR
  body line (e.g. `Roadmap: #<pr> <section>`) so `gsp receipts link`'s
  roadmap attribution is recoverable from GitHub alone, like the spec/impl/
  status chain FR-005-FR-006 already make recoverable, instead of the
  interim default (no third line; that one field stays local-only and is
  lost if `$CACHE/build-pr<N>.receipt` is deleted before the roadmap link
  is read). This record blocks MERGE of the implementing PR only
  (ENS-GSP-PROV-001 §7 item 11); drafting and building it may proceed
  unblocked, per the standing instruction.
- **ENS-GSP-LADR-001-ADOPT** — title: Adopt Ladder Correctness; status:
  accepted; decided_by: owner; date: 2026-10-06; scope: ENS-GSP-LADR-001
  §0.4; supersedes: none; ruling: adopted — the implementation of
  ENS-GSP-LADR-001 may be built once this specification merges;
  revisit_when: the implementing PR finds a requirement it cannot meet.
  The owner must still perform the separate human merge required by
  ENS-WORKFLOW-001 §5.
