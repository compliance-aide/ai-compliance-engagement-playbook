# BSI Standard 200-2 — IT-Grundschutz methodology guide

> Original operational guidance, not BSI methodology text or a certification result.

## Source and applicability

Use the [official BSI 200-2 publication](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Grundschutz/International/bsi-standard-2002_en_pdf.pdf?__blob=publicationFile&v=2).
BSI section 3.3 distinguishes basic, core and standard protection and calls for a management decision on approach and scope. Obtain the applicable methodology and Compendium editions before detailed requirement mapping. [BSI Standard 200-2](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/BSI_Standards/standard_200_2.pdf?__blob=publicationFile&v=2#page=3)
See the [author record](../refresh-reviews/bsi-standard-200-2.md).

Record the selected approach and its actual boundary. A focused critical-asset
engagement cannot establish protection of the entire organisation. Management and
qualified security leadership choose the approach; AI must not select it merely
to reduce the work needed for a favourable result.

## Engagement focus

Connect the approved information domain to its objects, protection decisions,
applicable requirements, observed gaps and verified implementation. Keep the
methodology edition separate from the Compendium edition and system version.

## Roles

Management owns scope, resources and residual risk. Security leadership owns the
method and modelling decisions. Business owners provide protection-impact facts;
operators supply actual evidence and perform authorised changes. Independent
reviewers challenge coverage. AI may reconcile metadata and draft mappings, but
cannot approve protection needs, exceptions, risk acceptance or certification.

## Before starting

Obtain approach/scope approval, source editions, business-process and object
inventory, dependency map, protection-impact inputs, existing model, test authority
and evidence permissions. If a source is unavailable, organise factual inventory
while keeping requirement conclusions pending. Follow the [agent runbook](../agent-runbook.md).

## Ordered workflow

**IT-Grundschutz methodology.** Have the security lead select the methodology and model the information domain. Trace one target object to the applicable building block, implementation check and residual action.

| Step | Action and owner | Output and exit check |
| --- | --- | --- |
| 1. Pin approach and scope | Management/security record the intended approach, information domain and exclusions. | Approved scope and source editions; no implied organisation-wide conclusion. |
| 2. Reconcile structure | Owners identify processes, information, applications, systems, connections and infrastructure. AI checks relationships. | Object/dependency register with unexplained omissions visible. |
| 3. Determine protection needs | Business/security evaluate impacts and dependencies under the approved method. | Owned protection decisions and rationale; AI suggestions remain draft. |
| 4. Model requirements | Security selects applicable source references and records adaptations or exclusions for each object/group. | Reviewed mapping with version and rationale; no invented module text. |
| 5. Check actual implementation | Authorised reviewers compare expected requirements with observed evidence. | Per-claim results distinguish implemented, absent, partial and untested states. |
| 6. Resolve additional risk | Security/risk identify where the chosen method requires further analysis; management decides treatment. | Risk-analysis references, decisions and additional work, without silent omission. |
| 7. Implement and retest | Operators perform approved changes; reviewer repeats affected checks. | Gap/change/retest trail and unresolved items. |
| 8. Maintain the model | Security evaluates changes; management reviews remaining risk and next work. | Updated model and evidence queue with prior decisions retained. |

The exact method depends on the approved approach and source. This coordination
sequence does not replace approach-specific instructions or a certification audit.

### Apply the selected Grundschutz approach to the information domain

For Standard Protection, build the structural analysis and protection-needs determination, model the domain against applicable building blocks and compare implementation with the model. Route elevated protection needs or unmapped target objects for supplementary risk analysis. If management chose Basic or Core Protection, record the narrower coverage and intended next stage. [Source for this decision](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Grundschutz/International/bsi-standard-2002_en_pdf.pdf?__blob=publicationFile&v=2#page=65)

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

| Evidence and custodian | Check | Expected observation | Failure or limit |
| --- | --- | --- | --- |
| Structure map, architecture | Reconcile a process with supporting objects and dependencies. | Objects have stable IDs and owners. | An incomplete inventory cannot support complete modelling. |
| Protection/grouping decisions, security | Compare group membership with approved protection needs and relevant properties. | Grouping has a substantive rationale. | Grouping solely to reduce record count conceals differences. |
| Mapping/check records, reviewer | Trace an object to source reference and actual observation. | Edition, applicability and observed state are explicit. | A copied checklist is not implementation evidence. |
| Risk/treatment/retest trail, risk/operators | Follow a gap through decision, change and verification. | Retest addresses the original condition. | A completed change ticket cannot establish effectiveness. |

<details>
<summary>Additional evidence requests and checks</summary>

### Method-selection, scope, and structure package

- **Request and owner:** Security leadership, architecture, and business owners provide approved methodology/approach decision, organizational and service boundary, structure/asset/dependency records, protection needs or objectives, accountable owners, and changes affecting scope.
- **Validate and limit:** Trace a selected service or asset grouping from stated scope to structure record, protection decision, named owner, and source date. This can support a transparent application boundary; it cannot determine the correct approach, prove complete modeling, or establish sufficiency.

### Implementation, gap, and risk-decision package

- **Request and owner:** Service, security, and risk owners provide implementation references, documented gap or deviation records, risk analysis/decision references, treatment actions, target dates, owners, and completion or retest evidence.
- **Validate and limit:** Inspect a selected gap from discovery through its affected boundary, evidence, human decision, treatment, and validation record. This can support visible handling of one identified gap; it cannot prove all gaps are known, authorize exceptions, or make a conformance conclusion.

### Review, maintenance, and renewal package

- **Request and owner:** Program and service owners provide review schedules, change-impact assessments, operating evidence samples, internal-review results, improvement actions, and management review decisions for the period.
- **Validate and limit:** Trace a selected material change through impact review, owner decision, updated evidence, independent challenge, and follow-up action. This can support disciplined maintenance; it cannot establish ongoing effectiveness or replace an external assessment.

</details>

## Failure branches and decisions

Missing methodology or Compendium text blocks detailed conclusions, not permitted
inventory. A new dependency requires impact review before reusing a prior mapping.
Contradictory implementation evidence remains an unresolved finding. Higher-impact
objects must not inherit a lower-impact group's conclusion without review. After
interruption, check the actual object version and prior changes before retesting.

## Cadence and renewal

Review after material process, object, dependency, threat, incident or source changes.
Quarterly evidence review and annual management renewal are planning defaults.
Source updates require a recorded delta and approved migration; do not silently
replace references in completed workpapers.

## Completion and handoff

Deliver approach/scope, structure and protection records, reviewed model, checks,
risk/treatment decisions, retests and next queue. Name unmodelled objects, untested
requirements and source-access gaps. Independent source, engagement and skeptical
review and named human publication approval remain pending. Original instructions
and links only; no source modules or private evidence reproduced.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md).
