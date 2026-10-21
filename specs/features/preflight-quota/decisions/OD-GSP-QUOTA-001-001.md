id: OD-GSP-QUOTA-001-001
title: Is the 95 % cap a soft preference or a hard stop?
status: accepted
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 FR-003, FR-009, FR-010, FR-012, FR-013, FR-021
supersedes: none
enforced_by: tests/quota (FR-003 verdict cases, FR-009 soft/hard cases)
revisit_when: a soft rung runs and refuses mid-iteration often enough to …
---
**revisit_when:** a soft rung runs and refuses mid-iteration often
enough to cost more than the rounds the soft cap saved

**Accepted: SOFT.** `GSP_QUOTA_MAX_PCT` (default 95) is a preference,
not a stop. This record supersedes the problem statement's "exhausted =
≥ 95 % → do not start", and §4 is written to what follows.

- A rung at or above the threshold is **soft**: it is skipped in favour
  of the next rung, or an alternative provider, whose own quota check
  says it has quota — below the threshold, or `unknown`.
- If no alternative has quota, because every other candidate is soft,
  hard or circuit-cooling, the run **continues on the original
  provider** rather than waiting. The 95 % rung still runs.
- Only a **hard** limit stops a start: the platform says `limit_reached`
  or `allowed` false, or a window is at 100 %. That rung gets the
  circuit record with the platform's reset (`source: "reset"`), and the
  existing `GSP_ON_LIMIT` path applies — wait, or next rung. Even then,
  a hard-limited rung is waited on only when no other rung has quota.
- With `GSP_NO_FALLBACK=1` there is no alternative by construction: a
  soft rung runs, and a hard one waits per `GSP_ON_LIMIT`.
- `libexec/gsp-quota` therefore returns three verdicts plus unknown:
  `ok` (0), `soft` (2), `hard` (3), `unknown` (4).

The reason for the shape is that the two failures are not symmetric. A
window at 97 % will serve the first turns of a review and refuse the
rest, and a round that dies part-way costs the whole round — which is
why a rung in that state should not be the first one asked. But a rung
refused at 95 % when every alternative is spent is a round that never
starts, and no work at all is worse than work that may end early. A
preference captures both; a stop captures only the first.

What it costs, stated plainly: a soft rung that runs because nothing
better was free can still refuse mid-iteration, so §6's target cannot be
0 and is not. The honest statement is that this trades a residual rate
of part-way failures for never idling a ladder that had a usable rung in
it.

Retuning is one number — `GSP_QUOTA_MAX_PCT=99`, or a changed default in
`libexec/gsp-quota` — and nothing else in the unit depends on the value;
FR-003's acceptance cases drive the threshold as an input. Making the
cap hard again is a bigger change than a number: FR-009's deferral and
second pass, FR-012's stepping rule and FR-021's exit 2 all exist
because it is soft.

The alternative considered and rejected: trust `limit_reached` /
`allowed` alone and never read a percentage. That is today's behaviour
moved one call earlier — it still only learns of the limit at the moment
of refusal, and would have prevented none of the three mid-`impl`
failures in §2.
