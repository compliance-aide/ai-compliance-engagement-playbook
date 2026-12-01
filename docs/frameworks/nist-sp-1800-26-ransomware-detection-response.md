# NIST SP 1800-26 ransomware detection-and-response engagement guide

## Source and applicability

> Original operational guidance, not NIST practice-guide text, an incident command, a technical containment instruction, a legal interpretation, or a compliance claim. Confirm current material through [NIST SP 1800-26](https://csrc.nist.gov/pubs/sp/1800/26/final) and the organization’s approved incident-response, legal, insurance, customer, and authority direction.

Publisher record checked December 1, 2026. [NIST SP 1800-26](https://csrc.nist.gov/pubs/sp/1800/26/final), published December 2020.

## Ordered workflow

### Engagement work order

**Detection/response exercise record.** Walk a simulated integrity alert from existing telemetry through triage, containment approval and preservation. Confirm the right owner can identify an affected business process and recovery dependency.

Review whether integrity-event reporting reaches an operator with authority to contain the affected service. Hand the recovery owner the affected data set and the interval within which trust was lost. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-26.pdf)

## Engagement focus

Maintain evidence that material data-integrity events can be detected, assessed, contained, investigated, and handed over to recovery using accountable operational procedures. Connect critical data and services to telemetry, integrity signals, detection coverage, triage records, escalation paths, containment authorities, investigation records, communications, recovery handoffs, and lessons learned. Treat the practice guide as a structured way to test detection and response capabilities; do not treat monitoring tools, AI summaries, or playbook existence as an operational decision or proof that an event was handled appropriately.

## Roles

Assign accountable executive, security-operations, platform, application, data, incident-command, legal, communications, insurance, business-continuity, supplier-management, and service-owner roles. Operators maintain detection and logging coverage, integrity-monitoring evidence, alert and triage records, escalation and contact records, incident artifacts, containment approvals, investigation handoffs, communications records, recovery transitions, supplier evidence, and remediation status.

AI may organize supplied alert and case evidence, flag gaps in ownership or escalation records, correlate documented events with affected services, and draft workpapers for human review. AI cannot direct containment, alter production safeguards, determine the severity of an event, make notification or payment decisions, determine legal obligations, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Detection scope and escalation-readiness package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Detection scope and escalation-readiness package

- **Request and owner:** Security operations, platform, application, data, service, and incident-command owners provide critical-service map, telemetry/integrity-signal coverage, detection use-case inventory, alert-routing record, on-call contacts, and escalation authority map.
- **Validate and limit:** Trace one selected detection path from service and signal through alert routing, accountable triage owner, and stated escalation route. This assesses documented readiness, not detection effectiveness or severity of a live event.

### Triage, handoff, and exercise package

- **Request and owner:** Security operations, incident-command, legal, continuity, and service owners provide representative alert/triage records, approved handoff procedures, exercise artifacts, containment-authorization records, recovery-transition references, and observed limitations.
- **Validate and limit:** Walk one authorized exercise or closed record from detection through human triage, escalation, documented handoff, and recovery transition. This cannot direct containment, validate response quality, or decide notification or payment.

### Lessons, exceptions, and oversight package

- **Request and owner:** Incident-response, risk, legal, insurance, supplier, communications, records, and independent-review owners provide corrective actions, exceptions, post-event lessons, supplier follow-up, retest evidence, and management decisions.
- **Validate and limit:** Trace one finding or exception to named human decision, stated limitation, target date, remediation/retest, and disposition. This supports accountable oversight; it cannot make legal conclusions, accept risk, or attest to response readiness.

## Failure branches and decisions

If the **Triage, handoff, and exercise package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review material coverage and escalation assumptions under the operating plan; exercise representative detection-to-response paths on the agreed schedule and after material service, telemetry, supplier, or threat changes. At the scheduled review, an independent reviewer samples alerts, triage, escalation, and exercise records; auditors test the evidence trail without directing containment, deciding notification or payment, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Detection scope and escalation-readiness package**, **Triage, handoff, and exercise package**, **Lessons, exceptions, and oversight package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
