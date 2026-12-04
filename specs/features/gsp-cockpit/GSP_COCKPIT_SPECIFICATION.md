# GSP Cockpit — Mission Control Over The Lanes gsp Already Runs

**Specification ID:** ENS-GSP-COCKPIT-001
**Status:** `Proposed` — the implementing PRs MAY begin once this
specification reaches Ready, per the owner's 2026-12-02 instruction that a
working mission control is wanted as a set of PRs.
`ENS-GSP-COCKPIT-001-ADOPT` is `proposed`: adopting the document as
drafted is the owner's act and gates nothing here. The seven records
`-001` to `-007` are `accepted`, being the owner's own words of
2026-12-02. The delegated records `-008` to `-016` are `accepted`,
effective on the owner's merge of PR #241 and, for `-016`, PR #247,
under H-07 (§0.4). The v1.3.0-v1.3.2 rework is the owner's 2026-12-03
instruction, quoted in full in §0.5, after first use of the merged
cockpit against the operator's own live lanes root; its own five
delegated records, `-017` to `-021`, are `accepted` under the same
H-07 standing rule, effective on the owner's merge of PR #250 (§0.5).
This v1.4.1 amendment is the owner's 2026-12-04 polish instruction,
quoted in full in §0.6, after running implementation groups 4 and 5
(PRs #252, #254) against the same live lanes root; its own eleven
delegated records, `-022` to `-032`, are `accepted` under the same
H-07 standing rule, effective on the owner's merge of this PR (§0.6).
Every PR of the rework targets `feat/gsp-cockpit-v2`, never `main`
(FR-042).
**Version:** 1.4.1
**Date:** 2026-12-04
**Owners:** the repository owner — adoption; the delegated records
`-008` to `-016`, `-017` to `-021` and `-022` to `-032`, each accepted
by delegation on merge; no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-05, H-06, H-07
and P-01; ENS-GSP-SKILL-001 (FR-014 the lane launcher this unit extends
and whose amendment it owes, §0.3; FR-016 the install mode rule; FR-019
the drift guard a new command must survive); ENS-GSP-CONT-001 (FR-001
the per-PR case file this unit reads and never writes); ENS-GSP-TELE-001
(FR-015 the five correlation columns this unit joins on, FR-016 the
append-only widening that makes a six-column row still readable, FR-019
the run-ledger archive that bounds what this unit can read, and the
`cap-invocations.jsonl` record this amendment's call-start marker is
deliberately not written into, §0.3); ENS-GSP-HARD-001 (FR-005
`timeout_for`, the per-role budget §5.6 reads as its stall threshold);
ENS-GSP-QUOTA-001 (the `$GSP_CACHE/quota/` snapshots §5.5 reads as a
wait reason); ENS-GSP-METRICS-001 (§0.2 the weekly window this unit
does not duplicate, which §2.5 measures); ENS-GSP-SKEPTIC-001 (FR-043
the `GSP_*` namespace freeze §3.4 honours; FR-040 the ask points this
amendment's PR body disposes of); ENS-GSP-FREEZE-001 (§5.4 Guard 2, which
the `Status:` block above is written to pass, and Guard 1, which
decides where FR-040 lands); ENS-GSP-PROSE-001 (FR-001 the prose rule,
FR-003's requirement word caps, FR-004's `Why:` line); ENS-GSP-INSTALL-001
(FR-001 the manifest's mechanical mapping); ENS-GSP-CORPUS-001 (FR-003
the `**History:**` pointer, FR-006 registration); ENS-GSP-PROV-001
(FR-011 to FR-013's sweep classes and the `clean)` arm's per-PR purge
this amendment's new per-PR cache files join, §5.14, rather than a
retention rule of this unit's own); ENS-GSP-OWNER-001 (`Deprecated`,
read in §2.5 and implemented nowhere).
**History:** see specs/changes/, newest v1.4.1

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `ENS-GSP-COCKPIT-001-FR-nnn` in §10
and written there as a bare `FR-nnn`. A sentence in §0 to §9 describes,
motivates or measures; it binds nothing on its own. Where §5 to §7 and
§10 disagree, §10 governs.

### 0.2 Scope of authority

This document owns eight new paths, plus one added line in an existing
arm, and nothing else — five paths from v1.0 to v1.2, three more paths
and the one added line from this v1.3 rework:

- `libexec/gsp-cockpit` — the read model, the renderer and the two
  actions, in Python (H-02);
- `tests/cockpit` — the offline suite, with its fixtures under `tests/`;
- `$GSP_CACHE/cockpit-audit.log` — the append-only action log (§7.3);
- `<lanes-root>/<tag>/launch.json` — the launch record (§5.2);
- `install-manifest.txt` — the one new row for `libexec/gsp-cockpit`
  (FR-039);
- `$GSP_CACHE/retro/inflight.tsv` — the call-start marker row, appended
  by `bin/gsp` before an attempt and removed by it after, next to the
  end-of-call ledger row it already writes (§5.11, FR-047);
- `$GSP_CACHE/pr<N>-cockpit-tldr.txt` and the equivalent spec-id-keyed
  file for a run with no PR yet — the one-line TL;DR, written by
  `bin/gsp` at a recorded step boundary, and, only where neither has
  written one yet, best-effort stored by `gsp cockpit sync` as the
  same deterministic fallback line the cockpit would otherwise only
  compose in memory for one response (§5.10, FR-046, FR-059); never
  written by the refresh path itself;
- `$GSP_CACHE/pr<N>-cockpit-sync.json` — one PR's stored result of the
  opportunistic capture or of `gsp cockpit sync`'s one bounded `gh pr
  list` call per repo (§5.12, FR-048);
- the one new line in `bin/gsp`'s existing `clean)` arm's per-PR purge
  that removes the two files above for that PR alongside the case file
  it already removes (§5.14, FR-050) — no new path of its own.

In `bin/gsp` it owns exactly: the `cockpit)` arm, its new `sync`
subcommand, the `gsp --help` rows for the command, the call-start and
TL;DR writes at the step-boundary call sites §5.10 and §5.11 name, and
the one added line in `clean)`'s per-PR purge (§5.14). In
`skills/gsp-operator/` it owns the launch record's write in
`scripts/launch` (§5.2), the `SKILL.md` pointer to the new command, and
the reference text §7 names.

**It owns no existing report and no existing state.** `gsp status`,
`gsp usage`, `gsp retro`, `gsp incidents`, `gsp metrics` and `gsp case`
print byte-identically after this change. No file this unit reads gains
a field, a column or a row because of this unit, and no existing
`retro/ledger.tsv`, `incidents.log` or `fallback.log` row changes shape.
The writes this unit makes are its own, at the points named above: the
audit log; the launch record; the call-start marker in
`retro/inflight.tsv`; the TL;DR line; the fallback TL;DR line `sync`
stores where none exists yet; the one bounded `gh pr list` per repo
`gsp cockpit sync` stores; and the one added line in `clean)`'s
per-PR purge. A reviewer who finds an existing output line or an
existing file's shape moved has found a defect in the implementing
change, not a design choice.

**Three writes change what a lane or a call produces, all named
here.** `scripts/launch`
writes one more file before it starts the lane (§5.2, unchanged from
v1.0). `bin/gsp` itself now writes two more files at points it already
reaches during a call: the call-start marker before an attempt (§5.11)
and the TL;DR line at a recorded step boundary (§5.10). None of the
three changes what any of them resolves, refuses, prints, returns, or
the header lines already written into the lane log; each failure
degrades the same way §5.2 already does — print nothing, proceed
anyway.

H-06 holds. Nothing here is visible to the storefront workflow: this
unit reads how `gsp` ran and never what a round was asked to do. A
storefront round runs byte-identically after this change, and §4 keeps
the storefront's own cache out of a cockpit the owner did not point at
it.

### 0.3 Relationship to the documents this touches

**ENS-GSP-SKILL-001 FR-014 was amended, by PR #241.** FR-014 read
"writes two files under a per-run directory keyed by `<tag>`"; that PR
amended it to name the third, `launch.json` (§5.2), under the owner's
delegated answer to §0.4 item 4 (`OD-GSP-COCKPIT-001-015`). SKILL-001
FR-014 has stood **reconciled** since that PR and this amendment does
not reopen it.

**ENS-GSP-TELE-001 is the correlation authority and stays so.** This
unit defines no new column, no new run id and no new session id. It
joins on FR-015's five fields exactly as they are written, and it
honours FR-016 by reading a row's leading columns by position and
treating the trailing five as absent where a row is narrower — which
§2.2 measures as the majority case on the owner's own disk. This
amendment's call-start marker (§5.11, FR-047) is **deliberately not**
a field added to TELE-001's own call record, `cap-invocations.jsonl`
(ENS-GSP-CALIB-001 FR-005, widened by TELE-001 FR-015/FR-016): that
record is written once, after session attribution, on every outcome
and never on `ok` alone (`libexec/gsp-calibration:715-724`), so it
cannot by itself make a call visible before it finishes — a start-of-
call write is unavoidable regardless of which file receives it, and
putting it in TELE-001's file would still mean two writers of one
record. The marker instead lives in its own file, named beside the
end-of-call ledger row it is read against, and TELE-001's record,
schema and archive (FR-015, FR-016, FR-019) are untouched (ask-point 1,
disposed in this PR's body). This v1.4.1 amendment additionally reads
`$CACHE/fallback.log`, joined by the same FR-015 correlation columns,
for an ended call's recipe `version:` (§5.13, FR-049, revised) — a new
read of a file `bin/gsp` already writes under this same spec's
authority, not a new write and not a new column in any file (FR-016's
widening rule is unaffected, since nothing is added to what either
file already carries).

**ENS-GSP-CONT-001 FR-001's case file is read and never written.**
§5.5 and §5.13 take `last_reviewed_sha` and the `findings[]` statuses
from it as progress and detail evidence. It adds no field, mints no
finding id, and calls `gsp case build` never — a `gh` call is
forbidden in the refresh path (§5.9).

**ENS-GSP-HARD-001 FR-005 supplies the stall threshold.** §5.6 reads
`timeout_for(<recipe>)`, the per-role budget already in production, and
defines no second table of seconds that could disagree with it.

**ENS-GSP-METRICS-001 is not duplicated.** §0.2 of that document owns a
weekly window, a threshold and a diff over `$GSP_CACHE`; this document
owns a live, per-stream view with no window, no threshold and no diff.
§2.5 records why its output cannot feed this one.

**ENS-GSP-PROV-001 is not amended, and is read for one boundary this
unit now relies on.** `gsp receipts` (that document's FR-004 to
FR-009) rebuilds its ledger from one batched `gh pr list --json
number,state,body,mergedAt` call (FR-005) over PRs whose body carries
**both** of two marker lines, and fetches no `title` field at all. The
population the cockpit's default view most needs — a PR still mid
spec-review or mid code-review, with no implementation PR yet and so
no `Spec-PR:` marker to match — is exactly the population FR-005
excludes by construction, so extending `gsp receipts` cannot supply
title or state for it (ask-point 2, disposed in this PR's body). `gsp
cockpit sync` (§5.12, FR-048) is a second, small command rather than a
second subsystem: it borrows FR-005's own shape, one batched `gh pr
list` per repo, over the cockpit's own tracked PR numbers instead of
the marker-matched ones.
This unit's two new per-PR cache files (§5.10, §5.12) are swept by the
one line §5.14 adds to `bin/gsp`'s existing `clean)` per-PR purge,
beside the case file ENS-GSP-CONT-001 FR-001 already removes there —
not by a retention rule of this unit's own (ask-point 3, disposed in
this PR's body).

**ENS-GSP-OWNER-001 is `Deprecated` and is implemented nowhere.** §2.5
records what it would have classified and why that is not this.

**Constitution H-06 keeps storefront-workflow behaviour out of scope.**
Nothing here redefines ENS-WORKFLOW-001.

### 0.4 Adoption gate

The owner named the direction, the technology, the command surface and
the design baseline in the 2026-12-02 problem statement; those are
`-001` to `-007`, `accepted`, and §5 to §7 are written to them. Five
further choices were the owner's alone. Round on PR #241 answers all
five by delegation, under the owner's 2026-12-02 overnight-run
instruction ("unblock yourself by making decisions rather than waiting
on me"): each is `accepted`, `decided_by: owner (by merge of PR
#241)`, per H-07, recorded in `decisions/OD-GSP-COCKPIT-001-015.md`.
That record is the one place the five answers live; §0.3, §4, §5.6 and
§7.3 point to it rather than restating an answer.

Adoption itself is `ENS-GSP-COCKPIT-001-ADOPT`, `proposed`. The
`Status:` block states what MAY begin without it.

### 0.5 The 2026-12-03 rework and its adoption gate

The owner, 2026-12-03, after first use of the merged v1.0–v1.2 cockpit
against the operator's own live lanes root (verbatim): "Rework the GSP
cockpit. In its current state it is barely usable and shows no useful
information." Four observed problems and the required fixes are the
owner's own words, carried into §2.7 beside what the operator measured
against them; every PR of this rework targets `feat/gsp-cockpit-v2`,
never `main` — FR-042, revised to name the new integration branch.

Five choices were left for this amendment to settle rather than guess,
named in the owner's own "do not guess; read the code" instruction:
where a PR's title, state and finish time come from (item C); where the
TL;DR is composed and what grade it carries (item D); the smallest
addition that makes a running call visible (item E); where the
rendered prompt is read from and its retention (item F); and how "no
automatic reordering while live" (§6.3, v1.0) reconciles with a
default view that orders by state and recency (item B). Each is
answered below and recorded, `accepted`, `decided_by: owner (by merge
of this PR)`, per H-07:

- `OD-GSP-COCKPIT-001-017` — ordering is recomputed on every refresh
  from each group's own class and recency; only selection and
  expansion are guaranteed stable (§5.15, revised; §6.3, revised).
- `OD-GSP-COCKPIT-001-018` — a PR group's title and state come from
  both an opportunistic record at `bin/gsp`'s own existing `gh`-calling
  sites for that PR and the explicit `gsp cockpit sync` (§5.12).
- `OD-GSP-COCKPIT-001-019` — the TL;DR is a deterministic composition
  from recorded facts, written by `bin/gsp` at a step boundary and
  graded `inferred`; no model-written alternative is specified (§5.10).
- `OD-GSP-COCKPIT-001-020` — the call-start record is a new, small
  `retro/inflight.tsv` row written and removed by `bin/gsp`, never a
  field added to ENS-GSP-TELE-001's own call record (§5.11).
- `OD-GSP-COCKPIT-001-021` — the rendered prompt is read from the
  recipe file plus recorded parameters; no per-call prompt file is
  written, so no new retention rule is needed (§5.13).

That record is the one place each answer's full reasoning lives; §5.9
to §5.14 point to it rather than restating one.

### 0.6 The 2026-12-04 polish and its adoption gate

The owner's standing requirement for this rework, 2026-12-03 (verbatim,
carried forward unchanged): "Everything is folded into 'unattributed,'
which is misleading. Some runs have PR names, and others have a
connected spec"; "Pull and store a short high-level TL;DR for each
run"; "Group runs by PR ... show the workflow steps as connected
boxes"; "Show a finish time for each PR." The operator measured
implementation groups 4 and 5 (PRs #252, #254) against that same
standing requirement, run locally against the live lanes root, per the
owner's own acceptance: "run it locally, validate it, and compare the
result against ... the originally planned mocks." §2.8 carries the
eleven numbered defects that comparison found, beside what the code
actually does. Every PR of this round targets `feat/gsp-cockpit-v2`,
unchanged (FR-042).

Eleven choices were this amendment's to settle rather than guess, each
answered below and recorded, `accepted`, `decided_by: owner (by merge
of this PR)`, per H-07:

- `OD-GSP-COCKPIT-001-022` — a project's identity is (repo, canonical
  cache); a recordless stream backfills its repo from any recorded
  stream sharing its canonical cache (§5.1, revised).
- `OD-GSP-COCKPIT-001-023` — a cache is inferred only from a
  `gsp: `-prefixed line of the three named shapes, never from
  `launch: args=` or captured tool output, and compared canonically
  (§5.1, revised).
- `OD-GSP-COCKPIT-001-024` — a run id reconstructed from
  `gsp: starting command` plus `launch: started=`, joined to
  `incidents.log`/`retro/ledger.tsv`, attributes what §5.1's cache-path
  inference alone cannot; the honest residue stays `unattributed`
  (§5.1, FR-057).
- `OD-GSP-COCKPIT-001-025` — a spec path resolves to its declared spec
  id through the same lookup `bin/gsp` already performs, falling back
  to the file's base name (§5.1, FR-058).
- `OD-GSP-COCKPIT-001-026` — the cockpit may itself compose the same
  deterministic TL;DR, in memory, when none is stored, and `sync`
  persists it; a stored line always wins; still no model call (§5.10,
  FR-059).
- `OD-GSP-COCKPIT-001-027` — a PR group's class: a synced terminal PR
  state, then a later successful step, outrank an earlier stream
  failure, which stays visible on its own row (§5.17, FR-060).
- `OD-GSP-COCKPIT-001-028` — a step is `done` once every agent call
  that reached it carries a recorded end, independent of whether its
  group is still live (§5.16, FR-061).
- `OD-GSP-COCKPIT-001-029` — a PR group's row reads
  `#<N> <title> <state> <time>`; a project row displays `owner/repo`,
  keeping its id for addressing (§6.3, FR-062).
- `OD-GSP-COCKPIT-001-030` — the step strip renders on Overview, above
  the TL;DR and the fields, as well as on Plan; `[`/`]` select it from
  either tab (§6.3, §6.7, FR-063).
- `OD-GSP-COCKPIT-001-031` — one age format, unsliced, with a day unit
  above 48 hours; the column is sized to the format, not the reverse
  (§6.3, FR-064).
- `OD-GSP-COCKPIT-001-032` — an ended call's `version` is read from
  `fallback.log`'s own existing column; its `recipe_file` is inferred
  from the checkout except for a review-clone role, which stays
  `unknown` rather than guessed; scrolling already works (§5.13,
  FR-049, revised).

That record is the one place each answer's full reasoning lives; §5.1,
§5.10, §5.13, §5.16, §5.17, §6.3 and §6.7 point to it rather than
restating one.

