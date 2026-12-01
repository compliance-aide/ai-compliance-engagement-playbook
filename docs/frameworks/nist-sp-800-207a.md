# NIST SP 800-207A cloud-native zero-trust-access engagement guide

## Source and applicability

> Original operational guidance, not NIST zero-trust architecture content, an access-control policy, a production architecture, or a compliance claim. Confirm current material through [NIST SP 800-207A](https://csrc.nist.gov/pubs/sp/800/207/a/final) and the organization’s approved security, architecture, engineering, privacy, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-207A](https://csrc.nist.gov/pubs/sp/800/207/a/final), published September 2023.

## Ordered workflow

### Engagement work order

**Cloud-native access decision trace.** Map a multi-cloud service identity and protected resource to the policy decision and enforcement points. Verify consistent decisions and evidence on both sides of the provider boundary.

Check how workload and user identity remain bound to a request across ingress, gateways and services in different clouds. A passing perimeter authentication alone leaves inter-service access unresolved. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207A.pdf)

## Engagement focus

Operate a governed engagement for application-level zero-trust access control across in-scope cloud-native, hybrid, or multi-cloud environments. Connect service, identity, resource, and location scope to approved architecture and policy decisions, identity and enforcement dependencies, network and application interfaces, deployment and configuration evidence, access, monitoring, tests, supplier dependencies, changes, incidents, and retirement. An architecture diagram, policy extract, configuration record, test result, or audit log is evidence to assess; none alone proves access is appropriately authorized, identity assertions are reliable, a deployment is safe, or compliance.

## Roles

Assign accountable executive, security, architecture, platform and application engineering, identity and access-management operations, network operations, application and data owners, supplier-management, privacy and legal where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped service, identity, resource, and environment inventories, approved architecture and authorization decisions, enforcement and interface traceability, deployment and configuration baselines, access and audit evidence, monitoring and test records, supplier materials, exceptions, incidents, and retirement evidence.

AI may organize supplied inventory, architecture, policy, deployment, monitoring, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot define or change authorization policy, grant or revoke access, deploy workloads, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the cross-cloud workload identities, trust rules and access telemetry. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Trace one access decision over the provider boundary and identify where identity translation affects assurance.

## Failure branches and decisions

If the source records disagree with the cloud-native access decision trace, retain the conflicting versions. Ask the identity and access service owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile services, identities, resources, enforcement points, owners, environments, and suppliers under the operating plan; review authorization failures, policy or configuration changes, exceptions, incidents, and unresolved risks on the agreed schedule; and complete a management review after material architecture, identity, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples scope-to-policy-to-enforcement-to-review traceability; auditors test supplied evidence without granting access, changing authorization policy, deploying workloads, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Deliver the cloud-native access decision trace to the identity and access service owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
