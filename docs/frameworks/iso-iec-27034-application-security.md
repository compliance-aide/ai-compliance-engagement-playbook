# ISO/IEC 27034 application security — engagement guide

## Source and applicability

> Original operational guidance, not ISO content or a software assurance claim. Check the [ISO series record](https://www.iso.org/standard/44378.html); do not place ISO text in AI prompts.

**Edition check, December 1, 2026.** [ISO/IEC 27034-1:2011](https://www.iso.org/standard/44378.html) was published 2011-11-21. Include [ISO/IEC 27034-1:2011/Cor 1:2014](https://www.iso.org/standard/64014.html) when confirming the edition with the adopting authority. Publication metadata from [ISO Open Data](https://www.iso.org/open-data.html#iso_deliverables_metadata), [ODC-By 1.0](https://opendatacommons.org/licenses/by/1-0/). Use an authorized copy for criteria.

## Ordered workflow

### Field guide for the engagement

**Prepare.** Define the application, release boundaries, organizational security practices, product owner and assurance evidence needed before deployment.

**Verify and hand off.** Follow a representative release through requirements, security review, verification and approval. Tie a failed verification to a corrective change and dated retest.

## Engagement focus

Maintain application portfolio, security context, lifecycle evidence, requirements decisions, supplier dependencies, engineering tests, release approvals, vulnerability handling, and exception records.

## Roles

Product, engineering, and security owners approve application decisions; independent reviewers sample delivery evidence. AI links work items, changes, tests, and releases, but cannot approve a release or make assurance claims.

## Before starting

**Check the scope of the work.** Identify whether each application was developed internally, bought or outsourced. For an externally built application, allocate development evidence to the supplier and verify the organization’s own acceptance, release and operating responsibilities. [ISO published scope](https://www.iso.org/standard/44378.html)

Request the application requirements, security controls, build and release evidence. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Verify that test records apply to the build actually released and record accepted deviations.

## Failure branches and decisions

If the source records disagree with the release control and verification workpaper, retain the conflicting versions. Ask the application release owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review each material release and schedule follow-up against the application risk. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the release control and verification workpaper to the application release owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
