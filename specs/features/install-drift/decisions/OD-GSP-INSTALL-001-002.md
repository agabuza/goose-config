id: OD-GSP-INSTALL-001-002
title: Look-back bound for the merged-but-not-landed check
status: accepted
decided_by: owner (by merge of PR #221)
date: 2026-11-30
scope: ENS-GSP-INSTALL-001 FR-006
supersedes: none
enforced_by: tests/install's FR-006 case (g) 7-day boundary fixtures
revisit_when: a merged-but-not-landed PR is found older than 7 days
  before detection
---

**The call taken.** Issue #210 asks the drift check to "state the
look-back bound once" without naming a number. #208 was found about 7
hours after merging, through an unrelated build failure, not through
any `gsp` check; a 7-day window catches that case (and any
slower-noticed one) well inside a single day of normal `gsp` use, at
the cost of one bounded `gh pr list --limit 50` call per cache
refresh — the existing 24-hour cache window this unit already uses for
the git fetch (FR-006 item 3), reused rather than given a second TTL
(§5's existing no-second-cache-layer non-goal). The look-back bound is
7 days.

**Alternatives considered.** A shorter bound (1-2 days) — rejected: it
would miss a #208-shaped case found later than that, which is exactly
what happened. A longer bound (30+ days, matching the issue's own
audit window) — rejected: it multiplies the `gh pr list --limit 50`
page size needed and the cost of every cache refresh for a class of
drift that, once surfaced once, the owner acts on quickly.

**What reversing it changes.** A different look-back number is a
one-line edit to FR-006 item 5 and its test fixture's "8 days ago"
boundary case.

**Superseded call.** This record previously also decided that FR-010
and FR-011 (STACKED PR-body marking, `gsp ready` refusal of a stacked
PR) stay in this amendment, over the Skeptic's ask point (ask
c0e2fbe6e534, point 1). The owner reversed that call directly
(2026-11-29 delegation, round on PR #221): FR-010/FR-011, their
acceptance cases, and this record's second call are removed; the
amendment's §5 now defers them to a separate amendment, with issue
#210 left open for them.
