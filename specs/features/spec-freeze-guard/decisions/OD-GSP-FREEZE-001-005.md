id: OD-GSP-FREEZE-001-005
title: Does CI enforce the guard over the pull request it runs on?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §3.3, §4, FR-024
supersedes: none
enforced_by: tests/freeze, FR-026's no-.github-change case
revisit_when: the owner asks for the checkout to be widened so the
---
**revisit_when:** the owner asks for `.github/workflows/gate.yml`'s
checkout to be widened so the guard can be computed in CI.

**The question the problem statement put.** It asks the specification
to "say where the check runs (a gsp gate, `gsp ready`, `gsp wfcheck`,
and whether CI's tests/run should also enforce it)". This record
answers the last clause.

**The call taken: fixtures only.** `bash tests/run` runs the guard's
helper over the fixtures of FR-025, which is how H-01 and H-02 are
satisfied. It does **not** compute the guard over the pull request the
workflow is running on.

**Three reasons.**

1. `actions/checkout@v4` at its default depth gives the merge result
   and one commit. §5.1's rule needs per-commit history over the
   branch's own range, which is not present without widening the
   checkout.
2. ENS-GSP-GATES-001 FR-024 pins the workflow to `contents: read` and
   states "the checkout and FR-023's one conditional install are the
   only network use". Widening is a change to that document's
   requirement, not to this one.
3. The implementation PRs `gsp` drives are mostly in
   `agabuza/ensans-storefront`, and this workflow cannot see them.
   Enforcing in CI here would gate the orchestrator repository's own
   pull requests on a second mechanism that can disagree with `gsp`'s,
   while leaving the repository the guard exists for unguarded.

**Where the check does run.** Seven `bin/gsp` arms for guard 1
(`review`, `fix`, `loop`, `ready`, `wfcheck`, `build`, `impl`) and
four for guard 2 (`build`, `build-pr`, `impl`, `feature`), each before
any model call. Not as a `GSP_GATES` entry: `run_gates()` receives a
directory and a label and has no base ref, no branch and no history
(§3.3).

**What reversing it changes.** One step in
`.github/workflows/gate.yml` plus a `fetch-depth:` line, and an
amendment to ENS-GSP-GATES-001 FR-024's statement about network use.
