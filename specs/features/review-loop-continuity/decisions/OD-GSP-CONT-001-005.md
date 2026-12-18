id: OD-GSP-CONT-001-005
title: Size GSP_NOTRUN_RETRIES at 1; no retry on a zero-wait quota
  exhaustion
status: accepted
decided_by: owner (by merge of PR #263)
date: 2026-12-16
scope: ENS-GSP-CONT-001 FR-021, FR-022
supersedes: none
enforced_by: ENS-GSP-CONT-001 FR-022
revisit_when: the no-verdict rate by failure class over the first 100
  post-#260 `pr-review` calls exists and is read
---

**The call taken.** The Skeptic's SLIMMER verdict on PR #263 (head
5726f0b, point 2) asked to defer FR-021/FR-022's new retry mechanism
entirely to a follow-up spec, landing only FR-020/FR-023/FR-024/FR-025
now, because the PR's own §2 re-measurement found 0 `pr-review` calls
since #258/#260 merged — no post-fix data exists yet to size a retry
count or to confirm the retryable classes actually benefit from a
second attempt.

The owner (2026-12-16, proposal R1) takes this in part: "a lost
verdict is not a round" is adopted with a bounded retry, so FR-021 and
FR-022 stay in this PR rather than splitting into a second one. The
Skeptic's full-deferral alternative is declined: the behaviour it
would defer is not new in kind — a round that produces no verdict
already gets a manual "re-run the same command" instruction (§2);
FR-022 only bounds and automates a retry an operator already performs
by hand, and splitting that into a second spec PR buys no additional
safety that a conservative default does not already give.

What is taken from the Skeptic's point: `GSP_NOTRUN_RETRIES`'s default
is lowered from `GSP_RETRIES`'s same-rung convention of 2 to **1**,
and the figure is provisional. It is raised above 1 only once the
measurement below exists and is read.

**The measurement that must exist first.** The no-verdict rate, by
`classify_out` failure class, over the first 100 `pr-review` calls
recorded in `fallback.log` after this PR ships. Until that sample
exists, 1 is the number this record can defend; 2 was carried from a
different layer's convention (`GSP_RETRIES`, a same-rung retry) with
no evidence of its own that a whole-ladder NOT_RUN retry benefits from
a second attempt rather than a first.

**The Skeptic's point 1 is taken as written.** A `quota`-classed
ladder exhaustion under `GSP_WAIT_MAX=0` — the bare `review`/`fix`
default — gets no automatic retry at all: the round resolves NOT_RUN
on the first exhaustion, the same treatment `auth` and `fail` already
get (FR-021). A retry fired with no wait would only repeat the same
rejection the quota window just gave; it is not a second attempt in
any useful sense.

**Alternatives considered and rejected.** The Skeptic's full deferral
of FR-021/FR-022 to a follow-up spec — rejected above. A higher
provisional default (2, unchanged) — rejected for the same reason the
Skeptic raised: no data exists yet to size it either way, and 1 is the
smaller commitment to walk back. Retrying a zero-wait `quota`
exhaustion immediately, as FR-022 read before this record — rejected
per the Skeptic's point 1: an immediate retry with no backoff repeats
the same failure rather than giving it any chance to clear.

**What reversing it changes.** Raising `GSP_NOTRUN_RETRIES`'s default
above 1 is a one-line edit to FR-022 and its test fixture's attempt
count, made only after the measurement above is read; it does not
reopen FR-020/FR-023/FR-024/FR-025, which this PR lands regardless.
Retrying a zero-wait `quota` exhaustion again would be a separate
reversal of FR-022's no-retry clause, made only with evidence that an
immediate retry there clears more than it wastes.
