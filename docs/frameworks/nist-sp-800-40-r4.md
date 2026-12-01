# NIST SP 800-40 Revision 4 — patch-management engagement guide

## Source and applicability

> Original operational guidance, not NIST content or an approval to deploy. Confirm status at the [NIST publication record](https://csrc.nist.gov/pubs/sp/800/40/r4/final).

Publisher record checked December 1, 2026. [NIST SP 800-40 Rev. 4](https://csrc.nist.gov/pubs/sp/800/40/r4/final), published April 2022.

## Ordered workflow

### Engagement work order

**Patch coverage and exception ledger.** Reconcile software inventory, update applicability, business maintenance windows and actual installation verification. Treat excluded, unavailable and failed assets as separate work items.

Differentiate routine patching, emergency patching and nonpatchable assets. Confirm deployment on the intended version and population and record compensating measures and expiry for devices that remain exposed. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r4.pdf)

## Engagement focus

Maintain technology inventory, update sources, prioritization criteria, test evidence, deployment approvals, exceptions, rollout status, verification records, recovery plans, and risk decisions.

## Roles

System owners approve change windows and exceptions; independent reviewers sample the evidence chain. AI correlates inventory, advisories, tickets, and results, but cannot deploy changes or waive risk.

## Before starting

Request the asset inventory, patch deployment, exception and verification records. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile an installation report with observed versions and identify nonreporting assets separately.

## Failure branches and decisions

If the source records disagree with the patch coverage and exception ledger, retain the conflicting versions. Ask the endpoint security lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Track continuously, test and review under the patch management plan.

## Completion and handoff

Deliver the patch coverage and exception ledger to the endpoint security lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
