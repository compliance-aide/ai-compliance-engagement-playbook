# 3GPP SCAS / SECAM — telecom assurance guide

> Original operational guidance for preparing a product assurance engagement,
> not a test specification, laboratory result or certification.

## Source and applicability

Use the [3GPP specification portal](https://portal.3gpp.org/Specifications.aspx)
to identify the applicable product-class specification and release. The
[virtualized-product work item](https://portal.3gpp.org/Specifications.aspx?WiUid=810037&q=1)
was accessible on 2026-09-04 and lists distinct SCAS and SECAM documents. It is
an example catalog entry, not a universal specification selection. For example, [ETSI’s Release 16 publication of 3GPP TR 33.916](https://www.etsi.org/deliver/etsi_TR/133900_133999/133916/16.01.00_60/tr_133916v160100p.pdf) describes the evaluation methodology. Check the specific product class and selected release in the portal before using a SCAS.

Record the selected document numbers, release/version, publication status and
customer/lab acceptance criteria. Obtain authorized access and rights confirmation
before using detailed specification text. This guide imports no requirements,
test cases or evaluation procedures. See the
[author review record](../refresh-reviews/3gpp-scas-secam.md); independent review
and publication approval remain pending.

## Engagement focus

Build a traceable evaluation packet for a particular network product build and
configuration. Keep vendor evidence, laboratory evaluation and customer/operator
acceptance distinct. A product family name or an unrelated release report does
not identify the exact subject of assurance.

## Roles

Product and engineering owners identify the build and supported configuration.
The assurance lead coordinates the selected evaluation route with the customer
and laboratory. Authorized evaluators define and perform the assessment under
that route; an independent reviewer challenges the packet. AI may reconcile
versions, evidence requests and findings. It cannot choose a binding evaluation
scope, claim laboratory approval, accept product risk or issue a certificate.

## Before starting

Obtain the charter, product/build manifest, enabled functions/interfaces,
deployment assumptions, component dependencies, customer request, selected source
versions, lab contact and evidence-sharing permissions. If the class or route is
unresolved, prepare the product facts for the assurance lead; do not invent test
requirements. Execute work items with the [agent runbook](../agent-runbook.md).

## Ordered workflow

**Network-equipment evaluation.** Bind the network function, release and build to the applicable SCAS. Reconcile the laboratory report scope with the supplied configuration and any excluded interfaces before procurement relies on it.

| Step | Action and owner | Output and exit check |
| --- | --- | --- |
| 1. Identify the evaluation subject | Engineering supplies model, build, enabled functions, hardware/virtualization context and dependency versions. AI compares these with the proposed handoff. | Frozen subject manifest; inconsistent build IDs block evaluation claims. |
| 2. Resolve the evaluation route | Assurance lead and customer/lab confirm product class, relevant sources/releases, method and responsibilities. | Approved scope and source register; public catalog metadata alone does not authorize a method. |
| 3. Prepare the evidence request map | AI connects each authorized lab request to a custodian, artifact/version, due date and disclosure permission. | Complete request ledger with explicit unavailable items; no copied restricted test content in this repository. |
| 4. Establish the permitted test setting | Lab and engineering record environment, access, production separation, configuration and operational limits. | Approved test plan and matched build; a live operator network is not a default test target. |
| 5. Retain evaluation evidence | Authorized evaluators perform the agreed work. AI indexes reports, raw-result references and exclusions without rewriting outcomes. | Results match the subject and source version; failed or unperformed checks remain visible. |
| 6. Correct and retest | Engineering fixes approved findings; evaluators confirm retest scope and results. | Finding-to-change-to-retest chain tied to the new build; earlier results are not silently reused. |
| 7. Hand off for acceptance | Assurance lead assembles the versioned packet; the authorized customer/operator or scheme decision maker decides acceptance. | Recorded receipt and decision scope. A packet upload is not product acceptance. |

This is an original coordination sequence; the selected evaluation method governs
actual testing and any scheme-specific decisions.

### Identify the product-class specification

At intake, distinguish the cross-product threat and asset catalogue in TS 33.926 from the security assurance specification applicable to the exact network product class and release. Trace each proposed test case to the governing SCAS version and supplied build. Return unmatched functions to the laboratory or scheme owner before accepting a product assurance claim. [Source for this decision](https://portal.3gpp.org/desktopmodules/Specifications/SpecificationDetails.aspx?specificationId=3002)

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

| Request and custodian | Check | Expected observation | Failure or limit |
| --- | --- | --- | --- |
| Subject/build manifest from engineering | Compare manifest, test environment and report identifiers. | Exact build and configuration are reconciled. | A matching marketing name does not establish identity. |
| Source and scope decision from assurance lead | Trace every requested evaluation area to the selected document/version and authorized method. | Scope references are complete and approved. | An inaccessible source leaves method verification unresolved. |
| Finding/change/retest records from engineering and evaluator | Follow an adverse observation through correction and observed retest. | All three records reference the relevant builds and test conditions. | A patch commit does not prove remediation or evaluation success. |
| Handoff and acceptance records from assurance/customer owners | Read back the delivered packet manifest and resulting decision. | Recipient, version and disposition are explicit. | Delivery, technical evaluation and acceptance are separate outcomes. |

<details>
<summary>Additional evidence requests and checks</summary>

### Product and evaluation-scope record

- **Request and owner:** Product, engineering, and security owners provide the selected product class, product/model identity, release and build identifiers, enabled functions and interfaces, deployment assumptions, supplier/component context, and the dated human decision explaining which assurance path is being explored.
- **Validate and limit:** Trace a human-selected release from catalogue entry through version/build evidence, owned functions, applicable test or assurance request, and approval record. This supports release traceability; it cannot determine whether a product is in scope, establish conformance, or replace a scheme decision.

### Security-test, vulnerability, and change package

- **Request and owner:** Security and engineering owners provide authorized test plans/results, defect and vulnerability records, remediation/change records, component provenance, release approvals, and evidence of security-relevant regression or retest activity.
- **Validate and limit:** Follow a selected reported weakness or test observation to accountable triage, decision, implemented change, retest reference, and release disposition. This supports a bounded corrective-action trail; it cannot prove complete coverage, sustained security, or evaluation success.

### Independent evidence handoff and claim-control workpaper

- **Request and owner:** Product, assurance, legal, and communications owners provide evidence-request lists, authorized handoff records, independent lab or scheme correspondence where shareable, external-claim drafts, exception decisions, and management approvals.
- **Validate and limit:** Trace a selected external statement or handoff package to source version, accountable reviewer, retained support, and approval date. This supports disciplined claim control; it cannot certify a product, interpret scheme rules, or substitute for an independent laboratory.

</details>

## Failure branches and decisions

A changed interface, hypervisor, component or release triggers an impact decision
by the evaluator before reusing results. Missing lab evidence is `inconclusive`,
not an implied pass. If a report excludes functions the customer expects, flag
the mismatch before handoff. If detailed sources are restricted, retain authorized
references; do not reconstruct their test cases from another publication. Keep
external claims within the exact decision and build covered by evidence.

## Cadence and renewal

Review on release candidates, security findings, dependency changes, method
revisions and customer scope changes. An annual review of marketed-product claims
is an engagement default, not a universal 3GPP recertification deadline. Record
any actual scheme/customer validity period separately with its source and owner.

## Completion and handoff

Deliver the subject manifest, source/scope decisions, evidence request ledger,
permitted result references, findings and retests, disclosure approval, receipt
and acceptance status. Name unresolved tests, unsupported configurations and the
next version-change review. Do not turn readiness work into an assurance award.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md).
