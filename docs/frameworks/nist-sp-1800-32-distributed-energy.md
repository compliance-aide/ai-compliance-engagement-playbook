# NIST SP 1800-32 distributed-energy cybersecurity engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, a grid-control design, a safety determination, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-32](https://csrc.nist.gov/pubs/sp/1800/32/final) and the organization's approved engineering, safety, cybersecurity, regulatory, legal, financial, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-32](https://csrc.nist.gov/pubs/sp/1800/32/final), published February 2022.

## Ordered workflow

### Engagement work order

**DER interface and resilience workpaper.** Trace a distributed energy resource from operator console through communications gateway to a field asset. Review authorization, telemetry and safe operating fallback with the utility operator.

Assign responsibility across the utility, DER operator and communications service for each trusted connection. Review how operations detect a broken trust relationship and retain safe local control during disconnection. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-32.pdf)

## Engagement focus

Manage a year-round cybersecurity engagement for distributed energy resources and their information exchanges with distribution-grid operations. Connect the DER assets, operational purpose, owners, communications paths, data flows, identities, network boundaries, cloud or analytics dependencies, vendor responsibilities, monitoring, protective safeguards, incidents, and recovery dependencies. Treat reference architectures and technical evidence as inputs to local engineering and safety decisions, not as automatically deployable solutions.

Make the operational impact of cybersecurity actions explicit. Preserve decisions about data integrity, communications protection, authentication and access, monitoring, patching, supplier changes, exceptions, and contingency operations. An alert, integrity signal, or architecture assessment should prompt accountable review; it does not itself determine operational safety, dispatch, grid control, or compliance.

## Roles

Energy operations, grid engineering, DER engineering, safety, cybersecurity, network, identity, data, supplier, procurement, regulatory, legal, incident-response, recovery, and records owners establish scope and make accountable decisions. Operators maintain asset and data-flow inventories, approved architectures, configuration and access evidence, monitoring records, supplier materials, change records, exceptions, incident cases, exercises, and review history.

Independent reviewers sample a DER communication path from approved purpose and architecture through access and monitoring evidence, change control, and operational review, testing traceability. Auditors evaluate supplied evidence without operating grid equipment, changing configuration, authorizing dispatch, determining safety, approving suppliers, accepting risk, making regulatory conclusions, or issuing an attestation. AI may organize supplied records, flag stale ownership or evidence, summarize data flows, draft workpapers, and prepare review questions. AI cannot operate or control DERs, grant access, change settings, determine safety, approve operational actions, accept risk, or attest to conformance.

## Before starting

Request the DER interfaces, access ownership, telemetry and exercise records. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Confirm with the operator where remote communications end and local protection or fallback takes over.

## Failure branches and decisions

If the source records disagree with the DER interface and resilience workpaper, retain the conflicting versions. Ask the operations and safety lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile material DER assets, owners, connectivity, and supplier dependencies on the agreed schedule; review changes and anomalies promptly; exercise contingency scenarios under the approved exercise plan; and conduct an annual safety-aware governance review.

## Completion and handoff

Deliver the DER interface and resilience workpaper to the operations and safety lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
