# PCI DSS v4.0.1 SAQ B engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Examine imprint-only or standalone dial-out payment channels, storage and connections. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Have the store manager reconcile each device or imprinter and paper record location against the branch inventory and physical-handling procedure.
2. **Verify the claim.** Trace a paper receipt from collection to controlled storage and disposal. An IP path, shared point-of-sale integration or electronic card-data storage requires eligibility review.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat SAQ B as a profile-specific validation workflow, not a generic PCI DSS assessment or a conclusion about payment scope. Keep a current record of the accepted payment channels, transaction paths, devices and locations, account-data handling, service providers, connectivity, supporting systems, and material changes. Preserve the completed eligibility analysis and the recipient's instructions with the evidence register. If operations do not match the selected profile, stop the questionnaire workflow and obtain a human scope and profile decision.

## Roles

Name accountable owners for payment operations, physical security, technology, security, vendor management, finance, and incident response. Operators maintain device inventory, transaction-path descriptions, provider documentation, access and maintenance records, exception records, and incident evidence. Auditors test the evidence and renewal process without choosing the profile or making management's attestation.

AI may organize supplied records, reconcile inventory and change evidence, flag missing ownership or contradictions, and draft workpapers for human review. AI cannot select the questionnaire, decide eligibility or PCI DSS scope, authorize payment operations, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

**Walk the transaction and the retained copy.** Have a branch employee show how a dummy transaction reaches the processor and where any copy goes. Confirm the dial-out terminal uses a phone line, has no internet or other merchant-system connection, and retained account data arrived on paper. Escalate an emailed receipt or an IP fallback to the channel owner for rerouting. [PCI SSC instructions, printed page 17](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=21)

Confirm who owns the SAQ B eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ B eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ B eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile the payment inventory and profile assumptions on the payment owner’s review schedule and after a new channel, device, provider, site, or connectivity change. Before annual submission, management confirms eligibility with the receiving entity; an independent reviewer samples payment operations and evidence for consistency with the stated profile. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ B eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
