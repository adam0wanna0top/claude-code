# 09 — Coordinator & Multi-Agent System

## Overview

The multi-agent system is **prompt-driven**, not code-driven. The coordinator behavior is encoded in system prompts and tool interfaces.

## Coordinator Mode (`src/coordinator/coordinatorMode.ts`, ~370 LOC)

Activated by `CLAUDE_CODE_COORDINATOR_MODE=1` (gated by `COORDINATOR_MODE` feature flag).

### Architecture
- A special system prompt instructs the model to act as orchestrator (not direct worker)
- Workers spawned via `Agent` tool with `subagent_type: "worker"`
- **Simple mode** (`CLAUDE_CODE_SIMPLE=1`): Workers get Bash, Read, Edit only
- **Normal mode**: Workers get all tools in `ASYNC_AGENT_ALLOWED_TOOLS` minus internal tools (TeamCreate, TeamDelete, SendMessage, SyntheticOutput)
- Workers inherit MCP tools from connected servers

### Coordinator System Prompt Includes
- Parallel worker launching guidance
- Research → synthesis → implementation → verification phases
- Prompt engineering for self-contained worker instructions
- Continue-vs-spawn-fresh decision logic
- Correction handling

### Inter-Agent Communication
- `SendMessage` tool with agent names/IDs
- Worker results arrive as `<task-notification>` XML in user-role messages
- Scratchpad directory (gated by `tengu_scratch`) for cross-worker durable knowledge sharing

## Swarm System (`src/utils/swarm/`)

- `spawnInProcess.ts` — Spawns teammates in the same process
- `reconnection.ts` — Reconnects to team after disconnection
- `permissionSync.ts` — Syncs permissions across teammates
- `teammatePromptAddendum.ts` — Adds team context to teammate prompts

## Team Tools

- `TeamCreateTool` — Creates team + task list directory
- `TeamDeleteTool` — Removes team and task directories
- `SendMessageTool` — Sends messages between agents (DM or broadcast)
- `TaskCreateTool`/`TaskUpdateTool`/`TaskListTool` — Task management within team
- `TaskOutputTool`/`TaskStopTool` — Background task control

## Agent Types

Built-in agents available via `AgentTool`:
- `general-purpose` — Full tool access
- `plan` — Planning/architecture (read-only)
- `explore` — Fast codebase exploration (read-only)
- `verification` — Code verification
- `statusline-setup` — Status line configuration
- `claude-code-guide` — Claude Code Q&A

Custom agents can be loaded from `.claude/agents/` directory.
