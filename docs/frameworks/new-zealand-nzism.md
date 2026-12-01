# New Zealand Information Security Manual — engagement guide

## Source and applicability

> Original operational guidance, not New Zealand Government content or an assurance conclusion. Confirm current applicability through the [NZISM page](https://www.ncsc.govt.nz/what-we-do/regulations-and-standards/nzism/).

### Scope the agency and select the applicable controls

The GCSB archive identifies **NZISM v3.9, April 2025**, as the current edition. Record the agency's mandate, system and information classification, cloud or outsourced services, applicable controls and the accountable authority for any exceptions. NCSC identifies government agencies as the primary audience and encourages use by other organizations. Check the release register before setting a 2027 baseline. [GCSB release archive](https://nzism.gcsb.govt.nz/about-the-nzism/archive) · [NCSC scope](https://www.ncsc.govt.nz/what-we-do/regulations-and-standards/nzism/)

For estates previously assessed on v3.8, reopen the sections changed in v3.9. For example, map the revised incident-reporting guidance to the agency’s escalation contacts and decision authority, then follow an incident or exercise through notification and follow-up. For wireless infrastructure, reconcile supported protocols and exceptions to the actual access-point and client inventory. Retain security assessment results and residual risks for the agency’s authorisation decision. [NCSC v3.9 change notice](https://www.ncsc.govt.nz/news/nzism-v3-9-release/)

## Ordered workflow

**Agency system risk and assurance.** Pin the NZISM edition, system classification and accountable authority. Trace a documented exception or inherited cloud control to approval, observed configuration and ongoing review.

### Route an exception to the proper accreditation authority

Distinguish a control open to local risk treatment from a mandatory control on classified systems that the agency cannot waive itself. Trace the classification and requirement to the applicable exception or authority route. Give the accreditor the certification report, residual risk, conditions and scope of any decision. [Source for this decision](https://nzism.gcsb.govt.nz/ism-document)

## Engagement focus

Maintain agency and service scope, information and system inventory, risk decisions, identity and access evidence, logging, incident records, suppliers, vulnerabilities, exceptions, assurance results, and improvement plans.

## Roles

Agency security and system owners make implementation and residual-risk decisions; reviewers assess evidence independently. AI indexes approved evidence and highlights drift, but cannot determine applicability or accept risk.

## Before starting

Agree the population, review period and custodians for **Agency scope, assets, and risk-governance package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Agency scope, assets, and risk-governance package

- **Request and owner:** Agency security, system, information, risk, and service owners provide agency/service boundaries, information and system inventories, accountable-owner records, approved classification or handling references, risk register entries, governance decisions, and review calendar.
- **Validate and limit:** Trace one selected service or system from inventory through accountable owner, information boundary, documented risk/governance record, and current review date. This cannot determine completeness, classification, or residual-risk acceptability.

### Operating security, supplier, and incident package

- **Request and owner:** Identity, operations, infrastructure, application, supplier, incident, and vulnerability owners provide approved operating records, access reviews, security-event/log references, incident handoffs, vulnerability treatment, supplier/service evidence, change approvals, and deviations.
- **Validate and limit:** Sample one documented service or incident from ownership through operating/review evidence, supplier or dependency record, exception/issue, and treatment status. This cannot configure systems, test all security outcomes, or approve a production change.

### Assurance, exception, and annual-improvement package

- **Request and owner:** Security governance, internal assurance, risk, system, and independent-review owners provide assessment workpapers, issue/risk records, exception approvals, management actions, evidence limitations, assurance reports, and annual improvement follow-up.
- **Validate and limit:** Trace one assurance observation, exception, or improvement action to source evidence, accountable decision-maker, stated limitation, treatment owner, and follow-up date. This cannot accept risk, issue an assurance opinion, or certify an agency.

## Failure branches and decisions

If the **Operating security, supplier, and incident package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Set the assessment cycle with the system owner and reopen affected evidence when the system or direction changes.

## Completion and handoff

Return the indexed workpapers for **Agency scope, assets, and risk-governance package**, **Operating security, supplier, and incident package**, **Assurance, exception, and annual-improvement package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
