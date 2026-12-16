---
name: svelte
description: Build and maintain Svelte 5 and SvelteKit 3 applications. Use when working in a SvelteKit project, editing Svelte components or `.svelte.ts` modules, or validating Svelte code with the official Svelte AI tools.
---

# Svelte and SvelteKit

Use this skill for Svelte 5 components, `.svelte.ts`/`.svelte.js` modules, and SvelteKit 3 routes,
load functions, hooks, environment modules, and configuration. Load it before creating, editing, or
analyzing Svelte code.

## Official AI workflow

The Svelte team maintains an MCP server with the documentation and static analysis needed to write
correct Svelte code. See <https://svelte.dev/docs/ai/overview> and the recommended
[AGENTS.md instructions](https://svelte.dev/docs/ai/instructions).

```sh
pnpm dlx @sveltejs/mcp list-sections
pnpm dlx @sveltejs/mcp get-documentation "<section1>,<section2>"
pnpm dlx @sveltejs/mcp svelte-autofixer <file-or-code>
```

1. Run `list-sections` first when an API or SvelteKit behavior is uncertain.
2. Fetch every relevant section with `get-documentation`; do not rely on memory for runes,
   lifecycle, routing, or configuration details.
3. Write or edit the code.
4. Run `svelte-autofixer` on every changed component or module. Apply the fixes and repeat until it
   reports no issues or suggestions.
5. Re-run the project checks after the autofixer is clean.

When passing inline code to the CLI, quote it and escape `$` as `\$` so the shell does not expand
runes. Prefer passing a file path.

## Project layout

A SvelteKit skeleton creates a pnpm workspace:

- `apps/web` is the SvelteKit application. Run workspace scripts with `pnpm --filter web <script>`.
- `apps/desktop` is an optional Electron shell that serves the static `apps/web/build` output.
- `apps/cli` is an optional `@clack/prompts` command-line application.
- Shared OX tooling lives at the workspace root. Use `pnpm lint`, `pnpm format`,
  `pnpm format:check`, and `pnpm typecheck` from the root.
- The default web build uses `@sveltejs/adapter-static` with an SPA fallback so the same output can
  be hosted or loaded by the desktop shell. Changing the adapter requires updating the desktop
  server strategy.

Use pnpm only. Do not introduce npm or yarn lockfiles in a workspace project.

## Svelte 5 rules

- Use runes mode for all new code. Do not use the legacy implicit reactivity of `let` assignments.
- Use `$state` only for values that drive an `$effect`, `$derived`, or template update. Use
  `$state.raw` for large values that are reassigned rather than mutated.
- Use `$derived` (or `$derived.by` for a block) for computed values. Do not compute derived values
  by assigning state inside `$effect`.
- Treat props as mutable inputs with `$props()`. Derive values from props with `$derived` instead of
  copying them once.
- Treat `$effect` as an escape hatch. Prefer event handlers, function bindings, `{@attach ...}`,
  `$inspect`, or `createSubscriber` where they fit. Never wrap effect contents in a browser guard.
- Use `onclick={...}` and other `on*` attributes instead of `on:click` directives.
- Use snippets and `{@render ...}` instead of slots, and use imported components instead of
  `<svelte:component>` or `<svelte:self>`.
- Use keyed each blocks for lists. Do not use the array index as the key.
- Use `createContext` for scoped shared state instead of module-level singletons when server-side
  rendering is possible.
- Prefer CSS custom properties over `:global` for styling child components, and use `style:--name`
  to expose JavaScript values to CSS.
- Use `$inspect.trace` to debug unexpected reactivity instead of adding speculative effects.
- Use `{#key ...}` sparingly; it destroys and recreates its subtree.

## SvelteKit 3 rules

- Project configuration lives in `vite.config.ts` inside the `sveltekit()` plugin. There is no
  `svelte.config.js`.
- `tsconfig.json` extends `$app/tsconfig` and declares its own `include` and `exclude`.
- The old `$lib` alias is replaced by Node subpath imports. In this workspace, import with
  `#lib/index.ts`, `#lib/foo.ts`, or `#lib/foo/index.ts`; Node and TypeScript require unambiguous
  paths.
- Use `$app/state`, `$app/navigation`, `$app/forms`, `$app/server`, and the other `$app/*` modules
  rather than deprecated global stores or exports.
- Declare environment variables in `src/env.ts` with their public/build-time behavior instead of
  relying on implicit `$env` imports where the new explicit API is available.
- Service workers import from `$app/env`, `$app/paths`, `$app/manifest`, and
  `$app/service-worker` instead of the removed `$service-worker` module.
- Use `goto(url, { shallow: true })` for shallow routing.
- Handle errors through `handleError`; thrown `error(...)` values are routed through the same hook.
- Remote functions and async Svelte require explicit experimental flags. Do not enable them unless
  the human asks for them.

## Tailwind CSS 4

- Tailwind is wired through `@tailwindcss/vite` in `vite.config.ts`.
- Keep the single `@import 'tailwindcss';` entry in `apps/web/src/routes/layout.css` and import that
  file from the root layout.
- Use utility classes in components. Add a theme with `@theme` in CSS when the project needs custom
  design tokens; do not reintroduce a JavaScript Tailwind config.

## Verification

Run the checks that apply to the change:

```sh
pnpm lint
pnpm format:check
pnpm typecheck
pnpm build
```

For the desktop shell, also run `pnpm --filter desktop build`. For the CLI, run
`pnpm --filter cli build`. Report the exact commands run and any remaining autofixer or project
findings. Keep unknown requirements, unresolved placeholders, and approvals visible.