# 12 — File Navigation Cheat Sheet

## "I need to..." → File Path

| Task | File(s) |
|------|---------|
| Understand startup | `src/entrypoints/cli.tsx` → `src/main.tsx` → `src/entrypoints/init.ts` |
| Modify core query logic | `src/QueryEngine.ts`, `src/query.ts` |
| Add a new tool | `src/tools/NewTool/` + register in `src/tools.ts` |
| Add a new command | `src/commands/new-command/` + register in `src/commands.ts` |
| Modify tool interface | `src/Tool.ts` |
| Modify permissions | `src/utils/permissions/`, `src/hooks/useCanUseTool.tsx` |
| Modify UI components | `src/components/` |
| Modify message rendering | `src/components/Messages.tsx`, `src/components/Message.tsx`, `src/components/messages/` |
| Modify input system | `src/components/PromptInput/`, `src/components/TextInput.tsx` |
| Modify terminal renderer | `src/ink/` (custom Ink fork) |
| Modify state management | `src/state/AppStateStore.ts`, `src/state/AppState.tsx` |
| Modify system prompt | `src/constants/prompts.ts` |
| Modify settings system | `src/utils/settings/` |
| Modify API client | `src/services/api/client.ts`, `src/services/api/claude.ts` |
| Modify MCP integration | `src/services/mcp/` |
| Modify LSP integration | `src/services/lsp/` |
| Modify context compaction | `src/services/compact/` |
| Modify memory system | `src/services/SessionMemory/`, `src/services/extractMemories/` |
| Modify analytics | `src/services/analytics/` |
| Modify auth | `src/utils/auth.ts`, `src/services/oauth/` |
| Modify IDE integration | `src/bridge/` |
| Modify multi-agent | `src/coordinator/coordinatorMode.ts`, `src/utils/swarm/` |
| Modify skills | `src/skills/` |
| Modify feature flags | Feature flags are in GrowthBook config, gated via `feature()` from `bun:bundle` |
| Modify hooks system | `src/utils/hooks/` |
| Add SDK types | `src/entrypoints/sdk/coreSchemas.ts` |
| Modify CLI flags | `src/main.tsx` (Commander.js definitions) |

## Largest/Most Important Files

| File | LOC | Purpose |
|------|-----|---------|
| `src/main.tsx` | ~4683 | Full CLI definition, startup |
| `src/services/mcp/auth.ts` | ~2400 | MCP OAuth 2.0 + PKCE |
| `src/services/mcp/config.ts` | ~1580 | MCP server config resolution |
| `src/entrypoints/sdk/coreSchemas.ts` | ~1890 | SDK type schemas |
| `src/components/REPL.tsx` | ~1500 | Main REPL screen |
| `src/QueryEngine.ts` | ~1295 | Core LLM orchestrator |
| `src/components/VirtualMessageList.tsx` | ~1081 | Virtual scrolling |
| `src/state/AppStateStore.ts` | ~570 | Full AppState type |
| `src/Tool.ts` | ~792 | Tool interface |
| `src/commands.ts` | ~754 | Command registry |
| `src/tools.ts` | ~389 | Tool registry |

## Key Directories

| Directory | Contents |
|-----------|----------|
| `src/entrypoints/` | CLI, init, MCP, SDK entry points |
| `src/tools/` | ~40 tool implementations |
| `src/commands/` | ~90 slash command implementations |
| `src/components/` | ~140 React/Ink UI components |
| `src/hooks/` | ~80 React hooks |
| `src/utils/` | ~200 utility functions |
| `src/services/` | External service integrations |
| `src/state/` | State management |
| `src/bridge/` | IDE integration |
| `src/coordinator/` | Multi-agent orchestration |
| `src/skills/` | Skill/workflow system |
| `src/ink/` | Custom Ink renderer |
| `src/constants/` | Constants, prompts |
