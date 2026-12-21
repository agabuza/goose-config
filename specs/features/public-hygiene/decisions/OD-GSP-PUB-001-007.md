id: OD-GSP-PUB-001-007
title: Where does the denied-term list live, and what can CI check?
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §5.5, FR-015, FR-017, FR-018, FR-019
supersedes: none
enforced_by: ENS-GSP-PUB-001 FR-017 and FR-019
revisit_when: a private name lands green on a runner
---
**Accepted: the term list lives outside the tree; CI runs the pattern
half only.** On 2026-12-20 the owner was told, before merging, that
merging PR #302 accepts the recommended default of each open
question, and merged it; logged on the owner's behalf and confirmed by
the owner's merge of this PR, which the owner may still withhold. No
default changes.

**The call taken.** The terms live in one untracked file outside every
checkout —
`${XDG_CONFIG_HOME:-$HOME/.config}/gsp/denied-terms`, overridden by
`$GSP_DENY_FILE`. The tracked half of the check is two patterns that
contain no name: a Windows user directory in its three written forms,
and the running user's own expanded `$HOME` and login name inside an
absolute path. CI runs the pattern half and not the list half, and the
suite says which halves ran.

**Why outside the tree and not gitignored inside it.** A gitignored
file is one `git add -f`, one `--no-verify` and one editor plugin away
from being committed. A path outside every checkout cannot be
committed at all. FR-017 adds the `.gitignore` rule as well, under
H-04, for an operator who drops a copy in anyway.

**Why a list match prints an index and not the term.** The gate's
output is read in a terminal, pasted into PR bodies and archived in CI
logs. A check that published the list in order to prove the list was
violated would have defeated itself on its first failure. The pattern
half may print its pattern's name, because the pattern carries no name.

**What this honestly does not cover.** On a runner, nothing catches a
newly added private name: `$HOME` there is the runner's own, so that
pattern matches nothing, and the list is absent. The gap is real and
§7 records it rather than hiding it. What closes it is that H-05 makes
every merge the owner's, and `scripts/merge-gate` runs `bash tests/run`
on the owner's host, which has the list.

**Why not a secret, and why not a hash.** ENS-GSP-GATES-001 FR-024
forbids the workflow any secret, and a public repository grants no
secret to a fork's pull-request run. A salted hash list with the salt
tracked beside it is brute-forced from a wordlist, so it would publish
the list while appearing not to. Both are in §6.
