# UL 2900-1 licensed-program engagement guide

## Source and applicability

> Original operational guidance, not UL standard text, evaluation criteria, or a certification conclusion. Confirm applicable program terms through the [UL 2900 standards overview](https://www.ul.com/insights/medical-device-cybersecurity-standards-and-services).

## Ordered workflow

**Network-connectable product evaluation.** Identify the product, configuration and claimed evaluation route. Match the licensed evaluation scope, laboratory report and any certification listing before a product claim is approved.

## Engagement focus

Maintain a connected-product lifecycle record: intended use, product and software boundaries, security ownership, design and release evidence, vulnerability handling, supplier dependencies, testing artifacts, customer communications, and change history.

## Roles

Product and engineering owners define intended use and release decisions; security and quality teams retain evidence; authorized evaluators apply any licensed criteria; independent reviewers test internal traceability. AI may organize organization-owned lifecycle evidence and draft questions, but cannot access or reproduce licensed criteria, perform product testing, decide safety, or claim certification.

## Before starting

Agree the population, review period and custodians for **Product boundary, intended use, and release-governance package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Product boundary, intended use, and release-governance package

- **Request and owner:** Product, engineering, security, quality, regulatory, and release owners provide approved intended-use statement, product/software/hardware boundary, version and component inventory, data/interface context, accountable-owner map, release-decision record, and authorized evaluation-engagement record.
- **Validate and limit:** Trace a selected release or product version to its approved boundary, intended-use owner, component/version record, human release decision, and review date. This can show controlled lifecycle traceability; it cannot determine safety, program applicability, or certification readiness.

### Secure design, verification, and vulnerability-response package

- **Request and owner:** Engineering, security, quality, and vulnerability-response owners provide threat/risk decision records, design/change reviews, software provenance/dependency records, test-plan and result references, defect/vulnerability intake and triage records, remediation approvals, and retest evidence.
- **Validate and limit:** Trace a selected design change or vulnerability through source/version context, human triage, approved test or review reference, stated limitation, remediation decision, and retest/follow-up. This can support internal process evidence; it cannot perform product testing, determine exploitability/safety, or apply UL evaluation criteria.

### Supplier, customer communication, and post-release package

- **Request and owner:** Supplier-management, product security, support, quality, legal, and communications owners provide supplier dependency/security records, update/support policy, security advisory/customer communication approvals, incident/escalation records, field feedback, change history, and independent-traceability review results.
- **Validate and limit:** Sample a post-release issue or supplier change to a component owner, approved communication/decision record, remediation path, release/update evidence, and closure review. This can show managed lifecycle follow-up; it cannot certify a product, guarantee customer protection, or authorize external statements.

## Failure branches and decisions

If the **Secure design, verification, and vulnerability-response package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

**Maintain an issued certification.** Have the manufacturer match any requirement-change announcement in myUL to the file, product and standard. Obtain UL’s status letter, record whether re-evaluation is needed and calendar its sample or information cutoff and effective date. Retain the resulting status for the specific product before repeating its prior claim. [UL certification requirement changes](https://www.ul.com/resources/apps/certification-requirement-changes)

Reassess at design and release changes and retain human approvals for every product statement. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Return the indexed workpapers for **Product boundary, intended use, and release-governance package**, **Secure design, verification, and vulnerability-response package**, **Supplier, customer communication, and post-release package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
