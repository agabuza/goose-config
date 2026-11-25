id: OD-GSP-SKEPTIC-001-022
title: What is the ask record keyed by, and where does the owner see it?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §5.6, §5.13, FR-037
supersedes: none
enforced_by: tests/skeptic, FR-037's record, lineage and PR-body cases
revisit_when: two asks collide on one digest, or a lineage resolves to
---
**enforced_by:** `tests/skeptic`, FR-037's cases — the record validates
after an ask, `lineage` is written when the lane resolves the document,
`build` finds the ask by it, the PR body carries the ask block above
`gsp body`'s two lines, and the PR-point comment carries the
`prior ask verdict` line.

**revisit_when:** two different briefs collide on one digest, or a
lineage resolves to two documents, either of which would mean the key
is not identifying what it claims to.

**The call taken: an ask id, a digest of repository and brief.** At ask
time there is no PR, no branch and usually no document path, so the
record is `$GSP_CACHE/skeptic/ask-<askid12>.json`, keyed by a
twelve-character digest of the target repository and the brief text, in
§5.6's existing format with `mode: ask`. The verdict is **printed**,
not posted: there is nothing to post to.

**Why a digest of the brief and not a date, a branch or a path.** The
brief is the only artefact that exists when the question is asked. The
digest also buys the re-ask rule for nothing: a revised brief is a new
id, so a re-run after a *go slimmer* answer is a new question by
construction, and an unrevised brief is the same id, so nothing
re-asks what it already answered. A date-keyed record would re-ask an
unchanged brief; a path-keyed one would answer for a document nobody
has written.

**How the owner sees one lineage and not three questions.** When the
lane opens its PR it appends one ask block to the body — verdict,
surviving points, the owner's answer — and the PR-level Skeptic prints
`prior ask verdict: <V> (<ask-id>)` in its own comment, while the
per-head record carries `ask_id`. `gsp decide <pr>` therefore shows the
ask verdict under the PR verdict in one sitting, which is the shape
`gsp decide` already has for everything else open on a PR.

**Where the block goes in the body, and why that matters.** Above the
two literal lines ENS-GSP-PROV-001 FR-003 appends, so that document's
"the last two lines are the shell-appended ones" property is preserved
byte for byte and no clause of it moves for this.

**The one link this record does not make.** A receipt's own fields are
ENS-GSP-PROV-001's. The `Skeptic-Ask: <ask-id>` line is ordered as
FR-031's third follow-up specpr, and until it merges the ask id is
reachable from a receipt only by reading the PR body the receipt names.
Claiming the field here would be claiming a reader that does not exist.

**Alternatives considered.** Record the ask only once a PR exists —
rejected: the stop has to fire before the drafting call that would
create the PR. A record under `specs/**/decisions/` — rejected for
`-014`'s reason, one level earlier: the answer is about one request,
not about the corpus. A longer digest — rejected: twelve characters is
the width `$GSP_CACHE/skeptic/pr<N>-<head12>.json` already uses, and a
collision is a `revisit_when` rather than a design parameter.

**What reversing it changes.** One key in `libexec/gsp-skeptic record`
and the ask record's filename pattern; the three hand-off rows of §5.13
are unaffected by which key is used.
