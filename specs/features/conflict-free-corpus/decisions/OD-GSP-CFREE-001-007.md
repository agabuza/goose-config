id: OD-GSP-CFREE-001-007
title: What does the own change exclude, and what refuses to carry?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §5.3, FR-007, FR-008, FR-010
supersedes: none
enforced_by: ENS-GSP-CFREE-001 FR-007, FR-010
revisit_when: a carried verdict is followed by a defect at the new head
---
**The question.** The brief said "generated files excluded" and asked
for "own change" to be defined precisely and testably. Which paths are
excluded, and does anything else carry with the verdict?

**The exclusion is one path: `specs/state`.** After FR-001 nothing is
tracked there in this repository, so the exclusion matches nothing
here. It is kept for `agabuza/ensans-storefront`, which still commits
its generated state, so the definition is the same sentence in both
corpora (H-06). No other path is excluded: `specs/index.json` is not
committed (ENS-GSP-CORPUS-001 FR-008), and every other generated
artefact already lives under `$GSP_CACHE`.

**Why the current merge base, not the judged one.** Merging the
integration branch moves the merge base forward. Computing the digest
against the current base means a merge that touched no line the PR also
touched produces an identical stream, and a merge that did touch such a
line produces a different one - which is correct, because the PR's own
change against its base has genuinely changed and no reviewer has seen
it. `--full-index` makes the stream a function of content alone.

**Two things do not carry.**

- **The gate.** `bash tests/run` is per head (ENS-GSP-GATES-001), and a
  merge of the integration branch can break a build whose own change is
  byte-identical. `run_gates` runs at the carried head regardless, and
  a carried READY never overrides a red gate.
- **The owner notification.** ENS-GSP-OWNER-001 FR-014 fires one
  ready-for-owner-merge event from the acknowledgement's single write
  site. A carry is the same verdict at a new head, not a second event.

**What a wider exclusion would cost.** Excluding, say, `specs/changes/`
or a `**Map:**` line would let a specification PR change a reviewed
document and keep its verdict. The exclusion is for files no human
wrote, and nothing else.
