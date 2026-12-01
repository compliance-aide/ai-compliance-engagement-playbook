# NIST SP 1800-21 COPE mobile-device engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, a device-management configuration, a privacy conclusion, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-21](https://csrc.nist.gov/pubs/sp/1800/21/final) and the organization's approved security, privacy, legal, human-resources, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-21](https://csrc.nist.gov/pubs/sp/1800/21/final), published September 2020.

## Ordered workflow

### Engagement work order

**COPE lifecycle and privacy review.** Trace a corporate-owned personally enabled device through enrollment, policy assignment, permitted personal use and retirement. Confirm monitoring and wipe limits with privacy and mobile administrators.

Resolve personal-use and monitoring expectations before enrollment. For a lost or retired device, reconcile the enterprise-data action with the approved privacy boundary and the mobile management receipt. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-21.pdf)

## Engagement focus

Manage a year-round engagement for corporate-owned, personally enabled mobile devices. Connect device inventory, ownership, enrollment, permitted personal use, enterprise data boundaries, identities, applications, network access, management configuration, monitoring, support, exceptions, offboarding, and evidence. Make the boundary between organizational control and employee privacy explicit; a management-tool signal is evidence for human review, not automatic authority to inspect, wipe, suspend, or discipline.

## Roles

Security, mobility, identity, privacy, legal, HR, business, service desk, procurement, and records owners establish scope and make accountable decisions. Operators maintain enrollment, configuration, access, application, support, incident, exception, and retirement records.

Independent reviewers sample a device from assignment through approved configuration, access, support or exception, and offboarding review. Auditors evaluate supplied evidence without changing devices, accessing personal content, approving employee actions, making privacy or legal conclusions, accepting risk, or issuing an attestation. AI may organize records, flag stale ownership or evidence, draft workpapers, and prepare review questions. AI cannot change device settings, inspect personal content, authorize wiping, decide personnel action, accept risk, or attest to conformance.

## Before starting

Agree the population, review period and custodians for **COPE scope and privacy-boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### COPE scope and privacy-boundary package

- **Request and owner:** Mobility, HR, privacy, legal, identity, and business owners provide device assignment and enrollment inventories, approved personal-use boundary, enterprise-data boundary, owner records, and exception register.
- **Validate and limit:** Trace one selected device from assignment through enrollment, stated management scope, enterprise-data boundary, and accountable owner. This tests supplied-record traceability, not the propriety of monitoring or personal-content access.

### Access, configuration, and support package

- **Request and owner:** Mobility, identity, security, service-desk, and application owners provide approved management baseline, configuration references, access-path records, support tickets, changes, and non-sensitive monitoring summaries.
- **Validate and limit:** Sample one enrolled device’s approved baseline, configuration/change record, access path, and support or exception record. This cannot change a device, prove all settings are effective, or authorize a wipe.

### Offboarding, exceptions, and review package

- **Request and owner:** Mobility, HR, privacy, legal, records, risk, and independent-review owners provide offboarding workflow evidence, exception approvals, incident follow-up, retention decisions, corrective actions, and review workpapers.
- **Validate and limit:** Trace one exit, exception, or incident follow-up to human authority, recorded limitation, due date, and disposition. This supports governance visibility; it cannot accept risk or establish legal compliance.

## Failure branches and decisions

If the **Access, configuration, and support package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile ownership, enrollment, management posture, and high-risk access on the agreed schedule; review material device or policy changes promptly; and conduct an annual privacy and mobile-governance review.

## Completion and handoff

Return the indexed workpapers for **COPE scope and privacy-boundary package**, **Access, configuration, and support package**, **Offboarding, exceptions, and review package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
