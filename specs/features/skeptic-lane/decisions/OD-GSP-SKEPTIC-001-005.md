id: OD-GSP-SKEPTIC-001-005
title: Is the Skeptic gsp tooling, or per-repository process?
status: accepted
decided_by: owner (2026-11-20, issue #171 and the problem statement)
date: 2026-11-20
scope: ENS-GSP-SKEPTIC-001 §0.2, §4, §5.2, FR-030
supersedes: none
enforced_by: tests/skeptic, FR-030's non-goose-config fixture repository
revisit_when: a repository needs a question set the two built-in ones
---
**revisit_when:** a repository needs a question set the two built-in
ones cannot express.

**The call, the owner's own.** A repository-agnostic built-in lane. In
the owner's words: "REPOSITORY-AGNOSTIC built-in lane: gsp tooling
only, no per-repository code; once installed it applies to
agabuza/ensans-storefront and any other repository gsp runs against.
Constitution H-06: it hardens how gsp runs the workflow and must not
redefine ENS-WORKFLOW-001; any storefront process wording is a noted
follow-up only."

**What that fixes in mechanism.** The two question sets are closed
lists in one recipe, identical everywhere (FR-004, FR-005). The mode
rule is two clauses over a file list and needs no repository knowledge
(FR-003). A repository with no `specs/` tree never reaches spec mode
and runs code mode with "no governing specification" stated as a fact.
Nothing is read from a per-repository configuration file, because there
is none.

**How it is proved rather than asserted.** `tests/skeptic` builds a
second fixture repository that looks like nothing in this corpus — a
bare repository with `src/`, `package.json` and no `specs/` directory —
and drives a full code-mode run, a posted verdict and an exit-7 stop in
it (FR-030). A lane that only works here would fail that case.

**The H-06 half.** No sentence of ENS-WORKFLOW-001 moves. Process
wording in `agabuza/ensans-storefront` is named in §4 as the one noted
follow-up and MUST NOT be attempted from this repository.

**Not reopened here.** §5 is written to this record.
