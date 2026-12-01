# NIST SP 800-204A service-mesh engagement guide

## Source and applicability

> Original operational guidance, not NIST service-mesh deployment guidance, a production architecture, a configuration authorization, or a compliance claim. Confirm current material through [NIST SP 800-204A](https://csrc.nist.gov/pubs/sp/800/204/a/final) and the organization’s approved security, architecture, engineering, privacy, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-204A](https://csrc.nist.gov/pubs/sp/800/204/a/final), published May 2020.

## Ordered workflow

### Engagement work order

**Service mesh coverage workpaper.** Review the service-mesh trust boundary and workload identity issuance. Trace a policy change to observed service-to-service enforcement and note workloads outside the mesh.

Distinguish the mesh control plane and data plane. Compare the policies declared centrally to those actually applied across workloads, including services or paths outside the mesh. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204A.pdf)

## Engagement focus

Operate a governed engagement for in-scope service-mesh deployments supporting microservices. Connect service and workload inventory to approved architecture, identity and communication decisions, mesh components and policy dependencies, deployment and configuration evidence, access, monitoring, resilience, testing, third-party components, changes, incidents, and retirement. An architecture diagram, policy extract, deployment record, test result, or audit log is evidence to assess; none alone proves service communication is protected, policies are correctly enforced, a deployment is safe, or compliance.

## Roles

Assign accountable executive, security, architecture, platform and microservices engineering, identity and access-management operations, application and data owners, supplier-management, privacy and legal where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped service and mesh inventories, approved architecture and policy decisions, workload and interface traceability, deployment and configuration baselines, access and audit evidence, monitoring and resilience-test records, supplier materials, exceptions, incidents, and retirement evidence.

AI may organize supplied inventory, architecture, policy, deployment, monitoring, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select a service-mesh architecture, change policy or configuration, grant access, deploy workloads, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the service-mesh deployment inventory, trust policy and workload telemetry. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Check whether traffic from workloads outside the mesh falls outside the stated policy coverage.

## Failure branches and decisions

If the source records disagree with the service mesh coverage workpaper, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile services, mesh components, owners, policies, interfaces, and suppliers under the operating plan; review policy or configuration changes, communication failures, exceptions, incidents, and unresolved risks on the agreed schedule; and complete a management review after material architecture, platform, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples service-to-policy-to-deployment-to-review traceability; auditors test supplied evidence without changing mesh policy, granting access, deploying workloads, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Deliver the service mesh coverage workpaper to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
