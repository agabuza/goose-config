# GSP Corpus Layout

**Specification ID:** ENS-GSP-CORPUS-001
**Status:** Proposed — owner-directed (2026-10-07);
OD-GSP-CORPUS-001-001 and OD-GSP-CORPUS-001-002 are `accepted`; neither
gates anything. OD-GSP-CORPUS-001-004 and OD-GSP-CORPUS-001-005 are
now answered, each in a `proposed` record that takes effect on merge
of this PR, which the owner may still withhold (§0.5); neither still
gates FR-007's implementing PR, which MAY begin once this
specification merges.
**Version:** 1.0.14

## 0. Scope notes and open questions

**0.1 This unit moves documents; it changes no requirement.** Every
normative sentence in the ten ENS-GSP-* specifications survives the move
word for word. What changes is where each sentence lives and how much of
the corpus a role loads by default. A reviewer who finds a requirement
reworded has found a defect in the implementing change, not a design
choice.

**0.2 The layout is the storefront's, adopted by reference.**
ENS-WORKFLOW-001 §2.5 (corpus layout) and §2.6 (decision records), in
`agabuza/ensans-storefront`, define the target shape. This document does
not restate them; it maps this corpus onto them and states only where the
mapping needs a choice (§4). Adopting the storefront's layout here does
not redefine the storefront workflow (H-06): no recipe and no
`libexec/` behaviour change, and of the two `bin/gsp` changes this unit
makes — the queue renderer of FR-007 and FR-010, and `build-pr`'s
specification-id argument of FR-012 — only the renderer is opt-in per
repository (FR-011), so a storefront render stays byte-identical.

