# NIST SP 800-204B ABAC service-mesh engagement guide

## Source and applicability

> Original operational guidance, not NIST ABAC deployment guidance, an authorization policy, a configuration authorization, or a compliance claim. Confirm current material through [NIST SP 800-204B](https://csrc.nist.gov/pubs/sp/800/204/b/final) and the organization’s approved security, architecture, engineering, privacy, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-204B](https://csrc.nist.gov/pubs/sp/800/204/b/final), published August 2021.

## Ordered workflow

### Engagement work order

**ABAC decision provenance record.** Select an attribute-based service access policy. Reconcile the identity, attribute source and evaluation point with a dated allow/deny decision and inspect handling of stale attributes.

## Engagement focus

Operate a governed engagement for in-scope attribute-based access control in a service-mesh-supported microservices environment. Connect service, identity, attribute, and resource scope to approved authentication and authorization policy decisions, policy-enforcement dependencies, deployment and configuration evidence, access, monitoring, tests, supplier dependencies, changes, incidents, and retirement. A policy extract, architecture diagram, deployment record, test result, or audit log is evidence to assess; none alone proves access is authorized correctly, attributes are accurate, communication is protected, a deployment is safe, or compliance.

## Roles

Assign accountable executive, security, architecture, platform and microservices engineering, identity and access-management operations, application and data owners, supplier-management, privacy and legal where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped service, identity, attribute, and policy inventories, approved architecture and authorization decisions, enforcement and interface traceability, deployment and configuration baselines, access and audit evidence, monitoring and test records, supplier materials, exceptions, incidents, and retirement evidence.

AI may organize supplied inventory, architecture, policy, deployment, monitoring, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot define or change authorization policy, grant or revoke access, deploy workloads, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the access policy version, attribute issuers and decision records. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Trace an access decision to current attribute provenance and record the behavior when an attribute is absent.

## Failure branches and decisions

If the source records disagree with the ABAC decision provenance record, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile services, identities, attributes, owners, policies, interfaces, and suppliers quarterly; review authorization failures, policy or configuration changes, exceptions, incidents, and unresolved risks at least quarterly; and complete an annual management review after material architecture, identity, platform, provider, threat, or publication changes. Before annual renewal, an independent reviewer samples scope-to-policy-to-enforcement-to-review traceability; auditors test supplied evidence without granting access, changing authorization policy, deploying workloads, approving exceptions, accepting risk, or attesting for management. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the ABAC decision provenance record to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
