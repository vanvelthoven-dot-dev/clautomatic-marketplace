---
date: "{{ YYYY-MM-DD }}"
chat: "{{ chat-slug }}"
optional: false
instructions: |
  Use one checklist per small, focused topic at `chats/ideas/<topic>.md`. Name it after the capability or concern (for example `uploads.md`, `tagging.md`, `permissions.md`), never a broad bucket or type such as `product`, `work`, `marketing`, `implementation`, `features` or `misc`. Link the compacted transcript at `chats/<slug>.md`.
  Write one idea per line as `- [{{ new | progress | done }}] {{ idea }}`. Replace `{{ ... }}` placeholders. After creating the checklist, remove this `instructions` block and template-only keys such as `optional`; keep the document metadata.
  Record every distinct idea, wish, concern and open question from the human's input once; never drop, truncate or generalize an idea and never add a catch-all item.
  Rewrite each idea for clarity, consistency and completeness in one uniform sentence, for example `Let <actor> <observable outcome> <essential condition>.` Keep the human's domain terms, use one actor and one outcome per line, and do not invent scope, decisions or implementation choices.
  Keep each line the smallest independently specifiable idea: one outcome, selectable for `specify` on its own, one requirement row, verifiable alone. Split compound outcomes; merge lines that only make sense together; deduplicate across all topic files.
  Keep topics small and stable. Split a file that mixes independent concerns, merge files whose ideas always change together, place each idea in exactly one file, and cross-reference related topics instead of copying.
  Keep the list flat and short for review: one line per decision, no nested lists, tables or prose. Lead with the clearest, highest-value ideas.
  Statuses move `new` → `progress` → `done` only on human action: `new` is captured and unselected, `progress` is selected for `specify`, `done` is represented in the linked specification.
  Prefix agent additions with `(proposed)` and ambiguous input with `(unclear)`; never present a `(proposed)` idea as something the human said.
  Later capture passes append to the transcript, add genuinely new ideas as `new`, and preserve existing statuses and specification links.
  Do not put semantic versions in this file; rely on Git for history.
---

# {{ Topic }}

Source conversation: [chats/{{ chat-slug }}.md](../{{ chat-slug }}.md)

- [new] Let {{ actor }} {{ one independently specifiable outcome }} {{ essential condition, if any }}.
- [new] (proposed) Let {{ actor }} {{ agent-suggested outcome }}.
- [new] (unclear) {{ idea needing one clarifying question }}.
- [progress] Let {{ actor }} {{ outcome the human selected for `specify` }}.
- [done] Let {{ actor }} {{ specified outcome }} — [specs/{{ use-case-slug }}/requirements.md](../../specs/{{ use-case-slug }}/requirements.md)