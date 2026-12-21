id: OD-GSP-PUB-001-006
title: What counts as a denied term?
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §5.1, §4, FR-014
supersedes: none
enforced_by: ENS-GSP-PUB-001 FR-014 and FR-015
revisit_when: a term the rule admits turns out to be unremovable
---
**Accepted: the four-family rule of §5.1.** On 2026-12-20 the owner was
told, before merging, that merging PR #302 accepts the recommended
default of each open question, and merged it; logged on the owner's
behalf and confirmed by the owner's merge of this PR, which the owner
may still withhold. No default changes.

**The call taken.** A denied term is an identifier that resolves to a
repository other than `agabuza/goose-config`, or to one person's
machine — four families, in §5.1. An opaque specification or record
id is not one; nor is `$HOME`, `~` or any path written through them;
nor is a fixture home naming no account.

**Why the line falls there.** The instruction is about what the public
tree lets a reader *resolve*. A GitHub slug resolves to a repository. A
product noun used as that repository's name resolves to it for any
reader who has seen the two together once, which is why the 104
product-noun lines outside `specs/` are in scope. `ENS-WORKFLOW-001`
resolves to nothing without a corpus to read it in, which is why 384
lines carrying it — the constitution's H-05 and H-06 among them — are
not, and why `OD-GSP-PUB-001-002` can recommend keeping the prefix for
the same reason.

**What it costs.** The largest single edit in the unit: 258
product-noun lines in live specifications. The alternative reading,
"only the slug is denied", would leave them and would halve the work,
which is why this is a record and not a sentence in §5.1.

**What it deliberately does not do.** It does not deny the clauses that
*say where* `ENS-WORKFLOW-001` lives. Those name a repository and are in
scope; the id itself is not. The two are separable and §4 separates
them.

**Reversible by the owner.** Narrowing the rule to family 1 alone
leaves §5.2 to §5.6 intact and shrinks FR-014's reach; nothing else in
this document depends on the wider reading.
