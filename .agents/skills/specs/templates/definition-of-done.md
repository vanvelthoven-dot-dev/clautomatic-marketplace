---
date: "{{ YYYY-MM-DD }}"
status: draft
instructions: |
  Human and agent tailor these project-wide gates before implementation; keep story-specific acceptance criteria in stories.
  Replace `{{ ... }}`. Human approval sets `status: approved`; revisions return to `draft` for renewed human approval.
  Every gate needs evidence in the story, or an explicit human-approved `N/A` with rationale. Failed gates are not `N/A`.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# Definition of Done

## Project checks

| Gate | Command or review procedure | Pass condition |
| --- | --- | --- |
| Build and static analysis | {{ build, format, lint and type-check commands }} | {{ required results }} |
| Automated tests | {{ unit, integration and end-to-end commands }} | {{ required suites and coverage policy }} |
| Risk-specific checks | {{ security, dependency/license, performance and accessibility checks }} | {{ policies and measurable budgets }} |

## Scope and correctness

- [ ] Story links the applicable approved requirements and designs, and satisfies every acceptance criterion.
- [ ] Happy paths, boundary cases, invalid inputs and failure/recovery behavior are implemented; no unresolved blockers or unapproved assumptions remain.
- [ ] Changes follow repository conventions and architecture, stay within scope, and leave no debug code, unintended files or unexplained dependencies.

## Safety and quality

- [ ] Authorization, input validation and error handling are checked at trust boundaries; no secrets or sensitive data leak through code, logs or errors.
- [ ] Applicable privacy, retention and dependency/license policies are met; introduced security findings are resolved.
- [ ] Applicable performance, resource usage, reliability and accessibility requirements are verified against agreed budgets.

## Verification

- [ ] Changed behavior has proportionate automated coverage, including relevant negative and regression cases; bug fixes demonstrate failure before and success after the fix.
- [ ] Required project checks pass on the final changes; test failures are investigated, not hidden by weakened assertions, disabled tests or bypass flags.
- [ ] Evidence records the exact commands, environment/revision, actual results and report links. Unrun checks and limitations are explicit; agents never infer or fabricate success.

## Documentation and traceability

- [ ] Specifications, user/developer documentation and API/configuration examples reflect the delivered behavior; conflicts are resolved with the human.
- [ ] Mandatory project-root `product-brief.md` and `changelog.md` exist; verify readiness for batched synchronization during the release stage.
- [ ] Story links requirements, changed artifacts and verification evidence; update `specs/traceability.md` when used, without duplicating source content.

## Delivery and operations

- [ ] Compatibility and data migrations are verified where affected; configuration, rollout and rollback/recovery instructions are documented and tested proportionately.
- [ ] Relevant logs, metrics and alerts support diagnosis without exposing sensitive data; operational ownership is clear.
- [ ] Human authorization is obtained before destructive actions, production changes, external publishing or other actions outside delegated permissions.

## Review and acceptance

- [ ] The final diff and evidence are reviewed for correctness, maintainability and scope; required review findings are resolved.
- [ ] Agent handoff summarizes changes, evidence, residual risks and manual steps; the designated human explicitly accepts the story with no outstanding required gates.
- [ ] After acceptance, set the story to `accepted`. Syncing to root `changelog.md`, `product-brief.md`, and backlog retirement is decoupled from story acceptance and batched in the release stage. Preserve accepted stories; record later changes in a linked new story.
