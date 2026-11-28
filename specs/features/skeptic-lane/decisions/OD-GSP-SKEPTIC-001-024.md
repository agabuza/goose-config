id: OD-GSP-SKEPTIC-001-024
title: Which arms run ask mode, and which never do?
status: accepted
decided_by: owner (by merge of PR #192)
date: 2026-11-28
scope: ENS-GSP-SKEPTIC-001 §3.3, §5.13, FR-037, FR-038
supersedes: none
enforced_by: tests/skeptic, FR-038's five-arm case and its seven-never
revisit_when: §9's ask counts show an arm whose asks are all PROCEED
---
**enforced_by:** `tests/skeptic`, FR-038's case over the five ask-mode
arms — one ask each, and the ask preceding every other `goose_run`
call in the arm's shim log — and its companion case asserting the
seven non-brief arms, `build` and `build-pr` included, make none.

**revisit_when:** §9's ask counts show one arm whose asks are all
`PROCEED` with every point dropped over a window, which is the
evidence dropping that arm from the table would need.

**The call taken, narrowed 2026-11-28: five arms run it, seven never
do.** Ask mode runs first in `define`, `specnew`, `specpr` and
`feature` unconditionally, and in `impl` when it is handed a brief and
`governing_specs()` resolves no specification for it. It never runs in
`specloop`, `loop`, `fix`, `review`, `specreview`, `ready`, `build` or
`build-pr`.

**Why those four unconditionally.** Each takes an owner brief and
reaches a model call that drafts or researches without any role between
the two (§2.7). `specpr` is included because an amendment is new work:
a brief that widens a merged document is exactly the shape a slimmer
alternative is most often available for, and the owner's request says
"any implementation", not "any new document".

**Why `impl` is conditional.** `gsp impl` serves two situations: a
brief with a governing specification, which `define` or `specpr`
already asked about, and a bare brief, which nothing asked about. The
condition is the one `governing_specs()` already computes, so the arm
needs no new classification code.

**The owner's 2026-11-28 answer, and what it narrows.** This record
originally also ran ask mode in `build`/`build-pr`, conditional on no
ask record naming the document's lineage, with the specification's
own `## 1. Executive decision` section standing in for the owner's
brief. The Skeptic's own verdict on this PR's head
(`f2a310139ccac27d48478941235ace9668cb5450`, run 2, posted
2026-11-27T23:19:29Z) named the defect:

> `build`/`build-pr` retrofit ask mode after a specification already
> exists, substituting its Executive decision for the owner's brief.
> That is not a pre-drafting challenge and duplicates the spec-PR
> Skeptic point for legacy lineages, while complicating lineage
> persistence and lookup.
> Instead: Limit automatic ask mode to arms receiving an actual owner
> brief before drafting. Let `build`/`build-pr` rely on the existing
> specification-PR Skeptic verdict; if legacy migration is needed,
> expose an explicit one-time backfill rather than gating every
> unmatched build.

The owner answered the posted `### F1 - OWNER - Proceed as specified,
or go slimmer?` question **go slimmer** (`gsp decide 192 --skeptic
slimmer`, by `agabuza`, 2026-11-28T00:21:53+01:00). Per constitution
H-07 this narrowing is written `status: accepted`,
`decided_by: owner (by merge of PR #192)`, and takes effect on that
merge; until then the PR body's Decisions line reads this record as
"accepted on merge".

**What narrowed, precisely.** `build` and `build-pr` are removed from
the call-site table outright. They take no brief, so the lineage-keyed
ask lookup existed only to retrofit one onto them; removing the call
site also retires the `lineage` and `brief_source` fields of the ask
record (FR-041), which existed for no other call site. They rely
instead on the existing specification-PR Skeptic verdict (§5.9's PR
point), which already asks the existence and slimmer-alternative
questions on the document they build from. **No backfill command is
added:** because no build is ever gated on a missing ask under the
narrowed table, there is nothing for a backfill to unblock. One MAY be
proposed later if a reporting need for pre-ask-mode lineages arises,
but none is owed by this record.

**Why seven arms are listed as never.** An absence that is not written
down is an omission a later reader repairs by guessing. `specloop`,
`loop`, `fix`, `review`, `specreview` and `ready` each continue work an
ask already licensed, so asking again would spend a call per round to
re-litigate an answered question, and the answer would depend on which
arm an operator happened to type. `build` and `build-pr` are listed for
a different reason: they continue work a *specification's own Skeptic
verdict* already licensed, a different fact asked at a different point
(§5.9), not an omission of the same fact asked twice.

**The risk this takes.** Five arms now pay one model call before they
draft, including for a brief that is only a wording tweak. §7 carries
that risk in full and accepts it on the owner's "mandatory" and on
`OD-GSP-SKEPTIC-001-002`'s refusal of size thresholds.

**Alternatives considered.** Every arm, including the seven —
rejected: re-asks an answered question and makes the gate
arm-dependent. Only `define` — rejected: leaves `specnew`, `specpr`
and `feature` open for whoever types them, which is
`OD-GSP-FREEZE-001-004`'s reasoning and `-018`'s. A `GSP_ASK_ARMS`
list — rejected: a configurable mandatory step is not mandatory, and
the seam `GSP_SKEPTIC=off` already exists for the one case that needs
one. `build`/`build-pr` conditional on a missing ask record for the
lineage — **rejected 2026-11-28, on the owner's own "go slimmer"
answer**: it substitutes the specification's Executive decision for
the owner's brief, is not a pre-drafting challenge, duplicates the
spec-PR Skeptic point for legacy lineages, and needs a lookup key
(`lineage`) no other call site needs.

**What reversing it changes.** One call site per arm removed or added
in `bin/gsp`, and the matching rows of FR-038's acceptance case.
