# 07 — UI Layer (React + Ink Terminal UI)

## Custom Ink Fork (`src/ink/`)

Heavily customized Ink (React for CLI). Key files:

- `ink.tsx` — Ink class: React reconciler, rendering loop, terminal I/O, double buffering, selection overlay
- `renderer.ts` — Takes DOM tree, calls Yoga layout, renders to Output buffer, creates Frame
- `render-node-to-output.ts` — Painting engine: walks DOM, squashes text, renders borders, handles scrolling
- `render-to-screen.ts` — Isolated renderer for search: renders single element to Screen buffer
- `screen.ts` — Screen buffer with pooled char/style/hyperlink interning (CharPool uses Int32Array)
- `reconciler.ts` — React reconciler config for terminal
- `dom.ts` — DOM element tree
- `styles.ts` — Style system (flexbox, borders, padding)
- `wrap-text.ts` — ANSI-aware text wrapping
- `parse-keypress.ts` — Key event parsing

## Component Tree

```
src/ink.ts wrapper (ThemeProvider)
  └── App.tsx (root, FPS metrics, stats context)
      └── AppStateProvider
          ├── MailboxProvider (inter-agent messaging)
          └── VoiceProvider (voice mode, feature-gated)
              └── REPL.tsx (~1500 LOC, main screen)
                  ├── FullscreenLayout
                  │   ├── VirtualMessageList (scrollable content)
                  │   │   └── MessageRow → Message (type dispatcher)
                  │   │       ├── AssistantTextMessage → Markdown
                  │   │       ├── AssistantToolUseMessage → ToolUseLoader
                  │   │       ├── AssistantThinkingMessage
                  │   │       ├── UserTextMessage (dispatches subtypes)
                  │   │       ├── UserToolResultMessage (success/error/reject)
                  │   │       ├── CollapsedReadSearchContent
                  │   │       ├── GroupedToolUseContent
                  │   │       └── CompactBoundaryMessage, HookProgressMessage, etc.
                  │   └── PromptInput (input bar at bottom)
                  │       ├── ShimmeredInput
                  │       ├── PromptInputFooter
                  │       └── Typeahead/Suggestions
                  └── Dialogs (overlays: permissions, settings, agents, etc.)
```

## Key Components

### Message Rendering Pipeline
1. `Messages.tsx` (~43K tokens, largest component) — normalizes raw API messages, applies grouping/collapsing, builds lookups
2. `VirtualMessageList.tsx` — virtual scrolling with `useVirtualScroll`, supports 2800+ messages
3. `Message.tsx` — type dispatcher by `message.type`
4. `MessageRow.tsx` — wraps each message with model badge, timestamp, verbose toggle

### Input System (`src/components/PromptInput/`)
20 files orchestrating input modes, typeahead, history search, slash commands, image paste, agent selection, voice recording.

### Spinner (`src/components/Spinner.tsx`)
Multi-level spinner: verb display, elapsed time, task list, teammate status tree. Branches to `BriefSpinner` in brief-only mode.

### Rendering Features
- **Markdown** (`Markdown.tsx`): `marked.lexer` → ANSI formatting, LRU token cache (500 entries), table support
- **Syntax Highlighting** (`HighlightedCode.tsx`): Native NAPI `ColorFile` class, JS fallback
- **Diff** (`StructuredDiff.tsx`): Unified diff with native NAPI colorization
- **ANSI** (`Ansi` component): Parses ANSI escape codes into styled Text spans

### Design System (`src/components/design-system/`)
`ThemeProvider`, `ThemedText`, `ThemedBox`, `Dialog`, `FuzzyPicker`, `ProgressBar`, `Ratchet` (progressive disclosure), `Tabs`, `Pane`, `StatusIcon`, `KeyboardShortcutHint`

## Performance Optimizations

- **OffscreenFreeze** (`OffscreenFreeze.tsx`): Freezes React subtrees scrolled offscreen, returns cached ReactElement ref
- **Virtual scrolling**: Only renders ~30 visible items with 80-row overscan, max 300 mounted
- **Token cache**: LRU 500 markdown parse results
- **Layout shift detection**: Tracks damage bounds for minimal terminal updates
- **Scroll quantization**: Reduces React commits by quantizing scroll positions
- **Pooled interning**: CharPool, StylePool, HyperlinkPool avoid string duplication
- **Memoized LogoHeader**: Only re-renders when agentDefinitions changes
- **React Compiler**: All compiled output uses `_c()` cache slots from `react/compiler-runtime`

## Themes

10+ themes (dark, light, light-daltonized, light-ansi, etc.) with auto-detection via OSC 11. Theme-aware components use `ThemedText`/`ThemedBox`.

## Logo/Branding (`src/components/LogoV2/`)
Welcome screen with Clawd ASCII mascot (poses: default, arms-up, look-left, look-right), feed columns (activity, what's new, onboarding, guest passes), animated mascot with click-triggered animations.
