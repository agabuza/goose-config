id: OD-GSP-SKEPTIC-001-024
title: Which arms run ask mode, and which never do?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §3.3, §5.13, FR-037, FR-038
supersedes: none
enforced_by: tests/skeptic, FR-038's six-arm case and its six-never case
revisit_when: §9's ask counts show an arm whose asks are all PROCEED
---
**enforced_by:** `tests/skeptic`, FR-038's case over the six ask-mode
arms — one ask each, and the ask preceding every other `goose_run`
call in the arm's shim log — and its companion case asserting the six
non-brief arms make none.

**revisit_when:** §9's ask counts show one arm whose asks are all
`PROCEED` with every point dropped over a window, which is the
evidence dropping that arm from the table would need.

**The call taken: six arms run it, six never do.** Ask mode runs first
in `define`, `specnew`, `specpr` and `feature` unconditionally; in
`impl` when it is handed a brief and `governing_specs()` resolves no
specification for it; and in `build`/`build-pr` only when no ask record
names the lineage. It never runs in `specloop`, `loop`, `fix`,
`review`, `specreview` or `ready`.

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

**Why `build`/`build-pr` are conditional, and why the condition
empties.** They are not brief arms: they build from a merged document.
The only asks they can be missing are for work started before ask mode
landed, so the lookup is by lineage — the specification's own path —
and the brief stands in as that document's `## 1. Executive decision`
section, recorded as `brief_source: spec` so a stand-in is never
mistaken for the owner's words. As asks accumulate the condition
stops firing, and nothing has to be deleted for that to happen.

**Why six arms are listed as never.** An absence that is not written
down is an omission a later reader repairs by guessing. Each of the six
continues work an ask already licensed, so asking again would spend a
call per round to re-litigate an answered question, and the answer
would depend on which arm an operator happened to type.

**The risk this takes.** Six arms now pay one model call before they
draft, including for a brief that is only a wording tweak. §7 carries
that risk in full and accepts it on the owner's "mandatory" and on
`OD-GSP-SKEPTIC-001-002`'s refusal of size thresholds.

**Alternatives considered.** Every arm, including the six — rejected:
re-asks an answered question and makes the gate arm-dependent. Only
`define` — rejected: leaves `specnew`, `specpr` and `feature` open for
whoever types them, which is `OD-GSP-FREEZE-001-004`'s reasoning and
`-018`'s. A `GSP_ASK_ARMS` list — rejected: a configurable mandatory
step is not mandatory, and the seam `GSP_SKEPTIC=off` already exists
for the one case that needs one.

**What reversing it changes.** One call site per arm removed or added
in `bin/gsp`, and the matching rows of FR-038's acceptance case.