## 1. Executive decision

`gsp` ships a cockpit: one read model over the files it already writes,
rendered two ways — a `curses` terminal UI and a JSON CLI — under one new
subcommand, `gsp cockpit`. It separates five states an operator cannot
tell apart today: running, waiting on purpose, suspected stall, finished
and needing the owner, and failed. It is independent of Agent Deck, takes
only that project's visual conventions, and adds no dependency: Python 3
with stdlib `curses`, which the machine already has (§3.2).

It is read-only in the refresh path — no model call, no `gh` call, no
network — and it carries three actions: `ping`, a local liveness probe
that mutates nothing; `wake`, which re-launches a finished or dead lane
through the launcher that already refuses a running tag; and, outside
the refresh path, `sync`, the one explicit, operator-triggered, bounded
`gh pr list` per repo that the refresh path itself is never allowed to
make (§5.12). All three are confirmed where the action changes
anything, revalidated at execution and logged append-only.

The v1.3.0–v1.3.2 rework reworked the read model and both faces for
use against the owner's own live lanes root (§0.5, §2.7): a stream
with no launch record is attributed from its own log and cache-path
evidence rather than folded into `unattributed` (§5.9); the default
view groups by project → PR → workflow step → agent call and shows
running and attention work first (§5.9, §5.15, §6.3); every agent call
carries its role, recipe, provider/model, session id, prompt reference
and current step, and a call in flight is visible before it ends
(§5.10, §5.11); a PR group carries a TL;DR, a title, a state and a
finish time (§5.10, §5.12); and the workflow renders as a row of
connected, selectable step boxes (§6.7).

This v1.4.1 amendment is a polish round on top of that rework, after
implementation groups 4 and 5 ran against the same live lanes root
(§0.6, §2.8): attribution closes further, by canonicalizing project
identity and anchoring cache inference to lines `gsp` itself prints
rather than to prose, and by a second, weaker join over recorded run
ids for the residue the first pass cannot place (§5.1); a spec path
names its own declared id rather than itself, slugified (§5.1); the
cockpit itself composes a TL;DR when none is stored, `sync` persists
it, and still no model is called (§5.10); a PR group's class is no
longer outranked by one already-superseded stream failure (§5.17); a
workflow step reads `done` on its own recorded evidence rather than on
its group's liveness (§5.16); a PR group's tree row leads with its
title and a project row reads `owner/repo` (§6.3); the step strip
opens Overview as well as Plan (§6.3, §6.7); one age format holds
without being sliced (§6.3); and an ended call's prompt view reads its
`version` from a file this unit already had the correlation keys to
read and had simply never read, and its `recipe_file` inferred from
the checkout except where a review-clone role makes that a guess
rather than a fact (§5.13).

Three lane behaviours change, all named here and all best-effort: the
launcher records what it was started with (§5.2, v1.0); `bin/gsp`
writes one TL;DR line at a recorded step boundary (§5.10); and
`bin/gsp` writes and removes one call-start marker around an attempt
(§5.11). The first closes the gap that is why a lane could not name
which project it belongs to (§2.4); the other two are why a call or a
PR group could not be described until it had already finished. This
amendment changes no fourth lane behaviour: §5.13's gap closes entirely
by reading evidence `bin/gsp` already writes today, under a different
spec's name (ENS-GSP-TELE-001's correlation columns, read in
`fallback.log` for the first time by this unit, §5.13, FR-049,
revised).

## 2. Problem and evidence

### 2.1 What a lane records, and what it does not

`skills/gsp-operator/scripts/launch` is the one file in this repository
that starts a lane; there is no top-level `scripts/` directory. It
creates `<lanes-root>/<tag>/` and writes three files
(`skills/gsp-operator/scripts/launch:74-95`):

| File | Written by | Content |
|---|---|---|
| `log` | launch, then the lane | three `launch:` lines, then the output |
| `status` | the supervisor, once | `exit=<rc>[ SIG<name>]`, then `DONE` |
| `pid` | the lane, then removed | the leader's pid, deleted at the end |

The three header lines are `launch: gsp=<abs path>`,
`launch: args=<shell-quoted argv>` and `launch: started=<ISO>`. The
lanes root is `$LAUNCH_DIR`, default `~/.cache/gsp-lanes`
(`scripts/launch:74`). `LAUNCH_DIR` and `LAUNCH_GSP` are deliberately
not `GSP_*`-named, so the drift guard's "every `GSP_*` the skill names
is read by the code" check stays meaningful (`scripts/launch:21-25`).

What is **not** recorded is the environment. `GSP_CACHE`, `GSP_REPO`,
`GSP_MAIN` and every role pin are whatever the launching shell exported,
and nothing in the run directory names them. §2.4 is the consequence.

### 2.2 The lane corpus, counted

Read on 2026-12-02 from the owner's own `~/.cache/gsp-lanes`:

| Fact | Count |
|---|---|
| lane directories | 575 |
| with a `DONE` line | 550 |
| of those, `exit=0` | 363 |
| of those, `exit!=0` | 187 |
| with a `pid` file and no `DONE` | 23 |
| with neither | 2 |
| logs carrying a `launch: args=` line | 573 |

The exit codes under `exit!=0` are 84×1, 41×7, 26×2, 13×5, 11×6, 5×3,
4×4 and 3×143. `gsp` spends those codes distinctly — 1 is `die`, 2
`halt`, 3 a DECIDE packet, 4 a spent round cap, 5 an invalid verdict, 6 a
freeze refusal (`bin/gsp:161-171`) and 7 an unresolved Skeptic verdict
(`bin/gsp:11133`) — so **41 lanes ended holding a question for the
owner** and nothing distinguishes them in the tree from the 84 that
simply died. That distinction is the fourth state this document exists
to show.

Three of those 187 read `exit=143`, and exactly one of the three carries
the signal name as `exit=143 SIGTERM`. The second field is therefore
optional in the data, whatever ENS-GSP-SKILL-001 FR-014's acceptance
expects, and a reader tolerates both forms, per FR-008.

The 23 lanes with a live-looking `pid` file are the ambiguity itself. On
2026-12-02, 22 of their 23 pids were dead and one was alive; the dead
ones' logs were last touched between 2,547 and 19,064 minutes earlier.
A `pid` file is removed by the supervisor on a clean end
(`scripts/launch:124`), so a surviving one means the supervisor itself
was killed — and from outside, that is indistinguishable by file
inspection alone from a lane still working.

Two further measurements bound what a reader may assume. Of 2,540 rows
in the goose-config cache's `incidents.log`, 1,619 carry six columns and
921 carry twelve: ENS-GSP-TELE-001 FR-016's append-only widening is not
a corner case but the majority shape. And of the 764
`$GSP_CACHE/run-*.ledger` files present, the newest is dated
2026-11-25, because FR-019 archives them — so a per-run ledger is not a
source a live view can rely on, and `$GSP_CACHE/retro/ledger.tsv` (735
rows, carrying the same columns plus the correlation five) is.

### 2.3 Eight hours of `exit=1`, on #235

The problem statement's #235 is reconstructible from the tree. Five
lanes targeted it:

| Tag | Command | Status | Started | Ended |
|---|---|---|---|---|
| `rc-i235` | `loop 235` | `exit=1` | 08:41 | 09:06 |
| `rd-i235` | `loop 235` | `exit=1` | 11:00 | 11:04 |
| `cfx-p235` | `fix 235 …` | `exit=0` | 11:19 | 12:34 |
| `lp-p235` | `loop 235` | `exit=1` | 12:35 | 20:55 |
| `fin-i235` | `loop 235` | `exit=0` | 20:56 | 21:01 |

`lp-p235` ran **eight hours and twenty minutes** and ended `exit=1`. Its
log's last two lines name the cause — `pr-fix on claude-acp:
post-condition unmet: no push`, then `every rung for 'pr-fix' failed` —
and three lines above them the lane states that the round's reviewer had
posted `## Findings: None` at its turn cap, so the PR read clean and was
not READY. The PR opened 2026-12-01T00:51Z and merged
2026-12-01T21:26Z: 20.6 hours.

Nothing was hidden. Every fact above is in a file the operator could
have opened, in a directory holding 575 of them, with no index and no
view that puts a lane's command, its state and the age of its last
progress on one line.

### 2.4 A lane cannot name its own project

The owner runs two projects out of one lanes root. The operator skill's
own env profiles separate their caches —
`skills/gsp-operator/references/env-goose-config.md:29` sets
`GSP_CACHE=$HOME/.cache/gsp-goose-config` and
`references/env-storefront.md:32` sets `GSP_CACHE=$HOME/.cache/gsp` —
and `$LAUNCH_DIR` has no such split: both projects' lanes sit together
under `~/.cache/gsp-lanes`.

The two caches' PR numbers are disjoint today (goose-config 162–239,
storefront 388–434, read from each `retro/ledger.tsv`), but nothing
makes them so, and a lane tagged `loop 235` names a number that both
repositories can mint. So the brief's first identity level — "project,
one per `GSP_CACHE` / `GSP_REPO`" — is **not resolvable from a lane
directory today**, and neither is the cache a lane's evidence lives in.
The launch record (§5.2) is what makes it resolvable, which is why it
lands in the first PR and not with `wake`.

### 2.5 Why the two existing owner-facing reports cannot feed this

**ENS-GSP-OWNER-001** would have classified **open pull requests** into
derived owner states and projected them onto GitHub labels. It is
`Deprecated` — "retired by the owner on 2026-11-18 without being
adopted … It binds nothing and MUST NOT be implemented" — and both its
records are `deprecated`. It also never had a lane in its model: its
unit of classification is a PR, and this document's is a stream. A lane
`gsp` ran that opened no PR has no row in it at all.

**ENS-GSP-METRICS-001** is `Accepted` and implemented, and it computes
something else. Its §0.2 owns "a weekly `gsp metrics` snapshot with
checked-in thresholds, a diff against last week and a baseline": one
file per ISO week under `$GSP_CACHE/metrics/`, aggregated over a window.
`libexec/gsp-metrics` reads no path under the lanes root — the string
`gsp-lanes` appears in exactly one file in this repository,
`skills/gsp-operator/scripts/launch` — so it cannot know a lane exists,
let alone whether one is alive. A weekly aggregate with a threshold is
the wrong shape for "is this lane stalled right now", and reusing its
output would mean reading last week's rate to answer a question about
the last ninety seconds.

**`gsp status`** makes one `gh pr list --state all` call
(`bin/gsp:6506`, rendered by `libexec/gsp-status-prs`) and so is
forbidden in a refresh path (§5.9). It lists open PRs; it knows nothing
of lanes.

**`gsp usage`'s store is Goose's own, and holds no lane.**
`usage_ledger` lives in `sessions.db` —
`$HOME/.local/share/goose/sessions/sessions.db` (`bin/gsp:1264`) —
which Goose writes and `gsp usage` joins to the model registry
(`libexec/gsp-usage:165`). It is keyed by Goose session and carries
tokens and cost. Nothing in this repository builds a store over
`run-*.ledger` or `attempt-*.log`, so there is no second parser of
those files to reuse, and no pair of readers to disagree: the word
`lane` appears in `libexec/gsp-usage` zero times.

No existing report is extended, and no second copy of any report's
arithmetic is built. This document's read model derives lifecycle,
health and progress — three facts no existing report holds.

### 2.6 Decisions recorded here

