---
name: recommend-agent-tools
description: Recommend agent skills, MCP servers and APM packages for a repository. Use when setting up or reviewing an AI coding harness, asking which agent tools to install, or adapting Claude Code or Codex tooling to a project's stack and workflow.
---

# Recommend agent tools

Build a small, relevant agent toolset from the project's actual stack and the user's intended workflow.

1. Inspect the repository's `apm.yml` and lockfile, when present, as well as application manifests, existing agent instructions, and relevant configuration. Identify the framework, UI library, Git hosting, browser testing needs, and configured tools.
2. Consult [the tool catalog](references/catalog.md). Recommend packages only for capabilities the project needs. Prefer the packages already installed when they cover a need. Distinguish skills (workflow guidance), MCP servers (live tools), and instructions (persistent rules).
3. For each recommendation, give the package reference, the evidence that it fits, any runtime prerequisite or approval, and whether it is already installed. Use current official documentation or upstream sources if the task requires checking a tool beyond this catalog.
4. Provide a minimal `apm.yml` addition or commands for the desired harnesses. For existing manifests, preserve their project metadata, dependencies, and targets. Use both `claude` and `codex` when the user asks for both. Use a release ref supported by the catalog or verify the desired newer release. Prefer project scope for stack-specific tools.
5. If asked to configure the project, apply the selected changes using APM. Run `apm install`, review any pending executable approvals, run `apm compile` when instructions are included, and use `apm audit`. Follow the host's approval prompts. Keep the lockfile and relevant generated files with the project.

For Nuxt repositories, inspect the application manifest before recommending Nuxt UI. For browser work, pair the Chrome DevTools skill with its MCP server. For branch creation, apply the repository's purpose-based naming rule before the upstream branch skill. For GitHub dependency maintenance, use Dependabot guidance when updates or security triage are part of the task.
