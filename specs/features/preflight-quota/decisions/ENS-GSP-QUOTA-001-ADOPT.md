id: ENS-GSP-QUOTA-001-ADOPT
title: Adopt the Pre-Flight Quota Check
status: proposed
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 §0.4
supersedes: none
enforced_by: none
revisit_when: the owner accepts, changes or rejects this unit
---
Gates implementation. Until this record reads `accepted`, nothing in
ENS-GSP-QUOTA-001 may be built; drafting and review of the document
itself are not gated.

The owner asked for the unit on 2026-10-21 ("before starting every new
agent iteration check usage limit per platform so that we don't initiate
review or implementation if there is no quota"), which is a request for
a specification, not an acceptance of one: the three calls the owner
named for themselves (OD-GSP-QUOTA-001-001 to -003) and the one this
document had to resolve to stay unambiguous (OD-GSP-QUOTA-001-004) are
all still `proposed`.

Accepting this record does not accept those four; each is binding as a
default while it is `proposed`, and changing any of them after
acceptance is an env default or one adapter, never a redraft (§0.4).

The owner must still perform the separate human merge required by
ENS-WORKFLOW-001 §5 and the constitution's H-05/M-01, for this PR and
for the implementing one.
