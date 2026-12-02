id: OD-GSP-COCKPIT-001-003
title: One read model behind both faces, or two independent readers?
status: accepted
decided_by: owner (2026-12-02, the problem statement)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §5.9, §6.1, FR-019
supersedes: none
enforced_by: tests/cockpit, FR-019's agreement assertion
revisit_when: the JSON surface needs a field the TUI cannot show
---
**revisit_when:** the JSON surface needs a field the TUI has no place
for, often enough that one builder serving both becomes the constraint
rather than the guarantee.

**The call, the owner's own.** One read model, two faces: the same
snapshot feeds the TUI and the JSON CLI.

**What that fixes in mechanism.** "The CLI JSON agrees with the TUI's
evidence for the same snapshot" becomes a property the suite asserts
over a fixture (FR-019), rather than a claim. Two readers over the same
files would disagree eventually, and the disagreement would surface as
an operator distrusting both.
