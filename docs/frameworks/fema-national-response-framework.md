# FEMA National Response Framework — engagement guide

> Original operational guidance, not government authority or an emergency directive.

## Source and applicability

Publication of the fourth edition corroborated. Verify the operational annex, jurisdiction and plan for the exercise. [FEMA fourth-edition publication notice](https://www.fema.gov/print/pdf/node/354661)

Start with the [FEMA National Response Framework collection](https://www.fema.gov/emergency-managers/national-preparedness/frameworks/response) and its linked current edition, then obtain the jurisdiction's approved authorities, response plans, agreements and organizational responsibilities. The NRF describes national response coordination; a preparation review does not confer command authority, grant eligibility or a certification.

The [FEMA fourth edition](https://emilms.fema.gov/is_0802a/assets/93525AB3-BEB0-B276-8DD3-4F1BDD0E4C02.pdf) is dated October 28, 2019. Use its response coordination and community lifeline concepts alongside the incident’s current jurisdictional authorities, annexes and NIMS interfaces. Record the actual local plan and version before judging whether a proposed role or handoff applies.

## Engagement focus

Make the approved coordination plan executable: identify who can decide, what information they need, how partners receive and acknowledge requests, and how unresolved needs survive changes of shift or phase. Keep exercises separate from actual incidents.

## Roles

The emergency-management owner defines the review boundary. Legal and authorized officials confirm authorities, agreements and activation decisions. Operations and partner owners validate dependencies and resource availability. Communications owners approve messages and recipients. An independent reviewer challenges conclusions. AI organizes approved information and drafts records; it does not activate structures, dispatch resources, issue public directions or impersonate an official.

## Before starting

Record jurisdiction, organization, hazard/scenario, geography, period, participating partners and plan versions. Identify the incident-command and coordination interfaces by their locally approved names; do not invent a reporting chain from a generic diagram. Obtain named decision owners and alternates, authorized evidence access, information-sharing restrictions and exercise safety rules. Use synthetic data and clearly marked exercise channels. For a real emergency, follow the approved emergency plan and authorized officials immediately; this review is not a prerequisite to response.

Create a work item using the [agent runbook](../agent-runbook.md). Define each check's expected result before observing it. Inventory every in-scope role, dependency, agreement and exercise objective, including missing evidence. Do not substitute a few successful examples for full population coverage.

## Ordered workflow

**Incident coordination exercise.** Assign the actual jurisdiction, incident authority and supporting partners. Reconstruct an exercise request, resource decision, handoff and unresolved action from time-stamped records.

1. **Establish the source boundary.** Save edition identifiers, applicable local authority references, approval dates and unresolved conflicts. Output: source register. If authority is unclear, route the question to the authorized owner and continue only independent preparation work.
2. **Map decisions and interfaces.** For each activation, escalation, request, information release and demobilization decision, record the responsible role, alternate, trigger, receiving organization and evidence of authority. Output: decision map; a contact's name alone does not prove authority.
3. **Map needs and dependencies.** Link scenario impacts to affected services, populations, facilities and partner dependencies. Record capacity assumptions, availability evidence and competing requests. Output: dependency and resource register. An agreement or resource listing is not proof of present availability.
4. **Prepare approved information routes.** Define source, observation time, confidence, audience, classification/access limits, approval and acknowledgement for each report or request. Output: routing plan. Separate a factual observation from an unconfirmed report or forecast.
5. **Exercise the handoffs.** With owner approval, test synthetic requests across the planned interfaces, including unavailable primary contact, communications failure, duplicate request and changed priority. Preserve event times, recipients, acknowledgements and observed actions. Output: objective-by-objective results; do not contact real responders without exercise authorization.
6. **Reconcile outstanding work.** Link each request to its unique identifier and current owner. Distinguish requested, acknowledged, allocated, dispatched, received and usable where applicable. Output: reconciled queue with unmet needs; an acknowledgement alone cannot support a delivery claim.
7. **Resolve and retest improvements.** Assign each gap an owner, action, due date and observable closure criterion. Retest the failed handoff or assumption after correction. Output: before/after evidence; editing a procedure does not establish effective operation.
8. **Hand over the record.** Give the next authorized owner the current situation, outstanding decisions, resource commitments, uncertain observations and next update point. Output: received handoff and open-action register. Keep recovery responsibilities explicit when response activity ends; closing an exercise does not close real operational commitments.

### Test coordination when a community lifeline is disrupted

In the exercise, establish incident command, the affected lifeline and the actual requesting jurisdiction. Trace an unmet resource need from local incident management through supporting emergency operations and the applicable coordinating functions. Preserve accepted and declined requests, owners and after-action decisions. Confirm the framework’s coordinating role in the local plan. [Source for this decision](https://emilms.fema.gov/is_0802a/assets/93525AB3-BEB0-B276-8DD3-4F1BDD0E4C02.pdf#page=27)

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Authority, role and coordination package

Emergency-management and legal owners provide approved plans, authority references, role/alternate rosters, agreements and decision history. Reconcile all in-scope decision types to accountable roles and current authority evidence. Report missing or conflicting authority separately from an unreachable contact. Check agreement boundaries and expiration conditions against the proposed scenario; do not interpret an unsigned draft as authorization.

### Readiness, exercise and information-sharing package

Operations, continuity, communications and partner owners provide objectives, dependency inventories, authorized participant lists, information-sharing rules, observations and lessons. For every objective, preserve expected behavior, actual input/output, timestamps, evidence identifiers and unexercised branches. A tabletop discussion supports discussion participation, not demonstrated live communications or field performance. Share only approved content; retain restricted underlying evidence in its controlled system with an authorized reference.

### Escalation and improvement package

Authorized leaders provide decision logs, escalation criteria, request/status records, approved communications, transition decisions and corrective actions. Reconcile the complete request and action populations, including rejected, cancelled and duplicate records. Verify closure against the defined outcome and receiving owner's evidence. Record schedule targets as local decisions unless an applicable source establishes a requirement.

<details>
<summary>Additional evidence requests and checks</summary>

### Authority, role, and coordination-scope package

- **Request and owner:** Emergency-management, legal, executive, and continuity owners provide applicable authority references, approved emergency/continuity plans, role and contact roster, coordination and mutual-aid agreements, jurisdiction/dependency assumptions, and approval history.
- **Validate and limit:** Trace one selected role, coordination relationship, or authority reference to its source, accountable official, current contact, scope limitation, and review date. This checks preparation records; it cannot activate a structure, validate legal authority, or direct a response.

### Readiness, exercise, and information-sharing package

- **Request and owner:** Operations, continuity, communications, information-security, and partner-management owners provide readiness checklists, exercise objectives/scenarios, participant records, information-sharing protocols, dependency inventories, exercise observations, and approved lessons learned.
- **Validate and limit:** Sample a selected exercise or readiness item to its stated objective, participants, evidence source, observed result, limitation, improvement owner, and target date. This does not prove real-incident performance or authorize release of protected information.

### Activation, escalation, and improvement-governance package

- **Request and owner:** Authorized incident leaders, legal, communications, and executive owners provide escalation criteria, decision/activation logs, situation-report governance, approved public/private coordination records, demobilization or recovery decisions, corrective-action register, and management review.
- **Validate and limit:** Trace one selected activation scenario or improvement item to authority, timing, factual record, communication approval, limitation, assigned owner, and closure review. This supports accountability review; it cannot decide activation, issue public direction, or represent a government entity.

</details>

## Failure branches and decisions

- Missing current source or local authority: mark the affected conclusion `inconclusive`; assign source/authority verification. Do not create a government mandate from an old plan.
- No authorized observation or failed access: use `not_tested` for that check. Lack of access is not evidence of readiness.
- Contact or route fails under the approved exercise criterion: record `not_supported`, preserve the failure and follow the approved alternate route. A later success does not erase the initial failure.
- Reports conflict: preserve both sources and observation times, seek owner reconciliation and show uncertainty. A newer ingestion time does not make an older observation current.
- A check is outside scope: document the applicability reason before using `not_applicable`. Do not remove an unmet need merely because another organization owns it.

Fictional desk case: a synthetic generator request receives an acknowledgement, but the delivery deadline passes with explicit evidence that no generator arrived. Acknowledgement is `supported`; on-time delivery is `not_supported`; usability is `not_tested`. The agent retains the unmet need and escalates through the approved exercise route. It does not mark the request fulfilled or dispatch a replacement itself.

## Cadence and renewal

Have the owner set the review and exercise schedule from applicable plans and requirements. Recheck after changes to jurisdiction, personnel, agreements, dependencies, communications or source editions, and after exercises or incidents. During an authorized operation, use its defined update cycle and triggers rather than an invented annual or hourly federal requirement. Record the next review owner and date.

## Completion and handoff

Deliver source and scope registers, decision/interface map, complete evidence index, objective results, request reconciliation, uncertainty register and assigned improvements. State which routes were actually exercised and which were only discussed or not tested. Preserve the distinction between draft readiness findings and an authorized operational decision. Obtain independent source, skeptical and rights review before publishing the guide; named officials retain authority for activation, public messaging and government submissions. This draft has not verified actual jurisdictional readiness or incident performance.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) and [agent runbook](../agent-runbook.md) for shared authority, evidence, assertion status, review and handoff requirements.
