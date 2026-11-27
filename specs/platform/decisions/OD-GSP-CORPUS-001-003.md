id: OD-GSP-CORPUS-001-003
title: Does a narrowing delegated record need its own ratification?
status: accepted
decided_by: owner (2026-11-27, in session)
date: 2026-11-27
scope: ENS-GSP-CORPUS-001 FR-002 (constitution H-07)
supersedes: none
enforced_by: none
revisit_when: the owner wants an explicit ratification step beyond
  merge for this case
---
**revisit_when:** the owner wants an explicit ratification step
beyond merge for this case, for instance if an automatic resolution
is found to have narrowed an accepted record the owner would not have
accepted.

**The call taken: yes.** PR #198 (ENS-GSP-FREEZE-001) stalled because
ENS-WORKFLOW-001 §2.6/FR-018 let only the owner narrow an accepted
record, and a delegated `proposed` record that contradicts one stayed
gradable as MAJOR — a question put back to the owner that the same
standing instruction behind `OD-GSP-SKEPTIC-001-019` already answers
in substance. Asked, in session on 2026-11-27, whether in future "a
delegated decision that narrows an accepted record is accepted by
your merge of the PR that records it, so this never needs a question
again", the owner answered:

> yes, and for future I'm accepting this recommendation

**What this adds, precisely.** New constitution rule `H-07`: in this
repository, a delegated record that supersedes or narrows an accepted
one is written `status: accepted`, `decided_by: owner (by merge of PR
#<n>)`, with the supersession recorded per ENS-WORKFLOW-001 §2.6, and
it takes effect on that merge. Until the merge the PR body's Decisions
line reads "accepted on merge". A spec reviewer grades the record on
its substance and never raises "needs owner ratification" against it.

**Why.** The owner's merge is already the only act H-05 reserves to
them; treating a narrowing record as unresolved until a separate
command restates a decision the merge itself already makes.

**What it does not do.** It does not let a drafter narrow an accepted
record without the owner reading it — the record still ships inside
the PR the owner reads before merging, and the owner may still reject
the PR instead of merging it. It does not touch ENS-WORKFLOW-001's own
steps, verdict vocabulary or merge gate (constitution H-06).

## Alternatives considered

Leaving each narrowing record a reviewer-gradable MAJOR until a
separate `gsp decide`-style owner command resolves it — rejected for
the same reason `OD-GSP-SKEPTIC-001-019` rejected it: a step taken on
every such record is a step the owner said they should not have to
take.
