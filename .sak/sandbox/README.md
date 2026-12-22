# Docker Sandbox Specifications

A collection of [Docker Sandbox](https://docs.docker.com/) specifications and mixins designed for running isolated AI coding agents and development environments.

## Overview

Docker Sandboxes provide secure, isolated, and reproducible micro-environments tailored for AI coding agents and development workflows. 
Specifications define the base sandbox image, agent instructions, environment variables, network access permissions, credential injection, and setup commands.

```bash
brew trust docker/tap
brew install docker/tap/sbx
```

---

### Included Specifications

| Directory | Kind | Name | Description |
| :--- | :--- | :--- | :--- |
| [`pi`](pi/spec.yaml) | `sandbox` | `pi` | Base sandbox using `docker/sandbox-templates:shell` configured for the [Pi](https://pi.dev) agent harness with `pnpm` support. |
| [`mistral`](mistral/spec.yaml) | `mixin` | `mistral-cli` | Installs the Mistral Vibe CLI, the `MISTRAL_API_KEY` can be found in Keychain Access. |
| [`kilo`](kilo/spec.yaml) | `mixin` | `kilo` | Mixin specification template for Kilo Code |
| [`opencode`](opencode/spec.yaml) | `mixin` | `opencode` | Mixin specification template for OpenCode |
| [`../skills`](skills/spec.yaml) | `mixin` | `skills` | Installs the skills CLI tool (`find-skills`) and grants network access to `skills.sh`. |

---

## How to Use

### Creating and Running Sandboxes

0. **Disable telemetry** (add to `~/.zshrc`):
   ```bash
   export SBX_NO_TELEMETRY=1
   ```

1. **Create a sandbox (with mixins) **:
   Layer capabilities (such as Skills) onto the base sandbox:
   ```bash
   sbx create ./pi --name pi-dev --kit ./skills .
   ```

2. **Run a Sandbox**:
   ```bash
   sbx run ./pi --name pi-dev
   
   # In the sandbox run Mistral Vibe
   vibe --yolo
   ```

3. **Apply capabilities through mixins**:
   Mixins that do not declare files can be added later. To recreate the sandbox with new mixins:
   ```bash
   # Set required secrets if any
   sbx secret set <secret>
   sbx kit add pi-dev <path-to-mixin>
   ```
   
---

### OpenCode Go

   ```bash
   # Set required secret with your OpenCode Go API key
   sbx secret set opencode
   
   # In Pi add OpenCode Go as a provider (`/login`) with a dummy API key
   ```

### Kilo AI

   ```bash
   # Set required secret with your Kilo Code API key
   sbx secret set kilo
   
   # In Pi add Kilo Code as a provider (`/login`) with a dummy API key
   ```

---

---

## External Links & References

- **Docker**: [Docker Documentation](https://docs.docker.com/) & [Docker Desktop Sandboxes](https://docs.docker.com/)
- **Pi Agent**: [Pi Homepage](https://pi.dev)
- **Mistral AI**: [Mistral AI Platform](https://mistral.ai) & [Mistral Console](https://console.mistral.ai)
- **Kilo Code**: [Kilo Code](https://kilo.ai)
- **Open Code**: [Open Code](https://opencode.ai)
- **Skills**: [Skills Directory](https://skills.sh) & [Vercel Labs Skills Repository](https://github.com/vercel-labs/skills)

---

## Licensing

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT) and can be used both commercially 
and non-commercially. No additional fees, it does require a free Docker account.

*Note: Third-party software, CLIs, and services installed or referenced by these sandbox specifications (such as Pi, 
Mistral CLI, and Vercel Skills) are subject to their respective upstream licenses and terms of service.*
