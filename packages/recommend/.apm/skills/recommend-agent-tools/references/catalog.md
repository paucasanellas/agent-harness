# Tool catalog

All package references below are from the same release of [agent-harness](https://github.com/paucasanellas/agent-harness). The examples use `v0.1.1`.

| Capability | APM package | Recommend when | Prerequisites |
| --- | --- | --- | --- |
| Agent tooling recommendations | `paucasanellas/agent-harness/packages/recommend#v0.1.1` | The user wants to discover or manage agent tools | APM |
| Git workflow | `paucasanellas/agent-harness/packages/git#v0.1.1` | Branches or conventional commits are part of the workflow | Git; `apm compile` for shared naming instructions |
| Nuxt framework docs | `paucasanellas/agent-harness/packages/nuxt#v0.1.1` | A project depends on `nuxt` or uses Nuxt configuration | Remote HTTPS access; APM MCP approval |
| Nuxt UI docs | `paucasanellas/agent-harness/packages/nuxt-ui#v0.1.1` | `@nuxt/ui` is present or the user requests it | Remote HTTPS access; APM MCP approval |
| Browser inspection | `paucasanellas/agent-harness/packages/browser#v0.1.1` | UI debugging, interaction, screenshots or performance inspection is needed | Node.js LTS, npm, Chrome, APM MCP approval |
| UI design | `paucasanellas/agent-harness/packages/ui-design#v0.1.1` | An interface is being designed, refined or reviewed | Optional network access for public design references |
| Dependabot | `paucasanellas/agent-harness/packages/dependabot#v0.1.1` | GitHub dependency updates or Dependabot configuration are in scope | GitHub repository access for remote actions |

## Composition examples

- General Git project: recommendation skill and Git workflow.
- Nuxt service: general Git project plus the Nuxt MCP server.
- Nuxt UI application: general Git project plus Nuxt, Nuxt UI, browser, and UI design as needed.
- GitHub repository maintenance: add Dependabot when dependency updates are in scope.

APM can also install individual upstream skills by subdirectory. A repository that already uses a particular capability can keep its existing configuration rather than adding a second copy.

For custom MCP servers arriving from these packages, APM may withhold deployment until the consuming project approves the definitions. Review `apm approve --pending`, then use `apm approve <package-ref>` for the chosen package and rerun `apm install`. Check the generated MCP config and the host's connection status.

## Upstream sources

- [Conventional Branch](https://github.com/github/awesome-copilot/tree/main/skills/conventional-branch)
- [Git Commit](https://github.com/github/awesome-copilot/tree/main/skills/git-commit)
- [Nuxt MCP](https://nuxt.com/docs/4.x/guide/ai/mcp)
- [Nuxt UI MCP](https://ui.nuxt.com/docs/getting-started/ai/mcp)
- [Chrome DevTools skill](https://github.com/github/awesome-copilot/tree/main/skills/chrome-devtools) and [MCP server](https://github.com/ChromeDevTools/chrome-devtools-mcp)
- [Anti UI Slop](https://github.com/github/awesome-copilot/tree/main/skills/anti-ui-slop)
- [Dependabot](https://github.com/github/awesome-copilot/tree/main/skills/dependabot)
- [APM documentation](https://microsoft.github.io/apm/)
