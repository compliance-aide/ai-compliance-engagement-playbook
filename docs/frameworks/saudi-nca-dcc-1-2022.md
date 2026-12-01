# Saudi NCA Data Cybersecurity Controls DCC-1:2022 engagement guide

## Source and applicability

> Original operational guidance, not NCA control text, a regulatory interpretation, an assessment result, or a compliance claim. Confirm current materials through the [Saudi National Cybersecurity Authority Data Cybersecurity Controls publication](https://nca.gov.sa/en/regulatory-documents/controls-list/dcc/).

## Ordered workflow

**Data cybersecurity assessment.** Follow classified information through creation, transfer, storage, archival and disposal. Verify that the safeguards and deletion evidence match the specific classification and custodian.

### Test the review cycle for the information class

Classify a dataset and document the DCC controls and review frequency that follow from that classification. Trace copies at creation, sharing, backup and deletion, including third parties. Compare the required checks with executed reviews and retain both missing locations and unresolved classification decisions. [Source for this decision](https://cdn.nca.gov.sa/api/public/cms/files/b4295258-70a4-4317-a176-70044e04a1f3_DCC_Implementation-Guideline_en.pdf#page=7)

## Engagement focus

Maintain a data-lifecycle cybersecurity engagement record that connects data categories and accountable owners, system and supplier dependencies, authorized handling decisions, operating evidence, security events, corrective work, and independently reviewable assurance. Maintain a clear boundary between evidence coordination and accountable decisions about data handling, regulatory applicability, risk, or system operation.

## Roles

Executive, data, cybersecurity, privacy, and legal authorities retain accountable decisions; platform and supplier owners preserve operating evidence; independent reviewers test traceability and assurance readiness. AI may organize authorized records, identify incomplete evidence, prepare review questions, and draft non-authoritative workpapers, but cannot determine scope or applicability, decide legal obligations, accept risk, approve suppliers, alter production systems, issue an assessment, or claim compliance.

## Before starting

Agree the population, review period and custodians for **Data boundary, ownership, and handling-decision package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Data boundary, ownership, and handling-decision package

- **Request and owner:** Obtain approved data-category and system/service inventory, data-owner roster, processing/storage and transfer context, legal-entity/service boundary, retention or handling decisions, supplier dependencies, and counsel-led applicability questions from data, privacy, security, legal, platform, and service owners. Define the data and system population, period, and exclusions before evidence review.
- **Validate and limit:** Trace a selected data category or service to its accountable owner, boundary, relevant system/dependency record, authorized handling decision or open question, and review date. Use summaries where content or personal data cannot be viewed. This supports scope provenance; it cannot classify data, decide legal obligations, establish full population coverage, or authorize processing.

### Data-platform access, change, and event-evidence package

- **Request and owner:** Obtain access-approval/review records, platform configuration and change references, data-protection operation or test references, monitoring/event and incident records, exception approvals, and remediation links from platform engineering, security operations, data owners, and service owners. Keep sensitive outputs in their authorized repositories.
- **Validate and limit:** For a selected data service, access event, or material change, inspect the evidence chain from accountable approval through time-bounded record, relevant operational/test reference, exception or incident handling, and remediation/retest link. Check source integrity and reviewer authorization. This supports traceability of stated practice; it cannot prove protection effectiveness, absence of exposure, or DCC conformance.

### Supplier assurance, exception, and accountable-remediation package

- **Request and owner:** Obtain supplier responsibility and assurance references, risk/exception decisions, independent-review observations, corrective-action plans, retest records, management-review minutes, and any proposed external communication approvals from procurement, data, security, legal, and accountable leaders.
- **Validate and limit:** Trace a selected supplier dependency, exception, or finding to the data/service boundary, owner, approved decision, evidence reference, corrective action, and retest or documented closure basis. Preserve unresolved legal and supplier constraints. This supports accountable remediation governance; it cannot accept risk, determine supplier compliance, or authorize a regulatory statement.

## Failure branches and decisions

If the **Data-platform access, change, and event-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review on the agreed schedule and before a material data, system, supplier, incident, regulatory, or service change.

## Completion and handoff

Return the indexed workpapers for **Data boundary, ownership, and handling-decision package**, **Data-platform access, change, and event-evidence package**, **Supplier assurance, exception, and accountable-remediation package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
