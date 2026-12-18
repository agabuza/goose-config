id: OD-GSP-ISO-001-001
title: Does lane isolation ship as two phases in two separate PRs?
status: accepted
decided_by: owner
date: 2026-12-16
scope: ENS-GSP-ISO-001 §1, FR-001 to FR-004 and FR-005 to FR-012
supersedes: none
enforced_by: ENS-GSP-ISO-001 §8, which numbers the two sets apart
revisit_when: phase 1 lands and phase 2 is found to need its own split
---
**The ruling.** "Wanted, as two phases that ship as two separate
implementation PRs. Phase 1 (small, first)." Phase 1 is FR-001 to
FR-004; phase 2 is FR-005 to FR-012. Neither PR carries the other's
requirements.

**Why it is the owner's.** They stated it as the shape of the delivery,
not as a preference to be weighed. §8's numbering is the only place the
split is recorded, so a PR that mixes the two is visible in review.
