# PCI DSS v4.0.1 SAQ D for Service Providers engagement guide

## Source and applicability

> Original operational guidance, not PCI SSC content, payment-brand direction, an eligibility decision, an attestation, or a compliance claim. Confirm the current [PCI DSS v4.0.1 SAQ resources](https://www.pcisecuritystandards.org/document_library/) and validation instructions with the entity that receives the submission.

## Ordered workflow

### Field guide for the engagement

**Qualify the route.** Confirm the entity is acting as a service provider and is permitted to self-assess. Capture each service, customer dependency, hosting boundary and any separate merchant role. Treat these as triage questions. Compare the environment against every eligibility condition in the current form and obtain the recipient's reporting instructions. [PCI SSC eligibility guidance](https://www.pcisecuritystandards.org/faqs/1443/) · [current forms](https://www.pcisecuritystandards.org/document_library/)

1. **Evidence and ownership.** For each service, split provider, customer and downstream-party responsibilities. Inspect current third-party AOCs and reconcile actual service, location and period coverage. Document how customers receive responsibility information.
2. **Verify the claim.** Trace one customer-facing assurance assertion to an operating record for the service and period. Record any coverage gap, remedy and retest before management considers its service-provider AOC.
3. **Close and monitor.** Map observations and exceptions to the applicable SAQ entries. Record the manager's decision, signed AOC and delivery receipt in the private engagement file. If eligibility fails, pause that form and return to the [PCI validation route](pci-dss-4-0-1.md).

## Engagement focus

Treat the service-provider SAQ D workflow as a comprehensive assessment of the provider's actual services and responsibilities, not as a generic customer questionnaire. Maintain a controlled scope record for offered services, customer and subcontractor boundaries, account-data flows, hosted and managed components, administrative access, locations, service changes, incidents, contractual commitments, and customer-assurance evidence. Clearly distinguish provider-operated controls from customer responsibilities and from contract-specific representations. Escalate scope, profile, or responsibility ambiguity before an assessment or representation is prepared.

## Roles

Assign accountable owners for service delivery, security, platform and network operations, engineering, customer assurance, vendor management, legal, privacy, finance, and incident response. Operators retain service maps, inventories, access and change evidence, supplier records, test outputs, vulnerability and incident evidence, customer communications, and remediation proof. Management reviews scope, service changes, inherited-control claims, customer-facing evidence, and overdue remediation quarterly. Auditors test evidence and assessment rigor without setting service scope, accepting risk, or attesting for management.

AI may organize supplied evidence, trace services to ownership and customer-responsibility records, flag gaps or conflicts, summarize remediation, and draft workpapers for human review. AI cannot decide eligibility or PCI DSS scope, set responsibility allocation, make customer representations, determine compliance, attest for management, or replace independent review.

## Before starting

**Prepare the additional assessment documentation.** Have the assessor document section 2a and the test results for each requirement in section 2b. Reconcile each result to service, method and evidence. A ticked response without its required description leaves the service-provider handoff incomplete. [PCI SSC instructions, printed page 23](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=27)

Confirm who owns the SAQ D Service Provider eligibility workpaper and channel evidence, the population it covers and where the reviewer can inspect the underlying records. Use the [agent runbook](../agent-runbook.md) to record the agreed scope.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Reconcile the complete payment-channel and provider inventory to the SAQ D Service Provider eligibility workpaper and channel evidence. Record which locations and integrations the observed test in the workflow covered, and which require separate evidence or an eligibility decision.

## Failure branches and decisions

If the source records disagree with the SAQ D Service Provider eligibility workpaper and channel evidence, retain the conflicting versions. Ask the payment channel owner and authorized signatory to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

**Schedule the provider’s scoping review.** Calendar the documented scope confirmation at least every six months and upon significant change under 12.5.2.1. Tie each sign-off to the contemporaneous service and system inventory and retain the intervening review with the annual attestation. [PCI SSC scope confirmation, requirements 12.5.2 and 12.5.2.1](https://www.pcisecuritystandards.org/wp-content/uploads/2025/09/NACM_WEDNESDAY_Track-2_09_TECH-EXCHANGE-The-Future-is-Upon-Us-Navigating-and-Complying-With-New-PCI-DSS-v4.0-Controls_Marc-Jackson_FINAL_APPROVED_9.12.pdf#page=14)

Before annual validation, an independent reviewer samples operating evidence and responsibility boundaries; management confirms the selected profile and submission route with the receiving entity. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Deliver the SAQ D Service Provider eligibility workpaper and channel evidence to the payment channel owner and authorized signatory with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
