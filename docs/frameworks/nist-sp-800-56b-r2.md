# NIST SP 800-56B Revision 2 key-establishment engagement guide

## Source and applicability

> Original operational guidance, not NIST key-establishment content, a protocol design, a cryptographic approval, or a compliance claim. Confirm current material through [NIST SP 800-56B Revision 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-56B Rev. 2](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final), published March 2019. NIST’s publication note records reaffirmation in January 2026.

## Ordered workflow

### Engagement work order

**RSA key establishment assurance record.** Identify the actual integer-factorization-based key-establishment use, key owner and protocol profile. Separate the agreed scheme from unrelated RSA signing operations and examine interoperability evidence.

Distinguish key transport from agreement in the selected RSA-based scheme. Check the documentation of key validation, roles and confirmation for that exact use. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Br2.pdf)

## Engagement focus

Operate a controlled engagement for in-scope pair-wise key-establishment services using integer-factorization cryptography. Connect documented protocol purpose and scope to approved design decisions, participating systems and identities, key-agreement or transport dependencies, confirmation and derivation dependencies, interfaces, access, logging, test evidence, supplier dependencies, change control, incidents, transition planning, and retirement. A protocol configuration, source or build record, supplier statement, test result, or audit log is evidence to assess; none alone proves a correctly implemented protocol, authenticated peer, protected keying material, approved use, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, identity, application and data owners, key-management operations, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scope and protocol inventories, approved design and parameter decisions, participant and interface records, implementation and configuration baselines, test and monitoring evidence, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select a protocol or parameters, establish or access keys, change cryptographic configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Service, participant, and transport-dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Service, participant, and transport-dependency package

- **Request and owner:** Cryptography, identity, and application owners provide an inventory of declared pair-wise key-establishment services, approved purpose references, participating system/identity and interface identifiers, protocol/library/provider versions, key-agreement or key-transport and confirmation/derivation dependency references, and named owners.
- **Validate and limit:** Trace one declared service from purpose through identified participants and integration to its library/provider, declared agreement/transport and confirmation/derivation dependencies, and accountable owner. This evaluates supplied record linkage; it cannot establish a key, authenticate a participant, determine protocol correctness, or establish suitable parameter selection.

### Implementation, release, and operational-event package

- **Request and owner:** Platform and application owners provide approved design/change records, build/release/deployment identities, non-secret configuration references for the declared integration, protected administrative-access records, and non-secret protocol failure or incident summaries.
- **Validate and limit:** Link a selected implementation or release to its approved change, deployed identity, configuration reference, owner, and available operational record. This does not establish or transport keys, use credentials, access protected material, run cryptographic tests, validate protocol behavior, or establish secure operation.

### Component, exception, and transition package

- **Request and owner:** Security, supplier-management, and records owners provide component/provider provenance, support or vulnerability notices, exception and incident records, transition/retirement decisions, review minutes, and retention locations.
- **Validate and limit:** Sample one component, exception, incident, or transition record through provenance, accountable review, recorded action, and next-review date. This supports lifecycle evidence; it cannot certify a component, establish peer trust, prove key protection or vulnerability absence, or make a compliance conclusion.

## Failure branches and decisions

If the **Implementation, release, and operational-event package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile services, owners, dependencies, integrations, and suppliers under the operating plan; review protocol alerts, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without establishing keys, accessing protected material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Service, participant, and transport-dependency package**, **Implementation, release, and operational-event package**, **Component, exception, and transition package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
