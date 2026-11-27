id: OD-GSP-SKEPTIC-001-019
title: Does a SLIMMER or RECONSIDER verdict still need an owner command?
status: accepted
decided_by: owner (2026-11-26, overnight incident report)
date: 2026-11-26
scope: ENS-GSP-SKEPTIC-001 §5.7-§5.10, FR-014, FR-017, FR-018, FR-022
supersedes: OD-GSP-SKEPTIC-001-007 (the blocking clause only)
enforced_by: tests/skeptic, FR-014's answered cases, FR-033-FR-036
revisit_when: an automatic resolution is found to have taken an
---
**revisit_when:** an automatic resolution is found to have taken an
alternative the owner would not have accepted, often enough that the
posted record is not sufficient review on its own.

**The call taken: no.** Overnight 2026-11-26, three Skeptic verdicts
blocked a build until the owner typed `gsp decide <pr> --skeptic …`:
#168 (verdict `unavailable`, itself #194), #193 (`SLIMMER` on a
specification PR that had already merged) and #196 (`SLIMMER` on an
implementation PR). The owner, verbatim:

> Regarding the commands, I should not have to be involved in the
> workflow at all. It should be fully organized and orchestrated by
> the agent running it (you) or within the GSP functionalities
> themselves.

**What this reverses, precisely.** `OD-GSP-SKEPTIC-001-007`'s own text
reads: "`SLIMMER` and `RECONSIDER` block until an explicit recorded
owner decision exists." That clause is reversed: `gsp` resolves
`unavailable` (FR-033), a code-mode `SLIMMER` (FR-034), a spec-mode
`SLIMMER` (FR-035) and `RECONSIDER` (FR-036) by its own rules, and no
step of that resolution requires an owner command.
`OD-GSP-SKEPTIC-001-007`'s other clause — a `PROCEED` verdict needs no
separate owner action, the owner's merge is the decision — is
untouched; this record narrows that principle's reach rather than
replacing it, extending it from `PROCEED` to every verdict.

**This also narrows `OD-GSP-SKEPTIC-001-001`.** Its accepted text — "the
PR waits for the owner's final recorded decision before it can
proceed" — is the source this record's blocking rule traces to for
`SLIMMER` and `RECONSIDER`, not only `-007`'s text. `-001` is not
reopened: the verdict stays blocking. What narrows is which act counts
as the "final recorded decision" — now the resolution `gsp` itself
produces by the rules below, rather than only an owner command.

**Why.** The owner's standing instruction is now explicit and general:
no `gsp` workflow step waits on an owner command. The owner's only
remaining act, everywhere, is the merge — or, for a parked PR, the
merge or the close.

**What it does not do.** It does not remove `gsp decide <pr>
--skeptic`; FR-015 keeps it as an optional override an owner may still
use at any time. It does not reopen `-001` to `-005`: every verdict is
still produced, posted and recorded in full; only who resolves a
non-`PROCEED` one moves.

## Alternatives considered

See ENS-GSP-SKEPTIC-001 §6, "Keep `gsp decide <pr> --skeptic` as the
required way to clear a `SLIMMER` or `RECONSIDER`" — rejected for the
same quoted reason.

## Risks and failure modes

See ENS-GSP-SKEPTIC-001 §7, "An automatic slimmer trims something the
owner wanted" — accepted as the cost of this record, mitigated by the
posted record and by the merge remaining the owner's own act.
