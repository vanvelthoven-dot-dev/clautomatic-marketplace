---
date: "{{ YYYY-MM-DD }}"
status: draft
optional: false
instructions: |
  Maintain this mandatory document at the project root as `changelog.md`, alongside `product-brief.md`.
  Replace `{{ ... }}`; human review of releases sets `approved`. Do not maintain file-level semantic versioning.
  Update during the `release` stage by batching multiple accepted stories, including fasttrack patches and removals. This is decoupled from individual story completion. Include internal/documentation-only work, state when there is no product-facing change, and never log unaccepted work as completed.
  Use `Unreleased` for pending accepted stories until the human confirms a release version and date. Keep newest releases and entries first; move entries into a release without duplicating them.
  Group entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` or `Security` as applicable; omit empty categories and unused release placeholders. Summarize outcomes and compatibility/migration impact, link details and evidence in stories, preserve history and make corrections explicit.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# Changelog

## Unreleased

### {{ Change category }}

- {{ Accepted outcome; affected capability/feature/quality and compatibility or migration impact, if any }} — [{{ story ID }}]({{ story path relative to project root }}), accepted {{ YYYY-MM-DD }}.

## {{ Released product version }} — {{ YYYY-MM-DD release date }}

### {{ Change category }}

- {{ Released outcome; link upgrade/security guidance when applicable without exposing sensitive details }} — [{{ story ID }}]({{ story path relative to project root }}), accepted {{ YYYY-MM-DD }}.
