| 1.3.0 | 2026-11-29 | Amendment for issue #216 (owner, 2026-11-29), |
| | | evidenced by #214: FR-019's per-PR run cap now counts a |
| | | verdict, not an attempt — a run resolved `unavailable` |
| | | (FR-021, FR-033) charges nothing, bounded instead by FR-033's |
| | | one walk per invocation and FR-022's one call per READY |
| | | branch, so no new counter is added. FR-033's resolution widens |
| | | from the one named fallback to every other checking-role rung |
| | | the profile lists, stepping past a skipped or hard-quota rung |
| | | to the next, even when `GSP_SKEPTIC_PROVIDER`/`_MODEL` pin the |
| | | first rung; no rung is asked twice, and ENS-GSP-INDEP-001 |
| | | FR-009's independence partition still applies, the writer's |
| | | own vendor serving as the same-vendor last resort §7 and |
| | | ENS-GSP-INDEP-001 FR-016 already allow. |
| | | `OD-GSP-SKEPTIC-001-032`, `status: accepted`, `decided_by: |
| | | owner (by merge of this PR)` per H-07. Ask mode (FR-043) is |
| | | unchanged. The circuit parking Codex on a stale reset time |
| | | while the free quota check read `ok` (#214) is out of scope, |
| | | owned by ENS-GSP-QUOTA-001. |
