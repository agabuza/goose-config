id: OD-GSP-COCKPIT-001-027
title: What is the precedence for a PR group's class when its streams
  and its synced PR state disagree?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.17 (new), FR-060 (new)
supersedes: none
enforced_by: tests/cockpit FR-060
revisit_when: a group's class gains a source beyond streams and sync
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found `pr250`'s group reading `failed` although
the PR is `merged`, because one of its streams exited 143. Verified
against the code: `rollup()` (`libexec/gsp-cockpit:3949-3956`) returns
the first name from a fixed worst-first order (`failed`, `orphaned`,
`needs-owner`, `stall-suspected`, `waiting`, `running`, `starting`,
`finished`) found among a group's own stream states, and never
consults `pr_state` at all. Settled: a PR group's class is computed in
this precedence —

1. a synced terminal PR state (`merged` or `closed`, from FR-048/FR-056)
   outranks every stream state and sets the group's class to
   `merged`/`closed` directly;
2. failing that, a later-timestamped successful step (a clean round, a
   ready-ack, a clean Skeptic verdict — §5.16's own event order) that
   postdates a stream's failing exit outranks that earlier failure,
   and the group's class is the later step's own outcome;
3. failing both, `rollup()`'s existing worst-first order over the
   group's streams applies exactly as today.

The failing stream itself is never hidden: it keeps its own `failed`
row, visible under the group, under all three branches — only the
**group's own** summary class changes.

**Why precedence over replacing `rollup`.** A later success or a
synced terminal state is evidence the *group* moved past an earlier
failure; it says nothing about whether that one stream's own exit code
should be relabelled. Keeping the stream's row exactly as `rollup`
already computes it, while only the group-level summary gains this
precedence, changes the one thing that was actually wrong (the
operator reading "failed" on a PR already merged) without inventing a
new meaning for any stream's own state.
