# NIST SP 800-38E storage-device confidentiality engagement guide

## Source and applicability

> Original operational guidance, not NIST XTS-AES specifications, a cryptographic design, an approval, or a compliance claim. Confirm current material through [NIST SP 800-38E](https://csrc.nist.gov/pubs/sp/800/38/e/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-38E](https://csrc.nist.gov/pubs/sp/800/38/e/final), published January 2010. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Storage-confidentiality scope decision.** Identify each protected storage device and the XTS implementation. Check key management, storage encryption coverage and any independent integrity requirement for the actual use case.

Confirm XTS-AES is being assessed for storage confidentiality and record the storage data-unit assumptions. Require independent support for claims of integrity or transport protection. [Source for this check](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38e.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope storage-device confidentiality uses. Connect each use case to an approved purpose and scope, device and data context, implementation and configuration decisions, key-management dependencies, access and lifecycle controls, validation, supplier dependencies, changes, incidents, transition planning, and retirement. Explicitly document the security properties the use is intended to provide and those it is not intended to provide. A configuration extract, device inventory, vendor statement, test result, or audit log is evidence to assess; none alone proves suitable design, correct implementation, protected keying material, approved use, protected data, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, device and data owners, key-management operations where relevant, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped device and use inventories, approved design and configuration decisions, data-flow and dependency records, implementation and validation baselines, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select cryptographic modes or parameters, access protected material, change device configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Device scope and protection-intent package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Device scope and protection-intent package

- **Request and owner:** Device, platform, data, and cryptography owners provide an in-scope device/service inventory, approved usage and data-context references, device-to-owner mappings, implementation/provider identifiers, key-management dependency identifiers, and documented intended and non-intended protection properties.
- **Validate and limit:** Trace a selected device or storage service from inventory through owner, declared implementation/provider, data context, key-management dependency, and protection-intent statement. This assesses record linkage only; it cannot establish data protection, correct configuration, or whether the stated properties are achieved.

### Build, provisioning, and operational package

- **Request and owner:** Endpoint/platform owners provide approved build or provisioning records, deployment/configuration references that identify the declared storage protection integration, protected administrative-access records, change tickets, and non-secret operational/incident summaries.
- **Validate and limit:** Link one selected provisioning or configuration change to its approved record, device/service identity, declared implementation reference, owner, and available operational evidence. This does not access device secrets, alter a device, inspect media, validate configuration, or prove recovery or protection outcomes.

### Supplier, media lifecycle, and exception package

- **Request and owner:** Supplier-management, security, device-operations, and records owners provide vendor/component provenance, support notices, media custody/sanitization or disposition process references where applicable, exception/incident records, transition/retirement decisions, and review minutes.
- **Validate and limit:** Sample one supplier, media-lifecycle, exception, or retirement record through provenance, accountable owner review, approved action, and next-review date. This checks lifecycle accountability; it cannot verify sanitization, supplier assurance, encryption strength, or compliance.

## Failure branches and decisions

If the **Build, provisioning, and operational package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile devices, owners, dependencies, configurations, and suppliers under the operating plan; review cryptographic alerts, device or configuration changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, device, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without selecting a mode or parameters, accessing keying material, changing device configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Device scope and protection-intent package**, **Build, provisioning, and operational package**, **Supplier, media lifecycle, and exception package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