| Record | Status | Decided by |
|---|---|---|
| ENS-GSP-COCKPIT-001-ADOPT | proposed | owner |
| OD-GSP-COCKPIT-001-001 | accepted | owner |
| OD-GSP-COCKPIT-001-002 | accepted | owner |
| OD-GSP-COCKPIT-001-003 | accepted | owner |
| OD-GSP-COCKPIT-001-004 | accepted | owner |
| OD-GSP-COCKPIT-001-005 | accepted | owner |
| OD-GSP-COCKPIT-001-006 | accepted | owner |
| OD-GSP-COCKPIT-001-007 | accepted | owner |
| OD-GSP-COCKPIT-001-008 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-009 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-010 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-011 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-012 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-013 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-014 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-015 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-016 | accepted | owner (merge of PR #247) |
| OD-GSP-COCKPIT-001-017 | accepted | owner (merge of PR #250) |
| OD-GSP-COCKPIT-001-018 | accepted | owner (merge of PR #250) |
| OD-GSP-COCKPIT-001-019 | accepted | owner (merge of PR #250) |
| OD-GSP-COCKPIT-001-020 | accepted | owner (merge of PR #250) |
| OD-GSP-COCKPIT-001-021 | accepted | owner (merge of PR #250) |
| OD-GSP-COCKPIT-001-022 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-023 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-024 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-025 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-026 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-027 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-028 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-029 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-030 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-031 | accepted | owner (merge of this PR) |
| OD-GSP-COCKPIT-001-032 | accepted | owner (merge of this PR) |

### 2.7 The owner's first-use findings, verified against the code

The owner's 2026-12-03 complaint names four problems and the operator
measured each against the live lanes root (§0.5). Each is restated
here with what the code actually does, because one piece of the
operator's own supporting evidence did not survive that check.

**1. "It lists all historical and current runs unsorted... It should
focus on currently running runs by default."** Measured: 525 streams,
349 finished, 127 failed, 0 running, ordered alphabetically. The v1.0
default view (§6.3) was written for an operator checking one or two
named lanes, not for scanning 525; §5.9 and §6.3 are revised so the
default view holds running, waiting, suspected-stall and needs-owner
groups, plus a group finished or failed inside a bounded recent
window, newest first within it, with the rest reachable on one key.

**2. "Everything is folded into 'unattributed'... almost none show
either a run ID or a PR title."** Measured: every lane started before
`launch.json` existed lands in one project `unattributed`
`repo=unknown cache=unknown`, and some stream names are raw argv
fragments (`__You`, `__home_agabuza_.cache_g…`). The second half is a
real defect in `resolve_run`'s spec-command slug
(`libexec/gsp-cockpit:302-327`): it slugs whatever token is first after
a `build`/`impl`/`define` word, with no check that the token looks
like a spec id or path rather than the first word of a free-text
brief. §5.9 fixes both: a stream's cache is inferred from its own log
or cache-path evidence where no launch record exists (§5.9), and a
spec-command token is only taken as a run id when it looks like a path
or a slug, never when it is the first word of running prose.

**3. "No finish time is shown for any PR."** Confirmed:
`libexec/gsp-cockpit:1115-1118` hardcodes `pr_title`/`pr_state` to
`unknown()`, by design (v1.2 FR-014) — no file cached either, and
`pr_body_file` (`bin/gsp:3571`) fetches `--json body` alone. §5.10 and
§5.12 add a title, a state and a finish time, sourced per
`OD-GSP-COCKPIT-001-018`.

**4. "There is little useful information beyond the objective."**
`objective_of` (`libexec/gsp-cockpit:3125-3186`) names the run and the
command; it does not name the agent that ran, its session id, its
provider/model, or the prompt it was handed. §5.10, §5.11 and §5.13 add
each.

**One piece of the operator's own evidence does not hold.** The brief's
evidence list states that "`attempt-<run-id>-<n>.log` is created when a
model attempt starts." It is not: `bin/gsp`'s attempt-log write
(`bin/gsp:2904-2911`) runs only after `classify_out` has already
classified the attempt, is skipped entirely when the class is `ok`,
and tails the already-finished capture — it is evidence of a *failed*
attempt's last output, written at the attempt's end, never at its
start. No file at a stable, discoverable path records that a call has
*started*, which is exactly why item E (§5.11) specifies a new one
rather than reusing this file.

### 2.8 The operator's 2026-12-04 measurement against groups 4 and 5

Implementation groups 4 and 5 (PRs #252, #254) landed the v1.3 rework
in full. The operator then ran the result against the same live
`~/.cache/gsp-lanes` root `gsp cockpit snapshot` already measures
against: schema `2`, 525 streams, at the groups' own commit
(`2978788`). Eleven defects survived that check; each is restated here
with what the code at that commit actually does.

**1. One repository shows as several projects.**
`agabuza_goose-config+gsp-goose-config` sat beside
`unknown+gsp-goose-config~1` (5 runs), `unknown+gsp-goose-config~2`
(50 runs) and `unknown+gsp` (29 runs) beside
`agabuza_ensans-storefront+gsp`. `project_ids()`
(`libexec/gsp-cockpit:451-474`) keys on `slug(repo or "unknown") +
slug(basename(cache))`; a recordless stream's `repo` is always `None`,
so it can never collide with, and never merges into, a project a real
launch record already named — the `~1`/`~2` ordinal fires on the
collision this causes, not on a genuine second cache. §5.1 and
`OD-GSP-COCKPIT-001-022` fix this: project identity keys on (repo,
canonical cache), and a recordless stream's repo backfills from any
recorded stream sharing its canonical cache.

**2. Wrong caches are inferred from prose.** `unknown+gsp-goose-config~1`
had cache `/.cache/gsp-goose-config` and `unknown+outbox` had cache
`/outbox`, both read out of the `launch: args=` header line — an
operator brief quoting `~/.cache/gsp-goose-config/pr168-round3…` — or a
reviewer's own echoed output, not a line `gsp` printed.
`cache_hint()` (`libexec/gsp-cockpit:354-363`) scans every line of the
log for `CACHE_HINTS`'s three suffix patterns with no check on which
line carries the match, so a quoted path in the header or a reviewer's
echo matches exactly as readily as `gsp`'s own `note()`-printed lines
(`bin/gsp:7445`, `:4610`). §5.1 and `OD-GSP-COCKPIT-001-023` anchor
the match to a line beginning with the `gsp: ` prefix `note()`
writes, and canonicalize the path before any comparison.

**3. 86 runs remain `unattributed`.** After the two fixes above, 86 of
the operator's 525 streams carry neither a launch record nor FR-045's
cache-path evidence. §5.1 and `OD-GSP-COCKPIT-001-024` add a second,
weaker join: the run id reconstructed from `gsp: starting command '<cmd>'
(pid N)` (`bin/gsp:6471`) plus the stream's own `launch: started=`
line, matched against `incidents.log` and `retro/ledger.tsv` rows
carrying that id (`GSP_RUN_ID` is built as `$(date
+%Y%m%d-%H%M%S)-$$` at `bin/gsp:95`, so the reconstruction is exact,
not approximate). A stream with neither line, or whose reconstructed
id matches no row in either file, honestly stays `unattributed`.

**4. A run is named by a file path.** A lane run by `gsp impl
<spec-path> …` named itself
`specs_features_gsp-cockpit_GSP_COCKPIT_SPECIFICATION.md`, beside the
run `ENS-GSP-COCKPIT-001` for the same document. `resolve_run()`
(`libexec/gsp-cockpit:405-434`) accepts the path-shaped token
correctly (FR-045) and then slugs the raw path itself (`slug(word)`,
line 434) instead of resolving it to the id the document declares.
§5.1 and `OD-GSP-COCKPIT-001-025` resolve a path-shaped token to its
spec id through the corpus's own index — the same
`grep -m1 '^\*\*Specification ID:\*\*' "$f"` lookup `bin/gsp` already
performs twice (`bin/gsp:9923`, `:10088`) — falling back to the
file's own base name only when the checkout cannot be read at that
path.

**5. No run has a TL;DR.** Every one of the 525 runs read `No TL;DR
recorded`, because `read_tldr()` (`libexec/gsp-cockpit:1363`) only
ever reads the stored file, and `bin/gsp`'s write lands only at four
step-boundary call sites (`bin/gsp:7842`, `:8261`, `:10762`, `:10849`)
— a lane older than those sites, or run by a `gsp` predating them,
never gets the file regardless of how much it has otherwise recorded.
§5.10 and `OD-GSP-COCKPIT-001-026` let the cockpit compose the same
deterministic line, in memory, from recorded facts when none is
stored, graded `inferred`, and have `gsp cockpit sync` persist it; a
stored line always wins, and the refresh path still calls no model
and writes nothing to disk itself.

**6. A PR group's class contradicts its PR.** `pr250` is `merged` yet
showed `failed` because one of its streams exited 143. `rollup()`
(`libexec/gsp-cockpit:3949-3956`) returns the first name from a fixed
worst-first order over a group's stream states and never consults the
synced PR state at all. §5.17 and `OD-GSP-COCKPIT-001-027` fix the
precedence: a synced terminal PR state, then a later successful step,
outrank an earlier stream failure for the **group's** own class; the
failing stream keeps its own `failed` row, visible underneath,
unchanged.

**7. A step whose only agent call has ended still reads `current`.**
`pr441`'s `fix 1` read `current` though its one call finished at
01:58:10. `build_steps()` (`libexec/gsp-cockpit:1844-1869`) marks the
**last** step `current` whenever the group as a whole is in a live
class — a group-wide flag, never a check of whether that step's own
call has a recorded end. §5.16 and `OD-GSP-COCKPIT-001-028` settle
it: a step is `done` once every agent call that reached it carries a
recorded end, independent of its group's own liveness.

**8. The tree row of a PR shows number, state and finish time but not
its title.** `pr252  open  2026-12-04T00…`, against the mock's group
row, which is a name. `group_name()` (`libexec/gsp-cockpit:4108-4123`)
appends the title **last**, and `truncate()` (line 4237) cuts from the
row's end, so the title is the first thing a width budget drops. The
project row read the raw id `agabuza_goose-config+gsp-goose-config`
(`tree_nodes()`, line 4202). §6.3 and `OD-GSP-COCKPIT-001-029`
reorder the row to `#<N> <title, truncated> <state> <finish time>`
and show a project row as `owner/repo`, keeping the id for
addressing.

**9. The connected step boxes are drawn only on the Plan tab.**
`node_rows()` (`libexec/gsp-cockpit:5097-5112`) calls `plan_pane()`
(which calls `strip_rows()`) only when `tab == TABS[3]`; `run_overview()`,
the `TABS[0]` branch, never calls either. §6.3, §6.7 and
`OD-GSP-COCKPIT-001-030` render the strip on Overview too, above the
TL;DR and the fields, with `[`/`]` selecting it from either tab.

**10. Ages are inconsistent.** `153h33` beside `1h53m` and `45m27s`.
`age_text()` (`libexec/gsp-cockpit:2501-2509`) is internally
consistent and has no day unit at any threshold; `age_cell()` (line
4294) then does `age_text(seconds)[:AGE_WIDTH].rjust(AGE_WIDTH)` with
`AGE_WIDTH = 6` (line 3821), silently dropping the trailing unit
letter from any string over six characters. §6.3 and
`OD-GSP-COCKPIT-001-031` state one format — `<n>s`, `<n>m<ss>s`,
`<n>h<mm>m`, `<n>d<hh>h` above 48 hours — sized to its own longest
output, never sliced.

**11. The agent-call prompt view.** Verified, not found missing in the
way assumed: the keyboard path and scrolling are already wired
(`node_rows()` line 5125-5128; `j`/`k` at lines 5577-5588). What is
missing is narrower — `prompt_view()` (`libexec/gsp-cockpit:1726-1750`)
is called with `recipe_file=None, version=None` for an ended call
(line 1812), because both fields previously lived only in
`inflight.tsv`'s own marker, removed at the call's end (§5.11). §5.13
and `OD-GSP-COCKPIT-001-032` close it: `version` is already written,
unread, as `fallback.log`'s own sixth column (`bin/gsp:2912-2919`),
joined by the same correlation columns this unit already reads
elsewhere; `recipe_file`
is inferred from the checkout for every role except a PR-review role,
whose recipe may have run from a per-PR clone whose absolute path was
never recorded, and which therefore reads `unknown` rather than a
guess.

## 3. Current implementation assessment

### 3.1 The name is free

`bin/gsp help` names 48 commands and `cockpit` is not among them. The
word appears once in the tree, in an unrelated help sentence at
`bin/gsp:11239`. `gsp status` keeps its meaning untouched (§0.2), which
is OD-GSP-COCKPIT-001-004.

Two existing gates bind a new command name. `tests/skill`'s drift guard
check 1 fails any `` `gsp <word> `` the skill text names that
`gsp help` does not print as a command, so the `cockpit` help rows and
the skill pointer land in the same PR, per FR-038. Check 2 fails any
`GSP_*` name the skill text uses that neither `bin/gsp` nor `libexec/`
reads.

### 3.2 The platform, verified

| Claim | Measured 2026-12-02 |
|---|---|
| Python 3 with stdlib `curses` | 3.14.4; `import curses` succeeds |
| no Go toolchain | `command -v go` finds nothing |
| no Node project here | constitution H-01, and no `package.json` |
| `python3` already required | ENS-GSP-SKILL-001 §10, every `libexec/` helper |

Every one of the 25 helpers under `libexec/` is `#!/usr/bin/env
python3`, so a Python module there is the house pattern, not a new one
(H-02). A `node` binary exists on the owner's `PATH` via `nvm`; what
H-01 states is that there is no Node **project** in this repository,
which is the claim that matters and which holds.

`sync-goose-config --install` copies the paths listed in
`install-manifest.txt` and runs no package manager, so a stdlib-only
module needs nothing installed beyond that one new manifest row
(FR-040).

### 3.3 What is readable today, and what is not

Every source below is a local file. The column marks whether the fact
this unit needs is **reported** by it, **inferred** from it, or
**unknown** because nothing on disk holds it.

| Fact | Source | Grade |
|---|---|---|
| a stream exists | `<lanes-root>/<tag>/` | reported |
| its command and argv | `log` line 2, `launch: args=` | reported |
| its start time | `log` line 3, `launch: started=` | reported |
| it has ended, and how | `status`: `exit=<rc>`, `DONE` | reported |
| its leader pid | `pid`, while it lives | reported |
| the process is alive | `kill -0`, `/proc/<pid>/stat` | inferred |
| its project | nothing — §2.4 | unknown |
| its `GSP_CACHE` | nothing — §2.4 | unknown |
| a model call finished | `retro/ledger.tsv`, `run-*.ledger` | reported |
| a round was posted | `incidents.log`, `pr<N>-round<R>.md` | reported |
| a Skeptic verdict | `incidents.log` kind `skeptic-verdict` | reported |
| a spec loop's phase | `specloop-pr<N>.state` | reported |
| findings and their status | `case/pr<N>.json` | reported |
| a provider is limited | `quota/<key>.json`, `providers.json` | reported |
| a lane is in a quota wait | `log`, two `note` lines — §5.5 | inferred |
| the PR's title | nothing — `pr<N>.body` holds the body only | unknown |
| the PR's state | nothing | unknown |
| the machine was suspended | nothing reliable — §5.6 | unknown |

Four of those rows need stating rather than tabulating.

**There is no heartbeat.** No lane writes a liveness tick. Health is
therefore process liveness and nothing else, and `unknown` is the
honest value wherever the pid is gone — which is every finished lane,
because the supervisor deletes the file.

**A quota wait leaves no row anywhere.** `wait_for_provider`
(`bin/gsp:1716-1750`) writes to no file: it calls `note`, which prints
to stderr, which `launch` has redirected into the lane log. Its two
stable lines are `'<provider>' is over its limit. Waiting up to <N>m for
it to reopen` and `still limited; <N>m of budget left`. Fifteen of the
575 lanes carry the first. So the only local evidence that a lane is
waiting on purpose is text in its own log, and §5.5 names those two
lines as the evidence rather than guessing from an mtime.

**The PR title and state are not cached.** `pr_body_file`
(`bin/gsp:3531`) writes `$GSP_CACHE/pr<N>.body` and fetches only
`--json body`. No file holds a title or a state, so both fields read
`unknown` always, under the owner's own rule for an absent field. The
cockpit does not synthesise a title from the body's first line.

**There is no redaction machinery to reuse.** The repository strips no
terminal escape sequence anywhere and masks no secret anywhere; the only
secret-bearing names present in it are `DASHSCOPE_API_KEY` and
`OPENAI_API_KEY`. §5.8 therefore owns the pattern set, which is
OD-GSP-COCKPIT-001-011. The need is real and visible: the live lane
sampled on 2026-12-02 had a log tail of box-drawing characters and
cursor escapes.

**`NO_COLOR` is honoured nowhere today.** The string appears in no file
in this repository. §6.5 introduces it as this unit's obligation rather
than as an existing convention.

### 3.4 The seams this reuses, and the one it does not add

The lanes root is read from `LAUNCH_DIR`, the seam `scripts/launch`
already reads, with the same `~/.cache/gsp-lanes` default. No new
`GSP_*` name is introduced: ENS-GSP-SKEPTIC-001 FR-043's acceptance
froze that namespace corpus-wide, which `tests/install:714-720` records
in terms, and every per-invocation choice this unit needs arrives on
`sys.argv`. That is OD-GSP-COCKPIT-001-013.

The lane's own cache is read from the launch record, never from the
cockpit process's inherited `GSP_CACHE` — a cockpit run from a
storefront shell must not read a goose-config lane's evidence out of the
wrong cache. That is OD-GSP-COCKPIT-001-014.

## 4. Scope and non-goals

In scope: the read model (§5); the JSON CLI and the terminal UI over it
(§6); `ping`, `wake`, `sync` and the audit log (§7); the launch record
(§5.2); the operator-skill, README and manifest text FR-039 and FR-040
name.

**What this rework keeps, unchanged.** `libexec/gsp-cockpit` stays
stdlib-only Python (H-02); no new `GSP_*` environment name is
introduced (§3.4, FR-002); every value keeps its grade; §5.8's
redaction covers the prompt view exactly as it covers a log preview;
per-stream staleness (FR-044) is untouched by project-level
attribution; the audit log (§7.3) now also covers `sync`; the
responsive breakpoints (§6.4) and `NO_COLOR` (§6.5) apply to the step
strip exactly as to the rest of the screen; and `ping`/`wake`'s wake
semantics are unchanged — wake still addresses a stream, never a PR
group as a whole.

Out of scope, and each named because the owner named it: a browser UI;
attaching to or typing into a running agent; guide, stop, pause and
retry actions; workflow authoring; token or cost dashboards; arbitrary
shell execution; any change to how lanes are scheduled; MCP or
statusline integration; and the storefront workflow itself (H-06).

Four further exclusions this document adds:

- **No second scheduler.** `gsp` stays the only thing that starts a
  lane; `wake` starts one by calling the launcher, not by forking.
- **No new persistent state beyond §0.2's named writes.** The cockpit
  itself keeps no database, no cache of its own and no index; every
  refresh re-reads the files `bin/gsp` and `scripts/launch` write.
  Nothing here adds a second, cockpit-owned source of truth.
- **No cross-project view by default.** A cockpit resolves the projects
  it can name from the launch records it finds; it may read a second
  project's cache, limited to the caches its streams' own launch
  records name, per §0.4 item 5 (`OD-GSP-COCKPIT-001-015`,
  `OD-GSP-COCKPIT-001-014`).
- **No Agent Deck code, and no fork of it.** §8 row 1 and row 2 record
  why, against that project's own tree.

## 5. The read model

One snapshot, pure data, no screen in it. §6 renders it twice.

### 5.1 Identity

Four levels, each resolved from a named file and from nothing else.

**Project.** The pair (`GSP_REPO`, `GSP_CACHE`) read from a stream's
launch record (§5.2) where one exists. Where it does not — every lane
started before `launch.json` existed, and §2.2's majority case — the
cache half is **inferred** from the stream's own `log` instead, before
any fallback to `unattributed`: a line of the log that itself begins
with the `gsp: ` prefix `note()` writes (`bin/gsp:7445`, `:4610`, and
the equivalent for a spec loop's own checkpoint path) and carries one
of the three suffixes — `/pr<N>-round<N>.md`, `/case/pr<N>.json`,
`/specloop-pr<N>.state` — names the cache. **Only a line that begins
with that exact prefix is read; a path merely quoted inside the
`launch: args=` header, or echoed back by a reviewer's own captured
output, is never read as a cache, however closely its shape matches**
(FR-045, revised, closing the defect §2.8 item 2 found: v1.3's reader
matched the suffix anywhere in the log, with no check on which line
carried it). The matched path is canonicalized — made absolute, `~`
expanded — before it is used for anything else.

A project's identity is the pair (`GSP_REPO`, canonical `GSP_CACHE`),
never a string built from the repo's name and the cache's own
basename (FR-005, FR-045). Where a stream's own `repo` is unresolved
but its canonicalized cache equals the canonicalized cache of any
other stream that *does* carry a launch record, it takes that
record's `GSP_REPO`, graded `inferred` — one project per (repo,
canonical cache), never a second, `unknown`-repo project sharing the
same cache a real record already named (§2.8 item 1,
OD-GSP-COCKPIT-001-022). No file under any cache records its own repo
today (verified: `GSP_REPO` is read from the environment only,
`bin/gsp:10`, and no `scripts/launch` or `libexec/` helper writes it
to disk), so this cross-stream match is the only further source;
where it, too, finds nothing, `GSP_REPO` stays `unknown` and the
project's identity is (`unknown`, `<canonical inferred cache>`) — a
real project, grouped correctly by cache, not the reserved
`unattributed` bucket. **Only a stream whose log carries neither a
launch record's cache nor one of the `gsp: `-prefixed lines above is
`unattributed`** — a stream the amendment genuinely has no local
evidence for, carrying no run grouping and reading no cache at all,
per the owner's own rule that `unattributed` "remains only for a lane
with no such evidence," unless the further join below reaches it
first.

**The residue a cache-path line cannot reach.** A stream whose log
carries neither a launch record's cache nor a `gsp: `-prefixed
suffix line is not yet `unattributed`: where its log also carries both
`gsp: starting command '<cmd>' (pid N)` (`bin/gsp:6471`) and the
`launch: started=` header line, the two are combined into the exact
run id the attempt that process ran under would have carried —
`GSP_RUN_ID` is `$(date +%Y%m%d-%H%M%S)-$$` of the `gsp` process
`launch` `exec`s (`bin/gsp:95`), so reformatting `started` to that
pattern and appending the named pid reconstructs it precisely — and
that id selects the `$GSP_CACHE/incidents.log` and
`$GSP_CACHE/retro/ledger.tsv` rows carrying it; the project and run
then resolve from the PR or spec column those rows name, graded
`inferred` one step weaker than the cache-path line above, because the
join crosses two files by a reconstructed key rather than reading one
line directly (FR-057, OD-GSP-COCKPIT-001-024). A stream with neither
line, or whose reconstructed id matches no row in either file, stays
`unattributed` — the residue this document states rather than hides,
counted separately in the snapshot from the newly-attributed class.

**Run.** A PR number or a spec id. For a command whose own first
argument is a PR number (`gsp help`'s usage lines are the authority
for which commands these are), the run is that PR, taken from the
launch record's `argv`, or from the `launch: args=` log line where no
record exists. For `define`, `specpr`, `specloop`, `specreview`,
`build` and `impl` — the spec-linked commands — the run is a spec id
only when the command's own first non-flag token **looks like one**: a
filesystem path (`specs/…`), or a slug of letters, digits, `-` and `_`
with no internal whitespace; a token that is any other shape (prose,
a quoted brief, a flag's value) is never taken as a run id, because it
is not one (FR-045). This closes the defect §2.7 item 2 found: the v1.2
reader slugged whichever token came first, regardless of shape, which
is how a brief's own opening word (`__You`) and a path fragment
(`__home_agabuza_.cache_g…`) ended up as run names. **Once a token is
confirmed path- or slug-shaped, it resolves to a spec id through the
corpus's own index** — reading the declared id straight out of the
checkout at that path, the same lookup `bin/gsp` already performs
twice, `grep -m1 '^\*\*Specification ID:\*\*' "$f"` (`bin/gsp:9923`,
`:10088`) — rather than slugging the path itself, which is why a
`build`/`impl` lane naming
`specs/features/gsp-cockpit/GSP_COCKPIT_SPECIFICATION.md` now shows
`ENS-GSP-COCKPIT-001` instead of the slugified path beside it (§2.8
item 4, FR-058, OD-GSP-COCKPIT-001-025); where the checkout cannot be
read at that path, the run falls back to the file's own base name
rather than failing closed. A spec-linked lane is additionally
**tied to its PR once the log or the cache names one for it** — a
`specpr`/`specloop`/`build`/`impl` run's own cache
carries a PR number the moment a PR exists for it (a round file, a
case file, a receipt), and from that point the run is shown under that
PR rather than under its spec id alone; before that point it is its
own group, named by its spec id, exactly as a spec-only run with no PR
yet must be (§5.9). Nothing here guesses a PR from a number that merely
looks plausible: the PR must be named by a cache path or a log line the
same way §5.1's project inference requires. Anything that resolves to
neither a PR nor an inferable spec id is the reserved run `unlinked`.

A run named `unlinked` is shown with its stream's tag and command, never
folded into another run, and never attributed to a PR on a similarity
guess. A run's PR group, once it has a PR, additionally carries the
title and state §5.12 may supply; a spec-only group carries neither,
by construction, until it has a PR.

**Stream.** A directory under the lanes root is a stream only if it
holds at least one of `log`, `status`, `pid` or `launch.json` — the
files `scripts/launch` writes (FR-002); a directory holding none of
them is not read, not shown and never a stale reason. A directory
named `<tag>.old.<digits>` — the operator's drivers rename a finished
run this way before reusing its tag — is an earlier attempt of stream
`<tag>`, hidden until `<tag>` is expanded like any attempt, and is
never a stream of its own (FR-043, OD-GSP-COCKPIT-001-016). A `gsp`
run with no lane is not discoverable from a local file — no `gsp`
process writes its run id anywhere a reader can find it, and the
pid→`run-<id>-<pid>.ledger` bridge only closes while the `pid` file
exists — so a cockpit shows exactly the streams the lanes root holds,
and FR-006 says so rather than promising a view of runs it cannot see.

**Attempt.** The rows of `$GSP_CACHE/retro/ledger.tsv` and the
`$GSP_CACHE/attempt-<run-id>-<k>.log` files that carry the stream's run
id. For a live stream the run id resolves from the `pid` file, because
`GSP_RUN_ID` is `<timestamp>-<pid>` of the `gsp` process that `launch`
`exec`s (`bin/gsp:95`, `scripts/launch:101`). For a finished stream the
pid is gone, so attempts resolve by the run's PR column instead, and the
run id is `unknown`.

### 5.2 The launch record

`scripts/launch` writes one more file into the run directory it already
creates, before it starts the lane:

`<lanes-root>/<tag>/launch.json`, mode 600, holding `tag`, `gsp` (the
absolute path it resolved), `argv` (an array, not a quoted string),
`cwd`, `started` (the same ISO value the log's third header line
carries) and `env` — a map of **only** the `GSP_*` names in the
launching environment, plus `LAUNCH_DIR` and `LAUNCH_GSP`.

Four properties make it safe and small.

- **It is best-effort.** A write that fails prints nothing and starts
  the lane anyway, exactly as `circuit` and `gsp_case` degrade around a
  missing module. Wake then reads "unavailable — no launch record", and
  the stream's project is `unattributed`.
- **JSON is written by the helper, not by bash.** `launch` calls
  `gsp-cockpit record-launch`, resolved beside the `gsp` it has already
  resolved to an absolute path. H-02 keeps JSON construction out of
  shell, and a missing helper is the degradation above.
- **`GSP_*` only.** `DASHSCOPE_API_KEY` and `OPENAI_API_KEY` are not
  `GSP_*` and are never captured. Mode 600 holds regardless, because a
  `GSP_*` value is still the operator's own path layout.
- **Nothing already written changes.** The three log header lines, the
  `status` format, the refusal of a running tag, the printed paths and
  the exit codes are untouched (§0.2).

It is written in the first PR, not the third, because §2.4's project
level needs it and because every fixture in the suite is built around
it. That is OD-GSP-COCKPIT-001-008.

### 5.3 Lifecycle

One value per stream, from the `status` and `pid` files alone.

| Value | Evidence |
|---|---|
| `starting` | run directory exists; no `pid`, no `status` content |
| `running` | no `DONE` line; `pid` names a live process |
| `orphaned` | no `DONE` line; `pid` names a dead process |
| `finished` | `DONE`, and `exit=0` |
| `needs-owner` | `DONE`, and `exit=7` |
| `failed` | `DONE`, and any other `exit=<rc>` |

`orphaned` is the 22-of-23 class §2.2 counted: the supervisor died
before it could append, so the lane's outcome is unrecorded and
unrecoverable. It is shown as its own state and never as `failed`,
because no exit code was ever written and inventing one would be the
mass-failure mistake §5.7 forbids.

`needs-owner` is split out because 41 lanes are in it and because
`bin/gsp:11133` already gives exit 7 that exact meaning: a Skeptic
resolution did not finish and `gsp skeptic <pr>` clears it. The row the
operator needs is "this one is waiting for you", not "this one broke".

The `exit=` line's signal field is optional in the data (§2.2), so the
parser reads the number and treats a trailing word as a label.

### 5.4 Health

Health answers "is the process there", and only that.

| Value | Evidence |
|---|---|
| `alive` | `kill -0` succeeds and `/proc/<pid>/stat` corroborates |
| `dead` | the pid file exists and the process does not |
| `not-applicable` | the stream reached a terminal lifecycle value |
| `unknown` | no pid on disk and no terminal state |

A pid alone is not trusted. Linux reuses pids, and a lane directory can
outlive a reboot by days (§2.2's 19,064-minute log). So `alive` requires
the pid to be live **and** `/proc/<pid>/stat`'s start time to be no
earlier than the lane's own `launch: started=`, **and**
`/proc/<pid>/cmdline` to name the `gsp` path the launch record holds.
Any one of those failing makes the value `dead`, never `alive`.

A terminal stream carries `not-applicable` and keeps it across refreshes
— a finished lane has no process to be healthy, and reporting `dead` for
one would read as a new failure.

The lane's process **group** is reported beside the pid, from
`/proc/<pid>/stat`'s `pgrp` field, because the lane leader is its own
group leader by construction (`scripts/launch:99-101`) and a group with
no members but the leader is a different picture from one with a model
call under it.

### 5.5 Progress, and an expected wait

Progress is a timestamped event, never a file mtime. An mtime moves when
a reviewer prints a spinner frame; the operator needs to know whether
anything was *achieved*.

| Event | Source | Row meaning |
|---|---|---|
| a model call ended | `retro/ledger.tsv` | recipe, class, exit, seconds |
| a model call ended | `run-<id>.ledger` | the same, keyed to one run |
| an incident was filed | `incidents.log` | kind, subject, result |
| a round file appeared | `pr<N>-round<R>.md` | round `R` was written |
| a loop checkpointed | `specloop-pr<N>.state` | phase, round, sha, iteration |
| a finding changed | `case/pr<N>.json` | status, `last_reviewed_sha` |

A ledger row's columns are 1 the epoch, 4 the recipe, 6 the class, 7 the
exit and 8 the seconds; an incident row's are 1 the time, 3 the kind, 4
the subject and 5 the result. A checkpoint also carries `updated`.

Both tab-separated sources are read by **column position**, and a row
shorter than the full width has its trailing correlation columns treated
as absent rather than mis-indexed — §2.2 measured 1,619 six-column rows
against 921 twelve-column ones. The PR is column 11 of a ledger row and
column 10 of an incident row; the `kind` vocabulary is open, because 18
distinct kinds are on disk where `incident()`'s own comment
(`bin/gsp:328`) lists 8.

**An expected wait is not a stall.** A stream is `waiting` — its own
value, beside health, not instead of it — when one of these holds:

- its log's last `wait_for_provider` line (§3.3) is `is over its limit.
  Waiting up to <N>m` or `still limited; <N>m of budget left`, and no
  later progress event followed it. The budget `<N>` is read from the
  line itself, so the wait's own deadline is the comparison, not a
  guess;
- a `$GSP_CACHE/quota/<key>.json` snapshot or
  `$GSP_CACHE/providers.json` cooldown names the provider of its newest
  ledger row as limited or cooling.

The wait reason is always shown with the wait, because "waiting" with no
reason is the ambiguity this document exists to remove.

### 5.6 The stall threshold, and the suspend problem

The threshold is `timeout_for(<recipe>)` — ENS-GSP-HARD-001 FR-005's
per-role budget at `bin/gsp:1367`, which is 1200 s for `spec-author`,
1500 s for the six review, verify, draft and amendment roles and for
`skeptic`, 2400 s for `pr-fix` and `spec-write`, 5400 s for `impl`, and
600 s otherwise. The recipe is the one named by the stream's newest
ledger row; where there is none, the catch-all 600 s applies. No second
table of seconds is written here (OD-GSP-COCKPIT-001-012), and the
`GSP_TIMEOUT_<ROLE>` override `timeout_for` already honours is honoured
by reading the function's own inputs rather than re-deriving them.

`stall-suspected` requires all of: a last progress event older than that
threshold; health `alive`; and no `waiting` value from §5.5. Each of the
three is shown with its evidence and its age.

**A machine suspend cannot be told from a stall by any stateless local
read, on the owner's own platform.** Measured 2026-12-02 under WSL2,
`CLOCK_BOOTTIME` and `CLOCK_MONOTONIC` are equal and
`/proc/stat`'s `btime` plus `/proc/uptime` equals wall time to 0.1 s, so
neither counter records a suspended interval. The honest answer is
therefore not to suppress the value but to qualify it: every
`stall-suspected` carries a `clock_continuity` field of `observed` or
`unknown`. The TUI holds the previous refresh's (wall, monotonic) pair
in UI state, so a wall-clock jump exceeding the monotonic delta is
`observed` and its seconds are reported and subtracted from the age; a
one-shot CLI invocation has no previous pair and reports `unknown`. A
`stall-suspected` with `clock_continuity: unknown` renders differently
from a confirmed one. That is OD-GSP-COCKPIT-001-010.

### 5.7 Evidence grades, and staleness

Every value in the snapshot carries a grade — `reported` where a file
states it, `inferred` where this document derives it from a file, and
`unknown` where nothing on disk holds it. §3.3's table is the per-source
assignment; no value is emitted without one.

Staleness is scoped to what cannot be read. When the lanes root itself
cannot be listed, the **whole snapshot** is stale (FR-015): every
stream keeps its last-known values when the current TUI session
supplied them, otherwise emits `unknown`; no lifecycle or health value
moves, every action is disabled, and no new failure is inferred. When
one stream's own source cannot be read, only **that stream** is stale
(FR-044): it keeps its own last-known values or emits `unknown` by the
same rule, carries one stale reason naming the source, and has its own
actions disabled — every other stream stays live and keeps its
actions. A fresh CLI invocation has no prior session to carry
last-known values from, so it emits `unknown` rather than a fabricated
carry-over. An unreadable lanes root is "cannot read", which is a
different empty state from "no lanes" and from "loading" (FR-030).

### 5.8 Redaction

A log preview is never raw. Before any line of a lane log or an attempt
log reaches a snapshot, a preview or the JSON:

- terminal escape sequences are removed — CSI, OSC, DCS, single-shift
  and the bare control characters other than tab and newline;
- a value matching a secret shape is replaced by a fixed mask that
  states what was masked and never how long it was: the assignment forms
  of the repository's own `DASHSCOPE_API_KEY` and `OPENAI_API_KEY`
  (§3.3), a GitHub token prefix (`ghp_`, `gho_`, `ghs_`, `ghu_`,
  `github_pat_`), an `sk-`-prefixed vendor key, an `Authorization:`
  header value, and any `*_API_KEY`, `*_TOKEN` or `*_SECRET` assignment.

The pattern set is this document's own because the repository has none
to reuse (§3.3). It is `libexec/gsp-cockpit`'s single copy and the
suite's fixtures drive it directly, so the list lives in one place
(OD-GSP-COCKPIT-001-011).

### 5.9 The snapshot, and what the refresh path may not do

One JSON document per refresh: a schema version — **2** as of this
amendment, up from v1.0–v1.2's `1` — the refresh's own timestamp, the
clock-continuity pair, a stale flag with its reason set only when the
lanes root itself cannot be read, counts of running / waiting /
attention / hidden-by-filter, and a tree of projects → **PR groups**
(or a spec-only group, named by spec id, where a run has no PR yet) →
**workflow steps** (§5.16) → **agent calls** (§5.11), each node
carrying its values with their grades, its evidence with ages and
exact timestamps, its own stale flag and reason where its own source
could not be read, and its redacted preview. A PR group additionally
carries its TL;DR (§5.10), its title, state, started, finished and
duration (§5.12), and its branch and head when §5.12 has recorded
them; the former `streams`/`attempts` levels are unchanged in meaning —
a stream is still one lane tag and an attempt still one ledger row or
attempt log (§5.1) — and now nest under the agent call they belong to
rather than directly under the run.

**What a v1 consumer sees.** Every v1 key (`schema`, `refreshed`,
`refreshed_at`, `lanes_root`, `clock`, `stale`, `stale_reasons`,
`actions_enabled`, `stale_streams`, `empty`, `attention`, `projects`)
still exists and still means what it meant; `schema` reads `2`, and a
reader that does not check it will find the former `runs` level
renamed to carry a PR group's new fields and will find `unlinked` and
`unattributed` streams grouped exactly as before. `tests/cockpit`
asserts both faces agree on the v2 shape (FR-019, unchanged); no v1
fixture is kept running against the new schema, because `gsp cockpit`
has exactly one consumer pair, the CLI and the TUI, both updated in the
same PRs as the builder (FR-055).

The refresh path makes no model call, no `gh` call, no subprocess that
touches the network, and no write of any kind. It reads local files,
`/proc`, and the clock. `gsp status`, `gsp case build`,
`libexec/gsp-quota`'s live endpoints and `gsp cockpit sync`'s own `gh`
call (§5.12) are all therefore excluded from it, whatever they would
add (OD-GSP-COCKPIT-001-005) — `sync` is a separate, explicit,
operator-triggered command that writes its result to a file the next
refresh reads; it is never called from the refresh path itself.

### 5.10 The TL;DR

One line, at most 150 characters, per run (a PR group once it has a
PR, a spec-only group before that), describing what that run is
specifically doing — the owner's own example: "Review round 2 of
#248 'scope staleness…' on claude-sonnet-5; 1 MAJOR open from round
1." It is a **deterministic composition from recorded facts**, never a
model call: the recipe and provider/model of the run's newest agent
call (§5.11), the round or phase number from the progress source that
names it (§5.5), and the open-findings count by severity from the case
file (ENS-GSP-CONT-001 FR-001) where one exists for the run's PR.
`OD-GSP-COCKPIT-001-019` settles this over the owner's own
alternative — a model-written summary — because the refresh path may
make no model call (§5.9, FR-018) and a TL;DR has to be readable on
every refresh, including the one immediately after a crash; a later
record may still specify an optional model-written line, produced
outside the refresh path by an existing `gsp` role, falling back to
this one, but none is specified here.

It is **written by `bin/gsp`, not by the cockpit**, at the same
step-boundary call sites that already write a round file, a
checkpoint, a ready-ack or a skeptic verdict (`bin/gsp:7445`'s review
round, the `fix` arm's own round write, `ready`'s and `skeptic`'s own
writes) — composing the line from the local variables those sites
already hold, and best-effort overwriting
`$GSP_CACHE/pr<N>-cockpit-tldr.txt` (or the spec-id-keyed equivalent
for a run with no PR yet) with the newest one. This is why it is
**stable across refreshes**: the cockpit only ever reads the file the
last step boundary wrote, never recomputes it, so a later cache
cleanup that removes the round file a past TL;DR was composed from
does not change or blank a TL;DR already shown. Grade: `inferred` —
the facts behind it are each `reported` or `inferred` on their own
terms, and the composition is this unit's own derivation of them, not
a single file's direct statement.

**Where no stored line exists.** §2.8 item 5 found every one of 525
runs reading `No TL;DR recorded`, because a lane older than
`bin/gsp`'s four step-boundary writes — or started by a `gsp` that
predates them — never gets the file, however much it has otherwise
recorded. Rather than leave such a run blank, the cockpit itself
composes the **same deterministic line**, in memory, from whichever of
the facts above it already has for that run, graded `inferred`, for
that one response; `gsp cockpit sync`, the moment it next runs for
that run, best-effort persists the composed line into the same path,
so a later refresh finds a stored line and stops recomposing
(FR-059, OD-GSP-COCKPIT-001-026). A stored line — from `bin/gsp` or
from a prior `sync` — always wins over a freshly composed one. The
refresh path itself still writes nothing to disk and still calls no
model; only `sync`, already a write-permitted action outside the
refresh path (§5.9, FR-056), persists the fallback. A run with
neither a stored line nor enough recorded facts to compose one shows
`No TL;DR recorded` (FR-046).

### 5.11 The call-start record, and every agent call

**The gap, verified.** §2.7 confirms no file at a stable path records
that a model call has started: the attempt log
(`$GSP_CACHE/attempt-<run-id>-<k>.log`) is written only after the
attempt is classified, and only when it was not `ok`
(`bin/gsp:2904-2911`). A running call is therefore invisible to every
existing source until it already finished.

**The smallest addition.** Before `goose_run` starts the `goose run`
process for an attempt, `bin/gsp` appends one row to
`$GSP_CACHE/retro/inflight.tsv`: the ISO start time, the recipe, the
`provider/model` pin, the session id if one is already known (usually
not — `_CORR_SESSION` defaults to unknown until attribution resolves
after the call, `bin/gsp:125`), a prompt reference (the recipe's own
absolute path and its `version:` field, §5.13), and `corr_fields()`'s
five correlation columns, keying the row to the same run id, command,
PR, round and session the end-of-call ledger row beside it already
carries (ENS-GSP-TELE-001 FR-015). After the attempt's classification
and its existing ledger/incident writes, `bin/gsp` removes that one
row, best-effort, exactly as a lane's own `pid` file is removed on a
clean end (§5.3). Both writes degrade the way every write in this
document does: a failure prints nothing and the attempt proceeds
(FR-047). This is `OD-GSP-COCKPIT-001-020`: the record is new and
small, and is never a field added to ENS-GSP-TELE-001's own
`cap-invocations.jsonl` (§0.3).

**Agents.** For each workflow step (§5.16) the snapshot lists every
agent call reaching it: role, recipe, provider/model, Goose session id
(from `inflight.tsv` where known, else from the matching ledger row
once the call ends, else `unknown`), started, finished-or-running,
duration, outcome class, attempt number, and "what it is doing" —
composed as `<role> on <PR or spec> round/step <n>: <step name>`,
read from the same recorded progress markers §5.16 derives the step
strip from, never guessed. A row with an `inflight.tsv` entry and no
matching end-of-call ledger row yet is `running`, visible before it
finishes, which is the property §2.7 item 4 asked for.

### 5.12 PR title, state, sync, and a PR group's finish time

**Two sources, not one, per `OD-GSP-COCKPIT-001-018`.** First,
opportunistically: at each point `bin/gsp` already calls `gh` for a
PR it is working on — the `state_pr_list` memoised `gh pr list
--json number,title,headRefName` (`bin/gsp:4779-4784`), the skeptic
metadata snapshot's `--json headRefName,headRefOid,files,title,body`
(`bin/gsp:10157`), and the `--json state` calls at `bin/gsp:4081` and
`:4781` — the field this unit needs is already in the response it
already fetched; `bin/gsp` additionally writes it to
`$GSP_CACHE/pr<N>-cockpit-sync.json`, best-effort, alongside whatever
it already does with the response. Because these sites carry
different field subsets of the same response — `state_pr_list` has no
`title`, the `--json state` calls have neither — every write merges
into whatever the file already holds rather than replacing it, so a
`state`-only write never erases a `title` an earlier site recorded, or
the reverse (FR-048). Second, explicitly: `gsp cockpit
sync [<pr>...]` makes **one bounded `gh pr list --repo <REPO> --json
number,title,state,headRefName,headRefOid,mergedAt,closedAt` call per
repo**, limited to the PR numbers the cockpit's own tree currently
names, and merges every result into the file the same way. Neither
path runs inside the refresh path (§5.9); `sync` is a third action
beside `ping` and `wake`, confirmed by naming the repo and audited the
same way (§7.4, FR-048). `sync` additionally best-effort writes
§5.10's fallback TL;DR, for any run it covers that has no stored line
yet (FR-059).

ENS-GSP-PROV-001's own `gsp receipts` is not this source: its one
batched `gh pr list` (that document's FR-005) fetches no `title` field
and only ever returns a PR whose body already carries both of two
marker lines, which excludes by construction the PRs still mid review
that this unit's default view most needs (§0.3). `gsp cockpit sync`
borrows FR-005's shape — one batched list call, not one view call per
PR — over a different, cockpit-owned population.

**Finish time.** A PR group's `finished` is the last recorded step's
own end timestamp (ready-ack, the last skeptic verdict, or the last
round file — whichever recorded event is newest), graded `inferred`,
until a sync result exists and reports the PR `MERGED` or `CLOSED`,
at which point `finished` is that sync's own `mergedAt`/`closedAt`,
graded `reported`, and supersedes the inferred value. A PR with
neither reads `finished: running` and shows no duration yet; `started`
is the run's earliest recorded event (the launch record's `started`,
or the first round file where there is none). `duration` is
`finished − started` where both are known, `unknown` otherwise
(FR-048).

### 5.13 Prompts

For each agent call (§5.11) the preview shows the prompt it used:
the recipe name and its absolute file (`recipe_file`, `bin/gsp:887`),
the recipe's own `version:` (`recipe_version`, `bin/gsp:901-906`) —
the same drift fact FR-026 already protects elsewhere in `gsp` — the
parameters `bin/gsp` passed (the max-turns cap and its source, the
context limit, the provider/model pin, all already resolved and
recorded by §5.5's and §5.11's sources), and the operator's own
focus or brief text, read from the stream's recorded `argv` (the
launch record where one exists, the `launch: args=` log line
otherwise) or, for a brief gsp hands a recipe through a file rather
than argv (`skeptic_ask_gate`, `bin/gsp:3881-3920`), from that file's
own recorded path. `OD-GSP-COCKPIT-001-021` settles this over the
owner's other alternative — a per-call prompt file `gsp` writes —
because every piece the rendered prompt needs is **already recorded
somewhere**: the recipe file is a path in the repository, the
parameters are already resolved into variables these other sections
read, and the brief is already in the argv or the file gsp already
wrote for it. Rendering the prompt is therefore a pure composition
over existing evidence (§6.2), **introducing no new cache artifact**
and so needing no retention rule of its own — the question the owner
asked this amendment to settle. The full text is viewable in the
preview, scrollable, and redacted by §5.8's existing pattern set
exactly as a log preview is (FR-049).

**An ended call's `recipe_file` and `version`.** §2.8 item 11 verified
the view is already reachable from the keyboard and already scrollable
— that promise held — but found `recipe_file` and `version` shown only
for a call still in `inflight.tsv`; once the call ends and the marker
is removed (§5.11), both read as absent, which is most calls, since
most have ended by the time anyone looks. Settled (FR-049, revised;
`OD-GSP-COCKPIT-001-032`): `version` is read from
`$CACHE/fallback.log`'s own existing sixth column, joined by the same
five correlation columns (ENS-GSP-TELE-001 FR-015) this unit already
reads elsewhere — a new read of a file `bin/gsp` already writes, never
a new write and never a new field in any file. `recipe_file` is
inferred from the stream's own checkout for every role except a
PR-review role, whose recipe may have run from a per-PR review clone
whose absolute path was never recorded anywhere
(`bin/gsp:895-908`'s own comment states the risk a reused guess would
reintroduce); a PR-review role's ended call therefore reads
`recipe_file: unknown` rather than a guess, never a second
`$RECIPES`-resolution table of this unit's own (parallel to FR-012's
refusal for the stall threshold).

### 5.14 Retention: the one `clean)` line, not a rule of this unit's own

§5.10's TL;DR file and §5.12's sync file are the only new artifacts
this amendment adds to `$GSP_CACHE` that are keyed to a PR and can
outlive it; `retro/inflight.tsv`'s rows are removed by the write that
created them (§5.11) and need no sweep. Per `OD-GSP-COCKPIT-001-015`
answer 3 (unchanged) and the ask points this PR disposes of, no new
retention schedule is defined here: `bin/gsp`'s existing `clean)` arm,
in its bare-`<pr>` form, already removes a PR's case file and
escalation summary (`rm -f "$(case_path "$1")"
"$CACHE/case/pr$1-escalation.md"`, per ENS-GSP-CONT-001 FR-007) beside
its round files and locks; this amendment adds one more line there,
removing `$CACHE/pr$1-cockpit-tldr.txt` and
`$CACHE/pr$1-cockpit-sync.json` the same way, for the same PR, in the
same command (FR-050). `--locks`/`--states`/`--ledgers`/`--gates-tmp`/
`--attempts` (ENS-GSP-PROV-001 FR-011 to FR-013) are untouched; neither
new file matches any of those five classes.

### 5.15 The default view, and how ordering is reconciled with it

**The default view is active work.** A group — a PR group or a
spec-only group — is shown by default when its own class is `running`,
`waiting`, `stall-suspected` or `needs-owner`, or when it finished or
failed inside a bounded recent window: 24 hours by the newest event any
of its streams recorded. `tests/cockpit` fixes this window as a named
constant in `libexec/gsp-cockpit`, not a `GSP_*` environment name
(§3.4 holds); an operator who wants a different window passes it on
the command line (`--since <hours>`, consistent with every other
per-invocation choice this unit reads from `sys.argv`, §3.4), never
from the environment. One key, `H`, toggles the full, unfiltered
history on and off; `h`/`l` keep their existing meaning of collapse
and expand (§6.6), so the new key is deliberately not a collision with
them (FR-051).

**Order.** Running groups first; then the attention states (`waiting`,
`stall-suspected`, `needs-owner`), each ordered by the age of its
oldest attention-causing evidence, oldest first; then the rest, most
recent activity first. History, once toggled on, is newest first
within it. The header's running/waiting/attention/hidden-by-filter
counts (§5.9, §6.3) are computed over the same classes.

**Reconciling "no automatic reordering while live."** v1.0's §6.3
promised a tree that never reorders on its own, written for a model
where the default view showed every stream and only selection mattered.
That promise cannot hold alongside a default view whose entire point is
"running first, most recent next": `OD-GSP-COCKPIT-001-017` narrows it
to what it was actually protecting — **selection and expansion survive
a reorder**, exactly as FR-024 already requires, rather than the row
order itself being frozen. Order is recomputed every refresh from each
group's own current class and recency; a group's row may move, its
selection does not, and nothing about this needs the refresh period
itself to change.

### 5.16 Workflow steps, derived from recorded events only

A PR group's workflow is a sequence of steps, each one a recorded
event: a spec PR opening, a review round's file, a fix round's file, a
ready-ack, a Skeptic verdict — the same six sources §5.5 already reads,
read here as a sequence rather than as a bag of events. A step that has
not yet run is shown — as a pending box, never a guessed outcome — only
where the **command's own fixed phase order** makes the next step
certain: `gsp loop` and `build-pr`'s own ladder alternates review and
fix until a round reads clean, then always runs `ready` and then always
`skeptic` (`bin/gsp`'s `loop)`/`ready)`/`skeptic)` arms encode this
order; no configuration varies it); a `specloop`/`specpr`/`specreview`
run's own ladder is the same shape over spec-review and spec-fix
rounds. So the moment a fix round for round `R` is running, "review
`R+1`" is certain and shown pending, and "ready" and "skeptic" are
always the two certain final boxes of any PR still short of them — the
owner's own worked example,
`[✓ spec]──[✓ review 1]──[● fix 1]──[○ review 2]──[○ ready]──[○ skeptic]`.
Nothing beyond the next certain step is ever shown pending; a round
count or a verdict this unit cannot yet see is not invented. This
narrative copy of `bin/gsp`'s own ladder is not left to drift on its
own: `tests/cockpit` asserts the order agrees with `bin/gsp`'s
`loop)`/`ready)`/`skeptic)` arms, the same way FR-012 pins the stall
threshold to `timeout_for` rather than defining a second table
(FR-052).

**When a recorded step itself is `done`.** §2.8 item 7 found a step
reading `current` after its own only agent call had already finished,
because that reading came from whether the step's *group* was still
in a live class, not from the step's own evidence. A step is `done`
once **every** agent call that reached it (§5.11) carries a recorded
end — a matching end-of-call ledger row, not merely the removal of its
`inflight.tsv` marker, since that removal can race the ledger write by
construction (§9's own "crash between the two" row) — independent of
whether the group it belongs to is still live. A step with no agent
call that has yet ended is `current` only when it is also the group's
own last recorded (or FR-052's certain-next) step and the group is
itself in a live class, exactly as before; this changes nothing for a
group genuinely still mid-step, since such a step by construction has
no call with a recorded end yet (FR-061, `OD-GSP-COCKPIT-001-028`).

### 5.17 A PR group's class, and its precedence

A PR group's compact state (§6.3's tree row, §5.9's attention counts)
rolls up its member streams' own states, worst first — `failed`,
`orphaned`, `needs-owner`, `stall-suspected`, `waiting`, `running`,
`starting`, then `finished` — exactly as a stream's own lifecycle
already reads (§5.3). §2.8 item 6 found this alone could contradict
the PR itself: `pr250` read `failed` although the PR was `merged`,
because one already-superseded stream's `exit=143` outranked
everything else under that order, with no check of what §5.12 had
since recorded. The **group's own** class is therefore computed with
this precedence:

1. a synced terminal PR state (`merged` or `closed`, from §5.12's
   `sync`) outranks every stream state and is the group's class
   directly;
2. failing that, a later-timestamped successful step (a clean round, a
   ready-ack, a clean Skeptic verdict — §5.16's own event order) that
   postdates a stream's failing exit outranks that earlier failure,
   and the group's class is that later step's own outcome;
3. failing both, the worst-first order above applies exactly as
   today.

The failing stream itself is never hidden by any of the three: it
keeps its own `failed` (or other) row, visible under the group,
unchanged — only the group's own summary class moves (FR-060,
`OD-GSP-COCKPIT-001-027`).

## 6. The two faces

### 6.1 The JSON CLI

`gsp cockpit snapshot [--json] [--since <hours>] [--all]` prints
§5.9's document; without `--json` it prints the same data as aligned
text; `--all` disables §5.15's default-view filter, the CLI's own path
to the `H` key. `gsp cockpit inspect <id>` prints one node's overview;
`gsp cockpit events <id>` prints its progress events, newest last;
`gsp cockpit sync [<pr>...]` makes §5.12's one bounded `gh pr list`
call per repo. An `<id>` is a stable address of the form
`<project>/<run>[/<step>[/<agent-call>[/<attempt>]]]`, where `<run>` is
a PR group or a spec-only group's spec id; the TUI shows the id of the
selected row so the two faces can be compared by hand.

Both faces read one snapshot builder, so "the CLI JSON agrees with the
TUI's evidence for the same snapshot" is a property the suite asserts
over a fixture rather than a claim (OD-GSP-COCKPIT-001-003, FR-020).

### 6.2 Rendering is a pure function

`render(snapshot, ui_state, width, height) -> list[str]` — a grid of
text rows, no terminal, no `curses` call, no clock read, no file read.
`curses` is confined to a thin driver that reads keys, calls `render`
and paints the rows it returns. Every layout, breakpoint, truncation,
colour decision and empty state is therefore testable headlessly
(OD-GSP-COCKPIT-001-002), and the suite drives all of them that way.

### 6.3 Layout

A quiet two-pane workspace. The left tree takes 32–38% of the width and
holds project → PR group (or spec-only group) → workflow step → agent
call, with a call's own attempts hidden until expanded. The right pane
previews the selected node under four tabs: Overview, Events, Log,
Plan — Plan is the step strip (§6.7) for a PR group, now also the
first content of Overview (`OD-GSP-COCKPIT-001-030`), and an agent
call's own prompt view (§5.13) under its Log tab.

The header carries `GSP COCKPIT`, live-or-stale state, and the
running/waiting/attention/hidden-by-filter counts (§5.9, §5.15); below
it, the selected project and run, its state, and its own TL;DR
(§5.10). The footer carries the keys that apply right now. A tree row
carries, in order: a symbol, the name, a compact state, and the age of
the last progress event; a PR group's row names itself
`#<N> <title, truncated> <state> <finish time>` — the title sits
immediately after the number, ahead of state and time, so a width
budget truncates the *title* in place rather than dropping it whole
(§2.8 item 8, FR-062, `OD-GSP-COCKPIT-001-029`); a spec-only group
keeps `<spec id> <state> <finish time>`, having no title to place. A
project row's displayed name is `<repo>` reformatted `owner/repo`
where a repo is known (verbatim — `GSP_REPO` is already in that
shape), or the project's own id string where it is not; the id itself
is unchanged as the row's `<id>` address (FR-017) — only the label a
human reads changes.