**0.3 The top-level `README.md` is out of scope.** The 100 KB operator
manual at the repository root, and `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`
beside it, are a separate later unit (owner, 2026-10-07: "Phase 2,
separate PRs") — ENS-GSP-README-001, the phase-2 unit this reservation
waited for. This unit touches `specs/`, `tests/` and — from v1.0.6 —
the `gsp state` renderer in `bin/gsp` (§3) with the three root
`README.md` lines that document it: the `gsp state write` and
`gsp state check` rows of the command table, and the `gsp state write`
paragraph below it. Correcting a manual line that the same change
falsifies is not the phase-2 split; nothing else in the root files is
touched.

**0.4 Two delegated calls, both now `accepted`** (§2.6): where
decision records live (OD-GSP-CORPUS-001-001) and whether
`specs/index.json` is committed (OD-GSP-CORPUS-001-002). The owner
accepted both unchanged on 2026-10-20, each at the answer its record
already stated: a record stays under the specification its scope names
(FR-004), and `specs/index.json` is not committed (FR-008). Neither
blocked drafting or building, and neither is open now; nothing waits on
either record.

**0.5 FR-007's post-merge job has two owner-only calls, now answered
in `proposed` records, not delegated** (§4.5). How that job lands its
commit on `main`, given ENS-WORKFLOW-001 §5's owner-only merge and
ENS-GSP-GATES-001 FR-024's ban on any `.github/workflows/` job pushing
a ref or opening a PR: a direct commit to `main`, by one dedicated
workflow that runs only on a push to `main` and may write nothing but
`specs/state/queue.md` and `specs/state/decisions.md`
(OD-GSP-CORPUS-001-004). That answer needs ENS-GSP-GATES-001 FR-024
amended to let that one workflow write; this document names that
amendment as a dependency and does not make it (§5). What the
mandatory per-commit gate does about staleness in the window before
that commit lands: nothing (OD-GSP-CORPUS-001-005). Each record takes
effect on merge of this PR, which the owner may still withhold; unlike
§0.4's two calls, these answers unblock the FR-007 implementing PR
directly, which MAY begin once this specification merges.

## 1. Purpose

A role working on one ENS-GSP-* unit today loads 18–44 KB per
specification, of which the version-history table and the open-question
narrative in §0 are a growing share, plus a 14 KB `specs/README.md` whose
§8 register carries every decision ever taken in full prose. When `gsp`
runs against this repository, `constitution_text()` (`bin/gsp:4238`) has
no `specs/constitution.md` to read and falls back to `specs/README.md` §3.

The storefront solved the same growth by giving each fact one small file:
a ≤ 3 KB constitution that is always loaded, one directory per feature,
one file per decision, one file per change. This unit applies that layout
to this corpus so that a round loads the house rules, one specification
and the decision records it names — and nothing else by default.

## 2. Evidence

Measured on `origin/main` at `ee6a997` (2026-10-07) with
`gsp spec docs` and `gsp index check`:

| Item | Today |
|---|---|
| Flat specifications in `specs/` | 10, 18,699–43,675 B each |
| `specs/README.md` | 14,406 B; §3 house rules, §8 register |
| Decisions in the §8 register | 13 (12 open-decision ids, 1 adoption gate) |
| Version-history rows across the ten | 39 |
| Decision records on disk | 0 |
| `gsp index check` | ok, 0 warnings |

`gsp decision draft` and `gsp changes draft` already exist. Run on this
corpus, `changes draft` yields the 39 change files correctly.
`decision draft` yields 12 records but leaves `title` and `date` empty,
writes the scope into `decided_by`, and skips
`ENS-GSP-LADR-001-ADOPT`; the register's bullet entries hold every
missing value. The implementer therefore completes each record by hand
from its bullet (FR-004); fixing the generator is a non-goal (§5).

**Queue churn, measured 2026-10-18 (retro C13) and again 2026-10-19.**
Three of the queue's six columns are stable: `#`, `Title` and `Branch`
come from the single `gh pr list` call and move only when a PR opens or
closes. The other three move on every review round of every open PR.
`Rounds` costs one `gh pr view --json comments` per open PR — seven
extra calls on tonight's queue — and `Last verdict` and `Receipt` are
read out of `$GSP_CACHE` (`pr<N>-round*.md`, `build-pr<N>.receipt`), so
a committed value is one machine's cache. What that cost:

- #87: an Opus spec-author round timed out after 1200 s re-running
  `gsp state write` while other PRs advanced.
- #88: each spec PR merge forced the others to merge main and
  regenerate; both state files conflicted.
- #83 round 4 F2 and #88 round 2 F1: Codex reviewers raised stale-queue
  RECORD findings.
- A spec PR's revert lands on state too: reverting the merge restores a
  queue that was already stale.
- Two of the three live columns are machine-local, so `gsp state check`
  cannot pass on a second machine at all.

**Regeneration churn, measured 2026-12-22.** Six small specification
pull requests open the same day each needed `specs/state/queue.md`
and `specs/state/decisions.md` refreshed after every one of the
others merged, because FR-007 (pre-v1.0.9) required the implementing
PR to carry both files stamped with the current corpus sha. Any two
such pull requests open at once conflict with each other in exactly
those two files, regardless of what either one's specification
actually changes, and each merge re-gates every other open one.

## 3. Scope

In scope: every file under `specs/`; one new `tests/corpus` suite
sourced by `tests/run`; in `bin/gsp` the `gsp state` renderer —
`state_queue`, `state_queue_row`, `state_write`, `state_check` and the
`state` usage line (FR-007, FR-010, FR-011) — and, scoped to just that
behaviour, `build-pr`'s specification-id argument and refusal message
(FR-012); and the three root `README.md` lines that document the
`state` command (§0.3).

Out of scope: the rest of the root `README.md`,
`GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`, `INSTALL.md`, every other
function in `bin/gsp`, `libexec/`, `recipes/`, `config.yaml`.

## 4. Requirements

### 4.1 Target tree

| ID | Requirement |
|---|---|
| **FR-001** | The corpus has the §4.1 tree and nothing else in `specs/`. |

**FR-001.** After the change, `specs/` holds exactly:

```text
specs/
  README.md                       map only (FR-006)
  constitution.md                 house rules (FR-002)
  platform/GSP_CORPUS_LAYOUT_SPECIFICATION.md
  platform/decisions/<ID>.md
  features/<slug>/<SAME_FILE_NAME>.md
  features/<slug>/decisions/<ID>.md
  changes/<date>-<doc-id>-v<version>.md
  state/queue.md, state/decisions.md   generated (FR-007)
  state/queue.columns                  opt-in marker (FR-011)
```

No `*.md` other than `README.md` and `constitution.md` sits directly in
`specs/`. Each specification keeps its file name (ENS-WORKFLOW-001 §2.5)
and moves with `git mv`, so `git log --follow` reaches its history. The
slugs are:

| ENS id | `specs/features/<slug>/` |
|---|---|
| ENS-GSP-HARD-001 | `hardening-phase0` |
| ENS-GSP-TELE-001 | `telemetry-model-registry` |
| ENS-GSP-CALIB-001 | `calibrated-turn-caps` |
| ENS-GSP-CONT-001 | `review-loop-continuity` |
| ENS-GSP-VERD-001 | `structured-verdicts` |
| ENS-GSP-HYG-001 | `recipe-hygiene` |
| ENS-GSP-PROV-001 | `provenance-cache-janitor` |
| ENS-GSP-INSTALL-001 | `install-drift` |
| ENS-GSP-LADR-001 | `ladder-correctness` |
| ENS-GSP-AMEND-001 | `post-ready-amendment-rounds` |

*Acceptance:* `tests/corpus` lists `specs/*.md` and finds exactly
`README.md` and `constitution.md`; each of the ten ids resolves through
`gsp spec path <id>` to the path in the table.

### 4.2 Constitution

| ID | Requirement |
|---|---|
| **FR-002** | `specs/constitution.md` holds the six house rules, ≤ 3 KB. |

**FR-002.** `specs/constitution.md` carries `specs/README.md` §3's six
rules, numbered `H-01`–`H-06` in their current order, each keeping its
meaning; wording may only shorten. It adds no rule. It closes with a
`P-01 Precedence` line (this constitution > an accepted decision record
> the governing specification > `README.md`) and an `M-01 Merging` line
pointing at house rule 5's ENS-WORKFLOW-001 §5. Its size is an authoring
target, as in the storefront, not a gate.
*Acceptance:* the file exists, carries `**Version:**` and `**Status:**`
lines, and names `H-01` to `H-06`; `GSP_MAIN=<checkout> gsp` reads it
through `constitution_text()` rather than the README fallback.

### 4.3 Specifications shed history and register prose

| ID | Requirement |
|---|---|
| **FR-003** | Each version-history row becomes one change file. |
| **FR-004** | Each register decision becomes one record file. |
| **FR-005** | Each specification keeps a one-line header pointer to both. |

**FR-003.** Each row of a specification's `## N. Version history` table
becomes `specs/changes/<date>-<doc-id-lowercase>-v<version>.md`, exactly
as `gsp changes draft <doc>` writes it (39 files). The table and its
heading are then deleted; in their place stays one line,
`**History:** see specs/changes/, newest v<version>`. A later amendment
adds a change file instead of a table row.

**FR-004.** Each of the 13 decisions in `specs/README.md` §8 becomes
`specs/features/<slug>/decisions/<ID>.md` under the specification its
scope names (OD-GSP-CORPUS-001-001). Its header carries, in order,
ENS-WORKFLOW-001 §2.6's keys — `id`, `title`, `status`, `decided_by`,
`date`, `scope`, `supersedes`, `enforced_by`, `revisit_when` — each
filled from the register bullet, never left blank: a key the bullet
leaves unstated reads `none`. Every one of the 13 bullets states a
`revisit_when` (verified 2026-10-07), so each record satisfies §2.6's
enforced_by-or-revisit_when rule from its bullet alone. The bullet's
`ruling:` text and any
trailing sentence about merge gating become the record's body, verbatim,
followed by any Background section FR-005 moves there.
A header line that would pass 80 columns (H-01) keeps the value's leading
words and ends ` …`; the full value then opens the body verbatim as
`**<key>:** <value>`. The index reads one line per key, so a header
value is never wrapped.
This unit's own two delegated decisions are written the same way, under
`specs/platform/decisions/`.

**FR-005.** A specification's `**Status:**` line keeps its status word,
names its decision ids, and keeps every clause that gates drafting,
building or merging, word for word; narrative about when and by whom a
decision was accepted moves into the record and is deleted from the
line. A §0 subsection that only poses and settles a question now
recorded under FR-004 — PROV §0.1, HYG §0.1–§0.4, CONT §0.1–§0.2, CALIB
§0.4 and VERD §0.1 — moves verbatim into that record's body under a
`## Background (moved from <doc id> §0.x)` heading, and the subsection
keeps its heading and one line naming the record. Every other sentence
in §0 stays.

*Acceptance (FR-003–FR-005):* `tests/corpus` asserts no specification
contains a `Version history` heading; the count of `specs/changes/*.md`
files per document equals that document's former row count, recorded in
the test as a literal table; every `decisions/*.md` header has all nine
keys non-empty in order and either `enforced_by` or `revisit_when` other
than `none`; `gsp decision status <ID>` reads the record, not a register
row, for all 15 ids.

### 4.4 README becomes a map

| ID | Requirement |
|---|---|
| **FR-006** | `specs/README.md` is a document map with no register. |

**FR-006.** `specs/README.md` keeps §1 ("What this is") and a §2
document map with one row per document: path, ENS id, the document's own
status word, and one sentence of scope. §3 is replaced by a pointer to
`constitution.md`; §8 is deleted and replaced by a pointer to
`state/decisions.md`. The file states, once, the reading order: the
constitution, then only the specification and records a task names.
*Acceptance:* no `| OD-` row and no `- **OD-` bullet remains in
`specs/README.md`; every specification under `specs/features/` and
`specs/platform/`
appears in its §2 map, as its directory and its file name (a full path
can pass 80 columns, so the two are separate code spans).

### 4.5 Generated state and index

| ID | Requirement |
|---|---|
| **FR-007** | `specs/state/` is generated; the queue keeps stable columns. |
| **FR-008** | The index check passes on the migrated corpus. |
| **FR-010** | The live columns render to `$GSP_CACHE`, not into the repo. |
| **FR-011** | The stable-column queue is opt-in per repository. |

FR-010 and FR-011 are new in v1.0.6 and sit here, after FR-009's number:
a requirement id never moves once it is written.

**FR-007.** `specs/state/queue.md` and `specs/state/decisions.md` are
written by
`GSP_MAIN=<checkout> GSP_REPO=agabuza/goose-config gsp state write`;
neither is ever edited by hand. `queue.md` carries exactly three
columns — `#`, `Title`, `Branch` — one row per open PR, sorted by
number, from the single `gh pr list` call that already yields all
three. A title is written in full: never truncated, never ellipsised;
a `|` inside it stays escaped as it is today. No `Rounds`, `Last
verdict` or `Receipt` column is committed (FR-010). `decisions.md`,
the generated-at header and the index sha that stamps it are
unchanged.

No pull request regenerates or commits either file, and
`tests/corpus`'s offline check of their generator header no longer
compares the stamped corpus sha against the sha of the commit under
test: a specification PR that leaves `specs/state/` untouched still
passes `bash tests/run`, on the PR and on the push-to-`main` run
ENS-GSP-GATES-001 FR-022 already makes. Freshness instead comes from
a job that runs after a merge lands on `main` and writes both files
the same way, committing the result only when it differs from what is
already there. A second, weekly job re-renders both files the same
way and compares them, byte for byte, against the copies committed on
`main`, reporting any difference by failing its own run, visibly red
on the Actions page, rather than leaving it to be noticed; it opens no
issue, and so needs no write permission of any kind. How the
post-merge job lands its commit on `main` — a direct commit, from one
dedicated workflow scoped to a push to `main` and to writing only
those two files — and what the mandatory gate does about staleness in
the window before that commit lands — nothing — are now answered,
each in a `proposed` record that takes effect on this PR's merge
(OD-GSP-CORPUS-001-004 and -005, §0.5).

**What still guarantees freshness, and where.** `gsp state write`'s
own output is correct whenever it runs, offline, and that is
unchanged by this amendment. Before it, a committed `specs/state/*`
was fresh everywhere, always, because every PR that could make it
stale also regenerated it. After it, freshness is a property of
`main` alone, and only once the post-merge job exists: nothing
regenerates the files between this amendment's implementing PR
merging and that job's own landing, so the implementing PR MUST build
and land the gate relief and the post-merge job together, never the
relief alone.

*Acceptance:* `tests/corpus` keeps asserting, offline, that both files
carry the generator header in the documented format, but no longer
that its stamped sha equals the sha of the commit under test; a new
case asserts that a fixture PR touching only a specification, and
nothing under `specs/state/`, still passes. The byte-identical-
across-a-review-round case (v1.0.6) is unchanged, still showing the
renderer itself ignores live columns: it renders a queue into a temp
dir with a stubbed `gh` and a `stable` marker, keeps the bytes, then
simulates a review round on another open PR and asserts `cmp` finds
`queue.md` byte-identical. `gsp state check`'s own behavior is
unchanged by this amendment. The post-merge job's and the weekly
job's cases — each regenerates correctly, and the post-merge job
commits only on a diff — are the implementing PR's to add once
OD-GSP-CORPUS-001-004 and -005 are answered; this document does not
prescribe a workflow file it cannot yet place (§5).

**FR-008.** `gsp-spec-index --root . check` reports `ok` with 0 warnings,
0 register rows and 15 records, and indexes every specification under
`specs/features/` and `specs/platform/`.
`specs/index.json` is not committed (OD-GSP-CORPUS-001-002): with no CI in
this repository to rebuild it, a committed copy would go stale on the
first amendment, and every reader already builds the index from disk.
*Acceptance:* `tests/corpus` runs the check against the repository
itself and asserts the counts above.

**FR-010.** `gsp state write` also writes
`$GSP_CACHE/state/queue-live.md`: the same rows with today's six columns
in today's order (`#`, `Title`, `Branch`, `Rounds`, `Last verdict`,
`Receipt`) under the same generated-at header, and it prints that table
on stdout. `gsp state live` prints the last such render from disk, with
no GitHub call, and exits 1 naming `gsp state write` when there is none.
`$GSP_CACHE` lies outside every checkout, so the live render is
uncommitted by construction and `.gitignore` needs no new rule.
`gsp state check` ignores it: a missing or stale `queue-live.md` is not
drift.
*Acceptance:* `tests/corpus` asserts that a write into a temp dir leaves
`$GSP_CACHE/state/queue-live.md` holding the six-column header and one
row per stubbed PR, that no file under the rendered dir names a live
column, and that `gsp state live` reprints that file with `gh` shimmed
to fail.

