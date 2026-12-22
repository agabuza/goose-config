| 1.3.10 | 2026-12-22 | Issue #312: §3.1's table named the previous |
| | | (unrelated) `case_round_cap_reason`/`case_round_cap_grant` block's |
| | | lines for two rows - `timeout_for` at `bin/gsp:1316` and |
| | | `max_turns_floor` at `bin/gsp:1345` - carried forward still wrong by |
| | | an earlier citation cleanup. Corrected to where each function is |
| | | actually defined: `bin/gsp:1763` and `bin/gsp:1795`. The table's |
| | | third named row, `quota_lane_gate` at `bin/gsp:1478`, was checked |
| | | against the same head and already names the right line; left |
| | | unchanged. No other citation in this document is touched, |
| | | including the table's clone/lock rows, whose drift is structural |
| | | (the block they name was since extracted into its own function) |
| | | and is tracked by issue #313, not this one. |
