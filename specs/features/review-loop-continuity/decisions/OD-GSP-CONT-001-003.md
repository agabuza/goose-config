id: OD-GSP-CONT-001-003
title: What is the default round cap, and when may it be raised above it?
status: accepted
decided_by: owner
date: 2026-10-18
scope: ENS-GSP-CONT-001 FR-010, FR-015
supersedes: none
enforced_by: ENS-GSP-CONT-001 FR-015
revisit_when: a reasoned raise becomes routine rather than exceptional
---
**title:** What is the default round cap, and when may it be raised
above it?

the default round cap is 3, matching ENS-WORKFLOW-001 §2.3's three
rounds per PR; a higher cap is reachable only through an explicit
override that carries a stated reason, and every accepted override
writes one `incidents.log` row naming the role, the PR, the cap and the
reason (ENS-GSP-CONT-001 FR-015)

owner-directed 2026-10-18 retro; accepted by the owner's overnight
delegation, revocable by reverting this PR.

## Background

ENS-GSP-CONT-001 FR-010 shipped a default cap of 5 (`bin/gsp:1823`,
`libexec/gsp-case:70`), one above ENS-WORKFLOW-001 §2.3's three rounds
per PR, and operator wrappers raised the environment cap further to
6-11 (`cap = reviews + 5`, reported by the retro; those wrappers are
outside this repository). The rounds that ceiling allowed are the
expensive ones: 58 of the 222 round files written since 2026-10-04 are
round 4 or later (verified live 2026-10-19 against
`$GSP_CACHE/pr*-round*.md` mtimes; the retro cites 65 of 245 for the
same window), and the retro attributes ~45M tokens to round-4-and-later
reviews, each preceded by a ~3.5-4.3M fix cycle.

The choice this record settles is not whether a fourth round is ever
right — sometimes it is — but who decides. Aligning the default with
§2.3 makes three rounds the answer an agent reaches on its own, and
makes the fourth an operator action that leaves a reason on the record.
The alternative considered and rejected was keeping 5 and relying on
`is_decide`'s round-3 `DECIDE` tag as the softer signal: that signal
already exists and did not stop the 58 late rounds.
