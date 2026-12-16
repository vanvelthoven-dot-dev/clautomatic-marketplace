---
date: "{{ YYYY-MM-DD }}"
status: draft
optional: false
instructions: |
  Maintain this required project-level document at `specs/architecture.md`.
  Describe the applications, technology stack and target infrastructure at a high level; inspect the existing repository before proposing changes.
  When creating it for the first time, review all idea checklists under `chats/ideas/` for relevant inputs; do not include unselected scope or infer technical decisions.
  Replace `{{ ... }}`. Human approval sets `approved`; revisions return to `draft` for renewed human approval. Rely on Git for version history.
  Link use-case technical designs and ADRs rather than copying them. Record unresolved questions, assumptions and risks with an owner and validation needed; use `None` when clear.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Project name }} — Architecture

## System context and applications

{{ Applications, users, external systems and system boundaries; link the project design. }}

## Components and interfaces

| Application / component | Responsibility | Interfaces and dependencies |
| --- | --- | --- |
| {{ name }} | {{ role }} | {{ APIs, events, data flows or dependencies }} |

## Technology stack

| Area | Technology | Application(s) | Source or rationale |
| --- | --- | --- | --- |
| {{ language, framework, data store, messaging, tooling or other area }} | {{ chosen technology and version, if known }} | {{ application }} | {{ decision, constraint or link }} |

## Target infrastructure

| Environment / service | Target platform | Runtime, network and storage | Constraints |
| --- | --- | --- | --- |
| {{ environment or service }} | {{ hosting or infrastructure target }} | {{ relevant deployment details }} | {{ operational, security or compliance limits }} |

## Data, trust and operations

{{ Data ownership and flows, trust boundaries, authorization, privacy, resilience, observability and operational constraints. Link governing requirements. }}

## Decisions and open questions

{{ Durable decisions or ADR links; unresolved technical questions, assumptions or risks with owner and validation needed. Use `None` when clear. }}