**Age.** Wherever a row or a field shows the age of its last progress
event, it reads in one format, never sliced to fit a column: `<n>s`
below 60 seconds, `<n>m<ss>s` below one hour, `<n>h<mm>m` below 48
hours, `<n>d<hh>h` at or above 48 hours. The column showing it is
sized to the longest string the format can produce, not the reverse
(§2.8 item 10, FR-064, `OD-GSP-COCKPIT-001-031`).

Selection and expansion survive a refresh (FR-024); row order itself
is recomputed every refresh per §5.15, which narrows v1.0's "nothing
reorders while live" to selection and expansion alone. Finished groups
outside §5.15's default window are hidden until `H`; a finished group
inside it is shown, collapsed by default. The attention filter keeps a
matching node's ancestors visible so the match is reachable. A long
name truncates in the tree and appears whole in the preview.

Overview opens with §6.7's own step strip, above everything else
below — the TL;DR, the PR title, number and state (or the spec id, for
a spec-only group); the branch and head when §5.12 has recorded them;
the current step and the objective; health and progress evidence with
ages and exact timestamps; round count; open findings by severity from
the case file (ENS-GSP-CONT-001 FR-001); the last verdict and the last
Skeptic verdict; the blocker or wait reason; the agents that touched
this PR, each with its session id (§5.11); and the recent events
(§2.8 item 9, FR-063, `OD-GSP-COCKPIT-001-030`). Missing context, at
any field, reads `No context reported` or, for a single missing
value, `unknown` — never a guess, and no model is called to fill
either (FR-054).

