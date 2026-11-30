| 1.0.14 | 2026-11-30 | Round 4 (PR #221): FR-010's acceptance text no |
| | | longer asserts `status`'s stdout begins with the `MERGED BUT NOT |
| | | LANDED` line — it now asserts that line prints before the existing |
| | | open-PR listing, matching the unconditional outbox-summary block |
| | | `status` already prints first (F1). |
