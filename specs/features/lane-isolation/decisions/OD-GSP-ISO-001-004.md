id: OD-GSP-ISO-001-004
title: What happens when a lane's sandbox will not start?
status: accepted
decided_by: owner
date: 2026-12-16
scope: ENS-GSP-ISO-001 §5.5, FR-010
supersedes: none
enforced_by: ENS-GSP-ISO-001 FR-010
revisit_when: a start failure is seen that a later rung could have
---
**revisit_when:** a sandbox-start failure is observed that a later
ladder rung could in fact have survived.

**The ruling.** "A lane that cannot start its sandbox refuses; it does
not run unsandboxed silently."

**Why this is not a second failure path.** A wrap that fails to start
never reached a provider, which is already ENS-GSP-LADR-001's `local`
class, and `local` already stops with no same-rung retry and no swap.
FR-010 names the path the ladder has. Stepping to the next rung would
run the same wrapper (FR-005) and fail identically.
