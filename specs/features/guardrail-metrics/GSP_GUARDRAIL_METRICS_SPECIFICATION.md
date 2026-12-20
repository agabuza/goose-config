# GSP Guardrail Metrics — A Weekly Snapshot With Checked-In Thresholds

**Specification ID:** ENS-GSP-METRICS-001
**Status:** `Accepted` — ENS-GSP-METRICS-001-ADOPT is `accepted` (owner,
2026-11-18). §5.6's thresholds are not ratified by it:
OD-GSP-METRICS-001-013 and the other records §0.4 lists remain
`proposed` at the defaults this document is drafted to.
**Version:** 1.0.8
**Date:** 2026-12-19
**Owners:** the repository owner — adoption, the ratification of §5.6's
initial thresholds after two weekly snapshots, and the three open
questions in §0.4; no other approver.
**Map:** A weekly `gsp metrics` snapshot with checked-in thresholds, a
diff against last week and a baseline, a `check` that writes one
incident per breach, and per-PR/per-pair lead time through READY and to
merge. Read it before adding a metric, a threshold or a report over
`$GSP_CACHE`.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); ENS-GSP-TELE-001 (FR-002/FR-005 the registry join,
FR-010 role = a session's recipe title, FR-011 compactions, FR-012
cache-read share, FR-013 the effective token count this unit reports as
its token `basis`, FR-014 the no-computed-cost rule this unit inherits
whole, and FR-015/FR-017 the correlation key — PR, round and run id on
`fallback.log` and `run-<id>.ledger` — that §2.5 once recorded as
absent and family E (§5.4, FR-032) now reads); ENS-GSP-CALIB-001
(FR-005 the cap-history row, FR-008 the per-round turn count, FR-011
`--capped-rate`, FR-014 the `claude-acp` exclusion that bounds it);
ENS-GSP-CONT-001 (FR-001 the per-PR case file this unit reads, FR-015
the round-cap incident, FR-019 the refusal incident); ENS-GSP-INDEP-001
(FR-014 the provenance line §5.4 counts, FR-009 the `skip-independence`
row); ENS-GSP-VERD-001 (FR-010/FR-011 the verdict JSON and the
invalid-verdict halt whose incidents §5.4 counts); ENS-GSP-QUOTA-001
(FR-009/FR-012 the `defer-quota` and `skip-quota` rows); ENS-GSP-HARD-001
(FR-001/FR-002 the circuit state this unit reads and never writes);
ENS-GSP-ASBUILT-001 (FR-016..FR-019, the automatic trigger §5.7 copies
and deliberately narrows); ENS-GSP-INSTALL-001 (FR-001 the manifest's
mechanical mapping and its mode rule — this unit amends that rule, §0.3
and FR-021; FR-008 the `INSTALL.md` agreement, which needs no
amendment); ENS-GSP-PROV-001 (FR-012 `gsp clean`, which does not sweep
this unit's snapshots; FR-004..FR-007 the receipts ledger family E
reads for the spec-PR/implementation-PR chain and the merge timestamp);
ENS-GSP-SKILL-001 (FR-019, the drift guard a new command and a new
`GSP_*` name must survive); ENS-GSP-CORPUS-001 (FR-003 the
`**History:**` pointer, FR-004 and FR-006 registration, FR-007 the
generated `specs/state/` files); and the constitution's H-01, H-02,
H-03, H-05, H-06 and P-01.
**History:** see specs/changes/, newest v1.0.8

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `ENS-GSP-METRICS-001-FR-nnn` in §8 and
written there as a bare `FR-nnn`. A sentence in §0 to §7 describes,
motivates or measures; it binds nothing on its own. Where §5 and §8
disagree, §8 governs.

FR numbers are **append-only**: a requirement added by an amendment
takes the next free number and is placed in the subsection it belongs
to, so the numbers are not in document order. FR-030 and FR-031 sit in
§8.3 and §8.4 for that reason. A number is never reused and never
renumbered, because a decision record or a PR body may already cite it.

### 0.2 Scope of authority

This document owns three new paths and nothing else:

- `libexec/gsp-metrics` — the computation, in Python (H-02);
- `libexec/metrics-thresholds.yaml` — the checked-in thresholds;
- `tests/metrics` — the offline suite, with fixtures under `tests/`.

In `bin/gsp` it owns exactly: one new `metrics)` arm, one trigger block
beside the `asbuilt` trigger at `bin/gsp`, the `gsp --help` rows
for the command and for `GSP_METRICS_*`, and the two manifest lines its
new files need.

It owns no existing report. `gsp usage`, `gsp retro`, `gsp fallbacks`
and `gsp incidents` print byte-identically after this change; a reviewer
who finds one of their output lines moved has found a defect in the
implementing change, not a design choice. It defines no record of its
own beyond the snapshot and widens none that exists: no record on disk
today gains a field or a column because of this unit, and none gains a
row either, save the one exception named next.

**The one append, stated as an exception rather than left to be
found.** `check` appends one row per breach to
`$GSP_CACHE/incidents.log`, for both of the two things this unit calls
a breach: a breached threshold (FR-007) and a family at zero coverage
(FR-018). That is an existing file gaining rows, and it is the one
deliberate exception to the paragraph above — expressly exempted here
so that §0.2, FR-007 and FR-018 all say the same thing.
It is an exception that costs nothing, because every such row is
written through the existing `incident` helper (`bin/gsp:incident`), in the
existing format, with no new column and no new kind vocabulary beyond
the one kind `metrics` that FR-007 and FR-018 share, so `gsp incidents`
reads it without changing.

Everything else is read-only. This unit writes in exactly two places:
`$GSP_CACHE/metrics/`, which is its own and which nothing else writes,
and those appended rows.

H-06 holds. Nothing here is visible to the storefront workflow: this
unit measures how `gsp` ran, never what a round was asked to do. A
storefront round runs byte-identically after this change.

### 0.3 Relationship to the documents this touches

