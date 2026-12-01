# NIST SP 800-86 forensic-integration engagement guide

## Source and applicability

> Original operational guidance, not NIST guidance, legal advice, a law-enforcement determination, an investigative conclusion, or a compliance claim. Confirm current material through [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) and the organization’s approved incident-response, legal, privacy, records, and investigative direction.

Publisher record checked December 1, 2026. [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final), published August 2006.

## Ordered workflow

### Engagement work order

**Forensic evidence and custody chronology.** Identify lawful collection authority, sources, preservation procedures and evidence custodians for the incident. Trace acquired material through integrity checks, analysis, chain of custody and approved disposition.

Trace collection, examination, analysis and reporting separately. Record custody, preservation and provenance and have the authorized investigator decide how conflicting timestamps or incomplete evidence affect the interpretation. [Source for this check](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf)

## Engagement focus

Maintain a forensic-readiness capability that enables appropriate technical investigation of security incidents and operational issues without compromising legal, privacy, or business decision-making. Connect material systems and data sources to preservation procedures, evidence access, handling records, technical collection methods, analysis handoffs, case records, retention decisions, and communication boundaries. Treat technical evidence collection as distinct from legal privilege, law-enforcement activity, personnel action, regulatory reporting, and conclusions about responsibility.

## Roles

Assign accountable executive, incident-command, security, platform, application, data, legal, privacy, records-management, human-resources, and service-owner roles. Operators maintain forensic-readiness procedures, source and access inventories, preservation and collection records, evidence-handling records, technical case artifacts, legal or privacy handoffs, retention approvals, exercise results, and remediation status.

AI may organize supplied case and readiness records, flag missing handling artifacts, trace documented evidence sources to owned systems, and draft workpapers for human review. AI cannot collect or alter evidence, make an investigative or legal finding, identify a person as responsible, determine disclosure duties, make a compliance conclusion, attest for management, or replace independent review.

## Before starting

Agree the population, review period and custodians for **Evidence-source, authority, and readiness package**. Record access restrictions and outstanding requests in the [agent runbook](../agent-runbook.md).

## Evidence and test plan

Read and map the admitted evidence using the [two-pass evidence review](../two-pass-evidence-review.md).

### Evidence-source, authority, and readiness package

- **Request and owner:** Incident-command, security, platform, application, data, legal, privacy, records, and service owners provide material-system/source inventory, collection and preservation procedures, access-role records, ownership map, retention/hold references, approved tool/process boundaries, and readiness exercises.
- **Validate and limit:** Trace one material evidence source to its system owner, authorized access path, preservation procedure, handling boundary, and current review date. This can show documented readiness; it cannot authorize collection, establish legal privilege, or prove all sources are available.

### Preservation, collection, and chain-of-handling package

- **Request and owner:** Authorized incident, technical, legal, privacy, and records personnel provide case authorization or intake reference, preservation notices, evidence identifiers, custody/transfer logs, collection-method record, integrity checks, storage/access records, and exceptions.
- **Validate and limit:** Sample a closed or exercise case record from authorization through preservation, documented collection, custody transfers, integrity evidence, access restriction, and exception handling. This assesses record continuity; it cannot determine evidentiary admissibility, direct collection, or conclude what occurred.

### Analysis handoff, retention, and improvement package

- **Request and owner:** Technical analysts, incident-command, legal, privacy, records, service, and independent-review owners provide approved analysis handoffs, factual technical findings, retention/disposition decisions, communication approvals, exercise lessons, corrective actions, and retest evidence.
- **Validate and limit:** Trace a selected technical observation to its evidence reference, analyst/handoff record, documented limitation, human decision point, and corrective follow-up. This cannot identify responsibility, determine reporting duties, or make a legal or compliance conclusion.

## Failure branches and decisions

If the **Preservation, collection, and chain-of-handling package** workpaper lacks the requested record or contradicts another source, identify the affected assertion, request the missing evidence from its custodian and retain both observations for review.

## Cadence and renewal

Assign review of forensic guidelines and procedures to management. NIST generally recommends at least annual review and review when relevant policies, procedures or other conditions change. Separately schedule exercises of evidence preservation and handoffs appropriate to the sources and jurisdictions in scope. [SP 800-86, policy and procedure review](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-86.pdf#page=22)

## Completion and handoff

Return the indexed workpapers for **Evidence-source, authority, and readiness package**, **Preservation, collection, and chain-of-handling package**, **Analysis handoff, retention, and improvement package**. Include each outstanding decision, its owner and the evidence required to close it.

## Universal engagement contract

Apply the [universal engagement contract](../universal-engagement-contract.md) for the shared applicability, authority, evidence, technical-test, exception, source-change, and renewal requirements that govern this framework engagement.
