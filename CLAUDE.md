# Claude Code CLI - Project Guide

## Project Overview

This is the Claude Code CLI — Anthropic's official command-line tool for Claude. It provides an interactive terminal UI for interacting with Claude models, with support for file editing, code search, IDE integration, multi-agent orchestration, and more.

## Runtime & Build

- **Runtime:** Bun (NOT Node.js). Bun is installed at `~/.bun/bin/bun`.
- **Run command:** `~/.bun/bin/bun run dist/cli.js`
- **Build output:** `dist/cli.js` (~24MB single bundled file, dependencies inlined)
- **Language:** TypeScript (strict mode, ESNext target)
- **No build scripts in package.json** — `dist/cli.js` is a pre-built artifact.

## Tech Stack

- **UI:** React + Ink (React-based CLI rendering)
- **CLI Parser:** Commander.js
- **Schema Validation:** Zod
- **API Client:** `@anthropic-ai/sdk`
- **MCP:** `@modelcontextprotocol/sdk`
- **Telemetry:** OpenTelemetry
- **Feature Flags:** GrowthBook

## Project Structure

```
src/
├── entrypoints/     # CLI and SDK entry points
│   ├── cli.tsx      # Main CLI entry (fast-path for --version, etc.)
│   ├── init.ts      # Initialization (config, auth, telemetry)
│   ├── mcp.ts       # MCP server entry point
│   └── sdk/         # SDK-specific entry points
├── commands/        # ~90 slash command implementations
├── tools/           # ~40 tool implementations (Bash, FileRead, Grep, etc.)
├── components/      # ~140 React/Ink UI components
├── services/        # External service integrations (API, MCP, OAuth, LSP)
├── hooks/           # ~80 React hooks
├── utils/           # ~200 utility functions
├── state/           # React state management (AppState)
├── bridge/          # IDE integration (VS Code, JetBrains) via WebSocket
├── coordinator/     # Multi-agent orchestration
├── skills/          # Reusable skill/workflow system
├── ink/             # Custom Ink renderer wrapper
├── QueryEngine.ts   # Core LLM query engine (~46K LOC)
├── Tool.ts          # Tool type definitions and schemas (~29K LOC)
├── commands.ts      # Command registry (~25K LOC)
└── tools.ts         # Tool registry (~17K LOC)
dist/
└── cli.js           # Pre-built bundled artifact
```

## Key Design Patterns

- **Lazy Loading:** Heavy modules (OpenTelemetry, gRPC) loaded dynamically
- **Parallel Prefetch:** MDM settings, keychain, API preconnect run in parallel at startup
- **Feature Flags:** Build-time dead code elimination via `bun:bundle`
- **Agent Swarms:** Multi-agent orchestration via coordinator
- **Plugin Architecture:** Extensible tool and command system

## Important Notes

- Do NOT suggest running with `node` or `npm`. This project uses Bun exclusively.
- `node_modules` state is irrelevant for running — `dist/cli.js` has all dependencies bundled.
- `package.json` has no `scripts` field by design.
- `tsconfig.json` has `noEmit: true` — type checking only, no compiler output.
