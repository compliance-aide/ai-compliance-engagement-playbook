# NIST SP 800-63B-4 — engagement guide

## Source and applicability

> Original operational guidance, not an identity-service approval. Check the
> [NIST digital identity publication](https://csrc.nist.gov/pubs/sp/800/63/b/4/final)
> and relevant privacy, accessibility, relying-party, and policy context.

Publisher record checked December 1, 2026. [NIST SP 800-63B-4](https://csrc.nist.gov/pubs/sp/800/63/b/4/final), published July 2025.

## Ordered workflow

### Engagement work order

**Authenticator lifecycle and recovery decision.** Trace authenticator enrollment, routine authentication, recovery and invalidation at the selected AAL. Review fallback and helpdesk evidence for any path that weakens the assurance decision.

For AAL2, verify that the verifier offers a phishing-resistant option. For AAL3, test the required phishing-resistant authentication and non-exportable key against the design and validation evidence, including the recovery route. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63b-4.pdf)

## Engagement focus

Identify covered identity journeys and accountable owners; govern authenticator
lifecycle and recovery; maintain exceptions, fraud signals, accessibility and
privacy impacts, and supplier change; periodically review design and operating
evidence; and produce an annual residual-identity-risk briefing.

## Roles

Operators maintain service inventory, changes, user-impact information, and evidence. Independent reviewers evaluate rationale and evidence coherence. AI may trace authorized claims to evidence and flag staleness; it cannot make access, identity, or exception decisions. Review operational signals throughout the year and watch for source revisions.

## Before starting

Request the authenticator inventory, recovery procedure and deactivation records. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Check whether a replacement or recovery method preserves the assurance claimed for the normal authentication path.

## Failure branches and decisions

If the source records disagree with the authenticator lifecycle and recovery decision, retain the conflicting versions. Ask the identity and access service owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Revisit the authenticator lifecycle and recovery decision when its governing source, scope or operating conditions change. Record the next review date and any externally imposed deadline separately.

## Completion and handoff

Deliver the authenticator lifecycle and recovery decision to the identity and access service owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
