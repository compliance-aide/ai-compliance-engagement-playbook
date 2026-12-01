# NIST SP 800-53 Revision 5 — engagement guide

## Source and applicability

> Original operational guidance, not an official NIST publication or a claim of
> conformance. Review the current [NIST source](https://www.nist.gov/publications/security-and-privacy-controls-information-systems-and-organizations)
> before each engagement milestone.

## Ordered workflow

### Engagement work order

1. Obtain the governing system category, applicable baseline and privacy scope. Record the exact release of the control catalog, 53B baseline, assessment procedures and any agency overlay. NIST’s August 2025 release is 5.2.0; verify the applicable change set in the publication record. [Rev. 5 catalog and update](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final).
2. Tailor controls with a recorded rationale, organization-defined parameters and common, system-specific or hybrid responsibilities. Draft implementation statements and procedures with each owner. Map each assessed part to evidence of design and actual operation; separate provider inheritance from the customer’s configuration.
3. Using 53A, test the expected outcome through examination, interview or test. Split a mixed result when one component passes and another lacks evidence. Deliver the implemented control set, assessment report, remediation/retest work and residual risk to the RMF decision owner. [Baselines](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) and [assessment procedures](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final).

**Use the 53A determination and carry unresolved evidence.** Set assessment objects, depth and coverage in the approved plan. Apply the selected examine, interview and test methods to each determination statement. Record satisfied or other than satisfied with the specific rationale, including unavailable or insufficient evidence. Preserve design and operating observations, assessor independence and remediation/retest results for the official who decides risk. [Governing source](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final)

## Engagement focus

Define an authorized system boundary and documented risk decisions. For every
applicable safeguard area, maintain an implementation narrative and supporting
governance, operational, and configuration evidence. Independently validate
whether the described practice works; record exceptions, remediation,
reassessment, and continuous-monitoring triggers.

## Roles

The system owner remains accountable for accuracy and operation. The assessor
sets and executes an independent evaluation approach. AI may organize authorized evidence,
check consistency, propose questions, and highlight unsupported assertions;
it cannot select risk acceptance, approve a system boundary, alter configuration, or reach the final conclusion.

## Before starting

Agree the population, review period and custodians for **Authorized boundary, inheritance, and implementation narrative**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Authorized boundary, inheritance, and implementation narrative

- **Request and owner:** System boundary and asset/data inventory, common/inherited-service record, authorization or organizational scope inputs, human-approved selection/tailoring rationale and any authorized overlay, implementation narratives, and applicability/risk decisions from system, common-control, and risk owners.
- **Validate and limit:** Trace a selected system component or inherited service to its owner, implementation statement, evidence pointer, approved boundary decision, and human selection/tailoring rationale. This can support a defensible assessment population; it cannot establish authorization, select a baseline, or establish complete applicability.

### Governance, operation, and technical-evidence package

- **Request and owner:** Policy/procedure records, responsible-role evidence, time-bounded operational records, approved configuration/log outputs, assessment methods/workpapers, and continuous-monitoring signals, from control and system owners.
- **Validate and limit:** Use the human-approved assessment method to inspect, trace, or reperform selected evidence and record population, period, limitations, and exceptions. This can support an assessment workpaper; it cannot let a scanner result alone establish implementation or effectiveness.

### Exception, remediation, and reassessment record

- **Request and owner:** Exception/risk decisions, remediation plan, milestones, evidence of completion, retest results, and continuous-monitoring or reassessment plan from accountable risk and system owners.
- **Validate and limit:** Trace a selected exception to a human authority, decision date, expiry, corrective action, and retest. This can support accountable follow-through; it cannot accept residual risk or replace an assessor's conclusion.

## Failure branches and decisions

If the **Governance, operation, and technical-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconfirm boundary and inherited services; refresh evidence; test representative
operation; challenge changes and exceptions; review supply-chain dependencies;
renew the assessment plan after material change. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Return the indexed workpapers for **Authorized boundary, inheritance, and implementation narrative**, **Governance, operation, and technical-evidence package**, **Exception, remediation, and reassessment record**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
