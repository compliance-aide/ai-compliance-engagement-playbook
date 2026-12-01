# NIST SP 800-131A Revision 2 cryptographic-transition engagement guide

## Source and applicability

> Original operational guidance, not NIST transition guidance, an algorithm-selection decision, a migration authorization, or a compliance claim. Confirm current material through [NIST SP 800-131A Revision 2](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final) and the organization’s approved cryptography, security, architecture, legal, procurement, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-131A Rev. 2](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final), published March 2019. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Algorithm transition matrix.** Record algorithm, key length, purpose and legacy compatibility across services. Separate new protection from processing previously protected data and justify migration timing for each use.

Classify every algorithm by operation and date. Determine whether restrictions concern generating new protection, processing legacy data, or both before scheduling retirement of a verifier or decryptor. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-131Ar2.pdf)

## Engagement focus

Run a governed transition program for in-scope cryptographic algorithms, key lengths, implementations, and dependent services. Connect the transition rationale and scoped inventory to approved target-state decisions, system and protocol dependencies, data and interoperability impacts, supplier posture, migration sequencing, implementation changes, validation, exceptions, residual-risk decisions, incident response, decommissioning, and evidence retention. A discovery record, vendor statement, migration plan, test result, or configuration extract is evidence to assess; none alone proves an approved transition path, successful cutover, suitable cryptography, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and data owners, key-management operations, procurement, supplier-management, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain a scoped cryptographic inventory, approved transition decisions and milestones, dependency and data-impact records, target-state and migration designs, supplier commitments, implementation and validation evidence, exception and residual-risk records, rollback and incident materials, decommissioning evidence, and retained decision history.

AI may organize supplied inventory, dependency, milestone, supplier, test, and review evidence, identify missing owners or overdue transition decisions, and draft workpapers for human review. AI cannot select cryptographic algorithms or key lengths, change configurations, authorize a migration or exception, access or derive keys, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the algorithm and key-length inventory, purpose and migration milestones. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Test the source and target configurations separately, including historical validation needs for old records.

## Failure branches and decisions

If the source records disagree with the algorithm transition matrix, retain the conflicting versions. Ask the cryptographic implementation owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile inventory coverage, dependencies, owners, milestones, and supplier posture under the operating plan; review emerging cryptographic risks, missed milestones, configuration changes, exceptions, incidents, and unresolved risks on the agreed schedule; and complete a management review after material algorithm, key-length, provider, product, threat, or publication changes. At the scheduled review, an independent reviewer samples discovery-to-decision-to-transition-to-review traceability; auditors test supplied evidence without selecting algorithms, changing cryptographic configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Deliver the algorithm transition matrix to the cryptographic implementation owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
