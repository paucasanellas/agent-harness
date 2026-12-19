# Prompt and instruction checks

Review instructions in the combinations that can actually reach the model. The same text may be useful for one task or model and costly for another. Use the patterns to investigate specific evidence; the presence of a word or long file alone establishes no defect.

## Behavior and context

| Candidate | What to establish | Possible improvement |
| --- | --- | --- |
| Repeated quality checks | A model is repeatedly asked to verify an identical state, run irrelevant checks, or request intermediate reviews; compare with the actual completion criteria and target behavior. | Keep the relevant final check and targeted validation after meaningful changes. Remove duplicated prompts or unnecessary work. |
| Scripted reasoning or excessive process | A procedure fixes the agent's approach where several equivalent approaches work, or prescribes planning for trivial changes. Check whether the sequence is needed for correctness or is part of the user's workflow. | Express the objective, scope and success conditions. Retain ordered steps where order matters. |
| Emphasis and persistence boilerplate | Repeated commands to think harder, never stop, or always take a named action have no specific failure or authorized workflow behind them. | Calibrate reasoning effort when supported. Give concrete guidance for actual stopping failures, acceptable retries and completion. |
| Trigger or tool forcing | A rule mandates a skill, tool or agent for all vaguely related tasks. Check the actual capability and when it is needed. | Make the trigger specific; give alternatives where equivalent. |
| Universal pre-reading | Standing instructions demand large documents, entire repo maps or every skill before all tasks, even narrow changes. | Point to the relevant document or skill when a particular decision calls for it. |
| Overly broad skill metadata | Skill descriptions overlap, overstate applicability or routinely choose an irrelevant workflow. | Use a concise, task-specific description. Move conditional knowledge and examples to discoverable references. |
| Duplicate or misplaced guidance | The same rule loads through multiple instruction chains or a project imports guidance irrelevant to most tasks. | Use a shared canonical source, a scoped rule or an on-demand skill, respecting both runtimes' loading semantics. |
| Stale facts and contradictions | Paths, commands, framework versions, architecture claims, or simultaneously active rules disagree with the current repo or one another. | Correct them against code, current docs and user decisions. Flag unresolved policy conflicts instead of guessing. |
| Excessive output restrictions | Response-size or exact formatting prescriptions conflict with delivering the needed result, or duplicate schema validation. | Request a usable deliverable. Use a real schema when the downstream consumer requires it. |
| Missing non-obvious information | Recurring failures show that the model lacks a project convention, tool contract, test command, scope boundary or known runtime behavior. | Add focused guidance in the layer where it is needed, with a specific trigger or completion criterion. |

Inspect skill descriptions and entrypoints before reading all supporting files. Review referenced material when an actual workflow or claim depends on it. Examples meant to teach a pattern are not necessarily active instructions.

## What has continuing value

Evaluate the cost of removing and of following a rule. Preserve the repository's architectural decisions, developer preferences, business invariants, fragile workflows, expected deliverables and commands agents cannot infer reliably. Preserve authorization gates, destructive-operation restrictions and security checks, even when they take additional time. Check whether any parser, generator, test or tool relies on exact prompt wording.

For review/test instructions, establish what failures the check catches, what triggers it and whether a previous check covered the same inputs. A final test appropriate to the change, a security review or an explicit quality gate may be important even for the strongest model. Keep useful, specific instructions to finish the workflow when evidence shows premature handoff.

Model guidance can conflict across generations. Anthropic documents simplification opportunities for newer Claude models and OpenAI describes similar changes for newer Codex models, including skill routing and context use. Neither establishes that every existing model or every project benefits from an identical deletion. Prefer targeted edits or evaluate variants when the same file serves multiple models.

## Sources

- [Anthropic prompt-audit](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/prompt-audit.md)
- [Anthropic Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
- [OpenAI Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)
