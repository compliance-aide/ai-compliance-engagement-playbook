# NIST SP 800-34 Revision 1 — contingency-planning engagement guide

## Source and applicability

> Original operational guidance, not an operational-recovery declaration. See [NIST SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final).

Publisher record checked December 1, 2026. [NIST SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final), published May 2010 (Updated 11/11/2010).

## Ordered workflow

### Engagement work order

**Contingency plan and recovery validation.** Use the business impact analysis to establish priorities and recovery dependencies. Observe a scoped recovery test against RTO/RPO, and verify that the plan reflects the observed bottleneck.

## Engagement focus

Maintain system/service inventory, impact, dependency, recovery objectives, backups, alternate procedures, restoration, exception, and test evidence.

## Roles

Humans authorize recovery; independent reviewers sample immutable test lineage. AI correlates inventory and artifacts, but cannot declare recoverability or perform production recovery.

## Before starting

Request the impact analysis, recovery objectives, plan and exercise logs. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Compare the actual restoration sequence with the documented dependencies and agreed time and data-loss objectives.

## Failure branches and decisions

If the source records disagree with the contingency plan and recovery validation, retain the conflicting versions. Ask the incident response and recovery lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review quarterly and annually. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the contingency plan and recovery validation to the incident response and recovery lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
