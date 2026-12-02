id: OD-GSP-COCKPIT-001-001
title: Independent UI, Agent Deck integration, or a fork of its code?
status: accepted
decided_by: owner (2026-12-02, the problem statement)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §1, §8, FR-001
supersedes: none
enforced_by: tests/cockpit, FR-001's stdlib-only assertion
revisit_when: Agent Deck grows an adapter API for a foreign session
---
**revisit_when:** Agent Deck grows a documented adapter API for a
foreign session source, so a gsp lane could appear in it without that
project owning the lifecycle.

**The call, the owner's own.** An independent, Agent Deck-inspired
terminal UI that ships inside `gsp`. Not an integration, and not reuse
of its code. Its visual conventions are borrowed under MIT and credited
(FR-038); nothing else is taken.

**What that fixes in mechanism.** `gsp` stays the only scheduler and
the only session owner. The reasons are verified against the real tree
in §3.2 and §8: that project starts and restarts tmux sessions itself,
so it would become a second source of truth; a gsp lane is a plain
background process it cannot import; and its code is under `internal/`
in a language this machine has no toolchain for.

**Not reopened here.** Both rejected alternatives are listed in §8 as
*Rejected by owner*.
