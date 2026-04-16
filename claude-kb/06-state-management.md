# 06 — State Management

## Three-Layer Architecture

```
Layer 1: src/bootstrap/state.ts          — Global singleton (non-React)
Layer 2: src/state/AppStateStore.ts      — Full AppState type + Zustand-like store
Layer 3: src/state/AppState.tsx           — React bridge via useSyncExternalStore
```

## Layer 1: Bootstrap State (`src/bootstrap/state.ts`)

Session-scoped global singleton. Contains:
- `sessionId`, `originalCwd`, `cwd`, `projectRoot`
- `mainLoopModelOverride`, `initialMainLoopModel`
- `isInteractive`, `kairosActive`, `clientType`
- Telemetry: `meter`, counters (session, LOC, PR, commit, cost, token)
- Feature flags: `allowedChannels`, `allowedSettingSources`, `sdkBetas`
- Registered hooks (SDK callbacks + plugin hooks)
- `sessionPersistenceDisabled`

**Note**: File has a comment "do not add more state here" — prefer AppState for new state.

## Layer 2: Observable Store (`src/state/store.ts`, ~35 LOC)

Minimal Zustand-inspired store:
```typescript
createStore<T>(initialState, onChange?) => Store<T>
Store<T> = { getState, setState(updater), subscribe(listener) }
```
- `setState` uses updater pattern: `(prev: T) => T`
- Skips notification if `Object.is(next, prev)` (reference equality)
- Listener pattern: `Set<Listener>`, returns unsubscribe function

## AppState Type (`src/state/AppStateStore.ts`, ~570 LOC)

~80+ fields organized into categories:

- **Core**: settings, verbose, mainLoopModel
- **UI**: statusLineText, expandedView, isBriefOnly, footerSelection
- **Permissions**: toolPermissionContext (mode, rules, directories)
- **Agent/Swarm**: agent, kairosEnabled, agentDefinitions, agentNameRegistry
- **Bridge/Remote**: replBridge* fields, remoteSessionUrl
- **MCP**: mcp.clients, mcp.tools, mcp.commands, mcp.resources
- **Plugins**: plugins.enabled, plugins.disabled, plugins.commands, plugins.errors
- **Tasks**: tasks (by ID), foregroundedTaskId, viewingAgentTaskId
- **Features**: thinkingEnabled, fastMode, effortValue, advisorModel
- **Team/Swarm**: teamContext (teamName, teammates, isLeader)
- **Inbox**: inbox.messages (inter-agent messaging)
- **Speculation**: speculation pipeline state

`getDefaultAppState()` returns initial state with safe defaults.

## Layer 3: React Integration (`src/state/AppState.tsx`, ~200 LOC)

- `AppStateProvider`: Creates store, wraps children in React context. Also wraps in `MailboxProvider` and `VoiceProvider`.
- `useAppState(selector)`: Uses `useSyncExternalStore` for efficient slice subscriptions. Only re-renders when selected value changes (Object.is comparison).
- `useSetAppState()`: Returns setState updater without subscribing.
- `useAppStateStore()`: Returns raw store for non-React code.

## State Change Observer (`src/state/onChangeAppState.ts`, ~172 LOC)

Fires side effects on every state change:
- Permission mode sync → CCR/SDK status stream
- Model persistence → saves to user settings
- UI persistence → saves expandedView, verbose to global config
- Settings cache → clears API key/credential caches on settings change

## Selectors (`src/state/selectors.ts`)

- `getViewedTeammateTask(appState)` — currently viewed teammate task
- `getActiveAgentForInput(appState)` — where user input should go (leader, viewed agent, or named agent)

## Teammate View Helpers (`src/state/teammateViewHelpers.ts`)

- `enterTeammateView(taskId, setAppState)` — transition to teammate transcript view
- `exitTeammateView(setAppState)` — return to leader's view
- `stopOrDismissAgent(taskId, setAppState)` — abort running, dismiss terminal
