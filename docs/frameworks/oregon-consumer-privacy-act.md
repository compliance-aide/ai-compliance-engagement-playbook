# Oregon Consumer Privacy Act engagement guide

> Original operational guidance, not Oregon statutory text or legal advice. Confirm current requirements through the [Oregon legislative privacy materials](https://olis.oregonlegislature.gov/liz/2023I1/Downloads/CommitteeMeetingDocument/285470).

## Source and applicability

Apply ORS 646A.570–589 to covered entities serving Oregon residents. Check prior-year volumes, revenue and sale tests, exempt activities and any nonprofit coverage. Screen group data use separately from the corporate label. Current rules include universal opt-outs and restrictions on sales of precise geolocation or data about children under 16. [Oregon statutes](https://www.oregonlegislature.gov/bills_laws/ors/ors646A.html) · [Oregon DOJ consumer privacy](https://www.doj.state.or.us/consumer-protection/id-theft-data-breaches/privacy/)

## Engagement focus

Maintain a year-round record of personal-data processing, owner decisions, consumer requests, sensitive-data handling, vendor evidence, notices, assessments, incidents, and product or policy changes.

## Roles

Privacy and product owners maintain the operating record; security and procurement supply evidence; counsel confirms applicability; independent reviewers test evidence. AI can organize approved artifacts and identify stale decisions, but cannot resolve rights requests, interpret law, or authorize disclosures. Review material changes before release and retain human approvals and rationale.


## Before starting

Obtain the consumer population, actual sale and advertising revenue, SDK/recipient inventory, precise-location sources, age context, notice, rights queue and controller-processor contracts. Use the [agent runbook](../agent-runbook.md) to record owner, scope, source and evidence access.

## Ordered workflow

**Consumer rights and processor assurance.** Map requests and universal opt-out signals to the business purposes affected. Reconcile a deletion or opt-out with downstream recipients, exemptions and the documented appeal path.

1. Map each purpose and recipient to controller/processor status, privacy notice, lawful handling and retention. Complete an assessment for covered high-risk processing and record approvals and reassessment triggers.
2. From 1 January 2026, test the required opt-out preference signal on applicable services. Check covered sale of precise geolocation, and under-16 sale, targeted advertising and specified profiling restrictions. Trace actual downstream use of location or advertising IDs after a signal. [Oregon DOJ changes](https://www.doj.state.or.us/consumer-protection/id-theft-data-breaches/privacy/)
3. Test a consumer request, including the right to a list of specific third parties where applicable. Record receipt, authentication, systems searched, the 45-day response clock, any permitted extension notice and a separately reviewable appeal. [Statutory request procedures, ORS 646A.574–576](https://www.oregonlegislature.gov/bills_laws/ors/ors646A.html)
4. Have privacy and product owners review processor confirmations, update vendor language and retention schedules, and record operating retests after each remediation.

### Check the written appeal handoff

Test a denial using the contact path in the privacy notice. Reconcile the controller’s 45-day rights response and any justified extension with the separate 45-day appeals response. If the appeal is denied, verify the explanation and a way to complain to Oregon DOJ. For a list-of-third-parties request, check the names supplied against the controller’s documented choice of the statutory population and its actual disclosure records. [Oregon DOJ rights, third-party list and appeal guidance](https://www.doj.state.or.us/consumer-protection/id-theft-data-breaches/privacy/privacy-law-faqs-for-consumers/)

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

Select a website and mobile channel using the same advertising processor. Use redacted captures or synthetic test records to compare their disclosed recipient list, signal propagation and data-category treatment. Retain complete channel/recipient scope and counterevidence.

<details>
<summary>Additional evidence requests and checks</summary>

### Processing, purpose, sensitive-data, and notice package

- **Request and owner:** Processing and data-flow inventory; purpose, collection-source, data-category, sensitive-data, retention, recipient, and system records; notice/version history; and accountable product, privacy, data, engineering, and procurement owners. Identify the product, jurisdictional scope assumptions, provider boundary, and period covered.
- **Validate and limit:** Trace a selected declared processing flow from collection experience through system inventory, documented purpose, data categories, retention setting, recipient, and notice version; inspect evidence provenance and restricted access. This supports a factual operating map, not a legal processing classification, consumer-status finding, consent determination, or proof that notice is sufficient.

### Consumer-rights, preference, and appeal-operation package

- **Request and owner:** Request, verification, preference/opt-out, appeal, and response workflow descriptions; de-identified queue and outcome indexes; system-action logs; staff training; quality sampling; and corrective-action records from privacy operations, support, engineering, and legal owners.
- **Validate and limit:** Trace a de-identified test request, preference, or appeal through intake, routing, verification step, system action, human decision, response approval, and retained case record. This supports workflow traceability; it cannot authenticate a requester, decide an appeal, determine opt-out applicability, or establish that a response meets law.

### Assessment, processor, and change-governance package

- **Request and owner:** Human-approved risk/assessment inputs where counsel identifies relevance; processor/subprocessor diligence, instructions, and change records; security-test references; incident and remediation records; management review; and official-source monitoring from privacy, security, procurement, and leadership owners.
- **Validate and limit:** Trace a selected provider onboarding, high-impact change, assessment input, incident, or remediation item to source evidence, accountable authority, documented limitation, corrective action, and retest. This supports governed change oversight; it cannot decide a required assessment, accept risk, determine processor performance, or conclude notification duties.

</details>

## Failure branches and decisions

If one processor continues receiving covered data, identify the specific route and assign corrective work immediately. Keep the passing channel and the failing channel separate. Escalate age or data-classification uncertainty to legal review.

## Cadence and renewal

Revisit after a new location source, change to ad-tech inventory, introduction of a new minor-facing feature, or material change to high-risk processing. Track outstanding statutory request deadlines throughout.

## Completion and handoff

Deliver the applicability decision, processing inventory, assessment records, rights/appeals receipts, signal test and vendor exceptions. Authorized owners approve rights responses and remediation.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
