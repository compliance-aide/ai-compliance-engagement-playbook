# December 1, 2026 · framework packet review

The [engagement router](../choosing-a-packet.md) starts with the decision a customer needs. The [full index](../frameworks/INDEX.md) retains all 537 original packet paths, including editions retained for historical or contractual use. Each packet identifies the authority, assignment, evidence work, decision owners, failure handling and next review. The [two-pass method](../two-pass-evidence-review.md) describes how to challenge an extraction and a final finding against the source material.

## What was checked

The review began with the July main-branch inventory and the September full-catalog and evidence-plan drafts. The full-catalog draft had 183 drafted packets and 354 pending at the commit used. Its old PR description understated its progress. The December work reviewed the remaining paths, preserved useful evidence requests, corrected edition and transition claims, and added packet-specific starting decisions. It retained source limitations and prior author records. The evidence packages describe proposed work an agent can carry out inside an authorized engagement.

The [source ledger](catalog.json) includes a row for each filename. The digest binds the row to the actual Markdown. Read the source-check depth and note before relying on a packet:

| Depth | What the author checked |
| --- | --- |
| `selected_rules` | Specific assessment routes, deadlines, transition decisions or published obligations were compared with the cited authority. The packet identifies the source for material dated claims. |
| `publication_metadata` | The publisher’s bibliographic, edition or withdrawal record was checked. For ISO entries the source includes ISO Open Data; the licensed clauses and assessor instruments require authorized access. |
| `authority_overview` | An authority publication, register or program overview supports the planning context. The customer still needs the governing instrument, jurisdiction or program instructions for a formal finding. |
| `locator_only` | The source pointer is recorded but the available source check did not establish its current status. Obtain the authority text before relying on that route. |

Of the 537 packets, 140 have checks against selected rules or assessment methods, 246 have publication-metadata checks, and 151 have authority-overview checks. Some overviews identify a controlled or licensed instrument that the engagement team must obtain.

The snapshot date is a research cutoff. A contract can still adopt an older edition. A proposal, announcement, effective date, application date and filing deadline can produce five different work items. Record the actual event, edition, owner and applicable provision at engagement intake. Scope and license questions for the underlying standard belong with the source owner or adopting organization.

## Independent challenge and recorded changes

A second agent challenged ten priority packets and worked through four intake cases. The [priority review record](2026-12-01-priority-review.json) retains its source list, findings, pre-correction answers and final dispositions. The review found a payment-page scanning obligation, an active FedRAMP transition, and route-specific evidence retention that a format check could never detect.

| Intake case | Corrected route and expected work product |
| --- | --- |
| A payroll client’s financial-statement auditor needs assurance on the payroll processor | Clarify intended users and subject. Route controls relevant to user entities’ financial reporting to SOC 1 with the CPA. Record scope and reporting period before requesting control evidence. [Router](../choosing-a-packet.md) |
| A merchant outsources checkout and redirects customers from its own webpage | Confirm all SAQ A eligibility conditions with the recipient. The specific embedded-form script criterion has a different trigger from ASV scanning. Request scoped passing scan records and remediation/rescan evidence for the merchant webpage. [SAQ A](../frameworks/pci-dss-4-0-1-saq-a.md) |
| A cloud provider wants the January 20x Class D pilot | Verify the same offering’s Class C application and its date, completeness and independent verification, and the Class D implementation commitment. Record tentative application dates and actual admission separately. [FedRAMP](../frameworks/fedramp.md) |
| A CUI contract explicitly requires CMMC Level 2 Self and a prior DoD Basic assessment exists | Preserve the distinction between Basic and Level 2 Self, evaluate the scoped objectives, record the annual affirmation obligation, and retain assessment artifacts for six years from the CMMC Status Date. Use the certification-specific hash-manifest route only when that assessment route applies. [Level 2](../frameworks/cmmc-level-2-program.md) |

The [worked audit](../two-pass-worked-audit.md) is a separate model exercise with two public reports, 288 physical pages and 37 chunks. Its original extraction and synthesis, targeted model rerun and source-based reviewer adjudication are preserved for inspection. It tests evidence handling across years, speakers, populations and assurance boundaries. The example and the four intake cases do not establish field performance across all 537 frameworks.

## Publication state

All revised packets are author drafts. The independent priority check covered selected public claims and routing behavior. Repository publication requires independent source, engagement and skeptical reviews, rights confirmation and a named human publication decision for the version released. These approvals have not been recorded for this catalog. The strict publication gate should continue to report the outstanding approvals.
