# China Data Security Law engagement guide

> Original operational guidance, not statutory text, Chinese legal advice, a regulatory filing, or a compliance claim. Confirm the applicable text and implementing measures through the [National People’s Congress English reference](https://www.npc.gov.cn/englishnpc/c2759/c23934/202112/t20211209_385109.html) and qualified local counsel.

## Engagement focus

Maintain a jurisdiction-aware data-security record for in-scope activities: data assets and classifications, processing and sharing purposes, systems and suppliers, accountable owners, security measures and tests, incident evidence, retention and disposal decisions, government-data interactions, and domestic or cross-border transfer questions. Preserve evidence that distinguishes actual system behavior from policy intent, and route uncertain or sensitive classifications for qualified legal and business determination.

## Source and applicability

Publisher’s English text checked. Use current Chinese text and implementing measures for a local decision. [National People’s Congress, Data Security Law](https://en.spp.gov.cn/2021-06/10/c_948426_2.htm)

Source check: 2026-09-04. Use the NPC English reference above alongside the [authoritative Chinese publication](https://www.npc.gov.cn/npc/c2/c30834/202106/t20210610_311888.html) and current implementing measures. The law addresses data processing, not only personal information. Its classification, important-data, outbound-data and foreign-authority request provisions require distinct applicability decisions. Do not equate internal business sensitivity with a legally determined data category, or a commercial sharing approval with authority to answer a foreign judicial request. Current sector catalogues and implementing rules require qualified local review; the statute alone does not settle every route.

## Roles

Data owners provide purposes, lineage and proposed classifications. China-qualified counsel resolves legal categories, obligations, transfers and government requests. Security/system owners provide operating evidence; supplier owners reconcile external handling. Management approves risk and resources; independent reviewers challenge observations. AI prepares metadata and questions, not legal classification, transfer approval, incident reporting or disclosure decisions.

## Before starting

Follow the [agent runbook](../agent-runbook.md). Record the entity, data activity, systems, locations, period, owner, inputs, expected output and exit check. Obtain approved scope, classification criteria, legal obligation register and handling permissions. Missing determinations stay explicit. Use authorized metadata rather than exposing sensitive datasets in chat or this repository.

## Ordered workflow

**Data classification and lifecycle review.** Map a dataset to classification, handler and transfer destination. Seek a competent decision on important-data status and record the safeguards and evidence for each downstream handling step.

| Step | Action and owner | Output and exit check |
| --- | --- | --- |
| 1. Establish scope | Legal/data owners identify activities, applicable sources, sector direction and unresolved classifications. | Versioned applicability record; missing classification is not a low-risk conclusion. |
| 2. Reconcile lineage | System/data owners trace collection, creation, use, transformation, sharing, storage and disposal against actual systems and suppliers. | Data-flow inventory with owners and discrepancies, including derived datasets. |
| 3. Confirm classification and duties | Authorized owners document category decisions, supporting criteria and resulting safeguards, assessments and reporting requirements. | Complete scoped obligation register; AI does not select a legal category or invent deadlines. |
| 4. Examine protection | Security reviewers compare approved requirements with actual access, monitoring, change and protection evidence for the relevant period. | Evidence-linked workpapers distinguishing policies from operation and preserving missing coverage. |
| 5. Review external handling | Supplier/legal owners reconcile recipients, locations, purposes and proposed transfers or government interactions with applicable decision requirements. | Exact decision packet with conditions; no disclosure or transfer is authorized by preparation. |
| 6. Test response and disposal | Owners supply approved exercise or retained event evidence. Reviewers trace incident escalation, retention decisions and disposal outcomes. | Expected/actual records, legal questions and unresolved copies; simulation stays labelled. |
| 7. Correct and retest | Owners obtain required change approval, implement assigned treatment and submit evidence for review. | Finding/action/retest chain with adverse results retained. |
| 8. Record and monitor | Coordinator reads back authorized decisions and assigns monitoring of classification, processing, recipients and source changes. | Owned review queue with scope and conditions; an old decision cannot automatically authorize a changed route. |

### Run the important-data reporting branch

Ask the designated owner how the data was classified and which authority’s catalogue or decision applies. For an important-data processor, trace the periodic risk assessment to its report and submission to the competent authority under Article 30. Preserve assumptions where classification is uncertain and assess outbound transfer separately. [Data Security Law](https://en.spp.gov.cn/2021-06/10/c_948426_2.htm)

Record the completion date of the annual network-data risk assessment. For an important-data processor under the measures effective August 20, 2026, route the report to the competent authority within 20 working days of completion and retain the delivery receipt. The end-of-January inspection-plan deadline belongs to authorities. [CAC implementation guidance, Article 16](https://www.cac.gov.cn/2026-08/20/c_1788889498173657.htm)

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Use the complete approved obligation register. These original examples are not a statutory catalogue. Preserve the full evidence corpus without trimming material supplied to a scorer.

| Package and owner | Verification | Limitation |
| --- | --- | --- |
| Lifecycle/classification — data/legal | Trace a dataset and derived output to purpose, owner, category decision, system and recipients; reconcile inventory discrepancies. | A selected trace cannot prove all data known or establish legal classification. |
| Protection/response — security | Trace a control issue through affected activity, observation, escalation, corrective action and retest. | Missing monitoring is a gap, not proof of no exposure. |
| Suppliers/sharing — vendor/legal | Compare actual recipient and location with the approved decision, conditions and provider evidence. | Contract promises alone do not demonstrate permitted or effective handling. |
| Government requests — legal | Check an approved synthetic case's routing, identity verification, authority review and recorded decision. | Do not disclose real data or treat a foreign request as an ordinary vendor transaction. |
| Retention/disposal — records | Compare approved treatment with system/provider readbacks and unresolved copies or holds. | A completed deletion job does not prove all relevant data disposed. |

Record source, collector, date, period, data activity, requirement reference, expected/actual result, evidence pointer, limitation, reviewer and next action. State selected test populations and untested scope. No live intrusive testing, transfer or destructive operation is authorized here.

<details>
<summary>Additional evidence requests and checks</summary>

### Data activity, lifecycle, and accountable-owner map

- **Request and owner:** Approved inventory of China-connected data activities; business purpose; categories and lineage inputs; collection, storage, use, sharing, retention, deletion, and system/location records; supplier/recipient context; and named data, product, security, privacy, and legal owners.
- **Validate and limit:** Trace a selected activity from collection or receipt to purpose, system, lifecycle record, location, owner, and disclosed supplier or recipient context. This supports a factual data-activity record; it cannot determine data classification, importance, legal purpose, local-storage duty, or whether an activity is permitted.

### Security, risk, and incident-response evidence

- **Request and owner:** Security design/operation references; access-review and monitoring records; data-protection test and exercise references; vulnerability and remediation tickets; selected incident timelines; recovery/retest evidence; and human approvals from security, engineering, operations, and data owners.
- **Validate and limit:** Follow a selected material vulnerability, control issue, or incident from affected data activity through evidence provenance, assigned owner, decision, remediation, recovery/retest, and retained limitation. Exclude personal data and sensitive security details. This can evidence a reviewable response trail; it cannot prove security effectiveness, determine incident severity, or decide reporting/notification obligations.

### Sharing, supplier, and government-interaction decision trail

- **Request and owner:** Human-approved sharing/entrusted-processing and cross-border review inputs; supplier instructions and change notices; due-diligence records; government-request escalation records where applicable; exception/risk decisions; management review; and regulatory-change monitoring owned by privacy, procurement, legal, security, and leadership.
- **Validate and limit:** Trace a selected supplier, sharing, outbound-flow, or government-interaction case to factual inputs, authorized decision-maker, conditions, expiry, action owner, and later review. This supports accountable governance; it cannot approve a transfer, determine disclosure legality, direct a response to government, submit a filing, or accept risk.

</details>

## Failure branches and decisions

- **Unclear category or catalogue:** preserve factual lineage and seek the named legal/data-owner decision; do not infer important-data status from a keyword.
- **Unknown derived data or recipient:** reopen the map and identify the activity owner before relying on prior scope.
- **Failed safeguard or exposed route:** retain adverse evidence and escalate to the security/incident owner, preserving original timing.
- **Missing transfer decision:** prepare the exact route and requirements question; do not move data to test whether it works.
- **Foreign authority request:** route to legal through the approved process, preserving the request and access restrictions; no automatic disclosure.
- **Supplier or disposal evidence absent:** retain the missing scope/period and assigned request; do not substitute a contractual promise for readback.
- **Interrupted action or uncertain submission:** preserve last completed step, versions and pending decisions; inspect the destination before retrying.

## Cadence and renewal

Use applicable legal and sector requirements and actual decision conditions. Internal annual review is an owner-selected practice, not a universal statutory timer. Reassess after changes in purpose, classification inputs, derived data, systems, recipients, locations, incidents or official direction.

## Completion and handoff

A preparation packet includes approved scope/classification decisions, lineage, complete obligations, protection evidence, recipient/transfer questions, incident and disposal records, findings/retests and monitoring owners. Mark omissions. Filings, disclosures and transfers are separate authorized milestones requiring destination evidence. Handoff specifies next action, owner, due date and dependency.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for shared applicability, authority, evidence, technical-test, exception, source-change and renewal requirements.
