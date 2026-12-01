# Colorado AI law — engagement guide

> Original operational guidance, not legal advice. Treat the current framework as prospective and verify the [Colorado Attorney General AI page](https://coag.gov/ai/) before use.

## Engagement decisions for December 2026 and early 2027

1. Before 1 January 2027, inventory consequential decisions in covered domains. Record whether the technology materially influences each decision, statutory exclusions, the developer, deployer, decision owner and Colorado consumer. Use the enacted SB26-189 version for this inventory. [Signed act and legislative summary](https://leg.colorado.gov/bills/sb26-189)
2. For a covered product, request the developer's technical documentation and update history. The deployer should test its interaction notice, adverse-outcome instructions, personal-data access/correction and any applicable human-review path on a fictional case. Retain the inputs used, final decision, date and delivery evidence in the restricted case system. Assign the statutory record-retention period of at least three years to the owner. [Colorado legislative record](https://leg.colorado.gov/bills/sb26-189)
3. The Department adopted ADMT and chatbot rules on 19 November 2026. Its notice describes further opinion, filing and publication steps before final effectiveness. Confirm the official publication and effective date before applying rule-specific requirements. The separate chatbot act calls for its own applicability determination. [Attorney General rulemaking record](https://coag.gov/ai/)

4. Maintain a separate enforcement timeline. On 27 April 2026 the federal court in *X.AI LLC v. Weiser* ordered the defendant to refrain from initiating enforcement, including investigations, for alleged violations of SB24-205 or a replacement enacted that session arising from conduct on or before 14 days after its ruling on xAI’s forthcoming preliminary-injunction motion. This covers the SB26-189 replacement. Keep the statutory date, rule publication, court ruling date and date of the conduct in distinct fields. Counsel checks the current docket and any later order before advising on exposure. Continue readiness work for applicable consumer rights. [D. Colo., No. 1:26-cv-01515, ECF 24, operative ¶¶1–3](https://storage.courtlistener.com/recap/gov.uscourts.cod.253513/gov.uscourts.cod.253513.24.0.pdf)

## Engagement focus

Identify consequential-decision workflows and organizational role; maintain decision-data lineage, outcome review, notices, correction/human-review, vendor, complaint, and remediation evidence; refresh after material changes.

## Roles

Operators track workflow evidence; independent reviewers sample outcomes and remediation. AI may flag potential coverage and assemble case evidence, but cannot decide applicability, make or reconsider decisions, issue notices, or respond to regulators. The engagement owner sets review dates from the risks, changes and commitments in scope.

## Source and applicability

The [Attorney General rulemaking record](https://coag.gov/ai/) identifies SB26-189 as replacing the 2024 provisions with an automated decision-making technology (ADMT) law effective January 1, 2027. It identifies developer/deployer requirements and personal-data request/correction rights. The August 2026 proposal was followed by adoption on 19 November 2026. Check the adopted text and effective-date record. Do not treat proposed text as final law or reuse an old high-risk-AI checklist without reviewing the replacement.

Use the [SB26-189 official legislative record](https://www.leg.colorado.gov/bills/SB26-189), enacted text and current rulemaking together. This guide focuses on consequential-decision workflows. Screen conversational-service features separately for the Chatbot Safety Act identified by the Attorney General; do not assume this guide covers that separate regime. Preserve distinct effective dates, source versions and applicability decisions.

The risk and fairness work below is original readiness guidance. It is not a claim that the replaced statute's impact-assessment or reasonable-care duties remain unchanged. Counsel must map each asserted legal obligation to the enacted successor and any effective final rules.

## Before starting

Follow the [agent runbook](../agent-runbook.md). Name legal, product, decision-operation, data and vendor owners. Inventory actual uses of model outputs, including recommendations or rankings that influence a later human decision. Human involvement alone does not resolve statutory coverage. Keep real case data in approved environments and use synthetic cases for workflow demonstrations.

## Ordered workflow

| Step | Action and accountable owner | Output and exit condition |
| --- | --- | --- |
| 1. Freeze the source basis | Legal owner records enacted provisions, effective dates and proposed-versus-final rule status. | Versioned obligation register; superseded assumptions remain traceable but cannot silently govern current plans. |
| 2. Map actual decision use | Product and business owners trace input data, model/vendor version, output, human action and consequential outcome. | Workflow inventory with population, purpose, role and unresolved coverage questions. |
| 3. Decide applicability | Counsel evaluates each workflow, organizational role and exception against current definitions. | Approved decision with source rationale; unknown coverage stays open rather than defaulting to exempt. |
| 4. Build complete readiness coverage | Agent maps every applicable obligation to owner, evidence, implementation task and due date. | Full register separating legal requirements, draft-rule scenarios and voluntary risk controls. |
| 5. Reconcile provider information | Engineering and procurement owners obtain documentation for actual deployed versions and compare intended use, limitations and review instructions with local operation. | Version-linked evidence and unresolved mismatches; a generic vendor statement does not establish appropriate use. |
| 6. Exercise consumer workflows | Authorized testers use synthetic requests to trace notices, data retrieval/correction and applicable human-review paths through all affected components. | Observed results, timing, owners and limitations; a policy promise is not working execution. |
| 7. Correct and retest | Owners implement approved fixes; reviewers check both system changes and the resulting decision/communication workflow. | Retest evidence and unresolved findings; no automated adverse decision or reconsideration by the drafting agent. |
| 8. Approve and monitor | Legal and accountable leaders review readiness, claims and future source changes. | Approved deployment/communication decisions where required, monitored changes and clear next actions; no automatic compliance declaration. |

### Test the handoff after a consumer challenges the data

Under the applicable statutory and rule dates, have the deployer trace an adverse outcome to the recorded factors and the data used. Walk a correction through receipt, verification, responsible party, any applicable human review and notice of the outcome. Match the retained decision record to the product version and developer documentation in effect on that date. [Source for this decision](https://leg.colorado.gov/bills/sb26-189)

## Enacted documentation and notice checks

Use [signed SB26-189, sections 6-1-1702–1705, pages 9–15](https://www.leg.colorado.gov/bill_files/116489/download) for these workpaper checks, subject to coverage and sector-specific provisions:

- Developer release notes need direct notice to each deployer when used to satisfy material-update notification. Record both the published content and delivery evidence.
- Retention clocks differ: developer records run at least three years from record creation; deployer records run at least three years from the consequential decision. Longer applicable retention duties still govern.
- Trace notice before covered use and any qualifying adverse-outcome disclosure within thirty days after the decision. Preserve the decision timestamp, notice version and delivery evidence separately.
- Test the route for requesting data correction and meaningful human review. Correction of factual personal-data errors differs from changing an opinion, prediction or score. Record the applicable limitations and human decision authority.
- Verify accessibility and legally reviewed sector-specific notice alternatives; an existing notice is not automatically sufficient.

Keep developer and deployer obligations on separate rows even when one organization fills both roles. Do not close a failed delivery test merely because a release note or notice template exists.

## Failure branches and decisions

- **Old legal checklist:** retain useful evidence, but remap obligations to the replacement law before claiming coverage.
- **Draft rule supplies a detail absent from enacted text:** track it as a planning scenario and assign a source-watch owner; do not label it an effective requirement.
- **Model version changed without provider documents:** identify affected workflows and prevent unsupported reuse of old assurances.
- **Correction stops in one database:** trace downstream decision inputs and caches before reporting complete execution.
- **Fairness metric looks good but complaints persist:** preserve both signals and investigate scope and subgroup limitations; do not infer absence of discrimination from a single aggregate.

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

**Source and rights snapshot.** Use the official [Colorado Attorney General AI page](https://coag.gov/ai/), current Colorado statutes/rules identified from that source, and qualified Colorado legal counsel; prior snapshot dated 2026-07-31; revalidate the amended law and rule status before use. This original plan is prospective operational preparation, not legal advice, a determination of covered developer/deployer status, a high-risk-system classification, an impact-assessment conclusion, or a compliance representation.

### 1. Consequential-decision workflow and role boundary

- **Request and owner:** Inventory of AI-assisted decision workflows; intended decision/use record; affected population and deployment context; model/system and vendor components; human-review/override design; release identifiers; and named product, business, HR/operations, engineering, privacy, and legal owners. Preserve the human-approved scope assumptions and unknowns.
- **Validate and limit:** Trace a selected workflow to its business decision, owner, model/service version, input/output context, vendor/dependency record, human-review point, and counsel-reviewed applicability question. This supports a factual workflow packet; it cannot decide whether the system, decision, organization, or person is covered or classify a system as high risk.
- **AI and trigger:** AI may compare approved inventories with deployment metadata and flag missing owners, version records, or review gates. Legal and accountable business humans decide scope and role. Refresh before a new consequential workflow, new AI provider/model, materially changed output use, or deployment context change.

### 2. Risk, fairness, and human-oversight evidence

- **Request and owner:** Human-approved impact/risk review inputs; intended-use and limitation record; data/feature provenance summaries; testing and outcome-monitoring references; human-review/override and escalation procedures; reviewer training; documented remediation decisions; and governance approval records.
- **Validate and limit:** Sample a selected workflow or release from approved risk inputs through test references, named reviewer, observed limitation, human oversight or escalation design, remediation action, and retest. Use de-identified or synthetic evidence where possible. This can support traceability of the organization’s process; it cannot demonstrate absence of bias, prove validity, decide reasonable care, or establish an impact-assessment result.
- **AI and trigger:** AI may organize approved test metadata, identify missing approvals, and draft review questions; it cannot set decision criteria, make/reconsider an outcome, approve a risk decision, or declare a workflow fair. Humans approve deployment, risk treatment, remediation, and closure. Trigger after material model/data/threshold/purpose change, anomaly, complaint pattern, or failed monitoring.

### 3. Notice, feedback, vendor, and incident/change governance

- **Request and owner:** Human-approved notice and internal/external communication records where applicable; feedback/complaint intake and de-identified case trail; vendor due-diligence, responsibility, and change notices; incident/rollback evidence; source-change watch; and management review/resolution records.
- **Validate and limit:** Trace a selected feedback, vendor change, or material incident to the affected workflow, responsible owner, decision/escalation, communication approval, remediation or rollback, and subsequent review. This supports accountable governance; it cannot determine notice obligations, decide an individual outcome, establish a response’s legal sufficiency, or report to a regulator.
- **AI and trigger:** AI may classify approved internal metadata for triage and flag aging cases or vendor/model changes; it cannot issue notices, respond externally, bind the organization, make a filing, or close a complaint. Authorized humans decide communications, regulatory interactions, risk acceptance, and closure. Review on the agreed schedule and on a material workflow, vendor, incident, or legal-source change.


## Cadence and renewal

Quarterly review and annual reconciliation are internal planning conventions unless an applicable source establishes a specific duty. Refresh on model, data, threshold, intended-use, population, vendor, complaint or legal-source changes. Recheck final rules before the operative milestone; a dated prospective plan is not evidence of compliance after commencement.

## Completion and handoff

Deliver the source/version register, workflow applicability decisions, complete obligation coverage, provider records, synthetic test results, open gaps and human-approved next actions. Label prospective, draft-rule and effective obligations distinctly. Identify the next action, owner and evidence needed without prior chat history; preserve statutory interpretation and individual outcome decisions for authorized humans.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
