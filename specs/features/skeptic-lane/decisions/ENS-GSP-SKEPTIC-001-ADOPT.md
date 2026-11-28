id: ENS-GSP-SKEPTIC-001-ADOPT
title: Does the owner adopt ENS-GSP-SKEPTIC-001 as drafted?
status: accepted
decided_by: owner
date: 2026-11-27
scope: ENS-GSP-SKEPTIC-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: a future amendment changes what §5 specifies
---
**The question.** This document adds one cloud model call to **every**
pull request `gsp` drives, and a refusal that can stop an unattended
lane at exit 7 waiting on a human answer. Adoption is the owner's.

**The answer.** The owner, verbatim, 2026-11-27, in the operator
session: "yes, adopt ENS-GSP-SKEPTIC-001". Adopted as the document
stands at v1.1.0 — including `OD-GSP-SKEPTIC-001-019`, under which no
step waits on an owner command — which supersedes the cost paragraph's
own text below about a lane ending at exit 7 waiting on a human
answer.

**What accepting it costs.** One `goose run` per READY head on every
PR, in both repositories `gsp` drives, bounded by §7's three limits.
Three `bin/gsp` arms gain an exit-7 refusal (`ready`, `build`,
`build-pr`) and seven lanes gain a stop. A PR whose Skeptic verdict is
`SLIMMER` or `RECONSIDER` cannot be reported ready until the owner
answers it, which means an overnight lane can end holding a question
rather than a ready PR. That is the intended effect of
`OD-GSP-SKEPTIC-001-001`, not a side effect.

**What v1.1.0 adds to that cost.** One further `goose run` per ask, at
the front of every arm that starts new work from an owner brief, and a
stop that can end an overnight lane **before it drafts** anything
(§5.13). That is the intended effect of the owner's 2026-11-25 request,
which makes the step mandatory in terms; §7 carries its latency and §9
counts it.

**What accepting it does not do.** It does not ratify the twenty-one
delegated records `-006` to `-026`, which stay `proposed` calls at the
defaults §5 is drafted to (ENS-WORKFLOW-001 FR-020) and gate nothing.
It does not reopen `-001` to `-005`, which the owner already stated. It
does not gate this document's own merge.

`enforced_by` is `none` because an adoption is not a testable property
of the tree; the `revisit_when` above is the whole trigger.
