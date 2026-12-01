# TX-RAMP Level 1 engagement guide

## Source and applicability

> Original operational guidance, not Texas DIR criteria, a certification claim, or an authorization decision. Confirm current scope and tier requirements through [TX-RAMP eligibility and requirements](https://dir.texas.gov/information-security/texas-risk-and-authorization-management-program-tx-ramp/tx-ramp-eligibility).

DIR describes Level 1 as the minimum for nonconfidential or low-impact agency data. Full certifications generally run three years subject to program requirements. Provisional status has a separate 18-month period. Verify published status for the offering and agency decision. [Texas DIR FAQs](https://dir.texas.gov/information-security/texas-risk-and-authorization-management-program-tx-ramp/tx-ramp-frequently)

## Ordered workflow

**Texas public-sector cloud procurement.** Obtain the agency’s information classification and service boundary. Reconcile the service with the current DIR listing, status, expiry and any provisional conditions before relying on Level 1.

## Engagement focus

Maintain a cloud-service scope record, agency and provider responsibilities, data classification decisions, evidence, material changes, assessment materials, conditions, and continuous-monitoring history appropriate to the approved tier.

## Roles

Agency and provider owners determine scope; operating teams maintain evidence; independent reviewers test traceability; Texas DIR controls the certification process. AI prepares read-only evidence maps and gap questions, but cannot select a tier, certify a service, or submit a request. Reassess scope at data, service, or architecture change and retain human approvals.

## Before starting

Agree the population, review period and custodians for **Service and agency-boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Service and agency-boundary package

- **Request and owner:** Provider product, security, privacy, and service owners, with the agency sponsor, supply the proposed service boundary, tenant/environment inventory, data-classification references, customer responsibility allocation, subservice dependencies, named custodians, and approved exclusions.
- **Validate and limit:** Trace one in-scope service component from its agency purpose through owner, data category, environment, and responsibility record. This supports evidence readiness; it cannot determine TX-RAMP eligibility, the proper tier, or the sufficiency of a boundary.

### Level-1 operating-evidence package

- **Request and owner:** Service operations, security, engineering, and supplier owners provide approved policy/process references, access and change-management records, vulnerability and incident workflow records, training/ownership evidence, supplier commitments, exception log, and remediation tracker for the selected period.
- **Validate and limit:** For a small, pre-approved sample, trace a request, change, security event, or exception to its accountable owner, time-stamped record, review/approval, and corrective action. This checks record linkage, not technical effectiveness, control conformance, or authorization readiness.

### Assessment-readiness and change package

- **Request and owner:** Agency liaison, provider security lead, legal, records, and executive owners provide the authorized engagement timeline, evidence register, source-version log, material-change record, condition/action tracker, retention constraints, and external-communication approval record.
- **Validate and limit:** Trace one proposed evidence package or material change from request through custodian, provenance, authorized review, follow-up owner, and retention boundary. This supports preparation only; it cannot submit materials, represent the agency, or certify the service.

## Failure branches and decisions

If the **Level-1 operating-evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Revisit the texas public-sector cloud procurement workpaper when its governing source, scope or operating conditions change. Record the next review date and any externally imposed deadline separately.

## Completion and handoff

Return the indexed workpapers for **Service and agency-boundary package**, **Level-1 operating-evidence package**, **Assessment-readiness and change package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
