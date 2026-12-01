# NIST SP 800-38F key-wrapping engagement guide

## Source and applicability

> Original operational guidance, not NIST key-wrapping specifications, a cryptographic design, an approval, or a compliance claim. Confirm current material through [NIST SP 800-38F](https://csrc.nist.gov/pubs/sp/800/38/f/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-38F](https://csrc.nist.gov/pubs/sp/800/38/f/final), published December 2012.

## Ordered workflow

### Engagement work order

**Key-wrapping custody record.** Map the key-wrapping method, wrapping-key owner, protection boundary and permitted unwrap roles. Verify the import/export chain using metadata and approved evidence only.

Document which wrapping method and key-encryption key protect the transported keys. Review how unwrap failures are handled and how the destination verifies custody and proper key use. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38F.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope cryptographic-key-wrapping uses. Connect each use to an approved purpose and scope, protected-key and associated-data context, implementation and configuration decisions, wrapping-key dependencies, interfaces and transfer paths, access, logging, validation, supplier dependencies, changes, incidents, transition planning, and retirement. A configuration extract, implementation record, supplier statement, test result, or audit log is evidence to assess; none alone proves suitable wrapping design, correct implementation, protected keys, approved use, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, key-management operations, application and data owners, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped use inventories, approved design and configuration decisions, key and interface dependency records, implementation and validation baselines, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select a wrapping method or parameters, wrap or access keys, change cryptographic configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Protected-key purpose and dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Protected-key purpose and dependency package

- **Request and owner:** Cryptography, application, and key-management owners provide an inventory of declared protected-key transfer or storage uses, approved purpose references, caller and receiver/service identifiers, cryptographic-library or provider/version identifiers, wrapping-key dependency references, and named owners.
- **Validate and limit:** Trace one declared use from purpose through its identified caller, receiver or service, library/provider, and wrapping-key-management dependency. This evaluates supplied record linkage; it cannot establish that a wrapping method, key relationship, implementation, or protected-key handling is appropriate or correct.

### Release and key-transfer-operation package

- **Request and owner:** Platform and application owners provide approved change records, build/release/deployment identities, non-secret configuration references identifying the declared integration, protected administrative-access records, and non-secret transfer failure or incident summaries.
- **Validate and limit:** Link one selected release or transfer-path change to its approved change, deployed identity, configuration reference, accountable owner, and available operational record. This does not unwrap or access keys, inspect secret material, run cryptographic operations, validate a transfer, or establish secure operation.

### Component, incident, and transition package

- **Request and owner:** Security, supplier-management, and records owners provide component/provider provenance, support or vulnerability notices, exception and incident references, transition or retirement decisions, review minutes, and evidence-retention locations.
- **Validate and limit:** Sample a component, incident, exception, or transition event through provenance, owner review, recorded action, and next-review date. This supports accountable lifecycle evidence; it cannot establish component assurance, absence of vulnerabilities, key protection, or compliance.

## Failure branches and decisions

If the **Release and key-transfer-operation package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile uses, owners, dependencies, interfaces, and suppliers under the operating plan; review key-handling alerts, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without wrapping or accessing keys, selecting modes or parameters, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Protected-key purpose and dependency package**, **Release and key-transfer-operation package**, **Component, incident, and transition package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
