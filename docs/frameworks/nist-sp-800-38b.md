# NIST SP 800-38B CMAC engagement guide

## Source and applicability

> Original operational guidance, not NIST CMAC specifications, a cryptographic design, an approval, or a compliance claim. Confirm current material through [NIST SP 800-38B](https://csrc.nist.gov/pubs/sp/800/38/b/upd1/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-38B](https://csrc.nist.gov/pubs/sp/800/38/b/upd1/final), published May 2005 (Updated 10/6/2016). Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**CMAC message-authentication evidence.** Identify the CMAC use, tag length and authorized key purpose. Verify that the receiver checks authentication and that key lifecycle controls cover all scoped participants.

Identify the tag length, verifier, sharing group and handling of failed verification for each CMAC use. Check whether stored evidence can distinguish an accepted authentic message from a discarded one. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-38B.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope uses of cipher-based message authentication. Connect each use case to an approved purpose and scope, protected-message context, implementation and configuration decisions, key-management and tag-handling dependencies, interfaces, access, logging, validation, supplier dependencies, changes, incidents, transition planning, and retirement. A configuration extract, implementation record, vendor statement, test result, or audit log is evidence to assess; none alone proves suitable authentication design, correct implementation, protected keying material, approved use, message integrity, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and data owners, key-management operations where relevant, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped use inventories, approved design and configuration decisions, message-flow and dependency records, implementation and test baselines, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select an authentication mode or parameters, access protected material, change configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Protected-message use package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Protected-message use package

- **Request and owner:** Application and cryptography owners provide the declared message-protection use inventory, approved sender/receiver and interface references, data/message-flow diagrams, library/version references, key-management dependency identifiers, and named owners.
- **Validate and limit:** Trace a selected declared message flow from approved purpose through sender and receiver implementation references to its named library and key-management interface. This evaluates record linkage only; it cannot establish message integrity, correct tag handling, or suitable design.

### Release and operational-observability package

- **Request and owner:** Platform and application owners provide build and deployment identifiers, approved change records, configuration references identifying the declared CMAC integration, protected access-change records, and non-secret failure/exception summaries.
- **Validate and limit:** Link one release to an approved change, deployment identity, declared integration reference, owner, and available operational record, documenting gaps. This does not recompute tags, access key material, test an implementation, or validate an authentication result.

### Supplier, incident, and retirement package

- **Request and owner:** Supplier-management, security, and records owners provide library/supplier provenance, support or vulnerability notices, incident and exception references, migration/retirement decisions, review minutes, and retention locations.
- **Validate and limit:** Sample one supplier notice, exception, or retirement decision through source provenance, accountable review, approved action, and next review. This supports lifecycle accountability; it cannot establish supplier security, algorithm assurance, or compliance.

## Failure branches and decisions

If the **Release and operational-observability package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile uses, owners, dependencies, interfaces, and suppliers under the operating plan; review authentication failures, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without selecting an authentication mode or parameters, accessing keying material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Protected-message use package**, **Release and operational-observability package**, **Supplier, incident, and retirement package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
