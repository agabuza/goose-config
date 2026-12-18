# GSP README One-Pager — A Short Entry Page, the Manual Beside It

**Specification ID:** ENS-GSP-README-001
**Status:** `Accepted` — `ENS-GSP-README-001-ADOPT` is `accepted`,
`decided_by: owner (by merge of this PR, #284)` under H-07, logged
under the owner's 2026-12-17 delegation ("make necessary decisions on
my behalf which I will review in the morning report"); the
implementing PR (§9 step 3) MAY open as a stacked draft on this
specification's own branch before this or §9 step 2's specification
PR merges (owner, 2026-12-16; decisions delegated 2026-12-17) —
merging still follows §9's order, PR 1 then PR 2 then PR 3, and is
the owner's act alone. `OD-GSP-README-001-001` through `-006`
are `accepted` on the same basis (§0.4). The merge of this
specification PR is the owner's act alone (constitution H-05,
ENS-WORKFLOW-001 §5).
**Version:** 1.0.2
**Date:** 2026-12-17
**Owners:** the repository owner — adoption, the reference's name and
path (`OD-GSP-README-001-001`), and §0.4's five delegated calls
should they wish to reverse any; no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); ENS-WORKFLOW-001 (§2.6 records, §3.2 the PR body,
§5 the merge gate, FR-020 delegated calls) — applied, never
redefined; the constitution's H-01, H-05, H-06, H-07, P-01;
ENS-GSP-CORPUS-001 (§0.3 and §5 — this document is the phase-2 unit
they defer to); ENS-GSP-FREEZE-001 (Guard 1 §5.2, FR-021);
ENS-GSP-ASBUILT-001 (FR-011); ENS-GSP-SKILL-001 (FR-003, FR-019,
FR-021); ENS-GSP-INDEP-001 (FR-017); ENS-GSP-METRICS-001 (FR-029);
ENS-GSP-COCKPIT-001 (FR-038); ENS-GSP-SKEPTIC-001 (FR-028, FR-044);
ENS-GSP-SPECQ-001 (FR-020, FR-021); ENS-GSP-INSTALL-001 (FR-008,
FR-009); ENS-GSP-HYG-001 (FR-012); ENS-GSP-QUOTA-001 (§5);
ENS-GSP-PROSE-001 (FR-003 the per-requirement caps, FR-004 the
`Why:` line).
**History:** see specs/changes/, newest v1.0.2

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY are ENS-SDS-001's. Every MUST here
carries an `ENS-GSP-README-001-FR-nnn` id in §8, cited `FR-nnn`.

### 0.2 Scope of authority

This document owns the root `README.md`: what the file is for, which
sections it carries, how long it may be, and where the manual that
stands there today lives instead. It owns the path every other
document, suite and operator-skill pointer uses to reach that manual.

It leaves the manual's own content untouched (§4), every behaviour in
`bin/gsp` untouched, the merge gate to H-05, and everything the
storefront workflow sees to H-06.

### 0.3 Relationship to the documents this touches

ENS-GSP-CORPUS-001 §0.3 holds the root `README.md` out of its own
scope as "a separate later unit (owner, 2026-10-07: 'Phase 2,
separate PRs')", and its §5 names splitting that file as a non-goal,
"phase 2, a separate specification". **This is that specification.**
ENS-GSP-FREEZE-001 FR-021 and ENS-GSP-QUOTA-001 §5 each defer to the
same reservation in the same words; neither is reopened here, and
both are re-pointed by §5.3.

Nine specifications assert or cite root-`README.md` content. §5.3
re-points every one of them by path alone. No requirement's meaning
changes, no acceptance is weakened, and none of the nine is reopened
for any other reason.

ENS-GSP-FREEZE-001 Guard 1 (§5.2, three exceptions and no fourth)
refuses an implementation PR that amends a specification. That is why
§9 delivers this unit as three pull requests and not one.

### 0.4 Adoption gate

