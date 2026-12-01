# PCI DSS v4.0.1 SAQ A-EP engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** The merchant website can affect how customers or their data reach the processor, although the merchant site does not receive account data. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Ask the web team for page origins, checkout templates, script inventories and release history. Document the evidence that distinguishes this flow from A and from direct receipt of account data.
2. **Verify the claim.** Trace a release of payment-page code through approval, deployment, monitoring and response. Reopen eligibility if a new script or form changes where card data is received.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat SAQ A-EP as a conditional validation profile for an e-commerce environment, not as a determination that the payment flow or merchant website is out of scope. Maintain a current record of payment-page architecture, web assets, redirects or embedded payment elements, scripts and third-party dependencies, administrative access, provider responsibilities, security testing, and material changes. Preserve the eligibility rationale, applicable merchant and provider records, and the receiving entity's direction. Escalate any mismatch between the documented payment flow, website operation, and proposed profile before work proceeds.

## Roles

Assign accountable owners for commerce, payment integration, web engineering, security, vendor management, incident response, and finance. Operators retain change, dependency, test, payment-flow, provider-confirmation, access, and incident records as normal business evidence. Auditors examine evidence and assessment discipline without deciding eligibility, scope, or management's attestation.

AI may organize submitted records, identify evidence gaps and conflicts, link technical changes to scope decisions, and prepare workpapers for human review. AI cannot choose the SAQ, decide eligibility or PCI DSS scope, approve payment-page changes, determine compliance, attest for management, or replace independent review.

## Before starting

**Trace where page elements originate.** Ask the web owner to trace the origins of payment-page elements and the destination of card data using a sanitized architecture record. Verify that third-party page elements and any outsourced hosting are covered by the applicable provider compliance evidence. Escalate an unknown script origin or a merchant endpoint that receives account data before selecting A-EP. [PCI SSC instructions, printed page 16](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=20)

Confirm who owns the SAQ A-EP eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ A-EP eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ A-EP eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reassess the scope record after payment-page, checkout, script, hosting, or provider changes. Before annual validation, management confirms profile eligibility with the recipient; an independent reviewer tests a risk-based sample of scope statements and operating records. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ A-EP eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