**ENS-GSP-TELE-001 is the token authority and stays so.** This unit
computes no token figure of its own definition: FR-013's effective count
is the basis, FR-014's "known cost" rule is inherited whole, and no
registry rate is ever multiplied against tokens here either (FR-009).
What this unit adds is the *window, the threshold and the comparison*
TELE-001 deliberately does not have (TELE-001 §5: "no thresholds beyond
FR-009's print-time withholding").

**ENS-GSP-CALIB-001's `--capped-rate` is called, not reimplemented.**
`libexec/gsp-calibration:_record_cap` already computes it and already
refuses to report a rate when cap-history coverage is incomplete. This
unit wires its `--json` output into the snapshot and carries its refusal
through as a `null_reason` (FR-014, FR-017), rather than growing a
second capped-rate arithmetic that could disagree with the first.

**ENS-GSP-ASBUILT-001 FR-016..FR-018 is the trigger's shape, narrowed.**
§5.7 copies the block's three properties verbatim — never blocks, never
changes the primary command's exit code or streams beyond one note line,
never shares the parent's `RUN_LEDGER` — and drops the one thing that
block needs and this one does not: the quota preflight. A snapshot makes
no model call, so there is no window for it to spend (FR-009).

**ENS-GSP-INSTALL-001 FR-001 is amended by one word-class.** Its
destination mapping is mechanical and already reaches `libexec/<name>`,
so `libexec/metrics-thresholds.yaml` needs no new family — but its mode
rule, implemented at `sync-goose-config:manifest_mode`, is `644` for `*.md` and
`*.json` and `755` for everything else, which would install a data file
executable. FR-021 adds `*.yaml` to the 644 class. This is the same
shape of amendment ENS-GSP-SPECQ-001 FR-009 already made to the same
clause, and it is named in this PR's body as touched rather than left
for a reviewer to find.

**ENS-GSP-CONT-001 owns the case file; this unit only reads it.** Every
review-efficiency metric in §5.4 family C reads
`$GSP_CACHE/case/pr<N>.json` and the round files beside it. Where that
file does not hold a fact — the reopen events of `libexec/gsp-case:
416-417` are replayed, not stored — the metric is `null` with that
reason (FR-017), and this unit does not make CONT-001 store it.

**Precedence.** P-01 governs: the constitution, then an accepted
decision record, then this document, then `specs/README.md`.

### 0.4 Adoption gate

**Decisions awaiting the owner's acceptance.** Each is a delegated call
taken at the default §5 is drafted to (ENS-WORKFLOW-001 FR-020).
Building waits on ADOPT alone; none of the six rows below it gates
anything, and a different answer moves the clause named, nothing else.

| Record | Owner | What a different answer moves |
|---|---|---|
| ENS-GSP-METRICS-001-ADOPT | owner | the whole unit |
| OD-GSP-METRICS-001-003 | owner | §5.6's initial values |
| OD-GSP-METRICS-001-004 | owner | the thresholds path; FR-021 |
| OD-GSP-METRICS-001-008 | owner | §5.2's `role` key |
| OD-GSP-METRICS-001-009 | owner | FR-027's retention number |
| OD-GSP-METRICS-001-010 | owner | whether the weekly run checks |
| OD-GSP-METRICS-001-014 | owner | family E's shape (§5.4, FR-032) |

**Open, and owner-only. None gates building.**

- **OD-GSP-METRICS-001-011 — does a breach ever stop a command?**
  §5.7 FR-025 is drafted so the weekly run never changes an exit code,
  and FR-007 so a breach is non-zero only when `gsp metrics check` is
  the command the operator typed. Whether a breach should one day halt
  `build` the way ENS-GSP-QUOTA-001 FR-010 halts a lane is a policy call
  about enforcement, not about measurement, and the owner holds it. The
  default kept is: it never halts.
- **OD-GSP-METRICS-001-012 — do the round findings files get a
  retention policy, and whose is it?** Family C and the independence mix
  are computed from `$GSP_CACHE/pr<N>-round<R>.md`, which no rule in
  this repository prunes and no rule protects. FR-027 bounds this unit's
  own snapshots because the problem statement asked for that; it
  deliberately does not reach across and bound — or guarantee — someone
  else's files. If those files are swept, every family C metric goes
  `null` with a stated reason rather than wrong (FR-017), which is the
  safe failure; the question of whether they *should* be swept belongs
  with the P0 retention item in the 2026-11-13 assessment §4.1.3, not
  here.
- **OD-GSP-METRICS-001-013 — what the real thresholds are.** The owner
  stated that §5.6's values are proposals to be ratified after two
  weekly snapshots. Until that ratification every threshold carries
  `ratified: false` and FR-022 makes `check` say so on every line it
  prints. This row closes when the owner edits the file in a reviewed
  PR; nothing waits on it, because an unratified threshold still
  breaches and still writes its incident.

## 1. Executive decision

`gsp metrics` is added: one command, three subcommands, one Python
helper, one checked-in thresholds file, one weekly background run.

It computes a bounded set of guardrail metrics over a stated window,
writes them to `$GSP_CACHE/metrics/<iso-week>.json`, prints a compact
table, compares a snapshot with its predecessor and with a stored
baseline, and — on `check` — exits non-zero and writes one incident per
breached threshold.

Four properties make it worth building rather than another report:

1. **A threshold that lives in a reviewed file.** Today nothing in this
   repository has one. Putting them in `libexec/metrics-thresholds.yaml`
   means loosening a guardrail costs a PR, which is the whole mechanism.
2. **A comparison.** Every existing report is a single window. A
   snapshot that can be diffed against last week and against a ratified
   baseline is what turns "the toolkit looks fine" into evidence.
3. **Honest holes.** Every metric names its source and its basis, and a
   metric with no data is `null` with a reason — never `0`, never
   quietly dropped. Coverage of the snapshot is itself a metric, so a
   family that silently stops being computable breaches on its own.
4. **No new cost.** It is local arithmetic over files already on disk
   and one read-only SQLite connection. There is no model call, no
   network call and no quota to spend (FR-009), which is why §5.7's
   trigger needs no preflight and why it is safe to run weekly forever.

What this is **not**: it is not a canary, not a CI gate, not a
mechanical constitution checker, and it does not add a field to any
existing record. Those are the later units §4 names.

## 2. Problem and evidence

### 2.1 What gsp records, and what it cannot answer

`gsp` records a great deal. Per model attempt it writes one
`$GSP_CACHE/fallback.log` row — `when, recipe, provider/model, class,
status, recipe-version` (`bin/gsp:3240-3243`) — and the same six facts
keyed to the invocation in `$GSP_CACHE/run-<run-id>.ledger`
(`bin/gsp:goose_run`, `bin/gsp`). Per failure it writes an
`incidents.log` row — `when, pid, kind, subject, result, detail`
(`bin/gsp:need_pr`). Per capped session it writes a
`cap-invocations.jsonl` row carrying `session_id`, `recipe`, `title`,
`effective_cap`, `source`, `provider`, `status`, `turns` and
`working_dir` (`libexec/gsp-calibration:_record_cap`). Per PR it maintains
`$GSP_CACHE/case/pr<N>.json` (`libexec/gsp-case`). The circuit
keeps `$GSP_CACHE/providers.json` (`bin/gsp:ladder_for`). Goose keeps
`usage_ledger` in `sessions.db`, which `gsp usage` already joins to the
registry (`libexec/gsp-usage:pct`).

What it cannot answer is every question that needs a *second* window:

- Is the first rung succeeding as often as it did last month?
- Is the capped rate drifting up, which would say a cap is too tight?
- Are reviews converging in as few rounds as they used to?
- Is token use per role creeping, and on which vendor?

Not one of those is a new measurement. Each is an existing measurement
with a previous value and a line drawn somewhere. This unit is that
line, and that previous value.

### 2.2 The computed signal nobody calls

`libexec/gsp-calibration` has computed the capped rate since
ENS-GSP-CALIB-001 FR-011. `capped_rate()` is at
`libexec/gsp-calibration:load_history`; its CLI arm `_capped_rate()` is at
`libexec/gsp-calibration:_record_cap`; the flag is registered at
`libexec/gsp-calibration:_capped_rate`. It takes `--cap-history`, `--start`,
`--end` and one or more `--title`, and it emits JSON on `--json`.

`bin/gsp` never calls it. The only occurrence of the word in `bin/gsp`
is a comment at `bin/gsp`, and the `calibration()` wrapper
(`bin/gsp`) is invoked three times, for `--record-cap`
(`bin/gsp`), `--last-session-turns` (`bin/gsp:quota_lane_gate`) and `--caps`
(`bin/gsp:do_retro`). A guardrail that is written, tested and never read is
indistinguishable from one that was never written.

### 2.3 The provenance stamp nobody counts

ENS-GSP-INDEP-001 FR-014's line is built at `bin/gsp` and
written into the findings file at `bin/gsp`:

```
Reviewer: <p>/<m> (<family>) · author families: <f> · independence: <s>
```

`<s>` is one of `verified`, `same-vendor fallback`, `unverified`
(`bin/gsp`). Nothing counts it. Two facts bound how it can be
counted, and both were checked:

1. The round record that holds its three inputs,
   `$GSP_CACHE/pr<N>-round<R>.served`, is deleted the moment the line is
   written (`bin/gsp:asbuilt_auto_trigger` and `bin/gsp`). It is not a source.
2. The line itself survives, in the findings file
   `$GSP_CACHE/pr<N>-round<R>.md` (`bin/gsp`), which is also what
   the offline path reads (`bin/gsp`). That file is the source, and
   it is local, which is what lets §5.4 count the mix without a `gh`
   call.

### 2.4 What the case file does and does not hold

`$GSP_CACHE/case/pr<N>.json` holds, per finding, `id`, `severity`,
`status`, `first_round`, `last_seen`, `new_scope`, `clause`, `where`
and `what` (`libexec/gsp-case`). Rounds-to-READY, findings-per-
round decay and a re-raise *proxy* follow from those fields and from the
round files, with no network.

A reopen does not. `gsp case build` replays every round from 1 upward
and flips a `fixed` or `refused` finding back to `open` in flight
(`libexec/gsp-case:match_round`, `493`), but what it writes is the final
status; the event is not persisted. Recomputing it needs the
dispositions, and those come from one `gh pr view --json comments` call
(`libexec/gsp-case`) — a network call this unit may not make.
Fix-failure rate is therefore `null` with that reason (FR-015, FR-017),
and the re-raise figure is named a proxy in the snapshot rather than
reported as the thing it approximates.

### 2.5 The correlation key is not here yet

The problem statement names a correlation key coming from "the parallel
ENS-GSP-TELE-001 amendment", and names its token basis as
`total_incl_cache`. Checked on 2026-11-13: `gh pr list --repo
agabuza/goose-config --state open` returns `[]`, and
`ENS-GSP-TELE-001` stands at v1.0.4 with no such FR. The amendment is
not in this repository.

So the key is specified exactly as the problem statement asked —
**used when present, never required** (FR-012) — and today it is
absent, which means every per-PR and per-round cost attribution is
`null` with the reason `no correlation key` and the snapshot's coverage
says so. One partial grouping does already exist and is used:
`$GSP_CACHE/run-<run-id>.ledger` is one file per `gsp` invocation
(`bin/gsp`), so rows inside one file belong to one command and their
order is the order the ladder tried them. That is what makes §5.4's
first-rung and fallback-depth metrics computable today (§3.3).

On the basis name: TELE-001 FR-013 calls it the *effective token count*
— `total_tokens` when it strictly exceeds `input_tokens +
output_tokens`, else that sum, because `claude-acp` under-reports by two
orders of magnitude without it (`libexec/gsp-usage`). This unit
stamps every token figure with the basis TELE-001 names (FR-014); if the
amendment lands renaming it `total_incl_cache`, the stamped string
follows TELE-001 and nothing else in §5 moves.

**Re-checked at `dd69a10` (2026-12-17): the amendment landed, narrower
than this paragraph's basis clause.** ENS-GSP-TELE-001 stands at v1.0.8.
Its FR-015/FR-017 append PR, round and run id to `fallback.log`
(`bin/gsp:goose_run`) and `run-<id>.ledger` (`bin/gsp:goose_run`), both keyed
by the same `corr_fields()` helper (`bin/gsp:corr_fields`) — this is the
correlation key family E (§5.4) reads. It does **not** reach
`usage_ledger`/`sessions.db`: no row there carries a PR or a round, so
`B8` and `C4` stay `null` for the reason already given, unchanged by
this paragraph.

### 2.6 Decisions recorded here

Fifteen records, in `specs/features/guardrail-metrics/decisions/`,
rendered into `specs/state/decisions.md` (ENS-GSP-CORPUS-001 FR-004,
FR-007).

| Record | Status | Decided by | Kind |
|---|---|---|---|
| ENS-GSP-METRICS-001-ADOPT | accepted | owner | adoption |
| OD-GSP-METRICS-001-001 | accepted | owner | stated |
| OD-GSP-METRICS-001-002 | accepted | owner | stated |
| OD-GSP-METRICS-001-003 | proposed | drafter | delegated |
| OD-GSP-METRICS-001-004 | proposed | drafter | delegated |
| OD-GSP-METRICS-001-005 | accepted | owner | stated |
| OD-GSP-METRICS-001-006 | accepted | owner | stated |
| OD-GSP-METRICS-001-007 | accepted | owner | stated |
| OD-GSP-METRICS-001-008 | proposed | drafter | delegated |
| OD-GSP-METRICS-001-009 | proposed | drafter | delegated |
| OD-GSP-METRICS-001-010 | proposed | drafter | delegated |
| OD-GSP-METRICS-001-011 | proposed | owner | open |
| OD-GSP-METRICS-001-012 | proposed | owner | open |
| OD-GSP-METRICS-001-013 | proposed | owner | open |
| OD-GSP-METRICS-001-014 | proposed | drafter | delegated |

The five `stated` records are the owner's own words in the problem
statement of 2026-11-13, recorded rather than demoted into §0.4. The
six `delegated` ones are calls taken on the owner's behalf under
ENS-WORKFLOW-001 FR-020 and listed in §0.4 for acceptance. The three
`open` ones are questions this document did not answer; they are the
§0.4 list, and each names the default kept while it stays open.

## 3. Current implementation assessment

Everything below was read in this repository at `5f8dce8`.

### 3.1 The name is free

`metrics` appears nowhere in `bin/gsp` (`grep -c metrics bin/gsp` is 0),
there is no `metrics)` arm, and `$GSP_CACHE/metrics/` is not written by
any path. The command, the cache subdirectory and the `GSP_METRICS_*`
prefix collide with nothing.

### 3.2 PyYAML is already a dependency of the gate

`libexec/gsp-recipe-lint` imports `yaml`, and seven suites under
`tests/` call `yaml.safe_load` (`tests/gates`, `tests/specq`,
`tests/skill`, `tests/hardening`, `tests/amendment`,
`tests/calibration`, `tests/verdicts`). A YAML thresholds file
adds no dependency the gate does not already have.

### 3.3 What is computable today, and what is not

| Signal | Source read | Computable |
|---|---|---|
| first-rung success | `run-*.ledger` row order | yes, windowed |
| fallback depth | `run-*.ledger` row order | yes, windowed |
| independence mix | `pr*-round*.md` line | yes |
| quota / park events | `fallback.log` col 4 | yes |
| parked duration | `providers.json` | no — no history |
| capped rate | `--capped-rate --json` | yes, minus acp |
| turns p50/p90 vs cap | `cap-invocations.jsonl` | yes |
| tokens per role/vendor | `usage_ledger` join | yes |
| cache-read share | `usage_ledger` | yes |
| compactions | `usage_ledger.is_compaction` | yes |
| rounds to READY | `pr*-round*.md` verdicts | yes |
| findings decay | case file `first_round` | yes |
| re-raise | case file `last_seen` | proxy only |
| fix-failure (reopen) | — | no — not stored |
| round-cap overrides | `incidents.log` | yes |
| round-cap hits | `case/pr*-escalation.md` | yes |
| verdict-invalid | `incidents.log` | yes |
| verdict-inconsistent | `incidents.log` | yes |
| independence refusals | `incidents.log` | yes |
| reviews per PR per day | `pr*-round*.md` mtimes | yes |
| loops stopped, no commit | command log HALTED line | yes, brittle |
| per-PR cost attribution | correlation key | no — absent |
| first-lane-to-READY | `fallback.log`/ledger PR col + round files | yes |
| READY-to-merge | round files + receipts ledger | yes, partial |
| spec-PR-to-impl-merge | receipts ledger + PR col | yes, partial |

Four rows are the reason FR-017 exists, and each carries its reason into
the snapshot rather than a zero:

- **Parked duration.** `libexec/gsp-circuit:parse_reset` overwrites one
  entry per `provider/model` key. There is no history, so hours-parked
  cannot be recovered. Park *events* can, from `fallback.log`.
- **Fix-failure.** §2.4.
- **Per-PR cost.** §2.5.
- **Capped rate for `claude-acp` roles.** `sessions_between()` calls
  `_drop_acp()` before grouping (`libexec/gsp-calibration:_drop_acp`,
  `198-213`) under CALIB-001 FR-014, so no `claude-acp` session is in
  the denominator. The writer is `claude-acp` in two-vendor mode, so
  this is not a corner: the capped rate for every writer role is `null`
  with that reason, and saying so is the point.

The last row of the table is brittle on purpose and labelled so. A loop
that stops for no commit prints `=== HALTED: ... made no commit ===`
through a locally-defined `halt()` (`bin/gsp`, `8984`, `9999`) into
the command's own log under `$GSP_CACHE`. It writes no incident. The
metric is a line match over those logs; §7 carries the risk.

### 3.4 The trigger this one copies

`asbuilt_auto_trigger()` is `bin/gsp:asbuilt_auto_trigger`, dispatched at
`bin/gsp` for `define`, `build` and `build-pr` only, skipped
entirely by `GSP_ASBUILT_AUTO=0` before the state file is read, and
turned off for the whole gate at `tests/run`. Its cadence default is
`GSP_ASBUILT_EVERY_DAYS:-14` (`bin/gsp:resolve_spec_by_id`) — fourteen days, not
seven; the problem statement's "once per 7 days" is this unit's weekly
cadence, not a description of that default, and §5.7 states its own.

### 3.5 The receipts ledger, read for the spec/implementation chain

`$CACHE/build-pr<spec-pr>.receipt` is a flat `key=value` file, created
at `build-pr` (`bin/gsp`) with `source_pr`, `source_url`,
`source_merge_sha`, `spec` and `spec_id`. `gsp receipts sync`
(`libexec/gsp-receipts:cmd_sync`) refreshes it from one batched `gh pr
list` elsewhere, adding `status`, `implementation_pr` and —
once the implementation PR shows `state: merged` — `implementation_merged_at`.
That refresh is a network call, but it is `gsp receipts`'s own, made
before this unit ever runs; by the time a snapshot reads the file, it
is a local read of a fact already on disk, exactly like every other
source in §3.3 (FR-009 is unchanged by family E, §5.4).

## 4. Scope and non-goals

**In scope.** One helper `libexec/gsp-metrics`; one thresholds file
`libexec/metrics-thresholds.yaml`; one suite `tests/metrics`; in
`bin/gsp` one `metrics)` arm, one trigger block and the help rows; two
`install-manifest.txt` lines; the one-clause amendment to
ENS-GSP-INSTALL-001 FR-001's mode rule (FR-021).

**Non-goals, each named because somebody will ask.**

- **Live canary replays.** Assessment §4.4. They cost real quota and
  need a fixture corpus this unit does not build.
- **CI.** Assessment §4.1.4. A separate unit; this one is a local
  command and must not assume a runner exists.
- **Mechanical H-01 / H-03 checks.** Assessment §4.3. Different inputs
  (a git diff), different failure mode, different unit.
- **Changing any existing report's output** (§0.2).
- **Adding a field, a column or a row to any existing record.** The
  correlation key is ENS-GSP-TELE-001's to add; this unit reads it when
  it appears (FR-012) and never writes it.
- **Cost.** No cost figure is computed from registry rates, here or
  anywhere (TELE-001 FR-014, inherited by FR-009). A snapshot reports
  tokens and the coverage of known costs, never a currency amount this
  repository manufactured.
- **Retention of anything this unit did not write** (§0.4,
  OD-GSP-METRICS-001-012).
- **A `gsp metrics` arm that posts, comments, opens or merges.** It
  touches GitHub not at all.
- **Dashboards.** The output is a JSON file and a compact table; no
  web view, no chart and no server are part of this unit.
- **Per-author figures.** Every metric in §5.4, family E included, is
  grouped by `role`, `vendor`, PR or document — never by the human or
  the model account that drove a lane.
- **The four-way time-share split (model calls, gate, parked, idle).**
  OD-GSP-METRICS-001-014 defers it (§5.4 family E).

## 5. The metric model

### 5.1 The snapshot

One JSON object per ISO week, at
`$GSP_CACHE/metrics/<iso-week>.json`, where `<iso-week>` is the
ISO-8601 week date of the window's end, `%G-W%V` — `2026-W46.json`.
Writing twice in one week overwrites that week's file, so a week has one
snapshot and a re-run is idempotent over the same window.

```
{
  "schema": 1,
  "generated_at": "<iso8601>",
  "window": {"days": 7, "start": "<iso8601>", "end": "<iso8601>"},
  "thresholds_sha": "<sha256 of the thresholds file, or null>",
  "coverage": {"computed": 22, "null": 6, "pct": 78.6,
               "by_family": {"A": 80.0, "B": 75.0,
                             "C": 87.5, "D": 75.0, "E": 66.7}},
  "metrics": { "<id>": <metric record>, ... }
}
```

The `coverage` numbers above are illustrative but they add up, and they
have to: `metrics` holds exactly the 28 records FR-013..FR-016, FR-032
fix (`A1`..`A5`, `B1`..`B8`, `C1`..`C8`, `D1`..`D4`, `E1`..`E3`), so
`computed` plus `null` is 28 in every snapshot and `pct` is the first
over that total.

Six top-level keys, exactly these and no others: `schema`,
`generated_at`, `window`, `thresholds_sha`, `coverage` and `metrics`
(FR-003). `thresholds_sha` records *which* thresholds file was on disk
when the snapshot was taken — the sha256 of its bytes — so a later
`check` or `diff` can say whether the rules moved underneath it. It is
`null`, and the snapshot is still valid, when the file is absent: a
snapshot needs no thresholds, only `check` does (FR-020). The name is
`thresholds_sha` and not `corpus_sha` because it is the sha of one
file, not of the specification corpus.

`--days N` moves the window's length and nothing else; the file is still
named for the week its window ends in.

### 5.2 Three keys, and what each source calls them

A metric is grouped by at most three keys. The repository calls each of
them something different in three places, which is why this is written
down rather than assumed.

**`role`.** Canonically the recipe stem — the recipe filename without
`.yaml`, e.g. `pr-review`, `spec-author`. Chosen because it is the key
`fallback.log` column 2 already carries (`bin/gsp:goose_run`), the key
`GSP_MAX_TURNS_<ROLE>` is derived from (`bin/gsp:quota_lane_gate`), and the
key `cap-invocations.jsonl` stores as `recipe`
(`libexec/gsp-calibration:_record_cap`). Two sources use a different key and
both are mapped, never guessed:

- `usage_ledger` has no recipe name; TELE-001 FR-010 defines a session's
  role as `recipe_json.title` (`libexec/gsp-usage:basis_of`), the
  human title `Spec Author`. It is mapped to the stem through the
  recipe tree, which is the one place both strings appear together.
- `--capped-rate` takes `--title`, the same titles
  (`libexec/gsp-calibration:append_history`). The snapshot passes the titles and
  relabels the result to stems.

A title that resolves to no recipe is kept under its own name and
counted in coverage, never dropped (the rule TELE-001 FR-010 already
takes for `(no recipe)`).

**`vendor`.** The provider name: the part of `fallback.log` column 3
before the `/`, and `sessions.provider_name` on the ledger side —
`claude-acp`, `chatgpt_codex`, `ollama`. Not the model, and not the
registry family: ENS-GSP-INDEP-001's `family` field answers a different
question and is not reused here.

**`window`.** `[end - days, end)`, end = the moment the snapshot runs.

### 5.3 What a metric record holds

Every entry in `metrics` is an object, never a bare number:

```
{"value": <number|object|null>,
 "shape": "<scalar | distribution | group:role | group:vendor |
            group:role/distribution | group:vendor/distribution>",
 "source": "<path or query this came from>",
 "basis": "<the unit, and for tokens the TELE-001 basis name>",
 "n": <the sample size behind the value>,
 "null_reason": "<why, when value is null; absent otherwise>"}
```

`source` is a path, a path glob or a named query — `fallback.log`,
`case/pr*.json`, `usage_ledger join sessions`. `basis` is the unit:
`share`, `count`, `tokens (effective, TELE-001 FR-013)`, `turns`,
`rounds`. A reader must never have to ask what a number counted.

`value` is `null` **only** with a `null_reason`, and a `null` is never
rendered as `0`, never omitted from the object and never silently
dropped from an average (FR-017).

**`shape` is what makes a metric addressable**, by a reader and by a
threshold alike (FR-030). It is one of six words:

- `scalar` — `value` is a number. Addressed by `id` alone.
- `distribution` — `value` is an object whose keys are the **fixed
  component names §5.4 gives that metric**, each a number. Addressed by
  `id` plus one component name.
- `group:role`, `group:vendor` — `value` is an object keyed by §5.2's
  `role` or `vendor`, each member a number. Addressed by `id` plus one
  group key.
- `group:role/distribution`, `group:vendor/distribution` — the same,
  each member itself an object over that metric's component names.
  Addressed by `id`, a group key, and a component name.

The component names are fixed per metric by §5.4 and are part of this
specification, not an implementer's choice: a snapshot that invents,
renames or omits one is a defect in the implementing change, because a
checked-in threshold addresses them by name.

A `null` metric still declares the `shape` it would have had, and is
`null` whole: `value` is `null`, never an object of `null`s. A group
member with no data is a member absent from the object, never a member
set to `0`; §5.5 counts whole records, so member-level absence is read
from the record's `n` and from `check`'s own output, not from
`coverage`.

### 5.4 The first metric set

Only what the data already supports. Each row names its source; the
rows that cannot be computed today are here with their reason, because
a missing metric that is listed is a known hole and a missing metric
that is absent is a blind spot.

**Family A — model switching.** Source: `$GSP_CACHE/run-*.ledger` for
anything that needs rung order, `fallback.log` otherwise,
`pr*-round*.md` for the mix.

| id | What | Source |
|---|---|---|
| `A1` | first-rung success rate, per role | `run-*.ledger` |
| `A2` | fallback depth distribution | `run-*.ledger` |
| `A3` | independence mix, three shares | `pr*-round*.md` |
| `A4` | quota / park events, per vendor | `fallback.log` |
| `A5` | parked duration, per vendor | `null` |

`A1` is the share of (run, role) groups whose first non-skipped row has
class `ok`. A row whose result word is `defer-quota`, `skip-quota` or
`skip-independence` is a rung that never ran (`bin/gsp:goose_run`, `3013`,
`2470`); it is excluded from `A1` and `A2` and counted in `A4`. Rows
already archived into `retro/ledger.tsv` lose their run grouping
(`libexec/gsp-retro-ledger:cmd_archive`) and are excluded; the excluded share
is `A1`'s and `A2`'s own coverage figure.

`A3` counts the three status words of ENS-GSP-INDEP-001 FR-014 in the
round files whose mtime falls in the window.

`A5` is `null`, reason: `providers.json keeps current state only
(`libexec/gsp-circuit:parse_reset`)`.

**Shapes and components.** `A1` is `group:role`, a share per role. `A2`
is `distribution` over `rung_1`, `rung_2`, `rung_3_plus` and
`rung_2_plus`, four shares of the (run, role) groups in the window;
`rung_2_plus` is the sum of the two components before it and is carried
as a component of its own so that a threshold can address "did not
finish on the first rung" without arithmetic in the thresholds file.
`A3` is `distribution` over `verified`, `same_vendor` and `unverified`
— the three ENS-GSP-INDEP-001 FR-014 status words, snake-cased, as
shares of the round files in the window, so the mix's two limited
shares are two distinct addresses and not one ambiguous id. `A4` is
`group:vendor`, a count per vendor. `A5` declares `group:vendor` and is
`null`.

**Family B — token and turn efficiency.** Source: `sessions.db`, opened
read-only; `cap-invocations.jsonl`; `--capped-rate`.

| id | What | Source |
|---|---|---|
| `B1` | capped rate, per role | `--capped-rate --json` |
| `B2` | turns p50/p90 against the cap | `cap-invocations.jsonl` |
| `B3` | tokens per role, with basis | `usage_ledger` |
| `B4` | tokens per vendor, with basis | `usage_ledger` |
| `B5` | cache-read share, where known | `usage_ledger` |
| `B6` | compactions per session, p90 | `is_compaction` |
| `B7` | cost coverage: share with a known cost | `usage_ledger` |
| `B8` | tokens per PR and per round | `null` |

`B1` shells `libexec/gsp-calibration --capped-rate --json` with the
window's epochs, `--cap-history $GSP_CACHE/cap-invocations.jsonl` and
one `--title` per role. A non-zero exit — which that arm returns when
cap-history coverage is incomplete
(`libexec/gsp-calibration:_record_cap`) — becomes `B1`'s `null_reason`
verbatim, not a swallowed error. Every `claude-acp` role is `null`,
reason `excluded by ENS-GSP-CALIB-001 FR-014`.

`B2` compares each row's `turns` against the `effective_cap` that row
itself recorded, never a current cache value — CALIB-001 FR-011's rule,
restated here only because `B2` is a different statistic over the same
rows.

`B3`/`B4` carry `basis` naming the TELE-001 effective count (§2.5).
`B7` is TELE-001 FR-008's figure, windowed; it is a *measurement of the
measurements*, and §5.5 treats it as such.

`B8` is `null`, reason: `no correlation key` (§2.5, FR-012). It becomes
computable, unchanged in definition, the day the key appears.

**Shapes and components.** `B1` is `group:role`, a share per role. `B2`
is `group:role/distribution` over `turns_p50`, `turns_p90` and
`cap_p50`, the last being the median of the `effective_cap` those same
rows recorded, so the pair is comparable without a second lookup. `B3`
is `group:role` and `B4` is `group:vendor`, both token counts on the
basis FR-013 names. `B5` is `scalar`, one share over the window. `B6`
is `group:role/distribution` over `p50` and `p90`, compactions per
session. `B7` is `scalar`. `B8` declares `scalar` and is `null`.

**Family C — review efficiency.** Source: `case/pr<N>.json`, the round
files, `incidents.log`, `case/pr<N>-escalation.md`.

| id | What | Source |
|---|---|---|
| `C1` | rounds to READY, distribution | round files |
| `C2` | findings decay, round n ÷ n−1 | case file |
| `C3` | re-raise proxy | case file |
| `C4` | fix-failure (reopen) rate | `null` |
| `C5` | round-cap hits | escalation files |
| `C6` | round-cap reasoned overrides | `incidents.log` |
| `C7` | verdict-invalid rate | `incidents.log` |
| `C8` | verdict-inconsistent rate | `incidents.log` |

`C1` is, per PR that reached READY in the window, the lowest `R` whose
`pr<N>-round<R>.md` carries a READY verdict. `C2` counts findings by
`first_round` in the case file. `C3` is the share of findings with
`last_seen > first_round` — a *proxy*, labelled so in `basis`, for the
reason §2.4 gives. `C4` is `null`, reason: `reopen events are replayed,
not stored (`libexec/gsp-case:match_round`); the exact figure needs a gh
call`. `C6` counts `incidents.log` rows with kind `round-cap` and result
`override` (`bin/gsp`); `C7` and `C8` count kinds `verdict-invalid`
and `verdict-inconsistent` (`bin/gsp`, `7988`), each over the count
of round files in the window.

**Shapes and components.** `C1` is `distribution` over `p50`, `p90` and
`max`, in rounds. `C2` is `distribution` over `r2_over_r1`,
`r3_plus_over_prev` and `max_ratio`, where the first two are the mean
ratio at that step across the window's PRs and `max_ratio` is the
largest single per-round ratio seen; `max_ratio` is the component a
threshold addresses, because one PR whose findings grew is the signal
and a mean would absorb it. `C3`, `C7` and `C8` are `scalar` shares;
`C5` and `C6` are `scalar` counts. `C4` declares `scalar` and is
`null`.

**Family D — abuse and misuse.** Source: `incidents.log`, the round
files, the command logs.

| id | What | Source |
|---|---|---|
| `D1` | round-cap overrides | `incidents.log` (= `C6`) |
| `D2` | independence refusals | `incidents.log` |
| `D3` | reviews per PR per day, max | round file mtimes |
| `D4` | loops stopped for no commit | command logs |

`D1` is `C6` under a second name: the problem statement lists round-cap
overrides under review efficiency *and* under abuse, so the snapshot
carries one computation and two ids, and `D1`'s record names `C6` as its
source. `D2` counts kind `independence`, result `refused`
(`bin/gsp`). `D4` matches the `=== HALTED:` line containing
`made no commit` in `$GSP_CACHE/{define,build,feature}-*.log`; §7
carries its brittleness and FR-017 carries its `null`.

**Shapes and components.** `D1`, `D2` and `D4` are `scalar` counts.
`D3` is a `scalar`: the largest number of round files any single PR
gained on any single day in the window.

**Family E — lead time.** Source: `fallback.log`/`run-*.ledger`
column 9 (the PR, ENS-GSP-TELE-001 FR-015/FR-017) for where a PR's own
lane activity starts; `pr*-round*.md` for the READY timestamp, the
same file C1 locates; `$CACHE/build-pr*.receipt` (§3.5) for the
spec-PR/implementation-PR chain and the merge timestamp.
OD-GSP-METRICS-001-014 ships exactly these three intervals and defers
the four-way time-share split the 2026-12-16 brief's bullet 3 named
(§4).

| id | What | Source |
|---|---|---|
| `E1` | first-lane-to-READY, per PR | ledger PR col + round files |
| `E2` | READY-to-merge (owner wait) | round files + receipts ledger |
| `E3` | spec-PR-to-impl-PR-merge | receipts ledger + ledger PR col |

`E1`'s population is every PR that reached READY in the window — the
same population C1 counts. Its start is the earliest ISO-8601 `when`
(column 1) of any `fallback.log` or `run-*.ledger` row carrying that
PR in column 9; its end is the mtime of the round file carrying the
READY verdict C1 already locates. A row's PR column is `-` for `impl`
and `specpr`'s own author call (TELE-001 FR-017's second bullet — the
run that creates the PR resolves no PR number yet), so `E1` measures
from the first *review* lane the PR carried, never from the
implementation lane that opened it; §7 carries this as a named
limitation, not a defect. A PR with no PR-tagged row at all — every
row for it was archived into `retro/ledger.tsv` (§5.4 family A) before
the snapshot ran — is excluded, and the excluded share is `E1`'s own
coverage figure, the same rule `A1`/`A2` already state.

