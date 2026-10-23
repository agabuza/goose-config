id: ENS-GSP-QUOTA-001-ADOPT
title: Adopt the Pre-Flight Quota Check
status: accepted
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 §0.4
supersedes: none
enforced_by: none
revisit_when: the owner accepts, changes or rejects this unit
---
**Accepted by the owner on 2026-10-21** at the default recorded below.

Gates implementation. Until this record reads `accepted`, nothing in
ENS-GSP-QUOTA-001 may be built; drafting and review of the document
itself are not gated.

The owner asked for the unit on 2026-10-21 ("before starting every new
agent iteration check usage limit per platform so that we don't initiate
review or implementation if there is no quota"), which is a request for
a specification, not an acceptance of one: this record is still
`proposed`, and so are OD-GSP-QUOTA-001-002 to -004 — the two further
calls the owner reserved and the one this document had to resolve to
stay unambiguous.

OD-GSP-QUOTA-001-001 is the exception: the owner settled the soft/hard
model on 2026-10-21, after reading the draft, so that record is
`accepted` and §4 is written to it. Acceptance of this record is still
outstanding and still gates every line of implementation.

Accepting this record does not accept the other three; each is binding
as a default while it is `proposed`, and changing any of them after
acceptance is an env default or one adapter, never a redraft (§0.4).

The owner must still perform the separate human merge required by
ENS-WORKFLOW-001 §5 and the constitution's H-05/M-01, for this PR and
for the implementing one.
