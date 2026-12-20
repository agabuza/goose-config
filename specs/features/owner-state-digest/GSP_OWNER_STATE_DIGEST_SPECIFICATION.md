# GSP Owner State, the `gsp waiting` Digest and Owner Notification

**Specification ID:** ENS-GSP-OWNER-001
**Status:** `Proposed` — revived by the owner's ADOPT decision of
2026-12-16 (§0.7), superseding the 2026-11-18 retirement.
ENS-GSP-OWNER-001-ADOPT and OD-GSP-OWNER-001-001 are both `accepted`
(§0.6); implementation may begin once this specification merges.
**Version:** 1.0.9
**Map:** Derived owner states, gsp-managed PR labels, the cross-PR `gsp
waiting` digest, and owner notification (§10).
**History:** see specs/changes/, newest v1.0.9
**Owners:** agabuza (both §0.6 decisions; the merge gate)
**Governing and related specifications:** constitution H-01, H-02, H-05,
H-06; ENS-GSP-CORPUS-001 §4.1, §4.4, §4.6; ENS-GSP-CONT-001 FR-006;
ENS-GSP-VERD-001 FR-001; ENS-GSP-AMEND-001 §4.4 FR-011–FR-013;
ENS-GSP-HARD-001 FR-014 (`ready_ack`); ENS-GSP-SKEPTIC-001 FR-012 (the
per-head record); ENS-GSP-OBS-001 FR-012 (the lane-end observer's
send, this unit's fourth trigger) and §5.2 (the record's own field
set, which FR-017's lane-end clause now cites by name).

## 0. Scope notes and open questions

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their usual normative force. Every
normative requirement this document introduces is numbered in §7; no
sentence outside §7 creates an obligation that §7 does not repeat.

### 0.2 What this document owns

It owns one derived, read-only classification of each **open** pull
request in `agabuza/goose-config` — the *owner state* — one cross-PR
digest command, `gsp waiting`, and one read-only owner-notification
trigger (§10) over four owner-actionable signals: two of them this
unit's own owner states, one read from another accepted
specification, and one read from the lane-end observer's own record.
§5.2's projection of owner state onto a `gsp`-managed
GitHub label is specified but stays retired (§0.7); this revision
releases no label write. It owns no new workflow state, no new
verdict, no new persistent store beyond the one small dedup log §10
itself adds, and no merge behaviour.

### 0.3 Relationship to the specifications it reuses

- **ENS-GSP-AMEND-001 §4.4** owns `gsp decide <pr>` and, in FR-012, the
  shared definition of an *open* decision. This document reuses both and
  defines neither.
- **ENS-GSP-CONT-001 FR-006** owns the per-PR case file and its
  `decisions[]` array. This document reads it and adds no field to it.
  CONT-001 §5 says OWNER findings get no resolution mechanism there
  because "that full machine is issue #26"; this document is that unit,
  and it still adds no resolution mechanism — it observes only.
- **ENS-GSP-VERD-001 FR-001** owns the verdict enum. This document
  consumes verdict strings and adds none.
- **ENS-GSP-CORPUS-001** owns corpus layout; §8 below records what
  registering this document does to CORPUS-001's counted acceptance.
- **Constitution H-06** keeps storefront-workflow behaviour out of scope.
  Nothing here redefines ENS-WORKFLOW-001.
- **ENS-GSP-HARD-001 FR-014** owns `ready_ack` (verdict and head sha,
  written on READY). §10 reads it only as the event source for the
  `ready-for-owner-merge` trigger; FR-016 is the one dedup mechanism
  for every trigger (§7.5), not this record. This document defines
  neither `ready_ack`'s format nor its write path.
- **ENS-GSP-SKEPTIC-001 FR-012** owns the Skeptic's one-record-per-head.
  §10 reads it only as the event source for the `RECONSIDER` trigger,
  writes nothing to it, and does not dedup through it (§7.5).
- **ENS-GSP-OBS-001 FR-012** owns the lane-end observer's call into
  `GSP_NOTIFY_HOOK`. §10 names that call as FR-014's fourth trigger
  and defines no second channel, broker or message format for it.
  `OD-GSP-OBS-001-003` delegated the call of which PR names this
  trigger to whichever of this PR and the observer's implementing PR
  landed second; the observer's PR (#279/#283) landed first, so this
  amendment is this PR's to make, and that record's `revisit_when` is
  met once this PR merges. This document does not edit ENS-GSP-OBS-001.

### 0.4 Open questions — the adoption gate

Issue #26 supplies *examples* ("e.g. running / waiting-on-owner /
ready-to-merge"), not a settled mapping. Six choices are the owner's and
are deliberately **not** answered here. All six are recorded, unanswered,
in `decisions/OD-GSP-OWNER-001-001.md`:

1. Which verdicts and case-file conditions put a PR in each state.
2. The exact managed label names.
3. Which observable event starts the current wait.
4. What happens when required evidence cannot be read.
5. Whether issue #26's "median READY-to-merge under eight hours" becomes
   a normative metric (discussed in §9).
6. Whether ENS-GSP-CORPUS-001 should keep its record count as a literal
   (discussed in §8).

`decisions/ENS-GSP-OWNER-001-ADOPT.md` is the adoption gate itself.
Neither silence, nor a label appearing, nor digest output is acceptance.

**Accepted, 2026-12-16.** The owner's ADOPT decision of 2026-12-16
(§0.7) accepts OD-GSP-OWNER-001-001's six questions as answered by its
"Accepted answers" section (drafted 2026-10-20, A1–A6), and accepts
ENS-GSP-OWNER-001-ADOPT. Both §0.6 records now read `accepted`.
Implementation of §5.1, §6, §7 (FR-004–FR-006 excepted) and §10 may
begin once this PR is merged; §5.2's label projection stays retired
(§0.7) and this revision does not lift FR-006's block on creating,
setting or clearing an owner-state label.

### 0.5 History

Kept as one file per version under `specs/changes/`
(ENS-GSP-CORPUS-001 FR-003). The v1.0.0 row ships with this document.

### 0.6 Decision records

| Record | Status | Decided by |
|---|---|---|
| OD-GSP-OWNER-001-001 | accepted | owner |
| ENS-GSP-OWNER-001-ADOPT | accepted | owner |
| OD-GSP-OWNER-001-002 | accepted | owner (by merge of PR #272) |

### 0.7 Retirement and revival

The owner retired this document on 2026-11-18, in session, without
adopting it. The reasons recorded with that decision:

- The waiting this unit was written for (issue #26, the 2026-09-23..30
  retrospective) is no longer the observed bottleneck in this
  repository: it had no open PR on 2026-11-18, work runs a handful of
  PRs at a time, and `gsp status`, `gsp decide <pr>` and the review
  verdicts already show what needs the owner at that scale.
- The unit is scoped to this repository only (§2.3), while the
  repository with the larger open-PR queue is the storefront.
- Its cost, a managed label set with its own GitHub writes, a new
  command, a new suite and an amendment to ENS-GSP-CORPUS-001, is not
  justified by evidence; §2.1 already records the premise as unmeasured.

Nothing above is amended for that decision's own sake: the retirement
text is kept as written, as history. On 2026-11-18 the owner also
recorded that any revival should be a new, smaller specification
rather than a reactivation of this one.

**Revival, 2026-12-16.** On the orchestrator landscape review of
2026-12-16 the owner decided ADOPT, naming this document by id and
directing the notification unit (§10) to be added here, superseding
the 2026-11-18 preference for a separate document: between two
statements by the owner on the same question, the later one stands
(constitution P-01 names the precedence among document *types*, a
separate claim). §9's eight-hour target and
ENS-GSP-CORPUS-001's counted-acceptance question (§8) are unaffected
and remain open on their own terms.

## 1. Executive decision

Issue #26 (sev:critical) reports that the largest calendar cost in the
2026-09-23..30 retrospective was waiting on the owner, and that `gsp`
cannot tell waiting from running. The decision taken here is the small
one: **add a projection, not a state machine.**

Owner state is *derived* on demand from two sources that already exist —
what GitHub currently reports for an open PR, and that PR's case file and
`gsp decide` output. It is surfaced two ways: a `gsp`-managed label on
the PR, and `gsp waiting`, one digest over every open PR, oldest wait
first. No new committed file, cache database or remote store is added,
because §2.1's evidence shows the two existing sources already carry every
input the digest needs.

What the states *are* is held for the owner (§0.4). Picking the predicate
table here would convert review prose into an unapproved workflow rule,
which is precisely the failure mode CONT-001 §5 and AMEND-001 §0.4 both
avoided by deferring to issue #26.

## 2. Problem and evidence

### 2.1 The requester's claims, checked against the code

**Confirmed — `gsp decide <pr>` exists and batches one PR's open owner
decisions.** It is a top-level command (`bin/gsp`), rejects a
missing argument with a usage line that calls itself local, free and
read-only (`bin/gsp`), delegates gathering to
`libexec/gsp-decide` (`bin/gsp`), and prints `nothing open for
#<pr>` when neither an OWNER finding nor an open named id remains
(`bin/gsp`). It is documented in the help text at
`bin/gsp`.

**Confirmed — owner decisions sit in review prose.** `libexec/gsp-decide`
gathers them from GitHub reviews, inline comments and PR comments
(`libexec/gsp-decide:owner_findings_in`) and writes proposed records into the local
cache (`libexec/gsp-decide:gather_skeptic`). Each record it writes is
named for the PR, the round and the finding label, so a label raised twice
keeps two records (`libexec/gsp-decide:gather_skeptic`).

**Confirmed — the case file already holds per-PR decisions.** One JSON
file per PR at `$GSP_CACHE/case/pr<N>.json` carries a `decisions[]` array
of `{id, first_round, last_seen, new_scope, question, where}`
(`libexec/gsp-case`), built deterministically from round files on
disk plus one `gh pr view --json comments` call
(`libexec/gsp-case`).

**Confirmed — `specs/state/decisions.md` lists proposed records.**
`state_decisions` renders the index register and sorts `open`/`proposed`
rows to the top (`bin/gsp:skeptic_fix_round`).

**Confirmed — nothing marks a PR as waiting on the owner, and nothing
lists every such PR.** `git grep` finds no `gsp waiting` command, no
owner-state label, and no `gh pr edit --add-label` call anywhere in
`bin/gsp`, `libexec/` or `recipes/`. The generated queue has columns for
number, title, branch, rounds, last verdict and receipt and no owner-state
column (`bin/gsp`). `libexec/gsp-case`'s own escalation output
states that "Nothing here is labelled or posted"
(`libexec/gsp-case:cmd_show`).

**Unchecked — the retrospective ranking.** The claim that waiting on the
owner was *the largest* calendar cost over 2026-09-23..30 is the premise
of the request and is accepted as the owner's own observation. The data
set is not committed in this repository, so this document does not restate
it as a measured fact. §9 keeps the related eight-hour target out of the
normative text for the same reason.

**Corrected — two of the named signals are not yet live.**
`READY - DECIDE`, `NOT READY - DECIDE` and `NEEDS_FRONTIER` are the
verdict enum of ENS-GSP-VERD-001 FR-001, which is `Proposed`: the
canonical schema file it specifies, `recipes/schemas/`, does not exist on
this branch. What `bin/gsp` recognises today is narrower — a trailing
` - DECIDE` on the verdict line (`bin/gsp:goose_run`) — and
`NEEDS_FRONTIER` appears only as recipe prose for the spec author
(`recipes/spec-author.yaml:parameters`, `recipes/spec-author.yaml:parameters`). FR-002 therefore requires the
derivation to read whatever the verdict line actually says and to treat an
unknown or absent verdict as missing evidence, never as "running".

### 2.2 This unit is the designated owner of the gap

Five sibling specifications defer exactly this feature to issue #26, so
this document fills a reserved slot rather than contesting one:

| Specification | Line | What it defers |
|---|---|---|
| ENS-GSP-HARD-001 | `:468` | owner-state labels, Phase 1/2 |
| ENS-GSP-CONT-001 | `:472` | "issue #26's owner-state machine" |
| ENS-GSP-CONT-001 | `:1129` | labels, digest, resolution workflow |
| ENS-GSP-PROV-001 | `:777` | labels, digest, GitHub status field |
| ENS-GSP-AMEND-001 | `:231` | "owner-state labels, issue #26" |
| ENS-GSP-AMEND-001 | `:602` | "No owner-state label of any kind" |

### 2.3 Constraints this unit accepted

- GitHub stays the review surface. A label is a projection, never a
  decision store.
- `gsp decide` already defines "open"; a second parser would be a second
  truth. FR-010 forbids one.
- The case file is cache, deterministic from data already on disk. An
  absent entry means *unknown*, not *nothing waiting* (FR-003).
- No new persistent store, absent evidence that the two existing sources
  cannot satisfy a numbered requirement. §2.1 found no such evidence.
- This repository only (constitution H-06).

### 2.4 Evidence for the notification unit (§10)

**Accepted as the owner's own observation, unmeasured.** The U1 brief
(2026-12-16) reports a READY specification PR once sitting 1.5 hours
overnight with nothing pushing its state. No committed data set backs
the figure, so §10 does not restate it as a measured baseline, the same
treatment §2.1 gives issue #26's own unmeasured claim.

## 3. Current implementation assessment

### 3.1 Inputs that already exist

`state_queue` lists the repository's open PRs with `gh pr list --state
open` and iterates them sorted by number, deterministically
(`bin/gsp:skeptic_fix_round`). `last_verdict` reads the first non-blank line after
`## Verdict` in the newest round file and returns nothing — explicitly
"never a value invented from a file that isn't there" — when no round has
been reviewed (`bin/gsp`). `gsp case <pr>` renders the case
file as text, `--json`, or `--prior` (`bin/gsp`). `gsp decide
<pr>` gathers the per-PR owner items (`bin/gsp:8142-8422`), and
`decision_is_open` delegates the open/closed question to the index's own
`state-is-open` (`bin/gsp:goose_run`).

Together these cover enumeration, verdict, case decisions and open-item
identification. Nothing else is needed, and nothing here is a database.

### 3.2 What is genuinely absent

`libexec/gsp-case` exposes only `build`, `show`, `prior`, `cap` and
`escalate` (`libexec/gsp-case`, `901-940`). `state_write` commits
the generated queue and decisions snapshots and no label state
(`bin/gsp:skeptic_fix_round`). So the label lifecycle, the owner-state
derivation and the cross-PR view must all be added deliberately. An
implementation MUST NOT present the existing generated queue as a waiting
digest; it is sorted by PR number and has no wait column.

## 4. Scope and non-goals

### 4.1 In scope

- One bounded owner-state derivation per GitHub-open PR of this repository.
- `gsp waiting`: one digest across open PRs, oldest wait first.
- One owner-notification trigger (§10) over the four signals §10
  names, with one configurable, off-by-default command-hook channel.
- Offline tests with GitHub and cache fixtures for derivation,
  ordering, missing evidence, and notification dedup.

A `gsp`-managed label set that converges to the derivation (§5.2) is
specified but stays retired by this revision (§0.2, §0.7): it is not
in scope until a future, evidence-backed revival of its own.

### 4.2 Non-goals

- Changing ENS-WORKFLOW-001, verdict semantics, or any reviewer recipe.
- Merging, enabling auto-merge, or accepting a decision for the owner.
- Two-way control from the phone, chat-platform integrations, or any
  second built-in delivery channel beyond the one command hook (§10).
- A scheduler, daily push, or newly committed database, for either the
  digest or the notification trigger (§10 fires from existing call
  sites only).
- Treating a missing cache entry as proof that nothing is waiting.
- Historical wait accounting. Only the *current* wait is in scope (FR-009).
- Writing, setting or clearing any owner-state label (§5.2,
  FR-004–FR-006); that projection stays retired (§0.7).

## 5. Owner state and the label projection

### 5.1 Derivation

For each PR GitHub reports open, the evaluator derives exactly one current
owner state from GitHub data plus that PR's case file and `gsp decide`
items. The accepted OD-GSP-OWNER-001-001 table is the only authority for
the predicates; it must distinguish at least active work, work waiting on
the owner, and work ready for the owner to merge. A derived state is an
observation of existing data, not a new ENS-WORKFLOW-001 state.

### 5.2 Label projection

**Retired, 2026-12-18 (Skeptic SLIMMER).** The 2026-12-16 ADOPT
decision named the notification unit (§10), not this projection;
§0.7's finding that a managed label set with its own GitHub writes is
unjustified by evidence stands, unamended, through this revision. The
design below is the accepted one (OD-GSP-OWNER-001-001 A2, A4), kept
for a future revival with its own evidence; FR-006 stays in force and
no implementation MUST create, set or clear a managed label until
that revival is accepted.

For a PR with sufficient evidence, `gsp` makes the managed label set on
that PR exactly match the accepted state-to-label mapping: it sets the one
label for the derived state and clears the others in the mapping. Only
`gsp` sets or clears a label in that set. Labels outside the set are never
touched. A label is output, so it is never read back as derivation input.

### 5.3 Insufficient evidence

When required evidence cannot be read, the affected PR and the missing
source are reported distinctly. No state is guessed. Whether the operation
fails or leaves existing managed labels untouched is OD-GSP-OWNER-001-001
question 4; no implementation may pick one before that record is accepted.

## 6. The `gsp waiting` digest

`gsp waiting` examines all and only the PRs GitHub currently reports open
for this repository, emits one row per PR whose derived state is the
owner-wait state, orders those rows by the start of the current wait
(oldest first, PR number ascending as the tie-break), and states the
timestamp source it used. Each row carries the PR number, the wait
age, every still-open decision id `gsp decide <pr>` identifies, and a
one-line ask drawn from the same evidence — or an explicit "none
recorded" where the evidence yields none. §5.2's managed label stays
retired (§0.7), so no row names one; a row's state is
`waiting-on-owner` by construction, since that is the only state this
digest ever lists. The command is local and free: no model call, no
write to any PR, no merge. It reads GitHub and the existing cache
because those are its evidence.

## 7. Functional requirements

### 7.1 Owner-state derivation

| ID | Requirement |
|---|---|
| **FR-001** | One state per open PR, from the accepted table only. |
| **FR-002** | Verdict read as written; unknown verdict is missing evidence. |
| **FR-003** | A missing case file is `unknown`, never `running`. |

**FR-001.** For every PR `gh pr list --state open` returns for the
configured repository, the evaluator MUST produce exactly one owner state,
drawn only from the vocabulary the accepted OD-GSP-OWNER-001-001 table
names. It MUST NOT emit a state outside that vocabulary and MUST NOT alter
any ENS-WORKFLOW-001 verdict, gate or round count.
*Acceptance:* a fixture corpus of open PRs covering every row of the
accepted table yields the expected state for each, and an added row
requires no change outside the table.

**FR-002.** The derivation MUST read the verdict from the newest round
file the way `last_verdict` does (`bin/gsp:last_verdict`) and MUST treat an
absent verdict, or a verdict string the accepted table does not name, as
missing evidence under FR-006 — not as active work. It MUST NOT depend on
`recipes/schemas/`, which ENS-GSP-VERD-001 FR-001 specifies but which does
not exist yet.
*Acceptance:* fixtures with no round file, an empty verdict line, a
` - DECIDE` suffix, and an unrecognised verdict string each produce the
documented result and none produces the active-work state.

**FR-003.** An absent or unreadable `$GSP_CACHE/case/pr<N>.json` MUST be
reported as unknown for that PR. It MUST NOT be read as evidence that the
PR has no owner work outstanding.
*Acceptance:* a fixture with an open PR and no case file is reported
unknown and appears in neither a `running` nor a `ready` result.

### 7.2 The managed label

**Retired, 2026-12-18** (§5.2) — kept as the accepted design; not
released by this revision. FR-004–FR-006 bind nothing until §5.2 is
revived with its own evidence.

| ID | Requirement |
|---|---|
| **FR-004** | Managed labels converge; the set is idempotent. |
| **FR-005** | Unmanaged labels are never touched. |
| **FR-006** | Insufficient evidence never produces a guessed label. |

**FR-004.** Reconciling a PR MUST leave exactly the one managed label for
its derived state present and every other managed label absent. Running
reconciliation twice MUST produce no second GitHub write and no different
end state. Only `gsp` may set or clear a label in the managed set.
*Acceptance:* label fixtures covering no managed label, the wrong managed
label, two managed labels at once, and the correct one already present;
the last performs no write.

**FR-005.** Any label on the PR that the accepted mapping does not name
MUST survive reconciliation unchanged.
*Acceptance:* a fixture PR carrying two unrelated labels keeps both across
a state change in either direction.

**FR-006.** When FR-002 or FR-003 reports missing evidence, the
implementation MUST follow the policy OD-GSP-OWNER-001-001 question 4
selects, MUST NOT infer a state, and MUST report the affected PR and the
missing source distinctly (§5.3). Until that record is accepted, no
implementation may create, set or clear an owner-state label at all.
*Acceptance:* a `gh`-unavailable fixture and a missing-case-file fixture
each take the accepted branch and name the PR and the missing source, and
a stub asserts no label write occurs on either path.

### 7.3 `gsp waiting`

| ID | Requirement |
|---|---|
| **FR-007** | Exactly the open PRs, exactly the owner-wait rows. |
| **FR-008** | Each row carries id, age, open ids, and one ask; never a label. |
| **FR-009** | Oldest current wait first; PR number breaks ties. |

**FR-007.** `gsp waiting` MUST enumerate the open PRs once, via the same
`gh pr list --state open` call shape `state_queue` uses
(`bin/gsp:skeptic_resolve`), and MUST emit a row for a PR if and only if its
derived state is the owner-wait state. A closed or draft-excluded PR MUST
NOT appear.
*Acceptance:* a fixture list mixing waiting, running, ready and closed PRs
yields rows for the waiting ones only, from one enumeration call.

**FR-008.** Every row MUST carry the PR number, the age of the current
wait, every still-open decision id that `gsp decide <pr>` identifies,
and one line stating what the owner is being asked. It MUST NOT name
a managed label: §5.2 stays retired, and FR-004–FR-006 govern a label
this revision does not release. Where the evidence yields no id or no
ask, the row MUST say so explicitly rather than supply a plausible
one.
*Acceptance:* a fixture PR with two open ids lists both; a fixture PR with
an OWNER finding but no named id renders the explicit no-id text; a
fixture asserts no row ever prints a label string.

**FR-009.** Rows MUST be ordered by the start of the current uninterrupted
wait, oldest first, with ascending PR number as the deterministic
tie-break. The timestamp source MUST be the one
OD-GSP-OWNER-001-001 question 3 selects, observable from GitHub or the
case file, and MUST be named in the output. A PR that leaves the owner-wait
state and re-enters it starts a new wait; accumulated historical wait is
out of scope (§4.2).
*Acceptance:* fixtures with distinct wait starts, with two identical wait
starts, and with a PR that left and re-entered the state each produce the
specified order and age.

### 7.4 Boundaries

| ID | Requirement |
|---|---|
| **FR-010** | Reuse `gsp decide`'s open-item logic; add no second parser. |
| **FR-011** | No new persistent store. |
| **FR-012** | Read-only and this repository only. |

**FR-010.** The implementation MUST obtain open owner items by calling or
sharing `libexec/gsp-decide` and the shared open-state test
`decision_is_open` uses (`bin/gsp:decision_is_open`), as ENS-GSP-AMEND-001 FR-012
defines it. It MUST NOT add a second parser of review prose and MUST NOT
hard-code its own list of decision states.
*Acceptance:* a review check fails if a new prose parser or a literal
state list appears; a fixture proves both commands report the same open
ids for the same PR.

**FR-011.** The implementation MUST NOT add a committed file, cache
database or remote store for owner state, labels, wait starts or digest
ordering. Derived values are computed per invocation from GitHub and the
existing case file. A later proposal to add a store requires new evidence
and its own accepted decision.
*Acceptance:* the test asserts the set of paths written under `$GSP_CACHE`
is unchanged from before the feature, and that `git status` after a
`gsp waiting` run is clean.

**FR-012.** `gsp waiting` and label reconciliation MUST make no model
call, post no comment or review, create no decision, and never merge or
enable auto-merge. They MUST operate only on the configured repository and
MUST leave every storefront-workflow file untouched (constitution H-06).
*Acceptance:* `goose` and the merge, auto-merge, comment and review `gh`
subcommands are stubbed to fail if invoked, as `tests/corpus` already
stubs `gh` and `goose`; the suite passes with those stubs in place.

### 7.5 Owner notification (§10)

| ID | Requirement |
|---|---|
| **FR-013** | At most one send per `(PR, trigger, head)`. |
| **FR-014** | Exactly four triggers, from named existing sources. |
| **FR-015** | *Retired, 2026-12-18 — folded into FR-016 below.* |
| **FR-016** | Every trigger dedups through one cache log. |
| **FR-017** | One command-hook delivery primitive; a failure never blocks. |
| **FR-018** | No credential, token or topic name is ever committed. |

**FR-013.** At most one notification per `(PR, trigger, head)`; a
repeat of the same trigger at the same head is suppressed. A new head
or a different trigger on the same PR sends again.
*Acceptance:* a fixture replays one trigger twice at one head — one
send attempt; a changed head or a second trigger each send again.

**FR-014.** Four triggers: owner state `ready-for-owner-merge`; owner
state `waiting-on-owner` (§5.1, FR-001); a Skeptic `RECONSIDER` verdict
at the PR's current head; and a lane ending, read from the lane-end
observer's own record (ENS-GSP-OBS-001 FR-012): `libexec/gsp-observe`
fires this trigger at most once per lane end, after the `DONE` line,
and a failure there never blocks the lane. This fourth trigger is
net-new against the first three: none of `ready-for-owner-merge`,
`waiting-on-owner` or `RECONSIDER` already names a lane ending under a
different name. None adds a new owner-state label (§5.2 stays
retired). A lane circuit-parked past its `GSP_ON_LIMIT=wait` interval
remains deliberately excluded (Skeptic SLIMMER, 2026-12-18): it has no
PR-keyed write site this unit owns — the park write lives in
`libexec/gsp-circuit`, out of scope per ENS-GSP-QUOTA-001 — so a
parked-lane notification, if ever wanted, belongs to the specification
that owns that write, keyed by lane tag, not bolted onto this unit's
PR-keyed dedup.
*Acceptance:* a fixture covering each of the four triggers evaluates
exactly once per trigger; an unlisted condition evaluates none. For
the lane-end trigger: with a shim hook set, exactly one fire per lane
end; with `GSP_NOTIFY_HOOK` unset, nothing is sent and the observer's
record still lands.

**FR-015.** Retired, 2026-12-18 — folded into FR-016 below.

**FR-016.** Every trigger named in FR-014 MUST dedup through one
cache log keyed `(pr, trigger, head)`, written only by this unit
under `$GSP_CACHE`, never committed. `ready_ack` and the Skeptic's
per-head record are read only to detect that a trigger condition
holds (§0.3); neither is read, nor written, as a dedup source. This
log is local bookkeeping for the one command-hook primitive FR-017
defines, not a queue: a hook delivery that fails is logged and
abandoned (FR-017), never retried, so there is no retry state to
reconcile with this repository's outbox (README "GitHub: no
failover, only fail-safe", "The outbox") — that mechanism queues and
replays a *GitHub* post when GitHub itself is down, and no call in
this trigger's send path ever reaches GitHub. Routing this log
through the outbox was considered (Skeptic ask-mode, ask
bb07c74fca7d) and not taken for that reason. The lane-end trigger
dedups through this same log, on this same key: `pr` is the PR number
where the lane names one, `trigger` is `lane-end`, and the lane tag
stands in for `head`, the one slot a lane-end event has no PR head to
fill. This is the existing key's shape, not a second dedup rule for
one trigger.
*Acceptance:* a fixture sends once per new key and suppresses a
repeated key, for each of the four triggers; the log is absent
until the first send.

**FR-017.** Delivery is one primitive: an executable named by
`GSP_NOTIFY_HOOK`, unset by default. When set, it receives only the PR
number, title, trigger and URL. A non-zero exit, a missing hook or a
timeout is logged and MUST NOT fail or delay the command that fired
it. For the lane-end trigger, `trigger` is `lane-end`; the PR number
field is populated when the lane names a PR and left absent when it
does not, matching ENS-GSP-OBS-001 §5.2's `pr` field. The title and
URL fields MUST always be left absent for this trigger: that
record's table (`tag`, `argv`, `gsp`, `started`, `exit`, `signal`,
`lifecycle`, `outcome`, `pr`, `head`, `checks`, `review`, `draft`,
`ready`, `uncovered`) carries no title and no URL beside the PR
number, and this document does not require the observer's record to
grow one, nor does it amend ENS-GSP-OBS-001. The lane tag that
record already carries keeps doing FR-016's dedup job alone and is
not a field delivered to the hook. No field changes name and no
fifth field is added for this trigger.
*Acceptance:* a fixture with no `GSP_NOTIFY_HOOK` sends nothing; a
fixture whose hook exits 1 or hangs past a bounded timeout still lets
the caller exit 0; a lane-end fixture with a named PR sends the PR
number with title and URL absent, and a lane-end fixture with no
named PR sends `trigger` alone.

**FR-018.** No implementation may commit a hosted-broker credential,
token or topic name; `GSP_NOTIFY_HOOK`'s target and any value it reads
are local configuration only.
*Acceptance:* a review check fails if a committed file under this
unit's paths matches a credential- or token-shaped literal.

## 8. Registering this document

Adding this specification to the corpus changes two literals that
ENS-GSP-CORPUS-001 fixed at migration time: its record count rises from
15 to 17, and the corpus sha that `specs/state/*.md` is stamped with
moves. ENS-GSP-CORPUS-001 FR-004 and FR-008 state that count as the
number `15`, and `tests/corpus` asserts it literally, so the H-01 gate
cannot pass for *any* new specification without touching those literals.

The registering change therefore regenerates `specs/state/` with
`gsp state write` (FR-007 requires the stamp to be current) and updates
the two integer literals in `tests/corpus`. That keeps the gate honest but
leaves CORPUS-001's prose saying `15`. Whether CORPUS-001 should express
the count as a derived value instead of a literal is
OD-GSP-OWNER-001-001 question 6; it is the owner's call, not this
document's, and amending CORPUS-001 needs its own change.

## 9. Acceptance and the success measure

This specification is satisfied when:

1. The owner accepts both §0.6 records; only then does implementation
   begin.
2. Every FR in §7 not marked retired has an offline case in a new
   `tests/owner` suite, sourced by `tests/run` the way `continuity`
   and `amendment` are; FR-004–FR-006 and FR-015 are retired (§5.2,
   §7.5) and need no case until revived.
3. `bash tests/run` exits 0; every recipe under `recipes/` still parses as
   YAML and any recipe touched bumps its own `version:` (constitution
   H-01, H-03).
4. No added or modified line exceeds 80 columns; no file's execute mode
   changes except a newly added executable script.
5. New data-structure logic lives in Python under `libexec/` with a test
   under `tests/` (constitution H-02).
6. Neither this PR nor the implementing PR is merged by an agent
   (constitution H-05).

**The eight-hour target is not made normative.** Issue #26 proposes a
median READY-to-merge below eight hours by week four. That is a wanted
outcome, but this repository holds no baseline, no cohort definition, and
no agreed clock for it, and §2.1 could not check the retrospective it
comes from. Asserting it as a success measure here would be inventing a
measurement. It is OD-GSP-OWNER-001-001 question 5; once the owner fixes
its cohort, clock and source, an amendment can make it normative.

OD-GSP-OWNER-001-001's accepted A5 (§0.4) settles it the same way: an
informational metric with a named cohort, start, end and source, and
no normative gate. This section's refusal to a gate stands on that
accepted basis, not a pending one.

## 10. Owner notification

### 10.1 Why this is here, not a new document or a cockpit refresh

The Skeptic's ask-mode review of the U1 brief (verdict SLIMMER,
ask c97e353a416b) raised reusing `gsp cockpit`'s existing machinery
instead of adding send/dedup logic here; not taken, because
`gsp cockpit`'s refresh path is where ENS-GSP-COCKPIT-001 FR-018
forbids a network or write call, and that unit is a lane, never a PR
(§2.5 there). §0.3 above records the same boundary for the triggers
FR-014 now names.

