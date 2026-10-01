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
| ENS-GSP-TELE-001 | Proposed — merge blocked by OD-GSP-TELE-001-001 | 1.0.2 |
| ENS-GSP-CONT-001 | Proposed — merge blocked by two OD rows | 1.0.0 |
| ENS-GSP-VERD-001 | Proposed — merge blocked by OD-GSP-VERD-001-001 | 1.0.0 |

`ENS-GSP-HARD-001`: `specs/GSP_HARDENING_PHASE0_SPECIFICATION.md`.
`ENS-GSP-TELE-001`: `specs/GSP_TELEMETRY_MODEL_REGISTRY_SPECIFICATION.md` —
a `libexec/models.json` model registry and a decision-grade `gsp usage`
(costs, tiers, width-safe columns, per-role stats).
`ENS-GSP-CONT-001`: `specs/GSP_REVIEW_LOOP_CONTINUITY_SPECIFICATION.md` — a
per-PR case file with stable finding ids, a persistent round cap, and a
review clone that fetches its base ref fresh every round.
`ENS-GSP-VERD-001`: `specs/GSP_STRUCTURED_VERDICTS_SPECIFICATION.md` — a
shared `response.json_schema` for pr-review, spec-review, spec-verify and
ready, so a round's verdict is read from validated JSON, never grepped from
prose, and the posted markdown is rendered from that same JSON.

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
| ENS-GSP-TELE-001 | Proposed — OD blocks merge | 1.0.2 | Registry, `usage`. |
| ENS-GSP-CONT-001 | Proposed — 2 ODs block merge | 1.0.0 | Case file, cap. |
| ENS-GSP-VERD-001 | Proposed — OD blocks merge | 1.0.0 | JSON verdicts. |

| Decision | Status | Scope | Notes |
|---|---|---|---|
| OD-GSP-HARD-001-001 | Proposed | ENS-GSP-HARD-001 FR-005 | Timeout defaults. |
| OD-GSP-TELE-001-001 | Proposed | ENS-GSP-TELE-001 FR-014 | Cost-known def. |
| OD-GSP-CONT-001-001 | Proposed | ENS-GSP-CONT-001 FR-012 | New-scope + cap. |
| OD-GSP-CONT-001-002 | Proposed | ENS-GSP-CONT-001 FR-004 | Agent wontfix. |
| OD-GSP-VERD-001-001 | Proposed | ENS-GSP-VERD-001 FR-007 | verify enum map. |

- **OD-GSP-HARD-001-001** — title: Confirm FR-005 timeout defaults;
  status: proposed; decided_by: owner; date: 2026-09-30; scope:
  ENS-GSP-HARD-001 FR-005; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects the proposed timeout defaults. This record
  blocks implementation under FR-027.
- **OD-GSP-TELE-001-001** — title: Confirm "known cost" excludes a
  registry-computed estimate; status: proposed; decided_by: spec-author,
  under the orchestrator's 2026-10-01 standing instruction to build the
  high-impact backlog without waiting on merge; date: 2026-10-01; scope:
  ENS-GSP-TELE-001 FR-014; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects treating `usage_ledger.cost IS NOT NULL`
  as the sole definition of "known cost" (as opposed to `gsp usage`
  computing a cost from `libexec/models.json`'s marginal rates for a row
  Goose itself left unpriced). This record blocks MERGE of the
  implementing PR only (ENS-GSP-TELE-001 §7 item 9); drafting and
  building it may proceed unblocked, per the standing instruction.
- **OD-GSP-CONT-001-001** — title: Does a new-scope finding count toward
  the round cap, or earn a grace round?; status: proposed; decided_by:
  spec-author, under the orchestrator's 2026-10-01 standing instruction to
  build the high-impact backlog without waiting on merge; date: 2026-10-01;
  scope: ENS-GSP-CONT-001 FR-012; supersedes: none; revisit_when: the owner
  confirms, changes, or rejects counting a `new_scope: true` finding toward
  FR-010's round-cap total (the interim default) rather than exempting it.
  This record blocks MERGE of the implementing PR only (ENS-GSP-CONT-001
  §7 item 10); drafting and building it may proceed unblocked, per the
  standing instruction.
- **OD-GSP-CONT-001-002** — title: Can a reviewer-agent's acceptance alone
  close a disputed BLOCKER/MAJOR as `wontfix`?; status: proposed;
  decided_by: spec-author, under the orchestrator's 2026-10-01 standing
  instruction to build the high-impact backlog without waiting on merge;
  date: 2026-10-01; scope: ENS-GSP-CONT-001 FR-004; supersedes: none;
  revisit_when: the owner confirms, changes, or rejects treating the
  reviewer-agent's acceptance of a fixer's refusal as sufficient, alone, to
  set a BLOCKER/MAJOR finding's case-file status to the terminal `wontfix`
  (the interim default, matching today's unwritten practice), rather than
  requiring issue #26's not-yet-built owner-state flow first. This record
  blocks MERGE of the implementing PR only (ENS-GSP-CONT-001 §7 item 10);
  drafting and building it may proceed unblocked, per the standing
  instruction.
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
