id: OD-GSP-SPECQ-001-001
title: Is the storefront README changed, and are legacy documents checked?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-SPECQ-001 §0.4, §3, FR-013, §7
supersedes: none
enforced_by: tests/specq (FR-013, the check-f wording case)
revisit_when: the owner wants the two sections back-filled into …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** the owner wants the two sections back-filled into
existing documents, in which case a separate unit names the documents
and the order

**The call taken: no, and no.** The storefront corpus's
`specs/README.md` is not changed by this unit, and the reviewer checks
`Alternatives considered` and `Risks and failure modes` only on a
document the PR under review *creates* — a file its own diff adds —
never on a document that already existed, however that document is
amended.

The owner stated this constraint in the problem statement and asked for
it to be recorded as a proposed delegated record, which is what this
file is (ENS-WORKFLOW-001 FR-020). FR-013 holds the rule; this record
does not restate it beyond the sentence above (ENS-WORKFLOW-001 FR-019).

Why it matters enough to record. Without the restriction the check has
55 documents to find a finding in — 16 in this corpus and 39 in the
storefront corpus, of which 1 and 7 respectively carry any such heading
today (ENS-GSP-SPECQ-001 §2). Every amendment to any of them would
carry a record-finding line about a section the amendment did not
touch, inside a round already budgeted at eight findings
(ENS-WORKFLOW-001 FR-013). The check would then cost a line of every
round's budget and buy nothing, because the document whose quality this
unit is trying to raise is the one being written now.

What the call costs: the corpus keeps two shapes indefinitely —
documents created after the change carry both sections, documents
created before it do not — and nothing converges them. That is accepted
as the price of leaving 55 existing documents alone, and the
`revisit_when` above is how it would be revisited.
