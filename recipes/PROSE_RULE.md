# The prose rule

ENS-GSP-PROSE-001 FR-001. This file is the only copy. `gsp` hands its
text to every writing role as the `prose_rule` parameter (FR-002); no
recipe restates it.

- **Each fact once.** A count, a list, a label or a number lives in one
  place and is referenced from everywhere else. Two copies disagree,
  and the round that finds them disagreeing is a round spent on your
  own text instead of on the work.
- **No history of the text.** Write what is true now. What a previous
  version said, which round changed it, and who asked belongs in the
  change file and the record, not in the document, the comment or the
  PR body.
- **No restating a rule for every PR.** A rule stated once governs
  every PR that follows it. Do not append the case that prompted it,
  and do not add a paragraph explaining that three earlier PRs got it
  wrong.
- **A comment runs to at most three lines and cites one FR id.** The
  id is where the reasoning already lives. A comment longer than the
  function it sits over is a second specification nobody maintains.

Worked example — the whole comment over a twelve-line function:

    # FR-022: one call site for all seven arms, after the READY ack. A
    # run that produced no record leaves nothing to resolve, so the
    # stop fires too. A refusal does not clear the ack (§5.9).
