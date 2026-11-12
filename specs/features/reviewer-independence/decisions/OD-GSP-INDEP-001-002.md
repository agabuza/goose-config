id: OD-GSP-INDEP-001-002
title: What may review when nothing outside the author families is left?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 FR-010, FR-011, FR-014
supersedes: none
enforced_by: tests/independence (§7 item 1 cases 3, 4 and 5)
revisit_when: a same-vendor fallback round posts a READY that an …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** a same-vendor fallback round posts a READY that an
independent round then reopens, which would be direct evidence that the
degraded gate is not a gate

**Proposed: a non-identical rung of an author family — never the
identical model.** The owner's words, 2026-11-09: when no rung outside
the author families is available (filtered out, cooling or
quota-hard), the reviewer is a rung of an author family whose exact
`provider/model` was NOT recorded as an author of the branch — Opus
wrote, so Sonnet reviews. The identical model never reviews its own
work; if only identical models remain, the round does not run.

The shape this takes in code is three parts, not two. FR-009 partitions
the rung list into **independent**, **same-family non-identical** and
**identical**. Identical is dropped and never restored by any flag, pin
or fallback (OD-GSP-INDEP-001-003). The first two parts are
concatenated in that order (FR-010), so the second is reached only when
the first is exhausted. Both empty is FR-011's refusal: non-zero exit,
zero `goose run` calls, one `independence` incident, the loop halting
as on a reviewer failure, never READY.

Why "non-identical sibling" rather than "nothing": with two vendors
live, the identical-model case and the empty-ladder case would otherwise
be the same case, and every quota refusal on the one independent vendor
would stop the round. OD-E00-1 already settled that review degrades
rather than waits; this record bounds how far it may degrade. A sibling
is a weaker reviewer; the same model is not a reviewer at all.

What it costs: a `same-vendor fallback` round is a weaker gate, and
FR-014 says so on the round itself rather than leaving a reader to
reconstruct the ladder from `fallback.log`. §6 reports the share of
rounds that take the tail, so the cost is counted rather than assumed.

The rejected alternative — treat a spent independent vendor exactly as
an identical model and refuse — is cleaner and was rejected because it
converts every one-vendor quota window into a halted loop, which
OD-E00-1 decided against on the owner's own authority.
