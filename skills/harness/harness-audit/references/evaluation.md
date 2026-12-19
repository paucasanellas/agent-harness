# Validate changes

Match validation to the proposed change. Static correctness, agent behavior and cost are distinct outcomes. Prefer existing project checks and representative tasks; add a small isolated scenario only when it helps answer a specific question.

## Establish a baseline

- Record the current harness revision, target model/version, model effort, runtime version, task inputs, tool access and completion criteria.
- Use a small representative mix: a simple edit, a multi-file change, a workflow needing a skill or external tool (mocked or read-only), and an expected failure or interruption if relevant. For a custom application, use tasks drawn from its existing evals or actual workload.
- Avoid testing actions against production data or external systems when a simulation or fixture can exercise the requirement. Use a stable grader or deterministic acceptance criteria where possible.

## Compare

Run the baseline and proposed variant with equivalent conditions. Use fresh sessions when changes affect instructions loaded at startup, and verify that the intended files and model settings are active. Isolate changes when attributing an effect matters. Repeat a representative stochastic or noisy task when feasible.

Compare available signals:

- Completion, correctness, regression checks, appropriate tool selection and adherence to scope and policy.
- Task duration, model calls, tool calls and errors, retries, delegations, unfinished runs and compactions.
- Input, cached and output token usage, and actual cost where available. Account for all workers and judge costs consistently.

Minimum validation of factual or configuration edits includes checking the current source, syntax, links, effective scope and affected consumers. When modifying managed assets, validate the deployed copies. An audit can report a proposed test without running it. For requested optimization, run relevant local checks and controlled comparisons when possible.

## Decide and record

Keep changes that preserve required behavior and improve the intended outcome. Investigate failures before restoring broad instructions; a narrowly targeted correction may suffice. Keep unverified hypotheses distinguishable from measured results. Record actual metrics and limitations, including missing baseline runs, differences in model or tools and sample size. If meaningful comparison is unavailable, state that performance gains are unmeasured.

Rollback changes that regress required behavior and respect the user's quality, cost, latency and autonomy preferences when tradeoffs remain.

References: [Anthropic agent evals](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) and [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices).
