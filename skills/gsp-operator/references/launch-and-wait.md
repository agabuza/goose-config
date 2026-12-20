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

The wait returns with the lane's own record beside it, `observed.json`
in the run directory, written by the lane-end observer between the
`exit=` line and the `DONE` line (ENS-GSP-OBS-001 FR-001). It holds the
derived outcome, the raw exit code, the PR's head, checks and review
state from one `gh pr list`, and every open PR with neither a case file
nor a receipt. `GSP_OBSERVE=off` removes the observation;
`GSP_OBSERVE_TIMEOUT` bounds it (default 20 seconds). Neither ever
changes those two lines or the lane's own exit status.

After the `DONE` line the observer fires `GSP_NOTIFY_HOOK` once for
that lane end, where the owner set one (ENS-GSP-OBS-001 FR-012). It is
after the line the wait returns on, so it delays no wait, and a hook
that fails is abandoned rather than retried.

## Concurrency

Two lanes that both run `impl` against one `GSP_MAIN` are staggered:
the second starts only after the first has created its worktree. Every
lane calls `git -C "$GSP_MAIN" worktree add`, which writes that
checkout's `.git/config`, and every lock the orchestrator holds is
per-PR, never per `GSP_MAIN`. Reviews may run in parallel under
`docs/REFERENCE.md`'s heading "Running reviews in parallel"; `impl`
may not.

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

`ping` is local and read-only but for its audit row. `wake` goes
through `scripts/launch`, so the refusal of a running tag above still
holds and no second worker can exist for one tag.

See `docs/REFERENCE.md`'s "Mission control over the lanes" section for
the four conditions a wake is offered under, the overrides it strips,
the audit row both actions owe, and the Agent Deck credit. `gsp clean`
sweeps neither that log nor the launch records.
