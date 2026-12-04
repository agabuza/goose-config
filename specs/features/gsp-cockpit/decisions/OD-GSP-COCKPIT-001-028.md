id: OD-GSP-COCKPIT-001-028
title: What recorded evidence settles when a workflow step is `done`?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.16, FR-061 (new)
supersedes: none
enforced_by: tests/cockpit FR-061
revisit_when: a step's own agent calls can outlive the step boundary
  that currently closes it
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found `pr441`'s `fix 1` step reading `current`
although its only agent call had already finished at 01:58:10.
Verified against the code: `build_steps()` (`libexec/gsp-cockpit:1844-1869`)
marks exactly the **last** step `current` whenever the group as a
whole is still in a live class (`active`, the group-wide flag passed
in from `group_class in LIVE_CLASSES`, line 2040) — a group-level
check, never a check of whether *that step's own* last agent call
carries a recorded end timestamp. Settled: a step is `done` once every
agent call that reached it (§5.11) carries a `finished` time — from
the matching end-of-call ledger row, not merely from its
`inflight.tsv` marker being removed, since removal can race the ledger
write (§9's own "crash between the two" row) — regardless of whether
the group it belongs to is still live overall; a step with no agent
call that has yet ended, or none that has started, is `current` only
when it is the group's last recorded (or certain-next, per FR-052)
step and the group is live, exactly as today otherwise.

**Why per-step evidence and not a narrower group check.** The defect
is specifically that step state was borrowed from a group-wide signal
instead of asking the one question that actually answers it: has this
step's own work finished. Scoping the fix to the step's own calls,
rather than to a different group-wide flag, cannot regress for a
group that is genuinely still mid-step, because such a step has no
call with a `finished` time yet by construction.
