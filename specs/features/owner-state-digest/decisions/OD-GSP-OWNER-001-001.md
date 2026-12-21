id: OD-GSP-OWNER-001-001
title: The owner-state table, label names, wait clock and failure policy
status: accepted
decided_by: owner (2026-12-16, orchestrator landscape review)
date: 2026-10-09
scope: ENS-GSP-OWNER-001 §0.4, §5, §6, §9
supersedes: none
enforced_by: ENS-GSP-OWNER-001 FR-001, FR-006, FR-009
revisit_when: an amendment changes, amends or rejects any of A1-A6
---
**Owner decision, 2026-12-16: accepted, as answered in "Accepted
answers" below (A1-A6).** On the orchestrator landscape review of
2026-12-16 the owner decided ADOPT, accepting this record's drafted
answers as written. This supersedes the 2026-11-18 deprecation below,
kept as history (ENS-GSP-OWNER-001 §0.7 records why).

**Owner decision, 2026-11-18: deprecated, left unanswered.** The owner
retired ENS-GSP-OWNER-001 (its §0.7 records why). This status
superseded the text below it at the time, which records how the
record was drafted, not its standing then.

Issue #26 gives examples ("e.g. running / waiting-on-owner /
ready-to-merge"), not a settled policy. Six choices belong to the owner and
are deliberately unanswered in ENS-GSP-OWNER-001. Implementation is blocked
on all six.

1. **The predicate table.** Which conditions put an open PR in active
   work, in owner-waiting work, and in ready-for-owner-merge. State
   specifically whether each of a trailing ` - DECIDE` verdict
   (`bin/gsp:quota_lane_admit`), `NEEDS_FRONTIER`, an unresolved OWNER finding,
   an
   open case-file `decisions[]` entry, and an open named `OD-*`/`DEC-*`
   id makes a PR wait on the owner — and whether any of them alone is
   enough.
2. **The label names.** The exact GitHub label string per state. Only
   `gsp` sets or clears this set; labels outside it stay untouched
   (FR-005).
3. **The wait clock.** Which observable GitHub or case-file event starts
   the current wait, and what happens to a PR that leaves the
   owner-waiting state and later re-enters it. ENS-GSP-OWNER-001 FR-009
   assumes a new interval begins; confirm or change that.
4. **The failure policy.** When GitHub or the case file cannot be read,
   does the operation fail loudly, or does it leave existing managed
   labels unchanged and report the gap? FR-006 forbids guessing either
   way until this is settled.
5. **The eight-hour target.** Should issue #26's "median READY-to-merge
   under eight hours by week four" become a normative success measure? If
   so, fix its cohort, its start and end timestamps, and the source the
   measurement is read from. ENS-GSP-OWNER-001 §9 declines to invent them.
6. **CORPUS-001's counted acceptance.** Registering any new
   specification moves ENS-GSP-CORPUS-001's record count (15 → 17 here)
   and the corpus sha its `specs/state/*.md` carries. Should CORPUS-001
   FR-004/FR-008 keep stating `15` literally, with every new document
   editing `tests/corpus`, or be amended to a derived count? See
   ENS-GSP-OWNER-001 §8.

Answering these in the specification instead would turn review prose into
a workflow rule the owner never approved — the outcome ENS-GSP-CONT-001 §5
and ENS-GSP-AMEND-001 §0.4 both avoided by deferring to issue #26.

## Accepted answers

Drafted at the owner's request of 2026-10-20; accepted by the owner's
2026-12-16 ADOPT decision above (orchestrator landscape review). This
record and ENS-GSP-OWNER-001-ADOPT are both `accepted`. Implementation
of ENS-GSP-OWNER-001 §5.1, §6, §7 (FR-004-FR-006 excepted) and §10 may
begin once that specification's PR is merged (its §9 item 1).
FR-006's block on creating, setting or clearing an owner-state label
stays in force: OD-GSP-OWNER-001-002 (accepted on merge of PR #272,
H-07) narrows this ADOPT decision to the notification unit, and
A2/A4 below describe a design this revision does not release.

### A1 — the predicate table

Four state names. `unknown` is named here so that FR-003's unknown
result is inside the vocabulary FR-001 restricts the evaluator to.

| State | Rule (first match wins, in this order) |
|---|---|
| `waiting-on-owner` | any one of S1–S5 holds |
| `unknown` | none holds and any S1–S5 source is unreadable |
| `ready-for-owner-merge` | none holds, all readable, verdict READY |
| `active` | none holds, all readable, verdict `ISSUES: <n>` |

