id: OD-GSP-SPECQ-001-002
title: The constraints the owner stated in the problem statement
status: accepted
decided_by: owner
date: 2026-11-09
scope: ENS-GSP-SPECQ-001 §0.4, FR-001..FR-004, FR-007, FR-011, FR-014
supersedes: none
enforced_by: tests/specq (FR-015, cases 1, 2, 4 and the response-block …
revisit_when: a stated constraint turns out to be unsatisfiable …
---
**enforced_by:** tests/specq (FR-015, cases 1, 2, 4 and the
response-block byte comparison of FR-014)

**revisit_when:** a stated constraint turns out to be unsatisfiable
against the code, which under `recipes/spec-write.yaml`'s rule is
reported with both sides quoted rather than quietly reinterpreted

**Accepted; stated by the owner on 2026-11-09.** These are decisions,
not open questions, and no round reopens them
(ENS-WORKFLOW-001 FR-018). Each is held by a requirement row; this
record names them and points, and restates no rule
(ENS-WORKFLOW-001 FR-019).

1. **One goose-owned skeleton file, handed in as a parameter.** Not two
   copies, not a fragment mechanism, and passed the same way
   `specs/constitution.md` already is — FR-001, FR-003, FR-004.
2. **§3's heading is `## 3. Current implementation assessment`.** The
   `spec-write.yaml` form wins over `spec-draft.yaml`'s
   `## 3. Research basis` — FR-002 item 2.
3. **The two new sections and where they sit.** `Alternatives
   considered` after the architecture section, `Risks and failure
   modes` before Functional requirements, each with the row shape the
   owner specified — FR-002 item 3.
4. **`install-manifest.txt` and `sync-goose-config`, for
   ENS-GSP-INSTALL-001 parity** — not the cheaper `gsp-recipe-sync`
   route, which §4 records as rejected and which would give no drift
   row — FR-007, FR-008, FR-009.
5. **The research brief is the alternatives' only source, and it lists
   rather than decides** — FR-010.
6. **No new severity class and no report-shape change**, and the
   necessity lens fits inside the existing budget — FR-011, FR-014.
7. **The lens never grades whether a feature should exist.** At most one
   never-graded OWNER entry per round, and only when the brief named a
   concrete alternative — FR-012.
8. **H-06: this unit is in scope for a specification written here.** The
   skeleton is goose-owned — it is already embedded in these recipes —
   and adding two sections to it hardens how `gsp` runs
   ENS-WORKFLOW-001 without redefining it. The residual risk, that one
   skeleton serving two corpora changes storefront documents, is stated
   in ENS-GSP-SPECQ-001 §5 and accepted by this call.

The one improvement the owner added over the borrowed technique is item
3's escape: a one-line `Alternatives considered: none credible - <why>`
satisfies the section, so a short specification stays short. §8 records
that no test can grade whether such a line was earned.
