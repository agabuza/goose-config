id: OD-GSP-SKEPTIC-001-014
title: When the head moves, does the earlier resolution stand?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §5.8, FR-012, FR-020
supersedes: none
enforced_by: tests/skeptic, FR-020's three head-move cases
revisit_when: a trivial push - a comment typo, a changelog line - is
---
**revisit_when:** a trivial push (a comment typo, a changelog line)
re-asks a question the owner has just answered, often enough to be
annoying rather than correct.

**The call taken: only across a byte-identical diff.** A verdict and
its resolution are both bound to one head sha. On a head move,
`libexec/gsp-skeptic` compares the digest of
`git diff <merge-base>..<head>`:

- **equal** — rebase, amend, force-push with no content change: the
  record is copied forward with `carried_from: <old head12>`, the
  resolution included, and the earlier resolution **stands**. No
  comment, no model call.
- **different** — the next READY head gets one new question, carrying
  `prior_resolution: <outcome> at <old head12>` into the record and
  the comment. The earlier resolution does **not** stand.

**Why the digest and not the file list, the line count or a
threshold.** A file list cannot tell a rebase from a rewrite. A line
count needs a threshold, and any threshold is a number a change can sit
just under. The digest is a fact the pusher cannot restate: either the
tree being judged is the same tree, or it is not.

**Why a changed diff must re-ask rather than inherit.** A per-PR answer
is exactly the shape `agabuza/ensans-storefront#71` had, as
ENS-GSP-FREEZE-001 §2.1 records: one recorded deviation, then five
further changes travelling under it. A *go slimmer* answer is
**expected** to change the diff, so inheriting it would license the
change it objected to.

**Why the earlier resolution is still carried as context.** The new
question is not asked from zero: `prior_resolution` is printed in the
new comment, so a reader sees "the last head went slimmer at abc123;
here is what came back" rather than the same question twice.

**What reversing it changes.** One comparison in `record`, and FR-020's
three cases collapse to two.
