# NIST SP 800-22 Revision 1a randomness-testing engagement guide

## Source and applicability

> Original operational guidance, not NIST test-suite content, a generator certification, a cryptographic approval, or a compliance claim. Confirm current material through [NIST SP 800-22 Revision 1a](https://csrc.nist.gov/pubs/sp/800/22/r1/upd1/final) and the organization’s approved cryptography, security, architecture, legal, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-22 Rev. 1](https://csrc.nist.gov/pubs/sp/800/22/r1/upd1/final), published April 2010. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Statistical-test interpretation record.** Identify generator, sequence provenance, test assumptions and data volume. Verify the scope of the statistical results and route cryptographic suitability to separate design and entropy evaluation.

Record the statistical hypothesis, sequence population and interpretation limits for the specific generator. Route a claim of cryptographic suitability to source, design and validation evidence outside the statistical suite. [Source for this check](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-22r1a.pdf)

## Engagement focus

Operate a controlled engagement for in-scope statistical testing of random or pseudorandom outputs used in cryptographic contexts. Connect the test purpose and scope to generator and application inventory, approved methodology decisions, input and sampling provenance, execution environment, result handling, interpretation and limitations, remediation tracking, supplier dependencies, changes, incidents, and retained evidence. Statistical results are evidence to assess; they do not by themselves establish unpredictability, cryptographic soundness, a suitable generator, secure operation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, key-management operations, application and data owners, supplier-management, quality or validation, legal and privacy where relevant, change-management, incident-response, and records-management roles. Operators maintain scoped generator and application inventories, approved test plans and interpretation criteria, input-provenance and execution records, results and limitations, validation environments, supplier materials, exceptions, remediation and incident records, change decisions, and retirement evidence.

AI may organize supplied test plans, provenance, results, limitations, remediation, and review evidence, identify missing owners or stale decisions, and draft workpapers for human review. AI cannot select or certify a generator, produce protected random material, change generator configuration, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the generator identity, sequence provenance, test parameters and results. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Check whether the statistical conclusion is confined to the tested sequences and whether other assurance claims require separate evidence.

## Failure branches and decisions

If the source records disagree with the statistical-test interpretation record, retain the conflicting versions. Ask the cryptographic implementation owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile tested generators, owners, applications, dependencies, and suppliers under the operating plan; review significant results, methodology or implementation changes, exceptions, incidents, and unresolved risks on the agreed schedule; and complete a management review after material generator, cryptographic, product, provider, threat, or publication changes. At the scheduled review, an independent reviewer samples scope-to-test-to-interpretation-to-remediation traceability; auditors test supplied evidence without generating or accessing protected material, changing generator configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Deliver the statistical-test interpretation record to the cryptographic implementation owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
