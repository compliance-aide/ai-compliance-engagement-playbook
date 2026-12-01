# ISO/IEC 27033 network security — engagement guide

## Source and applicability

> Original operational guidance, not ISO content or a network-security design approval. Check the [ISO/IEC 27033-1 record](https://www.iso.org/standard/63461.html); do not place ISO text in AI prompts.

**Edition check, December 1, 2026.** [ISO/IEC 27033-1:2015](https://www.iso.org/standard/63461.html) was published 2015-08-10. Publication metadata from [ISO Open Data](https://www.iso.org/open-data.html#iso_deliverables_metadata), [ODC-By 1.0](https://opendatacommons.org/licenses/by/1-0/). Use an authorized copy for criteria.

## Ordered workflow

### Field guide for the engagement

**Prepare.** Select the relevant parts of the network-security series and document trust boundaries, traffic flows, remote access and network ownership.

**Verify and hand off.** Trace an authorized flow through design approval, configuration evidence and read-only monitoring. An unaccounted-for route returns to the network owner for correction and retest.

## Engagement focus

Maintain architecture scope, network assets and flows, design decisions, segmentation evidence, gateway and remote-access records, monitoring, changes, exceptions, supplier dependencies, and test results.

## Roles

Network and security owners approve architecture and changes; independent reviewers test representative paths. AI builds evidence maps and finds drift, but cannot configure networks or approve designs.

## Before starting

**Check the scope of the work.** The referenced Part 1 provides an overview. Select the applicable design or technology part for the actual network and record that version. Evidence from one flow can support that flow’s design or operation, within the test’s limits. [ISO published scope](https://www.iso.org/standard/63461.html)

Request the approved network flow, zone rule, change approval and observed enforcement. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Trace both ends of a permitted connection and account for intermediate or provider-managed enforcement.

## Failure branches and decisions

If the source records disagree with the approved flow and observed enforcement matrix, retain the conflicting versions. Ask the network architect to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review material changes and set sampling and reassessment dates based on the network scope and risks. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the approved flow and observed enforcement matrix to the network architect with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
