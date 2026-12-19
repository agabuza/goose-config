id: OD-GSP-OBS-001-004
title: What ends the trial, and which way?
status: proposed
decided_by: owner
date: 2026-12-17
scope: ENS-GSP-OBS-001 §0.4, §7
supersedes: none
enforced_by: none
revisit_when: four weeks of lane ends have been observed
---
**The question.** The brief calls this a trial and names no exit. A
trial with no stated end is kept by inertia, which is the failure §7's
last row names.

**What is not decided, and is not this.** The owner stated the wanted
form, the four constraints and the three non-goals, and this document
is written to them. What they did not state is the measurement that
settles whether the observer is kept, widened into the daemon the
brief defers, or removed.

**The measurement this document proposes.** After four weeks: how many
lane ends produced a record, how many outcomes were `budget-spent` —
the 25 lanes §2 counted that reported success and were not done — and
how many pull requests the coverage test flagged. ENS-GSP-METRICS-001
owns weekly snapshots over `$GSP_CACHE` and is the place a kept
observer's figures would go; this unit adds no metric of its own and
no threshold.

**Why it is the owner's.** Removing the observer is cheap by
construction — `GSP_OBSERVE=off`, then one helper and one call site
deleted — and keeping it is a standing cost on every lane end. Which
of those is right is a judgement about their own working day.
