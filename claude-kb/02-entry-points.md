# 02 — Entry Points & Boot Sequence

## Overview

The CLI has four entry points. The boot sequence is optimized for fast startup with lazy loading.

## Entry Point Map

### `src/entrypoints/cli.tsx` (~300 LOC) — Bootstrap Router

The first file executed. Uses exclusively dynamic imports to minimize module evaluation for fast paths.

- **Fast path `--version`**: Zero imports. Reads `MACRO.VERSION` (inlined at build time).
- **Feature-gated sub-commands**: Routes via `bun:bundle`'s `feature()` for dead-code elimination:
  - `--dump-system-prompt`, `--claude-in-chrome-mcp`, `--chrome-native-host`
  - `--daemon-worker`, `remote-control`/`rc`/`bridge`
  - `ps`/`logs`/`attach`/`kill`, `new`/`list`/`reply`
  - `environment-runner`/`self-hosted-runner`
- **Default path**: Falls through to loading `src/main.tsx` via `cliMain()`.

**Key pattern**: ALL imports are dynamic (`await import(...)`) so fast paths pay zero module-load cost.

### `src/main.tsx` (~4683 LOC) — Full CLI Definition

The main entry point. Contains:

1. ~200 lines of imports (React, Commander, utilities)
2. Commander.js CLI argument parsing (`@commander-js/extra-typings`)
3. Parallel startup tasks: `profileCheckpoint`, `startMdmRawRead`, `startKeychainPrefetch`
4. GrowthBook feature flags, analytics, telemetry setup
5. Auth (OAuth, API keys, Bedrock/Vertex prefetch)
6. MCP servers, plugins, skills, agents loading
7. AppState setup → `renderAndRun()` launches Ink TUI

**Feature gating**: Heavy use of `feature()` from `bun:bundle`. Ant-only code guarded by `process.env.USER_TYPE === 'ant'`.

### `src/entrypoints/init.ts` (~340 LOC) — Once-Per-Session Init

Memoized `init()` function that runs before any interactive session:

1. `enableConfigs()` — validate/enable config system
2. `applySafeConfigEnvironmentVariables()` — env vars from settings
3. `applyExtraCACertsFromConfig()` — custom CA certs before TLS
4. `setupGracefulShutdown()` — cleanup on exit
5. Lazy-loaded OpenTelemetry (1P event logging)
6. OAuth account info prefetch
7. JetBrains IDE detection
8. Remote managed settings loading
9. mTLS and proxy configuration
10. `preconnectAnthropicApi()` — overlaps TCP+TLS (~100-200ms saved)
11. Shell/platform setup, scratchpad dir creation

### `src/entrypoints/mcp.ts` (~197 LOC) — MCP Server Mode

Exposes Claude Code's tools to external consumers via stdio MCP transport.

## Boot Timeline (approximate)

```
~0ms    cli.tsx — check fast paths
~5ms    main.tsx — parallel prefetch starts (MDM, keychain, API)
~50ms   init.ts — config, auth, telemetry init
~135ms  main.tsx — Commander.js argument parsing
~200ms  setup() — Node version check, cwd setup
~300ms  launchRepl() — start React/Ink TUI
~500ms  User can start typing
```

## SDK Entry Points

`src/entrypoints/sdk/` contains type definitions and Zod schemas:
- `coreSchemas.ts` (~1890 LOC) — single source of truth for all SDK serializable types
- `coreTypes.ts` — re-exports generated TypeScript types
- `toolTypes.ts` — minimal `ToolType = string`
- `runtimeTypes.ts` — `EffortLevel` and `RuntimeConfig`
