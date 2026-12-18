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
implementation at commit `cb3d4870565d46eb61ce0a333ed0b76291dde222` ("Support
grouped runbook tasks"); check the target clautomatic version for changes. Do not rely on a separately maintained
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
`tasks` array of runbook items (ordinary tasks and task groups, interleaved —
see below). `description` defaults to empty, `category` is optional,
`inputs` defaults to `[]`, `onFailure` defaults to `[]`, and `finally`
defaults to `[]`. Unknown fields are rejected. IDs use the same slug format
as offerings.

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
`register` stores successful output under `results.<name>`. `rollback` accepts a
single rollback task or an ordered list of them; on fatal failure they run in
reverse (LIFO) order, after any enclosing group's `finally` and before runbook
`onFailure` and runbook `finally` (see below). Rollback payloads have the same
task type, identity and payload fields, but cannot contain guards, assertions,
registers, or nested rollback.

There are no phases, retry policy, `onChange` handlers, automatic template
validation, or change detection in this schema. Groups are organizational and
toggle units, not phases: they add no retry, change detection, or automatic
validation of their own. A template task renders and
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

## Task groups and scoped `finally`

The runbook `tasks` array is an ordered list of runbook items: ordinary tasks
and task groups interleaved in any order. An item is a group when its `type`
is one of `bundle`, `logical`, `required`, or `choice`; any other `type`
(`ssh`, `template`, `upload`, `download`) makes it an ordinary task. Groups
cannot be nested: a group's `tasks` are ordinary tasks only.

| Group field | Requirement |
| --- | --- |
| `id` | Required slug, unique across all task, group, and `finally` ids in the runbook |
| `name` | Required nonempty string |
| `type` | Required: `bundle`, `logical`, `required`, or `choice` |
| `enabled` | Boolean, defaults to `true` |
| `tasks` | Required nonempty array of ordinary tasks (full task schema, including guards, `assert`, `register`, `rollback`) |
| `finally` | Array of group-scoped finally tasks, defaults to `[]` |

Groups themselves have no `when`/`unless` guards, `assert`, `register`,
`continueOnError`, or `rollback`; those live on the tasks inside them. Group
types differ in how they can be toggled at runtime:

| Type | Behavior |
| --- | --- |
| `bundle` | Only a group toggle exists; the children run together as one unit. |
| `logical` | Group and child toggles; disabling the group preserves each child's configured `enabled` value. |
| `required` | The group and every child must stay enabled; `enabled: false` on the group or on any child is rejected. |
| `choice` | At most one child may be enabled; enabling one child disables its siblings atomically. More than one enabled child is rejected. |

IDs must be unique across ungrouped tasks, group ids, group tasks, group
`finally` tasks, and runbook-level `finally` tasks. For example:

```yaml
tasks:
  - id: preflight
    name: Preflight checks
    type: ssh
    command: test -f /etc/os-release
  - id: harden-ssh
    name: Harden SSH
    type: bundle
    tasks:
      - id: sshd-config
        name: Install hardened sshd config
        type: template
        source: templates/sshd-hardening.conf.tmpl
        destination: /etc/ssh/sshd_config.d/99-hardening.conf
        mode: "0644"
      - id: restart-sshd
        name: Restart sshd
        type: ssh
        command: sudo -n systemctl restart sshd
    finally:
      - id: report-sshd
        name: Report sshd status
        type: ssh
        command: systemctl status sshd --no-pager || true
  - id: verify
    name: Verify install
    type: ssh
    command: sudo -n nginx -t
```

Execution and cleanup: groups run in listed order among the ungrouped tasks. A
disabled group is skipped entirely and its `finally` does not run; an enabled
group is "entered" even when every child task is individually disabled, and its
`finally` still runs. A runbook-level `finally` array (top-level, default `[]`)
runs after success, fatal-failure handling, or cancellation. On fatal failure
inside a group the order is: group `finally`, then task rollbacks in reverse
(LIFO) order, then runbook `onFailure`, then runbook `finally`. Finally tasks
support the same payload fields plus `enabled` and `when`/`unless` guards, but
no `rollback`. Each scope's `finally` tasks run best-effort: a failed finally
task does not prevent later cleanup tasks from running, but it marks the host
run `failed`.

## Variables and Vault secrets

Declare runbook inputs in `inputs`. Each input has a `name`, `type`
(`string`, `number`, or `boolean`), and optional `default`, `required`,
`sensitive`, and `description`. Defaults seed the run's ordinary variables;
the operator can supply runtime input values when starting a run. Required
inputs must have either a default or a runtime value.

Clautomatic combines ordinary variables by name, case-insensitively, in this
precedence order (later entries override earlier ones). Match the selected
variable's spelling and case when referencing it:

1. Runbook input defaults
2. Project variables
3. Environment variables
4. Host variables
5. Runtime input values

Use `{{ var.name }}` to read the selected value in task `command`, `env`,
`cwd`, rendered remote paths, and template contents. References inside variable
values are expanded recursively after precedence is resolved, so an overridden
value is not used. A missing variable or a reference cycle fails resolution.
Local `template` and `upload` source paths are file paths, not interpolated
variable values. For example:

```yaml
inputs:
  - name: app_port
    type: number
    default: 8080
tasks:
  - id: show-port
    name: Show selected port
    type: ssh
    command: printf '%s\n' '{{ var.app_port }}'
```

Vault values are separate from ordinary variables. Refer to a Vault key with
`{{ secret.key_name }}` in a task or template, or inside an ordinary variable
value; do not declare or store Vault values as runbook input defaults. When a
run starts, clautomatic resolves the referenced keys from the unlocked Vault
and keeps decrypted values in memory. A missing key or locked Vault fails the
run before tasks execute. Secret references remain separate from `var.*`;
ordinary variables that depend on a secret are treated as sensitive too.
Clautomatic redacts Vault values and sensitive input values from run output
and logs, but this is not a reason to print secrets or place them in commands
unnecessarily.

Mark a non-Vault input `sensitive: true` when its runtime value should be
redacted. This flag does not fetch the value from Vault; it only marks that
input as sensitive. Conversely, use `{{ secret.key_name }}` for a value stored
in Vault.

Templates and inline task values support `{{ var.name }}`,
`{{ secret.name }}`, `{{ host.id }}`, `{{ host.slug }}`, and
`{{ results.register_name.stdout }}` references. This is not Mustache: there
is no automatic HTML or shell escaping, sections, or triple-brace behavior.
Quote or validate values for the context where they are used.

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
