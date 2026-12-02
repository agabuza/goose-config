id: OD-GSP-COCKPIT-001-009
title: Which commands may `wake` resume?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §7.2, FR-031
supersedes: none
enforced_by: tests/cockpit FR-031, one fixture per refused command
revisit_when: a gsp command gains a documented resume of its own
---
**revisit_when:** a `gsp` command gains a documented resume of its own,
stated in `gsp help` the way these three are.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. Exactly three: `loop`, `specloop` and
`build continue`. No other command is wakeable, and the refusal names
the command.

**The evidence, from `gsp help` itself.** `loop` is "resume a code PR:
review -> fix -> repeat"; `specloop` is "resume a spec PR from its
checkpoint until READY", mechanised in the
`phase`/`round`/`sha`/`iteration` checkpoint `bin/gsp:10747-10773`
writes and re-reads; `build continue` is "Resume an existing
spec-named feature worktree. Preserves uncommitted implementation
progress; if its PR exists, resumes at review."

**Why the obvious neighbours are refused.** `build` without `continue`
would re-implement from scratch over work already done, and `define`
would open a second specification PR. Neither failure is visible until
after the model call that causes it.

**The owner may widen this.** The brief asked which commands "really
are resumable"; this is the answer the code supports today.
