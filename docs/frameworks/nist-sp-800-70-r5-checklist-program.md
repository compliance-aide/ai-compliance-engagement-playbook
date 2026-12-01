# NIST SP 800-70 Revision 5 checklist-program engagement guide

## Source and applicability

> Original operational guidance, not NIST checklist content, a technical configuration instruction, a product approval, or a compliance claim. Confirm current material through [NIST SP 800-70 Revision 5](https://csrc.nist.gov/pubs/sp/800/70/r5/final) and the organization’s approved security, engineering, change, and risk decisions.

Publisher record checked December 1, 2026. [NIST SP 800-70 Rev. 5](https://csrc.nist.gov/pubs/sp/800/70/r5/final), published May 2026.

## Ordered workflow

### Engagement work order

**Checklist selection and validation record.** Pin product version, checklist authority and local tailoring. Compare the implemented configuration with the approved profile and manually validate exceptions. Check NIST’s 2026 planning note before citing FAR 39.101(c) as an acquisition duty.

Match the checklist product, release and operating environment to the deployed system. Document local tailoring and its approval before interpreting results obtained with departing values or manual checks. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-70r5.pdf)

## Engagement focus

Operate a security-configuration checklist program that selects, tailors, validates, and maintains authoritative checklists and machine-readable content for owned technology. Connect each checklist to the relevant product, environment, version, owner, approved baseline, deployment and validation evidence, exceptions, change records, and refresh cycle. Treat checklist content and automated results as technical inputs; actual configuration, tailoring, approval, and production deployment remain accountable human decisions.

## Roles

Assign accountable executive, security, platform, endpoint, network, application, cloud, configuration-management, change-management, risk, and supplier-management roles. Operators maintain technology inventories, checklist selection and tailoring records, baseline approvals, validation evidence, exceptions, deployment and rollback records, content-version monitoring, supplier evidence, and remediation status.

AI may organize supplied checklist and validation evidence, flag stale content versions or missing ownership, correlate records with owned technology, and draft workpapers for human review. AI cannot alter systems, select a final baseline alone, approve tailoring, authorize production changes, accept risk or an exception, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Technology population and checklist-selection package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Technology population and checklist-selection package

- **Request and owner:** Configuration-management, platform, endpoint, network, cloud, and application owners provide the authorized technology inventory, product/version/environment attributes, applicable checklist-source references, selection rationale, content provenance, and accountable baseline owner.
- **Validate and limit:** Independently select a technology instance and trace it to the inventory record, approved checklist choice, source/version reference, and responsible owner. This checks sample traceability; it does not prove the population is complete, the source is current, or the checklist is sufficient.

### Tailoring, approval, and deployment package

- **Request and owner:** Baseline, engineering, change, and service owners provide tailoring rationale, approved baselines, change records, deployment/rollback references, exception decisions, and production validation criteria.
- **Validate and limit:** Trace one selected baseline setting or justified deviation from approved tailoring through change authorization, deployment evidence, validation output, and rollback or exception record. This cannot validate all settings, authorize a change, or show that a host remains continuously compliant.

### Validation, content maintenance, and remediation package

- **Request and owner:** Operators and security owners provide test method/scope, results and limitations, content update monitoring, failed-result records, remediation tickets, retest results, supplier notices, and management review.
- **Validate and limit:** Reperform the approved trace for one selected validation result from target, source content/version, execution record, limitation, remediation, and retest or open status. This validates a transparent sample, not overall technical effectiveness or a certification.

## Failure branches and decisions

If the **Tailoring, approval, and deployment package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review material checklist coverage, baseline assumptions, exceptions, and content updates under the operating plan; test representative selection, tailoring, deployment, validation, and rollback paths on the agreed schedule and after material product, service, provider, or architecture changes. At the scheduled review, an independent reviewer samples records from checklist selection through validation; auditors test the evidence trail without authoring technical baselines, changing systems, approving production changes, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Technology population and checklist-selection package**, **Tailoring, approval, and deployment package**, **Validation, content maintenance, and remediation package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
