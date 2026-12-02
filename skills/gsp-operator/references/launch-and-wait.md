# Launch and wait, never poll

## Launch

`scripts/launch <tag> -- <gsp args…>` is the only sanctioned way to
start a lane. It resolves the orchestrator to an **absolute** path,
starts it under `setsid nohup` so the lane outlives both the shell and
the session, and writes a per-tag run directory holding:

- `log` — the lane's combined output, with a first line naming the
  absolute binary and the arguments it was given;
- `status` — empty while the lane runs, appended to exactly once when
  it ends with `exit=<rc>` and then a `DONE` line;
- `pid` — the lane's process id, written by the lane itself;
- `launch.json` — the launch record, mode 600, written before the
  lane starts by the cockpit helper beside the resolved orchestrator.
  Best-effort: a helper that is absent or fails is silent, and the
  lane starts regardless. Reusing a finished tag clears the previous
  run's record first, so a lane never carries a stale one.

It prints both paths and exits as soon as the lane is started. A tag
that is already running is refused, never overwritten, so two lanes
cannot share one status file.

A lane started any other way is a defect: a foreground call blocks the
session, a bare `&` dies with the shell, and a tool-backgrounded
command without a status file leaves nothing to wait on.

## Wait

Wait once per lane, on the `status` file: one bounded wait, or one
backgrounded command that notifies on exit. The completion condition
is the `DONE` line; the result is the `exit=` line above it.

Never a loop over `sleep`, `tail`, `pgrep` or `until` that spends a
turn per iteration. The cost that bought this rule is measured:
1,398 poll turns and 371M context tokens in the fortnight to
2026-10-18 (ENS-GSP-SKILL-001 §2, retro row C7). It is not a style
preference.

## Concurrency

Two lanes that both run `impl` against one `GSP_MAIN` are staggered:
the second starts only after the first has created its worktree. Every
lane calls `git -C "$GSP_MAIN" worktree add`, which writes that
checkout's `.git/config`, and every lock the orchestrator holds is
per-PR, never per `GSP_MAIN`. Reviews may run in parallel under the
README heading "Running reviews in parallel"; `impl` may not.

Another session's lanes, logs, status files and worktrees are never
touched — not killed, not cleaned, not read-and-acted-on.

## Watching, with `gsp cockpit`

`gsp cockpit` is the read model over what the lanes already wrote. It
reads `$LAUNCH_DIR`, each lane's `launch.json`, and the project cache
that record names - never this shell's. Nothing in its refresh path
makes a model call, a `gh` call, a network call or a write.

    gsp cockpit                 the terminal UI
    gsp cockpit snapshot --json the same data as one document
    gsp cockpit inspect <id>    one node's overview
    gsp cockpit events <id>     that stream's progress events
    gsp cockpit ping <id>       pid, liveness, process group, ages
    gsp cockpit wake <id>       re-launch it, after a confirmation

Every value states its grade, and one with nothing on disk behind it
reads `unknown` rather than a guess. An address is
`<project>/<run>/<stream>`, which the UI shows for the selected row.

`ping` is local and read-only but for its audit row. `wake` is offered
only when the lane's lifecycle is terminal, its command is one of
`loop`, `specloop` and `build continue`, its launch record exists, and
no wake at the same evidence was already accepted; otherwise it names
the first of those that failed. It goes through `scripts/launch`, so
the refusal of a running tag above still holds and no second worker
can exist for one tag. It never merges, never raises a round cap, and
strips `GSP_SPEC_FREEZE_OVERRIDE`, `GSP_SPEC_AGREED_OVERRIDE` and
`GSP_FORCE` from the environment it hands the launcher.

Both actions append one row to `$GSP_CACHE/cockpit-audit.log`, and a
row that cannot be written refuses the action rather than performing
it unlogged. `gsp clean` sweeps neither that file nor the records.

Agent Deck is the visual reference for the layout and the glyphs - the
two-pane tree, the four-tab preview and the state symbols. None of its
code is used and it is not forked; only its conventions are taken.
