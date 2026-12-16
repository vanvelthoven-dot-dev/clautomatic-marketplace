---
date: "{{ YYYY-MM-DD }}"
status: draft
optional: false
instructions: |
  Maintain this mandatory document at the project root as `product-brief.md`, alongside `changelog.md`.
  Replace `{{ ... }}` with human-supplied product decisions; the human approves (`draft` → `approved`).
  Update during the `release` stage to reflect delivered capabilities and qualities from batched accepted stories, decoupled from individual story completion. Revisions return to `draft` for human review and approval.
  Distinguish delivered behavior from planned scope; never infer delivery from approved requirements alone. Link specifications and evidence rather than copying them.
  Summarize what users can accomplish; keep detailed behavior in categorized features and linked specifications.
  Include applicable security/privacy, accessibility, performance, reliability and compatibility qualities; distinguish verified commitments from targets.
  In human-requested project documentation, include requested information such as SLAs, contacts, support or compliance. Record owner/source and commitments, link authoritative documents, write `None requested` when absent, and do not invent commitments or contacts.
  Link the latest release entry in `changelog.md`; use `No releases yet` initially. Keep historical changes in the changelog, not here.
  After creating the document, remove this `instructions` block and template-only keys such as `optional`; keep the document's own frontmatter.
---

# {{ Product name }} — Product brief

## Vision and value

{{ Product purpose, problem addressed, intended future and value to users/business; include a measurable success signal. }}

## Key selling points

- {{ Distinctive benefit and supporting evidence; label unvalidated claims rather than inventing proof. }}

## Audience

| Audience / role | Need or job to be done | Context / constraints |
| --- | --- | --- |
| {{ primary or secondary audience }} | {{ desired outcome }} | {{ usage context, access needs or limitations }} |

## Capabilities

| Capability | User outcome | State | Source |
| --- | --- | --- | --- |
| {{ capability }} | {{ outcome }} | {{ delivered, partial or planned }} | {{ specification and accepted-story links, as applicable }} |

## Features by category

| Category | Feature | Scope and limitations | State / source |
| --- | --- | --- | --- |
| {{ product area }} | {{ feature; related capability }} | {{ current behavior, exclusions or planned scope }} | {{ delivered/partial/planned; specification and accepted-story links }} |

## Qualities by category

| Category | Quality / target | State / source |
| --- | --- | --- |
| {{ quality category }} | {{ measurable target and operating conditions, or link to its authoritative definition }} | {{ verified or target; requirement and evidence links }} |

## Human-requested project documentation

{{ Human-requested project documentation or “None requested” }}

## Latest release update

{{ Latest release entry in changelog.md, or “No releases yet” }}
