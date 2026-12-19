# Recommended agent tools

A catalog of workflow guidance and MCP servers for Claude Code and Codex. Select entries according to the actual project and use their upstream references with APM. The catalog follows the sources as they evolve; APM records resolved Git revisions in the consuming project's `apm.lock.yaml`.

## Git workflows

### Conventional Branch

Create consistent branch names when Git branching is part of the project's workflow. Requires Git. The upstream skill also describes agent-specific prefixes; apply the project's purpose-based naming instructions from `harness-setup` when configuring this convention.

```sh
apm install github/awesome-copilot/skills/conventional-branch
```

[Upstream skill](https://github.com/github/awesome-copilot/tree/main/skills/conventional-branch) · [Conventional Branch specification](https://conventionalbranch.org/)

### Git Commit

Create conventional commits and group related changes when committing is part of the requested workflow. Requires Git.

```sh
apm install github/awesome-copilot/skills/git-commit
```

[Upstream skill](https://github.com/github/awesome-copilot/tree/main/skills/git-commit) · [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

### GitHub pull requests

Write pull requests with a reviewable title and body, link and close their issue, and squash-merge them with a subject that follows the commit convention. Requires the GitHub CLI.

```sh
apm install paucasanellas/agent-harness/skills/github/github-pull-requests
```

[Skill](../../../github/github-pull-requests/SKILL.md)

### GitHub projects

Write actionable issues and keep a GitHub Projects (v2) board current, resolving which board the repository uses from its instructions or its linked project. Requires the GitHub CLI with the `project` scope.

```sh
apm install paucasanellas/agent-harness/skills/github/github-projects
```

[Skill](../../../github/github-projects/SKILL.md)

## Project documentation

### Harness Documentation

Organize agent-facing documentation into an instructions entry file, `docs/` and a decision record, separating always-loaded rules from on-demand documents, and keep it current with each change.

```sh
apm install paucasanellas/agent-harness/skills/harness/harness-documentation
```

[Skill](../../harness-documentation/SKILL.md)

## Framework and component documentation

### Nuxt MCP

Use for projects that depend on Nuxt or need official Nuxt framework configuration and API documentation. The hosted MCP uses HTTP; standard documentation tools are available without adding a local server process.

```sh
apm install --mcp nuxt --transport http --url https://nuxt.com/mcp
```

[Official documentation](https://nuxt.com/docs/4.x/guide/ai/mcp)

### Nuxt UI MCP

Use when the project depends on `@nuxt/ui` or requests Nuxt UI components. The hosted MCP provides component API details, examples and documentation.

```sh
apm install --mcp nuxt-ui --transport http --url https://ui.nuxt.com/mcp
```

[Official documentation](https://ui.nuxt.com/docs/getting-started/ai/mcp)

## UI design and browser verification

### Anti UI Slop

Use when designing, implementing or reviewing an interface where product-specific visual design and existing design conventions matter. Some upstream capabilities use external design references or optional provider integrations.

```sh
apm install github/awesome-copilot/skills/anti-ui-slop
```

[Upstream skill](https://github.com/github/awesome-copilot/tree/main/skills/anti-ui-slop)

### Chrome DevTools

Use for browser interaction, UI verification, console and network debugging, accessibility inspection or performance measurements. Pair the skill with the MCP server when the project needs browser tooling. The server requires Node.js LTS, npm and Chrome.

```sh
apm install github/awesome-copilot/skills/chrome-devtools
chrome_devtools_version=$(npm view chrome-devtools-mcp version)
apm install --mcp chrome-devtools -- npx -y "chrome-devtools-mcp@$chrome_devtools_version" --isolated --no-usage-statistics
```

Check that npm returns a valid concrete version before installing. The exact version is written in the project's MCP command arguments; `--isolated` selects a temporary browser profile and `--no-usage-statistics` disables MCP usage statistics. Adjust these flags when a particular browser workflow requires other supported settings.

[Upstream skill](https://github.com/github/awesome-copilot/tree/main/skills/chrome-devtools) · [Official MCP server](https://github.com/ChromeDevTools/chrome-devtools-mcp)

## Dependency maintenance

### Dependabot

Use for GitHub repositories when configuring dependency updates, Dependabot pull requests or dependency security triage. Remote repository actions need suitable GitHub access. Treat any additional integrations mentioned by the upstream skill as optional and assess them against the user's environment.

```sh
apm install github/awesome-copilot/skills/dependabot
```

[Upstream skill](https://github.com/github/awesome-copilot/tree/main/skills/dependabot) · [Official Dependabot documentation](https://docs.github.com/en/code-security/dependabot)

## Example selections

- General Git project: Conventional Branch and Git Commit when those conventions fit.
- GitHub-hosted project with issues and pull requests: GitHub Pull Requests, plus GitHub Projects when it uses a board.
- Project with agent-facing documentation in `docs/`: Harness Documentation.
- Nuxt service: Nuxt MCP, plus the relevant Git tools.
- Nuxt UI application: Nuxt and Nuxt UI MCP, plus design and browser tooling where applicable.
- GitHub repository maintenance: Dependabot when dependency updates are in scope.

## Add other tools

Use the official upstream source and choose the narrowest skill path or package that fits the request. APM also supports entire packages, plugins, and other primitives where the chosen runtimes support them. For MCP, a registry entry can be discovered with `apm mcp search <query>` or `apm mcp show <name>`. Hosted MCP endpoints and local stdio commands can be declared directly in the consuming project. Evaluate runtime prerequisites, authentication and executable approvals as applicable. See the [APM documentation](https://microsoft.github.io/apm/), [manifest schema](https://microsoft.github.io/apm/reference/manifest-schema/) and [target compatibility](https://microsoft.github.io/apm/reference/targets-matrix/).
