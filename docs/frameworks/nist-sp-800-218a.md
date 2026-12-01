# NIST SP 800-218A generative AI secure-development engagement guide

## Source and applicability

> Original operational guidance, not NIST content, legal advice, a federal attestation, or a compliance claim. Confirm current material through the [NIST SP 800-218A publication](https://csrc.nist.gov/pubs/sp/800/218/a/final), and use the procuring agency's current terms for any submission.

Publisher record checked December 1, 2026. [NIST SP 800-218A](https://csrc.nist.gov/pubs/sp/800/218/a/final), published July 2024.

## Ordered workflow

### Engagement work order

**AI-specific SSDF profile evidence package.** Scope the generative-AI model or foundation-model release and its development chain. Trace model/data provenance, release approval and a securely handled defect through the supplier and deployer responsibilities.

Use the AI profile with the underlying SSDF. Identify which producer and acquirer own model, data and software artifacts, then verify how lineage, release integrity and remediation are maintained when components change. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-218A.pdf)

## Engagement focus

Apply the AI community profile to model producers, AI system producers and system acquirers. Scope training and evaluation data, model and software artifacts, release pipelines and third-party components. Record provenance, access to development environments, versioned evaluations, known limitations and post-release vulnerability or incident response. A federal procurement attestation has a separate contractual basis.

## Roles

Engineering, product, security, legal, and authorized business officials retain accountable decisions; product and supplier owners preserve lifecycle evidence; independent reviewers test traceability and readiness. AI may organize authorized records, identify missing evidence, correlate approved product facts, and draft non-authoritative workpapers, but cannot determine contract applicability, make an attestation decision, sign or submit a representation, accept risk, approve a release or supplier, alter production services, or claim compliance.

## Before starting

Request the model and data provenance, evaluations, release decision and supplier responsibilities. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Trace the deployed model revision to its evaluation inputs and record where a third party controls evidence.

## Failure branches and decisions

If the source records disagree with the AI-specific SSDF profile evidence package, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Review releases continuously, conduct a formal scheduled review, and reassess before material product, supplier, vulnerability, contract, or regulatory changes.

## Completion and handoff

Deliver the AI-specific SSDF profile evidence package to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
