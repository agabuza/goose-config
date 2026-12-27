# GSP Provenance and Cache Janitor — Receipts From GitHub, No Litter

**Specification ID:** ENS-GSP-PROV-001
**Status:** `Proposed` — OD-GSP-PROV-001-001 is accepted; the
implementing PR (#77) is merged. §4.5 (`gsp doctor`, v1.0.7) and §4.6
(`gsp clean --test-tmp`, v1.0.9) are new and unimplemented.
**Version:** 1.0.9

## 0. Decisions (accepted 2026-10-06)

One policy choice this unit depends on is the owner's call, not the spec
author's. It carried an interim default so drafting and building were not
blocked; the owner accepted it on 2026-10-06, and it is recorded as
a decision record.

### 0.1 Does `roadmap_pr`/`roadmap_section` need its own PR-body line too?

Recorded in `decisions/OD-GSP-PROV-001-001.md`.

## 1. Purpose

Issue #25: an implementation PR's only link back to the specification it
claims to satisfy lives in a local file (`$CACHE/build-pr<N>.receipt`) that
only one command (`build`) ever writes, and that file's `status` field is
never updated once set except by a `sync` that requires the file to already
exist. Issue #30: four other local artifact families — review locks,
specloop locks, specloop checkpoints, and per-run ledgers — are created
constantly and swept by nothing, because the one thing that used to delete
the busiest of them (the per-run ledger) was accidentally made conditional
on an opt-in flag that defaults off. Both problems share one shape: gsp
writes local state as a side effect of a command running, and nothing
reconciles or retires it once that command's moment has passed. This unit
replaces the receipt file's authority with GitHub's own record (a PR body
line gh already stores and already returns in bulk) and gives the cache
litter a command that sweeps it on a stated, auditable rule, so "which
spec built this" and "is this file still earning its place on disk" are
both answered by re-deriving the fact, never by trusting a stale write.

Owner decision 2026-12-16 (ADOPT, orchestrator landscape review) names a
third shape of the same gap: checkout litter rather than cache litter.
`git worktree add` (`gsp checkout`, `gsp specpr`) and `scripts/launch`'s
own run directories are created constantly and nothing ties either to
the PR's state the way FR-005's receipt rebuild now ties a receipt to
GitHub's. §4.5 adds `gsp doctor`, a read-only report of what is stale
across worktrees, review clones and lane run directories, plus the
install drift this unit's own evidence already measures by a different
means (§2); `--fix` removes exactly what the report listed. This is the
same question this unit already asks of a receipt or a lock file —
"is this still earning its place on disk" — asked of a `git worktree`
and a `scripts/launch` run directory instead of a `$CACHE` file.

Issue #369 names a fourth shape, outside `$CACHE` and outside git
entirely: the gate suite's own temp-directory litter. `tests/run`
creates `${TMPDIR:-/tmp}/gsp-index-test.XXXXXX` per run and relies on
an `EXIT` trap (`tests/run:77`) that a killed or crashed run never
reaches, so the directory survives it; a full temp filesystem then
fails every lane at once with an error that never names the cause.
§4.6 asks the same question of this one directory family. Per this
amendment's own scope note and the Skeptic's SLIMMER ask
(7f8f6d9cb14a), it stops at `gsp-index-test.*` alone: `run_gates`'s
own `g.XXXXXX` work directories already have a sweep of this shape
under ENS-GSP-GATES-001 FR-013/FR-014, and `gsp-freeze-*` leaks are
ENS-GSP-FREEZE-001 FR-028's own closed ground (its acceptance item
13); converging either into one engine is named follow-up, not this
amendment's work.

## 2. Evidence

- **Only `build` ever writes a receipt, and only when it ran the whole
  chain itself.** `bin/gsp:10227-10240` (`build)`): `if [[ -n $source_pr ]];
  then ... > "$receipt"`. No other command — `specnew`, `feature`, a hand-run
  `gh pr create`, or a chain resumed after an interruption — writes this
  file. `gsp receipts list|sync` (bin/gsp:8218-8221) globs
  `$CACHE/build-pr*.receipt` and `die`s when none exist; it has no other
  source of truth.
- **The existing dashboard already shows the gap, unexplained.**
  `state_queue_row()` (bin/gsp:5898-5912) joins `gh pr list --state open`
  against `receipt_status()` (bin/gsp:5727-5733), which prints literal
  `none` when no receipt file exists for that PR number — the Receipt
  column of `gsp queue`'s table, blank for every PR `build` did not drive
  end to end.
