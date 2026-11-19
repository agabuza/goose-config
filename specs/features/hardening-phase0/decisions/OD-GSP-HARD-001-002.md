id: OD-GSP-HARD-001-002
title: Confirm spec-write's FR-005 timeout default
status: proposed
decided_by: owner
date: 2026-11-19
scope: ENS-GSP-HARD-001 FR-005
supersedes: OD-GSP-HARD-001-001 (spec-write value only)
enforced_by: tests/run (FR-005's spec-write resolution case)
revisit_when: spec-write is killed at 2400s while still working
---
**Proposed: spec-write's FR-005 default becomes 2400.** `spec-write`
(behind `gsp define`) had no named FR-005 default and fell to "every
other recipe" 600.

Reason: on 2026-11-19 (#165), `gsp define` for issue #45 was killed at
600s with nothing written. With `GSP_TIMEOUT_SPEC_WRITE=2400` set, the
writer finished, committed and opened PR #164. 2400 matches pr-fix,
the nearest read-then-write role and the value OD-GSP-HARD-001-001
already confirmed for it.

That same validating run was then reported as hung, because its stream
had finished its work without closing its pipe. That is a separate
observation about FR-005/FR-006's boundary, not a reason to change the
timeout value proposed here; it is recorded as a note under
FR-005/FR-006 in the specification, with no behaviour change asked of
this record.

This record does not reopen OD-GSP-HARD-001-001: every other FR-005
default it confirmed stands. It fills the one gap that record's
"every other recipe 600" catch-all left for spec-write, now that this
role has evidence of its own.

If the owner answers otherwise, FR-005's spec-write default takes the
owner's number instead of 2400, and FR-005's acceptance test is
written against that number.
