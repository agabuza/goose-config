id: OD-GSP-SKEPTIC-001-003
title: What does the Skeptic ask of a specification PR?
status: accepted
decided_by: owner (2026-11-20, issue #171 and the problem statement)
date: 2026-11-20
scope: ENS-GSP-SKEPTIC-001 §5.4, FR-004
supersedes: none
enforced_by: tests/skeptic, FR-004's three-question case
revisit_when: a fourth holistic question is wanted, or one of the three
---
**revisit_when:** a fourth holistic question is wanted, or one of the
three is found never to produce a surviving point.

**The call, the owner's own.** Holistic, three questions. In the
owner's words: "Specification PR focus (holistic): does the change make
sense for this repository; is there a more efficient, streamlined or
slimmer alternative to what is proposed and scoped; what does doing
nothing cost."

**What that fixes in mechanism.** `recipes/skeptic.yaml`'s spec-mode
block is a closed list of exactly those three, in that order (FR-004),
and the third is a required field of the response envelope
(`doing_nothing_costs`) rather than a prose paragraph, so it cannot be
silently skipped.

**Why the third question carries a field of its own.** "What does doing
nothing cost" is the only one of the three whose honest answer is
sometimes "nothing", and a prose answer that omits it reads identically
to one that never considered it. A required field makes the omission a
validation failure (FR-008).

**Not reopened here.** §5.4 is written to this record.
