id: OD-GSP-COCKPIT-001-004
title: A new subcommand tree, or new behaviour under `gsp status`?
status: accepted
decided_by: owner (2026-12-02, the problem statement)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §0.2, §3.1, §6.1, FR-001
supersedes: none
enforced_by: tests/cockpit FR-001, and tests/install's `gsp status` rows
revisit_when: never, while `gsp status` keeps its open-PR meaning
---
**revisit_when:** never, while `gsp status` keeps its open-PR meaning.
Reopening it means changing that command's output, which §0.2 forbids.

**The call, the owner's own.** One new subcommand: `gsp cockpit`, with
`snapshot`, `inspect`, `events`, `ping` and `wake` under it. `gsp
status` keeps its meaning. The spec may rename with a reason; it may not
overload `gsp status`.

**What that fixes in mechanism.** `gsp status` makes one `gh pr list`
call (`bin/gsp:6506`), which §5.9 forbids in a refresh path, and the
operator skill and three suites depend on its current output. §3.1
records that the name `cockpit` is free: `gsp help` names 48 commands
and this is not one of them.

**One addition this document makes.** A sixth subcommand,
`record-launch`, which is not an operator surface: it is how
`scripts/launch` writes §5.2's record without constructing JSON in bash
(H-02). Named here because it is a rename-class change to the list the
owner gave.
