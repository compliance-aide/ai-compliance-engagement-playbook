# W3C Verifiable Credentials Data Model v2 — engagement guide

## Source and applicability

> Original operational guidance, not W3C normative text or a claim-truth assertion. See the [W3C Recommendation](https://www.w3.org/TR/vc-data-model-2.0/).

### Pin the data model and verification policy

V2.0 is a W3C Recommendation dated May 15, 2025. V2.1 was a Working Draft on November 29, 2026. Use the Recommendation for a v2.0 interoperability claim. For an experimental v2.1 engagement, record the dated draft and label the results with that snapshot. Recheck publication status before production adoption. [W3C v2.0 Recommendation](https://www.w3.org/TR/vc-data-model-2.0/) · [Dated v2.1 draft](https://www.w3.org/TR/2026/WD-vc-data-model-2.1-20261129/)

Document who issues, holds and verifies credentials, accepted proofs, issuer trust policy, permitted attributes, validity and status checks. With a synthetic fixture, trace issuance through presentation and validation, and record how the verifier handles a tampered proof, expired credential, untrusted issuer or unavailable status source. Separate cryptographic verification, validation under business policy, and the independent basis for trusting the underlying claim. Record disclosure and retention decisions with the privacy owner.

## Ordered workflow

**Credential interoperability review.** Identify the issuer, holder, verifier, credential profile and trust policy. Verify the presentation, issuer authority, status and time conditions separately when deciding whether to rely on the claim.

### Separate technical verification from issuer trust

For a presented credential, verify its integrity, status when applicable, relevant validity dates and binding required by the profile. Then apply the verifier’s policy on issuer authority, claim semantics and fitness for this transaction. Reject or escalate a validly signed credential from an untrusted issuer. Retain the validation decision without exposing unnecessary credential attributes. [Source for this decision](https://www.w3.org/TR/vc-data-model-2.0/)

## Engagement focus

Maintain issuer, holder, verifier, purpose, schema, status, key, registry, flow, issuance, presentation, expiry, revocation, privacy, and accessibility evidence.

## Roles

Humans decide policy and claim handling; independent reviewers test lifecycle. AI correlates records, but cannot assert claim truth or make legal identity decisions.

## Before starting

Agree the population, review period and custodians for **Issuer, schema, and credential-lifecycle package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Issuer, schema, and credential-lifecycle package

- **Request and owner:** Credential product, issuer, identity, security, privacy, and records owners provide issuer authorization records, credential purpose and claim-schema references, format/profile and version decisions, issuance/expiry/suspension or revocation lifecycle policies, key/registry dependency references, retention rules, and named owners.
- **Validate and limit:** Trace a selected credential type from approved purpose and issuer authority to schema/version, lifecycle policy, status mechanism reference, key/registry dependency, and owner. This checks documentary traceability; it cannot establish issuer legitimacy, claim truth, credential validity, cryptographic correctness, or legal effect.

### Holder presentation, verifier, and consent-boundary package

- **Request and owner:** Product, identity, privacy, accessibility, and relying-party owners provide approved holder experience designs, presentation-purpose records, verifier/application inventory, requested-attribute/minimization decisions, consent or notice references where applicable, accessibility reviews, session/logging boundaries, and exception decisions.
- **Validate and limit:** Sample one presentation journey or exercise from verifier purpose through requested attributes, holder notice/consent reference where applicable, technical-flow record, result handling, and accountable owner. This cannot prove holder control, valid consent, accessibility, disclosure legality, or that a verifier decision is correct.

### Status, compromise, and trust-governance package

- **Request and owner:** Security, operations, issuer, verifier, legal, and supplier owners provide status-list or registry operational references, key-compromise and incident playbooks, monitoring records, trust-list/policy records, dependency notices, corrective actions, exception decisions, and review cadence evidence.
- **Validate and limit:** Trace a selected status event, compromised-key exercise, or trust-policy change to the originating record, authorized owner, affected credential/verifier boundary, escalation, corrective action, and closure. This cannot determine revocation effectiveness, cryptographic security, legal notification duty, or trustworthiness of a participant.

## Failure branches and decisions

If the **Holder presentation, verifier, and consent-boundary package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

The engagement owner sets review dates from the risks, changes and commitments in scope.

## Completion and handoff

Return the indexed workpapers for **Issuer, schema, and credential-lifecycle package**, **Holder presentation, verifier, and consent-boundary package**, **Status, compromise, and trust-governance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
