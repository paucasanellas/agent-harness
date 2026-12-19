---
name: harness-documentation
description: Organize, write and maintain a project's agent-facing documentation (CLAUDE.md or AGENTS.md, docs/, README and decision records), deciding what is always loaded and what is read on demand. Use when creating or reorganizing docs/ or the agent instructions, writing or editing a document, recording a technical decision, or finishing a change that may leave documentation out of date.
---

# Harness documentation

Keep the rules an agent needs in small, single-purpose documents, load only what almost every task needs, and update them in the same change as the behavior they describe. A project's own documentation conventions take precedence over these defaults.

## Structure

| Element | Rule |
| --- | --- |
| Instructions entry file | `CLAUDE.md` for Claude Code, `AGENTS.md` when instructions are shared with other agents (`CLAUDE.md` then imports `@AGENTS.md`). It holds a one-line introduction, the always-loaded documents and the on-demand table. No rules of its own. |
| `docs/<concept>.md` | One file per concept, flat. File names in English, lowercase and hyphenated (`nuxt-ui.md`); content in the language the project specifies. |
| `docs/decisions.md` | The single technical decision record. |
| `README.md` | Human-facing introduction: requirements, installation and basic commands. |
| Identifiers | Commands, paths, fields, labels, branches and APIs keep their exact spelling in any language. |

In a monorepo, rules that apply only inside one package go in `docs/<package>-<concept>.md`. Add an entry file inside the package only when those rules must load automatically while working there.

## Always loaded or on demand

| Type | When | How |
| --- | --- | --- |
| Always loaded | Rules that affect almost any task: agent behavior, workflow, product, stack, scripts, design system. | `@docs/<concept>.md` in `CLAUDE.md`. Runtimes without imports, such as Codex with `AGENTS.md`, need the content inline or a short summary plus a link. |
| On demand | Rules for one kind of task: components, deployment, SEO… | A row in the entry file's table, never an import. |

- Keep always-loaded documents short. Move any part that applies to one kind of task into an on-demand document.
- The "When to read it" column describes the task that triggers the read, not the content, so the agent recognizes the moment. Before starting a task, read the documents whose trigger matches.

Entry file template:

```md
# <Project>

<One line: what it is and what it is built with>. Rules live in `docs/`; this file only links them.

## Always loaded

@docs/prompt.md
@docs/workflow.md

## On demand

Before starting a task, read the documents whose "When to read it" matches it.

| Document | Contents | When to read it |
| --- | --- | --- |
| [decisions.md](docs/decisions.md) | Technical decisions with their reasons and consequences. | Before changing something that looks deliberate, and when making a new technical decision. |
```

Common documents, created only when needed: `prompt.md` (agent behavior, takes precedence), `workflow.md` (Git, GitHub and board specifics), `product.md`, `stack.md`, `scripts.md`, `design.md` (always loaded); `infrastructure.md`, `decisions.md` (on demand).

## Writing

- Clear, precise and brief. No repetition or obvious explanations.
- Lists for steps and rules, tables for options and mappings, short paragraphs only for context.
- Imperative and verifiable: what to do, when and how to check it.
- Minimal examples with real paths and commands, without secrets or personal data.
- Document existing behavior. Mark what does not exist yet as **Pending** or **Proposal**, apart from current rules.
- One source per rule; other documents link to it.
- When a skill covers a rule (for example `git-commit`), reference the skill and document only the project-specific differences.
- No document per task, and no conversation log in the documentation.

## Decisions

`docs/decisions.md` records why; the resulting rule lives in its concept's document.

- Append entries with the next number. Never reorder or delete them.
- When a decision is replaced, mark it **Superseded by D-XXX** and add the new one.
- Keep the index at the top of the file current.

```md
## D-XXX · Short title

- **Date:** YYYY-MM-DD
- **Status:** Current | Superseded by D-XXX
- **Decision:** what was decided.
- **Reason:** why, and which alternatives were discarded.
- **Consequences:** what it implies and which document holds the rule.
```

Write the labels in the language of the rest of the documentation.

## When to update

Update the documentation in the same change that motivates it.

| Change | Update |
| --- | --- |
| Installation, requirements or basic commands | `README.md` and `scripts.md`. |
| New or changed package script | `scripts.md`. |
| Dependency, module or framework configuration | `stack.md`. |
| Deployment, environment variables, CI or external services | `infrastructure.md`, and `.env.example` when relevant. |
| Git, GitHub, issue or board process | `workflow.md` and the affected `.github/` templates. |
| Scope or business rules | `product.md`. |
| Relevant technical decision | A new entry in `decisions.md`, and the concept's document if a rule changes. |
| A new concept that deserves its own document | Create `docs/<concept>.md` and add it to the entry file as an import or a table row. |
| Internal change with no effect on use or maintenance | Nothing. |

If the project lacks the document a row names, use the closest one or propose creating it rather than inventing a parallel structure.

## Review before handing off

1. Paths, commands and examples match the repository.
2. Relative links resolve, Markdown is valid and file names are in English.
3. No stale content and no rule duplicated across documents.
4. The entry file reflects every document created, renamed or removed, and contains no rules of its own.
5. Tell the user what could not be verified.
