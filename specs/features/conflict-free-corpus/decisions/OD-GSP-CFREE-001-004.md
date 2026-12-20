id: OD-GSP-CFREE-001-004
title: Are the four lower-traffic shared lists warned about, not rewritten?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §5.5, FR-015, FR-017
supersedes: none
enforced_by: ENS-GSP-CFREE-001 FR-017
revisit_when: any of the four conflicts in two PRs of one window
---
**The question.** The brief said to find every other append-only shared
list "and treat them alike". Four were found. Are they rewritten into
derived form in this PR pair, or brought under the rule by a check
that warns?

**The four, with what the run measured** over 153 PR pairs
(2026-12-16 to 2026-12-20):

| List | One entry per | Pairs sharing it |
|---|---|---|
| `tests/run`'s `source` block | test suite | 2 |
| `docs/REFERENCE.md`'s command table | command | 2 |
| `install-manifest.txt` | installed file | 1 |
| the root `README.md` | command | 0 |

Against `specs/state/decisions.md` and `queue.md` at 107 pairs each and
`specs/README.md` §2 at 17.

**The answer: a warning.** FR-015 states the rule and binds every list
added after this document; FR-017 makes `gsp index check` name these
four and their entry counts without failing. The next unit that
appends to one of them derives it.

**Why not now.** Rewriting them crosses three further documents'
requirements for a conflict that occurred at most twice:
ENS-GSP-INSTALL-001 FR-001 sits under the "Install manifest (single
source of truth)" heading for what `--install` copies, and it carries one
deliberate exclusion (`libexec/gsp-profile-lint`) that a directory
listing would silently add; `tests/run`'s order is load-bearing and
commented per suite, with ENS-GSP-SKEPTIC-001 FR-030 placing one suite
by name; and `docs/REFERENCE.md`'s table is per command, a different
axis from per unit. Each rewrite is a unit's worth of care for a
two-pair problem.

**What a `no` would mean.** A larger implementation PR touching
`sync-goose-config`, `tests/run` and two more specifications' FRs -
against the brief's own one-PR-pair constraint.
