# NIST SP 800-204C DevSecOps service-mesh engagement guide

## Source and applicability

> Original operational guidance, not NIST DevSecOps implementation guidance, a pipeline design, a deployment authorization, or a compliance claim. Confirm current material through [NIST SP 800-204C](https://csrc.nist.gov/pubs/sp/800/204/c/final) and the organization’s approved security, architecture, engineering, privacy, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-204C](https://csrc.nist.gov/pubs/sp/800/204/c/final), published March 2022.

## Ordered workflow

### Engagement work order

**Mesh policy pipeline evidence.** Trace a service-mesh policy change through version control, build, review, rollout and rollback evidence. Check the policy installed in each scoped environment.

Compare the approved infrastructure or policy-as-code change to its built and deployed versions. Record where a manual change made the running state diverge and who reconciled it. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204C.pdf)

## Engagement focus

Operate a governed engagement for DevSecOps implementation in an in-scope microservices and service-mesh environment. Connect service and code-type inventory to approved pipeline, infrastructure, policy, and observability decisions; source and build provenance; deployment and runtime evidence; access; monitoring; tests; supplier components; changes; incidents; and retirement. A pipeline record, code or policy extract, deployment artifact, test result, or audit log is evidence to assess; none alone proves a pipeline is secure, code is trustworthy, policies are enforced, a deployment is authorized, or compliance.

## Roles

Assign accountable executive, security, architecture, platform and microservices engineering, build and release operations, identity and access-management operations, application and data owners, supplier-management, privacy and legal where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped service and pipeline inventories, approved architecture and policy decisions, source and build provenance, infrastructure and observability traceability, deployment and configuration baselines, access and audit evidence, test and monitoring records, supplier materials, exceptions, incidents, and retirement evidence.

AI may organize supplied source, pipeline, policy, deployment, monitoring, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot design or change pipelines, grant access, deploy workloads, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the policy repository, approval, deployment version and enforcement record. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Compare the approved policy revision with the one actually enforced by a workload.

## Failure branches and decisions

If the source records disagree with the mesh policy pipeline evidence, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile services, code types, pipelines, owners, policies, dependencies, and suppliers under the operating plan; review build, test, policy, deployment, or runtime failures, exceptions, incidents, and unresolved risks on the agreed schedule; and complete a management review after material architecture, pipeline, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples source-to-build-to-deployment-to-runtime-review traceability; auditors test supplied evidence without changing pipelines, granting access, deploying workloads, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Deliver the mesh policy pipeline evidence to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
