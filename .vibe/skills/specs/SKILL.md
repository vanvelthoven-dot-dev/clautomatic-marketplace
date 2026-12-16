---
name: specs
description: Capture ideas, specify requirements, and guide human-approved stories through a specification-driven workflow.
---

Turn unstructured input into verified, human-accepted code, documentation and tests through focused
[use cases](references/specifications.md#use-cases) and bounded [stories](references/workflow.md#user-stories).

## Use

```prompt
/skill:specs <stage> <target> [instructions]
```

Explicitly specify the `<stage>` and `<target>` (path, ID, or slug) when starting a stage. Continue the same stage and target
for clear conversational follow-ups; ask when intent is ambiguous.

### Stages

- `capture <target>`: `<target>` is `chats/<slug>`; derive and state it if omitted. Treat each human message as one pass:
  append the message and your response to the compacted transcript at `chats/<slug>.md`, and record every distinct idea,
  wish, concern and open question once as `new` in a small, focused topic checklist under `chats/ideas/<topic>.md`.
  Rewrite each idea for clarity, consistency and completeness; keep one idea per line, merge duplicates and split compound
  outcomes; label agent suggestions `(proposed)` and ambiguity `(unclear)`. Reconcile the pass, report only the transcript
  path, checklist paths and per-topic counts, invite revisions, then stop. Capture does not authorize `specify`. Route bug
  reports to `patch`, starting that fasttrack only on an explicit request. See
  [capture detail](references/workflow.md#capture-ideas).
- `specify <target>`: Start only after the human explicitly confirms `specify` and identifies the specific checklist item(s)
  to focus on; if either is missing, ask and do not create or update specifications or designs. A combined
  capture-and-specify request finishes capture and waits for a later human message with confirmation and selection.
  Translate only the selected items into use-case requirements under `specs/<slug>/`; mark them `progress`, update affected
  specifications and project design/architecture in the same pass, then mark them `done` once specified. Propose initial
  project documents if missing, review the project `AGENTS.md`, and leave unselected items unchanged. See
  [specify detail](references/workflow.md#specify-and-analyze).
- `refine <target>`: Create new stories in `stories/backlog/<two-digit-rank>-<prefix>-<slug>.md` (for example, `01-vault-upload-validation.md`); refine scope, acceptance criteria, tasks, and dependencies against approved requirements and project and use-case design/architecture. Move refined stories to `stories/planned/`. Keep stories small and independent, make dependencies explicit, and propose a priority and rank for human confirmation; use the confirmed rank in the filename.
- `implement <target>`: Implement approved scope in code, tests, and documentation for a refined story; move it from `stories/planned/` to `stories/implementing/` when implementation starts and to `stories/accepting/` when implementation is complete and ready to verify.
- `verify <target>`: Verify stories in `stories/accepting/`, run all automated tests and record results; check implementation evidence and alignment across source ideas, approved requirements and story scope; review gaps with the human, then seek acceptance or document the human's explicit test-gate override. Move human-accepted stories to `stories/done/`. See [verification and acceptance](references/workflow.md#test-validate-and-accept).
- `release <target>`: Batch multiple accepted stories, update root `changelog.md` and `product-brief.md`, and close release gates.
- `patch <target>`: Quickly adjust an existing use case for patches (bugfix, vulnerability, typo, patch) or create a minimal use case, create a minimal user story of matching type with a ranked filename, synchronize code and tests, and complete with explicit human acceptance. Always follows the fasttrack path.
- `remove <target>`: Retire an entire use case or remove requirements/functionalities, create a minimal removal story with a ranked filename, cleanly delete dead code and obsolete tests, verify non-regression, and complete with explicit human acceptance. Always follows the fasttrack path.

## Project agent instructions

The skill may review and update the project root `AGENTS.md` so it stays consistent with the repository and this workflow.
Review it when creating project documents, when `specify` changes commands, structure or conventions, before `refine`
defines tasks, and at `release` when delivered behavior changes how agents work. Propose a focused diff and update it only
with explicit human approval; preserve unrelated human-authored guidance and link authoritative documents instead of
copying them. See [agent instructions](references/workflow.md#agent-instructions-agentsmd).

## Smallest useful path

1. **Standard Path:** Capture the whole brain dump in one pass (`capture`), then iterate with further prompts of any size →
   wait for the human to select ideas and confirm `specify` → translate the selected ideas into or reuse approved requirements → refine a bounded story (`refine`) → implement code/tests (`implement`) → verify with evidence (`verify`) → obtain human acceptance → batch into release documentation (`release`).
2. **Fasttrack Path (Patches and Removals):** Patches (`patch`) and removals (`remove`) always follow the fasttrack path. Adjust or retire an existing use case (`specs/<slug>/requirements.md`) or create a minimal use case, create a minimal user story of matching type, synchronize implementation and tests, and obtain human acceptance at a single review checkpoint.

## Examples

- **Capture:** `/skill:specs capture chats/media-library <brain dump>` (append a compacted transcript and all captured ideas
  to small topic checklists; report the transcript path, checklist paths and per-topic counts only, then wait)
- **Iterate capture:** `<follow-up>` (append to the transcript and update the same checklists, preserve statuses, report
  paths/counts only, then wait)
- **Specify:** `/skill:specs specify specs/upload-tagging/requirements.md I confirm: specify only "Let users tag an upload" from chats/ideas/tagging.md.` (a later human message selects and authorizes one item)
- **Refine:** `/skill:specs refine stories/backlog/01-vault-upload-validation-fix Clarify scope and acceptance criteria.`
- **Implement:** `/skill:specs implement stories/planned/01-vault-upload-validation-fix Code and unit tests.`
- **Verify:** `/skill:specs verify stories/accepting/01-vault-upload-validation-fix Run regression suite and record evidence.`
- **Patch:** `/skill:specs patch specs/upload-validation Patch upload limit to reject empty files.`
- **Remove:** `/skill:specs remove specs/legacy-export Remove deprecated CSV export and synchronize implementation.`
- **Release batch:** `/skill:specs release 1.1.0 Batch accepted stories and update changelog/product brief.`

## Detailed guidance

- [Workflow](references/workflow.md): both workflow paths, capture and idea writing, explicit stages and approval gates, fasttrack path, `AGENTS.md` maintenance, template frontmatter, and artifacts.
- [Specifications](references/specifications.md): structure, document lifecycle without file-level semantic versioning, and drift review.
- [Traceability](references/traceability.md): stable IDs, links, actual verification evidence, and release aggregation.
