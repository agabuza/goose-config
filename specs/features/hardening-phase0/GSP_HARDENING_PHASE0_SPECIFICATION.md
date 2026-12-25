# GSP Orchestrator Hardening — Phase 0: Stop the Bleeding

**Specification ID:** ENS-GSP-HARD-001
**Status:** Proposed — OD-GSP-HARD-001-001 is `accepted` (owner,
2026-10-20), OD-GSP-HARD-001-002 is `accepted` (owner, 2026-11-22) and
OD-GSP-HARD-001-003 is `accepted` (owner, by merge of PR #331) under
house rule H-07, so FR-027's gate is satisfied for every default these
records cover and implementation may begin once this specification
merges. FR-005's spec-author default is 3600 and its pr-fix default
is 5400, confirmed by OD-GSP-HARD-001-003, which supersedes
OD-GSP-HARD-001-001 for those two values alone; its spec-write
default stands at 2400 (OD-GSP-HARD-001-002) and its impl default at
5400 (OD-GSP-HARD-001-001), neither measured by issue #186 and so
neither touched by OD-GSP-HARD-001-003; every other FR-005 default
stands as OD-GSP-HARD-001-001 already confirmed it.
**Version:** 1.0.12

## 1. Purpose

`bin/gsp` orchestrates the reviewer/fixer/author loop over `goose run`. The
retrospective for 2026-09-23..30 (issues #16-#24, epic #48) found that the
loop's cost is dominated by missing guardrails, not by model quality: spent
providers retried as if healthy, unbounded `goose run` streams, an unused
global turn cap, dead auto-compaction, a stranded outbox, a re-entrant
READY loop, gate incidents written before the baseline diff, a retro that
runs but never writes, and a one-way config sync that can revert merged
work. Phase 0 closes each of these with a deterministic, locally-testable
behaviour change.

## 2. Evidence

- #16: PR #210 lost ~6h to DashScope rungs already reporting "1-month quota
  exhausted, resets 10-05 16:00 UTC"; Terra spec-author hit quota 21x in 4h.
- #17: a quota-killed `goose run` stream hangs for ~3h with no wall clock.
- #18: the only turn cap is `GOOSE_MAX_TURNS=150` (config.yaml:109); Spec
  Author's own budget is "at most 12 reads", median 28 turns, max 150.
- #19: `GOOSE_AUTO_COMPACT_THRESHOLD: 0.6` (config.yaml:95) is relative to
  a 400K-1M window; 0 compactions fired across 8,598 turns.
- #20: completed reviews strand in `$GSP_CACHE/outbox` for days.
- #21: `specloop`/`loop` re-entered after READY restart at round 0, because
  a READY verdict deletes the checkpoint (bin/gsp:3497) instead of marking
  it.
- #22: `run_gates` (bin/gsp:1382) writes its incident at line 1404, before
  the baseline diff at line 1411 has run; 40/47 "fail" incidents were the
  unchanged baseline.
- #23: retro runs 113x/week and writes nothing (`GSP_RETRO` defaults to
  `1` at bin/gsp:1532, but nothing checks the summary it produces).
- #24: `sync-goose-config` only copies installed -> repo (sync-goose-config
  lines 27-56); a stale local install would revert merged PR #15 on the
  next sync.
- #160: `gsp status` exits 1 at the first open PR with no local worktree
  instead of listing every open PR. At bin/gsp:4856,
  `w=$(worktree_for_pr "$n" 2>/dev/null || echo '(no worktree)')` places
  the `|| echo` fallback *inside* the command substitution. `worktree_for_pr`
  (bin/gsp:3936) calls `die` (bin/gsp:161) when no worktree matches, and
  `die` calls `exit 1`, which terminates the substitution's subshell
  outright before that subshell's own `||` can run. The assignment `w=...`
  therefore fails with the subshell's exit 1, unguarded by any fallback,
  and `set -e` (bin/gsp:8) ends the command there, truncating the listing
  after the first worktree-less PR.
- #165: `gsp define` for issue #45 was killed at 600s with nothing
  written, because `spec-write` had no FR-005 default of its own and
  fell to the "every other recipe" 600; with
  `GSP_TIMEOUT_SPEC_WRITE=2400` set, the writer finished, committed and
  opened PR #164, then was reported as hung (see the note under
  FR-005/FR-006).
- #175, #209 item 2: a finished writer whose stream stayed open was
  reported hung and re-run on the next rung; a real timeout's own
  message named only the configured budget, not what was measured, so
  an early exit 137 read the same as a full-budget one.