### 6.4 Responsive breakpoints

| Terminal | Layout |
|---|---|
| ≥120 columns and ≥28 rows | the split pane |
| 80–119 columns | a narrow split, or a list/detail toggle |
| 40–79 columns | a compact list, detail on Enter |
| <40 columns or <12 rows | a resize hint and a one-line summary |

The last row never crashes and never loses the selection. A resize from
160 to 80 to 45 columns keeps the selected node selected (FR-027). The
step strip (§6.7) wraps onto a second row at the 80–119 and 40–79
breakpoints and scrolls, selection-following, below 40 columns, rather
than truncating a box illegibly (FR-053).

### 6.5 Colour, and the words beside it

Muted gray for structure, cyan for focus, green for healthy, amber for
waiting or a suspected stall, red for failure. One-cell borders. A
symbol or a word always accompanies colour, so no state is carried by
hue alone. `NO_COLOR` and a terminal that cannot render the glyphs each
select an ASCII fallback, and the monochrome rendering states every
state in words. Agent Deck's glyph conventions are taken as conventions:
running `●`, waiting `◐`, idle `○`, error `✕`, stopped `■`, and the
chevrons `▾` and `▸`; the step strip (§6.7) adds `✓` for a step's own
done state, reusing `●`/`○` for a step's current and pending states.

### 6.6 Keys

Up/down or `j`/`k` move. Left/right or `h`/`l` collapse and expand. Tab
changes focus. Enter opens detail and never attaches. `1`–`4` pick a
tab. `/` searches. `!` toggles the attention filter. `H` toggles the
full history outside §5.15's default view. Within a PR group's step
strip — on the Plan tab or on Overview, which opens with the same
strip (§6.3, `OD-GSP-COCKPIT-001-030`) — `[`/`]` move the step
selection (§6.7). `p` pings. `w` wakes,
with a confirmation. `s` syncs the selected project's repo, with a
confirmation naming the repo (§7.4). Esc goes back or cancels. `?`
shows help. `q` quits and leaves every lane running.

While a text field is editing, it owns every key, so a `w` typed into a
search box never wakes anything. Every command shows its target before
it runs and its outcome after.

### 6.7 Workflow steps as connected boxes

