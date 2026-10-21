id: OD-GSP-QUOTA-001-003
title: May gsp depend on two undocumented vendor usage endpoints?
status: accepted
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 FR-005, FR-006
supersedes: none
enforced_by: tests/quota (FR-005/FR-006 recorded-shape cases)
revisit_when: either endpoint changes shape, moves, or starts refusing
---
**Accepted by the owner on 2026-10-21** at the default recorded below.

**Proposed: yes, for an advisory read only, and never on the critical
path.** `GET api.anthropic.com/api/oauth/usage` and
`GET chatgpt.com/backend-api/wham/usage` are both undocumented: neither
vendor promises the path, the headers, the field names or the
availability, and either may change or start refusing without notice.

Depending on them is justified only because of how little is staked on
them. They are read-only, they are asked at most once per rung per
minute (FR-017), the answer only ever skips a rung the ladder can
already skip, and any failure is `unknown`, which is fail-open
(OD-GSP-QUOTA-001-002). There is no vendor-supported alternative: the
subscription plans expose no documented quota API, and the only other
way to learn the state of a window is to spend a call against it, which
is the problem this unit exists to solve.

What it costs, stated plainly: two integrations that may break silently
at any time, each needing a one-adapter fix when it does; a per-run
dependency on two hosts outside `gsp`'s control, bounded at 10 s per
check (FR-004); and an account's OAuth token read at call time and sent
to its own issuing host, which FR-019 confines and FR-020 keeps out of
every cache and log.

This document deliberately does not verify either endpoint from the
specification side (§5): confirming them means sending the account's
token to a third-party host, so the shapes in §2 are the problem
statement's own observation (2026-10-21, HTTP 200 both) and FR-015 is
what makes a wrong shape harmless rather than wrong.

Reversing it is `GSP_QUOTA=off` (FR-018), which removes the feature from
every path with no other change. That is the whole rollback, and it is
one variable.