**FR-011.** The three-column render is opt-in per repository, keyed to
the directory being rendered: `gsp state write` and `gsp state check`
read `<dir>/queue.columns`, which this repository commits as one line
reading `stable`. Absent, both render today's six columns; reading
`stable`, the three of FR-007; holding anything else, the command stops
and names the two accepted values, `stable` and `live`.
`queue.columns` is the one hand-written file under `specs/state/`
(FR-007), and the index already skips that directory (FR-008).

The alternative was to change the renderer for every corpus and amend
the storefront's `specs/README.md` in a paired storefront PR. This
document takes the opt-in because (a) that README states in §1 and §6
that the queue carries "review rounds, verdicts, and receipts"
(v1.0.19, 2026-10-15), so an unconditional change falsifies another
repository's corpus, and H-06 puts storefront-visible behaviour out of
scope for a specification written here; (b) a paired PR couples two
merges in two repositories — the cross-PR ordering cost this amendment
exists to remove; (c) the storefront's queue is not the one that churns
(§2) — this corpus's spec PRs are. The storefront may opt in later by
committing its own `queue.columns`, with no further change here.
*Acceptance:* with no marker, a render into a temp dir is byte-identical
to the six-column table `tests/run`'s existing state suite already
asserts, and that suite is unchanged and still passes (§7 item 10);
with the marker, the same inputs render three columns; with any other
word in it, `gsp state write` exits non-zero naming `stable` and `live`.

