id: ENS-GSP-SKILL-001-ADOPT
title: Does the owner adopt ENS-GSP-SKILL-001 as drafted?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 (the whole document)
supersedes: none
enforced_by: tests/skill (FR-019, the drift guard over every pointer)
revisit_when: a run shows the skill was present and current and the §4.8 …
---
**revisit_when:** a run shows the skill was present and current and the
§4.8 mistakes still recurred, which would mean the procedure is wrong
rather than merely absent

**Accepted as drafted.** The owner asked for the unit on 2026-10-22 —
"create a skill for GSP usage, so that agents fully understand the GSP
workflows without having to go through all the GSP setup every time I
initiate a task" — and approved the analysis in §2 and the limits in §5
the same day.

What was approved is specifically the shape, not just the goal: an
operator procedure that points at `gsp`'s own output instead of copying
it (OD-GSP-SKILL-001-002), living in this repository and installed by
`sync-goose-config` (OD-GSP-SKILL-001-001), with a merge policy that is
no-merge by default (OD-GSP-SKILL-001-003), and gated by a test in the
same repository as the code it describes (§4.11 FR-019).

The two questions the owner left open — the skill's name and whether
the install is user-level — are recorded separately as `proposed`
(OD-GSP-SKILL-001-005 and -006). This adoption does not pre-empt
either: §4 is drafted to each default, and §0.4 states what changes if
either answer changes. Nothing in this document waits on them.

No gate attaches to this record beyond the acceptance it grants:
building the implementing PR may begin, and the §7 acceptance list and
H-05 govern the rest.