`ENS-GSP-README-001-ADOPT` is `accepted`, `decided_by: owner (by
merge of PR #284)` under H-07 — logged under the owner's 2026-12-17
delegation and confirmed by that merge; the `Status:` block above
states what it now authorises.
`OD-GSP-README-001-001` — the reference's name and path — is
`accepted` at the brief's own default, `docs/REFERENCE.md`, on the
same basis; the owner may still rename it at merge. The five
delegated calls are `accepted` on the same basis, each at its drafted
value (ENS-WORKFLOW-001 FR-020): `-002` the line cap and floor;
`-003` whether the reference joins `sync-goose-config`'s copied set;
`-004` the path amendment edited into nine documents rather than
tabled once here; `-005` which legs of ENS-GSP-INSTALL-001 stay on
the entry page; `-006` where the freshness check lives and that it
shares one command-name set.

### 0.5 Where the version history lives

`specs/changes/`, one file per version, newest named by the header's
`**History:**` pointer (ENS-GSP-CORPUS-001 FR-003).

## 1. Executive decision

The owner decided, 2026-12-17, that the root `README.md` becomes a
short entry page: what gsp is, how a change travels through it, how it
works, which providers it uses, what it wins, and how a new machine is
set up. Today's manual moves beside it, unchanged, so its history
follows it. Whether to make the change is not reopened.

What this document settles is the manual's new path, the entry page's
section list and size, the twenty-five gate assertions and nine
specifications that must follow the manual, the one check that keeps
the page short and true, and the order the three PRs merge in.

## 2. Problem and evidence

The root `README.md` is 2,235 lines and 134,137 bytes
(`wc -l -c README.md`, 2026-12-17). ENS-GSP-CORPUS-001 §0.3 sized it
at 100 KB when that document was written; it is 131 KB now.

Its first line is `# Model routing — Codex tiers replace Muse
(2026-09-23)`, and its second block tells the reader that "everything
below this note is a dated record of earlier routing"
(`README.md:1-25`). The file is therefore already shaped as an
archive with a correction layer on top: its own routing table
(`README.md:56-60`) and its role table (`README.md:376-380`) name
models the recipes no longer pin. A file that has to open by
disowning the rest of itself is a reference, not an entry page.

### 2.1 The requester's claims, checked against the tree

- *2,235 lines* — CONFIRMED (`wc -l README.md` → 2235).
- *Opens with a dated model-routing changelog* — CONFIRMED
  (`README.md:1`).
- *Never tells a newcomer what gsp is, how a change travels through
  it, or how to install it* — CORRECTED. `README.md:903-949` names
  `define`, `build` and `build-pr`; `:1050-1081` is the daily
  sequence; `:2224-2235` is the install step. All three are present,
  903 to 2,228 lines in. The defect is order and length, not absence.
- *`tests/run`: "bin/gsp exposes every command the README table
  names"* — CORRECTED. That sentence is the header comment at
  `tests/run:7`. The case at `tests/run:821-824` greps `bin/gsp`'s
  own usage text for ten literal strings and never opens `README.md`;
  no command-existence check over the README exists today.
- *`tests/skill` FR-003 and FR-021 assert named `##` headings and the
  text above `# Goose setup`* — CONFIRMED (`tests/skill:371-374`,
  `:1639-1656`).
- *`tests/independence` FR-017 asserts the rule's sentence, "Open gap,
  found 2026-09-15", and the guard box* — CORRECTED. The sentence and
  four guard-box words are asserted PRESENT; "Open gap, found
  2026-09-15" is asserted ABSENT (`tests/independence:874-883`).
- *`tests/asbuilt` FR-011 asserts a `gsp asbuilt` row and section* —
  CONFIRMED (`tests/asbuilt:923-934`), and incomplete: `:936-944`
  also forbids the diff against `origin/main` from removing any
  README heading.
- *Specifications cite `README.md:<line>` as evidence* — CONFIRMED.
  Nine documents do; five of them are the ones named.

### 2.2 What the brief says about the code, checked

- *`bin/gsp` is bash with no daemon, one detached process per lane* —
  CORRECTED. `bin/gsp:1` is `#!/usr/bin/env bash` and there is no
  daemon, but `skills/gsp-operator/scripts/launch:118-140` starts
  **two** processes in two sessions: a supervisor outside the lane's
  process group, and the lane. The supervisor is why a group kill
  still leaves the one status line an operator waits on.
- *Deterministic Python helpers in `libexec/` that make no model
  call* — CONFIRMED. 26 helpers, every one `#!/usr/bin/env python3`;
  none invokes `goose` (`libexec/gsp-case` names `goose run` in prose
  only).
