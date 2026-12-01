# NIST SP 800-128 security-focused configuration-management engagement guide

## Source and applicability

> Original operational guidance, not NIST guidance, a production-change authorization, a configuration approval, or a compliance claim. Confirm current material through [NIST SP 800-128](https://csrc.nist.gov/pubs/sp/800/128/upd1/final) and the organization’s approved security, engineering, change, and risk decisions.

Publisher record checked December 1, 2026. [NIST SP 800-128](https://csrc.nist.gov/pubs/sp/800/128/upd1/final), published August 2011 (includes updates as of 10-10-2019).

## Ordered workflow

### Engagement work order

**Configuration baseline deviation register.** Trace an approved baseline change through review, authorized deployment, observed configuration and rollback readiness. Identify assets missing from drift reporting before accepting coverage.

Validate that a baseline change was assessed for security impact, authorized, implemented and monitored. Reconcile emergency deviations to a decision and an updated baseline or rollback. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-128.pdf#page=31)

## Engagement focus

Operate security-focused configuration management that connects material systems to secure baselines, configuration ownership, approved change paths, monitoring, variance analysis, exceptions, remediation, and service impacts. Treat configuration evidence as a managed assurance record, not as proof that every instance is secure or that a proposed, emergency, or automated change is approved.

## Roles

Assign accountable executive, security, platform, network, application, cloud, change-management, service-owner, risk, and supplier-management roles. Operators maintain system and baseline inventories, configuration standards, change records, assessment evidence, variance and exception records, monitoring outputs, rollback records, supplier evidence, and remediation status.

AI may organize supplied configuration and change evidence, identify stale reviews or missing ownership, correlate variances with recorded services, and draft workpapers for human review. AI cannot alter configurations, authorize production changes, approve a baseline, accept risk or an exception, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Asset, baseline, and ownership package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Asset, baseline, and ownership package

- **Request and owner:** Platform, network, application, cloud, and service owners provide in-scope asset inventories, approved baseline identifiers, configuration-owner assignments, applicability decisions, dependency maps, and baseline review dates.
- **Validate and limit:** Trace a selected production-relevant asset to its accountable owner, applicable baseline, dependency context, and review record. This assesses accountability and traceability; it cannot approve a baseline or confirm every setting is correctly implemented.

### Change, variance, and rollback package

- **Request and owner:** Change-management, engineering, security, and operations owners provide approved change records, pre-change checks, implementation records, variance analyses, exception decisions, rollback plans/results, and service-impact records.
- **Validate and limit:** Sample a normal, emergency, or failed change from request through human approval, implementation record, variance disposition, and rollback or verification evidence. This cannot authorize, execute, or retrospectively approve a change.

### Monitoring, remediation, and assurance package

- **Request and owner:** Security monitoring, service, risk, supplier-management, and independent-review owners provide configuration assessment outputs, alert/variance tickets, remediation evidence, supplier attestations where applicable, exception register, and sampled-review workpapers.
- **Validate and limit:** Trace sampled variance to detection date, owner, severity rationale, human disposition, remediation or approved exception, and follow-up check. This cannot accept residual risk, certify supplier evidence, or conclude compliance.

## Failure branches and decisions

If the **Change, variance, and rollback package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review material baselines, variance assumptions, exceptions, and high-impact changes under the operating plan; test representative baseline deployment, change, detection, and rollback paths on the agreed schedule and after material architecture, service, supplier, or tooling changes. At the scheduled review, an independent reviewer samples baselines through approved change evidence; auditors test the evidence trail without authorizing production changes, setting technical baselines, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Asset, baseline, and ownership package**, **Change, variance, and rollback package**, **Monitoring, remediation, and assurance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
