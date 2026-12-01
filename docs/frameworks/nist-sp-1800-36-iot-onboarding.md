# NIST SP 1800-36 IoT onboarding engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, an IoT architecture, a trust determination, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-36](https://csrc.nist.gov/pubs/sp/1800/36/final) and the organization's approved security, engineering, privacy, legal, procurement, safety, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-36](https://csrc.nist.gov/pubs/sp/1800/36/final), published November 2025.

## Ordered workflow

### Engagement work order

**IoT onboarding and retirement workpaper.** Trace onboarding of an IoT device from identity and ownership verification through network authorization, credential renewal and revocation. Check how a retired device loses access.

Trace device identity, ownership authority and network admission separately, including transfer of ownership and decommissioning. Record what happens to old credentials when the device is reassigned. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-36.pdf)

## Engagement focus

Manage a controlled lifecycle for network-layer onboarding and operation of internet-protocol IoT devices. Connect each in-scope device type, manufacturer, model, software or firmware version, intended use, owner, network segment, identity and posture evidence, onboarding path, credential lifecycle, permitted operations, supplier dependency, monitoring, change, and retirement record. Treat device or network attestation evidence as an input to accountable authorization—not an automatic grant of network access or assurance of safe behavior.

Maintain clear decisions for device admission, identity proofing, configuration baselines, credential issuance, network restrictions, update and vulnerability response, lost or compromised devices, exceptions, decommissioning, and evidence retention. The engagement should surface unapproved or unknown devices and stale lifecycle evidence without automatically disconnecting devices or changing production configurations.

## Roles

Security, network, IoT or product engineering, identity, operations, data, privacy, procurement, supplier, safety, incident-response, records, and business owners establish scope and make accountable decisions. Operators maintain inventories, approved-device criteria, onboarding and credential records, configuration and posture evidence, monitoring, supplier materials, lifecycle actions, exceptions, incident cases, and review history.

Independent reviewers sample a device type from procurement or enrollment through onboarding evidence, access decision, lifecycle monitoring, and retirement or review, testing traceability. Auditors evaluate supplied evidence without authorizing devices, granting credentials, changing network configuration, selecting suppliers, determining safety, accepting risk, or issuing an attestation. AI may organize device records, flag missing ownership or stale evidence, compare approved inventories, draft workpapers, and prepare review questions. AI cannot decide trust, grant access or credentials, modify device or network settings, approve exceptions, determine safety, accept risk, or attest to conformance.

## Before starting

Request the device identity, onboarding policy and revocation records. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Verify that a retired test identity is absent from current authorization records across the relevant network boundary.

## Failure branches and decisions

If the source records disagree with the ioT onboarding and retirement workpaper, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile device inventory, ownership, onboarding status, and high-risk dependencies on the agreed schedule; review material vulnerabilities, supplier notices, and network changes promptly; and conduct an annual lifecycle governance review.

## Completion and handoff

Deliver the ioT onboarding and retirement workpaper to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
