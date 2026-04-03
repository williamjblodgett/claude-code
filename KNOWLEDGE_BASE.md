# Claude Code — Full Knowledge Base

> **Note:** This knowledge base documents the leaked Claude Code source code archived in this repository.
> On March 31, 2026, the full source code of Anthropic's Claude Code CLI was leaked via a `.map` file
> exposed in their npm registry. All original source code is the property of [Anthropic](https://www.anthropic.com).

---

## Table of Contents

1. [Background & Leak Details](#1-background--leak-details)
2. [Project Overview](#2-project-overview)
3. [Tech Stack](#3-tech-stack)
4. [Repository Structure](#4-repository-structure)
5. [Core Root Files](#5-core-root-files)
6. [Tool System](#6-tool-system)
7. [Command System](#7-command-system)
8. [Service Layer](#8-service-layer)
9. [Component Library](#9-component-library)
10. [React Hooks](#10-react-hooks)
11. [Utility Library](#11-utility-library)
12. [Bridge System (IDE Integration)](#12-bridge-system-ide-integration)
13. [Coordinator & Multi-Agent System](#13-coordinator--multi-agent-system)
14. [Skills System](#14-skills-system)
15. [Plugin System](#15-plugin-system)
16. [Permission System](#16-permission-system)
17. [Memory & State Management](#17-memory--state-management)
18. [Voice & Vim Subsystems](#18-voice--vim-subsystems)
19. [Server & Remote Modes](#19-server--remote-modes)
20. [Feature Flags](#20-feature-flags)
21. [Constants & Configuration Schemas](#21-constants--configuration-schemas)
22. [Key Architecture Patterns](#22-key-architecture-patterns)
23. [Notable Design Decisions](#23-notable-design-decisions)
24. [Disclaimer](#24-disclaimer)

---

## 1. Background & Leak Details

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) discovered the leak and posted it publicly:

> **"Claude code source code has been leaked via a map file in their npm registry!"**
>
> — [@Fried_rice, March 31, 2026](https://x.com/Fried_rice/status/2038894956459290963)

The source map file bundled inside the published npm package contained a reference to the full,
unobfuscated TypeScript source code, which was downloadable as a zip archive from Anthropic's
R2 storage bucket. This repository archives the leaked `src/` directory.

- **Leaked on**: 2026-03-31
- **Language**: TypeScript (strict mode)
- **Runtime**: Bun
- **Scale**: ~1,900 files, 512,000+ lines of code

---

## 2. Project Overview

Claude Code is Anthropic's official CLI tool that lets developers interact with Claude AI directly
from the terminal to perform software engineering tasks:

- Edit, read, and write files with AI assistance
- Search codebases with ripgrep-powered search
- Execute bash/shell commands with streaming output
- Manage git workflows (commits, branches, PRs, reviews)
- Spawn and coordinate multiple AI sub-agents
- Integrate with VS Code and JetBrains IDEs via a bridge
- Maintain persistent memory across sessions
- Run in a secure plan mode before executing actions
- Support voice input, vim mode, and remote sessions

---

## 3. Tech Stack

| Category | Technology |
|---|---|
| Runtime | [Bun](https://bun.sh) |
| Language | TypeScript (strict) |
| Terminal UI | [React](https://react.dev) + [Ink](https://github.com/vadimdemedes/ink) |
| CLI Parsing | [Commander.js](https://github.com/tj/commander.js) (extra-typings) |
| Schema Validation | [Zod v4](https://zod.dev) |
| Code Search | [ripgrep](https://github.com/BurntSushi/ripgrep) (via GrepTool) |
| Protocols | [MCP SDK](https://modelcontextprotocol.io), LSP |
| API | [Anthropic SDK](https://docs.anthropic.com) |
| Telemetry | OpenTelemetry + gRPC |
| Feature Flags | GrowthBook |
| Auth | OAuth 2.0, JWT, macOS Keychain |
| Layout Engine | Yoga (via `native-ts/`) |
| Color Diff | Custom `color-diff` in `native-ts/` |
| Proxy | Custom `upstreamproxy/` module |

---

## 4. Repository Structure

```
claude-code/
├── README.md
├── KNOWLEDGE_BASE.md
└── src/
    ├── main.tsx                    # CLI entry point
    ├── commands.ts                 # Command registry & dispatcher
    ├── tools.ts                    # Tool registry & management
    ├── Tool.ts                     # Base tool type definitions (~29K lines)
    ├── QueryEngine.ts              # LLM API engine (~46K lines)
    ├── context.ts                  # System/user context collection
    ├── cost-tracker.ts             # Token usage & cost tracking
    ├── costHook.tsx                # React hook for cost monitoring
    ├── history.ts                  # Conversation history management
    ├── query.ts                    # Query pipeline orchestration
    ├── tasks.ts                    # Task management system
    ├── Task.ts                     # Task type definitions
    ├── replLauncher.tsx            # REPL session launcher
    ├── dialogLaunchers.tsx         # Dialog UI initiators
    ├── interactiveHelpers.tsx      # Interactive UI helpers
    ├── ink.ts                      # Ink renderer configuration
    ├── setup.ts                    # Initialization & setup logic
    ├── projectOnboardingState.ts   # Onboarding state management
    │
    ├── commands/                   # Slash command implementations
    ├── tools/                      # Agent tool implementations
    ├── components/                 # Ink UI components (~140 files)
    ├── hooks/                      # React hooks (~71 files)
    ├── services/                   # External service integrations
    ├── utils/                      # Utility functions (200+ files)
    ├── types/                      # TypeScript type definitions
    ├── context/                    # React context providers
    ├── constants/                  # Configuration constants (21 files)
    ├── schemas/                    # Zod validation schemas
    │
    ├── bridge/                     # IDE integration bridge (VS Code, JetBrains)
    ├── coordinator/                # Multi-agent coordinator
    ├── plugins/                    # Plugin system
    ├── skills/                     # Skill system
    ├── keybindings/                # Keybinding configuration
    ├── vim/                        # Vim mode editor
    ├── voice/                      # Voice input subsystem
    ├── remote/                     # Remote session support
    ├── server/                     # Server mode (WebSocket/API)
    ├── memdir/                     # Memory directory (persistent memory)
    ├── tasks/                      # Task implementations
    ├── state/                      # State management & persistence
    ├── migrations/                 # Config version migrations
    ├── entrypoints/                # Initialization entry points
    ├── ink/                        # Custom Ink renderer wrapper
    ├── buddy/                      # Companion sprite (Easter egg)
    ├── native-ts/                  # Native TypeScript utilities (Yoga, color-diff)
    ├── outputStyles/               # Terminal output styling
    ├── query/                      # Query pipeline processing
    ├── upstreamproxy/              # Proxy configuration
    ├── bootstrap/                  # API preconnect utilities
    ├── cli/                        # CLI infrastructure (handlers, transports)
    ├── assistant/                  # AI assistant coordination logic
    └── moreright/                  # Extended/additional features
```

---

## 5. Core Root Files

### `main.tsx`
Commander.js-based CLI parser + React/Ink renderer initialization. On startup it:
- Calls `startMdmRawRead()` and `startKeychainPrefetch()` as side-effects before heavy imports
- Conditionally loads coordinator mode or assistant mode via feature flags
- Initializes telemetry, GrowthBook feature flags, and OAuth token prefetch in parallel
- Sets up Commander.js commands and delegates to the appropriate screen/REPL launcher

### `QueryEngine.ts` (~46K lines)
The core engine for all LLM API calls. Responsibilities:
- Streaming API responses via Anthropic SDK
- Tool-call loops (call → execute → observe cycles)
- Thinking mode (extended reasoning) support
- Retry logic with exponential backoff
- Token counting and context window management
- Prompt cache break detection
- Rate-limit handling and mock rate limits for testing

### `Tool.ts` (~29K lines)
Defines base types and interfaces for all tools:
- `InputSchema` — JSON schema for tool inputs (uses Zod internally)
- `PermissionModel` — defines what permissions a tool requires
- `ProgressState` types — streaming progress updates
- Tool execution contracts and response types

### `commands.ts` (~25K lines)
Manages registration and execution of all slash commands:
- Conditional imports per environment (bridge mode, coordinator mode, etc.)
- Plugin-contributed commands merged at runtime
- MCP server-contributed commands merged at runtime

### `tools.ts`
Manages registration and lifecycle of all agent tools:
- Merges built-in tools, MCP tools, and LSP tools
- Applies feature-flag gating per tool
- Provides hooks for tool discovery and deferred loading

### `context.ts`
Collects system and user environment context:
- `getSystemPromptInjection()` / `setSystemPromptInjection()` for debug injection
- `getGitStatus()` — memoized git status query
- Diagnostic logging for performance monitoring

### `history.ts`
Conversation history management:
- Stores and retrieves turn history for a session
- Supports session restore and branching

### `cost-tracker.ts` / `costHook.tsx`
Token usage and cost tracking:
- Tracks input/output/cache tokens per turn
- Computes running cost estimates
- Provides React hook interface for UI components

---

## 6. Tool System

Each tool in `src/tools/` is a self-contained directory (or module) defining:
- **Input schema** (JSON Schema / Zod)
- **Permission model** (what needs user approval)
- **Execution logic** (the actual implementation)
- **Progress state types** (for streaming UI updates)

### Complete Tool List

| Tool | Directory | Description |
|---|---|---|
| `BashTool` | `tools/BashTool/` | Shell command execution with streaming output |
| `FileReadTool` | `tools/FileReadTool/` | File reading (text, images, PDFs, Jupyter notebooks) |
| `FileWriteTool` | `tools/FileWriteTool/` | File creation and overwrite |
| `FileEditTool` | `tools/FileEditTool/` | Partial file modification (string replacement) |
| `GlobTool` | `tools/GlobTool/` | File pattern matching search |
| `GrepTool` | `tools/GrepTool/` | ripgrep-based content search |
| `WebFetchTool` | `tools/WebFetchTool/` | Fetch URL content and convert to Markdown |
| `WebSearchTool` | `tools/WebSearchTool/` | Web search via configured provider |
| `AgentTool` | `tools/AgentTool/` | Spawn a sub-agent for delegated tasks |
| `SkillTool` | `tools/SkillTool/` | Execute a named skill workflow |
| `MCPTool` | `tools/MCPTool/` | Invoke an MCP server tool |
| `LSPTool` | `tools/LSPTool/` | Language Server Protocol queries |
| `NotebookEditTool` | `tools/NotebookEditTool/` | Jupyter notebook cell editing |
| `TaskCreateTool` | `tools/TaskCreateTool/` | Create a new task entry |
| `TaskUpdateTool` | `tools/TaskUpdateTool/` | Update a task entry |
| `SendMessageTool` | `tools/SendMessageTool/` | Inter-agent message passing |
| `TeamCreateTool` | `tools/TeamCreateTool/` | Spawn a team of parallel agents |
| `TeamDeleteTool` | `tools/TeamDeleteTool/` | Dissolve a team of agents |
| `EnterPlanModeTool` | `tools/EnterPlanModeTool/` | Switch to plan-only mode |
| `ExitPlanModeTool` | `tools/ExitPlanModeTool/` | Exit plan mode |
| `EnterWorktreeTool` | `tools/EnterWorktreeTool/` | Isolate work in a git worktree |
| `ExitWorktreeTool` | `tools/ExitWorktreeTool/` | Exit git worktree isolation |
| `ToolSearchTool` | `tools/ToolSearchTool/` | Deferred/lazy tool discovery |
| `CronCreateTool` | `tools/CronCreateTool/` | Create a scheduled trigger |
| `RemoteTriggerTool` | `tools/RemoteTriggerTool/` | Invoke a remote trigger |
| `SleepTool` | `tools/SleepTool/` | Wait (used in proactive/daemon mode) |
| `SyntheticOutputTool` | `tools/SyntheticOutputTool/` | Generate structured synthetic output |

### `src/tools/utils.ts`
Shared utilities for all tool implementations (path resolution, permission helpers, etc.).

---

## 7. Command System

Slash commands in `src/commands/` are user-facing actions invoked with a `/` prefix in the REPL.

### Commands in `src/commands/` (root-level files)

| File | Command / Purpose |
|---|---|
| `advisor.ts` | `/advisor` — AI advisor mode |
| `bridge-kick.ts` | `/bridge-kick` — force-reset IDE bridge |
| `brief.ts` | `/brief` — generate a brief summary of current session |
| `commit-push-pr.ts` | `/commit-push-pr` — commit, push, and open a PR in one step |
| `commit.ts` | `/commit` — create a git commit |
| `createMovedToPluginCommand.ts` | Placeholder shim for commands moved to plugins |
| `init-verifiers.ts` | `/init` verifier helpers |
| `init.ts` | `/init` — initialize Claude Code in a new project |
| `insights.ts` | `/insights` — display usage insights |
| `install.tsx` | `/install` — install a plugin or skill |
| `review.ts` | `/review` — AI code review |
| `security-review.ts` | `/security-review` — AI security review |
| `statusline.tsx` | Status line UI component for command display |
| `ultraplan.tsx` | `/ultraplan` — extended plan mode UI |
| `version.ts` | `/version` — display CLI version |

### Commands registered via `commands.ts` (full list includes)

| Command | Description |
|---|---|
| `/commit` | Create a git commit |
| `/review` | Code review |
| `/compact` | Compress conversation context |
| `/mcp` | MCP server management |
| `/config` | Settings management |
| `/doctor` | Environment diagnostics |
| `/login` / `/logout` | OAuth authentication |
| `/memory` | Persistent memory management |
| `/skills` | Skill management |
| `/tasks` | Task management |
| `/vim` | Vim mode toggle |
| `/diff` | View current changes |
| `/cost` | Check token usage cost |
| `/theme` | Change terminal theme |
| `/context` | Context window visualization |
| `/pr_comments` | View PR review comments |
| `/resume` | Restore a previous session |
| `/share` | Share current session |
| `/desktop` | Hand off to desktop app |
| `/mobile` | Hand off to mobile app |
| `/plan` | Enter collaborative plan mode |
| `/advisor` | Enter advisor mode |
| `/insights` | Usage insights |
| `/install` | Install plugin or skill |
| `/brief` | Generate session brief |
| `/ultraplan` | Extended plan mode |
| `/security-review` | Security-focused code review |
| `/version` | Show version info |
| `/init` | Initialize Claude Code in project |

---

## 8. Service Layer

The `src/services/` directory contains ~122 files organized into sub-packages for external integrations.

### API Services (`src/services/api/`)

| File | Purpose |
|---|---|
| `client.ts` | Anthropic API client configuration and initialization |
| `claude.ts` | Claude API request/response handling |
| `bootstrap.ts` | API preconnect and bootstrap sequence |
| `filesApi.ts` | Files API for uploading/managing file attachments |
| `usage.ts` | Usage statistics reporting |
| `errors.ts` | API error type definitions |
| `errorUtils.ts` | Error parsing and formatting |
| `withRetry.ts` | Retry wrapper with exponential backoff |
| `logging.ts` | API request/response logging |
| `grove.ts` | Grove (internal Anthropic) API integration |
| `sessionIngress.ts` | Session ingress management |
| `overageCreditGrant.ts` | Credit grant for overage handling |
| `firstTokenDate.ts` | First-token latency tracking |
| `promptCacheBreakDetection.ts` | Detect prompt cache invalidation |
| `adminRequests.ts` | Admin API endpoints |
| `referral.ts` | Referral system integration |
| `ultrareviewQuota.ts` | Ultra review quota management |
| `emptyUsage.ts` | Empty usage object factory |
| `metricsOptOut.ts` | Metrics opt-out handling |
| `dumpPrompts.ts` | Debug utility for prompt inspection |

### Analytics Services (`src/services/analytics/`)

| File | Purpose |
|---|---|
| `growthbook.ts` | GrowthBook feature flag client |
| `config.ts` | Analytics configuration |
| `index.ts` | Analytics module entry point |
| `firstPartyEventLogger.ts` | First-party event logging |
| `firstPartyEventLoggingExporter.ts` | OTLP exporter for events |
| `datadog.ts` | Datadog integration |
| `metadata.ts` | Analytics metadata helpers |
| `sink.ts` | Analytics event sink |
| `sinkKillswitch.ts` | Emergency killswitch for analytics |

### MCP Services (`src/services/mcp/`)

| File | Purpose |
|---|---|
| `client.ts` | MCP client implementation |
| `config.ts` | MCP server configuration |
| `MCPConnectionManager.tsx` | Connection lifecycle management |
| `InProcessTransport.ts` | In-process MCP transport |
| `SdkControlTransport.ts` | SDK control plane transport |
| `auth.ts` | MCP authentication |
| `channelAllowlist.ts` | Allowed channel management |
| `channelNotification.ts` | Channel notification handling |
| `channelPermissions.ts` | Channel permission model |
| `claudeai.ts` | Claude.ai MCP integration |
| `elicitationHandler.ts` | Tool elicitation handling |
| `envExpansion.ts` | Environment variable expansion in configs |
| `headersHelper.ts` | Custom header injection |
| `normalization.ts` | Tool name/schema normalization |
| `oauthPort.ts` | OAuth port management for MCP |
| `officialRegistry.ts` | Official MCP server registry |
| `types.ts` | MCP type definitions |
| `useManageMCPConnections.ts` | React hook for connection management |
| `utils.ts` | MCP utilities |
| `vscodeSdkMcp.ts` | VS Code MCP SDK integration |
| `xaa.ts` / `xaaIdpLogin.ts` | XAA identity provider login |
| `mcpStringUtils.ts` | String utilities for MCP |

### OAuth Services (`src/services/oauth/`)

| File | Purpose |
|---|---|
| `index.ts` | OAuth module entry point |
| `client.ts` | OAuth 2.0 client |
| `auth-code-listener.ts` | Authorization code callback listener |
| `crypto.ts` | PKCE code verifier/challenge generation |
| `getOauthProfile.ts` | Fetch user profile from OAuth |

### LSP Services (`src/services/lsp/`)

| File | Purpose |
|---|---|
| `manager.ts` | LSP server lifecycle manager |
| `LSPServerManager.ts` | LSP server pool manager |
| `LSPServerInstance.ts` | Individual LSP server instance |
| `LSPClient.ts` | LSP client implementation |
| `LSPDiagnosticRegistry.ts` | LSP diagnostics registry |
| `config.ts` | LSP configuration |
| `passiveFeedback.ts` | Passive LSP feedback collection |

### Compact Services (`src/services/compact/`)

Conversation context compression to stay within token limits:

| File | Purpose |
|---|---|
| `compact.ts` | Main compact orchestration |
| `autoCompact.ts` | Automatic compaction trigger |
| `microCompact.ts` | Micro-compaction (small context windows) |
| `apiMicrocompact.ts` | API-based micro-compact |
| `sessionMemoryCompact.ts` | Session memory compaction |
| `grouping.ts` | Message grouping for compaction |
| `prompt.ts` | Compaction prompts |
| `compactWarningHook.ts` | Warning hooks for approaching limits |
| `compactWarningState.ts` | Warning state management |
| `postCompactCleanup.ts` | Post-compaction cleanup |
| `timeBasedMCConfig.ts` | Time-based micro-compact config |

### Other Services

| Service | Files | Purpose |
|---|---|---|
| `plugins/` | `PluginInstallationManager.ts`, `pluginCliCommands.ts`, `pluginOperations.ts` | Plugin lifecycle management |
| `policyLimits/` | `index.ts`, `types.ts` | Organization policy limit enforcement |
| `remoteManagedSettings/` | `index.ts`, `securityCheck.tsx`, `syncCache.ts`, `syncCacheState.ts`, `types.ts` | MDM/remote-managed settings |
| `settingsSync/` | `index.ts`, `types.ts` | Settings synchronization |
| `teamMemorySync/` | `index.ts`, `secretScanner.ts`, `teamMemSecretGuard.ts`, `types.ts`, `watcher.ts` | Team memory sync & secret scanning |
| `tips/` | `tipHistory.ts`, `tipRegistry.ts`, `tipScheduler.ts` | In-app tips system |
| `autoDream/` | `autoDream.ts`, `config.ts`, `consolidationLock.ts`, `consolidationPrompt.ts` | Auto-dream (proactive background agent) |
| `extractMemories/` | `extractMemories.ts`, `prompts.ts` | Automatic memory extraction from conversations |
| `agentSummary/` | `agentSummary.ts` | Agent run summary generation |
| `magicDocs/` | `magicDocs.ts`, `prompts.ts` | Magic documentation generation |
| `promptSuggestion/` | `promptSuggestion.ts`, `speculation.ts` | Predictive prompt suggestions |
| `sessionMemory/` | `sessionMemory.ts`, `sessionMemoryUtils.ts`, `prompts.ts` | Per-session persistent memory |
| `tools/` | `StreamingToolExecutor.ts`, `toolExecution.ts`, `toolHooks.ts`, `toolOrchestration.ts` | Tool execution engine |
| Single files | `tokenEstimation.ts`, `notifier.ts`, `voice.ts`, `voiceKeyterms.ts`, `voiceStreamSTT.ts`, `diagnosticTracking.ts`, `internalLogging.ts`, `vcr.ts`, `preventSleep.ts`, `rateLimitMessages.ts`, `awaySummary.ts`, `claudeAiLimits.ts`, `claudeAiLimitsHook.ts`, `mcpServerApproval.tsx`, `mockRateLimits.ts`, `rateLimitMocking.ts` | Miscellaneous services |

---

## 9. Component Library

The `src/components/` directory contains ~114 React/Ink components organized into subdirectories.

### Key Top-Level Components

| Component | Purpose |
|---|---|
| `App.tsx` | Root application component |
| `AgentProgressLine.tsx` | Agent execution progress display |
| `ApproveApiKey.tsx` | API key approval dialog |
| `AutoUpdater.tsx` / `AutoUpdaterWrapper.tsx` | Automatic update UI |
| `BashModeProgress.tsx` | Bash execution progress |
| `BridgeDialog.tsx` | IDE bridge connection dialog |
| `BypassPermissionsModeDialog.tsx` | Bypass permissions confirmation |
| `CompactSummary.tsx` | Conversation compaction summary |
| `ContextVisualization.tsx` | Token/context window visualization |
| `CoordinatorAgentStatus.tsx` | Multi-agent coordinator status |
| `CostThresholdDialog.tsx` | Cost threshold warning dialog |
| `DesktopHandoff.tsx` | Desktop app handoff flow |
| `DevBar.tsx` | Developer debug bar |
| `DiagnosticsDisplay.tsx` | Environment diagnostics display |
| `EffortIndicator.ts` / `EffortCallout.tsx` | Effort estimation display |
| `ExitFlow.tsx` | Application exit flow |
| `BaseTextInput.tsx` | Base text input component |
| `AutoModeOptInDialog.tsx` | Auto-mode opt-in confirmation |
| `AwsAuthStatusBox.tsx` | AWS authentication status |
| `ChannelDowngradeDialog.tsx` | Plan downgrade dialog |
| `ClaudeInChromeOnboarding.tsx` | Chrome extension onboarding |
| `ClaudeMdExternalIncludesDialog.tsx` | External includes config dialog |
| `ClickableImageRef.tsx` | Clickable image reference display |
| `ConfigurableShortcutHint.tsx` | Configurable keyboard shortcut hints |
| `ConsoleOAuthFlow.tsx` | Terminal OAuth flow UI |
| `ContextSuggestions.tsx` | Context-aware suggestions |
| `CtrlOToExpand.tsx` | Keyboard shortcut hint component |

### Component Subdirectories

| Subdirectory | Contents |
|---|---|
| `agents/` | Sub-agent UI components |
| `design-system/` | Core design system primitives |
| `diff/` | Diff visualization components |
| `grove/` | Grove-specific UI |
| `hooks/` | Hook-based component helpers |
| `mcp/` | MCP server management UI |
| `memory/` | Memory management UI |
| `messages/` | Chat message rendering |
| `permissions/` | Permission prompt components |
| `sandbox/` | Sandbox environment UI |
| `shell/` | Shell output rendering |
| `skills/` | Skill management UI |
| `tasks/` | Task management UI |
| `teams/` | Team agent management UI |
| `ui/` | Generic UI primitives |
| `wizard/` | Multi-step wizard UI |

---

## 10. React Hooks

The `src/hooks/` directory contains 71 custom React hooks:

### Input & Navigation Hooks
| Hook | Purpose |
|---|---|
| `useTextInput.ts` | Manages text input state |
| `useInputBuffer.ts` | Input buffer management |
| `useArrowKeyHistory.tsx` | History navigation with arrow keys |
| `useHistorySearch.ts` | Search through command history |
| `useTypeahead.tsx` | Typeahead/autocomplete support |
| `useSearchInput.ts` | Search input state |
| `useVimInput.ts` | Vim mode input handling |
| `usePasteHandler.ts` | Clipboard paste handling |
| `useCopyOnSelect.ts` | Copy-on-select behavior |
| `useDoublePress.ts` | Double-keypress detection |
| `useGlobalKeybindings.tsx` | Global keyboard shortcut binding |
| `useCommandKeybindings.tsx` | Command-specific keybindings |
| `useExitOnCtrlCD.ts` / `useExitOnCtrlCDWithKeybindings.ts` | Exit on Ctrl+C/D |

### Session & State Hooks
| Hook | Purpose |
|---|---|
| `useSettings.ts` / `useSettingsChange.ts` | Settings read/change |
| `useMainLoopModel.ts` | Main conversation loop model |
| `useAssistantHistory.ts` | Assistant turn history |
| `useCommandQueue.ts` | Command queue processing |
| `useQueueProcessor.ts` | Queue item processing |
| `useRemoteSession.ts` | Remote session state |
| `useReplBridge.tsx` | REPL bridge state |
| `useSessionBackgrounding.ts` | Session backgrounding detection |
| `useFileHistorySnapshotInit.ts` | File history snapshot initialization |
| `useDynamicConfig.ts` | Dynamic config change detection |
| `useLogMessages.ts` | Log message collection |
| `useMemoryUsage.ts` | Memory usage monitoring |
| `useDeferredHookMessages.ts` | Deferred hook message processing |

### Tool & Permission Hooks
| Hook | Purpose |
|---|---|
| `useCanUseTool.tsx` | Check if tool use is permitted |
| `useCancelRequest.ts` | Cancel in-flight API request |
| `useMergedTools.ts` | Merge built-in + MCP + LSP tools |
| `useMergedCommands.ts` | Merge built-in + plugin commands |
| `useMergedClients.ts` | Merge multiple API clients |

### IDE Integration Hooks
| Hook | Purpose |
|---|---|
| `useIDEIntegration.tsx` | VS Code / JetBrains integration state |
| `useIdeAtMentioned.ts` | IDE `@`-mention handling |
| `useIdeConnectionStatus.ts` | IDE connection status |
| `useIdeLogging.ts` | IDE log forwarding |
| `useIdeSelection.ts` | IDE selection/cursor tracking |
| `useDiffInIDE.ts` | Show diffs in IDE |
| `useDiffData.ts` | Diff data computation |

### Notification & UI Hooks
| Hook | Purpose |
|---|---|
| `useUpdateNotification.ts` | CLI update notifications |
| `useChromeExtensionNotification.tsx` | Chrome extension prompts |
| `useOfficialMarketplaceNotification.tsx` | Marketplace notification |
| `useClaudeCodeHintRecommendation.tsx` | Usage hints |
| `useLspPluginRecommendation.tsx` | LSP plugin recommendations |
| `usePluginRecommendationBase.tsx` | Plugin recommendation base logic |
| `useClipboardImageHint.ts` | Clipboard image paste hint |
| `useIssueFlagBanner.ts` | Issue flag banner display |
| `useBlink.ts` | Blinking cursor/element |
| `useMinDisplayTime.ts` | Minimum display duration |
| `useNotifyAfterTimeout.ts` | Delayed notification |
| `useElapsedTime.ts` | Elapsed time tracking |
| `useAfterFirstRender.ts` | Post-first-render callback |
| `useTerminalSize.ts` | Terminal dimensions |
| `useVirtualScroll.ts` | Virtual scroll for large lists |

### Feature-Specific Hooks
| Hook | Purpose |
|---|---|
| `useVoice.ts` / `useVoiceEnabled.ts` / `useVoiceIntegration.tsx` | Voice input |
| `useSwarmInitialization.ts` / `useSwarmPermissionPoller.ts` | Agent swarm setup |
| `useTaskListWatcher.ts` / `useTasksV2.ts` | Task list management |
| `useScheduledTasks.ts` | Scheduled/cron task management |
| `usePrStatus.ts` | Pull request status |
| `useSkillImprovementSurvey.ts` / `useSkillsChange.ts` | Skill management |
| `useManagePlugins.ts` | Plugin management |
| `usePromptSuggestion.ts` | Prompt suggestion display |
| `usePromptsFromClaudeInChrome.tsx` | Chrome extension prompts |
| `useMailboxBridge.ts` / `useInboxPoller.ts` | Mailbox/inbox polling |
| `useAwaySummary.ts` | Away-mode session summary |
| `useTurnDiffs.ts` | Per-turn diff tracking |
| `useDirectConnect.ts` | Direct API connection mode |
| `useApiKeyVerification.ts` | API key validity check |
| `useSSHSession.ts` | SSH session management |
| `useBackgroundTaskNavigation.ts` | Background task navigation |
| `useTeammateViewAutoExit.ts` | Team agent view exit logic |
| `useTeleportResume.tsx` | Teleport-based session resume |
| `useTimeout.ts` | Timeout utility hook |

### Suggestion Hooks
| File | Purpose |
|---|---|
| `fileSuggestions.ts` | File path auto-suggestions |
| `unifiedSuggestions.ts` | Unified suggestion engine |
| `renderPlaceholder.ts` | Placeholder rendering |

---

## 11. Utility Library

The `src/utils/` directory contains 200+ utility files across many categories:

### Core Utilities
| File/Dir | Purpose |
|---|---|
| `array.ts` | Array helpers |
| `api.ts` | API call helpers |
| `auth.ts` | Authentication utilities |
| `config.ts` | Config read/write helpers |
| `crypto.ts` | Cryptographic utilities |
| `diff.ts` | Diff computation |
| `env.ts` | Environment variable access |
| `file.ts` | File I/O helpers |
| `glob.ts` | Glob pattern utilities |
| `hash.ts` | Hashing utilities |
| `http.ts` | HTTP request helpers |
| `markdown.ts` | Markdown parsing/rendering |
| `pdf.ts` | PDF text extraction |
| `xml.ts` | XML parsing helpers |
| `yaml.ts` | YAML parsing helpers |

### Shell & Process
| File/Dir | Purpose |
|---|---|
| `bash/` | Bash execution helpers |
| `powershell/` | PowerShell execution helpers |
| `shell/` | Cross-platform shell utilities |
| `ShellCommand.ts` | Shell command abstraction |
| `Shell.ts` | Shell instance management |
| `process.ts` | Process management utilities |

### Git
| File/Dir | Purpose |
|---|---|
| `git.ts` | Git operation helpers |
| `gitDiff.ts` | Git diff parsing |
| `gitSettings.ts` | Git settings management |
| `github/` | GitHub API helpers |

### IDE & Terminal
| File | Purpose |
|---|---|
| `ide.ts` | IDE integration helpers |
| `editor.ts` | Editor launch utilities |
| `terminal.ts` | Terminal capability detection |
| `idePathConversion.ts` | IDE ↔ filesystem path conversion |

### Session Management
| File | Purpose |
|---|---|
| `sessionStart.ts` | Session startup logic |
| `sessionRestore.ts` | Session restore/resume |
| `sessionState.ts` | Session state management |
| `sessionStorage.ts` | Session persistence |

### Context & Memory
| File | Purpose |
|---|---|
| `queryContext.ts` | LLM query context building |
| `analyzeContext.ts` | Context analysis helpers |
| `contextAnalysis.ts` | Context window analysis |
| `contextSuggestions.ts` | Context-aware suggestions |

### Media & Display
| File | Purpose |
|---|---|
| `ansiToSvg.ts` | Convert ANSI terminal output to SVG |
| `ansiToPng.ts` | Convert ANSI terminal output to PNG |
| `asciicast.ts` | Asciinema cast file generation |
| `imageStore.ts` | In-session image caching |

### Skills Utilities (`src/utils/skills/`)
Helpers for skill loading, validation, and execution.

---

## 12. Bridge System (IDE Integration)

The `src/bridge/` directory (30 files) implements a bidirectional communication layer between
IDE extensions (VS Code, JetBrains) and the Claude Code CLI.

### Core Bridge Files

| File | Purpose |
|---|---|
| `bridgeMain.ts` | Bridge main loop and entry point |
| `bridgeMessaging.ts` | Message protocol definitions and dispatching |
| `bridgePermissionCallbacks.ts` | Permission callback handling for IDE-initiated actions |
| `bridgeApi.ts` | Bridge API endpoints |
| `bridgeConfig.ts` | Bridge configuration |
| `bridgeEnabled.ts` | Bridge feature-flag check |
| `bridgeDebug.ts` | Bridge debugging utilities |
| `bridgeUI.ts` | Bridge UI components |
| `bridgePointer.ts` | Bridge instance pointer management |
| `bridgeStatusUtil.ts` | Bridge status helpers |

### Session Management
| File | Purpose |
|---|---|
| `replBridge.ts` | REPL-to-bridge session connection |
| `replBridgeHandle.ts` | REPL bridge handle management |
| `replBridgeTransport.ts` | REPL bridge transport protocol |
| `sessionRunner.ts` | IDE-initiated session execution |
| `createSession.ts` | New session creation via bridge |
| `codeSessionApi.ts` | Code session API surface |
| `sessionIdCompat.ts` | Session ID format compatibility |

### Transport & Auth
| File | Purpose |
|---|---|
| `jwtUtils.ts` | JWT-based authentication for bridge messages |
| `trustedDevice.ts` | Trusted device validation |
| `workSecret.ts` | Work secret management |
| `initReplBridge.ts` | REPL bridge initialization |

### Configuration & Remote
| File | Purpose |
|---|---|
| `pollConfig.ts` | Config polling loop |
| `pollConfigDefaults.ts` | Default polling configuration |
| `remoteBridgeCore.ts` | Remote bridge connection |
| `envLessBridgeConfig.ts` | Bridge config without env vars |
| `capacityWake.ts` | Capacity-based wake events |
| `flushGate.ts` | Message flush gating |
| `inboundAttachments.ts` | Incoming file attachment handling |
| `inboundMessages.ts` | Incoming message handling |
| `debugUtils.ts` | Bridge debug utilities |
| `types.ts` | Bridge type definitions |

---

## 13. Coordinator & Multi-Agent System

### `src/coordinator/coordinatorMode.ts`
The single file managing multi-agent coordinator mode. Enables:
- **Team creation** via `TeamCreateTool` — spawns parallel sub-agents
- **Agent swarms** — multiple agents working concurrently
- **Task delegation** via `AgentTool`
- **Inter-agent messaging** via `SendMessageTool`
- **Task management** via `TaskCreateTool` / `TaskUpdateTool`

### Swarm Hooks (`src/hooks/`)
- `useSwarmInitialization.ts` — initializes swarm context and agent registry
- `useSwarmPermissionPoller.ts` — polls for permissions required by swarm agents

### Coordinator Components (`src/components/`)
- `CoordinatorAgentStatus.tsx` — displays status of all agents in a swarm

### Task System (`src/tasks/`)
Four task implementation types:
- `Dream` tasks — proactive background agent tasks
- `Local` tasks — local machine execution tasks
- `Remote` tasks — remote execution tasks
- `Teammate` tasks — tasks delegated to teammate agents

---

## 14. Skills System

Skills are reusable, named workflows that Claude Code can execute via `SkillTool`.

### Files

| File/Dir | Purpose |
|---|---|
| `src/skills/bundled/` | Built-in bundled skills |
| `src/skills/bundledSkills.ts` | Registry of bundled skills |
| `src/skills/loadSkillsDir.ts` | Load custom skills from a directory |
| `src/skills/mcpSkillBuilders.ts` | Build skills from MCP server tool definitions |

### `src/utils/skills/`
Utilities for skill discovery, validation, schema conversion, and execution.

### User Skills
Users can add custom skills by placing skill definition files in the configured skills directory.
Skills contributed by MCP servers are automatically discovered and registered.

---

## 15. Plugin System

### Files

| File/Dir | Purpose |
|---|---|
| `src/plugins/` | Plugin implementations directory |
| `src/services/plugins/PluginInstallationManager.ts` | Plugin download/install lifecycle |
| `src/services/plugins/pluginCliCommands.ts` | CLI commands contributed by plugins |
| `src/services/plugins/pluginOperations.ts` | Plugin enable/disable/update operations |

### Plugin Architecture
- Plugins can contribute new **slash commands**, **tools**, and **UI components**
- Installed via `/install` command or `pluginOperations.ts`
- Commands from plugins are merged at runtime via `useMergedCommands.ts`
- Tools from plugins are merged via `useMergedTools.ts`
- Some built-in commands have been migrated to first-party plugins (see `createMovedToPluginCommand.ts`)

---

## 16. Permission System

Every tool invocation passes through the permission system in `src/hooks/toolPermission/`.

### Permission Modes

| Mode | Behavior |
|---|---|
| `default` | Prompt user for approval on first use of each tool |
| `plan` | Block all tool execution; only allow planning |
| `bypassPermissions` | Skip all permission checks (trusted environments) |
| `auto` | Automatically approve based on configured rules |

### Key Files
- `useCanUseTool.tsx` — hook that enforces permission checks per-tool per-invocation
- `bridgePermissionCallbacks.ts` — handles permission dialogs routed to IDE
- `BypassPermissionsModeDialog.tsx` — confirmation dialog for enabling bypass mode
- `src/components/permissions/` — permission UI components

---

## 17. Memory & State Management

### Persistent Memory (`src/memdir/`)
Long-lived memory stored in the user's memory directory, persisting across sessions.

### Session Memory (`src/services/sessionMemory/`)
| File | Purpose |
|---|---|
| `sessionMemory.ts` | Per-session ephemeral memory |
| `sessionMemoryUtils.ts` | Utilities for session memory |
| `prompts.ts` | Prompts for memory extraction |

### Memory Extraction (`src/services/extractMemories/`)
| File | Purpose |
|---|---|
| `extractMemories.ts` | Automatically extract key facts from conversations |
| `prompts.ts` | Prompts for extraction |

### Team Memory Sync (`src/services/teamMemorySync/`)
| File | Purpose |
|---|---|
| `index.ts` | Team memory sync entry point |
| `watcher.ts` | File watcher for memory changes |
| `secretScanner.ts` | Scan memory for accidentally included secrets |
| `teamMemSecretGuard.ts` | Guard memory sync against secret leakage |
| `types.ts` | Type definitions |

### State Management (`src/state/`)
Global application state with persistence. Used for configuration, session metadata, and feature state.

### History (`src/history.ts`)
Manages the conversation turn history for the active session, including branching and resume support.

---

## 18. Voice & Vim Subsystems

### Voice (`src/voice/`)
Voice input subsystem supporting:
- Voice recording from microphone
- Streaming speech-to-text (STT) transcription
- Voice keyterm detection (`voiceKeyterms.ts`)
- Voice stream STT (`voiceStreamSTT.ts`)
- Activated via feature flag `VOICE_MODE`

Related hooks:
- `useVoice.ts` — voice recording state
- `useVoiceEnabled.ts` — feature detection
- `useVoiceIntegration.tsx` — full voice integration

### Vim Mode (`src/vim/`)
Full Vim/Vi keybinding support for the REPL input:
- Normal / Insert / Visual mode emulation
- Configurable keybindings via `src/keybindings/`
- Toggle via `/vim` command or keybinding

Related hook:
- `useVimInput.ts` — Vim input handling

### Keybindings (`src/keybindings/`)
Configurable keyboard shortcut definitions. Supports:
- Default system keybindings
- Vim mode keybindings
- Custom user keybindings

---

## 19. Server & Remote Modes

### Server Mode (`src/server/`)
Runs Claude Code as a WebSocket/HTTP server for:
- Programmatic API access
- Integration with external orchestration systems
- Multi-client session sharing

### Remote Sessions (`src/remote/`)
Enables Claude Code to run on a remote machine while the UI renders locally.
Related hooks:
- `useRemoteSession.ts` — remote session state management
- `useSSHSession.ts` — SSH tunnel management

### CLI Infrastructure (`src/cli/`)
Lower-level CLI handlers, transport adapters, and structured I/O for non-interactive/piped usage.

### Entrypoints (`src/entrypoints/`)
SDK integration entry points for embedding Claude Code in other applications.

---

## 20. Feature Flags

Dead code is eliminated at build time via Bun's `bun:bundle` feature flags:

```typescript
import { feature } from 'bun:bundle'

// If flag is false, code is stripped completely from the bundle
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null
```

### Known Feature Flags

| Flag | Feature |
|---|---|
| `VOICE_MODE` | Voice input subsystem |
| `PROACTIVE` | Proactive/auto-dream background agent |
| `KAIROS` | Kairos scheduling system |
| `BRIDGE_MODE` | IDE bridge communication |
| `DAEMON` | Daemon/background process mode |
| `AGENT_TRIGGERS` | Remote/cron agent triggers |
| `MONITOR_TOOL` | Monitoring tool |

---

## 21. Constants & Configuration Schemas

### Constants (`src/constants/`)

| File | Contents |
|---|---|
| `apiLimits.ts` | API rate limits and token limits |
| `betas.ts` | Beta feature identifiers |
| `common.ts` | Common constants |
| `cyberRiskInstruction.ts` | Security instruction prompts |
| `errorIds.ts` | Error identifier constants |
| `figures.ts` | Unicode figures / symbols |
| `files.ts` | Special file paths and names |
| `github-app.ts` | GitHub App configuration |
| `keys.ts` | Keyboard key constants |
| `messages.ts` | System message strings |
| `oauth.ts` | OAuth endpoint URLs and client IDs |
| `outputStyles.ts` | Output style constants |
| `product.ts` | Product name, version identifiers |
| `prompts.ts` | System prompts and prompt templates |
| `spinnerVerbs.ts` | Progress spinner action words |
| `system.ts` | System-level constants |
| `systemPromptSections.ts` | System prompt section identifiers |
| `toolLimits.ts` | Per-tool rate limits |
| `tools.ts` | Tool name constants |
| `turnCompletionVerbs.ts` | Turn completion action words |
| `xml.ts` | XML tag name constants |

### Schemas (`src/schemas/`)
Zod v4 schemas for all user-facing configuration:
- Global settings schema
- Project-level settings schema
- MCP server configuration schema
- Permission configuration schema

### Migrations (`src/migrations/`)
Version-based configuration migration scripts run on startup to upgrade config files from older versions.

---

## 22. Key Architecture Patterns

### Parallel Prefetch
Startup latency is minimized by prefetching expensive resources before module evaluation:
```typescript
// main.tsx — fired as import side-effects
startMdmRawRead()
startKeychainPrefetch()
// OAuth token and API preconnect run in parallel with heavy imports
```

### Lazy Loading
Heavy modules are deferred via dynamic `import()` until needed:
- OpenTelemetry (~400KB) — deferred until first telemetry event
- gRPC (~700KB) — deferred until first gRPC call
- Coordinator mode — loaded only when swarm is activated

### Tool-Call Loop
The `QueryEngine.ts` implements the agent loop:
1. Send messages to Claude API (streaming)
2. Receive tool-call requests in the response
3. Execute tools (with permission checks)
4. Append tool results to conversation
5. Repeat until no more tool calls

### Streaming Architecture
All API responses and tool outputs stream incrementally:
- `StreamingToolExecutor.ts` — executes tools and streams progress
- Ink UI renders incrementally from streaming state

### Agent Swarms
```
Main agent
  └── TeamCreateTool → spawns N sub-agents
        ├── SubAgent 1 → works on subtask A
        ├── SubAgent 2 → works on subtask B
        └── SubAgent 3 → works on subtask C
  └── coordinator/ manages synchronization
```

### Skill System Flow
```
User: "Run the deploy skill"
  → SkillTool invoked with skill name
  → loadSkillsDir.ts locates skill definition
  → Skill definition expanded into tool calls
  → Tool calls executed in sequence/parallel
```

### MCP Integration
```
Claude Code ↔ MCPConnectionManager ↔ MCP Server (any)
               ├── InProcessTransport (built-in servers)
               └── SdkControlTransport (external servers)
```

### Bridge Architecture
```
IDE Extension (VS Code/JetBrains)
    ↕ (JWT-authenticated WebSocket)
src/bridge/bridgeMain.ts
    ↕
REPL Session (Claude + Tools)
```

---

## 23. Notable Design Decisions

1. **Bun as runtime** — enables native TypeScript execution without transpilation, fast startup, and `bun:bundle` feature flags for dead code elimination.

2. **React + Ink for TUI** — declarative UI in the terminal using the same patterns as web development; ~140 components for rich terminal UX.

3. **Zod v4 for all schemas** — strict runtime validation for config files, tool inputs, and API responses.

4. **MCP as extension protocol** — Model Context Protocol allows any external server to contribute tools and resources to Claude Code, enabling a marketplace-like extensibility.

5. **JWT for bridge auth** — IDE ↔ CLI communication is authenticated via short-lived JWTs to prevent unauthorized tool invocation.

6. **Single `QueryEngine.ts`** — all LLM API logic in one large file (~46K lines) to keep the call stack shallow and enable fine-grained control over every aspect of the API interaction.

7. **Feature flags at bundle time** — `bun:bundle` feature flags allow shipping a single binary with optional subsystems (voice, daemon, bridge) that can be enabled/disabled without runtime overhead.

8. **Memory across sessions** — `src/memdir/` provides a git-tracked memory directory so persistent facts survive session restarts.

9. **Secret scanning in memory sync** — before syncing team memory, `secretScanner.ts` scans for accidentally included secrets to prevent credential leakage.

10. **Compact before context overflow** — `autoCompact.ts` triggers context compression proactively before the context window fills, preserving continuity without user intervention.

---

## 24. Disclaimer

This repository archives source code that was leaked from Anthropic's npm registry on **2026-03-31**.
All original source code is the property of [Anthropic](https://www.anthropic.com).

This document is provided for educational and archival purposes only.
