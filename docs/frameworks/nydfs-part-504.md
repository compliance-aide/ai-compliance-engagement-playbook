# NYDFS Part 504 — engagement guide

## Source and applicability

> Original operational guidance, not AML/sanctions judgment or certification. Consult the [NYDFS transaction-monitoring resource](https://www.dfs.ny.gov/industry_guidance/transaction_monitoring).

## Ordered workflow

**Transaction-monitoring and filtering program.** Reconcile transaction sources with monitoring and filtering program coverage. Trace a change through validation, exceptions and the evidence used for the annual governing-body or senior-officer decision.

### Close the annual transaction-monitoring and filtering filing

Determine whether the entity is a regulated institution under Part 504. Reconcile source feeds and test coverage for both suspicious-activity monitoring and sanctions filtering. Document known areas needing material improvement, remediation work and decision evidence. The board or senior officer reviews the underlying records and the authorized filer submits the resolution or finding to DFS by April 15 for the preceding calendar year. Submit only the required certification form electronically. Material improvement work under § 504.3(d) must be documented and does not remove the filing duty. Keep supporting schedules, data and remediation records available for examination for five years. Record this receipt separately from the Part 500 filing. [Source for this decision](https://www.dfs.ny.gov/apps_and_licensing/banks_and_trusts/home)

## Engagement focus

Maintain scope, filing ownership, program change, data quality, tuning, governance, testing, alert performance, training, independent testing, remediation, and certification-support evidence.

## Roles

Operators own procedures and alerts; independent reviewers evaluate filing support without operating scenarios. AI triages evidence gaps, but cannot disposition alerts, override judgments, sign/submit certification, or conceal defects.

## Before starting

Agree the population, review period and custodians for **Coverage, governance, and program-design record**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Coverage, governance, and program-design record

- **Request and owner:** Covered-entity determination, accountable senior-management/program roles, approved transaction-monitoring and filtering program documentation, data lineage, and change-governance records from compliance, technology, and risk owners.
- **Validate and limit:** Trace a selected system/data feed or material program change to ownership, approval, validation rationale, and effective date. This supports that a governed program record exists; it cannot judge model adequacy, legal applicability, or regulatory sufficiency.

### Data quality, scenario/filter, and independent-testing record

- **Request and owner:** Data-quality controls and issue logs; approved scenario/filter tuning and change records; validation/testing plans and results; and independent-testing reports and response tracking from technology, compliance, model-risk, and independent-test owners.
- **Validate and limit:** Reconcile a selected data-quality issue or change record to approval, test evidence, defect handling, and closure decision. This can support traceability of declared controls; it cannot validate every alerting outcome, certify model performance, or replace independent testing.

### Alert governance, training, and certification-support record

- **Request and owner:** Procedures, role-based training completion, alert/escalation quality-review evidence, issue/remediation register, and human-prepared certification-support pack from compliance and operations owners.
- **Validate and limit:** Sample a completed, approved alert-quality or training record and trace it to date, responsible role, exception, and corrective action without retaining customer/transaction content. This shows an evidence trail, not correct suspicious-activity decisions or filing readiness.

## Failure branches and decisions

If the **Data quality, scenario/filter, and independent-testing record** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Calendar the April 15 filing for the preceding calendar year. Retain supporting records, including material issues and their remediation, for five years under Part 504.4. [DFS transaction monitoring](https://www.dfs.ny.gov/industry_guidance/transaction_monitoring)

## Completion and handoff

Return the indexed workpapers for **Coverage, governance, and program-design record**, **Data quality, scenario/filter, and independent-testing record**, **Alert governance, training, and certification-support record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
