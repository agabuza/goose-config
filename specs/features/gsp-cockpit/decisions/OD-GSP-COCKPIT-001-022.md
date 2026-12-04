id: OD-GSP-COCKPIT-001-022
title: When does a recordless stream's inferred cache take a real
  project's repo, and what is a project's identity key?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.1, FR-005, FR-045
supersedes: none
enforced_by: tests/cockpit FR-045
revisit_when: a lane's cache gains a file of its own that records the
  repo it belongs to
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found one repository showing as four projects
(`agabuza_goose-config+gsp-goose-config`, `unknown+gsp-goose-config~1`,
`unknown+gsp-goose-config~2`, `unknown+gsp` beside
`agabuza_ensans-storefront+gsp`) because `project_ids()`
(`libexec/gsp-cockpit:451-474`) keys on `slug(repo or "unknown") +
slug(basename(cache))` and a recordless stream always resolves `repo`
to `None` — so it never collides with, and never merges into, a
project a real launch record already named. Settled: a project's
identity key is the pair (repo, **canonical** cache path — absolute,
`~` expanded), not a repo-or-"unknown" string concatenated with the
cache's basename; and where a stream's own `repo` is unresolved but
its canonicalized inferred cache (§5.1, FR-045) equals the canonicalized
cache of any stream that does carry a launch record, it takes that
record's `GSP_REPO`, graded `inferred` rather than `reported`. The
`~1`/`~2` ordinal (unchanged) now fires only on a genuine collision of
two **different** canonical caches sharing one basename, which §2.8
did not observe but which the owner's own "one project per (repo,
canonical cache)" wording anticipates.

**Why canonical, and why cache rather than basename.** Two spellings
of one path (`~/.cache/gsp` and `/home/<user>/.cache/gsp`) must resolve
to one project, and two distinct caches that happen to share a
basename must not merge into one. Keying on the full canonical path
gets both right at once; keying on the basename alone, as today, gets
neither right when either case occurs.

**What the code was asked to settle, and what it found.** The
amendment's own text left open whether a cache records its own repo in
a file `gsp` already writes. `grep -rn "GSP_REPO" bin/gsp` shows
`GSP_REPO` is read from the environment only (`bin/gsp:10`, the
default) and never written to a file under `$GSP_CACHE`; no
`scripts/launch` exists in this repository to write one either. The
backfill-by-matching-cache rule above is therefore the whole fix for a
recordless stream on an already-attributed cache; no second local
source exists to read instead.
