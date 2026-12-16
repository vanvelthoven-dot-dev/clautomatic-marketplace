---
id: "{{ use-case-slug }}"
date: "{{ YYYY-MM-DD }}"
status: draft
optional: false
instructions: |
  Replace `{{ ... }}` with the why and what, not implementation details. Keep at least one requirement; retain stable IDs and never reuse retired IDs.
  The human resolves open questions and approves (`draft` → `approved`); revisions return to `draft` for renewed human approval. Rely on Git for version history.
  Patches and removals use this standard requirements template; do not create separate artifact types. For patches/fixes, add a new requirement row or adjust an existing requirement for the defect fix or boundary condition, keeping other sections intact.
  For requirement or functionality removal, retire or remove the targeted requirement and add the capability to `Out of scope`. Retain stable IDs and never reuse retired IDs. Delete dead code and obsolete tests, update surviving tests to verify the capability is inaccessible, and update docs.
  To retire an entire use case, set frontmatter `status: deprecated`, document the removal rationale in `Goal and value`, and link the successor removal story. Delete associated code and obsolete tests, then verify no regressions in surviving functionality.
  For a minimal fasttrack use case, create `specs/<slug>/requirements.md` with a 1–2 sentence goal/value stating symptoms or reason, root cause and intended outcome; bounded scope; one testable functional requirement; quality requirements, assumptions and constraints set to `None` unless applicable; and open questions set to `None`. Omit optional design documents.
  Use one independently testable obligation per functional-requirement row, including relevant error, permission and boundary behavior.
  Cover applicable security/privacy, accessibility, performance, reliability and compatibility needs in quality requirements. Link shared targets and define targets here only when this use case owns them.
  In related specifications, explain applicability without copying content. Resolve open questions with the human before approval; use `None` when there are no decisions needed.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Use case title }} — Requirements

## Goal and value

{{ Problem, target actors, desired outcome and measurable business value. }}

## Scope and applicability

- Applies to: {{ this use case, or cross-cutting concern applying to all use cases by default; name any explicit exceptions }}
- In scope: {{ capabilities and system boundary }}
- Out of scope: {{ explicit exclusions }}
- Related specifications: {{ links to reused/cross-cutting requirements; explain applicability without copying content }}

## Functional requirements

| ID | Required behavior | Verification condition |
| --- | --- | --- |
| {{ use-case-slug }}-REQ-1 | {{ actor/system must do what, under which conditions }} | {{ observable result demonstrating satisfaction }} |

## Quality requirements

| ID | Quality and conditions | Measurable target / verification |
| --- | --- | --- |
| {{ use-case-slug }}-NFR-1 | {{ quality attribute and operating conditions }} | {{ threshold, units and measurement method }} |

## Assumptions and constraints

- Assumptions: {{ unverified premise, validation owner and impact if false; or none }}
- Constraints: {{ mandatory business, legal, data or technical limit and its source; or none }}

## Open questions and sources

- Decisions needed: {{ question/conflict, human owner and resolution }}
- Sources: {{ selected idea checklist items, chat, stakeholder decision, policy or external reference links; define ambiguous domain terms here }}
