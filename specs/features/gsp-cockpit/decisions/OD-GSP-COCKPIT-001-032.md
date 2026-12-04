id: OD-GSP-COCKPIT-001-032
title: Does an ended agent call's prompt view show its recipe file and
  version, and is the whole view reachable and scrollable?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.13, FR-049
supersedes: none
enforced_by: tests/cockpit FR-049
revisit_when: a per-PR review clone's recipe copy gains a recorded,
  stable absolute path of its own
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 instruction asked this amendment to verify §5.13's own
promise and specify anything missing. Verified against the code: the
prompt view's keyboard path is wired and shared — `node_rows()`
reaches `prompt_rows()` under the agent node's Log tab
(`libexec/gsp-cockpit:5125-5128`), and `j`/`k` scroll whichever
preview has focus (`libexec/gsp-cockpit:5577-5588`, keyed on
`state["focus"] == "preview"`) — so reachability and scrolling are not
missing. `prompt_view()` (`libexec/gsp-cockpit:1726-1750`) is called
with `recipe_file=None, version=None` for every call built from an
already-ended ledger event (line 1812); only a call still in
`inflight.tsv` carries the real fields (line 1838), because the marker
is removed, best-effort, once the call ends (§5.11). Checked further:
`version` is not lost — `$CACHE/fallback.log` already carries it as
its own sixth column on the same row shape as the run ledger
(`bin/gsp:2912-2919`, "`FR-026: the sixth column is the recipe's own
version:`"), keyed by the same five correlation columns (FR-015) as
every other source this document already reads, and this unit has
simply never read that file. Settled: an ended call's `version` is
read from the matching `fallback.log` row by correlation key — a new
read, not a new write, and not a new path this unit owns.

**`recipe_file` is narrower.** No file anywhere persists the absolute
path a finished attempt actually ran against. For the common case —
every role except a PR-review role, whose recipe comes from the
project's own checkout, not a per-PR clone — the path is deterministic
from the launch record's own `gsp` path (`<checkout>/bin/gsp` implies
`<checkout>/recipes/<recipe>.yaml`, the same join `recipe_file()`
itself performs, `bin/gsp:913-920`) and is shown, graded `inferred`.
For a PR-review role, `bin/gsp:895-908`'s own comment states the risk
in terms: the review clone's own copy of a recipe can differ from the
checkout's, which is exactly why the absolute path is resolved fresh
at call time rather than reused — reconstructing a guess after the
fact reintroduces the same risk that comment exists to prevent, so
this case reads `unknown` rather than a guess, never a second
`$RECIPES`-resolution table of this unit's own (parallel to
OD-GSP-COCKPIT-001-012's same refusal for the stall threshold).

**Scrolling.** The shared `scroll` field already covers the prompt
pane; no dedicated prompt-scroll state is specified, because the
prompt view is one more tab content among several the same generic
mechanism already serves correctly (FR-021's own pure-render property
means a fixture can assert this for the prompt pane specifically, not
only for the log pane it was first proven against).
