---
date: "{{ YYYY-MM-DD }}"
status: draft
optional: false
instructions: |
  Maintain this required project-level document at `specs/design.md`.
  Describe each application and its user-facing purpose and behavior at a high level; keep technical implementation choices in `specs/architecture.md`.
  When creating it for the first time, review all idea checklists under `chats/ideas/` for relevant inputs; do not include unselected scope or infer decisions.
  Replace `{{ ... }}`. Human approval sets `approved`; revisions return to `draft` for renewed human approval. Rely on Git for version history.
  Link requirements and detailed functional designs rather than repeating them. Record unresolved questions with an owner and impact; use `None` when clear.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Project name }} — Design

## Purpose and applications

{{ Applications, intended users, purpose and product boundaries; link the architecture document for the technology stack and target infrastructure. }}

## Outcomes and capabilities

| Application | User outcome | Relevant requirements |
| --- | --- | --- |
| {{ application }} | {{ user outcome }} | {{ requirement IDs and links }} |

## Experience and behavior

{{ Major user journeys, interaction principles and cross-application behavior; link detailed functional designs and mockups where useful. }}

## Quality and constraints

{{ Project-wide security, privacy, accessibility, performance, reliability and compatibility expectations; link authoritative requirements. }}

## Open decisions and sources

{{ Unresolved decisions, owner and impact; links to idea checklists, specifications and other sources. Use `None` when clear. }}
