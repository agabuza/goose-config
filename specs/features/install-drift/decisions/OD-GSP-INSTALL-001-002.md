---
id: OD-GSP-INSTALL-001-002
title: Look-back bound for the merged-but-not-landed check, and whether
  FR-010/FR-011 stay in this unit despite the Skeptic's ask point
status: accepted
decided_by: owner (by merge of PR #221)
date: 2026-11-30
scope: ENS-GSP-INSTALL-001 FR-006, FR-010, FR-011
supersedes: none
enforced_by: tests/install's FR-006 case (g) 7-day boundary fixtures
revisit_when: a merged-but-not-landed PR is found older than 7 days
  before detection, or a non-lane PR-open path is found to need FR-010's
  line
---

**The calls taken.** Two, both delegated to this record rather than
left unstated:

1. **The look-back bound is 7 days.** Issue #210 asks the drift check
   to "state the look-back bound once" without naming a number. #208
   was found about 7 hours after merging, through an unrelated build
   failure, not through any `gsp` check; a 7-day window catches that
   case (and any slower-noticed one) well inside a single day of normal
   `gsp` use, at the cost of one bounded `gh pr list --limit 50` call
   per cache refresh — the existing 24-hour cache window this unit
   already uses for the git fetch (FR-006 item 3), reused rather than
   given a second TTL (§5's existing no-second-cache-layer non-goal).

2. **FR-010 and FR-011 stay in this amendment.** The Skeptic's ask
   verdict on this change (ask c0e2fbe6e534) raised point 1: STACKED
   body mutation and `gsp ready` refusal broaden an install-drift
   amendment into PR-lifecycle policy, and should defer to a separate
   operator-skill change. The owner's brief, read directly, states five
   numbered behaviour changes to specify, in place, with "each number
   once" as an explicit constraint — a preference already stated in the
   brief, which ENS-GSP-SKEPTIC-001 FR-040 (R1) makes binding over any
   advisory ask point. Taking the point would mean dropping two of the
   five numbered items the brief asked for, which FR-040 does not allow
   a drafting call to do. The point is recorded `not taken` for that
   reason; its underlying concern is still addressed, narrowly, by §5's
   added non-goal bounding FR-010 to lane-opened PR bodies only, with no
   new PR state or second refusal condition.

**Alternatives considered.** A shorter bound (1-2 days) — rejected: it
would miss a #208-shaped case found later than that, which is exactly
what happened. A longer bound (30+ days, matching the issue's own
audit window) — rejected: it multiplies the `gh pr list --limit 50`
page size needed and the cost of every cache refresh for a class of
drift that, once surfaced once, the owner acts on quickly. Deferring
FR-010/FR-011 to a separate operator-skill change, as the ask point
proposed — rejected per FR-040/R1 above; left open for the owner to
revisit directly, which this record's `revisit_when` and the Skeptic's
own point (preserved in the PR body) both keep visible.

**What reversing it changes.** A different look-back number is a
one-line edit to FR-006 item 5 and its test fixture's "8 days ago"
boundary case. Dropping FR-010/FR-011 removes §4.8 entire and this
record's second call, returning the amendment to exactly the Skeptic's
proposed SLIMMER scope.
