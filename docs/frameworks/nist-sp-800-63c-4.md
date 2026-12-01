# NIST SP 800-63C-4 — federation engagement guide

## Source and applicability

> Original operational guidance, not federation-assurance advice. See [NIST SP 800-63C-4](https://csrc.nist.gov/pubs/sp/800/63/c/4/final).

Publisher record checked December 1, 2026. [NIST SP 800-63C-4](https://csrc.nist.gov/pubs/sp/800/63/c/4/final), published July 2025.

## Ordered workflow

### Engagement work order

**Federation trust and assertion evidence record.** Map each IdP–relying-party relationship, federation assurance level, intended audience and attributes. Trace authorized metadata and assertions across trust establishment, session use and termination.

Confirm assertions are accepted only by the intended relying party, with the applicable replay protections and trust agreement. Trace subscriber account linking, termination and redress across both organizations. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-63c-4.pdf#page=56)

## Engagement focus

Maintain CSP, relying party, trust link, assertion, attribute release, metadata, key, certificate, login, deprovisioning, incident, and offboarding evidence.

## Roles

Humans approve trust and attribute decisions; independent reviewers sample paths. AI reconciles changes, but cannot make federation conclusions.

## Before starting

Request the identity-provider and relying-party agreement, assertion policy and telemetry. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Trace one assertion to the intended relying party, transaction context and permitted attribute release.

## Failure branches and decisions

If the source records disagree with the federation trust and assertion evidence record, retain the conflicting versions. Ask the identity and access service owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

The engagement owner sets review dates from the risks, changes and commitments in scope.

## Completion and handoff

Deliver the federation trust and assertion evidence record to the identity and access service owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
