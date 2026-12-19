---
name: github-projects
description: Manage GitHub issues and GitHub Projects (v2) boards, including how to resolve which board a repository uses. Use when creating or triaging an issue, starting or finishing a task on the board, or moving a card between statuses.
---

# GitHub issues and projects

Resolve the project's board before touching it, write issues someone else can pick up, and keep the board truthful. Project conventions for language, statuses and fields take precedence over these defaults.

## Resolve the board

Resolve the board in this order before using any `gh project` command.

### 1. A declared board

A project declares its board in a `## GitHub Project` block in its agent instructions: `CLAUDE.md` or `AGENTS.md` at the root, or a document they import or link (often `docs/workflow.md`). The first block found wins over any detection:

```md
## GitHub Project
- Board: <project number>
- Owner: <owner login>
```

`Board` is the number for `gh project` commands and `Owner` the value for `--owner`. `- Board: none` means the repository has no board: work only with issues and skip the API call.

### 2. Detect the linked project

Without a declared block, look up the projects linked to the repository:

```sh
gh api graphql -f query='
  query($owner: String!, $name: String!) {
    repository(owner: $owner, name: $name) {
      projectsV2(first: 10) { nodes { number title } }
    }
  }' -f owner="$(gh repo view --json owner --jq .owner.login)" \
     -f name="$(gh repo view --json name --jq .name)"
```

- One node: that is the board; use its `number`.
- No nodes: there is no board. Say so once and continue with `gh issue`.
- Several nodes: mention the ambiguity and continue with issues only, unless a declared block resolves it.

## Write an issue

Use the repository's issue templates in `.github/ISSUE_TEMPLATE/` when they exist, and the language the project specifies for issues. Every issue states:

- **What happens now:** for a bug, the steps to reproduce and what actually happened; for a feature, the situation that makes it necessary.
- **What should happen instead.**
- **How to know it is done:** the acceptance criteria. An issue nobody can declare finished is not ready to be picked up.

Title it as a concrete imperative, not a topic: `Clear the session cookie on logout`, not `login problems`. A typo fix does not need the full structure.

## Statuses

Use the statuses the project defines. Without its own, use:

- **Todo:** accepted, understood, not started. Work without acceptance criteria stays as an unassigned issue.
- **In Progress:** being worked on now. Move it when work actually starts, not when it is planned, and keep at most one card per person here.
- **Done:** merged or otherwise resolved. The board's built-in workflow moves it when a pull request with `Closes #N` merges; see the `github-pull-requests` skill. If it does not move, the closing keyword was missing or the issue was not on the board.

## Commands

```sh
gh issue create --title "…" --body "…" --label <label>
gh issue view <number>
gh issue edit <number> --add-assignee "@me" --add-label <label>
gh project item-add <board> --owner <owner> --url <issue-url>
gh project item-list <board> --owner <owner> --limit 200
gh project field-list <board> --owner <owner> --limit 100
```

## Change a field

`gh project item-edit` needs opaque node IDs. One field per call:

```sh
project_id=$(gh project view <board> --owner <owner> --format json --jq '.id')
field_id=$(gh project field-list <board> --owner <owner> --format json --limit 100 \
  --jq '.fields[] | select(.name == "Status") | .id')
option_id=$(gh project field-list <board> --owner <owner> --format json --limit 100 \
  --jq '.fields[] | select(.name == "Status") | .options[] | select(.name == "In Progress") | .id')
item_id=$(gh project item-list <board> --owner <owner> --format json --limit 200 \
  --jq '.items[] | select(.content.number == 38) | .id')
gh project item-edit --project-id "$project_id" --id "$item_id" \
  --field-id "$field_id" --single-select-option-id "$option_id"
```

## Common failures

- **Missing `project` scope.** `gh project` commands fail on permissions without it. Check with `gh auth status`; the user grants it with `gh auth refresh -s project`.
- **Silent truncation.** `item-list` and `field-list` return 30 entries by default. Pass `--limit` before concluding that a card or field is missing.
- **Transient GraphQL errors.** "Something went wrong while executing your query" is usually temporary: retry once before reporting it.