Per PR group, the Plan tab — and, since this amendment, Overview,
which opens with the same strip above its own fields (§6.3,
`OD-GSP-COCKPIT-001-030`) — renders §5.16's step sequence as a row of
connected boxes, each a recorded or certain-next step:
`[✓ spec]──[✓ review 1]──[● fix 1]──[○ review 2]──[○ ready]──[○ skeptic]`
— done (`✓`), current (`●`, §6.5's running glyph) and pending (`○`,
§6.5's idle glyph); `✓` is new vocabulary this amendment adds for a
step's own completed state, which §6.5's stream-level table has no
equivalent for. The strip is produced by the same pure `render`
function as everything else (§6.2): it is a function of the
snapshot's step list and the UI's selected-step index alone, with no
`curses` call or clock read of its own, so the suite drives every
width and every step count headlessly (FR-053).

`[`/`]` move the selected box left and right; the selection wraps
neither past the first nor the last box. Selecting a box shows, in the
same pane, its own start time, finish time, duration, outcome, the
agent calls that ran under it (§5.11, with their session ids) and its
recorded events (§5.5) — the same shape §6.3's Overview already uses
for a PR group, scoped to one step. A step with no finish time yet
reads "running" where it is the current step, or shows no times at all
where it is a certain-next pending step with nothing recorded.
§6.4 names how the strip wraps or scrolls below 120 columns; an ASCII
fallback (§6.5) renders the same three states in words where glyphs or
colour cannot be shown.

## 7. Ping, wake and the audit log

### 7.1 Ping

A local, read-only liveness probe over one stream: the pid and whether
it is live under §5.4's three-way corroboration, the process group and
its members, and the age of each of §5.5's progress sources. It calls no
model, makes no network call, starts nothing and writes nothing but its
audit row. It is available for every stream, including a terminal one,
where its answer is the terminal state and `not-applicable`.

### 7.2 Wake

Wake re-launches one stream. It is offered only when **all four** hold,
and the first that fails is the reason shown in its place:

1. the stream's lifecycle is `finished`, `failed`, `needs-owner` or
   `orphaned` — never `running`, never `starting`;
2. its command is one `gsp` resumes safely: `loop`, `specloop`, or
   `build continue`, and no other. `gsp help` states the resumption of
   each in its own words — "resume a code PR", "resume a spec PR from
   its checkpoint", and "Resume an existing spec-named feature worktree.
   Preserves uncommitted implementation progress" — and `specloop`'s is
   mechanised in the `phase`/`round`/`sha`/`iteration` checkpoint
   `bin/gsp:10747-10773` writes and re-reads. `build` without
   `continue` would re-implement, and `define` would open a second PR,
   so neither is on the list (OD-GSP-COCKPIT-001-009);
3. its launch record (§5.2) exists and holds the `gsp` path, the argv
   and the `GSP_*` environment, so the lane can be started the same way
   it was started before;
4. the audit log holds no accepted wake for the same stream at the same
   evidence, which is what suppresses a duplicate request.

It then requires an explicit confirmation **naming the exact target** —
the project, the run, the stream tag and the command, not "the selected
row" — revalidates all four conditions at the moment of execution, and
goes through `scripts/launch`, which refuses a tag that is still running
(`scripts/launch:80-87`) so no second worker can exist for one tag.

It reports **accepted** — the launcher exited 0 and printed its paths —
separately from **observed running**, which is a later refresh finding a
live pid. A target that ended between the confirmation and the execution
fails revalidation and the request is dropped; it is never sent to a
replacement lane that happens to hold the same tag.

Wake never merges, never raises a round cap, and never passes an
override variable. `GSP_SPEC_FREEZE_OVERRIDE`,
`GSP_SPEC_AGREED_OVERRIDE` and `GSP_FORCE` are stripped from the
environment it hands the launcher, whatever the cockpit inherited.

### 7.3 The audit log

`$GSP_CACHE/cockpit-audit.log`, append-only, one tab-separated row per
ping, wake and sync: the ISO timestamp, the actor (the OS user and the
cockpit's pid), the action, the full target id (a repo, for a sync
row), the stream's lifecycle and health at the moment of the request
(absent for sync, which has no stream), the outcome, and the reason
where the outcome is a refusal. A write that cannot land refuses the
action rather than performing it unlogged — an unlogged wake or sync is
the one failure this file exists to prevent. `gsp clean` sweeps
neither it nor the launch records, per §0.4 item 3
(`OD-GSP-COCKPIT-001-015`); ENS-GSP-PROV-001 is not amended, and §5.14
is the only new sweep behaviour this rework adds.

### 7.4 Sync

`gsp cockpit sync [<pr>...]` makes §5.12's one bounded `gh pr list`
call for the selected project's repo and stores the result, and
best-effort stores §5.10's fallback TL;DR for any covered run with no
stored line yet (FR-059); with no argument it covers every PR number
the cockpit's tree currently names for that repo. It requires a
confirmation naming the repo, same as
`wake` names its target (§7.2), makes no second call for a PR already
covered by the same response, writes nothing on a `gh` failure (the
stored file keeps its prior content), and appends one audit row
(§7.3) whether it succeeds or is refused. It never runs from the
refresh path (§5.9) and is the only action in this document that
touches the network, which is why it is confirmed and audited exactly
like `wake` rather than folded into a refresh (FR-048).

## 8. Alternatives considered

One row per option: the option, why it was rejected, and who rejected
it. Laid out as blocks rather than a table because H-01 bounds every
line at 80 columns and a three-column table of reasons cannot hold one.

**Extend Agent Deck.**
*Rejected by owner* — every session it shows is a tmux session it
starts, stops and restarts itself, so it would own the lifecycle and
become a second scheduler and a second source of truth. A gsp lane is a
plain background process, and that project imports only existing tmux
sessions, so a lane cannot appear in it at all.

**Reuse Agent Deck's components.**
*Rejected by owner* — all of its code sits under `internal/`, which Go
makes unimportable, and its tree and preview are methods on one model
bound to its own session type. Taking them means forking a fast-moving
UI package in a language this machine has no toolchain for (§3.2).

**Extend ENS-GSP-OWNER-001's digest.**
*Rejected by owner* — it is `Deprecated`, binds nothing and MUST NOT be
implemented, and its unit of classification is an open pull request
rather than a lane, so a lane that opened no PR has no row in it (§2.5).

**Extend `gsp metrics`.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-014. Its §0.2 owns
a weekly window with checked-in thresholds and a diff; it reads no path
under the lanes root, so it cannot know a lane exists. Last week's rate
cannot answer a question about the last ninety seconds (§2.5).

**A read-only cockpit with no `wake`.**
*Rejected by owner* — the owner asked for wake in terms, naming its
gate, its confirmation and its audit log. The alternative is strictly
smaller and genuinely coherent, so it was §0.4 item 1; the owner's
delegated answer (`OD-GSP-COCKPIT-001-015`) keeps `wake`, and a later
record may still reverse it.

**Overload `gsp status`.**
*Rejected by owner* — the owner's own words are that `gsp status` keeps
its meaning. It also makes one `gh pr list` call, which §5.9 forbids in
a refresh path, and the operator skill and three suites depend on its
current output.

**A browser UI.**
*Rejected by owner* — out of scope by the owner's own list (§4). It
would also need a server, a port and a build step, and H-01 states there
is no Node project in this repository.

**A heartbeat written by every lane.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-010. It would
change what every recipe run writes, to supply a fact process liveness
already supplies, and changing how lanes run is out of scope (§4). Its
cost is paid on every run; its benefit is paid only when a lane is being
watched.

**Parse the launcher's `printf %q` args line instead of adding a
record.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-008. The line
already exists, so it looks free. But it is shell quoting that only a
shell can safely unquote, and it carries no environment — which is the
half that is actually missing, and the half §2.4 needs for identity, not
only for wake.

**A cockpit-owned SQLite or JSON cache.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-014. Every
question here is answerable from the files on each refresh, and a cache
is a third source of truth that has to be kept honest against the two
that already exist.

**A start-time field added to ENS-GSP-TELE-001's own call record.**
*Rejected (delegated; accepted on merge of this PR)* —
OD-GSP-COCKPIT-001-020. `cap-invocations.jsonl` is written once, after
session attribution, on every outcome and never on `ok` alone
(`libexec/gsp-calibration:715-724`); adding a field to a record that is
only ever written at a call's end cannot make the call visible before
it ends, so a start-of-call write is unavoidable regardless, and a
record of this unit's own, beside the ledger row it is read against,
touches no other specification's file (§0.3).

**Extending `gsp receipts`' gh-refresh for a PR's title and state.**
*Rejected (delegated; accepted on merge of this PR)* —
OD-GSP-COCKPIT-001-018. ENS-GSP-PROV-001 FR-005's one batched call
fetches no `title` and only ever returns a PR whose body already
carries both of two marker lines — a PR still mid review, which is
most of what the default view needs, has no row there at all, the
exact shape of mistake §2.5 already named for ENS-GSP-OWNER-001.

**A model-written TL;DR, produced in the refresh path.**
*Rejected (delegated; accepted on merge of this PR)* —
OD-GSP-COCKPIT-001-019. The refresh path makes no model call (§5.9,
FR-018); a TL;DR has to read on the refresh immediately after a crash,
which a model call cannot guarantee. A deterministic composition from
already-recorded facts, written by `bin/gsp` at a step boundary, needs
no model and is specified instead.

**A per-call prompt file `gsp` writes.**
*Rejected (delegated; accepted on merge of this PR)* —
OD-GSP-COCKPIT-001-021. Every piece a rendered prompt needs — the
recipe file, its resolved parameters, the operator's own brief — is
already recorded somewhere `bin/gsp` already writes; a new file would
duplicate what is already on disk and would need a retention rule the
janitor does not already own (§0.3, §5.14).

## 9. Risks and failure modes

One row per risk: what breaks, who or what notices, and the mitigation
or the decision that accepts it. Blocks, for H-01, as in §8.

**A pid is reused and a stranger's process reads as a live lane.**
*Noticed by:* nobody, without the guard below. *Mitigation:* §5.4
requires all three of a live pid, a `/proc` start time at or after the
lane's own `launch: started=`, and a `cmdline` naming the recorded
`gsp`. §2.2 measured a lane directory 19,064 minutes old, so this is a
real window, not a theoretical one.

**A machine suspend reads as a stall.**
*Noticed by:* the operator, as a false alarm. *Mitigation:* not
suppressible by any stateless local read on WSL2, which §5.6 measures
rather than assumes. Every `stall-suspected` therefore carries
`clock_continuity`, and the TUI reports an observed wall-clock jump and
subtracts it from the age.

**A lane with no launch record cannot be placed in a project.**
*Noticed by:* the operator, as an `unattributed` row. *Accepted:* the
record is written from the first PR onward, so the gap closes going
forward, and an older lane is shown honestly rather than guessed at
(§5.1).

**`wake` starts a second worker for one tag.**
*Noticed by:* the operator, as a duplicate round on a PR.
*Mitigation:* `scripts/launch:80-87` already refuses a tag whose pid is
live; wake revalidates all four conditions at execution, and the audit
log suppresses a repeat request for the same stream at the same
evidence.

**`wake` resumes a command that is not resumable.**
*Noticed by:* the operator, as lost or duplicated work. *Mitigation:*
the allow-list is exactly `loop`, `specloop` and `build continue`, each
taken from `gsp help`'s own resumption wording (§7.2); `build` without
`continue` and `define` are refused by name.

**A secret reaches a log preview.**
*Noticed by:* nobody. *Mitigation:* §5.8's pattern set, held in one
place in `libexec/gsp-cockpit` and driven directly by fixtures, applied
before any line reaches a snapshot.

**A terminal escape in a preview corrupts the screen.**
*Noticed by:* the operator, immediately. *Mitigation:* §5.8 strips CSI,
OSC, DCS, single-shift and bare control bytes before any line reaches
the snapshot. The live lane sampled in §3.3 had exactly such a tail.

**An unreadable source marks every stream failed.**
*Noticed by:* the operator, as a false mass failure. *Mitigation:*
§5.7 — a stale lanes root stales the whole snapshot; a stale stream's
own source stales only that stream and names it, and every other
stream stays live. Either way last-known values are kept when the
current TUI session supplied them (otherwise `unknown`), no lifecycle
or health value moves, and only the affected actions are disabled.

**A twelve-column reader mis-indexes a six-column row.**
*Noticed by:* nobody; the row would simply be read wrong.
*Mitigation:* §5.5 reads by column position and treats absent trailing
columns as absent. §2.2 counted 1,619 six-column rows against 921
twelve-column ones, so this is the majority shape.

**An archived run ledger makes a live lane look idle.**
*Noticed by:* the operator, as a false stall. *Mitigation:* §5.5 reads
`$GSP_CACHE/retro/ledger.tsv`, which ENS-GSP-TELE-001 FR-019 does not
archive, as the primary source; the per-run ledger is secondary.

**575 lane directories make a refresh slow.**
*Noticed by:* the operator, as lag. *Mitigation:* a refresh stats each
run directory and reads bounded tails only; FR-020's fixture asserts a
50-stream tree renders, which is the scale the owner named.

**The launch record write fails and `launch` stops.**
*Noticed by:* the operator, as a lane that never started.
*Mitigation:* §5.2 makes the write best-effort — it prints nothing and
starts the lane anyway, which is the degradation `circuit` and
`gsp_case` already use for a missing module.

**Implementation PR 1 opens before this specification PR lands.**
*Noticed by:* `tests/freeze`'s Guard 1 and Guard 2, or a spec reviewer.
*Mitigation:* FR-040 sequences `scripts/launch`'s change after this
specification PR, which already carries ENS-GSP-SKILL-001 FR-014's
amendment (§0.3, `OD-GSP-COCKPIT-001-015` item 4).

**`gsp help` gains `cockpit` but the skill text does not.**
*Noticed by:* `tests/skill`'s drift guard check 1, red. *Mitigation:*
FR-038 lands the help rows and the skill text in the same PR.

**The audit log cannot be written.**
*Noticed by:* the operator, as a refused action. *Mitigation:* §7.3
refuses the action rather than performing it unlogged, which is the one
failure that file exists to prevent.

**A coincidental path substring is read as a cache, attributing a
stream to the wrong project.** *Noticed by:* nobody, without the
anchor below. *Mitigation:* §5.1's inference matches only the fixed,
specific suffixes `bin/gsp` itself writes (`/pr<N>-round<N>.md`,
`/case/pr<N>.json` and their equivalents) at the end of a log line
`bin/gsp` is known to print, never a bare substring anywhere in free
text; a line that does not match exactly is not inferred from.

**A spec-command's first token is still mistaken for a spec id.**
*Noticed by:* the operator, as a mis-slugged run, which is the exact
defect §2.7 item 2 found live. *Mitigation:* §5.1 only takes a token
shaped like a path or a slug; free text, a flag's value or a quoted
brief is never slugged, and is a run of `unlinked` instead of a wrong
one.

**The TL;DR line goes stale relative to a later event the same PR
already recorded.** *Noticed by:* the operator, as a description that
undersells current progress. *Mitigation:* §5.10 is accepted as
honestly as-of-last-step, not live; it is rewritten at every later step
boundary `bin/gsp` reaches, so staleness is bounded to the time between
two recorded steps, not unbounded.

**`gsp cockpit sync` is mistaken for part of the refresh path, or
called from it.** *Noticed by:* `tests/cockpit`'s FR-018 fixture (a
`gh` shim that fails loudly on invocation), red. *Mitigation:* §5.9
and §7.4 state in terms that `sync` is a separate, explicit,
operator-triggered command, never reachable from `snapshot`,
`inspect` or `events`.

**The call-start marker is removed before the matching end-of-call row
lands, by a crash between the two.** *Noticed by:* the operator, as a
call shown `running` after it has actually finished. *Mitigation:*
§5.11's removal happens strictly after the end-of-call writes it sits
beside, never before; a crash in between leaves a stale marker that
ages past its own recipe's `timeout_for` threshold and reads
`stall-suspected` (§5.6) rather than a false `running` forever — the
same honest outcome a crashed lane's own stale evidence already
produces elsewhere in this document.

## 10. Functional requirements

Every requirement, one line each, then the clause for each.

