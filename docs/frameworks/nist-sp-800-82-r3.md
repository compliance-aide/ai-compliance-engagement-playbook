# NIST SP 800-82 Revision 3 — engagement guide

## Source and applicability

> Original operational guidance, not operational-technology safety approval.
> Consult the [NIST OT security publication](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
> with site operations and safety leadership.

Publisher record checked December 1, 2026. [NIST SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final), published September 2023. NIST has posted an initial public draft of Rev. 4. Keep it in the change register separately from the approved Rev. 3 design basis.

## Ordered workflow

### Engagement work order

**OT risk, safety and control assessment.** Map physical process, safety constraints and dependencies to OT zones, responsible operators and approved safeguards. Review evidence of safe maintenance, response and recovery without changing a live process.

Obtain operator approval for assessing a safeguard in a safety-critical process. Use vendor evidence, safe demonstrations or maintenance-window observations and record where evidence does not cover live operation. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf)

## Engagement focus

Start with safety, physical-process, and operating constraints. Maintain an
OT-aware asset and architecture record; prioritize risk by physical consequence;
evaluate safeguards only through safe, authorized methods; review maintenance,
remote support, recovery, and vendor access; and exercise non-disruptive
scenarios.

## Roles

OT engineering, operations, safety, maintenance, and IT own operational truth and may halt work that threatens safe operation. Independent reviewers make unassessed areas explicit. AI may analyze approved records for staleness, prepare interview and tabletop material, and flag missing safety approvals; it cannot control OT, initiate scans, alter configuration, or make a safety determination.

## Before starting

Request the process and safety boundary, network dependencies, operator approvals and exercise records. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Check with operations whether the safeguard or recovery assumption remains valid during degraded or manual operation.

## Failure branches and decisions

If the source records disagree with the OT risk, safety and control assessment, retain the conflicting versions. Ask the operations and safety lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review throughout the year with annual operations-and-safety signoff.

## Completion and handoff

Deliver the OT risk, safety and control assessment to the operations and safety lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
