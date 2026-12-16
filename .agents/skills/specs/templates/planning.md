---
date: "{{ YYYY-MM-DD }}"
status: draft
instructions: |
  The human sets priorities and release commitments; agents propose sequencing and surface dependencies, never invent dates or capacity.
  Replace `{{ ... }}`. Human approval sets `approved`; revisions return to `draft` for renewed human approval. Rely on Git for version history.
  Link artifacts rather than copying scope, acceptance criteria or story statuses. Each active story has one backlog entry.
  Carry each story's proposed priority and rank into the backlog; the human confirms priorities and final ordering.
  Only `refined` stories may enter implementation. Dependencies must be resolved before refinement is complete.
  During the batched release stage, retire released stories from the backlog and link them in the changelog; do not rewrite accepted stories.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# Planning

## Planning basis

{{ Planning horizon, available capacity, prioritization rule and constraints; distinguish commitments from forecasts. }}

## Roadmap

| Release / horizon | Intended outcome | Stories / epic | Exit condition |
| --- | --- | --- | --- |
| {{ release or forecast window }} | {{ value delivered }} | {{ links }} | {{ measurable release gate beyond story acceptance, if any }} |

## Backlog

| Rank | Story | Priority | Epic | Priority rationale | Dependency / blocker |
| --- | --- | --- | --- | --- | --- |
| {{ 1 }} | {{ story ID and link }} | {{ must | should | could }} | {{ epic link or none }} | {{ value, urgency or risk }} | {{ dependency link, owner and resolution; or none }} |

## Icebox

| Candidate | Reason deferred | Revisit trigger |
| --- | --- | --- |
| {{ artifact link }} | {{ reason }} | {{ event or review date }} |

## Will not do

| Candidate | Decision and rationale |
| --- | --- |
| {{ artifact link }} | {{ human decision, reason and date }} |
