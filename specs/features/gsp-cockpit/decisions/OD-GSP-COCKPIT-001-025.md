id: OD-GSP-COCKPIT-001-025
title: How does a spec path resolve to its spec id?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.1, FR-006, FR-058 (new)
supersedes: none
enforced_by: tests/cockpit FR-058
revisit_when: a spec file's own id line changes shape
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found a run named
`specs_features_gsp-cockpit_GSP_COCKPIT_SPECIFICATION.md` sitting next
to the run `ENS-GSP-COCKPIT-001` for the same document, because
`resolve_run()`'s spec branch (`libexec/gsp-cockpit:405-434`) accepts
the path-shaped token (`looks_like_spec_id()`, FR-045) and then slugs
the raw path itself (`slug(word)`, line 434) rather than resolving it
to the id the document declares. Settled: a spec-command's first
non-flag token, once it is confirmed path- or slug-shaped
(FR-045, unchanged), is resolved to a spec id through **the corpus's
own index** — reading the declared id directly out of the checkout at
that path, the same single-line lookup `bin/gsp` already performs at
two call sites, `grep -m1 '^\*\*Specification ID:\*\*' "$f"`
(`bin/gsp:9923`, `:10088`) — when the checkout is readable at that
path; where it is not (the worktree the lane ran in no longer exists,
or the path does not resolve), the run falls back to the file's own
base name, exactly as today, rather than failing closed.

**Why the corpus's own index and not a separate mapping file.** No
`specs/state/*.json` path-to-id index exists in this repository for
the cockpit to read instead (verified: `specs/state/` holds only
`decisions.md`, `queue.md` and `queue.columns`). Every specification
document already declares its own id on one line in the form
`bin/gsp` already parses twice; reusing that exact lookup needs no new
file and cannot drift from the parser `gsp specpr`/`gsp build` already
trust.

**The PR-tie half is unchanged.** §5.1 already ties a spec-linked run
to the PR its own cache or log names once one exists for it; this
record touches only how the spec-only name itself reads before that
point.
