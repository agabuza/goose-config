id: OD-GSP-ISO-001-003
title: How many opt-outs does the sandbox have, and what is recorded?
status: accepted
decided_by: owner
date: 2026-12-16
scope: ENS-GSP-ISO-001 FR-011
supersedes: none
enforced_by: ENS-GSP-ISO-001 FR-011
revisit_when: a second opt-out is asked for
---
**The ruling.** "One documented opt-out variable, recorded as an
incident row when used."

**What follows.** One variable, not one per phase: phase 1's export has
no opt-out of its own, and its failure mode is the ladder's existing
`auth` class, which stops loudly (§7). "Documented" is
ENS-GSP-GATES-001 FR-017's rule — `gsp --help`'s `Env:` block, with the
default. The incident row is what makes a habit of using it visible in
the log the owner already reads.
