# Specifications

Specifications are organized into focused, reusable use cases and are the source of truth for code,
documentation and tests. Cross-cutting concerns apply to all use cases by default; name any exceptions.
Link shared requirements rather than copying them.

## Use cases

- Use cases develop from human input, which may reference existing specifications, code or external sources.
  In the standard path, start `specify` only after the human confirms and selects specific idea checklist items; follow the [entry gate](workflow.md#specify-and-analyze).
- Each use case requires one or more requirements. Functional and technical designs are optional;
  create them only when they clarify behavior or useful implementation decisions.
- When a use case appears to call for functional or technical design, proactively propose creating the relevant document or skipping it with a reason. The human decides; a declined design is not a prerequisite.
- All changes remain consistent with use cases. Patches and removals always follow the
  [fasttrack path](workflow.md#fasttrack-path-patches-and-removals) (`patch` or `remove`):
  either quickly adjust an existing use case (`specs/<slug>/requirements.md`) to add/amend requirements or retire/remove
  obsolete requirements, retire an entire use case (`deprecated`), or create a minimal use case following the fasttrack
  guidance in [requirements.md](../templates/use-case/requirements.md). Synchronize code, tests, and documentation
  accordingly, and pair with a minimal user story of matching type (`bugfix`, `vulnerability`, `removal`, `patch`).
  Do not create separate artifact types.
- The agent helps clarify inputs and propose content. The human resolves open questions, reviews
  the documents and explicitly approves them; the agent must not infer approval.

## Out-of-sync specifications or implementation?

When specifications and implementation differ, show the discrepancy to the human and agree which
must change. Do not silently rewrite either to match the other. Specification revisions need renewed
approval; implementation changes follow the [story workflow](workflow.md#refine-and-plan). 
By default specifications are leading.

## Specification document structure

Paths below are relative to the consuming project's root; Markdown template links point within this skill.

- Store specifications as Markdown under `specs/` and use cases under `specs/<slug>/`.
- Maintain project-level [design](../templates/design.md) at `specs/design.md` and
  [architecture](../templates/architecture.md) at `specs/architecture.md`. Every project has both;
  they describe its applications at a high level, including the technology stack and target infrastructure.
  If either is missing, propose an initial draft. When creating them for the first time, read all
  idea checklists under `chats/ideas/` for relevant inputs; unselected ideas are background, not approved
  scope or decisions.
- Review the project root `AGENTS.md` when commands, structure, conventions or workflow artifacts change.
  Propose a focused, approved update that links authoritative specifications instead of copying them.
- Create the project [Definition of Done](../templates/definition-of-done.md) at `specs/definition-of-done.md`;
  tailor its shared quality gates with the human and obtain approval before implementation.
- Start each use case with [requirements](../templates/use-case/requirements.md). Add
  [functional design](../templates/use-case/functional-design.md) or
  [technical design](../templates/use-case/technical-design.md) only when useful.
- When translating selected idea checklist items, check existing use-case specifications and project
  design and architecture; update all affected documents in the same pass. Mark each source item `done`
  and link its specification once its intended scope is represented there; leave unselected items and
  their statuses unchanged. Treat a reopened `progress` item as not yet covered and reconcile it with the specification.
- Replace `{{ ... }}` placeholders and follow each template's instructions. When creating a document
  from a template, remove the `instructions` block and template-only keys such as `optional` from the
  created file; keep the document's own metadata. Keep a valid [status](#document-status). Individual
  Markdown files do not use semantic versioning; rely on Git for change history and audit trails.

## Document status

- `draft` — initial or revised content awaiting human review and resolution of open questions.
- `approved` — explicitly approved by the human; `accepted` is reserved for completed stories.
- `superseded by` — replaced by a newer specification; link the replacement in the document.
- `deprecated` — no longer in use; used when retiring an entire use case or marking capabilities obsolete.

When revising an approved specification or Definition of Done, return it to `draft` and obtain renewed
human approval. When removing requirements or functionalities from an approved use case, retain stable IDs
and never reuse retired IDs; update scope to explicitly exclude removed capabilities. Stories link the applicable
approved specifications; review affected work with the human rather than treating a draft revision as approved.

## Clarification and review

- Clarify relevant gaps and conflicts when the human chooses to develop selected ideas;
  follow [conversational iterations](workflow.md#conversational-iterations), not automatic interrogation.
- Keep use cases clear, concise and consistent with applicable specifications.
- Separate concerns and split use cases when that makes scope and verification clearer.

## Templates

Templates in this skill guide document creation and are not part of the project's documentation format.

- Follow a template's `instructions` while drafting the document.
- Before saving the created document, remove the `instructions` block and other template-only keys such as `optional`.
- Keep the document's own frontmatter (`id`, `date`, `status`, `type`, `use-case`, `chat`) and replace every `{{ ... }}` placeholder.
- Keep ongoing workflow guidance in this skill's references, not in project artifacts.