`E2`'s population is every PR with a `build-pr*.receipt` whose
`implementation_merged_at` falls in the window (§3.5). Its start is
the same READY-verdict round-file mtime `E1` uses; its end is
`implementation_merged_at`, parsed as ISO-8601. A merged PR with no
receipt, or a receipt not yet refreshed by `gsp receipts sync`, has no
local merge timestamp and is excluded — `E2` is `null` with that
reason when no PR in the window qualifies, never computed over a
partial population silently.

`E3` chains a receipt's `source_pr` (the spec PR) and `implementation_pr`
(the implementation PR) and requires `implementation_merged_at` to fall
in the window. Its start is `E1`'s own technique applied to the *spec*
PR — the earliest ledger row carrying `source_pr` in column 9, which is
the first spec-review lane, not the `specpr` author call that opened it
(the same FR-017 exclusion `E1` names); its end is the same
`implementation_merged_at` `E2` reads. `E3` needs no new file and no
`gh` call of its own: both ends are read-only facts §3.3/§3.5 already
name, chained by the receipt FR-004..FR-007 of ENS-GSP-PROV-001
already write. A spec/implementation pair with no receipt, or with a
receipt missing either end, is excluded, and `E3` is `null` with that
reason when no pair in the window qualifies.

**Shapes and components.** `E1`, `E2` and `E3` are each `distribution`
over `p50`, `p90` and `max`, the same three names `C1` uses, on the
basis `hours (wall-clock)`. A metric whose population is empty for the
window declares that shape and is `null` whole (§5.3), reason naming
which population was empty.

