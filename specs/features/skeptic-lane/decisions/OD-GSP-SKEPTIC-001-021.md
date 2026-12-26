id: OD-GSP-SKEPTIC-001-021
title: How does a code-mode SLIMMER resolve without an owner command?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-26
scope: ENS-GSP-SKEPTIC-001 §5.7, §5.8, §8.3 FR-034
supersedes: none
enforced_by: tests/skeptic (FR-034's fixtures)
revisit_when: the acceptance-criterion exception is found to fire on
---
**revisit_when:** the acceptance-criterion exception is found to fire
on nearly every `SLIMMER`, which would mean the exception is really
the common case and the rule should invert.

**The call taken.** The lane runs one `gsp fix` round whose brief
carries every surviving point, one finding per point, through the
writer role that already exists for exactly this (`pr-fix`), rather
than inventing a second writer. **Exception:** the resolution is
all-or-nothing per round: when `pr-fix` finds that taking any one
point's alternative would break an acceptance criterion of the
governing specification — the merged specification being the
owner's own prior decision, which this unit does not reopen — it
makes no change to any point and the record is `auto-proceed`,
naming the first such conflicting criterion.

**Why `gsp fix` and not a new mechanism.** `gsp fix <pr>` is already
the bounded, round-capped way this corpus turns a named critique into
a diff; ENS-GSP-CONT-001 already owns its round machinery. Building a
second writer for the Skeptic's own alternative would duplicate it for
no capability, the same reasoning `OD-GSP-SKEPTIC-001-017` already
gives for not duplicating the capture scan.

**Why the acceptance-criterion exception, and why the fix writer
decides it.** A merged specification is the owner's own standing
decision (H-05); an automatic slimmer that silently broke one of its
criteria would be reopening that decision without telling anyone. The
fix writer is the component already reading the specification to make
the change, so it is the component that notices the conflict first;
the next review round — which already checks acceptance criteria — is
the component that checks the claim, rather than trusting it blindly.

**What reversing it changes.** Dropping the automatic round entirely
would mean a code-mode `SLIMMER` resolves the same way `unavailable`
does — `auto-proceed` always, naming no criterion — a one-line change
to FR-034 if the fix round is found to cost more than the push-back
is worth.

## Alternatives considered

Let the Skeptic open the fix PR itself — rejected for the same reason
§6 rejects letting it open a slimmer spec PR: a checking role that
writes has destroyed the independence that made it worth running.
Always `auto-proceed`, never fix — rejected: it would make every
code-mode `SLIMMER` identical to "the Skeptic can't actually change
anything", which the owner's `-001` ("the PR waits...") never asked
to be narrowed to.

## Risks and failure modes

See ENS-GSP-SKEPTIC-001 §7, "An automatic slimmer trims something the
owner wanted" and "Round churn" — both carry this record's own
residual risk and its mitigation.
