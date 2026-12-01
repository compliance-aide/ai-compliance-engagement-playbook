# UK NCSC Early Warning engagement guide

## Source and applicability

> Original operational guidance, not NCSC service instructions, an enrollment decision, an incident determination, a command to remediate, a certification, or a compliance claim. Confirm current eligibility and service operation through [NCSC Early Warning](https://www.ncsc.gov.uk/section/active-cyber-defence/early-warning) and the organization’s approved security, legal, privacy, incident-response, and operational decisions.

## Ordered workflow

**Early Warning service operation.** Reconcile registered assets and contact ownership with current inventory. Trace a received notification through validation, escalation and a recorded disposition.

### Prove the alert will reach the asset owner

Verify eligibility and register the organization’s actual static IP ranges or domains and monitored contacts. Reconcile a real alert, or a labeled delivery exercise, with the receiving team, triage record and escalation. Refresh registration after address or ownership changes and record assets outside the service. [Source for this decision](https://www.ncsc.gov.uk/section/active-cyber-defence/early-warning)

## Engagement focus

Operate a reliable intake-to-closure process for potential-threat notifications associated with approved organizational domains and public IP addresses. Establish documented asset scope, authorized contacts, alert routing, triage criteria, investigation records, escalation paths, remediation decisions, exception handling, communications, and closure validation. A notification is a prompt to investigate; it does not establish compromise, severity, root cause, legal-reporting obligations, or that every exposure is covered.

## Roles

Assign accountable executive, security-operations, network, domain, vulnerability-management, incident-response, service-owner, privacy, legal, communications, supplier-management, and records-management roles. Operators maintain authorized account and contact records, registered-asset reconciliation, alert-routing rules, triage and escalation procedures, investigation artifacts, ticket links, remediation and exception evidence, and metrics for timeliness and aging.

AI may organize supplied alert and case evidence, correlate approved asset inventories with documented registration, identify missing ownership or overdue follow-up, and draft workpapers for human review. AI cannot enroll assets, monitor or access networks, determine compromise, direct remediation, make notification decisions, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Registered-asset and authorized-contact package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Registered-asset and authorized-contact package

- **Request and owner:** Domain/network, asset, security, service, privacy, legal, and records owners provide approved public-domain/IP inventory, authority/ownership evidence, service registration records, authorized contacts, alert-routing design, and documented exclusions.
- **Validate and limit:** Reconcile a selected registered domain or address with the approved asset inventory, named accountable owner, contact path, and any recorded exclusion using protected, read-only records. This can assess scope traceability; it cannot enroll an asset, confirm service coverage, or prove that the inventory is complete.

### Notification triage, investigation, and closure package

- **Request and owner:** Security operations, vulnerability, network, service, incident, legal, privacy, and communications owners provide sampled notifications, receipt timestamps, triage criteria, investigation/ticket records, escalation decisions, remediation/change evidence, exceptions, and closure validation.
- **Validate and limit:** Trace one notification from receipt through accountable triage, documented investigation, approved response or exception, and closure check; safeguard sensitive incident evidence with access controls and redaction. This can support an observation about that case record; it cannot establish compromise, root cause, severity, or legal notification duty.

### Recurrence, supplier-dependency, and management-improvement package

- **Request and owner:** Security, service, supplier, procurement, risk, executive, incident, and records owners provide trend metrics, recurring-alert analysis, supplier/dependency records, corrective-action backlog, service-change assessments, exception decisions, and annual management-review records.
- **Validate and limit:** Inspect one recurring condition or supplier-linked case from metric or notification trend through assigned corrective action, responsible decision, and follow-up review. This can test improvement governance evidence; it cannot validate supplier performance, guarantee future detection, or establish compliance.

## Failure branches and decisions

If the **Notification triage, investigation, and closure package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile registered assets and contact paths under the operating plan; review unresolved and recurring alerts, escalation effectiveness, and supplier dependencies on the agreed schedule; and perform a management review after material asset, contact, service, network, or threat changes. At the scheduled review, an independent reviewer samples alerts from receipt through closure and verifies that scope, decisions, and evidence are traceable; auditors test the evidence trail without registering assets, directing incident response, deciding whether an alert is an incident, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Registered-asset and authorized-contact package**, **Notification triage, investigation, and closure package**, **Recurrence, supplier-dependency, and management-improvement package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
