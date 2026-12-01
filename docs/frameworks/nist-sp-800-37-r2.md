# NIST SP 800-37 Revision 2 — engagement guide

## Source and applicability

> Original operational guidance, not an authorization or risk-acceptance
> decision. Review the [NIST RMF publication](https://csrc.nist.gov/pubs/sp/800/37/r2/final)
> and current organizational policy before each engagement.

## Ordered workflow

### Engagement work order

1. Prepare the RMF package with the mission owner, security/privacy officials, common-control providers, assessor and authorizing official. Categorize the system, record the impact basis and select/tailor its controls with explicit inheritance and organization-defined parameters.
2. Implement and document the selected controls in approved plans. The assessor establishes assessment scope and methods, tests the implementation and issues assessment results. Reconcile a material inherited control to its provider, authorization boundary, current evidence, customer configuration and unresolved findings.
3. Deliver the current plans, assessment reports, POA&M and executive summary to the authorizing official for a documented risk decision. Schedule monitoring and re-evaluation when changes affect the boundary or accepted risk. [RMF lifecycle and authorization roles](https://csrc.nist.gov/pubs/sp/800/37/r2/final).

**Record what the authorizing official actually decided.** At R-1 through R-5, identify whether the request is for system operation, use of an already authorized system, or common controls. After risk analysis and response, keep the signed decision, scope, terms and conditions, and termination date or time-driven review condition. Communicate it to relying parties. On a significant change, evaluate the security and privacy impact and route an event-driven reauthorization decision per Appendix F. At disposal, perform Monitor task M-7 and update dependent systems and inventories. [Governing source](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-37r2.pdf)

## Engagement focus

Connect organizational risk decisions to system work, independent evaluation,
and ongoing monitoring. Maintain an explicit evidence story for each important
risk objective: claimed approach, implemented capability, operating evidence,
known limitations, and a human decision record.

## Roles

System teams own truthful evidence and corrective work. Independent reviewers challenge scope and evidence limitations without owning implementation. AI may keep an authorized evidence ledger, detect contradictions, draft questions, and escalate uncertainty; it cannot determine scope, authorize a system, accept risk, or issue an authorization decision. Refresh the plan for changes, incidents, control failures, and business impact.

## Before starting

Agree the population, review period and custodians for **System-context and risk-framing package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### System-context and risk-framing package

- **Request and owner:** The system owner and risk executive provide the approved system purpose, boundary and dependency inventory, stakeholder roles, mission/business context, applicable overlays, risk assumptions, and dated decisions that frame the work.
- **Validate and limit:** Independently trace a selected significant dependency and risk assumption to an accountable owner, current boundary record, source date, and stated impact. This is a bounded trace; it cannot determine applicability, complete the inventory, or approve the risk frame.

### Implementation, assessment, and remediation package

- **Request and owner:** Control and system operators provide implementation narratives, configuration or process evidence references, assessment plans/results, test limitations, findings, corrective-action records, and retest status.
- **Validate and limit:** Sample one claimed capability from approved implementation record through source evidence, test result, limitation, finding (if any), owner, and retest or open status. A sample does not establish operating effectiveness across the system or close a finding.

### Authorization, monitoring, and decision-record package

- **Request and owner:** The authorization boundary’s designated human authorities provide decision records, monitoring outputs, incident/change records, accepted exceptions, planned reassessment dates, and evidence of who approved each decision.
- **Validate and limit:** Trace a selected change, incident, or open risk from detection through routing, accountable decision, conditions, and next review. This can show a decision trail; it cannot accept risk, issue an authorization, or attest that monitoring is complete.

## Failure branches and decisions

If the **Implementation, assessment, and remediation package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Revisit the authorization, monitoring, and decision-record package when its governing source, scope or operating conditions change. Record the next review date and any externally imposed deadline separately.

## Completion and handoff

Return the indexed workpapers for **System-context and risk-framing package**, **Implementation, assessment, and remediation package**, **Authorization, monitoring, and decision-record package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
