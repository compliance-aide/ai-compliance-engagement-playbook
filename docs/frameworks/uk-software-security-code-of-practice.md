# UK Software Security Code of Practice engagement guide

## Source and applicability

> Original operational guidance, not UK government text, a security determination, a legal interpretation, or a compliance claim. Confirm current material through the [UK Software Security Code of Practice](https://www.gov.uk/government/publications/software-security-code-of-practice) and applicable authority.

## Ordered workflow

**Software vendor governance review.** Identify the product and support commitments. Trace one security fix through triage, release authorization, customer communication and continued maintenance.

### Trace one supported release and one end-of-support release

For the vendor’s adopted code, follow a reported product issue through ownership, prioritization, release and communications. Verify what support and update period the customer was told and whether that matches the actual release channel. Escalate unsupported products or missing disclosure paths to the accountable senior owner. [Source for this decision](https://www.gov.uk/government/publications/software-security-code-of-practice/software-security-code-of-practice)

## Engagement focus

Run the engagement around the software the organisation supplies to business customers, its release and maintenance practices, third-party component exposure, customer-facing security commitments, and the records that demonstrate those practices operate. Keep a current product inventory and identify which teams own design, development, release approval, vulnerability response, customer communications, and supplier assurance. Treat the Code as voluntary guidance: record the organisation's intended scope and any contract, regulator, or customer requirement separately.

## Roles

Assign a senior accountable leader to set the scope, fund corrective work, and attest internally to the engagement's status. Product, engineering, security, release, procurement, support, and legal teams maintain their respective operational records throughout the year. On the agreed review schedule, reconcile the product inventory to component, test, release, vulnerability, and customer-notice evidence; investigate exceptions before the next release cycle. Auditors examine the evidence trail and test the engagement design without taking over management decisions.

AI may organize supplied evidence, trace release records to declared ownership, flag missing or contradictory records, and draft workpapers for human review. AI cannot decide whether software is secure, make a legal or certification conclusion, approve a release, attest on behalf of management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Product, ownership, and secure-development-governance package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Product, ownership, and secure-development-governance package

- **Request and owner:** Product, engineering, security, legal, procurement, and records owners provide in-scope product/version inventory, accountable-role map, secure-development policies, design-review records, dependency/supplier inventory, and stated customer or contractual requirements.
- **Validate and limit:** Trace a selected product/version to its accountable owners, development and dependency records, and recorded scope decision. This supports accountable traceability; it cannot determine security, contractual applicability, or inventory completeness.

### Build, release, and vulnerability-response package

- **Request and owner:** Engineering, security, release, support, and supplier owners provide build provenance references, test and review outputs, release approvals, vulnerability intake/triage records, remediation decisions, version links, and support/customer-contact evidence.
- **Validate and limit:** Follow a selected release or vulnerability from accountable intake through review, authorized release/remediation decision, version record, and customer communication decision. This supports a sampled lifecycle trail; it cannot approve a release, prove absence of vulnerabilities, or guarantee remediation efficacy.

### Assurance, exception, and customer-commitment package

- **Request and owner:** Product, security, legal, commercial, assurance, and executive owners provide approved security-commitment language, exception register, risk decisions, independent review workpapers, corrective-action records, and management-review evidence.
- **Validate and limit:** Trace a selected commitment or exception to its product/version context, supporting evidence, authorized approval, expiry/follow-up, and independent challenge note. This supports controlled representation; it cannot make a legal conclusion, accept risk, or certify software.

## Failure branches and decisions

If the **Build, release, and vulnerability-response package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

At the scheduled review, perform an independent review of a risk-based sample of products and releases, confirm that remediation and customer communication decisions are traceable, and give management a bounded findings report.

## Completion and handoff

Return the indexed workpapers for **Product, ownership, and secure-development-governance package**, **Build, release, and vulnerability-response package**, **Assurance, exception, and customer-commitment package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
