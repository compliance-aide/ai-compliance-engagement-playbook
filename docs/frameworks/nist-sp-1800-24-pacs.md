# NIST SP 1800-24 PACS cybersecurity engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, a clinical-safety determination, a HIPAA conclusion, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-24](https://csrc.nist.gov/pubs/sp/1800/24/final) and the healthcare organization’s approved clinical, security, privacy, legal, safety, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-24](https://csrc.nist.gov/pubs/sp/1800/24/final), published December 2020.

## Ordered workflow

### Engagement work order

**PACS data-flow and clinical continuity record.** Trace a representative imaging study through modality, PACS, archive and clinical access paths. Validate access records, emergency availability and downtime recovery with clinical owners.

Check which imaging dependencies must operate during clinical downtime and who restores them. Ask clinical staff to verify both retrieval of a prior image and access by the intended clinician in a recovery exercise. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-24.pdf)

## Engagement focus

Manage a year-round cybersecurity engagement for picture archiving and communication systems and their connected imaging ecosystem. Connect clinical workflows, patient-image data, PACS components, image modalities, archives, cloud or vendor services, identities, interfaces, data flows, access, configuration, monitoring, continuity dependencies, incidents, and evidence. Treat a reference architecture, scan result, log, or vendor statement as assessment input—not proof of safe clinical operation, adequate privacy protection, or compliance.

Preserve the rationale behind decisions affecting confidentiality, integrity, availability, usability, and clinical performance. Make critical care, patient-safety, operational downtime, emergency access, and vendor support constraints visible. Responsible clinical, safety, privacy, security, and technical leaders must decide whether a proposed change, exception, or response action is appropriate.

## Roles

Clinical leadership, radiology, imaging operations, biomedical engineering, IT, security, privacy, identity, vendor management, legal, safety, incident-response, continuity, and records owners establish scope and make accountable decisions. Operators maintain asset and interface inventories, approved configurations, access evidence, vendor materials, monitoring records, vulnerability and change actions, downtime or recovery tests, incidents, exceptions, and review history.

Independent reviewers sample an imaging-data path from clinical purpose through access and configuration evidence, vendor responsibility, continuity evidence, and leadership review, testing traceability. Auditors evaluate supplied evidence without changing clinical systems, authorizing access, deciding patient safety, making privacy or legal conclusions, accepting risk, or issuing an attestation. AI may organize supplied records, flag stale evidence or missing owners, draft workpapers, and prepare review questions. AI cannot alter PACS or clinical settings, grant access, decide care or safety, approve exceptions, make legal conclusions, or attest to conformance.

## Before starting

Agree the population, review period and custodians for **PACS ecosystem and clinical-boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### PACS ecosystem and clinical-boundary package

- **Request and owner:** Radiology, imaging operations, biomedical engineering, IT, security, privacy, and vendor owners provide component/modality/archive inventory, clinical workflow and interface map, owner records, data-flow references, and vendor responsibility assumptions.
- **Validate and limit:** Trace one selected image-data path from clinical purpose through identified components, interface, owner, and vendor boundary. This tests supplied traceability; it cannot determine clinical safety, privacy compliance, or data-flow completeness.

### Access, configuration, and continuity package

- **Request and owner:** PACS, identity, security, biomedical, and continuity owners provide approved configuration/access baselines, change records, access-review evidence, monitoring summaries, downtime or recovery exercise records, and identified limitations.
- **Validate and limit:** Sample one component or workflow path through its access/configuration record, approved change, and continuity evidence. This cannot alter clinical systems, authorize access, or prove patient-safe recovery.

### Vendor, exception, and corrective-action package

- **Request and owner:** Vendor management, security, clinical, privacy, safety, legal, risk, and independent-review owners provide support commitments, vulnerability/incident follow-up, exceptions, compensating measures, corrective actions, and leadership-review records.
- **Validate and limit:** Trace one vendor issue, exception, or corrective action to human authority, stated limitation, target date, and follow-up evidence. This supports governance observation; it cannot approve a supplier or accept clinical or privacy risk.

## Failure branches and decisions

If the **Access, configuration, and continuity package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile material components, interfaces, owners, and vendors on the agreed schedule; review safety-relevant changes promptly; exercise downtime or recovery scenarios under the approved exercise plan; and conduct a governance review.

## Completion and handoff

Return the indexed workpapers for **PACS ecosystem and clinical-boundary package**, **Access, configuration, and continuity package**, **Vendor, exception, and corrective-action package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