- **Verified live, this host, 2026-10-01: zero receipts written in the
  baseline week.** `python3` over `~/.cache/gsp/build-pr*.receipt` file
  mtimes against the window 2026-09-23 00:00 to 2026-09-30 00:00 +02:00 (the
  same window the standing instructions and issue #48's snapshot use): 9
  receipt files exist on this host total, **all 9 stamped 2026-09-30
  22:16**, outside the window — 0 fall inside it. `gh pr list --repo
  agabuza/ensans-storefront --state all --search
  "created:2026-09-23..2026-09-29"` returns 95 PRs in the same span, none
  of whose bodies contain a `Spec-PR:` or `Spec:` line (checked directly:
  `grep` over the batch `--json body` response), because the lines this
  unit requires do not exist yet in any PR this repo has ever opened.
- **The one "live" receipt on this host right now is already wrong.**
  `build-pr209.receipt` reads `status=open` for `implementation_pr=218`;
  `gh pr view 218 --repo agabuza/ensans-storefront --json state` returns
  `MERGED`, live, checked 2026-10-01 — the exact failure mode the problem
  statement's "two 'live' rows were wrong (both merged)" names, reproduced
  independently against the current state of the repo rather than the
  issue #48 snapshot.
- **The retro ledger's per-command cleanup is gated behind a flag that
  defaults off, so by default it never runs.** `gsp_exit_retro()`
  (bin/gsp:7873-7917): `[[ ${GSP_RETRO:-0} == 1 ]] || exit $st` returns
  *before* `command rm -f "$RUN_LEDGER"` (line 6929) is ever reached.
  ENS-GSP-HARD-001 FR-021's own comment says this default was flipped off
  deliberately to fix issue #23 ("fired 113 times a week and wrote
  nothing anyone read") — fixing #23 left every top-level command that
  calls `goose_run` leaking its
  `$CACHE/run-<id>.ledger` file (`RUN_LEDGER`, bin/gsp:97) forever, by
  default, as an unintended side effect. This is the direct cause of the
  314-file orphan count.
- **Verified live, this host, 2026-10-01: the baseline litter counts match
  the problem statement exactly**, and all of it is still present a full
  week later. `ls ~/.cache/gsp/*.lock | wc -l` = 219; `ls
  ~/.cache/gsp/run-*.ledger | wc -l` = 314; `ls ~/.cache/gsp/*.state | wc -l`
  = 16; `ls ~/.cache/gsp/outbox/*.md | wc -l` = 3. Of the 399 lock/state/
  ledger files whose mtime falls in the 2026-09-23..30 window specifically,
  **all 399 (100%)** are still on disk and already more than 48 hours past
  that window as of this measurement — nothing has ever swept any of them.
- **No command sweeps review/specloop locks or specloop checkpoints at
  all, by any rule.** `review-pr<N>.lock` (bin/gsp:7538) and
  `specloop-pr<N>.lock` (bin/gsp:12510) are opened with `exec N>...` and
  released with `flock -u`/fd close; nothing ever `rm`s the zero-byte file
  itself. `specloop-pr<N>.state` (bin/gsp:12482) is only ever overwritten
  (`checkpoint()`, bin/gsp:12492-12499) or read, never deleted, except that
  `gsp clean <pr>` (bin/gsp:12337-12345) already removes `review-pr$pr.lock`
  for a *named* PR but **not** `specloop-pr$pr.lock` or
  `specloop-pr$pr.state`, despite both carrying the same PR number — an
  existing, narrower gap in the one sweep that does exist today.
- **`gsp retro`'s raw-ledger ingestion has no time filter at all, unlike
  its own rolling-ledger arm in the same function.**
  `retro_ledger_append()` (bin/gsp:7358-7386) prunes `ledger.tsv` by
  `$1 >= cut` (epoch, column 1) before ever writing it back — but the
  manual `retro)` command (bin/gsp:7947-7982) builds its report from that
  pruned file *plus* `for f in "$CACHE"/run-*.ledger; do cat "$f" >> "$led";
  done` — every orphan file in cache, unconditionally, though each line
  already carries its own `date -Iseconds` timestamp in column 1
  (bin/gsp:3626-3629) that could be compared against the requested window
  exactly as `ledger.tsv`'s epoch column already is. `gsp usage` is
  unaffected: `libexec/gsp-usage:166,171` already windows
  `usage_ledger.created_timestamp` against `strftime('%s','now',?)` for
  every query; it reads `sessions.db`, never `$CACHE/run-*.ledger`, so it
  carries none of this unit's defect and needs no change here.
- **Verified live, this host, 2026-12-17: 55 of 68 registered worktrees
  already belong to a merged or closed PR, and nothing removes any of
  them.** `git -C "$MAIN" worktree list --porcelain` names 68
  branch-backed worktrees beside `$MAIN` itself; one batched
  `gh pr list --repo agabuza/goose-config --state all --json
  headRefName,number,state,mergedAt,closedAt --limit 1000` joined
  locally on `headRefName` (newest PR per branch, `closed_pr()`'s own
  `max_by(.number)` rule, bin/gsp:3904-3907) finds 55 done, 6 still
  `OPEN`, and 7 whose branch no PR covers. No code anywhere in `bin/gsp`
  calls `git worktree remove` — `git worktree` appears only in
  `worktree_for_pr()` (bin/gsp:3936-3943, a read) and `checkout)`'s own
  `git -C "$MAIN" worktree add` (bin/gsp:9528-9535, a write); the brief's
  "~58 worktrees… removed by hand" is this same count the last time a
  person, not `gsp`, did it.
- **Verified live, this host, 2026-12-17: 153 of 159 review clones
  already belong to a merged or closed PR, despite an existing sweep
  that is supposed to catch exactly that.** `$REVIEWS/review-pr<N>`
  (`REVIEW="$REVIEWS/review-pr$pr"`, bin/gsp:7534) numbers matched
  against the same batched call above: 153 done, 6 `OPEN`, 0 unresolved.
  `clean)`'s bare-argument branch (bin/gsp:11249-11255) already removes
  a `review-pr<N>` directory the moment its PR is not `OPEN` —
  `for d in "$REVIEWS"/review-pr*; do … rm -rf "$d" …; done`, no age
  check and no `git status` check before the `rm -rf` — and 153 such
  directories are on this host anyway, which means the existing sweep
  is not keeping up, not that its unconditional `rm -rf` is safe: a
  clone a reviewer or fixer left mid-edit is destroyed the next time
  anyone runs bare `gsp clean`, the exact "dirty tree" loss the
  brief's own constraint names.
- **Verified live, this host, 2026-12-17: every lane run directory
  `gsp cockpit` currently addresses already reads a terminal lifecycle,
  and nothing removes the directory either.** `python3
  libexec/gsp-cockpit snapshot --json` against the live `$LAUNCH_DIR`
  (920 raw directories on disk, `ls ~/.cache/gsp-lanes | wc -l`) returns
  4 distinct tags — the rest are `.old.<digits>` superseded attempts
  FR-043 already folds under one of those 4 (`classify_dirs`,
  libexec/gsp-cockpit:1219-1245) — and every one of the 4 reads
  `"lifecycle": "needs-owner"`, `"health": "not-applicable"`
  (`health_of()`, libexec/gsp-cockpit:478-512: a terminal lifecycle
  short-circuits straight to `not-applicable` without a pid check at
  all). The refresh path `snapshot --json` runs makes no write call
  (ENS-GSP-COCKPIT-001 FR-018, §5.9) and `gsp cockpit` has no `--fix`
  of its own — its one write action is `wake`, which re-launches a
  lane rather than removing a directory; nothing in `bin/gsp` ever
  unlinks a `$LAUNCH_DIR` entry.
- **The three-way liveness corroboration this unit's lane-directory
  rule needs already exists, computed once per `gsp cockpit snapshot`
  call.** `health_of(lifecycle, pid, started_epoch, gsp_path)`
  (libexec/gsp-cockpit:478-512) requires `kill -0`, a `/proc/<pid>/stat`
  start time within `PID_SLACK` of the lane's own recorded start, and
  `/proc/<pid>/cmdline` naming the recorded `gsp` path, all three, to
  read `alive`; one failure reads `dead`. Every stream in the
  `snapshot --json` document already carries this as `health` beside
  its own `dir` (libexec/gsp-cockpit:1081,1105: `"dir": run_dir`, …
  `"health": val(health, health_grade)`), so a second, bare `kill -0`
  probe over the same fact — the shape FR-012 of this very document
  already uses for `run-*.ledger` files — would be a second
  implementation of a fact one local, already-tested call already
  answers.
- **The "dirty or behind install" line the brief wants needs no new
  detector either.** `libexec/gsp-drift check` (ENS-GSP-INSTALL-001
  FR-006) already prints the one-line "behind `origin/main`" banner
  `bin/gsp` shows at command start (bin/gsp:7683-7703); `sync-goose-config
  --check` (ENS-GSP-INSTALL-001 FR-005) already compares every
  `install-manifest.txt` entry's repo copy against its installed
  destination and prints one `<path>\tmissing` or
  `<path>\tcontent-differs` row per difference — the literal "dirty"
  fact. Both are existing, tested, read-only commands owned by
  ENS-GSP-INSTALL-001; this unit's `gsp doctor` calls
  `sync-goose-config --check` for the dirty line and governs neither
  command. The "behind" line needs no second call under `gsp doctor`:
  the command-start banner already shows it on every invocation, this
  one included, so FR-022 (§4.5) composes only the manifest rows
  rather than reprinting it.

- **Verified operator-side, this host, 2026-12-25 to 2026-12-26: the
  gate suite's own temp directories fill the temp filesystem, not
  `$GSP_CACHE`.** `tests/run` creates
  `${TMPDIR:-/tmp}/gsp-index-test.XXXXXX` per run and removes it with
  an `EXIT` trap (`tests/run:77`) that does not fire when the gate is
  killed by its own timeout, by a lane being stopped, or by the
  machine going down; some ordinary runs leave the directory too.
  Across up to five lanes running gates concurrently, each leftover
  directory held 27,000-48,000 entries; the temp directory is a
  tmpfs with 1,048,576 inodes and reached 92% or more six times in
  about twelve hours, and at 100% every lane fails at once with an
  error that does not name the cause (see #334, where the first
  evidence was collected). A stopgap operator rule — remove every
  `gsp-index-test.*` directory older than 90 minutes that no live
  process references, run whenever inode use reached 92% — ran about
  30 times without removing anything still in use; one directory
  could only be partly removed. `gsp clean` already sweeps attempt
  logs, ledgers and `run_gates`'s own `g.XXXXXX` work directories
  (ENS-GSP-LADR-001 FR-010; FR-012; ENS-GSP-GATES-001 FR-013) but
  not this one, so the gap §4.6 closes is the one directory family
  nothing in `gsp` already sweeps.
- **Owner decision, 2026-12-16 round: the formal age floor for this
  one class is 2 hours, not FR-011's 48-hour
  `GSP_CLEAN_STALE_HOURS`.** A gate run finishes in well under an
  hour — the stopgap rule above already operated on 90 minutes as
  "old" — and FR-025's `.pid` liveness check protects a still-running
  directory regardless of age, so no legitimate `gsp-index-test.*`
  directory is ever actually two hours old; the free-space/free-inode
  trigger (FR-026) stays at the existing `GSP_CLEAN_TMP_MIN_PCT`
  default of 10 percent. `GSP_CLEAN_TEST_TMP_STALE_HOURS` (default 2,
  hours) is documented here beside `GSP_CLEAN_STALE_HOURS` (FR-011) so
  the two read as one staleness scheme — one knob per class, not a
  pair an operator could apply to the wrong one — rather than as two
  unrelated mechanisms discovered separately (issue #369).
- **The two adjacent leak classes this amendment does not take on
  already have their own mechanism or their own closed ground.**
  `run_gates`'s `g.XXXXXX` work directories already carry a `.pid`
  sibling and a `--gates-tmp` class flag under `libexec/gsp-clean`
  (ENS-GSP-GATES-001 FR-005/FR-008/FR-013/FR-014) — the same shape
  §4.6 gives `gsp-index-test.*`, in a document another open PR is
  already amending, so FR-024/FR-025 below name convergence as
  follow-up rather than building a second general sweep engine now
  (Skeptic ask 7f8f6d9cb14a, point 1, taken). `gsp-freeze-*` leaked
  the same way before #343; 90,000 of them older than a day were
  found and removed by hand, but `agreed()`'s one `mkdtemp()` call
  site is already a `tempfile.TemporaryDirectory()` under
  ENS-GSP-FREEZE-001 FR-028, whose own acceptance item 13 already
  claims `TMPDIR` is empty after `gsp-freeze agreed` returns a
  verdict or raises; a repeat leak there is a regression in that fix,
  not a second sweep target for this document (Skeptic ask
  7f8f6d9cb14a, point 3, taken).

## 3. Scope

In scope: the `body)`, `receipts)`, `clean)` and `retro)` case blocks in
`bin/gsp`, plus `bin/gsp`'s own command list (`bin/gsp:12836-12837` for `gsp
receipts`, `bin/gsp:12974` for `gsp clean`) and the three `README.md`
sections those commands document (`README.md:454` for `gsp body`,
`README.md:570-573` for `gsp receipts`, `README.md:917-918` for `gsp
clean`) — FR-001's documentation update is not the only one this unit
owes. Three new Python modules live under `libexec/` (`gsp-receipts`, the
batched-rebuild and body-marker-matching logic; `gsp-clean`, artifact
selection and liveness; and `gsp-retro-ledger`, offset-aware ledger-time
parsing); each is resolved and invoked exactly as `libexec/gsp-case` and
`libexec/gsp-usage` already are — a `$GSP_LIBEXEC_DIR` ->
`$HOME/.local/libexec` lookup, with a
`GSP_RECEIPTS_LIB`/`GSP_CLEAN_LIB`/`GSP_RETRO_LEDGER_LIB` override
(`GSP_CASE_LIB`'s own lookup, bin/gsp:4595-4601; `GSP_USAGE_LIB`'s,
bin/gsp:8628-8633), then run as `python3 "$LIB" <subcommand> ...`, never a
bare path — each with tests under a new `tests/provenance`, sourced in
`tests/run` ahead of the corpus cases exactly as
`continuity`/`telemetry`/`hardening` already are (constitution H-02:
parsing and liveness decisions are "real data structures," not
string/line plumbing). Out of scope is listed in full in §5. The gate is
`bash tests/run`.

§4.5 adds a `doctor)` case block, a fourth new module
(`libexec/gsp-doctor`, worktree/review-clone/lane-directory selection
and the batched PR-state join, resolved and invoked exactly like the
three above with a `GSP_DOCTOR_LIB` override), `bin/gsp`'s command list
entry for `gsp doctor`, and one `README.md` section documenting it. It
amends `clean)`'s existing bare-argument branch (bin/gsp:11249-11255) to
call the same artifact-selection rule `libexec/gsp-doctor` exposes,
rather than its own unconditional `rm -rf`. It reads, and modifies
neither the code nor the specification of, `libexec/gsp-cockpit`
(`snapshot --json`, ENS-GSP-COCKPIT-001), `libexec/gsp-clean sweep
--locks` (FR-010/FR-011/FR-013 of this document, unchanged), and
`sync-goose-config --check` (ENS-GSP-INSTALL-001 FR-005, unchanged) —
each is called as an existing, separately specified command; none of
the three is amended by this unit. `libexec/gsp-drift check`
(ENS-GSP-INSTALL-001 FR-006) is not called by this unit at all (§4.5,
FR-022): its "behind `origin/main`" line already prints once, from
`bin/gsp`'s own command-start banner, on every invocation including
the one running `gsp doctor` itself. `libexec/gsp-doctor` gets its own
cases under `tests/provenance`.

§4.6 adds no new module: FR-024-FR-028 extend the existing
`libexec/gsp-clean` (§4.3) with one more class flag and `bin/gsp`'s
existing `clean)` block with the threshold check, and touch
`tests/run`'s own `mktemp -d` call site (`tests/run:77`) to write the
`.pid` sibling FR-025 reads. It does not amend ENS-GSP-GATES-001 or
ENS-GSP-FREEZE-001, or either document's own work-directory sweep —
this branch's own instructions already rule out touching
ENS-GSP-GATES-001, which another open PR is amending; it reads
nothing from and writes nothing to `$GSP_GATES_TMP` or any path
`agreed()`'s `TemporaryDirectory` owns. New cases live under the same
`tests/provenance` this section already names.

## 4. Requirements

### 4.1 Provenance lines in every impl PR body

| ID | Requirement |
|---|---|
| **FR-001** | `gsp body` validates the new `<spec-pr>` positional. |
| **FR-002** | `$MAIN`-relative resolved path yields commit or content hash. |
| **FR-003** | Shell appends both lines after the model call; never the model. |

**FR-001.** `gsp body`'s usage becomes `gsp body <spec-file> "<what the unit
does>" <spec-pr> [gate-label] [entry-point]` (bin/gsp:11467-11478): a new
required third positional, the number of the PR that carries the
specification being implemented. `<spec-pr>` MUST match `^[0-9]+$`; omitting
it or supplying another value is a usage error identical in style to the
existing `[[ $# -ge 2 ]] || die "usage: ..."` check, extended to `$# -ge 3`.
There is no optional/TODO path for this one field, unlike every other `gsp
body` parameter — a receipt that cannot be built because the body never named
a spec PR number is exactly the gap this unit exists to close. The command
list at `bin/gsp:12885` and `README.md:454` is updated to this argument order.
*Acceptance:* a test invokes `gsp body <spec> "summary"` with no third
argument, and another with `perf` as `<spec-pr>`, and asserts a non-zero exit
and a usage message naming `<spec-pr>`. A third test with three arguments and
a stubbed `goose_run` proceeds without that error.

