# GSP Configurable, Hardened Gates — One Gate List, On Disk, Bounded

**Specification ID:** ENS-GSP-GATES-001
**Status:** `Proposed` — ENS-GSP-GATES-001-ADOPT is accepted in
`decisions/`, so implementation may begin once this specification
merges. OD-GSP-GATES-001-001 to -004 are `accepted`, each at the
interim default §0.4 records; no default changed.
**Version:** 1.0.3
**Date:** 2026-10-20
**Owners:** the repository owner (adoption, and the four decisions, all
accepted 2026-10-19 under the delegation the records name); no other
approver.
**Related specifications:** ENS-GSP-HARD-001 (FR-005/FR-006 wall clocks,
FR-018/FR-019 gate incidents), ENS-GSP-PROV-001 (FR-010 to FR-013
`gsp clean`), ENS-GSP-CORPUS-001 (this corpus's layout), and the
constitution's H-01.

## 0. Scope notes and open questions

### 0.1 What this unit changes, and what it must not

`run_gates` (`bin/gsp:2147`) is one function with three defects: its gate
list is a literal, its work directory is unnamed and unguarded, and no
gate has a wall clock. This unit makes the list a value, moves the work
directory onto disk under a trap, and bounds each gate. It does not
change the baseline/delta arithmetic over the vitest failing set, the
`--- <label> ---` header the log already carries, or any verdict the
storefront gets today — with two stated exceptions, both of which are
recorded decisions rather than silent changes:

1. `GATE FAILED:` begins carrying the whole label (`pnpm test`, not
   `test`), because the label is now the command text. §0.5 item 1
   explains why the problem statement's "unchanged" is a mistaken
   premise about today's code, and OD-GSP-GATES-001-002 records the
   consequence.
2. A gate that fails while the vitest failing set stays empty stops
   reading as `baseline` (FR-012). Without this the goose-config gate
   this unit exists to enable would report `baseline` on a red
   `tests/run`, because `failing_set` reads vitest marker lines only
   (`bin/gsp:2142`). OD-GSP-GATES-001-004 records it.

Two further additions beyond the dictated list are named here so a
reviewer can see them as additions, not as smuggled scope: FR-014 (a
prune at `run_gates` entry; §6 cannot be met without it) and FR-008's
extension of the same work-dir root and trap to `gsp baseline`'s own
`mktemp -d` (`bin/gsp:4647`), which leaks by exactly the same mechanism.

A third addition, FR-021, arrived in review round 1 for the same reason:
the evidence FR-016 hands the reviewer has to say which commit it judged
and how the run ended, or a cached gate log can be read as a verdict
about a tree it never saw. It adds three header lines to the gate log and
changes no arithmetic.

### 0.2 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `FR-nnn` in §4; a sentence in §0 to §3
describes or motivates, and binds nothing on its own.

### 0.3 Scope of authority, and this corpus's register

This document owns `run_gates`, the `gates` and `baseline` dispatch arms
that call it, `failing_set`, the gates-tmp class in `libexec/gsp-clean`,
the `gates` parameter of `recipes/pr-review.yaml`, and the one `gates=`
argument the `review` arm passes to that recipe (`bin/gsp:3210`). It owns
no model call, no provider ladder rung and no review-round arithmetic —
and, specifically, not the gate summaries `gsp body` and `gsp ready`
build (`bin/gsp:4511-4518`, `:4571`), which ENS-GSP-PROV-001 FR-001
reaches and §5 names as a gap this unit leaves open.

Per the constitution's P-01, an accepted decision record outranks this
document. Registration here follows ENS-GSP-CORPUS-001 FR-004 and FR-006,
not the storefront's prose register, which FR-006 deleted from this
corpus: this unit's adoption gate is the record
`decisions/ENS-GSP-GATES-001-ADOPT.md`, and the generated row in
`specs/state/decisions.md` is where it is read from.

H-06 (boundary) holds: nothing here redefines ENS-WORKFLOW-001. The
storefront's five gates keep their commands, their log header, their
failing set and their delta output; what changes is that they are now a
default value rather than a literal, and that each one has a wall clock
and a disk-backed work directory.

### 0.4 Adoption gate

**Accepted on 2026-10-19.** ENS-GSP-GATES-001-ADOPT is accepted, so
building may begin once this specification PR merges, and each of the
four decisions below is accepted at the interim default this section
already recorded — no default was changed by the acceptance. The five
records in `decisions/` carry the delegation the acceptance rests on
and the one-line background for it. What was accepted:

- **ENS-GSP-GATES-001-ADOPT** — that this unit may be built, once this
  specification PR merges.
- **OD-GSP-GATES-001-001** — the gate list comes from `GSP_GATES` plus a
  per-repo table in `bin/gsp`, not from the target repository's own
  constitution.
- **OD-GSP-GATES-001-002** — `GATE FAILED:` carries the full label, which
  breaks `gsp incidents` offender grouping once.
- **OD-GSP-GATES-001-003** — the GSP_*-stripped gate environment is
  scoped to the repository, not to where the list came from.
- **OD-GSP-GATES-001-004** — a gate failure with an empty vitest delta
  reads `fail`, not `baseline`.

**What only the owner can supply:** nothing this unit needs. The 900 s
per-gate budget, the `;` separator, the one-day prune and the
`bash tests/run` default are the problem statement's own numbers and are
treated as settled, not open. OD-GSP-HARD-001-001 is `accepted` (owner,
2026-10-20) on `goose_run`'s per-role timeouts; it does not govern
`GSP_GATE_TIMEOUT`, which is a new budget over a gate process, not over
a model call.

### 0.5 Three corrections to the problem statement

Recorded here because a false premise that reaches §4 becomes invisible.
Each is re-stated with its evidence in §2; none changes what §4 requires.

1. **Today's two gate labels already disagree.** The log header says
   `--- pnpm install ---` (`bin/gsp:2172`) but the failure line says
   `GATE FAILED: install` (`bin/gsp:2173`). Making the label the command
   text keeps the header byte-for-byte and changes the failure line.
2. **`gsp review` never runs the gates.** `run_gates` has exactly two
   callers, the `gates` (`bin/gsp:4644`) and `baseline`
   (`bin/gsp:4650`) dispatch arms; the review round (`bin/gsp:3210`)
   calls neither and is passed no gate result at all. So "every gsp
   review there runs five pnpm gates" is not what happens: the five
   gates run when an operator runs `gsp gates` or `gsp baseline`, and
   the reviewer re-runs tests because `recipes/pr-review.yaml:126` tells
   it to and nothing tells it what already ran. That is the gap FR-015
   and FR-016 close.
3. **The ENOSPC artifact is dated 2026-09-05, not 10-05 or 10-07.** The
   one gate log on this machine carrying `ERR_PNPM_ENOSPC` is
   `$GSP_CACHE/gates-review-pr71.log`, stamped
   `### date: 2026-09-05T00:30:56+02:00`, with the error naming
   `/tmp/tmp.yHwyGNPNvA/node_modules/...`. The five gate logs stamped
   2026-10-05 or 2026-10-07 each carry exactly one `GATE FAILED: test`
   and no ENOSPC, so the degraded-nights dates are unverified here. The
   mechanism is confirmed, the inode counts are not reproducible from
   anything this repository keeps (§2, last two rows), and the remedy is
   unaffected either way.

## 1. Purpose

The gate is the one deterministic fact a review round has. In this
repository it is `bash tests/run` (constitution H-01), and `run_gates`
cannot run it: the gate list is a literal `for g in install
validate:catalog check test build` over `pnpm` (`bin/gsp:2172`). So no
gate has ever run against a goose-config PR — the action log has 246
`gate` rows and not one of them names a goose-config label — and the
tooling PRs opened on 2026-10-08 (#85 to #89) were still open eleven
days later, reviewed from hand-written briefings, because the one
command that would have produced the fact was pointed at a Node project
that does not exist here.

The same function also writes its working copy of the tree into an
unnamed `mktemp -d` on a tmpfs `/tmp` (1 048 576 inodes), with no trap
and no wall clock, and deletes it only if every gate returns. One
surviving log shows where that ends: `ERR_PNPM_ENOSPC` while pnpm
symlinked into `/tmp/tmp.yHwyGNPNvA/node_modules`. A work directory
nothing can name is also a work directory nothing can sweep.

This unit makes the gate list a value with a per-repo default, puts the
work directory on ext4 under a trap with a per-gate wall clock, gives
`gsp clean` a rule for the leftovers, and tells the reviewer what gsp
already ran so a round stops re-deriving it.

## 2. Evidence

Read on `main` at `6f8c3ab` and from `$GSP_CACHE` on the owner's host,
2026-10-19.

- The gate list is a literal over five pnpm scripts — `bin/gsp:2172`.
- The header label is `pnpm <script>` while the failure label is
  `<script>` — `bin/gsp:2172-2173`.
- The incident subject is the failure label plus the run label —
  `bin/gsp:2211-2212`.
- 246 `gate` rows, whose subjects are only `test` (234), `check` (9) and
  `build` (3) — `$GSP_CACHE/incidents.log`.
- 0 `gate` rows naming any goose-config label — the same file.
- `run_gates`'s only callers are the `gates` and `baseline` dispatch
  arms — `bin/gsp:4644`, `bin/gsp:4650`.
- The review round passes no gate result to the recipe —
  `bin/gsp:3210-3216`.
- `pr-review.yaml` declares no `gates` parameter and names `pnpm` once —
  `recipes/pr-review.yaml:14-68`, `:126`.
- `prbody` and `ready` already take a `gates` parameter —
  `bin/gsp:4521`, `bin/gsp:4571`.
- The work dir is a bare `mktemp -d`, with no template — `bin/gsp:2161`.
- Every other `mktemp` in the file names `${TMPDIR:-/tmp}/gsp-*` —
  `bin/gsp:141`, `:1154`, `:1925`, `:2333`, `:2428`, `:2567`, `:2725`,
  `:2942`, `:4597`.
- The copy is removed only after the gate loop returns, under no trap —
  `bin/gsp:2176`.
- `gsp baseline` repeats the same unnamed-dir pattern — `bin/gsp:4647`,
  `:4652`.
- `/tmp` here is tmpfs: 1 048 576 inodes, 7.7 GB — `df -i /tmp`,
  `df -h /tmp`.
- `$GSP_CACHE` defaults to `$HOME/.cache/gsp`, which is ext4 —
  `bin/gsp:16`, `df -T`.
- Source trees default to the Windows mount — `bin/gsp:11`, `:15`.
- One real ENOSPC run, under `/tmp/tmp.yHwyGNPNvA`, dated 2026-09-05 —
  `$GSP_CACHE/gates-review-pr71.log`.
- The 2026-10-05 and 2026-10-07 gate logs carry one `GATE FAILED: test`
  each and no ENOSPC — five `$GSP_CACHE/gates-*.log`.
- `failing_set` reads vitest marker lines only — `bin/gsp:2142-2145`.
- `timeout --kill-after=30s <budget>` is already the house pattern —
  `bin/gsp:1209`, `:1215`, `:992`.
- `gsp clean` already sweeps by class flag, staleness and pid liveness —
  `libexec/gsp-clean:65`, `:107`, `:122`.
- A per-repo knob for this repository already exists — `bin/gsp:2375`.
- `GSP_GATES` is used nowhere today — `git grep GSP_GATES`.
- H-01: the gate here is `bash tests/run`, and `gsp gates` "does not
  apply to this repo" — `specs/constitution.md`.
- #85 to #89 opened 2026-10-08 and were still open on 2026-10-19;
  #83 and #84 merged after ten days — `gh pr list`.
- **Unverified:** the 16 219 s maximum gate duration and the 282k inodes
  in 2 h 20 min. Nothing records a gate's duration — field 2 of
  `incidents.log` is the pid (`bin/gsp:116`) — and the retro ledger has
  no gates row. The tmpfs inode cap above makes 282k dimensionally
  plausible (27% of it); that is as far as this corpus can check it.

## 3. Scope

In scope: `run_gates` and `failing_set` in `bin/gsp`; the `gates`,
`baseline` and `clean` dispatch arms; the `review` arm's parameter
assembly (`bin/gsp:3210`), its `gates=` argument only; `libexec/gsp-clean`;
`recipes/pr-review.yaml`; `gsp --help`'s env block; one new `tests/gates`
suite sourced by `tests/run`.

Out of scope: `bin/gsp` outside those arms, every other recipe, the root
`README.md` (ENS-GSP-CORPUS-001 §0.3 holds it for a later unit), and the
storefront's own CI.

## 4. Requirements

### 4.1 The gate list is a value

| ID | Requirement |
|---|---|
| **FR-001** | `GSP_GATES` is a `;`-separated list; each entry is a `bash -c`. |
| **FR-002** | The default list reproduces today's five gates and header. |
| **FR-003** | `agabuza/goose-config` defaults to `bash tests/run`. |
| **FR-004** | The gate environment is per-repo; `GSP_GATES_ENV` overrides. |

**FR-001.** `run_gates` MUST resolve a gate list before it runs anything,
and MUST run each entry as `bash -c "<entry>"` with the working directory
set to the copied tree (FR-005). An entry's **label** is its command text
verbatim. The separator is `;`; surrounding whitespace is stripped from
each entry and an empty entry is skipped. Each entry gets a fresh shell,
so a `cd` or an export inside one entry MUST NOT reach the next; what one
entry leaves on disk does. A list that resolves to zero entries MUST
`die` naming `GSP_GATES`, never run zero gates and report a pass.
*Acceptance:* `tests/gates` sets `GSP_GATES='echo one;;  echo two  '`,
replays the log, and finds exactly two labels, `echo one` and `echo two`;
`GSP_GATES=';'` exits non-zero with `GSP_GATES` in the message.

**FR-002.** With `GSP_GATES` unset and no per-repo default (FR-003), the
list MUST be exactly:

```text
pnpm install;pnpm validate:catalog;pnpm check;pnpm test;pnpm build
```

For each entry the log MUST carry `--- <label> ---` before the gate's
output, which for this list reproduces today's `--- pnpm install ---`
line byte for byte. The log's header block MUST additionally carry one
`### gates: <list>` line, so a run killed inside its first gate still
records what it was going to run. A gate that exits non-zero MUST write
`GATE FAILED: <label>`, which for this list changes today's text from
`GATE FAILED: install` to `GATE FAILED: pnpm install`
(OD-GSP-GATES-001-002).
*Acceptance:* `tests/gates` asserts the resolved default list string
equals the line above, character for character; and that a replayed log
of the default list yields five `--- pnpm … ---` headers in that order.

**FR-003.** When `GSP_REPO` is `agabuza/goose-config` and `GSP_GATES` is
unset, the list MUST be `bash tests/run`. The per-repo default MUST live
in `bin/gsp` as a table keyed on `$REPO`, next to the existing per-repo
knob at `bin/gsp:2375`, and MUST NOT be read from the target repository's
constitution (OD-GSP-GATES-001-001). `GSP_GATES`, when set, MUST win over
the table for any repo.
*Acceptance:* `tests/gates` resolves the list under
`GSP_REPO=agabuza/goose-config` with `GSP_GATES` unset and gets
`bash tests/run`; under the same repo with `GSP_GATES='echo x'` it gets
`echo x`; under `GSP_REPO=agabuza/ensans-storefront` with `GSP_GATES`
unset it gets FR-002's list.

**FR-004.** When `GSP_REPO` is `agabuza/goose-config`, every gate MUST run
with every environment variable whose name begins `GSP_` removed from its
environment, whatever the list's source was (OD-GSP-GATES-001-003). For
every other repo the gate inherits the environment, as today.
`GSP_GATES_ENV=clean|inherit` MUST override that default in either
direction; any other value MUST `die`.
*Acceptance:* `tests/gates` uses a gate entry that prints
`compgen -e | grep -c '^GSP_'` and asserts `0` under
`GSP_REPO=agabuza/goose-config` with `GSP_CACHE` and `GSP_REPO` both
exported, and non-zero under `GSP_GATES_ENV=inherit`.

### 4.2 The work directory is on disk, named, and trapped

| ID | Requirement |
|---|---|
| **FR-005** | The work dir is `$GSP_GATES_TMP`'s `g.XXXXXX`, on disk. |
| **FR-006** | A `trap` removes it on RETURN, INT and TERM. |
| **FR-007** | A work-dir root under `/mnt/` is refused before any copy. |
| **FR-008** | The work dir carries its pid; `baseline` shares the root. |

**FR-005.** `run_gates` MUST create its working copy as
`mktemp -d "${GSP_GATES_TMP:-$GSP_CACHE/gates-tmp}/g.XXXXXX"`, creating
the root directory first if it is absent. It MUST NOT call bare
`mktemp -d`, and MUST NOT place the copy under `TMPDIR` or `/tmp`.
*Acceptance:* `tests/gates` runs a gate list that prints `$PWD`, with
`GSP_GATES_TMP` set to a case-local directory, and asserts the printed
path matches `<that dir>/g.[A-Za-z0-9]\{6\}`.

**FR-006.** Before the copy begins, `run_gates` MUST install a `trap`
that removes the work directory and its pid file (FR-008) on `RETURN`,
`INT` and `TERM`. After `run_gates` returns by any of those paths, no
`g.*` entry it created may remain. The removal MUST NOT depend on the
gates having passed, on the copy having completed, or on the function
reaching its last line.
*Acceptance:* `tests/gates` runs a three-entry list whose second entry
exits 1, and asserts the gates root holds no `g.*` entry afterwards; a
second case sends `TERM` to the `gsp gates` process mid-run and asserts
the same.

**FR-007.** If the resolved work-dir root is under `/mnt/`, `run_gates`
MUST `die` before copying anything, naming `GSP_GATES_TMP` and the root
it refused. A Windows-mount work directory is the failure the copy
exists to avoid (`bin/gsp:2162`), and discovering it through a
half-finished `pnpm install` costs minutes and reports as a gate failure.
*Acceptance:* `tests/gates` sets `GSP_GATES_TMP=/mnt/c/does-not-matter`
and asserts a non-zero exit whose message names `GSP_GATES_TMP`, with no
directory created.

**FR-008.** Alongside each work directory, `run_gates` MUST write
`<work-dir>.pid` containing the pid of the `gsp` process that owns it,
and FR-006's trap MUST remove both. The `baseline` dispatch arm
(`bin/gsp:4647`) MUST materialise `$BASELINE_REF` into a work directory
from the same root, with the same template, pid file and trap, instead of
its present bare `mktemp -d`.
*Acceptance:* `tests/gates` asserts that a gate entry can read a
`g.*.pid` sibling whose contents are a live pid, and that `gsp baseline`
under a stubbed `git archive` leaves no `g.*` entry behind.

### 4.3 Every gate has a wall clock

| ID | Requirement |
|---|---|
| **FR-009** | Each gate runs under `timeout`, 900 s by default. |
| **FR-010** | 124/137 writes `GATE TIMEOUT:`; other non-zero, `GATE FAILED:`. |
| **FR-011** | `failing_set` reads a `GATE TIMEOUT:` line as a failure. |
| **FR-012** | A new gate failure reads `fail`, not `baseline`. |

**FR-009.** Each entry MUST be invoked as
`timeout --kill-after=30s "${GSP_GATE_TIMEOUT:-900}" bash -c "<entry>"`,
matching the pattern `goose_run` already uses (`bin/gsp:1209`). A
`GSP_GATE_TIMEOUT` that is not a non-negative integer MUST `die` naming
the variable; `0` MUST be accepted and MUST mean no bound, for the one
case — a gate legitimately longer than any budget — where the operator
has decided to wait.
*Acceptance:* `tests/gates` asserts the non-integer value exits non-zero
naming `GSP_GATE_TIMEOUT`, and that the resolved budget is 900 when the
variable is unset.

**FR-010.** A gate exiting 124 or 137 — `timeout`'s SIGTERM and SIGKILL
codes, classified exactly as ENS-GSP-HARD-001 FR-006 classifies them for
model calls — MUST write `GATE TIMEOUT: <label>` to the log and MUST NOT
also write `GATE FAILED: <label>`. Any other non-zero exit MUST write
`GATE FAILED: <label>`. A zero exit MUST write neither. The list MUST
continue to the next entry in both failing cases, as today.
*Acceptance:* `tests/gates` runs `GSP_GATE_TIMEOUT=1` over
`sleep 30;echo after` and asserts the log holds `GATE TIMEOUT: sleep 30`,
no `GATE FAILED: sleep 30`, and the `--- echo after ---` header that
proves the list continued.

**FR-011.** `failing_set` MUST treat each distinct `GATE TIMEOUT: <label>`
line in the log as a member of the failing set it writes to
`$CACHE/gates-<label>.txt`, in addition to the vitest marker lines it
reads today. It MUST NOT change how those marker lines are matched or
normalised, so a log with no timeout line yields byte-identical output to
today's.
*Acceptance:* `tests/gates` replays a fixture log holding one vitest
marker line and one `GATE TIMEOUT:` line and finds both in
`gates-<label>.txt`; replaying the existing `tests/hardening` fixture
yields the same set it yields today.

**FR-012.** `run_gates` MUST also write the set of `GATE FAILED:` labels
in the log to `$CACHE/gatefail-<label>.txt`, and, for a non-`baseline`
label with a cached `$CACHE/gatefail-baseline.txt`, MUST set the run's
result to `fail` when that set contains an entry the baseline's does not
— even when the vitest delta is empty. The vitest sets, the
`new-<label>.txt` delta, the incident detail string and `gsp delta`'s
output MUST be unchanged (OD-GSP-GATES-001-004). With no cached
gate-failure baseline, a non-empty gate-failure set MUST also read
`fail`, for ENS-GSP-HARD-001 FR-019's reason: with nothing to compare
against, the honest record is still `fail`.
*Acceptance:* `tests/gates` replays a log whose vitest set equals the
cached baseline but which adds one `GATE FAILED: bash tests/run` absent
from `gatefail-baseline.txt`, and asserts the recorded incident result is
`fail`; a second case, identical but with the label present in the
baseline's gate-failure set, asserts `baseline`.

### 4.4 Nothing is left on disk

| ID | Requirement |
|---|---|
| **FR-013** | `gsp clean --gates-tmp` prunes `g.*` older than one day. |
| **FR-014** | `run_gates` prunes dead siblings before creating its own. |

**FR-013.** `gsp clean` MUST accept a `--gates-tmp` class flag, combining
with `--dry-run` and with the other class flags exactly as
ENS-GSP-PROV-001 FR-010 defines them. It MUST remove every `g.*` entry
and its `.pid` sibling under `${GSP_GATES_TMP:-$GSP_CACHE/gates-tmp}`
whose mtime is older than `${GSP_CLEAN_GATES_HOURS:-24}` hours, except
one whose `.pid` names a live process, which MUST be kept and MUST be
reported as kept. Each removal MUST print one line in `libexec/gsp-clean`'s
existing `emit` form. The selection and liveness logic MUST live in
`libexec/gsp-clean`, not in bash (constitution H-02).
*Acceptance:* `tests/gates` builds a gates root holding a fresh `g.*`, an
old `g.*` with a dead pid, and an old `g.*` with this test's own pid;
`--gates-tmp --dry-run` names only the second, `--gates-tmp` removes only
the second, and the third is reported as kept.

**FR-014.** Before creating its own work directory, `run_gates` MUST
remove every `g.*` entry under the same root whose `.pid` file is absent
or names a dead process **and** whose mtime is older than one hour. It
MUST NOT remove an entry whose pid is live, at any age: two gate runs may
overlap. A failure to remove one MUST NOT abort the run.
*Acceptance:* `tests/gates` seeds one old dead-pid entry and one old
live-pid entry, runs a one-gate list, and asserts the first is gone, the
second is untouched, and the run's own entry is gone when it returns.

### 4.5 The reviewer is told what already ran

| ID | Requirement |
|---|---|
| **FR-015** | `pr-review.yaml` takes `gates` and stops naming pnpm. |
| **FR-016** | The round fills it from the list and the labelled run. |

**FR-015.** `recipes/pr-review.yaml` MUST gain an optional `gates`
parameter, defaulting to a string that says no gate result was supplied
and that the reviewer must therefore establish the gate itself. Its
instructions MUST stop naming `pnpm` (today `recipes/pr-review.yaml:126`)
and MUST instead tell the reviewer to read the `gates` block and to run a
gate command only when a finding depends on a result that block does not
carry. Its `version:` MUST be bumped (constitution H-03).
*Acceptance:* `tests/gates` asserts `recipes/pr-review.yaml` parses as
YAML, declares a `gates` parameter, contains no `pnpm`, and carries a
`version:` greater than the one on `main`.

**FR-016.** The round's gate label MUST be exactly `review-pr<pr>` — the
form the one surviving review gate log already uses
(`gates-review-pr71.log`, §2) — and the round MUST read no other label:
a label the operator chose for some other tree is not evidence about
this PR. When it invokes the review recipe (`bin/gsp:3210`), `gsp` MUST
pass `gates=` built, in this order, from:

1. `repo: $REPO` and the effective gate list for `$REPO` resolved by
   FR-001 to FR-003, one entry per line. Both are free to resolve and
   MUST always be present, whether or not a gate ran.
2. When `$CACHE/gates-review-pr<pr>.log` exists: the `commit:` and
   `result:` values and every `GATE FAILED: <label>` and
   `GATE TIMEOUT: <label>` label that log carries, each read by FR-021's
   rule, followed by the vitest delta in the same form `gsp delta`
   prints — or, with no baseline cached at `$CACHE/baseline.txt`, one
   line saying so in place of a delta, never a bare count presented as
   one. A `result:` the log does not carry MUST read `unknown`.
3. One line comparing that `commit:` against the PR's current head
   (`current_head`, `bin/gsp:1452`): that the evidence matches the head
   under review when the two are equal, and otherwise `STALE: the gate
   ran against <gate-sha>, the head is <head-sha>` plus the instruction
   to establish the gate itself. When either side is `unknown` — no
   recorded commit, or a GitHub that did not answer — the line MUST read
   stale, never as a match.
4. When that log does not exist: FR-015's default string, stating that no
   gate result was supplied and that running the gates is the operator's
   step.

The block MUST NOT state an outcome derived from the vitest failing set
alone. `bash tests/run` fails without writing a vitest marker line, so
`gates-review-pr<pr>.txt` can be empty while the gate was red, and a
block built from that count would hand the reviewer `0 failing` about a
failed gate — which is why part 2 carries `result:` and the
`GATE FAILED:` labels and not a count. `gsp` MUST NOT run the gates as
part of a review round (§0.5 item 2): resolving the list is free, running
it is not.
*Acceptance:* `tests/gates` drives the round's parameter assembly with a
stubbed `goose run` and asserts, in three cases, that the recorded
`gates` parameter (a) holds `bash tests/run` and the no-cached-run line
under `GSP_REPO=agabuza/goose-config` with no gate log present; (b) for a
fixture `gates-review-pr<pr>.log` carrying a `commit:`, `result: fail`,
one `GATE FAILED: bash tests/run` and no vitest marker line, names that
sha, `fail` and that label, and nowhere says `0 failing`; (c) for a
fixture whose `commit:` differs from a stubbed `current_head`, carries
the `STALE` line naming both shas.

### 4.6 The variables are documented where they are read

| ID | Requirement |
|---|---|
| **FR-017** | `gsp --help` documents every variable and flag this unit adds. |

**FR-017.** `gsp --help`'s env block (`bin/gsp:5074` onwards) MUST
document `GSP_GATES`, `GSP_GATES_TMP`, `GSP_GATE_TIMEOUT`,
`GSP_GATES_ENV` and `GSP_CLEAN_GATES_HOURS` with their defaults, and the
`clean --gates-tmp` flag in the `clean` entry, in the form the block
already uses for `GSP_GATES_LOG` (`bin/gsp:5101`). The root `README.md`
is out of scope (§3); that it will therefore describe a gate list it no
longer governs is a named gap, for the later unit
ENS-GSP-CORPUS-001 §0.3 reserves.
*Acceptance:* `tests/gates` asserts `gsp --help` output names each of the
five variables and `--gates-tmp`.

### 4.7 The three fixtures the problem statement names

| ID | Requirement |
|---|---|
| **FR-018** | A `GSP_GATES_LOG` replay fixture over the new labels. |
| **FR-019** | A stub gate that sleeps past `GSP_GATE_TIMEOUT`. |
| **FR-020** | A stub that fails mid-way leaves no work dir. |

**FR-018.** `tests/gates` MUST hold a `GSP_GATES_LOG` replay fixture
written in the new label form — `--- bash tests/run ---`,
`GATE FAILED: bash tests/run`, `GATE TIMEOUT: bash tests/run` — and MUST
drive the FR-011 and FR-012 arithmetic through it without running any
gate, the way `tests/hardening:555-600` drives FR-018/FR-019 today. The
existing `tests/hardening` fixture MUST keep passing unmodified.
*Acceptance:* both suites pass under `bash tests/run`; `tests/gates`
replays the new fixture and `tests/hardening` replays the old one.

**FR-019.** `tests/gates` MUST hold a case whose gate list sleeps past a
case-local `GSP_GATE_TIMEOUT` and assert all three consequences in one
place: the `GATE TIMEOUT:` line (FR-010), its membership in
`gates-<label>.txt` (FR-011), and the `fail` result the run records. The
case MUST set `GSP_GATE_TIMEOUT` to a value that keeps `tests/run`'s own
wall clock measured in seconds.
*Acceptance:* the case passes offline, with no pnpm, no network and no
model call, in under 10 s.

**FR-020.** `tests/gates` MUST hold a case whose gate list fails on an
entry that is not the last, and assert that the gates root holds no `g.*`
entry and no `g.*.pid` file once `gsp gates` has returned.
*Acceptance:* the case passes offline; it asserts on the root's listing,
not on one path it predicted.

### 4.8 A gate log says which tree it judged, and how it ended

| ID | Requirement |
|---|---|
| **FR-021** | The log carries `repo:`, `commit:` and one `result:`. |

**FR-021.** In the log's header block, beside the `### gates:` line
FR-002 adds, `run_gates` MUST write `### repo: $REPO` and
`### commit: <sha>`, where `<sha>` is `git -C <src-dir> rev-parse HEAD`
and is the literal `unknown` when `<src-dir>` is not a work tree or the
command fails. For the `baseline` arm (FR-008) the sha is the one
`$BASELINE_REF` resolves to. After the baseline arithmetic of FR-012,
`run_gates` MUST append `### result: <outcome>`, whose value is the same
`fail` or `baseline` it records on that run's incident rows — no third
verdict is introduced here — and the log MUST end up carrying exactly one
`### result:` line: a `GSP_GATES_LOG` replay MUST replace any `### result:`
line the replayed log already held rather than add a second. A replay
inherits the replayed log's `commit:` line, and writes `unknown` when it
has none; it MUST NOT substitute the sha of whatever tree the replaying
host happens to sit on. The set of `GATE FAILED:` labels readable from
the log MUST be the set FR-012 writes to `$CACHE/gatefail-<label>.txt`,
so the two artifacts cannot disagree about which gates failed.
*Acceptance:* `tests/gates` runs a two-entry list whose second entry
exits 1 against a case-local git work tree and asserts the log carries
`### repo:`, a `### commit:` equal to that tree's `HEAD`, and exactly one
`### result: fail`; a second case replays that log through
`GSP_GATES_LOG` and asserts the `commit:` line is unchanged and that one
`### result:` line remains.

## 5. Non-goals

- Profiles and targets (retrospective candidate C37). FR-003 hard-codes
  one repository name; generalising that is a separate unit.
- `format` and `api-bundle` gates (C10). This unit changes which gates
  can run, never which ones should.
- The storefront's or this repository's product CI.
- Reading the gate list out of a constitution (OD-GSP-GATES-001-001).
- Fixing `gsp crosscheck`'s body-claim fallback, which still greps for
  `pnpm ` (`bin/gsp:3570`). A PR body with a `## Gates` section takes
  precedence there, so the fallback degrades rather than breaks; it is
  named, not fixed.
- Fixing `constitution_text()` (`bin/gsp:1574`), which reads
  `$GSP_MAIN/specs/constitution.md` regardless of `$GSP_REPO`, so a
  review round on a goose-config PR is handed the storefront's house
  rules unless `GSP_MAIN` points here. Real, adjacent, and not about
  gates; it needs its own unit.
- Any change to the vitest failing-set arithmetic beyond FR-011's added
  line class.
- Teaching `gsp body`'s and `gsp ready`'s own gate summaries
  (`bin/gsp:4511-4518`, `:4571`) to read FR-021's `commit:`/`result:`
  lines or FR-012's gate-failure set. They keep counting the vitest set
  only, so on a `bash tests/run` that fails without a vitest marker they
  will print `0 failing` where FR-016's block prints `fail` — a named
  gap, not a fixed one. `gsp body`'s `[gate-label]` argument is
  ENS-GSP-PROV-001 FR-001's (§0.3), and changing both summaries means
  changing what a PR body asserts; that is its own unit.

## 6. Success metric

Both figures come from the problem statement and are measured, not
estimated:

1. **Every goose-config PR has a gsp review round whose gate log shows
   `bash tests/run`**, within 7 days of the implementing merge. Read as
   `grep -l 'bash tests/run' $GSP_CACHE/gates-*.log` against the open and
   recently merged PRs `gh pr list` reports.
2. **0 gate work dirs older than 1 h after any `gsp` exit.** Read as
   `find "${GSP_GATES_TMP:-$GSP_CACHE/gates-tmp}" -maxdepth 1 \
   -name 'g.*' -mmin +60`.

The second target cannot be met by FR-006's trap alone: a `SIGKILL`, a
power loss or a host sleep that outlives the process leaves the directory
behind, and FR-013's one-day rule is a day too slow for it. FR-014 is what
makes the figure reachable — the next `run_gates` sweeps what the last one
could not — and FR-013 is the backstop for a host where no gate runs
again. The first target also needs the baseline cached once per repo
(`gsp baseline` with `GSP_REPO=agabuza/goose-config`), which FR-012's
`gatefail-baseline.txt` is written by; until that exists, a gate failure
reads `fail` with its reason stated, which is the intended answer.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/gates`, sourced by
   `tests/run` the way `hardening` and `install` are, running offline
   with no pnpm, no network and no model call.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` parses as YAML, and
   `recipes/pr-review.yaml` carries a bumped `version:` (H-03).
4. No line added or modified exceeds 80 columns (H-01).
5. No file's execute mode changes; `tests/gates` is added 644, like every
   other suite `tests/run` sources (H-01).
6. A replay of the existing `tests/hardening` gate fixture produces the
   same failing set and the same incident rows it produces on `main`; the
   implementing PR body shows the command and the result.
7. The implementing PR body states, for the default list, that every
   `--- <label> ---` line is byte-identical to `main`'s, and that the
   only changed or added log text is `GATE FAILED:`'s label
   (OD-GSP-GATES-001-002), FR-002's `### gates:` line and FR-021's
   `### repo:`, `### commit:` and `### result:` lines.
8. The PR carries no secret, key or token; `.gitignore` is unchanged or
   only extended (H-04).
9. Neither this PR nor the implementing PR is self-merged (H-05, M-01).

**History:** see specs/changes/, newest v1.0.3
