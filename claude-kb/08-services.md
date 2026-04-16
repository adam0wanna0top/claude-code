# 08 — Services Layer

## API Client (`src/services/api/`)

Multi-provider architecture:
- **Direct API**: `ANTHROPIC_API_KEY` env var or OAuth token
- **AWS Bedrock**: `AWS_REGION` env var, STS/INI credentials
- **Google Vertex**: `VERTEX_REGION_*` env var, GCP service accounts
- **Azure Foundry**: `ANTHROPIC_FOUNDRY_RESOURCE` env var, Azure AD

Key files:
- `client.ts` — Creates Anthropic SDK client with provider-specific auth
- `claude.ts` — Main API message-streaming interface, builds complete API request
- `withRetry.ts` — Retry logic: 529 (overloaded, limited retries), 401 (OAuth refresh), transient (exponential backoff)
- `errors.ts` — API error classification and formatting
- `usage.ts` — Token usage tracking and cost calculation

## MCP — Model Context Protocol (`src/services/mcp/`)

8 transport types: `stdio`, `sse`, `sse-ide`, `http`, `ws`, `ws-ide`, `sdk`, `claudeai-proxy`

Key files:
- `types.ts` — Core type definitions, Zod schemas, connection states (`connected`, `failed`, `needs-auth`, `pending`, `disabled`)
- `client.ts` — MCP client factory, tool/resource listing, invocation with progress, image handling
- `auth.ts` (~2400 LOC) — Full OAuth 2.0 + PKCE, RFC 9728 metadata discovery, Dynamic Client Registration, token refresh with cross-process locking, Cross-App Access
- `config.ts` (~1580 LOC) — Server config resolution from 7 scopes with precedence: enterprise > plugin > user > project > local > dynamic > claude.ai. Enterprise policy (allowlist/denylist by name/command/URL pattern)
- `MCPConnectionManager.tsx` — React context provider
- `InProcessTransport.ts` — Linked transport for same-process MCP server+client
- `SdkControlTransport.ts` — Transport bridge for SDK-hosted MCP servers
- `normalization.ts` — Name normalization for MCP tool names
- `officialRegistry.ts` — Anthropic's official MCP server registry

## LSP — Language Server Protocol (`src/services/lsp/`)

Key files:
- `manager.ts` — Singleton LSP server manager with lifecycle states
- `LSPServerManager.ts` — Factory, manages multiple LSP instances, routes by file extension
- `LSPServerInstance.ts` — State machine: stopped → starting → running → stopping → stopped
- `LSPClient.ts` — JSON-RPC client via `vscode-jsonrpc`
- `config.ts` — LSP configs come from plugins only
- `LSPDiagnosticRegistry.ts` — Diagnostic tracking

## Analytics/Telemetry (`src/services/analytics/`)

Sink-based architecture: events flow through `logEvent()` → queue → sink → [Datadog batch, 1P OTLP exporter]

Key files:
- `index.ts` — Public API: `logEvent()`, `logEventAsync()`. Metadata enforced as `boolean | number | undefined`
- `sink.ts` — Routes events to Datadog and First-Party Event Logging
- `datadog.ts` — Datadog log ingestion, batches up to 100/flush, 15s interval
- `firstPartyEventLogger.ts` — OpenTelemetry-based 1P event logging
- `firstPartyEventLoggingExporter.ts` — Custom OTLP exporter, protobuf encoding, quadratic backoff retry, failed-event persistence
- `growthbook.ts` — GrowthBook feature flag client, A/B experiments, dynamic configs
- `sinkKillswitch.ts` — Per-sink killswitch via GrowthBook config

## Context Compaction (`src/services/compact/`)

When conversations exceed token limits, uses forked subagent to summarize history.

- `compact.ts` — Main compaction service, runs pre/post compact hooks
- `autoCompact.ts` — Automatic trigger based on token usage thresholds
- `microCompact.ts` — Lightweight compaction for smaller reductions
- `apiMicrocompact.ts` — API-level micro-compaction
- `prompt.ts` — Compaction prompt templates
- `sessionMemoryCompact.ts` — Session memory-aware compaction

## Memory Services

- `src/services/SessionMemory/sessionMemory.ts` — Session-scoped memory, auto-maintains markdown notes via forked subagents
- `src/services/extractMemories/extractMemories.ts` — Extracts durable memories from transcripts to `~/.claude/projects/<path>/memory/`
- `src/services/autoDream/autoDream.ts` — Background memory consolidation, file-based locking for cross-process coordination
- `src/services/teamMemorySync/index.ts` — Syncs team memory between filesystem and server API

## Auth (`src/utils/auth.ts`, `src/services/oauth/`)

Multiple authentication paths:
1. First-party OAuth (claude.ai subscriber) — token in OS keychain
2. API Key (`ANTHROPIC_API_KEY`) — env var, apiKeyHelper script, or file descriptor
3. AWS Bedrock — `@aws-sdk` (STS, INI profiles)
4. Google Vertex — `google-auth-library` (service accounts, ADC)
5. Azure Foundry — `@azure/identity` (DefaultAzureCredential)
6. MCP OAuth — Per-server OAuth 2.0 + PKCE (separate from main API auth)
7. Bridge Auth — OAuth tokens for bridge/remote control

## Other Services

- `src/services/PromptSuggestion/promptSuggestion.ts` — AI-powered prompt suggestions via forked agent
- `src/services/plugins/pluginOperations.ts` — Plugin lifecycle: install, uninstall, enable, disable, update
- `src/services/notifier.ts` — Desktop notifications
- `src/services/preventSleep.ts` — Prevents system sleep during long operations
- `src/services/claudeAiLimits.ts` — Claude.ai subscription rate limit handling
