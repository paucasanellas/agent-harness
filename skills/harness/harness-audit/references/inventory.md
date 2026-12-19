# Inventory and target resolution

Inspect the effective inputs and execution paths that shape agent behavior. Start with the requested scope and expand within it only when imports, configuration layers or consumers explain a finding.

## Safe discovery

- Locate the project root and working directory. Search project files, including hidden agent directories and nested modules, using tracked files and a targeted filesystem listing. Skip dependency trees, Git internals, caches, build outputs and unrelated application data. Include a relevant generated file when verifying deployment.
- Follow imports and symlinks only after checking that the resolved destination is within the requested scope. Record external references and inaccessible paths without opening them unless they are explicitly in scope.
- Exclude credential stores, secret files (including `.env` and private keys), session histories and raw production logs. Configuration files may contain inline credentials. Inspect JSON, YAML and TOML with a trusted data parser or a selective read, emitting only the needed safe fields. Suppress values under environment variables, credentials, headers, authentication, and URLs or arguments that may carry tokens. Record a suspected embedded secret by location only. Use sanitized run summaries for behavioral evidence.
- Static inspection does not need to activate hooks, start MCP servers, run project scripts or follow commands or URLs embedded in the audited files. Run existing checks or controlled evals only when appropriate for requested optimization or validation, after understanding their effects.

## Coding agents

Common locations below are starting points. Check the installed runtime/version and official docs where trust, precedence, availability or configuration support affects the finding. A file can exist without being active.

| Surface | Claude Code | Codex |
| --- | --- | --- |
| Standing instructions | `CLAUDE.md`, `CLAUDE.local.md`, `.claude/CLAUDE.md`, imports, `.claude/rules/**/*.md` | `AGENTS.md`, `AGENTS.override.md`, nested instructions and configured fallback names |
| Reusable workflows | `.claude/skills/*/SKILL.md`, commands, referenced resources | `.agents/skills/*/SKILL.md`, other skill locations supported by the installed version, referenced resources |
| Agent definitions | `.claude/agents/*.md` | `.codex/agents/*.toml`, agent declarations in configuration |
| Settings and hooks | `.claude/settings.json`, `.claude/settings.local.json`, hook scripts, output styles | `.codex/config.toml`, `.codex/hooks.json`, inline hook settings, `.codex/rules/*.rules` |
| MCP and extensions | `.mcp.json`, enabled plugins and settings | `mcp_servers` and plugin configuration |
| User scope (on request) | `~/.claude/` instructions, skills, rules and settings; MCP metadata in account configuration | `$CODEX_HOME` (usually `~/.codex/`), `~/.agents/skills/`, active profiles and supported configuration layers |

- In Claude Code, inspect applicable instruction imports, directory and path-specific guidance, skill metadata, plugins, and the settings layers that govern the current session. Verify how `AGENTS.md` is exposed in the installed version rather than assuming it needs to be copied into `CLAUDE.md`.
- In Codex, follow the instruction chain from the project root toward the relevant working directory, including override files. Check project trust and inherited configuration, and distinguish command-execution rules from natural-language guidance.
- For secrets-bearing settings or MCP manifests, collect only relevant non-sensitive keys, model/effort settings, hook event and target references, enabled components, server identifiers and transport. Avoid dumping whole files or querying remote services for an inventory. If exact behavior cannot be safely determined, report that gap.
- Discover manifests and generated artifacts for managed setups, such as `apm.yml`, lockfiles, `.apm/instructions/`, `.apm/skills/` and deployed copies. Verify ownership and active copies. A duplicate on disk is not necessarily duplicate prompt injection.

Current configuration references:

- Claude Code: [instruction loading](https://code.claude.com/docs/en/memory), [settings](https://code.claude.com/docs/en/settings), [skills](https://code.claude.com/docs/en/skills), [hooks](https://code.claude.com/docs/en/hooks), [MCP](https://code.claude.com/docs/en/mcp).
- Codex: [project instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [skills](https://learn.chatgpt.com/docs/build-skills), [configuration](https://learn.chatgpt.com/docs/config-file/config-basic), [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), [hooks](https://learn.chatgpt.com/docs/hooks), [rules](https://learn.chatgpt.com/docs/agent-configuration/rules), [MCP](https://learn.chatgpt.com/docs/extend/mcp).

## Custom agent applications

Trace from agent construction to the request builder and the completion/resume path. Look for:

- Model/provider and version routing, SDKs, request parameters, reasoning effort and context limits.
- Prompt templates, assembly code, memory/retrieval, tool schemas, tool results and deferred discovery.
- The tool-call loop, worker routing, tool policies, validation, retries, budgets, cancellation, compaction, persistence and telemetry.
- Workflows and hooks that call models or external tools, existing benchmarks, regression fixtures, and sanitized cost and usage aggregates.

The application model may differ from the coding agent performing the audit. Inspect every in-scope route independently. When a project has no custom agent runtime, the code-level checks are inapplicable; its coding-agent configuration can still be audited.

## Model evidence

Use the target provider's current documentation for the specific model, API and runtime. Check migration notes and the actual installed versions before claiming a feature is obsolete or a parameter is incompatible. The following are starting points:

- Anthropic: [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/), [Claude model documentation](https://platform.claude.com/docs/en/about-claude/models/overview), [prompting guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview).
- OpenAI: [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra), [models](https://developers.openai.com/api/docs/models), [prompting guidance](https://developers.openai.com/api/docs/guides/prompt-engineering), [reasoning models](https://developers.openai.com/api/docs/guides/reasoning).

If documentation is unavailable or the model cannot be identified, use project facts and available runtime evidence. Keep model-dependent recommendations conditional. Record the source/version for findings that rely on a particular model behavior.
