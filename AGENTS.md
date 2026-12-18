# Agent instructions

Preserve existing work and follow the project's conventions. Verify changes with the project's documented checks. Do not commit changes without explicit authorization.

## Project documents and requirements

- Use the sak skill as the entry point for project workflows. Use the ghostwriting skill for installed documents and requirement proposals, and the specs skill for use-case specifications and their downstream stories.
- Project documents live in `docs/`. Use-case requirements belong in `specs/<slug>/requirements.md`; proposals are not approved project requirements until the human explicitly approves them.
- Do not invent facts, decisions, commitments, contacts, or approvals. Keep unknowns, `{{id}}` placeholders, open questions, and pending approvals visible.
- Preserve useful sections and relationships among documents. A successful `sak check` only confirms that sak placeholders are resolved; it does not establish semantic completeness or approval.
- The human may always edit project files directly.
