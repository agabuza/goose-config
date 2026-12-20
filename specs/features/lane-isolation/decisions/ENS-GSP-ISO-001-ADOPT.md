id: ENS-GSP-ISO-001-ADOPT
title: Does the owner adopt ENS-GSP-ISO-001 as drafted?
status: accepted
decided_by: owner (2026-12-16, in session; logged on the owner's …
date: 2026-12-17
scope: ENS-GSP-ISO-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: PR #266 does not merge, which strikes this acceptance
---
**decided_by:** owner (2026-12-16, in session; logged on the owner's
behalf by the operator, confirmed by merge of PR #266)

**revisit_when:** PR #266 does not merge, which strikes this
acceptance

**Owner decision, 2026-12-16, in session: accepted.** Answering the
orchestrator landscape review, the owner said: "ADOPT ... S1 Sandbox
the lanes ... S3 Start lanes with host skills and settings switched
off." This status supersedes the drafting text below: where it calls
this record `proposed` or awaiting the owner, it records how the
record was drafted, not its standing now.

**What is licensed before PR #266 merges.** In the same exchange the
owner said: "I allow you to start draft implementation PRs on top of
SPEC PRs in READY state without blockers" and "you can log a waiver
on my behalf if spec-freez refuses to build against the spec that
isn't merged yet." That restates `OD-GSP-INSTALL-001-001`'s standing
rule for this unit rather than adding a second one: drafting MAY
begin now, and MERGE stays with the owner (house rule 5). This record
licenses only DRAFT implementation before PR #266 merges; it is not
itself the merge.

**What the owner may still do.** The owner may strike this acceptance
by not merging PR #266. Nothing here binds past that: an `accepted`
status that never reaches `main` is a record this corpus never reads,
exactly as `specs/state/decisions.md` is only ever regenerated against
a merged head.

**What is already decided, and is not this.** The owner stated the two
phases, the deferral of scoped tokens, the one opt-out variable and the
refusal-rather-than-run rule in the 2026-12-16 brief. Those are
`OD-GSP-ISO-001-001` to `-004`, `accepted`. This record is the document
as a whole.

**What accepting it costs.** One environment export and one wrapper in
`goose_run`, one gsp-written directory per run under `$GSP_CACHE`, one
`GSP_*` name, one `sandbox` incident kind, and — for FR-009 — one new
host package the owner must choose (§0.4).

`enforced_by` is `none` because an adoption is not a testable property
of the tree; the `revisit_when` above is the whole trigger.