### 5.5 Coverage is a metric

`coverage` reports how many metric records got a value and how many are
`null`, overall and per family. It is the answer to the one failure a
metrics system fails silently at: a source moves, every metric over it
goes `null`, and the snapshot still prints a table that looks fine.

A family at **zero** coverage is itself a breach (FR-018). That is the
rule that makes a silent blind spot loud, and it is the one threshold
that is not a tuning number and is therefore not subject to §5.6's
ratification.

### 5.6 Thresholds

`libexec/metrics-thresholds.yaml`, checked in, installed by the
manifest, and changeable only by a reviewed PR — which is the mechanism,
not a side effect of where the file sits.

```yaml
version: 1
thresholds:
  - id: A1             # the metric record
    scope: per-role    # how its shape is walked
    select: null       # no component: A1's members are numbers
    op: min            # breach when value < limit
    limit: 0.85
    ratified: false
    why: assessment 2026-11-13 §4.2 C, proposed
  - id: A3             # a distribution: two of its shares are limited
    scope: overall
    select: unverified # the component addressed, by its §5.4 name
    op: max
    limit: 0.00
    ratified: false
    why: assessment 2026-11-13 §4.2 C, proposed
```

**Every threshold addresses exactly one scalar** (FR-031), by the path
§5.3 defines, written in three fields:

- `id` — the metric record. A threshold naming an id the snapshot has
  no record for is a file error, not a silent no-op (FR-020).
- `scope` — `overall` when that metric's declared shape is `scalar` or
  `distribution`; `per-role` or `per-vendor` when it is the matching
  group shape. `scope` MUST agree with the shape the snapshot declares
  for the id; a `per-vendor` threshold on a `group:role` metric, or an
  `overall` threshold on a group, is a file error (FR-020).
- `select` — the component name, from the names §5.4 fixes for that
  metric. It is required exactly when the addressed value is a
  distribution (shape `distribution`, or a group of distributions), and
  MUST be `null` or absent otherwise. A `select` naming a component the
  metric does not declare, a missing `select` where one is required, or
  a `select` where none is allowed, is a file error (FR-020).

A fourth, optional field narrows a group: `only`, a list of group keys
the threshold applies to, allowed on group scopes alone. Absent means
every member. A key in `only` that the snapshot has no member for is
not a breach: `check` prints that key as not present on the
threshold's line, and goes on. No threshold in the first set can
require a member to *exist* — a membership expectation is a second kind
of rule this unit does not define, and §7 carries the gap it leaves.

**Group aggregation is `each`, and `each` is the only mode.** A
`per-role` or `per-vendor` threshold is evaluated once per group member
present in the snapshot (restricted by `only` when it is given): every
member is compared against the same `limit`, and every breaching member
writes its own incident naming itself (FR-007, FR-031). There is no
mean, no max-of-members and no fraction-of-members rule, because each of
them would let one bad role hide behind the rest. A group with no
members at all is not a breach of that threshold — FR-018's coverage
rule is what catches the empty group.

`op` is one of `min` (breach when the value is below `limit`), `max`
(breach when above), `min_delta_pct` and `max_delta_pct` (breach when
the change from the previous snapshot falls below or rises above
`limit`), and `max_delta_pct_baseline` (the same, against the stored
baseline). A delta op compares the *same addressed scalar* on both
sides — same `id`, same group key, same `select`. Where one side has no
such scalar, the pair is incomparable: `check` prints it as such and it
is not a breach, the rule FR-005 already states for `diff`.

**The initial values, every one a proposal** (OD-GSP-METRICS-001-003).
They are the assessment's suggestions, narrowed to metrics this unit
actually computes:

Each row is one entry in the file, written in the fields above; no row
addresses two scalars, and the two limited shares of `A3` are two rows
because they are two addresses. A `—` in the `select` column means no
component: the field is absent or `null`. Every `limit` is written here
as the file carries it, so `B5`'s is the number `-10` — an ASCII sign,
because a typographic minus would parse as a string and compare as one.

| Metric | scope | select | op | limit |
|---|---|---|---|---|
| `A1` first-rung success | per-role | — | min | 0.85 |
| `A2` fallback depth | overall | `rung_2_plus` | max | 0.05 |
| `A3` independence mix | overall | `same_vendor` | max | 0.20 |
| `A3` independence mix | overall | `unverified` | max | 0.00 |
| `B1` capped rate | per-role | — | max | 0.10 |
| `B3` tokens per role | per-role | — | max_delta_pct | 30 |
| `B5` cache-read share | overall | — | min_delta_pct | -10 |
| `B6` compactions | per-role | `p90` | max | 1 |
| `C1` rounds to READY | overall | `p50` | max | 2 |
| `C2` findings decay | overall | `max_ratio` | max | 1.0 |
| `C3` re-raise proxy | overall | — | max | 0.10 |
| `C6` overrides per week | overall | — | max | 1 |
| `C7` verdict-invalid rate | overall | — | max | 0.02 |
| `C8` verdict-inconsistent | overall | — | max | 0.00 |
| `D2` independence refusals | overall | — | max | 0 |
| `D3` reviews per PR per day | overall | — | max | 4 |
| `D4` loops stopped, no commit | overall | — | max | 1 |
| `E1` first-lane-to-READY | overall | `p90` | max | 24 |
| `E2` READY-to-merge | overall | `p90` | max | 4 |
| `E3` spec-PR-to-impl-merge | overall | `p90` | max | 168 |

`B6`'s row is the only one carrying `only`:
`[pr-review, spec-review, pr-review-amendment,
spec-review-amendment]` — a compaction on a writer role is expected
work, on a review role it means the reviewer ran out of context, and the
limit is meaningless applied to both. `B3`'s row is `per-role`, so a
30% week-on-week rise in one role breaches for that role rather than
being averaged away across the others.

**`E1`/`E2`/`E3` have no 2026-11-13 assessment behind their limit**,
unlike the seventeen rows above: lead time was not one of that
assessment's metrics. Their numbers are first proposals only —
`E2`'s 4-hour limit is roughly 2.7x the one wait the 2026-12-16 brief
names (1.5 hours); `E1`'s 24 and `E3`'s 168 are round, generous
starting bounds with no measurement behind them yet. OD-GSP-METRICS-001-003's
ratification condition (two weekly snapshots) covers these three rows
too.