**FR-002.** `gsp body` computes `<sha>` only after converting the resolved
spec path (from `resolve_spec`, bin/gsp:6602) to a `$MAIN`-relative path. A
resolved path outside `$MAIN` is a usage error naming that resolved location.
For a `$MAIN`-relative path, `<sha>` is the latest commit on `origin/<base>`
(`${GSP_SPEC_BASE:-dev}`) that touched that path — `git -C "$MAIN" log -1
--format=%H "origin/$base" -- "<path>"` — when that resolves non-empty;
otherwise it is the content hash currently read, `git -C "$MAIN" hash-object
"<path>"`, for a spec only on its not-yet-merged PR branch. The owner's
standing instruction explicitly allows drafting an impl PR before the spec
merges. A commit sha pins canonical merged text; a content hash provides a
real, comparable value pre-merge — never a placeholder. If spec text changes
after the impl PR opens, re-running `gsp body` produces a different `<sha>`:
drift becomes a diffable fact (`git show <sha1>:<path>` vs
`git show <sha2>:<path>`), not a hidden one.
*Acceptance:* a fixture `$MAIN` with a spec committed on `origin/dev` at a
known sha asserts its emitted `<sha>` equals that hash. A second fixture where
the same path exists only on a separate branch asserts `<sha>` equals `git
hash-object` for the current bytes. A third resolves a path outside `$MAIN`
and asserts a non-zero error naming its resolved location.

**FR-003.** After `goose_run prbody` returns its composed text, `bin/gsp`'s
`body)` block appends two literal lines, written by shell, never passed
through the model and never paraphrasable by it:

    Spec-PR: #<spec-pr>
    Spec: <path-relative-to-$MAIN>@<sha>

`recipes/prbody.yaml` is unchanged — the model's "you invent nothing"
contract (its own header comment) already covers the free-form prose it
composes; these two lines are deliberately kept outside that contract
because FR-005's rebuild greps for them verbatim, and a temperature-0.0
local model asked to copy two literal lines into the middle of generated
prose is still a model, not a guarantee. `<path>` is the `$MAIN`-relative
path established by FR-002, exactly as `gsp receipts`' `spec=` field
already is (bin/gsp:8278-8279), so an existing reader sees the same shape.
*Acceptance:* a test stubs `goose_run` to return prose that *itself*
contains a scrambled, wrong `Spec-PR:` line (simulating model drift) and
asserts the final output's **last two lines** are the shell-appended ones,
byte-exact, regardless of what the stub emitted. A second test asserts the
two lines are present even when the stub's prose is empty.

### 4.2 `gsp receipts`: rebuilt from GitHub, by default

| ID | Requirement |
|---|---|
| **FR-004** | Bare `gsp receipts` syncs and preserves local `index_sha`. |
| **FR-005** | One batched `gh pr list` call; body-grep for both lines. |
| **FR-006** | `status` is that same call's `.state`, lowercased, always. |
| **FR-007** | Legacy local receipts merge in without a double-fetch. |
| **FR-008** | `gsp receipts list` stays the network-free cache-only read. |
| **FR-009** | `link`/`new` subcommands are unchanged. |

