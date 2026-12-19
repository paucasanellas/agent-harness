---
name: github-pull-requests
description: Write, open and merge GitHub pull requests with a clear title and body, a closing link to the issue and squash merges. Use when opening a pull request, writing or updating its description, marking it ready for review, or merging it.
---

# GitHub pull requests

Write pull requests for the person who reviews them. Follow any project convention for language, template or merge method; it takes precedence over these defaults.

## Rules

- Never force-push to the default branch or rewrite history that someone else has already pulled.
- Write the title and body in the language the project specifies for pull requests. Without a convention, use the language of the repository's documentation. Branch names and commit messages keep their own conventions.
- Open a pull request that is still changing as a draft (`--draft`), and mark it ready only when it can be reviewed.

## Title

A concrete statement of what the pull request does, in the present tense and without a type prefix:

```
✓  Clear the session cookie on logout
✓  Add OAuth login
✗  fix(auth): clear the session cookie      ← that is the commit subject
✗  Misc fixes
```

## Body

Use the repository's `.github/pull_request_template.md` when it exists. Otherwise use these sections, removing any that add nothing:

```md
## What
One or two sentences about the change.

## Why
The reason it is needed. With an issue, usually a summary of it.

## How to test
Concrete steps to verify it, not "test the login".

Closes #38
```

"How to test" saves the reviewer the most time.

## Linking the issue

Put `Closes #38` in the pull request body, not only in the branch name: it closes the issue when the pull request merges into the default branch, and the project's board workflow then moves the card to its done state. `fix`/`fixes`/`fixed` and `resolve`/`resolves`/`resolved` work the same way. `Refs #38` links without closing. The board itself is covered by the `github-projects` skill.

## Commands

```sh
gh pr create --title "…" --body "$(cat <<'BODY'
## What
…

Closes #38
BODY
)"
gh pr ready <number>
gh pr checks <number> --watch
gh pr diff <number>
gh pr merge <number> --squash --subject "<type>(<scope>): <subject> (#<number>)"
```

## Merge

- Merge only when the project's required checks pass on the latest commit and the user has asked for it.
- Squash by default: the pull request is one logical change and enters the default branch as one commit.
- With several commits, GitHub proposes the pull request title as the squash subject. Pass `--subject` so it follows the repository's commit convention (see the `git-commit` skill), even when the title uses another language or style.
- Use `--rebase` only when every commit on the branch is atomic and deserves its own place in history.
