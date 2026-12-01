# NIST SP 800-201 cloud-forensic-readiness engagement guide

## Source and applicability

> Original operational guidance, not NIST guidance, legal advice, a forensic conclusion, a provider authorization, or a compliance claim. Confirm current material through [NIST SP 800-201](https://csrc.nist.gov/pubs/sp/800/201/final) and the organization’s approved cloud, legal, privacy, records, security, and incident-response decisions.

Publisher record checked December 1, 2026. [NIST SP 800-201](https://csrc.nist.gov/pubs/sp/800/201/final), published July 2024.

## Ordered workflow

### Engagement work order

**Cloud forensic readiness plan.** Map cloud evidence sources to owners, tenants, regions, retention and lawful access. Trace a synthetic incident request from preservation through export integrity and chain of custody.

Map a foreseeable investigation need to cloud forensic challenges, available capabilities and the party controlling them. Where the customer cannot acquire a required record, evaluate provider cooperation and preservation before an incident. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-201.pdf#page=19)

## Engagement focus

Maintain cloud forensic readiness that connects material cloud services, shared-responsibility assumptions, data and evidence sources, provider capabilities, access paths, preservation methods, investigation handoffs, and known gaps. Use the reference architecture to structure evidence planning across cloud environments, not to assume that a tenant has access to provider-held evidence or that technical artifacts settle legal, contractual, or investigative questions.

## Roles

Assign accountable executive, cloud, security, platform, application, data, privacy, legal, records-management, procurement, supplier-management, incident-command, and service-owner roles. Operators maintain cloud-service inventories, responsibility matrices, evidence-source maps, access and preservation procedures, provider-support records, retention approvals, exercise results, unresolved gaps, and remediation status.

AI may organize supplied cloud-evidence records, identify missing responsibility or source mappings, flag stale provider artifacts, and draft workpapers for human review. AI cannot access cloud accounts without authorization, preserve or alter evidence, determine legal discovery duties, make an investigative finding, approve a provider arrangement, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Cloud scope, responsibility, and evidence-source package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Cloud scope, responsibility, and evidence-source package

- **Request and owner:** Cloud, platform, application, data, security, privacy, records, procurement, supplier, and service owners provide cloud-service inventory, tenancy/account map, data and service criticality records, shared-responsibility matrix, evidence-source map, and identified access or capability gaps.
- **Validate and limit:** Trace one material cloud service from owner and data/service context through its responsibility assignment and stated evidence sources, including provider-held boundaries. This can assess documented readiness assumptions; it cannot prove evidence availability or resolve contractual or legal access rights.

### Preservation, access, and provider-handoff package

- **Request and owner:** Cloud, security, incident-command, legal, privacy, records, identity, and supplier owners provide approved preservation/access procedures, authorization paths, provider-support contacts and commitments, retention settings/decisions, exercise records, and access-test outcomes.
- **Validate and limit:** Walk one authorized readiness scenario from trigger through human approval, preservation/access procedure, provider handoff, and recorded result or limitation. This can test a documented handoff path; it cannot preserve evidence, compel a provider, determine discovery duties, or establish chain-of-custody sufficiency.

### Gap governance, exercise, and improvement package

- **Request and owner:** Risk, cloud, incident-command, legal, privacy, records, supplier, service, and independent-review owners provide gap register, approved compensating measures, exercise observations, corrective-action records, supplier follow-up, retest evidence, and management decisions.
- **Validate and limit:** Trace a selected readiness gap or exercise finding to its accountable owner, human decision, limitation, target date, and follow-up/retest. This can support improvement governance; it cannot accept risk, certify readiness, or make an investigative or legal finding.

## Failure branches and decisions

If the **Preservation, access, and provider-handoff package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review material cloud services, provider capabilities, evidence assumptions, and access paths under the operating plan; test representative preservation and provider-handoff scenarios on the agreed schedule and after material provider, architecture, data, or contract changes. At the scheduled review, an independent reviewer samples readiness and exercise artifacts; auditors test the evidence trail without accessing data outside authority, directing an investigation, approving provider arrangements, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Cloud scope, responsibility, and evidence-source package**, **Preservation, access, and provider-handoff package**, **Gap governance, exercise, and improvement package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
