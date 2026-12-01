# SPARTA spacecraft cybersecurity engagement guide

## Source and applicability

> Original operational guidance, not SPARTA requirements, countermeasures, mappings, scores, or a spacecraft-security assessment. Confirm framework materials through the [SPARTA user guide](https://sparta.aerospace.org/resources/user-guide).

## Ordered workflow

**Space-system defensive review.** Select a mission and subsystem, dependency and operating phase. Compare the assumed defense with architecture and existing exercise records. Assign remaining uncertainty to the mission owner.

### Validate a mission countermeasure claim

For a selected vehicle, ground segment and mission phase, trace a proposed defensive measure to feasible design evidence, ownership and an approved verification result. Record power, mass, timing or lifecycle constraints and unverified assumptions. Reference any mandatory mission assurance requirement separately from the SPARTA taxonomy. [Source for this decision](https://sparta.aerospace.org/countermeasures/SPARTA)

## Engagement focus

Maintain a mission-aware cybersecurity record for spacecraft and associated ground, development, supply-chain, and operational environments: mission objectives, system and interface inventories, threats and risk decisions, security architecture evidence, software and hardware provenance, communications dependencies, test evidence, anomaly and incident records, mission changes, and retirement plans. Preserve the separation between mission assurance, safety, flight authorization, and cybersecurity review.

## Roles

Mission and spacecraft owners decide mission and operational risk; systems engineering maintains design evidence; cybersecurity teams manage threat and assurance records; safety and flight authorities retain independent decision rights; suppliers provide approved provenance; independent reviewers test traceability. AI may organize authorized artifacts, compare versions, identify missing evidence, and draft questions, but cannot operate a spacecraft, alter mission systems, make flight or safety decisions, score SPARTA materials, approve a launch or mission change, or make an assurance claim.

## Before starting

Agree the population, review period and custodians for **Mission boundary, interfaces, and authority package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Mission boundary, interfaces, and authority package

- **Request and owner:** Obtain the approved mission and lifecycle boundary, spacecraft/ground/development inventories, interface and communications-dependency records, mission assumptions, owner roles, and separation of cybersecurity, safety, and flight authority from mission systems engineering and leadership.
- **Validate and limit:** Trace a selected mission element or interface to its accountable owner, lifecycle phase, dependency, approved boundary, and unresolved risk or decision. This supports scoped traceability; it cannot authorize a mission, determine flightworthiness, or prove system completeness.

### Engineering assurance and supply-chain package

- **Request and owner:** Obtain architecture and threat/risk work references, approved software/hardware provenance, secure-development and configuration references, supplier evidence, test records, change history, and accepted exceptions from systems engineering, cyber, quality, and supplier owners.
- **Validate and limit:** Trace a selected component or change through provenance, approved engineering decision, test evidence, exception, and remediation/retest link. This supports accountable engineering evidence; it cannot prove mission security, validate a countermeasure, or evaluate classified material beyond authorization.

### Operations, anomaly, and mission-transition package

- **Request and owner:** Obtain authorized operational monitoring and anomaly records, incident/escalation decisions, mission-change approvals, lessons learned, recovery/continuity references, and end-of-mission or disposal planning from operations, cyber, safety, and mission leadership.
- **Validate and limit:** Trace a selected anomaly or transition from source record to accountable triage, authority decision, action owner, and documented outcome. This supports chronology and learning; it cannot command spacecraft, decide safety actions, or issue an assurance conclusion.

## Failure branches and decisions

If the **Engineering assurance and supply-chain package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reassess at each material design, integration, launch, operational, anomaly, supplier, or end-of-mission transition. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Return the indexed workpapers for **Mission boundary, interfaces, and authority package**, **Engineering assurance and supply-chain package**, **Operations, anomaly, and mission-transition package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
