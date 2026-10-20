id: OD-GSP-CORPUS-001-001
title: Where do decision records live?
status: accepted
decided_by: owner
date: 2026-10-20
scope: ENS-GSP-CORPUS-001 FR-004
supersedes: none
enforced_by: tests/corpus (FR-004 record placement)
revisit_when: the owner prefers one flat specs/decisions/ directory
---
**Accepted unchanged on 2026-10-20**, by the owner directly and not
under a delegation, at the answer this record already stated: a record
stays under the specification its scope names —
`specs/features/<slug>/decisions/`, and `specs/platform/decisions/` for
a platform specification. Nothing in FR-004 changed; it already reads
this way. The `revisit_when` below stands.

Each record sits under the specification its scope names
(`specs/features/<slug>/decisions/`), so loading one feature loads its
decisions and nothing else. ENS-WORKFLOW-001 §2.5 allows this placement;
the storefront also keeps a flat `specs/decisions/` for cross-cutting ids.