- *Recipes, one role prompt each, each pinning provider and model* —
  CORRECTED. 30 of 31 pin both; `recipes/probe.yaml` pins neither,
  because the probe is handed the rung it is testing.
- *The Codex subscription is reachable, not a default* — CORRECTED.
  Seven recipes pin `chatgpt_codex` at rung 0, so it is a committed
  recipe default; the two env profiles override all of them but
  `spec-verify` and `spec-paraphrase` onto `claude-acp`, so what is
  not a default is a Codex rung in a lane.
- *A local Ollama model for small helper roles* — CONFIRMED. 13
  recipes pin `ollama`/`granite-agent`, and `config.yaml:80-82`
  routes every delegated subagent there.
- *Quota is checked before a call* — CONFIRMED. `bin/gsp:977-1070`:
  one check per rung, four verdicts, failing open.
- *A role falls back down its rung ladder* — CONFIRMED.
  `bin/gsp:545-548` — every model call goes through `goose_run`, "so
  the ladder lives here and nowhere else"; `ladder_for` at `:745`.
- *The DashScope platform is gone* — CORRECTED. Both env profiles set
  `GSP_DASHSCOPE=0`, but `config.yaml:56-58` still enables it and
  `recipes/pr-review.yaml` still pins `dashscope` at rung 0. Gone
  from every lane, not from the committed pins.

## 3. Current implementation assessment

**Twenty-five assertions read the root `README.md`**, across nine
suites: `tests/asbuilt` (3), `tests/cockpit` (2), `tests/freeze` (4),
`tests/independence` (4), `tests/install` (1), `tests/metrics` (2),
`tests/skeptic` (4), `tests/skill` (3), `tests/specq` (2) — counted
as `grep -rn '\$repo/README.md' tests/`. A twenty-sixth site is a
pathspec, not an assertion: `tests/skeptic:4924` names `README.md`
among the paths whose added lines it holds to 80 columns.

Twenty-three of the twenty-five are content greps over a path, and
follow the manual by changing the path and nothing else. One stays
where it is (§5.6). One, `tests/freeze:2305`, is the working-tree
half of a heading guard.

**Two heading guards are the reason this is not a text edit.**
`tests/asbuilt:936-944` requires the diff of `README.md` against
`origin/main` to add at most one heading and remove none.
`tests/freeze:2297-2328` requires that no heading present on
`origin/main:README.md` has gone. Each reads the base side by a path
the `$repo/README.md` grep does not match — `tests/asbuilt:938` and
`tests/freeze:2303`. Both run on every pull request,
whatever it touches. A new entry page removes about forty-five
headings and adds seven, so both guards red on the move itself, and
no re-pointing of the path alone fixes that: with a pathspec of
`docs/REFERENCE.md` alone, git cannot pair the moved blob with the
deleted one and reports every heading as added.

**Three operator-skill pointers send the reader to a README heading**
— `references/pointers.md:27`, `references/launch-and-wait.md:48`
and `:75` — and `references/gotchas.md:62` cites `README.md:417-425`.
`tests/skill`'s FR-003 case asserts two of those heading strings in
both `skills/` and `README.md`, so the two surfaces move together or
disagree.

**One assertion is not about the manual at all.**
`tests/install:519-529` requires `sync-goose-config --install` to
appear within five lines of a word matching `merg` in **both**
`INSTALL.md` and `README.md` (ENS-GSP-INSTALL-001 FR-008). What it
protects — that an operator reading the entry page learns the
post-merge install step — is entry-page business, not reference
business. §5.6 keeps it where it is.

**The sync list is a second copy of the path.**
`sync-goose-config:36` lists `README.md` among the five things copied
in both directions, and ENS-GSP-INSTALL-001 FR-009 requires the two
directions to carry an identical set. After the move, the installed
`~/.config/goose/README.md` is the entry page.

## 4. Scope and non-goals

In scope: the root `README.md`; one new reference file; the
twenty-five assertions and one pathspec in `tests/`; the nine
specifications of §5.3; the four operator-skill pointers of §5.5;
one new check in `tests/run`.

Non-goals:

