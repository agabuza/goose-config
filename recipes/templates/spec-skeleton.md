    # <Title>

    **Specification ID:** <ID>
    **Status:** <see the rule below - this line is load-bearing>
    **Version:** 1.0.0
    **Date:** <today>
    **Owners:** <who must approve>
    **Governing and related specifications:** ENS-SDS-001, plus what you found

    ## 0. Document control and precedence
    ### 0.1 Normative language     (MUST/SHOULD/MAY, per ENS-SDS-001)
    ### 0.2 Scope of authority     (what this owns; what it leaves to others)
    ### 0.3 Relationship to <the documents it touches>
    ### 0.4 Adoption gate          (named owners + their open decisions)
    ### 0.5 Version history        (a 1.0.0 row)
    ## 1. Executive decision
    ## 2. Problem and evidence
    ## 3. Current implementation assessment
    ## 4. Scope and non-goals
    ## 5. <architecture / model / journey - as the subject demands>
    ## N. Alternatives considered
    ## N. Risks and failure modes
    ## N. Functional requirements  (<ID>-FR-001 onwards)

What the two newest sections carry - what a row holds, not how to lay it
out. The recipe that handed you this file keeps every other judgement.

**Alternatives considered** - one row per option. A row names the option,
why it was rejected, and who rejected it. "Who" is `Rejected by owner`
for a decision the requester stated, which is an accepted record, or
`Rejected by drafter (proposed)` for a delegated call the owner may
reverse (ENS-WORKFLOW-001 FR-020). A rejection is never attributed to a
named person or a maintainer without citing the issue, comment or message
in which they made it. A short document may carry the whole section as
one line, `Alternatives considered: none credible - <why>`.

**Risks and failure modes** - one row per risk. A row names what breaks,
who or what notices it, and either the mitigation or the owner decision
that accepts the risk. "Nobody notices" is a permitted and load-bearing
answer; an empty third column is not.
