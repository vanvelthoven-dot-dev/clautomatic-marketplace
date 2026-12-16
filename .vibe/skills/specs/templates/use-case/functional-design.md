---
date: "{{ YYYY-MM-DD }}"
status: draft
use-case: "{{ use-case-slug }}"
optional: true
instructions: |
  Describe externally observable behavior, not implementation. Create this optional document only when it clarifies requirements.
  Replace `{{ ... }}`; omit irrelevant sections with rationale. Human approval sets `approved`; revisions return to `draft` for renewed human approval. Rely on Git for version history.
  Reference requirement IDs instead of repeating goals, scope or quality targets; leave implementation choices to technical design.
  Record unresolved behavior questions or conflicts with an owner and impact; the human resolves blockers before approval. Use `None` when clear.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Use case title }} — Functional design

## Basis

{{ Link to requirements, including applicable cross-cutting concerns; identify requirement IDs addressed. }}

## Actors and entry conditions

{{ Actors, permissions, trigger and preconditions; identify the user/system boundary. }}

## Interaction flow

| Step | Actor action / input | System response / observable state | Requirement |
| --- | --- | --- | --- |
| {{ 1 }} | {{ action }} | {{ response and resulting state }} | {{ ID/link }} |

### Alternatives and failures

{{ Alternate paths, invalid/unauthorized actions, cancellation, retries and recovery; refer to flow steps and requirement IDs. }}

### Completion

{{ Success/failure postconditions, state transitions and observable side effects. }}

## Rules and information

{{ Business rules, calculations, domain entities/relationships and validation rules needed to explain behavior. Link authoritative definitions. }}

## Experience and access

{{ Relevant screens/API interactions, content, empty/loading/error states and accessibility behavior; link mockups or examples. }}

## Open decisions

{{ Unresolved behavior questions or conflicts, owner and impact }}
