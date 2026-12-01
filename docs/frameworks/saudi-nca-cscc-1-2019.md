# Saudi NCA CSCC-1:2019 critical-systems cybersecurity engagement guide

## Source and applicability

Authority-issued English document corroborates the 2019 critical-systems supplement. [NCA critical systems controls](https://cdn.nca.gov.sa/ar/cscc-en.pdf)

> Original operational guidance, not NCA control text, an assessment, operational instruction, or a compliance claim. Confirm the current program through the [NCA Critical Systems Cybersecurity Controls page](https://nca.gov.sa/en/regulatory-documents/controls-list/cscc/).

## Ordered workflow

**Critical-systems security assessment.** Confirm the formal critical-system designation and relationship to ECC. Trace an additional safeguard from the critical service into a tested recovery or access-control record.

### Determine which systems receive the critical-system overlay

Use the regulator’s criticality criteria and the organization’s approved classification to justify included and excluded systems. Map CSCC additions to the ECC baseline and the actual critical service, then obtain operational evidence for a dependency that crosses the boundary. Refer uncertain classifications to the designated authority. [Source for this decision](https://cdn.nca.gov.sa/ar/cscc-en.pdf)

## Engagement focus

Maintain a critical-system engagement record: authoritative system scope, service and process dependencies, accountable operational and safety owners, privileged-access evidence, configuration and change history, detection and incident evidence, resilience and recovery proof, supplier support, and remediation decisions. Treat criticality and any relationship with general NCA controls as accountable human scope decisions, not an inference an AI can make from asset labels.

## Roles

Critical-system sponsors and operational owners define service obligations and authorize consequential actions; cybersecurity teams retain monitoring and assurance evidence; engineering maintains change and recovery records; safety, legal, and risk functions challenge material decisions; independent reviewers test evidence traceability. AI may organize approved records, compare versions, identify incomplete provenance, and draft review questions, but cannot designate critical systems, operate systems, authorize access or change, make safety decisions, score an assessment, submit to NCA, or claim compliance.

## Before starting

Agree the population, review period and custodians for **Critical-system designation, service, and safety-boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Critical-system designation, service, and safety-boundary package

- **Request and owner:** Obtain the human-approved critical-system scope or open designation questions, service/process dependency inventory, operational and safety owners, system boundary, consequence context, supplier/support relationships, and legal/regulatory applicability record from critical-system sponsors, operations, safety, cybersecurity, and legal owners. State the in-scope system population and excluded boundaries before review.
- **Validate and limit:** Trace a selected system to its sponsor, operational service obligation, boundary and dependency record, safety/operational owner, and authorized designation or escalation record. Use summarized metadata where detailed engineering evidence is restricted. This supports accountable scope provenance; it cannot designate a system as critical, establish safety, settle regulatory scope, or show complete population coverage.

### Privileged operation, engineering-change, and detection package

- **Request and owner:** Obtain authorized privileged-access approvals/reviews, configuration and engineering-change references, segregation or operational-authorization records, monitoring/detection and test references, incident records, and exception evidence from operations, engineering, cybersecurity, and system owners. Set restricted-access and safe-observation constraints before viewing production evidence.
- **Validate and limit:** Select a material access, change, or event and inspect the evidence chain from accountable approval through time-bounded operational record, monitoring/detection reference, exception or incident handling, and remediation/retest. Do not execute commands or modify a critical system. This supports traceability of claimed governance; it cannot prove safe operation, detection coverage, absence of compromise, or CSCC conformance.

### Resilience, supplier support, and accountable-remediation package

- **Request and owner:** Obtain resilience/recovery plan and exercise references, supplier support and maintenance responsibility records, incident coordination records, risk and exception decisions, independent-review observations, corrective actions, retest evidence, and management-review minutes from engineering, operations, suppliers, cybersecurity, safety, and leadership.
- **Validate and limit:** Trace a selected recovery exercise, supplier dependency, or material finding to the relevant system boundary, accountable owner, approved decision, exercise or response evidence, corrective action, and retest or documented closure rationale. Preserve unresolved safety, supplier, and timing limitations. This supports a reviewable resilience trail; it cannot demonstrate recovery under real conditions, supplier performance, safety assurance, or regulatory compliance.

## Failure branches and decisions

If the **Privileged operation, engineering-change, and detection package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review whenever system, service, supplier, or incident risk materially changes and complete an accountable scheduled review.

## Completion and handoff

Return the indexed workpapers for **Critical-system designation, service, and safety-boundary package**, **Privileged operation, engineering-change, and detection package**, **Resilience, supplier support, and accountable-remediation package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