**FR-004.** `gsp receipts` with no subcommand (`sub=${1:-list}` at
bin/gsp:8162 defaults to `list` today) defaults to `sync` instead: the full
GitHub rebuild of FR-005-FR-007, not a read of whatever happens to be in
`$CACHE`. This is the literal fix for "0 receipts written for ~53 PRs" —
that count was always a property of which local files existed, and this
unit's whole point is that the local file stops being load-bearing. Sync
continues to stamp each local receipt it rebuilds or refreshes with
`index_sha` when the index helper is available, and leaves an existing stamp
unchanged when it is unavailable; a GitHub-derived row with no local file is
displayed only and does not create one. This preserves `tests/run:747` and
`tests/run:762` while receipt status remains GitHub-derived under FR-006.
*Acceptance:* a test runs `gsp receipts` with no local `build-pr*.receipt`
files present and a fixture `gh pr list` response containing two PRs with
both marker lines; asserts both rows appear in the output (today's
behaviour would `die "no receipts yet"). Tests update `tests/run:747` and
`tests/run:762` for the rebuilt-sync path while retaining their `index_sha`
stamp and unavailable-helper assertions.

**FR-005.** `libexec/gsp-receipts sync` calls `gh pr list --repo "$REPO"
--state all --search "updated:>=<cutoff>" --json
number,state,body,mergedAt --limit <N>` once, where `<cutoff>` is
`GSP_RECEIPTS_SYNC_DAYS` (default 30; `0` disables the date filter, but
still returns at most `GSP_RECEIPTS_SYNC_LIMIT` rows) days before now, and
`<N>` is `GSP_RECEIPTS_SYNC_LIMIT` (default 500). For each returned PR, its
`body`
is matched against two line patterns, each anchored to the start of a line:
`^Spec-PR: #(\d+)$` and `^Spec: (.+)@([0-9a-f]{7,40})$`. A PR whose body
matches **both** becomes one receipt row (`spec_pr`, `implementation_pr` =
that PR's own number, `spec` + `sha` from the second match, `status` =
FR-006); a PR matching only one or neither is not a receipt (a chore PR, a
spec PR, or an impl PR predating this unit) and is silently skipped — no
new label, no new PR state (non-goal, issue #26).
*Acceptance:* a fixture `gh pr list` response with three PRs: one with both
lines (MERGED), one with only `Spec-PR:`, one with neither; assert the
output lists exactly the first, and that no second `gh` call for PR detail
was made for it (the batch call alone is sufficient — instrument the
fixture `gh` to fail loudly on any `pr view` call and assert it was never
invoked for that PR).

**FR-006.** Every receipt's `status` is the FR-005 batch call's own
`.state` for that PR, lowercased — never a separately stored value, never
stale between calls, matching "status from GitHub state" exactly. There is
no `status=` field left behind from a prior run to disagree with; the field
is recomputed from the one source every time `sync` runs. On a transition
to `merged`, the rebuild also writes `implementation_merged_at` from that
same batch row's `mergedAt` field (today's behaviour,
libexec/gsp-receipts:216-217)
and keeps the existing `spec_id` backfill (bin/gsp:8197-8210) unchanged;
both ride the one FR-005 batch call already makes, needing no second `gh`
request.
*Acceptance:* a fixture where a legacy local receipt (FR-007) claims
`status=open` and the batch call's `.state` for that same PR is `MERGED`;
assert the rebuilt row reads `merged`, not `open` — reproducing the exact
`build-pr209`/`#218` discrepancy found live in §2, now self-correcting.

**FR-007.** Any `$CACHE/build-pr<N>.receipt` whose `implementation_pr` is
absent from FR-005's resulting receipt rows (the pre-rollout population: an
impl PR that predates this unit's marker lines, or one that fell outside
FR-005's `--search` window) is merged in as one additional row: one targeted
`gh pr view <implementation_pr> --json state` call refreshes its `status`
(FR-006's rule, applied once per such legacy row, not once per PR in the
whole repo), and its `roadmap_pr`/`roadmap_section` fields ride along
unchanged (§0.1, OD-GSP-PROV-001-001 — these two fields have no
GitHub-sourced equivalent and are carried forward exactly as written, never
invented when the legacy file lacks them either). Where a legacy receipt's
`source_pr` matches an FR-005 row's `spec_pr`, the legacy row's
`roadmap_pr`/`roadmap_section` are attached to that FR-005 row instead of
creating a duplicate.
*Acceptance:* a fixture local receipt for `implementation_pr=41` (not in
the FR-005 receipt rows, simulating a pre-rollout PR) with `roadmap_pr=12`,
`roadmap_section=3.2`; assert the rebuilt output includes row #41 with
`status` taken from one targeted `gh pr view 41` call (counted by the fixture
`gh` shim: exactly one such call, not zero and not more than one) and
`roadmap_pr`/`roadmap_section` preserved. A second fixture where that legacy
receipt's `source_pr` also appears in an FR-005 row: assert one merged row,
not two. A third fixture has a recent pre-rollout receipt whose implementation
PR is returned by FR-005 but has neither marker line; assert its legacy row
is retained.

**FR-008.** `gsp receipts list` (the subcommand named explicitly, not the
no-argument default) keeps today's behaviour exactly: read-only over
`$CACHE/build-pr*.receipt`, no network call, `die`s when none exist. Its
output gains one leading line: `note "local cache only - may be stale; 'gsp
receipts' (no argument) rebuilds from $REPO"` to stderr, so a caller who
reaches for the offline form knows what it is.
*Acceptance:* a test with fixture `build-pr*.receipt` files and no `gh`
shim available (any invocation of `gh` fails the test) asserts `gsp
receipts list` still succeeds and prints the advisory note.

**FR-009.** `link` and `new` (bin/gsp:8241-8282) are unchanged: both still
read and write `$CACHE/build-pr<N>.receipt` exactly as today. This unit
adds a GitHub-sourced rebuild path; it does not remove the local write path
those two subcommands depend on.
*Acceptance:* the existing informal behaviour (no dedicated test exists
today) gains one: `gsp receipts link` followed by `gsp receipts list`
(FR-008, unchanged path) shows the linked roadmap fields, exactly as before
this unit.

### 4.3 `gsp clean`: a stated rule for coordination litter

| ID | Requirement |
|---|---|
| **FR-010** | `gsp clean --locks\|--states\|--ledgers [--dry-run]`. |
| **FR-011** | Lock/state rule: PR terminal, or stale *and* unheld. |
| **FR-012** | Ledger rule: stale *and* its embedded pid is dead. |
| **FR-013** | One audit line per artifact acted on; dry-run changes nothing. |
| **FR-014** | `gsp clean <pr>` also removes that PR's specloop lock/state. |

**FR-010.** `bin/gsp`'s `clean)` block gains a new branch: when `$1` begins
with `--`, parse `--locks`, `--states`, `--ledgers` (any combination,
repeatable, order-independent) and `--dry-run` as flags and invoke
`libexec/gsp-clean sweep` with the selected artifact classes and, when
given, `--dry-run`; `--dry-run` without at least one class flag is a usage
error. When `$1` is a bare PR
number or absent, today's existing behaviour (FR-014 extends it, nothing
else changes) runs exactly as now. Supplying a flag together with a PR number
is a usage error (`gsp clean <pr>` already means something different).
*Acceptance:* `gsp clean --locks` and `gsp clean 42` each exercise their
own branch in isolation (asserted via fixture caches for each); `gsp clean
42 --locks` asserts a non-zero exit and a usage message naming the
conflict.

