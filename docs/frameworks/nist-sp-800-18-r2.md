# NIST SP 800-18 Revision 2 system-planning engagement guide

## Source and applicability

> Original operational guidance, not NIST text, an authorization decision, a control determination, or a compliance claim. Confirm current material through [NIST SP 800-18 Revision 2](https://csrc.nist.gov/pubs/sp/800/18/r2/final).

Publisher record checked December 1, 2026. [NIST SP 800-18 Rev. 2](https://csrc.nist.gov/pubs/sp/800/18/r2/final), published June 2026.

## Ordered workflow

### Engagement work order

**Coordinated system plans and revision log.** Reconcile security, privacy and C-SCRM plan boundaries to deployed components, data flows, service providers and control owners. Locate and resolve one discrepancy before authorizing a plan update.

Reconcile the system security, privacy and supply-chain risk management plans. Verify that each names the same boundary and that shared or inherited implementations can be followed to the responsible provider. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-18r2.pdf)

## Engagement focus

Maintain an accountable system-plan record that connects each in-scope system’s purpose, ownership, authorization boundary, information and service dependencies, security, privacy, and supply-chain planning context, implemented and planned safeguards, evidence locations, exceptions, decisions, approvals, change history, and next review date. Use the record to make planning assumptions inspectable: distinguish a current fact, planned action, unresolved question, and accepted exception. Keep a named source and date for material statements so reviewers can test the record without treating it as self-proving.

## Roles

System owners, information owners, security, privacy, supply-chain, architecture, operations, legal, records, and risk owners retain accountable decisions. Plan custodians coordinate updates; evidence owners attest to record availability and currency; designated authorities make authorization and risk decisions; and auditors evaluate the record in their independent role. Independent reviewers sample a system from scope through dependencies, implementation evidence, planned work, exception status, approvals, and material changes, challenging unsupported statements, stale links, unclear boundaries, and inconsistencies between plans and operating evidence.

AI may organize authorized plan metadata, detect missing ownership or review fields, compare an approved plan against an evidence register, draft questions, and prepare non-authoritative workpapers. AI cannot determine a system boundary, select or allocate safeguards, approve a plan, authorize operation or use, accept risk, attest that implementation is current, alter systems or records, or claim compliance.

## Before starting

Agree the population, review period and custodians for **System context and boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### System context and boundary package

- **Request and owner:** System, information, architecture, security, privacy, and supply-chain owners provide approved system purpose, boundary statement, information types, users, interfaces, dependencies, data flows, owner assignments, and material assumptions.
- **Validate and limit:** Trace a selected planned boundary statement to its accountable owner, dependency/data-flow evidence, date, and unresolved assumptions. This cannot determine the boundary, authorize operation, or prove that every dependency is complete.

### Safeguard, evidence, and planned-work package

- **Request and owner:** Security, privacy, operations, and system owners provide implemented/planned safeguard statements, evidence-register links, assessment references, planned milestones, resource/dependency assumptions, and evidence-owner attestations.
- **Validate and limit:** Sample a plan statement to its evidence location or clearly labeled planned work, accountable owner, date, and limitation. This assesses whether claims are distinguishable and traceable; it cannot validate implementation or allocate safeguards.

### Decision, exception, and independent-readiness package

- **Request and owner:** Risk, designated-authority, legal/records, system, and independent-review owners provide decision records, exceptions, risk dispositions, approvals, change history, remediation plans, scheduled review workpapers, and follow-up evidence.
- **Validate and limit:** Trace a selected exception or material change to source plan impact, named human authority, limitation, approval/decision date, remediation or review date, and independent challenge. This cannot accept risk, authorize use, attest, or close an exception.

## Failure branches and decisions

If the **Safeguard, evidence, and planned-work package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reassess the plan before material mission, data, architecture, supplier, control, privacy, incident, or authorization changes; review update status routinely and conduct an independent readiness review.

## Completion and handoff

Return the indexed workpapers for **System context and boundary package**, **Safeguard, evidence, and planned-work package**, **Decision, exception, and independent-readiness package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
