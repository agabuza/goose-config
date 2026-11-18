# GSP Owner State and the `gsp waiting` Digest

**Specification ID:** ENS-GSP-OWNER-001
**Status:** `Deprecated` — retired by the owner on 2026-11-18 without
being adopted (§0.7). It binds nothing and MUST NOT be implemented.
ENS-GSP-OWNER-001-ADOPT and OD-GSP-OWNER-001-001 are both `deprecated`.
**Version:** 1.0.3
**History:** see specs/changes/, newest v1.0.3
**Owners:** agabuza (both §0.6 decisions; the merge gate)
**Governing and related specifications:** constitution H-01, H-02, H-05,
H-06; ENS-GSP-CORPUS-001 §4.1, §4.4, §4.6; ENS-GSP-CONT-001 FR-006;
ENS-GSP-VERD-001 FR-001; ENS-GSP-AMEND-001 §4.4 FR-011–FR-013.

## 0. Scope notes and open questions

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their usual normative force. Every
normative requirement this document introduces is numbered in §7; no
sentence outside §7 creates an obligation that §7 does not repeat.

### 0.2 What this document owns

It owns one derived, read-only classification of each **open** pull
request in `agabuza/goose-config` — the *owner state* — its projection
onto a `gsp`-managed GitHub label, and one cross-PR digest command,
`gsp waiting`. It owns no new workflow state, no new verdict, no new
persistent store, and no merge behaviour.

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

**Proposed answers, 2026-10-20.** At the owner's request the record now
carries one drafted answer per question, under its "Proposed answers
(pending owner acceptance)" heading. They are proposals only: both §0.6
records stay `proposed`, nothing above or in §7 changes, and merging the
PR that adds them is what would accept them.

### 0.5 History

Kept as one file per version under `specs/changes/`
(ENS-GSP-CORPUS-001 FR-003). The v1.0.0 row ships with this document.

### 0.6 Decision records

| Record | Status | Decided by |
|---|---|---|
| OD-GSP-OWNER-001-001 | deprecated | owner |
| ENS-GSP-OWNER-001-ADOPT | deprecated | owner |

### 0.7 Retirement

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

Nothing below is amended: the text is kept as written so it can be
revived. A revival would be a new, smaller specification - a read-only
`gsp waiting` across both repositories with no labels - with its own
adoption record, not a reactivation of this one. The proposed answers
in OD-GSP-OWNER-001-001 stay on record as input to it.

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
decisions.** It is a top-level command (`bin/gsp:3287`), rejects a
missing argument with a usage line that calls itself local, free and
read-only (`bin/gsp:3292`), delegates gathering to
`libexec/gsp-decide` (`bin/gsp:3296-3297`), and prints `nothing open for
#<pr>` when neither an OWNER finding nor an open named id remains
(`bin/gsp:3328-3331`). It is documented in the help text at
`bin/gsp:4968-4970`.

**Confirmed — owner decisions sit in review prose.** `libexec/gsp-decide`
gathers them from GitHub reviews, inline comments and PR comments
(`libexec/gsp-decide:76-83`) and writes proposed records into the local
cache (`libexec/gsp-decide:147-155`). Each record it writes is
named for the PR, the round and the finding label, so a label raised twice
keeps two records (`libexec/gsp-decide:152-153`).

**Confirmed — the case file already holds per-PR decisions.** One JSON
file per PR at `$GSP_CACHE/case/pr<N>.json` carries a `decisions[]` array
of `{id, first_round, last_seen, new_scope, question, where}`
(`libexec/gsp-case:11-27`), built deterministically from round files on
disk plus one `gh pr view --json comments` call
(`libexec/gsp-case:29-33`).

**Confirmed — `specs/state/decisions.md` lists proposed records.**
`state_decisions` renders the index register and sorts `open`/`proposed`
rows to the top (`bin/gsp:1901-1910`).

**Confirmed — nothing marks a PR as waiting on the owner, and nothing
lists every such PR.** `git grep` finds no `gsp waiting` command, no
owner-state label, and no `gh pr edit --add-label` call anywhere in
`bin/gsp`, `libexec/` or `recipes/`. The generated queue has columns for
number, title, branch, rounds, last verdict and receipt and no owner-state
column (`bin/gsp:1879-1899`). `libexec/gsp-case`'s own escalation output
states that "Nothing here is labelled or posted"
(`libexec/gsp-case:666-668`).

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
` - DECIDE` on the verdict line (`bin/gsp:1493-1494`) — and
`NEEDS_FRONTIER` appears only as recipe prose for the spec author
(`recipes/spec-author.yaml:54`, `:71`). FR-002 therefore requires the
derivation to read whatever the verdict line actually says and to treat an
unknown or absent verdict as missing evidence, never as "running".

### 2.2 This unit is the designated owner of the gap

Five sibling specifications defer exactly this feature to issue #26, so
this document fills a reserved slot rather than contesting one:

