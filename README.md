# Agent Harness

Reusable agent skills for configuring and improving coding-agent harnesses with [Agent Package Manager (APM)](https://microsoft.github.io/apm/), plus workflow skills that projects install through it. Designed for Claude Code and OpenAI Codex, with project-specific tooling installed directly from its upstream sources.

## Install once

Install APM 1.0 or later. On macOS or Linux with Homebrew:

```sh
brew install apm
```

For other platforms, see the [APM installation guide](https://microsoft.github.io/apm/getting-started/installation/).

Install the harness skills at user scope so they are available in your projects:

```sh
apm install -g paucasanellas/agent-harness/skills/harness/harness-setup#main paucasanellas/agent-harness/skills/harness/harness-audit#main --target claude,codex
```

APM deploys them under `~/.claude/skills/` for Claude Code and `~/.agents/skills/` for Codex, and records the revision in its user lockfile. Start a new agent session after installing or updating skills.

To refresh the skills from the latest revision of this repository:

```sh
apm update -g paucasanellas/agent-harness
```

## Use in a project

| Skill | Use it to |
| --- | --- |
| [harness-setup](skills/harness/harness-setup/SKILL.md) | Select and install relevant skills, MCP servers and shared agent instructions using APM. |
| [harness-audit](skills/harness/harness-audit/SKILL.md) | Review an existing harness for its target models and workflows, then propose or apply evidence-based improvements. |

### Set up a harness

Open Claude Code or Codex at the project root and ask:

> Use harness-setup to configure this project for Claude Code and Codex.

You can also invoke `/harness-setup` in Claude Code or `$harness-setup` in Codex. The skill inspects the project, reads the [recommended tool catalog](skills/harness/harness-setup/references/tools.md), configures relevant dependencies in the project's `apm.yml` and maintains its shared agent instructions.

The catalog includes Conventional Branch, Git Commit, GitHub Pull Requests, GitHub Projects, Harness Documentation, Nuxt MCP, Nuxt UI MCP, Chrome DevTools, Anti UI Slop and Dependabot. It describes when to use each tool and how to get it from its original source. Add or edit a catalog entry when your recommendations change.

### Audit a harness

Ask:

> Use harness-audit to review this project's harness for the coding agents and models we use.

You can invoke `/harness-audit` in Claude Code or `$harness-audit` in Codex. The default audit provides findings and proposed changes. Ask it to apply and validate supported improvements when you want implementation. [Audit skill](skills/harness/harness-audit/SKILL.md)

## Workflow skills

Projects install these skills through their own `apm.yml`, like any other catalog entry. Project conventions (language, statuses, naming) take precedence over their defaults.

| Skill | Use it to |
| --- | --- |
| [github-pull-requests](skills/github/github-pull-requests/SKILL.md) | Write, open and squash-merge pull requests that close their issue. |
| [github-projects](skills/github/github-projects/SKILL.md) | Write issues and keep a GitHub Projects board current. |
| [harness-documentation](skills/harness/harness-documentation/SKILL.md) | Organize and maintain agent-facing documentation and decision records. |

## How APM manages each project's tools

APM generates the native files for the selected agents from each project's manifest. For example, a small Nuxt project might use:

```yaml
name: example-nuxt
version: 0.1.0
targets: [claude, codex]
dependencies:
  apm:
    - github/awesome-copilot/skills/conventional-branch
    - github/awesome-copilot/skills/git-commit
  mcp:
    - name: nuxt
      registry: false
      transport: http
      url: https://nuxt.com/mcp
```

With the manifest in the project root, run:

```sh
apm install
```

APM resolves the upstream skill revisions, deploys them and writes the MCP client configuration. Each project's `apm.lock.yaml` records the resolved revisions and deployed configuration. New tools use the current upstream release or revision at the time of installation. The globally installed harness skills follow this repository's `main` branch on explicit update.

| Project files | Claude Code | Codex |
| --- | --- | --- |
| Skills | `.claude/skills/` | `.agents/skills/` |
| MCP configuration | `.mcp.json` | `.codex/config.toml` |
| Shared instructions | `CLAUDE.md` imports `AGENTS.md` | `AGENTS.md` |

Project-specific instructions can also live in `.apm/instructions/` with `apm compile` to render them for the selected agents. See the [APM targets matrix](https://microsoft.github.io/apm/reference/targets-matrix/) for other primitives and runtime compatibility.

Commit the manifest, lockfile, project instructions and relevant non-secret generated files. Exclude `apm_modules/`. Use `apm install --frozen` to reproduce a locked setup and `apm audit --ci` to check it. Use `apm update` when you intend to refresh existing APM dependencies. Review any MCP definitions that require approval and follow the agent's own connection or authentication prompts. The project's lockfile records its MCP configuration; a live hosted service may evolve independently.

## Extend the toolkit

Keep new reusable skills under `skills/<group>/<name>/SKILL.md`, grouped by domain (`harness/`, `github/`…), with any required resources alongside the skill. Prefix each skill name with its group so it stays unique once deployed (`harness-documentation`, `github-projects`). The public [Agent Skills specification](https://agentskills.io/specification) and [APM package guide](https://microsoft.github.io/apm/producer/create-a-package/) explain the supported format. APM can install standalone skill directories and project-specific skills, instructions, agents, hooks and MCP declarations.

The audit skill draws on Anthropic's [prompt audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md), [harness audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md), and OpenAI's [guidance for skills and prompts](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra).

Original content is available under the [MIT license](LICENSE). Third-party tools remain subject to their own licenses and terms.
