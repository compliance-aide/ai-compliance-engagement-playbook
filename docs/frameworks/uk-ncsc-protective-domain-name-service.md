# UK NCSC Protective Domain Name Service engagement guide

## Source and applicability

> Original operational guidance, not NCSC service instructions, an eligibility decision, a command to change DNS, a certification, or a compliance claim. Confirm current eligibility and operating guidance through the [NCSC Protective Domain Name Service](https://www.ncsc.gov.uk/information/pdns) and the organization’s approved security, privacy, legal, architecture, and change-management decisions.

## Ordered workflow

**Protective DNS service assurance.** Identify eligible networks and any uncovered paths. Compare intended resolver routing and service visibility with records from managed sites, remote users and approved exceptions.

### Resolve public-sector eligibility and coverage gaps

Check eligibility for the NCSC service or select a suitable private-sector provider. Reconcile sites, remote clients and devices with the actual resolver path and notification contacts. Use an approved benign test and service logs to establish coverage, record bypassed clients and retest after DNS or endpoint changes. [Source for this decision](https://www.ncsc.gov.uk/information/pdns)

## Engagement focus

Operate a governed protective-DNS service lifecycle for in-scope networks and devices. Establish service eligibility, asset and traffic scope, design decisions, authorized configuration changes, availability and failover expectations, monitoring, blocked-domain handling, user support, exception treatment, privacy considerations, suppliers, and evidence of periodic review. A blocked request, a service-status report, or use of a protective resolver does not prove complete coverage, absence of malicious activity, service availability, or compliance.

## Roles

Assign accountable executive, security, network, identity or endpoint, architecture, service-owner, privacy, legal, procurement, supplier-management, service-desk, incident-response, business-continuity, and records-management roles. Operators maintain eligibility records, approved network and device scope, architecture and configuration baselines, change approvals, monitoring and availability evidence, blocked-domain investigation records, exception and allow-list decisions, service-desk records, continuity tests, supplier assurance, and user communications.

AI may organize supplied configuration, event, and review evidence, compare approved scope with documented service coverage, flag missing ownership or overdue follow-up, and draft workpapers for human review. AI cannot determine eligibility, change DNS or endpoint settings, approve an exception or allow list, decide a block is benign, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Eligibility, protected-scope, and design package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Eligibility, protected-scope, and design package

- **Request and owner:** Security, network, endpoint, architecture, service, privacy, legal, and asset owners provide eligibility decision, approved network/device inventory, resolver and traffic-flow design, named service contacts, exclusions, dependency map, and architecture approvals.
- **Validate and limit:** Trace a selected protected network or device population to authoritative inventory, owner, approved design, eligibility decision, and stated exclusion where relevant. This supports scope traceability; it cannot determine eligibility, prove all traffic is protected, or authorize configuration.

### Configuration-change, availability, and continuity package

- **Request and owner:** Network, service, change, continuity, supplier, and security owners provide approved DNS/endpoint change records, baseline references, implementation validation, monitoring/availability records, failover design, outage tickets, and continuity-test evidence.
- **Validate and limit:** Follow a selected material change or outage from request through authorization, validation, monitoring, and recovery/follow-up evidence. This supports controlled-operation evidence; it cannot alter DNS, guarantee availability, or prove configuration completeness.

### Block-event, exception, and governance package

- **Request and owner:** Security operations, service desk, incident-response, privacy, legal, risk, and executive owners provide selected blocked-domain cases, investigation records, allow-list or exception requests, approvals, user-support records, trend measures, and management-review minutes.
- **Validate and limit:** Trace a selected block or exception from detection through accountable investigation, approved disposition, expiry/review date, and follow-up. This supports a bounded handling trail; it cannot determine maliciousness, approve an allow list, or establish absence of compromise.

## Failure branches and decisions

If the **Configuration-change, availability, and continuity package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile protected networks and device populations under the operating plan; review block events, exceptions, operational performance, privacy impact, and unresolved risks on the agreed schedule; and complete a management review after material network, endpoint, provider, DNS, remote-work, or threat changes. At the scheduled review, an independent reviewer samples scope, change, exception, and block-event evidence; auditors test the evidence trail without determining eligibility, modifying DNS, authorizing allow lists, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Eligibility, protected-scope, and design package**, **Configuration-change, availability, and continuity package**, **Block-event, exception, and governance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
