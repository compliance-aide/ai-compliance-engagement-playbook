# PCI DSS v4.0.1 SAQ D for Merchants engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Document the merchant role and all channels when the recipient accepts self-assessment and a narrower SAQ is unsuitable. Obtain the recipient’s written reporting expectation. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Build the scoped system and requirement matrix from the full merchant environment, including connected systems and shared responsibilities. Draft or revise relevant payment-security procedures and assign recurring controls.
2. **Verify the claim.** Walk one card-data flow and reconcile systems touched to assessment coverage. For each applicability exception record the rationale, evidence locator and reviewer. Track failures to a dated retest.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat the merchant SAQ D workflow as a comprehensive, profile-specific self-assessment program—not as a substitute for an accurate PCI DSS scope decision or a generic control checklist. Maintain a controlled scope statement covering payment acceptance, account-data flows, merchant systems and services, people, locations, access, third parties, connected environments, and material changes. Keep the evidence register traceable to responsible owners, the annual assessment record, risk and exception decisions, and recipient requirements. Escalate scope or eligibility ambiguity to management and the receiving entity before a submission is prepared.

## Roles

Set accountable ownership across payment operations, technology, security, engineering, physical operations, vendor management, finance, privacy, legal, and incident response. Operators preserve architecture and data-flow records, assets, access reviews, configurations, changes, testing, vulnerability and incident records, provider evidence, training, and remediation proof throughout the year. Management reviews scope, overdue evidence, exceptions, and remediation quarterly. Auditors test evidence and assessment discipline without deciding scope, accepting risk, or attesting for management.

AI may organize supplied evidence, trace records to scope and ownership, flag missing or inconsistent documentation, summarize remediation status, and draft workpapers for human review. AI cannot select the SAQ, decide eligibility or scope, approve compensating measures, determine compliance, attest for management, or replace independent review.

## Before starting

**Handle a partially assessed merchant.** If merchant systems receive card data or retain it electronically, or additional applicable requirements fall outside a shorter form, review D eligibility. Document all applicable entries. For a recipient-requested limited assessment, keep the tested subset, justified exclusions and the resulting partial validation visible in the AOC. [PCI SSC instructions, printed page 23](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=27)

Confirm who owns the SAQ D Merchant eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ D Merchant eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ D Merchant eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Before annual submission, an independent reviewer tests a risk-based sample across the merchant environment and reports factual results to management; management confirms the selected profile and attestation route with the recipient. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ D Merchant eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
