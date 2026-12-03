id: OD-GSP-COCKPIT-001-002
title: Which technology, and how is the screen made testable?
status: accepted
decided_by: owner (2026-12-02, the problem statement)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §3.2, §6.2, FR-001, FR-021
supersedes: none
enforced_by: tests/cockpit, FR-001 and FR-021
revisit_when: a layout the pure renderer cannot express is wanted
---
**revisit_when:** a layout is wanted that the pure renderer cannot
express, so the driver would have to make layout decisions of its own.

**The call, the owner's own.** Python 3 standard library only, `curses`
for the screen, no third-party package. Rendering is a pure function
from (snapshot, UI state, width, height) to a grid of text rows.

**What that fixes in mechanism.** The gate can assert every layout,
breakpoint, truncation, colour decision and empty state without a
terminal (FR-021), and `sync-goose-config --install` needs nothing new:
it copies the manifest's files and runs no package manager (§3.2).
`python3` is already required by every `libexec/` helper, so this adds
no dependency at all.

**Verified, not assumed.** §3.2 records the measurement: Python 3.14.4
with `import curses` succeeding, no Go toolchain, and H-01's statement
that there is no Node project here.
