id: OD-GSP-FREEZE-001-010
title: Does the status block include the bullets after the lead sentence?
status: accepted
decided_by: owner (2026-11-30, written instruction to PR #223)
date: 2026-11-30
scope: ENS-GSP-FREEZE-001 FR-014, FR-027
supersedes: none
enforced_by: tests/freeze, FR-027's lead-sentence-blank-line-bullets case
revisit_when: a Status block the gate reads correctly still costs a
---
**revisit_when:** a Status block the gate reads correctly still costs
a spec PR a round to word around, which would mean a shape FR-027
does not yet cover.

**The call taken (accepted, owner, 2026-11-30, written instruction to
PR #223).** `status_block` stopped at the first blank line after
`**Status:**`, so a lead sentence, a blank line, and the per-unit
bullets that actually carry the authorising or blocking clause (the
shape ENS-WORKFLOW-001 §0.3 invites and ENS-REVIEWS-001 uses)
classified as `bare` / not-agreed — the bullets were never read. It
cost two spec PRs on `agabuza/ensans-storefront` (#432, #433) to find
wording that avoided a blank line entirely, which issue #215 records.
The amendment reads the bullet list immediately following the lead
sentence as part of the status, across the one blank line the house
shape uses, and has the refusal name the rule in one line so the next
writer is told why a blank line did not already work rather than left
to discover it by trial.

**Why "immediately following," not "the rest of the document."**
Stopping at the next `**` line or a second blank line keeps the
status block bounded the way `status_line()` already bounds it for
guard 1 and for the `prbody` parameter (§5.4): widening it to read
past an intervening heading would pull in unrelated prose the gate has
no business classifying.

**Why the refusal must name the rule.** The cost issue #215 measured
was two round-trips to find wording that happened to avoid the shape,
not a wrong verdict the writer could see was wrong. Naming the rule in
the refusal turns a trial-and-error search into a one-line fix.

**What this changes.** A new FR-027 (§8.3) naming `status_block`'s bullet rule,
plus §10 item 9; §5.4 is untouched. No code changes here: `status_block` and
the refusal text in `libexec/gsp-freeze` are amended by the implementing PR
that follows this one (ENS-WORKFLOW-001 FR-002, H-06 unaffected).

**Alternatives considered.** Document the one-paragraph rule in `gsp
help` and leave the reader to word around it — rejected by the
problem statement's own evidence: the rule was never documented
anywhere a spec writer would see it before the refusal, which is why
it cost two PRs rather than one reading of `gsp help`. Read the whole
remainder of the Status block regardless of structure — rejected
above, for pulling in unrelated prose past the next heading.
