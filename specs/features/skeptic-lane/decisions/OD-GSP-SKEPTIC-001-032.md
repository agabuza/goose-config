id: OD-GSP-SKEPTIC-001-032
title: Does an unavailable run spend the cap, and does the ladder widen?
status: accepted
decided_by: owner (by merge of PR #217)
date: 2026-11-29
scope: ENS-GSP-SKEPTIC-001 FR-019, FR-033, §5.11
supersedes: none
enforced_by: tests/skeptic, FR-019 and FR-033's new cases
revisit_when: a single-checking-role profile sees no wider ladder
---
**enforced_by:** `tests/skeptic`, FR-019's case that a run resolved
`unavailable` leaves `GSP_SKEPTIC_MAX_RUNS`'s counter unchanged, and
FR-033's cases that `ladder_for skeptic` lists every other
checking-role rung and that a skipped or failed one reaches the next.

**revisit_when:** a profile with no second checking role's pin leaves
the ladder no wider than before, which is expected, not a defect.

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
   bounded by `implicit-unavailable` being terminal for the head
   (FR-021, FR-033) and FR-022's one call per READY branch — no new
   counter is needed.
2. **`skeptic` widens from one fallback to every listed checking-role
   rung via `ladder_for`, not a bespoke walk.** `skeptic` gains its own
   `ladder_for` case naming every other checking role's pinned and
   fallback model, and the one `goose_run skeptic` call already steps
   through it — skipping, never repeating a rung — before its named
   fallback, exactly as any other recipe's fallback chain does.

**Out of scope, named by issue number.** #214 also showed the circuit
parking Codex on a stale reset time while the free quota check read
`ok`; `libexec/gsp-circuit` and that mismatch belong to
ENS-GSP-QUOTA-001, not this record.

## Alternatives considered

A new `GSP_SKEPTIC_UNAVAILABLE_MAX` counter bounding repeated
`unavailable` runs — rejected: `implicit-unavailable` is already
terminal per head and FR-022 already calls the lane once per READY
branch, so a second counter would duplicate an existing bound for no
new fact.

## Risks and failure modes

A profile that pins every checking role to the same vendor gets no
independent rung from the widened ladder and falls back to the
same-vendor last resort sooner than a varied profile would — accepted,
since §7 and ENS-GSP-INDEP-001 FR-016 already allow that last resort
and a profile is the owner's own choice.
