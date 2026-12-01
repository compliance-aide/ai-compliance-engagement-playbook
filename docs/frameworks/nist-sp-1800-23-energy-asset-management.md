# NIST SP 1800-23 energy-sector asset-management engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, an OT inventory assertion, a safety decision, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-23](https://csrc.nist.gov/pubs/sp/1800/23/final) and the organization’s approved engineering, safety, cybersecurity, regulatory, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-23](https://csrc.nist.gov/pubs/sp/1800/23/final), published May 2020.

## Ordered workflow

### Engagement work order

**Reconciled operational-asset register.** Compare the electric utility or energy operator’s asset register to trusted engineering and passive inventory records. Resolve duplicate identities and missing ownership before calculating coverage.

Compare the example's asset collection and management functions with the actual energy operator's architecture. Resolve stale or duplicate components with engineering before using the asset list for operational prioritization. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-23.pdf)

## Engagement focus

Manage a year-round, safety-aware asset-management engagement for energy-sector industrial control and operational-technology environments. Connect each material asset, function, owner, location or logical zone, communications path, software or firmware state, supplier, monitoring source, criticality rationale, maintenance status, incident record, and lifecycle disposition. Treat discovery and monitoring results as evidence for review, not automatic proof of completeness or authorization to change operating systems.

## Roles

Energy operations, OT engineering, safety, cybersecurity, network, asset-management, maintenance, supplier, regulatory, incident-response, and records owners establish scope and make accountable decisions. Operators maintain inventories, ownership, approved baselines, discovery and monitoring evidence, change records, exceptions, incidents, and review history.

Independent reviewers sample an asset from inventory through monitoring, approved baseline, change history, and operational review. Auditors evaluate supplied evidence without operating OT, changing configuration, determining safety, approving suppliers, accepting risk, or issuing an attestation. AI may organize records, flag stale ownership or evidence, draft workpapers, and prepare review questions. AI cannot operate equipment, change settings, determine safety, approve action, accept risk, or attest to conformance.

## Before starting

Agree the population, review period and custodians for **Energy-asset scope and accountability package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Energy-asset scope and accountability package

- **Request and owner:** OT engineering, energy operations, asset-management, safety, cybersecurity, and maintenance owners provide asset inventory, logical-zone/location records, criticality rationale, ownership, supplier/support record, and connection map.
- **Validate and limit:** Trace one material OT asset from inventory through owner, function, zone, criticality rationale, support state, and declared communications. This assesses record linkage, not inventory completeness or safe operation.

### Discovery, baseline, and maintenance package

- **Request and owner:** OT engineering, cybersecurity, network, maintenance, and service owners provide approved baselines, discovery/monitoring summaries, configuration-change approvals, maintenance records, and documented evidence gaps.
- **Validate and limit:** Sample one asset’s baseline, observed/discovery record, maintenance or change record, and accountable review. This cannot operate equipment, validate security configuration, or authorize remediation.

### Exception, incident, and lifecycle-governance package

- **Request and owner:** Safety, risk, operations, supplier, incident-response, records, and independent-review owners provide exception records, incident follow-up, supplier notices, retirement plans, corrective actions, and review minutes.
- **Validate and limit:** Trace a selected exception or lifecycle event to accountable human decision, limitation, target date, follow-up, and current disposition. This supports accountable governance, not safety or regulatory conclusions.

## Failure branches and decisions

If the **Discovery, baseline, and maintenance package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile material assets, ownership, connectivity, and monitoring coverage on the agreed schedule; review anomalies and changes promptly; and conduct a scheduled governance and safety review.

## Completion and handoff

Return the indexed workpapers for **Energy-asset scope and accountability package**, **Discovery, baseline, and maintenance package**, **Exception, incident, and lifecycle-governance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
