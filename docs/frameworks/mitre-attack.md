# MITRE ATT&CK — threat-informed engagement guide

## Source and applicability

> Original operational guidance, not a MITRE certification or coverage claim. Version-pin work to the [ATT&CK release history](https://attack.mitre.org/resources/versions/).

Pin the October 2026 v20 release or the older release that applied to the reporting period. Preserve the release with the coverage worksheet so later changes to the catalog cannot silently change a historical claim. [MITRE ATT&CK release history](https://attack.mitre.org/resources/updates/)

## Ordered workflow

**Threat-informed defensive coverage review.** Pin the ATT&CK release, platforms and threat rationale. For a claimed detection, inspect authorized telemetry and its response record. Record unobserved behavior and version changes separately in the coverage map.

### Review a detection record after an ATT&CK version change

For a detection mapped to a legacy data-source identifier, check deprecation and the current detection strategy or analytic and platform relationship in the selected release. Confirm that relevant telemetry was actually available in the assessed environment. Preserve old identifiers for historical records and the limitations of any claim about detection coverage. [Source for this decision](https://attack.mitre.org/datasources/)

## Engagement focus

Select relevant platforms and threat scenarios with stakeholders. Maintain a bounded analytic record linking observed threats, detection evidence, exercises, and defensive decisions. Preserve source provenance and version context; test detection and response in authorized exercises; track gaps, false positives, owners, and remediation.

## Roles

Defense owners maintain detections and exercise evidence. Independent reviewers sample rationale, outcomes, and closure records. AI can group signals, find evidence, propose hypotheses, and compare changes; it cannot label activity as fact, modify production detections, run offensive activity, or claim complete coverage.

## Before starting

Agree the population, review period and custodians for **Threat-priority and ATT&CK-version decision record**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Threat-priority and ATT&CK-version decision record

- **Request and owner:** Approved threat-prioritization record, selected ATT&CK release/version reference, environment/platform scope, threat-intelligence provenance, business/system criticality inputs, and named threat-intelligence, security, and business owners. Cover the annual threat model and material updates.
- **Validate and limit:** Trace selected priority scenarios to their approved business context, source provenance, version pin, and human rationale. Handle intelligence under its distribution restrictions. This supports a repeatable prioritization record; it cannot prove adversary intent, likelihood, relevance to every system, or complete technique coverage.

### Detection-and-telemetry engineering trace

- **Request and owner:** Detection use-case inventory, authorized telemetry/data-source boundary, implementation/configuration references, test/exercise records, tuning/change approvals, false-positive/negative observations, and named detection/platform owners. Define the selected systems, dates, and data-retention constraints.
- **Validate and limit:** For a human-selected sample, trace one priority scenario to telemetry availability, approved detection logic/configuration reference, authorized test result, tuning decision, and owner. Do not run unapproved simulations or modify production rules. This can support engineering traceability; it cannot prove a detection will identify real activity, telemetry completeness, or operational effectiveness.

### Exercise, investigation, and remediation learning loop

- **Request and owner:** Authorized tabletop/simulation approvals, exercise observations, investigation references, response handoff records, remediation backlog, risk/exception decisions, retest evidence, and closure approvals from incident-response, detection, engineering, and risk owners.
- **Validate and limit:** Trace a selected exercise or investigated event through authorization, observation, decision, corrective action, retest or documented deferral, and human closure. Keep raw security events and sensitive intelligence out of the repository. This supports a bounded learning history; it cannot establish incident attribution, response effectiveness, or enterprise-wide coverage.

## Failure branches and decisions

If the **Detection-and-telemetry engineering trace** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reassess the threat mapping when the threat context or assessment scope changes.

## Completion and handoff

Return the indexed workpapers for **Threat-priority and ATT&CK-version decision record**, **Detection-and-telemetry engineering trace**, **Exercise, investigation, and remediation learning loop**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
