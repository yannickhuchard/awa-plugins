# AWA plugins

The [Agentic Workflow Architecture](https://github.com/yannickhuchard/agentic-workflow-architecture) (AWA) plugin for Claude, published from this repository. AWA is an open specification for business workflows in which AI agents, people, robots and applications work together, with customer journeys on top.

| Folder | For | What |
|---|---|---|
| [`claude/`](claude) | Claude Code, Claude Cowork, claude.ai | The plugin `agentic-workflow-architecture`: the hosted AWA MCP server (12 read-only tools), the AWA skill and eight commands |

Install it in Claude Code:

```
/plugin marketplace add yannickhuchard/awa-plugins
/plugin install agentic-workflow-architecture@agentic-workflow-architecture-plugins
```

The plugin connects to the hosted server `https://agentic-workflow-architecture.web.app/mcp`. Everything it runs is a simulation, and nothing is stored: [`claude/README.md`](claude/README.md) says what is sent and what is recorded, and the [privacy notice](https://agentic-workflow-architecture.web.app/privacy) gives the details.

The plugins for Cursor, Gemini CLI, Mistral Vibe, Codex and ChatGPT, the MCP server's source and the specification are in the [main repository](https://github.com/yannickhuchard/agentic-workflow-architecture). The skill's reference files here are copies of the ones there.

Licensed under Apache-2.0.
