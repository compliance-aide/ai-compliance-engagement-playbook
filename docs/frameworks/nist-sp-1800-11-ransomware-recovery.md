# NIST SP 1800-11 ransomware recovery engagement guide

## Source and applicability

> Original operational guidance, not NIST practice-guide text, a recovery command, a legal interpretation, an insurance decision, or a compliance claim. Confirm current material through [NIST SP 1800-11](https://csrc.nist.gov/pubs/sp/1800/11/final) and applicable legal, insurance, customer, and authority direction.

Publisher record checked December 1, 2026. [NIST SP 1800-11](https://csrc.nist.gov/pubs/sp/1800/11/final), published September 2020.

## Ordered workflow

### Engagement work order

**Recovery exercise and acceptance record.** Observe a recovery exercise for a protected data set. Match the selected clean recovery point to integrity checks, service dependencies, elapsed recovery time and business validation.

Compare restored content with trustworthy integrity information and business transaction records. Record how the recovery team selected a clean point before releasing recovered data to its owner. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-11.pdf)

## Engagement focus

Maintain recovery evidence for critical data, applications, configurations, business services, and dependencies that could be altered or destroyed by ransomware or another destructive event. Connect recovery objectives to known-good restore points, integrity checks, recovery sequencing, access records, investigation handoffs, service-restoration acceptance, communications, and lessons learned. Treat the practice guide as a way to organize a tested recovery capability rather than as a substitute for incident command, business decisions, or authority-specific notification and payment requirements.

## Roles

Assign accountable executive, recovery, platform, application, security, business-continuity, legal, communications, insurance, and incident-command owners. Operators maintain asset and dependency records, backup and retention evidence, restore-point validation, recovery runbooks, access and activity logs, recovery-test results, service-owner acceptance records, supplier evidence, and remediation status.

AI may organize supplied recovery evidence, identify missing owner records or test artifacts, correlate recovery steps with critical services, and draft workpapers for human review. AI cannot activate recovery, select a restore point, direct incident response, accept service restoration, decide notification or payment, determine legal obligations, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the backup selection, incident timeline and restoration validation. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Compare the selected recovery point with the corruption timeline and verify that data owners checked the recovered records.

## Failure branches and decisions

If the source records disagree with the recovery exercise and acceptance record, retain the conflicting versions. Ask the incident response and recovery lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review recovery assumptions and critical-service changes under the operating plan; test representative recovery paths on the agreed schedule and after material architecture, provider, or threat changes. At the scheduled review, an independent reviewer samples restore evidence, integrity validation, and recovery-test records; auditors test the evidence trail without directing recovery, accepting restored services, deciding notification or payment, or attesting for management.

## Completion and handoff

Deliver the recovery exercise and acceptance record to the incident response and recovery lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
