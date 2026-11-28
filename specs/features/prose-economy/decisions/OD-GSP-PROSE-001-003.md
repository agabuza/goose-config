id: OD-GSP-PROSE-001-003
title: May the implementing PR drop **What:** before VERD is amended?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-28
scope: ENS-GSP-PROSE-001 §0.3, FR-009, FR-010
supersedes: none
enforced_by: tests/prose, FR-010's amendment case
revisit_when: ENS-GSP-VERD-001 FR-002 is amended by another unit
---
**revisit_when:** another unit amends ENS-GSP-VERD-001 FR-002 first,
which makes this ordering moot.

**No: the amendment rides in the specification PR, the field goes in
the implementing PR.** ENS-GSP-VERD-001 FR-002's acceptance text
names five rendered fields; dropping one before that text changes
leaves the code contradicting an agreed document, and
ENS-GSP-FREEZE-001 guard 1 refuses an implementing PR that writes
under `specs/`. So FR-010 amends the text here and FR-009 removes the
field afterwards.

Reversing it means a follow-up specpr and one more review loop.
