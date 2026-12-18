id: OD-GSP-CONT-001-006
title: Does FR-015's general reasoned raise stay available once a PR is
  parked at the convergence stop?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-18
scope: ENS-GSP-CONT-001 FR-015, FR-031, FR-033
supersedes: OD-GSP-CONT-001-003 (in part)
enforced_by: ENS-GSP-CONT-001 FR-033
revisit_when: the narrow grant is invoked often enough that its own
  2-round ceiling is the thing blocking a PR, not the fix
---

**The call taken.** OD-GSP-CONT-001-003 (2026-10-18) answered one
question — the round cap defaults to 3, and a raise above it needs a
stated reason, logged — with one mechanism, FR-015's general
`--round-cap`/`--round-cap-reason` pair, available for any reason at
any time the cap is checked. R2's convergence rule (ENS-GSP-CONT-001
§4.7, FR-031) adds a second, narrower raise path, FR-033's
`--round-cap-grant`, bounded to 2 rounds and conditioned on the fix
being small and clear, for exactly one event: the moment a PR is
parked for failing to converge. Left as drafted, both paths would
reach that same event — an operator facing a parked PR could use
either FR-015's unbounded pair or FR-033's bounded one, which is the
contradiction the Skeptic's SLIMMER verdict on this amendment's own
ask flagged (point 1): a rule meant to stop 209 ad hoc raises in four
weeks does not stop them if the ad hoc path still works at the one
place those raises actually happened.

**What this record changes.** At the moment FR-031 parks a PR — the
round cap or the churn cap (FR-030) is spent with open, refused or
deferred work still outstanding — FR-015's general pair is refused for
that PR's round cap; the only raise available there is FR-033's own
`--round-cap-grant`, logged as `convergence-grant` rather than
`override` so the two are told apart in `gsp incidents summary`.
OD-GSP-CONT-001-003's own answer is otherwise unchanged: the default
stays 3, a raise requested *before* the stop (anticipating, ahead of
time, that a PR will legitimately need a fourth round for reasons
unrelated to non-convergence) still goes through FR-015's general pair
exactly as before, with the reason and the incident row it already
requires.

**Why narrowing beats leaving both live.** The 2026-10-18 retro this
corpus already cites (ENS-GSP-CONT-001 §2) is itself evidence that a
general, always-available raise path drifts: operator wrappers took
FR-010's original default of 5 to 6-11 over four weeks with no
narrower path competing for the same event. Two live paths at the
exact point a PR is declared non-convergent recreate that same choice
— "use the narrow grant, or just use the general override" — which is
the operator's call OD-GSP-CONT-001-003 already decided should not be
theirs to make unsupervised at a cap above the default. Retiring the
general path at that one point, and only that point, keeps FR-015
available everywhere it was evidenced to be needed (a reason known
ahead of the stop) while closing the one gap this amendment's own
brief names ("the cap is not raised by anyone" as the default).

**Alternative considered and rejected.** Leaving FR-015 fully live and
treating FR-033 as additive — rejected: it is not a second, smaller
door beside the existing one, since any operator facing a parked PR
would reach for whichever pair is already memorized, and the Skeptic's
own evidence (OD-GSP-CONT-001-003's background section, the 209 raises
the brief's own problem statement counts) is that the general pair is
exactly the one that gets reached for. A full repeal of FR-015
everywhere — rejected too: FR-015's reasoned-raise mechanism still
answers a real, different question (a PR that will foreseeably need a
fourth round for reasons that have nothing to do with not converging),
and nothing in this amendment's evidence says that question stopped
existing.

**What reversing it changes.** Re-opening FR-015's general pair at the
convergence stop is one condition removed from `bin/gsp`'s cap-check
function and one acceptance test (ENS-GSP-CONT-001 §7 item 23)
dropped; FR-033 and FR-031 are otherwise unaffected by the reversal.
