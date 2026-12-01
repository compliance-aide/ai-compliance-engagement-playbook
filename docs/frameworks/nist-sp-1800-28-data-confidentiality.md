# NIST SP 1800-28 data-confidentiality engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, a security architecture, a breach conclusion, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-28](https://csrc.nist.gov/pubs/sp/1800/28/final) and the organization's approved security, privacy, legal, risk, financial, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-28](https://csrc.nist.gov/pubs/sp/1800/28/final), published February 2024.

## Ordered workflow

### Engagement work order

**Data-confidentiality exposure and ownership register.** Trace one sensitive information flow across repositories and endpoints. Compare classifications and authorized access against actual sharing and retention, including derivative copies.

Compare discovery and classification results with an independent repository population. Follow one sensitive file to a downstream copy and capture whether the intended protective policy followed it. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-28.pdf)

## Engagement focus

Manage a year-round engagement for identifying and protecting important data and supporting assets against confidentiality attacks. Maintain traceability among data types, locations, systems, identities, interfaces, business uses, owners, suppliers, attack scenarios, protections, monitoring, recovery dependencies, and evidence. Prioritize based on approved business and risk decisions; do not treat a data inventory, tool report, architecture diagram, or vendor statement as standalone proof that data is protected.

Record the protection strategy and its limits for material data paths: discovery and classification evidence, access and privilege decisions, authentication and administrative safeguards, encryption and key-management dependencies, endpoint and cloud controls, logging and alerting, supplier responsibilities, exceptions, incidents, testing, and improvement work. Keep assumptions and unknowns visible so prioritization does not imply certainty about every data location or exposure path.

## Roles

Business, data, security, privacy, technology, identity, cloud, endpoint, supplier, legal, risk, incident-response, records, and finance owners establish scope and make accountable decisions. Operators maintain inventories, ownership and data-flow links, approved protection requirements, configuration and access evidence, monitoring records, supplier materials, exceptions, incident records, test results, remediation plans, and review history.

Independent reviewers sample a critical data path from inventory and approved requirements through technical evidence, exception handling, and leadership review, testing traceability and currency. Auditors evaluate supplied evidence without identifying protected data categories, choosing safeguards, operating systems, approving access, accepting risk, making legal or financial conclusions, or issuing an attestation. AI may organize supplied inventories and evidence, flag missing owners or stale reviews, summarize data-path records, draft workpapers, and prepare review questions. AI cannot decide data classification, determine adequate protection, grant access, select or approve safeguards, accept risk, make legal or financial conclusions, or attest to conformance.

## Before starting

Request the sensitive-data flow, classification decision and access evidence. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Check an overlooked copy or export against the scope of the stated confidentiality safeguards.

## Failure branches and decisions

If the source records disagree with the data-confidentiality exposure and ownership register, retain the conflicting versions. Ask the incident response and recovery lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile critical-data scope, ownership, access evidence, supplier dependencies, and open actions on the agreed schedule; review material changes and incidents promptly; and conduct an annual protection-strategy review.

## Completion and handoff

Deliver the data-confidentiality exposure and ownership register to the incident response and recovery lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
