# MITRE D3FEND — defensive knowledge-graph engagement guide

## Source and applicability

> Original operational guidance, not an audit standard or efficacy certification. Version-pin the [MITRE D3FEND resource](https://d3fend.mitre.org/api-docs/) used in an engagement.

## Ordered workflow

**Defensive architecture design review.** Select a specific defensive design claim. Link the referenced technique to an implemented component and existing validation evidence, then report assumptions and untested dependencies.

### Verify a mapped countermeasure in the deployed architecture

Trace the defensive technique and relevant digital artifact to a configuration or operating record for the assessed system. Mark inferred relationships as inferred. A graph relationship can suggest where to look; only deployment evidence and a scoped defensive test can support the claimed behavior. [Source for this decision](https://d3fend.mitre.org/faq/)

## Engagement focus

Define architecture and defense questions, approved data, selected defensive patterns, and supporting evidence. Preserve system context and version history; use engineering tests or tabletops to determine whether intended protective behavior occurs; track gaps, dependencies, and design decisions.

## Roles

Architecture and defense owners maintain evidence and test outcomes. Independent reviewers challenge the link between modeled capability and observed operation. AI can discover related evidence, draft narratives, and flag missing verification; it cannot infer effectiveness, deploy changes, or certify defenses.

## Before starting

Agree the population, review period and custodians for **Architecture question and defensive-pattern boundary**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Architecture question and defensive-pattern boundary

- **Request and owner:** Approved architecture/security question, system/component and trust-boundary diagram, selected defensive-pattern reference, dependency/assumption record, data-sensitivity boundary, and named architecture, engineering, and defense owners. Cover the documented release or operating context selected for review.
- **Validate and limit:** Trace selected pattern references to the stated architecture question, system boundary, assumptions, and accountable owner. Avoid publishing sensitive diagrams or exploitation context. This supports an intelligible design record; it cannot prove the pattern is suitable, implemented, secure, or effective.

### Defensive implementation and engineering-test trace

- **Request and owner:** Human-approved design/implementation references, configuration/change records, test-plan authorization, non-production test results, defects/limitations, and named engineering, platform, and security-test owners. Bound sampling to the selected component/release and authorized environment.
- **Validate and limit:** Reperform a read-only review of a selected implementation from approved design decision through change record and authorized test evidence. Do not deploy, alter controls, or execute adversarial activity. This can support a trace from intended pattern to test record; it cannot prove protection, absence of defects, or production effectiveness.

### Operational observation, exception, and improvement record

- **Request and owner:** Monitoring/operational observation summaries, incident or exercise references, exception/risk decisions, remediation backlog, retest evidence, and closure records from defense operations, engineering, architecture, and risk owners.
- **Validate and limit:** Trace selected observations or exceptions to the affected defensive pattern, decision owner, remediation/deferral, and follow-up evidence. Keep raw logs and sensitive incident details out of public materials. This supports accountable improvement history; it cannot establish causal prevention, resilience, or complete operation.

## Failure branches and decisions

If the **Defensive implementation and engineering-test trace** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review changes as they occur and set an evidence-refresh interval that fits the defensive use case.

## Completion and handoff

Return the indexed workpapers for **Architecture question and defensive-pattern boundary**, **Defensive implementation and engineering-test trace**, **Operational observation, exception, and improvement record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