| | |
|---|---|
| **FR-001** | `libexec/gsp-cockpit` holds it all; `gsp cockpit` exposes it. |
| **FR-002** | The root is `LAUNCH_DIR`; a stream holds launch's files. |
| **FR-003** | `launch` writes `launch.json`, best-effort, before the lane. |
| **FR-004** | The record captures `GSP_*` only and changes nothing else. |
| **FR-005** | A project: (repo, canonical cache); else FR-045, unattributed. |
| **FR-006** | A run is a PR or a path/slug-shaped spec id, else `unlinked`. |
| **FR-007** | An attempt is a ledger row or `attempt-*.log` for the run id. |
| **FR-008** | Lifecycle is §5.3's six values; `exit=7` is `needs-owner`. |
| **FR-009** | `alive` needs pid, `/proc` start time and `cmdline` to agree. |
| **FR-010** | Progress is an event from §5.5's six sources, never an mtime. |
| **FR-011** | An expected wait is `waiting` with its reason, not a stall. |
| **FR-012** | The stall threshold is `timeout_for`, and no second table. |
| **FR-013** | `stall-suspected` carries a `clock_continuity` basis. |
| **FR-014** | Every value carries a grade; title/state `unknown` till synced. |
| **FR-015** | An unreadable lanes root stales the whole snapshot. |
| **FR-016** | Escapes are stripped and secret shapes masked before output. |
| **FR-017** | `snapshot`, `inspect`, `events` and `sync`, one address shape. |
| **FR-018** | The refresh path makes no model, `gh`, network or write call. |
| **FR-019** | One snapshot builder serves both faces, provably. |
| **FR-020** | `tests/cockpit` is offline, fixture-driven and 80 columns. |
| **FR-021** | `render` is pure; `curses` lives only in the driver. |
| **FR-022** | The split layout: a 32-38% tree and a four-tab preview. |
| **FR-023** | Header, footer, row shape, title placement and one age format. |
| **FR-024** | Selection and expansion survive a refresh and a reorder. |
| **FR-025** | Overview's fields, and `No context reported` for an absence. |
| **FR-026** | Colour plus a symbol or word; `NO_COLOR` and ASCII honoured. |
| **FR-027** | The four breakpoints; the smallest hints instead of crashing. |
| **FR-028** | The key map; a text field owns the keys; `q` leaves lanes up. |
| **FR-029** | "no lanes", "cannot read" and "loading" are distinct. |
| **FR-030** | `ping` is local and read-only but for its audit row. |
| **FR-031** | `wake` needs all four of §7.2's conditions, or names the one. |
| **FR-032** | `wake` confirms by exact target and revalidates at execution. |
| **FR-033** | `accepted` is reported apart from `observed running`. |
| **FR-034** | `wake` never merges, raises a cap or passes an override. |
| **FR-035** | Every ping, wake and sync appends one row, or is refused. |
| **FR-036** | A duplicate wake for one stream at one evidence is suppressed. |
| **FR-037** | The TUI's `p` and `w` add no path of their own. |
| **FR-038** | The skill and README text follow the help rows; credit given. |
| **FR-039** | `install-manifest.txt` gains `libexec/gsp-cockpit`. |
| **FR-040** | Implementation PR 1 opens after this PR amends FR-014. |
| **FR-041** | Each delegated round's decision record names its answers. |
| **FR-042** | Every PR targets `feat/gsp-cockpit-v2`, never `main`. |
| **FR-043** | `<tag>.old.<digits>` is an attempt of `<tag>`, not a stream. |
| **FR-044** | One source's failure stales only its own stream. |
| **FR-045** | A gsp-line, canonical cache only; spec id looks like one. |
| **FR-046** | The TL;DR: composed by `bin/gsp` at a step boundary, capped. |
| **FR-047** | A call-start marker in `inflight.tsv`, written and removed. |
| **FR-048** | PR title/state/finish time: opportunistic capture plus `sync`. |
| **FR-049** | A call's prompt: inferred recipe file, recorded version. |
| **FR-050** | `clean)`'s per-PR purge removes the TL;DR and sync files too. |
| **FR-051** | The default view is active work plus a window; `H` toggles it. |
| **FR-052** | A pending step is shown only where the ladder makes it certain. |
| **FR-053** | The step strip: pure-rendered, selectable, wraps or scrolls. |
| **FR-054** | Overview's new fields: TL;DR, title/state, branch, agents. |
| **FR-055** | Schema `2`; a v1 consumer's unaffected keys are named. |
| **FR-056** | `sync` is a third, audited, network action, never refresh. |
| **FR-057** | A reconstructed run id joins ledger/incidents; honest residue. |
| **FR-058** | A path-shaped spec id resolves through the corpus's own index. |
| **FR-059** | With no stored TL;DR, cockpit composes one; sync persists it. |
| **FR-060** | A synced terminal state or later step outranks a failure. |
| **FR-061** | A step is `done` once every call that reached it has ended. |
| **FR-062** | A PR group's row leads with title; a project is owner/repo. |
| **FR-063** | Overview opens with the step strip; [/] select it there too. |
| **FR-064** | One age format, unsliced, with a day unit above 48 hours. |
| **FR-065** | The implementing group checks fixtures against a live run. |

### 10.1 The read model, the launch record and the JSON CLI

**FR-001.** `libexec/gsp-cockpit` MUST hold the read model, the
renderer and all three actions, in Python 3 standard library only, and
`bin/gsp` MUST expose it as `gsp cockpit` with the subcommands
`snapshot`, `inspect`, `events`, `ping`, `wake`, `sync` and
`record-launch`, plus the bare arm that starts the TUI.
*Acceptance:* `tests/cockpit` asserts the module compiles under
`py_compile`, imports no third-party name, and that `gsp help` prints
`cockpit`.

**FR-002.** The lanes root MUST be read from `LAUNCH_DIR`, defaulting to
`~/.cache/gsp-lanes`; a directory there MUST be read as a stream only
if it holds `log`, `status`, `pid` or `launch.json`; a directory
holding none of them MUST NOT be read, shown or counted as a stale
reason; and this unit MUST introduce no new `GSP_*` environment name.
*Acceptance:* a fixture root under `LAUNCH_DIR` is read; a data-only
directory is neither listed nor a stale reason; the diff adds no
`GSP_*` name absent from the base.

**FR-003.** `scripts/launch` MUST write
`<lanes-root>/<tag>/launch.json` mode 600, holding `tag`, `gsp`,
`argv`, `cwd`, `started` and a `GSP_*`-only `env` map, through
`gsp-cockpit record-launch`, before starting the lane; a failed write
MUST print nothing and start the lane anyway.
*Acceptance:* the record's fields are asserted; a shim that fails the
write still produces a lane with `exit=`/`DONE`.

**FR-004.** The launch record MUST NOT capture a name outside `GSP_*`,
`LAUNCH_DIR` and `LAUNCH_GSP`, and MUST NOT change the three
`launch:` log header lines, the `status` format, the refusal of a
running tag, the printed paths or any exit code.
*Acceptance:* a fixture environment carrying `DASHSCOPE_API_KEY` yields
a record without it; `launch`'s output is byte-compared to the base.

**FR-005.** A project's identity MUST be the pair (`GSP_REPO`,
canonical `GSP_CACHE`), never a string derived from the cache's
basename; it MUST be read from a stream's launch record where one
exists; where it does not, the cache half MUST be inferred per FR-045,
and the repo half MUST be backfilled, graded `inferred`, from any
other stream's launch record whose own canonical cache equals it;
failing that backfill the project is (`unknown`, `<canonical inferred
cache>`); a stream with neither a launch record, FR-045's inferable
cache-path evidence, nor FR-057's reconstructed-run-id join MUST
belong to the reserved project `unattributed`; and a stream's evidence
MUST be read from that resolved cache and never from the cockpit's own
environment.
*Acceptance:* two fixture caches yield two projects; a recordless lane
with no inferable cache evidence and no FR-057 join lands in
`unattributed` and reads no cache; a recordless lane whose log carries
FR-045's cache-path evidence lands in that cache's project instead; a
second recordless lane sharing that same canonical cache with a
recorded lane takes the recorded lane's repo, graded `inferred`; two
caches with the same basename but different canonical paths yield two
projects, never one.

**FR-006.** A run MUST be the PR number taken from the stream's argv
per §5.1, or, for a spec-linked command, a spec id taken from its first
non-flag token **only when that token is shaped like a path or a
slug**, or the reserved run `unlinked`; a path-shaped token MUST
resolve to the spec id declared at that path through the corpus's own
index when the checkout can be read there, else to the file's own base
name; a stream MUST be one lane tag; and no stream MUST be attributed
to a run on a similarity guess.
*Acceptance:* `loop 235`, `build <path>` and a bare `gates` fixture
resolve to a PR run, a spec run and `unlinked`; a `define "You are a
spec writer..."` fixture (prose, not a path or a slug) resolves to
`unlinked`, never to a run slugged from its first word; a `build
<path>` fixture whose path's checkout declares a `Specification ID:`
resolves to that id, not to the slugified path (FR-058).

**FR-007.** An attempt MUST be a `retro/ledger.tsv` row or an
`attempt-<run-id>-<k>.log` file carrying the stream's run id, resolved
from the `pid` file while it exists and from the run's PR column
otherwise, with the run id `unknown` in the second case.
*Acceptance:* a live fixture resolves the run id; a finished one reports
`unknown` and still lists its attempts.

**FR-008.** Lifecycle MUST be exactly §5.3's six values from the
`status` and `pid` files, `exit=7` MUST yield `needs-owner`, a missing
`DONE` beside a dead pid MUST yield `orphaned` and never `failed`, and
the parser MUST accept both `exit=143` and `exit=143 SIGTERM`.
*Acceptance:* one fixture per value, including both `exit=143` forms and
the orphan.

**FR-009.** Health MUST be one of `alive`, `dead`, `not-applicable`,
`unknown`; `alive` MUST require the pid live **and** `/proc` start time
at or after the lane's `launch: started=` **and** `cmdline` naming the
record's `gsp`; a terminal stream MUST carry `not-applicable`.
*Acceptance:* a reused-pid fixture reads `dead`; a terminal fixture
keeps `not-applicable` across two refreshes.

**FR-010.** Progress MUST come from §5.5's six sources, read by column
position with absent trailing columns treated as absent, and MUST NOT be
derived from a log mtime.
*Acceptance:* six- and twelve-column rows both parse; a fixture whose
log mtime moves with no new event reports no new progress.

**FR-011.** A stream MUST carry `waiting` with its reason only when
§5.5's quota-wait log lines, a limited `quota/<key>.json`, or a
`providers.json` cooldown holds; a `waiting` stream MUST NOT be
`stall-suspected`.
*Acceptance:* a `GSP_ON_LIMIT=wait` fixture log reads `waiting` with the
budget from its own line, and never `stall-suspected`.

**FR-012.** The stall threshold MUST be `timeout_for(<recipe>)` for the
newest ledger row's recipe, 600 s where there is none, and this unit
MUST define no second table of seconds.
*Acceptance:* `tests/cockpit` asserts the thresholds agree with
`bin/gsp`'s `timeout_for` for every recipe it names.

**FR-013.** `stall-suspected` MUST require stale progress past that
threshold, health `alive` and no `waiting`, and MUST carry a
`clock_continuity` of `observed` or `unknown` with an observed jump's
seconds reported and subtracted.
*Acceptance:* a live-process stale fixture reads `stall-suspected`; the
one-shot CLI reports `unknown` continuity.

**FR-014.** Every value in the snapshot MUST carry a grade of
`reported`, `inferred` or `unknown`; the PR title and state MUST be
`unknown` until FR-048 has recorded them, and MUST NOT be synthesised
from `pr<N>.body` even once FR-048 is implemented.
*Acceptance:* no snapshot value lacks a grade; a fixture `pr<N>.body`
with no FR-048 record yields no title; a fixture FR-048 record yields
the title it stored, not one read from the body.

**FR-015.** When the lanes root itself cannot be read, the whole
snapshot MUST be marked stale with its reason, keep last-known values
when supplied by the current TUI session and otherwise emit `unknown`
values, move no lifecycle or health value, disable every action, and
infer no new failure for any stream.
*Acceptance:* an unreadable lanes root disables every action and fails
no stream; a fresh CLI invocation with no prior session emits `unknown`
rather than a last-known value.

**FR-016.** Every log line reaching a snapshot, preview or the JSON MUST
have its terminal escape sequences removed and its secret-shaped values
replaced by a fixed mask that states what was masked and not its length,
per §5.8's pattern set held in one place.
*Acceptance:* a fixture log of escapes and each named secret shape
yields neither an escape byte nor a secret.

**FR-017.** `gsp cockpit snapshot [--json]` MUST print §5.9's document,
`inspect <id>` one node's overview and `events <id>` its events newest
last, each addressed as
`<project>/<run>[/<step>[/<agent-call>[/<attempt>]]]`.
*Acceptance:* the three commands over one fixture agree on every shared
value at every address depth.

**FR-018.** The refresh path MUST make no model call, no `gh` call, no
network call and no write.
*Acceptance:* a refresh under a `gh` shim that fails the suite on
invocation, with the network unavailable, succeeds and leaves the
fixture tree unmodified.

**FR-019.** The snapshot builder MUST be the single source for both
faces, so the CLI JSON and the TUI carry identical evidence for one
snapshot.
*Acceptance:* a fixture's rendered rows and its JSON are asserted to
agree value by value.

**FR-020.** `tests/cockpit` MUST be offline, drive every §11 scenario
from fixtures under `tests/`, and hold every file this unit adds to 80
columns (H-01).
*Acceptance:* the suite runs with no network, no model and no read of
the live cache or the live lanes root.

### 10.2 The terminal UI

**FR-021.** Rendering MUST be
`render(snapshot, ui_state, width, height) -> list[str]`, pure, with no
`curses` call, clock read or file read, and `curses` MUST be confined to
a driver that reads keys and paints those rows.
*Acceptance:* every layout case is asserted headlessly; the renderer
imports no `curses` name.

**FR-022.** The split layout MUST be a left tree of 32–38% holding
project → run → stream → attempt with attempts hidden until expanded,
and a right preview with the tabs Overview, Events, Log and Plan.
*Acceptance:* the tree width and the four tab labels are asserted at 120
columns.

**FR-023.** The header MUST carry the project and run, the live-or-stale
state and the attention count; the footer the keys that apply now; and a
tree row a symbol, the name, a compact state and the age of the last
progress event, with a PR group's title and a project's `owner/repo`
label placed per FR-062 and the age itself formatted per FR-064.
*Acceptance:* a fixture's header, footer and row shape are asserted.

**FR-024.** Selection and expansion MUST survive a refresh **and a
reorder** (§5.15); groups outside the default window MUST be hidden by
default; and the attention filter MUST keep a match's ancestors
visible.
*Acceptance:* a 50-stream fixture with long names keeps its selection
across a refresh that changes every state and reorders every row.

**FR-025.** Overview MUST show the objective, current step, health and
progress evidence with ages and exact timestamps, the blocker or wait
reason, recent events and the last command's outcome, and MUST print
`No context reported` where context is absent.
*Acceptance:* a fixture with no context prints the exact phrase and
calls no model.

**FR-026.** Colour MUST follow §6.5, every state MUST be carried by a
symbol or a word as well as by hue, and `NO_COLOR` or an unrenderable
glyph MUST select an ASCII fallback that states every state in words.
*Acceptance:* the monochrome ASCII rendering of each state is asserted
distinct.

**FR-027.** The four breakpoints of §6.4 MUST hold, the smallest MUST
print a resize hint and a one-line summary rather than crashing, and a
resize from 160 to 80 to 45 columns MUST keep the selection.
*Acceptance:* the four widths and the resize sequence are asserted.

**FR-028.** The keys of §6.6 MUST hold, a text field MUST own every key
while editing, every command MUST show its target before running and its
outcome after, and `q` MUST quit leaving every lane running.
*Acceptance:* a `w` typed into the search field wakes nothing; `q`
starts and stops no process.

**FR-029.** The empty states MUST distinguish "no lanes" from "cannot
read" from "loading".
*Acceptance:* three fixtures yield three distinct messages.

### 10.3 Ping, wake and the audit log

**FR-030.** `ping` MUST report the pid and its liveness under FR-009,
the process group and its members, and the age of each progress source;
it MUST call no model, make no network call, start nothing and write
nothing but its audit row.
*Acceptance:* a ping over a live fixture starts no process and modifies
no file but the audit log.

**FR-031.** `wake` MUST be offered only when §7.2's four conditions all
hold, and MUST otherwise be shown as unavailable naming the first
condition that failed.
*Acceptance:* one fixture per failing condition prints its own reason;
`build` without `continue` and `define` are refused.

**FR-032.** `wake` MUST require a confirmation naming the project, run,
stream tag and command, MUST revalidate all four conditions at
execution, and MUST go through `scripts/launch`.
*Acceptance:* a target that ends between confirmation and execution is
dropped and no lane is started.

**FR-033.** `wake` MUST report `accepted` separately from
`observed running`, and MUST NOT send a request to a replacement lane
holding the same tag.
*Acceptance:* a fixture whose tag is re-created between the two reports
`accepted` without `observed running`.

**FR-034.** `wake` MUST NOT merge, raise a round cap or pass an
override, and MUST strip `GSP_SPEC_FREEZE_OVERRIDE`,
`GSP_SPEC_AGREED_OVERRIDE` and `GSP_FORCE` from the environment it hands
the launcher.
*Acceptance:* the launcher's captured environment carries none of the
three even when the cockpit inherited all three.

**FR-035.** Every ping, wake and sync MUST append one row to
`$GSP_CACHE/cockpit-audit.log` carrying the timestamp, actor, action,
target id, lifecycle, health, outcome and refusal reason (lifecycle and
health absent for a sync row, which has no stream); a write that cannot
land MUST refuse the action.
*Acceptance:* a read-only cache refuses the wake, and separately the
sync, and starts or fetches nothing either time.

**FR-036.** A second wake request for the same stream at the same
evidence MUST be suppressed, on the audit log's own rows.
*Acceptance:* a fixture woken once refuses the duplicate and starts one
lane, not two.

**FR-037.** The TUI's `p` and `w` MUST drive FR-030 to FR-036 and add
no path of their own.
*Acceptance:* the key path and the CLI path produce identical audit
rows for one target.

### 10.4 Documentation, install and governance

**FR-038.** The operator-skill and README text naming `gsp cockpit`
MUST land in or after the PR whose `bin/gsp help` prints the command,
never before it, and MUST credit Agent Deck as the visual reference.
*Acceptance:* `tests/skill`'s drift guard check 1 passes on every PR of
this work; the credit is asserted present.

**FR-039.** `install-manifest.txt` MUST gain `libexec/gsp-cockpit` in
the PR that adds it, installed 755 by the manifest's mechanical mapping.
*Acceptance:* `tests/install`'s manifest floor passes with the new
helper.

**FR-040.** The PR that changes `skills/gsp-operator/scripts/launch`
(implementation PR 1) MUST NOT be opened before this specification PR,
which carries ENS-GSP-SKILL-001 FR-014's amendment for the launch
record (§0.3), and implementation PR 1 MUST touch no path under
`specs/`, so ENS-GSP-FREEZE-001 Guard 1 and Guard 2 both pass it.
*Acceptance:* `tests/freeze` already asserts Guard 1 and Guard 2; this
requirement is a sequencing obligation on the implementing PRs.

**FR-041.** Each delegated round's answers MUST be recorded in its own
decision record or records (`OD-GSP-COCKPIT-001-015` for §0.4's five,
`-017` to `-021` for §0.5's five, `-022` to `-032` for §0.6's eleven),
and an implementing PR MUST NOT contradict one.
*Acceptance:* each record exists, is `accepted`, and the three rounds
together list exactly 21 answers.

