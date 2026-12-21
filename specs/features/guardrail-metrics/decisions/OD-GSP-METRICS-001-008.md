id: OD-GSP-METRICS-001-008
title: role is the recipe stem; the other two role keys map onto it
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 §5.2, FR-010
supersedes: none
enforced_by: tests/metrics (a title that resolves, and one that does not)
revisit_when: a recipe is renamed and its old stem still appears in …
---
**scope:** ENS-GSP-METRICS-001 §5.2 and FR-010

**revisit_when:** a recipe is renamed and its old stem still appears
in the window's `fallback.log` rows, so one role reads as two

**Proposed: the recipe stem.** The problem statement asks for "per
role" figures in three of the four families without saying what a role
is, and this repository already calls it three things:

- `fallback.log` column 2 is the recipe stem (`bin/gsp:_verdict_shape_block`),
  and
  `GSP_MAX_TURNS_<ROLE>` derives from the same stem
  (`bin/gsp:circuit_lint`);
- `cap-invocations.jsonl` stores `recipe` (the stem) *and* `title`
  (`libexec/gsp-calibration:_record_cap`);
- `usage_ledger` has no recipe name at all, so ENS-GSP-TELE-001
  FR-010 defines a session's role as `recipe_json.title`
  (`libexec/gsp-usage:basis_of`), and `--capped-rate` takes `--title`
  for the same reason (`libexec/gsp-calibration:append_history`).

The stem wins because two of the three sources already carry it and
because it is the key an operator types. The two title-keyed sources
are mapped through the recipe tree, which is the one place both
strings appear together. A title that resolves to no recipe is kept
under its own name and counted in coverage, never dropped — the rule
ENS-GSP-TELE-001 FR-010 already takes for `(no recipe)`.

Reversing this — keying on the title instead — would move §5.2, FR-010
and every per-role label in the printed table, and would make
`fallback.log`-sourced families the ones needing a lookup. Nothing
else changes.
