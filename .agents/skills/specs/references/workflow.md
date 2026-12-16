# Workflow

Take human input through [specifications](specifications.md) to verified, human-accepted delivery.
Work may proceed in parallel on different artifacts, but each must satisfy its stage's approval gates.
Paths such as `chats/` and `specs/` are relative to the consuming project's root;
Markdown links point to documents within this skill.

- **Standard path:** `capture` (one brain-dump prompt per pass, repeat as needed) → human confirmation and idea
  selection → `specify` → `refine` → `implement` → `verify` → `release`.
- **Fasttrack path:** `patch` or `remove` → [fasttrack stages](#fasttrack-path-patches-and-removals) → `release`.
  Skips optional artifacts but still requires human acceptance at a single checkpoint.

Use Specs for exploratory ideas, new and changed use cases, bug reports, removals and projects needing an
auditable, traceable record. Skip it for trivial changes such as a documentation typo; edit those directly.

## Use

```prompt
/skill:specs <stage> <target> [instructions]
```

Every new stage invocation explicitly names the intended `<stage>` and `<target>` (path, ID, or slug);
carry them forward for clear conversational follow-ups. If a new stage or target is ambiguous, ask a focused
question rather than guessing. Never infer permission to start `specify`, specification approval,
implementation approval or human acceptance from routing.

## Conversational iterations

Make each iteration improve on the previous outcome rather than replace it.

- When resuming, read the existing conversation and artifact state, then continue from there; do not restart or discard prior context.
- Ask only essential clarification questions needed to capture ideas faithfully. Defer deeper requirement questions until the human chooses ideas for `specify`.
- Before creating anything, look for a relevant chat transcript, idea checklist, specification or story to resume or reuse.
- Never duplicate existing artifacts or reopen accepted stories for editing. Create a linked successor for later changes.

## Capture ideas

Capture is for ideas only. A feature proposal is an idea, not a separate category. Flag bug reports for the `patch` fasttrack; do not capture them as chats or start a patch without an explicit request.

One prompt starts the capture; later prompts iterate. Both produce the same artifacts, and each pass ends by stopping and waiting.

### A dump is one prompt, consumed in one pass

- A **brain dump** is any single human message that holds more than one idea, in any shape: prose, a numbered list, bullet fragments, or one compound sentence ("users can upload and tag files and share them"). The `[instructions]` part of the invocation may be as long as the human wants.
- The first prompt is the dump. Read it from start to finish, then update the transcript and write every checklist item before presenting anything. `<target>` is the chat slug; derive one from the topic and state it when the human did not provide it.
- Never process only part of a prompt. Do not stop to ask whether to continue, do not ask the human to re-send, split or confirm the input, do not chunk a long dump across passes, and do not cap the number of items.
- Capture before clarifying. Ask only essential questions after recording the input; do not restate captured ideas when reporting questions.
- Iteration is optional and never required to finish a dump. Later prompts may be equally large or smaller: each is one more pass over the same `chats/<slug>.md` transcript and the same topic checklists, adding genuinely new ideas and updating, splitting, merging, clarifying or deduplicating existing ones.

### The compacted transcript

`chats/<slug>.md` records the conversation itself, not a thematic summary of it. It lets the human revisit
intent, decisions and open questions without rereading the whole exchange.

- Append each human message and the agent's response in order, condensed enough to review: keep intent, decisions, constraints, unresolved questions and important context; remove filler, repetition and routine narration.
- Use one short section per message, for example `## <date> — human` then the condensed message, followed by `## <date> — agent` then the condensed response, actions and open questions.
- Do not rewrite, merge, omit or invent ideas in the transcript, and do not turn it into an idea list or thematic summary; idea details belong only in the checklists.
- Compact or replace older entries only when the transcript becomes unwieldy, preserving chronology, every decision and open question.

### Idea categorization

Ideas live in small, fine-grained topic checklists under `chats/ideas/<topic>.md`, written as
`- [new] <idea>` per the [idea checklist template](../templates/idea-checklist.md). Each line holds the
smallest independently specifiable idea.

- **Name each file after one small, cohesive capability or concern**, such as `uploads.md`, `tagging.md`, `albums.md`, `permissions.md` or `sharing.md`. Do not use broad buckets or type categories such as `product`, `work`, `marketing` or `implementation`, and never create `features`, `other` or `misc` files.
- **Keep topics small and coherent:** a good topic is small enough to review in one sitting and likely to become one use case or one coherent part of one. Use multiple files when the dump spans several capabilities.
- **Keep topics stable:** split a file that mixes concerns different people or stages would review independently, merge files whose ideas always change together, reuse existing filenames and keep names stable across passes.
- **Place each idea once:** every idea belongs in exactly one file. Cross-reference a related topic file instead of copying the idea into it.
- **Report topics together:** list related topics adjacently so the human sees the whole picture without hunting through files.

### Writing ideas

Record every distinct idea, wish, concern and open question from the input as at least one item, then rewrite it
so the human can review and select it without rereading the transcript.

- **Rewrite for clarity, consistency and completeness** rather than transcribing fragments. Use one uniform sentence form, for example `Let <actor> <observable outcome> <essential condition>.` or `The system must <observable behavior> <condition>.`
- **Keep the human's meaning:** use the human's domain terms, one actor and one outcome per line, and make the idea understandable without the transcript.
- **Never invent scope:** preserve uncertainty and open questions; do not add requirements, decisions or implementation choices the human did not state.
- **Capture everything:** every idea, wish, concern and open question becomes an item, in reading order. Do not collapse an application, feature or category into one large idea. Out-of-scope or unattractive ideas stay `new` and unselected: the human removes them, the agent does not. Never replace the tail of a long dump with an "other"/"misc" item or "etc.".
- **Make each item atomic:** an item is atomic when all four hold: it states one outcome rather than a sequence or bundle; a human can select it for `specify` without also selecting another item; it maps to one use case or requirement row; and it can be verified on its own. Otherwise split it — on "and"/"or"/"plus", on bundled verbs (create, rename, delete, search) and on "X for Y" pairs where both halves are separately valuable. Merge items that only make sense together, and never split a single cohesive outcome just to reach a count.
- **Remove duplication everywhere:** deduplicate across all topic files, not only within one. Merge overlapping lines, split any line that still bundles separate outcomes, and keep the result in the most specific topic.
- **Make review easy:** keep each checklist a flat, ordered list of short one-line items with no nested checklists, tables or prose. Lead with the clearest, highest-value ideas and keep file names meaningful.
- **Label agent contributions:** mark proposals `- [new] (proposed) <idea>` and never present them as things the human said or decided. Mark ambiguous input `- [new] (unclear) <idea>` and ask one focused question about it instead of guessing.

### Closing a capture pass

- On later passes, append to the transcript and add, clarify, split or deduplicate ideas in the existing checklists. Preserve existing statuses and specification links where applicable; add genuinely new ideas as `new`.
- Before presenting a pass, reconcile the input against the transcript and all checklists. Report the transcript path, checklist paths and counts per topic only; do not restate or paraphrase checklist ideas.
- Invite revisions, then stop and wait. Saving capture does not authorize `specify`.
- Do not create or modify specifications, designs, stories or planning documents during capture. If a request combines capture and specify, finish capture and wait for a later human message explicitly confirming `specify` and selecting specific ideas.

## Stages

The workflow stages define explicit delivery gates. The table summarizes targets and entry gates; each stage
section below details the rules.

| Stage | Target artifact | Prerequisite / Entry Gate | Outcome / Exit Condition |
| --- | --- | --- | --- |
| `capture` | `chats/<slug>.md` and fine-grained topic checklists under `chats/ideas/` | One brain-dump prompt of any length; flag bug reports for `patch` | Compacted transcript and rewritten, deduplicated ideas recorded in checklists and reported only by path and per-topic count; wait for human input |
| `specify` | `specs/<slug>/requirements.md` and affected designs | Explicit human confirmation to start and selection of specific idea checklist item(s) | Selected items specified and marked `done`; affected designs updated; human approval obtained |
| `refine` | `stories/backlog/<two-digit-rank>-<prefix>-<slug>.md` → `stories/planned/<two-digit-rank>-<prefix>-<slug>.md` | Approved requirements and approved project design/architecture covering scope | Story `refined`, moved to `planned`: small independent scope agreed with priority, testable ACs, tasks, and resolved dependencies |
| `implement` | `stories/planned/<two-digit-rank>-<prefix>-<slug>.md` → `stories/implementing/<two-digit-rank>-<prefix>-<slug>.md` → `stories/accepting/<two-digit-rank>-<prefix>-<slug>.md` | Story `refined` and agreed scope | Story implemented and moved to `accepting`, ready for verification |
| `verify` | `stories/accepting/<two-digit-rank>-<prefix>-<slug>.md` → `stories/done/<two-digit-rank>-<prefix>-<slug>.md` | Story implemented | All automated tests executed and results recorded; alignment gaps resolved with human; explicit human acceptance or documented human override; accepted story and fully covered idea checklists archived |
| `release` | Release version or target | Multiple `accepted` stories | Root `changelog.md` and `product-brief.md` updated, backlog cleaned |
| `patch` | `specs/<slug>` or `stories/backlog/<two-digit-rank>-<prefix>-<slug>.md` (then moved through buckets) | Small change (bugfix, vulnerability, typo, patch) | Follows fasttrack path: use case adjusted or minimal use case created; minimal user story created, implemented, verified, and accepted by human |
| `remove` | `specs/<slug>` or `stories/backlog/<two-digit-rank>-<prefix>-<slug>.md` (then moved through buckets) | Obsolete use case, requirement, or capability | Follows fasttrack path: use case retired or requirement removed; minimal removal story created, code/tests deleted and synchronized, verified, and accepted by human |

### Specify and analyze

Develop the human-selected idea or ideas into focused use cases. Reuse approved requirements if they already cover the intended behavior; do not create documents just to pass through a stage.

- **Entry gate:** Before starting the standard `specify` stage, require both explicit human confirmation to start and an unambiguous selection of one or more specific checklist items: the human explicitly confirms `specify` and identifies the specific checklist item(s) to focus on. A direct request to specify named existing items satisfies both; confirmation and selection may also be given in separate messages. After a combined capture-and-specify request, finish capture and wait for a later human message with confirmation and selection.
- **Missing selection:** A specification target, an item marked `progress`, generic approval or "continue", or an earlier request to capture and specify does not by itself satisfy this gate. Do not choose items on the human's behalf. If either confirmation or selection is missing or ambiguous, ask a focused question and do not create or modify specification or design files.
- **Selected scope:** Once the gate is met, mark the selected checklist items `progress`. Mark an item `done` and link its specification once its intended scope is represented there. Leave unselected items and their statuses unchanged. Treat an item reopened as `progress` as uncovered and keep it consistent with the specification.
- **Consistency:** Check existing specifications, the project design and architecture, and update each affected document in the same pass.
- **Project documents:** Every project maintains `specs/design.md` and `specs/architecture.md`. If either is missing, propose an initial draft from its template. When creating these documents for the first time, read all idea checklists under `chats/ideas/` for relevant inputs, but treat unselected ideas as background, not approved scope or decisions. Ask before including additional ideas as requirements or design decisions.
- **Project agent instructions:** Review the root `AGENTS.md` when project commands, structure, conventions or workflow artifacts change, and propose focused updates for explicit human approval. See [agent instructions](#agent-instructions-agentsmd).
- **Use-case designs:** For each use case, proactively propose a functional and/or technical design when it would clarify behavior or implementation decisions, or propose skipping it with a reason. The human decides; a declined design is not a prerequisite.
- **Approval gate:** The human explicitly approves draft specifications (`status: approved`); this is separate from confirmation to start. Before refinement, resolve relevant questions and obtain approval of the applicable specifications.
- **No file-level versioning:** Specifications do not use file-level semantic versioning. Revisions return status to `draft` for renewed human approval. Version history is tracked natively via Git commits and tags.
- **Exit:** Requirements and affected designs are updated and approved. Capture focuses on use cases, not user stories.

### Refine and plan

Break approved specifications into bounded, actionable user stories. Entry requires approved requirements and approved project design and architecture, plus any applicable use-case designs. Functional and technical designs declined by the human are not a prerequisite; [requirements are mandatory, use-case designs optional](specifications.md#use-cases).

Follow the project root `AGENTS.md` when planning tasks, and propose an approved update when the story changes commands, structure or conventions.

After specification changes are approved, create linked follow-up stories for the implementation
changes. Preserve accepted stories and link their successors to them.

#### Definition of Done

The project Definition of Done defines shared quality gates; story acceptance criteria describe
the specific observable outcomes of that story. Both must be satisfied for acceptance.

- Create it at `specs/definition-of-done.md` from the [template](../templates/definition-of-done.md)
  if missing. Tailor it with the human and obtain approval before implementation.
- Link its path from stories rather than copying its gates. Revisions return to `draft` for renewed approval.

#### User stories

Create [stories](../templates/story.md) from approved specifications in `stories/backlog/<two-digit-rank>-<prefix>-<slug>.md`, linking
requirement IDs and applicable design sections. Keep analysis, implementation and verification tasks in the
story and assign them to a human or agent. Story buckets are subdirectories of `stories/`; keep each story in
exactly one bucket and move the file (do not copy it) when its bucket changes. Update links and references to
the story whenever its path changes. Bucket placement is separate from the story's frontmatter `status`.

Name every user story `<two-digit-rank>-<prefix>-<slug>.md`, where the rank is its current proposed or confirmed ordering
with ranks below 10 zero-padded, the prefix identifies its use case or product area (for example, `vault`), and the
trailing slug describes the story (`01-vault-*`, `02-vault-*`). Keep the filename rank synchronized with
the story's frontmatter `rank`. When a rank changes, rename the file in its current bucket and update links and
references; preserve the story's stable ID and content. Keep the same filename when moving a story between buckets.

- **Small:** each story is the smallest independently deliverable increment that satisfies its acceptance criteria. Split a story that bundles separate outcomes, spans unrelated use cases or cannot be verified on its own; do not split by technical layer. If it cannot be completed in a short delivery cycle, split it before `refined`.
- **Independent:** minimize coupling to other stories. A story should be implementable and verifiable on its own wherever possible; avoid overlapping scope and hidden ordering assumptions.
- **Clear dependencies:** record every prerequisite story, requirement, decision or external system with its type, owner and resolution in the story. A story cannot become `refined` while a dependency is unresolved; link successor stories rather than reopening accepted ones.
- **Proposed priority and rank:** on creation, propose a priority (`must`, `should` or `could`), a short rationale and a rank among the active stories. The human confirms priorities, commitments and final ordering; agents never invent them. Keep the proposal in the story frontmatter and, when planning is used, in the backlog; use the current rank in the filename and keep them synchronized when ordering changes.
- **Buckets and movement:** use these folders and meanings; create the bucket subdirectories as needed:
  - `backlog/`: new stories and stories being refined (`new`, `refining`). All newly created stories, including fasttrack stories, start here.
  - `planned/`: refined stories ready to implement (`refined`). Move a story here when refinement and human scope agreement are complete.
  - `implementing/`: stories whose implementation has started (`implementing`). Move from `planned/` when implementation starts.
  - `accepting/`: implemented stories ready for verification, including stories under verification (`implemented`, `accepting`). Move here when implementation is complete, before verification.
  - `done/`: stories explicitly accepted by the human (`accepted`). Move here only after acceptance.
  - `icebox/`: stories the human has chosen not to pick up yet. Move a story here only at the user's explicit direction; never infer it from age, priority, or inactivity. Preserve its frontmatter status. On a user-directed return to active work, move it to the bucket matching its current status.
- `new` → `refining` → `refined` → `implementing` → `implemented` → `accepting` → `accepted`.
- `new`: created from specifications with a proposed priority, rank and dependencies; `refining`: analysis and scope are being clarified.
- `refined`: acceptance criteria are defined, analysis is complete, implementation tasks are
  defined and dependencies are resolved. Human and agent agree scope and priority before implementation.
- The remaining transitions follow the implementation and acceptance gates below.
- Accepted stories are immutable; create a linked successor for later changes.

Use [epics](../templates/epic.md) and [planning](../templates/planning.md) only when grouping,
prioritization or release coordination helps. The human sets priorities and commitments.
If used, the backlog has one entry per active story; a roadmap maps stories to releases.

### Implement and document

Implement a `refined` story against its linked approved specifications and Definition of Done. Write code,
tests and documentation for the agreed scope.

- **Prerequisite:** The story is `refined` and its scope is agreed.
- **Sync all artifacts:** Code, tests and documentation must align with the approved specifications.
- **Project instructions:** Follow `AGENTS.md`; propose updates with explicit human approval when implementation reveals changed commands or conventions.
- **Scope changes:** If scope or specifications need to change, pause and get human approval before continuing affected work.
- **Removals:** For removal stories, delete dead code and obsolete tests, verifying clean removal and non-regression.
- **Status:** Set `implementing` when implementation starts and `implemented` only after implementation approval. This does not mean the story is accepted.
- **Handoff:** Summarize the implementation outcome and verification; do not enumerate created or changed files, since Git records the file changes.

### Test, validate and accept

Entry requires an `implemented` story. Set `accepting` when acceptance starts.

- Verify the story's acceptance criteria and applicable Definition of Done gates; record actual results
  in the story. Keep failures, unrun checks and limitations visible; never infer a pass.
- Run the complete automated test suite for the project, not only tests related to the story, and record
  the exact command and observed result in the story. Do not report verification as passing if any
  automated test fails or was not run.
- Review traceability and alignment across the story, its approved requirement IDs and any linked source
  ideas. Confirm the implemented behavior and evidence cover the story's agreed scope and that the story
  remains consistent with approved requirements. Surface every gap, conflict or uncovered source idea to
  the human and agree how to resolve it; do not silently change a specification or story scope, and do not
  proceed to acceptance while a gap remains unresolved.
- Each shared gate needs evidence or an explicit human-approved `N/A` with rationale. Failed gates
  are not `N/A`; outstanding required gates prevent acceptance.
- If automated tests fail or cannot be run, present the failure or limitation and its impact to the human.
  The human may explicitly override the failed or unrun test gate and accept the story; record the
  override, reviewer, decision, date and rationale in the story. Without that explicit override, the
  test gate remains blocking.
- For all stories (including fasttrack minimal user stories for patches and removals), obtain explicit human acceptance and record the
  reviewer, decision and date before setting `accepted`. An agent cannot accept a story on the human's behalf.
- After acceptance, move the story file from `stories/accepting/` to `stories/done/` and preserve its ID and links; update links in
  references that point to its former path. Do not edit the accepted story's content. Move an idea checklist
  from `chats/ideas/` to `chats/ideas/done/` only when every item in it is `done` and linked to its
  specification; preserve its contents and update references. Leave mixed or incomplete checklists active.
- Accepted stories are immutable records of completed work. Story acceptance does not immediately update
  root `changelog.md` or `product-brief.md`; synchronization is decoupled and batched during the `release` stage.

### Release

The release stage aggregates multiple `accepted` stories (including fasttrack patches and removals) into a coherent,
verified release milestone.

```prompt
/skill:specs release <version> [scope or stories]
```

- **Batching:** Collects all accepted stories completed since the prior release.
- **Changelog synchronization:** Generates or updates the release section in root `changelog.md`
  under `## <version> — <YYYY-MM-DD>`, categorizing changes (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`)
  and linking the accepted stories.
- **Product brief synchronization:** Updates root `product-brief.md` capabilities, features, and verified
  qualities to reflect the newly delivered product increment.
- **Planning cleanup:** Retires accepted stories from the active backlog in `planning.md` and records milestone exit evidence.
- **Agent instructions synchronization:** Reviews the root `AGENTS.md` against delivered commands, conventions and workflow paths; proposes approved updates without duplicating specifications.
- **Human approval:** The human reviews the aggregated release diff, release notes, updated brief and any `AGENTS.md` changes, providing
  final sign-off for publication or deployment.

## Fasttrack path (patches and removals)

Patches (`patch`) and removals (`remove`) always follow the fasttrack path. An explicit `patch` or `remove` request authorizes its fasttrack; the standard idea-selection gate does not apply:
- `patch <target>`: For low-complexity, low-risk, or high-urgency changes—such as bug fixes, vulnerability mitigations, typos, or configuration adjustments.
- `remove <target>`: For retiring obsolete use cases, requirements, dead code, deprecated APIs, or obsolete functionalities.

```prompt
/skill:specs patch <target> [defect or patch summary]
/skill:specs remove <target> [use case, requirement, or capability removal summary]
```

- **Supported change types:** Categorizes changes explicitly by type:
  - `bugfix`: Defect resolution.
  - `vulnerability`: Security advisory or vulnerability remediation.
  - `removal`: Retiring or deleting use cases, requirements, dead code, deprecated APIs, or obsolete functionalities.
  - `patch`: Typos, documentation tweaks, low-risk configuration adjustments.
- **Consistent with use cases (no different artifacts):** Does not create separate artifact types. Uses only
  the standard `specs/<slug>/requirements.md` (guided by the fasttrack instructions in `requirements.md`)
  and the standard user story, initially at `stories/backlog/<two-digit-rank>-<prefix>-<slug>.md`. Optional design documents (`functional-design.md`, `technical-design.md`)
  are omitted.
- **Three use-case paths:**
  1. *Adjust existing use case(s) for patches/fixes:* When fixing an issue in existing functionality, locate the
     governing use case (`specs/<use-case>/requirements.md`) and quickly add or amend a requirement row
     covering the defect and verification condition.
  2. *Remove/retire use cases, requirements, or functionalities:*
     - *Removing a requirement or functionality:* Update the governing `specs/<use-case>/requirements.md` by marking
       the requirement row as retired (e.g. `[RETIRED]`) or removing it, and explicitly adding the capability to `Out of scope`.
       Preserve stable IDs and never reuse retired IDs.
     - *Retiring an entire use case:* Set frontmatter `status: deprecated` in `specs/<use-case>/requirements.md`,
       documenting the removal rationale in *Goal and value* and linking the removal story.
  3. *Create a minimal use case:* When no existing use case fits, create a minimal `specs/<slug>/requirements.md`
     with a concise goal/value, tight scope, single functional requirement row, and `None` for NFRs/assumptions.
- **Implementation synchronization:**
  - For `removal`, cleanly delete dead code, classes, endpoints, flags, or configurations; remove obsolete tests
    asserting the old behavior; add or update tests to verify that the removed functionality is cleanly inaccessible
    (e.g. returns expected 404/error) and that the surviving test suite passes without regressions; update documentation.
  - For `bugfix` and `vulnerability`, add reproducing automated tests and apply the minimal code fix.
- **Minimal user story of matching type:**
  - Always creates a minimal user story with a matching `type:` (`bugfix`, `vulnerability`, `removal`, or `patch`).
  - Links the adjusted, retired, or minimal requirement ID from `specs/<slug>/requirements.md`.
  - Sets tightly bounded scope and 1–2 testable acceptance criteria (for removals: verifying obsolete capability is gone and surviving suites pass).
- **Traceable and stage-respecting:** Small changes still move through every stage in order:
  `specify` (use case adjusted, retired, or minimal use case created) → `refine` (minimal user story of matching type created and linked) →
  `implement` (code updated or deleted, tests and docs synchronized) → `verify` (reproducible test evidence recorded in story).
- **Human in the loop and mandatory acceptance:**
  - The minimal user story must still have the human in the loop and be explicitly accepted.
  - The agent proceeds autonomously through specification adjustment, story creation, implementation, and verification,
    recording actual verification evidence in the story (`status: accepting`).
  - At a single review checkpoint, the agent presents the full package to the human: the requirement diff/retired spec,
    the minimal user story, the code/removal diff, and the verification evidence table.
  - The human reviews the changes and grants explicit human acceptance (`Acceptance: <reviewer>, approved, <YYYY-MM-DD>`),
    transitioning the story to `accepted`. Agents must never self-accept or bypass human sign-off.
- **Minimal updates:** Does not synchronously modify root `product-brief.md` or `changelog.md`. Syncing is
  deferred to the batched `release` stage (where removals are recorded under `Removed` or `Deprecated`, bugfixes under `Fixed`, etc.).

## Traceability

Use [existing IDs, Markdown links and story evidence](traceability.md) to connect input to delivery.
Keep records at their source; a central index is optional.

## Agent instructions (AGENTS.md)

The project root `AGENTS.md` is agent-facing working documentation, and this skill may review and update it. Keep it consistent with the repository and this workflow; do not duplicate specifications.

- **When to review:** when project design or architecture is first created, when `specify` changes commands, structure or conventions, before `refine` defines tasks, and at `release` when delivered behavior changes how agents work.
- **What it covers:** project purpose, build/test/lint/typecheck commands, code and test conventions, artifact locations (`chats/`, `specs/`, `stories/` and its buckets), approval gates, the Definition of Done and verification expectations.
- **Keep it accurate:** remove stale, contradicted or duplicated instructions and link authoritative specifications and the Definition of Done instead of copying them.
- **Respect ownership:** propose a focused diff and obtain explicit human approval before writing. Never silently rewrite human-authored guidance or instructions for unrelated tools and workflows.
- **When missing:** if the human wants one, propose a minimal draft grounded in the repository's actual commands and conventions; do not invent tools or policies.

## Template frontmatter

Templates carry an `instructions` block that guides document creation only. Use it while drafting, then remove the `instructions` block and other template-only keys such as `optional` from the created document. Keep the document's own frontmatter (`id`, `date`, `status`, `type`, `use-case`, `chat`) and leave ongoing workflow guidance in this skill's references rather than in project artifacts.

## Artifacts

| Type | Path | Template |
| --- | --- | --- |
| Chat transcript | `chats/<slug>.md` | None (compacted transcript) |
| Idea checklist | `chats/ideas/<topic>.md` | [idea-checklist.md](../templates/idea-checklist.md) |
| Project agent instructions | `AGENTS.md` (root) | None (reviewed and approved) |
| Project design | `specs/design.md` | [design.md](../templates/design.md) |
| Architecture | `specs/architecture.md` | [architecture.md](../templates/architecture.md) |
| Use case (spec) | `specs/<slug>/requirements.md` | [requirements.md](../templates/use-case/requirements.md) |
| Functional design | `specs/<slug>/functional-design.md` | Optional |
| Technical design | `specs/<slug>/technical-design.md` | Optional |
| User story | `stories/<bucket>/<two-digit-rank>-<prefix>-<slug>.md` (`backlog`, `planned`, `implementing`, `accepting`, `done` or `icebox`) | [story.md](../templates/story.md) |
| Epic | `epics/<slug>.md` | [epic.md](../templates/epic.md) |
| Planning | `planning.md` | [planning.md](../templates/planning.md) |
| Definition of Done | `specs/definition-of-done.md` | [definition-of-done.md](../templates/definition-of-done.md) |
| Changelog | `changelog.md` (root) | None (standard format) |
| Product brief | `product-brief.md` (root) | None |

## Principles

### Human in the loop

- Specify entry: the human confirms starting and selects the specific idea items.
- Specifications: the human approves `draft` → `approved`.
- Stories: the human agrees the `refined` scope.
- Acceptance: the human explicitly accepts; agents never self-accept or bypass gates.
- Project instructions: the human approves `AGENTS.md` changes.

### Immutability

Accepted stories cannot be edited. Create a linked successor for later changes.

### Decoupled release

Accepted stories do not auto-update `changelog.md` or `product-brief.md`. Synchronization happens only during `release`.

## Examples

### One-shot brain dump, then iterate

1. User: `/skill:specs capture chats/media-library We want a media library where users upload and organize files into albums, tag them, filter by tag, and share uploads and albums privately.`
2. Agent: Reads the whole prompt, appends it and its response to the compacted transcript, and records every atomic idea once across small topic checklists such as `chats/ideas/uploads.md`, `chats/ideas/albums.md`, `chats/ideas/tagging.md`, `chats/ideas/discovery.md` and `chats/ideas/sharing.md`, in clear, consistent one-line rewrites.
3. Agent: Reports the transcript path and checklist paths with per-topic counts, without restating captured ideas, then waits. No specification, design, story or plan is created.
4. User: "Also let users rename tags and bulk-tag from a filename. And a big one: a full role model where owners, editors and viewers can each do their thing on albums."
5. Agent: Appends to the transcript, updates the same topic checklists (adding `permissions.md` and extending `tagging.md`), preserves existing statuses, reports paths and counts, and waits.
6. User: `/skill:specs specify specs/upload-tagging/requirements.md I confirm: specify the selected item from chats/ideas/tagging.md.`
7. Agent: Marks only the selected item `progress`, drafts its requirements and affected project documents, reviews `AGENTS.md`, and marks the item `done` with a specification link; other items remain `new`. Human review and specification approval happen separately.
8. User: "Refine the first story." → `/skill:specs refine stories/backlog/01-vault-upload-tagging`
9. Agent: Creates the story in `backlog/`, refines it and moves it to `planned/` after human scope agreement (`refined`).
10. Agent: `/skill:specs implement stories/planned/01-vault-upload-tagging` → moves it to `implementing/`, writes code, tests and docs, then moves it to `accepting/` (`implemented`).
11. Agent: `/skill:specs verify stories/accepting/01-vault-upload-tagging` → runs tests, records evidence and seeks acceptance (`accepting`).
12. Human: Reviews evidence and approves (`accepted`); agent moves the story to `done/`.
13. Later: `/skill:specs release 1.2.0` → updates `changelog.md`, `product-brief.md` and any approved `AGENTS.md` changes.

### Fasttrack bugfix

1. User: "Uploads crash on empty files." → `/skill:specs patch specs/upload-validation "Reject empty files"`
2. Agent: Adjusts `specs/upload-validation/requirements.md`, creates `stories/backlog/02-vault-upload-empty-file-fix.md` (`type: bugfix`), and moves the story through `planned/`, `implementing/` and `accepting/` while implementing the fix with a test and recording evidence.
3. Agent: Presents the full diff and evidence to the human.
4. Human: Approves (`accepted`); agent moves the story to `stories/done/`.
5. Later: included in `release 1.2.1` under `Fixed`.
