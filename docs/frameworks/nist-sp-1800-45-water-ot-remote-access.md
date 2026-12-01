# NIST SP 1800-45 water-utility OT remote-access engagement guide

## Source and applicability

> This is original operational guidance, not NIST practice-guide content, an operational-technology architecture, a safety determination, a compliance claim, or professional advice. Confirm current material through [NIST SP 1800-45](https://csrc.nist.gov/pubs/sp/1800/45/final) and the utility's approved safety, engineering, cybersecurity, regulatory, legal, financial, and operational decisions.

Publisher record checked December 1, 2026. [NIST SP 1800-45](https://csrc.nist.gov/pubs/sp/1800/45/final), published June 2026.

## Ordered workflow

### Engagement work order

**Water OT remote-access decision and exercise record.** Trace one approved vendor remote-maintenance session to authorization, session evidence, expiration and operator oversight. Confirm emergency shutdown and local fallback with water operations.

Have the treatment operator verify how local operation and safety controls remain available when remote access or its identity service fails. Retain the recovery decision and the procedure for re-enabling access. [Source for this check](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1800-45.pdf)

## Engagement focus

Manage a year-round engagement for remote access to water and wastewater operational technology that protects service continuity and safety while retaining clear accountability. Connect the operational environment, facilities, processes, remote-access paths, identities, vendors, communications links, architecture decisions, safeguards, monitoring, emergency procedures, maintenance, and evidence. Treat representative architectures and technical configurations as inputs to local engineering and risk decisions, not as automatically deployable designs.

Maintain evidence for approved remote-access purpose, scope, users, authentication and authorization decisions, session control, segmentation and connectivity assumptions, supplier responsibilities, configuration and change records, monitoring, incident handling, backup access, and recovery. Make safety and operational constraints explicit; a cybersecurity change that affects process availability or operator response requires accountable operational and engineering approval.

## Roles

Utility leadership, OT engineering, operations, safety, cybersecurity, identity, network, facilities, supplier, procurement, legal, regulatory, incident-response, recovery, and records owners establish scope and make accountable decisions. Operators maintain asset and remote-path inventories, approved architectures and access records, configuration and change evidence, supplier attestations, monitoring and session records, maintenance evidence, exercises, incidents, exceptions, and review history.

Independent reviewers sample a remote-access path from approved purpose and architecture through access evidence, monitoring, change control, and operational review, testing traceability and safety-aware governance. Auditors evaluate supplied evidence without designing the system, authorizing remote access, changing OT configuration, directing operations, making safety or regulatory conclusions, accepting risk, or issuing an attestation. AI may organize supplied records, flag stale approvals or missing ownership, summarize evidence, draft workpapers, and prepare review questions. AI cannot design or operate OT, grant access, change configuration, determine safe operation, approve architecture or emergency actions, accept risk, or attest to conformance.

## Before starting

Request the approved vendor access, session records and operations log. Record their owners, scope and period in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Check that the session terminated when authorized and that operations could account for service condition at handback.

## Failure branches and decisions

If the source records disagree with the water OT remote-access decision and exercise record, retain the conflicting versions. Ask the operations and safety lead to resolve the discrepancy or record the affected conclusion as inconclusive.

## Cadence and renewal

Reconcile material remote-access paths and owners on the agreed schedule, review changes and anomalies promptly, exercise contingency access under the approved exercise plan, and conduct a scheduled governance and safety review.

## Completion and handoff

Deliver the water OT remote-access decision and exercise record to the operations and safety lead with evidence locators, actual coverage, exceptions and any open retest. Record the reviewer’s finding and the accountable decision separately.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
