# PCI DSS v4.0.1 — engagement guide

## Source and applicability

> Original operational guidance, not a PCI SSC publication or validation claim.
> Check the current [PCI DSS library](https://www.pcisecuritystandards.org/document_library/?class=pcidss&doc=pci_dss),
> payment brands, and acquirer directions before each milestone.

## Ordered workflow

### Field guide for the engagement

**Select the validation route before collecting files.** Identify the merchant, any service-provider role, every payment channel, processors, connected or security-impacting systems and the entity requiring validation. Ask the acquirer or payment brand whether it requires a Report on Compliance (ROC), permits a Self-Assessment Questionnaire (SAQ), and which attestations and scanning results it accepts. Record its answer and the applicable reporting period. [PCI SSC route guidance](https://www.pcisecuritystandards.org/faqs/1331/)

| Candidate | Initial routing question |
| --- | --- |
| [A](pci-dss-4-0-1-saq-a.md) / [A-EP](pci-dss-4-0-1-saq-a-ep.md) | Who supplies payment-page elements, handles the data, and can change the path to the processor? |
| [B](pci-dss-4-0-1-saq-b.md) / [B-IP](pci-dss-4-0-1-saq-b-ip.md) | Is this an imprint or dial-out setup, or a standalone IP terminal on an eligible architecture? |
| [C-VT](pci-dss-4-0-1-saq-c-vt.md) / [C](pci-dss-4-0-1-saq-c.md) | Does staff key single transactions into an isolated web virtual terminal, or use an internet-connected payment application? |
| [P2PE](pci-dss-4-0-1-saq-p2pe.md) / mobile | Match the deployed solution, devices and merchant instructions to the relevant PCI listing. New SPoC/CPoC solution submissions closed after October 31, 2026. Existing listings retain their individual lifecycle and expiry dates. Check the specific listing and current SAQ instructions with the acquirer. [Sunset bulletin](https://www.pcisecuritystandards.org/wp-content/uploads/2026/05/PCI_SPoC_and_PCI_CPoC_Sunset_Bulletin.pdf) |
| [D merchant](pci-dss-4-0-1-saq-d-merchant.md) / [D service provider](pci-dss-4-0-1-saq-d-service-provider.md) | Confirm self-assessment permission and the correct entity role if a shorter merchant form does not fit. |

**Run the engagement.** Map data-flow diagrams and network boundaries to discovery, configuration, provider AOCs and responsibility assignments. Have payment operations draft handling, change-control and incident procedures. Trace a selected transaction using masked/test identifiers and compare implementation with the approved design. Collect the population and dates for recurring controls and applicable ASV scan evidence. Qualified personnel handle technical examinations through the authorized route. Keep each failed observation, owner and independent retest with the affected requirement. Management completes the matching AOC and the designated recipient decides acceptance. Set the next validation, interim control tasks and change-driven scope reviews. [PCI SSC library](https://www.pcisecuritystandards.org/document_library/)

**Date check.** PCI DSS v4.0.1 kept March 31, 2025 as the effective date for the formerly future-dated requirements. Treat applicable requirements as operative in a late-2026 assessment. [PCI SSC revision notice](https://blog.pcisecuritystandards.org/just-published-pci-dss-v4-0-1)

The 2026 request for comments solicited feedback on v4.0.1. Recheck the current library before a 2027 engagement and record a later edition only if published or explicitly adopted. [PCI SSC consultation](https://blog.pcisecuritystandards.org/request-for-comments-pci-data-security-standard-pci-dss-v4.0.1)

## Engagement focus

Establish the payment-data and connected-system boundary, responsibility
allocation, payment flows, and relevant service providers. Maintain evidence
for access, configuration, change, vulnerabilities, monitoring, incident
readiness, and operational safeguards; test effectiveness; resolve exceptions;
and retain validation outputs separately.

## Roles

The entity operates its card-data environment and evidence program. Qualified
assessors independently perform work where required. AI may build the authorized evidence
calendar, find scope drift and unowned evidence, and draft questions; it cannot
select a validation route, approve a scope or compensating-control decision, or attest to a result.

## Before starting

**Decide how to report multiple payment channels.** Ask the acquirer or brand whether it accepts separate assessments or requires a single assessment covering the combined environment. For separate SAQs, verify eligibility for each channel and demonstrate adequate network segmentation between them. Identify the environment covered in Part 2 of each AOC. If a ROC is required, obtain the accepting entity’s express agreement before using an SAQ to guide applicability. [PCI SSC FAQ 1082](https://www.pcisecuritystandards.org/faqs/1082/) · [FAQ 1331, August 2026](https://www.pcisecuritystandards.org/faqs/1331/)

**Screen an attended mobile payment channel.** For SAQ SPoC, verify the listed SPoC solution, matching PCI-approved SCRP reader, merchant mobile device, supplier instructions and attended card-present use. Verify the channel’s isolation from other merchant systems and networks, implementation of the provider’s SPoC user-guide controls, paper retention conditions, and absence of clear-text access or other electronic account-data handling. Check any magnetic-stripe reader against the permitted SCRP class. The merchant’s mobile device can have other permitted uses under the solution instructions. An unattended kiosk, telephone order, ecommerce flow, or a different mobile acceptance technology needs its own eligibility decision. Capture the listing expiry, verification date and acquirer’s decision. [PCI SSC SAQ SPoC, printed page 22](https://dyaid2ib0e53p.cloudfront.net/wp-content/uploads/SAQ-Instructions-Guidelines-PCI-DSS-v4-0-1-r1.pdf#page=26)

Agree the population, review period and custodians for **Payment-data boundary and responsibility evidence**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Payment-data boundary and responsibility evidence

- **Request and owner:** Payment-flow diagrams, card-data environment and connected-system inventory, account-data location/retention records, service-provider responsibility matrix, and human-selected validation route inputs, from payment, security, architecture, and vendor owners.
- **Validate and limit:** Trace a selected payment flow to systems, providers, data boundary, and responsibility records; identify undocumented connections and inherited services. This can support a scoped readiness view. It cannot select an SAQ/ROC route, approve scope, or prove all connected systems are known.

### Security-operation evidence for the declared card-data environment

- **Request and owner:** Time-bounded access/privilege, configuration/change, vulnerability/remediation, monitoring/log-review, incident-readiness, and operational-safeguard records, from the responsible technical owners.
- **Validate and limit:** Inspect source/time/coverage and trace an approved selection to the declared environment and documented exception. This can support that evidence exists for selected practices; it cannot prove continuous effectiveness, compensate for scope error, or produce a validation result.

### Validation, exception, and provider-change workpaper

- **Request and owner:** Authorized test/assessment workpapers, unresolved exceptions, remediation/retest record, provider-attestation inputs where applicable, and external-validation output retained separately, maintained by the engagement lead.
- **Validate and limit:** Trace a selected exception to owner, approval authority, expiry, evidence, and retest. This can support readiness governance; it cannot create an attestation, bind an acquirer, or replace qualified-assessor work.

## Failure branches and decisions

**Handle alternative controls and incomplete coverage.** A team proposing its own way to meet an objective must first agree the reporting route with its acquirer or brand. A customized approach is documented through the ROC process. For a compensating control under a defined approach, retain the applicable worksheet, constraint, rationale and test. On a limited assessment, get the recipient’s instructions, mark untested items on the form and hand off the resulting partial assessment. [PCI SSC reporting guidance](https://www.pcisecuritystandards.org/faqs/1473/) · [PCI SSC SAQ completion instructions on the customized approach](https://www.pcisecuritystandards.org/documents/PCI-DSS-v4-0-SAQ-A-EP.pdf#page=7)

If the **Security-operation evidence for the declared card-data environment** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Refresh payment-flow and supplier inventories; review boundary changes; gather
time-bounded evidence; test critical operations; track remediation; and confirm
the appropriate validation path with the responsible human parties. Confirm which dates the governing source or agreement makes binding.

## Completion and handoff

Return the indexed workpapers for **Payment-data boundary and responsibility evidence**, **Security-operation evidence for the declared card-data environment**, **Validation, exception, and provider-change workpaper**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
