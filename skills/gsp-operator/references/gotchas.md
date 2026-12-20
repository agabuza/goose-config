# Gotchas — the measured recurring mistakes

One entry per mistake: what it is, the one-line fix, and the evidence
it was measured from, so a reader can tell a measured mistake from a
superstition. The list is open — a run that measures an eighth adds a
row here and a change file, not a new reference file.

1. **`+x` is dropped under `core.fileMode=false`.** Fix: verify every
   gate from a FRESH checkout of the commit, never from the worktree,
   and add a new script's mode with `git update-index --chmod=+x`.
   Evidence: `git config core.fileMode` reads `false` in this
   repository's worktrees; the stale auto-memory recorded a `chmod`
   workaround that only holds when the gate runs from a fresh
   checkout (ENS-GSP-SKILL-001 §2).

2. **`gsp state write` is run with the wrong binary or without the
   repository's env.** Fix: invoke the worktree's own `bin/gsp` by
   absolute path, under that repository's profile. Evidence: the
   2026-10-18 run's env file had to redefine the command as a shell
   function over the checkout's copy, because the installed copy was
   not the one under test (§2). The render has landed in
   `$GSP_CACHE/state/` rather than in the tree since
   ENS-GSP-CFREE-001 FR-001, so a wrong binary now costs a wrong cache
   file and never a committed one; the regenerating script was retired
   with the tracked files it regenerated (FR-004).

3. **`bin/gsp` is invoked by a relative path.** Fix: always absolute,
   which `scripts/launch` enforces. Evidence: PR #109, merged, is
   titled "pass recipes by absolute path so a reviewed PR cannot
   supply its reviewer's recipe".

4. **`git checkout` is run inside the checkout lanes read `bin/gsp`
   from.** Fix: never; take a separate worktree, and let each writer
   write only inside its own. Evidence: every lane's
   `git -C "$GSP_MAIN" worktree add` writes that one checkout's
   `.git/config` (§2).

5. **A READY PR is tested without merging current main.** Fix: merge
   `origin/<base>` into the head first, which `scripts/merge-gate`
   does for you at the head commit. Evidence: PR #109's head was its
   own commit plus a merge of `origin/main`, and the combination —
   not either PR alone — broke `tests/calibration` and
   `tests/hardening` (§2).

6. **A running lane is polled instead of waited on.** Fix: one bounded
   wait on the status file `scripts/launch` writes
   (`launch-and-wait.md`). Evidence: 1,398 poll turns and 371M context
   tokens in the fortnight to 2026-10-18, retro row C7 (§2).

7. **Two concurrent `impl` lanes share one `GSP_MAIN`.** Fix: stagger
   them; the second starts only after the first worktree exists.
   Evidence: every lane calls `worktree add` against `GSP_MAIN`, and
   every lock the orchestrator takes is per-PR, never per `GSP_MAIN`
   (§2).

8. **A round that refuses with an independence incident is read as a
   broken reviewer.** Fix: give the role a rung of the same family that
   is not the branch's own model — the other Claude tier, which is what
   the profiles already pin — and never re-run with a pin, which is
   filtered exactly like every other rung. Since
   `OD-GSP-SKILL-001-008` there is no checker rung outside the writers'
   family to reach for, so the non-identical sibling tier is the whole
   remedy. Evidence: `gsp` enforces reviewer independence at rung
   selection by model family, so an identical-model rung is dropped and
   an identical-only ladder refuses before any model call
   (ENS-GSP-INDEP-001 §2, `docs/REFERENCE.md:417-425`).

9. **A guardrail metric that reads `0` is taken for a good week.** Fix:
   read the value, not the shape — `gsp metrics` reports a metric with
   no data as `null` with a reason naming the source that was missing,
   so a real `0` and a hole are different answers, and a family at 0%
   coverage breaches on its own. Evidence: the snapshot carries
   `coverage` as a metric precisely because the failure mode is a
   source moving and the table still looking fine
   (ENS-GSP-METRICS-001 §5.5, FR-017, FR-018).

10. **A breaching threshold is loosened locally to get on with it.**
    Fix: no `GSP_*` name overrides a limit — `libexec/metrics-thresholds.yaml`
    is checked in, and that review is the mechanism. A limit still
    carrying `ratified: false` is a proposal awaiting the owner, and it
    breaches and writes its incident anyway, because a proposal that
    did nothing for two weeks would leave nothing to ratify from
    (ENS-GSP-METRICS-001 FR-019, FR-022).

11. **A lane that was killed is read as a lane still running.** Fix:
    nothing to do by hand — `scripts/launch` runs its supervisor
    OUTSIDE the lane's process group, so the status file gets its
    `exit=`/`DONE` pair on a signal and on a group kill too, with the
    signal named (`exit=143 SIGTERM`). A status file with no `DONE`
    after the wait therefore means the supervisor died, not the lane.
    Evidence: a trap inside the lane runs for neither SIGKILL nor a
    `kill -- -<pgid>`, and a timed-out `goose run` dies exactly that
    way, leaving the operator waiting on a line nobody would write
    (#174, #209 item 1).

12. **A writer or reviewer inside a lane shells out to another lane.**
    Fix: never; end the lane and launch the next one from the operator
    session. `goose_run` exports `GSP_LANE=1` into every recipe run,
    and that makes `scripts/launch` and every lane-starting `bin/gsp`
    arm refuse with a one-line message and a non-zero exit — `status`,
    `quota`, `case`, `index` and `help` keep working, because a role
    legitimately reads those. Evidence: a nested lane spends a second
    ladder inside the outer one's wall clock, takes the same per-PR
    locks the outer lane already holds, and leaves the outer status
    file reporting the inner lane's exit (#178, #200).
