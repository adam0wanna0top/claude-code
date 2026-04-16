# Claude Code CLI — Knowledge Base Index

This is a progressive-disclosure knowledge base for the Claude Code CLI. Start here to understand the project, then dive into specific module docs as needed.

## Quick Reference

| Module | File | Description |
|--------|------|-------------|
| Runtime | [01-runtime.md](01-runtime.md) | Bun runtime, TypeScript config, build artifact, hard rules |
| Entry Points | [02-entry-points.md](02-entry-points.md) | Boot sequence: cli.tsx → main.tsx → init.ts → REPL |
| QueryEngine | [03-query-engine.md](03-query-engine.md) | Core LLM orchestrator, AsyncGenerator pattern, query pipeline |
| Tool System | [04-tool-system.md](04-tool-system.md) | Tool interface, registry, 40+ tools, parallel execution |
| Command System | [05-command-system.md](05-command-system.md) | Slash command registry, 90+ commands, three command types |
| State Mgmt | [06-state-management.md](06-state-management.md) | Three-layer state: bootstrap singleton → Zustand store → React |
| UI Layer | [07-ui-layer.md](07-ui-layer.md) | React/Ink TUI, virtual scroll, Markdown, themes, design system |
| Services | [08-services.md](08-services.md) | API client, MCP, LSP, analytics, compact, memory, auth |
| Coordinator | [09-coordinator.md](09-coordinator.md) | Multi-agent orchestration, Swarm, prompt-driven coordinator |
| Permissions | [10-permissions.md](10-permissions.md) | Three-layer security: deny rules → runtime callback → tool checks |
| Design Patterns | [11-design-patterns.md](11-design-patterns.md) | DCE, lazy loading, forked agents, sink-based analytics |
| File Guide | [12-file-guide.md](12-file-guide.md) | "I need to edit X" → file path lookup table |

## Key Facts in 30 Seconds

- **Runtime**: Bun (NOT Node.js). Run with `~/.bun/bin/bun run dist/cli.js`
- **Language**: TypeScript strict + ESNext, `noEmit: true` in tsconfig
- **Build**: Pre-built `dist/cli.js` (~24MB), no build scripts in package.json
- **UI**: React + Ink (React-based terminal UI framework)
- **API**: `@anthropic-ai/sdk` with multi-provider support (Bedrock, Vertex, Foundry)
- **Core**: `QueryEngine.ts` orchestrates LLM calls via AsyncGenerator
- **Tools**: 40+ tools (Bash, FileEdit, Grep, Agent, etc.), extensible via MCP
- **Commands**: 90+ slash commands (`/commit`, `/review`, `/compact`, etc.)
- **NEVER** suggest `node`, `npm run`, or `npm install`
