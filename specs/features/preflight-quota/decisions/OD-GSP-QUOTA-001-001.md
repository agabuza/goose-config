id: OD-GSP-QUOTA-001-001
title: Is 95 % utilisation "exhausted" even while the platform says yes?
status: proposed
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 FR-003
supersedes: none
enforced_by: tests/quota (FR-003 threshold cases)
revisit_when: a rung is skipped at 95 % and the round would have fitted
---
**Proposed: yes, at `GSP_QUOTA_MAX_PCT` = 95.** A rung whose five-hour
or seven-day window is at or above 95 % counts as `exhausted` and is
skipped before it is asked, even though the platform would still have
served the request.

The owner's words are the reason: "so that we don't initiate review or
implementation if there is no quota" — and a window at 97 % is quota
that runs out mid-iteration, which is the expensive case, not the
cheap one. A review that dies in its last turns costs the whole round
(§2: 68 refusals in 7 days, 3 of them inside `impl` or `pr-fix`, where
the edits are left uncommitted in a worktree).

What it costs: headroom that would sometimes have been enough. At 95 %
of a five-hour window the ladder steps to the next rung, so the work
still happens — on a second vendor, one notch down in some roles. The
honest statement of the risk is that this threshold trades a small
amount of usable quota for the elimination of part-way failures, and
nobody can say from here how often 95-to-100 % would have sufficed.

Reversing or retuning it is one number: `GSP_QUOTA_MAX_PCT=99` in the
environment, or a changed default in `libexec/gsp-quota`. Nothing else
in the unit depends on the value; FR-003's acceptance cases drive the
threshold as an input.

The alternative considered and rejected: trust `limit_reached` /
`allowed` alone (rule 1 of FR-003) and never read a percentage. That is
exactly today's behaviour moved one call earlier — it still only learns
of the limit at the moment of refusal, and would have prevented none of
the three mid-`impl` failures in §2.
