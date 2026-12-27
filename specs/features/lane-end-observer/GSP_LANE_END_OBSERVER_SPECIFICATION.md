# GSP Lane-End Observer — Facts At Lane End, Without A Model

**Specification ID:** ENS-GSP-OBS-001
**Status:** `Proposed` — `ENS-GSP-OBS-001-ADOPT` is `accepted` (owner,
2026-12-16, in session; confirmed by merge of this PR, which the owner
may still withhold). Implementation MAY begin once this specification
merges. The four delegated records `OD-GSP-OBS-001-001` to `-004` are
`proposed` calls the owner may reverse (§0.4); none of them gates
drafting.
**Version:** 1.0.3
**History:** see specs/changes/, newest v1.0.3
**Date:** 2026-12-19
**Owners:** the repository owner — adoption, and the one fact only they
can supply (§0.4); no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-04, H-05, H-06,
H-07 and P-01; ENS-GSP-SKILL-001 (FR-014, the launch supervisor and the
per-run directory, amended by this same PR — §0.3; FR-016 the install
mapping; FR-019 the drift guard a new `GSP_*` name must survive);
ENS-GSP-COCKPIT-001 (FR-003 the launch record this unit reads, §5.3 the
lifecycle vocabulary it reuses, §5.7 the evidence grades it reuses,
§5.9 the refresh-path rule that is why the observation is written here
and not there, §5.12/§7.4 `sync`, the adjacent call — §0.3);
ENS-GSP-OWNER-001 (FR-017 the `GSP_NOTIFY_HOOK` primitive this unit
reuses and does not redefine, FR-014's trigger count — §0.3);
ENS-GSP-HARD-001 (FR-014 `ready_ack`, the only local record of READY);
ENS-GSP-CONT-001 (FR-001 the per-PR case file, read and never written);
ENS-GSP-PROV-001 (FR-004–FR-007 the receipt, read and never written;
§4.5 the lane-directory sweep this unit adds no retention rule beside);
ENS-GSP-GATES-001 (FR-017's rule that a new variable is documented in
`gsp --help`'s `Env:` block); ENS-GSP-SKEPTIC-001 (FR-043's `GSP_*`
namespace freeze, which `OD-GSP-OBS-001-002` departs from and says
why); ENS-GSP-CORPUS-001 (FR-003's `**History:**` pointer, FR-004's
record keys, FR-006's registration); ENS-GSP-PROSE-001 (FR-001 the
prose rule, FR-003's word caps); ENS-GSP-FREEZE-001 (§5.4, which the
`Status:` block above is written to be read by; Guard 1, which keeps
the amendment in §0.3 off the implementing commit).

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
obligation this document creates is numbered in §8; no sentence outside
§8 creates one. A requirement is `FR-nnn` here and
`ENS-GSP-OBS-001-FR-nnn` in full. Where §5 and §8 disagree, §8 governs.

### 0.2 Scope of authority

This unit owns one act: at the moment a lane ends, record what
happened, without a model. It owns four paths and nothing else:

- `libexec/gsp-observe` — the observer, in Python (H-02);
- `tests/observe` — its offline suite, fixtures under `tests/`;
- `<lanes-root>/<tag>/observed.json` — the observation (§5.2);
- `$GSP_CACHE/observe/uncovered.log` — the one dedup log (§5.5).

In `skills/gsp-operator/scripts/launch` it owns one fail-open call
inside the supervisor and one more path in the reuse clear (§5.1). In
`bin/gsp` it owns two rows of the `Env:` block (`bin/gsp:13030`
onwards) and nothing else: **this unit adds no `gsp` subcommand.** It
adds one row to `install-manifest.txt`.

**It owns no existing report and no existing state.** `gsp status`,
`gsp cockpit`, `gsp receipts`, `gsp case`, `gsp waiting`, `gsp usage`
and `gsp state write` print byte-identically after this change. No file
this unit reads gains a field. A reviewer who finds an existing output
line moved has found a defect in the implementing change.

H-06 holds: this unit reads how a lane ran and never what a round was
asked to do. A storefront round runs byte-identically after it. H-05
holds absolutely and is restated as FR-013, because an observer with a
GitHub token in reach is exactly the thing that must never act.

### 0.3 Relationship to the documents it touches

**ENS-GSP-SKILL-001 FR-014 is amended, by this same PR.** FR-014 reads
"writes three files under a per-run directory keyed by `<tag>`"; this
PR amends it to name the fourth, `observed.json`, and to state that the
supervisor's single append becomes two lines written in two steps with
the observer between them (§5.1). Under ENS-GSP-FREEZE-001 Guard 1 a
spec edit and a code edit may not share a commit, so the amendment
cannot ride the PR that changes `launch` itself; FR-014 of this
document sequences that PR after this one. SKILL-001 FR-014 is
**reconciled** as of this PR.

**ENS-GSP-COCKPIT-001 is the read model and stays so.** This unit
defines no second lifecycle vocabulary and no second evidence grade: it
writes COCKPIT §5.3's words and §5.7's three grades, and nothing else.
The observation exists because COCKPIT's refresh path may make no
network call and no write of any kind (§5.9 there), and a fact that
must be captured at the instant a lane ends cannot be derived later by
a reader. `gsp cockpit sync` (§5.12, §7.4 there) is the adjacent call
and is not this one: it is operator-invoked, requires a confirmation
naming the repo, carries neither `statusCheckRollup` nor
`reviewDecision`, and covers only PR numbers the cockpit's own tree
already names — which is why it cannot see a PR `gsp` never touched
(§5.5). `OD-GSP-OBS-001-001` records why this is a document and not an
amendment there.

**ENS-GSP-OWNER-001 FR-017 owns delivery.** This unit specifies no
channel, no broker and no message format of its own: where
`GSP_NOTIFY_HOOK` is on the base branch, the lane-end send is a
trigger on that primitive (§5.6). FR-014 there reads "Exactly four
triggers"; the lane-end trigger is a fifth, and
`OD-GSP-OBS-001-003` records which PR registers it. Nothing in this
document is blocked on that: the wake the operator already has is the
bounded wait, and §5.1 puts the record in their hands before it
returns.

**ENS-GSP-HARD-001 FR-014, ENS-GSP-CONT-001 FR-001 and
ENS-GSP-PROV-001 FR-004 are read and never written.** `ready_ack`
(`$GSP_CACHE/ready-ack-pr<N>`, `bin/gsp:478-489`) is the only local
record of READY and supplies §5.3's top two rows. The case file and the
receipt supply §5.5's coverage test. This unit adds no field to any of
the three and mints no finding, round or receipt.

### 0.4 Adoption gate

Awaiting the owner: the four delegated calls `OD-GSP-OBS-001-001`
(housing), `-002` (the two new `GSP_*` names), `-003` (which PR
registers the fifth notification trigger) and `-004` (what ends the
trial). All four are drafted at the defaults §5 is written to; the
first three gate nothing.

Only the owner can supply: **what ends the trial, and which way.** The
brief calls this a trial and names no exit. §7's last row proposes a
measurement; the call to keep, widen or remove the observer after it is
theirs, and `OD-GSP-OBS-001-004` holds the question open until they
make it.

## 1. Executive decision

One fail-open call, at the one place that already learns a lane's real
wait status: the launch supervisor. It derives the lane's outcome from
the exit code and the files `gsp` already wrote, makes at most one
`gh pr list` call, writes one JSON record into the lane's own run
directory, and appends the status file's `DONE` line afterwards — so
the single bounded wait the operator already makes returns with the
facts in hand instead of a log to read. No daemon, no poller, no
second `gh` call, no model, and nothing that writes to GitHub.

## 2. Problem and evidence

Measured on this host on 2026-12-17, against this worktree's base
(`dd69a10`). Figures the brief stated and this section corrects are
marked.

| The brief's claim | What the code and the host show |
|---|---|
| 1,398 poll turns, 371M ctx in a fortnight | confirmed, as history |
| lane exit codes are ambiguous | confirmed, `bin/gsp:12780`/`:12794` |
| the loop exited 0 in 22 of 71 non-READY lanes | corrected: 25 of 114 |
| a PR opened outside gsp is not detected | confirmed, live: #257 |
| Goose has had hooks since 1.34 | confirmed, `v1.34.0` has the crate |
| 1.47 is installed | confirmed, `goose --version` = 1.47.0 |
| a Goose Stop hook is a candidate seam | corrected: wrong unit (§3) |

**The poll cost is history, not a live figure.** `1,398 poll turns /
371M ctx in 2 wk` is `~/work/night-2026-10-18/MORNING-REPORT.md` row
C7, for the fortnight to 2026-10-18, already recorded at
ENS-GSP-SKILL-001 §2 and restated by the wait-once rule it bought
(`references/launch-and-wait.md`). It is cited here as the reason the
rule exists and is not re-measured: the rule holds, and a lane is
waited on once. What the rule did **not** buy is any fact at the other
end of that wait, which is this unit.

**Exit 0 is two different outcomes, in the same arm.** `gsp loop`
exits 0 when the reviewer returns READY (`bin/gsp:12779-12780`) and
falls off the end of the arm — also exit 0 — when the round budget is
spent without one (`bin/gsp:12794-12798`). Re-measured over
`~/.cache/gsp-lanes`: of 983 run directories 953 hold a `DONE` line;
of the `loop` lanes among them that never printed a READY line, 114 in
total, **25 exited 0** and the rest spread over exit 1 (39), 3 (14),
4 (13), 6 (9), 5 (2), 143 (11) and 126 (1). The brief's 22-of-71 is
the same shape on a smaller corpus. Scoped to the 51 storefront `loop`
lanes that carry a launch record and never printed READY, the figure
is 3 — the launch record is recent (334 of 983 directories have one),
so the whole-corpus figure is the one this document uses.

**A PR opened outside gsp is invisible, live.** Of the 16 open pull
requests on `agabuza/goose-config`, 15 have a case file under
`$GSP_CACHE/case/` and **#257 has neither a case file nor a receipt**:
it was opened by hand to bring a stacked base to `main`. Nothing flags
it. `gsp state write`'s live queue renders it
`Rounds 0 | Last verdict none | Receipt none` — byte-identical to
#276's row, which is a gsp PR whose first round has not run. The one
value that separates them, the case file's existence, is on disk and
no report reads it.

**The facts are one call away.** `gh pr list --json number,title,url,`
`headRefName,headRefOid,reviewDecision,statusCheckRollup,isDraft`
returned all 16 open PRs with their head oid, review decision and
per-check conclusions in **1.1s**, one call. Review state is a real
field and is sometimes empty (`#276: ""`), which §5.2 grades rather
than guesses at.

### 2.1 Decisions recorded here

| Record | Status | Decided by |
|---|---|---|
| ENS-GSP-OBS-001-ADOPT | accepted | owner |
| OD-GSP-OBS-001-001 | proposed | drafter (delegated) |
| OD-GSP-OBS-001-002 | proposed | drafter (delegated) |
| OD-GSP-OBS-001-003 | proposed | drafter (delegated) |
| OD-GSP-OBS-001-004 | proposed | owner |

## 3. Current implementation assessment

**The supervisor is already the right process.** `scripts/launch` runs
the lane under a supervisor that sits outside the lane's process group,
so it learns the real wait status and survives the group kill that
produced it (`scripts/launch:121-155`). It already writes
`exit=<rc>[ SIG<name>]` and `DONE` in one append, and already clears a
reused tag's `pid` and `launch.json` before starting. Three of the
four things this unit needs — the right process, the right moment, and
a best-effort helper call beside the resolved `gsp`
(`scripts/launch:105-110`) — are in place.

**A Goose hook is the wrong unit, not a missing feature.** Goose 1.47
does have hooks and does have a `Stop` event
(`crates/goose/src/hooks/mod.rs:55-68` at `v1.47.0`). Two facts rule it
out. First, hooks load **only** from `<plugin-root>/hooks/hooks.json`
of an enabled plugin (ibid. `:4-5`, `:239-258`); no plugin is
installed here and `goose plugin` offers only `install` from a git URL,
so the seam costs a published, git-backed plugin. Second, and
decisively, its unit is one `goose run`, not one lane: the heaviest run
in this repository's ledgers made 7 model calls and the storefront's 10
(`$GSP_CACHE/run-*.ledger`), so a `Stop` hook fires up to ten times per
lane and never learns that the lane ended.

**What already reads these files, and what it may not do.**
`gsp cockpit` renders lifecycle, health and progress over the same run
directories, and `gsp cockpit sync` already makes one bounded
`gh pr list` per repo. Neither can be the observation: the refresh path
forbids a network call and a write (ENS-GSP-COCKPIT-001 §5.9), and
`sync` is operator-invoked, confirmation-gated and scoped to PR numbers
the cockpit's tree already names (§7.4, §5.12 there). An unattended
write at lane end is a different act and is why §0.2 exists.

## 4. Scope and non-goals

In scope: one helper, one suite, one record per lane end, one dedup
log, one call inside the supervisor, two `Env:` rows, one manifest row,
and the SKILL-001 FR-014 amendment in §0.3.

Non-goals, the brief's own three first:

- **A work queue.** Nothing is enqueued, ordered or assigned.
- **Automatic re-launch.** The observer never calls `scripts/launch`.
- **Auto-merge.** FR-013 forbids every write to GitHub.
- **A daemon or a poller.** Later, on its own evidence (the brief).
- **A second `gh` call**, a model call, or any network call beyond the
  single `gh pr list` of §5.4.
- **A view.** No TUI, no `gsp` subcommand, no change to any existing
  report. `gsp cockpit` is the view and is untouched.
- **Fixing the ambiguous exit code.** §6 names that alternative; this
  unit observes the code, it does not change it.

## 5. The observation

### 5.1 Where the hook goes, and where it does not

The hook is the launch supervisor. In `scripts/launch`'s `sup_body`
the single `printf "exit=%s%s\nDONE\n"` becomes three steps, in this
order and no other:

1. append the `exit=<rc>[ SIG<name>]` line to the status file;
2. call the observer, best-effort, under a bounded wall clock;
3. append the `DONE` line.

The lane's own outcome is therefore recorded before the observer runs,
so nothing the observer does can change it, and `DONE` stays the last
line and the only completion condition. The operator's one bounded
wait returns after step 3, with the record already on disk — that is
the wake, and it costs no new mechanism. The cost is the delay between
steps 1 and 3, which is bounded by FR-009 and removable by FR-010.

The observer is resolved beside the lane's own resolved `gsp`, the way
the launch record's helper already is, and a reused tag's previous
`observed.json` is cleared at launch with its `pid` and `launch.json`,
so a lane never carries another run's record.

### 5.2 What the record holds

One JSON document, written once, mode 600, named `observed.json` in
the lane's own run directory. It carries a schema version, the
observation's own timestamp, and:

| Field | Source |
|---|---|
| `tag`, `argv`, `gsp`, `started` | `launch.json` (ENS-GSP-COCKPIT-001 FR-003) |
| `exit`, `signal` | the status file's `exit=` line |
| `lifecycle` | ENS-GSP-COCKPIT-001 §5.3's word for that code |
| `outcome` | §5.3's table |
| `pr` | the lane's argv, then the launch record |
| `head`, `checks`, `review`, `draft` | §5.4's one call |
| `ready` | `$GSP_CACHE/ready-ack-pr<N>` |
| `uncovered` | §5.5 |

Every value carries one of ENS-GSP-COCKPIT-001 §5.7's three grades —
`reported`, `inferred`, `unknown` — and a value with nothing behind it
reads `unknown` rather than a guess. The record holds no log text, no
diff, no finding and no comment body, so there is nothing in it to
redact and no second redaction pattern set exists.

**`checks_of` folds a legacy commit-status entry before it counts
(FR-015, FR-016).** A `statusCheckRollup` entry carrying neither
`conclusion` nor `status` — a legacy commit-status entry, identified
only by its own `state` — is folded into one of those two fields
first: `SUCCESS` to a `conclusion`, `ERROR`/`FAILURE` to a failing
`conclusion`, `PENDING`/`EXPECTED` to a queued `status`. An entry
carrying none of `conclusion`, `status` or `state` still falls to
`unknown`, as today. `checks_of` also returns the count still
carrying no `conclusion` once the fold has run. Two effects follow on
this record's own `checks` field: a legacy commit-status entry now
reports its mapped outcome instead of `unknown`, and a pending check
reads distinguishably from a concluded one. ENS-GSP-CONT-001 FR-034's
`checks_gate` reuses this same, unmodified reduction for its own
gating decision and is not amended here.

### 5.3 The derived outcome

The lane's exit code alone does not say what happened (§2), so the
outcome is derived from the code and the local evidence together, in
this order, first match winning:

| Outcome | Derivation |
|---|---|
| `unrecorded` | no `exit=` line at all |
| `ready` | an ack exists and its `sha` is the PR's current head |
| `ready-stale` | an ack exists at a sha the head has moved past |
| `needs-owner` | `exit=7` — a Skeptic stop (`bin/gsp:5319`) |
| `needs-decision` | `exit=3` — a decision packet (`bin/gsp:12783`) |
| `budget-spent` | `exit=0` and no ack at any sha |
| `failed` | any other non-zero code |

`budget-spent` is the row the whole unit exists for: 25 lanes on this
host are in it (§2) and every one of them reported success. The raw `exit=`
line is kept beside the derivation in the same record, so a reader can
always see what was derived from what, and an outcome this table gets
wrong for a command whose codes differ from `loop`'s is visible rather
than silent.

### 5.4 The one `gh` call

At most one per lane end, and the only network call this unit makes:
`gh pr list` for the lane's own repository, `--state open`, with the
field set §2 measured. One call answers both the lane's own PR and §5.5
at once, which is why there is no second call and no per-PR view call.

A failure, a timeout, no `gh`, no credential or no network is not an
error: every field the call would have filled reads `unknown` with
that grade, the record still lands, and the lane is unaffected
(FR-009).

### 5.5 A pull request gsp never touched

From the same response, an open PR is **covered** when
`$GSP_CACHE/case/pr<N>.json` exists or `$GSP_CACHE/build-pr<N>.receipt`
exists, and **uncovered** otherwise. The uncovered numbers go into the
record, and each number is written once to
`$GSP_CACHE/observe/uncovered.log` the first time it is seen, so a PR
is flagged once and not at every lane end thereafter.

The test is local and needs no extra call. It is not `gsp receipts`:
that command's population is PRs whose body already carries both
provenance markers, which excludes a PR `gsp` never touched by
construction. It is not the live queue either, which renders an
uncovered PR and a not-yet-reviewed one identically (§2).

### 5.6 One wake per lane end

The wake is §5.1's ordering: the record is on disk before `DONE`, so
the wait the operator already makes delivers it. Exactly one lane end
produces exactly one record, so "once per actionable change" is
structural rather than a rule to enforce.

Where `GSP_NOTIFY_HOOK` (ENS-GSP-OWNER-001 FR-017) exists on the base
branch, the observer additionally fires it once, after step 3, with the
record's path — the same primitive, no second channel, no message
format of this unit's own, and the same "a failure never blocks"
contract. Until it exists, the observer sends nothing and FR-012 is the
only thing waiting.

### 5.7 Fail-open, and the bound

Fail-open is the brief's own constraint and is not negotiable: no
failure of this unit may change the lane's recorded `exit=` line,
prevent or delay the `DONE` line past its bound, or alter the lane's
own exit status. The bound is one wall clock,
`GSP_OBSERVE_TIMEOUT`, default 20 seconds, and past it the supervisor
appends `DONE` regardless and the record is whatever landed.
`GSP_OBSERVE=off` removes the call entirely.

### 5.8 What it may never do

It reads; it never merges, pushes, comments or starts a lane. Stated
as a code shape so it is checkable and not merely promised: the
implementation contains no `gh pr merge`, `gh pr review`,
`gh pr comment`, `gh pr edit`, `gh pr close`, `gh api -X`, `git push`
or `git merge`, invokes `scripts/launch` nowhere, and its only `gh`
invocation is the `pr list` of §5.4 (FR-013).

## 6. Alternatives considered

One row per option: the option, why it was rejected, and who rejected
it.

- **A Goose `Stop` hook.** Rejected by drafter (proposed). Its unit is
  one `goose run` — up to ten per lane — and it loads only from an
  installed plugin's `hooks/hooks.json` (§3), so it fires repeatedly,
  never knows the lane ended, and costs a published plugin.
- **An ENS-GSP-COCKPIT-001 amendment.** Rejected by drafter
  (proposed), `OD-GSP-OBS-001-001`. An unattended, network-touching
  write contradicts three settled things there — the refresh path's
  no-write rule, `sync`'s confirmation gate, and "its unit is a lane,
  never a PR" — and the document is mid-stack behind open PR #257,
  so the amendment is a guaranteed conflict rather than a smaller
  change.
- **Firing `gsp cockpit sync` from the supervisor.** Rejected by
  drafter (proposed). It is confirmation-gated by design (§7.4 there),
  carries neither check runs nor review state, and its population
  cannot contain a PR `gsp` never touched.
- **A daemon.** Rejected by owner: the brief makes it a later step
  needing its own evidence.
- **A second notification channel, hosted or otherwise.** Rejected by
  owner, in ENS-GSP-OWNER-001 §10.3's settled answer; this unit reuses
  the one primitive and adds none.
- **Making `gsp loop` exit non-zero when the budget is spent.**
  Rejected by drafter (proposed) — and it is the smallest fix to §2's
  ambiguity, so the owner may take it. It changes an exit code that
  every existing lane script and the cockpit's own lifecycle table
  read, it needs a new code (0 is also READY's), and it still records
  nothing about the PR. Observing first is what the brief asked for.
- **Recording the facts inside `bin/gsp` at each arm's exit.**
  Rejected by drafter (proposed). Every arm would need its own call and
  a `kill` of the lane's group would skip all of them — the exact
  failure the supervisor exists to survive (`scripts/launch:14-19`).

## 7. Risks and failure modes

One row per risk: what breaks, who or what notices, and the mitigation
or the decision that accepts it.

- **The `gh` call fails, hangs or is rate-limited.** Noticed by the
  record's own `unknown` grades. Mitigated: the record still lands, the
  bound in §5.7 caps the delay, and the lane is untouched (FR-009).
- **`DONE` is delayed by up to the bound.** Noticed by the operator's
  own wait, which is the only consumer. Mitigated by the 20-second
  default and by `GSP_OBSERVE=off`.
- **The supervisor is SIGKILLed between steps 1 and 3.** Nobody
  notices, and the status file holds `exit=` with no `DONE`. Accepted:
  that is the existing `orphaned` hole ENS-GSP-COCKPIT-001 §5.3 already
  names, and this unit neither widens nor closes it.
- **The outcome table is wrong for a command whose exit codes differ
  from `loop`'s.** Noticed when the record disagrees with the log.
  Mitigated by §5.3 keeping the raw `exit=` beside the derivation, so
  the reader can always see the evidence.
- **Two lanes end at the same second and both call `gh`.** Noticed in
  the rate limit, if anywhere. Accepted: one call per lane end is the
  brief's own budget, and a lock would make the observer able to delay
  a lane, which §5.7 forbids.
- **`$GSP_CACHE` is the wrong cache, so coverage is read against
  another project's rows.** Noticed as an uncovered PR that is not.
  Mitigated: the cache is read from the lane's own launch record, never
  from the supervisor's environment (FR-003).
- **The record is written and never read, and the trial decides
  nothing.** Noticed by nobody, which is why it is the one measurement
  §0.4 leaves to the owner: after four weeks, how many lane ends
  produced a record, how many outcomes were `budget-spent`, and how
  many PRs the coverage test flagged. `OD-GSP-OBS-001-004` holds that
  call open.

## 8. Functional requirements

| ID | Requirement |
|---|---|
| **FR-001** | The supervisor writes `exit=`, observes, then writes `DONE`. |
| **FR-002** | One record per lane end, mode 600, in the run directory. |
| **FR-003** | Every value is graded; the cache comes from the lane. |
| **FR-004** | The outcome follows §5.3's table, raw code kept beside it. |
| **FR-005** | At most one `gh` call, `pr list`, for the lane's repo. |
| **FR-006** | An open PR with no case file and no receipt is flagged. |
| **FR-007** | A flagged PR number is written once, not per lane end. |
| **FR-008** | A reused tag clears the previous run's record. |
| **FR-009** | No failure of this unit changes or stops the lane. |
| **FR-010** | `GSP_OBSERVE` and `GSP_OBSERVE_TIMEOUT`, documented. |
| **FR-011** | No existing report or state file changes a byte. |
| **FR-012** | Delivery is ENS-GSP-OWNER-001 FR-017's one primitive. |
| **FR-013** | It reads: no merge, push, comment, edit or launch. |
| **FR-014** | SKILL-001 FR-014's amendment, and the PR order. |
| **FR-015** | `checks_of` folds a legacy commit-status entry before counting. |
| **FR-016** | `checks_of` also returns a pending count. |

**FR-001.** `scripts/launch`'s supervisor MUST append the
`exit=<rc>[ SIG<name>]` line, then call the observer, then append the
`DONE` line, in that order, so the lane's outcome is recorded before
the observer runs and `DONE` remains the last line and the only
completion condition.
*Acceptance:* `tests/observe` asserts the status file ends
`exit=<rc>` then `DONE`, and that a lane whose observer is a shim that
writes nothing still holds both lines in that order.

**FR-002.** The observer MUST write exactly one `observed.json` per
lane end, mode 600, in that lane's own run directory, holding §5.2's
fields and a schema version.
*Acceptance:* `tests/observe` asserts one file, its mode, its schema
version and each §5.2 field present.

**FR-003.** Every value in the record MUST carry one of
ENS-GSP-COCKPIT-001 §5.7's three grades, and a value with no source on
disk MUST read `unknown`. `$GSP_CACHE` MUST be read from the lane's own
launch record, never from the supervisor's environment.
*Acceptance:* a fixture with no launch record grades every field from
it `unknown`; a fixture whose record names a different cache reads
coverage from that cache.

**FR-004.** The `outcome` MUST be derived by §5.3's table in its
stated order, and the record MUST keep the raw `exit=` value beside it.
*Acceptance:* `tests/observe` asserts one fixture per row, including
`exit=0` with no ack giving `budget-spent` and `exit=0` with an ack at
the current head giving `ready`.

**FR-005.** The observer MUST make at most one `gh` call per lane end,
a `gh pr list` for the repository the lane's own launch record names,
and MUST make no other network call.
*Acceptance:* a `gh` shim counts calls: one for a lane with a
reachable repo, zero when `GSP_OBSERVE=off`, and never two.

**FR-006.** An open pull request with neither
`$GSP_CACHE/case/pr<N>.json` nor `$GSP_CACHE/build-pr<N>.receipt` MUST
be recorded as uncovered, from the same response FR-005 already has.
*Acceptance:* a fixture with three open PRs, one having only a case
file, one only a receipt and one neither, flags exactly the third.

**FR-007.** An uncovered PR number MUST be appended to
`$GSP_CACHE/observe/uncovered.log` the first time it is seen and never
again, so one PR is flagged once however many lanes end after it.
*Acceptance:* two lane ends with the same uncovered PR append one line;
a second uncovered number appends a second.

**FR-008.** Starting a lane on a tag that already has a run directory
MUST clear that directory's `observed.json` before the lane runs,
beside the `pid` and `launch.json` already cleared.
*Acceptance:* `tests/observe` asserts a reused tag's directory holds no
previous `observed.json` once the new lane has started.

**FR-009.** A non-zero exit, a crash, a missing helper, an unreadable
file, a `gh` failure or a run past `GSP_OBSERVE_TIMEOUT` MUST NOT
change the status file's `exit=` line, prevent the `DONE` line, or
alter the lane's own exit status.
*Acceptance:* shims that exit 1, that are absent, and that sleep past
the bound each leave `exit=7`/`DONE` intact and the lane's status
unchanged.

**FR-010.** `GSP_OBSERVE` (default on) and `GSP_OBSERVE_TIMEOUT`
(default 20) MUST be the only two variables this unit adds, documented
with their defaults in `gsp --help`'s `Env:` block in the form that
block already uses.
*Acceptance:* `tests/observe` asserts both names and defaults in
`gsp --help`, and that no third `GSP_*` name is introduced.

**FR-011.** `gsp status`, `gsp cockpit`, `gsp receipts`, `gsp case`,
`gsp waiting`, `gsp usage` and `gsp state write` MUST print
byte-identically with a record present and absent, and no file this
unit reads may gain a field.
*Acceptance:* `tests/observe` diffs each command's output over one
fixture tree with and without `observed.json`, and asserts no
difference.

**FR-012.** Delivery MUST be ENS-GSP-OWNER-001 FR-017's
`GSP_NOTIFY_HOOK` and nothing else: no channel, broker or message
format of this unit's own, at most one fire per lane end, after the
`DONE` line, and a failure that never blocks. Where that primitive is
not on the base branch, the observer MUST send nothing.
*Acceptance:* with the primitive absent, nothing is sent and the record
still lands; with a shim hook, exactly one fire per lane end.

**FR-013.** The implementation MUST contain no `gh pr merge`,
`gh pr review`, `gh pr comment`, `gh pr edit`, `gh pr close`,
`gh api -X`, `git push` or `git merge`, MUST NOT invoke
`scripts/launch`, and MUST make no `gh` call other than FR-005's.
*Acceptance:* `tests/observe` greps `libexec/gsp-observe` for each
forbidden form and for `launch`, and asserts the only `gh` invocation
is `pr list`.

**FR-014.** ENS-GSP-SKILL-001 FR-014 is amended by this PR to name
`observed.json` as the fourth file and FR-001's three-step append, and
the PR that changes `scripts/launch` MUST come after this one
(ENS-GSP-FREEZE-001 Guard 1). The new `libexec/gsp-observe` MUST have
one `install-manifest.txt` row, and no file under `skills/` may write
`gsp observe`, which is not a command name (ENS-GSP-SKILL-001 FR-019
check 1).
*Acceptance:* `tests/install` asserts the manifest row; `tests/skill`'s
existing drift guard asserts the two `GSP_*` names are read by the code
and that no `gsp observe` appears under `skills/`.

**FR-015.** `checks_of` MUST fold a rollup entry carrying neither
`conclusion` nor `status`, identified only by its own `state`, into
one of those fields before counting: `SUCCESS` to `conclusion:
SUCCESS`; `ERROR` or `FAILURE` to `conclusion: FAILURE`; `PENDING` or
`EXPECTED` to `status: QUEUED`. An entry carrying none of the three
stays `unknown`, as today.
*Acceptance:* `tests/observe` asserts a `state: SUCCESS` entry counts
under `conclusion: SUCCESS`; a `state: ERROR` and a `state: FAILURE`
entry each count under `conclusion: FAILURE`; a `state: PENDING` and a
`state: EXPECTED` entry each count under `status: QUEUED`.

**FR-016.** `checks_of` MUST also return `pending`: the count of
rollup entries holding no `conclusion` after the fold, so a reader can
tell a running check from a concluded one.
*Acceptance:* `tests/observe` asserts a rollup with one unresolved
`status: IN_PROGRESS` entry and one resolved `SUCCESS` entry returns
`pending: 1`; a rollup with a `state: PENDING` entry returns
`pending: 1` too, not `unknown`.
