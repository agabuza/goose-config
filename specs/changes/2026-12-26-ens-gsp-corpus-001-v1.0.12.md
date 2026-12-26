| 1.0.12 | 2026-12-26 | FR-012: `gsp build-pr` takes an optional |
| | | `--spec <id>` naming which changed specification to build when |
| | | a merged PR changes more than one; absent, today's resolution |
| | | and refusal are unchanged. Both the absent-id and wrong-id |
| | | refusals share one candidate-listing message naming the |
| | | `--spec <id>` form; selection stays inside `build-pr`, not |
| | | routed through ENS-GSP-SKEPTIC-001 FR-018's shared lookup. |