**S1 — a trailing ` - DECIDE` on the verdict line. Alone suffices.**
Read exactly as `is_decide` reads it: only the
`ISSUES: <n> ... - DECIDE` form counts (`bin/gsp`), and
`READY - DECIDE` is a READY, not a packet (`bin/gsp`,
`bin/gsp`).
*Reason:* that form is already the thing that halts every loop and
prints the owner's decision list (`bin/gsp:quota_sweep_gate`).

**S2 — `NEEDS_FRONTIER` as the verdict value. Alone suffices.**
Read from the JSON sidecar's `verdict` field through the shared enum
(`libexec/gsp-verdict`,
`recipes/schemas/review-response.schema.json`).
*Reason:* the recipe emits it only together with a decision packet the
tier cannot settle (`recipes/spec-author.yaml:parameters`), so it is an ask,
never progress. §2.1 recorded `recipes/schemas/` as absent; it exists
on `main` today, so this signal is readable now.

**S3 — an unresolved OWNER finding. Alone suffices.**
Every item in `gsp decide <pr>`'s `owner[]` array
(`libexec/gsp-decide:gather`), as printed at `bin/gsp:decide_packet`.
*Reason:* ENS-GSP-CONT-001 §5 gives an OWNER finding no resolution
mechanism at all, so its presence *is* the outstanding ask.

**S4 — an open case-file `decisions[]` entry. Alone suffices.**
Open means the entry's `last_seen` equals the newest reviewed round for
that PR (`case_rounds_done`, `bin/gsp:case_rounds_done`); an entry the newest
round stopped re-raising does not count.
*Reason:* the entry carries no `status` field and `unsettled()` returns
every one of them (`libexec/gsp-case:ingest_decisions`,
`libexec/gsp-case:apply_prior`), so
"present" alone could never clear — and `last_seen` is the field the
case file already keeps for exactly this question.

**S5 — an open named `OD-*`/`DEC-*` id. Alone suffices.**
The ids `decisions_for_body` finds in the PR body
(`bin/gsp:max_turns_floor`), open per `decision_is_open`
(`bin/gsp`), which delegates to gsp-spec-index's STATUS_MAP.
*Reason:* FR-010 forbids a second parser, and this is the same test
`gsp decide` already applies to the same ids (`bin/gsp:decision_is_open`).

Evidence sufficiency is **per conclusion, not global**: one observed
signal settles `waiting-on-owner` by itself, while
`ready-for-owner-merge` and `active` each require every S1–S5 source to
be readable *and* negative. So a missing case file still yields
`unknown` and never `active` or `ready` — FR-003 and its acceptance
fixture hold, that fixture carrying no positive signal.

*Testable as:* one fixture per table row plus one per signal, each
asserting the state and that no other signal was consulted after the
first match.

### A2 — the exact label strings

**Not released by OD-GSP-OWNER-001-002** (ENS-GSP-OWNER-001 §5.2,
§0.7); kept as the accepted design for whenever §5.2 is revived.

Three strings, and the managed set is exactly this literal list:

- `gsp:active`
- `gsp:waiting-on-owner`
- `gsp:ready-for-owner-merge`

`unknown` gets no label: under A4 an unknown PR is not reconciled at
all, so no fourth string is created and FR-004's "exactly one managed
label" never has to describe a guess.
*Reason:* the only label convention this repository already uses is
colon-prefixed — `sev:critical` (§1) and "P1, sev:high"
(`ENS-GSP-TELE-001:13-14`) — so `gsp:` reads the same way and claims a
namespace no issue label uses. The set is matched as a three-element
literal list, never as the `gsp:` prefix: a human-added
`gsp:needs-rebase` has to survive FR-005, and a prefix match would
delete it.

*Testable as:* a fixture PR carrying `gsp:needs-rebase` and two
unrelated labels keeps all three across a state change in either
direction.

### A3 — the wait clock

**Start event:** the GitHub timestamp of the *oldest still-unresolved*
wait signal on the PR, mapped per signal:

- S1, S2: `submitted_at` of the review that posted that verdict round.
- S3: `submitted_at` / `created_at` of the review or review comment the
  finding was gathered from.
- S4: the same timestamp for the round the entry's `first_round` names.
- S5: the PR's own `created_at`, a body edit carrying no per-id date.

The digest names which of `review.submitted_at`, `comment.created_at`
or `pr.created_at` it used, satisfying FR-009's "MUST be named in the
output".
*Reason:* `libexec/gsp-decide` already pages
`repos/<repo>/pulls/<pr>/reviews` and `.../comments`
(`libexec/gsp-decide:gh`, `libexec/gsp-decide:extract_default`) and both
payloads carry those
fields, so the clock costs no extra GitHub call and no new store
(FR-011). It needs one additive field — `raised_at` on `gsp-decide`'s
`owner[]` items (`libexec/gsp-decide:gather`) — which extends the
shared gatherer instead of adding a second parser (FR-010).

