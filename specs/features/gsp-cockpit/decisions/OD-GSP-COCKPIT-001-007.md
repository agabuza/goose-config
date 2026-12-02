id: OD-GSP-COCKPIT-001-007
title: Is the Agent Deck v2.1 design baseline binding?
status: accepted
decided_by: owner (2026-12-02, GSP Cockpit v2.1 - Agent Deck direction)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §6.3, §6.4, §6.5, §6.6, FR-022..FR-029
supersedes: none
enforced_by: tests/cockpit, FR-022 to FR-029
revisit_when: a breakpoint or key is found unusable on a real terminal
---
**revisit_when:** a breakpoint, glyph or key binding is found unusable
on a terminal the owner actually runs, which is a thing only use can
show.

**The call, the owner's own.** The design baseline reviewed on
2026-12-02 is binding unless this document records why not: the two-pane
layout and its proportions, the four preview tabs, the header and footer
content, the row shape, the colour and symbol rules, `NO_COLOR` and the
ASCII fallback, the four responsive breakpoints, and the key map.

**Where it is restated, and why.** The mock and its notes are outside
this repository, so §6.3 to §6.6 carry the content rather than a
pointer. They are the single copy in this corpus; nothing else restates
them.

**Nothing is recorded as a departure.** Every clause of the baseline is
carried, and FR-022 to FR-029 bind each of them.
