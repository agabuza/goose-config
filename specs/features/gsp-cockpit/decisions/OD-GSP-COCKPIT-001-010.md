id: OD-GSP-COCKPIT-001-010
title: How is health determined, and what happens to a machine suspend?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §5.4, §5.6, §8, §9, FR-009, FR-013
supersedes: none
enforced_by: tests/cockpit FR-009 and FR-013
revisit_when: a suspended interval becomes readable from a local counter
---
**revisit_when:** a suspended interval becomes readable from a local
counter on the owner's platform, at which point `stall-suspected` can
resolve its own continuity without an in-session baseline.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. Health is process liveness and nothing
else: no lane writes a heartbeat, and none is added. `alive` requires
all three of a live pid, a `/proc` start time at or after the lane's own
`launch: started=`, and a `cmdline` naming the recorded `gsp`. And
`stall-suspected` is qualified rather than suppressed: every one carries
a `clock_continuity` of `observed` or `unknown`.

**Why not a heartbeat.** It would change what every recipe run writes,
to supply a fact process liveness already supplies, and changing how
lanes run is out of scope (§4). Its cost is paid on every run; its
benefit only when a lane is being watched.

**Why the pid alone is not trusted.** Linux reuses pids, and §2.2
measured a lane directory whose log was last touched 19,064 minutes
earlier. A stale `pid` file pointing at a stranger's process is the
failure this corroboration prevents, and 22 of the 23 pid files in that
measurement were already dead.

**Why the suspend answer is a qualifier and not a value.** Measured
2026-12-02 under WSL2, `CLOCK_BOOTTIME` equals `CLOCK_MONOTONIC` and
`/proc/stat`'s `btime` plus `/proc/uptime` equals wall time to 0.1 s, so
no local counter records a suspended interval on the owner's own
platform. Degrading every `stall-suspected` to `unknown` there would
delete the feature on the machine it is for. So the TUI holds the
previous refresh's (wall, monotonic) pair in UI state and reports an
observed jump; a one-shot CLI call has no previous pair and says
`unknown`. The owner may reverse this and take the stricter reading.
