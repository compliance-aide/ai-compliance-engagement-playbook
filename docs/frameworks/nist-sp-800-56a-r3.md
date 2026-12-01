# NIST SP 800-56A Revision 3 key-establishment engagement guide

## Source and applicability

> Original operational guidance, not NIST key-establishment content, a protocol design, a cryptographic approval, or a compliance claim. Confirm current material through [NIST SP 800-56A Revision 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-56A Rev. 3](https://csrc.nist.gov/pubs/sp/800/56/a/r3/final), published April 2018.

## Ordered workflow

### Engagement work order

**Discrete-log key-establishment review.** Identify the discrete-logarithm key establishment scheme, group, key validation and confirmation responsibilities. Reconcile the chosen implementation with protocol and interoperable test evidence.

Check the selected discrete-log scheme, assurance of key validity, claimed security strength and any key-confirmation requirements. A successful shared-secret test alone leaves peer authentication and parameter assurance unresolved. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf)

## Engagement focus

Operate a controlled engagement for in-scope pair-wise key-establishment services using discrete-logarithm cryptography. Connect documented protocol purpose and scope to approved design decisions, participating systems and identities, parameter and implementation dependencies, key-confirmation and derivation dependencies, interfaces, access, logging, test evidence, supplier dependencies, change control, incidents, transition planning, and retirement. A protocol configuration, source or build record, supplier statement, test result, or audit log is evidence to assess; none alone proves a correctly implemented protocol, authenticated peer, protected keying material, approved use, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, identity, application and data owners, key-management operations, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scope and protocol inventories, approved design and parameter decisions, participant and interface records, implementation and configuration baselines, test and monitoring evidence, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select a protocol or parameters, establish or access keys, change cryptographic configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Service, participant, and protocol-dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Service, participant, and protocol-dependency package

- **Request and owner:** Cryptography, identity, and application owners provide an inventory of declared pair-wise key-establishment services, approved purpose references, participating system/identity and interface identifiers, protocol/library/provider versions, key-confirmation and key-derivation dependency references, and named owners.
- **Validate and limit:** Trace one declared service from purpose through identified participants and integration to its library/provider, confirmation/derivation dependencies, and accountable owner. This assesses supplied provenance; it cannot authenticate a peer, establish a key, determine protocol correctness, or establish appropriate parameter selection.

### Implementation, release, and operational-event package

- **Request and owner:** Platform and application owners provide approved design/change records, build/release/deployment identities, non-secret configuration references for the declared integration, protected administrative-access records, and non-secret protocol failure or incident summaries.
- **Validate and limit:** Link a selected implementation or release to its approved change, deployed identity, configuration reference, owner, and available operational record. This does not establish a key, use credentials, access protected material, run protocol tests, validate confirmation/derivation behavior, or establish secure operation.

### Component, exception, and transition package

- **Request and owner:** Security, supplier-management, and records owners provide component/provider provenance, support or vulnerability notices, exception and incident records, transition/retirement decisions, review minutes, and retention locations.
- **Validate and limit:** Sample one component, exception, incident, or transition record through provenance, accountable review, recorded action, and next-review date. This checks lifecycle accountability; it cannot certify a component, establish peer trust, prove absence of vulnerabilities, or make a compliance conclusion.

## Failure branches and decisions

If the **Implementation, release, and operational-event package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile services, owners, dependencies, integrations, and suppliers under the operating plan; review protocol alerts, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without establishing keys, accessing protected material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Service, participant, and protocol-dependency package**, **Implementation, release, and operational-event package**, **Component, exception, and transition package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
