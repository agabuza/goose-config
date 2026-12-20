id: OD-GSP-SPECQ-001-004
title: Does the drafter's path rule move with the corpora?
status: proposed
decided_by: drafter (delegated by the owner, 2026-11-09)
date: 2026-11-09
scope: ENS-GSP-SPECQ-001 §0.4, §7
supersedes: none
enforced_by: none
revisit_when: a new document is opened at the wrong path because the …
---
**revisit_when:** a new document is opened at the wrong path because the
recipe told it to, which is the first concrete cost this call would
incur

**The call taken: no, it is left alone and named here.**
`recipes/spec-write.yaml:instructions` tells the writer to choose "a
`ENS-<AREA>-NNN` id and a `SCREAMING_SNAKE_SPECIFICATION.md` filename
under `specs/`". Both corpora have since moved documents into
`specs/features/<slug>/` and `specs/platform/` — this corpus by
ENS-GSP-CORPUS-001 FR-001, the storefront corpus in fact, where
`DEDICATED_BOOKING_JOURNEY_SPECIFICATION.md` and
`CONVERSION_TRACKING_SPECIFICATION.md`, the two exemplars both skeletons
name, now sit under `specs/features/dedicated-booking-journey/` and
`specs/features/conversion-tracking/` (measured 2026-11-09).

Why it is not fixed here. That sentence sits **outside** the
`THE HOUSE SKELETON` block in `spec-write.yaml` and has no counterpart
in `spec-draft.yaml` at all — `gsp specnew` is given its path as a
parameter. So merging the skeleton does not reach it, and correcting it
is a change to one recipe's instructions for a reason unrelated to this
unit's three asks. ENS-GSP-SPECQ-001 §7 lists it as a non-goal.

Why it is recorded rather than dropped. It is the same class of defect
this unit exists to fix — one copy of a rule going stale because
nothing compares it to the corpus — and leaving it unrecorded would
mean the next drafter rediscovers it. A later unit can correct it in one
line per corpus, or a check can compare the recipe's path rule to the
corpus layout the way FR-015 compares the skeleton's §3 heading to the
research brief's.

`enforced_by` is `none`: the call changes nothing, so no test holds it.
The practical mitigation today is that `gsp define`'s writer chooses the
path and the spec reviewer's record check catches a wrong one on the
first round.
