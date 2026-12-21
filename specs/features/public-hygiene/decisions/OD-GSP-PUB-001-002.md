id: OD-GSP-PUB-001-002
title: Does the ENS- prefix on every specification id stay?
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §4, §5.1
supersedes: none
enforced_by: none
revisit_when: a reader outside this project asks what the prefix means
---
**Accepted: the `ENS-` prefix stays.** On 2026-12-20 the owner was
told, before merging, that merging PR #302 accepts the recommended
default of each open question, and merged it; logged on the owner's
behalf and confirmed by the owner's merge of this PR, which the owner
may still withhold. The `Recommended:` below is that decision, not
drafting advice. No default changes.

**The question.** Every specification and record id in this corpus
begins `ENS-`. The owner asked whether it stays or is renamed.

**Recommended: keep, and say what it stands for nowhere.** The prefix
is an opaque identifier. It resolves to nothing without a corpus to
read it in, it names no repository and no person, and §5.1's test —
does the string resolve to a repository or to a machine? — answers no.
This document does not write what it stands for, and nothing in the
tracked tree does either.

**What renaming would cost.** 30 specification documents, 187 decision
records, every `specs/changes/` file, every `Governing and related
specifications:` block, the register in `specs/README.md`, and every
test that asserts an id — `libexec/gsp-spec-index`'s resolution of a
bare id included. The corpus would be unreadable against every merged
PR body and every GitHub comment that cites an id, none of which can be
rewritten.

**What it would buy.** Nothing the elision already buys: a reader who
does not know the expansion learns nothing from three letters, and a
reader who does already knows.

`enforced_by` is `none`: keeping a prefix is not a testable property.
A rename, if the owner chooses one, becomes its own unit with its own
acceptance.
