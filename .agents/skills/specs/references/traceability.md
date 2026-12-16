# Traceability

Use existing IDs and Markdown links, not a new schema. Project paths are root-relative;
template links point within this skill.

## Link the existing records

- Retain template-defined use-case, story and optional epic IDs, requirement IDs (`<use-case>-REQ-1`,
  `<use-case>-NFR-1`) and acceptance criterion IDs (`<story>-AC-1`). Never reuse retired IDs.
- Keep compacted chat transcripts and fine-grained idea checklists under `chats/`; transcripts record the conversation without listing idea details. One line is one
  `chats/ideas/<topic>.md` item holding the smallest independently specifiable idea, with status
  `new` → `progress` → `done`. Labels `(proposed)` and `(unclear)` mark agent additions and ideas needing one clarifying
  question. After the human confirms
  `specify` and selects items, mark only those ideas `progress`; when an idea is fully represented in a
  specification, mark it `done` and link the specification or requirement ID on that line. Leave unselected
  ideas and their statuses unchanged. `done` does not imply specification approval or delivery. If a human
  reopens an item as `progress`, treat it as uncovered and reconcile the specification and checklist.
  Preserve relevant source links in specifications and story related-work fields; the compacted chat transcript records the conversation.
- At verification, review the linked source ideas against approved requirements and the story's delivered
  scope. Bring uncovered ideas, requirement conflicts or scope gaps to the human and resolve them before
  acceptance. Run all automated tests and record the exact commands and observed results; failed or unrun
  tests block acceptance unless the human explicitly overrides the test gate, with the override, rationale,
  reviewer, decision and date recorded in the story. Keep stories in the bucket matching their lifecycle:
  new stories in `stories/backlog/`, refined stories in `stories/planned/`, active implementation in
  `stories/implementing/`, implemented stories ready for verification in `stories/accepting/`, and
  human-accepted stories in `stories/done/`. Use `stories/icebox/` only when the user explicitly defers a
  story; preserve its status and do not move it there based on agent judgment. Move files rather than copy
  them, preserve IDs and content, and update links when paths change. Archive an idea checklist under
  `chats/ideas/done/` only when all its items are `done`; do not archive partial checklists or alter
  accepted story content.
- In each [story](../templates/story.md), link approved requirement IDs, applicable design sections,
  cross-cutting concerns and the project Definition of Done.
- Patches and removals always follow the fasttrack path. For fasttrack changes (`patch` or `remove`), create a minimal user story matching the change type (`type: bugfix`, `type: vulnerability`, `type: removal`, `type: patch`). Link the adjusted requirement, retired requirement/use case, or minimal use-case requirement (`specs/<slug>/requirements.md`). For removals, record reproducible verification evidence proving clean removal without regressions. Obtain explicit human acceptance before marking `accepted`.
- Git records code, test, documentation and removal changes; do not duplicate its file list in the story. Record verification results in the story's evidence table.
- Link successor stories to accepted predecessors. If epics or planning are used, link their stories
  without copying status or evidence. Link accepted stories from the changelog during the batched `release` stage.

## Record results, not intentions

Keep planned checks in tasks or designs. Record actual commands or review steps, environment/revision,
results and evidence in the story's evidence table. Show failed and unrun checks, limitations and manual
work explicitly; a planned check is not a pass. Follow the [acceptance gates](workflow.md#test-validate-and-accept).

Separate reports are optional; link them under `test-reports/` when generated. Otherwise, story evidence suffices.

## Optional index

Use `specs/traceability.md` only when a central navigation aid helps. Link existing records without
duplicating content or status. Epics and planning documents are not prerequisites for a small change.
