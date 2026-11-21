id: OD-GSP-SKEPTIC-001-010
title: Does the Skeptic take its own clone, or reuse the review clone?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §3.1, §5.3, FR-007
supersedes: none
enforced_by: tests/skeptic, FR-007's "exactly once in bin/gsp" case
revisit_when: a Skeptic run and a review round are wanted concurrently
---
**revisit_when:** a Skeptic run and a review round are wanted
concurrently on one PR, which the shared lock forbids.

**The call taken: reuse.** The lock-clone-clean-detach block of
`review)` (`bin/gsp:5558-5645`) is extracted verbatim into one
function, `review_clone_sync <pr>`, called by `review)` and by
`skeptic)`. Both arms share `$REVIEWS/review-pr<N>` and
`$CACHE/review-pr<N>.lock`. The `pnpm` bootstrap that follows the block
stays in `review)`: the Skeptic runs no gate.

**Why.** A second clone would be a second full working tree per PR on
disk, a second lock, a second place that writes `DISABLED-BY-GSP`, and
a second copy of the behind-limit check — for a tree the review clone
already holds at the same head. The lane runs **after** review and
never beside it, so sharing the lock costs no waiting in the normal
case.

**Why this one is load-bearing beyond disk.** Code mode's third
question is "is anything completely new where something existing should
have been used". A lane that ships with a second clone it did not need
has failed its own question, and nobody reviewing it afterwards would
be able to take it seriously.

**What the extraction must not change.** The block moves verbatim.
`tests/run`'s existing review cases are the regression test: if the
extraction altered the fetch, the detach or the behind-limit refusal,
they red.

**What reversing it changes.** `skeptic)` takes
`$REVIEWS/skeptic-pr<N>` and its own lock, the extracted function keeps
one caller, and FR-007's three "exactly once" assertions become "twice".
