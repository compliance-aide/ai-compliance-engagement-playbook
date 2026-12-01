# Saudi NCA Cybersecurity Guidelines for Internet of Things engagement guide

## Source and applicability

> Original operational guidance, not NCA guideline text, a product-safety determination, a regulatory interpretation, or a compliance claim. Confirm current material through the [Saudi National Cybersecurity Authority Internet of Things cybersecurity guidelines](https://nca.gov.sa/en/regulatory-documents/guidelines-list/cglot/).

## Ordered workflow

**IoT cybersecurity assessment.** Identify the IoT deployment, device owner, connected platform and lifecycle support. Trace onboarding, updates and retirement for one real device model against approved operational records.

### Separate a recommended IoT practice from a binding control

Record whether the published guideline was adopted by the organization, required by a contract or supplemented by a mandatory NCA instrument. Select an actual device model and check ownership across procurement, commissioning, secure maintenance and retirement. Trace an unsupported device to an owned decision on replacement or continued use. [Source for this decision](https://cdn.nca.gov.sa/api/files/public/upload/207a41a9-febf-45ea-9517-5519e863028a_CGIoT-.pdf#page=8)

## Engagement focus

Maintain an IoT cybersecurity engagement record that connects device and service inventory, intended operating context, accountable product and service owners, supplier and software dependencies, authorized evidence, security events, remediation, and independently reviewable assurance. Keep safety, product design, and regulatory decisions with accountable human owners rather than converting collected evidence into an automated approval.

## Roles

Executive, product, engineering, security, privacy, safety, and legal authorities retain accountable decisions; device, platform, and supplier owners preserve evidence; independent reviewers test traceability and readiness. AI may organize authorized records, identify stale evidence, surface dependency changes, and draft review questions, but cannot make product-safety or regulatory determinations, approve a product release or supplier, accept risk, alter production services, issue an assessment, or claim compliance.

## Before starting

Agree the population, review period and custodians for **Device, service, and operating-context package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Device, service, and operating-context package

- **Request and owner:** Obtain the approved device, gateway, platform, and connected-service inventory; intended operating context; accountable product, service, safety, security, and privacy owners; supported lifecycle state; connectivity model; and open applicability questions from product, engineering, security, safety, legal, and service owners. Define the product/service population, deployment boundary, and evidence period.
- **Validate and limit:** Trace a selected device/service family to an approved owner, version/lifecycle record, connectivity and service dependency, intended environment, and any authorized scope decision. Use sanitized metadata where device identifiers or diagrams are restricted. This supports an accountable engagement boundary; it cannot establish product safety, regulatory scope, or full inventory coverage.

### Software, update, and operational-security package

- **Request and owner:** Obtain approved architecture and software-component references, release/change approvals, update and vulnerability-handling records, identity/access references, monitoring or event records, test summaries, and approved exceptions from engineering, product security, platform operations, and service owners. Preserve technical outputs under approved access controls.
- **Validate and limit:** For a selected release, component, or event, inspect the trail from accountable approval through version/change evidence, time-bounded operational or test reference, exception or issue record, and corrective-action link. This supports traceability of the claimed process; it cannot prove secure design, vulnerability absence, safe operation, or guideline conformance.

### Supplier, incident, and lifecycle-assurance package

- **Request and owner:** Obtain supplier/component responsibility records, support and end-of-life plans, incident/escalation references, risk and exception approvals, independent-review observations, remediation/retest evidence, and management-review records from procurement, engineering, product security, operations, and leadership.
- **Validate and limit:** Trace a selected supplier dependency, lifecycle event, or material finding to its product boundary, accountable owner, approved decision, support or incident reference, corrective action, and retest or documented closure rationale. This supports reviewable lifecycle governance; it cannot establish supplier performance, risk acceptance, regulatory compliance, or authorization for external communication.

## Failure branches and decisions

If the **Software, update, and operational-security package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review on the agreed schedule and before material device, software, data, connectivity, supplier, safety, incident, or regulatory changes.

## Completion and handoff

Return the indexed workpapers for **Device, service, and operating-context package**, **Software, update, and operational-security package**, **Supplier, incident, and lifecycle-assurance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
