# NIST SP 800-90A Revision 1 DRBG engagement guide

## Source and applicability

> Original operational guidance, not NIST DRBG content, random-number-generator implementation instructions, a validation claim, or a compliance claim. Confirm current status and future revision activity through [NIST SP 800-90A Revision 1](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final) and the organization’s approved security, cryptography, engineering, procurement, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-90A Rev. 1](https://csrc.nist.gov/pubs/sp/800/90/a/r1/final), published June 2015.

## Ordered workflow

### Engagement work order

**Deterministic generator implementation record.** Identify the DRBG mechanism, instantiation and reseeding assumptions. Review implementation validation and operational evidence for the deployed version and consuming application.

Check the deployed DRBG mechanism, instantiation, reseeding and state handling with the relevant validation record. An algorithm result leaves the entropy source and complete RBG construction for separate assessment. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90Ar1.pdf)

## Engagement focus

Operate a governed lifecycle for in-scope deterministic random-bit generators used by applications, cryptographic modules, platforms, services, and suppliers. Maintain traceability from intended use through generator and module identity, approved version and configuration baseline, entropy and construction dependencies, test and validation evidence, operational health, change history, supplier dependencies, and standards-status review. A passing test, generated output, or vendor statement is evidence to assess; it does not prove cryptographic suitability, correct implementation, validation, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, application and product owners, procurement, supplier-management, change-management, incident-response, and records-management roles. Operators maintain an in-scope DRBG inventory, approved versions and configurations, dependent entropy and construction records, test and validation-status evidence, operational health records, change approvals, supplier assurance, exception decisions, incidents, and system-to-generator traceability.

AI may organize supplied inventory, dependency, test, supplier, health, and review evidence, identify missing ownership or stale standards-status records, and draft workpapers for human review. AI cannot design or implement a DRBG, generate or access cryptographic material, change production configuration, determine validation, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **DRBG deployment and dependency package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### DRBG deployment and dependency package

- **Request and owner:** Cryptography, platform, and application owners provide a non-secret inventory of declared DRBG/module or provider identities, deployed versions, intended service/application use, accountable owners, and references to upstream entropy and construction dependencies.
- **Validate and limit:** Trace one declared deployment from its service/application reference through the stated DRBG/module or provider, version, dependency record, and accountable owner. This checks supplied traceability; it cannot determine correct construction, entropy sufficiency, output quality, or appropriate deployment.

### Release, health, and operational-event package

- **Request and owner:** Platform and application owners provide approved release/change records, non-secret configuration references, deployment identities, availability of health or anomaly records, and non-secret incident or corrective-action references.
- **Validate and limit:** Link a sampled release or anomaly record to its approved change, deployment identity, accountable owner, available health record, and documented follow-up. This does not generate random values, access cryptographic material, run DRBG tests, change configuration, or establish correct operation.

### Component status, exception, and review package

- **Request and owner:** Security, supplier-management, and records owners provide component/provider provenance, support and vulnerability notices, declared test/validation-status references where supplied, exception records, management-review minutes, and retention locations.
- **Validate and limit:** Sample a component status, notice, or exception through source reference, accountable review, recorded action, and next-review date. This supports a reviewable evidence trail; it cannot determine validation status, certify a component, or establish compliance.

## Failure branches and decisions

If the **Release, health, and operational-event package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile generators, components, owners, and deployed versions under the operating plan; review technical guidance status, health anomalies, validation status, supplier notices, configuration changes, exceptions, and unresolved risks on the agreed schedule; and complete a management review after material system, module, provider, cryptographic, or threat changes. At the scheduled review, an independent reviewer samples inventory-to-deployment-to-test traceability; auditors test the evidence trail without generating random values, accessing cryptographic material, changing production configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **DRBG deployment and dependency package**, **Release, health, and operational-event package**, **Component status, exception, and review package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
