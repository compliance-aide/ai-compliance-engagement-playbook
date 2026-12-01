# NIST SP 800-57 Part 2 Revision 1 key-management-organization engagement guide

## Source and applicability

> Original operational guidance, not NIST key-management content, a key-management policy, an approval, or a compliance claim. Confirm current material through [NIST SP 800-57 Part 2 Revision 1](https://csrc.nist.gov/pubs/sp/800/57/pt2/r1/final) and the organization’s approved cryptography, security, architecture, legal, procurement, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-57 Part 2 Rev. 1](https://csrc.nist.gov/pubs/sp/800/57/pt2/r1/final), published May 2019. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Key-management governance workpaper.** Reconcile institutional key-management policy, practices statement, delegated custodians and operational procedures. Walk one custody transfer or recovery approval against separation-of-duty rules.

Reconcile the key management policy with the practice statement and actual custody roles. Identify which organizational owner can authorize recovery, suspension or destruction and test one approval trail. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt2r1.pdf)

## Engagement focus

Operate a governed organizational key-management engagement that connects accountability, policy, planning, specifications, practice statements, key-management services, technical dependencies, supplier arrangements, operations, incidents, change, and evidence retention. Maintain traceability from organization-level decisions through service and system execution. A policy, planning record, architecture diagram, supplier statement, configuration extract, test result, or audit log is evidence to assess; none alone proves effective key management, secure operation, approved use, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, key-management operations, identity, application and data owners, procurement, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain approved policy and practice records, scope and service inventories, key-management plans and specifications, ownership and interface traceability, implementation and configuration baselines, access and audit evidence, supplier materials, exceptions, incidents, review decisions, and retirement evidence.

AI may organize supplied policy, planning, inventory, implementation, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot establish key-management policy, access or derive keys, operate key-management services, change configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Governance, scope, and service-accountability package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Governance, scope, and service-accountability package

- **Request and owner:** Security and cryptography leaders provide approved scope, policy/practice and planning references, key-management service inventory, accountable-role assignments, service/interface ownership, and references to approved organizational decisions.
- **Validate and limit:** Trace one in-scope service from its organizational scope and accountable role through the relevant policy/practice reference, service owner, and interface/dependency record. This assesses supplied governance traceability; it cannot establish policy adequacy, service security, or organizational compliance.

### Service operation, change, and access-evidence package

- **Request and owner:** Key-management operations, platform, and identity owners provide non-secret configuration/baseline references, privileged-access role records, approved change and release references, service audit/logging availability records, and operational issue summaries.
- **Validate and limit:** Link a sampled change or operating record to the service identity, approved change, designated operator, protected-access record, and available follow-up evidence. This does not access keys or services, test configuration, operate the service, or establish effective access control.

### Supplier, exception, and governance-review package

- **Request and owner:** Supplier-management, security, and records owners provide provider provenance and notices, exception/incident references, service transition or retirement decisions, management-review minutes, corrective-action references, and retention locations.
- **Validate and limit:** Sample a provider notice, exception, or governance review through source reference, accountable challenge, recorded action, and next-review date. This supports reviewable oversight; it cannot certify a provider, prove service effectiveness, or accept risk.

## Failure branches and decisions

If the **Service operation, change, and access-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile services, owners, dependencies, interfaces, and suppliers under the operating plan; review key-management operations, policy or practice changes, exceptions, incidents, and unresolved risks on the agreed schedule; and complete a management review after material organization, system, provider, cryptographic, threat, or publication changes. At the scheduled review, an independent reviewer samples policy-to-practice-to-operation-to-review traceability; auditors test supplied evidence without accessing keys, operating services, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Governance, scope, and service-accountability package**, **Service operation, change, and access-evidence package**, **Supplier, exception, and governance-review package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
