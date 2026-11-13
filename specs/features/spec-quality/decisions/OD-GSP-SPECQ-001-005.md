id: OD-GSP-SPECQ-001-005
title: Is the paraphrase file keyed to the document or to the PR?
status: proposed
decided_by: drafter (delegated by the owner, 2026-11-09)
date: 2026-11-10
scope: ENS-GSP-SPECQ-001 §0.4, §4, §5, FR-017 item 2
supersedes: none
enforced_by: tests/specq (FR-021 case 3, the printed path and the file)
revisit_when: two PRs amend one document at once often enough that …
---
**revisit_when:** two PRs amend one document at once often enough that
losing the first paraphrase costs more than having two files per
document, in which case the key becomes `pr<N>` and the one-line change
is FR-017 item 2's slug expression

**The call taken: to the document.** `<id>` in
`$GSP_CACHE/paraphrase-<id>.md` is the document's own
`**Specification ID:**`, slugged by the rule `bin/gsp:5570-5571`
already uses, so a PR number and a path naming the same document write
the same file. FR-017 item 2 holds the rule; this record does not
restate it further (ENS-WORKFLOW-001 FR-019).

The change the owner accepted (OD-E06-1) fixed the file-name shape,
`paraphrase-<id>.md`, and not what `<id>` resolves to, so the call is
the drafter's and is recorded `proposed` (ENS-WORKFLOW-001 FR-020).

Why this default. The reader of the file is the owner, at the moment of
merging one document, and the question they ask is "where is the
paraphrase of this document" — not "of this PR". Keying it to the
document answers that question with one path the command prints and
`gsp paraphrase <spec>` reproduces later without a PR number in hand.

What the call costs, stated in ENS-GSP-SPECQ-001 §5 and accepted here:
two PRs amending one document overwrite each other's paraphrase, and a
second read of the same document overwrites the first. Nothing warns;
the file is cache, not corpus, and no test can tell a deliberate re-read
from a lost one. Keying it to `pr<N>` trades that for the opposite
cost — one document accumulating a file per PR, none of them findable
from the document's own id.
