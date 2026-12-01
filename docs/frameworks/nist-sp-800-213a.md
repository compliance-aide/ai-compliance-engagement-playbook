# NIST SP 800-213A IoT-capability evidence engagement guide

## Source and applicability

> This is original operational guidance, not NIST catalog content, a device specification, a purchasing decision, or a compliance claim. Confirm current material through [NIST SP 800-213A](https://csrc.nist.gov/pubs/sp/800/213/a/final), its associated guidance, and the organization's approved security, acquisition, privacy, legal, safety, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 800-213A](https://csrc.nist.gov/pubs/sp/800/213/a/final), published November 2021.

## Ordered workflow

### Engagement work order

**IoT capability acceptance record.** Translate a chosen device or supplier capability into an observable requirement and acceptance test. Verify manufacturer support evidence against the product model, release and expected service life.

Map the selected device technical and supporting capabilities to the specific acquisition use case. Record which vendor can supply evidence of updates and support after handover. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-213A.pdf)

## Engagement focus

Operate a year-round evidence process for the cybersecurity capabilities expected of in-scope connected devices and their supporting parties. Start with approved organization needs and device context, then maintain an understandable relationship among the requested capabilities, device and service boundaries, responsible suppliers, verification method, deployment condition, operating evidence, known limitations, and disposition of gaps.

Keep device-facing behavior distinct from supplier-provided support such as documentation, vulnerability communication, maintenance, and incident cooperation. A capability description, supplier response, data sheet, test output, implementation record, or support ticket is evidence to assess—not a substitute for human judgment about requirement suitability, product selection, safety, integration, or residual risk. Record whether evidence applies to the actual model, version, configuration, and supported lifecycle in use.

## Roles

Security, acquisition, engineering, asset, system, privacy, legal, safety, supplier, testing, incident-response, and records owners establish required evidence and decide on gaps. Operators maintain the requirement-to-evidence register, device and version inventory, supplier accountability records, verification plan and results, deployment configuration, support and vulnerability records, exceptions, corrective actions, and retirement evidence.

Independent reviewers sample capability claims back to scope, approved needs, evidence, deployed conditions, and follow-up of gaps. Auditors evaluate the supplied record without selecting technology, defining requirements, accepting risk, changing devices, approving procurements, or issuing an attestation. AI may organize evidence, normalize device and supplier records, surface missing or stale evidence, draft workpapers, and prepare review questions. AI cannot set binding requirements, validate device claims, approve products or contracts, authorize deployment, change device settings, accept risk, make safety or legal conclusions, or attest to conformance.

## Before starting

Request the device and manufacturer capability requirements, acceptance record and support terms. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Separate capabilities demonstrated on the device from lifecycle commitments requiring continuing manufacturer evidence.

## Failure branches and decisions

If the source records disagree with the ioT capability acceptance record, retain the conflicting versions. Ask the security engineering lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile device models, versions, owners, evidence coverage, and supplier support under the operating plan; reassess gaps and changed capability needs when vulnerabilities, firmware, operating context, or supplier commitments change; and perform a management review on the agreed schedule.

## Completion and handoff

Deliver the ioT capability acceptance record to the security engineering lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
