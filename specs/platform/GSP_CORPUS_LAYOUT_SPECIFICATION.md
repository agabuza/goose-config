# GSP Corpus Layout

**Specification ID:** ENS-GSP-CORPUS-001
**Status:** Proposed — owner-directed (2026-10-07); OD-GSP-CORPUS-001-001
and OD-GSP-CORPUS-001-002 proposed.
**Version:** 1.0.5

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
not redefine the storefront workflow (house rule 6): no `bin/gsp`, recipe
or `libexec/` behaviour changes.

**0.3 The top-level `README.md` is out of scope.** The 100 KB operator
manual at the repository root, and `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`
beside it, are a separate later unit (owner, 2026-10-07: "Phase 2,
separate PRs"). This unit touches only `specs/` and `tests/`.

**0.4 Two calls are delegated and recorded `proposed`** (§2.6): where
decision records live (OD-GSP-CORPUS-001-001) and whether
`specs/index.json` is committed (OD-GSP-CORPUS-001-002). Neither blocks
drafting or building; the owner accepts or reverses each at merge.

## 1. Purpose

A role working on one ENS-GSP-* unit today loads 18–44 KB per
specification, of which the version-history table and the open-question
narrative in §0 are a growing share, plus a 14 KB `specs/README.md` whose
§8 register carries every decision ever taken in full prose. When `gsp`
runs against this repository, `constitution_text()` (`bin/gsp:1574`) has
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

## 3. Scope

In scope: every file under `specs/`, and one new `tests/corpus` suite
sourced by `tests/run`.

Out of scope: the root `README.md`, `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`,
`INSTALL.md`, `bin/gsp`, `libexec/`, `recipes/`, `config.yaml`.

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
| **FR-007** | `specs/state/` is written by `gsp state write`, never by hand. |
| **FR-008** | The index check passes on the migrated corpus. |

**FR-007.** The implementing change commits `specs/state/queue.md` and
`specs/state/decisions.md` as written by
`GSP_MAIN=<checkout> GSP_REPO=agabuza/goose-config gsp state write`.
*Acceptance:* `tests/corpus` asserts, offline, that both files carry the
generator header stamped with the current corpus sha. `gsp state check`
re-renders the queue from GitHub, so it is not part of `tests/run`; the
implementer runs it and states its result in the implementing PR body.

**FR-008.** `gsp-spec-index --root . check` reports `ok` with 0 warnings,
0 register rows and 15 records, and indexes every specification under
`specs/features/` and `specs/platform/`.
`specs/index.json` is not committed (OD-GSP-CORPUS-001-002): with no CI in
this repository to rebuild it, a committed copy would go stale on the
first amendment, and every reader already builds the index from disk.
*Acceptance:* `tests/corpus` runs the check against the repository
itself and asserts the counts above.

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

## 5. Non-goals

- Splitting the root `README.md` or `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`
  (phase 2, a separate specification).
- Fixing `gsp decision draft`'s bullet-form gaps (§2). The 13 records are
  completed by hand once; a generator fix is worth a unit only if a
  second corpus needs it.
- Writing `acceptance.md` files; the storefront layout allows them, and
  none exists to move.
- Any change to a requirement's meaning in the ten specifications.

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

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/corpus`, sourced by
   `tests/run` the way `install` and `calibration` are, running offline
   against the repository's own `specs/`.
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
   (house rule 5).

**History:** see specs/changes/, newest v1.0.5
