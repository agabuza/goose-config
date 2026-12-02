id: OD-GSP-COCKPIT-001-012
title: Where does the stall threshold come from?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §5.6, FR-012
supersedes: none
enforced_by: tests/cockpit FR-012, asserted against bin/gsp's own table
revisit_when: the owner answers §0.4 item 2
---
**revisit_when:** the owner answers §0.4 item 2, deciding whether the
cockpit needs a number of its own.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. `timeout_for(<recipe>)` —
ENS-GSP-HARD-001 FR-005's per-role budget at `bin/gsp:1367` — for the
recipe named by the stream's newest ledger row, and the catch-all 600 s
where there is none. No second table of seconds is written.

**Why that number.** It is the budget the call is actually running
under, so "older than its own budget" is the honest reading of "it
should have finished by now". A threshold of this unit's own invention
would disagree with the kill the lane is about to receive, and §9 lists
that disagreement as the risk a second table creates.

**Why the suite asserts the agreement.** FR-012 compares this unit's
thresholds against `bin/gsp`'s own `timeout_for` for every recipe it
names, so a future change to one cannot silently leave the other
behind. The `GSP_TIMEOUT_<ROLE>` override is honoured by reading that
function's inputs rather than re-deriving them.
