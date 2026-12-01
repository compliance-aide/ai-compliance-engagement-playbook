# NIST SP 800-88 Revision 2 media-sanitization engagement guide

## Source and applicability

> Original operational guidance, not NIST sanitization content, a command to erase or destroy media, a disposal authorization, or a compliance claim. Confirm current material through [NIST SP 800-88 Revision 2](https://csrc.nist.gov/pubs/sp/800/88/r2/final) and the organization’s approved security, legal, privacy, records, environmental, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-88 Rev. 2](https://csrc.nist.gov/pubs/sp/800/88/r2/final), published September 2025.

## Ordered workflow

### Engagement work order

**Media sanitization decision and certificate.** For each retired media type, match data sensitivity and reuse/disposal destination to the chosen sanitization method. Independently review validation and inventory disposition before release.

Separate verification that sanitization ran from validation that the outcome is adequate for the data sensitivity and destination. Before release, document the method, both determinations and disposition or reprocessing on the certificate. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-88r2.pdf#page=33)

## Engagement focus

Operate a governed media-sanitization program for in-scope storage, devices, removable media, cloud or supplier media responsibilities, and disposition channels. Maintain traceability from asset and data sensitivity through custody, approved disposition decision, authorized technique, execution evidence, verification, certificate or record of completion, exceptions, supplier handoff, and retention. An asset ticket, erase log, destruction certificate, or vendor statement is evidence to assess; it does not prove the target data is unrecoverable, every copy was in scope, lawful retention obligations were met, or compliance.

## Roles

Assign accountable executive, security, asset management, data or system owners, privacy, legal, records-management, facilities or environmental management where relevant, procurement, supplier-management, IT operations, incident-response, and internal audit or independent review roles. Operators maintain media and asset inventories, data-sensitivity and retention references, custody records, approved sanitization and disposition decisions, execution and verification evidence, certificates, supplier-chain evidence, exceptions, incident records, and disposal metrics.

AI may organize supplied asset, custody, disposition, verification, and supplier evidence, identify missing ownership or overdue disposition, and draft workpapers for human review. AI cannot erase, cryptographically erase, destroy, release, ship, or dispose of media, lift a legal hold, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Media population, sensitivity, and disposition-authority package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Media population, sensitivity, and disposition-authority package

- **Request and owner:** Asset management, data/system, security, privacy, legal, records, procurement, facilities, and supplier owners provide media/asset inventories, ownership and custody records, data-sensitivity references, retention/hold status, disposition queue, approved decision authority, and supplier responsibility map.
- **Validate and limit:** Trace a selected asset or media item from inventory and custody through owner, data/retention reference, hold check, authorized disposition decision, and planned handoff. This can assess traceability; it cannot release a legal hold, determine retention law, or prove every copy is in scope.

### Authorized execution and verification package

- **Request and owner:** IT operations, authorized sanitization/disposal personnel, security, asset-management, and supplier owners provide approved work orders, method selection rationale, execution logs, chain-of-custody transfers, verifier records, failed-verification or incident records, and certificates where applicable.
- **Validate and limit:** Sample an item from approved decision through custody, recorded execution, verifier evidence, exception/failure record, and completion record. This can establish that stated artifacts exist and connect; it cannot operate media, authenticate every vendor statement, or prove unrecoverability.

### Supplier, exception, and assurance package

- **Request and owner:** Procurement, supplier-management, security, legal, records, risk, and independent-review owners provide supplier obligations, handoff/return records, service performance evidence, exceptions, corrective actions, management decisions, sampled-review workpapers, and remediation/retest evidence.
- **Validate and limit:** Trace a selected supplier handoff or exception to accountable parties, custody evidence, documented limitation, human decision, corrective action, and follow-up date. This cannot interpret a contract, accept residual risk, approve disposal, or certify a supplier process.

## Failure branches and decisions

If the **Authorized execution and verification package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile retiring assets, media, and supplier responsibilities under the operating plan; review incomplete dispositions, exceptions, verification failures, legal holds, supplier performance, and unresolved risks on the agreed schedule; and complete a management review after material technology, supplier, data-classification, retention, or regulatory changes. At the scheduled review, an independent reviewer samples assets from custody through approved disposition and verification evidence; auditors test the evidence trail without erasing or destroying media, releasing legal holds, approving disposal, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Media population, sensitivity, and disposition-authority package**, **Authorized execution and verification package**, **Supplier, exception, and assurance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
