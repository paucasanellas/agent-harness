---
name: harness-setup
description: Configure Claude Code and Codex for a repository using APM. Use when setting up a project harness, choosing or installing relevant agent skills and MCP servers, or adding shared project instructions.
---

# Harness setup

Configure a project's agent tooling according to its actual stack, workflows and existing conventions. Keep the project's APM manifest, lockfile and relevant agent instructions as the shared record of its setup.

## 1. Inspect and choose

- Identify the project root and the intended runtimes. Inspect application manifests, scripts, Git hosting, existing `apm.yml` and lockfile, agent instructions, and installed skill and MCP configurations. Read only the necessary configuration fields, avoiding credentials and secret values.
- Read the [recommended tool catalog](references/tools.md). Select capabilities that match the project and the user's request. Check whether an existing capability covers the need in each intended runtime. For a Nuxt project, check whether `@nuxt/ui` is actually present before selecting its MCP. Use browser tooling when interaction, debugging or visual verification is part of the workflow.
- If a requested capability is missing from the catalog, check the current official source for a suitable skill or MCP server. Explain why each addition fits and any runtime prerequisites. For a recommendation-only request, return the proposed changes without editing the project. For a setup request, apply the relevant changes.

## 2. Configure APM in the project

Check `apm --version`. Use the [official installation guide](https://microsoft.github.io/apm/getting-started/installation/) if APM is missing. This workflow uses APM 1.0 or later.

In a project without an APM manifest, initialize it:

```sh
apm init --yes --target claude,codex
```

Honor a different runtime selection when the user requests one. For an existing manifest, preserve its name, dependencies, explicit targets and settings, adding the requested runtimes when needed. Work at project scope for framework- or workflow-specific tooling so other developers can reproduce the setup.

Add the selected external skills directly to `dependencies.apm` using their upstream repository or skill paths. Use the latest available upstream revision for new skills, leaving APM to resolve and lock it. Add MCP servers directly to `dependencies.mcp` using the catalog's definitions or the provider's official registry identifier. For an executable package such as `chrome-devtools-mcp`, resolve its current distribution version at setup time and record that version in the project's command arguments. A hosted MCP service controls its own version.

Preserve unrelated configuration and existing dependency pins. Only update already-installed tools when the user requests an update. If a capability is already configured outside APM, reuse it in that runtime and configure it only for the missing runtimes. Use per-dependency `targets` in the manifest when a package or MCP server is needed in only one runtime (for example `targets: [codex]`). Preserve differently configured native entries with the same name unless the user requests a deliberate migration; review the existing definition before replacing it with an equivalent APM-managed entry. For a requested migration from an older toolkit package, replace its reference only after mapping its capabilities and retaining any necessary instructions.

Run `apm install`. Review any warnings or pending executable definitions and use the project's approval workflow where applicable. Keep tokens and other credentials in the runtime's supported authentication or secret configuration. APM configures MCP clients; the client may also require trust or sign-in.

For APM commands and dependency formats, see [Install packages](https://microsoft.github.io/apm/consumer/install-packages/), [MCP configuration](https://microsoft.github.io/apm/consumer/install-mcp-servers/) and [Executable approvals](https://microsoft.github.io/apm/consumer/approve-executables/).

## 3. Maintain project instructions

Use `AGENTS.md` for concise shared instructions, covering only facts and conventions that improve work in this repository. Derive development, test and build commands from its actual scripts and identify relevant architecture or workflow requirements. Preserve existing instructions, directory-specific rules and user constraints.

For Claude Code, use the existing `CLAUDE.md` import structure. If a shared `AGENTS.md` is not already imported, add `@AGENTS.md` when appropriate while retaining existing Claude-specific content. When APM owns generated instruction files or sections, edit the canonical `.apm/instructions/` sources and run `apm compile` to render them for the chosen targets. Edit hand-authored instruction files directly, including in projects that use APM for other tools. Verify that the new instructions are actually present in the context each runtime loads. APM's [compile reference](https://microsoft.github.io/apm/reference/cli/compile/) explains the supported layouts and treatment of hand-authored files.

When configuring the Git skills, retain the project's established branch and commit conventions and make clear that project naming rules take precedence over agent-specific prefixes in the upstream skill. If no convention is established for a particular decision, use the following shared defaults:

- Create branch names such as `feat/search-filters`, `fix/session-expiry` and `chore/update-dependencies`. Keep names lowercase and hyphen-separated, using purpose-based prefixes and excluding agent or vendor names.
- Use Conventional Commits for commit messages, such as `feat(search): add filters`, subject to any more specific project convention.

## 4. Verify and hand off

- Verify the relevant deployed skills and MCP configuration where each selected runtime reads them. For the standard project layout, Claude Code uses `.claude/skills/` and `.mcp.json`; Codex uses `.agents/skills/` and `.codex/config.toml`.
- Run `apm audit --ci` and resolve actionable installation or lockfile issues. Use `apm install --frozen` to check reproducibility when applicable. Compile instructions first if APM manages them.
- Review the diff for preserved existing content and accidental inclusion of credentials. Keep `apm.yml`, `apm.lock.yaml`, instructions and relevant non-secret generated runtime files in the project; exclude `apm_modules/` from source control.
- Summarize installed or reused tools, the relevant instruction changes, the verification performed and any client approval or connection checks still needed. An MCP configuration file alone does not establish a working connection.
