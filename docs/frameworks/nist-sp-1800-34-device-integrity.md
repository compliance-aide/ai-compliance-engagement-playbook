# NIST SP 1800-34 computing-device-integrity engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, a device-integrity determination, a procurement approval, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-34](https://csrc.nist.gov/pubs/sp/1800/34/final) and the organization's approved security, supply-chain, procurement, engineering, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-34](https://csrc.nist.gov/pubs/sp/1800/34/final), published December 2022.

## Ordered workflow

### Engagement work order

**Device integrity and provenance determination.** Compare computing-device component provenance at purchase, delivery and deployment. Investigate a discrepant component or unverified attestation through procurement and asset owners.

Compare purchase or supplier reference attributes with a trustworthy device measurement at receipt and again following servicing. Quarantine an unresolved identity or component mismatch through the designated procurement owner. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-34.pdf)

## Engagement focus

Manage a controlled lifecycle for validating the integrity and provenance of acquired computing devices. Connect procurement scope, device types, suppliers, orders, receiving records, component or platform identity evidence, validation methods, results, disposition, deployment controls, exceptions, incidents, and retention. Treat a technical validation result as investigation evidence: it does not by itself establish device safety, authenticity, supplier trustworthiness, or permission to deploy.

Preserve the chain from procurement and receipt through validation, accountable disposition, inventory entry, configuration, operation, and retirement. Define escalation and quarantine procedures for unexpected or insufficient evidence, but require responsible humans to approve isolation, supplier engagement, replacement, production use, and risk treatment.

## Roles

Procurement, supply-chain, security, platform engineering, asset management, receiving, legal, finance, supplier, operations, incident-response, and records owners establish scope and make accountable decisions. Operators maintain supplier and device inventories, acquisition and receiving evidence, validation records, approved baselines, disposition and exception records, deployment evidence, incidents, and review history.

Independent reviewers sample a device from purchase or receipt through integrity evidence, accountable disposition, inventory, and periodic review, testing traceability and segregation of duties. Auditors evaluate supplied evidence without approving suppliers or procurement, conducting device changes, authorizing deployment, declaring authenticity, accepting risk, making legal or financial conclusions, or issuing an attestation. AI may organize records, identify missing provenance or stale reviews, draft workpapers, and prepare review questions. AI cannot determine authenticity, authorize isolation or deployment, select suppliers, approve procurement, accept risk, make legal or financial conclusions, or attest to conformance.

## Before starting

Request the device acquisition records, component manifest and receiving evidence. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Match serial and component identifiers at receipt and document which provenance claims remain supplier assertions.

## Failure branches and decisions

If the source records disagree with the device integrity and provenance determination, retain the conflicting versions. Ask the incident response and recovery lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile material device categories, suppliers, and validation coverage on the agreed schedule; review anomalies and supplier changes promptly; and conduct an annual integrity-program review.

## Completion and handoff

Deliver the device integrity and provenance determination to the incident response and recovery lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
