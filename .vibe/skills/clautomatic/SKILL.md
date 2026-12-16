---
name: clautomatic
description: >-
  Design, author, validate, and explain marketplace offerings and SSH provisioning
  runbooks for clautomatic. Use when turning a prompt into an offering, composing
  a runbook, or reviewing an existing marketplace bundle.
user-invocable: false
---

# Clautomatic marketplace offerings

Always write offerings and runbooks as YAML named `offering.yaml` and
`runbook.yaml`. Do not emit JSON manifests or invent Kubernetes-style fields.
Clautomatic discovers a repository's offerings and their files by layout:

```text
<offering-id>/
  offering.yaml
  runbooks/
    <runbook-id>/
      runbook.yaml
      templates/
        config.tmpl
```

An offering is catalog metadata, not a provisioning contract. Its runbooks and
templates are discovered from the directory structure; do not list them in the
offering. The target host and SSH connection are selected in clautomatic, not
declared in the offering or task. Do not execute a runbook while authoring it.

## Authoritative schemas

The source of truth is clautomatic's
[`packages/runbooks/src/schemas.ts`](https://github.com/vanvelthoven-dot-dev/clautomatic/blob/main/packages/runbooks/src/schemas.ts)
and its `parseOffering` and `parseRunbook` functions. This guide describes the
implementation at commit `f4406468fa88a29ce076d847cf2ea9d4d37085b7`; check the
target clautomatic version for changes. Do not rely on a separately maintained
schema or a partial validator as proof of compatibility.

Offering fields:

| Field | Requirement |
| --- | --- |
| `schemaVersion` | Required, integer `1` |
| `id` | Required lowercase slug: letters, digits, hyphens; starts with a letter or digit |
| `name` | Required nonempty string |
| `category` | Required: `provisioning`, `maintenance`, `status`, `application`, or `custom` |
| `version` | Required nonempty string; quote YAML versions such as `"1.0.0"` |
| `description` | String, defaults to empty |
| `tags` | Array of nonempty strings, defaults to empty |

Runbooks require `schemaVersion: 1`, `id`, `name`, and a nonempty ordered
`tasks` array. `description` defaults to empty, `category` is optional,
`inputs` defaults to `[]`, and `onFailure` defaults to `[]`. Unknown fields are
rejected. IDs use the same slug format as offerings.

Each input has `name` (identifier: letters, digits, underscores, starting with a
letter or underscore), `type` (`string`, `number`, or `boolean`), optional
`description`, `required`, `sensitive`, and an optional `default` matching the
type. Do not put secret values in defaults. Runbook inputs are not offering fields.

## Tasks and execution

Each task requires `id`, `name`, and `type`. Supported types are:

| Type | Required payload | Optional payload |
| --- | --- | --- |
| `ssh` | `command` | `cwd`, `env` (string values, shell-identifier keys), `timeoutMs` |
| `template` | `source`, `destination` | `mode` (quoted octal string), `timeoutMs` |
| `upload` | `source`, `destination` | `mode` (quoted octal string), `timeoutMs` |
| `download` | `source`, `destination` | `timeoutMs` |

For `template` and `upload`, source is relative to the runbook directory; place
bundle files under `templates/`. For `download`, destination is a confined
relative local path. Remote paths are interpreted on the target. Privileged file
transfers require an SSH user with suitable permissions; a task has no `become`
field. Use explicitly privileged SSH commands where appropriate.

Tasks may also have `enabled`, `when`, `unless`, `assert`, `register`,
`continueOnError`, and `rollback`. Guards are either command probes
(`command`, optional `exitCode` and `stdoutContains`) or variable expressions
(`var`, optional `equals` and `truthy`), not strings. Assertions support
`exitCode`, `stdoutContains`, `stdoutNotContains`, `stdoutMatches`, `stderrEmpty`,
and `transferred`. Without an explicit assertion, SSH tasks require exit code 0.
`register` stores successful output under `results.<name>`. On fatal failure,
task rollbacks run in reverse order followed by runbook `onFailure` tasks.
Rollback payloads have the same task type, identity and payload fields, but
cannot contain guards, assertions, registers, or nested rollback.

There are no phases, retry policy, `onChange` handlers, automatic template
validation, or change detection in this schema. A template task renders and
uploads a file; it does not automatically compare, validate, restart services,
or elevate privileges. Implement any needed checks and conditional commands
explicitly and make operations safe to rerun.

For example, this task uploads `templates/config.tmpl` relative to the runbook:

```yaml
- id: upload-config
  name: Render configuration
  type: template
  source: templates/config.tmpl
  destination: /tmp/example.conf
  mode: "0644"
```

## Templates and safety

Clautomatic renders `{{ var.name }}`, `{{ secret.name }}`, `{{ host.id }}`,
`{{ host.slug }}`, and `{{ results.register_name.stdout }}` references.
Variable precedence is runtime input > host > environment > project > input
default. Vault secrets use `secret.*`; sensitive inputs are variables marked for
redaction, not automatically vault secrets. This is not Mustache: no automatic
HTML or shell escaping, sections, or triple-brace behavior is promised.

Do not interpolate untrusted values into shell commands or configuration without
context-appropriate validation and escaping. Never hard-code credentials or
secret defaults. Use least privilege, preserve SSH host-key verification, and
avoid unsupported claims about rollback, backups, TLS, or production readiness.
Separate preflight, changes, and verification as ordered tasks.

## Workflow and validation

1. Clarify the target platform, privileges, inputs, and intended outcome.
2. Write the YAML documents and templates in the discovered layout.
3. Validate the offering and each runbook with the target clautomatic version's
   `parseOffering` and `parseRunbook`. If those parsers are unavailable, say
   validation could not be performed.
4. Review template references, source paths, idempotency, privileges, and
   verification separately: schema validation alone cannot prove these.
5. Return the YAML bundle and state any unverified assumptions. Never claim
   execution or live verification that did not occur.

See `examples/nginx/` for a deliberately narrow example.
