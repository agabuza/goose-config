id: OD-GSP-PROSE-001-001
title: Does a summary over 15 words warn or halt?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-28
scope: ENS-GSP-PROSE-001 FR-008, §6
supersedes: none
enforced_by: tests/verdicts, FR-008's 16-word and 15-word cases
revisit_when: summaries stay long because nothing stops them
---
**revisit_when:** the warning fires on most rounds and summaries do
not shorten, which would make the halt the cheaper rule after all.

**Warn, never halt.** `envelope_problems` decides whether a round
exists at all; a word count that fails it turns a long sentence into
a lost round, and the schema's required keys stay untouched (H-06's
neighbour, ENS-GSP-VERD-001 FR-001). The verdict, the exit status and
the validity result are unchanged.

Reversing it is one branch in `envelope_problems` and one test case.
