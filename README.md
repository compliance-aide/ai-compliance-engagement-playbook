# AI Compliance Engagement Playbook

Open, source-linked operating guidance for AI-assisted, year-round compliance
engagements. It helps a team organize work for a framework without replacing
the framework publisher, a qualified auditor, legal counsel, a system owner, or
an authorized signer.

## What this repository is

- A repeatable lifecycle for planning, operating, assessing, and renewing a
  compliance engagement.
- Guardrails for AI agents that assist system operators and independent
  assessors.
- Reusable records for evidence, tests, findings, remediation, and decisions.
- A publication workflow for framework guides that starts with official sources.

## What it is not

It is not a certification, legal advice, an audit opinion, an authorization to
accept risk, or a substitute for an applicable framework or assessor method.
AI must not make attestations, submit declarations, accept risk, or alter
production systems without the approval specified in the engagement charter.

## Start here

The [requirements and engagement walkthroughs](docs/refresh-reviews/2026-12-01-workflow-walkthroughs.md) cover 537 packets and show how the revised guides handle realistic decisions. The [catalog](docs/refresh-reviews/catalog.json) records the decision and source checked for each packet.

Choose the customer’s requested outcome in the [engagement router](docs/choosing-a-packet.md). For a large evidence set, use the [two-pass evidence review](docs/two-pass-evidence-review.md) to check both model responses against the original pages.

1. Read [the operating model](docs/operating-model.md), then execute one item at
   a time with [the agent runbook](docs/agent-runbook.md) and
   [work-item record](templates/work-item.md).
2. Follow [the AI-agent execution protocol](docs/ai-agent-execution-protocol.md)
   to keep computer use, evidence, operator support, and auditor support separate.
3. Use the [universal engagement contract](docs/universal-engagement-contract.md)
   inherited by every guide: applicability, authority, evidence, technical-test,
   exception, and renewal records. A link establishes the required method; it is
   not proof that a particular engagement or existing guide has completed every
   record.
4. Create an engagement charter from [the template](templates/engagement-charter.md).
5. Start an [evidence register](templates/evidence-register.md) and use an
   [independent-review workpaper](templates/independent-review-workpaper.md)
   for reviewer testing.
6. Follow the [source research policy](docs/source-research-policy.md) before
   creating or updating a framework guide.
7. Use [the framework template](docs/framework-template.md), then obtain
   independent review and named human approval before publishing it.

The shared design choices and their public-repository research basis are
recorded in [the repository design research record](docs/repository-design-research.md).

## Framework guides

The repository deliberately does not republish copyrighted standards,
proprietary crosswalks, or derived mappings. A framework guide may be added
only when it is grounded in official, redistributable sources and its license,
edition, scope, and reviewer are recorded. See the [framework index](docs/frameworks/INDEX.md).

## License and attribution

Original material in this repository is licensed under Apache-2.0. Referenced
standards, trademarks, mappings, and source documents remain subject to their
respective owners' terms. See [GOVERNANCE.md](GOVERNANCE.md).
