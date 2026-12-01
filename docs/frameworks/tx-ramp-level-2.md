# TX-RAMP Level 2 engagement guide

## Source and applicability

> Original operational guidance, not Texas DIR criteria, a certification claim, or an authorization decision. Confirm current scope and tier requirements through [TX-RAMP eligibility and requirements](https://dir.texas.gov/information-security/texas-risk-and-authorization-management-program-tx-ramp/tx-ramp-eligibility).

DIR describes Level 2 for confidential agency data determined to be a moderate or high impact resource. Full and provisional statuses have different terms. Record the agency decision and the exact service listing, effective date, conditions and expiry. [Texas DIR FAQs](https://dir.texas.gov/information-security/texas-risk-and-authorization-management-program-tx-ramp/tx-ramp-frequently)

## Ordered workflow

**Texas public-sector cloud procurement.** Record the agency’s decision on confidential and moderate/high-impact data. Compare the exact cloud service and evidence package with the required Level 2 scope and the active DIR listing.

### Test the Level 2 procurement decision

For a moderate- or high-impact service, compare the agency classification and actual dependencies with the certified offering. Verify DIR’s approval of the Acknowledgment and Inventory and Level 2 questionnaires or its recognized equivalent. Record an outstanding provisional or transition condition against the agency’s contract date. After award, assign monitoring, material change and recertification work to the CSP and retain the agency’s review of the listed service. [Source for this decision](https://dir.texas.gov/sites/default/files/2026-02/TX-RAMP%20Program%20Manual%204.0.pdf)

For direct Level 2 certification, retain the CSP’s quarterly SPECTRIM vulnerability report, the agency’s risk-based review and any extra contract conditions. For equivalent acceptance through FedRAMP or GovRAMP, §17.1 relieves the CSP of sending continuous-monitoring artifacts to TX-RAMP. Verify continued eligibility against the matching offering and track any agency contractual reporting. Retain change-request and DIR decision records when an external status changes. [DIR Manual 4.0, §§9, 17.1–17.2](https://dir.texas.gov/sites/default/files/2026-02/TX-RAMP%20Program%20Manual%204.0.pdf)

## Engagement focus

Maintain a cloud-service engagement record for the approved tier: agency and provider boundaries, data and system context, evidence custodians, assessment artifacts, material changes, supplier dependencies, monitoring, conditions, and remediation.

## Roles

Agency and provider owners decide scope and risk matters; service teams retain evidence; independent reviewers test the evidence trail; Texas DIR controls certification outcomes. AI organizes approved records, tracks changes and open actions, and drafts review questions, but cannot determine tier, assess conformance, or submit certification materials.

## Before starting

Agree the population, review period and custodians for **Authorized cloud-service scope package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Authorized cloud-service scope package

- **Request and owner:** Agency sponsor, provider product/security/privacy owners, and system custodians supply the approved service description, environments and integrations, data/sensitivity categorization references, authorization boundary, agency-provider responsibility matrix, inventory links, and supplier/subprocessor map.
- **Validate and limit:** Trace a selected service path from agency use case to component/environment, data boundary, accountable owner, and responsibility allocation. This supports a coherent evidence population; it cannot establish eligibility, authorization scope, or tier.

### Sustained security-operation package

- **Request and owner:** Security operations, engineering, HR, service delivery, and supplier owners provide approved operating procedures, asset/access/change records, monitoring and incident records, vulnerability/remediation evidence, secure-development/release artifacts, training/role records, and approved exceptions covering the selected period.
- **Validate and limit:** Trace selected evidence items from population and timestamp through owner, review, approved outcome, and any corrective action. This establishes documentary traceability, not the design or effectiveness of safeguards, assessment sufficiency, or certification status.

### Assessment and continuous-monitoring package

- **Request and owner:** Agency liaison, provider leadership, records, legal, and security owners provide approved assessment-planning records, evidence index, change log, monitoring/review cadence, finding and condition register, response owners, retention decisions, and submission authority evidence.
- **Validate and limit:** Trace a selected change, finding, or monitoring action to its source record, owner, escalation/approval, corrective action, and closure or re-review. This supports readiness and continuity; it cannot make an assessment finding, close a DIR condition, or submit materials.

## Failure branches and decisions

If the **Sustained security-operation package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review continuously, reevaluate after material changes, and retain human approval for official communications. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Return the indexed workpapers for **Authorized cloud-service scope package**, **Sustained security-operation package**, **Assessment and continuous-monitoring package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