**Coverage is not a row in this file.** "A family at zero coverage
breaches" is built into `check` (FR-018), carries no `id`, `scope` or
`select`, and is not subject to the ratification below — which is why
it is stated as a requirement and not as a line someone could edit.

Until the owner ratifies, every row carries `ratified: false` and
`check` says so on the line it prints (FR-022). An unratified threshold
still breaches and still writes its incident — a proposal that did
nothing for two weeks would produce no evidence to ratify from.

### 5.7 The weekly run

One trigger block in `bin/gsp`, beside the `asbuilt` one, with the three
properties of ENS-GSP-ASBUILT-001 FR-017 and none of its preflight
(§0.3).

- Due when the newest file in `$GSP_CACHE/metrics/` is older than
  `GSP_METRICS_EVERY_DAYS:-7`, or there is none.
- Dispatched from the same three primary commands `asbuilt` uses —
  `define`, `build`, `build-pr` — and never from `metrics` itself.
- `GSP_METRICS_AUTO=0` skips the whole block **before** any file is
  read, so an unreadable cache cannot make the off switch fail
  (FR-024). `tests/run` sets it, as it already sets `GSP_ASBUILT_AUTO=0`
  at `tests/run` (FR-026).
- Detached: its own session, stdin from `/dev/null`, both streams into
  its own log under `$GSP_CACHE/metrics/`, and the parent's `RUN_LEDGER`
  and run id dropped — so the parent's retrospective counts the parent's
  calls (FR-025).
- No quota preflight, because it makes no model call (FR-009). This is
  the one place §5.7 narrows the block it copies, and it is deliberate.
- It takes the snapshot and then runs the check
  (OD-GSP-METRICS-001-010): breaches reach `incidents.log`, which is
  where `gsp incidents` already looks, and the detached process's exit
  code dies with it. The primary command's exit code, stdout and stderr
  are untouched beyond one note line naming the log.

### 5.8 Retention

`$GSP_CACHE/metrics/` keeps the newest **26** snapshots — half a year of
weeks — plus, always, the snapshot the baseline points at, whatever its
age (FR-027, OD-GSP-METRICS-001-009). Pruning happens at the end of a
successful snapshot write, never at read time, so a `diff` can never
delete the file it is about to compare.

## 6. Alternatives considered

One row per option: the option, why it was rejected, and who rejected
it. Laid out as blocks rather than a table because H-01 bounds every
line at 80 columns and a three-column table of reasons cannot hold one.

**Extend `gsp usage` with thresholds.**
*Rejected by owner* — the problem statement puts "changing any existing
report's output" out of scope. `gsp usage` is one window by design, and
a trend needs stored snapshots it has nowhere to put.

**Put the thresholds at the repo root, as the problem statement's
`e.g.` suggested.**
*Rejected by drafter (proposed)* — OD-GSP-METRICS-001-004.
ENS-GSP-INSTALL-001 FR-001's destination mapping is mechanical and
reaches `bin/`, `libexec/`, `skills/` and `recipes/`; a repo-root data
file has no destination at all, so it would need a fifth destination
family. `libexec/models.json` is the standing precedent for a
checked-in data file the helpers read, and the `libexec/` route costs
one mode clause (FR-021) instead. The owner may reverse this and take
the fifth family.

**Make the thresholds JSON, so FR-021's amendment disappears.**
*Rejected by drafter (proposed)* — OD-GSP-METRICS-001-004. `*.json`
already installs 644. But a thresholds file exists to be read and
argued with in a PR, and JSON cannot carry the `why:` comment that
makes a limit reviewable.

**Reimplement the capped rate inside `libexec/gsp-metrics`.**
*Rejected by drafter (proposed)* — OD-GSP-METRICS-001-005. Two
implementations of one statistic disagree eventually, and CALIB-001
FR-011's refusal on incomplete coverage is the behaviour that makes the
number trustworthy. Shelling the existing arm keeps one.

**Read the independence mix from PR bodies through `gh`.**
*Rejected by owner* — the problem statement forbids network and calls
the weekly run "local and free". The same line is already on disk in
the findings file (§2.3), so the network read buys nothing and would
make the weekly run quota-dependent.

**Add the correlation key here, so per-PR cost attribution works now.**
*Rejected by owner* — the problem statement places the key in the
parallel ENS-GSP-TELE-001 amendment and says to specify it as "used
when present, never required". Adding it here would make a read-only
reporter a writer and split one schema across two documents.

**Report `0` where data is missing.**
*Rejected by owner* — the problem statement requires `null` with a
reason. A zero is indistinguishable from a measurement, which defeats
the only thing a snapshot is for.

**Give the weekly run a quota preflight, as `asbuilt` has.**
*Rejected by owner* — the problem statement says the preflight "is not
needed - it is local and free". A snapshot makes no model call, so
there is no window to protect and the preflight would itself be the
unit's only network call.

**Snapshot daily instead of weekly.**
*Rejected by owner* — the problem statement says weekly. A week is also
the smallest window in which the review-efficiency metrics have a usable
sample here, and a daily file would make retention a problem before it
made a trend visible.

## 7. Risks and failure modes

One row per risk: what breaks, who or what notices, and either the
mitigation or the decision that accepts it. "Nobody notices" appears
twice below and is meant literally.

**The round findings files are deleted or swept, and every family C
metric plus `A3` loses its source.**
*Noticed by:* the snapshot — those metrics go `null` with a stated
reason and family C's coverage falls; at zero it breaches on its own
(FR-018).
*Accepted, and made loud rather than prevented.* Whether those files
get a retention policy is OD-GSP-METRICS-001-012, open to the owner
(§0.4). This unit may not bound files it did not write.

**`D4`'s log-line match breaks because a `halt()` message is reworded.**
*Noticed by:* nobody, immediately. The count silently goes to zero,
which is indistinguishable from a good week.
*Partly mitigated.* `D4` reports `null` with a reason when the glob
finds no files, and `tests/metrics` pins the match against a fixture
log. A reworded message with logs still present is the residual risk,
and it is accepted: the durable fix is an incident at the halt site,
which §4 puts out of scope as a later unit's job.

**A threshold is loosened to silence a breach.**
*Noticed by:* the reviewer of the PR that loosens it.
*Accepted by design* — that review is the entire mechanism (FR-019).
The file is checked in precisely so this is a reviewed act and not a
local export.

**The weekly run throws, or hangs, on a malformed cache file.**
*Noticed by:* nobody — it is detached, its streams go to its own log
and its exit code dies with it.
*Accepted, and bounded.* FR-025 forbids it from touching the parent's
exit code or streams, so the worst case is a missing snapshot — which
is itself visible, because the next due check fires again and `diff`
names the gap.

**Two `gsp` invocations start the weekly run at once and race on the
same week's file.**
*Noticed by:* nobody.
*Mitigated.* FR-023 takes a non-blocking `flock` on
`$GSP_CACHE/metrics.lock` before detaching, exactly as `bin/gsp`
does; the loser does nothing and prints nothing.

**The thresholds file is missing on an installed `gsp` because the
manifest line was forgotten.**
*Noticed by:* `gsp metrics check`, which halts rather than passing
(FR-020), and `sync-goose-config --check` against the manifest.
*Mitigated.* A check that cannot read its rules MUST NOT exit 0: a
guardrail that passes because its rules are missing is worse than none.

**`--capped-rate` refuses because cap history is incomplete, so `B1` is
`null` every week.**
*Noticed by:* the snapshot's coverage, and the operator reading `B1`'s
`null_reason` verbatim.
*Accepted.* The refusal is CALIB-001 FR-011's deliberate behaviour and
carrying it through unchanged is right; a rate computed over a hole
would be worse than no rate.

**Thresholds stay unratified indefinitely and everyone learns to ignore
`ratified: false`.**
*Noticed by:* the owner, on every `check` line (FR-022).
*Accepted, and given a home* — OD-GSP-METRICS-001-013 in §0.4, so the
question is tracked rather than drifting.

**The `role` mapping from a recipe title to a stem fails for a renamed
recipe, and one role's tokens land under a name no other family uses.**
*Noticed by:* coverage, and the unmapped title appearing under its own
name in the printed table.
*Mitigated.* An unresolvable title is kept and counted, never dropped
(§5.2, FR-010). Dropping it would move tokens out of the total
silently, which is the failure this unit exists to prevent.

**A role or a vendor stops appearing entirely, and every `per-role`
threshold over it passes by having nothing to compare.**
*Noticed by:* the `check` line, which prints the key as not present —
and by nobody, if nobody reads it. A group with no members is not a
breach (§5.6), and `coverage` counts records, not members, so a role
that vanished looks exactly like a role that had a quiet week.
*Accepted, and bounded to this unit's first set.* The rule that would
catch it is a membership expectation — "these roles MUST appear" —
which is a second kind of threshold, needs its own ratified list, and
would fire on every legitimately quiet week until that list is right.
`diff` is the partial mitigation: a key present last week and absent
this week is printed as incomparable, naming the side it is missing
from (FR-005).

**The correlation key lands with a different shape than `B8` assumes.**
*Noticed by:* the implementing PR of that amendment, which would find
`B8` still `null`.
*Accepted.* FR-012 makes the key optional and read-when-present, so a
shape change costs one reader, and `B8` stays `null` with its reason
until then rather than wrong.

**`E1`/`E3` measure from the first *review* lane, not from the
implementation lane that opened the PR.** `impl` and `specpr`'s author
call resolve no PR number (TELE-001 FR-017), so the lane that pushed
the first commit is invisible to the PR-column technique §5.4 uses.
*Noticed by:* nobody automatically — the number is simply smaller than
"first lane" literally means.
*Accepted, and named rather than hidden.* §5.4 states the exclusion in
the same paragraph that defines `E1`/`E3`, so a reader of the metric's
own `source` field is never told something it does not measure.