**Re-entry:** FR-009 as written is confirmed — a new interval begins —
and nothing has to be stored for it. Because the start is derived from
the oldest *still-unresolved* signal, a PR that cleared every signal
and later acquired a new one necessarily dates from the new signal.
Earlier intervals are unreachable by construction, which is what §4.2
asks for.

*Testable as:* fixtures with distinct starts, two identical starts, and
a cleared-then-re-raised signal, asserting order, age and the named
source.

### A4 — the failure policy

**Not released by OD-GSP-OWNER-001-002** (ENS-GSP-OWNER-001 §5.2,
§0.7); the label-write and exit-6 halves below are kept as the
accepted design for whenever §5.2 is revived, not as current scope.

**Recommended:** leave the managed labels unchanged, report the gap
loudly, exit non-zero.

Concretely, for a PR whose state is `unknown`: perform zero label
writes on it; print one line naming the PR and each unreadable source;
continue with the remaining PRs so one broken PR cannot hide the rest;
and exit 6 after every PR has been processed and named. `gsp waiting`
prints the same unknown block below its rows and takes the same exit.
*Reason:* `last_verdict` already refuses to invent a value "from a file
that isn't there" (`bin/gsp:_verdict_shape_block`), and this is that same
refusal
one layer up — a stale label is a silent wrong answer, an exit code is
a loud one. 6 collides with none of the codes already reserved: `die`
1 (`bin/gsp`), `gsp coverage` 2 (`bin/gsp:goose_run`), `decide_packet`
3 (`bin/gsp:state_columns`), the round cap 4 (`bin/gsp:goose_run`) and `die5` 5
(`bin/gsp`).

*Testable as:* a `gh`-unavailable fixture and a missing-case-file
fixture each name the PR and the missing source, write no label, still
process a second readable PR, and exit 6.

### A5 — the eight-hour target

**Recommended:** report it as an informational metric, not a normative
gate. No FR asserts it, no exit code depends on it, and §9's refusal to
make it normative stands.

- **Cohort:** PRs of `agabuza/goose-config` merged inside the reporting
  window that carry at least one READY verdict review. A PR closed
  unmerged, or merged with no READY review, is excluded and reported
  separately as `excluded=<n>` rather than dropped silently.
- **Start:** `submitted_at` of the earliest READY review not followed
  by a later non-READY verdict. `READY - DECIDE` counts as READY, as
  `verdict_is_ready` reads it (`bin/gsp:verdict_is_ready`).
- **End:** the PR's `merged_at`.
- **Source:** one
  `gh pr list --state merged --json number,mergedAt,reviews` call — the
  same call shape `state_queue` already uses for open PRs
  (`bin/gsp:_verdict_shape_block`). Nothing is written to disk (FR-011).
- **Report:** `gsp waiting --metrics` prints
  `median ready-to-merge: <h>h (n=<n>, excluded=<n>, window <a>..<b>)`.
  Eight hours appears only as text beside that number, never as a
  threshold any command fails on.

*Reason:* §9 declines to invent a cohort, clock and source because this
repository holds no baseline; computing them on demand *supplies* the
baseline, so the owner can later set a threshold from this repository's
own numbers instead of issue #26's estimate.

*Testable as:* a fixture of merged PRs with known review and merge
timestamps yields the stated median, n and excluded count, and the
command's exit code is unchanged whether the median is above or below
eight hours.

### A6 — CORPUS-001's counted acceptance

**Recommended:** a derived count. Amend ENS-GSP-CORPUS-001 FR-008 to
require `gsp-spec-index --root . check` to report a record count equal
to the number of `specs/**/decisions/*.md` files on disk, and not below
the migration floor of 15; and amend FR-004's acceptance to read "for
every record id" in place of "for all 15 ids". The literal `15`
survives only as that floor.
*Reason:* the test has already moved and the prose has not —
`tests/corpus` reads `[[ $nrec -ge 15 ]]` under the comment
"later specs add more", while FR-008 still says "0 register rows and 15
records" and the check reports 30 records over 16 docs today. A derived
count also retires §8's premise that registering any document must edit
`tests/corpus`; §8's "15 → 17" and "`tests/corpus` asserts it
literally" are both already stale, and an accepted A6 is what lets them
be corrected in one place.

Amending ENS-GSP-CORPUS-001 still needs its own change file and its own
version bump (FR-003). This record proposes the ruling, not the edit.

*Testable as:* `tests/corpus` asserts the reported count equals
`$(ls specs/**/decisions/*.md | wc -l)` and is `>= 15`, and the
assertion passes unchanged after a fixture record is added.
