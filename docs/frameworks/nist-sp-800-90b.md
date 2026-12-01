# NIST SP 800-90B entropy-source engagement guide

## Source and applicability

> Original operational guidance, not NIST entropy-source content, random-number-generator implementation instructions, a validation claim, or a compliance claim. Confirm current requirements and errata through [NIST SP 800-90B](https://csrc.nist.gov/pubs/sp/800/90/b/final) and the organization’s approved security, cryptography, engineering, procurement, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-90B](https://csrc.nist.gov/pubs/sp/800/90/b/final), published January 2018. Read the publisher’s planning note and record the disposition of any draft or errata affecting the implementation.

## Ordered workflow

### Engagement work order

**Entropy source evaluation and limits.** Document the entropy source, noise model, conditioning and health-test environment. Review test population, operational assumptions and observed failures with the evaluator.

Document the noise source and conditioning component separately. Check the entropy estimate, startup and continuous health tests, and the operational response to a detected failure. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-90B.pdf#page=32)

## Engagement focus

Operate a governed inventory and assurance cycle for in-scope entropy sources used by cryptographic random-bit generation. Maintain traceability from product or system use through source and module identity, version, approved design and deployment baseline, health and validation evidence, operational monitoring, changes, incidents, supplier dependencies, and lifecycle review. A vendor assertion, test result, or health signal is evidence to assess; it does not prove sufficient entropy in a deployed context, correct implementation, validation status, or compliance.

## Roles

Assign accountable executive, security, cryptography or platform engineering, architecture, product or system owners, procurement, supplier-management, change-management, incident-response, and records-management roles. Operators maintain an in-scope source and module inventory, approved versions and configurations, test and validation-status evidence, operational health and anomaly records, change approvals, supplier assurance, exception decisions, incident records, and system-to-source traceability.

AI may organize supplied inventory, test, supplier, health, and review evidence, identify missing ownership or stale validation-status records, and draft workpapers for human review. AI cannot design or implement an entropy source, generate or access cryptographic material, change production configuration, determine validation, approve an exception, accept risk, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Entropy-source and consuming-module package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Entropy-source and consuming-module package

- **Request and owner:** Cryptography, platform, and product owners provide a non-secret inventory of declared entropy sources, consuming modules/services, deployed versions, platform/provider identities, approved scope references, and accountable owners.
- **Validate and limit:** Trace one declared source from its platform/provider and consuming-module reference to a deployed-version record and accountable owner. This evaluates supplied record linkage; it cannot determine entropy quality, source sufficiency, correct integration, or cryptographic suitability.

### Deployment change, health, and anomaly package

- **Request and owner:** Platform and operations owners provide approved change/release records, non-secret configuration/baseline references, deployment identities, available health or anomaly-monitoring records, and incident/corrective-action references.
- **Validate and limit:** Link a selected deployment or anomaly to its approved change, source/module identity, accountable owner, available health record, and documented action. This does not access or generate random material, change a source, run entropy tests, determine validation, or establish operational correctness.

### Supplier status, exception, and lifecycle-review package

- **Request and owner:** Security, supplier-management, and records owners provide provider/component provenance, support or vulnerability notices, declared test/validation-status references where supplied, exceptions, transition/retirement decisions, review minutes, and retention locations.
- **Validate and limit:** Sample one provider status, notice, exception, or transition through source record, accountable review, documented action, and next-review date. This checks lifecycle accountability; it cannot determine validation status, certify a component, prove source quality, or make a compliance conclusion.

## Failure branches and decisions

If the **Deployment change, health, and anomaly package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reconcile sources, owners, modules, and deployed versions under the operating plan; review health anomalies, validation status, supplier notices, configuration changes, exceptions, and unresolved risks on the agreed schedule; and complete a management review after material system, module, provider, cryptographic, or threat changes. At the scheduled review, an independent reviewer samples inventory-to-deployment-to-test traceability; auditors test the evidence trail without generating random values, accessing cryptographic material, changing entropy-source configuration, approving exceptions, accepting risk, or attesting for management.

## Completion and handoff

Return the indexed workpapers for **Entropy-source and consuming-module package**, **Deployment change, health, and anomaly package**, **Supplier status, exception, and lifecycle-review package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
