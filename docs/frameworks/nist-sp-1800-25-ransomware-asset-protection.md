# NIST SP 1800-25 ransomware asset-protection engagement guide

## Source and applicability

> Original operational guidance, not NIST practice-guide text, a technical design approval, a recovery command, or a compliance claim. Confirm current material through [NIST SP 1800-25](https://csrc.nist.gov/pubs/sp/1800/25/final) and the organization’s approved risk, architecture, and incident-response decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-25](https://csrc.nist.gov/pubs/sp/1800/25/final), published December 2020.

## Ordered workflow

### Engagement work order

**Protection coverage and recovery dependency register.** Match critical data sets with accountable owners, integrity protection and isolated backups. Confirm the backup scope includes required configurations, metadata and dependencies.

Reconcile the critical asset inventory to protected files, configurations and identity dependencies. For assets outside the protected copy, assign a recovery owner and establish how trustworthy restoration would be demonstrated. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-25.pdf)

## Engagement focus

Maintain an evidence-backed view of data, devices, applications, configurations, and dependencies whose corruption or destruction would materially affect a business service. Connect each material asset group to accountable owners, data-integrity risks, protective measures, backups, logging, vulnerability and maintenance activity, monitoring coverage, exception decisions, and recovery dependencies. Use the practice guide to structure a defensible protection program; do not treat an inventory, a tool deployment, or an AI-generated assessment as proof that risk is accepted or that an environment is protected.

## Roles

Assign accountable executive, asset-owner, security, technology, data, platform, application, vulnerability-management, business-continuity, supplier-management, and risk owners. Operators maintain authoritative inventories, ownership and classification records, protection configuration evidence, integrity-check and backup records, logging coverage, vulnerability and maintenance records, supplier attestations, exceptions, and remediation status.

AI may reconcile supplied inventory and evidence records, flag missing ownership or stale protection artifacts, trace asset groups to service dependencies, and draft workpapers for human review. AI cannot approve architecture, classify data, accept risk or an exception, alter safeguards, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Critical-asset and service-dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Critical-asset and service-dependency package

- **Request and owner:** Asset, data, application, platform, business-continuity, and service owners provide critical-asset inventory, classification/criticality decisions, service-dependency map, ownership, and documented integrity-risk assumptions.
- **Validate and limit:** Trace one selected asset group to a named service, owner, data/integrity rationale, dependencies, and documented scope. This assesses evidence linkage; it cannot establish completeness, acceptable risk, or effective protection.

### Protective-measure and recoverability-evidence package

- **Request and owner:** Security, platform, vulnerability-management, backup, and application owners provide approved protection baselines, change records, integrity-check/backup records, maintenance evidence, logging references, and known evidence limitations.
- **Validate and limit:** Sample one asset/service relation through its declared protection baseline, change record, integrity or backup evidence, and accountable review. This cannot validate technical effectiveness, alter safeguards, or authorize recovery.

### Exception, incident, and improvement package

- **Request and owner:** Risk, incident-response, supplier, continuity, records, security, and independent-review owners provide exception decisions, incident lessons, supplier notices, remediation/retest records, transition plans, and management-review minutes.
- **Validate and limit:** Trace one selected exception or protection finding to human authority, limitation, corrective action, due date, and retest or disposition. This supports improvement tracking; it cannot accept risk or conclude ransomware resilience.

## Failure branches and decisions

If the **Protective-measure and recoverability-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile critical assets and their protection assumptions on the agreed schedule; reassess after material service, architecture, supplier, data-classification, or threat changes. At the scheduled review, an independent reviewer samples inventory-to-service links and protection evidence; auditors test the evidence trail without designing safeguards, accepting exceptions, accepting risk, approving architecture, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Critical-asset and service-dependency package**, **Protective-measure and recoverability-evidence package**, **Exception, incident, and improvement package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
