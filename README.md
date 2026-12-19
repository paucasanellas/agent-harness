# Agent Harness

A composable [Agent Package Manager (APM)](https://microsoft.github.io/apm/) toolkit for Claude Code and OpenAI Codex. Install skills, MCP servers and shared instructions in each project according to its technology and workflow, using the same dependency manifest for both coding agents.

## Quick start

Install APM 1.0 or later and the coding agents you intend to use. On macOS or Linux with Homebrew:

```sh
brew install apm
apm --version
```

Other platforms and installation methods are covered in the [APM installation guide](https://microsoft.github.io/apm/getting-started/installation/).

From the root of your application repository:

```sh
apm init --target claude,codex
apm install paucasanellas/agent-harness/packages/recommend#v0.1.1
```

If the project already has `apm.yml`, keep it and set `targets: [claude, codex]` if both agents are needed. Installing the recommendation package makes the `recommend-agent-tools` skill available. Start a new agent session and ask it to recommend APM tools for the project, or invoke the skill directly using `/recommend-agent-tools` in Claude Code or `$recommend-agent-tools` in Codex.

## Available packages

Combine the capabilities your project needs. Each package can be installed independently by using the path in the table after `paucasanellas/agent-harness/` with the release suffix `#v0.1.1`. APM supports composing sibling subdirectory packages, so the repository root contains documentation and each installable package has its own manifest under `packages/`.

| Package path | What it provides | When to use |
| --- | --- | --- |
| [`packages/recommend`](packages/recommend/apm.yml) | `recommend-agent-tools` skill | Discover and configure relevant tooling |
| [`packages/git`](packages/git/apm.yml) | `conventional-branch`, `git-commit`, branch naming instructions | General Git workflows |
| [`packages/nuxt`](packages/nuxt/apm.yml) | `nuxt` MCP server | Nuxt framework documentation |
| [`packages/nuxt-ui`](packages/nuxt-ui/apm.yml) | `nuxt-ui` MCP server | Projects using Nuxt UI |
| [`packages/browser`](packages/browser/apm.yml) | `chrome-devtools` skill and MCP server | Browser interaction, inspection and performance |
| [`packages/ui-design`](packages/ui-design/apm.yml) | `anti-ui-slop` skill | Designing, implementing or reviewing interfaces |
| [`packages/dependabot`](packages/dependabot/apm.yml) | `dependabot` skill | GitHub dependency maintenance |

### General Git project

```sh
apm install paucasanellas/agent-harness/packages/git#v0.1.1
apm compile
```

The Git package combines upstream conventional branch and commit skills with a shared rule for purpose-based branch names, such as `feat/search-filters`, `fix/session-expiry` and `chore/update-dependencies`. Compile the rule so both agents receive it. It supersedes the upstream skill's agent-specific branch prefixes.

### Nuxt with Nuxt UI

After the quick start, install the framework and component documentation tools:

```sh
apm install paucasanellas/agent-harness/packages/nuxt#v0.1.1 \
  paucasanellas/agent-harness/packages/nuxt-ui#v0.1.1
```

For interface design and browser verification, optionally add:

```sh
apm install paucasanellas/agent-harness/packages/ui-design#v0.1.1 \
  paucasanellas/agent-harness/packages/browser#v0.1.1
```

Review and approve the MCP server definitions as described below. The Nuxt and Nuxt UI servers are hosted HTTPS tools. The browser package uses a pinned Chrome DevTools MCP npm release, an isolated browser profile and disabled MCP usage statistics. It requires Node.js LTS, npm and Chrome. The UI design skill has optional commercial MCP functionality available from its upstream provider, which can be configured independently if desired.

### GitHub dependency maintenance

```sh
apm install paucasanellas/agent-harness/packages/dependabot#v0.1.1
```

The Dependabot skill helps configure `.github/dependabot.yml` and manage updates. Repository permissions and optional GitHub integrations are managed independently by the agent or GitHub CLI.

## Configure a project with `apm.yml`

The same installation can be expressed declaratively. Here is a small example for a Nuxt application:

```yaml
name: example-app
version: 0.1.1
targets: [claude, codex]
dependencies:
  apm:
    - paucasanellas/agent-harness/packages/recommend#v0.1.1
    - paucasanellas/agent-harness/packages/git#v0.1.1
    - paucasanellas/agent-harness/packages/nuxt#v0.1.1
```

Run `apm install` from the directory containing the manifest. See the [general](examples/general/apm.yml), [Nuxt](examples/nuxt/apm.yml) and [Nuxt UI](examples/nuxt-ui/apm.yml) examples for complete starter manifests. Replace their metadata and select the needed packages before using them in your project.

### Approve MCP servers

APM can park self-defined MCP servers supplied by dependencies until the consuming project approves them. After the first installation, list pending definitions and review the endpoint or command before approving the relevant package. For example, for the Nuxt package:

```sh
apm approve --pending
apm approve paucasanellas/agent-harness/packages/nuxt
apm install
```

Repeat the package-specific approval for `packages/nuxt-ui` and `packages/browser` when using them. APM records the approval in the project's `apm.yml`. An equivalent option is declaring a reviewed MCP server directly in the consumer's manifest. See [APM executable approvals](https://microsoft.github.io/apm/consumer/approve-executables/) for policy and pinned approval behavior.

### Where tools are deployed

| APM primitive | Claude Code | Codex |
| --- | --- | --- |
| Skills | `.claude/skills/` | `.agents/skills/` |
| MCP servers | `.mcp.json` | `.codex/config.toml` |
| Shared project instructions | `CLAUDE.md` imports `AGENTS.md` | `AGENTS.md` |
| Path-scoped instructions | `.claude/rules/` or compiled context | Compiled `AGENTS.md` context |
| Custom agents | `.claude/agents/` | `.codex/agents/` |
| Hooks | `.claude/settings.json` | `.codex/hooks.json` |

`apm install` deploys skills, MCP and the other supported runtime primitives. Use `apm compile` to render shared instructions into the root context files. If hand-authored `AGENTS.md` or `CLAUDE.md` already exist, retain the project's rules and integrate the shared branch naming rule manually where needed. Claude Code can import the shared rules with `@AGENTS.md`. APM preserves hand-authored root files by default. See [target compatibility](https://microsoft.github.io/apm/reference/targets-matrix/) and [compilation](https://microsoft.github.io/apm/reference/cli/compile/).

Restart the agent in the project root. Confirm skills appear in its skill list and check MCP connections with `/mcp` in Claude Code or `codex mcp list` in Codex. Approve trusted project configurations through the agent's own user interface when prompted.

### Reproduce and maintain the setup

```sh
apm install --frozen    # Replay an existing lockfile
apm audit --ci         # Verify locked content, drift and approvals
apm update             # Resolve permitted updates for dependencies
```

For a project with instructions, run `apm compile` after installing or changing them. Commit `apm.yml`, `apm.lock.yaml` and the deployable, non-secret configuration and generated files that the selected harnesses need to read. APM marks managed deployable files with `.gitattributes` when appropriate. Keep `apm_modules/` out of Git. Review runtime configuration before committing, since secret handling depends on the target. Store credentials outside source control.

Release tags in the toolkit are fixed references. To upgrade one package, change its release ref or use `apm install <package>#<new-version>`, review the diff, update the lockfile and approve changed executable definitions if required. To remove an installed package, use `apm uninstall <package>`.

### User-wide setup

The recommendation skill is also useful across projects:

```sh
apm install -g paucasanellas/agent-harness/packages/recommend#v0.1.1 --target claude,codex
```

APM stores the user manifest and lockfile under `~/.apm/` by default, deploying the skill to `~/.claude/skills/` and `~/.agents/skills/`. For globally installed packages with shared instructions, run `apm compile -g` as appropriate for the user's existing configuration. Keep framework-specific tools in the relevant projects for reproducibility. See [choose your harnesses](https://microsoft.github.io/apm/consumer/choose-harnesses/).

## Extend the toolkit

See [Authoring packages](docs/authoring.md) for original skills, external skills, personal or public MCP servers, agents, instructions and hooks. Packages can be tested locally and can be consumed from any APM project. See the [roadmap](docs/roadmap.md) for planned workflow additions.

## Sources and license

The original toolkit content is available under the [MIT license](LICENSE). Third-party skills and MCP implementations are fetched from their own repositories or distributions and remain subject to their own licenses and terms.

- [APM](https://microsoft.github.io/apm/)
- [Awesome Copilot](https://github.com/github/awesome-copilot) for the five upstream skills
- [Nuxt MCP](https://nuxt.com/docs/4.x/guide/ai/mcp) and [Nuxt UI MCP](https://ui.nuxt.com/docs/getting-started/ai/mcp)
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)
