# AWA for Claude

[Agentic Workflow Architecture](https://github.com/yannickhuchard/agentic-workflow-architecture) (AWA) is an open specification for business workflows in which AI agents, people, robots and applications work side by side, with customer journeys on top. This plugin lets Claude write AWA documents, check them, draw them and run them in simulation, so you can see the path a workflow takes, the decisions it makes and how customers move through a journey, without calling any real system.

It works in Claude Code, Claude Cowork and claude.ai. It contains:

- the remote MCP server `https://agentic-workflow-architecture.web.app/mcp`, with 12 read-only tools: `get_started` (where to start: the steps toward a goal, starter documents and fresh ids, what is left and when it is finished), `validate_document`, `show_workflow`, `simulate_workflow`, `show_journeys`, `simulate_journey`, `load_claims_example`, `show_dashboard`, `show_film`, `show_map`, `make_dossier` and `plan_illustrations`;
- the `agentic-workflow-architecture` skill, which teaches Claude the document model, the rules that keep documents valid and how to use the tools;
- nine commands: `/agentic-workflow-architecture:start [description]` models a journey of yours step by step, `/agentic-workflow-architecture:present [audience]` summarises and promotes it, `/agentic-workflow-architecture:handover` writes its files with an `index.html`, `/agentic-workflow-architecture:next` says what is left to do and when the journey is finished, `/agentic-workflow-architecture:validate <file>`, `/agentic-workflow-architecture:show <workflow>`, `/agentic-workflow-architecture:simulate <workflow> [outputs]`, `/agentic-workflow-architecture:example` and `/agentic-workflow-architecture:film [record] [customer]`, which plays a journey as a film and explains how to record it as an MP4 on your computer with the AWA repository's recorder.

## Install

In Claude Code:

```
/plugin marketplace add yannickhuchard/awa-plugins
/plugin install agentic-workflow-architecture@agentic-workflow-architecture-plugins
```

Then run `/agentic-workflow-architecture:start` to model a journey of yours, `/agentic-workflow-architecture:example` to see the bundled example, or ask, for example, "Validate refund-request.awa.json and simulate it". On claude.ai or Claude Desktop without the plugin, add a custom connector with the address `https://agentic-workflow-architecture.web.app/mcp`. No account, sign-in or key is needed. If Claude does not know `get_started`, or lists fewer than 12 tools, the connector keeps the list it read when it was added: remove it and add it again with the same address, then open a new conversation.

## What the plugin connects to, and what it sends

- **One host:** `agentic-workflow-architecture.web.app`, which is Firebase Hosting in front of Google Cloud Run in the European Union (europe-west1). The plugin calls nothing else, and its skills and commands send nothing anywhere.
- **What is sent:** only the arguments of the tool Claude calls, that is the AWA documents (workflows, journeys, simulated outputs, business events, an optional brand) to validate, show or simulate. Do not put personal or confidential data in them; the bundled example is fictional.
- **What the server does:** it validates or simulates the documents in memory and answers. Every tool is read-only: nothing a document names is executed (no command, HTTP call, model or production system), and nothing is stored. The server keeps no session and writes no request to its logs.
- **What the platform records:** Google Cloud keeps its standard request logs (time, path, status, IP address, user agent), without the request body, for 30 days.

## Privacy and support

- Privacy policy: https://agentic-workflow-architecture.web.app/privacy
- Documentation: https://github.com/yannickhuchard/agentic-workflow-architecture/blob/main/docs/guides/connect-ai-assistants.md
- Support: https://github.com/yannickhuchard/awa-plugins/issues
- License: Apache-2.0
