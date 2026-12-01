# NIST SP 800-38A block-cipher-mode engagement guide

## Source and applicability

> Original operational guidance, not NIST mode specifications, a cryptographic design, an approval, or a compliance claim. Confirm current material through [NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final), published December 2001. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Block-cipher-mode usage review.** Identify where a confidentiality-only mode is used. Reconcile mode, implementation and initialization assumptions with the design, and identify independent integrity protection where the claim requires it.

Verify the selected mode's own initialization or counter requirements and any independent integrity protection. A test that AES itself works cannot resolve whether the application used the mode correctly. [Source for this check](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38a.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope uses of block-cipher modes that provide confidentiality. Connect each use case to an approved purpose and scope, data and system context, implementation and configuration decisions, initialization and input-handling dependencies, key-management interfaces, access, logging, validation, supplier dependencies, changes, incidents, transition planning, and retirement. A configuration extract, source or build record, vendor statement, test result, or audit log is evidence to assess; none alone proves suitable mode selection, correct implementation, protected keying material, approved use, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and data owners, key-management operations where relevant, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped use inventories, approved design and configuration decisions, data-flow and dependency records, implementation and test baselines, access and audit records, supplier materials, exception and incident records, transition decisions, and retirement evidence.

AI may organize supplied inventory, design, implementation, test, supplier, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select a cryptographic mode or its parameters, access protected material, change configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Confidentiality-use and dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Confidentiality-use and dependency package

- **Request and owner:** Cryptography and application owners provide an in-scope use inventory, approved purpose and data-flow references, calling-service and cryptographic-library/version references, key-management dependency identifiers, and named technical owners.
- **Validate and limit:** Trace a selected declared use from business purpose through the application/service reference to its named library, key-management interface, and owner. This checks traceability of supplied records; it cannot determine whether the mode choice, key handling, or implementation is correct or suitable.

### Deployment and input-handling evidence package

- **Request and owner:** Platform and application owners provide approved build/deployment identifiers, configuration references that identify the declared mode use, protected configuration-access records, release/change tickets, and non-secret operational telemetry or error summaries relevant to the integration.
- **Validate and limit:** Link one released implementation reference to its approved change, deployment identity, configuration reference, and current owner, recording inaccessible or absent evidence. This does not inspect secret material, execute cryptographic tests, validate input handling, or establish secure operation.

### Lifecycle, supplier, and exception package

- **Request and owner:** Security, supplier-management, and records owners provide supplier/library provenance statements, support and vulnerability notices, exception and incident references, transition/retirement plans, review minutes, and evidence-retention locations.
- **Validate and limit:** Sample a supplier or lifecycle event through provenance, owner review, decision record, corrective action, and next-review date. This establishes an accountable evidence trail, not supplier assurance, vulnerability absence, or compliance.

## Failure branches and decisions

If the **Deployment and input-handling evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile uses, owners, dependencies, interfaces, and suppliers under the operating plan; review cryptographic alerts, implementation changes, exceptions, incidents, transition needs, and unresolved risks on the agreed schedule; and complete a management review after material cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples purpose-to-implementation-to-operation-to-review traceability; auditors test supplied evidence without selecting a mode, accessing keying material, changing configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Confidentiality-use and dependency package**, **Deployment and input-handling evidence package**, **Lifecycle, supplier, and exception package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
