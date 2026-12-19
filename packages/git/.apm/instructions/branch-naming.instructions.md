---
description: Use purpose-based Git branch naming across agent runtimes.
applyTo: "**"
---

When creating a Git branch, use a purpose prefix such as `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `hotfix/` or `release/`, followed by a lowercase, hyphen-separated description. Preserve the repository's established purpose-based naming convention if it is more specific.

Use the purpose of the change to choose the prefix. This rule takes precedence over the agent-specific prefixes suggested by the upstream `conventional-branch` skill. Keep agent and vendor names out of Git branch names. Examples: `feat/search-filters`, `fix/session-expiry`, `chore/update-dependencies`.