### 4.6 No dangling path

| ID | Requirement |
|---|---|
| **FR-009** | No file in this repository names a moved path. |

**FR-009.** After the change, no tracked file outside `specs/changes/`
names `specs/GSP_*_SPECIFICATION.md`, nor a §8 register row of this
repository's `specs/README.md`. Cross-references between specifications
are updated to the new paths. Inside the specifications, a citation of
`specs/README.md` §3 or "house rule N" becomes `constitution H-0N`, and a
"(`specs/README.md` §8)" beside a decision id is dropped, since the id
now resolves to its record; these are path updates under §7 item 8.
References in `bin/gsp`, `recipes/` and
`libexec/` to `specs/README.md` §3/§8 name `$GSP_MAIN`'s corpus, not this
one, and are left alone (§0.2).
*Acceptance:* `git grep -n 'specs/GSP_'` returns only lines under
`specs/changes/` and in `tests/corpus` itself, which names the pattern
it searches for.

### 4.7 build-pr's specification id

| ID | Requirement |
|---|---|
| **FR-012** | An id selects which changed specification `build-pr` builds. |

**FR-012.** `build-pr` takes an optional `--spec <id>`, parsed before the
positional arguments the way the command's existing flags are; the full
synopsis is the usage text's (`bin/gsp`'s `build-pr` usage line), not
restated here. With it or without it, `build-pr` resolves the governing
specification to build from the merged PR's changed files;
`governing_specs()`'s own filtering (`bin/gsp`'s `governing_specs()`
comment: "none of those is the specification being built") is unchanged.
When it finds exactly one, behaviour is as today and `--spec` is not
needed. When it finds more than one, `--spec <id>` selects which is
built: `<id>` is matched, among only the specifications the PR changes,
as an exact Specification ID or an exact file basename — nothing is
resolved from disk, unlike `gsp build`'s own `<spec name|id|path>`
argument — and it MUST name one of them. Two cases refuse, and share one
message rather than two separately worded ones: it names every changed
specification found and the `--spec <id>` form that selects one, then
states, for a multi-specification PR given no id, that none was given,
or, for an id given that matches none of the changed specifications,
which id was given and that it matched none of them. That shared
message still contains the phrase "exactly one governing
specification", unchanged from today's refusal, so the existing
`tests/corpus` case for a two-specification PR passes unmodified. This
id-selection
is local to `build-pr`'s own candidate list; it does not route through
ENS-GSP-SKEPTIC-001 FR-018's shared `resolve_source_spec_pr`, which
answers a different question — an already-built implementation PR's
governing specification, found after the fact — and keeps doing only
that. Once a specification is selected, by either path, the build, the
receipt and its link back to the specification PR proceed exactly as for
a single-specification PR.
*Acceptance:* `tests/corpus` adds one fixture PR changing three governing
specifications; it asserts that `build-pr` with no `--spec` refuses,
naming every changed specification and the `--spec <id>` form; that
`--spec <wrong-id>` refuses with the same message plus the given id and
that it matched none; and that `--spec <right-id>` hands the chosen
specification's path to `gsp build`, the last observable point before
the hand-over to it. The receipt path stays covered by the existing,
unchanged single-specification case.

