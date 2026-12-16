---
id: "{{ epic-slug }}"
date: "{{ YYYY-MM-DD }}"
status: draft
instructions: |
  Use this optional grouping for a shared outcome, not a second specification or backlog.
  Replace `{{ ... }}`; the human approves scope (`draft` → `approved`). Revisions return to `draft` for renewed human approval. Rely on Git for version history.
  Keep story status and evidence in each story; keep priority and release placement in planning.
  Record cross-story dependencies, risks and open decisions with an owner and resolution; use `None` when clear. Record outcome evidence and any human-approved scope changes at completion.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Epic title }}

## Outcome and success

{{ Target users, business outcome and measurable success signal. }}

## Scope and sources

- Use cases: {{ links to approved requirements/designs; reference their scope rather than copying it }}
- Exclusions: {{ boundaries specific to this epic }}

## Story breakdown

| Story | Contribution to outcome | Depends on |
| --- | --- | --- |
| {{ story ID and link }} | {{ independently deliverable increment }} | {{ story IDs or none }} |

## Risks and decisions

{{ Cross-story dependencies, risks and open decisions }}

## Completion

- [ ] All required stories are accepted under the project Definition of Done.
- [ ] {{ Evidence link demonstrating the epic outcome }}
