# 05 — Command System

## Command Registry (`src/commands.ts`, ~754 LOC)

Commands are typed as `Command = CommandBase & (PromptCommand | LocalCommand | LocalJSXCommand)`.

## Three Command Types

### 1. `prompt` — Expands to text sent to the model (skills)
- Has `getPromptForCommand(args, context)` returning prompt text
- The model receives the expanded text and acts on it
- Example: `/review` expands to a review prompt

### 2. `local` — Synchronous function call
- Has `load()` returning module with `call(context, args) → LocalCommandResult`
- Result can be text, compact, or skip
- Lazy-loaded via `load()` to avoid importing heavy modules at startup

### 3. `local-jsx` — Renders an Ink UI component
- Has `load()` returning module with `call(onDone, context, args)`
- Renders interactive terminal UI (pickers, dialogs, forms)

## Command Type Definition

`CommandBase` fields: `name`, `description`, `aliases`, `isEnabled?`, `isHidden?`, `availability?`, `argumentHint?`, `whenToUse?`, `disableModelInvocation?`, `userInvocable?`, `loadedFrom?`, `kind?`, `immediate?`, `isSensitive?`

## Command Catalog (~90+ commands)

**Core**: add-dir, clear, color, compact, config, cost, diff, doctor, exit, files, help, init, keybindings, login, logout, mcp, memory, model, permissions, plan, fast, effort, resume, rename, session, skills, status, theme, vim

**Git**: commit, commit-push-pr, review, branch, rewind

**IDE**: chrome, desktop, ide

**Agent**: agents, tasks

**Plugin**: plugin, reload-plugins

**Bridge/Remote**: bridge, remote-control-server, remote-env

**Advanced**: hooks, heapdump, export, copy, share, feedback, doctor, security-review, summary, statusline, stickers, advisor

## Command Loading

`getCommands(cwd)` combines:
1. Built-in commands from `COMMANDS` (memoized)
2. Skill directory commands
3. Plugin skills
4. Bundled skills
5. Workflow commands

Filtered by `meetsAvailabilityRequirement()` and `isCommandEnabled()`.

## Command Dispatch

User types `/command` → detected by input handler → looked up in command registry → command handler executes → may generate tool calls → results displayed.

Some commands are immediate (`/clear`, `/help`), others trigger multi-step flows (`/review`, `/init`).
