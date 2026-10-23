id: OD-GSP-CORPUS-001-002
title: Is specs/index.json committed in this repository?
status: accepted
decided_by: owner
date: 2026-10-20
scope: ENS-GSP-CORPUS-001 FR-008
supersedes: none
enforced_by: none
revisit_when: this repository gains CI that rebuilds and checks the index
---
**Accepted unchanged on 2026-10-20**, by the owner directly and not
under a delegation, at the answer this record already stated:
`specs/index.json` is not committed, and every reader builds the index
from disk. Nothing in FR-008 changed; it already reads this way. The
`revisit_when` below stands.

No. Every reader builds the index from disk; without CI a committed copy
goes stale on the first amendment.
