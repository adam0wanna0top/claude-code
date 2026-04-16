# 03 — QueryEngine (Core LLM Orchestrator)

## Overview

`src/QueryEngine.ts` (~1295 LOC) is the heart of the system. One instance per conversation, state persists across turns.

## Class Structure

```typescript
class QueryEngine {
  config: QueryEngineConfig          // All dependencies injected
  mutableMessages: Message[]         // Conversation history
  abortController: AbortController   // Cancellation
  permissionDenials: SDKPermissionDenial[]
  totalUsage: NonNullableUsage       // Token/cost tracking
  readFileState: FileStateCache      // File content tracking
  discoveredSkillNames: Set<string>
  loadedNestedMemoryPaths: Set<string>
}
```

## Key Method: `submitMessage()`

```typescript
async *submitMessage(prompt, options?): AsyncGenerator<SDKMessage>
```

The main entry point. An **async generator** that yields SDK messages as they're produced:

1. Wraps `canUseTool` to track permission denials
2. Fetches system prompt parts (default prompt, user context, system context)
3. Handles custom/append system prompts and memory mechanics
4. Processes user input via `processUserInput()` — slash commands, attachments
5. Persists user messages to transcript
6. Loads skills and plugins (cache-only, non-blocking)
7. Yields `system/init` message with tool/model/session info
8. Enters main query loop via `query()`
9. Processes each yielded message: `assistant`, `user`, `progress`, `stream_event`, `attachment`, `system`, `tool_use_summary`, `tombstone`
10. Tracks usage per-message, accumulates totals
11. Enforces `maxTurns`, `maxBudgetUsd`, structured output retry limits
12. Handles compact boundaries (splices old messages for memory efficiency)
13. Yields final `result` message

## Three-Layer Query Pipeline

```
Layer 1: QueryEngine.submitMessage()
  → Session-level state management, permission denial tracking
  → AsyncGenerator yields each event as it happens

Layer 2: src/query.ts query()
  → Actual API streaming call
  → Tool execution loop
  → Message normalization for API
  → Context window management, auto-compaction triggers

Layer 3: src/services/tools/
  → Individual tool execution
  → StreamingToolExecutor manages parallel tool calls
  → Tool hooks (pre/post execution)
```

## QueryEngineConfig

The config object injected at construction. Contains:
- `cwd`, `tools`, `commands`, `model`
- `mcpClients`, `agentDefinitions`
- `canUseTool` callback, `abortController`
- `readFileState`, `getAppState`/`setAppState`
- System prompt overrides, thinking config
- `maxTurns`, `maxBudgetUsd`
- JSON schema for structured output
- Various hooks

## Convenience Wrapper

`ask()` function (~110 LOC): Creates a QueryEngine instance and delegates to `submitMessage()`. Used by headless/SDK path.

## Accessors

- `interrupt()` — abort current query
- `getMessages()` — current message list
- `getReadFileState()` — file content cache
- `getSessionId()` — unique session ID
- `setModel()` — change model mid-session
