# NIST SP 800-82 Revision 3 high-impact OT overlay engagement guide

## Source and applicability

> Original operational guidance, not NIST overlay or control text, a system-impact decision, an OT safety decision, a tailoring decision, or a compliance claim. Confirm current material through the [NIST SP 800-82 Revision 3 OT overlay](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/scor-overview/current-overlays) and applicable authority direction.

## Ordered workflow

### Engagement work order

**High-impact OT tailoring and safety decision.** Verify high-impact categorization and mission safety dependencies. Compare Appendix F’s high-impact OT overlay with selected controls and test the continuity implications of a compensating safeguard using approved records.

Use the high-impact material in Appendix F of [SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final). NIST lists it in the [current overlay repository](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/scor-overview/current-overlays). The Rev. 4 initial public draft is a change-watch item.

Compare each proposed change to the high-impact OT overlay with actual safety and availability needs. Validate fallback and compensating measures with the operator and carry unresolved exposure to the authorizing official. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf)

## Engagement focus

Use this engagement only after accountable owners document the OT system boundary, the high-impact determination, critical process and service dependencies, safety constraints, and the authority context for applying the overlay. Maintain a controlled record of physical processes, assets, interconnections, suppliers, shared services, access paths, maintenance windows, emergency operations, inherited capabilities, tailoring rationale, exceptions, and material changes. The overlay is partial tailoring support; it does not settle authorization, safety tolerances, operational priorities, or risk acceptance.

## Roles

Assign accountable leadership for impact and risk decisions, OT engineering and operations owners for process evidence, safety owners for safety constraints, security owners for cybersecurity evidence, and supplier owners for external dependencies. Operators retain current architecture, asset, interconnection, access, maintenance, change, test, incident, safety-escalation, supplier, and remediation records.

AI may organize supplied evidence, reconcile asset and dependency records, flag missing ownership or conflicts, summarize remediation status, and draft workpapers for human review. AI cannot classify OT impact, select or tailor an overlay, approve operational or safety changes, determine authorization readiness, accept risk, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **High-impact process, consequence, and continuity package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### High-impact process, consequence, and continuity package

- **Request and owner:** Accountable leadership, OT engineering, operations, safety, asset, service, and continuity owners provide the approved high-impact rationale, physical-process and critical-service boundary, consequence and safety constraints, asset/interconnection map, single points of dependency, emergency operations assumptions, recovery priorities, and accountable-owner record.
- **Validate and limit:** Trace a selected critical process through its supporting asset and interconnection, stated safety constraint, continuity dependency, recovery-owner assignment, and high-impact rationale. This can test whether criticality evidence is traceable; it cannot classify the system, establish operational safety, or prove continuity under real conditions.

### Overlay-tailoring and privileged-path package

- **Request and owner:** Security, OT engineering, operations, safety, identity, network, supplier, and change owners provide overlay-use rationale, approved tailoring and inherited-capability assumptions, privileged and remote-access paths, segmented-boundary evidence, maintenance approvals, exception register, and supplier support conditions.
- **Validate and limit:** Sample one privileged or supplier-support path from stated operational purpose through authorization, stated safety and maintenance condition, technical boundary evidence, exception if any, and accountable owner. This can test a bounded evidence chain; it cannot approve access, decide control applicability, or prove all privileged access is appropriately constrained.

### Safety-gated assurance, response, and independent-review package

- **Request and owner:** OT operations, safety, security, incident-command, supplier, risk, and independent-review owners provide safety-gated verification approvals, non-disruptive check outputs, incident and safety-escalation handoffs, containment/recovery decision records, remediation and retest evidence, and scheduled review minutes.
- **Validate and limit:** Trace a selected approved assurance activity, incident, or finding from safety gate through result or handoff, human decision authority, assigned corrective action, retest or rationale, and independent review. This can support evidence of governed follow-through; it cannot direct response, establish resilience, or accept residual risk.

## Failure branches and decisions

If the **Overlay-tailoring and privileged-path package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review scope, impact, overlay rationale, safety constraints, dependencies, exceptions, and open findings on the agreed schedule and before material operational changes. At the scheduled review, an independent reviewer samples the overlay record and critical operating evidence; auditors test decision support without classifying the system, tailoring the overlay, directing operations, accepting risk, or making safety decisions.

## Completion and handoff

Return the indexed workpapers for **High-impact process, consequence, and continuity package**, **Overlay-tailoring and privileged-path package**, **Safety-gated assurance, response, and independent-review package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