| Specification | Line | What it defers |
|---|---|---|
| ENS-GSP-HARD-001 | `:356` | owner-state labels, Phase 1/2 |
| ENS-GSP-CONT-001 | `:248` | "issue #26's owner-state machine" |
| ENS-GSP-CONT-001 | `:388` | labels, digest, resolution workflow |
| ENS-GSP-PROV-001 | `:460` | labels, digest, GitHub status field |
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

## 3. Current implementation assessment

### 3.1 Inputs that already exist

`state_queue` lists the repository's open PRs with `gh pr list --state
open` and iterates them sorted by number, deterministically
(`bin/gsp:1888-1899`). `last_verdict` reads the first non-blank line after
`## Verdict` in the newest round file and returns nothing — explicitly
"never a value invented from a file that isn't there" — when no round has
been reviewed (`bin/gsp:1858-1868`). `gsp case <pr>` renders the case
file as text, `--json`, or `--prior` (`bin/gsp:3419-3449`). `gsp decide
<pr>` gathers the per-PR owner items (`bin/gsp:3287-3344`), and
`decision_is_open` delegates the open/closed question to the index's own
`state-is-open` (`bin/gsp:1546-1548`).

Together these cover enumeration, verdict, case decisions and open-item
identification. Nothing else is needed, and nothing here is a database.

### 3.2 What is genuinely absent

`libexec/gsp-case` exposes only `build`, `show`, `prior`, `cap` and
`escalate` (`libexec/gsp-case:41-45`, `676-704`). `state_write` commits
the generated queue and decisions snapshots and no label state
(`bin/gsp:1913-1920`). So the label lifecycle, the owner-state
derivation and the cross-PR view must all be added deliberately. An
implementation MUST NOT present the existing generated queue as a waiting
digest; it is sorted by PR number and has no wait column.

## 4. Scope and non-goals

### 4.1 In scope

- One bounded owner-state derivation per GitHub-open PR of this repository.
- A `gsp`-managed label set that converges to that derivation.
- `gsp waiting`: one digest across open PRs, oldest wait first.
- Offline tests with GitHub and cache fixtures for derivation, label
  convergence, ordering, and missing evidence.

### 4.2 Non-goals

- Changing ENS-WORKFLOW-001, verdict semantics, or any reviewer recipe.
- Merging, enabling auto-merge, accepting a decision for the owner,
  posting on the owner's behalf, or notifying them. Issue #26 names
  notification as optional and no owner decision asks for it.
- A scheduler, daily push, or newly committed database.
- Treating a missing cache entry as proof that nothing is waiting.
- Historical wait accounting. Only the *current* wait is in scope (FR-009).

## 5. Owner state and the label projection

### 5.1 Derivation

For each PR GitHub reports open, the evaluator derives exactly one current
owner state from GitHub data plus that PR's case file and `gsp decide`
items. The accepted OD-GSP-OWNER-001-001 table is the only authority for
the predicates; it must distinguish at least active work, work waiting on
the owner, and work ready for the owner to merge. A derived state is an
observation of existing data, not a new ENS-WORKFLOW-001 state.

### 5.2 Label projection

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
timestamp source it used. Each row carries the PR number, its managed
label, the wait age, every still-open decision id `gsp decide <pr>`
identifies, and a one-line ask drawn from the same evidence — or an
explicit "none recorded" where the evidence yields none. The command is
local and free: no model call, no write to any PR, no merge. It reads
GitHub and the existing cache because those are its evidence.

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
file the way `last_verdict` does (`bin/gsp:1858-1868`) and MUST treat an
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
| **FR-008** | Each row carries id, label, age, open ids, and one ask. |
| **FR-009** | Oldest current wait first; PR number breaks ties. |

**FR-007.** `gsp waiting` MUST enumerate the open PRs once, via the same
`gh pr list --state open` call shape `state_queue` uses
(`bin/gsp:1888-1893`), and MUST emit a row for a PR if and only if its
derived state is the owner-wait state. A closed or draft-excluded PR MUST
NOT appear.
*Acceptance:* a fixture list mixing waiting, running, ready and closed PRs
yields rows for the waiting ones only, from one enumeration call.

**FR-008.** Every row MUST carry the PR number, the current managed label,
the age of the current wait, every still-open decision id that
`gsp decide <pr>` identifies, and one line stating what the owner is being
asked. Where the evidence yields no id or no ask, the row MUST say so
explicitly rather than supply a plausible one.
*Acceptance:* a fixture PR with two open ids lists both; a fixture PR with
an OWNER finding but no named id renders the explicit no-id text.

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
`decision_is_open` uses (`bin/gsp:1546-1548`), as ENS-GSP-AMEND-001 FR-012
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
2. Every FR in §7 has an offline case in a new `tests/owner` suite,
   sourced by `tests/run` the way `continuity` and `amendment` are.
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

OD-GSP-OWNER-001-001 now carries a proposed answer for it (A5): report it
as an informational metric with a named cohort, start, end and source,
and no normative gate. It is a proposal pending the owner's acceptance;
this section's refusal stands until then.
