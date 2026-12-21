id: OD-GSP-METRICS-001-005
title: The weekly run is automatic, background, and has no preflight
status: accepted
decided_by: owner (2026-11-13, problem statement)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-023, FR-024, FR-025, FR-026
supersedes: none
enforced_by: tests/metrics (the trigger cases); tests/run's export
revisit_when: a snapshot is ever measured taking long enough that a …
---
**scope:** ENS-GSP-METRICS-001 FR-023, FR-024, FR-025, FR-026

**revisit_when:** a snapshot is ever measured taking long enough that
a detached run can still be writing when the next command starts

**Accepted, the owner's own words.** The snapshot runs automatically
in the background at command start, "like the ASBUILT auto-trigger:
once per 7 days", and the owner stated that the quota preflight "is
not needed - it is local and free". It is off in tests and under
`gsp run` the way `GSP_ASBUILT_AUTO` is.

Two drafting notes that do not change the decision. First, the
as-built trigger's own cadence default is fourteen days
(`bin/gsp:mark_verdict_partial`, `GSP_ASBUILT_EVERY_DAYS:-14`), not seven; the
seven
days here is this unit's weekly cadence, and FR-023 states it in its
own variable rather than borrowing that one. Second, "like the
ASBUILT auto-trigger" is read as the *block's* discipline —
ENS-GSP-ASBUILT-001 FR-017's three properties — which FR-025 restates
and which is the part worth copying.
