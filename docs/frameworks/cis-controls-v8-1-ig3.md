# CIS Controls v8.1 Implementation Group 3 engagement guide

> Original operational guidance, not CIS Controls text, certification, a safeguard catalog, or authorization to test systems.

## Field guide for the engagement

**Set coverage.** Build on IG1 and IG2 with the 23 additional IG3 safeguards. Identify material services and the consequences of targeted compromise with business leadership. Record the selected group and applicable safeguards against a named owner, policy or procedure, asset population and evidence period. [CIS IG3](https://www.cisecurity.org/controls/implementation-groups/ig3)

**Verify and prioritize.** Use an approved defensive exercise or independent assessment record to check detection, response and recovery for a critical service. Record observed behavior, dependencies, unresolved weaknesses and accountable retest dates. Have the programme sponsor agree action priority and revisit the group selection when operational complexity or exposure changes.

## Source and applicability

The official [CIS IG3 resource](https://www.cisecurity.org/controls/implementation-groups/ig3) identifies 23 additional safeguards, building on IG1 and IG2 to cover all 153 safeguards in v8.1. IG3 therefore does not mean examining only the final 23. CIS describes organizations with specialist security expertise and sensitive or consequential services, including risks from sophisticated attackers. These are group-selection inputs, not an assurance guarantee.

Pin the authorized v8.1 source, publication date and assessment methods. The accountable security and business owners confirm group selection and scope. Do not infer applicability from organization size alone, treat a Benchmark profile as an implementation group, or infer certification from a completed register. Detailed safeguard interpretation requires authorized source review; this original workflow does not replace it.

## Engagement focus

Connect complete safeguard coverage with critical-service dependencies, specialist validation and accountable decisions. Give the next agent a bounded work item and evidence trail, while reserving high-impact judgments for qualified owners.

## Roles

The executive sponsor approves objectives and resources. The security lead owns the combined register and specialist assignments. Service, architecture and provider owners supply system boundaries and operating evidence. Qualified testers own approved methods and observations. Risk authority decides exceptions; an independent reviewer challenges conclusions and unresolved disagreements. AI may reconcile authorized metadata and draft workpapers. It cannot accept risk, approve security design, authorize testing, modify production or issue final assurance claims.

## Before starting

Apply the [agent runbook](../agent-runbook.md). Record the approved systems, tenants, environments, period, source version, data handling rules and decision owners. Collect prior IG1/IG2 records, critical-service inventories, business-impact and threat inputs, provider responsibilities, open incidents and exceptions. Missing inputs become named work items, not assumed facts. Reuse valid authorizations within their scope.

## Ordered workflow

| Step | Action and owner | Output and exit condition |
| --- | --- | --- |
| 1. Confirm the boundary | Security, risk and service owners reconcile inventories with sensitive data, consequential functions and dependencies. | Approved scope, criticality rationale, owners and escalation contacts; unexplained population gaps remain open. Critical-service prioritization must not silently exclude other in-scope services. |
| 2. Build full coverage | Security lead reconciles all 153 entries against the authorized source, carrying forward foundational evidence and recording its currency. | Combined register with applicability decisions or open questions, service links, owners and evidence requirements. Prior IG1/IG2 completion is not automatic present-day verification. |
| 3. Plan specialist work | Qualified specialists choose methods based on source requirements, risk and system constraints. Link each planned activity to the register. | Work items with prerequisites, target boundaries, expected observations, evidence destination and decision owner. Missing expertise is an assigned dependency, not an invitation for AI to improvise. |
| 4. Establish test authority | Test owner confirms permission, exact targets, allowed techniques, time window, provider consent where needed, stop conditions and recovery contacts. | Approved test plan. Evidence organization may proceed while approval is missing; active testing may not. Production changes need their separate authorized change path. |
| 5. Collect and validate | Evidence owners preserve records; authorized specialists conduct the planned activities and record actual conditions. | Source-linked observations with time, scope, integrity references and limits. Tool completion, exercise attendance or an installed feature alone does not establish effectiveness. |
| 6. Challenge results | Independent reviewer compares observations to criteria, coverage and contrary evidence. | Findings distinguish supported, failed, unassessed and unresolved applicability states. Record disagreements and adjudication owner without replacing original observations. |
| 7. Treat and retest | Service and provider owners implement authorized remediation; risk authority decides time-bounded exceptions. Reviewer checks retest evidence. | Each issue has scope, impact, owner and next action. Closure requires an observed result or an explicitly distinguished risk decision, not a ticket status alone. |
| 8. Handoff and sustain | Security lead assembles the evidence index, register, decisions and schedule for authorized approval. | Durable review packet with residual gaps, owners and renewal triggers. No claim of protection against every attack follows from this packet. |

## Evidence and test plan

**Measure the selected safeguards.** Use the CIS Controls Assessment Specification for v8.1. For each selected safeguard, document its assumptions, prerequisite inputs, observed measures, calculation, and any required procedure review. Retain numerator, denominator, scope and measurement date where the metric uses a ratio. For a measure built from telemetry, distinguish missing sensors and inaccessible sites from observed zero events before aggregating the three groups. [CIS assessment specification](https://www.cisecurity.org/controls/cis-controls-assessment-specification)

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Maintain three linked packages:

- **Critical-service, threat and escalation boundary:** inventories, business-impact inputs, threat context, dependencies, supplier responsibilities and escalation thresholds. Trace each critical service to its owner and approved rationale. Check the full declared population for missing relationships before inspecting individual traces.
- **Operational assurance:** protected references to privileged-operation reviews, technical validation, detection/response observations, change and recovery exercises, and relevant provider evidence. Tie each to its service, period, custodian, method and limitations. For an authorized detection exercise, preserve the planned signal, observed telemetry, alert handling and resulting action; a generated alert alone does not establish an effective response. Use specialist-approved criteria rather than treating this example as a universal test.
- **Executive exceptions and independent challenge:** decision authority, mitigation and contingency records, expiry, supplier escalations, reviewer objections and retest results. Trace an exception through its affected scope and dependencies; record who can decide unresolved disagreement and when that decision is needed.

Preserve full evidence coverage and every collection gap. An approved inspection selection must identify its population, rationale and limits; it cannot support claims about unexamined systems. Never trim, sample or cap evidence sent to an assessment scorer. Keep confidential raw evidence in authorized storage and reference it from workpapers; do not publish credentials, exploit artifacts or customer records in this repository.

<details>
<summary>Additional evidence requests and checks</summary>

### Critical-service, threat, and escalation boundary

- **Request and owner:** A critical-service/system inventory, material business-impact and threat inputs, dependency and supplier context, accountable executive/risk/service owners, and documented escalation thresholds from security architecture, risk, and service leadership. Cover the approved high-impact population and additions or changes since the last review.
- **Validate and limit:** Trace a selected critical service to the human-approved criticality rationale, threat/context input, accountable owner, dependency record, and escalation path. This can support a documented high-assurance planning boundary; it cannot prove threat coverage, establish priority correctness, or select an implementation group.

### High-impact operational-assurance trace

- **Request and owner:** Protected references to approved operating evidence for critical services—such as privileged-operation review, technical validation metadata, detection/response follow-up, change/recovery exercise records, and relevant third-party assurance inputs—with declared population, period, custodian, integrity data, and access restrictions.
- **Validate and limit:** Use a human-approved, least-privilege trace from selected critical-service evidence to its source record, reviewer, time window, exception, and follow-up. This can support observable assurance activity in the declared conditions; it cannot prove resilience against all threats, uninterrupted operation, or external conformance.

### Executive exception and independent-challenge record

- **Request and owner:** High-impact exception/risk decisions, mitigation and contingency context, named authority, expiry, supplier escalation records, independent challenge notes, management review materials, and retest/renewal results from executives, legal/risk, security, and procurement owners.
- **Validate and limit:** Inspect a selected exception from evidence boundary through independent challenge, decision authority, mitigation, expiry, and retest. This can support accountable governance and challenge; it cannot accept risk, create a legal conclusion, bind a supplier, or substitute for an independent assessment.

</details>

## Failure branches and decisions

If permission or target identity is uncertain, stop the affected test and resolve it with the authority owner. If service degradation or a test stop condition occurs, the tester stops and follows the approved recovery/escalation plan. If a tool fails, retain its exact error and affected coverage; no result means unassessed, not passed. If provider evidence is unavailable, retain the responsibility gap. If a foundational safeguard fails, keep it open alongside specialist findings. Escalate expired exceptions without extending them automatically. On interruption, preserve versions, completed observations, outstanding approvals and the next safe action.

## Cadence and renewal

Apply the actual safeguard frequencies and contractual or operational commitments in the pinned source and approved plan. Quarterly coordination and annual independent readiness review are management choices, not replacements for those frequencies. Reopen affected work after material threat, incident, architecture, supplier, regulatory, service or business changes. Assign evidence refresh, retest and exception-expiry responsibilities explicitly.

## Completion and handoff

Deliver the source and scope record, combined register, dependency map, approved methods and permissions, evidence index, findings and disagreements, remediation/retest records, exceptions and next review dates. Report tested conditions and blind spots together. Independent review and named human approval govern final conclusions and external claims; AI-drafted summaries retain their draft status until then.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for shared applicability, authority, evidence, technical-test, exception, source-change and renewal requirements.
