id: OD-GSP-SKEPTIC-001-006
title: One recipe with a mode parameter, or two recipes?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §5.4, FR-002, FR-004, FR-005, FR-025
supersedes: none
enforced_by: tests/skeptic, FR-002's "recipes/skeptic-*.yaml matches no
revisit_when: the calibration cohort for one recipe is found to fit
---
**enforced_by:** `tests/skeptic`, FR-002's "`recipes/skeptic-*.yaml`
matches no file" case and its `mode` parameter case.

**revisit_when:** the calibration cohort for one recipe is found to fit
neither mode — a spec-mode run and a code-mode run whose turn
distributions are far enough apart that one floor serves neither.

**The call taken: one recipe, `recipes/skeptic.yaml`, with a `mode`
parameter whose two values are `spec` and `code`.** The two modes share
everything that costs anything to duplicate: the fresh-context
parameter list (FR-006), the response schema (FR-008), the budget
(FR-009), the evidence rule (FR-010), the provider pin, the
independence class (FR-023) and the fallback prefix (FR-024). They
differ in one closed list of questions.

**What two recipes would have cost.** Two arms in `timeout_for`, two in
`max_turns_floor`, two in `context_limit_for`, two entries in
`INDEP_CHECKING_ROLES`, two rows in `indep_fallback_vars`, two quota
gates, two H-03 version bumps per change, and two prompts to keep in
step on every shared rule. ENS-GSP-HYG-001 removed recipe forks from
this repository for exactly that reason.

**The one real cost of one recipe, stated.** `role_of()` groups a
calibration sample by `recipe_title` (ENS-GSP-CALIB-001 FR-005), so
spec-mode and code-mode runs share a cohort and one turn cap. The floor
of 25 is the reviewer floor and binds either way, so the cap is safe
today; the `revisit_when` above is exactly the trigger that would make
splitting the recipe the right answer.

**What reversing it changes.** `recipes/skeptic.yaml` splits in two,
five tables in `bin/gsp` gain a second row each, and FR-002's "matches
no file" assertion inverts.
