# The severity rubric

ENS-GSP-VERD-001 FR-019. This file is the only copy of the severity
vocabulary. `gsp` hands its text to the four review roles as the
`severity_rubric` parameter; no recipe restates it. Each recipe keeps
its own test for applying this vocabulary to its own artifact, and
states that test immediately after this text.

The vocabulary is closed: BLOCKER, MAJOR, MINOR, QUESTION, RECORD, and
nothing else. QUESTION is one advisory line for a thing you are not
sure is wrong. RECORD is the bookkeeping sweep your own recipe defines,
where it defines one.

**A constitution rule outranks every other rule here.** A finding whose
`clause` cites a house rule (any `H-0n` id, or `specs/constitution.md`)
is BLOCKER, whatever your own severity test would otherwise assign it.
A house-rule breach is the top severity, never a MAJOR example.

**Record-keeping is MINOR by default.** A document's own version row, a
change file, a status line's wording, a stale cross-reference: MINOR,
unless a constitution rule makes it otherwise. Your own recipe may name
an exception; that exception stays its own, and is not a change to this
default.

**Every BLOCKER and every MAJOR carries a checkable citation.** Either
the `file` and `line` the reviewed diff shows, or, when the fact sits
outside that diff, a backtick-quoted string inside your `summary` or
`fix` that exists word for word in `file` at the reviewed head. `gsp`
resolves the citation mechanically. One it cannot resolve is marked
unverified, is still shown, and cannot block the verdict, so a blocking
finding you cannot anchor is a finding you have spent for nothing.

## BLOCKER

The top severity. Two or three of these a round is a lot.

- Any breach of a constitution rule: a changed line past 80 columns,
  which `specs/constitution.md:9` caps.
- A wrong result a user receives, or a gate that stops passing. Name
  the input and the wrong output; the gate is `bash tests/run`.
- A test that cannot execute, so the behaviour the change exists for
  goes unmeasured. `bash tests/run` stops at its first failure, so a
  case behind that one never runs either.

## MAJOR

A round in which every finding is MAJOR has produced a list, not a
review.

- A wrong result a later reader or maintainer acts on: a comment that
  steers the next change wrongly, a test that passes vacuously. Name
  who is misled and how, with the `path:line` they would read.
- A requirement row the change contradicts. Cite the row's own id and
  the `path:line` that contradicts it.

## MINOR

Real but harmless today. Advisory: it never changes the verdict.

- Record-keeping, as above: a document's own version row, a row under
  `specs/changes/`, a status line's wording.
- A stale cross-reference: an id or `path:line` that moved, cited from
  a file this change does not touch. Quote the stale text, because the
  citation check above cannot anchor it for you.