### 4.8 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.5 FR-007 | OD-GSP-CORPUS-001-004 and -005 answered (§0.5). |
| §4.5 FR-011 | That `tests/run`'s state suite is unchanged. |
| §4.7 FR-012 | The `tests/corpus` fixture cases its acceptance names. |
| §6 metric | The `wc -c` figures, from the command §6 names. |
| §7 item 8 | The moved-spec diff command and its result. |

## 5. Non-goals

- Splitting the root `README.md` or `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`
  (phase 2, a separate specification — ENS-GSP-README-001).
- Fixing `gsp decision draft`'s bullet-form gaps (§2). The 13 records are
  completed by hand once; a generator fix is worth a unit only if a
  second corpus needs it.
- Writing `acceptance.md` files; the storefront layout allows them, and
  none exists to move.
- Any change to a requirement's meaning in the ten specifications.
- Changing `specs/state/decisions.md`, the generated-at header, or the
  index sha that stamps it (FR-007).
- Committing the live render, or any second committed state file: the
  live columns are cache, not corpus (FR-010).
- Any change in `agabuza/ensans-storefront`, paired or otherwise
  (FR-011).
- Any change to ENS-GSP-GATES-001, including where or how the
  post-merge and weekly jobs of FR-007 run (OD-GSP-CORPUS-001-004).

