# NIST SP 800-56C Revision 2 key-derivation engagement guide

## Source and applicability

> Original operational guidance, not NIST key-derivation content, a cryptographic design, an authorization, or a compliance claim. Confirm current material through [NIST SP 800-56C Revision 2](https://csrc.nist.gov/pubs/sp/800/56/c/r2/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-56C Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/c/r2/final), published August 2020. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Key derivation after establishment workpaper.** Trace shared-secret processing through the chosen derivation method and application key use. Verify the specified context and parameters from approved artifacts without handling secret material.

Identify the specific one-step or two-step key-derivation procedure and the context inputs. Verify that participants derive the intended keying material for the same purpose without exposing secrets in the assessment. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Cr2.pdf)

## Engagement focus

Operate a controlled engagement for key-derivation capabilities used after in-scope key establishment. Connect the documented purpose and scope of each capability to approved design decisions, established-secret dependencies, implementation and parameter dependencies, consuming systems, interfaces, access, logging, test evidence, supplier dependencies, change control, incidents, transition planning, and retirement. A configuration extract, source or build record, supplier statement, test result, or audit log is evidence to assess; none alone proves appropriate derivation, protected secret material, correct implementation, approved use, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, identity, application and data owners, key-management operations, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scope and capability inventories, approved design and parameter decisions, dependency and interface records, implementation and configuration baselines, test and monitoring evidence, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select a derivation method or parameters, derive or access protected material, change cryptographic configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Derivation purpose and established-secret dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Derivation purpose and established-secret dependency package

- **Request and owner:** Cryptography, application, and key-management owners provide an inventory of declared derivation capabilities, approved purpose references, consuming-system and interface identifiers, library/provider versions, upstream established-secret and downstream key-use dependency references, and named owners.
- **Validate and limit:** Trace one declared capability from purpose through the consuming integration to its library/provider, declared upstream/downstream dependencies, and accountable owner. This checks traceability of supplied records; it cannot access a secret, derive a key, establish secret provenance, determine method correctness, or establish appropriate parameter selection.

### Implementation, release, and operational-event package

- **Request and owner:** Platform and application owners provide approved design/change records, build/release/deployment identities, non-secret configuration references for the declared integration, protected administrative-access records, and non-secret derivation-related error or incident summaries.
- **Validate and limit:** Link a selected implementation or release to its approved change, deployed identity, configuration reference, owner, and available operational record. This does not access secret material, invoke derivation functions, execute cryptographic tests, validate derived output, or establish secure operation.

### Component, exception, and transition package

- **Request and owner:** Security, supplier-management, and records owners provide component/provider provenance, support or vulnerability notices, exception and incident records, transition/retirement decisions, review minutes, and evidence-retention locations.
- **Validate and limit:** Sample one component, exception, incident, or transition event through provenance, accountable review, recorded action, and next-review date. This supports lifecycle accountability; it cannot validate a component, establish secret protection, prove absence of vulnerabilities, or make a compliance conclusion.

## Failure branches and decisions

If the **Implementation, release, and operational-event package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile capabilities, owners, dependencies, integrations, and suppliers under the operating plan; review derivation-related alerts, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without deriving or accessing protected material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Derivation purpose and established-secret dependency package**, **Implementation, release, and operational-event package**, **Component, exception, and transition package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
