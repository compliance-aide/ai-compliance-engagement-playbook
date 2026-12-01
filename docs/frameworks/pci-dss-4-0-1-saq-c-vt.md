# PCI DSS v4.0.1 SAQ C-VT engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Confirm manual entry of one transaction at a time through a browser-based virtual terminal supplied by a validated provider. Identify the computing devices and establish their isolation. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** Request workstation inventory, site diagrams, provider AOC and the manual-entry and paper-handling procedure. Identify browser extensions, copy/paste and other applications that could change the flow.
2. **Verify the claim.** Compare one operator walkthrough with the approved workflow using test inputs. Batch upload, local electronic storage or another payment application triggers a new eligibility decision.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat SAQ C-VT as a conditional validation profile with a documented operating boundary. Maintain a current record of the payment channels and transaction process, payment-acceptance technology, accounts and access paths, transaction locations, network and provider dependencies, account-data exposure, and material changes. Capture the eligibility rationale with recipient instructions and do not substitute a questionnaire result for a full scope determination. Escalate new channel, device, connection, provider, process, or evidence conflicts to accountable human owners before continuation.

## Roles

Assign accountable owners for payment operations, technology, security, vendor management, finance, physical operations, and incident response. Operators retain transaction-process diagrams, device and account inventories, access and change records, provider documentation, training and support evidence, test results, exceptions, and incident artifacts. Auditors examine the evidence and review process without choosing the profile or providing management's attestation.

AI may organize supplied evidence, reconcile transaction and asset records, flag missing or inconsistent facts, and prepare review workpapers for human review. AI cannot choose an SAQ, decide eligibility or PCI DSS scope, approve payment operations, determine compliance, attest for management, or replace independent review.

## Before starting

**Check the workstation boundary.** Inspect the single-location network design, attached devices and installed software. Card readers or store-and-forward software contradict this route. Multiple authorized virtual-terminal workstations can share an isolated zone under the form’s conditions. An integrated call recorder or inbound email containing card data requires the payment owner to reassess the channel. [PCI SSC instructions, printed page 19](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=23)

Confirm who owns the SAQ C-VT eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ C-VT eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ C-VT eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile profile assumptions against live operations on the payment owner’s review schedule and immediately after material changes. Before the annual validation cycle, management confirms the profile with the submission recipient; an independent reviewer samples transaction activity and evidence to assess whether the stated profile is supported. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ C-VT eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
