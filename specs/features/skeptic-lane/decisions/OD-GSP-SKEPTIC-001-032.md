id: OD-GSP-SKEPTIC-001-032
title: Does an unavailable run spend the cap, and does the ladder widen?
status: accepted
decided_by: owner (by merge of PR #__PR_NUMBER__)
date: 2026-11-29
scope: ENS-GSP-SKEPTIC-001 FR-019, FR-033, §5.11
supersedes: none
enforced_by: tests/skeptic, FR-019 and FR-033's new cases
revisit_when: a single-checking-role profile sees no wider walk
---
**enforced_by:** `tests/skeptic`, FR-019's case that a run resolved
`unavailable` leaves `GSP_SKEPTIC_MAX_RUNS`'s counter unchanged;
FR-033's case that a skipped or failed first rung reaches the next
available checking-role rung and records a verdict; and FR-033's case
that every rung unavailable still records `answered:
implicit-unavailable` and resolves exactly as FR-033 already states.

**revisit_when:** a profile with no second checking role's pin leaves
the walk no wider than before, which is expected, not a defect.

**The call taken: yes to both.** Issue #216 (owner, 2026-11-29),
evidenced by #214: three Skeptic runs on one PR were charged against
`GSP_SKEPTIC_MAX_RUNS=3` and none produced a verdict — a Claude rung
that could not return one, then two runs whose only rung (a pinned
`chatgpt_codex` model) was skipped as cooling down while `gsp quota`
read `ok`. The fourth run was then refused under FR-019. The owner, in
the issue: "When a response isn't available, it shouldn't count
toward quota of skeptic runs. It should fall back to the other
available models (Claude, Codex, or whatever else is available)."

1. **FR-019 now counts verdicts, not attempts.** A run resolved
   `unavailable` charges nothing; only a run that writes `PROCEED`,
   `SLIMMER` or `RECONSIDER` does. Repeated `unavailable` runs stay
   bounded by FR-033's one walk per invocation and FR-022's one call
   per READY branch — no new counter is needed.
2. **FR-033's resolution widens from one fallback to every listed
   checking-role rung.** A skipped or failed rung steps to the next
   profile-pinned provider/model for a checking role, even when
   `GSP_SKEPTIC_PROVIDER`/`_MODEL` pin the first; no rung repeats.
   ENS-GSP-INDEP-001 FR-009's partition still applies; when only the
   writer's own vendor remains, it serves as the same-vendor last
   resort §7 and ENS-GSP-INDEP-001 FR-016 already allow.

**Out of scope, named by issue number.** #214 also showed the circuit
parking Codex on a stale reset time while the free quota check read
`ok`; `libexec/gsp-circuit` and that mismatch belong to
ENS-GSP-QUOTA-001, not this record.

## Alternatives considered

A new `GSP_SKEPTIC_UNAVAILABLE_MAX` counter bounding repeated
`unavailable` runs — rejected: FR-033's walk is already bounded and
FR-022 already calls it once per READY branch, so a second counter
would duplicate an existing bound for no new fact.

## Risks and failure modes

A profile that pins every checking role to the same vendor gets no
independent rung from the widened walk and falls back to the
same-vendor last resort sooner than a varied profile would — accepted,
since §7 and ENS-GSP-INDEP-001 FR-016 already allow that last resort
and a profile is the owner's own choice.
