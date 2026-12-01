# OWASP SAMM v2 — engagement guide

## Source and applicability

> Original operational guidance, not an OWASP maturity rating. Consult the [OWASP SAMM project](https://owasp.org/www-project-samm/) under its applicable terms.

## Ordered workflow

**Secure-development maturity assessment.** Choose the organizational unit and practices in scope. Interview the delivery teams, corroborate claimed maturity with project records and have the sponsor commit owners and targets for the next assessment.

### Derive the roadmap from the two activity streams

Agree which teams and software delivery practices are assessed. For each selected practice, evaluate both streams against the activity and quality criteria. Record evidence and divergent team results before setting a target maturity. Turn each shortfall into an owned improvement with a follow-up assessment. [Source for this decision](https://owaspsamm.org/assessment/)

## Engagement focus

Set executive sponsorship and measurable secure-development outcomes. Baseline only processes actually operating, build a risk-led improvement roadmap with owners and dates, corroborate progress through lifecycle evidence, and re-baseline after material organizational or product change.

## Roles

Program owners own roadmap delivery; engineering teams provide operating proof. Independent reviewers challenge whether claimed improvement is evidenced. AI can consolidate interviews, flag inconsistent claims, and track outcomes; it cannot assign official maturity, approve priorities, or turn plans into evidence.

## Before starting

Agree the population, review period and custodians for **Product/SDLC boundary and baseline record**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Product/SDLC boundary and baseline record

- **Request and owner:** Product and SDLC inventory, executive sponsorship record, operating-process baseline, accountable team/role map, measurement approach, and known scope exclusions from application-security and engineering leaders.
- **Validate and limit:** Trace a selected claimed practice to lifecycle artifact, team owner, and stated baseline method. This can support a risk-led baseline of observable processes; it cannot establish maturity from interviews or plans alone.

### Lifecycle evidence and improvement-roadmap package

- **Request and owner:** Security-requirement, design/review, build/release, vulnerability/incident, training, metric, and roadmap records appropriate to the selected SDLC scope, from engineering and program owners.
- **Validate and limit:** Trace a human-approved sample through lifecycle stages to operating evidence, measure, finding, and roadmap action. This can support progress evidence; it cannot turn a roadmap item into implemented practice or establish an official maturity level.

### Governance and maturity reassessment record

- **Request and owner:** Metric and review records, exception and remediation register, leadership decisions, evidence of completed roadmap work, retest/validation results, and the maturity baseline approved by program leadership.
- **Validate and limit:** Trace a selected claimed improvement to baseline, owner, delivery evidence, and independent challenge. This can support accountable change; it cannot ratify maturity or certify a secure-development program.

## Failure branches and decisions

If the **Lifecycle evidence and improvement-roadmap package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Set the next maturity review with programme leadership, then agree the conditions that require re-baselining.

## Completion and handoff

Return the indexed workpapers for **Product/SDLC boundary and baseline record**, **Lifecycle evidence and improvement-roadmap package**, **Governance and maturity reassessment record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
