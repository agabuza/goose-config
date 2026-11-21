id: OD-GSP-SKEPTIC-001-004
title: What does the Skeptic ask of an implementation PR?
status: accepted
decided_by: owner (2026-11-20, issue #171 and the problem statement)
date: 2026-11-20
scope: ENS-GSP-SKEPTIC-001 §5.2, §5.4, FR-003, FR-005
supersedes: none
enforced_by: tests/skeptic, FR-005's four-question case
revisit_when: a fifth technical question is wanted, or one of the four
---
**revisit_when:** a fifth technical question is wanted, or one of the
four is found never to produce a surviving point.

**The call, the owner's own.** Technical, four questions, over the
implementation **and** its specification. In the owner's words:
"Implementation PR focus (technical, covers the implementation AND its
specification): would a different implementation approach have been
better; is anything built out of line with the repository's
conventions; is anything completely new where something existing should
have been used; is anything redundant."

**What that fixes in mechanism.** `recipes/skeptic.yaml`'s code-mode
block is a closed list of exactly those four, in that order (FR-005),
and the prompt names the governing specification as part of the subject
rather than as context.

**One consequence for the mode rule.** Because code mode covers the
specification too, a PR that changes both code and `specs/` resolves to
**code** mode, not spec mode (§5.2, FR-003). The alternative — running
both modes on a mixed PR — would produce two owner questions for one
head, which `OD-GSP-SKEPTIC-001-001`'s "exactly one" forbids.

**Not reopened here.** §5.4 is written to this record.
