id: OD-GSP-CORPUS-001-001
title: Where do decision records live?
status: proposed
decided_by: spec-author (owner instruction, 2026-10-07)
date: 2026-10-07
scope: ENS-GSP-CORPUS-001 FR-004
supersedes: none
enforced_by: tests/corpus (FR-004 record placement)
revisit_when: the owner prefers one flat specs/decisions/ directory
---
Each record sits under the specification its scope names
(`specs/features/<slug>/decisions/`), so loading one feature loads its
decisions and nothing else. ENS-WORKFLOW-001 §2.5 allows this placement;
the storefront also keeps a flat `specs/decisions/` for cross-cutting ids.
