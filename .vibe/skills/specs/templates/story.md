---
id: "{{ story-slug }}"
date: "{{ YYYY-MM-DD }}"
type: "{{ feature | bugfix | vulnerability | removal | patch }}"
status: "{{ new | refining | refined | implementing | implemented | accepting | accepted }}"
priority: "{{ must | should | could }}"
rank: "{{ proposed rank among active stories }}"
instructions: |
  Human and agent replace `{{ ... }}`, resolve questions and agree scope before implementation.
  Create new stories in `stories/backlog/` and move them through the bucket folders defined in the specs workflow; bucket placement does not replace frontmatter status.
  Name each story `<two-digit-rank>-<prefix>-<slug>.md`, using its current proposed or confirmed frontmatter rank (for example, `01-vault-upload.md`). Keep the filename rank synchronized when ordering changes; rename the file and update references without changing its stable ID.
  Keep the story small, independently deliverable and verifiable. Split bundled outcomes, unrelated use cases or work that cannot be verified alone before refining; do not split by technical layer.
  Record every dependency with its type, owner and resolution. An unresolved dependency blocks `refined`.
  Propose a priority (`must`, `should` or `could`), a rank among active stories and a short rationale; the human confirms priorities, commitments and final ordering.
  Readiness requires defined acceptance criteria, completed analysis, defined implementation tasks and resolved dependencies.
  Mark `implemented` only after implementation approval; obtain explicit human acceptance before `accepted`. Never edit an accepted story; create a linked successor.
  Use observable, testable acceptance criteria, including relevant boundary and failure cases rather than implementation steps.
  Assign each task to a human or agent. Complete analysis before `refined`; implementation tasks cover code, tests and documentation as applicable.
  Record actual verification results, not intended checks. Link reports under `test-reports/` when generated, and explicitly record unrun checks and limitations.
  For fasttrack work (bug fixes, vulnerability mitigations, removals and patches), use a minimal story and set `type` to `bugfix`, `vulnerability`, `removal` or `patch` (standard feature stories use `feature`). Patches and removals always use this path.
  Fasttrack stories retain these sections: a concise user story sentence linking the adjusted or minimal requirement ID from `specs/<slug>/requirements.md`; scope bounded to the change (for removals, list code, requirements and docs to delete); 1–2 testable acceptance criteria; analysis and dependencies set to `None` unless blockers or dependencies exist; streamlined implementation and verification tasks; and exact verification commands with observed evidence.
  Fasttrack stories still require human review and acceptance. Execute tasks through verification (`accepting`), then present the story, requirement diff, code diff and test evidence at one checkpoint. Only a human may move the story from `accepting` to `accepted`.
  Defer synchronization to the root changelog and product brief to the batched release stage; do not edit accepted stories.
  After creating the story, remove this `instructions` block and template-only keys; keep the document's own frontmatter.

---

# {{ Story title }}

## Outcome and sources

As {{ actor }}, I want {{ capability }} so that {{ benefit }}.

- Specifications: {{ links to applicable approved requirement IDs/design sections, including cross-cutting concerns }}
- Related work: {{ epic, source chat and preceding/superseded story links, as applicable }}
- Definition of Done: {{ link to specs/definition-of-done.md }}
- Priority: {{ must | should | could }}; proposed rank {{ rank }} with {{ short rationale }}; human confirms

## Scope

{{ Smallest deliverable increment; explicit exclusions and constraints specific to this story. }}

## Acceptance criteria

| ID | Criterion | Requirement |
| --- | --- | --- |
| {{ story-slug }}-AC-1 | Given {{ context }}, when {{ action }}, then {{ observable result }}. | {{ requirement ID/link }} |

## Analysis and dependencies

{{ Questions, assumptions and risks }}

| Dependency | Type | Needed for | Owner / resolution |
| --- | --- | --- | --- |
| {{ prerequisite story, requirement, decision, external system, or none }} | {{ story, requirement, decision, external }} | {{ scope or acceptance criterion blocked without it }} | {{ owner and resolution, or none }} |

## Tasks

- [ ] Analysis — {{ owner; investigation and decision/output needed }}
- [ ] Implementation — {{ owner; bounded change and expected artifact }}
- [ ] Verification — {{ owner; acceptance criterion IDs and checks to run }}

## Evidence and handoff

| Criterion / DoD gate | Command or review; environment/revision | Result / evidence |
| --- | --- | --- |
| {{ AC ID or gate }} | {{ exact command or manual steps }} | {{ pass/fail, observed result and report link }} |

- Remaining risks / manual steps: {{ details and owner, or none }}
- Acceptance: {{ human reviewer, decision and date }}