- Rewriting, pruning, re-ordering or correcting the manual. It moves
  as it is, byte for byte (FR-001). Its stale routing and role tables
  (§2) move with it and are a later unit's problem.
- Any behaviour change in `bin/gsp`, `libexec/` or any recipe.
- Moving `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`, which
  ENS-GSP-CORPUS-001 §5 defers in the same breath as the README. It
  stays at the root.
- Adding the reference to `sync-goose-config`'s copied set
  (`OD-GSP-README-001-003`).
- Weakening either heading guard, or any other assertion, to make the
  move pass. §5.4 re-aims them; it does not relax them.
- A `docs/` tree. One file is added under that directory and nothing
  else is moved into it.

## 5. The move, the page and the re-points

### 5.1 The move

One `git mv README.md docs/REFERENCE.md`, no content change in the
same commit, so `git log --follow docs/REFERENCE.md` reaches the
manual's whole history and every `README.md:<line>` citation in the
corpus keeps its line number. The name is the owner's
(`OD-GSP-README-001-001`), drafted at the brief's default.

### 5.2 The entry page

Seven sections, in this order, plain prose and short lists:

1. **What this is.** Two or three sentences: gsp is a bash
   orchestrator over the Goose CLI that takes a problem statement to a
   reviewed specification PR and then to a reviewed implementation PR.
   Nothing merges without the owner.
2. **The workflow in one line**, then the steps: problem statement →
   Skeptic ask → specification PR → spec review loop → owner merges →
   `build-pr` writes a receipt → implementation PR → code review loop
   → READY plus Skeptic gate → owner merges.
3. **How it works.** The layers, one line each: the operator session
   and the `gsp-operator` skill; `bin/gsp`, bash, no daemon, a
   detached lane per run; the deterministic Python helpers in
   `libexec/` that make no model call; the recipes, one role prompt
   each, pinning provider and model; the Goose CLI as agent runtime;
   state in GitHub PRs, the `specs/` corpus and `$GSP_CACHE`.
4. **Providers ("clouds").** Stated from the tree and the env
   profiles, never from the brief (FR-005).
5. **Key points and wins.** Writer and checker are never the same
   model; the guards that run before any model call; the Skeptic's
   question of whether to build at all; a specification and a receipt
   per change. No number the repository cannot reproduce (FR-006).
6. **Set it up yourself.** The shortest working path for a new
   machine, pointing at `INSTALL.md` and `sync-goose-config --install`
   for the detail (FR-007).
7. **Where to read more.** The reference, `INSTALL.md`,
   `specs/README.md`, `specs/constitution.md` (FR-008).

At most 150 lines and at least 90 (`OD-GSP-README-001-002`): the cap
is what the owner asked for as "roughly 100 to 150", and the floor is
what stops a later round from answering a review finding by deleting
a section. Every line is within 80 columns, counted in bytes, per
FR-003's own bound rather than `tests/skeptic:4924`'s branch-diff
check — that pathspec entry moves to the reference with the manual
(§5.4, FR-010), since the entry page starts clean and has no
pre-existing debt to grandfather. `awk 'length'` under `LC_ALL=C`
counts bytes — an em dash is three of them.

### 5.3 The nine specifications

Each of these is amended by path alone, in its own text, in the
specification PR of §9 step 2 (`OD-GSP-README-001-004`):

- **ENS-GSP-ASBUILT-001** — FR-011's section, row and heading guard;
  §3's `README.md:450`.
- **ENS-GSP-FREEZE-001** — FR-021's section, row and heading guard.
- **ENS-GSP-SKILL-001** — FR-003's two headings; FR-021's dated note,
  and the "dated `##` section per change" style remark beside it.
- **ENS-GSP-INDEP-001** — FR-017's guard box, and the
  `README.md:412-434` and `:3-14` evidence.
- **ENS-GSP-METRICS-001** — FR-029's README surface.
- **ENS-GSP-COCKPIT-001** — FR-038's README text and Agent Deck
  credit.
- **ENS-GSP-SKEPTIC-001** — FR-028 item 4 and FR-044 surface 4.
- **ENS-GSP-SPECQ-001** — FR-020 item 3's `## Commands` row.
- **ENS-GSP-HYG-001** — FR-012's `README.md:78-125`.

