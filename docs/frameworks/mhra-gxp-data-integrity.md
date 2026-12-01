# MHRA GxP data-integrity engagement guide

## Source and applicability

> Original operational guidance, not MHRA guidance or an investigation conclusion. Consult the [MHRA data-integrity guidance](https://www.gov.uk/government/publications/guidance-on-gxp-data-integrity).

## Ordered workflow

**Regulated record lifecycle.** Follow a critical result from first capture and metadata through processing, review and archive. Compare a corrected value with its audit trail and the released decision.

### Reconstruct a result from its original record

Ask an independent reviewer to recreate a reported result from the contemporaneous source, metadata, processing history and audit trail. Compare a static export with the original dynamic record or validated true copy. Verify that the retained form preserves the information required for reconstruction over the retention period and that an archive can actually be read. [Source for this decision](https://www.gov.uk/government/publications/guidance-on-gxp-data-integrity)

## Engagement focus

Maintain GxP data lifecycle, outsourced flows, criticality, lineage, anomalous changes, training, investigations, CAPA, provenance, and closure evidence.

## Roles

Humans approve investigations and CAPA closure; independent reviewers use frozen sample ledgers. AI finds anomalies and gaps, but cannot accept risk or reach conclusions.

## Before starting

Agree the population, review period and custodians for **GxP process, critical-data, and lifecycle boundary**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### GxP process, critical-data, and lifecycle boundary

- **Request and owner:** Approved process/system inventory, intended-use and data-flow descriptions, critical-data/process rationale, lifecycle/retention boundary, supplier-hosted component record, and named quality, system, process, and data owners. Cover each approved site, product/process, and computerized or hybrid record system in the engagement boundary.
- **Validate and limit:** Trace selected critical data from creation through processing, review, retention, and retrieval to identified accountable owners and the approved lifecycle description. Use sanitized metadata and controlled access. This can support an accountable scope and lineage record; it cannot establish data integrity, GxP applicability, validation adequacy, or inspection readiness.

### Record provenance, access, and review trace

- **Request and owner:** Role/access approvals, audit-trail availability and review references, contemporaneous-record review records, controlled procedure/training references, backup/restore or archive evidence, and deviation/exception records from system owners, quality, IT, and process owners. Bound samples to the frozen population and period selected by the human reviewer.
- **Validate and limit:** Reperform a read-only trace for selected records from source entry through attributable review, relevant change history, and retention/retrieval evidence. Do not alter production GxP data or expose regulated/patient/personal data. This supports traceability for the sample; it cannot prove completeness, accuracy, contemporaneity, or effectiveness across all records.

### Deviation, investigation, CAPA, and supplier oversight

- **Request and owner:** Sanitized deviation/incident register, investigation and impact-assessment references, CAPA/change-control linkage, effectiveness-check record, supplier quality/oversight evidence, and closure approvals owned by quality, regulatory, system, and supplier-management leaders. Cover all material events in the defined period.
- **Validate and limit:** Trace selected events to detection, preservation, investigation ownership, impact decision, corrective/preventive action, supplier coordination where applicable, and human closure. Preserve privileged and regulated content outside the public repository. This can support a controlled event history; it cannot conclude root cause, product impact, reportability, or CAPA effectiveness.

## Failure branches and decisions

If the **Record provenance, access, and review trace** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

The engagement owner sets review dates from the risks, changes and commitments in scope.

## Completion and handoff

Return the indexed workpapers for **GxP process, critical-data, and lifecycle boundary**, **Record provenance, access, and review trace**, **Deviation, investigation, CAPA, and supplier oversight**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
