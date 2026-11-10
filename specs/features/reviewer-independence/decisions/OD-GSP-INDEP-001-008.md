id: OD-GSP-INDEP-001-008
title: How is H-01 reconciled with the generated `specs/state/*.md` rows?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 §7 item 4 and §5; the constitution's H-01 …
supersedes: none
enforced_by: none
revisit_when: a constitutional carve-out for generator-written …
---
**Owner decision, 2026-11-10:** files carrying the `gsp state write`
generator header (`specs/state/*.md`) are exempt from H-01's 80-column
rule; the constitution is amended to say so in its own PR (#139).
Hand-written lines stay inside 80 columns. This status supersedes the
drafting text below, which records the question as it stood while open.

**scope:** ENS-GSP-INDEP-001 §7 item 4 and §5; the constitution's H-01
and P-01; ENS-GSP-CORPUS-001 FR-002 (the constitution's text) and
FR-007 (the state generator)

**revisit_when:** a constitutional carve-out for generator-written
`specs/state/*.md` lands, or FR-007's generator starts wrapping —
either closes §7 item 4 and this record with it

**Open. This is the owner's call. Nothing in §4 waits on it; §7 item 4
does, and only that.**

H-01 holds two clauses at once: the gate is `bash tests/run`, and no
line a change adds or modifies may exceed 80 columns. In this corpus
they contradict each other for every specification PR.

The chain is short and all of it is in the repository today.
`tests/corpus:129-139` asserts that `specs/state/queue.md` and
`specs/state/decisions.md` each carry the generator header stamped with
the *current* corpus sha. Any edit to any specification moves that sha,
so the gate goes red until `gsp state write` rewrites both files
(ENS-GSP-CORPUS-001 FR-007, which also says neither is edited by hand).
The generator's row format puts the full record path and the full PR
title on one line: the rows already committed run 129 to 184 columns,
and the ones this unit's registration adds — `decisions.md:14-21` —
run 167 to 183. There is no way to pass the gate clause without
breaking the 80-column clause.

ENS-GSP-CORPUS-001 §7 item 4 says "`specs/state/*.md` is generated
(FR-007) and exempt". That sentence cannot do the work asked of it.
P-01 ranks this constitution above an accepted decision record above
the governing specification, so a specification cannot exempt a line
from a constitutional rule, and neither can this record. Only the
constitution or the generator can move.

Two ways to close it, and the owner picks one:

1. **Amend H-01.** Add to the 80-column clause an exception for files
   written by `gsp state write` under `specs/state/`. This is a change
   to `specs/constitution.md`, whose content ENS-GSP-CORPUS-001 FR-002
   governs — note FR-002's "It adds no rule" and "wording may only
   shorten", which an exception clause strains, so FR-002 moves with
   it. Cheap, honest about what the gate already compels, and it
   narrows H-01 for the whole corpus.
2. **Make the generator wrap.** Change FR-007's row format so a long
   path or title is emitted across continuation lines, and update
   `state_check`'s comparison and `tests/corpus` with it. H-01 stays
   absolute. More work, inside one unit, and it changes 50 committed
   rows in one diff.

Not available as a third option: leaving `specs/state/*.md`
uncommitted. `tests/corpus:129-139` reads the committed files, so
dropping them turns the gate red for a different reason.

This unit raises the question because it is the unit that tripped over
it, not because it owns either lever. Until the owner answers, §7 item
4 reads **open** and this unit's PRs declare the breach in their bodies
rather than claiming compliance.
