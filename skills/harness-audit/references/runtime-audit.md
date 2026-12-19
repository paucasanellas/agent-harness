# Runtime and integration checks

Inspect both the configuration exposed by coding agents and the execution code of an application's own agent, where applicable. When an issue could affect permissions, user data or external systems, preserve the enforced controls and flag changes that require owner judgment.

## Coding-agent extensions and custom workflows

| Candidate | Evidence and possible action |
| --- | --- |
| Duplicate or excessive extensions | Compare configured, enabled and effectively exposed skills, MCP servers, hooks and plugins. Detect duplicate tool surfaces or overlapping workflows that add context, calls or selection ambiguity. Confirm usage and ownership before proposing consolidated or disabled components. Retain specialized tools that provide needed access or enforce an interface boundary. |
| Hook repetition and scope | Trace lifecycle triggers, matchers and their effects. A lint, review or context-injection hook that fires after every file/tool action may duplicate work. Consider narrower triggers, batching or shorter payloads. Keep required validation, security and policy hooks; preserve their failure semantics. |
| Mandatory delegation | Identify hardwired delegates, overlapping specialist work, redundant handoffs and workers whose inputs rarely require autonomous reasoning. Measure the extra work; consider allowing a single model to choose when delegation is useful. Preserve required isolation, independent judgment, specialized access and beneficial parallelism. |
| Model and effort mismatches | Compare configured models and reasoning settings with the actual task mix. Check current support for model IDs and settings. Benchmark alternatives for supported but potentially inefficient choices; fix confirmed incompatible settings according to the provider's docs. |
| Configuration or deployment drift | Compare source manifests, locks, generated copies and effective layers. Diagnose stale instructions, unsupported keys and redundant definitions. Fix the source and use the owning tool's regeneration workflow when authorized. Preserve dependency requirements and user overrides. |
| Poor feedback | Check whether failures and incomplete work are observable by the agent. Give it actionable errors and clear completion conditions, without duplicating long logs or encouraging endless retries. |

## Custom agent loops

| Candidate | Evidence and possible action |
| --- | --- |
| Fixed orchestration | Multiple model calls perform tasks with deterministic inputs and outputs, or reviews repeat on unchanged work. Replace deterministic computation with code where behavior is equivalent; retain required checks and adaptive decisions. Test a simpler loop when the benefit is uncertain. |
| Overlapping or overly specialized tools | A tool collection prescribes redundant steps or exposes multiple interfaces for identical operations. Consider a smaller, clearer interface with explicit input, output and error contracts. Use bounded tools where authority, side effects or domain validation call for them. |
| Bloated inputs and tool results | Repeated large payloads, irrelevant retrieval, duplicated context, unbounded logs or eager loading of every tool schema consume context. Use task-relevant retrieval, referenced resources, pagination or concise structured results while preserving information the model needs for correctness. |
| History rewriting and cache churn | Identify dynamic changes to stable prompts, tool lists and prior messages and compare with the provider's current rules for caching, conversation state and retained reasoning. Consider a stable prefix and supported state/compaction mechanisms. Verify the effect on each model/API rather than generalizing another provider's behavior. |
| Mis-sized resource controls | Trace ceilings on iterations, output, context, reasoning, time, cost and concurrency and where the model sees them. Look for premature exits, hidden limits, or redundant reminders. Choose changes using actual workload distributions and explicit user limits; preserve enforced backstops and expose meaningful remaining budgets where supported. |
| Context resets and compaction | Check what causes context to be trimmed or reset and whether user intent, decisions, tool state and unfinished work survive. Avoid unnecessary resets and repeated history reconstruction. Verify against long-running tasks. |
| Retries and recovery | Identify retry-on-any-error, repeated tool calls with unchanged inputs, silent failures, and completed steps repeated on resume. Return specific errors; preserve idempotency, external side-effect boundaries and a continuation route. Use bounded retries appropriate to the failure. |
| Missing observability or unresolved stops | Look for legitimate unfinished runs where the system records success or has no way to continue. Consider completion status, recoverable failure reporting and resumable state. For unattended agents, a structured way to report environmental blockers can reveal integration failures. |
| Prompt-only enforcement | Identify critical actions that trust the model despite existing authorization, data exposure or validation requirements. Recommend enforcement at the relevant tool or execution boundary. Preserve existing controls while that work is evaluated. |

Treat impact and confidence separately. A configuration that looks expensive may be justified by quality or reliability data. A confirmed duplicate call is stronger evidence than a speculative model behavior. Budget, reasoning-effort and concurrency values need representative measurements unless the current value is demonstrably invalid.

## Sources

- [Anthropic harness-audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/harness-audit.md)
- [Anthropic Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [OpenAI Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform)
