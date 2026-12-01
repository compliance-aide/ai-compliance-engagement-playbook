# UK NCSC Active Cyber Defence engagement guide

## Source and applicability

> Original operational guidance, not NCSC service instructions, an eligibility decision, a command to alter a protective service, a certification, or a compliance claim. Confirm current availability, eligibility, and service guidance through [NCSC Active Cyber Defence](https://www.ncsc.gov.uk/section/active-cyber-defence/introduction) and the organization’s approved security, legal, privacy, procurement, and operational decisions.

## Ordered workflow

**Service selection and enrollment.** Determine eligibility and the asset owner for each selected ACD service. Reconcile enrollment and coverage with actual receipt of a service output and ownership of the follow-up.

### Establish the service boundary before seeking monitoring evidence

For each desired ACD service, verify current eligibility, enrollment path, owned assets, delivery contacts and accepted enrollment. Reconcile the monitored set against the organization’s live inventory. Track assets that cannot be enrolled to a separate control or owner. [Source for this decision](https://www.ncsc.gov.uk/section/active-cyber-defence/services)

## Engagement focus

Operate a governed adoption and assurance cycle for suitable Active Cyber Defence services that helps reduce exposure to common, high-volume cyber harm. Keep service scope, eligibility, organizational assets, accountable owners, onboarding records, alerts, outcomes, exceptions, service changes, supplier dependencies, and remediation decisions traceable. Treat a service notification or a successful check as useful operational evidence, not proof that all risk is managed, that a service is applicable, or that any organization is compliant.

## Roles

Assign accountable executive, security, technology, network or domain, messaging, vulnerability-management, incident-response, privacy, legal, procurement, supplier-management, service-owner, and records-management roles. Operators maintain an approved inventory of eligible services and covered assets, enrollment and access records, alert-routing and escalation procedures, investigation and remediation records, exception decisions, change approvals, service-status evidence, and metric definitions.

AI may organize supplied service and remediation evidence, compare approved asset inventories with documented coverage, identify missing owners or overdue follow-up, and draft workpapers for human review. AI cannot determine eligibility, enroll or operate a service, alter protective controls, approve remediation or exceptions, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Eligibility, asset-scope, and service-enrolment package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Eligibility, asset-scope, and service-enrolment package

- **Request and owner:** Security, domain/network, messaging, asset, service, privacy, legal, and records owners provide approved eligibility decision, service/asset inventory, domain and address ownership evidence, accountable contacts, enrollment records, and exclusions or exceptions.
- **Validate and limit:** Trace a selected covered asset or service from authoritative inventory through eligibility decision, named owner, and documented enrollment or stated exclusion. This can test scope traceability; it cannot determine eligibility, prove service coverage is complete, or authorize enrollment.

### Alert, protective-action, and remediation package

- **Request and owner:** Security operations, network, messaging, vulnerability, service, and incident owners provide alert-routing records, selected service notifications, triage tickets, investigation notes, remediation/change approvals, closure validation, and aging metrics for the review period.
- **Validate and limit:** Trace a sampled notification or service finding from receipt to accountable triage, approved remediation or documented exception, and closure check using read-only records. This can support an observation about handling of that sample; it cannot confirm a notification's accuracy, establish compromise, or prove all alerts were handled correctly.

### Service-change, supplier, and management-assurance package

- **Request and owner:** Service, procurement, supplier, security, privacy, legal, risk, and executive owners provide service-status notices, integration/dependency records, supplier responsibilities, change-impact assessments, exception register, outcome measures, and annual management-review evidence.
- **Validate and limit:** Inspect a material service or supplier change from notice through impact assessment, owner decision, updated procedure or scope record, and follow-up metric. This can assess change governance evidence; it cannot guarantee service availability, validate supplier performance, or establish compliance.

## Failure branches and decisions

If the **Alert, protective-action, and remediation package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile asset and service coverage under the operating plan; review alerts, unresolved remediations, eligibility changes, and operating procedures on the agreed schedule; and complete a management review after material service, supplier, domain, network, or threat changes. At the scheduled review, an independent reviewer samples coverage, alert handling, changes, and closure evidence; auditors test the evidence trail without enrolling the organization, changing DNS, email, web, endpoint, or network protections, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Eligibility, asset-scope, and service-enrolment package**, **Alert, protective-action, and remediation package**, **Service-change, supplier, and management-assurance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
