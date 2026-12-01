# UNECE R156 — vehicle software-update engagement guide

## Source and applicability

> Original operational guidance, not type approval or release approval. Check the [UNECE regulation source](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update).

## Ordered workflow

**Software update type approval.** Separate the software update management system from the individual vehicle type. Trace one update through eligibility, version identification, safety review, delivery evidence and approval records.

### Trace a software update to type-approval impact

Link the affected vehicle type, software configuration and RXSWIN where applicable to the approved update. Verify compatibility, the assessment of effects on approved characteristics, conditions for safe installation or recovery, and the route to the approval authority if needed. Retain the SUMS decision and vehicle-specific installation evidence separately. [Source for this decision](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update)

## Engagement focus

Maintain update-capable types, market scope, update decisions, validation, deployment, rollback, version identification, and post-release evidence.

## Roles

Humans approve releases and submissions; independent reviewers perform evidence retrieval tests. AI correlates version/release records, but cannot approve releases or make filings.

## Before starting

Agree the population, review period and custodians for **Update-capable type and software-identity package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Update-capable type and software-identity package

- **Request and owner:** Vehicle program, software release, configuration management, homologation, and supplier owners provide vehicle-type and market records, update-capable component inventory, software/version identifiers, component ownership, supplier boundaries, and approved configuration-baseline references.
- **Validate and limit:** Trace one software item from vehicle/component boundary through version identity, accountable owner, supplier relation, and approved baseline reference. This supports identification traceability; it cannot verify installed state, applicability, or type-approval scope.

### Update decision, validation, and release package

- **Request and owner:** Product, engineering, quality, cybersecurity, safety, and release owners provide update rationale, impact/risk decision records, build and validation references, approval gates, deployment/rollback plan, release notes, exception decisions, and supplier assurance links.
- **Validate and limit:** Trace a selected update from approved rationale and affected baseline through validation/reference records, authorized release decision, deployment/rollback preparation, and exception or remediation status. This cannot prove update safety, security, technical correctness, or authorize release.

### Deployment, post-release, and approval-readiness package

- **Request and owner:** Operations, support, quality, incident response, homologation, legal, and records owners provide controlled deployment records, success/failure/rollback telemetry summaries, field reports, issue triage, corrective actions, external-communication authority, evidence index, and retention decisions.
- **Validate and limit:** Trace a selected deployment or post-release event to targeted version/type, authorized owner, monitored result, escalation, corrective action, and closure/review record. This supports evidence retrieval; it cannot establish fleet-wide installation, safety, update effectiveness, or reporting duty.

## Failure branches and decisions

If the **Update decision, validation, and release package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile the affected records at the interval in the approved programme and before a consequential approval decision.

## Completion and handoff

Return the indexed workpapers for **Update-capable type and software-identity package**, **Update decision, validation, and release package**, **Deployment, post-release, and approval-readiness package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
