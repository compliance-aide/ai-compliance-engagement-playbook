# NIST SP 800-90C random-bit-generator engagement guide

## Source and applicability

> Original operational guidance, not NIST RBG construction content, random-number-generator implementation instructions, a validation claim, or a compliance claim. Confirm current requirements through [NIST SP 800-90C](https://csrc.nist.gov/pubs/sp/800/90/c/final) and the organization’s approved security, cryptography, engineering, procurement, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-90C](https://csrc.nist.gov/pubs/sp/800/90/c/final), published September 2025.

## Ordered workflow

### Engagement work order

**Random-bit-generator construction assurance review.** Identify the RBG construction and how it combines a source and generation mechanism. Trace evidence from each component through integration, health handling and consuming service.

Identify the actual RBG construction and the assurance evidence required for its entropy and deterministic components. Verify the integrated behavior on startup and health-test failure before accepting service-level randomness claims. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90C.pdf#page=27)

## Engagement focus

Operate a governed lifecycle for in-scope random-bit-generator constructions and their dependency on approved deterministic mechanisms, entropy sources, modules, providers, and applications. Maintain traceability from intended use through component identity and version, approved construction baseline, test and validation evidence, health and monitoring records, deployment and change history, incidents, supplier dependencies, and retirement decisions. A passing test, generated output, or provider assertion is evidence to assess; it does not prove construction suitability, cryptographic strength in context, validation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and product owners, procurement, supplier-management, change-management, incident-response, and records-management roles. Operators maintain an in-scope construction inventory, component and dependency records, approved version and configuration baselines, test and validation-status evidence, operational health records, change approvals, supplier assurance, exception decisions, incidents, and system-to-construction traceability.

AI may organize supplied inventory, dependency, test, supplier, health, and review evidence, identify missing ownership or stale validation-status records, and draft workpapers for human review. AI cannot design or implement an RBG, generate or access cryptographic material, change production configuration, determine validation, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Request the RBG construction identifier, component assurance and integration evidence. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Verify which entropy source, deterministic generator and operating conditions the construction evidence actually covers.

## Failure branches and decisions

If the source records disagree with the random-bit-generator construction assurance review, retain the conflicting versions. Ask the cryptographic implementation owner to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile constructions, components, owners, and deployed versions under the operating plan; review health anomalies, validation status, supplier notices, configuration changes, exceptions, and unresolved risks on the agreed schedule; and complete a management review after material system, module, provider, cryptographic, or threat changes. At the scheduled review, an independent reviewer samples inventory-to-deployment-to-test traceability; auditors test the evidence trail without generating random values, accessing cryptographic material, changing production configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Deliver the random-bit-generator construction assurance review to the cryptographic implementation owner with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
