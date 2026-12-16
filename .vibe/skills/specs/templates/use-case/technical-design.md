---
date: "{{ YYYY-MM-DD }}"
status: draft
use-case: "{{ use-case-slug }}"
optional: true
instructions: |
  Describe how approved behavior will be implemented; inspect existing code and conventions before proposing changes.
  Create this optional document only for useful design decisions. Replace `{{ ... }}`; mark irrelevant sections `N/A` with rationale.
  Human approval sets `approved`; revisions return to `draft` for renewed human approval. Rely on Git for version history. Link requirements and functional behavior rather than restating them.
  Link existing ADRs rather than copying them; create one when a decision merits a durable record.
  Keep executable tasks and actual verification results in stories, not here.
  Record unresolved technical questions, assumptions or risks with an owner and validation needed; the human resolves blockers before approval. Use `None` when clear.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Use case title }} — Technical design

## Basis and affected system

{{ Approved requirement IDs/design links; affected components, existing constraints and relevant code paths. }}

## Design and interfaces

{{ Component responsibilities and request/event/data flow; link a diagram if useful. Identify new/changed APIs, schemas, errors and compatibility boundaries. }}

## Decisions and trade-offs

| Decision / ADR | Rationale and alternatives | Consequences |
| --- | --- | --- |
| {{ choice or ADR link }} | {{ why this over alternatives; reuse existing stack where suitable }} | {{ cost, risk and affected requirement IDs }} |

## Data and trust boundaries

{{ Storage/model changes, ownership, validation and authorization; privacy, retention/deletion and secret handling. Reference governing requirements. }}

## Failure and operational behavior

{{ Relevant timeouts, retries/idempotency, concurrency, recovery and resource limits; logs/metrics/alerts and how requirement targets will be met. }}

## Delivery and verification approach

- Delivery: {{ compatibility, migrations, configuration/dependencies, rollout and rollback/recovery approach; identify required human actions }}
- Verification: {{ map design risks/requirement IDs to test levels and environments; reference the project Definition of Done for shared gates }}

## Open decisions

{{ Unresolved technical questions, assumptions or risks, owner and validation needed }}
