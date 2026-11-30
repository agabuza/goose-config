| 1.0.11 | 2026-11-30 | Round 1 (PR #221): FR-006 item 5 gates `gh pr |
| | | list --state merged` behind a cached `merged_checked_at` window |
| | | instead of calling it on every invocation; FR-007 drops the |
| | | status-specific second drift call, since the unchanged |
| | | command-start hook already covers it; FR-010 names its `gh pr |
| | | list --head` lookup. |