Four clauses reserve this file for a later unit rather than assert
its content — ENS-GSP-CORPUS-001 §0.3, its §5 non-goal,
ENS-GSP-FREEZE-001 FR-021 and ENS-GSP-QUOTA-001 §5 — and each gains
one sentence naming this document as the unit it waited for.

ENS-GSP-SKILL-001 FR-021's parenthetical calls "a dated `##` section
per change" the README's established style. After the move that
sentence describes the reference, and the entry page is explicitly
not written that way (§5.2). The amendment says so.

### 5.4 The twenty-five assertions and the two heading guards

Twenty-three change path and nothing else. The two heading guards
cannot: they read a base-side blob, and on the move PR the base side
still holds the manual at the old path.

Both resolve the base-side blob the same way, by one rule: try
`origin/<base>:docs/REFERENCE.md`, and fall back to
`origin/<base>:README.md` when that path does not exist on the base.
On the move PR the fallback fires and the diff is empty, because the
move is byte-identical. On every PR after it the first arm fires and
the guards go on measuring exactly what they measure now. The entry
page is out of both pathspecs, so its seven headings are neither a
removal of forty-five nor an addition of seven.

`tests/skeptic:4924`'s pathspec names the reference path in place of
`README.md`, so the reference's added lines stay under the same
80-column rule the manual's were, grandfathering its pre-existing
long lines the way the manual's own entry did; the new entry page
carries none, and FR-003's bound already covers it directly.

### 5.5 The operator skill

`references/pointers.md:27-32` and
`references/launch-and-wait.md:48` and `:75` name "the README
heading" or "the README's section"; `references/gotchas.md:62` cites
`README.md:417-425`. All four say the reference's name instead. The
pointers themselves — the heading strings `tests/skill`'s FR-003 case
asserts in both places — do not change.

### 5.6 What stays on the entry page

ENS-GSP-INSTALL-001 FR-008's second leg and FR-009's sync list both
keep naming `README.md` (`OD-GSP-README-001-005`). FR-008 exists so
that an operator who has just merged a goose-config PR reads, where
they are looking, that `sync-goose-config --install` is the next
step; §5.2's sixth section is where that reader now is. FR-009's list
is a statement about which files the install copies, and after the
move the file at that path is the entry page, which is the more
useful of the two to a machine with no repository beside it.

### 5.7 The freshness check

Three properties, over the root `README.md`: the line count is within
§5.2's cap and floor; every word presented as a `gsp` subcommand is
one; every relative link resolves to a file in the tree.

The second property reuses what the repository already has. There is
no existing command-existence check over the README to re-aim —
`tests/run:821-824` greps `bin/gsp`'s own usage text (§2.1) — but
`tests/skill:31-39` already derives the command-name set from
`bin/gsp help`, and `tests/skill`'s drift-guard check 1 already
decides whether a `gsp <word>` is a member. That extraction becomes
one function in `tests/run`, called by both
(`OD-GSP-README-001-006`), so the gate holds one copy of the rule and
not two.

The set is rows of `bin/gsp help`, so `gsp specnew` and `gsp feature`
are not members even though `bin/gsp` dispatches both. The entry page
names neither; a page that needs them is a page that has stopped
being an entry page.

## 6. Alternatives considered