**FR-011.** `libexec/gsp-clean` first finds all candidate
`review-pr<N>.lock`, `specloop-pr<N>.lock`, and `specloop-pr<N>.state` files
for the selected classes. It skips an artifact whose `<N>` does not match
`^[0-9]+$`. For the distinct valid numbers it makes one batched `gh pr list
--repo "$REPO" --state all --limit ${GSP_CLEAN_SYNC_LIMIT:-500} --json
number,state` call, then removes each artifact when **either**: (a) that batch
reports `MERGED` or `CLOSED` — its PR is done regardless of age, except
that a `.state` file under (a) is removed only if its associated
`specloop-pr<N>.lock` is also unheld, the same probe (b) already uses — a
live specloop is the one liveness signal these files have, and it is not
overridden by a terminal PR state; **or** (b) its mtime is older than
`GSP_CLEAN_STALE_HOURS` (default 48) and its associated lock is unheld. A
number absent from the batch response is
unresolved, so only condition (b) can qualify it. The associated lock is
`review-pr<N>.lock` or `specloop-pr<N>.lock`; a `.state` uses its own PR's
`specloop-pr<N>.lock`. The liveness probe opens an existing associated lock
read-only and attempts non-blocking `flock`; it never creates a lock. For a
lock artifact qualifying through either condition, it holds that flock while
unlinking and releases it only afterward; if it cannot acquire the flock, it
keeps that lock artifact. A missing associated lock is unheld. These files
have no stored pid, so a held lock is the direct liveness signal. If GitHub
state is unavailable, condition (a) does not qualify an artifact, but
condition (b) still does.
`rr-<recipe>.count.lock` (bin/gsp:700) is out of scope for `--locks`: it is
held only between `exec {lock}>` and `flock -u` in the same function call.
*Acceptance:* fixture (a): `review-pr5.lock`, 1 hour old, fixture batch
reports #5 `MERGED`; assert removed. Fixture (b), stale+unheld:
`review-pr6.lock`, 72 hours old (`touch -d`), batch reports #6 `OPEN`; assert
removed. Fixture (b), stale+held: a subshell holds `specloop-pr7.lock` (72
hours old, #7 `OPEN`); assert it is not removed. Fixture `review-pr8.lock`,
1 hour old, #8 `OPEN`; assert kept. A stale state whose lock was removed by
`--locks --states` is removed without recreating its missing lock. Fixture
(a), state+held: a subshell holds `specloop-pr10.lock` while
`specloop-pr10.state` is 1 hour old and batch reports #10 `MERGED`; assert
the state is not removed — the condition-(a) counterpart to the
stale+held fixture above. Invalid `review-prcontinue.lock` and
`specloop-pr--help.lock` are skipped, and the fixture asserts exactly one
batch call, never `gh pr view`.

**FR-012.** For each `run-*.ledger` file (when `--ledgers` is given,
pattern `run-<timestamp>-<pid>.ledger` matching `RUN_LEDGER`'s own format
at bin/gsp:97), `libexec/gsp-clean` parses `<pid>` from the filename and
qualifies the file for removal when its mtime is older than
`GSP_CLEAN_STALE_HOURS` (default 48, same env var and default as FR-011)
**and** `kill -0 <pid>` fails (no process with that pid exists) — the literal
"no live pid" case, since a ledger file's own name already carries the pid
that wrote it, with no "merged/closed" analogue (a ledger has no owning
PR). It skips a `run-*.ledger` file whose filename yields no `^[0-9]+$`
pid, naming it once on stderr — mirroring FR-011's skip rule for an
invalid `<N>` — since `GSP_RUN_ID` is env-overridable (bin/gsp:95) and
need not end in a numeric pid. Before removing a qualifying ledger,
`libexec/gsp-clean` emits its path; the `clean)` shell
branch calls `libexec/gsp-retro-ledger archive "$RETRO_DIR/ledger.tsv" "$f"`,
then removes it. The helper appends every retained row to its first argument
with the row's parsed offset-aware ISO 8601 epoch in column 1, followed by
`clean-sweep` and the six original fields, then applies the existing
`GSP_RETRO_LEDGER_DAYS` pruning (default 30). Thus an old row is never
re-stamped as current and cannot re-enter a later FR-015 window. The shell
removes the file only after the archive succeeds; otherwise it leaves the
file in place. Non-empty ledger rows are archived rather than destroyed even
when `GSP_RETRO=0`. Under `--dry-run`, `libexec/gsp-clean` emits the same
`would remove` line (FR-013) for a qualifying ledger but unlinks nothing
and emits no path for archiving, so the `clean)` shell branch's `archive`
call never fires for it. A pid collision after a reboot (a new,
unrelated process reusing a recycled pid) can only produce a false
*negative* (kept, not removed), never a false positive, because both
conditions must hold.
*Acceptance:* fixture `run-20260101-000000-999999.ledger` (a pid chosen to
not exist on the test host), mtime 72 hours old: assert its rows are archived
to `retro/ledger.tsv` with their original epochs before removal. A `gsp retro
2` fixture asserts a swept 10-day-old row remains excluded. Fixture
`run-<ts>-$!.ledger` where `$!` is a real backgrounded `sleep` pid, mtime 72
hours old: assert kept. Fixture with a dead pid but mtime 1 hour old: assert
kept (too new).

**FR-013.** Every artifact FR-011/FR-012 removes (or, under `--dry-run`,
would remove) gets exactly one `note()` line to stderr naming the path and
the matched reason (`merged`, `closed`, `stale+unheld`, or `stale+dead-pid`
with the pid). An artifact that is kept prints nothing — `gsp clean
--locks` over a healthy cache is silent, not a wall of "kept" lines, so a
signal (something was actually swept) is never buried in noise. Under
`--dry-run`, no file is removed and every would-be-removal line is prefixed
`would remove`; the exit code is 0 whether or not anything qualified.
*Acceptance:* the FR-011/FR-012 removal fixtures above each assert exactly
one matching stderr line per removed artifact. A `--dry-run` run over the
same fixtures asserts the files still exist afterward, `retro/ledger.tsv`
is unchanged (no `archive` call fired for the ledger fixture), and the
stderr lines read `would remove ...`.

**FR-014.** `gsp clean <pr>` (bin/gsp:12337-12345, unchanged positional
form) additionally removes `$CACHE/specloop-pr$pr.lock` and
`$CACHE/specloop-pr$pr.state` alongside the review lock it already
clears — closing the gap in §2 where a named PR's specloop checkpoint and
lock survived a clean that already claimed to tidy up after that PR.
*Acceptance:* a fixture cache with `specloop-pr9.lock` and
`specloop-pr9.state` present; `gsp clean 9` asserts both are gone
afterward, alongside the pre-existing `review-pr9.lock` removal.

### 4.4 Retro's ledger input stays inside the requested window

| ID | Requirement |
|---|---|
| **FR-015** | `gsp retro <hours>` filters orphan ledgers by their own time. |

**FR-015.** The `retro)` command's `for f in "$CACHE"/run-*.ledger; do ...;
done` loop (bin/gsp:7966) filters each line by its own column-1
`date -Iseconds` timestamp against the same `$since` epoch the `ledger.tsv`
arm (lines 6947-6948) already uses, instead of concatenating every orphan
file unconditionally: in place of `cat "$f"`, the loop pipes `$f` through
`libexec/gsp-retro-ledger`'s new `filter` subcommand (`filter <since>`,
reading the ledger on stdin, resolved per §3 exactly like `archive`).
`filter` parses the offset-aware ISO 8601 timestamp into an epoch before
comparing it to `$since` and `now`; this new data logic has a
`tests/provenance` case. A line outside `[$since, now]` is dropped before
`$led`, the same outcome FR-012's janitor produces by deleting the file
once old enough. This fixes a window still inside FR-012's
48-hour retention.
*Acceptance:* fixture `run-A.ledger` with a line timestamped 10 days ago and
`run-B.ledger` with an offset-bearing line timestamped 1 hour ago, both in
`$CACHE`; `gsp retro 2` asserts the generated report reflects only `run-B`.
Today's unconditional `cat` would include both regardless of the window.

### 4.5 `gsp doctor`: a read-only zombie report, and `--fix` to act on it

| ID | Requirement |
|---|---|
| **FR-016** | `gsp doctor [--fix]`: five report headings, `--fix` acts. |
| **FR-017** | Worktree rule: PR done, past-age, clean tree; `--fix` removes. |
| **FR-018** | A removed, merged worktree's local branch is deleted too. |
| **FR-019** | Same rule for review clones; `clean)`'s bare sweep adopts it. |
| **FR-020** | Lane-directory rule reuses cockpit's `health`, not a new probe. |
| **FR-021** | Stale locks: `gsp doctor` surfaces FR-011's existing rule. |
| **FR-022** | Install line: two existing commands composed, never re-derived. |
| **FR-023** | `--fix` prints what it removes; open/unresolved PRs are kept. |

**FR-016.** `bin/gsp` gains a `doctor)` case block: `gsp doctor [--fix]`.
With no flag it prints a read-only report under five headings — zombie
worktrees, zombie review clones, zombie lane run directories, stale
locks, install status — each populated by FR-017/019/020/021/022
below. `--fix` performs exactly the removals the same report would have
listed (FR-023); any other argument is a usage error. The command list
(`bin/gsp:12974`'s neighbourhood) and `README.md` gain `gsp doctor`'s
entry, alongside `gsp receipts` and `gsp clean`'s existing ones (§3).
*Acceptance:* `gsp doctor --help` names `--fix`; a fixture cache with one
eligible artifact in each of the five families asserts the no-flag form
prints five headings and removes nothing, and the files still exist
afterward.

**FR-017.** `libexec/gsp-doctor` lists every worktree
`git -C "$MAIN" worktree list --porcelain` registers other than `$MAIN`
itself (the pattern `worktree_for_pr()` already reads, bin/gsp:3936-3943,
read in bulk instead of by one branch), and resolves each one's branch
against one batched `gh pr list --repo "$REPO" --state all --json
headRefName,number,state,mergedAt,closedAt --limit
${GSP_CLEAN_SYNC_LIMIT:-500}` call — the same cap this document's own
FR-011 already defines, reused rather than duplicated under a second
name. For a branch with more than one PR, the newest by number is the
one that counts, matching `closed_pr()`'s own `max_by(.number)` rule
(bin/gsp:3904-3907). A branch absent from the batch response is
`unresolved` and is only ever reported, never removed, under either
form — the same "absent is unresolved" rule FR-011 already states for a
lock's PR number. A worktree is a zombie when its PR's state is
`MERGED` or `CLOSED`, **and** the hours since that same batch row's
`mergedAt` (if merged) or `closedAt` (if closed) exceed
`GSP_CLEAN_STALE_HOURS` (default 48) — the same variable and default
FR-011 already defines for its own lock/state rule, reused rather
than duplicated under a second name exactly as this paragraph already
reuses `GSP_CLEAN_SYNC_LIMIT` above; a separate variable can be split
out later if the owner wants the two clocks to diverge — **and**
`git -C "<worktree>" status --porcelain` prints nothing, **and** no
stream in FR-020's own
`snapshot --json` call reports that worktree's path as its `cwd` with
`health` other than `dead`. A worktree failing any one of the four is
reported kept, with the failing condition named (`PR still open`, `not
yet N hours past merge/close`, `dirty tree`, or `live lane`) — a dirty
tree is never removed regardless of how old or how done its PR is,
matching the brief's own constraint verbatim, and a worktree a live
stream's `cwd` names is never removed either, the same "another
session's worktrees are never touched" guarantee named next. `--fix`
runs `git -C "$MAIN" worktree remove "<worktree>"` for each zombie.
This is the reaper rule hard rule 6 (ENS-GSP-SKILL-001 FR-009 item 6)
requires: keyed on the PR's own state and age, with liveness read
through FR-020's own `cwd`/`health` facts rather than a second probe
of its own — never on whether the session running `gsp doctor` happens
to recognise the worktree as its own.
*Acceptance:* fixture `$MAIN` with three registered worktrees: one on a
branch whose newest PR is `MERGED`, `mergedAt` 72 hours ago, clean tree
— removed. One `CLOSED` 1 hour ago — kept, named `not yet N hours past
merge/close`. One `MERGED` 72 hours ago with an uncommitted file —
kept, named `dirty tree`. A fourth worktree on a branch absent from the
fixture `gh pr list` response is kept, named `unresolved`, and the
fixture asserts exactly one batched call (an instrumented `gh` shim
fails loudly on a second `pr list` or any `pr view`). A fifth
worktree, `MERGED` 72 hours ago with a clean tree, where the fixture's
`snapshot --json` response names that worktree's path as a stream's
`cwd` with `health: alive` — kept, named `live lane`, and the fixture
asserts exactly one `snapshot --json` call total, shared with FR-020's
own check rather than a second call or a direct `kill`/`/proc` probe.

**FR-018.** When `--fix` removes a worktree under FR-017 **and** that
worktree's PR state was `MERGED` (not `CLOSED`), it also runs `git -C
"$MAIN" branch -D "<branch>"` once the `worktree remove` succeeds. A
`CLOSED`-but-unmerged PR's worktree is removed under FR-017 exactly the
same way, but its branch is left alone: unlanded work stays reachable
by name once the checkout is gone, where a merged branch's commits are
already in `origin`'s history under the merge commit and the local copy
is redundant.
*Acceptance:* fixture worktree on branch `pr-99` whose PR is `MERGED`
and otherwise eligible under FR-017; `gsp doctor --fix` asserts both the
worktree and `git -C "$MAIN" show-ref refs/heads/pr-99` are gone
afterward. A second fixture, identical but `CLOSED`, asserts the
worktree is gone and the branch still resolves.

**FR-019.** The identical four-part rule FR-017 states — PR state, age
against `mergedAt`/`closedAt`, clean tree, and no stream in FR-020's
own `snapshot --json` call naming the directory's own path as its
`cwd` with `health` other than `dead` — applies to
`$REVIEWS/review-pr<N>` directories (`REVIEW="$REVIEWS/review-pr$pr"`,
bin/gsp:7534), joined on `<N>` against the same batched call (no
`headRefName` lookup needed: the directory name already carries the PR
number); a review clone a live stream's `cwd` names is kept, named
`live lane`, the same as FR-017's worktree case. `clean)`'s existing
bare-argument branch
(bin/gsp:11249-11255) is amended to call the same
`libexec/gsp-doctor` selection this `gsp doctor --fix` arm calls,
replacing its own unconditional `if state != OPEN then rm -rf` with
the age-gated, dirty-tree-protected one — the literal fix for the
"153 of 159 already done, and the sweep that exists would have
destroyed a dirty one" gap §2's evidence measures. `gsp clean <pr>`'s
named-PR form (bin/gsp:12337-12340) is unchanged: an operator naming a
PR explicitly, not the automatic sweep this rule protects.
*Acceptance:* fixture `review-pr7` clone, `CLOSED` 72 hours ago, with an
uncommitted file: bare `gsp clean` (no argument) today would remove it
unconditionally; after this change, assert it is kept and named `dirty
tree`, exactly as `gsp doctor` alone reports it. A second fixture,
`MERGED` 72 hours ago, clean tree: both `gsp clean` (bare) and `gsp
doctor --fix` remove it. A third, `OPEN`: both keep it, unchanged from
today. A fourth, `MERGED` 72 hours ago, clean tree, where the
fixture's `snapshot --json` response names the clone's own path as a
stream's `cwd` with `health: alive`: both `gsp clean` (bare) and `gsp
doctor --fix` keep it, named `live lane`.

**FR-020.** `libexec/gsp-doctor` resolves every lane run directory
through one `python3 "$COCKPIT_LIB" snapshot --json` call
(`$GSP_COCKPIT_LIB` -> `$HOME/.local/libexec/gsp-cockpit`, the same
`$GSP_*_LIB` override shape §3 already names) rather than reading a
`pid` file or calling `kill` itself. For each stream the snapshot names,
its own `dir` is a zombie when `health` is `dead`, or `lifecycle` is
one of `finished`/`needs-owner`/`failed`/`orphaned` (health
`not-applicable`), **and** the directory's own mtime is older than
`GSP_CLEAN_STALE_HOURS` — FR-011's own variable and default (48),
reused here exactly as FR-017 reuses it rather than minting a second
name for the same clock. A stream whose `health` is `alive` or
`unknown`, or whose `lifecycle` is `running` or `starting`, is never
removed under either form — the "no live process" guard the brief
states, and the Skeptic's 2026-12-17 ask (point 2, taken): cockpit's
own three-way corroboration (`health_of()`, libexec/gsp-cockpit:478-512)
is the one liveness fact this unit reads, never a second `kill -0`
probe of its own. `--fix` removes the qualifying `<dir>` with `rm -rf`,
including any `.old.<digits>` sibling FR-043 (ENS-GSP-COCKPIT-001)
already folds under that tag. `$GSP_CACHE/cockpit-audit.log` — a single
file, not a lane directory, and the one record the brief names by name
— is never a target of any `gsp doctor` class; neither is the directory
of a stream whose `health` reads `alive`, which is the same "launch
records of a running lane are not swept" guarantee stated as a
consequence of the rule above rather than as a second check.
*Acceptance:* fixture `$LAUNCH_DIR` with two lane directories: one
reading `lifecycle: needs-owner`, mtime 72 hours old — removed. One
with a `pid` naming a real backgrounded `sleep` process and a
`launch.json`/log matching it, `lifecycle: running` — kept, named
`live`, and the fixture asserts `libexec/gsp-doctor` makes no `kill` or
`/proc` call of its own (an instrumented wrapper fails the test if
either is attempted directly rather than through the snapshot). A third
fixture reading `needs-owner` but only 1 hour old is kept, named `not
yet N hours old`.

**FR-021.** `gsp doctor`'s "stale locks" heading runs `libexec/gsp-clean
sweep --locks --dry-run` (FR-010/FR-011/FR-013, unchanged) and reprints
its `would remove <path> (<reason>)` lines verbatim under that heading;
`--fix` runs the identical sweep without `--dry-run`. This unit adds no
second lock rule: FR-011's PR-state-or-stale-and-unheld predicate is the
only one a lock is ever judged against.
*Acceptance:* an FR-011 fixture (stale, unheld `review-pr6.lock`) read
through `gsp doctor` asserts the same `would remove` line appears under
the "stale locks" heading, and through `gsp doctor --fix` asserts the
lock is gone, matching `gsp clean --locks`'s own fixture exactly.

**FR-022.** `gsp doctor`'s "install status" heading runs only
`sync-goose-config --check`'s manifest-comparison rows
(ENS-GSP-INSTALL-001 FR-005, unchanged) for a "dirty" line, naming the
file for each row. It does NOT call `libexec/gsp-drift check` or
reprint a "behind `origin/main`" line under this heading:
`bin/gsp`'s own command-start banner (ENS-GSP-INSTALL-001 FR-006)
already prints that fact on every `gsp` invocation, the one running
`gsp doctor` included, so a second copy here would show the same fact
twice in one run. The command is not re-implemented or amended;
`gsp doctor` composes its existing, already-tested output. Printing
nothing under this heading means the manifest comparison reported
nothing. `--fix` never acts on the install: the live install is
written only by `sync-goose-config --install`, run from a clean
checkout of `origin/main` (hard rule 5, ENS-GSP-SKILL-001 FR-009 item
5) — `gsp doctor --fix`'s five headings cover the other four; this one
is report-only, and its line names `sync-goose-config --install` as
the command that would act.
*Acceptance:* a fixture where `sync-goose-config --check`'s fixture
manifest has one `content-differs` row, and the fixture drift stamp is
separately behind `origin/main`: `gsp doctor` prints the manifest's
"dirty" line under "install status" and prints no "behind" line there,
even though `libexec/gsp-drift check` run on its own (at command
start) would report one; `gsp doctor --fix` leaves every manifest file
and the stamp unchanged.

**FR-023.** Every artifact FR-017/FR-019/FR-020/FR-021 would remove (or,
under the no-flag form, would list) gets exactly one line naming the
path and the reason, the same style FR-013 already uses; a kept
artifact's reason is also named (`PR still open`, `not yet N hours
past merge/close`, `dirty tree`, `unresolved`, `live lane`, `live`,
`not yet N hours old`), so `gsp doctor`'s report is never silent about
why something survived. `gsp doctor --fix` never removes an artifact
tied to an `OPEN` PR, an unresolved branch/number, or a live stream's
`cwd`, under any of FR-017/FR-019.
The no-flag form never deletes anything regardless of what it finds,
and the exit code is 0 whether or not anything qualified, matching
FR-013's existing `--dry-run` convention.
*Acceptance:* one fixture combining a `MERGED`-and-eligible worktree, an
`OPEN`-PR worktree, and an `unresolved`-branch worktree: `gsp doctor`
(no flag) lists all three with their reasons and removes none; `gsp
doctor --fix` removes only the first and leaves the other two, each
still reported with its own line on a second `gsp doctor` call.

### 4.6 `gsp clean`: the gate suite's own `gsp-index-test.*` work dirs

| ID | Requirement |
|---|---|
| **FR-024** | `gsp clean --test-tmp` sweeps `gsp-index-test.*` dirs. |
| **FR-025** | A `.pid` sibling marks liveness; age is the second test. |
| **FR-026** | `gsp clean` always runs it; low space drops the age floor. |
| **FR-027** | Still short after the sweep: name the dir, say so plainly. |
| **FR-028** | A directory that cannot be fully removed is reported once. |

**FR-024.** `bin/gsp`'s `clean)` flag branch (FR-010) gains one more
class, `--test-tmp`, combinable with `--locks`/`--states`/`--ledgers`/
`--gates-tmp`/`--attempts` and with `--dry-run` exactly as those five
classes already compose (`libexec/gsp-clean:6`). Selected alone or
with any of the other classes, it invokes `libexec/gsp-clean sweep` with
`--test-tmp` added to the selected classes, which globs
`${TMPDIR:-/tmp}/gsp-index-test.*` — the pattern `tests/run:77`'s own
`mktemp -d` already writes — for candidate directories. This class is
scoped to that one pattern only: it is not a second general sweep
engine for an arbitrary temp-directory family, it does not match
`g.XXXXXX` (`run_gates`'s own pattern, already swept by
ENS-GSP-GATES-001's `--gates-tmp`, FR-013/FR-014), and it does not
match `gsp-freeze-*` (ENS-GSP-FREEZE-001 FR-028's own closed ground,
§2) — both dropped from this amendment per the Skeptic's SLIMMER ask
(7f8f6d9cb14a, points 1 and 3). Converging this class with
`--gates-tmp` into one mechanism is named follow-up once
ENS-GSP-GATES-001's own open PR lands; this document does not design
that convergence now.
*Acceptance:* a fixture `${TMPDIR:-/tmp}` with two `gsp-index-test.*`
directories and one unrelated directory; `gsp clean --test-tmp`
exercises only the two matching directories against FR-025's rule,
and a fixture `g.XXXXXX`/`gsp-freeze-*` pair in the same tree is
asserted untouched by any `--test-tmp` run.

**FR-025.** `tests/run`'s own creation site (`tests/run:77`) writes a
`.pid` sibling alongside each `gsp-index-test.XXXXXX` directory it
creates — `<dir>.pid`, containing the pid of the `tests/run` process
that owns it — the same shape `g.XXXXXX`'s own `.pid` sibling already
takes (ENS-GSP-GATES-001 FR-008), named directly in this amendment's
own Requirement 2 rather than invented fresh. The same `EXIT` trap
that already removes the directory removes this sibling too. For
each `gsp-index-test.*` directory `--test-tmp` finds,
`libexec/gsp-clean` reads `<dir>.pid`: a directory with no sibling,
or whose sibling names a pid `kill -0` finds dead, is unowned; one
whose sibling names a live pid is never a candidate, regardless of
age. An unowned directory is removed only when, additionally, its
mtime is older than `GSP_CLEAN_TEST_TMP_STALE_HOURS` (default 2,
hours) — a setting of its own rather than FR-011's
`GSP_CLEAN_STALE_HOURS` (default 48, unchanged for every other class
this document's `gsp clean` sweeps), documented beside it for that
reason (§2): a gate run finishes in well under an hour and the `.pid`
check just above already guards a still-running one regardless of
age, so this one class alone carries a floor far tighter than the
general 48-hour one — "read, not inferred from age alone," age
staying the second condition exactly as this amendment's own
Requirement 2 states.
*Acceptance:* fixture (owned, old): a sibling names a live
backgrounded `sleep` pid, directory mtime 3 hours old — kept.
Fixture (unowned, old): sibling missing, mtime 3 hours old —
removed. Fixture (unowned, new): sibling missing, mtime 1 hour old —
kept, too new. Fixture (dead pid, old): sibling names a pid that does
not exist on the test host, mtime 3 hours old — removed.

**FR-026.** The `--test-tmp` sweep (FR-024/FR-025) runs on every
invocation of `gsp clean` — bare, PR-numbered, or any
`--locks`/`--states`/`--ledgers`/`--dry-run` combination — without
the operator passing `--test-tmp` itself, the "without the operator
asking" half of this amendment's own Requirement 3. When `--dry-run`
is among those flags, this sweep removes nothing and only names what
it would remove, exactly as FR-013 already requires of every class.
Before sweeping, `libexec/gsp-clean` reads `${TMPDIR:-/tmp}`'s
filesystem free-space and free-inode percentages (`df -P` and
`df -i -P` 'Avail'/'Use%'
columns for that mount); when either free percentage is at or below
`GSP_CLEAN_TMP_MIN_PCT` (default 10), FR-025's own
`GSP_CLEAN_TEST_TMP_STALE_HOURS` floor is dropped for that run only
— every unowned directory is removed regardless of mtime — so a run
close to full frees everything it safely can. This stays inside `gsp
clean`'s own dispatch arm and `libexec/gsp-clean`; per the Skeptic's
SLIMMER ask
(7f8f6d9cb14a, point 2, taken), it does not hook any other command's
dispatch, including the gate-dispatch entry point
(`run_gates`/`gates)`/`baseline)`, ENS-GSP-GATES-001 §3) this
amendment's own scope note already puts off-limits; a trigger at the
start of every gate-running command is named follow-up for
ENS-GSP-GATES-001 once its own open PR lands.
*Acceptance:* a fixture with free space/inodes above threshold and an
old unowned directory and a new unowned directory: bare `gsp clean`
(no flags, and separately the PR-numbered form) removes the old one
and keeps the new one, with no `--test-tmp` passed. A second fixture
with free inodes at exactly the threshold and only the new unowned
directory present asserts it is removed anyway (age floor dropped). A
third fixture asserts `libexec/gsp-clean`'s test double records no
call reaching any `gates)`/`baseline)`/`run_gates` code path. A
fourth fixture with an old unowned directory asserts `gsp clean
--locks --dry-run` removes nothing, prints its own `would remove`
line to stderr, and leaves the directory present afterward.

**FR-027.** After the sweep (FR-024-FR-026), `libexec/gsp-clean`
re-reads the same free-space/free-inode percentages. If either is
still at or below `GSP_CLEAN_TMP_MIN_PCT`, `gsp clean` prints one
line per remaining `gsp-index-test.*` directory naming its path and
why it survived (`live` for a live `.pid`; a directory FR-028
already recorded as irremovable is named by FR-028's own one-time
report, not repeated here), followed by one summary line naming the
current free-space and free-inode percentages against the
threshold, in plain words, on stderr. This runs whether or not any
directory qualified for removal at all, so a caller sees the
shortage named before a later, unrelated command fails against a
full temp filesystem instead. Exit status is unchanged by this
report alone — 0 unless an unrelated failure already set it —
matching Requirement 4 as written: advisory only, no new
non-zero-exit policy.
*Acceptance:* a fixture where free inodes stay below threshold after
the sweep, with two directories kept live: asserts both
per-directory lines and the summary line appear on stderr, and the
command's own exit status is still 0. A fixture where the sweep
brings free inodes back above threshold asserts neither the
per-directory lines nor the summary line print.

**FR-028.** A `gsp-index-test.*` directory FR-025/FR-026 selected for
removal but whose `rm -rf` exits non-zero (EBUSY, a sibling process
still writing into it, or similar) is recorded, once, to
`$CACHE/clean-stuck.list` (one path per line, created if absent) and
named on stderr exactly once at the point of that failure. On a later
`gsp clean` invocation, a path already listed in `clean-stuck.list`
is attempted again (removal is cheap and idempotent; a transient
EBUSY often clears on its own) but is never re-named on stderr while
it stays listed. A path that does eventually come off disk is pruned
from `clean-stuck.list` on the run that confirms it is gone. This is
Requirement 5 as written: "reported
once, not retried on every command" names the report, not the removal
attempt itself, which stays cheap enough to repeat silently.
*Acceptance:* a fixture directory whose removal is stubbed to fail
once then succeed: the first `gsp clean --test-tmp` names it on
stderr and writes it to `clean-stuck.list`; a second invocation (stub
now succeeding) removes it silently and prunes the list, with no
second stderr line. A fixture whose removal is stubbed to fail on
every invocation: three successive runs assert exactly one stderr
line total, on the first.

## 5. Non-goals

No owner-state labels, digest, or GitHub-side status field for a receipt or
a cleaned artifact (issue #26) — every signal this unit reads or writes is
a PR body line, a PR's existing `state`, or a local file; no new label is
created on any PR. No SQLite receipts or ledger journal (issue #39) — the
local receipt file stays a flat key=value cache, `$CACHE/run-*.ledger`
stays flat tab-separated lines; this unit changes what is *trusted*, not
the storage format. No change to `gsp usage` or `libexec/gsp-usage`'s
existing `--days` windowing — confirmed in §2 to already window correctly
against `usage_ledger.created_timestamp`; the one ledger-windowing defect
this unit found and fixes is FR-015's `retro)` loop alone. No automatic
`gh pr create`/`gh pr edit` call from `gsp body` — it stays a local, free,
stdout composer exactly as today; FR-003's two lines land in whatever body
text the caller posts, same as every other line `gsp body` already
composes. No promotion of `roadmap_pr`/`roadmap_section` into a third PR
body line (§0.1, OD-GSP-PROV-001-001, interim default: not in this unit).
No change to `state_queue_row`'s Receipt column: it remains a local-cache
view and is not redirected to the FR-005 rebuild in this unit.
No change to `gsp outbox` or the 3 held-review artifacts it tracks — the
problem statement's litter inventory names them, but the required `gsp
clean` flags (`--locks`/`--states`/`--ledgers`) do not cover them, because
an outbox item is unposted real review content with its own lifecycle
(`gsp outbox flush`/`drop`) already, not inert coordination litter; blindly
sweeping it would be data loss, not janitorial work. No change to
`libexec/gsp-case`, `libexec/gsp-spec-index`, `ladder_for`, model routing,
`config.yaml`, or `agabuza/ensans-storefront`'s own workflow definition
(specs/README.md §1, constitution H-06).

No remote branch deletion (§4.5 non-goal) — FR-018 runs `git branch -D`
on `$MAIN`'s own local ref only; nothing in this unit calls `git push
--delete` or `gh` against a branch. No action anywhere in
`agabuza/ensans-storefront`'s own checkout beyond the worktrees,
review clones and lane directories `gsp` itself creates for it under
`$GSP_WORKTREES`/`$GSP_REVIEWS`/`$LAUNCH_DIR` — `gsp doctor` never
walks a path outside those three roots, and never the storefront
repository's own working tree. No sweep of `$GSP_CACHE/cockpit-audit.log`
or of the directory belonging to any stream `gsp cockpit snapshot`
reads as `health: alive` (FR-020) — both are named explicitly because
the brief names them, even though FR-020's own predicate already
excludes each as a consequence of its "no live process" rule. No new
pid-liveness code: FR-020 reads `gsp cockpit`'s existing `health` field
and runs no `kill` or `/proc` read of its own (Skeptic ask
139b1d2e5a6d, point 2). No amendment to `libexec/gsp-cockpit`,
`libexec/gsp-drift`, or `sync-goose-config` — each is called as an
existing, separately specified command and none is this unit's to
govern (ENS-GSP-COCKPIT-001, ENS-GSP-INSTALL-001).

No sweep of `gsp-freeze-*` or any ENS-GSP-FREEZE-001-owned temporary
directory (§4.6 non-goal) — `agreed()`'s own `TemporaryDirectory` is
that document's closed ground (FR-028, its own acceptance item 13); a
repeat leak there is a regression report against ENS-GSP-FREEZE-001,
not a second class under this unit's `gsp clean` (Skeptic ask
7f8f6d9cb14a, point 3). No sweep of `g.XXXXXX` or any change to
`--gates-tmp` (§4.6 non-goal) — ENS-GSP-GATES-001 FR-013/FR-014
already owns that pattern's own sweep, with its own `.pid`-sibling
liveness test; converging the two mechanisms is named follow-up once
that document's own open PR lands, not this amendment's work
(Skeptic ask 7f8f6d9cb14a, point 1). No hook into any other
command's dispatch entry point to trigger FR-024's sweep before it
runs — including `gates)`, `baseline)`, or `run_gates` itself
(ENS-GSP-GATES-001 §3) — the sweep in §4.6 triggers only from inside
`gsp clean`'s own invocation (FR-026); a trigger at the start of
every gate-running command is named follow-up for ENS-GSP-GATES-001
once its own open PR lands (Skeptic ask 7f8f6d9cb14a, point 2). No
new non-zero-exit policy from FR-027's report (§4.6 non-goal) — it is
advisory, stated once on stderr, exactly as Requirement 4 asks.

## 6. Success metric

**Primary metric: 7-day cache-litter retention** — of the
`$GSP_CACHE` lock, state and ledger files created in a given 7-day window,
the share still present and already more than 48 hours past that window at
measurement time (i.e. old enough that FR-011/FR-012 would already have
swept them, had the janitor been run). This is the one figure both halves
of this unit's evidence converge on: issue #30's litter counts are a
symptom of this number sitting at 100%, unconditionally, forever.

**Baseline** (window 2026-09-23 00:00 to 2026-09-30 00:00 +02:00, the same
window the standing instructions and issue #48's snapshot use): verified
live against `~/.cache/gsp` file mtimes on 2026-10-01 — 399
lock/state/ledger files created in that window; **399 of 399 (100%)** are
still present and already stale by this unit's own 48-hour rule.

**Target:** <= 10% retention, measured the same way, over a comparable
7-day window after rollout, assuming `gsp clean --locks --states --ledgers`
is run at least once after that window closes (this unit ships the
command; it does not itself schedule it).

**Re-measure command** (reads only `~/.cache/gsp` file mtimes, no network,
no model call; first argument is the window's local-date start, default
shown reproduces the baseline above exactly; second argument is "now," for
reproducibility — omit it to use the real current time):

    python3 -c "
    import glob, os, sys, datetime
    tz = datetime.timezone(datetime.timedelta(hours=2))
    y, m, d = (int(x) for x in (sys.argv[1] if len(sys.argv) > 1
                                 else '2026-09-23').split('-'))
    start = datetime.datetime(y, m, d, 0, 0, tzinfo=tz).timestamp()
    end = start + 7 * 24 * 3600
    now = (datetime.datetime.now(tz).timestamp() if len(sys.argv) <= 2
           else datetime.datetime.fromisoformat(sys.argv[2]).timestamp())
    cache = os.path.expanduser('~/.cache/gsp')
    pats = ['*.lock', '*.state', 'run-*.ledger']
    total = stale = 0
    for pat in pats:
        for f in glob.glob(os.path.join(cache, pat)):
            mt = os.path.getmtime(f)
            if not (start <= mt < end):
                continue
            total += 1
            if (now - mt) / 3600 > 48:
                stale += 1
    pct = 100 * stale / total if total else 0
    print(f'{stale}/{total} ({pct:.1f}%) still present and stale')
    " 2026-09-23

Run with no arguments against the live cache on this host, this reproduces
399/399 (100.0%) exactly, confirming the source and window before relying
on it for the target comparison.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/provenance`
   (sourced by `tests/run`) exercising the acceptance criterion stated
   above, using fixture caches and fixture `gh` responses — no network
   call that reaches GitHub, no live model call, no dependency on the real
   `$GSP_CACHE`.
