id: OD-GSP-ASBUILT-001-001
title: Does the sweep run on a cadence, or only when a human runs it?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-ASBUILT-001 FR-004, FR-016, FR-017, FR-018, FR-019
supersedes: none
enforced_by: tests/asbuilt (FR-016 due cases, FR-017 unaffected, FR-018 lock)
revisit_when: an `auto` record shows the interval elapsing without a …
---
**scope:** ENS-GSP-ASBUILT-001 FR-004 (the arm still reads no clock),
FR-016–FR-019 (the trigger, the detach, the lock, the two variables)

**revisit_when:** an `auto` record shows the interval elapsing without a
completed sweep twice over, which would mean the interval is gating
progress rather than spend

**Owner decision, 2026-11-10 (binding): the sweep runs automatically
when it is due.** This answers the record against the default it was
drafted to. When the last completed sweep is more than 14 days old,
`gsp` starts one itself: the check runs at the start of a primary
command — `gsp define`, `gsp build`, `gsp build-pr`, and no machinery
command and not `gsp asbuilt` itself — and launches
`gsp asbuilt --max 5` detached, with its own log under
`$GSP_CACHE/asbuilt/`, so it never blocks, slows or changes the outcome
of the command the operator ran. The sweep keeps its per-document quota
preflight (FR-008), so it cannot starve a live review loop; a sweep
stopped by quota does not advance the swept sha and is retried on a
later command start. At most one automatic sweep runs at a time, behind
a lock under `$GSP_CACHE`. `GSP_ASBUILT_AUTO=0` disables the trigger and
`GSP_ASBUILT_EVERY_DAYS` (default 14) is the interval. "Last completed"
is the date of the state file's last advance; no state file at all
counts as due.

**What the drafting had to choose.** The dictation fixes the trigger,
not the arithmetic of "last advance", and read as the `sweep` line alone
it never advances in this repository (§2: every selection truncates at
`--max 5`), so a sweep would launch at every primary command for ever.
FR-016 therefore reads *any* later advance — a `doc` line, or an `auto`
line from a sweep that spent something — as resetting the interval, and
exempts only the case the owner named: a sweep stopped at the quota
preflight having verified nothing spent nothing and is retried. The cost
of that reading is stated in FR-016 and in §6: a truncated sweep reaches
the rest of its selection at the next interval or by a manual run,
rather than immediately. If the owner prefers the other reading,
FR-016's clause 2 is the only thing that changes.

**The superseded reasoning, kept for the record.** This record was
drafted `proposed` at manual only because §2 measured that selection
does not make a periodic sweep cheap: a weekly window selects 20–33 of
39 storefront documents, so the obvious cadence would schedule close to
a full pass and only `--max` would bound the spend. That measurement
still stands. What the owner's answer settles is that regularity is
worth having anyway, and that `--max`, the per-document quota preflight
and the interval are a sufficient bound together. The old conclusion —
"a cadence would buy regularity, not cheapness" — was right about the
trade and wrong about its worth.

What moved in §4: FR-004 keeps its no-clock rule, now scoped explicitly
to the arm; §4.7 is new (FR-016–FR-019); FR-003 gains the `auto` record
and the `state due` predicate; §5's non-goal became a scheduler rather
than a cadence; the hand-off table moved to §4.8.

**v1.0.3, on "at most one automatic sweep".** The dictation bounds
automatic sweeps; v1.0.2 read that as exempting a manual `gsp asbuilt`
from the lock, which left two sweeps racing the same
`$GSP_CACHE/verify-*` paths, dated report and state file — paths §0.7
holds out of scope, so they cannot be made per-sweep. FR-018's lock is
now the one lock every sweep takes, and FR-004's `--auto` tells the
two apart for the `auto` record and for what a blocked run prints.
Stronger than the dictation, in the direction it argues for; if the
owner wants a manual run able to pre-empt instead, FR-018's two bullets
are what change.
