# GSP Public Repository Hygiene — No Other Repository, No Personal Path

**Specification ID:** ENS-GSP-PUB-001
**Status:** `Proposed` — binds nothing until `ENS-GSP-PUB-001-ADOPT` is
`accepted`. Implementation MUST NOT begin before then. This corpus
carries that gate as a decision record rather than as a register row,
because FR-006 of ENS-GSP-CORPUS-001 leaves its README register-free
(§0.3).
`OD-GSP-PUB-001-001` is `accepted`, being the owner's own instruction
of 2026-12-20. `OD-GSP-PUB-001-008` is `accepted` by merge of this PR
(H-07). `-002` to `-007` are `proposed`: four are the owner's own open
questions, `ENS-GSP-PUB-001-ADOPT` is a fifth, and two are delegated
calls the owner may reverse (§0.4).
**Version:** 1.0.0
**Date:** 2026-12-20
**Owners:** the repository owner — adoption, the five open questions of
§0.4, and the two delegated records; no other approver.
**Map:** The tracked tree names no repository but this one and no
personal path, and a gate check keeps it so — no built-in target in
`bin/gsp` or the recipes, profiles for other repositories outside this
tree, product-specific material out or generic, and one warning for a
target path on a Windows-mounted drive. Read it before adding a
repository name, a checkout path or a default target to any tracked
file.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-04, H-05, H-06,
H-07 and P-01; ENS-GSP-CORPUS-001 (FR-003 the `**History:**` pointer,
FR-006 the register-free README, FR-004 record placement);
ENS-GSP-SKILL-001 (FR-002 the 200-line `SKILL.md` cap, FR-013
`scripts/merge-gate`'s refusal, FR-016 the skill install map, FR-018
the drift surface); ENS-GSP-INSTALL-001 (FR-001 and FR-003 the manifest
install, FR-002 the provenance stamp); ENS-GSP-FREEZE-001 (FR-025 the
captured fixture corpus, and guard 2, which this document's `Status:`
block is written to pass); ENS-GSP-GATES-001 (FR-001 the gate list,
§4.9 and FR-022 to FR-025 the `gate` workflow this check reaches CI
through); ENS-GSP-HYG-001 (the recipe lint and hygiene name lists);
ENS-GSP-PROSE-001 (FR-001 the prose rule, FR-003's word caps);
ENS-GSP-CFREE-001 (open as PR #300; §0.3 states what happens if it
merges first).
**History:** see specs/changes/, newest v1.0.0

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `ENS-GSP-PUB-001-FR-nnn` in §8 and
written there as a bare `FR-nnn`. A sentence in §0 to §7 describes,
motivates or measures; it binds nothing on its own. Where §5 and §8
disagree, §8 governs.

### 0.2 Scope of authority

This document owns:

- what a *denied term* is (§5.1), and the rule that decides whether a
  given string is one;
- that `bin/gsp` and the recipes carry no built-in repository, checkout
  or review path, the one refusal that replaces them, and which arms
  are exempt (§5.2);
- where a profile for a repository other than this one lives, and how
  the operator skill finds it (§5.3);
- which product-specific material leaves the tracked tree and what
  replaces it (§5.4);
- the denied-term check, where its term list lives, and what CI runs of
  it (§5.5);
- the one warning `gsp` emits for a checkout or review directory on a
  Windows-mounted drive (§5.6).

It leaves to others: which gate commands a repository runs
(ENS-GSP-GATES-001 FR-001); what the install manifest maps where
(ENS-GSP-INSTALL-001 FR-001); what a lane's rung ladder is
(ENS-GSP-INDEP-001); and every behaviour of the downstream repository
itself, which H-06 puts out of scope for this corpus entirely.

### 0.3 Relationship to the documents this touches

**ENS-GSP-SKILL-001.** FR-013 requires `scripts/merge-gate` to refuse
the downstream repository *by name*, before any network call. FR-016 of
this document replaces that denylist with an allowlist: the script
gates `agabuza/goose-config` and refuses every other slug, which
refuses the downstream repository exactly as before and names it
nowhere. The policy is unchanged, the mechanism is narrowed, and
`OD-GSP-PUB-001-008` carries the narrowing under H-07.
ENS-GSP-SKILL-001's own FR-013 text is amended by that record and not
re-edited here.

**ENS-GSP-FREEZE-001.** FR-025 requires the fixture corpus to be the
real measured text, including five captured status blocks from the
downstream repository's own corpus. FR-012 of this document keeps the
measurement and removes the attribution: the five blocks stay byte-for-
byte in their captured shape except for denied terms, and the file and
its header stop naming the repository they came from.

**ENS-GSP-CORPUS-001.** FR-006 leaves this corpus's README a document
map with no register, so the `<ID>-ADOPT` gate the house skeleton puts
in a register row is a decision record here instead (FR-004). FR-003
likewise replaces a `## N. Version history` table with one file under
`specs/changes/`, which is why this document has a `**History:**`
pointer and no §0.5.

**ENS-GSP-GATES-001.** §4.9's `gate` workflow invokes `bash tests/run`
directly and FR-024 forbids it any secret. The check of §5.5 therefore
reaches CI by living inside the suite, and no step, permission or
secret is added to the workflow.

**ENS-GSP-CFREE-001** is open as PR #300 and stops tracking
`specs/state/`. If it merges first, this document's implementation
drops the two regenerated state files from its commit and nothing else
changes: no requirement here reads or writes `specs/state/`.

### 0.4 Adoption gate

Six questions are the owner's and are open:

- `ENS-GSP-PUB-001-ADOPT` — adopt this document as drafted?
- `OD-GSP-PUB-001-002` — keep the `ENS-` prefix on every specification
  id, or rename? Recommended: keep.
- `OD-GSP-PUB-001-003` — rewrite git history, or clean the tree only?
  Recommended: tree only.
- `OD-GSP-PUB-001-004` — where the downstream profile lives, and
  whether the installed copy migrates automatically. Recommended:
  `references/local/` beside the installed skill, no automatic
  migration.
- `OD-GSP-PUB-001-005` — close PR #259 in favour of this change?
  Recommended: close.
- The verbatim text of the owner's 2026-12-20 instruction, which
  `OD-GSP-PUB-001-001` carries with the private name elided. Only the
  owner can supply a form of that sentence this tree may hold.

`OD-GSP-PUB-001-001` records what the owner already decided and is
`accepted`. `OD-GSP-PUB-001-008` is `accepted` on merge under H-07.
`OD-GSP-PUB-001-006` and `-007` are delegated calls, `proposed`, and
listed here as the owner's to reverse rather than as open questions.

## 1. Executive decision

`bin/gsp` and the recipes stop carrying a built-in repository, checkout
and review path. A command that needs a target and has none stops with
one message naming `GSP_REPO`, `GSP_MAIN` and `GSP_REVIEWS` and the
profile that sets them; ten arms that need no target are exempt and
named. The profile for any repository other than this one leaves the
tracked tree and lives beside the installed skill, which `--install`
never deletes; the tree keeps this repository's profile and a neutral
template. The product-specific recipe, the product house-rules
parameter, the captured fixture and every evidence comment lose the
name and keep the evidence. A check in `tests/run` fails when the
tracked tree carries a denied term: the terms themselves live in an
untracked local file, and CI runs the half of the check that needs no
list — two neutral patterns for a personal home and a Windows user
path. Separately, `gsp` warns once when the checkout or the review
directory sits on a Windows-mounted drive, which is what PR #259 was
for and is now true for every repository rather than one.

## 2. Problem and evidence

### 2.1 What the public tree names today

Measured on `main` at `3e8c967`, 2026-12-20, with `git grep` over the
tracked tree:

| what | lines | files |
|---|---|---|
| the downstream repository's name, case-insensitive | 134 | 55 |
| the product noun it is named after | 363 | 100 |
| a Windows user directory (`/mnt/<letter>/Users/…`) | 6 | 4 |
| this host's own home directory, literally | 1 | 1 |

Of the 55: 10 recipes, 8 test suites, `bin/gsp`, two `libexec/`
helpers, three files under `skills/`, `docs/REFERENCE.md`, `INSTALL.md`
and 29 documents under `specs/` — the constitution among them, whose
H-06 names the downstream repository in a parenthesis. Of the 363
product-noun lines, 258 are in live specifications, one is in
`specs/changes/`, and 104 are in code, recipes, tests, skills and docs.

### 2.2 The default target is the private repository

`bin/gsp` defaults `GSP_REPO` to the downstream slug, `bin/gsp`
defaults `GSP_MAIN` to a Windows user path inside it, and
`bin/gsp` defaults `GSP_REVIEWS` to a sibling of that path. Nine
recipes repeat the slug as their `repo` parameter's default
(`recipes/impl.yaml:parameters`, `pr-fix.yaml:29`, `pr-review.yaml:131`,
`pr-review-amendment.yaml:25`, `spec-author.yaml:47`,
`spec-draft.yaml:52`, `spec-review.yaml:129`,
`spec-review-amendment.yaml:25`, `spec-write.yaml:38`). A command run
with no profile therefore resolves a target rather than stopping, and
resolves the one target this repository may not name.

The committed profile for that repository is 178 lines under
`skills/gsp-operator/references/`, listed for install at
`install-manifest.txt`; its own file name carries the product noun.
`skills/gsp-operator/SKILL.md` maps the slug to it on line 107 and
names it in the frontmatter the harness reads before anything else.

### 2.3 Product-specific material in a shared tree

`recipes/impl.yaml:parameters` carries that product's whole house-rules list as
a parameter default, naming five of its source paths.
`recipes/spec-write.yaml:instructions` and `recipes/spec-research.yaml:instructions`
restate the same list in prose. `recipes/ui-check-code-aware.yaml` is a
138-line recipe for that product's user interface, titled after it,
with this host's own browser binary on line 41; it is named in
`libexec/gsp-recipe-lint` and three times in `tests/hygiene`.
The captured fixture under `tests/`, whose file name carries the noun
too, holds six documents of the downstream corpus verbatim, captured
2026-11-20 under ENS-GSP-FREEZE-001 FR-025.

Five evidence comments cite that repository's PR numbers as the reason
a rule exists — `libexec/gsp-case:build`, `libexec/gsp-freeze:guard1`,
`bin/gsp:goose_run`, `tests/freeze`, `tests/run` and `tests/run`. The
incident is the load-bearing part; the slug is not.

### 2.4 Nothing stops it coming back

The H-01 gate is `bash tests/run`, and its 80-column and file-mode
rules are asserted per unit, in the suite that owns each unit. No
assertion anywhere reads the tracked tree for a name or a path, so
every one of the lines in §2.1 was added by a green PR. Writing the
terms into a tracked allow-or-deny list would publish exactly the list
the owner wants unpublished.

### 2.5 PR #259 moves the defaults, it does not remove them

PR #259 is open and changes `bin/gsp` and `bin/gsp` to
`$HOME`-relative paths, and the same two lines of the committed
profile. Its evidence is real and is kept here: measured 2026-12-13, a
full test run took 9 s on the Linux filesystem and 111 s on the
Windows-mounted drive on an idle machine, and a 309-file source walk
took 6–11 ms against 1.4–3.3 s. What it does not do is remove the
default: both new values still name the downstream repository, in
`bin/gsp` and in a committed profile, so the public tree still carries
it and a profile-less command still has a target. §5.6 takes the
measurement and makes it a warning for every repository; §5.2 removes
the default the PR relocates.

### 2.6 Decisions recorded here

| id | status | what |
|---|---|---|
| `OD-GSP-PUB-001-001` | accepted | The owner's 2026-12-20 instruction. |
| `OD-GSP-PUB-001-002` | proposed | Keep the `ENS-` prefix. |
| `OD-GSP-PUB-001-003` | proposed | Clean the tree, not the history. |
| `OD-GSP-PUB-001-004` | proposed | Where the downstream profile lives. |
| `OD-GSP-PUB-001-005` | proposed | Close PR #259. |
| `OD-GSP-PUB-001-006` | proposed | What counts as a denied term. |
| `OD-GSP-PUB-001-007` | proposed | Where the term list lives. |
| `OD-GSP-PUB-001-008` | accepted | `merge-gate` allows, not denies. |

## 3. Current implementation assessment

Three seams already exist and this unit uses all three rather than
adding mechanism.

`gate_list_for` (`bin/gsp:gate_list_for`) and `gate_env_mode` (`bin/gsp:gate_env_mode`)
already branch on `agabuza/goose-config` and fall through for anything
else, so this repository is already the named case and the downstream
repository is already only the default arm. `scripts/merge-gate`'s
`gate_for` (`skills/gsp-operator/scripts/merge-gate:gate_for`) has the same
shape and already dies at line 58 for a slug it has no gate for — the
`agabuza/goose-config` allowlist FR-016 needs is the function that is
there, and only the line-41 refusal above it names a repository.

`sync-goose-config --install` is already purely additive over the
manifest: it copies a listed path when it differs, backs up what it
overwrites, and deletes nothing. The one `rm` in the script
(`sync-goose-config`) is in the opposite, installed-to-repo
direction and is confined to `*.yaml` under the repository's own
`recipes/`. A private profile beside the installed skill is therefore
already safe; FR-008 states that as a MUST and tests it, and corrects
the premise that `--install` would delete it.

`libexec/` already holds the Python half of every non-trivial check
(H-02), and `tests/run` already sources twenty-six suites. The check of
§5.5 is one more helper and one more suite, not a new mechanism.

What does not exist: any lazy resolution of `REPO`, `MAIN` or
`REVIEWS`. All three are plain assignments at the top of the file and
`WORKTREES` (`bin/gsp`) is derived from `MAIN` by `dirname` at the
same point, so an empty `MAIN` would silently yield `.` rather than
stop.

## 4. Scope and non-goals

In scope: the tracked tree of `agabuza/goose-config` — `bin/`,
`libexec/`, `recipes/`, `tests/`, `skills/`, `docs/`, `specs/`, the
root files and `.github/`.

Non-goals, each for a stated reason:

- **The downstream repository itself.** H-06.
- **Rewriting merged change records under `specs/changes/` beyond the
  denied terms.** The owner's own exclusion. One line there carries the
  product noun and is in scope as a denied term; nothing else in that
  directory is touched.
- **Git history.** `OD-GSP-PUB-001-003`, recommended tree-only: the
  history is already public, and a rewrite breaks every clone and every
  open PR to buy nothing that is not already copied.
- **Renaming the `ENS-` prefix.** `OD-GSP-PUB-001-002`, recommended
  keep. It is an opaque identifier. What it stands for is written
  nowhere in this tree and this document does not write it either.
- **Opaque specification ids of other corpora.** `ENS-WORKFLOW-001`
  appears on 384 lines, including the constitution's H-05 and H-06, and
  resolves to nothing without a corpus to read it in. It is not a
  denied term (§5.1). The clauses that say *which repository* it lives
  in are.
- **The default gate list.** `GATES_DEFAULT` names a package manager,
  not a repository. FR-003 puts `gates`, `baseline` and `delta` in the
  set that refuses without a target, so no profile-less command reaches
  it; changing the list itself is ENS-GSP-GATES-001's.
- **Secret-backed CI.** §5.5 and §6.

## 5. The clean tree, and the check that keeps it

### 5.1 What a denied term is

A denied term is **an identifier that resolves to a repository other
than `agabuza/goose-config`, or to one person's machine**. Concretely,
four families:

1. a GitHub slug or repository name other than this one's;
2. a product name used as that repository's name, including in prose
   and in a file name;
3. a directory name that exists only inside one person's home or one
   person's Windows user directory;
4. an absolute path naming a user — a POSIX home under `/home/` or
   `/Users/`, or a Windows user directory reached as
   `/mnt/<letter>/Users/<name>/` or `<Letter>:\Users\<name>\`.

A file's own name is tested like its contents, which is why §2.3,
§5.4 and FR-006 name the two files that carry the product noun in their
names by location and role rather than by name.

Three things are explicitly **not** denied terms, because the test is
whether the string resolves to a repository or a machine: an opaque
specification or record id; `$HOME`, `~` and any path written through
them; and a fixture home whose name belongs to no account, which is how
the suite already writes them (`/home/me/`, `/home/x/`, `$D/home/`).

`OD-GSP-PUB-001-006` is this rule. It is the clause that decides the
largest single edit in this unit — the 258 product-noun lines in live
specifications, which family 2 denies and which the alternative
reading, "only the slug is denied", would leave.

### 5.2 No default target

`REPO`, `MAIN`, `REVIEWS` and `WORKTREES` resolve from the environment
or stay empty. Three accessors return the value or stop; every read in
the file goes through one of them, so an arm's need for a target is a
fact about which accessor it calls rather than a list to maintain.

The refusal is one message, printed before any network call, cache
write or worktree creation, and it exits 2:

    gsp: no target. GSP_REPO, GSP_MAIN and GSP_REVIEWS are unset and
         gsp has no built-in default.
         Source a profile:
           source ~/.claude/skills/gsp-operator/references/\
    env-goose-config.md
         or set the three by hand. These arms need no target:
         help, quota, probe, fallbacks, route, usage, cockpit,
         incidents, intake, retro.

Where only some of the three are missing the message names the missing
ones first and still lists all three, because a profile sets all three
and a partially-sourced profile is the failure that is hardest to read
back.

Ten arms are exempt because they reach no repository: the help forms
(no argument, `-h`, `--help`, `help`), `quota`, `probe`, `fallbacks`,
`route`, `usage`, `cockpit`, `incidents`, `intake` and `retro`. Each
reads only `$GSP_CACHE`, `libexec/models.json`, a provider's usage
endpoint or its own argument. `gsp doctor` is the one named exception
in the other direction: it reads the three raw values and reports
`unset`, because a diagnostic that refuses to run when the thing it
diagnoses is missing diagnoses nothing.

The nine recipes lose their `repo` default and the parameter becomes
required. A recipe invoked without it fails at Goose's own parameter
check, which names the parameter, rather than resolving a repository.

### 5.3 Where a profile lives

The tracked skill keeps two profiles: `env-goose-config.md`, this
repository's, and `env-template.md`, a neutral one — every variable
`bin/gsp` reads, each with a comment saying what it selects and a value
that is either empty or a `$HOME`-relative placeholder.

A profile for any other repository lives **outside this repository**,
beside the installed skill:

    ~/.claude/skills/gsp-operator/references/local/env-<name>.md

`$GSP_PROFILE_DIR` overrides the directory. `local/` is not in
`install-manifest.txt`, so `--install` never writes it and never
deletes it, and the drift stamp — which enumerates manifest paths —
never reports it. The skill resolves a profile by search order:
`$GSP_PROFILE_DIR`, then `references/local/`, then `references/`. Its
own text maps `agabuza/goose-config` to its profile and says, for any
other slug, to look in `references/local/` and to start from
`env-template.md` if there is none. `SKILL.md` is 199 lines against
ENS-GSP-SKILL-001 FR-002's 200-line cap, so that text replaces the two
slug-mapping lines rather than joining them.

The migration is one documented step: move the existing committed
profile from the installed `references/` to `references/local/`, which
the operator runs once. It is not automatic — `OD-GSP-PUB-001-004`,
recommended as stated — because an `--install` that moved a file it
does not own would be the first delete in a script whose whole contract
is that it is additive (§3).

### 5.4 Product-specific material

Four kinds, each with its replacement:

**The recipe.** `recipes/ui-check-code-aware.yaml` leaves the tree.
It is a browser check for one product's user interface, `bin/gsp` has
no arm that runs it, and its only in-tree references are the two name
lists in `libexec/gsp-recipe-lint` and `tests/hygiene`. An operator who
wants it keeps it in their own installed recipe directory, which is
where `--install` reads from and which this repository does not track.

**The parameter.** `recipes/impl.yaml`'s house-rules default becomes
empty, with its description saying the caller supplies the target
repository's own rules. The two prose restatements in
`spec-write.yaml` and `spec-research.yaml` become a pointer to the
target repository's own house rules, named by whichever document that
repository keeps them in. The writing recipes' prohibition on touching
source is re-worded from three of one product's directory names to the
property it was always testing: a specification lane writes no source
file of the repository under change.

**The fixture.** The captured fixture of §2.3 is renamed to a neutral
file name and its header stops naming the corpus it was captured
from. The captured text itself stays byte-for-byte except for
denied terms, and the comment that records what was measured says
"captured from a downstream corpus on 2026-11-20" rather than naming
it. Every other fixture that uses the slug as a value — in
`tests/cockpit`, `tests/gates`, `tests/owner`, `tests/skeptic`,
`tests/skill` and `tests/run` — takes a neutral slug of a repository
that does not exist, so the assertion still distinguishes "this
repository" from "some other repository" and names no other repository.

**The evidence comments.** Each keeps its incident and loses the
attribution, in the form the owner gave: "a downstream repository, PR
71". The incident number stays because it is what makes the comment
evidence rather than an assertion; a bare PR number in another
repository's numbering resolves to nothing without that repository.

### 5.5 The check, and what CI can run of it

One helper, `libexec/gsp-hygiene`, reads the tracked tree and reports
one line per match. It has two independent halves.

**The pattern half** is tracked, neutral and runs everywhere. Two
patterns, neither containing a name:

1. a Windows user directory — `/mnt/<letter>/Users/<name>/`,
   `<Letter>:\Users\<name>\`, and the slugified form `gsp` writes into
   cache file names, `-mnt-<letter>-Users-<name>-`. No tracked file has
   a legitimate reason to carry one. Measured today: 6 lines, 4 files.
2. the running user's own home, expanded — the literal value of `$HOME`
   and the login name inside an absolute path. Measured on the owner's
   host today: 1 line, 1 file. On a runner `$HOME` is the runner's own
   and this pattern matches nothing, which is correct: the tree cannot
   leak a home directory that is not on the machine reading it.

**The list half** reads one term per line from an untracked file,
default `${XDG_CONFIG_HOME:-$HOME/.config}/gsp/denied-terms`, override
`$GSP_DENY_FILE`, `#`-comments and blank lines ignored, matched
case-insensitively as a substring. The file is outside every checkout,
so it cannot be committed by accident; a `.gitignore` rule covers the
repository-local name as well, under H-04, for an operator who puts one
there anyway. When the file is absent the half does not run and the
helper says so in one line, on stderr, and exits on the pattern half
alone.

What a match prints is deliberately asymmetric. A pattern match prints
the path, the line number and the pattern's name, which are all
neutral. A list match prints the path, the line number and the term's
**index** in the list — never the term — because the gate's output is
read in a terminal, pasted into a PR body and archived in a CI log, and
a check that publishes the list to prove the list was violated has
defeated itself.

CI therefore runs the pattern half and not the list half, and
`tests/run` says which half ran. This is a real gap and §7 records it:
on a runner, nothing catches a newly added private name. What closes it
is that the gate that governs a merge is the owner's own — H-05 means
every merge is the owner's, `scripts/merge-gate` runs `bash tests/run`
on the owner's host, and that host has the list.
`OD-GSP-PUB-001-007` is this arrangement.

### 5.6 The Windows-drive warning

When `$MAIN` or `$REVIEWS` resolves to a path under `/mnt/<letter>/`,
`gsp` emits one warning per invocation, naming the variable, the path
and §2.5's measurement, and continues. It is a warning and never a
refusal: an operator may have a good reason, and a tool that refused to
run against a drive that works, slowly, would be worse than the
timeouts. `gsp doctor` reports the same condition as a row, so the
operator can ask the question without starting a lane.

Once per invocation, not once per lane and not once per path: a lane
that prints the same sentence at every rung is noise, and two paths on
the same drive are one fact.

### 5.7 Delivery order

One specification PR — this one — and one implementation PR. Inside
the implementation PR the order is forced by the check: the tree is
cleaned first and `libexec/gsp-hygiene` and its suite land last,
because a check added before the cleanup reds its own PR from the first
commit and tells the reviewer nothing. The two steps are separate
commits in one PR, not two PRs, because the owner asked for one pair.

## 6. Alternatives considered

One row per option, laid out as blocks: H-01 bounds every line at 80
columns and a three-column table of reasons cannot hold one.

**Keep the defaults and document them.**
*Rejected by owner (`OD-GSP-PUB-001-001`)* — the tree would still
carry the name and a profile-less command would still target it. Both
are what the instruction names.

**Default to `agabuza/goose-config` instead of to nothing.**
*Rejected by drafter (proposed)* — a wrong default that reads
plausibly is worse than none. A lane that silently targets this
repository fails after a worktree and a model call, and the operator
reads the failure as a bug in the lane.

**Rewrite git history.**
*Rejected by owner (`OD-GSP-PUB-001-003`, recommended)* — destructive,
breaks every clone and every open PR, and buys nothing: the history is
already public and already mirrored by anyone who fetched it.

**Rename the `ENS-` prefix.**
*Rejected by owner (`OD-GSP-PUB-001-002`, recommended)* — it is an
opaque identifier that resolves to nothing. Renaming touches every
document, every record and every test, and a reader learns the same
amount either way.

**Merge PR #259.**
*Rejected by owner (`OD-GSP-PUB-001-005`, recommended)* — it
relocates the defaults and keeps the name, in `bin/gsp` and in a
committed profile. Its measurement is the one thing worth keeping, and
§5.6 keeps it for every repository rather than for one.

**Keep the term list in the tree as salted hashes, so CI can check it.**
*Rejected by drafter (proposed)* — a denied term is a short word of a
known shape, and a hash whose salt is tracked beside it is brute-forced
from a wordlist. The list would be published while appearing not to be,
which is worse than not publishing it at all.

**Keep the list in a repository secret and have CI write it to a file.**
*Rejected by drafter (proposed)* — ENS-GSP-GATES-001 FR-024 forbids
the workflow any secret, and a public repository grants no secret to a
fork's pull-request run. The check would be silently absent in exactly
the case an outside contribution arrives.

**Deny only the slug, not the product noun.**
*Rejected by drafter (`OD-GSP-PUB-001-006`)* — it would leave the 104
lines outside `specs/` that say which product the downstream repository
is, which is the thing the instruction names. It would also halve the
largest edit in this unit, which is why the record exists rather than a
sentence.

**Have `--install` move the profile into `references/local/`.**
*Rejected by drafter (`OD-GSP-PUB-001-004`, recommended)* — it would
be the first delete in a script whose whole contract is that it is
additive (§3), and the step is one `mv` run once.

**Refuse to run against a Windows-mounted drive.**
*Rejected by drafter (proposed)* — it works, slowly, and an operator
may have a reason. A warning carries the measurement; a refusal
carries a guess about their machine.

## 7. Risks and failure modes

One row per risk, as blocks, for the reason §6 gives.

**CI cannot run the list half, so a new private name lands green.**
Noticed by nobody until the owner's own gate run. *Accepted*
(`OD-GSP-PUB-001-007`): every merge is the owner's (H-05) and
`scripts/merge-gate` runs `bash tests/run` on the host that has the
list. The pattern half still runs on the runner.

**An operator sources no profile, every command refuses, and the
session looks broken.** Noticed by the operator immediately.
FR-002's message names the three variables and the profile path in the
first line they read, which is the whole remedy.

**The downstream sessions break because their profile is no longer
installed.** Noticed by the operator at the next lane. FR-009: one
documented `mv`, named in `INSTALL.md`; the profile then works
unchanged from its new path. That is the one manual step the
constraint allows.

**A reviewer reads a de-identified evidence comment and cannot check
the incident.** Noticed by the reviewer on the PR that de-identifies
it. *Accepted*: the PR number stays, and a reader with access to that
repository resolves it. A reader without access could not have
resolved the slug either.

**The 258-line product-noun edit touches documents under active
amendment and conflicts.** Noticed by the fixer on a rebase.
*Accepted as residual*: delivery is one PR pair, and corpus-wide
conflict cost is ENS-GSP-CFREE-001's subject (PR #300), not this
document's.

**`env-template.md` drifts from the variables `bin/gsp` reads.**
Noticed by nobody. *Accepted*: FR-007's acceptance asserts the
template names the three variables the refusal message names, and no
more. A full variable-drift guard is not bought here.

**The pattern half false-positives on a fixture home and reds a green
PR.** Noticed by the author at the gate. §5.1 excludes it by
construction: the pattern is the *running user's* home, and no fixture
uses it.

**A later amendment adds a denied term to this specification itself.**
Noticed by the gate, once the check lands. The check reads `specs/`
like every other tracked path, and this document is written to pass
it — which is why §2 counts and never quotes.

## 8. Functional requirements

| ID | Requirement |
|---|---|
| **FR-001** | `bin/gsp` carries no built-in repository or target path. |
| **FR-002** | One refusal, naming the three variables and the profile route. |
| **FR-003** | Ten arms are exempt; every other refuses or completes. |
| **FR-004** | `gsp doctor` reports `unset` and never refuses. |
| **FR-005** | The nine recipes' `repo` parameter is required, no default. |
| **FR-006** | The tracked skill keeps this profile and a neutral template. |
| **FR-007** | A private profile lives in `references/local/`, found by order. |
| **FR-008** | `--install` writes manifest paths and deletes nothing else. |
| **FR-009** | One documented manual step, in `INSTALL.md`. |
| **FR-010** | The product recipe leaves the tree, with its two name lists. |
| **FR-011** | The product house-rules parameter and its two restatements go. |
| **FR-012** | The captured fixture keeps its text and loses its attribution. |
| **FR-013** | Each evidence comment keeps its incident and loses the name. |
| **FR-014** | No tracked file carries a denied term as §5.1 defines one. |
| **FR-015** | `libexec/gsp-hygiene` carries two neutral patterns, tracked. |
| **FR-016** | `scripts/merge-gate` gates by allowlist, naming no other repo. |
| **FR-017** | The term list is one untracked file; absent, that half stops. |
| **FR-018** | A list match prints an index, never the term it matched. |
| **FR-019** | `tests/run` carries the check and says which half ran. |
| **FR-020** | One warning per invocation for a `/mnt/<letter>/` target path. |
| **FR-021** | `gsp doctor` reports the Windows-drive condition as a row. |
| **FR-022** | The implementation is one PR, cleanup first and the check last. |

**FR-001.** `bin/gsp` MUST NOT assign a default value to `REPO`,
`MAIN`, `REVIEWS` or `WORKTREES`. Each MUST resolve from its `GSP_*`
variable or stay empty, and every read MUST go through an accessor that
returns the value or refuses per FR-002.
*Acceptance:* `grep` finds no `${GSP_REPO:-`, `${GSP_MAIN:-` or
`${GSP_REVIEWS:-` with a value in `bin/gsp`; a test asserts each
accessor returns the environment's value when set.

**FR-002.** A command that needs a target it does not have MUST stop
with one message naming `GSP_REPO`, `GSP_MAIN` and `GSP_REVIEWS`, the
profile path that sets them, and FR-003's exempt arms, and MUST exit 2
before any network call, cache write or worktree creation.
*Acceptance:* with the three unset, `gsp review 1` exits 2, its stderr
names all three variables and the profile path, and no file appears
under `$GSP_CACHE` and no `gh` process runs.

**FR-003.** These ten arms MUST complete with all three variables
unset: the help forms (no argument, `-h`, `--help`, `help`), `quota`,
`probe`, `fallbacks`, `route`, `usage`, `cockpit`, `incidents`,
`intake` and `retro`. Every other arm MUST either complete or refuse
per FR-002, and MUST reach no repository.
*Acceptance:* a test runs every arm `gsp help` lists with the three
unset and a stub `gh` that fails the run if called, and asserts each
either exits 0 or exits 2 with FR-002's message.

**FR-004.** `gsp doctor` MUST read the three values without an
accessor and report each missing one as `unset`, and MUST NOT refuse
for a missing target.
*Acceptance:* with the three unset, `gsp doctor` exits 0 and its report
carries three `unset` rows.

**FR-005.** The nine recipes of §2.2 MUST declare `repo` as
`requirement: required` with no `default:`, and each MUST bump its own
`version:` (H-03).
*Acceptance:* `tests/hygiene` asserts no recipe under `recipes/`
carries a `default:` naming any `owner/name` slug, and that each of the
nine declares `repo` required.

**FR-006.** `skills/gsp-operator/references/` MUST carry exactly two
profiles: this repository's, and `env-template.md`, whose every value
is empty or `$HOME`-relative. The committed downstream profile MUST
leave the tree and `install-manifest.txt`.
*Acceptance:* `tests/skill` asserts the two file names, that the
template names `GSP_REPO`, `GSP_MAIN` and `GSP_REVIEWS` with no value,
and that the manifest has no removed line.

**FR-007.** A profile for a repository other than this one MUST be
resolved from `$GSP_PROFILE_DIR`, then
`<installed skill>/references/local/`, then
`<installed skill>/references/`, and `SKILL.md` MUST state that order
and name no repository but this one. `SKILL.md` MUST stay within
ENS-GSP-SKILL-001 FR-002's 200 lines.
*Acceptance:* `tests/skill` asserts the three-step order in `SKILL.md`,
that no other slug appears in it or its frontmatter, and that it is at
most 200 lines.

**FR-008.** `sync-goose-config --install` MUST write only paths listed
in `install-manifest.txt` and MUST NOT delete or move any other file
under the installed skill. `--check` and the provenance stamp MUST
ignore an unlisted file.
*Acceptance:* `tests/install` creates
`references/local/env-x.md` under a fixture home, runs `--install` and
`--check`, and asserts the file is unchanged, both exit 0, and the
stamp names it nowhere.

**FR-009.** `INSTALL.md` MUST carry the one manual step that moves an
existing installed profile into `references/local/`, as a command the
operator can run, and MUST name no repository but this one.
*Acceptance:* `tests/install` asserts `INSTALL.md` carries
`references/local/` within three lines of a `mv`, and that the
denied-term check passes on it.

**FR-010.** `recipes/ui-check-code-aware.yaml` MUST leave the tree, and
its name MUST leave `libexec/gsp-recipe-lint` and `tests/hygiene`.
*Acceptance:* the file is absent, `gsp` runs no arm naming it, and
`tests/hygiene` passes with its three references removed.

**FR-011.** `recipes/impl.yaml`'s house-rules parameter MUST default to
empty, and `spec-write.yaml` and `spec-research.yaml` MUST replace
their restatement with a pointer to the target repository's own rules.
No writing recipe MUST name a source directory of another repository.
*Acceptance:* `tests/prose` asserts the three recipes carry no product
path, that `impl.yaml`'s default is empty, and that each bumped its
`version:`.

**FR-012.** The captured fixture MUST keep every captured line
byte-for-byte except for denied terms, MUST be renamed to a file name
naming no repository, and its header MUST record what was measured and
when without naming the corpus. ENS-GSP-FREEZE-001 FR-025 is amended to
that wording.
*Acceptance:* `tests/freeze` passes unchanged but for the file name and
the replaced terms, and a diff of the fixture against its pre-change
form shows only denied-term and header lines.

**FR-013.** Each evidence comment of §2.3 MUST keep its incident
reference and MUST NOT name the repository — the form is "a downstream
repository, PR 71" — and MUST stay within ENS-GSP-PROSE-001's
three-line comment limit.
*Acceptance:* a test asserts each of the six lines still carries its
number, names no repository, and is at most three lines.

**FR-014.** No file in the tracked tree MUST carry a denied term as
§5.1 defines one. An opaque specification or record id, `$HOME`, `~`, a
path written through either, and a fixture home naming no account are
not denied terms.
*Acceptance:* `libexec/gsp-hygiene` reports zero matches over the
tracked tree with the owner's own term list present, and the suite
asserts `ENS-WORKFLOW-001`, `$HOME` and `/home/me/` each produce no
match.

**FR-015.** `libexec/gsp-hygiene` MUST carry two patterns and no term:
a Windows user directory in its three written forms, and the running
user's expanded `$HOME` and login name inside an absolute path. Neither
pattern MUST contain a name.
*Acceptance:* a fixture tree with one Windows user path and one
`$HOME`-expanded path yields exactly two matches, naming the pattern
and not the content; the helper's own source matches neither pattern.

**FR-016.** `scripts/merge-gate` MUST refuse every slug but
`agabuza/goose-config`, before any network call, with exit 3, and MUST
name no other repository. The policy of `OD-GSP-SKILL-001-003` is
unchanged; `OD-GSP-PUB-001-008` records the narrowing.
*Acceptance:* `tests/skill` asserts a non-`goose-config` slug exits 3
with no network call, that the message names only the slug it was
given, and that the script's source carries no other slug.

**FR-017.** The term list MUST be one untracked file, default
`${XDG_CONFIG_HOME:-$HOME/.config}/gsp/denied-terms`, overridden by
`$GSP_DENY_FILE`, one term per line, `#`-comments and blanks ignored,
matched case-insensitively as a substring. Absent, the list half MUST
NOT run and the helper MUST say so and exit on the pattern half alone.
*Acceptance:* with the file absent the helper exits 0 on a clean
fixture, prints one line saying the list half did not run, and a
fixture carrying a term from a list it cannot read passes.

**FR-018.** A list-half match MUST print the path, the line number and
the term's index in the list, and MUST NOT print the term, the matched
text or the line.
*Acceptance:* a fixture file carrying the second list term reports its
path, its line and `term 2`, and the output contains neither the term
nor the line's text.

**FR-019.** `tests/run` MUST source a suite that runs
`libexec/gsp-hygiene` over the tracked tree and fails on any match, and
MUST print which halves ran. No step, permission or secret is added to
`.github/workflows/gate.yml`.
*Acceptance:* the suite fails on a fixture carrying a Windows user
path; `git diff` shows no change to the workflow; the gate run's output
names the pattern half as run and the list half as skipped.

**FR-020.** When `$MAIN` or `$REVIEWS` resolves under `/mnt/<letter>/`,
`gsp` MUST emit exactly one warning per invocation, naming the
variable, the path and §2.5's measurement, and MUST NOT change any exit
status.
*Acceptance:* a run with both variables on such a path prints one
warning naming both and exits as it would otherwise; a run with neither
prints none.

**FR-021.** `gsp doctor` MUST report the FR-020 condition as a row for
each of the two paths, with the measurement, and MUST NOT fail for it.
*Acceptance:* `gsp doctor` with a `/mnt/c/` `$GSP_MAIN` exits 0 and its
report carries one row for `$GSP_MAIN` and none for `$GSP_REVIEWS`.

**FR-022.** The implementation MUST be one pull request whose commits
clean the tree before `libexec/gsp-hygiene` and its suite are added,
and whose body names PR #259 and the record that closes it.
*Acceptance:* the PR's first commit adds no check and its last adds the
helper and the suite; `bash tests/run` passes at the last commit and
the denied-term count over the tracked tree is zero.