- #180: `specloop` after a manual `specpr` re-fixed findings already
  fixed, because nothing compared the branch head against the last
  reviewed head. (#179, `specloop`'s missing `--round-cap` pair, is
  ENS-GSP-CONT-001's to fix — FR-015 names it there.)
- #186: measured p90 `goose run` wall-clock lengths of about 56
  minutes for pr-fix and 41 minutes for spec-author ran past FR-005's
  then-current defaults (2400s, 1200s); 32 timeouts in one month cost
  24.4 model-hours, each a writer killed at its limit and re-run from
  the start on the next rung.
- #295: a `pr-review`/`spec-review`/`spec-verify` call killed at its
  wall clock after it had already written a complete verdict was
  discarded and re-run on the next rung, for want of a check FR-006's
  push promotion never extended to the `verdict` post-condition kind:
  8 of 11 reviewer attempts on one pull request ended this way, each
  1500 to 2700 seconds. The same run also filtered a named
  same-vendor fallback rung; why is not established here, and this
  document does not address it.
- M4 (owner ADOPT, 2026-12-16, orchestrator landscape review): the
  circuit FR-001/FR-002 built only fires on `quota`. spec-verify pays
  for two failed Codex rungs on every call it makes, and the granite
  retro rung failed 754 times out of 754 on the storefront — neither
  rung's own repeated failure is ever persisted, so both are retried
  in full on every subsequent call.

## 3. Scope

In scope: `bin/gsp`, `config.yaml`, `sync-goose-config`, and any new file
under `libexec/` needed to hold the data-structure logic these
requirements imply, plus tests under `tests/`. This repository has no
pnpm/Node project; the gate for every change here is `bash tests/run`, not
`gsp gates` (that command targets the separate `GSP_MAIN` checkout and
does not apply to this repo's own code). Out of scope:
`agabuza/ensans-storefront` and ENS-WORKFLOW-001, which this unit
references but does not modify.

## 4. Requirements

Each row below is a short label; the full requirement and its acceptance
criterion (checkable by `bash tests/run`, no network, no model call)
follow immediately as prose.

### 4.1 Provider circuit breaker

| ID | Requirement |
|---|---|
| **FR-001** | Persist quota state with a parsed reset time. |
| **FR-002** | Exponential cooldown (15m/1h/4h) with no reset time. |
| **FR-003** | Skip a cooling-down rung; log `skip-cooldown`. |
| **FR-004** | `gsp probe` shows/clears persisted circuit state. |
| **FR-029** | Escalating cooldown for every failure class, not quota alone. |
| **FR-030** | A half-open trial after cooldown; success clears it. |
| **FR-031** | A parsed quota reset time outranks the generic breaker. |
| **FR-032** | `gsp probe lint` refuses a rung-0 pin already in a bad streak. |
| **FR-033** | A lone pinned rung's open circuit stops the lane, named. |

**FR-001.** On a `quota` classification, `goose_run` persists an entry for
`<provider>/<model>` under `$GSP_CACHE/providers.json`, recording the
reset time parsed from the upstream text when one is present.
*Acceptance:* seed a quota error string containing a parseable reset time
(e.g. "resets 10-05 16:00 UTC"); a `record_quota`-style helper writes
`{"<provider>/<model>": {"until": "<ISO8601>", "source": "reset"}}`; a
test parses `providers.json` with `python3 -c` and asserts the key and
`source: reset`.

**FR-002.** When no reset time can be parsed, the same rung's cooldown
escalates per consecutive failure: 15 minutes, then 1 hour, then 4 hours,
capped at 4 hours.
*Acceptance:* call the cooldown helper three times for one rung with no
reset time given, mocking `date +%s` to a fixed epoch; assert the
recorded `until` values are `now+900s`, `now+3600s`, `now+14400s` in
turn, and a fourth call stays at `now+14400s`.

**FR-003.** Before attempting a rung, `goose_run` checks
`providers.json`; a rung whose `until` is still in the future is skipped
with zero `goose run` invocations, and a line is appended to
`fallback.log` classified `skip-cooldown`.
*Acceptance:* seed `providers.json` with a future `until` for the only
rung in a fake ladder; put a `goose` shim earlier on `PATH` that touches
a sentinel file if invoked; call `goose_run`; assert the sentinel was
never created and the last `fallback.log` line reads `skip-cooldown`.

**FR-004.** `gsp probe` shows each rung's persisted circuit state next to
its live status; `gsp probe clear [<provider> <model>|--all]` removes
matching entries from `providers.json`.
*Acceptance:* seed a cooldown entry, shim `goose`/`gh` for an instant
local probe, run `gsp probe`, and grep its output for the cooldown
marker; run `gsp probe clear --all` and assert `providers.json` is empty
or absent.

**FR-029.** A classification of `transient`, `fail`, `context`,
`auth` or `timeout` for `<provider>/<model>` calls the same recording
helper `record_quota` already calls, naming the classification in an
added `class` field on that rung's `providers.json` entry, and
reusing FR-002's escalating cooldown (15m/1h/4h, capped) unchanged
for every class. The helper is called with an empty upstream-text
argument for every class other than `quota`: only a quota refusal
states a reset (FR-001), and the reset parser matches a bare ISO
timestamp anywhere in the text it is handed, so any other class's
captured output would be read as a reset that FR-031 then makes
outrank the generic breaker. A class whose arm retries the same rung
inside one call (`transient`) records once, after the last same-rung
retry has failed — never once per attempt: one upstream episode is
one consecutive failure, not `GSP_RETRIES`+1 of them. FR-003's
skip-check and `skip-cooldown` log line apply to every class's
`until` exactly as they already do for quota's. The count is the
rung's, not the class's: a failure of any writing class increments
the one consecutive-failure count on that rung's entry and overwrites
its `class` field with the latest classification. A classification of
`ok` clears the whole entry, as FR-002's reset already does. `local`
(ENS-GSP-LADR-001 FR-011/FR-012), `action_limit` and `empty`
(ENS-GSP-TELE-001 FR-024, which already states it) MUST NOT write the
circuit: both are gsp's own stop, not a verdict about the provider —
§6.5's reasoning for excusing `local` already covers `action_limit`
the same way. An independence-skip drop (ENS-GSP-INDEP-001 FR-012)
still writes only its own `skip-independence` row, never the circuit.
*Acceptance:* call the recording helper three times for one rung
classified `fail` with no reset text, mocking `date +%s` to a fixed
epoch; assert `until` values of `now+900s`, `now+3600s`,
`now+14400s` in turn, each entry recording `class: fail`. Seed that
entry's `until` in the future; put a `goose` shim that touches a
sentinel file if invoked; call `goose_run` for that rung; assert the
sentinel was never created and the last `fallback.log` line reads
`skip-cooldown`. Call the recorder again with a `local` or an
independence-skip classification for the same rung; assert
`providers.json` is unchanged by either call. Call the recorder for a
`fail` classification whose text contains a future ISO timestamp;
assert the entry reads `source: cooldown` and `until` is `now+900s`,
not the timestamp in the text. Stub a rung to classify `transient` on
every attempt with `GSP_RETRIES=2`; call `goose_run`; assert
`consecutive` is 1 and `until` is `now+900s`.

**FR-030.** Once a rung's `until` has passed, the next attempt is a
single half-open trial: exactly one rung attempt is let through —
the rung's whole attempt sequence, including the same-rung retries
`transient` already makes — before any further cooldown math runs. A
success resets that rung's consecutive-failure count to 0 (FR-029).
A failure escalates the cooldown to the step after the one that had
just expired, or holds at the 4h cap — never restarting at 15m.
*Acceptance:* seed a rung at consecutive-failure count 2 (its 1h
step already expired, `until` in the past); call `goose_run`;
assert the rung is attempted rather than skipped, and that no
`skip-cooldown` row is written for it. Stub that attempt to succeed:
assert the count is 0 and no `until` remains afterward. Repeat from
the same seed stubbed to fail: assert `until` now sits at the 4h
step, not back at 15m.

**FR-031.** A rung whose persisted entry carries a parsed quota
reset time (FR-001, `source: reset`) is governed by that `until`
alone. A failure of any other class for the same `<provider>/<model>`
while that reset-time entry is still in the future MUST NOT
overwrite its `until` or its `source` with the generic breaker's
escalation (FR-029). The failure leaves that entry untouched:
neither its `until`, its `source`, nor its consecutive-failure count
moves while the reset is in the future. Once the reset time passes, a
further failure escalates from the count that entry already
carries — never two cooldown clocks running on one entry at once.
*Acceptance:* seed a `source: reset` entry one hour in the future;
call the recording helper with a `fail` classification for the same
rung; assert the entry's `until` and `source` are unchanged
afterward.

**FR-032.** `gsp probe lint` exits non-zero, naming the rung, when
any role's rung-0 pinned `<provider>/<model>` has a persisted
consecutive-failure count (FR-029) at or above `GSP_CIRCUIT_FLOOR`
(default 3, overridable, named beside FR-002's cooldown steps in one
place). It refuses rather than warns: a warning would let the
pattern in the Evidence recur — the granite retro rung failed 754
times out of 754 while still being tried on every call — and this
command runs once, at profile-authoring time, outside any lane's
wall-clock budget, so refusing here costs a rerun of the command,
never a wasted lane. The count falls only through FR-030's success
or `gsp probe clear <provider> <model>` (FR-004). The refusal
therefore stands on a rung whose cooldown has already expired, and
the message names those two ways to clear it so the operator is not
left re-pinning a provider that has recovered.
*Acceptance:* seed a consecutive-failure count of 3 for a profile's
rung-0 pin; run `gsp probe lint`; assert a non-zero exit and that
the message names that provider/model. Seed a count of 2 for the
same pin; assert exit 0.

**FR-033.** When `GSP_NO_FALLBACK=1` and a role's ladder has exactly
one rung, and that rung's circuit (FR-001 or FR-029) is open at call
time, `goose_run`'s existing non-zero return for an exhausted ladder
MUST name that rung and its `until` instead of the ladder alone: a
lane stopped because the circuit parked its only rung reads
differently from one stopped because that rung was tried and failed.
The return code is unchanged; the message is what this requirement
adds.
*Acceptance:* configure a single-rung ladder for a role with
`GSP_NO_FALLBACK=1`; seed that rung's circuit open with a future
`until`; call `goose_run`; assert a non-zero exit and that the
printed message names the provider/model and the `until`, not a
quiet return.

### 4.2 Wall-clock budget

| ID | Requirement |
|---|---|
| **FR-005** | Wrap every `goose run` call in `timeout <budget>`. |
| **FR-006** | Classify exit 124/137 as `timeout`, unless already finished. |
| **FR-034** | A killed `verdict` role with a captured verdict is `ok`. |
| **FR-035** | `impl` gets `pr-fix`'s push post-condition promotion. |
| **FR-036** | A killed push role's unpushed commit is named, not pushed. |

**FR-005.** Every `goose run` invocation inside `goose_run`'s attempt
loop is wrapped in `timeout <seconds>`, where `<seconds>` is
`GSP_TIMEOUT_<ROLE>` if set, else a per-role default: spec-author 3600;
spec-review, spec-verify and spec-draft 1500; pr-review 1500; pr-fix
5400; spec-write 2400; impl 5400; every other recipe 600.

Note: the problem statement fixes the turn budgets (§4.3) and context
limits (§4.4) by number but leaves the wall-clock minutes themselves to
this specification. The seconds above began as a proposal derived from
the matching turn budgets, carried for confirmation rather than
presented as a dictated constant. The owner confirmed them on
2026-10-20 in `decisions/OD-GSP-HARD-001-001.md` (rendered into
`specs/state/decisions.md`), changing pr-fix alone from 1800 to 2400:
on 2026-10-19 two Opus pr-fix runs were killed at 1800 s while still
working, and the night run used `GSP_TIMEOUT_PR_FIX=2400` without a
timeout. The seconds above are now binding defaults, including
spec-write's (below).

spec-write's 2400 default is new in this version and is not covered by
OD-GSP-HARD-001-001. It is confirmed in
`decisions/OD-GSP-HARD-001-002.md` (status `accepted`, owner,
2026-11-22), on evidence dated 2026-11-19 (#165): `gsp define` for
issue #45 was killed at 600s with nothing written; with
`GSP_TIMEOUT_SPEC_WRITE=2400` set, the writer finished, committed and
opened PR #164. Implementing this one default passed the same FR-027
gate OD-GSP-HARD-001-001 passed through, applied again to this single
value.

Issue #186 later measured p90 `goose run` wall-clock lengths against
those defaults: about 56 minutes for pr-fix and 41 minutes for
spec-author, both past the seconds above, and 32 timeouts in one
month costing 24.4 model-hours — each a writer killed at its limit
and re-run from the start on the next rung.
`decisions/OD-GSP-HARD-001-003.md` (status `proposed`) raises
spec-author to 3600 and pr-fix to 5400, each still overridable by its
existing `GSP_TIMEOUT_<ROLE>` variable; spec-review, spec-verify,
spec-draft, pr-review and the 600-second catch-all are unchanged,
issue #186 having measured only pr-fix and spec-author. spec-write
(2400, OD-GSP-HARD-001-002) and impl (5400, OD-GSP-HARD-001-001) are
likewise unchanged: issue #186 did not measure either, and both wait
for their own timeout measurements before either default moves.
The owner delegated this call on 2026-12-23 ("make the necessary
decisions without waiting on me") and reviews it at this
specification's own merge, which is what accepts the record under
house rule H-07 — the same FR-027 gate every other FR-005 default
already passed through, met here by the merge itself rather than a
separate confirming session.

Note (FR-005/FR-006): the same run that validated 2400 was then
reported as hung, because its `goose run` stream had finished its work
— committed, pushed, opened the PR — without closing its pipe; a caller
watching only for the stream to close cannot tell that apart from one
still running. `timeout` bounds wall-clock running time, not stream
closure, and this is a true gap between the two. FR-006's push
post-condition override (below) closes it: such a run now classifies
`ok`, "finished, stream left open", not `timeout` (issue #175).

*Acceptance:* a unit test resolves the timeout budget for each named
recipe and for an unnamed one, asserting the seconds above —
3600/1500/1500/1500/1500/5400/2400/5400/600 for spec-author,
spec-review, spec-verify, spec-draft, pr-review, pr-fix, spec-write,
impl and an unnamed recipe respectively; a second assertion sets
`GSP_TIMEOUT_IMPL=99` and confirms it overrides impl's default; a third
sets `GSP_TIMEOUT_SPEC_WRITE=99` and confirms it overrides spec-write's
default. The resolver is a pure function of recipe name and
environment.

**FR-006.** Exit 124 or 137 from that `timeout` is classified `timeout`
(new, distinct from `transient`/`fail`/`context`/`quota`/`auth`), is
recorded via `incident model ... timeout`, and moves `goose_run` to the
next rung without a same-rung retry. Exit 137 classifies `fail`,
naming the seconds measured, if over 5s early (#209 item 2); `push`
already met classifies `ok`, "finished, stream left open", no rung
step (#175). When both hold at once, `push` already met wins: the
run classifies `ok`, not `fail`.
*Acceptance:* A `goose` shim exits 124 then 0: rung 2 reached, no
retry, a `timeout` row logged. `st=137` at 2s of a 600s budget:
`fail`, naming 2s. `push` already at the writer's commit: `ok`,
"stream left open", no rung step. `st=137` at 2s of a 600s budget
with `push` already met: `ok`, "stream left open", no rung step,
not `fail`.

**FR-034.** FR-006's push promotion extends to the other
post-condition kind. When a call for a role whose `post_condition_for`
(bin/gsp:1932) returns `verdict` is classified `timeout`, or `fail` by
FR-006's early-137 arm (bin/gsp:1985-1990), the verdict post-condition
check that already gates an `ok` attempt (bin/gsp:3579-3592) runs
against that same capture before the kill's classification is
accepted: a `## Verdict` heading, or `VERDICT_LIB extract`
(libexec/gsp-verdict) finding a valid schema'd envelope. When it finds
one, the call is promoted to `ok`, logged "finished, stream left
open" (FR-006's own wording for the push case), and that envelope is
the verdict the caller uses downstream, exactly as an `ok` attempt's
own envelope already is. The ladder stops where it is - the same
tiebreak FR-006 already states for `push`. When it finds none, the
call stays `timeout`/`fail` precisely as today: no promotion, no
second check, no retry beyond what FR-006 already allows. "For the
head under review" names what the envelope is about, not a second ref
this adds: the schema (recipes/schemas/review-response.schema.json)
carries no sha for a comparison to be made against, the head is
whatever the recipe's own params already named for this call, and
none is added here. This is the kill side of FR-006's gap only;
detecting completion before the wall clock expires is unaddressed and
out of scope (issue #295).
*Acceptance:* a `goose` shim for a `verdict`-kind recipe prints a
complete, valid verdict - either a `## Verdict` heading or the
schema's JSON object - then sleeps past the configured budget;
`goose_run` kills it at 124 or 137; assert the row logs `ok`,
"finished, stream left open", and that the verdict used downstream
matches what the shim printed. A second fixture has the same shim
sleep past budget with only partial prose on stdout - no heading, no
valid JSON; assert the call stays `timeout`, exactly as before this
requirement.

**FR-035.** `post_condition_for` (bin/gsp:1932) adds `impl` to its
`push` case, beside `spec-author` and `pr-fix`; `impl`'s call sites
(bin/gsp:10649, :11511, :11681) each pass `--post-ref` naming the
branch the implementer is building, exactly as `pr-fix`'s call site
already does (bin/gsp:10052). FR-006's push promotion then applies to
`impl` unchanged: a killed call whose branch moved on origin is `ok`,
"finished, stream left open"; one whose branch did not move keeps the
class `classify_out` gave it. This supersedes ENS-GSP-LADR-001 FR-003's
listing of `impl` among the recipes `post_condition_for` returns
nothing for, and that specification's §7 non-goal deferring `impl`'s
post-condition as unscheduled future work; ENS-GSP-LADR-001 itself is
not amended by this document - this is the later specification's own
statement of where that deferral ends. Issue #175 is the evidence:
a finished implementer whose stream stayed open was reported as a hang
and re-run on the next rung, the same failure FR-006 already fixed for
spec-author and pr-fix.
*Acceptance:* seed a fixture branch; a `goose` shim commits, pushes,
then sleeps past the `impl` budget; call `goose_run impl --post-ref
<branch> ...`; assert the row logs `ok`, "finished, stream left
open", no rung step - the same assertion FR-006's own push fixture
already makes for pr-fix, now made for impl.

**FR-036.** When a `push`-kind call is killed (FR-006: exit 124, or
137 at or past budget) and the ref did not move - `head_of_checked`
(bin/gsp:6758) reads the same value before and after
(bin/gsp:3624-3641) - the worktree `goose_run` already runs inside for
every push-kind call (each caller `cd`s into it before invoking
`goose_run`: bin/gsp:10049 for pr-fix, bin/gsp:10648 for impl) is
checked for commits ahead of that ref. When its `HEAD` is not an
ancestor of, and differs from, `$post_before`, the call's incident
(`post_detail`, filed at bin/gsp:3708-3710) names that explicitly and
names `HEAD`'s abbreviated sha, instead of the generic "Ran into this
error" tail (bin/gsp:3722-3725) an unrelated kill already falls back
to. The class itself is unchanged by this requirement - still
whatever FR-006 already gave it, the ladder still steps to the next
rung - this only makes the incident say what was actually stranded.
`goose_run` MUST NOT push, create a branch, or otherwise write to
origin to resolve this: the commit stays exactly where the writer left
it, for a human or a later rung to pick up.
*Acceptance:* a `goose` shim commits once in the worktree, then sleeps
past the budget without pushing; call `goose_run` for a push-kind
recipe with `--post-ref` naming a branch whose origin ref predates
that commit; assert the call stays `timeout` (or `fail`, for an early
137) exactly as before this requirement, and that `incidents.log`'s
row for that attempt names the commit's abbreviated sha and that it
was never pushed; assert no `git push` ever ran (a `git` shim that
fails loudly if invoked with `push`).

### 4.3 Turn and tool-repetition budgets

| ID | Requirement |
|---|---|
| **FR-007** | Per-role `--max-turns`, env-overridable. |
| **FR-008** | `--max-tool-repetitions 3` on every call. |
| **FR-009** | `config.yaml` `GOOSE_MAX_TURNS` lowered to 80. |

**FR-007.** `goose_run` passes `--max-turns <N>` on every invocation:
spec-author 20; spec-review, spec-verify and spec-draft 25 (grouped, per
`ladder_for`'s existing case); pr-review 25; pr-fix 30; impl 60;
spec-write 40; spec-research 30; every other recipe 8. Each is
overridable via `GSP_MAX_TURNS_<ROLE>`.
The two authoring floors were added in v1.0.2. `spec-write` (behind
`gsp define`) and `spec-research` read the corpus and the code before
writing anything, and fell to the catch-all 8: on 2026-10-08 every
non-hanging rung of two `gsp define` runs hit Goose's action limit while
still reading, so the command could not produce a specification at all.
ENS-GSP-CALIB-001 cannot lift a role it has no history for, and a role
that never completes builds none. 40 is impl's 60 scaled to a single
document; 30 matches pr-fix, the nearest read-then-write role. Both are
floors that ENS-GSP-CALIB-001's calibration may raise.
*Acceptance:* a unit test resolves `--max-turns` for each named recipe
and for one unnamed recipe (e.g. `probe`), asserting
20/25/25/25/25/30/60/40/30/8 respectively; `GSP_MAX_TURNS_PR_FIX=99` is
asserted to override pr-fix's value.

**FR-008.** `goose_run` passes `--max-tool-repetitions 3` on every
invocation, overridable via `GSP_MAX_TOOL_REPETITIONS`.
*Acceptance:* grep `bin/gsp` for the `--max-tool-repetitions` argument
construction inside `goose_run`; a unit test asserts the default value
`3` and that `GSP_MAX_TOOL_REPETITIONS=5` overrides it.

**FR-009.** `config.yaml`'s top-level `GOOSE_MAX_TURNS` is lowered from
`150` to `80`.
*Acceptance:* `grep -qE '^GOOSE_MAX_TURNS: 80$' config.yaml` succeeds and
`grep -q 'GOOSE_MAX_TURNS: 150' config.yaml` fails.

### 4.4 Context-limit exports

| ID | Requirement |
|---|---|
| **FR-010** | Per-role `GOOSE_CONTEXT_LIMIT` export, env-overridable. |

**FR-010.** `goose_run` exports `GOOSE_CONTEXT_LIMIT` before invoking
`goose`: `96000` for the author/fixer roles (spec-author, pr-fix,
spec-write); `160000` for the reviewer/impl roles (spec-review,
spec-verify, pr-review, impl). Each is overridable via
`GSP_CONTEXT_LIMIT_<ROLE>`. Roles named in neither list get no export
from this requirement.
*Acceptance:* a unit test resolves the context limit for every role
named above, asserting 96000 or 160000 as listed, and asserts an unnamed
role (e.g. `retro`) yields no value; `GSP_CONTEXT_LIMIT_IMPL=50000` is
asserted to override impl's value.

### 4.5 Outbox integrity

| ID | Requirement |
|---|---|
| **FR-011** | Flush the outbox at command start, skip closed/merged. |
| **FR-012** | `gsp status` shows outbox count and oldest age. |
| **FR-013** | `gsp ready` refuses while its PR has an unflushed item. |

**FR-011.** At the start of any `gsp` command other than `gsp ready` that
can reach GitHub, if `gh_reachable` succeeds, the outbox is flushed
automatically, skipping any queued item whose PR is closed or merged and
replaying only to PRs still `OPEN`.
*Acceptance:* seed two outbox files for two fixture PR numbers; stub
`gh` to report one `OPEN` and one `MERGED`; stub the posting step; call
the startup-flush function directly; assert only the `OPEN` PR's file
was replayed/removed and the `MERGED` PR's file was not silently posted.

**FR-012.** `gsp status` additionally prints the outbox's item count and
the age of its oldest item.
*Acceptance:* seed two outbox files with distinct mtimes; stub `gh pr
list` to return no open PRs; run `gsp status`; grep its output for the
count (`2`) and an age figure derived from the older file's mtime.

**FR-013.** Before any outbox replay, `gsp ready <pr>` exits non-zero,
with no model call, when that PR has a pending outbox item. `gsp ready`
is exempt from FR-011's automatic replay.
*Acceptance:* seed `$GSP_CACHE/outbox/pr<N>-round1.md`; stub `gh`; run
`gsp ready <N>`; assert a non-zero exit and that the stub recording
`goose` invocations was never called.

### 4.6 READY checkpoint idempotency

| ID | Requirement |
|---|---|
| **FR-014** | Write a `ready_ack` (verdict + head sha) on READY. |
| **FR-015** | Same head re-entry exits 0 "already READY". |
| **FR-016** | `--reopen "<reason>"` clears it and posts the reason. |
| **FR-017** | A new head reopens the loop automatically, with a review. |

**FR-014.** On a READY verdict, `specloop`/`loop` persist a `ready_ack`
record — verdict and the branch head sha at that moment — instead of
unconditionally deleting the checkpoint.
*Acceptance:* with `goose`/`gh` stubbed so review returns READY, run
`specloop <pr>` against a fixture branch; assert a `ready_ack` file
exists afterward naming `READY` and the fixture's head sha.

**FR-015.** Re-invoking `specloop`/`loop` while the branch head still
equals the `ready_ack`'s recorded sha exits 0 immediately with "already
READY", with no review or author call.
*Acceptance:* seed a `ready_ack` at the fixture's current head sha; run
`specloop`/`loop` again with `goose`/`gh` stubbed to fail the test if
invoked; assert exit 0, the "already READY" message, and zero stub
calls.

**FR-016.** `--reopen "<reason>"` clears the `ready_ack`, posts the
given reason, then proceeds with normal looping.
*Acceptance:* seed a `ready_ack`; run with `--reopen "regression
found"` and a stubbed `gh pr comment`; assert the `ready_ack` file is
gone and the stub recorded a call whose body contains "regression
found".

**FR-017.** If the branch head has moved past the `ready_ack`'s recorded
sha, looping resumes automatically without `--reopen`. Resuming — with
or without a `ready_ack` — starts with a review, not old findings and
the author, when the PR's current head differs from the sha in the
last `<!-- gsp:reviewed round=... head=... -->` marker posted on it
(bin/gsp:9169; issue #180).
*Acceptance:* seed a `ready_ack` at an old sha, head moved: `specloop`
reviews, not "already READY". A PR whose head differs from its
`gsp:reviewed` marker, no `ready_ack`: review runs before any author
call. A matching marker: author runs, no prior review.

### 4.7 Gate-incident accuracy

| ID | Requirement |
|---|---|
| **FR-018** | Incident after the baseline diff: `baseline` or `fail`. |
| **FR-019** | No baseline cached: still `fail`, detail says so. |
| **FR-020** | `gsp incidents` worst-offenders excludes `baseline`. |

**FR-018.** `run_gates` computes the baseline diff before writing any
gate incident, when a cached baseline exists and the label is not
`baseline`. The incident result is `baseline` when the diff is empty,
else `fail` with detail `new-N: <first line of the diff>`.
*Acceptance:* seed `$GSP_CACHE/baseline.txt` and a fixture gate log
whose failing set matches it exactly; run `run_gates` against the
fixture; grep `incidents.log` for a `baseline` result, not `fail`. A
second fixture with one additional failing test asserts a `fail` row
whose detail matches `new-1: <that test name>`.

**FR-019.** When no cached baseline exists, `run_gates` still records
`fail`, with detail `no baseline cached`, preserving visibility until a
baseline is established.
*Acceptance:* with `$GSP_CACHE/baseline.txt` absent, run `run_gates`
against a fixture with a failing test; grep `incidents.log` for a `fail`
row whose detail contains `no baseline`.

**FR-020.** `gsp incidents summary` and `gsp incidents digest` exclude
rows whose result is `baseline` from their "worst offenders" / grouping
output.
*Acceptance:* seed `incidents.log` with `fail` and `baseline` rows
sharing a subject; run `gsp incidents summary`; assert `baseline` rows
are absent from "worst offenders" while `fail` rows still appear.

### 4.8 Retrospective discipline

| ID | Requirement |
|---|---|
| **FR-021** | `GSP_RETRO` defaults to `0` (opt-in). |
| **FR-022** | Empty/missing summary is an `incident retro empty`. |
| **FR-023** | The retro ledger is windowed by time on append. |

**FR-021.** `GSP_RETRO` defaults to `0`; the automatic per-command
retrospective fires only when the caller explicitly sets `GSP_RETRO=1`.
*Acceptance:* `grep -qE '\{GSP_RETRO:-0\}' bin/gsp` succeeds (the literal
default changed from `1`); run a stubbed command with `GSP_RETRO` unset
and assert no file appears under `$GSP_CACHE/retro/`.

**FR-022.** When `GSP_RETRO=1` and a retrospective completes but its
summary file is empty or missing, an incident is recorded: kind `retro`,
subject the label, result `empty`.
*Acceptance:* stub the retro recipe call to exit 0 without writing its
output file; run the retro path with `GSP_RETRO=1`; grep
`incidents.log` for a row with kind `retro` and result `empty`.

**FR-023.** The rolling ledger `$GSP_CACHE/retro/ledger.tsv` is windowed
by time: on append, rows older than `GSP_RETRO_LEDGER_DAYS` (default 30)
are dropped.
*Acceptance:* seed `ledger.tsv` with one row timestamped 40 days ago and
one timestamped now; invoke the append/prune step; assert the 40-day row
is gone and today's row remains.

### 4.9 Recipe sync integrity

| ID | Requirement |
|---|---|
| **FR-024** | `sync-goose-config --check`: non-zero on real drift. |
| **FR-025** | Add an install direction, repo -> `~/.config/goose`. |
| **FR-026** | `gsp` logs the recipe `version:` it ran. |

**FR-024.** `sync-goose-config --check` compares each installed recipe
against its repo counterpart and exits non-zero only when they differ
and the repo copy's `version:` is higher (semver-aware) than the
installed copy's.
*Acceptance:* build fixture "repo" and "installed" recipe directories
differing only in `version:` (repo `1.2.0`, installed `1.1.0`); run
`sync-goose-config --check` against them; assert non-zero exit. Repeat
with repo `1.0.0` / installed `1.1.0`; assert exit 0.

**FR-025.** `sync-goose-config` gains an install direction, repo ->
`~/.config/goose` (e.g. `--install`), alongside the existing installed
-> repo direction.
*Acceptance:* fixture repo with a recipe and an empty fixture
"installed" directory; run `sync-goose-config --install` with the
install path overridden to the fixture; assert the recipe now exists
there with matching content.

**FR-026.** `goose_run` logs the invoked recipe's `version:` field (read
from its YAML) on every call, alongside the existing recipe/rung/result
line.
*Acceptance:* seed a fixture recipe with `version: 9.9.9`; stub `goose`
to succeed immediately; invoke `goose_run` for that recipe; grep the
resulting `fallback.log`/run-ledger line for `9.9.9`.

### 4.10 Adoption blocker

| ID | Requirement |
|---|---|
| **FR-027** | Owner confirms FR-005 defaults before implementation. |

**FR-027.** Implementation of this specification MUST NOT begin until the
owner accepts OD-GSP-HARD-001-001, confirming, changing, or rejecting the
FR-005 timeout defaults; its proposed status blocks implementation until
that event. That event has happened: the owner accepted the record on
2026-10-20, keeping every proposed default except pr-fix, which becomes
2400. This gate is satisfied for every default OD-GSP-HARD-001-001
covers and no longer blocks implementing them.

OD-GSP-HARD-001-002 confirmed FR-005's spec-write default at 2400,
superseding OD-GSP-HARD-001-001 for that one value alone. The same gate
applied to it on its own: implementation of spec-write's 2400 default
MUST NOT begin until the owner accepts OD-GSP-HARD-001-002. The owner
accepted it on 2026-11-22, so that default is now clear to implement,
same as every other FR-005 default.

OD-GSP-HARD-001-003 raises FR-005's spec-author and pr-fix defaults
alone, superseding OD-GSP-HARD-001-001 for those two values alone; it
leaves spec-write's and impl's defaults exactly as
OD-GSP-HARD-001-002 and OD-GSP-HARD-001-001 already confirmed them.
Under house rule H-07 it takes effect at this pull request's merge,
and implementation of those two defaults MUST NOT begin until then.
*Acceptance:* before implementation begins, its author verifies that
`decisions/OD-GSP-HARD-001-001.md` reads `status: accepted` — the
register that `§8` named before ENS-GSP-CORPUS-001 FR-006 deleted it is
now `specs/state/decisions.md`, generated from that record. Verified
2026-10-20: the record reads `accepted`. Before implementing
spec-write's default specifically, the author also verifies
`decisions/OD-GSP-HARD-001-002.md` reads `status: accepted`. Verified
2026-11-22: the record reads `accepted`, so that step is clear too.
Before implementing spec-author's and pr-fix's raised defaults, the
author also verifies both that `decisions/OD-GSP-HARD-001-003.md`
reads `status: accepted` and that the pull request carrying it has
merged: the record is written `status: accepted` under H-07 in
anticipation of that merge (its own Acceptance section says so), but
the sentence above gates on the merge itself, not on the record's
status alone. This step clears once the pull request carrying
OD-GSP-HARD-001-003 — PR #331 — merges; it merged on 2026-12-24, so
this step is clear.

### 4.11 Status listing completeness

| ID | Requirement |
|---|---|
| **FR-028** | `gsp status` lists every open PR regardless of worktree. |

**FR-028.** `gsp status` lists every open PR, one block each, whether or
not a local worktree is checked out on its branch. A PR with no worktree
shows `worktree: (no worktree)` and the listing continues to the next
PR; the command exits 0. The fallback that produces `(no worktree)`
MUST guard the assignment itself, not sit inside `worktree_for_pr`'s own
command substitution, so that `die`'s `exit 1` cannot trip `set -e`
before the fallback runs.
*Acceptance:* a fixture git checkout and a stubbed `gh` listing two open
PRs, the first with no worktree and the second with one; `gsp status`
exits 0, shows `(no worktree)` for the first and the worktree path for
the second.

## 5. Non-goals

Phase 1/2 items (#25-#47) are explicitly out of scope: GitHub receipts,
owner-state labels, a model registry, JSON verdict schemas, a recipe
compiler, and a Python orchestration core. This unit makes no change to
ENS-WORKFLOW-001 or to `agabuza/ensans-storefront`. It performs no
provider/model re-selection beyond what FR-001 through FR-033 require —
existing ladders, rung order and vendor-balancing logic are unchanged,
and none of FR-029 through FR-033 changes a quota verdict (`ok`,
`soft`, `hard` or `unknown`; ENS-GSP-QUOTA-001 keeps those).
Reconciling the currently installed `~/.config/goose` against this repo
is an operational step to run after merge (via FR-024/FR-025), not part
of this code change.

## 6. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/run` (or a
   file it sources) that exercises the acceptance criterion stated
   above, using local shims for `goose` and `gh` — no network access, no
   live model call, no dependency on the real `$GSP_CACHE`.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML
   (`python3 -c "import yaml,sys; yaml.safe_load(open(sys.argv[1]))"`).
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to `main` except where a
   requirement explicitly adds a new executable script.
6. Every recipe touched by the implementing change has its `version:`
   bumped from the value on `main`.
7. The PR carries no secret, key or token, and `.gitignore` is unchanged
   or only extended, never narrowed.
8. The owner has reviewed and merged it (ENS-WORKFLOW-001 §5); this
   specification PR itself is never self-merged.

**History:** see specs/changes/, newest v1.0.12
