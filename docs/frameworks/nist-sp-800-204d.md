# NIST SP 800-204D DevSecOps supply-chain engagement guide

## Source and applicability

> Original operational guidance, not NIST text, a software-release approval, a supplier assurance conclusion, or a compliance claim. Confirm current material through the [NIST SP 800-204D publication record](https://csrc.nist.gov/pubs/sp/800/204/d/final).

Publisher record checked December 1, 2026. [NIST SP 800-204D](https://csrc.nist.gov/pubs/sp/800/204/d/final), published February 2024.

## Ordered workflow

### Engagement work order

**CI/CD supply-chain provenance review.** Trace a released software artifact to source, dependencies, build identity, provenance and deployment approval. Record any unverifiable stage and establish the scope of affected releases.

Follow a shipped artifact through source, build, package, deployment and associated attestations. Ask the release owner how a missing provenance link changes acceptance and traceability after delivery. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-204D.pdf)

## Engagement focus

Maintain a traceable supply-chain assurance record for DevSecOps delivery pipelines. Connect each material component, build input, supplier or repository, build environment, pipeline version, verification evidence, artifact provenance, release decision, exception, vulnerability response, and retirement or replacement action to accountable owners. Do not treat an automated pipeline result, a signature, or a supplier statement as a complete assurance conclusion without reviewing its scope, integrity, and current relevance.

## Roles

Product, development, platform, security, supply-chain, procurement, legal, privacy, operations, risk, and release owners retain accountable decisions. Engineering owners preserve build and dependency evidence; platform owners control authorized pipeline operation; supply-chain owners govern supplier records; release authorities approve deployment; and risk owners decide exceptions within mandate. Independent reviewers sample selected releases from source and dependency context through pipeline evidence, artifact provenance, exceptions, vulnerability handling, and production decision, then challenge unverified inputs and missing owner attestations.

AI may organize authorized dependency and evidence metadata, detect incomplete provenance fields, summarize approved pipeline records, draft questions, and prepare non-authoritative workpapers. AI cannot modify source or pipeline configuration, create or approve credentials, approve a supplier, waive a verification failure, authorize release, accept risk, or claim compliance. Use AI only with permitted, minimized artifacts.

## Before starting

Request the release artifact, build identity, dependency record and provenance evidence. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Match a release digest across build, storage and deployment and document gaps at external build steps.

## Failure branches and decisions

If the source records disagree with the CI/CD supply-chain provenance review, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reassess after material pipeline, component, supplier, vulnerability, build-environment, or release-process changes; review exceptions on the agreed schedule and complete an independent readiness review.

## Completion and handoff

Deliver the CI/CD supply-chain provenance review to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
