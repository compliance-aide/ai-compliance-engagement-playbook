# PCI DSS v4.0.1 SAQ A engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Card-not-present functions are outsourced. Diagram redirects, embedded payment forms, email and telephone paths separately. Confirm who supplies every payment-capture element. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** For an embedded payment form, have the web owner substantiate the merchant-site script susceptibility eligibility criterion with appropriate techniques or provider confirmation for the actual integration. The special criterion has a different scope for redirects or fully outsourced payment links.
2. **Verify the claim.** Compare the approved integration and provider instructions with a dated, sanitized observation of the live checkout, the provider AOC and division of duties. Reassess after tag-manager, page-host or processor changes.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

[PCI SSC explanation of the embedded-form condition](https://blog.pcisecuritystandards.org/faq-clarifies-new-saq-a-eligibility-criteria-for-e-commerce-merchants)

## Engagement focus

Treat SAQ A as a conditional validation path, not a shortcut or a replacement for PCI DSS scope analysis. Maintain an explicit eligibility record covering payment channels, account-data flows, paper artifacts, merchant webpages, payment-service-provider relationships, systems in the merchant's control, and material changes. Keep the reasoning, supplied provider confirmations, and final confirmation from the acquirer or payment brand separate from the questionnaire evidence. If a fact conflicts with the proposed profile, pause the profile workflow and obtain a human scope decision.

## Roles

Name business, payment, web, security, vendor-management, privacy, and finance owners. The payment and web teams retain current diagrams, merchant-webpage change evidence, provider agreements and confirmations, incident and vulnerability records, and the documentation that supports eligibility. Auditors review the evidence trail and the assessment process without selecting the profile or attesting for management.

AI may organize the supplied evidence, compare records for missing ownership or dated gaps, trace changes to the scope record, and draft workpapers for human review. AI cannot choose the SAQ, decide eligibility, determine PCI DSS scope, approve a payment integration, attest for management, or replace independent review.

## Before starting

**Check every intake route.** Compare the processor’s validated services with the merchant’s payment links, mail/phone scripts and customer-service inbox. If staff routinely receive card details as email attachments and print them, document the electronic receipt and return the channel to scope review. Retaining paper received electronically does not satisfy the paper-only eligibility condition. [PCI SSC instructions, printed page 15](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=19)

Confirm who owns the SAQ A eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

**External scanning.** For merchant e-commerce webpages that redirect transactions to a third-party payment service provider, or embed its payment iframe, obtain the merchant’s external scan evidence from a PCI SSC Approved Scanning Vendor. Reconcile the merchant domains and IPs to the scan scope and verify passing quarterly results, correction and rescans as needed. Check significant-change rescans under the applicable requirement. Apply this work even when payment processing is fully outsourced. The script-susceptibility eligibility question above addresses a different condition. [PCI SSC FAQ 1604](https://www.pcisecuritystandards.org/faqs/1604/)

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ A eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ A eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile the scope record after any payment integration, webpage, provider, hosting, or commerce-channel change. Before the annual validation cycle, management reviews eligibility with the receiving entity; an independent reviewer samples evidence and tests whether the documented scope and operational records agree. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ A eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
