---
name: sak
description: Create and maintain projects with sak, choose the right CLI workflow, and route document and specification work to the appropriate skill.
---

# sak

sak helps create projects, add skeletons and templates, manage skills and sandbox assets, and review updates. Use this skill as the single entry point for project work. It requires Node.js 22.12 or newer; Git is needed for Git sources. macOS and Linux are supported.

## Start with project context

- Inspect the current directory and read `sak.yaml` and relevant agent instructions before acting. Do not assume project facts that are not present.
- Outside a sak project, use `sak init` to create a new destination. It requires an interactive terminal and does not convert the current directory.
- In an initialized project, use the smallest command that fits the request. Check command help when syntax or effects are unclear.
- Explain what a command will create or change. Preserve user work and obtain approval before writing, trusting an unfamiliar source, replacing locally edited managed content, or performing a destructive action.
- `sak init` always requires its interactive wizard; `--yes` does not bypass it. Guide the human through the prompts rather than assuming an agent can answer an interactive subprocess.

## Choose a workflow

| Need | Entry point |
| --- | --- |
| Create a project | `sak init` |
| Browse or add a skeleton | `sak skeleton` or `sak skeleton add` |
| Browse or install document templates | `sak documents` |
| Browse or install requirement proposals | `sak requirements` |
| Manage additional skills and integrations | `sak skills` |
| Use or maintain the sandbox kit | `sak sandbox <operation>` |
| Check installed document and requirement placeholders | `sak check` |
| Tailor installed documents or requirement proposals | `sak ghostwrite`, then the `ghostwriting` skill |
| Capture ideas, specify use cases, or work on stories | `sak spec`, then the `specs` skill |
| Build or change Svelte 5 or SvelteKit 3 code | the `svelte` skill |

Init installs the required `sak`, `ghostwriting`, and `specs` skills and selects an initial skeleton. It does not install document templates or requirement proposals; add those separately. The three skills are required and cannot be deselected or removed. Additional skills are managed separately.

The CLI handoffs `sak ghostwrite` and `sak spec` print skill guidance and project/file context; they do not launch an agent or modify files. Use the reported context when invoking the relevant skill:

```prompt
/skill:ghostwriting <file-paths> [instructions]
/skill:specs <stage> <target> [instructions]
```

Use `ghostwriting` to tailor installed documents and requirement proposals from confirmed information, keeping open questions and approvals visible. Use `specs` to capture ideas, formalize approved use-case specifications, refine and implement stories, verify results, release, and handle its fasttrack path for patches and removals. The specs workflow owns its detailed process and approval gates; follow that skill rather than reproducing them here. Human approval remains necessary for project decisions, specification approval, and story acceptance.

## Compose skeletons (agent-assisted)

Composition adds capabilities from skeletons to an existing project. The CLI copies assets and records versions; merging overlapping files and behavior is agent-assisted, not a blind copy.

1. Read `sak.yaml`, the current project files, and `sak skeleton`. Identify the capability to add and the candidate skeletons.
2. Read every candidate `SAK.md`, including its `instructions`. Reject `mode: initializer` skeletons for composition: they are limited to their declared initialization or generation use.
3. Inspect the project and each proposed skeleton file. List files that do not exist yet, files that overlap by path, and the code, scripts, configuration, and behavior that must be integrated after copying. Never overwrite, delete, or silently replace project files.
4. Resolve declared decisions and placeholders from explicit project information first. Ask only about missing or ambiguous values, distinguish choices from facts, and never invent values. Leave deferred or unknown values visible.
5. Present the proposed composition before writing: skeleton identities and versions, files to add, overlapping files, planned integration edits, and unresolved values. Obtain explicit human approval. A CLI collision refusal is a safety boundary; do not bypass it by overwriting.
6. Apply only the approved changes. Use `sak skeleton add <id>` when its files do not collide. For overlaps, add the approved new files and merge each overlapping file into the project's version, preserving customizations and unrelated work. Follow the manifest `instructions`, but never execute scripts or commands supplied by an asset source.
7. Record each fully integrated skeleton in `installed.skeletons` in `sak.yaml` with its version, `revision` (`null` for bundled and local sources, the pinned commit for Git), and the installation date. Never record a skeleton whose integration is incomplete or claim a CLI copy that did not happen.
8. Verify the integrated result with the project's tests, build, and the behavior the skeleton promises. Report which files and behaviors came from which skeleton and what remains open.

For example, a composable full-stack skeleton can provide the server and web application, a CLI skeleton can add commands, and a desktop skeleton can add a desktop shell. Combining them usually overlaps `package.json` scripts and shared modules; merge those deliberately rather than replacing the project's versions.

## Update managed content (agent-assisted)

Use this workflow when newer versions of installed skeletons, document or requirement templates, skills, agent instructions or integration files, or the sandbox kit are available. There is no automatic CLI-only upgrade; CLI skill synchronization remains available where specified.

1. Read `sak.yaml` and the project source. Collect the installed versions, provenance (`source.kind` and any pinned revision), and managed paths. Read each installed asset's `SAK.md` and `instructions`.
2. Locate the proposed version in the source and compare the installed version and recorded provenance with the proposed version and source revision. If the original version or provenance is unavailable, explain the limitation and do not guess which changes are upstream or custom.
3. Inspect the project's current managed files. Compare them with both the recorded version and the proposed version. Treat files that differ from the recorded version as project customizations until the human decides otherwise.
4. Present a review before applying anything: installed and proposed versions, provenance, upstream changes, local customizations, conflicts, and the exact proposed changes for each skeleton, template, skill, integration file, and sandbox kit file.
5. Obtain explicit human approval for each update group. Never replace a locally edited managed skill or other customized file silently. On conflict, explain the options (keep local, take upstream, merge) and let the human choose.
6. Apply only the approved changes. Preserve unrelated files and customizations, and keep the replaced content available until the update is verified.
7. Record the resulting version and provenance in `sak.yaml` only after a successful update. Use `sak skills sync` for approved CLI-supported skill synchronization. Never edit a version to claim content was updated when it was not.
8. Verify the result with `sak check`, the project's tests, and its build. Report exactly what changed, what was preserved, what remains unresolved, and what the human approved.

Bundled assets are the default source. Local sources include uncommitted changes; remote Git sources must be pinned to a reviewed revision. Warn before replacing locally edited managed skill directories, and preserve unrelated skills and unmanaged integration paths.

## Safety and checks

- Keep secrets out of files, arguments, and output. Use the sandbox kit's secret manager flow and never print secret values.
- Obtain explicit approval before replacing the sandbox kit or resetting sandbox state. Follow the existing sandbox lifecycle and safety rules.
- `sak check` scans only installed documents and requirements for unresolved `{{id}}` placeholders. A clean result is not a semantic, legal, or approval check; unresolved values and pending decisions still need human review.
- Project templates are drafts. Never represent copied or placeholder-resolved content as complete or approved.
