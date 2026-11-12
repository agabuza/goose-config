id: ENS-GSP-ASBUILT-001-ADOPT
title: Does the owner adopt ENS-GSP-ASBUILT-001 as drafted?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-ASBUILT-001 (the whole document)
supersedes: none
enforced_by: tests/asbuilt (every FR row) once the unit is built
revisit_when: a sweep's report is read and acted on twice and the …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** a sweep's report is read and acted on twice and the
selection was wrong both times — which would mean the anchoring rule,
not the cadence, is the thing to fix

**Proposed, drafted for adoption.** The owner dictated the unit on
2026-11-09 — an incremental as-built drift sweep, `gsp asbuilt`, built
on `gsp verify`, borrowing EGM's `skills/egm-drift-report/SKILL.md`
technique and improving on it by selecting only documents whose cited
code moved — and dictated the five requirement groups §4 carries. What
is not yet given is adoption of *this drafting* of it, which is why
this record is `proposed` and not `accepted`: the owner asked for a
specification, read it after it was written, and grants or withholds
adoption then.

What adoption would approve beyond the goal: that the cost bound is
`--max` rather than the selection (§0.3, measured — a 7-day window
selects 20–33 of 39 storefront documents, so incremental selection
alone does not make a weekly sweep cheap); that a `soft` quota verdict
stops a sweep even though ENS-GSP-QUOTA-001 lets a `soft` lane run
(OD-GSP-ASBUILT-001-002); that a truncated sweep still records
per-document progress so the corpus is reached in eight bounded runs
rather than never (OD-GSP-ASBUILT-001-003); and that the sweep never
edits, opens or posts anything (FR-009).

No gate attaches to this record beyond the acceptance it grants:
building the implementing PR waits on it, drafting did not, and H-05
with M-01 governs the rest. Nothing in §4 is drafted to be changed by
a `no`: a refusal retires the unit rather than reshaping it.