2. `bash tests/run` exits 0, including the updated `tests/run:747` and
   `tests/run:762` receipt-sync cases.
3. Every recipe under `recipes/` still parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. The new `libexec/gsp-receipts`, `libexec/gsp-clean`,
   `libexec/gsp-retro-ledger`, and `libexec/gsp-doctor` modules are mode
   644 like `libexec/gsp-case` and `libexec/gsp-calibration` (the only
   other two existing modules checked in at mode 644 on `main`;
   `libexec/gsp-usage`, `libexec/gsp-cockpit` and `libexec/gsp-drift` are
   755 despite being invoked via `python3`, an existing inconsistency
   this unit does not change, and neither of those two is edited by this
   unit at all); no execute mode changes relative to `main`.
6. No recipe's `version:` needs bumping — `recipes/prbody.yaml` is
   unchanged per FR-003; if any other recipe is touched by the
   implementation, its `version:` is bumped from the value on `main`.
7. The PR carries no secret, key or token, and `.gitignore` is unchanged or
   only extended, never narrowed.
8. `gsp body`'s output ends with the exact two lines FR-003 specifies for
   every fixture in `tests/provenance`, independent of the stubbed model's
   own output (FR-003's acceptance test).
9. `gsp receipts` with no argument and no local cache produces the same
   rows a fixture `gh pr list` response implies, with no `die` for an
   empty cache (FR-004's acceptance test) — the literal fix for "0
   receipts written."
10. `gsp clean --locks --states --ledgers --dry-run` never removes a file
    (FR-013's acceptance test), and the non-dry-run form removes exactly
    the fixtures FR-011/FR-012 name as eligible, no more and no fewer.
11. The owner has reviewed and accepted, changed, or rejected
    OD-GSP-PROV-001-001 before the implementing PR is merged (§0); the PR
    MAY be opened and iterated on beforehand. This specification PR itself
    is never self-merged.
12. `gsp doctor` (no flag) never removes a file or directory, for any
    fixture in `tests/provenance` (FR-016/FR-023's acceptance tests);
    `gsp doctor --fix` removes exactly the worktrees, review clones,
    lane directories and locks FR-017/FR-019/FR-020/FR-021 name as
    eligible, no more and no fewer, and deletes a local branch only
    under FR-018's merged case.
13. No fixture or acceptance test for FR-020 calls `kill`, reads
    `/proc`, or opens a `pid` file directly from `tests/provenance`'s
    own assertions — each reads `gsp cockpit snapshot --json`'s
    `health`/`lifecycle` fields instead, the one check `libexec/
    gsp-doctor` itself is also held to (FR-020).
14. `clean)`'s bare-argument review-clone sweep and `gsp doctor --fix`
    agree on every fixture in `tests/provenance`: neither removes a
    dirty or not-yet-stale review clone the other would keep (FR-019).
15. `gsp clean --test-tmp` and bare `gsp clean` agree on every
    fixture in `tests/provenance`: neither removes a live or
    not-yet-stale `gsp-index-test.*` directory the other would keep,
    and `gsp clean --test-tmp --dry-run` removes nothing (FR-024,
    FR-025, FR-026).
16. A free-space/free-inode fixture at or below
    `GSP_CLEAN_TMP_MIN_PCT` drops FR-025's age floor for that run
    only, and a fixture above threshold never drops it (FR-026's
    acceptance test).
17. `clean-stuck.list` gains exactly one line per directory the
    first time its removal fails, never a second line for the same
    directory while it keeps failing, and loses that line the run
    its removal first succeeds (FR-028's acceptance test).
18. A free-inode fixture still below `GSP_CLEAN_TMP_MIN_PCT` after
    the sweep prints one line per surviving `gsp-index-test.*`
    directory and one summary line on stderr, and exits 0 (FR-027).

**History:** see specs/changes/, newest v1.0.9