### 10.2 The message, and what it withholds

A notification carries exactly four fields: the PR number, its title,
the triggering state name, and its URL — except the lane-end trigger
(FR-017), whose title and URL stay always absent because
ENS-GSP-OBS-001's own record carries neither. Nothing from a diff, a
finding, a comment body or a decision's `question` field is ever
included (§4.2), because a command hook is local configuration the
owner controls, not a vetted comment channel.

### 10.3 Delivery stays one primitive

FR-017's `GSP_NOTIFY_HOOK` is the only built-in channel. A hosted
broker (an `ntfy` topic or similar) was considered and is deliberately
not named as a second built-in path: the brief's own escape hatch — a
command hook — already meets every listed constraint (accountless,
works from WSL2, local configuration only), so a second built-in path
would be an unjustified dependency. An owner who wants a hosted broker
writes a one-line hook script that calls it; this document specifies
the hook's three-field contract, not that script.

### 10.4 The implementation consequence of the fourth trigger

FR-014's lane-end trigger is implemented in `libexec/gsp-observe`, not
here: the implementing PR (#290) adds the one `GSP_NOTIFY_HOOK` fire
FR-014 and FR-017 describe, and replaces `tests/observe`'s FR-012
"primitive absent" tripwire with the shim-hook acceptance test FR-014
now requires. This document specifies the trigger and its dedup and
payload fit; it adds no line to `libexec/gsp-observe` itself.
