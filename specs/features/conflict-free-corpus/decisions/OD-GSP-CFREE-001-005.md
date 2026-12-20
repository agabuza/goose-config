id: OD-GSP-CFREE-001-005
title: What form is a code anchor, and may a line number ever bind?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §5.4, FR-011 to FR-014
supersedes: none
enforced_by: ENS-GSP-CFREE-001 FR-012, FR-013
revisit_when: a citation has no anchor and no file-level form fits
---
**The question.** The brief fixed the shape - "a function or section
name (`bin/gsp:run_gates`), not a line number" - and asked two things
to be decided: the exact form, and "who may still use a line number, if
anyone".

**The form.** `` `<path>:<anchor>` ``, resolved by what the file is:
a shell function definition, a Python `def` or `class`, a top-level
YAML key, or a Markdown heading slug written `#<slug>`. Indented
definitions resolve too: `bin/gsp` carries 15 nested functions and the
`libexec/` helpers nest `def` inside `class`. Where no anchor encloses
the subject the citation is the bare path, `` `libexec/gsp-freeze` ``.

**Why resolvable-and-unique rather than resolvable.** An ambiguous
anchor fails the check like an unresolved one (FR-012). A citation that
could mean either of two definitions is not a citation.

**Who may still write a line number: nobody, in a sentence that
binds.** Two places keep them, both mechanically identifiable so the
check needs no judgement:

- a file under `specs/changes/`, which is frozen history and is never
  re-read as a claim about the current tree;
- inside a fenced code block that reproduces a command's output, where
  the number is part of the output. §2.5's own evidence block is
  written that way.

**What the measurement says about feasibility.** Of 67 function names
cited by name across the corpus, 58 resolve in `bin/gsp` or `libexec/`
and 64 resolve once `tests/`, `sync-goose-config` and nested
definitions are included - so an anchor exists for nearly every
citation a line number stands in for today. The four that do not
(`gsp`, `ok`, `success`, `tier`) are prose, not citations.
