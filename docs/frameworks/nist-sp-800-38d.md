# NIST SP 800-38D GCM and GMAC engagement guide

## Source and applicability

> Original operational guidance, not NIST GCM or GMAC specifications, a cryptographic design, an approval, or a compliance claim. Confirm current material through [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-38D](https://csrc.nist.gov/pubs/sp/800/38/d/final), published November 2007. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**GCM/GMAC nonce and authentication workpaper.** Review GCM or GMAC configuration, IV allocation, invocation limits and tag verification in the scoped deployment. Require evidence that multi-instance operation and restores preserve the design assumption.

Review IV construction and uniqueness across all devices sharing the key. Check a recovery or rollover record and document the application's treatment of authentication failure before relying on the deployment. [Source for this check](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope uses of GCM authenticated encryption and GMAC message authentication. Connect each use case to an approved purpose and scope, protected data and associated-data context, implementation and configuration decisions, key-management and input-handling dependencies, interfaces, access, logging, validation, supplier dependencies, changes, incidents, transition planning, and retirement. A configuration extract, implementation record, vendor statement, test result, or audit log is evidence to assess; none alone proves suitable mode selection, correct implementation, protected keying material, approved use, confidentiality or integrity, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and data owners, key-management operations where relevant, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped use inventories, approved design and configuration decisions, data-flow and dependency records, implementation and test baselines, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select an authenticated-encryption or authentication mode or parameters, access protected material, change configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **GCM/GMAC purpose and integration package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### GCM/GMAC purpose and integration package

- **Request and owner:** Application and cryptography owners provide an inventory distinguishing declared GCM and GMAC uses, approved purpose and data/message-flow references, caller/receiver or service-interface references, library/version identifiers, key-management dependencies, and named owners.
- **Validate and limit:** Trace one declared use from purpose through the identified application or service integration to its library/version, key-management interface, and accountable owner. This evaluates supplied provenance; it cannot establish confidentiality, integrity, correct implementation, or appropriate mode selection.

### Change and operational-evidence package

- **Request and owner:** Platform and application owners provide approved change tickets, build/release/deployment identities, configuration references identifying the declared integration, protected configuration-access records, and non-secret authentication/decryption error or incident summaries.
- **Validate and limit:** Link a selected release to its approved change, deployment record, integration/configuration reference, owner, and operational record; identify unavailable evidence. This does not process protected data, access keys, conduct cryptographic testing, validate nonces or tags, or establish secure operation.

### Supplier, exception, and transition package

- **Request and owner:** Security, supplier-management, and records owners provide component/vendor provenance, support or vulnerability notices, exception/incident records, transition and retirement decisions, review minutes, and evidence-retention references.
- **Validate and limit:** Sample one component, exception, or transition event through provenance, accountable challenge/review, decision, action, and next-review date. This supports responsible oversight; it cannot certify supplier controls, validate the module, or accept risk.

## Failure branches and decisions

If the **Change and operational-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile uses, owners, dependencies, interfaces, and suppliers under the operating plan; review authentication or decryption failures, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without selecting a mode or parameters, accessing keying material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **GCM/GMAC purpose and integration package**, **Change and operational-evidence package**, **Supplier, exception, and transition package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
