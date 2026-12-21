id: OD-GSP-CONT-001-004
title: Does an unevidenced refusal fail `gsp coverage`, or only warn?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-CONT-001 FR-018, FR-019
supersedes: none
enforced_by: ENS-GSP-CONT-001 FR-019
revisit_when: two weeks of `refusal` rows carry no false positive
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**Drafted default (FR-019): warn only.** `gsp coverage` names every
unevidenced refusal (`UNEVIDENCED REFUSAL(S): F...`) and still exits 0;
`GSP_REFUSAL_STRICT=1` makes the same finding exit 2, exactly as an
unaccounted finding already does. The owner flips the default to strict
once two weeks of real round comments have produced no false positive.

Proposed, not accepted: this record carries the default the draft
implements so nothing is blocked, and the owner's answer is still owed
before the PR implementing ENS-GSP-CONT-001 §4.5 is merged (§7 item 10).

## Background

FR-018's detection is syntactic. It can tell that a refusal's reason
cites something a reviewer could open — a `path:line`, an `FR-nnn`, an
`OD-`/`DEC-` id, a `§x.y` — never that the citation supports the
refusal. A syntactic check that gates the round loop on its first day
would therefore fail honest refusals whose wording its grammar does not
match, and the failure lands on `gsp coverage`, the command the fixer
and the author are told to run as the whole contract of their round
comment (`recipes/pr-fix.yaml:instructions`,
`recipes/spec-author.yaml:instructions`). That is
a bad place to learn the grammar is too narrow.

Warning first makes the grammar's error rate observable before it is
load-bearing: every reporting invocation leaves one `refusal` row in
`$CACHE/incidents.log` (FR-019), so the two weeks are read with
`gsp incidents`, not from memory. The alternative considered and
rejected was shipping strict immediately and relying on
`GSP_REFUSAL_STRICT=0` as the escape hatch: it puts the burden on
whoever is mid-round when a false positive first appears, and an escape
hatch set once in a wrapper is how FR-010's cap drifted to 6-11 in the
first place (§2, the 2026-10-18 retro).

A false positive is a reason to widen FR-018's forms, not a reason to
keep warning forever. If two weeks produce none, the default flips and
an unevidenced refusal fails the round comment like an unanswered
finding.
