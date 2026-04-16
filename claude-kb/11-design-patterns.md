# 11 — Key Design Patterns

## Dead Code Elimination via `bun:bundle`

```typescript
import { feature } from 'bun:bundle'

if (feature('PROACTIVE')) {
  // This code is completely stripped in external builds
  const tool = require('./SleepTool/SleepTool.js')
}
```

`feature()` returns boolean. When false, Bun bundler eliminates the code block. Used for:
- Ant-only features: KAIROS, PROACTIVE, DAEMON, BRIDGE_MODE, VOICE_MODE
- Experimental: CACHED_MICROCOMPACT, CONTEXT_COLLAPSE, HISTORY_SNIP, COORDINATOR_MODE
- Gating internal tools: SleepTool, SuggestBackgroundPRTool, TungstenTool, etc.

## Lazy Loading Everywhere

- Heavy modules (OpenTelemetry ~400KB, gRPC ~700KB) loaded via dynamic `import()`
- `lazySchema()` wraps Zod schemas to defer parse/compile cost
- `require()` getters break circular dependencies (TeamCreateTool, TeamDeleteTool, SendMessageTool)
- Tool implementations use `require()` for lazy loading in tool registry

## Startup Parallelization

Three parallel operations at top of `main.tsx`:
- `profileCheckpoint` — performance tracking
- `startMdmRawRead` — read enterprise management config
- `startKeychainPrefetch` — pre-read macOS keychain
Saves ~65ms on slow macOS keychain reads.

## Forked Agent Pattern

`runForkedAgent()` creates cache-sharing forks of conversation context for:
- Context compaction (summarize history)
- Memory extraction (extract durable memories)
- Prompt suggestions (generate suggestions)
Avoids redundant API calls by sharing the prompt cache.

## Async Generator for Streaming

`QueryEngine.submitMessage()` is `async function*` — yields events as they happen:
```typescript
for await (const message of engine.submitMessage(prompt)) {
  // Handle each message type immediately
}
```
Enables real-time streaming to both interactive TUI and SDK consumers.

## Sink-Based Analytics

Events flow: `logEvent()` → queue → sink → [Datadog, 1P OTLP exporter]
- Each backend independently killable via GrowthBook config
- Event sampling rates configurable remotely
- Failed events persisted to disk, retried with quadratic backoff

## Streaming Tool Executor

`StreamingToolExecutor` manages concurrent tool calls during API streaming:
- Buffers tool blocks as they stream in
- Partitions into concurrency-safe (parallel) and exclusive (serial)
- Yields results in order despite out-of-order completion

## Tool Result Persistence

Large tool results (> `maxResultSizeChars`) saved to disk. Claude receives a preview with file path instead of full content. Prevents context window pollution.

## Observable Store Pattern

Zustand-inspired minimal store: `createStore<T>()` with `getState`/`setState`/`subscribe`. Bridged to React via `useSyncExternalStore`. Only re-renders when selected slice changes (Object.is comparison).

## Settings Cascading

5-layer merge with increasing precedence:
1. `userSettings` — `~/.claude/settings.json`
2. `projectSettings` — `.claude/settings.json`
3. `localSettings` — `.claude/settings.local.json` (gitignored)
4. `flagSettings` — `--settings` CLI flag
5. `policySettings` — managed-settings.json or remote API (enterprise)

## OffscreenFreeze

Performance pattern that freezes React subtrees when scrolled offscreen. Returns cached ReactElement ref to prevent re-renders of invisible content (spinners, timers). Uses `'use no memo'` to opt out of React Compiler.

## Prompt Cache Stability

Tool pool sorted deterministically via `assembleToolPool()` for prompt-cache hit stability. MCP tools merged and deduplicated with consistent ordering.
