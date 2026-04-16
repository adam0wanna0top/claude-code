# 04 — Tool System

## Tool Interface (`src/Tool.ts`, ~792 LOC)

The `Tool<Input, Output, P>` type defines ~50 methods/properties:

### Core Methods
- `call(args, context) → Promise<ToolResult<Output>>` — execute the tool
- `prompt(options) → Promise<string>` — system prompt text for the model
- `description(input) → Promise<string>` — user-facing description
- `checkPermissions(input, context) → Promise<PermissionResult>` — permission logic
- `validateInput?(input, context) → Promise<ValidationResult>` — pre-permission validation

### Identity & Metadata
- `name`, `aliases?`, `searchHint?`, `mcpInfo?`, `isMcp?`, `isLsp?`
- `shouldDefer?`, `alwaysLoad?` — tool deferral when many tools exist
- `maxResultSizeChars` — large results saved to disk, Claude gets a preview

### Behavior Flags
- `isEnabled()`, `isReadOnly(input)`, `isDestructive?(input)`, `isConcurrencySafe(input)`
- `interruptBehavior?()`, `isOpenWorld?(input)`, `requiresUserInteraction?()`

### React Rendering (Ink TUI)
- `renderToolUseMessage`, `renderToolResultMessage`, `renderToolUseProgressMessage`
- `renderToolUseRejectedMessage`, `renderToolUseErrorMessage`, `renderGroupedToolUse`
- `renderToolUseTag`, `renderToolUseQueuedMessage`

### ToolUseContext

Massive context object passed to every tool call:
- `options`: commands, tools, model, MCP clients, thinking config, agent definitions
- `abortController`, `readFileState`, `getAppState`/`setAppState`
- `setToolJSX`, `addNotification`, `appendSystemMessage`, `sendOSNotification`
- `messages`, `agentId?`, `agentType?`
- `contentReplacementState?` — tool result budget
- `renderedSystemPrompt?` — cache sharing for forked subagents

### Factory: `buildTool(def)`

Fills safe defaults: `isEnabled → true`, `isConcurrencySafe → false`, `isReadOnly → false`, `checkPermissions → allow`.

## Tool Registry (`src/tools.ts`, ~389 LOC)

### Tool Catalog

**Core**: AgentTool, BashTool, FileReadTool, FileEditTool, FileWriteTool, GlobTool, GrepTool

**Task Management**: TaskOutputTool, TaskStopTool, TaskCreateTool, TaskGetTool, TaskUpdateTool, TaskListTool

**Search/Info**: WebFetchTool, WebSearchTool, ToolSearchTool, ListMcpResourcesTool, ReadMcpResourceTool

**Planning**: EnterPlanModeTool, ExitPlanModeV2Tool

**Communication**: AskUserQuestionTool, SendMessageTool

**Session**: SkillTool, BriefTool, TodoWriteTool, ConfigTool

**Notebook**: NotebookEditTool

**Worktree**: EnterWorktreeTool, ExitWorktreeTool

**Ant-only** (gated by `process.env.USER_TYPE === 'ant'`): REPLTool, TungstenTool, SuggestBackgroundPRTool, SleepTool, PushNotificationTool, SendUserFileTool, SubscribePRTool, WorkflowTool

**Feature-gated**: LSPTool, CtxInspectTool, TerminalCaptureTool, WebBrowserTool, OverflowTestTool, SnipTool, ListPeersTool, CronCreateTool/CronDeleteTool/CronListTool, RemoteTriggerTool, MonitorTool

### Tool Filtering

`getTools(permissionContext)` filters by:
1. Simple mode (`--bare`): Only Bash, Read, Edit
2. Permission deny rules (blanket denials remove tools entirely)
3. `isEnabled()` check

`assembleToolPool()` combines built-in + MCP tools, deduplicates, sorts for prompt-cache stability.

## Tool Implementation Pattern

Each tool in `src/tools/[ToolName]/`:
```
src/tools/BashTool/
├── BashTool.ts          # Main implementation (call, checkPermissions, validateInput)
├── prompt.ts            # System prompt text
├── UI.tsx               # React/Ink rendering components
└── constants.ts         # Constants
```

**BashTool** is the most complex — includes command classification, sandbox support, permission rule matching, security parsing, command semantics analysis, read-only validation, sed edit parsing.

## Parallel Tool Execution

`StreamingToolExecutor` manages concurrent tool calls:
- **Concurrency-safe** tools (read-only: FileRead, Glob, Grep) run in parallel
- **Exclusive** tools (FileEdit, FileWrite, Bash) run sequentially
- Tools are buffered as they stream from the API, then partitioned for parallel/serial execution
- Results yielded in order despite potential out-of-order completion
