# Authoring agent packages

APM is the dependency manager and deployment layer. Claude Code and Codex are the runtime agents that interpret the deployed instructions and decide when to call tools. A package can contain original content, references to upstream packages, or both.

## Choose the primitive

| Primitive | Use it for | Package location |
| --- | --- | --- |
| Skill | Reusable, task-triggered workflow, expertise and resources | `.apm/skills/<name>/SKILL.md` |
| MCP server | Live access to tools, data or services | `apm.yml` under `dependencies.mcp` |
| Instruction | Persistent repository or file-specific conventions | `.apm/instructions/<name>.instructions.md` |
| Agent | A delegated specialist role with a focused purpose | `.apm/agents/<name>.agent.md` |
| Hook | Automated action on a supported runtime event | `.apm/hooks/<name>.json` and scripts |
| Commands and prompts | Named, manually triggered workflows | `.apm/commands/` and `.apm/prompts/` where supported |

Skills are the portable option for workflows across Claude Code and Codex. Agents and hooks have runtime-specific behavior and require testing in each target. Claude Code supports native commands. Codex does not receive APM commands or prompts, and APM LSP integration currently targets other runtimes including Claude Code. See the [targets matrix](https://microsoft.github.io/apm/reference/targets-matrix/) before using advanced primitives.

## Add an original skill

Create a package when the skill addresses a distinct capability that different projects may select independently. For a group of skills with the same purpose, use one APM package.

```text
packages/review/
├── apm.yml
└── .apm/
    └── skills/
        └── review-changes/
            ├── SKILL.md
            └── references/       # Only when needed
```

`packages/review/apm.yml`

```yaml
name: review
version: 0.1.0
description: Code review workflows
license: MIT
```

`packages/review/.apm/skills/review-changes/SKILL.md`

```md
---
name: review-changes
description: Review a code diff against the project's requirements. Use when asked to review a pull request or local changes.
---

# Review changes

Read the change requirements, inspect the diff and relevant callers, and report actionable findings with evidence and file locations. Check project-specific conventions before drawing conclusions.
```

Choose a short name and a description that explains when the agent should use it. Keep detailed resources in the skill directory and reference them from `SKILL.md`.

Published packages leave `targets` open so consumers can select the runtimes they use. Consumer manifests declare their actual targets.

## Reuse external skills and packages

APM understands Git repositories, subdirectories containing skill folders or packages, individual primitives and plugin sources. For example, install a single public upstream skill in a consuming project:

```sh
apm install github/awesome-copilot/skills/git-commit
```

For a reusable package, add a fixed upstream tag or commit reference to its `dependencies.apm` list. The Git package in this repository has an example with two pinned upstream skill paths. Use APM to update them deliberately when changes are reviewed. Keep externally authored content linked to its source.

You can also install from another APM package you own, from a private repository or from a local checkout:

```sh
apm install ../my-skills
apm install your-org/private-skills#v1.0.0
```

Replace `your-org` with the owner of the private repository. Use GitHub CLI authentication or a scoped read credential as described in [APM authentication](https://microsoft.github.io/apm/consumer/authentication/). Local paths are suitable for development and must be replaced with a shareable reference before publishing a consumer manifest.

## Add MCP servers

APM can resolve a server from the [MCP registry](https://microsoft.github.io/apm/reference/cli/mcp/):

```sh
apm mcp search github
apm mcp show io.github.github/github-mcp-server
apm install --mcp io.github.github/github-mcp-server
```

For a self-defined server, declare the connection in an APM package. For instance, a remote documentation server:

```yaml
name: my-docs
version: 0.1.0
dependencies:
  mcp:
    - name: nuxt
      registry: false
      transport: http
      url: https://nuxt.com/mcp
```

A local process typically uses `transport: stdio`, a binary or command, and an argument list. For example:

```yaml
dependencies:
  mcp:
    - name: chrome-devtools
      registry: false
      transport: stdio
      command: npx
      args: ["-y", "chrome-devtools-mcp@1.17.0"]
```

To package a custom MCP implementation, expose it as a stable remote HTTPS endpoint or publish its executable using an ecosystem such as npm or PyPI, then declare the connection in `apm.yml`. APM configures the client. The server's hosting, runtime, authentication, and distribution are maintained by its author.

Use environment references or the harness's supported authentication flow for credentials. Configuration formats and environment expansion vary by target, so check the generated output for literal values before committing it. A package consumer reviews and approves custom MCP definitions with `apm approve` when required. For more examples, see the [MCP schema](https://microsoft.github.io/apm/reference/manifest-schema/) and [MCP configuration guide](https://microsoft.github.io/apm/consumer/install-mcp-servers/).

## Instructions, agents and hooks

The Git package already demonstrates an always-on instruction in `.apm/instructions/`. Use `applyTo: "**"` for a shared global rule, or a more specific glob for a scoped rule. Compile after installation.

Use a skill for reusable procedural guidance, and add an agent if the workflow actually benefits from a separate delegated specialist. A minimal agent file in `.apm/agents/` might contain:

```md
---
name: test-reviewer
description: Inspect changed behavior and test coverage.
---

Review the affected behavior and its tests. Report gaps with file references.
```

Hooks are appropriate for deterministic, event-driven actions such as calling project lint scripts. Check the target's event support, matcher mapping, and script path semantics. Keep scripts in the package, review executable approvals, and test hook behavior in each harness. The [APM authoring guide](https://microsoft.github.io/apm/producer/write-primitives/) covers the file conventions and types.

## Test and release a package

In a scratch consumer with APM and both target agents:

```sh
apm init --target claude,codex
apm install ../agent-harness/packages/git
apm compile
apm audit
```

Adjust the relative path to the checkout. Verify deployed skill files for both targets and the resulting context and MCP config when used. For a custom MCP package, review `apm approve --pending`, approve the relevant local package and run `apm install` again. Smoke-test important workflows in the agents themselves.

When releasing changes in this monorepo, use one repository-wide version tag and update the package versions, references in docs, example manifests, and recommendation catalog together. Use a pull request for changes, rerun representative consumer installations, tag the tested commit, and push the tag. Consumers can then choose a specific shared tag.

See the [APM local testing guide](https://microsoft.github.io/apm/producer/test-packages/) and [package authoring guide](https://microsoft.github.io/apm/producer/create-a-package/).
