# NIST SP 800-82 Revision 3 low-impact OT overlay engagement guide

## Source and applicability

> Original operational guidance, not NIST overlay or control text, a system-impact decision, an OT safety decision, a tailoring decision, or a compliance claim. Confirm current material through the [NIST SP 800-82 Revision 3 OT overlay](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/scor-overview/current-overlays) and applicable authority direction.

## Ordered workflow

### Engagement work order

**Low-impact OT tailoring record.** Verify that the scoped OT system’s actual mission and safety impact support the low category. Trace a selected Appendix F safeguard across a field asset and the engineering workstation that manages it.

Use the low-impact material in Appendix F of [SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final). NIST lists it in the [current overlay repository](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/scor-overview/current-overlays). The Rev. 4 initial public draft is a change-watch item.

Before applying the low-impact OT overlay, have the process owner verify the underlying impact categorization. Document whether disruption of a connected component could invalidate the low-impact assumption. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf)

## Engagement focus

Use this engagement only after accountable owners document the OT system boundary, the low-impact determination, operational dependencies, and the authority context for applying the overlay. Maintain a controlled record of physical process relationships, assets, communications, suppliers, shared services, safety constraints, maintenance windows, emergency procedures, inherited capabilities, tailoring rationale, and material changes. Treat the overlay as partial tailoring support, not an automatic authorization or a replacement for safety, engineering, and operations decisions.

## Roles

Assign accountable leadership for impact and risk decisions, OT operations and engineering owners for process evidence, safety owners for safety constraints, security owners for cybersecurity evidence, and supplier owners for external dependencies. Operators retain architecture and asset records, operating and maintenance evidence, access and change records, test outcomes, incidents, safety-related escalation evidence, supplier records, and remediation proof.

AI may organize supplied evidence, reconcile asset and dependency records, flag missing ownership or conflicts, and draft workpapers for human review. AI cannot classify OT impact, select or tailor an overlay, approve operational or safety changes, determine authorization readiness, accept risk, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Low-impact scope and process-boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Low-impact scope and process-boundary package

- **Request and owner:** OT operations, engineering, safety, asset, and service owners provide the approved low-impact rationale, process and asset boundary, communications and shared-service map, named owners, safety constraints, maintenance windows, emergency procedures, and stated exclusions.
- **Validate and limit:** Trace a selected process-to-asset path through its named owner, communication dependency, safety constraint, and documented boundary decision. This can test whether the low-impact evidence trail is internally coherent; it cannot classify impact, prove all dependencies are known, or establish a safe operating state.

### Overlay-use and operating-safeguard package

- **Request and owner:** Security, OT engineering, operations, safety, and change owners provide the overlay-use rationale, local tailoring record, inherited-service assumptions, approved operating safeguards, access and maintenance records, exceptions, and change approvals.
- **Validate and limit:** Sample one stated safeguard dependency from its overlay-use rationale through the local implementation or inherited-service record, approved exception where applicable, and operating owner confirmation. This can assess traceability of planned use; it cannot select controls, validate all implementations, authorize a change, or replace safety review.

### Safe verification, incident, and renewal package

- **Request and owner:** OT operations, safety, security, incident, supplier, and independent-review owners provide authorized non-disruptive verification records, maintenance/test approvals and results, incident or safety-escalation handoffs, supplier support evidence, corrective actions, and scheduled review records.
- **Validate and limit:** Trace a selected approved check or event from safety authorization through observed result, operational handoff, corrective action or rationale, and review. This can support a reviewable operating record; it cannot authorize testing, determine safety, prove resilience, or accept residual risk.

## Failure branches and decisions

If the **Overlay-use and operating-safeguard package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review scope, impact, overlay rationale, safety constraints, exceptions, and open findings on the agreed schedule and before material operational changes. At the scheduled review, an independent reviewer samples the overlay record and operational evidence; auditors examine decision support without classifying the system, tailoring the overlay, directing operations, accepting risk, or making safety decisions.

## Completion and handoff

Return the indexed workpapers for **Low-impact scope and process-boundary package**, **Overlay-use and operating-safeguard package**, **Safe verification, incident, and renewal package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
