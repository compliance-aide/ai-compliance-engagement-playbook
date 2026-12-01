# NIST SP 800-57 Part 3 Revision 1 application-specific key-management engagement guide

## Source and applicability

> Original operational guidance, not NIST key-management content, an application configuration, a procurement decision, an approval, or a compliance claim. Confirm current material through [NIST SP 800-57 Part 3 Revision 1](https://csrc.nist.gov/pubs/sp/800/57/pt3/r1/final) and the organization’s approved cryptography, security, architecture, legal, procurement, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-57 Part 3 Rev. 1](https://csrc.nist.gov/pubs/sp/800/57/pt3/r1/final), published January 2015. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Application-specific key-management profile.** Choose the protected application and map its protocol-specific key requirements. Compare issuer, relying party, renewal, revocation and recovery settings with operating evidence.

Choose the section applicable to the actual protocol or application. Reconcile certificate or key lifecycle events with relying-party behavior and newer governing protocol requirements before accepting a legacy deployment. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57Pt3r1.pdf)

## Engagement focus

Operate a governed application-specific key-management engagement. Connect each in-scope application and protocol to approved purpose and scope, system and user responsibilities, implementation and configuration decisions, key and trust dependencies, interface and interoperability needs, access, logging, validation, supplier dependencies, changes, incidents, transition planning, and retirement. A configuration extract, application inventory, supplier statement, test result, or audit log is evidence to assess; none alone proves an application is securely configured, key material is protected, users made correct choices, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and data owners, system administrators, key-management and identity operations, procurement, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped application inventories, approved design and configuration decisions, ownership and end-user option records where relevant, key and interface dependency traceability, validation and monitoring evidence, access and audit records, supplier materials, exceptions, incidents, transition decisions, and retirement evidence.

AI may organize supplied application, configuration, ownership, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select application security settings, access or derive keys, change configuration, authorize procurement, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Application use, responsibility, and dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Application use, responsibility, and dependency package

- **Request and owner:** Application, cryptography, identity, and data owners provide an in-scope application/use inventory, approved purpose references, named system and user responsibilities where applicable, library/provider and interface identifiers, key-management dependency references, and accountable owners.
- **Validate and limit:** Trace one declared application use from purpose and owner through its relevant application/interface and key-management dependency record. This evaluates supplied provenance; it cannot determine whether an application choice, user option, protocol, or key treatment is correct or secure.

### Implementation, deployment, and transition package

- **Request and owner:** Application and platform owners provide approved design/change references, build/release/deployment identities, non-secret configuration references, protected administrative-access records, transition/retirement plans, and available non-secret operational issue summaries.
- **Validate and limit:** Link a selected release or transition record to its approved change, application identity, configuration reference, owner, and follow-up or review record. This does not access key material, change configuration, test application behavior, establish interoperability, or establish secure operation.

### Supplier, exception, and lifecycle-review package

- **Request and owner:** Security, supplier-management, and records owners provide application/provider provenance, support or vulnerability notices, exception and incident references, review minutes, corrective-action references, and retention locations.
- **Validate and limit:** Sample one supplier event, exception, incident, or retirement decision from source record through accountable review, action, and next-review date. This checks lifecycle accountability; it cannot certify a component, prove vulnerability absence, or make a compliance conclusion.

## Failure branches and decisions

If the **Implementation, deployment, and transition package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile applications, owners, user-facing options, dependencies, interfaces, and suppliers under the operating plan; review configuration changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material application, protocol, provider, cryptographic, threat, or publication changes. At the scheduled review, an independent reviewer samples application decision-to-configuration-to-operation-to-review traceability; auditors test supplied evidence without accessing keys, changing application configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Application use, responsibility, and dependency package**, **Implementation, deployment, and transition package**, **Supplier, exception, and lifecycle-review package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
