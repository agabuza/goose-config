id: OD-GSP-SKEPTIC-001-030
title: Does ask mode get its own role, seam and budget?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §5.11, §5.13, FR-025, FR-032, FR-043
supersedes: none
enforced_by: tests/skeptic, FR-043's seam, quota and turn-cap cases
revisit_when: ask-mode runs are truncated at the 12-turn cap often
---
**enforced_by:** `tests/skeptic`, FR-043's cases: `GSP_SKEPTIC=off`
makes an ask arm draft with no model call and one `skeptic-skipped`
row, a loopback quota seam returning `hard` halts the arm before the
map is read, and an ask run is launched with a 12-turn cap that
`GSP_MAX_TURNS_SKEPTIC_ASK` overrides.

**revisit_when:** ask runs are truncated at the 12-turn cap often
enough to show the cap is the binding constraint rather than the map's
size — ENS-GSP-CALIB-001 FR-005's sample is where that shows up.

**The call taken: no new role. One smaller turn cap and nothing else.**
`GSP_SKEPTIC=off` disables ask mode exactly as it disables the PR
points, and every skip writes one `skeptic-skipped` row through the
existing `skeptic_skip_row`, naming the arm and the ask id in place of
a PR. The role's pins (`GSP_SKEPTIC_PROVIDER`/`_MODEL`), its one named
fallback rung, its `quota_lane_gate skeptic` call, its five incident
kinds, its wall clock and its context window are the ones §5.11 and
FR-027 already define. The only difference is the turn cap: **12**, not
25, with `GSP_MAX_TURNS_SKEPTIC_ASK` as its override.

**Why 12.** The subject is a brief and a map of a few hundred lines,
not a repository and a diff. The reviewer floor of 25 exists because
"a repo read needs it" (§5.11); a map read does not, and a cap that is
twice what the work needs is a cap that pays for a model's wandering.
It is a floor for one mode, not a new table arm: `max_turns_floor
skeptic` still prints 25 for the PR points.

**Why one seam and not an ask-only one.** Two seams would mean a host
where ask mode is off and the PR points are on, which is a
configuration nobody asked for and a second thing to forget.
`OD-GSP-SKEPTIC-001-012` already accepted the single seam's honest
residual — an operator who exports it in a profile — and the same
`skeptic-skipped` count finds an ask skipped that way.

**Why no new role name.** A role is five table arms, an
`INDEP_CHECKING_ROLES` entry, an `indep_fallback_vars` row, a quota
gate, a calibration cohort and two pin names. Ask mode differs from the
PR points by one question set and one cap, which is exactly the
difference `mode` already carries between `spec` and `code`
(`OD-GSP-SKEPTIC-001-006`). It also keeps FR-031's first follow-up at
one line: adding `skeptic` to ENS-GSP-INDEP-001's list covers all three
modes at once.

**One honest consequence.** The calibration cohort now mixes three
modes, not two, under one `recipe_title`. `-006`'s own `revisit_when`
already names a cohort that fits no mode as the trigger to split the
recipe, and ask mode makes that trigger more likely rather than less.
It is recorded, not hidden.

**Alternatives considered.** A separate `ask` role and recipe —
rejected: doubles six tables for one question set. A cheaper provider
pin for ask mode — rejected: it is the one Skeptic read where a weak
model is most expensive, because its verdict decides whether anything
gets written at all; and a second pin pair is a second thing for a
profile to set. No cap change at all — rejected: it pays reviewer
turns for a map read on every piece of new work.

**What reversing it changes.** One number in the arm, or — for the
no-new-role half — a role name added to five tables, two pin names and
one `INDEP_CHECKING_ROLES` entry, which is a larger change than this
record.
