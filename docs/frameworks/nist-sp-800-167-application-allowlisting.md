# NIST SP 800-167 application-allowlisting engagement guide

## Source and applicability

> Original operational guidance, not NIST guidance, a software-approval decision, a production-change authorization, or a compliance claim. Confirm current material through [NIST SP 800-167](https://csrc.nist.gov/pubs/sp/800/167/final) and the organization’s approved security, architecture, change, and endpoint-management decisions.

Publisher record checked December 1, 2026. [NIST SP 800-167](https://csrc.nist.gov/pubs/sp/800/167/final), published October 2015.

## Ordered workflow

### Engagement work order

**Allowlisting coverage and exception report.** Compare the approved application list to software actually running on the scoped endpoints. Walk an exception from owner request through validation, expiration and removal.

Reconcile publisher, hash or other rule attributes to the applications and updates they permit. Review how the team tested a policy update, handled exceptions and unwound unintended blocks. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-167.pdf)

## Engagement focus

Operate application allowlisting as a controlled endpoint safeguard that connects authorized software scope, ownership, validation, deployment, exception handling, monitoring, change control, and recovery considerations. Maintain a defensible record of what is authorized and why, while treating actual software approval, emergency changes, and production enforcement as accountable human decisions rather than an automated or AI conclusion.

## Roles

Assign accountable executive, security, endpoint, platform, application, change-management, service-owner, risk, supplier-management, and business-owner roles. Operators maintain endpoint scope, authorized-application records, validation and deployment evidence, exception approvals, monitoring results, change records, support and recovery procedures, supplier evidence, and remediation status.

AI may organize supplied authorization and exception evidence, flag missing ownership or stale reviews, trace approved applications to recorded service scope, and draft workpapers for human review. AI cannot approve software, alter endpoint policies, authorize a production change, accept risk or an exception, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the approved application policy, exception list and endpoint coverage. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Verify the disposition of an expired exception and include devices that were absent from enforcement reports.

## Failure branches and decisions

If the source records disagree with the allowlisting coverage and exception report, retain the conflicting versions. Ask the endpoint security lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review material application scope, exception assumptions, and enforcement coverage under the operating plan; test representative authorization, exception, rollback, and recovery paths on the agreed schedule and after material endpoint, application, supplier, or architecture changes. At the scheduled review, an independent reviewer samples authorization and exception evidence; auditors test the evidence trail without approving software, authorizing production changes, accepting risk, directing enforcement, or attesting for management.

## Completion and handoff

Deliver the allowlisting coverage and exception report to the endpoint security lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
