# Saudi NCA CCC 2-2024 cloud cybersecurity engagement guide

## Source and applicability

> Original operational guidance, not NCA control text, an assessment, a cloud configuration directive, or a compliance claim. Confirm the current edition through the [NCA Cloud Cybersecurity Controls page](https://nca.gov.sa/en/regulatory-documents/controls-list/ccc/).

## Ordered workflow

**Cloud cybersecurity assessment.** Separate cloud provider duties from tenant duties. Match a scoped cloud service to residency and responsibility decisions, provider assurance and tenant-side operating evidence.

### Split the cloud control by provider and tenant

Classify the organization as cloud provider, tenant or both for the specific service. Reconcile applicable ECC requirements with the additional CCC provider and tenant subcontrols. Follow an access, data-location or exit obligation across the contract and actual service configuration. Identify any unassigned customer responsibility. [Source for this decision](https://nca.gov.sa/en/regulatory-documents/controls-list/ccc/)

## Engagement focus

Maintain a service-by-service cloud evidence record: provider or tenant role, legal-entity and service boundary, data locations and flows, shared-responsibility decisions, administrative access, supplier commitments, change evidence, monitoring and incidents, recovery readiness, and remediation. Keep provider and tenant responsibilities distinct and treat localization and regulatory scope questions as accountable human legal decisions.

## Roles

Cloud service owners define the service boundary; security and operations retain technical evidence; data and privacy leaders decide data handling; procurement manages supplier commitments; qualified Saudi counsel determines scope; independent reviewers test traceability. AI may organize approved evidence, compare service versions, find missing ownership, and draft questions, but cannot determine data-localization obligations, configure cloud services, approve access or releases, complete an assessment, submit to NCA, or claim compliance.

## Before starting

Agree the population, review period and custodians for **Cloud service boundary and shared-responsibility package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Cloud service boundary and shared-responsibility package

- **Request and owner:** Obtain approved cloud-service and tenant inventory, legal-entity boundary, provider and deployment model, region/data-location and data-flow context, named service/security/data/procurement owners, and shared-responsibility decisions from cloud, security, privacy, legal, and procurement owners. Establish the service population, account/subscription boundary, and review period before collecting evidence.
- **Validate and limit:** Trace a selected service to its approved boundary, owning entity, provider role, dependency, data-location question, and human-owned responsibility decision. Inspect access-controlled metadata without exporting secrets or customer data. This supports a bounded cloud record; it cannot determine localization duties, legal applicability, cloud-service coverage, or provider compliance.

### Cloud configuration, access, and operational-evidence package

- **Request and owner:** Obtain approved architecture/configuration references, privileged-access and identity-review records, change/release records, logging/monitoring or test references, vulnerability/incident records, backup/recovery evidence, and exception approvals from cloud operations, security, engineering, and service owners. Retain technical outputs in authorized repositories and document their time period and access restrictions.
- **Validate and limit:** For a selected service or material change, inspect the trail from accountable owner and approved design/change through authorized access, time-bounded operating reference, monitoring or test output, exception, and remediation/retest link. Verify integrity and appropriate reviewer access. This supports traceability of the stated process; it cannot prove secure configuration, continuous operation, recovery capability, or CCC conformity.

### Provider assurance, incident, and governance package

- **Request and owner:** Obtain provider agreements and responsibility references, authorized assurance artifacts, supplier issue/escalation records, incident coordination evidence, management review, risk decisions, remediation plans, retest records, and any proposed NCA-facing communication approvals from procurement, cloud security, legal, and accountable leaders.
- **Validate and limit:** Trace a selected provider dependency, incident, or exception to the service boundary, contractual/responsibility source, owner, decision authority, corrective action, and retest or approved closure rationale. Record unresolved provider gaps and communication constraints. This supports accountable supplier governance; it cannot establish provider conformance, timeliness, or authorization for an NCA submission.

## Failure branches and decisions

If the **Cloud configuration, access, and operational-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review on the agreed schedule and before material service, region, data-flow, provider, access, or incident changes.

## Completion and handoff

Return the indexed workpapers for **Cloud service boundary and shared-responsibility package**, **Cloud configuration, access, and operational-evidence package**, **Provider assurance, incident, and governance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
