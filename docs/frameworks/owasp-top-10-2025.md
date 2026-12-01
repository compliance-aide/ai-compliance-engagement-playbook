# OWASP Top 10:2025 — engagement guide

## Source and applicability

> Original operational guidance, not OWASP content or a security attestation. Check the [OWASP Top 10 project](https://owasp.org/Top10/) for the current authorized edition.

OWASP describes the 2025 Top 10 as an awareness document. Convert selected risks into explicit engineering or verification work without treating category coverage as a product assessment. [OWASP 2025 release](https://top10.owasp.org/)

## Ordered workflow

**Risk awareness and prioritization.** Map the application’s exposure and incident history to the relevant awareness categories, then turn priorities into specific verification objectives. Keep a separate coverage register for untested application behavior.

### Translate awareness categories into verifiable work

Identify a category relevant to a named application and the risk decision it informs. Use a verification standard such as ASVS to define the applicable acceptance criteria and evidence, and retain important application risks beyond the Top 10. A category count alone cannot close a verification objective. [Source for this decision](https://top10.owasp.org/2025/0x03_2025-Establishing_a_Modern_Application_Security_Program/)

## Engagement focus

Inventory in-scope web applications, APIs, releases, and owners. Use an authorized edition to set a risk-led testing and remediation plan, while preserving design, release, configuration, test, and exception evidence. Perform post-release checks and refresh priorities from meaningful findings.

## Roles

Application owners remediate and preserve evidence. Independent reviewers sample evidence and challenge closure quality. AI can correlate code, configuration, and signal evidence and draft test questions; it cannot run destructive tests, assert security, accept risk, or replace penetration testing.

## Before starting

Agree the population, review period and custodians for **Application, API, release, and exposure boundary**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Application, API, release, and exposure boundary

- **Request and owner:** Request the in-scope application/API inventory, internet and internal exposure record, release calendar, architecture/data-flow summary, accountable owner register, and risk-acceptance boundary from application, engineering, security, and product owners.
- **Validate and limit:** With approved read-only, least-privilege access, trace a selected application and release to the approved scope, owner, versioned deployment provenance, exposure classification, and exception history; use sanitized/redacted exports and never ingest credentials, secrets, or customer payloads. This establishes a reviewable population; it cannot prove discovery of every endpoint or vulnerability.

### Secure delivery, verification, and remediation evidence

- **Request and owner:** Request code-review and build provenance, dependency/configuration records, authorized test plans and sanitized results, defect tickets, remediation and retest records, and release approvals from engineering, security-testing, and release owners.
- **Validate and limit:** With approved read-only access, trace a selected finding or release to the relevant versioned build, immutable or otherwise preserved test-result reference, accountable disposition, corrective action, and retest where applicable; use only sanitized/redacted artifacts and never ingest credentials, secrets, or customer payloads. This supports evidence that a process occurred; it cannot certify absence of exploitable weaknesses or replace authorized testing.

### Exception, incident, and annual risk-review record

- **Request and owner:** Request exception and risk-acceptance records, incident/post-release records, detection and response handoffs, overdue-remediation log, management risk review, and edition/source-change watch from security, legal, engineering, and leadership owners.
- **Validate and limit:** With approved read-only access, trace a selected exception or incident to dated facts, a named human decision, preserved evidence reference, compensating-action evidence, and closure/review date; use redacted material and never ingest credentials, secrets, or customer payloads. This supports governance traceability; it cannot determine regulatory reportability, legal liability, or secure operation.

## Failure branches and decisions

If the **Secure delivery, verification, and remediation evidence** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Track releases as they occur, prioritize unresolved risks and revisit the scope after material application changes.

## Completion and handoff

Return the indexed workpapers for **Application, API, release, and exposure boundary**, **Secure delivery, verification, and remediation evidence**, **Exception, incident, and annual risk-review record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