**`E2` is `null` whenever no PR in the window has a synced receipt.**
A merged PR that never ran `gsp receipts sync` after merging, or whose
implementation carries no `Spec-PR:` marker at all, has no local merge
timestamp.
*Noticed by:* the snapshot's coverage, which falls for family E exactly
as it does for any other source that moved away.
*Accepted, and bounded.* This unit does not call `gh` to backfill a
merge time (FR-009 is unchanged); the fix, if the gap proves real, is
running `gsp receipts sync` more often — a cockpit or operator habit,
not this unit's to enforce.


## 8. Functional requirements

### 8.1 The helper and the command surface

| | |
|---|---|
| **FR-001** | All computation is Python in `libexec/gsp-metrics`. |
| **FR-002** | `gsp metrics [--days N]` writes the week's snapshot. |
| **FR-003** | The snapshot carries §5.1's six top-level keys. |
| **FR-004** | Every metric is §5.3's record, never a bare number. |
| **FR-005** | `gsp metrics diff [<a> <b>]` compares two snapshots. |
| **FR-006** | `gsp metrics baseline [<snapshot>]` sets or prints it. |
| **FR-007** | `check` exits non-zero and writes one incident each. |
| **FR-008** | Every source is read-only; `sessions.db` is `mode=ro`. |
| **FR-009** | No model call, no network call, no computed cost. |

**FR-001.** `bin/gsp`'s `metrics)` arm resolves `libexec/gsp-metrics`
the way every other helper is resolved (`bin/gsp:no_open_pr` is the
pattern) and dispatches to it. No arithmetic, no JSON shaping and no
date window maths lives in Bash (H-02). The arm MAY format nothing; the
helper prints the table.

**FR-002.** `gsp metrics [--days N]` computes the snapshot over
`[end − N days, end)`, `N` defaulting to 7, writes it to
`$GSP_CACHE/metrics/<%G-W%V>.json` and prints a compact table to stdout.
A second run in the same week overwrites that week's file.

**FR-003.** The object carries exactly six top-level keys —
`schema`, `generated_at`, `window`, `thresholds_sha`, `coverage` and
`metrics` — as §5.1 shows, and no others. `schema` is an integer and is
`1`; a reader that finds a higher number MUST say so rather than parse
on. `thresholds_sha` is the sha256 of `libexec/metrics-thresholds.yaml`
as it stood when the snapshot was written, or `null` when that file was
absent; its absence never fails a snapshot.

**FR-004.** Each value in `metrics` is an object with `value`, `shape`,
`source`, `basis` and `n`, plus `null_reason` exactly when `value` is
`null`. A bare number is a defect in the implementing change. `shape`
is one of §5.3's six words and is present on every record, including a
`null` one, because it is the declaration a threshold's address is
checked against (FR-030, FR-031).

**FR-005.** `gsp metrics diff` with no argument prints **two**
comparisons: latest against previous, and latest against the stored
baseline. With two arguments it compares those two snapshots and prints
one. A comparison where either side is `null` is printed as `null` with
both reasons, never as a delta of zero. The two sides are matched by the
address FR-031 defines — same `id`, same group key, same component — and
an address present on one side only is printed as incomparable, naming
the side it is missing from; it is likewise never a delta of zero.

**FR-006.** `gsp metrics baseline <snapshot>` records that snapshot's
name as the baseline; with no argument it prints the current one.
The baseline is stored in `$GSP_CACHE/metrics/baseline` as a single
line. No baseline is set by default, and `diff` with none says so
instead of inventing one.

**FR-007.** `gsp metrics check` evaluates every threshold in
`libexec/metrics-thresholds.yaml` against the newest snapshot, prints
one line per threshold, writes **one** `incidents.log` row per breach
through the existing `incident` helper with kind `metrics`, and exits
non-zero when at least one threshold breached. It exits 0 when none did.
A threshold whose metric is `null` is **not** a breach of that
threshold; the coverage rule in FR-018 is what catches a hole.

A group-scoped threshold breaches **per member**: one line and, on
breach, one row per breaching group key, each naming the key (`A1`,
role `pr-fix`), so a file with one `per-role` row can write several
rows in one run. Appending these rows is the one write to an existing
record this unit makes, expressly exempted from §0.2's "no new rows" by
§0.2 itself; the row's format and its kind vocabulary are the existing
helper's, unchanged.

**FR-008.** Every source named in §5.4 is opened for reading only.
`sessions.db` is opened `sqlite3.connect("file:%s?mode=ro", uri=True)`,
the form `libexec/gsp-usage:render` and `libexec/gsp-calibration`
already use. No file this unit did not write is modified, moved,
truncated or deleted — including by `check` and including on error.

**FR-009.** No path in this unit calls a model, opens a network socket,
invokes `gh`, or multiplies a `libexec/models.json` rate against a token
count (ENS-GSP-TELE-001 FR-014). The one subprocess it MAY start is
`libexec/gsp-calibration --capped-rate`, which is local.

### 8.2 The keys

| | |
|---|---|
| **FR-010** | `role` is the recipe stem; §5.2's mappings are used. |
| **FR-011** | `vendor` is the provider name, never the model. |
| **FR-012** | The correlation key is used when present, never needed. |

**FR-010.** Every per-role figure is keyed by the recipe stem. A
`usage_ledger` session's `recipe_json.title` (ENS-GSP-TELE-001 FR-010)
and a `--capped-rate` `--title` are mapped to that stem through the
recipe tree. A title that resolves to no recipe is reported under its
own name and counted in `coverage`; it is never dropped.

**FR-011.** Every per-vendor figure is keyed by the provider name — the
part of a `fallback.log` rung before the `/`, and `provider_name` on the
ledger side. The registry's `family` field is not reused as a vendor
key.

**FR-012.** Where a record carries the correlation key from the parallel
ENS-GSP-TELE-001 amendment, metrics that can use it do. Where it does
not, every metric needing it is `null` with the reason
`no correlation key` (FR-017). No metric in §5.4 may require the key to
be present, and this unit never writes it.

### 8.3 The metric set

| | |
|---|---|
| **FR-013** | Family A: `A1`..`A5`, from §5.4's sources. |
| **FR-014** | Family B: `B1`..`B8`; `--capped-rate` is wired. |
| **FR-015** | Family C: `C1`..`C8`, from the case file and rounds. |
| **FR-016** | Family D: `D1`..`D4`. |
| **FR-017** | A metric with no data is `null` with a reason. |
| **FR-018** | Coverage is reported; a family at zero is a breach. |
| **FR-030** | Every record declares a shape; §5.4 fixes the names. |
| **FR-032** | Family E: `E1`..`E3`, lead time, from §5.4's sources. |

**FR-013.** The snapshot carries `A1`..`A5` as §5.4 defines them. A
`defer-quota`, `skip-quota` or `skip-independence` row is excluded from
`A1` and `A2` and counted in `A4`. Rows that have lost their run
grouping to the retro archive are excluded, and the excluded share is
reported as `A1` and `A2`'s coverage. `A5` is `null` with the reason
`providers.json keeps current state only`.

**FR-014.** The snapshot carries `B1`..`B8`. `B1` is obtained by running
`libexec/gsp-calibration --capped-rate --json` with the window's epochs,
`--cap-history $GSP_CACHE/cap-invocations.jsonl` and one `--title` per
role; a non-zero exit becomes `B1`'s `null_reason` carrying that arm's
own message, and every `claude-acp` role is `null` with the reason
`excluded by ENS-GSP-CALIB-001 FR-014`. `B3` and `B4` stamp `basis` with
the token basis ENS-GSP-TELE-001 FR-013 names. `B8` is `null` per
FR-012.

**FR-015.** The snapshot carries `C1`..`C8`. `C3` is labelled a proxy in
its `basis`. `C4` is `null` with the reason `reopen events are replayed,
not stored; the exact figure needs a network call`.

**FR-016.** The snapshot carries `D1`..`D4`. `D4` is `null` with the
reason `no command logs in window` when its glob matches nothing.

**FR-017.** A metric whose data is missing, refused or unreachable has
`value: null` and a `null_reason` naming *which* source was missing and
*why*. It MUST NOT be reported as `0`, MUST NOT be omitted from
`metrics`, and MUST NOT be included in any average, share or percentile
computed over its siblings.

**FR-018.** `coverage` reports the count of computed and `null` records
and the percentage, overall and per family. A family whose coverage is
0% is a breach in its own right: `check` exits non-zero and writes
**one** `incidents.log` row for that family even when no other
threshold breached — through the same `incident` helper and under the
same kind `metrics` FR-007 uses, naming the family as its subject. That
row is an append to an existing record, and it is covered by §0.2's
express exception alongside FR-007's; it is the only other row this
unit appends. The rule is not subject to the ratification of §5.6, is
not a row of the thresholds file (FR-019), and carries no `id`, `scope`
or `select`.

**FR-030.** Every record in `metrics` declares `shape`, one of §5.3's
six words — `scalar`, `distribution`, `group:role`, `group:vendor`,
`group:role/distribution`, `group:vendor/distribution` — and its
`value` has that structure. The shape of each metric, and the component
names of every metric whose shape carries a distribution, are the ones
§5.4 fixes per family; an implementation MUST NOT invent, rename, drop
or reorder a component name, because a checked-in threshold addresses
them by name (FR-031). A `null` record declares the shape it would have
had and sets `value` to `null` whole, never to an object of `null`s. A
group member with no data is absent from the object and is counted by
FR-018, never reported as `0`.

**FR-032.** The snapshot carries `E1`..`E3` as §5.4 defines them: `E1`
first-lane-to-READY, `E2` READY-to-merge, `E3` spec-PR-to-implementation-
PR-merge through the receipts ledger. Each reads only sources named
elsewhere in this document — the PR column ENS-GSP-TELE-001
FR-015/FR-017 append to `fallback.log` and `run-*.ledger`, the round
files §5.4 family C already reads, and `$CACHE/build-pr*.receipt`
(§3.5) — so FR-008's read-only rule and FR-009's no-network rule are
unchanged by this requirement. A PR, or a spec/implementation pair,
outside the population §5.4 defines for a given id is excluded from
that id's `n`, never averaged in as a zero.

