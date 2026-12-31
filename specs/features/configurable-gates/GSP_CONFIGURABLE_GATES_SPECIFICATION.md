# GSP Configurable, Hardened Gates — One Gate List, On Disk, Bounded

**Specification ID:** ENS-GSP-GATES-001
**Status:** `Proposed` — ENS-GSP-GATES-001-ADOPT is accepted in
`decisions/`, so implementation may begin once this specification
merges. OD-GSP-GATES-001-001 to -004 are `accepted`, each at the
interim default §0.4 records; no default changed. OD-GSP-GATES-001-005
is now answered, in a `proposed` record that takes effect on merge of
this PR, which the owner may still withhold (§4.9): FR-024's one named
exception for the state-regeneration workflow ENS-GSP-CORPUS-001
FR-007 names. Until that merge, FR-007's implementing PR cannot build
that workflow with write permission anywhere. OD-GSP-GATES-001-006 is
now answered too, `proposed` on the same terms: FR-009 gains a
per-repository default-budget table; `agabuza/goose-config` rises from
900 s to 2400 s, every other repository keeps 900 s (§0.4, §4.3).
OD-GSP-GATES-001-007 is now answered too, `proposed` on the same
terms: FR-036's CI-pending wait budget defaults to 3360 s (56
minutes) for every repository (§4.11), revised in place from 1800 s
by OD-GSP-GATES-001-008. OD-GSP-GATES-001-008 is now answered too,
`proposed` on the same terms: the gate job's `timeout-minutes` rises
from 30 to 56, with OD-GSP-GATES-001-007's figure above following it,
from issue #403 (§4.9).
**Version:** 1.0.24
**Date:** 2026-12-31
**Owners:** the repository owner (adoption, and the four decisions, all
accepted 2026-10-19 under the delegation the records name); no other
approver. OD-GSP-GATES-001-005 (§4.9), -006 (§4.3), -007 (§4.11) and
-008 (§4.9) are the owner's own calls, each accepted only on this PR's
merge.
**Related specifications:** ENS-GSP-HARD-001 (FR-005/FR-006 wall clocks,
FR-018/FR-019 gate incidents), ENS-GSP-PROV-001 (FR-010 to FR-013
`gsp clean`, and §4.6 FR-024-FR-028, the gate suite's own
`gsp-index-test.*` sweep this unit's §4.4 now triggers, from that
document's own open amendment), ENS-GSP-CORPUS-001 (this corpus's
layout, FR-008's "no CI in this repository" premise, and FR-007's
post-merge state job, which FR-024's one named exception now
enables),
ENS-GSP-ASBUILT-001 (§0.5, the same premise), ENS-GSP-CONT-001 (whose
§7.6 case FR-029 guards, and whose FR-034 `checks_gate` §4.11 reuses
the shared reducer of, not the function itself), ENS-GSP-OBS-001
(`checks_of`, that reducer), ENS-GSP-SKEPTIC-001 (the companion change
§4.11's FR-039 names, not made here), and the constitution's H-01,
whose gate §4.9 puts on a machine.

## 0. Scope notes and open questions

### 0.1 What this unit changes, and what it must not

`run_gates` (`bin/gsp:6855`) is one function with three defects: its gate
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
   (`bin/gsp:6803`). OD-GSP-GATES-001-004 records it.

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

A fourth addition, §4.9 (FR-022 to FR-029), arrived in v1.0.4 from the
guardrail-metrics assessment of 2026-11-13, item P0.4. It changes
nothing in `run_gates`. Every other section of this document is about
the gate `gsp` runs against some other repository; §4.9 is about this
repository's own gate — the constitution's H-01 `bash tests/run` — being
run by something that cannot forget to run it. The workflow never calls
`run_gates`: it invokes `bash tests/run` directly, which is why §4.9 is
a section of its own and changes no requirement above it.

A fifth addition, §4.10 (FR-030 to FR-033), arrived in v1.0.5 from
T1-gate-once-per-head (owner ADOPT, 2026-12-16, on the
orchestrator-landscape review of that date). `gsp` now runs the gate
itself, once per
head, before either the reviewer or the fixer is called, and hands both
the one result FR-016 already built for the reviewer alone. What this
reuses is the log FR-015 and FR-016 already named
(`gates-review-pr<pr>.log`, tracking the one open head a PR number
already pins); this is a per-round fact about one head, resolved and
spent inside the one process driving that round, not the cross-round
finding-identity record ENS-GSP-CONT-001's case file keeps, and it
introduces no cache-path scheme of its own.

A sixth change, to FR-024, arrived in v1.0.8 from ENS-GSP-CORPUS-001
FR-007's post-merge state job (OD-GSP-CORPUS-001-004, 2026-12-23): that
job must commit two generated files to `main`, which FR-024's blanket
permissions ban forbids any `.github/workflows/` job from doing today.
FR-024 now carries exactly one named exception, bounded to that one
job, that one trigger and those two paths (OD-GSP-GATES-001-005); every
other workflow and every other job stays exactly as FR-024 and FR-025
had it before this change. This is not a new gate for some other
repository's tree, so it changes no requirement above §4.9.

A seventh change, to FR-030 and FR-009, arrived in v1.0.13 from #338,
and both were bounded further in v1.0.15 from #342's round-2 ask: a
stored gate log whose own run never finished is not a judgement of the
head it was computed for, and the 900 s FR-009 set undercuts this
repository's own `bash tests/run`, which two recent runs on GitHub
Actions already take 15m54s and 16m42s to pass. FR-030 now re-runs a
log holding a `GATE TIMEOUT:` line exactly once per head — the one
retry is spent regardless of which call at that head finds it, so a
retry a review round's call already spent also counts against a later
fix round's call at the same head — and, when that re-run also times
out, keeps and reuses the log, read as the gate failing to finish
rather than as a judgement of the head. FR-009 now resolves its
default budget from a per-repository table beside FR-003's own:
`agabuza/goose-config` defaults to 2400 s, an owner decision of its
own (OD-GSP-GATES-001-006); every other repository keeps the problem
statement's 900 s, ungrounded by the one repository's measurement.
Neither change touches `run_gates`'s arithmetic, FR-021's header
lines, or any other requirement in §4. How long `bash tests/run`
itself takes is issue #298's subject, not this one's.

An eighth change, to FR-022 and FR-024, arrived in v1.0.16 from issue
#296: the gate's own `actions/checkout@v4` step fetches one commit and
creates no `origin/main`, so a check that compares the tree under test
against the base ref has, on every run of this workflow, taken its
no-base-ref path rather than the path that runs the comparison, with
the regression that reached READY on that path recorded in §2. FR-022
now also requires the checkout to make that ref resolvable, and
requires such a check to fail, naming the ref, rather than skip when it
still cannot, on a `pull_request` run of this workflow specifically —
local runs keep today's skip. FR-024's "offline by construction" bound
is reconciled, not loosened: fetching the repository's own ref at
checkout time is the checkout, not a call the suite makes. Which ref a
*stacked* branch's own check should read against is
ENS-GSP-ASBUILT-001's question (issue #296's second point, about
`tests/asbuilt`'s FR-011 heading check), not answered here. Neither
change touches `run_gates`, §4.1 to §4.8, or §4.10.

A ninth change, FR-034 to FR-040 (§4.11), arrived in v1.0.19 from
issue #375: a reviewed head was gated twice, once by `gates_ensure`
running `run_gates` locally (FR-030) and again by the Actions workflow
§4.9 already runs on every push, at a cost measured in §2, with
reviewer and Skeptic timeouts recorded there in exactly those periods.
Two concrete failures trace to the local run alone: a Skeptic that
wanders into running the gate itself and times out with no verdict
(#364), and a leaked work directory from an unattended local run
(#369). The review call site's own `gates_ensure` now reads the
Actions result for the exact head first —
reusing `checks_of` (ENS-GSP-OBS-001) the same way `checks_gate`
(ENS-GSP-CONT-001 FR-034) already does, for a second, independent
decision, not a call to that function — waits out a pending run within
a stated budget (OD-GSP-GATES-001-007), and confirms a finished red
run with exactly one local run before the round treats the gate as
failed, per the owner's own condition, never weakened. The fix call
site's own local gate (FR-030, FR-031) is unchanged: this is a
review-side change only. A pull request whose base is not the
repository's default branch takes the same local-run path as a head
CI cannot answer for at all, since CI there tested the branch against
a base this corpus does not accept as standing in for `main`; no
fourth outcome, and no acceptance text of its own, is added for it.
`GSP_FORCE=1` — the one convention this corpus already uses, in
ENS-GSP-SKEPTIC-001 and ENS-GSP-INDEP-001, for spending an
already-judged result a second time — forces the local run for one
round. The Skeptic's own hand-off (FR-039) needs a companion change to
`recipes/skeptic.yaml` and the `skeptic)` dispatch arm, both
ENS-GSP-SKEPTIC-001's; it is named at FR-039, not made here.

A tenth change, FR-041 to FR-044 (§4.4), arrived in v1.0.21 from issue
#369's second half: the same leaked-work-directory incident the ninth
change's evidence names (§2) also fills `${TMPDIR:-/tmp}` with
`tests/run`'s own `gsp-index-test.*` directories, measured there at
92 percent or more of that filesystem's inodes six times in about
twelve hours (§2, issue #369); up to five lanes running gates at once
is issue #375's own measurement (§2), not issue #369's.
ENS-GSP-PROV-001's own open amendment already gives `gsp clean`
a stated sweep for exactly that pattern (§4.6, FR-024-FR-028), but
runs it only when an operator runs `gsp clean`; nothing calls it on an
unattended run. `run_gates` now makes that one call itself, before
FR-005's own `mktemp -d`, reusing FR-024-FR-028's own liveness rule,
age floor, low-free-space behaviour and reporting unchanged — this
document adds the call site, not a second sweep (FR-041). A sweep
failure is reported and never fails the gate it precedes (FR-042);
`GSP_GATES_SKIP_SWEEP=1` skips the call for one run (FR-043); and
`tests/gates` drives it against a fixture `TMPDIR` only, never the
suite's own real one (FR-044). `baseline`'s own work directory
(FR-008) is unchanged: this trigger is `run_gates`'s own entry alone.

An eleventh change, to FR-025 and FR-016, and new §4.9 rows FR-045 and
FR-046, arrived in v1.0.23 from issue #403: the 30-minute bound FR-025
set, and the 1800 s `GSP_CI_GATE_WAIT` default OD-GSP-GATES-001-007
derived from it, both assumed the suite's own ~16-minute figure, which
has since grown to a 27.7-minute median (§2). A run crossing 30
minutes was cancelled and read as a red gate on a suite that had not
actually failed. FR-025's bound now tracks that measured median, with
`GSP_CI_GATE_WAIT` restated to follow it rather than fixed on its own
(OD-GSP-GATES-001-008); FR-016's block assembly now carries the
`### ci_result:` line FR-037 already writes, so a round reading a
cancelled-by-timeout CI run can tell it apart from one that failed on
its own merits without a second detection mechanism (Skeptic ask
7e2870acdc27, point 1). Splitting the suite's 34 sub-suites over
parallel jobs is named and declined, not adopted, for the reason
FR-045 states (Skeptic ask 7e2870acdc27, point 2): requirement 1's
bound is settled as one job's own figure first, so a later amendment
that shards has a settled per-job shape to extend rather than an
ambiguous shared constant. Neither FR-025 nor FR-016 changes any
arithmetic in `run_gates` or `failing_set`; this is §4.9's and §4.5's
own figures and lines, not a new mechanism.

### 0.2 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `FR-nnn` in §4; a sentence in §0 to §3
describes or motivates, and binds nothing on its own.

### 0.3 Scope of authority, and this corpus's register

This document owns `run_gates`, the `gates` and `baseline` dispatch arms
that call it, `failing_set`, the gates-tmp class in `libexec/gsp-clean`,
the `gates` parameter of `recipes/pr-review.yaml` and, from v1.0.5, of
`recipes/pr-fix.yaml` too, and the one `gates=` argument each of the
`review` and `fix` arms passes to its own recipe (`bin/gsp:9036`,
`:9615`). It owns no model call, no provider ladder rung and no
review-round arithmetic —
and, specifically, not the gate summaries `gsp body` and `gsp ready`
build (`bin/gsp:11513-11520`, `:12244`), which ENS-GSP-PROV-001 FR-001
reaches and §5 names as a gap this unit leaves open.

From v1.0.21 it also owns the one call `run_gates` makes into
ENS-GSP-PROV-001's `--test-tmp` sweep (§4.4, FR-041) — the call site
and `GSP_GATES_SKIP_SWEEP` alone, not the sweep. The liveness rule,
age floor, low-free-space behaviour and reporting FR-024-FR-028
define stay ENS-GSP-PROV-001's; this document cites them and amends
none of them.

From v1.0.4 it also owns `.github/workflows/gate.yml` and the `tests/ci`
suite that holds that file to §4.9 — the only two paths §4.9 adds — and
`tests/continuity`'s `main:`-relative version comparison to the extent
FR-029 names, which is its guard condition and nothing else. From
v1.0.16 it owns, the same narrow way, the fail-vs-skip switch FR-022
adds to a check that compares against a base ref when that check runs
inside this workflow — `tests/asbuilt:948`'s guard and
`tests/continuity:2061`'s and `:3770`'s — and nothing else about any of
them: which ref each one reads, and which commit a stacked branch's own
check should read it against, stay ENS-GSP-ASBUILT-001's and
ENS-GSP-CONT-001's calls. It owns no branch-protection rule, no
required-check list and no other repository setting: those live in
GitHub, not in this tree (§0.4, §5).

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
already recorded — no default was changed by the acceptance. The six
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

**What only the owner can supply:** one thing, added by v1.0.4 —
marking FR-026's job name a required check on this repository. That is a
branch-protection setting, so it is the owner's alone (H-05, M-01).
Nothing in this tree waits on it: the workflow runs, reports and fails
on its own, and no requirement here is unmet while the check is only
advisory. It is named here rather than written as a decision record
because no document and no requirement depends on which way it goes.
Everything else this unit needs is settled. The `;` separator, the
one-day prune and the `bash tests/run` default are the problem
statement's own numbers; the per-gate budget for
`agabuza/goose-config` is now OD-GSP-GATES-001-006's 2400 s (§4.3),
not the problem statement's 900 s, which every other repository keeps;
§4.9's job budget — now OD-GSP-GATES-001-008's 56 minutes, revised
from the problem statement's 30 — its `ubuntu-latest` runner and its
tool list are read from the suite and from the local gate's own wall
clock (§2).
OD-GSP-HARD-001-001 is `accepted` (owner,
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
2. **`gsp review` never ran the gates, at `6f8c3ab`.** `run_gates`
   had, then, exactly two callers, the `gates` (`bin/gsp:12429`) and
   `baseline` (`bin/gsp:7002`) dispatch arms; the review round
   (`bin/gsp:9056`) called neither and was passed no gate result at
   all. So "every gsp review there runs five pnpm gates" was not what
   happened then: the five gates ran only when an operator ran `gsp
   gates` or `gsp baseline`, and the reviewer re-ran tests because
   `recipes/pr-review.yaml:126` told it to and nothing told it what
   already ran. That was the gap FR-015 and FR-016 close; §2 names
   the caller added since.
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

### 0.6 Two documents v1.0.4 contradicts, and one it does not

§4.9 makes the sentence "this repository has no CI" false, and two
documents in this corpus say it. Neither is amended here — this PR
amends one document — so both are named:

- **ENS-GSP-ASBUILT-001 §0.5**: "This repository has no Python test
  runner, no pytest and no CI." Its point survives untouched (a Python
  helper is unit-tested by driving its CLI from a bash suite); the last
  clause of that list goes stale, and it goes stale on the implementing
  merge, not on this one. Unreconciled.
- **ENS-GSP-CORPUS-001 FR-008**: `specs/index.json` is not committed,
  "with no CI in this repository to rebuild it". The ruling stands —
  OD-GSP-CORPUS-001-002 outranks the sentence that motivates it (P-01),
  and §5 keeps index-building out of the workflow, so the committed copy
  that would go stale is still never written. What v1.0.4 contradicts is
  the rationale clause, not the rule. Unreconciled.

The constitution is not contradicted. H-01 says the gate is
`bash tests/run`, and that `gsp gates` — which targets pnpm in the
separate `GSP_MAIN` checkout — does not apply to this repo. §4.9 runs
exactly that command, adds no gate, no house rule and no exemption, and
leaves `gsp gates` pointed where H-01 leaves it.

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
- `run_gates`'s only callers, at `6f8c3ab`, were the `gates` and
  `baseline` dispatch arms — `bin/gsp:12429`, `bin/gsp:7002`; v1.0.5's
  FR-030 added a third, `gates_ensure` (`bin/gsp:7100`), called before
  the review and fix rounds.
- The review round passes no gate result to the recipe —
  `bin/gsp:9056-9063`.
- `pr-review.yaml` declares no `gates` parameter and names `pnpm` once —
  `recipes/pr-review.yaml:124-182`, `:126`.
- `prbody` and `ready` already take a `gates` parameter —
  `bin/gsp:11523`, `bin/gsp:12244`.
- The work dir is a bare `mktemp -d`, with no template — `bin/gsp:2161`.
- Every other `mktemp` in the file names `${TMPDIR:-/tmp}/gsp-*` —
  `bin/gsp:420`, `:3203`, `:5975`, `:7426`, `:7954`, `:8169`, `:8334`,
  `:8648`, `:12314`.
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
- `failing_set` reads vitest marker lines only — `bin/gsp:6803-6811`.
- `timeout --kill-after=30s <budget>` is already the house pattern —
  `bin/gsp:3455`, `:3462`, `:2093`.
- `gsp clean` already sweeps by class flag, staleness and pid liveness —
  `libexec/gsp-clean:82`, `:124`, `:229`.
- A per-repo knob for this repository already exists — `bin/gsp:7698`.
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

Read on `main` at `5f8dce8` on 2026-11-13, for §4.9:

- The repository has no `.github/` directory, and no CI of any kind —
  `git ls-files '.github/*'` is empty.
- `bash tests/run` exits 1 on `main` at `5f8dce8`, before any change of
  this amendment's: `FAIL: §7.6 recipes/pr-review.yaml version is still
  main's 2.6.0`. The check (`tests/continuity:2636-2662`) compares the
  tracked recipe against `main:`'s copy and skips only when `main` is
  not a ref, so once the unit it gates has merged the two are equal and
  it fails on every host that has a `main` ref.
- `tests/gates:393-400` makes the same comparison and guards it with a
  `cmp` against `main:`'s file, so it passes on the same tree. The two
  checks differ by that one condition — and `tests/continuity:2640`
  says it skips "exactly as tests/gates skips its own comparison",
  which is the belief the defect lives in.
- The same commit in a `--single-branch` clone — the ref state
  `actions/checkout` leaves on a `pull_request` run — has no `main`
  ref: `git show main:recipes/pr-review.yaml` is fatal there, so both
  comparisons take their skip path, the suite runs fewer checks than it
  runs in a checkout that has the ref, and it prints the same
  `ok: <N> checks passed` shape either way.
- A fresh `--single-branch` clone of `5f8dce8` on the owner's host did
  not reach green either, and not at the same place twice: two runs
  stopped inside `tests/ladder`'s FR-009 case with status 128 and no
  `FAIL:` line, while a third, slowed by an xtrace fd, got past it and
  failed `tests/gates` FR-006's post-`TERM` cleanup wait instead (ten
  0.2 s polls over the `t-fr006b` root). Neither cause is isolated
  here. What the three runs establish is the weaker and sufficient
  fact: nothing today says whether this suite passes anywhere but a
  checkout the owner has been running it in.
- Three regressions were green on the branch that introduced them and
  red once merged, each fixed on the 2026-11-12 integration branch and
  on no PR before it: `75dcba2` (a SIGPIPE race in `tests/prguard`,
  surfaced once the merged review arm grew), `3e36f6c` (two suites
  asserting 29 and 30 recipes, each true on its own branch), `a01681b`
  (an `install-manifest.txt` whose order only another PR's case
  checked). A fourth, `11a0aea`, was a round-1 finding on the
  consolidation PR itself: a change row naming a decision id the index
  cannot resolve.
- `b81b606` (#145) is the host-dependent case: `tests/gates`'s FR-002
  gate failed on any machine with pnpm installed, so `main` was red for
  weeks there and green on the owner's host.
- The suite executes `bash`, `git`, `python3`, `flock`, `timeout`,
  `mktemp`, `stat`, `date`, `find`, `xargs`, `grep`, `sed` and `awk`,
  and imports `yaml` besides the standard library's `sqlite3` and
  `fcntl` — `libexec/gsp-recipe-lint:35`, `tests/hardening:1575`, and a
  `git grep` over `tests/` and `libexec/`.
- It executes no `jq` (`tests/verdicts:26` and `tests/continuity:22`
  each say why), no `curl`, no `node`, no `npm` and no `pnpm`;
  `setsid` appears only as a string two suites grep for
  (`tests/skill:671`, `tests/asbuilt:633`).
- `gh`, `goose` and `codex` are reached only through shims the suites
  put on `PATH`; the one socket opened is a loopback `http.server` —
  `tests/quota:127`.
- `tests/run` closes with `echo "ok: $pass checks passed"` —
  `tests/run:1413` — and stops at its first failure, printing
  `FAIL: <what>` — `tests/run:79`.
- `tests/run` unsets every `GSP_*` and pins `GSP_QUOTA=off` and
  `GSP_ASBUILT_AUTO=0` before sourcing any suite — `tests/run:15-28`.
- **Reported, not read here:** EGM (`google/elephant-goldfish-model`)
  runs its offline suite in CI and tests the CI itself — every job
  declares `timeout-minutes` (`tests/unit/test_ci_workflow.py`), its
  `CI` job fails when any job failed, was cancelled or was skipped, and
  a newer push cancels older runs of the same PR. The source is the
  guardrail-metrics assessment of 2026-11-13; that repository was not
  read while drafting this, so FR-025 and FR-026 state the rule this
  corpus adopts, not a quotation.

Read on `main` at `dd69a10d28bf` on 2026-12-17, for §4.10:

- `gates_block` has exactly one caller: the review arm's parameter
  assembly at `bin/gsp:9036`. The fix arm's `goose_run pr-fix` call
  (`bin/gsp:9615-9620`) passes no `gates` parameter, and
  `recipes/pr-fix.yaml` declares none.
- 11 `gates-review-pr<N>.log` files sit in `$GSP_CACHE`
  (`$HOME/.cache/gsp-goose-config` for this repo); none carries a
  `### commit:` or `### result:` line. `run_gates` has never produced
  one of FR-021's logs for a goose-config review round.
- The retro ledger under the same cache carries 73 `pr-review` rows on
  the pinned `claude-acp/claude-sonnet-5[1m]` rung, of which 10 read
  `timeout` (re-measured 2026-12-17; the brief's 9-of-69 is one day's
  runs older). One, at 2026-11-26T01:35:56+01:00, records 3000 s spent
  against the 1500 s `GSP_TIMEOUT_pr-review` budget — both rungs of the
  fallback ladder exhausted.
- The same ledger carries 61 `pr-fix` rows on the writer's own pinned
  `claude-acp/claude-opus-5[1m]` rung, of which 10 also read `timeout`,
  against a 2400 s budget — the same pressure, on the other role.

Read on `main` at `263d646` on 2026-12-26, for issue #296:

- `.github/workflows/gate.yml`'s checkout step is a bare
  `uses: actions/checkout@v4` with no `with:` block — no
  `fetch-depth`, no explicit fetch of any ref —
  `.github/workflows/gate.yml:44`.
- `tests/asbuilt`'s heading check guards itself with
  `git rev-parse --verify -q origin/main` and takes its skip branch
  when that fails — `tests/asbuilt:948-955`.
- `tests/continuity`'s §7.13 reviewer-schema comparison guards itself
  the same way, against bare `main` — `tests/continuity:2061`.
- `tests/continuity`'s §7.6 recipe-version comparison carries no
  `rev-parse` guard at all: `git show "main:recipes/$r.yaml"` under
  `2>/dev/null`, and an empty result (`[[ -n $mv ]] || continue`) takes
  the same skip path — `tests/continuity:3770-3772`.
- Issue #296: #277 was READY with `recipes/pr-review.yaml` changed and
  still at `main`'s `2.9.0`, caught only by a local run, "seen on
  2026-12-20" — `gh issue view 296`.
- A fetch naming only `origin/main` resolves exactly that and nothing
  named bare `main`: tested against a fresh clone of this repository,
  2026-12-26, `git fetch origin main` after a shallow checkout reports
  one new branch, `main -> origin/main`, and leaves
  `git rev-parse --verify -q main` failing; simulating `fetch-depth: 0`
  the same way does not create a local `main` branch either. Only an
  explicit `git fetch origin main:refs/heads/main` reports two new
  branches, `main -> origin/main` and `main -> main`, and leaves both
  `origin/main` and bare `main` resolvable.
- On a `push` to `main` — the other state this workflow's `on:` block
  requires — `actions/checkout@v4` leaves local `main` checked out as
  the current branch, and `git fetch origin main:refs/heads/main`
  then refuses: `fatal: refusing to fetch into branch
  'refs/heads/main' checked out at ...`, exit 128, reproduced on a
  fixture repository, 2026-12-26. `git fetch origin
  +refs/heads/main:refs/remotes/origin/main` does not write to that
  branch and exits 0 in both ref states; followed by
  `git rev-parse --verify -q refs/heads/main >/dev/null || git branch
  main origin/main`, which creates bare `main` only where the
  `pull_request` state left it absent, both `origin/main` and bare
  `main` resolve in each state, including in a `--depth 1` clone.

Read on `main` at `e7e661c` on 2026-12-26, for issue #375:

- Measured on one workstation, 2026-12-25/26, with up to five lanes:
  20 to 40 minutes per local gate run against 15 to 22 minutes for the
  same suite in Actions; machine load of 15 to 17 while several lanes
  ran their gates, with reviewer and Skeptic timeouts in exactly those
  periods — `gh issue view 375`.
- Issue #364: a Skeptic run on PR #347 made 16 terminal calls reading
  files and "verify the gate actually passes", then seven more with no
  text, and ended on its 1500 s wall clock with no envelope, recorded
  `skeptic-unavailable ... every rung spent or failed`; 11 `timeout`
  incident rows for the Skeptic between 2026-12-17 and 2026-12-26, not
  all traced to the gate, this one's log showing it — `gh issue view
  364`.
- Issue #369: leftover gate work directories measured at 27,000 to
  48,000 entries each, the tmpfs reaching 92% or more six times in
  about twelve hours, with every lane failing at once at 100% —
  `gh issue view 369`.
- ENS-GSP-PROV-001's own open amendment (§4.6, FR-024-FR-028) already
  gives `gsp clean` a stated sweep for `tests/run:77`'s own
  `gsp-index-test.*` directories, triggered only from inside `gsp
  clean`'s own invocation; its own non-goals name "a trigger at the
  start of every gate-running command" as follow-up for this document
  once its own PR lands (Skeptic ask 7f8f6d9cb14a, point 2) — the
  second half of issue #369 this version answers.
- Issue #367 (closed, fixed by v1.0.16 to v1.0.18): the Actions gate
  failed on every open pull request for a reason outside the code — a
  missing merge base the workflow's own fetch introduced — while "the
  local gate that `gsp review` runs is unaffected (a full clone), so
  reviews still pass; the two signals now disagree" — `gh issue view
  367`.
- `checks_gate` (ENS-GSP-CONT-001 FR-034) already makes
  `gh pr view <pr> --repo "$REPO" --json headRefOid,statusCheckRollup`
  and reduces the rollup through `libexec/gsp-observe`'s `checks_of`
  (ENS-GSP-OBS-001) into four outcomes — refuse, pending, clear,
  unknown — folding an empty or absent `statusCheckRollup` into
  **clear**, the same outcome a rollup of all-`SUCCESS` checks gets.
- `gh pr view`'s `baseRefName` field is already read by this corpus for
  an unrelated purpose: `spec_freeze_guard` (ENS-GSP-FREEZE-001 FR-008)
  makes its own `gh pr view --json headRefName,baseRefName` call, and
  the retro-PR check (ENS-GSP-INSTALL-001) reads
  `baseRefName,mergedAt,mergeCommit` from its own call — each a
  separate call scoped to its own document, not a shared helper.
- This document's own §6 item 3 already reads the gate workflow's
  result by head sha without going through `checks_gate`:
  `gh run list --workflow gate.yml --json conclusion,headSha,event`.
- FR-025 already bounds the gate job to `timeout-minutes: 30`; nothing
  this corpus keeps measures GitHub Actions' own queueing delay on this
  account separately from that run-phase bound.
- `GSP_FORCE=1` is already a per-document convention for spending an
  already-judged result a second time, not a single shared mechanism:
  ENS-GSP-SKEPTIC-001 FR-037 names it "the one way to spend a second
  call on an ask already judged"; ENS-GSP-INDEP-001 FR-016 names it,
  by exclusion, as a variable that MUST NOT restore an identical rung;
  ENS-GSP-COCKPIT-001 FR-034 strips it, among others, from the
  environment `wake` hands a launcher.

Read from `gh issue view 403` on 2026-12-30, for issue #403:

- The suite `bash tests/run` sources has grown to about 5,450 checks.
  Successful gate runs measure a 27.7-minute median from 27 Dec
  (n=49), against a 16.9-minute median before that date (n=99); the
  longest successful run measured 57.6 minutes including queueing.
  Not verified there: how much of 27.7 minutes is the suite and how
  much is runner start-up.
- A run that crosses the 30-minute bound FR-025 set is cancelled and
  read as a red gate; the round reading it then falls back to a local
  run of 30 to 45 minutes, the cost #386 already measured down once.
- `gates_ensure`'s own reduction (FR-034, FR-037) already folds a
  `CANCELLED` conclusion in with every other failing one and writes it
  into `### ci_result: fail (<conclusion>: <count>)`; FR-016's own
  block assembly (§4.5), read by the round and, through FR-039, by the
  Skeptic, does not carry that line today — only `commit:`, `result:`
  and the `GATE FAILED:`/`GATE TIMEOUT:` labels.

## 3. Scope

In scope: `run_gates` and `failing_set` in `bin/gsp`; the `gates`,
`baseline` and `clean` dispatch arms; the `review` arm's parameter
assembly (`bin/gsp:9036`), its `gates=` argument only; `libexec/gsp-clean`;
`recipes/pr-review.yaml`; `gsp --help`'s env block; one new `tests/gates`
suite sourced by `tests/run`. From v1.0.4, also: one new
`.github/workflows/gate.yml`, one new `tests/ci` suite sourced the same
way, and the guard condition on `tests/continuity`'s `main:`-relative
version comparison (FR-029), that line and nothing else in that file.
From v1.0.5, also: the `fix` arm's parameter assembly (`bin/gsp:9615`),
its `gates=` argument only, and `recipes/pr-fix.yaml`'s new `gates`
parameter and the one instruction sentence FR-032 adds — nothing else
in that recipe. From v1.0.16, also: the fail-vs-skip condition FR-022
adds to `tests/continuity`'s guards at `:2061` and `:3770` and to
`tests/asbuilt`'s guard at `:948`, each bounded to that one condition
and nothing else in either file. From v1.0.19, also: the review call
site's own extension to `gates_ensure` (FR-034 to FR-038, FR-040), the
gate log's two new optional header lines (`### source:`, `### ci_result:`,
FR-034, FR-037), and FR-016's own block assembly where it reads one
(the one added sentence at FR-016) — nothing else in `bin/gsp`, and no
change to `recipes/pr-review.yaml` beyond what v1.0.4 and v1.0.5
already scope. From v1.0.21, also: `run_gates`'s own call into
ENS-GSP-PROV-001's `--test-tmp` sweep entry point (FR-041 to FR-043)
and `gsp --help`'s one added `GSP_GATES_SKIP_SWEEP` line — nothing
else in `bin/gsp`, and no change to `libexec/gsp-clean` or to any of
ENS-GSP-PROV-001 FR-024-FR-028's own rules. From v1.0.23, also: the
`gate` job's own `timeout-minutes` value and its one new duration and
summary-warning step (FR-025, FR-046) in `.github/workflows/gate.yml`,
and FR-016's own block assembly where it reads one more line
(`### ci_result:`, the one added sentence at FR-016) — nothing else in
`bin/gsp`, and no change to `recipes/pr-review.yaml` beyond what
v1.0.4 already scopes.

Out of scope: `bin/gsp` outside those arms, every other recipe, the root
`README.md` (ENS-GSP-CORPUS-001 §0.3 holds it for a later unit), and the
storefront's own CI. This repository's own CI was out of scope until
v1.0.4; it is now §4.9's, bounded to the two files and the one condition
named above, and to nothing in GitHub's own settings (§0.4).
`recipes/skeptic.yaml` and the `skeptic)` dispatch arm are out of scope
from v1.0.19 too: FR-039 names the companion change ENS-GSP-SKEPTIC-001
needs; this PR and its implementing PR make none of it. `baseline`'s
own work directory (FR-008) and every rule FR-024-FR-028 themselves
state are out of scope from v1.0.21 too: the first is unchanged by
the new call site, the second stays ENS-GSP-PROV-001's alone. Splitting
`tests/run`'s 34 sub-suites across parallel jobs is out of scope from
v1.0.23 too (FR-045): the single `gate` job stays as it is, and so does
the single `gate-result` required-check name (FR-026).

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
knob at `bin/gsp:7698`, and MUST NOT be read from the target repository's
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
exists to avoid (`bin/gsp:6892`), and discovering it through a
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
| **FR-009** | Each gate runs under `timeout`; budget is a per-repo default. |
| **FR-010** | 124/137 writes `GATE TIMEOUT:`; other non-zero, `GATE FAILED:`. |
| **FR-011** | `failing_set` reads a `GATE TIMEOUT:` line as a failure. |
| **FR-012** | A new gate failure reads `fail`, not `baseline`. |

**FR-009.** Each entry MUST be invoked as
`timeout --kill-after=30s "${GSP_GATE_TIMEOUT:-<budget>}" bash -c
"<entry>"`, matching the pattern `goose_run` already uses
(`bin/gsp:3455`), where `<budget>` is resolved from a per-repository
default-budget table keyed on `$REPO`, living in `bin/gsp` beside the
gate-list table FR-003 defines. `agabuza/goose-config` defaults to
2400 s (OD-GSP-GATES-001-006); every other repository defaults to
900 s, the problem statement's own number, unchanged by this decision.
`GSP_GATE_TIMEOUT`, when set, MUST win over the table for any repo,
exactly as `GSP_GATES` wins over FR-003's table. A `GSP_GATE_TIMEOUT`
that is not a non-negative integer MUST `die` naming the variable; `0`
MUST be accepted and MUST mean no bound, for the one case — a gate
legitimately longer than any budget — where the operator has decided
to wait.
*Acceptance:* `tests/gates` asserts the non-integer value exits
non-zero naming `GSP_GATE_TIMEOUT`; that the resolved budget is 2400
under `GSP_REPO=agabuza/goose-config` with the variable unset; and
that it is 900 under `GSP_REPO=agabuza/ensans-storefront` with the
variable unset.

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
| **FR-041** | `run_gates` also triggers the `gsp-index-test.*` sweep. |
| **FR-042** | A sweep failure is reported; it never fails the gate run. |
| **FR-043** | `GSP_GATES_SKIP_SWEEP=1` skips the trigger for one run. |
| **FR-044** | Tests drive the trigger only against a fixture `TMPDIR`. |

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

**FR-041.** Immediately before FR-005's own `mktemp -d` — after
FR-014's own prune, in the same sequence — `run_gates` MUST call the
same sweep ENS-GSP-PROV-001 §4.6 (FR-024-FR-028) defines for
`gsp clean --test-tmp`: the same `libexec/gsp-clean sweep --test-tmp`
entry point, the same `.pid`-liveness rule, the same age floor, the
same low-free-space behaviour that drops it, and the same reporting.
This requirement adds the call site only; it defines no second sweep,
no new liveness rule and no new report format, and `run_gates` MUST
NOT duplicate any of FR-024-FR-028's own logic inline. `baseline`'s
own work directory (FR-008) is unchanged: this call site is
`run_gates`'s own entry alone, not every path under this root that
creates one. A no-op run of the sweep — nothing matched, or every
match still live or too new — MUST print nothing beyond what
FR-024-FR-028 already print for that case: a gate run with nothing to
sweep reports exactly as it does today, not a new line on every
dispatch.
*Acceptance:* `tests/gates` stubs the sweep entry point and asserts it
is called exactly once, before FR-005's `mktemp -d` runs, for a call
to `run_gates`; a fixture with nothing to sweep asserts the gate's own
log carries no line beyond what it carries today.

**FR-042.** A non-zero exit from FR-041's call MUST be reported — one
line, naming the failure — and MUST NOT abort `run_gates`, fail the
gate it precedes, or prevent FR-005's own `mktemp -d` from proceeding.
The trigger's own failure is read as the trigger failing, never as
the gate failing, exactly as FR-014's own prune failure already MUST
NOT abort the run.
*Acceptance:* `tests/gates` stubs FR-041's call to exit non-zero and
asserts `run_gates` still creates its work directory, still runs its
gate list, and the resulting log carries no `GATE FAILED:` line
attributable to the sweep, plus the one line naming the failure.

**FR-043.** `GSP_GATES_SKIP_SWEEP=1` MUST make `run_gates` skip
FR-041's call entirely for that one invocation, with no other effect.
`gsp clean`'s own unconditional sweep (ENS-GSP-PROV-001 FR-026) is a
different dispatch arm and is unchanged by this variable. Unset, or
set to any other value, MUST run the trigger exactly as FR-041 states.
*Acceptance:* `tests/gates` asserts `GSP_GATES_SKIP_SWEEP=1` against a
stubbed sweep entry point records zero calls for one `run_gates`
invocation, and that the same stub, unset, records exactly one call.

**FR-044.** `tests/gates` MUST drive FR-041 to FR-043 with `TMPDIR`
set to a case-local fixture directory for the duration of the call —
the same root ENS-GSP-PROV-001 FR-024's own glob reads — and MUST NOT
let any case in this suite's own run invoke the sweep against the
real temp directory `tests/run:77`'s own `gsp-index-test.*`
directories live under.
*Acceptance:* `tests/gates` asserts, for every FR-041 to FR-043 case,
that the sweep's own glob root resolves inside that case's fixture
directory, by stubbing the sweep to record the root it was given and
asserting it never equals the suite's own inherited `TMPDIR`/`/tmp`.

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
this PR. When it invokes the review recipe (`bin/gsp:9056`), `gsp` MUST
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
   (`current_head`, `bin/gsp:4038`): that the evidence matches the head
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

From v1.0.19: when the log part 2 reads carries `### source: ci`
(§4.11), part 2 MUST state that the result is the repository's CI run
for that commit, in place of the vitest delta — a delta FR-011 never
computes for a log no gate wrote, so a block built from an absent
`gates-<label>.txt` would otherwise read as a silent, unmeasured "0
new failures" rather than "not measured this way".

From v1.0.23 (issue #403): when the log carries a `### ci_result:`
line (FR-037), part 2 MUST include it verbatim, beside `result:` and
the `GATE FAILED:`/`GATE TIMEOUT:` labels. That line is the one way a
round, and through FR-039 the Skeptic, can tell a run GitHub cancelled
by its own `timeout-minutes` (`CANCELLED`) apart from one that failed
on the suite's own merits (`FAILURE`) — FR-037 already computes and
writes it to the log; this sentence only makes part 2 read a line it
already had and did not carry forward. No second detection is added:
FR-037's own `(<conclusion>: <count>)` form is the one value surfaced,
unchanged.
*Acceptance:* `tests/gates` drives the round's parameter assembly with a
stubbed `goose run` and asserts, in five cases, that the recorded
`gates` parameter (a) holds `bash tests/run` and the no-cached-run line
under `GSP_REPO=agabuza/goose-config` with no gate log present; (b) for a
fixture `gates-review-pr<pr>.log` carrying a `commit:`, `result: fail`,
one `GATE FAILED: bash tests/run` and no vitest marker line, names that
sha, `fail` and that label, and nowhere says `0 failing`; (c) for a
fixture whose `commit:` differs from a stubbed `current_head`, carries
the `STALE` line naming both shas; (d) for a fixture carrying
`### source: ci` and `### result: baseline`, names the commit and
states the result is from CI, and nowhere prints a vitest delta; (e)
for a fixture carrying `### result: fail` and
`### ci_result: fail (CANCELLED: 1)`, names that `ci_result:` line
verbatim in the recorded parameter.

### 4.6 The variables are documented where they are read

| ID | Requirement |
|---|---|
| **FR-017** | `gsp --help` documents every variable and flag this unit adds. |

**FR-017.** `gsp --help`'s env block (`bin/gsp:13030` onwards) MUST
document `GSP_GATES`, `GSP_GATES_TMP`, `GSP_GATE_TIMEOUT`,
`GSP_GATES_ENV`, `GSP_CLEAN_GATES_HOURS`, `GSP_CI_GATE_WAIT` and, from
v1.0.21, `GSP_GATES_SKIP_SWEEP` (FR-043) with their defaults, and the
`clean --gates-tmp` flag in the `clean` entry, in the form the block
already uses for `GSP_GATES_LOG` (`bin/gsp:13100`). The root
`README.md` is out of scope (§3); that it will therefore describe a
gate list it no longer governs is a named gap, for the later unit
ENS-GSP-CORPUS-001 §0.3 reserves.
*Acceptance:* `tests/gates` asserts `gsp --help` output names each of the
seven variables and `--gates-tmp`.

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
gate, the way `tests/hardening:1154-1277` drives FR-018/FR-019 today. The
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

### 4.9 The repository's own gate runs in CI

| ID | Requirement |
|---|---|
| **FR-022** | A workflow runs `bash tests/run` on every PR and on main. |
| **FR-023** | It installs what the suite needs, named entry by entry. |
| **FR-024** | No secret, no token; no write beyond one named exception. |
| **FR-025** | Every job declares `timeout-minutes`; a newer push wins. |
| **FR-026** | One job name reports the outcome of every job. |
| **FR-027** | The step summary carries the gate's own `ok: N` line. |
| **FR-028** | `tests/ci` asserts each of these, so the workflow cannot rot. |
| **FR-029** | The gate is green on the runner, and skips nothing silently. |
| **FR-045** | Sharding the suite over jobs is declined, reason stated. |
| **FR-046** | The step summary carries the run's duration and a 70% warning. |

**FR-022.** `.github/workflows/gate.yml` MUST run `bash tests/run` from
the repository root on `ubuntu-latest`. Its `on:` block MUST carry
`pull_request` with no `branches:` filter — so a PR onto `main`, onto a
shared feature branch such as `feat/guardrail-metrics`, and onto a
stacked `spec/*` branch are each gated, which is how this corpus's PRs
are actually opened (`specs/state/queue.md`) — and `push` restricted to
`main`. It MUST NOT carry a `paths:` or `paths-ignore:` filter: a
specification file is a gate input here, because `tests/corpus` reads
the corpus itself, so a doc-only PR can turn the gate red exactly as a
change to `bin/gsp` can. The gate's exit status MUST reach the step's:
the step MUST declare `shell: bash`, which GitHub runs with
`-eo pipefail`, and MUST carry no `|| true`, no `continue-on-error:`
and nothing else that reads the status and decides for itself — the job
fails on the first failing check, with the suite's own `FAIL: <what>`
on stderr (`tests/run:79`). The run MUST gate the merge result, the ref
`pull_request` checks out by default, because three of the four
regressions in §2 were green on the branch that introduced them and red
only on the merge.

The checkout MUST also make the ref each base-comparing check resolves
against reachable before the gate step runs — and that is not one
name: `tests/asbuilt:948` resolves `origin/main`, while
`tests/continuity:2061` and `:3770` resolve bare `main` (§2).
A `run:` step of its own, after the checkout and before the gate
step, MUST therefore run `git fetch origin
+refs/heads/main:refs/remotes/origin/main` and then `git rev-parse
--verify -q refs/heads/main >/dev/null || git branch main
origin/main`, naming both literally: that pair resolves `origin/main`
and bare `main` in both ref states this workflow runs in (§2). `git
fetch origin main:refs/heads/main` MUST NOT be used: on the `push` to
`main` this same `on:` block requires, `actions/checkout` leaves
`main` as the current branch (FR-029), and git refuses a fetch into
the checked-out branch — `refusing to fetch into branch
'refs/heads/main'`, exit 128 — failing the step on every push (§2). A
full-depth checkout (`actions/checkout@v4` with
`fetch-depth: 0`) or a bare `git fetch origin main` is NOT sufficient
on its own — each resolves `origin/main` only and leaves the two
bare-`main` guards exactly as blind as they are today (§2).
`actions/checkout@v4`'s own default, `fetch-depth: 1`, fetches one
commit and creates neither ref; on a `pull_request` run that default is
why `tests/asbuilt:948`'s and `tests/continuity:2061`'s and `:3770`'s
guards have taken their no-base-ref path on every run of this workflow
(§2, issue #296) — never the path that runs the comparison each exists
to make. FR-024 bounds this workflow's network use to the checkout and
FR-023's install and nothing else. A step that does nothing but fetch
the repository's own base refs, immediately after the checkout, is
part of that checkout, not a network call the suite under test makes,
so it widens nothing FR-024 forbids. Which ref a *stacked* branch's
own check should then compare against — `main`, or the branch it
stacks on — is
`tests/asbuilt`'s and ENS-GSP-ASBUILT-001's question, not this one's;
this requirement is met once both `origin/main` and bare `main`
resolve, whichever of the two a given check goes on to read.

Resolving to a name is not resolving to shared history. The default
`fetch-depth: 1` checkout and the single-commit fetches above leave
`origin/main` and bare `main` each pointing at a commit fetched in
isolation, sharing no ancestor with the checked-out head: on a
`pull_request` run `git merge-base origin/main HEAD` finds none, and a
check that diffs across that range — `tests/skeptic`'s `git diff
--name-only "$SKBASE...HEAD"` — dies `fatal: ...: no merge base`, exit
128, on every such run (issue #367); a `push` to `main` does not
hit this, because `HEAD` there already is `main`. The checkout step
MUST therefore also carry `fetch-depth: 0` — the same full-history
shape `state.yml`'s own checkout already carries because a shallow
checkout is a poor thing to push a commit from
(`.github/workflows/state.yml:51-53`) — rather than a second,
narrower mechanism tuned to this one need: a non-shallow checkout's
fetch of the event ref already carries that ref's full ancestry, so
the `origin/main` and bare-`main` fetches the paragraph above makes
land on objects already present and genuinely reachable from `HEAD`,
giving every base-comparing check in this suite a real merge base to
diff from, not only a resolvable name. `fetch-depth: 0` remains, on
its own, not sufficient to resolve bare `main` (the paragraph above);
the two requirements are independent and both apply.

The same `run:` step MUST then assert, on a `pull_request` run
specifically (`$GITHUB_EVENT_NAME` is `pull_request`), that a merge
base exists between `HEAD` and each ref it just resolved — `git
merge-base origin/main HEAD` and `git merge-base main HEAD` — and MUST
fail, naming both refs of whichever pair has none, rather than leave
that absence to surface later as whichever base-comparing check happens
to run first and its own `git` error. Outside a `pull_request` run of
this workflow this assertion MUST NOT run.

A check in this repository's own suite that compares the tree under
test against a base ref MUST NOT read an absent base ref as a pass when
it runs inside this workflow: on a `pull_request` run here
(`$GITHUB_ACTIONS` is `true` and `$GITHUB_EVENT_NAME` is
`pull_request`), a comparison that still finds no base ref — the
paragraph above having failed to make one reachable some other way, a
case a check MUST NOT assume away — MUST fail, naming the ref it could
not find, and MUST NOT print `ok` by skipping the comparison it exists
to make. Outside this workflow — an operator's own checkout, with or
without a `main` ref — today's skip stands exactly as it runs now: this
paragraph binds what runs *in this workflow*, not every invocation of
`bash tests/run` anywhere.
*Acceptance:* `tests/ci` parses the workflow and asserts `pull_request`
is present with no `branches:`, `paths:` or `paths-ignore:` key, that
`push` names `main` and nothing else, and that one step declares
`shell: bash` and a `run:` holding `bash tests/run`. A further case
asserts a step before the gate step declares a `run:`
naming `git fetch`, `+refs/heads/main:refs/remotes/origin/main` and
`git branch main origin/main` together, and fails
that case against a copy of the workflow carrying only `fetch-depth: 0`
or only a bare `git fetch origin main` — neither resolves bare `main`
(§2), so neither satisfies this case. A further case, in whichever
suite owns the check under test (`tests/asbuilt`, `tests/continuity`),
drives that check with `GITHUB_ACTIONS=true` and
`GITHUB_EVENT_NAME=pull_request` exported and no base ref reachable,
and asserts a non-zero exit naming
the missing ref — and that the same case with neither variable exported
still exits zero by skipping, unchanged.

A further case asserts the checkout step (`uses: actions/checkout@v4`)
declares `with: fetch-depth: 0`, and fails against a copy of the
workflow missing that key or pinning any other value. A further case
asserts the base-refs step's `run:` also names `git merge-base`
against both `origin/main` and `main`, guarded on
`GITHUB_EVENT_NAME == 'pull_request'`; this case is driven, on a
fixture repository shaped like two independently-fetched single
commits with no shared ancestor, with `GITHUB_EVENT_NAME=pull_request`
exported, and asserts a non-zero exit naming both refs — and that a
copy of the same step, driven with `GITHUB_EVENT_NAME` unset or set to
`push`, does not run the assertion at all. A further case drives the
whole workflow against a `pull_request`-shaped fixture — a shallow,
single-commit checkout of a head branch with no history shared with
its base — and asserts that the combination of `fetch-depth: 0` and
the base-refs step leaves a `git merge-base origin/main HEAD` that
exits 0, so the push case (§2, already green) and the pull-request
case are both covered.

**FR-023.** The job MUST install exactly the tools the suite executes
and no others, and the workflow MUST name, beside each entry, what
needs it. The list, read from the suite (§2): `bash`, `git`, `python3`
with `PyYAML`, `flock` (util-linux), `timeout`, `mktemp`, `stat`,
`date` (coreutils), `find`, `xargs` (findutils), and `grep`, `sed`,
`awk`. Of those only `PyYAML` is not certain on a GitHub
`ubuntu-latest` image, and a missing one surfaces minutes in as a
recipe that "does not parse". So the job MUST carry one preflight step,
before the gate, that checks every entry — each command on `PATH`,
`yaml` importable by the `python3` the gate will use — and fails naming
the entry it could not find; and MUST install a package only for an
entry that preflight found missing. It MUST NOT install Node, pnpm,
`goose`, any model CLI, any linter or any formatter: the suite executes
none of them (§2) and shims the three it drives. It MUST NOT remove
Node or pnpm from the image either — the gate has tolerated both since
#145 (`b81b606`), and uninstalling them would be a second thing to keep
true.
*Acceptance:* `tests/ci` asserts the preflight step names each of
`bash`, `git`, `python3`, `yaml`, `flock`, `timeout`, `find`, `xargs`,
`grep`, `sed` and `awk`; that the workflow installs no package outside
the set `tests/ci` states (`python3-yaml` today); and that no step in
the workflow names `pnpm`, `npm`, `node`, `goose` or `codex`.

**FR-024.** Every workflow under `.github/workflows/` MUST reference no
secret beyond its own default `GITHUB_TOKEN`: no `${{ secrets.* }}`
anywhere, no `env:` entry whose name ends `TOKEN` or `KEY` besides that
default, and no step that writes one. Every workflow's top-level
`permissions:` MUST be `contents: read`, and no job may widen it; no
step may call `gh`, post a comment, set a label, push a ref or open a
PR; no step may reach a model provider; and no workflow may trigger on
`pull_request_target`, which would run a fork's PR with this
repository's credentials. For the gate workflow (FR-022) specifically,
its network use is the checkout — which, from v1.0.16, includes
fetching the repository's own base refs, FR-022's own bound — and
FR-023's install and nothing else: the suite is offline by
construction (§7 item 1), its one socket is a loopback `http.server`
(`tests/quota:127`), and a credential in the gate's environment would
be sitting beside the shims the suite drives.

A single named exception (OD-GSP-GATES-001-005): the state-regeneration
workflow ENS-GSP-CORPUS-001 FR-007 names MAY declare
`contents: write`, and only on the one job that commits. That job's
`on:` MUST name nothing but `push` to `main` — no `pull_request`, no
`pull_request_target`, and no other branch, tag or path pattern, so it
never runs on a fork's code or a PR's. Its commit step MUST name,
literally, the two paths ENS-GSP-CORPUS-001 FR-007 names as
`specs/state/`'s generated files — never a glob, a shell variable or
`git add -A` — so the paths it can touch are fixed in the workflow file
itself, not computed at run time, and are spelled out in one place,
FR-007's, rather than twice. It MUST use that job's own default
`GITHUB_TOKEN` and no other secret. Every other workflow, every other
job in this one, and every other trigger on this job stay under the
ban this requirement states above; there is no second exception.
*Acceptance:* `tests/ci` asserts no file under `.github/workflows/`
matches `pull_request_target`; that every job's `permissions:` is
`contents: read` except exactly one job, in the state-regeneration
workflow, whose `permissions:` is `contents: write`; that no other job
anywhere declares its own `permissions:`; that no step anywhere names
`gh ` or an `env:` key ending `TOKEN` or `KEY` other than that job's
default `GITHUB_TOKEN`; and that no step outside that one job matches
`secrets\.`. Three further cases guard the exception itself against
widening, each against an injected fault applied to a copy of the
workflow in a temp directory: one fails if any job other than that one
declares `contents: write` or broader; one fails if that job's `on:`
names anything but `push` to `main`; and one fails if that job's commit
step names a path other than the two FR-007 names above — a glob, an
added third path, or a computed variable each trip it.

**FR-025.** Every job in every file under `.github/workflows/` MUST
declare `timeout-minutes` — the rule EGM enforces in
`tests/unit/test_ci_workflow.py`, as the assessment reports it (§2,
not read here). From v1.0.23 (issue #403, OD-GSP-GATES-001-008) the
gate job's value MUST be `56`, not the `30` this requirement set when
the suite measured about ten minutes on the owner's host: successful
runner runs now measure a 27.7-minute median (§2), and `56` is that
figure's own stated headroom, twice the median rounded up to the next
whole minute `timeout-minutes` accepts — not a fit to the 57.6-minute
longest run §2 also records, which includes queueing this bound does
not govern. Every other job in every other file keeps its own
declared value; this requirement widens nothing but the one job
OD-GSP-GATES-001-008 names. The file MUST carry a `concurrency:` block
grouping by workflow and `github.ref`, which MUST cancel a superseded
run of the same PR and MUST NOT cancel a `push` run on `main`: a PR's
older run is noise, while `main`'s history keeps one result per
commit.
*Acceptance:* `tests/ci` asserts every job other than `gate` in every
workflow file declares an integer `timeout-minutes` no greater than
`30`; that the `gate` job's own value is exactly `56`; that
`concurrency.group` names both the workflow and `github.ref`; and that
`cancel-in-progress` is not the bare literal `true` but an expression
naming `pull_request`. A further case fails against a copy of the
workflow whose `gate` job carries `30` or any value other than `56`.

**FR-026.** The workflow MUST carry one job whose id is stable and
whose result is the result of every other job in the file. It MUST
declare `if: always()`, MUST list every other job id in `needs:`, and
MUST fail unless every needed result is `success` — a job that failed,
was cancelled or was **skipped** MUST make it fail, which `success()`
alone does not do for a skipped job. This is the one name the owner can
later mark required (§0.4), and it is what stops a second job added to
this workflow from making a required check green by not running.
*Acceptance:* `tests/ci` asserts exactly one job declares
`if: always()`; that its `needs:` equals the set of every other job id
in the file; and that its step compares the needed `result` values
against `success` rather than calling `success()`. A copy of the
workflow with a second job absent from that `needs:` MUST make the case
fail.

**FR-027.** The gate step MUST append to `$GITHUB_STEP_SUMMARY`, on
every run, the sha it gated and the gate's own closing line,
`ok: <N> checks passed` (`tests/run:1413`), copied out of the gate's
captured output and never recomputed. The capture MUST NOT change the
job's result: under FR-022's `shell: bash` the step runs with
`-eo pipefail`, so a `tee` is safe, while a capture that swallows the
status — or a `head` that closes the pipe early — is the defect
`75dcba2` cost this repository once already. When the gate fails there
is no `ok:` line: the summary MUST then carry the suite's `FAIL:` line
instead and MUST NOT print a count, because the suite stops at its
first failure and has no total to report.
*Acceptance:* `tests/ci` asserts the gate step writes to
`GITHUB_STEP_SUMMARY`, that what it writes is matched out of the
captured output rather than written as a literal, and that the step
declares `shell: bash`; and it drives the workflow's summary snippet
over two captured fixtures — one ending `ok: 3 checks passed`, one
ending in a `FAIL:` line — asserting the green and the red shape
without running the gate.

**FR-028.** `tests/ci` MUST hold at least one case per requirement in
this section and MUST be sourced by `tests/run` the way the other
suites are. It MUST parse every file under `.github/workflows/` with
`python3` and `yaml`, the form `tests/hardening:1575` and
`tests/amendment:194` already use for recipes, and MUST assert on the
parsed structure wherever a key is what is being checked, so that a
reindentation cannot pass a check the structure no longer satisfies.
Constitution H-02 is met by the parsing being Python; the logic has no
caller outside the gate, so it stays a heredoc inside `tests/ci` rather
than a `libexec/` entry point, exactly as `tests/amendment:194` does.
Every case MUST run offline, with no network, no model call and no
`gh`, and MUST pass whether or not the host carries Node, pnpm or a
`main` ref. FR-024's and FR-025's cases MUST iterate the workflows
directory rather than name one file, so a workflow added later is
covered without a change here.
*Acceptance:* `tests/ci` passes under `bash tests/run` on the owner's
host and on a GitHub `ubuntu-latest` runner; and each of FR-022 to
FR-027 has a case that fails against an injected fault — a removed
`timeout-minutes`, a `secrets.` reference, a `|| true` on the gate
step, a job missing from the reporting job's `needs:` — applied to a
copy of the workflow in a temp directory, leaving the real file
untouched.

**FR-029.** `bash tests/run` MUST exit 0 on the runner for the
implementing PR, and MUST NOT reach green by skipping. Two checks
compare a tracked `version:` against `main:`'s copy.
`tests/gates:393-400` guards itself with a `cmp` against `main:`'s file
and so passes once the change it gates has merged;
`tests/continuity:2636-2662` has no such guard and fails on any
checkout holding a `main` ref at or after that merge — which is why
`bash tests/run` exits 1 on `main` at `5f8dce8` today (§2). Both skip
in silence where no `main` ref exists, which is the state
`actions/checkout` leaves on a `pull_request` run, so a runner can
print `ok: <N>` for a suite that ran fewer checks than the same commit
runs on a laptop; on a `push` to `main`, where the checkout does create
the ref, the unguarded one fails on every commit. Therefore the
implementing PR MUST give `tests/continuity`'s comparison the guard
`tests/gates`'s already has — a change to that one condition, which
moves no requirement of ENS-GSP-CONT-001 and bumps no recipe — and MUST
state in its body the `ok: <N>` figure its own head prints in each of
the two ref states, accounting for any difference check by check. That
guard is necessary and is not known to be sufficient: a fresh
`--single-branch` clone of `5f8dce8` fails in two further places across
three runs (§2), neither diagnosed. So the implementing PR MUST reach
green on the runner and MUST name, case by case, every change that took
— and MUST NOT reach it by widening a wait, a budget or a tolerance
without saying in its body what was slow and why widening it is the
right fix rather than a hidden flake.
*Acceptance:* at the implementing PR's head, `bash tests/run` exits 0
in a checkout whose `main` ref equals that head's recipe versions and
in a `--single-branch` clone of the same commit, which has no `main`
ref; the PR body carries both `ok: <N>` lines and the workflow run URL
for that head (§4.12).

**FR-045.** The 34 sub-suites `bash tests/run` sources MUST NOT be
split across parallel jobs by this amendment (issue #403 requirement
2). Sharding them would need each shard job, and the `gate-result`
job that already reports every other job's outcome (FR-026), to
declare its own `timeout-minutes`; FR-025's bound is settled here only
for the one `gate` job that exists today, against that job's own
measured median, and a per-shard formula defined without a per-shard
measurement would leave FR-025's own acceptance unable to say what
bound a multi-job file must enforce (Skeptic ask 7e2870acdc27, point
2). The required check branch protection may name stays the single
`gate-result` name (FR-026) either way. A later amendment that shards
`tests/run`'s sub-suites, once each shard's own run time is measured,
supersedes this requirement; nothing here forbids one.
*Acceptance:* `tests/ci` continues to assert exactly one job runs
`bash tests/run` in `gate.yml`, and that `gate-result`'s `needs:`
names every other job in the file (FR-026) — a copy of the workflow
splitting `tests/run`'s invocation across a second job fails the
first of those two cases, since this requirement names none as
sharded.

**FR-046.** The gate step MUST record its own wall-clock duration —
bash's `SECONDS`, which starts at `0` for that step's own shell, read
just before FR-027's own capture ends — and append a
`duration: <M>m<S>s` line to `$GITHUB_STEP_SUMMARY` beside FR-027's
`ok:`/`FAIL:` line, in the same captured-output form that line uses.
When that duration is at least 70 percent of the `gate` job's own
declared `timeout-minutes` (FR-025), the same step MUST also append a
`::warning::` line naming the measured duration and the limit, so a
run approaching its own cancellation is visible in the summary before
GitHub cancels it, not only after (issue #403 requirement 3). Below
that threshold no warning line is written.
*Acceptance:* `tests/ci` asserts the gate step computes an elapsed
value from `$SECONDS` and appends a `duration:` line to
`$GITHUB_STEP_SUMMARY`; and drives the summary snippet over two
captured fixtures, offline — one whose elapsed value is below 70
percent of `56` minutes and carries no warning line, one at or above
it and carries exactly one `::warning::` line naming both the measured
duration and `56` — without running the gate, the same fixture-driven
form FR-027's own case already takes.

### 4.10 The gate reuses a completed log, for both roles

| ID | Requirement |
|---|---|
| **FR-030** | `gsp` ensures a log per head, in a git tree; one retry. |
| **FR-031** | `recipes/pr-fix.yaml` gains the same `gates` parameter. |
| **FR-032** | Neither recipe's instructions re-run the full gate once cached. |
| **FR-033** | An environment failure stays `unknown`; the round still runs. |

**FR-030.** Before invoking the review recipe or the fix recipe for a
round, `gsp` MUST itself ensure a gate log exists for that PR's current
head: when `$CACHE/gates-review-pr<pr>.log` is absent, its
`### commit:` line (FR-021) does not equal the head about to be
reviewed or fixed, or the log holds a `GATE TIMEOUT:` line (FR-010),
`gsp` MUST run `run_gates` against that head and write that exact log
before the round's `goose_run` call, counted against no model's wall
clock — `GSP_GATE_TIMEOUT` (FR-009) bounds it instead. From v1.0.19,
for the **review** call site only, this paragraph's `run_gates` call
runs only after FR-034 to FR-038 have found no CI answer to accept for
that head; a log FR-034 or FR-037 produces that way carries
`### source: ci` or `### ci_result:` (§4.11) in place of this
paragraph's own run. For the **fix** call site this paragraph is
unchanged and runs exactly as before: FR-034 to FR-040 bind the review
call site alone. The tree that
call's gate loop executes in MUST be one in
which `git` commands against it succeed at that head — a
`git worktree` or a clone checked out at that commit — and MUST NOT be
a copy with no repository of its own: `tests/corpus` and
`tests/continuity` each call `git -C` on the tree under test, and a
copy that strips `.git` fails both regardless of whether the head it
copied would pass in a real checkout, which is the false
`GATE FAILED` this clause corrects. `run_gates` (`bin/gsp:6895`) MUST
gain a parameter so only the tree it builds for `gates_ensure`'s call
skips the `--exclude=./.git` tar flag; FR-005's general work directory,
used by every other caller, is unchanged.
When the log's `### commit:` already equals that head and it holds no
`GATE TIMEOUT:` line, `gsp` MUST run nothing: the cache is the log
itself, keyed by the repository the run is already scoped to (`$REPO`)
and the commit its own header names, and a second call against the
same head — review then fix, or either repeated — reuses it rather
than running again. This is what FR-016's `STALE` line today tells a
reviewer to do by hand; FR-030 makes `gsp` do it first, so neither call
is ever handed a log for a tree it did not see. A log whose
`### commit:` line already equals that head but which holds a
`GATE TIMEOUT:` line is not a judgement of that head — the gate did
not finish, so it is neither a pass nor a `GATE FAILED:` — and, when
that log carries no `### retried: 1` line, `gsp` MUST run the gate
again and overwrite that log exactly as it would for a head the log
never recorded, writing `### retried: 1` into the new log whether or
not the re-run itself ends in `GATE TIMEOUT:`. The one re-run a head
gets is spent this way regardless of which caller's call finds the
first `GATE TIMEOUT:` log there — a review round's call, a fix round's
call, or a later call of either at the same head — so a retry already
spent by one call also counts against a later call at that same head.
When a log already carries `### retried: 1` and still holds a
`GATE TIMEOUT:` line, `gsp` MUST run nothing: that head's one re-run
is already spent, and the log is reused exactly as it stands —
presented as the gate failing to finish, never as a judgement that the
head fails. A log that completed, pass or `GATE FAILED:`, is reused
exactly as before this change. The implementing PR's body MUST show
one round where this ran: the head the log was computed for, and that
the review call and the fix call were handed byte-identical `gates`
text for it.
*Acceptance:* `tests/gates` drives a round with no cached log and
asserts one appears, carrying that round's own head as `### commit:`,
before the stubbed `goose_run` runs; a second round against the same
head asserts no gate process runs again and the log's mtime is
unchanged; a third case runs FR-030's call against a clean checkout of
`main` whose own `bash tests/run`, run directly in that checkout,
exits 0, and asserts the produced log's `### result:` line is not
`fail`; a fourth case stubs a cached log whose `### commit:` already
equals the round's head but which ends in `GATE TIMEOUT: <label>` and
asserts a fresh gate process runs, overwrites it, and that the new log
carries `### retried: 1`; a fifth case stubs a cached log at the same
head ending in a completed result — `GATE FAILED:` or a clean pass —
and asserts no process runs, exactly as the second case already
established; a sixth case stubs a gate list that always times out,
drives two consecutive `gates_ensure` calls at the same head from two
separate stubbed callers, and asserts exactly one gate process ran
across both calls — the first call's overwritten log already carries
`### retried: 1` when the second call reads it, so the second call
runs nothing and reuses that log as it stands.

**FR-031.** `recipes/pr-fix.yaml` MUST gain an optional `gates`
parameter, identical in shape and default to the one FR-015 gave
`recipes/pr-review.yaml`. The `fix` dispatch arm MUST pass it the same
block FR-030 ensured is fresh for this head, read exactly as the
review arm already reads it. This does not change
`recipes/pr-fix.yaml`'s own gate run before it pushes (its method step
3): that run judges a head which does not exist yet when `gates` is
filled, and stays the fixer's own required verification.
*Acceptance:* `tests/gates` asserts `recipes/pr-fix.yaml` parses as
YAML, declares a `gates` parameter carrying FR-015's default string,
and that the fix arm's assembled parameters carry the identical `gates`
text the review arm received for the same cached log.

**FR-032.** Both recipes' instructions MUST state that the gate for the
head under work has already run and MUST NOT be re-run in full. Each
keeps the right FR-016's reviewer instructions already carry — one
targeted command to probe a specific suspicion, never the whole gate —
and `recipes/pr-fix.yaml` gains the same sentence for its own reading
of `gates`, without touching its step 3 verification gate, which is
not a re-run of this head's result and stays required.
*Acceptance:* `tests/gates` asserts `recipes/pr-fix.yaml`'s
instructions contain no sentence telling the fixer to establish the
gate itself from `gates`, and do contain the same "not in full" /
targeted-probe sentence FR-016 already put in `recipes/pr-review.yaml`.

**FR-033.** When FR-030's own run fails before writing a log at all —
`run_gates`'s FR-007 refusal, a `mktemp` failure, or anything short of
the gate loop's first line — `gsp` MUST NOT abort the round over it. It
MUST proceed to the round's `goose_run` call regardless, and the
`gates` block MUST read exactly as it does today with no log present
(FR-015's default string): the fallback to today's behaviour for an
environment the gate could not even start on. A gate that ran and
failed still reads `fail`; only a log with no `### result:` line reads
`unknown` (FR-016 part 2) — "could not run" and "ran red" MUST stay
distinguishable exactly as they are today.
*Acceptance:* `tests/gates` stubs `run_gates` to fail before writing
anything and asserts the round's `goose_run` still runs, with `gates`
reading FR-015's default string exactly as when no log exists today; a
second case stubs a log with no `### result:` line and asserts `gates`
still reads it `unknown`, unchanged by this unit.

### 4.11 The review round reads CI before the local gate

| ID | Requirement |
|---|---|
| **FR-034** | A pushed head's result is read from CI before any local run. |
| **FR-035** | The result binds to the exact head; a mismatch is no answer. |
| **FR-036** | A pending run waits within a budget; it is never a fail. |
| **FR-037** | A finished red run is confirmed locally before it fails. |
| **FR-038** | CI cannot answer, a stacked base included: the local gate runs. |
| **FR-039** | The Skeptic is handed the result the round established. |
| **FR-040** | `GSP_FORCE=1` forces the local gate for one round. |

This section amends FR-030's `gates_ensure`, for the **review** call
site only (`bin/gsp:9036`). FR-031's fix call site, and its own
pre-push gate (`recipes/pr-fix.yaml`'s method step 3), are unchanged
by every requirement below: the local run FR-030 already describes is
still what the fix round is handed and still what it runs on its own
account before it pushes (issue #375 requirement 6).

**FR-034.** Before `gates_ensure` falls back to running `run_gates`
locally for the review call site's head, `gsp` MUST make one
`gh pr view <pr> --repo "$REPO" --json
headRefOid,baseRefName,statusCheckRollup` call and reduce the returned
`statusCheckRollup` through the same shared `checks_of`
(ENS-GSP-OBS-001, `libexec/gsp-observe`) that `checks_gate`
(ENS-GSP-CONT-001 FR-034) already reuses for its own purpose — the one
place that counts a rollup by `conclusion`-or-`status`, read here for
a second, independent decision, not written a second time. This is
not a call to `checks_gate` itself: that function's own **clear**
outcome folds an empty or absent `statusCheckRollup` in with every
check having concluded and passed, which is the right answer for
gating a READY declaration and the wrong one here, where an empty
rollup means no CI ran for this head at all (FR-038) — a case this
reduction MUST answer differently than `checks_gate` does. Needing
that one different answer is why this is its own reduction over the
shared counts rather than a second call to `checks_gate`;
ENS-GSP-CONT-001 needs no companion change for this reuse. When every
rollup entry has concluded with none of the five conclusions
`checks_gate` already treats as failing (`FAILURE`, `CANCELLED`,
`TIMED_OUT`, `ACTION_REQUIRED`, `STARTUP_FAILURE`) and
`statusCheckRollup` is non-empty, `gates_ensure` MUST run no local
gate for that round and MUST write the head's gate log with
`### source: ci` beside FR-021's existing header lines and
`### result: baseline` — always true for a run with zero failing
checks, never a third verdict (FR-021).
*Acceptance:* `tests/gates` stubs the `gh pr view` call returning a
non-empty rollup of all `SUCCESS` conclusions and a matching
`headRefOid`, drives the review call site, and asserts exactly one
`gh pr view` call, zero `run_gates` invocations, and a log carrying
`### source: ci` and `### result: baseline`.

**FR-035.** The rollup FR-034 reads is trusted only when the call's
own returned `headRefOid` equals the head `gates_ensure` was given,
exactly as `checks_gate` already compares it (ENS-GSP-CONT-001
FR-034) — the one case this guards is a push landing between the
capture and the read, since `statusCheckRollup` is always GitHub's
rollup for the PR's *current* head, never an older one, so there is no
earlier commit's result to mistake for this one. A mismatch, like an
empty rollup, is FR-038's case: `gates_ensure` MUST NOT treat a result
for some other commit as a pass or a fail for this one.
*Acceptance:* `tests/gates` stubs a `headRefOid` differing from the
round's own head and asserts the local gate runs, with no pass or
`GATE FAILED:` recorded from the stubbed rollup.

**FR-036.** When FR-034's reduction finds at least one rollup entry
with no `conclusion` yet (an in-progress `status`, or a legacy
`PENDING`/`EXPECTED` `state`, folded exactly as `checks_gate` folds
them), `gates_ensure` MUST poll the same call again, no more often
than once every 30 seconds, until either every entry has concluded or
`GSP_CI_GATE_WAIT` seconds (default per OD-GSP-GATES-001-007) have
passed since the first call. A pending result, at any point in that
wait, MUST NOT be read as a failure and MUST NOT fall back to the
local gate while the budget remains. Exhausting the budget while still
pending is FR-038's case, not a failure of the head.
*Acceptance:* `tests/gates` stubs a rollup that stays `IN_PROGRESS` for
two polls and then resolves `SUCCESS`, with the poll interval
shortened for the case to keep it offline and fast, and asserts no
local gate ran and the round's result is the resolved one; a second
case stubs a rollup that never resolves and asserts the local gate
runs once `GSP_CI_GATE_WAIT` elapses, not before.

**FR-037.** When FR-034's reduction resolves at least one rollup entry
to a failing conclusion and none is still pending, `gates_ensure` MUST
run `run_gates` locally against that head exactly as FR-030 already
does when no CI answer exists, before the round may read the gate as
failed. This is the owner's own condition and is not weakened by any
budget, retry count or `GSP_GATE_TIMEOUT` value this document
otherwise allows: a finished red CI run is never, on its own, read as
the round's gate result — the failure may be transient or have a
cause outside the code, a hosting incident or a billing or quota
problem on the account, so the local run confirms it (issue #375
requirement 4; issue #367 is one instance where CI was red for a
reason outside the code while a local, full-clone run was right). The
local run's own result governs `### result:`, pass or fail, never
CI's; CI's conclusion and the failing count MUST also be written, as
`### ci_result: fail (<conclusion>: <count>)`, beside FR-021's
existing lines, so the log and the round both carry which of the two
results it relied on. A log written this way satisfies FR-016's
existing block assembly with no change to that requirement beyond the
one FR-016 already states for `### source: ci`: `### result:` is still
the one line it reads, and `### ci_result:` is additional.
*Acceptance:* `tests/gates` stubs a rollup resolving one `FAILURE`
conclusion and a `run_gates` stub that then exits 0, and asserts the
log's `### result:` reads the local pass, `### ci_result:` reads
`fail (FAILURE: 1)`, and both lines are present; a second case stubs
the local run failing too and asserts `### result: fail` with both
lines present, naming the same failing check once each.

**FR-038.** `gates_ensure` MUST run `run_gates` locally for the review
call site, exactly as FR-030 already does, whenever FR-034 to FR-037
do not resolve to a usable CI answer:

- the rollup FR-034 reads is empty or absent — no CI configured for
  `$REPO`, or none has run for this pull request at all;
- the budget FR-036 allows elapses while the rollup is still pending;
- the `gh pr view` call itself fails — a non-zero exit, a timeout, or
  unparseable JSON, exactly the cases `checks_gate` already folds into
  `unknown` (ENS-GSP-CONT-001 FR-034) — or returns a `headRefOid`
  FR-035 finds does not match; or
- the pull request's base is not the repository's default branch —
  `baseRefName`, from the same one `gh pr view` call FR-034 makes,
  compared against `main`, which is the default branch for every
  repository FR-003's table governs. CI tests the branch merged with
  *its own base*, and for a stacked pull request that base is not
  `main`; a green result there says nothing about whether the branch
  merges cleanly against `main`, which is what every other case above
  is answering (issue #375 requirement 8). This is the same local-run
  path every other no-answer case above takes, not a fourth outcome
  with acceptance text of its own.

None of these four cases is a failure of the head; each reads exactly
as "no CI answer" and proceeds to the local run FR-030 already
describes, with the local run's own result the one `### result:` line
records.
*Acceptance:* `tests/gates` asserts the local gate runs, with no `gh`
call result treated as a verdict, for: an empty `statusCheckRollup`; a
`gh pr view` stub exiting non-zero; a `headRefOid` mismatch (shared
with FR-035's case); and a pull request whose `baseRefName` is a
branch other than `main`, stubbed independently of its
`statusCheckRollup`'s own content — the base check runs before the
rollup is read for any verdict, so a stacked PR with an all-`SUCCESS`
rollup still takes this path.

**FR-039.** The Skeptic receives the `gates` text the round
established — CI's result or the local run's, whichever FR-034 to
FR-038 produced — the same block FR-016 assembles and FR-031 already
hands the fix round, and MUST NOT run `bash tests/run` or any other
gate command to answer a question about the suite: the review round at
the same head is the evidence for that, not a second one the Skeptic
derives (issue #364). This document owns no change to
`recipes/skeptic.yaml` or the `skeptic)` dispatch arm — both are
ENS-GSP-SKEPTIC-001's — so the companion change that document needs is
named here, not made here: a `gates` parameter on `recipes/skeptic.yaml`
identical in shape to FR-015's, and the `skeptic)` arm passing it the
same block its own call site's review or fix round already has for
that head, exactly as FR-031 extended `recipes/pr-fix.yaml`. Until
that companion change lands, nothing here changes what the Skeptic's
own recipe says today, and issue #364's failure mode is unresolved on
that side alone; what this requirement guarantees is that the
information the companion change would read is no longer missing by
the time a round reaches the Skeptic.
*Acceptance:* `tests/gates` asserts that once `gates_ensure` returns
for a round, `$CACHE/gates-review-pr<pr>.log` exists and carries a
readable `### result:` line — the one fact a companion change to
`recipes/skeptic.yaml` would read — and that no case in `tests/gates`
invokes `recipes/skeptic.yaml` or the `skeptic)` arm, since this
document makes no change to either.

**FR-040.** `GSP_FORCE=1` MUST make `gates_ensure` skip FR-034 to
FR-038 for the review call site and run `run_gates` locally for that
round, exactly as if CI could not answer, regardless of what the
rollup would have read. This reuses the one convention this corpus
already has for spending an already-judged result again rather than
adding a second, independent flag (§2): `GSP_FORCE=1` is "the one way
to spend a second call on an ask already judged" for
ENS-GSP-SKEPTIC-001's own ask mode (FR-037), and is named, by
exclusion, in ENS-GSP-INDEP-001 FR-016's list of variables that MUST
NOT restore an identical rung — two different lanes, the same one
variable, each deciding for itself what "spend it again" means in its
own scope. This document now adds its own meaning: spend the local
gate again for one round, in place of a CI answer this unit would
otherwise have accepted. It MUST NOT change FR-030's own behaviour for
the fix call site, which never reads CI and so has nothing for
`GSP_FORCE` to override here.
*Acceptance:* `tests/gates` asserts that `GSP_FORCE=1` against a
stubbed rollup of all `SUCCESS` conclusions still runs the local gate
once for the review call site, and that the same variable, unset,
against the same stub, runs it zero times; a second case asserts
`GSP_FORCE=1` has no effect on the fix call site's own unconditional
local run (FR-030, FR-031), which runs it exactly once either way.

### 4.12 Implementing-PR hand-off

Every obligation this document places on an implementing PR's body.
Items 6 and 7 bind the PR that implements §4.1 to §4.8; the FR-030 row
binds the PR that implements §4.10, layered on that same machinery;
the two §4.11 rows, and the §4.5 FR-016 row below, bind the PR that
implements §4.11, layered on that same `gates_ensure` machinery — the
`### ci_result:` line FR-016's row names is FR-037's own, so there is
nothing for that row's PR to show before §4.11 exists; every other row
binds the PR that implements §4.9, which is a later and separate PR.

| Requirement | PR-body evidence |
|---|---|
| §7 item 6 | The `tests/hardening` replay command and its result. |
| §7 item 7 | The byte-identical headers, and the four added log lines. |
| §7 item 8 | That `.gitignore` is unchanged or only extended. |
| §7 item 10 | The workflow run URL for the PR's own head. |
| §7 item 12 | That `install-manifest.txt` is unchanged. |
| §7 item 13 | That no branch-protection or repository setting moved. |
| §4.9 FR-022 | The sha the run gated, and that it was the merge ref. |
| §4.9 FR-022 | The base-ref fetch, and any fail-not-skip case it hit. |
| §4.9 FR-023 | The preflight output: every entry, found or installed. |
| §4.9 FR-025 | The `timeout-minutes` value (`56`) and the run's wall clock. |
| §4.9 FR-026 | The reporting job's name, for the owner to mark required. |
| §4.9 FR-027 | The `ok: N checks passed` line the summary printed. |
| §4.9 FR-029 | The two `ok: N` figures, runner and local, reconciled. |
| §4.9 FR-029 | The `tests/continuity` guard diff; that no FR moved. |
| §4.9 FR-046 | The `duration:` line, and the 70% warning case if it fired. |
| §4.10 FR-030 | The head it ran against; review/fix got identical `gates`. |
| §4.11 FR-034 | One round where the head's gate came from CI, not local. |
| §4.11 FR-037 | One round where a red CI run was confirmed locally. |
| §4.5 FR-016 | One round whose `gates` parameter named a `ci_result:` line. |
| §4.11 (all) | No case already in `tests/gates` was loosened or removed. |

## 5. Non-goals

- Profiles and targets (retrospective candidate C37). FR-003 hard-codes
  one repository name; generalising that is a separate unit.
- `format` and `api-bundle` gates (C10). This unit changes which gates
  can run, never which ones should.
- The storefront's CI, and any product CI here: §4.9 runs the gate this
  repository already has, and adds no build, no publish and no deploy.
- Branch protection, required checks, auto-merge, a merge queue, or any
  other repository setting (H-05, M-01, §0.4). The workflow reports;
  what the report gates is the owner's call.
- A check-count trend. FR-027 prints `ok: N checks passed` for each
  run; "N never drops" is the assessment's later metric, and nothing in
  this tree stores a previous N for it to be measured against.
- Mechanical 80-column, execute-mode and recipe-`version:` checks in
  CI. §7 items 3 to 5 bind the PR author, the suite does not check them
  today, and teaching it to is its own (P2) unit.
- Rebuilding or committing `specs/index.json`, `specs/state/*` or any
  other generated file from the workflow (OD-GSP-CORPUS-001-002, §0.4).
- Any live model call, `gh` call or network fetch in CI beyond the
  checkout and FR-023's install.
- A stacked PR's own `tests/continuity` §7.13 reviewer-schema check
  going red when its parent branch's schema has legitimately moved
  ahead of `main`'s: FR-022 only makes bare `main` resolvable, it does
  not change which ref a check reads, so that case stays red until the
  parent merges (ENS-GSP-ASBUILT-001, ENS-GSP-CONT-001 §0.3).
- A matrix over runners, bash versions or Python versions. One
  `ubuntu-latest` job is the gate; a second axis costs time with no
  stated question behind it.
- Caching anything between runs: the suite installs nothing and builds
  nothing, so a cache would only be a second thing to invalidate.
- Every suite's own `main:`-relative assumption beyond FR-029's one
  guard. `tests/continuity`'s §7.6 block is ENS-GSP-CONT-001's; FR-029
  fixes the condition that makes the gate unrunnable and moves no
  requirement of that unit.
- Reading the gate list out of a constitution (OD-GSP-GATES-001-001).
- Fixing `gsp crosscheck`'s body-claim fallback, which still greps for
  `pnpm ` (`bin/gsp:9764`). A PR body with a `## Gates` section takes
  precedence there, so the fallback degrades rather than breaks; it is
  named, not fixed.
- Fixing `constitution_text()` (`bin/gsp:4238`), which reads
  `$GSP_MAIN/specs/constitution.md` regardless of `$GSP_REPO`, so a
  review round on a goose-config PR is handed the storefront's house
  rules unless `GSP_MAIN` points here. Real, adjacent, and not about
  gates; it needs its own unit.
- Any change to the vitest failing-set arithmetic beyond FR-011's added
  line class.
- Teaching `gsp body`'s and `gsp ready`'s own gate summaries
  (`bin/gsp:11513-11520`, `:12244`) to read FR-021's `commit:`/`result:`
  lines or FR-012's gate-failure set. They keep counting the vitest set
  only, so on a `bash tests/run` that fails without a vitest marker they
  will print `0 failing` where FR-016's block prints `fail` — a named
  gap, not a fixed one. `gsp body`'s `[gate-label]` argument is
  ENS-GSP-PROV-001 FR-001's (§0.3), and changing both summaries means
  changing what a PR body asserts; that is its own unit.
- A Goose shell hook that answers a full-gate command issued inside a
  model's own session with the cached result, instead of letting it
  run again. The brief names it optional and cheap-only; this unit's
  acceptance needs none of FR-030 to FR-033 to depend on it, and an
  implementer MAY add one only where it costs nothing beyond them.
- Changing `recipes/pr-fix.yaml`'s own post-fix gate run (its method
  step 3). FR-031 hands the fixer the pre-fix result; that run verifies
  the fix itself, against a head that does not exist until it pushes.
- Reading CI for the fix or implementation round, or running only the
  suites a change touches. Issue #375 requirement 6 scopes this to the
  review side alone; the first is FR-030's and FR-031's unchanged
  local run, the second is a separate improvement the brief itself
  excludes.
- Amending `recipes/skeptic.yaml` or the `skeptic)` dispatch arm.
  FR-039 names the companion change ENS-GSP-SKEPTIC-001 needs; this
  unit makes none of it, the same way FR-022 named
  ENS-GSP-ASBUILT-001's and ENS-GSP-CONT-001's own questions without
  answering them (§0.1, eighth change).
- A queueing-delay margin added on top of FR-036's 3360 s wait budget.
  OD-GSP-GATES-001-007 names why: nothing in this corpus's evidence
  separates GitHub Actions queueing on this account from run-phase
  time, so none is assumed; a margin found necessary later is
  `GSP_CI_GATE_WAIT`'s override, not a second number baked into the
  default.
- A fourth outcome, with its own acceptance text, for a stacked pull
  request's CI result. FR-038 folds it into the existing local-run
  path instead (§4.11, issue #375 requirement 8).

## 6. Success metric

The first two figures come from the problem statement and are measured,
not estimated:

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

v1.0.4 adds a third, over §4.9:

3. **Every pull request opened after the implementing merge carries a
   completed gate run, and nothing merges onto a red one**, for the 14
   days after that merge. Read as `gh run list --workflow gate.yml
   --json conclusion,headSha,event` against the PRs
   `gh pr list --state all` reports for the same window. The `ok: N`
   each run prints (FR-027) is read from the run, not tracked across
   runs: the trend is a non-goal (§5).

v1.0.5 adds a fourth, over §4.10:

4. **The `pr-review` and `pr-fix` timeout share on `$GSP_CACHE`'s retro
   ledger drops from this amendment's measured 10/73 and 10/61** (§2),
   within 30 days of the implementing merge. Read as the same `awk`
   filter over `$GSP_CACHE/retro/ledger.tsv` §2 used, restricted to
   rows newer than the merge.

v1.0.19 adds a fifth, over §4.11:

5. **A majority of review rounds on a pushed, non-stacked head carry
   `### source: ci` in their gate log, and no Skeptic run in the same
   window starts `bash tests/run` or any other gate command**, for the
   30 days after the implementing merge. Read as
   `grep -l '### source: ci' $GSP_CACHE/gates-review-pr*.log` against
   the same window's logs, and the Skeptic's own raw logs for a
   gate-command line (issue #364's own evidence pattern), restricted
   to rows newer than the merge.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4.1 to §4.8, §4.10 and §4.11 has a case in a
   new `tests/gates` and every requirement in §4.9 has one in a new
   `tests/ci`, each sourced by `tests/run` the way `hardening` and
   `install` are, and each running offline with no pnpm, no network
   and no model call (FR-028).
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` parses as YAML, and
   `recipes/pr-review.yaml` and `recipes/pr-fix.yaml` each carry a
   bumped `version:` (H-03).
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
10. The workflow's run on the implementing PR's own head is green, and
    its URL and the `ok: N checks passed` line it printed are in the PR
    body beside the figure that commit prints locally (FR-029).
11. `tests/ci` is added 644, like every other suite (item 5), and
    `.github/workflows/gate.yml` is added 644: it is data, not a
    script, so H-01's mode clause gives it no exemption.
12. `install-manifest.txt` is unchanged — nothing §4.9 adds is
    installed anywhere (ENS-GSP-INSTALL-001 FR-001).
13. No branch-protection rule, required-check list or other repository
    setting is changed by the implementing PR, and its body says so
    (§0.4, §5, H-05, M-01).
14. The implementing PR's own gate run shows the base ref resolved
    (the fetch evidence FR-022 now requires), and, for any case that
    found a base ref still absent inside this workflow, that the case
    failed naming the ref rather than skipped (§4.12).
15. No case already passing in `tests/gates` or `tests/ci` is
    loosened, skipped or removed by the implementing PR; its body says
    so (§4.12).

**History:** see specs/changes/, newest v1.0.24
