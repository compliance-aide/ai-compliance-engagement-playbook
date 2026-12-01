# OWASP ASVS 5.0 — engagement guide

## Source and applicability

> Original operational guidance, not a rehosted checklist or conformity claim. Use the current authorized [OWASP ASVS project source](https://owasp.org/www-project-application-security-verification-standard/).

ASVS 5.0.0 is the published stable baseline checked here. Include the version prefix with each identifier and map it to a scoped component, observable evidence and responsible release owner. [OWASP ASVS project](https://asvs.owasp.org/)

## Ordered workflow

**Application verification planning.** Pin the ASVS version, verification level, application release and applicable requirement identifiers. Match an observed control to the correct version and environment; assign unsupported or failed assertions for remediation and retest.

### Keep the verification claim reproducible

Identify the release and agreed ASVS level, select each applicable requirement with a version-qualified identifier, and retain evidence or a reasoned exclusion. Scope the claim to the assessed application build and dependencies. Where the assessor lacks a needed source or test result, retain an unverified requirement in the report. [Source for this decision](https://asvs.owasp.org/)

## Engagement focus

Have a human select assurance scope and version-pin the authorized source. Link locally approved verification work to components and releases, preserve evidence provenance and change impact, retest meaningful changes, and govern exceptions through accountable risk decisions.

## Roles

Engineering owners operate remediation and retesting. Independent reviewers test scope, version, samples, evidence, and exceptions. AI may organize authorized artifacts and expose missing retests; it cannot copy or publish the checklist, invent results, issue a conformity claim, approve a release, or accept an exception.

## Before starting

Agree the population, review period and custodians for **Application boundary, version, and assurance-decision record**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Application boundary, version, and assurance-decision record

- **Request and owner:** Application/component inventory, data/trust-boundary summary, selected ASVS version/assurance decision, release scope, and named verification owners from product, architecture, engineering, and security leads.
- **Validate and limit:** Trace a selected release component to the declared boundary, authorized version decision, accountable owner, and change record. This supports defined verification scope; it cannot prove that the scope is adequate or that every component is covered.

### Authorized verification and remediation chain

- **Request and owner:** Locally authorized verification workpapers, tester independence/competence record, findings register, secure-development/change links, remediation evidence, and retest record from application-security and engineering owners.
- **Validate and limit:** Sample a finding through its authorized workpaper reference, affected release, remediation, retest, and disposition without copying the ASVS checklist into this repository. This can support traceability of claimed testing; it cannot validate testing quality, prove absence of defects, or issue verification assurance.

### Exception, release, and recurring-assurance record

- **Request and owner:** Time-bound exception/risk decisions, compensating-design rationale, release approval evidence, dependency/security-monitoring inputs, and scheduled program review from accountable security, engineering, and risk owners.
- **Validate and limit:** Inspect a selection for expiry, approver, affected scope, follow-up, and release linkage. This supports accountable exception handling; it cannot endorse compensating measures or show continuing security.

## Failure branches and decisions

If the **Authorized verification and remediation chain** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review each material release and refresh on the agreed schedule.

## Completion and handoff

Return the indexed workpapers for **Application boundary, version, and assurance-decision record**, **Authorized verification and remediation chain**, **Exception, release, and recurring-assurance record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
