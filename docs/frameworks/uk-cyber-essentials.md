# UK Cyber Essentials — engagement guide

## Source and applicability

> Original operational guidance, not a scheme certificate. Lock the engagement
> version and route using current [NCSC scheme resources](https://www.ncsc.gov.uk/cyberessentials/resources).

## Ordered workflow

### Field guide for the engagement

**Select the certificate and cohort.** Cyber Essentials uses a verified self-assessment. Cyber Essentials Plus adds independent technical audit. Select the questionnaire by purchase date. IASME assigns Danzell to purchases from April 27, 2026 and Willow to the previous cohort. Confirm the version and proposed scope with the certification body. [IASME question sets](https://iasme.co.uk/cyber-essentials/preview-the-self-assessment-questions-for-cyber-essentials/) · [NCSC requirements v3.3](https://www.ncsc.gov.uk/files/cyber-essentials-requirements-for-it-infrastructure-v3-3.pdf)

1. Identify the applicant, sites, networks, endpoints, cloud services and owners. For each proposed exclusion document the boundary and supporting evidence. Include cloud services used within scope and specify customer/provider responsibilities.
2. Have owners document how they configure devices, patch, manage accounts, protect against malware and administer firewalls. Reconcile inventory and software support status to dated configuration and update evidence. Examine a missed update or unmanaged account and track correction.
3. Draft answers with evidence locators for each assertion. A senior accountable person verifies the answers and an approved assessor evaluates them. For Plus, agree access and sampling with the authorized assessor. IASME requires the Plus audit within three months of the most recent basic certification and Danzell nonconformities remediated before proceeding. [IASME Plus guidance](https://ce-knowledge-hub.iasme.co.uk/space/CEKH/4412801084)
4. Record scope, certificate date and renewal date. Repeat scope and evidence checks at material changes such as a merger, new cloud tenancy or remote-working model.

## Engagement focus

Establish applicant and technical scope, including provider responsibilities.
Keep an in-scope inventory and configuration/change evidence; conduct readiness
checks against the current official material; resolve or explicitly govern
deviations; and use the authorized route for formal assessment where sought.

## Roles

System owners maintain scope and evidence. Independent reviewers and authorized scheme parties make assessment decisions. AI may keep the scope ledger, change watch, and question log; it drafts only from approved evidence and cannot submit, approve scope, or claim a certificate. Monitor change throughout the year and plan renewal from current scheme rules.

## Before starting

Agree the population, review period and custodians for **Applicant scope and responsibility ledger**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Applicant scope and responsibility ledger

- **Request and owner:** The applicant's scope statement, business-unit, network and location boundary, asset/service inventory (including end-user devices and cloud services), and provider or inherited-service responsibility record, maintained by the technical scope owner. Where a provider implements a practice, request the relevant contract, incorporated security statement, or trust-centre record and identify which party operates each planned theme.
- **Validate and limit:** Independently reconcile a selected in-scope service and endpoint to the ledger, network/service inventory, and responsible party; record omissions and access limits. This can support a bounded readiness scope. It cannot prove that a certification body will accept the scope or that every relevant asset is included. A human must obtain the certification body's agreement before using a separately managed subset; cloud services used within the defined scope must be included under v3.3.

### Configuration and supported-software operating record

- **Request and owner:** Time-bounded, read-only exports or signed reports showing device/software population, supported-version posture, update handling, secure-configuration baseline evidence, and approved exceptions, from endpoint, platform, and change-management owners. The evidence index must separately identify the five scheme themes—network boundary/firewalls, secure configuration, security-update management, user-access control, and malware protection—without reproducing the scheme's question set.
- **Validate and limit:** Trace a human-approved selection from the scope ledger to the export, configuration record, update status, and exception register; preserve source time, population coverage, and report limitations. This can support a readiness assessment of recorded posture. It cannot prove continuous operation or replace scheme assessment.

### Access, boundary, and malware-protection evidence

- **Request and owner:** Read-only administration records for accounts and privileged access, network-boundary/firewall configuration evidence, and malware-protection status or alert-handling records, from identity, network, and security-operations owners.
- **Validate and limit:** Inspect access and boundary records against the approved scope and trace a documented operational event or review to its owner and date. This can support that evidence exists for the declared operating practices; it does not prove every account is appropriate, that a control is effective in all circumstances, or that the applicant is certified.

### Readiness response and deviation workpaper

- **Request and owner:** A version-pinned log that maps proposed readiness responses to the evidence above, together with deviations, compensating measures, owner approvals, expiry dates, and remediation status, maintained by the engagement lead.
- **Validate and limit:** An independent reviewer traces each proposed response to current evidence and records unsupported statements. The workpaper can support a human readiness decision; it cannot be submitted by AI or treated as a declaration, certificate, or formal assessment result.

## Failure branches and decisions

**Resolve a failed Plus test.** Give the certification body the public-IP inventory, operating-system populations, in-scope cloud services and MFA records it needs for the technical audit. Assign a failed control to its operator. A high or critical finding requires correction and a rescan of the affected system before a pass. Verify the body’s actual result for every required test and track the time remaining in the Plus window. [IASME Plus process](https://ce-knowledge-hub.iasme.co.uk/space/CEKH/4412801084)

If the **Configuration and supported-software operating record** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Revisit the readiness response and deviation workpaper when its governing source, scope or operating conditions change. Record the next review date and any externally imposed deadline separately.

## Completion and handoff

Return the indexed workpapers for **Applicant scope and responsibility ledger**, **Configuration and supported-software operating record**, **Access, boundary, and malware-protection evidence**, **Readiness response and deviation workpaper**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
