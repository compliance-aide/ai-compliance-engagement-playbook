# NIST SP 800-57 Part 1 Revision 5 key-management engagement guide

## Source and applicability

> Original operational guidance, not NIST key-management content, cryptographic design instructions, an authorization decision, or a compliance claim. Confirm current material through [NIST SP 800-57 Part 1 Revision 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) and the organization’s approved security, cryptography, legal, privacy, engineering, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-57 Part 1 Rev. 5](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final), published May 2020.

## Ordered workflow

### Engagement work order

**Key lifecycle and cryptoperiod register.** Inventory key types, protection needs, cryptoperiods and lifecycle states. Verify rollover and retirement using identifiers and audit records while excluding key values.

Track key state, purpose and protection through compromise, revocation, recovery and destruction. Review how the application handles data protected before a key was compromised or retired. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf)

## Engagement focus

Operate a governed lifecycle for cryptographic keys and related security parameters across approved systems, services, applications, and suppliers. Maintain traceability from business use and data sensitivity to ownership, key purpose, generation or establishment, protection, access, rotation or replacement, backup and recovery, suspension, compromise response, archival where permitted, and destruction. A key-inventory record, successful rotation, or technical scan is evidence to assess; it does not prove correct cryptographic design, secure implementation, lawful processing, or complete key coverage.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and infrastructure owners, identity, data protection, privacy, legal, procurement, supplier-management, incident-response, change-management, and records-management roles. Operators maintain a scoped key inventory, approved purpose and ownership, lifecycle and access records, platform or provider configuration evidence, rotation and recovery records, exception decisions, compromise and revocation procedures, supplier assurance, and system-to-key traceability.

AI may organize supplied inventory and lifecycle evidence, identify missing ownership or overdue review, correlate approved system inventories with key records, and draft workpapers for human review. AI cannot design cryptography, generate, access, export, rotate, revoke, or destroy keys, approve an exception, determine legal applicability, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Key purpose, inventory, and custody package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Key purpose, inventory, and custody package

- **Request and owner:** Cryptography, platform, and application owners provide a scoped, non-secret inventory of declared key purposes, owning systems and services, key-management provider or service identifiers, accountable owners, data or business-use references, and custody/access-role references.
- **Validate and limit:** Trace one inventory record from declared purpose through the owning system and key-management service to a named accountable owner and access-role record. This assesses supplied record linkage; it cannot establish that a key is protected, correctly generated, appropriately scoped, or cryptographically suitable.

### Lifecycle event and recovery package

- **Request and owner:** Key-management operations and service owners provide approved lifecycle/change references for creation or establishment, activation, rotation or replacement, suspension or revocation, backup/recovery where authorized, archival, and destruction; provide only identifiers and event records, never key material.
- **Validate and limit:** Follow a selected declared lifecycle event to its approved request, accountable operator, service/key identifier, resulting event record, and review or follow-up reference. This does not access keys, execute recovery, test rotation, establish key destruction, or determine configuration correctness.

### Provider, exception, and compromise-response package

- **Request and owner:** Security, supplier-management, incident-response, and records owners provide provider/component provenance, support notices, non-secret compromise or incident references, approved exceptions, transition/retirement decisions, review minutes, and evidence-retention locations.
- **Validate and limit:** Sample one provider notice, exception, or incident from source record through owner review, documented action, and next-review date. This checks accountability of the evidence trail; it cannot prove provider assurance, absence of compromise, lawful use, or compliance.

## Failure branches and decisions

If the **Lifecycle event and recovery package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile key inventories and ownership under the operating plan; review aging, access, rotation, exceptions, provider changes, recovery evidence, and unresolved findings on the agreed schedule; and complete a management review after material system, cryptographic, supplier, data-classification, or regulatory changes. At the scheduled review, an independent reviewer samples key records through lifecycle events and verifies closure evidence; auditors test the evidence trail without generating or accessing keys, changing cryptographic configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Key purpose, inventory, and custody package**, **Lifecycle event and recovery package**, **Provider, exception, and compromise-response package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
