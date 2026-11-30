id: OD-GSP-SKEPTIC-001-017
title: How does gsp-skeptic get the JSON out of a goose capture?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §0.3, §3.1, FR-008, FR-013, FR-033
supersedes: none
enforced_by: tests/skeptic, FR-013's unreadable-sibling case
revisit_when: a capture shape appears that extract_candidate's four
---
**revisit_when:** a capture shape appears that `extract_candidate`'s
four branches do not handle, which would be a defect in
ENS-GSP-VERD-001 FR-010 and not in this unit.

**The call taken: load `libexec/gsp-verdict` as a module by path and
call its public `extract_candidate`, then validate with
`gsp-skeptic`'s own envelope check.** No clause of
ENS-GSP-VERD-001 moves, and its four `render` kinds and five-value
`VERDICT_ENUM` are untouched.

**Why not add the Skeptic envelope to `gsp-verdict`.** It would couple
two units' release ordering — the Skeptic's implementing PR could not
land until a VERD-001 amendment specification PR merged — and it would
put two unrelated vocabularies in one enum that `verdict_is_ready`,
`is_decide`, `mismatch` and four `render` kinds all branch on. A review
verdict and a push-back verdict answer different questions.

**Why not duplicate the scan.** `extract_candidate` is backed by four
branches — a bare last line, a wrapped stream event, a whole-document
object and a fenced block (`libexec/gsp-verdict:102-204`) — each of
which exists because a real capture shape needed it. Forty lines of
that, maintained twice, is exactly the defect this unit's own code-mode
question 3 is there to catch; a lane that asks "is anything completely
new where something existing should have been used" cannot ship as the
answer to its own question.

**Why this did not, by itself, let a `claude-acp` rung answer.**
Keeping the Skeptic's envelope out of `VERDICT_ENUM` also kept
`skeptic` out of `_verdict_schema_recipe`'s four-recipe list, so
`goose_run` never named it at the `response.json_schema` strip for
`claude-acp` — inherited, never argued (issue #215 item 1,
OD-GSP-SKEPTIC-001-033). The fix names `skeptic` explicitly beside
that list rather than inside it, and states the envelope's shape
once, in the recipe's own prompt, for the run that has no schema
tool to enforce it (item 2); this amends this record's scope to
FR-033, not its call.

**Why a sibling load is acceptable and not a smell.** The two files
live in one directory, install together from one manifest
(ENS-GSP-INSTALL-001 FR-001), and drift together or not at all. The
hyphenated filename is why it is `importlib` and not `import`.

**How it fails.** `extract_candidate` returns the last JSON *object*,
valid or not. A capture whose trailing object is not a Skeptic envelope
therefore fails this unit's validation and takes FR-021's visible
failure path — an incident row and a non-zero exit — never a wrong
verdict. A `libexec/gsp-verdict` that cannot be loaded is the same
visible failure, naming the file.

**What reversing it changes.** `libexec/gsp-skeptic` grows its own
forty-line scanner, or `libexec/gsp-verdict` grows a `--schema`
argument and ENS-GSP-VERD-001 gains a third ordered amendment.