One row per option: the option, why it was rejected, and who rejected
it (ENS-GSP-SPECQ-001's skeleton).

- **Prune and re-order the manual in place, no second file.** The
  owner asked for a short page *and* for today's content kept; one
  file cannot be both, and every pruning call is a judgement no gate
  can check. Rejected by owner (the brief's items 1 and 3).
- **Delete the manual instead of moving it.** Twenty-five assertions
  and nine specifications cite it, so deleting it weakens every one
  of them. Rejected by owner (item 2, "No assertion is weakened or
  dropped").
- **Keep the manual at `README.md` and put the one-pager under
  `docs/`.** The entry page is the file a newcomer opens, and the one
  that greets them is the one at the root. Rejected by owner (item 1).
- **Table the nine amendments here instead of editing nine
  documents.** ENS-GSP-PROSE-001's one-place rule argues for it, but
  `gsp asbuilt` would then report nine documents drifted against a
  path that no longer resolves, on every sweep, for as long as the
  table stood. Rejected by drafter (proposed,
  `OD-GSP-README-001-004`).
- **Relax the two heading guards to a count, or skip them while the
  file is short.** They are the only mechanical defence this
  repository has against a README rewrite nobody asked for, and this
  unit is exactly the rewrite that should have to argue for itself.
  Rejected by drafter (proposed).
- **A second command-existence checker of its own.** One rule with two
  implementations is one rule that can disagree with itself; FR-015
  shares one. Rejected by drafter (proposed; Skeptic ask
  `83cfca31a285` point 1 argued the same, by a different route).
- **Add the reference to `sync-goose-config`'s copied set.** A 131 KB
  manual installed into `~/.config/goose` serves nobody who has the
  repository, and FR-009 makes it a both-directions change. Rejected
  by drafter (proposed, `OD-GSP-README-001-003`).

## 7. Risks and failure modes

One row per risk: what breaks, who notices, and the mitigation or the
decision that accepts it.

- **The entry page states something the tree does not do**, the way
  the manual's own routing and role tables already do (§2). Nobody
  notices until a newcomer follows it and fails. FR-005 and FR-006
  bind the two sections most likely to drift to the tree and to
  `gsp metrics`/`gsp usage`; the rest is prose a reviewer reads.
- **The implementation PR merges before the nine amendments**, so
  nine agreed documents cite a path that is gone. `gsp asbuilt`'s
  next sweep notices. §9's order is normative (FR-016); the sweep is
  the detector if the order is broken anyway.
- **The base-side resolver is written so that both heading guards
  pass vacuously** after the move. Nobody notices — the guards go
  quiet rather than red, which is the failure mode that hides.
  FR-010 requires a fixture pair per guard, proving each still reds
  on a heading removed from the reference.
- **The 150-line cap pushes a needed fact off the page.** The next
  reader who cannot find it notices. Accepted by the owner, whose
  instruction was "short and high-level, not a deep dive"; the
  reference is one link away and FR-008 makes that link mandatory.
- **The page's link to the reference breaks when the owner renames
  it.** FR-014's link check notices, on the next gate run. That check
  is the mitigation, and `OD-GSP-README-001-001` is answered before
  the implementing PR opens.
- **`gsp` prints a drift banner on every machine whose installed
  `~/.config/goose/README.md` is still the manual.** The operator
  notices once, at the next command. Accepted:
  `sync-goose-config --install` is the documented answer, and §5.6
  keeps that sentence on the page.

## 8. Functional requirements

**FR-001.** Today's `README.md` MUST move to the reference path with
`git mv` and no content change in that commit.
*Acceptance:* the move commit's diff for the pair is a pure rename;
`git log --follow` on the new path reaches `README.md`'s first commit.

**FR-002.** The new root `README.md` MUST carry §5.2's seven sections
as `##` headings, in that order, and no eighth.
*Acceptance:* the seven headings are present, in order, and the file
has no other `##` heading.

**FR-003.** The root `README.md` MUST be at most 150 lines and at
least 90, and no line of it may exceed 80 bytes.
*Acceptance:* `wc -l` is in `[90, 150]`; `LC_ALL=C awk 'length > 80'`
prints nothing.

**FR-004.** The workflow section MUST name the steps in §5.2 item 2's
order, each step a surface that exists: the Skeptic ask before any
drafting, the two review loops, the receipt, and the owner's two
merges.
*Acceptance:* every command the section names is a §5.7 set member;
the ask's position and the receipt are the tree's (`bin/gsp:4004`,
`:4892`).

**FR-005.** The providers section MUST state only what the recipes,
`config.yaml` and the two env profiles show, and MUST say that a role
walks its rung ladder and that quota is checked before each rung.
*Acceptance:* every provider, model and role named resolves in
`libexec/models.json`, a recipe pin or an env profile.

**FR-006.** The wins section MUST carry no number that `gsp metrics`
or `gsp usage` cannot reproduce on the owner's machine.
*Acceptance:* the implementing PR body either cites the command and
its output for each number, or states that the section carries none.

**FR-007.** The setup section MUST give a new machine the shortest
working path — prerequisites, clone, install, source an env profile,
`gsp help`, `gsp status`, a first `gsp define @notes.md` — and point
at `INSTALL.md` and `sync-goose-config --install` for the detail.
*Acceptance:* each step is a command or a file that exists; both
pointers are present.

**FR-008.** The last section MUST link the reference, `INSTALL.md`,
`specs/README.md` and `specs/constitution.md`, as relative links.
*Acceptance:* all four links resolve to files in the tree.

**FR-009.** §3's twenty-three content assertions MUST be re-pointed
at the reference by path alone, keeping every pattern, word list and
count.
*Acceptance:* `grep -rn '$repo/README.md' tests/` returns
`tests/install`'s one site (§5.6) and FR-014's new case, and nothing
else; `bash tests/run` exits 0 with no fewer checks than before.

**FR-010.** The two heading guards MUST resolve their base-side blob
by §5.4's rule — the reference path on the base, falling back to
`README.md` — and MUST stay red when a heading is removed from the
reference. `tests/skeptic:4924`'s pathspec MUST name the reference
path in place of `README.md`, so the 80-column check keeps reading
lines added to it after the move.
*Acceptance:* a fixture pair per guard: a pure rename passes, a
rename that drops one heading fails; a line over 80 bytes added to
the reference fails `tests/skeptic`'s check.

**FR-011.** The nine specifications of §5.3 MUST each name the
reference path in place of `README.md`, changing nothing else, and
MUST keep their `README.md:<line>` line numbers.
*Acceptance:* each document's diff is path-only; each bumps its own
`**Version:**` with a `specs/changes/` file (ENS-GSP-CORPUS-001
FR-003).

**FR-012.** ENS-GSP-CORPUS-001 §0.3 and §5, ENS-GSP-FREEZE-001 FR-021
and ENS-GSP-QUOTA-001 §5 MUST each name ENS-GSP-README-001 as the
phase-2 unit their reservation waited for.
*Acceptance:* each of the four clauses cites this id.

**FR-013.** The four operator-skill pointers of §5.5 MUST name the
reference, and the two heading strings `tests/skill`'s FR-003 case
asserts MUST stay word for word.
*Acceptance:* `tests/skill`'s drift guard and FR-003 case both pass
unedited but for the path.

**FR-014.** `tests/run` MUST gain one case asserting FR-002's section
list, FR-003's bounds, that every `gsp <word>` the root `README.md`
names is a §5.7 set member, and that every relative link in it
resolves.
*Acceptance:* each of the four properties fails on its own injected
fault — an eighth section, a 151-line file, `gsp nosuch`, a dead
link.

**FR-015.** The command-name set MUST be built by exactly one
function in `tests/`, defined in `tests/run` and called by both
FR-014's case and `tests/skill`'s §4 block.
*Acceptance:* the `bin/gsp help` extraction appears once under
`tests/`; `tests/skill`'s count and membership checks pass unchanged.

**FR-016.** The implementing PR MUST touch no path under `specs/`
other than `specs/state/**`, and MUST merge after the §9 step 2
specification PR.
*Acceptance:* ENS-GSP-FREEZE-001 Guard 1 passes it; the step 2 PR's
merge commit is an ancestor of the implementing PR's base.

## 9. Delivery and acceptance

Three pull requests, in this order (FR-016):

1. **This specification PR** — the document, its seven records, the
   change file and `specs/state/` regenerated at the new corpus sha.
   One governing document, so `gsp build-pr` can bridge from it.
2. **A specification PR** carrying FR-011 and FR-012: the nine
   path amendments and the four reservation clauses. Text only; no
   implementation follows it.
3. **The implementation PR** — FR-001 to FR-010, FR-013 to FR-015.
   Nothing under `specs/` but `specs/state/**`.

Acceptance of the unit:

1. `ENS-GSP-README-001-ADOPT` is `accepted` before PR 3 opens
   (§0.4, constitution H-05).
2. `OD-GSP-README-001-001` is answered before PR 3 opens; PR 1 and
   PR 2 do not wait on it, because §5.3's amendments name the path
   the record settles.
3. `bash tests/run` exits 0 on each of the three PRs, and its check
   count rises rather than falls.
4. `git log --follow` on the reference reaches `README.md`'s first
   commit (FR-001).
5. The root `README.md` is within FR-003's bounds, and a reader who
   has never seen this repository can follow §5.2's sixth section to
   a working `gsp help` on a new machine.
