# NIST SP 800-38C CCM engagement guide

## Source and applicability

> Original operational guidance, not NIST CCM specifications, a cryptographic design, an approval, or a compliance claim. Confirm current material through [NIST SP 800-38C](https://csrc.nist.gov/pubs/sp/800/38/c/upd1/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-38C](https://csrc.nist.gov/pubs/sp/800/38/c/upd1/final), published May 2004 (Updated 7/20/2007). Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**CCM deployment review.** Trace a CCM implementation to nonce management, associated data handling and tag verification. Review benign interoperability and rejected-message test records for the deployed version.

Assess how the sender maintains nonce uniqueness for a key and how the receiver verifies the authentication result. Include restarts and multi-instance deployments in the evidence request. [Source for this check](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38c.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope uses of authenticated encryption with associated data based on CCM. Connect each use case to an approved purpose and scope, protected data and associated-data context, implementation and configuration decisions, key-management and input-handling dependencies, interfaces, access, logging, validation, supplier dependencies, changes, incidents, transition planning, and retirement. A configuration extract, implementation record, vendor statement, test result, or audit log is evidence to assess; none alone proves suitable authenticated-encryption design, correct implementation, protected keying material, approved use, confidentiality or integrity, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and data owners, key-management operations where relevant, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped use inventories, approved design and configuration decisions, data-flow and dependency records, implementation and test baselines, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select an authenticated-encryption mode or parameters, access protected material, change configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **AEAD use and associated-data package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### AEAD use and associated-data package

- **Request and owner:** Application, data, and cryptography owners provide an inventory of declared CCM uses, approved purpose/data-flow references, associated-data and interface descriptions at a non-secret design level, library/version references, key-management dependencies, and named owners.
- **Validate and limit:** Trace a selected declared use from purpose and data flow to its application/library reference, associated-data design reference, key-management interface, and owner. This checks evidentiary linkage; it cannot determine that confidentiality or integrity is achieved, that inputs are correct, or that the design is suitable.

### Release and failure-handling package

- **Request and owner:** Application and platform owners provide approved change/release records, deployment identifiers, configuration references identifying the declared integration, access-control records for protected configuration, and non-secret decryption/authentication failure handling and incident references.
- **Validate and limit:** Link one deployment to its approved change, implementation reference, configuration reference, owner, and documented operational handling path. This cannot execute encryption/decryption, inspect keys, validate error treatment, or establish secure operation.

### Dependency and lifecycle package

- **Request and owner:** Security, supplier-management, and records owners provide component provenance, dependency/support notices, exception records, transition/retirement plans, review decisions, and evidence-retention references.
- **Validate and limit:** Sample a component or lifecycle event from source provenance through accountable review, action record, and next-review date. This demonstrates governance traceability only; it cannot certify a dependency, prove vulnerability absence, or decide residual risk.

## Failure branches and decisions

If the **Release and failure-handling package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile uses, owners, dependencies, interfaces, and suppliers under the operating plan; review authentication or decryption failures, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without selecting a mode or parameters, accessing keying material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **AEAD use and associated-data package**, **Release and failure-handling package**, **Dependency and lifecycle package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
