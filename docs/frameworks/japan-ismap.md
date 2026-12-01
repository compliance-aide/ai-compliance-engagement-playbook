# Japan ISMAP cloud-service readiness — engagement guide

## Source and applicability

> Original operational guidance, not Japanese Government content or a registration decision. Confirm current rules and service-list status through the [official ISMAP portal](https://www.ismap.go.jp/csm?id=kb_article_view&sysparm_article=KB0010005).

## Ordered workflow

**Cloud listing and procurement.** Check the exact registered service, boundaries and current listing against the service being bought. Reconcile provider audit coverage with the agency’s own configuration and acceptance tasks.

### Select ISMAP or ISMAP-LIU for the procurement

Identify the actual work, information and risk classification. For low-risk SaaS, test LIU eligibility and the listed scope against the intended processing. Otherwise use the applicable ISMAP route. Verify the service, registration period, registered provider and unresolved conditions before the purchasing agency relies on the listing. [Source for this decision](https://www.ismap.go.jp/csm/sys_attachment.do?sys_id=a10ab9a99375c610a734bb497bba1053#page=6)

## Engagement focus

Maintain cloud-service scope, service architecture, security evidence, assessment and assurance records, change history, customer and government-facing claims, exceptions, remediation, and registration-application approvals.

## Roles

Accountable cloud, security, legal, and authorized submission owners make readiness and registration decisions; independent assessors conclude separately. AI organizes approved evidence and flags gaps, but cannot assess, register a service, or make claims.

## Before starting

Agree the population, review period and custodians for **Cloud-service scope, architecture, and responsibility package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Cloud-service scope, architecture, and responsibility package

- **Request and owner:** Cloud, product, security, privacy, and service owners provide service/version and tenant scope, architecture/data-flow records, shared-responsibility model, asset and dependency inventory, geographic/service-provider context, accountable roles, and material-change history.
- **Validate and limit:** Trace a selected customer-facing service component to its version, architecture record, owner, dependency, and stated responsibility. This supports a factual readiness packet; it cannot determine ISMAP scope, control applicability, or registration eligibility.

### Security operation, assurance, and change-evidence package

- **Request and owner:** Security, engineering, and operations owners provide approved policy/control references, access and monitoring operations, secure-development/change records, vulnerability and incident evidence, test/assurance outputs, remediation, and retest records.
- **Validate and limit:** Trace a selected change, finding, or incident from source evidence through accountable review, remediation, retest, and closure. This supports operational traceability; it cannot validate all controls, substitute for an assessor, or authorize production changes.

### Submission, supplier, and claim-governance package

- **Request and owner:** Legal, procurement, cloud, security, assurance, and authorized-submission owners provide supplier assurance/change records, exceptions, management decisions, claim review, source-change watch, and approved submission authority records.
- **Validate and limit:** Trace a selected supplier change, exception, or readiness claim to facts, human authority, expiry, review, and corrective action. This supports accountable governance; it cannot submit an application, select an assessor, or state registration.

## Failure branches and decisions

If the **Security operation, assurance, and change-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Track releases as they occur and reassess scope when the approved product or service changes.

## Completion and handoff

Return the indexed workpapers for **Cloud-service scope, architecture, and responsibility package**, **Security operation, assurance, and change-evidence package**, **Submission, supplier, and claim-governance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