**FR-042.** Every PR of this work MUST target `feat/gsp-cockpit-v2`
(v1.0–v1.2's PRs targeted `feat/gsp-cockpit`, now merged) and MUST NOT
target `main`.
*Acceptance:* the owner's 2026-12-02 and 2026-12-03 instructions; each
PR's base is read from the PR itself.

### 10.5 Superseded run directories

**FR-043.** A directory named `<tag>.old.<digits>` MUST be read as an
earlier attempt of stream `<tag>` and MUST NOT be shown as a stream of
its own.
*Acceptance:* a fixture `ck-b1.old.1796189563` beside `ck-b1` is hidden
under `ck-b1` until expanded, and is absent from the stream list.

### 10.6 Stream-scoped staleness

**FR-044.** When one stream's own source cannot be read, only that
stream MUST be marked stale with one reason naming the source, under
FR-015's last-known/`unknown` rule, with its own actions disabled and
no new failure inferred; every other stream MUST stay live with its
actions.
*Acceptance:* an unreadable single stream's source stales only that
stream, names it in one reason, and leaves every other stream live
with its actions.

### 10.7 Attribution, grouping and ordering (the 2026-12-03 rework)

**FR-045.** Where a stream's launch record is absent or names no
cache, its project's cache MUST be inferred only from a line of its
own `log` that **both** begins with the `gsp: ` prefix `note()` writes
**and** carries one of the three fixed cache-path suffixes (§5.1),
never from a bare substring match anywhere else in the log, including
the `launch: args=` header line or a reviewer's own captured output;
the matched path MUST be canonicalized (absolute, `~` expanded)
before any comparison; a stream MUST be `unattributed` only when
neither a launch record, such a line, nor FR-057's join exists; and a
spec-linked command's first non-flag token MUST be taken as a spec id
only when it is shaped like a path or a slug, never when it is free
text.
*Acceptance:* a recordless fixture log carrying a `gsp: case file:
<path>/case/pr9.json` line is attributed to that cache and PR 9, not
`unattributed`; a fixture whose `launch: args=` line alone quotes a
matching path, with no `gsp: `-prefixed line carrying it, is NOT
attributed from it; a fixture whose cache path is spelled `~/...` in
one stream and absolutely in another resolves both to one canonical
project; a `define "You are..."` fixture resolves to `unlinked`.

**FR-046.** `bin/gsp` MUST compose a TL;DR of at most 150 characters
from recorded facts at each named step-boundary call site and
best-effort overwrite `$GSP_CACHE/pr<N>-cockpit-tldr.txt` (or the
spec-id-keyed equivalent) with it; the cockpit MUST prefer a stored
line over any line it could compose itself, and MAY compose one only
per FR-059 where none is stored.
*Acceptance:* a fixture asserts the stored line is at most 150
characters and unchanged by a later refresh that changes nothing about
the run; a round-file fixture removed after the TL;DR was written still
leaves the stored line intact; a fixture carrying both a stored line
and the facts for a different composed one shows the stored line.

**FR-047.** `bin/gsp` MUST append one row to `$GSP_CACHE/retro/inflight.tsv`
before an attempt starts, carrying role, recipe, provider/model,
session id if known, a prompt reference and the start time plus
`corr_fields()`'s five columns, and MUST remove that row, best-effort,
after the attempt's existing end-of-call writes; a write or removal
that cannot land MUST NOT block the attempt.
*Acceptance:* a fixture asserts a row exists while an attempt's `goose
run` has not yet returned and is gone once it has; a read-only cache
fixture still completes the attempt.

**FR-048.** A PR's title and state MUST be recorded either
opportunistically, at an existing `gh`-calling site named in §5.12, or
by `gsp cockpit sync`, which MUST make exactly one bounded `gh pr list`
call per repo, confirmed and audited as a third action beside `ping`
and `wake`, never from the refresh path; every write to a PR's
`pr<N>-cockpit-sync.json` MUST merge into whatever is already stored
there, keeping any previously recorded field the new response does not
carry, rather than replacing the file; a PR group's `finished` MUST
be its last recorded step's end time, graded `inferred`, superseded by
a synced `mergedAt`/`closedAt`, graded `reported`, once one exists.
*Acceptance:* a `sync` fixture over three tracked PRs makes exactly one
`gh pr list` call; a PR group with no sync shows an inferred finish
time from its last round file; one with a synced `mergedAt` shows that
time instead, graded `reported`; a fixture whose `state`-only
opportunistic site (the `--json state` call) writes after an earlier
`title`-only site (the skeptic metadata snapshot) has already written
still reads both the title and the state afterward.

**FR-049.** An agent call's prompt view MUST be composed from its
recipe file, the recipe's own `version:`, its recorded parameters and
the operator's recorded brief or focus text, redacted per §5.8, for an
in-flight call exactly as before and for an **ended** call as well:
`version` MUST be read from `$CACHE/fallback.log`'s matching row by
correlation key where the call's own `inflight.tsv` marker is gone;
`recipe_file` MUST be inferred from the stream's own checkout for
every role except a PR-review role, which MUST read `unknown` rather
than a guessed path; and this unit MUST NOT write a new per-call
prompt file.
*Acceptance:* a fixture's prompt view shows the recipe's resolved
version and the brief recorded in its argv for an in-flight call; an
ended non-review call's view shows its `version` from `fallback.log`
and its inferred `recipe_file`; an ended PR-review call's view shows
its `version` the same way and `recipe_file: unknown`; the diff adds
no new per-call cache path.

**FR-050.** `bin/gsp`'s `clean)` arm, in its per-PR form, MUST also
remove `$CACHE/pr<N>-cockpit-tldr.txt` and
`$CACHE/pr<N>-cockpit-sync.json` for the named PR, beside the files it
already removes there; no new sweep class or schedule MUST be defined.
*Acceptance:* `gsp clean <pr>` over a fixture with both new files
removes them alongside the case file; `--locks`/`--states`/
`--ledgers`/`--gates-tmp`/`--attempts` are unchanged.

**FR-051.** The default view MUST show a group whose class is
`running`, `waiting`, `stall-suspected` or `needs-owner`, or that
finished or failed inside a 24-hour window from its newest recorded
event; `H` (TUI) and `--all` (CLI) MUST reveal every group outside it;
and this unit MUST introduce no new `GSP_*` name for the window.
*Acceptance:* a 525-stream fixture matching §2.7's measured shape
shows only active and recent groups by default and the full 525 under
`H`/`--all`.

**FR-052.** A workflow step with no recorded event MUST be shown
pending only where the owning command's own fixed phase order makes it
the certain next step, and MUST NOT be shown beyond that one step.
*Acceptance:* a fixture mid `fix 1` shows `review 2`, `ready` and
`skeptic` pending and nothing beyond `skeptic`; a fixture mid `review
1` with no fix round yet shows only `review 1` current and nothing
pending after it; `tests/cockpit` asserts this ladder order agrees
with `bin/gsp`'s own `loop)`/`ready)`/`skeptic)` arms, parallel to
FR-012's agreement check against `timeout_for`.

**FR-053.** The step strip MUST be produced by the same pure `render`
function as the rest of the TUI, MUST be keyboard-selectable without
wrapping past its first or last box, and MUST wrap or scroll rather
than truncate illegibly below 120 columns.
*Acceptance:* the strip renders identically whether driven by `render`
directly or through the `curses` driver; a 45-column fixture wraps the
strip onto a second row with the selection intact.

**FR-054.** Overview MUST additionally show the TL;DR, the PR title,
number and state (or the spec id), the branch and head when recorded,
round count, open findings by severity, the last verdict, the last
Skeptic verdict, and the agents that touched the run with their
session ids.
*Acceptance:* a fixture with two agents and one open MAJOR finding
shows both session ids and the finding count by severity in Overview.

**FR-055.** The snapshot's schema field MUST read `2`; every v1.0–v1.2
top-level key MUST still exist and mean what it meant.
*Acceptance:* a fixture asserts every v1 key name is present under
schema `2` and that a reader checking only those keys sees unchanged
values.

**FR-056.** `gsp cockpit sync` MUST require a confirmation naming the
repo, MUST make no second `gh` call for a PR already covered by the
same response, and MUST leave its stored file unchanged on a `gh`
failure.
*Acceptance:* a fixture `gh pr list` response covering three PRs is
followed by zero further `gh` calls for any of them; a failing `gh`
fixture leaves the prior sync file byte-identical.

### 10.8 The operator's 2026-12-04 polish

**FR-057.** Where a stream's log carries both
`gsp: starting command '<cmd>' (pid N)` and `launch: started=`, the
two MUST be combined into the run id that process would have carried
and used to select `$GSP_CACHE/incidents.log` and
`$GSP_CACHE/retro/ledger.tsv` rows carrying that id, graded
`inferred`; a stream with neither line, or whose reconstructed id
matches no row in either file, MUST stay `unattributed`.
*Acceptance:* a fixture log carrying both lines, with a matching
`incidents.log` row naming a PR, attributes that stream to the PR;
a fixture missing either line, or whose id matches nothing, stays
`unattributed`.

**FR-058.** A path-shaped spec-command token MUST resolve to the spec
id declared at that path, read directly from the checkout, when the
checkout can be read there; it MUST fall back to the file's own base
name when it cannot.
*Acceptance:* a fixture spec file declaring `**Specification ID:**
ENS-GSP-COCKPIT-001` at a given path resolves a lane naming that path
to that id; the same path with the file made unreadable resolves to
the file's base name instead.

**FR-059.** Where no TL;DR is stored for a run, the cockpit MUST
compose, in memory, the same deterministic line FR-046 describes from
whichever recorded facts it has, graded `inferred`; `gsp cockpit sync`
MUST best-effort persist that composed line to the same path the
moment it next covers that run; a stored line MUST always be shown in
preference to a freshly composed one; and the refresh path MUST write
nothing to disk in doing this.
*Acceptance:* a fixture run with recorded facts but no stored TL;DR
file shows a composed line on `snapshot`; running `sync` over that run
then writes the file; a subsequent `snapshot` over the same fixture,
with the facts changed, still shows the now-stored (unchanged) line.

**FR-060.** A PR group's own class MUST be computed as: a synced
terminal PR state (`merged`/`closed`) if one exists; else a
later-timestamped successful step if one postdates a stream's failing
exit; else the worst-first rollup of its streams' states, unchanged;
and a stream's own state MUST NOT change under any of the three.
*Acceptance:* a fixture PR synced `merged` with one stream at
`exit=143` shows group class `merged` with that stream's own row still
`failed`; a fixture PR not yet synced, with a later clean ready-ack
postdating an earlier failed round, shows the ready-ack's outcome as
the group's class; a fixture with neither shows the existing
worst-first rollup.

**FR-061.** A workflow step MUST be `done` once every agent call that
reached it carries a recorded end (an end-of-call ledger row, not
merely the removal of its `inflight.tsv` marker); a step with no such
call MUST be `current` only when it is also the group's own last
recorded or certain-next step and the group is itself in a live class.
*Acceptance:* a fixture whose last step's only call has ended, inside
a group otherwise still live, shows that step `done`, not `current`;
a fixture genuinely mid-step shows it `current` unchanged.

**FR-062.** A PR group's tree row MUST read
`#<N> <title, truncated> <state> <finish time>`; a spec-only group's
row MUST read `<spec id> <state> <finish time>`; and a project row's
displayed name MUST be `<repo>` reformatted `owner/repo` where a repo
is known, else the project's own id, with the id itself unchanged as
the row's address.
*Acceptance:* a fixture whose title plus id, state and time exceed the
row width shows the title truncated in place, with state and time
still visible; a fixture project with a known repo displays
`owner/repo`, not the raw `repo+cache` id, while its `<id>` address is
unchanged.

**FR-063.** A PR group's Overview tab MUST open with the same step
strip §6.7 draws on Plan, above the TL;DR and the rest of Overview's
fields; `[`/`]` MUST move the step selection from either tab.
*Acceptance:* a fixture's Overview rows begin with the step strip
before the TL;DR line; pressing `[`/`]` while Overview is focused
moves the same selected-step index Plan uses.

**FR-064.** The age of a progress event MUST render in exactly one
format — `<n>s` below 60 seconds, `<n>m<ss>s` below one hour,
`<n>h<mm>m` below 48 hours, `<n>d<hh>h` at or above 48 hours — and
MUST NOT be truncated to fit a fixed column; the column MUST be sized
to the format's own longest output.
*Acceptance:* fixtures at 45 seconds, 90 minutes, 30 hours and 160
hours render `45s`, `1h30m`, `30h00m` and `6d16h` respectively, each
shown whole, never missing a trailing unit character.

**FR-065.** The implementing group for this amendment MUST run `gsp
cockpit snapshot` against the operator's own live lanes root at least
once, and the resulting counts and per-item outcomes MUST be recorded
in the PR body against this amendment's own §2.8 measurement, naming
each of the eleven items as fixed, residual or not reproducible there.
*Acceptance:* `tests/cockpit` covers every item's fixture per FR-057 to
FR-064; the PR body's recorded live check is reviewed against §2.8
before the PR reaches READY.

## 11. Delivery and acceptance

Three PRs, each green on `bash tests/run` on its own, each onto
`feat/gsp-cockpit` (merged):

| PR | Requirements |
|---|---|
| 1 — the read model, record, JSON CLI | FR-001..FR-020, FR-039, FR-040 |
| 2 — the read-only TUI | FR-021..FR-029 |
| 3 — ping, wake, audit log, the keys | FR-030..FR-038 |

FR-041 and FR-042 bind all three.

The launch record sits in PR 1 rather than PR 3 because §2.4's project
level and every fixture depend on it (OD-GSP-COCKPIT-001-008); PR 3 adds
only the gate that reads it. The manifest row sits in PR 1 because PR 1
is the PR that adds the helper (FR-039).

**The scenarios FR-020 requires fixtures to cover.** A healthy parallel
run with one expected wait. A suspected stall with a live process. A
finished resumable lane woken once, its duplicate suppressed. The lanes
root unreadable: every stream stale, all actions off, no mass failure.
One stream's own source unreadable: only that stream stale. Missing
context. A target ending while an action is pending, never sent to a
replacement.
A terminal state persisting with health `not-applicable`. Fifty streams
with long names and a stable selection. Redaction. The three empty
states. A resize from 160 to 80 to 45 columns with the selection kept.
Monochrome and ASCII.

### 11.1 Two implementation groups, onto `feat/gsp-cockpit-v2`

Each green on `bash tests/run` on its own.

| Group | Requirements |
|---|---|
| 4 — recording and read model | FR-045..FR-052, FR-055, FR-056 |
| 5 — the terminal UI | FR-051 (TUI half), FR-053, FR-054 |

Group 4 is "attribution, PR groups, sync, times, TL;DR, the
call-start record, agents, prompts and JSON" — §5.1, §5.9 to §5.16,
§7.4. Group 5 is "the default view and its ordering, the step boxes,
agents and prompt views, and detail content" — §6.3, §6.6, §6.7.

FR-041 and FR-042 (revised) bind both. Group 4 is a strict
prerequisite for group 5: a `render` call cannot draw a PR group, a
step strip or an agent's session id the read model has not yet
produced, exactly as v1.0's PR 2 depended on PR 1. FR-051 spans both
because the default-view *filter and window* are read-model facts a
fixture can assert without a terminal (group 4), while the `H` key and
the TUI's own row-hiding are rendering (group 5); FR-048's opportunistic
capture and `sync` command are read-model (group 4) and need no
rendering counterpart beyond showing what they stored.

**The scenarios this rework's own fixtures cover, beyond §11's list.**
A recordless lane attributed from its log's own cache-path line. A
spec run with no PR yet, later gaining one. A 525-stream fixture
matching §2.7's measured counts, showing only active and recent work
by default, full history under `H`. A PR group's finish time from its
last step, then superseded once synced. A TL;DR at its 150-character
cap, persisting across a refresh that would otherwise recompute it
differently. A running call visible from its start marker alone, with
no session id yet. A prompt view's redaction over a fixture brief
carrying a secret shape. A step strip mid-ladder showing exactly the
one certain next step and no more, wrapped at 45 columns with
selection kept. JSON and TUI parity over every new field, under schema
`2`.

### 11.2 One implementation group, onto `feat/gsp-cockpit-v2`

| Group | Requirements |
|---|---|
| 6 — the 2026-12-04 polish | FR-057..FR-065, plus revised FRs below |

The revised FRs this group also carries: FR-005, FR-006, FR-023,
FR-045, FR-046 and FR-049, each already stated above, each revised
rather than superseded.

Group 6 carries both the read model and the rendering fixes this
amendment makes, in one group rather than split the way groups 4 and 5
were: every one of the eleven items is a narrow, already-diagnosed
defect in code that already exists, not a new capability whose read
and render halves need to land and stabilize separately. It is a
strict successor to groups 4 and 5 (FR-041, FR-042 bind it as they
bind every group of this rework).

**Fixtures, one named scenario per numbered item of §2.8.**
1. Two caches, one basename, resolve to two projects; a recordless
   stream sharing a recorded stream's canonical cache backfills that
   repo.
2. A `launch: args=` line quoting a matching path attributes nothing;
   the same path on a `gsp: `-prefixed line does.
3. A stream carrying both `gsp: starting command` and
   `launch: started=`, with a matching `incidents.log` row, attributes
   by the reconstructed run id; a stream with neither line stays
   `unattributed`.
4. A `build <path>` lane whose checkout declares a `Specification ID:`
   resolves to that id, not the slugified path.
5. A run with recorded facts and no stored TL;DR shows a composed
   line; `sync` then persists it; a later refresh shows the stored
   line unchanged.
6. A `merged` PR with one `exit=143` stream shows group class
   `merged`, stream row `failed`.
7. A step whose only call has ended reads `done` inside an otherwise
   live group.
8. A PR group's row shows its title ahead of state and time; a
   project row shows `owner/repo`.
9. Overview opens with the step strip; `[`/`]` move its selection from
   there.
10. Ages at 45 seconds, 90 minutes, 30 hours and 160 hours each render
    whole, in one format.
11. An ended call's prompt view shows its `version` from
    `fallback.log` and its inferred `recipe_file`, or `unknown` for a
    PR-review role.

**The recorded live check (FR-065).** The group's own PR body records
one `gsp cockpit snapshot` run against the operator's live lanes root,
naming each of the eleven items above as fixed, residual (item 3's
honest unattributed count) or not reproducible against the current
tree, compared against §2.8's own counts — the owner's own acceptance
for this round: "run it locally, validate it, and compare the result
against ... the originally planned mocks."
