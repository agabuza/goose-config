id: OD-GSP-COCKPIT-001-013
title: Does this unit introduce a new `GSP_*` environment name?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §3.4, FR-002
supersedes: none
enforced_by: tests/cockpit FR-002; tests/skill FR-019 check 2
revisit_when: the GSP_* namespace freeze is lifted
---
**revisit_when:** ENS-GSP-SKEPTIC-001 FR-043's namespace freeze is
lifted, or narrowed to the Skeptic's own unit.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. No new `GSP_*` name. The lanes root is
read from `LAUNCH_DIR`, the seam `scripts/launch:74` already reads, with
the same `~/.cache/gsp-lanes` default. Every per-invocation choice
arrives on `sys.argv`.

**Why.** FR-043's acceptance froze that namespace corpus-wide, which
`tests/install:714-720` records in terms: a reintroduced override there
"would red `tests/skeptic` instead of this arm". `LAUNCH_DIR` and
`LAUNCH_GSP` are deliberately not `GSP_*`-named for a related reason
`scripts/launch:21-25` states — so the drift guard's "every `GSP_*` the
skill names is read by the code" check stays meaningful — and reusing
them keeps both properties.
