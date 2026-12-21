# GSP Conflict-Free Corpus — Two Independent PRs Share No File

**Specification ID:** ENS-GSP-CFREE-001
**Status:** `Proposed` — the implementing PR MAY begin once this
specification merges, per the owner's standing 2026-10-01 instruction
not to wait on adoption for the high-impact backlog.
`ENS-GSP-CFREE-001-ADOPT` is `proposed` and gates nothing here.
`OD-GSP-CFREE-001-001` is `accepted`, being the owner's own words of
2026-12-20. The six delegated records `-002` to `-007` are `proposed`:
each is a call the owner may reverse (§0.4, H-07).
**Version:** 1.0.2
**Date:** 2026-12-20
**Owners:** the repository owner — adoption, the six delegated records,
and the one deferral of §5.5; no other approver.
**Map:** Removes the five causes that make two unrelated PRs conflict:
tracked generated state, a verdict tied to an exact head, line-number
code citations, hand-kept per-unit lists, and the merge stack the
freeze guard forces. Read it before committing a generated file,
before citing code by line, before adding a list with one entry per
unit, or before changing what `gsp state write` writes.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-04, H-05, H-06,
H-07 and P-01; ENS-GSP-CORPUS-001 (FR-003's `**History:**` pointer,
FR-006 the §2 document map this unit replaces, FR-007 and FR-011 the
committed state and its marker this unit retires, FR-008 the index
check it extends, FR-010 the cache render it keeps and renames);
ENS-GSP-FREEZE-001 (guard 1's range in §5.1, narrowed by FR-018; §5.2
exception 1, retired with the tracked files it exempts; guard 2, which
this document's `Status:` block is written to pass);
ENS-GSP-CONT-001 (FR-013 the per-round base fetch, FR-023 the
SUPERSEDED round, §4.6's exit codes, the case file the carry is
recorded beside); ENS-GSP-HARD-001 (FR-014 to FR-017, the READY
acknowledgement FR-008 extends); ENS-GSP-SKEPTIC-001 (the per-head
record FR-009 extends, FR-040 the ask disposition);
ENS-GSP-GATES-001 (FR-022 and FR-024, the gate workflow FR-005
writes a job summary from without widening its permissions);
ENS-GSP-OWNER-001 (FR-014's notification, which the carry must not
re-fire); ENS-GSP-SPECQ-001 (the skeleton this document takes);
ENS-GSP-PROSE-001 (FR-001 the prose rule, FR-003's word caps);
ENS-GSP-SKILL-001 (FR-015's `state-regen` script, retired by FR-004);
ENS-GSP-INSTALL-001 (FR-001's manifest, named in §5.5 and deferred);
ENS-GSP-ASBUILT-001 (the sweep that reads these citations).
**History:** see specs/changes/, newest v1.0.2

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `ENS-GSP-CFREE-001-FR-nnn` in §8 and
written there as a bare `FR-nnn`. A sentence in §0 to §7 describes,
motivates or measures; it binds nothing on its own. Where §5 and §8
disagree, §8 governs. The skeleton's §0.5 is this document's
`**History:**` header line (ENS-GSP-CORPUS-001 FR-003); a `Version
history` heading is a defect in this corpus, not an omission.

### 0.2 Scope of authority

This document owns:

- whether a generated file is tracked in this repository, and where
  `gsp state write` puts its output (§5.1);
- where the owner reads the decisions register and the PR queue once
  neither is committed (§5.2);
- the definition of a pull request's **own change**, and the conditions
  under which a READY acknowledgement and a Skeptic verdict carry from
  one head to the next (§5.3);
- the form of a code citation anywhere under `specs/`,
  what resolves it, and who may still write a line number (§5.4);
- the rule against a file holding one entry per unit, and the
  replacement for `specs/README.md` §2 (§5.5);
- the one term added to guard 1's commit range, and the merge-ordering
  requirement that term removes (§5.6).

It leaves to others: what a specification must contain
(ENS-GSP-SPECQ-001); the corpus tree itself (ENS-GSP-CORPUS-001
FR-001 to FR-006); what guard 1 freezes and how it reports
(ENS-GSP-FREEZE-001 §5.1 to §5.3, unchanged but for the range); what
a review round does with findings (ENS-GSP-CONT-001); the review
recipes' content; and every question in issues #294 to #298.

### 0.3 Relationship to the documents this touches

Five causes sit under five owners, so no single amendment reaches
them all. This document states only the **delta** to each and restates
none of the rules those documents already carry.

- **ENS-GSP-CORPUS-001** — FR-007's commit obligation is withdrawn and
  FR-011's marker goes with it; FR-010's cache render is kept and
  renamed; FR-006's §2 map is replaced. Here: FR-001 to FR-004, FR-016.
- **ENS-GSP-FREEZE-001** — guard 1's range gains one `--not` term, and
  §5.2's first exception loses its subject. Here: FR-018, FR-019.
- **ENS-GSP-CONT-001** — a head move with an identical own change is
  neither a new round nor a SUPERSEDED one. Here: FR-007, FR-008.
- **ENS-GSP-HARD-001** — the READY acknowledgement records a digest
  beside its sha. Here: FR-008.
- **ENS-GSP-SKEPTIC-001** — the per-head record resolves at a carried
  head with no model call. Here: FR-009.
- **ENS-GSP-GATES-001** — the gate workflow writes a job summary; its
  `permissions:` block is unchanged. Here: FR-005.
- **ENS-GSP-SKILL-001** — FR-015's `state-regen` script has nothing
  left to regenerate into the tree. Here: FR-004.

The Skeptic's ask verdict on this brief (ask `c11bb7e01aae`, SLIMMER)
proposed amending ENS-GSP-CORPUS-001 for causes 1 and 4 and
ENS-GSP-CONT-001 for cause 2 instead of drafting a document.
`OD-GSP-CFREE-001-002` records why a new document was written anyway
and what was taken from the point.

### 0.4 Adoption gate

The owner is the only approver. `ENS-GSP-CFREE-001-ADOPT` is
`proposed` and gates neither the implementing PR nor this document's
merge. Six delegated records are open and none of them blocks a build
(H-07): `-002` the new document over three amendments, `-003` that
nothing stays committed under `specs/state/`, `-004` the four
lower-traffic shared lists brought under the rule by a warning rather
than rewritten here, `-005` the anchor form and the ban on a line
number in a normative sentence, `-006` the one term added to guard 1's
range, `-007` what the own change excludes and that the gate does not
carry.

One question is **not** answered here and is listed in §8's register
row: whether the storefront corpus (`agabuza/ensans-storefront`) should
stop committing its own `specs/state/`. H-06 puts that outside this
document; every rule here is keyed on what the repository actually
tracks, so the storefront keeps today's behaviour with no change and
no marker.

## 1. Executive decision

Two pull requests that change unrelated things conflict, because this
repository keeps four kinds of content in tracked files that every PR
rewrites, and loses a reviewed verdict whenever a PR is refreshed to
resolve one of those conflicts. The fix is one rule applied five
times: **a fact that a command can produce is not committed, and a
verdict is bound to a change rather than to a commit.**

`specs/state/decisions.md` and `specs/state/queue.md` stop being
tracked and are rendered into `$GSP_CACHE`. The decisions register
appears on GitHub in the gate run's job summary; the queue's content
is the Pulls page GitHub already renders. A READY verdict and a
Skeptic verdict carry to a new head when the PR's own change — its
diff against the merge base — is byte-identical to the one judged.
Code is cited by anchor (`bin/gsp:run_gates`), never by line, and
`gsp index check` fails on an anchor that does not resolve.
`specs/README.md` §2 is replaced by a `**Map:**` line in each document
and a `gsp spec map` renderer. Guard 1's commit range excludes
commits already on the integration branch, which removes the fixed
merge stack.

## 2. Problem and evidence

Measured on `origin/main` at `3e8c967` over the adoption run of
2026-12-16 to 2026-12-20: 18 specification items, 13 PR pairs, 178
commits.

### 2.1 Every pair of independent spec PRs shares two or three files

Taking the 18 spec PRs of the run and the 139 pairs among them whose
`specs/features/<slug>/` and `specs/platform/` directories are
disjoint — pairs that by construction change unrelated things:

| Shared file | Pairs sharing it |
|---|---|
| `specs/state/decisions.md` | 107 |
| `specs/state/queue.md` | 107 |
| `specs/README.md` | 17 |
| anything else | 2 or fewer |

The command that produced the table is in §6's metric row. Of 153
pairs over all 18, 124 share at least one file. Exclude the three
above and the figure falls to 19, and all but four of those 19 are
two PRs that genuinely amend the same document.

### 2.2 What the conflicts cost

- **34 of the run's 178 commits** (19%) are merges whose message is
  "state files regenerated" or "state regenerated".
- **31 of the 79 two-parent merges** produced a
  `specs/state/decisions.md` that differs from *both* parents — a
  hand resolution, not a fast-forward.
- **8 merges** produced a `specs/README.md` differing from both
  parents; two of them say so in the message ("README index: keep both
  entries"). The brief's own count was three; the measured figure is
  eight.
- One of those merges, `3c19067`, exists only to impose an order:
  "merge: stack the spec branch on spec/s3-s1 (merge-stack order)".
- Issue #183 records the same loop from the 2026-11-19 run, including
  one round that left the regenerated state uncommitted and turned CI
  red on FR-007.

### 2.3 The committed queue is stale within the hour

`specs/state/queue.md` at `3c19067` (2026-12-20T07:40Z) lists 14 open
PRs. By 08:34Z — 54 minutes later — **10 of the 14 had merged**. The
file is a copy of a page GitHub renders live, and its rows describe a
moment that has already passed by the time a reader opens it.

### 2.4 A refresh that changes nothing of the PR's own costs a round

A READY acknowledgement is keyed on the head sha
(`bin/gsp:ready_ack_write` writes `sha=`,
`bin/gsp:ready_ack_current` compares it), and a Skeptic record is
keyed on `<pr> <head>` (`bin/gsp:skeptic_rec`,
`bin/gsp:skeptic_replay`). §2.2's 34 merges each moved a head without
changing one line the PR itself wrote, so each one discarded a
verdict two roles had already produced. The operator's workaround was
to diff the PR's own added and removed lines before and after by hand
and ask the owner to waive the round.

### 2.5 Every line-number citation that can be checked is wrong

`specs/` carries **839** `bin/gsp:<line>` citations and 1,208
`<path>:<line>` citations in total. None points past end of file, so
staleness is invisible to a reader. Of the 25 citations that pair a
function name with a line and can therefore be checked mechanically,
**24 are wrong today**:

```text
function              cited at              actually at
constitution_text     bin/gsp:1574, :4646   4087
governing_specs       bin/gsp:3871          5825
status_line           bin/gsp:4598          5768
run_gates             bin/gsp:4223          6616
```

`constitution_text()` is cited at two different line numbers in two
documents, which is the prose rule's "two copies disagree" in its
literal form. Of 67 distinct function names cited by name, 58 resolve
in `bin/gsp` or `libexec/` and 64 resolve once `tests/`,
`sync-goose-config` and nested shell definitions are included — so an
anchor is nearly always available where a line number is used today.

### 2.6 Cause 5 is not what the brief supposed

An implementation PR's base is its specification branch: PR #285's
`baseRefName` is `spec/cont-review-run-states`. Guard 1's range is
`origin/<base>..<head>` (`libexec/gsp-freeze:guard1`), so every commit
on the integration branch that the specification branch has not yet
taken is **inside the range**. Other units' merged specification
commits then sit at or after the implementation boundary and classify
as `late`, which is why the code branch may not merge main before its
specification branch does.

Decommitting the state files does not touch this: main's foreign
specification commits are foreign whether or not `specs/state/` is
tracked. The brief's hypothesis — "a code PR that merges main no
longer carries foreign spec changes it did not write" — is
**CORRECTED**: it still carries them. The relaxation is real but it is
a change to the range, not a consequence of §5.1 (§5.6).

### 2.7 Decisions recorded here

| Record | Status | Decided by |
|---|---|---|
| `ENS-GSP-CFREE-001-ADOPT` | proposed | owner |
| `OD-GSP-CFREE-001-001` | accepted | owner, 2026-12-20 |
| `OD-GSP-CFREE-001-002` | proposed | drafter (proposed) |
| `OD-GSP-CFREE-001-003` | proposed | drafter (proposed) |
| `OD-GSP-CFREE-001-004` | proposed | drafter (proposed) |
| `OD-GSP-CFREE-001-005` | proposed | drafter (proposed) |
| `OD-GSP-CFREE-001-006` | proposed | drafter (proposed) |
| `OD-GSP-CFREE-001-007` | proposed | drafter (proposed) |

## 3. Current implementation assessment

- **The cache render** — `bin/gsp:state_live`, ENS-GSP-CORPUS-001
  FR-010. A six-column queue already lands under `$GSP_CACHE`,
  uncommitted by construction. FR-002 adds the register beside it.
- **The generator header** — `bin/gsp:state_header`. The stamp FR-002
  keeps; after FR-001's `git rm` the cache render is its only consumer
  in this repository.
- **The per-record source** — `specs/**/decisions/*.md`. The register's
  whole input, already one file per entry.
- **The index** — `libexec/gsp-spec-index:check` is the invariant run
  FR-012 and FR-017 extend; `header_line` already reads a `**Key:**`
  value, and `slugify` already makes a heading anchor.
- **The READY acknowledgement** — `bin/gsp:ready_ack_write`. One file
  per PR carrying a verdict and a sha; FR-008 adds one field.
- **The Skeptic record** — `bin/gsp:skeptic_rec`. A per-head record
  with a `path` op; FR-009 adds a carry op beside it.
- **The stale read** — `bin/gsp:stale_review_state` is the single place
  that answers "is the newest posted review stale?", and so FR-008's
  one call site.
- **Guard 1** — `libexec/gsp-freeze:guard1` and `:evil_merges` hold the
  range FR-018 narrows, in two functions and nowhere else.
- **The gate workflow** — `.github/workflows/gate.yml` already runs on
  every PR and every push to main, offline, with `contents: read`.

Nothing here needs new infrastructure. Every mechanism is one field,
one term or one output path away from the rule.

## 4. Scope and non-goals

**In scope.** `specs/state/` and every tracked reader of it;
`specs/README.md` §2 and the `**Map:**` header that replaces it; every
`<path>:<line>` citation under `specs/`; in `bin/gsp`
the state renderer, the READY acknowledgement, the Skeptic carry and
the freeze guard call site; in `libexec/` `gsp-freeze`'s range and
`gsp-spec-index`'s check and map; `.github/workflows/gate.yml`'s
summary step; `skills/gsp-operator`'s state pointers;
`docs/REFERENCE.md`'s state rows; the `tests/corpus`, `tests/freeze`
and new `tests/cfree` cases.

**Non-goals.**

- Changing what a specification must contain (ENS-GSP-SPECQ-001), the
  review recipes' content, or issues #294 to #298.
- Any change in `agabuza/ensans-storefront`, paired or otherwise
  (H-06). Every rule here reads what the repository tracks, so that
  corpus keeps today's behaviour untouched.
- Rewriting `tests/run`'s suite list, `install-manifest.txt`,
  `docs/REFERENCE.md`'s command table or the root `README.md` into
  derived form (§5.5, `OD-GSP-CFREE-001-004`).
- Making the gate workflow write to the repository. FR-005 writes a
  job summary; `permissions: contents: read` is unchanged, which is
  what ENS-GSP-GATES-001 FR-024 requires.
- Automatic rebasing, force-pushing or history rewriting of any open
  PR. FR-020 states a procedure the author runs.
- A merge driver. It was considered and rejected (§6): with nothing
  generated left in the tree there is nothing for it to drive.

## 5. The five causes, at their root

### 5.1 Generated state leaves the tree

`specs/state/decisions.md`, `specs/state/queue.md` and
`specs/state/queue.columns` are removed from the index and
`specs/state/` is ignored. `gsp state write` renders both files under
`$GSP_CACHE/state/` — where ENS-GSP-CORPUS-001 FR-010 already puts the
live queue — keeping the generator header and the index sha that
stamps it, and carrying forward the column choice `queue.columns`
made before FR-001 removed it, so the render's shape does not change
(FR-002). Nothing stays committed (`OD-GSP-CFREE-001-003`): the
register's input is already one file per record, and the queue's input
is GitHub.

`gsp state check` compared a committed render against a fresh one.
Where nothing is tracked under `specs/state/` there is nothing to
compare, so it prints one line naming `gsp state write` and exits 0.
The decision is read from `git ls-files`, not from a marker, so the
storefront's committed state is checked exactly as it is today.

ENS-GSP-FREEZE-001 §5.2's first exception — the `specs/state/**`
carve-out with its generator-header condition — keeps its text and
loses its subject here: no implementation PR can touch a path that is
not tracked. The helper's `state` and `state-hand` rules
(`libexec/gsp-freeze:frozen`, `:state_header_ok`) stay for the
storefront.

### 5.2 The owner keeps both reads, including on GitHub

| Read | By command | On GitHub |
|---|---|---|
| decisions register | `gsp decision index` | the gate run's summary |
| PR queue | `gsp state live` | the repository's Pulls page |

`gsp state write` produces both into `$GSP_CACHE/state/` and prints
that directory; the two commands above read what it wrote.

The register is derived entirely from files in the tree, so the gate
workflow renders it with no network call, no secret and no permission
beyond `contents: read`: it writes to `$GITHUB_STEP_SUMMARY`, which is
a file on the runner. ENS-GSP-GATES-001 FR-024's "no job may widen
it" is honoured, not amended.

The queue is not published, because publishing it is what made it
stale (§2.3). Its three stable columns are the Pulls page's own
columns and its three live columns were never readable on a second
machine (ENS-GSP-CORPUS-001 §2). Nothing the owner reads today is
lost: the stable half moves to the page that owns it, and the live
half stays where ENS-GSP-CORPUS-001 FR-010 already put it.

### 5.3 A verdict survives a no-change refresh

**The own change, defined.** For a pull request at head `H` with base
ref `B`, let `M = git merge-base B H`. The PR's **own change** is the
byte stream

```text
git diff --no-renames --no-color --full-index --text M H \
  -- . ':(exclude)specs/state'
```

and its **own-change digest** is that stream's SHA-256. `--full-index`
makes every blob id full-length, so the stream is a function of
content alone. The exclusion is one path and is there for the
storefront, which still commits generated state
(`OD-GSP-CFREE-001-007`); in this repository nothing is tracked there
and the exclusion matches nothing.

The digest is deliberately computed against the **current** merge
base. Merging the integration branch moves `M` forward; if the PR's
own edits are untouched and the integration branch did not change a
line the PR also changed, the stream is identical and the digest
matches. If the integration branch did change such a line, the stream
differs — correctly, because the PR's own change against its base has
genuinely changed and a reviewer has not seen it.

**The carry.** `gsp own <pr> [--at <sha>]` prints the digest, the
merge base it used and the paths it excluded. The READY
acknowledgement records the digest beside the sha, and the Skeptic
record gains a carry op. When a head moves and the digest is
unchanged, both verdicts carry to the new head and both heads are
recorded; when it differs, the round happens as it does today.

| At the new head | READY ack | Skeptic record |
|---|---|---|
| digest equal | carries, `carried_from` set | resolves, no model call |
| digest differs | cleared, as today | a round, as today |
| no digest recorded | cleared, as today | a round, as today |

A carried Skeptic record posts no second comment: `skeptic_replay`'s
existing "already judged at this head" path answers at the new head.

Two things do **not** carry. The gate: `bash tests/run` is per head
(ENS-GSP-GATES-001), and a merge of the integration branch can break a
build whose own change is identical, so `run_gates` runs at the new
head regardless. And the owner notification: ENS-GSP-OWNER-001 FR-014
fires from the ack's one write site, and a carry is not a second
ready-for-merge event.

A carry is also not ENS-GSP-CONT-001 FR-023's SUPERSEDED. That class
is for a head that moved *while a round was running*; a carry is a
head that moved between rounds with nothing of the PR's own changed.

### 5.4 Code citations are anchors

**The form.** `` `<path>:<anchor>` ``, where `<anchor>` names a thing
in the file rather than a position in it:

| Target | Anchor is | Resolved by |
|---|---|---|
| shell script | a function name | a line matching `^[ \t]*<anchor>\(\) *\{` |
| Python helper | a `def` or `class` name | `^[ \t]*(def\|class) <anchor>[(:]` |
| YAML recipe | a top-level key | `^<anchor>:` |
| Markdown | a heading slug, as `#<slug>` | a heading `slugify` matches |

The indented forms are deliberate: `bin/gsp` carries 15 nested
function definitions, and `libexec/` helpers nest `def` inside
`class`. A citation of a whole file carries no suffix at all —
`` `libexec/gsp-freeze` `` — which is what a reference to a data
table or a file header becomes.

**Who may still write a line number.** Nobody, in a sentence that
binds (`OD-GSP-CFREE-001-005`). Two places keep them: a file under
`specs/changes/`, which is frozen history, and the inside of a fenced
code block that reproduces a command's output verbatim, where the
number is part of the output rather than a claim about the tree. Both
are mechanically identifiable, so the check needs no judgement.

**The migration replaces the planned line-number sweep.**
`gsp spec cites migrate [<path>...]` resolves each `<path>:<line>`
citation to the anchor enclosing that line at the current head and
rewrites it; where no anchor encloses the line, the citation loses its
suffix. The command is idempotent — running it on migrated text
changes nothing — which is what makes FR-020's rebase procedure
mechanical rather than a hand resolution.

**An anchor is longer than the number it replaces.** A sweep that
rewrites a citation in place and stops there breaks the constitution's
80-column cap on every chain it touches, and turns a chain of five
positions inside one YAML key into that one key written five times.
FR-022 makes the three repairs part of the command rather than part of
the author's day: the run collapses, drops an anchor too long to write,
and re-wraps, so the swept corpus is what the command produces and a
re-run after a rebase stays mechanical.

### 5.5 No file holds one entry per unit

**The rule.** A list with one entry per unit, which a new unit must
append to, is a conflict between every pair of units that arrive
together. Such a list is either derived from the directory that
already is the list, or assembled from one file per entry. It is not
hand-kept.

**`specs/README.md` §2 is assembled from the documents.** Each
specification gains a `**Map:**` header line carrying the sentence §2
holds for it today, moved verbatim, including its "Read it before …"
clause where it has one; the value may wrap across lines, as
`**Governing and related specifications:**` already does, and runs to
the next line beginning `**` or to a blank line. `gsp spec map`
renders the map from those lines through
`libexec/gsp-spec-index:header_line`, sorted by document id. §2 keeps
its heading and one sentence pointing at the command and at the gate
run's summary, which carries the rendered map beside the register
(§5.2). Nothing is lost: the text now lives in the document it
describes, which is also the first thing a reader of that document
sees.

**The four others, found and named.** Each is a per-unit list, each
was measured over the run's 153 PR pairs, and none is rewritten here
(`OD-GSP-CFREE-001-004`):

| List | One entry per | Pairs sharing it |
|---|---|---|
| `tests/run`'s `source` block | test suite | 2 |
| `docs/REFERENCE.md`'s command table | command | 2 |
| `install-manifest.txt` | installed file | 1 |
| the root `README.md` | command | 0 |

Issue #182's own example is already gone: `tests/freeze` carries no
`FZ_CORPUS_EXPECT` and no other hard-coded corpus list, and
`tests/corpus`'s id-to-slug map is frozen at the original ten rather
than appended to. The recipe lists in `tests/run`, `tests/prose` and
`tests/hygiene` are per-rule sets — the recipes a stated rule governs —
not per-unit lists, so FR-015 does not reach them.

They are brought under the rule by a check that **warns**, naming the
list and the entry count, rather than by a rewrite in this PR pair.
The ratio decides it: 107 pairs against 2. Rewriting them would also
cross three further documents' requirements —
ENS-GSP-INSTALL-001 FR-001 names the manifest "single source of
truth", and `tests/run`'s order is load-bearing and commented
per suite (ENS-GSP-SKEPTIC-001 FR-030 places one suite by name) — for
a conflict that occurred once.

### 5.6 The merge stack

Guard 1's range becomes

```text
git -C <main> rev-list --no-merges --reverse <head> \
  --not <base> $BASELINE_REF
```

and `evil_merges`' range takes the same `--not` term. A commit already
reachable from the integration branch was reviewed and merged by the
owner under H-05; it cannot be an amendment smuggled into this
implementation PR, which is the only thing guard 1 exists to catch.

Every row of ENS-GSP-FREEZE-001 §5.1's outcome table is unchanged,
because every commit those rows name is a commit on the branch and not
on the integration branch: storefront #71 still reports six `late`,
goose-config #152 two, #158 and #122 one each, #163 and #154 stay
clean, the step 5 shape stays clean, and a feature-to-feature merge
carrying a `specs/` edit on its non-first parent stays `late` unless
that parent is already merged.

What the term removes is the ordering requirement: the implementation
branch may merge the integration branch whenever it likes, and its
specification branch need not carry main first. The branch stays
**based on** its specification branch — that is the ENS-WORKFLOW-001
step 5 shape and this document does not touch it. Only the stack goes.

## 6. Alternatives considered

One row per option: the option, why it was rejected, and who rejected
it.

- **Amend ENS-GSP-CORPUS-001 for causes 1 and 4 and ENS-GSP-CONT-001
  for cause 2, as the Skeptic's ask asked.** The five causes sit under
  five owners (§0.3), so two amendments leave causes 3 and 5 unowned;
  and the brief requires one PR pair, which two or three amendments
  reach only by one PR editing three documents — a PR that then
  conflicts with every PR amending any of them, which is the disease.
  *Rejected by drafter (proposed), `OD-GSP-CFREE-001-002`.*
- **Keep `specs/state/` committed, with a `.gitattributes` merge driver
  and a regenerate step (issue #183's own proposal).** A driver
  resolves the conflict after it happens; not committing the file means
  it never happens. The brief names the driver as the fallback "if
  something must stay committed", and nothing must.
  *Rejected by owner (brief, 2026-12-20: "Preferred: `specs/state/` is
  no longer committed").*
- **Keep `queue.md` committed with its three stable columns only.** It
  was already three columns (ENS-GSP-CORPUS-001 FR-011) and still went
  stale within the hour (§2.3): a row goes stale when the PR closes,
  not when a live column moves.
  *Rejected by drafter (proposed), `OD-GSP-CFREE-001-003`.*
- **Publish the register and the queue by committing them to main from
  CI.** Needs `contents: write` on the gate workflow, which
  ENS-GSP-GATES-001 FR-024 forbids, and reintroduces exactly the
  tracked generated file this unit removes.
  *Rejected by drafter (proposed).*
- **Key the carry on the tree sha at the new head.** A merge of the
  integration branch changes the tree even when the PR's own change is
  untouched, so a tree sha carries nothing; the own change is what a
  reviewer judged.
  *Rejected by owner (brief: "its diff against the merge base,
  generated files excluded").*
- **Keep line numbers and sweep them each release.** That sweep is what
  this unit replaces; §2.5 measures 24 of 25 checkable citations stale
  between sweeps, and a sweep touches every document, which is cause 3.
  *Rejected by owner (brief: "this replaces the planned line-number
  sweep").*
- **Generate `specs/README.md` §2 into the committed file.** Same
  objection as the merge driver: a generated tracked file conflicts.
  *Rejected by drafter (proposed).*
- **Drop guard 1's range change and rely on decommitting the state.**
  §2.6 measures that the range, not the state files, forces the stack.
  *Rejected by drafter (proposed), `OD-GSP-CFREE-001-006`.*

## 7. Risks and failure modes

One row per risk: what breaks, who or what notices, and the mitigation
or the decision that accepts it.

- **A carried READY is wrong: the own change is identical, but the
  integration branch it merged broke the behaviour.** Noticed by the
  gate, at the new head. FR-010 keeps `run_gates` per head; no gate
  result ever carries.
- **The digest matches across a force-push that rewrote history but not
  content.** Nobody notices. Accepted: the rule is deliberately about
  content, and a rewrite that changed no content changed nothing a
  reviewer judged.
- **An anchor resolves to the wrong thing, because two definitions in
  one file share a name.** Noticed by `gsp index check`. FR-012 treats
  an ambiguous anchor as a failure, like an unresolved one, so the
  citation must name something unique.
- **The citation sweep conflicts with an open PR amending a swept
  document.** Noticed by the PR author, on rebase. FR-014 makes
  `gsp spec cites migrate` idempotent, so FR-020's resolution is "take
  the incoming side, re-run the command" — mechanical, not a hand
  resolution.
- **A reader opens `specs/README.md` on GitHub and finds no map.**
  Noticed by the reader. FR-016 keeps §2 with a pointer to
  `gsp spec map` and to the gate summary, and each document's own
  `**Map:**` line is on its first screen.
- **`$GSP_CACHE` is empty on a fresh machine, so `gsp state live` has
  nothing to print.** Noticed by the operator. ENS-GSP-CORPUS-001
  FR-010 already exits 1 naming `gsp state write`; unchanged here.
- **The job summary is retained only as long as its workflow run.**
  Noticed by the owner, after the retention window. Accepted: every run
  on main carries it, and the register regenerates from the tree at any
  commit — the records are the durable copy.
- **Guard 1's narrowed range lets through a specification edit that
  reached the branch through the integration branch.** Nobody notices.
  Accepted and intended: the owner merged that edit under H-05, and
  §5.6 shows no ENS-GSP-FREEZE-001 §5.1 row changes verdict.
- **An implementation PR still refuses because its specification
  branch is behind.** Noticed by the author, at the refusal. Out of
  this unit: guard 2 requires the document to resolve at
  `origin/<base>`, a condition FR-018 does not touch.

## 8. Functional requirements

### 8.1 Generated state leaves the tree

| ID | Requirement |
|---|---|
| **FR-001** | `specs/state/` holds no tracked file, and is ignored. |
| **FR-002** | `gsp state write` renders both files under `$GSP_CACHE`. |
| **FR-003** | `gsp state check` is a no-op where nothing is tracked. |
| **FR-004** | Every tracked reader of the committed copy is re-pointed. |

**FR-001.** The implementing PR MUST `git rm` `specs/state/decisions.md`,
`specs/state/queue.md` and `specs/state/queue.columns`, and MUST add
`specs/state/` to `.gitignore`. This withdraws
ENS-GSP-CORPUS-001 FR-007's commit obligation and retires its FR-011
marker for this repository.
*Acceptance:* `tests/cfree` asserts `git ls-files specs/state` is empty
and `git check-ignore specs/state/decisions.md` exits 0.

**FR-002.** `gsp state write` MUST write `decisions.md` and `queue.md`
under `$GSP_CACHE/state/`, each keeping the generator header and index
sha of `bin/gsp:state_header`, and MUST write nothing under `specs/`
when `specs/state/` holds no tracked file. It MUST carry this
repository's current column choice — `specs/state/queue.columns`'s
value at the commit FR-001 removes it — into the `$GSP_CACHE/state/`
render, so the relocation does not change the shape the owner reads.
It MUST print the directory it wrote.
*Acceptance:* a write with a stubbed `gh` and a temp `$GSP_CACHE`
leaves both files there with the header, leaves `specs/` unchanged,
and prints the cache path; `tests/cfree` fixes a repository whose last
committed `queue.columns` read `stable` and asserts the migrated
`queue.md` under `$GSP_CACHE/state/` still renders three columns with
no `queue.columns` tracked anywhere in the repository.

**FR-003.** Where `git ls-files specs/state` is empty,
`gsp state check` MUST print one line naming `gsp state write` and
exit 0, reaching no network. Where it is not empty, today's behaviour
is unchanged.
*Acceptance:* `tests/cfree` runs it against the repository with `gh`
shimmed to fail and asserts exit 0 and the named command; a fixture
with a tracked state file asserts today's drift check still fires.

**FR-004.** No tracked file outside `specs/changes/` MUST assert that
`specs/state/*.md` is committed. The readers are
`.github/workflows/gate.yml`, `bin/gsp` (`state_write`, `state_check`,
`state_live` and the `state` usage lines), `docs/REFERENCE.md`,
`tests/corpus`, `tests/freeze`, `skills/gsp-operator/SKILL.md`,
`skills/gsp-operator/references/pointers.md` and
`skills/gsp-operator/scripts/state-regen`, which is removed with its
manifest line.
*Acceptance:* `git grep -l 'specs/state'` outside `specs/` returns
only files whose hit is the ignore rule or a sentence about the
storefront; `tests/corpus`'s FR-007 and FR-011 cases are replaced, not
deleted silently.

### 8.2 The owner's two reads

| ID | Requirement |
|---|---|
| **FR-005** | The gate run's summary carries the register and the map. |
| **FR-006** | The queue stays available by command, and on the Pulls page. |

**FR-005.** `.github/workflows/gate.yml` MUST append the rendered
decisions register and document map to `$GITHUB_STEP_SUMMARY` on a
push to main, from the tree alone, with no network call and no change
to its `permissions:` block (ENS-GSP-GATES-001 FR-024). A render
failure MUST NOT fail the gate.
*Acceptance:* `tests/cfree` asserts the workflow's `permissions:`
block still reads `contents: read` only, that the summary step runs
only on `push`, and that it calls no `gh`.

**FR-006.** `gsp state write` and `gsp state live` MUST remain the
commands that produce the queue, and `docs/REFERENCE.md` MUST name the
repository's Pulls page as where it is read on GitHub. No command MUST
write a queue into a checkout.
*Acceptance:* `tests/cfree` asserts `gsp state live` reprints the
cached render offline and that no tracked file under `specs/` matches
the queue's header.

### 8.3 A verdict survives a no-change refresh

| ID | Requirement |
|---|---|
| **FR-007** | `gsp own <pr>` prints the own-change digest, defined once. |
| **FR-008** | The READY acknowledgement records the digest and carries. |
| **FR-009** | The Skeptic's verdict carries at the same test. |
| **FR-010** | The gate and the owner notification do not carry. |

**FR-007.** `gsp own <pr> [--at <sha>]` MUST print §5.3's digest, the
merge base it used and the excluded paths. The digest MUST be the
SHA-256 of `git diff --no-renames --no-color --full-index --text
<merge-base> <head> -- . ':(exclude)specs/state'`, computed in one
place that every caller uses.
*Acceptance:* a fixture PR whose head moves by a merge of the base
yields one digest at both heads; a fixture with one added line yields
two.

**FR-008.** `bin/gsp:ready_ack_write` MUST record the digest beside
the sha. When `bin/gsp:stale_review_state` reports STALE and the
digest at the current head equals the recorded one, the
acknowledgement MUST carry: the file records both heads, the newer as
`sha=` and the judged one as `carried_from=`. A differing or absent
digest MUST clear it exactly as today.
*Acceptance:* `tests/cfree` drives a head move with an identical
digest and asserts `gsp loop` exits 0 without a model call; a changed
digest asserts a round runs.

**FR-009.** `gsp skeptic` MUST resolve at a carried head with no model
call and no second comment: `skeptic_rec` gains a `carry <pr> <head>
--from <judged-head>` op that makes `skeptic_answered` and `is-posted`
answer at the new head. The verdict and its ask disposition are
unchanged.
*Acceptance:* `tests/cfree` asserts a second `gsp skeptic` at a
carried head posts nothing and calls no model, and that a differing
digest produces a round.

**FR-010.** `run_gates` MUST run at the carried head: no gate result
carries. `owner_notify` MUST NOT fire on a carry
(ENS-GSP-OWNER-001 FR-014's ready-for-owner-merge is one event per
verdict, not per head).
*Acceptance:* a carried head with a red gate asserts the gate fails
and the carry does not override it; `tests/cfree` asserts exactly one
notification across a judged head and its carry.

### 8.4 Code citations are anchors

| ID | Requirement |
|---|---|
| **FR-011** | A code citation names an anchor, in §5.4's four forms. |
| **FR-012** | `gsp index check` fails on an unresolved or ambiguous anchor. |
| **FR-013** | A line number appears only in two mechanical places. |
| **FR-014** | `gsp spec cites migrate` performs and re-performs the sweep. |
| **FR-022** | The sweep's own output obeys the constitution's 80 columns. |

**FR-011.** A citation of code under `specs/` MUST take
the form `` `<path>:<anchor>` `` with `<anchor>` as §5.4's table
defines it, or `` `<path>` `` where no anchor encloses the subject.
*Acceptance:* `tests/cfree` asserts every citation in `specs/` outside
`specs/changes/` matches the anchor form.

**FR-012.** `gsp index check` MUST report an error, not a warning, for
each citation whose anchor resolves to no line or to more than one, naming
the file, the citation and the count. The resolver MUST accept
indented definitions.
*Acceptance:* a fixture with a renamed function fails the check naming
the citation; a fixture citing a nested shell function passes; a
fixture with two same-named functions in one file fails.

**FR-013.** A `<path>:<line>` citation MUST appear only in a file under
`specs/changes/` or inside a fenced code block reproducing command
output. `gsp index check` MUST fail on any other.
*Acceptance:* `tests/cfree` asserts the repository passes, and that a
line-number citation added to a requirement body fails.

**FR-014.** `gsp spec cites migrate [<path>...]` MUST rewrite each
`<path>:<line>` citation to the anchor enclosing that line, dropping
the suffix where none encloses it, and MUST be idempotent: a second run
on its own output changes no byte. A `` `:<line>` `` continuation MUST
be rewritten wherever it stands, including on the line after the one
carrying the path it continues — this corpus wraps a nine-citation
chain, so two of nine were left behind by a same-line rule.
*Acceptance:* running it twice over `specs/` leaves the second run with
an empty diff; the first run's diff touches citation tokens and the
line breaks FR-022 requires, and nothing else; a continuation on a
wrapped line migrates.

**FR-022.** No line `gsp spec cites migrate` writes may exceed the
constitution's 80 columns, and no citation it writes may repeat an
anchor a neighbouring citation of the same chain already names. To that
end, over each line it rewrites, the command MUST collapse a run of
citations resolving to one identical anchor into a single citation;
write a citation whose anchor cannot fit inside the cap as the bare
`` `<path>` `` FR-011 also allows; and re-wrap the line, never breaking
inside a code span and never leaving a continuation line that begins
with a markdown block marker. A table row cannot be wrapped and is left
alone: H-01 still binds it, by hand.
*Acceptance:* `tests/cfree` asserts no line the change adds under
`specs/` exceeds 80 columns; a fixture whose chain repeats one anchor
collapses to one citation; a fixture whose anchor exceeds the cap keeps
the bare path.

### 8.5 No file holds one entry per unit

| ID | Requirement |
|---|---|
| **FR-015** | No tracked file holds a hand-kept list with one entry per unit. |
| **FR-016** | §2 is replaced by `**Map:**` lines and `gsp spec map`. |
| **FR-017** | The four lists of §5.5 are warned about, with their counts. |

**FR-015.** A list that a new unit must append to MUST be derived from
the directory that is already the list, or assembled from one file per
entry. The rule binds a list added after this document; §5.5's four
existing lists are governed by FR-017.
*Acceptance:* `tests/cfree` asserts no tracked file names every
`specs/features/<slug>/` directory, and that adding a feature
directory to a fixture requires no edit outside it.

**FR-016.** Each specification MUST carry a `**Map:**` header line
holding its `specs/README.md` §2 sentence verbatim, wrapping as
`**Governing and related specifications:**` does. `gsp spec map` MUST
render the map from those lines, sorted by document id. §2 keeps its
heading and one pointer sentence.
*Acceptance:* `gsp spec map` lists every document under
`specs/features/` and `specs/platform/`; `tests/cfree` asserts §2
carries no per-document entry and every document carries a `**Map:**`
line.

**FR-017.** `gsp index check` MUST warn, naming each list and its
entry count, for `tests/run`'s `source` block,
`docs/REFERENCE.md`'s command table, `install-manifest.txt` and the
root `README.md`. The warning MUST NOT fail the check.
*Acceptance:* `tests/cfree` asserts four warnings by name and exit 0.

### 8.6 The merge stack

| ID | Requirement |
|---|---|
| **FR-018** | Guard 1's two ranges exclude the integration branch. |
| **FR-019** | No arm requires the specification branch to carry main first. |

**FR-018.** `libexec/gsp-freeze:guard1` and `:evil_merges` MUST compute
their ranges as `rev-list [--no-merges|--merges] --reverse <head>
--not <base> <integration>`, where `<integration>` is `$BASELINE_REF`
passed in by the caller. Nothing else about guard 1 changes.
*Acceptance:* `tests/freeze` keeps every ENS-GSP-FREEZE-001 §5.1
outcome row; a new fixture where the branch merged the integration
branch ahead of its specification branch asserts `clean` where it
reports `late` today.

**FR-019.** `bin/gsp:spec_freeze_guard`'s refusal message MUST NOT
instruct the author to merge the specification branch first, and no
arm MUST refuse for that ordering alone.
*Acceptance:* `tests/cfree` asserts the message names only the routes
ENS-GSP-FREEZE-001 §5.3 lists.

### 8.7 Migration and measurement

| ID | Requirement |
|---|---|
| **FR-020** | One PR pair, rebasable onto without a hand resolution. |
| **FR-021** | The metric is measured before and after, by one command. |

**FR-020.** The migration MUST be one specification PR and one
implementation PR. The implementation PR's body MUST carry the rebase
procedure for an open PR: merge it, take the incoming side of any
swept document, re-run `gsp spec cites migrate`, and drop
`specs/state/` from the index.
*Acceptance:* the body carries the procedure; `tests/cfree` asserts
`gsp spec cites migrate` is idempotent (FR-014), which is what makes
the second step mechanical.

**FR-021.** The implementation PR's body MUST state §2.1's table
measured again at its head, produced by the command it names, with
zero files shared by any pair of spec PRs whose specification
directories are disjoint.
*Acceptance:* the body carries the command, the before figures of §2.1
and the after figures.

### 8.8 Register of open questions

| Question | Where it lives |
|---|---|
| Does the owner adopt this document? | `ENS-GSP-CFREE-001-ADOPT` |
| A new document over three amendments? | `OD-GSP-CFREE-001-002` |
| Nothing stays committed under `specs/state/`? | `OD-GSP-CFREE-001-003` |
| The four lists warned about, not rewritten? | `OD-GSP-CFREE-001-004` |
| The anchor form, and no line number that binds? | `OD-GSP-CFREE-001-005` |
| One `--not` term in guard 1's range? | `OD-GSP-CFREE-001-006` |
| What the own change excludes; what does not carry? | `OD-GSP-CFREE-001-007` |

One question is not answered: whether the storefront corpus should stop
committing its own `specs/state/`. H-06 puts it in ENS-WORKFLOW-001's
corpus, not this one. Every rule here reads what the repository
tracks, so that corpus is unaffected either way (§0.4).

**History:** see specs/changes/, newest v1.0.2
