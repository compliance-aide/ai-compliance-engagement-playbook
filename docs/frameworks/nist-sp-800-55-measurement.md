# NIST SP 800-55 information-security measurement engagement guide

## Source and applicability

> Original operational guidance, not NIST text, a determination of control effectiveness, a budget decision, or a compliance claim. Confirm current material through [NIST SP 800-55 Volume 1](https://csrc.nist.gov/pubs/sp/800/55/v1/final) and [Volume 2](https://csrc.nist.gov/pubs/sp/800/55/v2/final).

Publisher record checked December 1, 2026. [NIST SP 800-55 Vol. 1](https://csrc.nist.gov/pubs/sp/800/55/v1/final), published December 2024.

## Ordered workflow

### Engagement work order

**Measurement specification and quality assessment.** Choose a decision that a security measure must inform. Define its numerator, denominator, source and cadence, then recompute it on scoped raw records including missing data.

Select measures for a named management decision, including their repeatability, feasibility and uncertainty. Verify what an apparent improvement means when the measured population or data source changes. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-55v1.pdf)

## Engagement focus

Operate a measurement program that turns security questions into traceable, decision-useful evidence. Maintain a measure register that connects decision purpose, accountable owner, scope, source data, collection method, definitions, quality checks, baseline, target or threshold, limitations, reporting audience, decision use, corrective actions, and review date. Do not let a dashboard metric stand in for a conclusion about overall security or a specific control unless its limitations and supporting evidence are clear.

## Roles

Security, risk, technology, finance, operations, privacy, compliance, internal-audit, and executive owners retain accountable decisions. Measure owners preserve definitions and source lineage; data owners attest to authorized collection and quality; management decides actions from reported results; and auditors evaluate evidence in their independent role. Independent reviewers sample measures from intended decision through source, transformation, quality review, report, and resulting action, and challenge proxies, stale baselines, selection bias, and unsupported claims.

AI may organize authorized measure metadata, flag missing definitions or aging baselines, compare reports against approved thresholds, draft review questions, and prepare non-authoritative workpapers. AI cannot collect data from unauthorized systems, alter source records, select a threshold, determine effectiveness, set a target, make investment decisions, accept risk, or claim compliance.

## Before starting

Agree the population, review period and custodians for **Measure-design and decision package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Measure-design and decision package

- **Request and owner:** Security, risk, operations, finance, and measure owners provide the approved measure register, decision questions, scope, accountable owner, definitions, population, baseline/threshold rationale, known limitations, and report audience.
- **Validate and limit:** Trace a sampled measure from decision question to owner, definition, data population, stated limitation, and approved reporting use. This tests design traceability; it cannot select a threshold, determine effectiveness, or approve an investment decision.

### Data-lineage and quality package

- **Request and owner:** Data owners and measurement operators provide source-system listings, authorized extracts, collection schedules, transformation records, quality checks, access approvals, error records, and data-retention references.
- **Validate and limit:** Reperform a bounded sample from reported value to authorized source, transformation, quality check, and exception record. This assesses stated lineage; it cannot authenticate all source data, authorize collection, or repair records.

### Reporting, action, and independent-challenge package

- **Request and owner:** Management, risk, internal audit, and measure owners provide reports, distribution records, decision minutes, corrective-action tickets, exception/risk decisions, review workpapers, and follow-up evidence.
- **Validate and limit:** Trace sampled reported results to disclosed limitations, named decision owner, action or rationale, due date, and independent challenge. This does not accept risk, close remediation, or make an audit conclusion.

## Failure branches and decisions

If the **Data-lineage and quality package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reassess measures after material objectives, systems, threats, services, or data changes; review the portfolio on the agreed schedule and conduct an independent readiness review.

## Completion and handoff

Return the indexed workpapers for **Measure-design and decision package**, **Data-lineage and quality package**, **Reporting, action, and independent-challenge package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
