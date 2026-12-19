id: OD-GSP-SPECQ-001-006
title: Is the comprehension-first round built, and as what?
status: accepted
decided_by: owner
date: 2026-12-16
scope: ENS-GSP-SPECQ-001 §0.4, §1, §4, §5, §6.11 FR-026..FR-029, §7, §8
supersedes: none
enforced_by: tests/specq (FR-026..FR-028); FR-029 is a retro measure …
revisit_when: FR-029's after-mean is not lower than its before-mean …
---
**enforced_by:** `tests/specq` for FR-026 (off by default), FR-027 (the
pre-round-1 call and the round-2-skips-it fixture) and FR-028 (the `gh`
log bounding it to one call per document); FR-029 has no gate case —
it is a retro measure, the same distinction §5 and §8 already draw for
sincerity and fidelity

**revisit_when:** FR-029's after-mean (20 spec PRs) is not lower than
its before-mean (20 spec PRs) — then FR-026 through FR-029 are removed
in a follow-up specpr, leaving §6.8's `gsp paraphrase` untouched

**Accepted: a measured trial, not a committed feature.** Owner
decision, 2026-12-16 (ADOPT), on the orchestrator landscape review of
the same date: 27 of 63 goose-config PRs merged in the prior four weeks
were specs (re-measured 2026-12-17 at 27 of 60, ENS-GSP-SPECQ-001 §2),
and spec-review rounds are where much of that loop's time goes. The
proposal this accepts is the shape stated in the brief, not a
guarantee that it works — the owner's own confidence in it is low,
because round count is mostly driven by factual and structural
findings a paraphrase cannot see, not comprehension gaps. §6.11 builds
the mechanism and the test that can prove that doubt right.

What it settles.

1. **The mechanism reuses §6.8, it does not duplicate it.** `gsp
   specreview`'s own `specreview)` arm calls the existing `gsp
   paraphrase <pr>` once, before its `exec` into the review arm — no
   new recipe, no new cache shape, no change to `gsp paraphrase`
   itself (FR-027).
2. **One call per spec PR, enforced by reuse, not by new state.**
   FR-017's own cache file, keyed to the document
   (OD-GSP-SPECQ-001-005), is the one-shot marker: present, the step
   is skipped; absent, it runs once. FR-028 states the bound this
   buys for free.
3. **Off by default, one variable, no second seam.**
   `GSP_SPECQ_COMPREHENSION_FIRST=1` turns it on; unset is off. FR-026
   is the whole of it.
4. **The comparison is deterministic, not a second model call.** The
   paraphrase's own third and fourth headings — a section it could not
   restate, a term it flagged — are the mismatch list the brief asks
   for; a second call to diff the paraphrase against the document was
   rejected to hold the one-call bound (§4).
5. **The keep-or-remove measure is stated before the trial runs, not
   invented after.** FR-029 names its source (ENS-GSP-METRICS-001's
   `C1`, never `usage_ledger` — ENS-GSP-TELE-001 §2 shows why), its
   window (20 spec PRs each side) and its removal condition, so a null
   result is actionable rather than argued about later.

What it knowingly leaves weak, each carried as a row of
ENS-GSP-SPECQ-001 §5. The marker file is shared with an owner's own
manual `gsp paraphrase` run, so a coincidental prior read can silently
stand in for round 1's step. The operator pays a second, free,
local-only `gsp specreview` call on a PR's first round. And the
measure itself may show nothing, because the premise it tests — that
comprehension gaps, not factual ones, are driving rounds — may simply
be wrong; that is the question the trial exists to answer, not to
assume.
