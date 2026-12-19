# Roadmap

## GitHub Projects workflow

A future optional `github-projects` package could establish a consistent way for agents to work with issues across GitHub repositories and Projects.

The proposed primitives are a skill for issue triage, planning and updates, plus configurable workflow instructions for the fields and transitions a project uses. GitHub CLI or GitHub MCP may provide runtime access depending on available permissions.

Topics to define before authoring the skill:

- Issue requirements and acceptance criteria for features, bugs and maintenance.
- Status definitions, for example Backlog, Ready, In Progress, In Review and Done, including when to transition an item.
- Priority definitions, from urgent work through lower-priority improvements.
- Relative difficulty estimates using XS, S, M, L and XL, with guidance on splitting larger work.
- Issue selection, dependencies, blockers and priority ordering.
- Linking branches and pull requests with their corresponding issues.
- Project-specific field mapping and permissions for reading or updating project items.

Field names, values, transitions and authorization should remain configurable by each project. Establish the workflow contract before distributing the skill.
