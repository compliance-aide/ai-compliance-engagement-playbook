# Singapore Model AI Governance Framework — engagement guide

## Source and applicability

> Original operational guidance, not a conformity claim. Consult the [IMDA AI governance hub](https://www.imda.gov.sg/how-we-can-help/ai-verify).

## Ordered workflow

**Voluntary AI governance review.** Choose the relevant edition and system type. Link a deployment decision to risk and human oversight, then trace a complaint or intervention to product changes and monitoring.

### Choose human involvement for the specific decision

Assess the probability and severity of harm for the use case and affected people. Record who can intervene, which signals prompt intervention and whether the person can access adequate information. Exercise an appeal or incorrect outcome and use the result to review oversight, deployment and communication. [Source for this decision](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Resource-for-Organisation/AI/Primer-for-2nd-edition-of-AI-Gov-Framework.pdf?la=en#page=2)

## Engagement focus

Govern lifecycle from problem framing and human decision design through data/model evaluation, deployment communication, feedback, correction, and retirement; retain test results and owner decisions.

## Roles

Operators document human involvement, changes, evaluations, feedback, and fixes; independent reviewers test human involvement and monitoring. AI can draft artifacts and analyze evaluation output, but cannot determine acceptable harm, make consequential decisions, or suppress escalation.

## Before starting

Agree the population, review period and custodians for **Problem framing, human role, and deployment boundary**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Problem framing, human role, and deployment boundary

- **Request and owner:** Request the approved use-case/problem statement, intended users and affected parties, decision-consequence classification, human-involvement design, deployment boundary, and named accountable owners from product, business, legal, and risk owners.
- **Validate and limit:** Trace a selected use case from approved purpose to the designated human decision role, deployment record, and review date. This supports a documented accountability trail; it cannot determine whether human involvement is sufficient or whether deployment is appropriate.

### Data, model, evaluation, and communication evidence

- **Request and owner:** Request data-governance records, model/version register, evaluation design and summarized results, known-limitations log, monitoring plan, communication or notice approvals, and change-control records from data, engineering, product, and communications owners.
- **Validate and limit:** Select a production version and trace it to authorized data/model records, evaluation review, stated limitations, and communication decision. This evidences provenance of an evaluated release; it cannot prove accuracy, absence of bias, or effective user understanding.

### Feedback, response, and governance-review record

- **Request and owner:** Request feedback/appeal channels, issue and incident log, escalation and correction records, exception decisions, leadership-review materials, and source-change log from operations, risk, legal, and leadership owners.
- **Validate and limit:** Trace a selected feedback item or issue to recorded facts, accountable triage, a human remedy or escalation decision, and closure evidence. This supports reviewability; it cannot decide liability, individual outcomes, or adequacy of redress.

## Failure branches and decisions

If the **Data, model, evaluation, and communication evidence** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

The engagement owner sets review dates from the risks, changes and commitments in scope.

## Completion and handoff

Return the indexed workpapers for **Problem framing, human role, and deployment boundary**, **Data, model, evaluation, and communication evidence**, **Feedback, response, and governance-review record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
