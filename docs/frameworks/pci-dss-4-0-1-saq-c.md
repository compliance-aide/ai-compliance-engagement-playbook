# PCI DSS v4.0.1 SAQ C engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Trace the internet-connected payment application, locations, network isolation and storage. Have the acquiring entity confirm the validation route. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Request the merchant application inventory, connectivity diagram, system configuration, change records and approved retention procedure. Corroborate that actual data destinations match the description.
2. **Verify the claim.** Select one payment-application update and trace approval, release, configuration and exception closure. Electronic card data retained locally or additional connectivity requires scope reassessment.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat SAQ C as a conditional validation profile with its own eligibility conditions. Document payment channels, systems and locations, transaction paths, connections, account-data handling, provider boundaries, access and change processes, security operations, and material changes. Keep profile eligibility analysis separate from the underlying PCI DSS evidence and from the required submission process. When a new system, channel, connection, data path, provider, or operational fact changes the documented boundary, stop and obtain a human decision on scope and profile eligibility.

## Roles

Name accountable owners for payment operations, information technology, security, vendor management, facilities, finance, and incident response. Operators retain inventories, diagrams, configurations, access evidence, change approvals, provider records, security testing results, exceptions, and incident artifacts. Auditors test the evidence and review process without choosing the profile or attesting for management.

AI may organize supplied evidence, reconcile asset and change records, identify missing ownership or contradictory facts, and draft workpapers for human review. AI cannot select an SAQ, decide eligibility or scope, authorize system changes, determine compliance, attest for management, or replace independent review.

## Before starting

**Prove single-store isolation.** Ask networking for routes from the point-of-sale LAN to head office and other stores. A shared cross-store environment can disqualify the route even if the payment application stores no card data. Verify the application and internet connection share the permitted local environment and preserve the recipient’s direction for any alternative. [PCI SSC instructions, printed page 20](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=24)

Confirm who owns the SAQ C eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ C eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ C eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review the scope record and evidence register on the payment owner’s review schedule and after any material payment-environment change. Before annual validation, management obtains confirmation from the submission recipient; an independent reviewer samples systems, payment paths, and evidence to assess whether the documented profile boundary operated. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ C eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
