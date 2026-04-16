# 10 — Permission System

## Three-Layer Security Model

```
Layer 1: Deny Rules (settings files)
  → If matched, tool is completely removed from model's view
  ↓
Layer 2: Runtime Callback (canUseTool function)
  → Prompts user or auto-decides based on permission mode
  ↓
Layer 3: Tool-Specific Checks (per-tool logic)
  → Sandbox, path validation, dangerous pattern detection
```

## Layer 1: Deny Rules

Loaded from 5-layer settings cascade via `src/utils/permissions/PermissionRule.ts` and `permissionsLoader.ts`. Blanket denials remove tools entirely — the model never sees them.

## Layer 2: Runtime Callback (`src/hooks/useCanUseTool.tsx`)

`CanUseToolFn` type — async function returning `PermissionResult` (allow/deny/ask). Called on every tool invocation. Behavior depends on permission mode:

- **Default mode**: Sensitive operations require user confirmation
- **Plan mode**: Only plans, never executes
- **Auto-accept mode**: Automatically approves all operations
- **Bypass permissions**: Skips all checks (dangerous, gated by special flag)

## Layer 3: Tool-Specific Checks (`src/utils/permissions/`)

- Bash sandbox (`shouldUseSandbox`) — restricts filesystem access
- Path validation (`pathValidation.ts`) — prevents directory traversal
- Dangerous pattern detection (`dangerousPatterns.ts`)
- Bash command classification (`bashClassifier.ts`, `yoloClassifier.ts`)
- Permission rule matching (`bashPermissions.ts`)

## Permission Modes

Defined in `src/types/permissions.ts` and configured in `PermissionMode.ts`:
- **default** — User confirms destructive operations
- **plan** — Read-only planning, no execution
- **auto**/auto-accept — Auto-approve (user warned)
- **bypassPermissions** — Skip all checks (requires special config)

## Permission UI (`src/components/permissions/`)

- `PermissionRequest.tsx`, `PermissionDialog.tsx` — Generic permission dialogs
- Tool-specific variants: `BashPermissionRequest/`, `FileEditPermissionRequest/`, `FileWritePermissionRequest/`, `NotebookEditPermissionRequest/`, `SedEditPermissionRequest/`, `WebFetchPermissionRequest/`, `SkillPermissionRequest/`, `ComputerUseApproval/`

## Settings-Based Rules

Permission rules in settings files can:
- Allow/deny specific tool names
- Allow/deny bash commands by pattern
- Allow/deny file paths by pattern
- Apply rules per-tool with input matching
