# GSP Provenance and Cache Janitor — Receipts From GitHub, No Litter

**Specification ID:** ENS-GSP-PROV-001
**Status:** `Proposed` — implementation drafting and building MAY begin once
this specification reaches Ready, per the owner's standing 2026-10-01
instruction not to wait on merge for the high-impact backlog. Merging that PR
MUST NOT happen until OD-GSP-PROV-001-001 (`specs/README.md` §8) is accepted,
changed or rejected by the owner.
**Version:** 1.0.3

## 0. Open decisions

One policy choice this unit depends on is the owner's call, not the spec
author's. It has a proposed interim default so drafting and building are not
blocked (per the Status line above); it is registered in specs/README.md §8.

### 0.1 Does `roadmap_pr`/`roadmap_section` need its own PR-body line too?

FR-004's rebuild makes the spec-PR -> impl-PR -> status chain fully
recoverable from GitHub alone, per the problem statement's own words: "the
local file is a cache that can be deleted." `gsp receipts link`'s
`roadmap_pr`/`roadmap_section` fields (bin/gsp:2394-2403) are the one
exception — nothing on GitHub records them, so FR-007's merge step can only
carry them forward from a `build-pr<N>.receipt` file that still exists on
disk; deleting the cache loses them permanently, same as today. A stricter
design would add a third body line (e.g. `Roadmap: #<pr> <section>`) so this
one field is cache-deletable too. **Interim default (FR-007): no third line
in this unit** — `roadmap_pr`/`roadmap_section` stay local-only and
non-recoverable-after-deletion, an explicitly named gap rather than a silent
one; everything else §6's metric measures (the spec/impl/status chain) is
fully recoverable. This is OD-GSP-PROV-001-001.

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

## 2. Evidence

- **Only `build` ever writes a receipt, and only when it ran the whole
  chain itself.** `bin/gsp:3514-3527` (`build)`): `if [[ -n $source_pr ]];
  then ... > "$receipt"`. No other command — `specnew`, `feature`, a hand-run
  `gh pr create`, or a chain resumed after an interruption — writes this
  file. `gsp receipts list|sync` (bin/gsp:2328-2331) globs
  `$CACHE/build-pr*.receipt` and `die`s when none exist; it has no other
  source of truth.
- **The existing dashboard already shows the gap, unexplained.**
  `state_queue_row()` (bin/gsp:1693-1700) joins `gh pr list --state open`
  against `receipt_status()` (bin/gsp:1685-1691), which prints literal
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
  (bin/gsp:2161-2178): `[[ ${GSP_RETRO:-0} == 1 ]] || exit $st` returns
  *before* `command rm -f "$RUN_LEDGER"` (line 2176) is ever reached. FR-021's
  own comment says this default was flipped off deliberately to fix issue
  #23 ("fired 113 times a week and wrote nothing anyone read") — fixing #23
  left every top-level command that calls `goose_run` leaking its
  `$CACHE/run-<id>.ledger` file (`RUN_LEDGER`, bin/gsp:93) forever, by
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
  all, by any rule.** `review-pr<N>.lock` (bin/gsp:2703) and
  `specloop-pr<N>.lock` (bin/gsp:4243) are opened with `exec N>...` and
  released with `flock -u`/fd close; nothing ever `rm`s the zero-byte file
  itself. `specloop-pr<N>.state` (bin/gsp:4215) is only ever overwritten
  (`checkpoint()`, bin/gsp:4225-4232) or read, never deleted, except that
  `gsp clean <pr>` (bin/gsp:4137-4144) already removes `review-pr$pr.lock`
  for a *named* PR but **not** `specloop-pr$pr.lock` or
  `specloop-pr$pr.state`, despite both carrying the same PR number — an
  existing, narrower gap in the one sweep that does exist today.
- **`gsp retro`'s raw-ledger ingestion has no time filter at all, unlike
  its own rolling-ledger arm in the same function.**
  `retro_ledger_append()` (bin/gsp:2095-2109) prunes `ledger.tsv` by
  `$1 >= cut` (epoch, column 1) before ever writing it back — but the
  manual `retro)` command (bin/gsp:2182-2197) builds its report from that
  pruned file *plus* `for f in "$CACHE"/run-*.ledger; do cat "$f" >> "$led";
  done` — every orphan file in cache, unconditionally, though each line
  already carries its own `date -Iseconds` timestamp in column 1
  (bin/gsp:1169-1171) that could be compared against the requested window
  exactly as `ledger.tsv`'s epoch column already is. `gsp usage` is
  unaffected: `libexec/gsp-usage:128,133` already windows
  `usage_ledger.created_timestamp` against `strftime('%s','now',?)` for
  every query; it reads `sessions.db`, never `$CACHE/run-*.ledger`, so it
  carries none of this unit's defect and needs no change here.

## 3. Scope

