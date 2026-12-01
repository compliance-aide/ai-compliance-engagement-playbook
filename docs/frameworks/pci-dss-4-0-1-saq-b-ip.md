# PCI DSS v4.0.1 SAQ B-IP engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Identify standalone IP-connected PTS-approved point-of-interaction terminals. Verify terminal type, connectivity and absence of electronic card-data storage against all SAQ conditions. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Map device serial, model, network location and approved configuration from asset records to a site walkthrough. Check the segmentation and device-substitution procedures with the operator.
2. **Verify the claim.** Trace a terminal replacement through receipt, approved connection and inspection. Escalate unexpected connectivity or an unlisted model before relying on the route.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat SAQ B-IP as a distinct, conditional validation profile. Establish a written scope record that identifies in-scope payment channels, internet-connected payment components, their networks and locations, supporting services, provider boundaries, account-data exposure, and the exact basis for profile eligibility. Keep that record synchronized with asset, connection, change, vendor, testing, and incident evidence. Do not collapse the broader PCI DSS program into the profile workflow; the profile, scope, and submission authority must be confirmed by accountable people and the receiving entity.

## Roles

Assign accountable owners for payment operations, network and device administration, security, physical operations, vendor management, finance, and incident response. Operators keep inventories, network and transaction-path records, configuration and maintenance evidence, provider documentation, access records, test results, exceptions, and incident artifacts. Auditors test evidence and review rigor without selecting the profile or making an attestation.

AI may organize supplied evidence, reconcile inventories and change records, flag missing or conflicting documentation, and prepare review workpapers for human review. AI cannot select a profile, decide eligibility or PCI DSS scope, approve payment infrastructure, determine compliance, attest for management, or replace independent review.

## Before starting

**Check the PCI device class.** Match the physical model and its approval to the PCI PTS listing. SCR and SCRP readers are outside B-IP. Verify the permitted device types in the network zone, the direct IP path to the processor and that other merchant systems do not receive the data. Keep the topology and listing details for each device configuration. [PCI SSC instructions, printed page 18](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=22)

Confirm who owns the SAQ B-IP eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ B-IP eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ B-IP eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review scope and operational evidence on the payment owner’s review schedule and after a payment device, network, location, provider, or channel change. Before annual validation, management confirms profile eligibility with the submission recipient; an independent reviewer samples assets, payment paths, and evidence to assess whether the stated boundary operated. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ B-IP eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
