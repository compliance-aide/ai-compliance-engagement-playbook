# UK AI Cyber Security Code of Practice engagement guide

## Source and applicability

> Original operational guidance, not UK government text, a security determination, a legal interpretation, or a compliance claim. Confirm current material through the [UK AI Cyber Security Code of Practice](https://www.gov.uk/government/publications/ai-cyber-security-code-of-practice) and applicable authority.

## Ordered workflow

**AI product security lifecycle review.** Identify developer, operator and supply-chain responsibilities for one model-backed service. Trace a release through risk review, approved evidence, deployment and post-release monitoring.

### Trace one system with multiple AI supply-chain roles

Identify which party develops the model, integrates it, operates the service and provides data. Where one party has several roles, inspect its evidence for each. Test the handoff for model updates or withdrawal, security reporting and communication to downstream operators. Mark the adopted code and any binding obligations separately. [Source for this decision](https://www.gov.uk/government/publications/ai-cyber-security-code-of-practice/code-of-practice-for-the-cyber-security-of-ai)

## Engagement focus

Maintain an AI-system security lifecycle record that connects intended use, accountable owners, model and data dependencies, environments, supplier and component context, security risks, design and operating evidence, monitoring, incidents, vulnerability handling, changes, retirement decisions, and review dates. Keep model behavior, product claims, and security evidence separate. Record sources, scope, limitations, and human decisions so an assessment can test the system’s security posture without treating an AI-generated analysis as authoritative.

## Roles

Product, engineering, security, privacy, data, model-risk, legal, procurement, operations, and executive owners retain accountable decisions. System owners maintain lifecycle context; security owners coordinate assurance; data and model owners maintain approved evidence; incident authorities decide escalation; and auditors evaluate evidence in their independent role. Independent reviewers sample lifecycle paths from intended use through dependencies, design, deployment, monitoring, incident handling, change, and retirement, challenging unclear ownership, unmanaged suppliers, stale threat assumptions, and unsupported security claims.

AI may organize authorized metadata, identify missing lifecycle or review fields, compare approved records with retained evidence, draft questions, and prepare non-authoritative workpapers. AI cannot determine model suitability, authorize deployment, select or approve safeguards, decide an incident outcome, make a product-security claim, accept risk, alter evidence, or claim compliance.

## Before starting

Agree the population, review period and custodians for **AI security ownership and boundary package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### AI security ownership and boundary package

- **Request and owner:** Approved intended-use/misuse records, model/data/component inventories, deployment-boundary diagrams, dependency and supplier records, threat/risk decisions, and accountable assignments from product, engineering, security, data, and procurement owners.
- **Validate and limit:** Trace one selected AI service from intended use through dependencies, environment boundary, threat decision, and review date. This supports bounded traceability; it cannot establish model safety, inventory completeness, or acceptable risk.

### Secure lifecycle and response package

- **Request and owner:** Authorized design/security reviews, change/release approvals, test outputs, access/configuration evidence, vulnerability and incident records, and remediation/retest evidence from engineering, security, and operations owners.
- **Validate and limit:** Follow one selected change, vulnerability, or incident through human triage, authorization, corrective action, and retest. This demonstrates that path only; it cannot prove continuous effectiveness or incident closure.

### Monitoring, supplier, and assurance package

- **Request and owner:** Monitoring and alert-review records, supplier assurance/change notices, exception register, assurance results, management decisions, and independent-review observations from security, operations, procurement, risk, and audit owners.
- **Validate and limit:** Trace one monitoring exception or supplier change to assessment, escalation, decision, mitigation, and independent challenge. This cannot certify supplier security, approve an exception, or replace assurance.

## Failure branches and decisions

If the **Secure lifecycle and response package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Reassess before material model, data, component, supplier, deployment, incident, threat, or legal changes; monitor relevant evidence routinely and conduct an independent readiness review.

## Completion and handoff

Return the indexed workpapers for **AI security ownership and boundary package**, **Secure lifecycle and response package**, **Monitoring, supplier, and assurance package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
