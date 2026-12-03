| 1.3.0 | 2026-12-03 | The owner's rework instruction after first use |
| | | against the live lanes root: a recordless stream infers |
| | | its cache from its own log instead of folding into |
| | | `unattributed`, and a spec-command token is only taken as |
| | | a run id when shaped like a path or a slug (FR-045); a |
| | | default view groups by project -> PR -> workflow step -> |
| | | agent call, shows active and recent work first, and |
| | | reorders every refresh, narrowing "nothing reorders while |
| | | live" to selection and expansion alone (FR-051, FR-024, |
| | | OD-GSP-COCKPIT-001-017); a TL;DR, composed by `bin/gsp` |
| | | at a step boundary (FR-046, OD-018); a call-start marker |
| | | in new `retro/inflight.tsv` (FR-047, OD-020); a PR's |
| | | title/state/finish time from an opportunistic capture and |
| | | `gsp cockpit sync` (FR-048, FR-056, OD-018); a prompt view |
| | | from the recipe file and recorded parameters, no new |
| | | artifact (FR-049, OD-021); one `clean)` line sweeps the |
| | | two new per-PR files (FR-050, OD-021); step boxes derived |
| | | from recorded events and the ladder's own certain next |
| | | step (FR-052, FR-053); detail content widened (FR-054); |
| | | snapshot schema bumped to 2 (FR-055). Every PR of this |
| | | rework targets `feat/gsp-cockpit-v2` (FR-042, revised). |