In scope: the `body)`, `receipts)`, `clean)` and `retro)` case blocks in
`bin/gsp`, plus `bin/gsp`'s own command list (`bin/gsp:4499-4500` for `gsp
receipts`, `bin/gsp:4551` for `gsp clean`) and the three `README.md`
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
(`GSP_CASE_LIB`'s own lookup, bin/gsp:1576-1582; `GSP_USAGE_LIB`'s,
bin/gsp:2649-2654), then run as `python3 "$LIB" <subcommand> ...`, never a
bare path — each with tests under a new `tests/provenance`, sourced in
`tests/run` ahead of the corpus cases exactly as
`continuity`/`telemetry`/`hardening` already are (specs/README.md §3, house
rule 2: parsing and liveness decisions are "real data structures," not
string/line plumbing). Out of scope is listed in full in §5. The gate is
`bash tests/run`.

## 4. Requirements

### 4.1 Provenance lines in every impl PR body

| ID | Requirement |
|---|---|
| **FR-001** | `gsp body` validates the new `<spec-pr>` positional. |
| **FR-002** | `$MAIN`-relative resolved path yields commit or content hash. |
| **FR-003** | Shell appends both lines after the model call; never the model. |

**FR-001.** `gsp body`'s usage becomes `gsp body <spec-file> "<what the unit
does>" <spec-pr> [gate-label] [entry-point]` (bin/gsp:4066-4091): a new
required third positional, the number of the PR that carries the
specification being implemented. `<spec-pr>` MUST match `^[0-9]+$`; omitting
it or supplying another value is a usage error identical in style to the
existing `[[ $# -ge 2 ]] || die "usage: ..."` check, extended to `$# -ge 3`.
There is no optional/TODO path for this one field, unlike every other `gsp
body` parameter — a receipt that cannot be built because the body never named
a spec PR number is exactly the gap this unit exists to close. The command
list at `bin/gsp:4521` and `README.md:454` is updated to this argument order.
*Acceptance:* a test invokes `gsp body <spec> "summary"` with no third
argument, and another with `perf` as `<spec-pr>`, and asserts a non-zero exit
and a usage message naming `<spec-pr>`. A third test with three arguments and
a stubbed `goose_run` proceeds without that error.

**FR-002.** `gsp body` computes `<sha>` only after converting the resolved
spec path (from `resolve_spec`, bin/gsp:1883) to a `$MAIN`-relative path. A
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
already is (bin/gsp:2432-2433), so an existing reader sees the same shape.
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
bin/gsp:2307 defaults to `list` today) defaults to `sync` instead: the full
GitHub rebuild of FR-005-FR-007, not a read of whatever happens to be in
`$CACHE`. This is the literal fix for "0 receipts written for ~53 PRs" —
that count was always a property of which local files existed, and this
unit's whole point is that the local file stops being load-bearing. Sync
continues to stamp each local receipt it rebuilds or refreshes with
`index_sha` when the index helper is available, and leaves an existing stamp
unchanged when it is unavailable; a GitHub-derived row with no local file is
displayed only and does not create one. This preserves `tests/run:266` and
`tests/run:281` while receipt status remains GitHub-derived under FR-006.
*Acceptance:* a test runs `gsp receipts` with no local `build-pr*.receipt`
files present and a fixture `gh pr list` response containing two PRs with
both marker lines; asserts both rows appear in the output (today's
behaviour would `die "no receipts yet"). Tests update `tests/run:266` and
`tests/run:281` for the rebuilt-sync path while retaining their `index_sha`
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
same batch row's `mergedAt` field (today's behaviour, bin/gsp:2354-2358)
and keeps the existing `spec_id` backfill (bin/gsp:2363-2380) unchanged;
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

**FR-009.** `link` and `new` (bin/gsp:2394-2440) are unchanged: both still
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
`rr-<recipe>.count.lock` (bin/gsp:407) is out of scope for `--locks`: it is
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
at bin/gsp:93), `libexec/gsp-clean` parses `<pid>` from the filename and
qualifies the file for removal when its mtime is older than
`GSP_CLEAN_STALE_HOURS` (default 48, same env var and default as FR-011)
**and** `kill -0 <pid>` fails (no process with that pid exists) — the literal
"no live pid" case, since a ledger file's own name already carries the pid
that wrote it, with no "merged/closed" analogue (a ledger has no owning
PR). It skips a `run-*.ledger` file whose filename yields no `^[0-9]+$`
pid, naming it once on stderr — mirroring FR-011's skip rule for an
invalid `<N>` — since `GSP_RUN_ID` is env-overridable (bin/gsp:91) and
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

**FR-014.** `gsp clean <pr>` (bin/gsp:4137-4144, unchanged positional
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
done` loop (bin/gsp:2194) filters each line by its own column-1
`date -Iseconds` timestamp against the same `$since` epoch the `ledger.tsv`
arm (lines 2192-2193) already uses, instead of concatenating every orphan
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
(specs/README.md §1, house rule 6).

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
2. `bash tests/run` exits 0, including the updated `tests/run:266` and
   `tests/run:281` receipt-sync cases.
3. Every recipe under `recipes/` still parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. The new `libexec/gsp-receipts`, `libexec/gsp-clean`, and
   `libexec/gsp-retro-ledger` modules are mode 644 like `libexec/gsp-case`
   and `libexec/gsp-calibration` (the only other two existing modules
   checked in at mode 644 on `main`; `libexec/gsp-usage` and the rest are
   755 despite being invoked via `python3`, an existing inconsistency this
   unit does not change); no execute mode changes relative to `main`.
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

## 8. Version history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-10-01 | Initial specification. |
| 1.0.1 | 2026-10-01 | Clarified sync, cleanup, and retro rules. |
| 1.0.2 | 2026-10-01 | Fixed FR-004, FR-007, and FR-010-012 defects. |
| 1.0.3 | 2026-10-06 | Round 4: dry-run passthrough, state liveness, cites. |
