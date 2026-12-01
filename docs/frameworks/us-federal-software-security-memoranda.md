# U.S. federal software-security memorandum readiness — engagement guide

## Source and applicability

> Original operational guidance, not federal policy text or procurement advice. Use current agency acquisition terms under [OMB M-26-05](https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf). For historical periods, consult the [rescinded M-23-16 update](https://www.whitehouse.gov/wp-content/uploads/2023/06/M-23-16-Update-to-M-22-18-Enhancing-Software-Security.pdf).

OMB M-26-05 rescinded M-22-18 and M-23-16 in January 2026. Agencies set risk-based software and hardware assurance processes and may elect to use the attestation form. Read the actual agency and acquisition terms before assigning any representation. [OMB M-26-05](https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-based-Approach-to-Software-and-Hardware-Security.pdf)

## Ordered workflow

**Federal software and hardware assurance.** Read the actual agency procurement terms and risk-based policy. Identify any specifically requested attestation, SBOM or alternative evidence and trace it to the product version and accountable signer.

### Review the agency requirement after M-26-05

Identify any continuing solicitation, contract or agency requirement for a particular attestation or supply-chain evidence. Record which former government-wide directions M-26-05 rescinded and the agency’s risk-based approach to present software and hardware acquisitions. Verify the decision for the individual product and retain evidence required by the actual procurement. [Source for this decision](https://www.whitehouse.gov/wp-content/uploads/2026/01/M-26-05-Adopting-a-Risk-Based-Approach-to-Software-and-Hardware-Security.pdf#page=1)

## Engagement focus

Maintain covered-offering scope, customer requirements, software lifecycle evidence, supplier and component records, exceptions, representation support, response owners, and date-sensitive change history.

## Roles

Procurement, legal, security, and engineering owners interpret current customer requirements together; accountable people authorize responses; independent reviewers test traceability and response readiness. AI may track changes and evidence gaps, but cannot interpret terms, make representations, sign or submit, approve a supplier or release, or alter production systems.

## Before starting

Agree the population, review period and custodians for **Covered-offering and request interpretation package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Covered-offering and request interpretation package

- **Request and owner:** Procurement, legal, product, security, and engineering owners provide the request or contract reference, offered product/version list, delivery/hosting boundary, organizational role, customer-specific directions, responsible representative, and dated interpretation record.
- **Validate and limit:** Trace one response package to the request, product/version boundary, accountable response owner, and documented human interpretation. This cannot interpret legal terms, decide coverage, or authorize a response.

### Development, release, and supply-chain evidence package

- **Request and owner:** Engineering, release, security, and supplier owners provide process references, build/release provenance pointers, dependency/supplier records, security-test references, vulnerability/remediation records, release approvals, and authorized deviations.
- **Validate and limit:** Sample one offered release from source/build or supplier evidence through security/release record, documented deviation if any, and retained provenance. This tests a bounded chain; it cannot inspect all code or determine conformance.

### Representation-readiness and renewal package

- **Request and owner:** Legal, procurement, executive, security, and independent-review owners provide proposed response language, evidence cross-reference, exception analysis, decision/approval trail, unresolved-gap register, and scheduled reviewer workpapers.
- **Validate and limit:** Trace one planned statement or exception to supporting evidence, authority, limitation, decision date, and action owner. This cannot bind the organization, sign, submit, or approve a supplier.

## Failure branches and decisions

If the **Development, release, and supply-chain evidence package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Review on requirement changes and on the agreed schedule.

## Completion and handoff

Return the indexed workpapers for **Covered-offering and request interpretation package**, **Development, release, and supply-chain evidence package**, **Representation-readiness and renewal package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
