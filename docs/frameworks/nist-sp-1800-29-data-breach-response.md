# NIST SP 1800-29 data-breach response engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, an incident determination, a notification decision, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-29](https://csrc.nist.gov/pubs/sp/1800/29/final) and the organization's approved security, privacy, legal, incident-response, financial, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-29](https://csrc.nist.gov/pubs/sp/1800/29/final), published February 2024.

## Ordered workflow

### Engagement work order

**Breach decision chronology.** Walk a simulated confidentiality event from alert to investigation, containment and recovery. Give counsel the affected data, people, timestamps and uncertainties needed for a separate notice decision.

Record what data may have left the boundary, where monitoring has blind spots, and who can approve containment and communications. Validate recovery and the subsequent handling of residual exposure. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-29.pdf)

## Engagement focus

Manage a year-round capability for detecting, responding to, and recovering from suspected data confidentiality incidents. Connect critical data paths, detection sources, alert triage, escalation criteria, response roles, evidence preservation, containment options, recovery dependencies, external parties, lessons learned, and improvement work. A detection, alert, ticket, log, or tool output is an input to accountable investigation; it does not prove a breach, establish impact, or determine reporting obligations.

Maintain an evidence trail that shows what was observed, when it was assessed, which assumptions guided response, which actions were authorized, what information was preserved, how restoration was verified, and which follow-up work remains. Coordinate with applicable privacy, legal, communications, insurance, supplier, and business authorities without allowing the engagement record to substitute for their decisions. Use exercises and retrospective reviews to improve response readiness before an event.

## Roles

Incident-response leadership, security operations, technology, data, privacy, legal, business, communications, finance, insurance, supplier, recovery, records, and executive owners establish authority and make accountable decisions. Operators maintain detection coverage records, contact lists, playbooks, exercise evidence, alert and case records, preservation logs, approved actions, recovery validation, supplier coordination, lessons learned, remediation plans, and review history.

Independent reviewers sample an exercise or closed case from detection evidence through triage, authorized action, preservation, recovery validation, and lessons learned, testing traceability and decision records. Auditors evaluate supplied evidence without declaring an incident or breach, directing response, authorizing containment, deciding notification, accepting risk, making legal or financial conclusions, or issuing an attestation. AI may organize alerts and supplied evidence, flag missing timestamps or owners, draft case summaries and review questions, and identify stale playbook elements. AI cannot determine breach status, direct incident response, authorize communications or notifications, approve recovery, make legal or financial conclusions, or attest to conformance.

## Before starting

Request the incident evidence timeline, containment decision and restoration record. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Trace a material incident decision to the evidence available at that time and preserve later corrections separately.

## Failure branches and decisions

If the source records disagree with the breach decision chronology, retain the conflicting versions. Ask the incident response and recovery lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile material detection and response dependencies on the agreed schedule, exercise relevant scenarios under the approved exercise plan, review material events promptly, and complete a scheduled readiness review.

## Completion and handoff

Deliver the breach decision chronology to the incident response and recovery lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
