id: OD-GSP-COCKPIT-001-016
title: Is a renamed `<tag>.old.<digits>` run directory its own stream?
status: accepted
decided_by: owner (by merge of PR #PRNUM)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §5.1, FR-002, FR-043
supersedes: none
enforced_by: tests/cockpit FR-043
revisit_when: the launcher stops renaming a finished run before reuse
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 instruction — "keep iterating over the requirements of the
cockpit until it is fully ready for me to merge" and "unblock yourself
by making decisions rather than waiting on me" — delegates this call,
effective on merge of PR #PRNUM. A directory named `<tag>.old.<digits>`
is an earlier attempt of stream `<tag>`, hidden until `<tag>` is
expanded like any attempt, and is never shown as a stream of its own.

**Why.** The operator's drivers rename a finished run directory to
`<tag>.old.<epoch>` before reusing the tag, and each rename holds its
own `log`, `status` and `pid` under FR-002's stream test, so without
this rule each rename reads as a second, unrelated stream
(`ck-b1.old.1796189563`) rather than as `ck-b1`'s own history.

**The smallest rule, not the most general one.** A full attempt model
for a renamed directory — its own ledger join, its own progress events
— is not built here. The rename is recognised by name alone and nested
under its tag; a later record may still ask for more.