### 8.4 Thresholds

| | |
|---|---|
| **FR-019** | Thresholds are `libexec/metrics-thresholds.yaml`. |
| **FR-020** | A missing or unparseable file halts `check`. |
| **FR-021** | ENS-GSP-INSTALL-001 FR-001's 644 class gains `*.yaml`. |
| **FR-022** | Unratified thresholds are marked on every `check` line. |
| **FR-031** | A threshold addresses exactly one scalar; groups walk each. |

**FR-019.** The thresholds live in `libexec/metrics-thresholds.yaml`,
checked in to this repository and listed in `install-manifest.txt`, so
that changing a limit is a reviewed PR. The file's shape is §5.6's:
`version`, then `thresholds`, a list of
`{id, scope, select, op, limit, ratified, why}` plus the optional
`only`, with `scope` one of `overall`, `per-role`, `per-vendor` and `op`
one of the five §5.6 defines. No environment variable overrides a limit:
an override would defeat the one thing the file is for. No row of this
file carries the coverage rule: FR-018 is not a threshold.

**FR-020.** `gsp metrics check` with a missing, unreadable or
unparseable thresholds file prints the error and exits non-zero. It MUST
NOT exit 0: a check that passes because its rules could not be read is
worse than no check. The same applies to a threshold that does not
address exactly one scalar, which is a file error and not a skipped row:

- an `id` the snapshot has no record for;
- a `scope` that disagrees with the shape that record declares;
- a `select` naming a component the metric does not declare, a missing
  `select` where the addressed value is a distribution, or a `select`
  given where the addressed value is already a number;
- an `only` on a non-group scope.

Each is named on the line that reports it, with the offending `id`, so
the fix is a one-line edit to a reviewed file. A group key or an `only`
key with no member in the snapshot is *not* an error and *not* a
breach: it is absent data, printed as not present on that threshold's
line and left to the reader, because no threshold in this unit asserts
that a member exists.

**FR-021.** ENS-GSP-INSTALL-001 FR-001's mode rule is amended so that
`*.yaml` installs 644 alongside `*.md` and `*.json`, and
`sync-goose-config`'s `manifest_mode()` (`sync-goose-config:manifest_mode`) and
`install-manifest.txt`'s header comment are changed to match. No other
clause of ENS-GSP-INSTALL-001 moves; FR-008's `INSTALL.md` agreement
needs no amendment, because no new destination family is added.

**FR-022.** Every threshold carrying `ratified: false` is printed by
`check` with that fact on its line. An unratified threshold is evaluated
and breaches normally; `ratified` changes what is printed, never what is
enforced.

**FR-031.** A threshold entry addresses exactly one scalar in the
snapshot, by `id`, then `scope`, then `select`, against the `shape`
FR-030 declares:

- `scope: overall` addresses the metric's own `value` (shape `scalar`)
  or one of its components (shape `distribution`, `select` required).
- `scope: per-role` and `scope: per-vendor` address a group metric and
  are evaluated **once per group member present** — each member against
  the same `limit`, each breaching member writing its own incident
  naming the member (FR-007). `each` is the only aggregation this unit
  defines: no mean, no max-of-members, no fraction-of-members. The
  optional `only` list restricts which members are walked and is
  allowed on these two scopes alone.
- `select` is required exactly when the addressed value is a
  distribution, and MUST be absent or `null` otherwise.

A delta `op` compares the same address on both sides — same `id`, same
group key, same `select` — and an address present on one side only is
reported as incomparable, never as a breach and never as a delta of
zero. Any entry that does not resolve to exactly one scalar is a file
error under FR-020, so no row of a reviewed thresholds file can be
silently ignored.

### 8.5 The weekly run

| | |
|---|---|
| **FR-023** | One trigger block, locked, from three commands only. |
| **FR-024** | `GSP_METRICS_AUTO=0` skips it before any read. |
| **FR-025** | It never blocks and never changes the parent's result. |
| **FR-026** | `tests/run` turns it off for the whole gate. |

**FR-023.** A trigger block beside `bin/gsp`'s, dispatched only
from `define`, `build` and `build-pr`, and never from `metrics` itself.
It is due when the newest file in `$GSP_CACHE/metrics/` is older than
`GSP_METRICS_EVERY_DAYS` (default 7) or there is none. It takes a
non-blocking `flock` on `$GSP_CACHE/metrics.lock` before detaching; a
failed lock prints nothing and queues nothing. It takes the snapshot and
then runs `check` (OD-GSP-METRICS-001-010). It has **no** quota
preflight, because FR-009 means there is no window to protect.

**FR-024.** `GSP_METRICS_AUTO=0` skips the whole block before the
metrics directory is read, so an unreadable cache cannot make the off
switch itself fail.

**FR-025.** The block never blocks: resolve the helper, stat the
directory, take the lock, start one detached process, return. It never
changes the primary command's exit code, stdout or stderr beyond one
note line naming its log. It never shares the parent's streams or its
`RUN_LEDGER`, so the parent's retrospective counts the parent's calls.

**FR-026.** `tests/run` exports `GSP_METRICS_AUTO=0` beside its existing
`GSP_ASBUILT_AUTO=0` (`tests/run`), after the `GSP_*` unset loop, so
no suite can detach a real snapshot against a fixture cache.

### 8.6 Retention

| | |
|---|---|
| **FR-027** | The newest 26 snapshots, plus the baseline, are kept. |

**FR-027.** After a successful snapshot write, `$GSP_CACHE/metrics/`
is pruned to the newest 26 snapshot files plus the file the baseline
names, whatever its age. Pruning never happens at read time, so a `diff`
cannot delete the snapshot it is comparing. The `baseline` file and the
trigger's logs are not snapshots and are not counted against the bound.

### 8.7 Documentation and tests

| | |
|---|---|
| **FR-028** | `tests/metrics`, offline, with fixtures under `tests/`. |
| **FR-029** | Five documentation surfaces carry the new names. |

**FR-028.** A new `tests/metrics`, sourced by `tests/run` the way the
existing suites are, offline, with no network, no model and no
dependence on the live `$GSP_CACHE`. It builds fixture caches —
a `fallback.log`, run ledgers, round files, a case file, an
`incidents.log`, a `cap-invocations.jsonl` and a fixture `sessions.db` —
and asserts at minimum: every metric id in §5.4 appears; a missing
source yields `null` with a reason and never `0`; `coverage` counts
match; a zero-coverage family breaches; `check` exits non-zero on a
breach and 0 otherwise; a missing thresholds file exits non-zero;
`diff` prints both comparisons; retention keeps 26 plus the baseline;
and the trigger is silent under `GSP_METRICS_AUTO=0`.

It also asserts the addressing model (FR-030, FR-031): every record
declares a shape and, where that shape carries a distribution, exactly
the component names §5.4 fixes; every row of the shipped
`libexec/metrics-thresholds.yaml` resolves to exactly one scalar
against a full fixture snapshot; a row with an unknown `id`, a `scope`
that disagrees with the record's shape, a missing or unknown `select`,
or an `only` on `scope: overall` exits non-zero with that row named;
and a `per-role` row over a group with two breaching roles writes two
incidents, each naming its role.

**FR-029.** The new command and the new `GSP_*` names appear on the five
surfaces ENS-GSP-SKILL-001 FR-019's drift guard checks: `gsp --help`'s
command list, its env block (`GSP_METRICS_AUTO`,
`GSP_METRICS_EVERY_DAYS`), `docs/REFERENCE.md`, `install-manifest.txt`,
and `skills/gsp-operator/`'s pointer and gotcha references. `tests/skill`
MUST pass with the new names present.

## 9. Acceptance

1. ENS-GSP-METRICS-001-ADOPT is `accepted` before any implementing PR
   is opened (§0.4, constitution H-05).
2. `bash tests/run` exits 0 with `tests/metrics` sourced, and its check
   count rises rather than falls.
3. `gsp usage`, `gsp retro`, `gsp fallbacks` and `gsp incidents` print
   byte-identically before and after the implementing change (§0.2).
4. A snapshot taken on a cache with no `case/` directory, no round
   files and no `sessions.db` produces a valid snapshot in which every
   affected metric is `null` with a reason and `coverage` says so — and
   `check` exits non-zero for the zero-coverage families (FR-018).
5. `libexec/gsp-calibration` is unchanged: `--capped-rate` is called,
   not edited (§0.3).
6. The implementing PR carries FR-021's one-clause amendment to
   ENS-GSP-INSTALL-001 and says so in its body; `sync-goose-config
   --check` reports no drift after `--install`.
7. No file outside `$GSP_CACHE/metrics/` and `$GSP_CACHE/incidents.log`
   is written by any `gsp metrics` path (FR-008), and the only existing
   record appended to is `incidents.log`, one row per breach — per
   breached threshold and per zero-coverage family alike, all under kind
   `metrics` (§0.2, FR-007, FR-018).
8. Every row of the shipped `libexec/metrics-thresholds.yaml` resolves
   to exactly one scalar of a full snapshot — `id`, `scope` against the
   declared `shape`, and `select` where the shape carries a
   distribution — and `tests/metrics` asserts it (FR-030, FR-031).
9. `GSP_METRICS_AUTO=0` is set in `tests/run`, and no suite detaches a
   snapshot (FR-026).
10. This specification PR is never self-merged (H-05, M-01).
11. `E1`/`E2`/`E3` are computed from sources this document already
    names elsewhere — the ledger PR column, the round files, the
    receipts ledger — and from no other file; `tests/metrics` asserts
    this by fixture (FR-032).

**History:** see specs/changes/, newest v1.0.8
