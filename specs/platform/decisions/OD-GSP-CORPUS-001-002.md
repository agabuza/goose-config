id: OD-GSP-CORPUS-001-002
title: Is specs/index.json committed in this repository?
status: proposed
decided_by: spec-author (owner instruction, 2026-10-07)
date: 2026-10-07
scope: ENS-GSP-CORPUS-001 FR-008
supersedes: none
enforced_by: none
revisit_when: this repository gains CI that rebuilds and checks the index
---
No. Every reader builds the index from disk; without CI a committed copy
goes stale on the first amendment.
