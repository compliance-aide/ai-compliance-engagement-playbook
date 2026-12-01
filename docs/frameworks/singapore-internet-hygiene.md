# Singapore Internet Hygiene engagement guide

## Source and applicability

> Original operational guidance, not CSA criteria, an Internet Hygiene Rating, or a public assurance claim. Confirm current official resources through the [Cyber Security Agency of Singapore Internet Hygiene Portal](https://www.csa.gov.sg/resources/internet-hygiene-portal/).

## Ordered workflow

**External service posture review.** Confirm asset ownership and authorized observation scope. Compare published service settings and hygiene observations to the intended domain and time, then retest after the owner’s correction.

### Check what a domain rating covered

Record the exact domain, email/web services, assessment date and tests used for the Internet Hygiene Rating. Verify any fix on the affected service and rerun the relevant external check. A rating for a marketing domain leaves other sending domains, internal systems and untested services outside the result. [Source for this decision](https://www.csa.gov.sg/resources/internet-hygiene-portal/internet-hygiene-rating/)

## Engagement focus

Maintain an evidence record for internet-facing services: approved domains and services, accountable owners, permitted assessment results, remediation, configuration changes, supplier dependencies, retests, and communications.

## Roles

Service owners maintain scope; security and operations teams validate remediation; independent reviewers test evidence traceability. AI can organize approved assessment records, surface aging issues, and draft review questions, but cannot run unapproved scans, change internet-facing systems, determine a rating, or make public claims.

## Before starting

Agree the population, review period and custodians for **Internet-facing scope and ownership package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Internet-facing scope and ownership package

- **Request and owner:** Service, network, cloud, DNS, and security owners provide an approved domain, IP, certificate, hosting, service, and supplier inventory; business criticality; accountable owners; authorization boundaries; and documented scope changes.
- **Validate and limit:** Trace a selected public endpoint to an approved inventory entry, owner, business purpose, hosting/supplier context, and review date. This supports scope traceability; it cannot discover all exposed assets, authorize testing, or determine program coverage.

### Authorized assessment, remediation, and retest package

- **Request and owner:** Security and operations owners provide authorized assessment outputs, finding intake, severity/risk review, change approvals, remediation evidence, rollback references, retest records, and exceptions.
- **Validate and limit:** Trace a selected finding through authorization, source result, human triage, remediation/change evidence, retest, and closure authority. This supports a controlled remediation history; it cannot prove absence of weaknesses, override an outage decision, or establish a rating.

### Communications, supplier, and governance package

- **Request and owner:** Security, legal, supplier, communications, and leadership owners provide supplier escalation records, management review, public-claim approvals, source-change watch, remediation metrics, and annual scope review.
- **Validate and limit:** Trace a selected supplier escalation or external statement to supporting facts, authority, limitation, and follow-up. This supports accountable communications; it cannot make a public rating claim or replace independent review.

## Failure branches and decisions

If the **Authorized assessment, remediation, and retest package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review scope and results on a cadence and after material domain or service changes, with human approval for all external communications. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Return the indexed workpapers for **Internet-facing scope and ownership package**, **Authorized assessment, remediation, and retest package**, **Communications, supplier, and governance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
