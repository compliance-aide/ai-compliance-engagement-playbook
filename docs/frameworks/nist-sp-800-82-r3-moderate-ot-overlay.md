# NIST SP 800-82 Revision 3 moderate-impact OT overlay engagement guide

## Source and applicability

> Original operational guidance, not NIST overlay or control text, a system-impact decision, an OT safety decision, a tailoring decision, or a compliance claim. Confirm current material through the [NIST SP 800-82 Revision 3 OT overlay](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/scor-overview/current-overlays) and applicable authority direction.

## Ordered workflow

### Engagement work order

**Moderate-impact OT control disposition.** Confirm moderate category and process dependencies, then apply Appendix F tailoring under operations and safety ownership. Trace an approved remote maintenance event to authorization, activity record and revocation.

Use the moderate-impact material in Appendix F of [SP 800-82 Rev. 3](https://csrc.nist.gov/pubs/sp/800/82/r3/final). NIST lists it in the [current overlay repository](https://csrc.nist.gov/projects/risk-management/sp800-53-controls/scor-overview/current-overlays). The Rev. 4 initial public draft is a change-watch item.

Reconcile the moderate OT overlay with the selected baseline, process dependencies and site-specific tailoring. Compare the controls protecting vendor remote access with actual maintenance authorization and session closure. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-82r3.pdf)

## Engagement focus

Use this engagement only after accountable owners document the OT system boundary, the moderate-impact determination, process and service dependencies, safety constraints, and the authority context for applying the overlay. Maintain a controlled record of physical processes, assets, communications, suppliers, shared services, access paths, maintenance windows, emergency procedures, inherited capabilities, tailoring rationale, exceptions, and material changes. The overlay supports partial tailoring; it does not authorize operation, set safety tolerances, or replace engineering and operations judgment.

## Roles

Assign accountable leadership for impact and risk decisions, OT engineering and operations owners for process evidence, safety owners for safety constraints, security owners for cybersecurity evidence, and supplier owners for external dependencies. Operators preserve architecture, asset, interconnection, access, maintenance, change, test, incident, safety-escalation, supplier, and remediation evidence.

AI may organize supplied evidence, reconcile asset and dependency records, flag missing ownership or conflicts, summarize remediation, and draft workpapers for human review. AI cannot classify OT impact, select or tailor an overlay, approve operational or safety changes, determine authorization readiness, accept risk, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Moderate-impact process and dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Moderate-impact process and dependency package

- **Request and owner:** OT engineering, operations, safety, asset, network, and service owners provide the approved moderate-impact rationale, physical-process and asset boundary, interconnection and shared-service map, critical communications, recovery dependencies, safety constraints, maintenance windows, and emergency procedures.
- **Validate and limit:** Trace one material process through supporting assets, an external or shared dependency, safety constraint, named owner, and stated recovery or emergency assumption. This can test whether a material dependency record is coherent; it cannot determine impact, completeness, safe operation, or recovery success.

### Tailoring, access, and maintenance-control package

- **Request and owner:** Security, OT engineering, operations, safety, identity, supplier, and change owners provide overlay-use and tailoring rationale, inherited-capability assumptions, access pathways and approvals, remote-support conditions, maintenance/change records, exceptions, and compensating-measure decisions.
- **Validate and limit:** Sample one remote-support or maintenance path from approved operating condition through access authorization, change or work record, safety constraint, and documented exception where relevant. This can evaluate evidence traceability; it cannot authorize access, decide tailoring, or demonstrate that every pathway is secure.

### Authorized assurance and remediation package

- **Request and owner:** OT operations, safety, security, incident, supplier, risk, and independent-review owners provide safe-test authorizations, non-disruptive verification outputs, incident and safety escalation records, corrective-action tracking, retest or rationale, and scheduled management review.
- **Validate and limit:** Trace a selected issue or approved check from safety authorization through result, responsible owner, remediation evidence, retest or documented limitation, and human review. This can support a reviewable improvement record; it cannot prove comprehensive security, establish safety, or accept residual risk.

## Failure branches and decisions

If the **Tailoring, access, and maintenance-control package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review scope, impact, overlay rationale, exceptions, safety constraints, dependencies, and open findings on the agreed schedule and before material operational changes. At the scheduled review, an independent reviewer samples the overlay record and critical operating evidence; auditors test decision support without classifying the system, tailoring the overlay, directing operations, accepting risk, or making safety decisions.

## Completion and handoff

Return the indexed workpapers for **Moderate-impact process and dependency package**, **Tailoring, access, and maintenance-control package**, **Authorized assurance and remediation package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
