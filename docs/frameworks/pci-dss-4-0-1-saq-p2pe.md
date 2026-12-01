# PCI DSS v4.0.1 SAQ P2PE engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, a solution-status decision, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Match the precise deployed solution and device models to a PCI-listed P2PE solution. Confirm who receives the decrypted data and the rest of the merchant environment. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Use the merchant-specific P2PE Instruction Manual to review device receipt, inventory, inspection, tamper escalation, replacement and return. Compare devices physically observed with location and chain-of-custody records.
2. **Verify the claim.** Follow one replacement from serial-number receipt through activation and decommissioning. Reopen scope for an unmatched device, manual key-entry fallback or unlisted solution.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat SAQ P2PE as a conditional validation path that depends on a documented payment environment and appropriately governed point-to-point encryption solution. Maintain a current record of payment devices, locations, transaction paths, solution and provider relationships, deployment and key-management boundaries, connected systems, account-data exposure, operational changes, and incident evidence. Record the authoritative source for solution status and the recipient's instructions. Do not infer reduced scope merely from encryption; pause and obtain a human scope decision when the facts or provider evidence change.

## Roles

Assign accountable owners for payment operations, physical and technical operations, security, key and device management, vendor management, finance, and incident response. Operators retain device and location inventory, solution deployment evidence, service and provider records, custody and maintenance records, access and change documentation, training, test results, exceptions, and incident artifacts. Auditors examine those records without determining solution status, scope, or management's attestation.

AI may organize supplied evidence, reconcile payment devices and solution records, identify gaps or contradictory documentation, and draft workpapers for human review. AI cannot determine solution status, select the SAQ, decide eligibility or PCI DSS scope, approve a deployment, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Confirm who owns the SAQ P2PE eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ P2PE eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

**Handle legacy data and an expired listing.** During a terminal migration, inspect older electronic archives, call recordings and exports for account-data storage using authorized records. Validate implementation of the solution provider’s P2PE Instruction Manual across all relevant sites. If the solution’s validation has expired, retain the listing status and obtain the acquirer or brand’s eligibility decision. [PCI SSC FAQ 1247](https://www.pcisecuritystandards.org/faqs/1247/)

If the source records disagree with the SAQ P2PE eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile the payment environment and solution evidence on the payment owner’s review schedule and after any device, provider, process, location, or network change. Before annual validation, management confirms eligibility and submission expectations with the recipient; an independent reviewer samples the scope statement and operations evidence. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ P2PE eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