## 6. Success metric

Default reading load for one round against this repository, in bytes:

| Load | Before | Target |
|---|---|---|
| House rules (`constitution_text()`) | README §3 slice | ≤ 3,072 |
| `specs/README.md` | 14,406 | ≤ 4,096 |
| One decision, read alone | all of §8, 14,406 | its record |

Each specification shrinks only by its history table, its Status
narrative and any §0 subsection FR-005 moves: measured on a draft, 0.7%
to 1.7% per document, and up to 14% (ENS-GSP-HYG-001) where §0 held
settled decisions. That is reported, not targeted; the requirement
bodies are the bulk and stay whole (§0.1). Every figure is measured with
`wc -c` on the implementing PR's head and stated in its body.

From v1.0.6 the unit carries a second, countable metric: a review round
on an open PR changes no committed file. Before, a round could move
`Rounds`, `Last verdict` or `Receipt` in `specs/state/queue.md`; after,
the committed queue moves only when a PR opens or closes. FR-007's
acceptance case measures it; it is not estimated.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/corpus`, sourced by
   `tests/run` the way `install` and `calibration` are, running offline
   against the repository's own `specs/` (the FR-007, FR-010 and FR-011
   cases render into a temp dir with a stubbed `gh` and a temp
   `$GSP_CACHE`; they are offline too).
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML (none is touched).
4. No line added or modified exceeds 80 columns. Moved text is not
   "modified": a `git mv`, a history row carried into `specs/changes/`,
   and a §0 subsection carried into a record keep their lines as they
   were. `specs/state/*.md` is generated (FR-007) and exempt.
5. No file's execute mode changes; `tests/corpus` is added 644, like
   the other suites `tests/run` sources.
6. No recipe's `version:` needs bumping: no file under `recipes/` changes.
7. The PR carries no secret, key or token; `.gitignore` is unchanged or
   only extended.
8. A diff of every moved specification against its `origin/main` copy,
   ignoring the FR-003/FR-005 deletions and path updates, is empty
   (§0.1); the implementing PR body shows that diff's command and result.
9. This specification PR and its implementing PR are never self-merged
   (H-05).
10. `tests/run`'s existing state suite passes unmodified: a directory
    with no `queue.columns` marker still gets the six-column render
    (FR-011).

**History:** see specs/changes/, newest v1.0.14
