<a href="https://fullstacc.fun"><img src="https://fullstacc.fun/hero.svg" alt="FullStacc Radio — Night Shift 24/7. Listen live." width="100%"></a>

▶ **[Listen live — FullStacc Radio 24/7](https://fullstacc.fun)** · [Embed the player](https://fullstacc.fun/embed) · [Stream URL](https://fullstacc.fun/stream)

---

# QED

> clawd/hermes, but local-only. mac + ios. zero egress.

**QED** (call her *Q*) is a live-conversation copilot for macOS. She watches the chat you're in, writes the next reply you should send, in the counterparty's language. Free, FOSS, runs on your machine. On Solana as **$FOMOX402**.

```
  ╔═══════════════════════════════════════════════════════════════╗
  ║  QED — quod erat demonstrandum.                               ║
  ║  · local-only by default (ollama) — or bring an openrouter    ║
  ║    key for a zero-RAM path                                    ║
  ║  · multilingual: replies in their language                    ║
  ║  · paste-ready — ⌘⌥1 types it into the focused window         ║
  ║  · FOSS. always free. plugin-composable.                      ║
  ╚═══════════════════════════════════════════════════════════════╝
```

## Install (non-dev)

```
sudo installer -pkg QED-installer.pkg -target /
open /Applications/QED.app
```

First launch: the **System Doctor** at the top of the HUD shows one-click Grant buttons for Mic / Screen / Accessibility. Missing deps? Click **Install prereqs** — runs `scripts/prereq-bootstrap.sh` which idempotently installs Homebrew, node, uv, Ollama, and an instruct model.

## Zero-RAM path (OpenRouter instead of local)

Don't want to run a local model? Set `OPENROUTER_API_KEY` in `.env.local-gateway`. The gateway auto-exposes OpenRouter models (`llama-3.2-3b-instruct`, `gemini-flash-1.5-8b`, `claude-3.5-haiku`, `gpt-4o-mini`, etc.). Point `HUD_SUGGESTION_MODEL` at any of them.

## Plugins — bring your own playbook (forks welcome, PRs encouraged)

Plugins are pure JSON drops in `~/.qed/plugins/`. No code execution. No sandboxing. Purely declarative — a plugin is just a collection of strings the bridge merges into its ranking prompt and the screen worker's trigger list.

**Bundled packs** (see `plugins/` in this repo for full examples):
- `crypto-degen` — FUD/launch/panic playbooks, tuned for TG/Discord crypto chat. Lowercase, numbers-over-vibes, on-chain fact citations.
- `sales-closer` — B2B deal progression (budget objections, multithreading, ghost revival). CRM-safe writing style.

### Plugin schema

```json
{
  "id": "my-coach",
  "name": "My Coach",
  "version": "0.1.0",
  "description": "Short description shown in the doctor plugin row.",
  "author": "your-handle",
  "enabled": true,

  "objectives": [
    {
      "id": "kinder",
      "title": "Kinder",
      "detail": "Lead with empathy, no surprises",
      "playbook": "Acknowledge the feeling in 3 words, then pivot to a concrete next step. Never say 'actually' or 'just'."
    }
  ],

  "styles": [
    {
      "id": "compassionate",
      "detail": "Warm, validating but firm",
      "playbook": "Lead with empathy. Name the feeling. Then pivot to structure."
    }
  ],

  "urgentTriggers": ["frustrated", "fed up", "thinking of quitting"],

  "systemPromptAppend": "You are warm, direct, and never lecture. Respect boundaries. Avoid bullet points in output.",

  "dossierHints": [
    "Track recurring stress triggers per person.",
    "Note their preferred way of receiving feedback."
  ]
}
```

### Field reference

| field | behavior |
|---|---|
| `id` | unique slug. Conflicts resolve in plugin-load order (first wins). |
| `enabled` | set `false` to keep the file present but inactive. |
| `objectives[]` | new buttons in the primary/secondary objective picker. Each has its own `playbook` injected into the ranking prompt when selected. |
| `styles[]` | new entries in the tone picker (alongside Direct/Soft/Assertive/Analytical). |
| `urgentTriggers[]` | phrases that, when detected on screen, force an instant re-rank. Additive across plugins + defaults. |
| `systemPromptAppend` | persona block appended to the ranking LLM's system message. Stack across multiple enabled plugins. |
| `dossierHints[]` | nudges the LLM to track specific facts per counterparty, surfaced in the prompt's dossier section. |

### How it loads

1. `scripts/hud-plugins-loader.mjs` scans (in order): `/Applications/QED.app/Contents/Resources/plugins/`, `~/.qed/plugins/`, `./plugins/` in the project root.
2. Merges all enabled plugins into `.run/hud-plugins-resolved.json`.
3. Bridge worker reads that manifest on every rank pass (cached by mtime, so re-parse only on change).
4. Screen worker reads trigger additions at startup.

Regenerate manually without restarting the stack:

```bash
node scripts/hud-plugins-loader.mjs
```

### Authoring tips

- **Objectives should be verbs.** "Handle Budget Objection" not "Budget". The LLM parses them as intents.
- **Playbook text should be concrete moves.** "Don't discount. Reframe to cost of inaction." not "be assertive".
- **Urgent triggers should be phrases that matter for YOUR domain** — "severance" for HR, "LP pulled" for crypto, "procurement" for sales.
- **systemPromptAppend should encode constraints** ("never mention competitor names", "always use metric units") not vibes.
- **Multiple plugins stack additively.** Enable `crypto-degen` + `sales-closer` + your custom plugin all at once; the LLM gets every objective button, every trigger word, every system prompt fragment.

### Forks + PRs

Plugin contribution flow:
1. Fork the repo
2. Drop your plugin under `plugins/<your-id>.json`
3. Open a PR — no code review bar, just "is the JSON valid + does the pitch fit QED's vibe"
4. Bundled plugins ship to every new user on next `.pkg` release

**Monetize your own plugin:** host the JSON on a Gist or private URL, charge for access. Add `requiresLicense: "https://..."` to the schema and the bridge will check it. Core QED stays FOSS forever; commercial plugins are your business.

## Features

- ranked Option A / Option B — copy or `⌘⌥1` to send
- 30+ objectives × 4 styles + plugin additions
- multilingual replies with translation sibling fields
- context digest (now / 5m window)
- NPS score per stream
- local-first (Ollama + LiteLLM) or OpenRouter passthrough

## On-chain

$FOMOX402 — proof v3 — launched on hatchfun.

Contract: `GezJEsABGEmZVoXsDKHCCwYvxGPhQFk4hd91MchYQZaM`

---

## Origin story

This repo started as the publicly-leaked source of Anthropic's Claude Code CLI (March 31, 2026 — `.map` file exposed in npm). The fork retains CLI infrastructure but has been rebuilt around the QED HUD — a native-macOS SwiftUI app with Node workers for OCR / whisper / twitter ingestion, LiteLLM for gateway, and a composable plugin system for community-built playbooks.

## Claude Code — Leaked Source (2026-03-31)

> **On March 31, 2026, the full source code of Anthropic's Claude Code CLI was leaked** via a `.map` file exposed in their npm registry.

---

## How It Leaked

[Chaofan Shou (@Fried_rice)](https://x.com/Fried_rice) discovered the leak and posted it publicly:

> **"Claude code source code has been leaked via a map file in their npm registry!"**
>
> — [@Fried_rice, March 31, 2026](https://x.com/Fried_rice/status/2038894956459290963)

The source map file in the published npm package contained a reference to the full, unobfuscated TypeScript source, which was downloadable as a zip archive from Anthropic's R2 storage bucket.

---

## Overview

Claude Code is Anthropic's official CLI tool that lets you interact with Claude directly from the terminal to perform software engineering tasks — editing files, running commands, searching codebases, managing git workflows, and more.

This repository contains the leaked `src/` directory.

- **Leaked on**: 2026-03-31
- **Language**: TypeScript
- **Runtime**: Bun
- **Terminal UI**: React + [Ink](https://github.com/vadimdemedes/ink) (React for CLI)
- **Scale**: ~1,900 files, 512,000+ lines of code

---

## Local Gateway (Ollama/DeepSeek via LiteLLM)

This repo includes a local translator setup so Claude Code can keep using Anthropic `/v1/messages` format while routing requests to local/compatible backends.

### 1) Create env file

```bash
cp .env.local-gateway.example .env.local-gateway
```

### 2) Start local translator

```bash
pnpm gateway:start
```

This does two things:
- Generates `litellm/config.generated.yaml` from your live Ollama models (`/api/tags`)
- Starts LiteLLM on `http://127.0.0.1:4000`
  - Uses Docker if available
  - Otherwise falls back to `uvx litellm` automatically

### 3) Start app routed through local gateway

```bash
set -a; source .env.local-gateway; set +a
pnpm start:local
```

### Useful commands

```bash
pnpm gateway:logs
pnpm gateway:stop
```

### HUD stack bootstrap

The RTK HUD stack keeps LiteLLM as a hard requirement and treats non-critical
workers as optional.

```bash
pnpm hud:up
pnpm hud:status
pnpm hud:diag
pnpm hud:down
```

- `HUD_WHISPER_WORKER_HOOK` is required.
- `HUD_TWITTER_INGEST_WORKER_HOOK` and `HUD_BRIDGE_WORKER_HOOK` are optional.
- Optional workers that are unset are reported as disabled with explicit
  warnings; this does not fail startup/status.

---

## Directory Structure

```
src/
├── main.tsx                 # Entrypoint (Commander.js-based CLI parser)
├── commands.ts              # Command registry
├── tools.ts                 # Tool registry
├── Tool.ts                  # Tool type definitions
├── QueryEngine.ts           # LLM query engine (core Anthropic API caller)
├── context.ts               # System/user context collection
├── cost-tracker.ts          # Token cost tracking
│
├── commands/                # Slash command implementations (~50)
├── tools/                   # Agent tool implementations (~40)
├── components/              # Ink UI components (~140)
├── hooks/                   # React hooks
├── services/                # External service integrations
├── screens/                 # Full-screen UIs (Doctor, REPL, Resume)
├── types/                   # TypeScript type definitions
├── utils/                   # Utility functions
│
├── bridge/                  # IDE integration bridge (VS Code, JetBrains)
├── coordinator/             # Multi-agent coordinator
├── plugins/                 # Plugin system
├── skills/                  # Skill system
├── keybindings/             # Keybinding configuration
├── vim/                     # Vim mode
├── voice/                   # Voice input
├── remote/                  # Remote sessions
├── server/                  # Server mode
├── memdir/                  # Memory directory (persistent memory)
├── tasks/                   # Task management
├── state/                   # State management
├── migrations/              # Config migrations
├── schemas/                 # Config schemas (Zod)
├── entrypoints/             # Initialization logic
├── ink/                     # Ink renderer wrapper
├── buddy/                   # Companion sprite (Easter egg)
├── native-ts/               # Native TypeScript utils
├── outputStyles/            # Output styling
├── query/                   # Query pipeline
└── upstreamproxy/           # Proxy configuration
```

---

## Core Architecture

### 1. Tool System (`src/tools/`)

Every tool Claude Code can invoke is implemented as a self-contained module. Each tool defines its input schema, permission model, and execution logic.

| Tool | Description |
|---|---|
| `BashTool` | Shell command execution |
| `FileReadTool` | File reading (images, PDFs, notebooks) |
| `FileWriteTool` | File creation / overwrite |
| `FileEditTool` | Partial file modification (string replacement) |
| `GlobTool` | File pattern matching search |
| `GrepTool` | ripgrep-based content search |
| `WebFetchTool` | Fetch URL content |
| `WebSearchTool` | Web search |
| `AgentTool` | Sub-agent spawning |
| `SkillTool` | Skill execution |
| `MCPTool` | MCP server tool invocation |
| `LSPTool` | Language Server Protocol integration |
| `NotebookEditTool` | Jupyter notebook editing |
| `TaskCreateTool` / `TaskUpdateTool` | Task creation and management |
| `SendMessageTool` | Inter-agent messaging |
| `TeamCreateTool` / `TeamDeleteTool` | Team agent management |
| `EnterPlanModeTool` / `ExitPlanModeTool` | Plan mode toggle |
| `EnterWorktreeTool` / `ExitWorktreeTool` | Git worktree isolation |
| `ToolSearchTool` | Deferred tool discovery |
| `CronCreateTool` | Scheduled trigger creation |
| `RemoteTriggerTool` | Remote trigger |
| `SleepTool` | Proactive mode wait |
| `SyntheticOutputTool` | Structured output generation |

### 2. Command System (`src/commands/`)

User-facing slash commands invoked with `/` prefix.

| Command | Description |
|---|---|
| `/commit` | Create a git commit |
| `/review` | Code review |
| `/compact` | Context compression |
| `/mcp` | MCP server management |
| `/config` | Settings management |
| `/doctor` | Environment diagnostics |
| `/login` / `/logout` | Authentication |
| `/memory` | Persistent memory management |
| `/skills` | Skill management |
| `/tasks` | Task management |
| `/vim` | Vim mode toggle |
| `/diff` | View changes |
| `/cost` | Check usage cost |
| `/theme` | Change theme |
| `/context` | Context visualization |
| `/pr_comments` | View PR comments |
| `/resume` | Restore previous session |
| `/share` | Share session |
| `/desktop` | Desktop app handoff |
| `/mobile` | Mobile app handoff |

### 3. Service Layer (`src/services/`)

| Service | Description |
|---|---|
| `api/` | Anthropic API client, file API, bootstrap |
| `mcp/` | Model Context Protocol server connection and management |
| `oauth/` | OAuth 2.0 authentication flow |
| `lsp/` | Language Server Protocol manager |
| `analytics/` | GrowthBook-based feature flags and analytics |
| `plugins/` | Plugin loader |
| `compact/` | Conversation context compression |
| `policyLimits/` | Organization policy limits |
| `remoteManagedSettings/` | Remote managed settings |
| `extractMemories/` | Automatic memory extraction |
| `tokenEstimation.ts` | Token count estimation |
| `teamMemorySync/` | Team memory synchronization |
| `claudeMem/` | Runtime claude-mem hooks + RAM-only embeddings |

### 4. Bridge System (`src/bridge/`)

A bidirectional communication layer connecting IDE extensions (VS Code, JetBrains) with the Claude Code CLI.

- `bridgeMain.ts` — Bridge main loop
- `bridgeMessaging.ts` — Message protocol
- `bridgePermissionCallbacks.ts` — Permission callbacks
- `replBridge.ts` — REPL session bridge
- `jwtUtils.ts` — JWT-based authentication
- `sessionRunner.ts` — Session execution management

### 5. Permission System (`src/hooks/toolPermission/`)

Checks permissions on every tool invocation. Either prompts the user for approval/denial or automatically resolves based on the configured permission mode (`default`, `plan`, `bypassPermissions`, `auto`, etc.).

### 6. Feature Flags

Dead code elimination via Bun's `bun:bundle` feature flags:

```typescript
import { feature } from 'bun:bundle'

// Inactive code is completely stripped at build time
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null
```

Notable flags: `PROACTIVE`, `KAIROS`, `BRIDGE_MODE`, `DAEMON`, `VOICE_MODE`, `AGENT_TRIGGERS`, `MONITOR_TOOL`

---

## Key Files in Detail

### `QueryEngine.ts` (~46K lines)

The core engine for LLM API calls. Handles streaming responses, tool-call loops, thinking mode, retry logic, and token counting.

### `Tool.ts` (~29K lines)

Defines base types and interfaces for all tools — input schemas, permission models, and progress state types.

### `commands.ts` (~25K lines)

Manages registration and execution of all slash commands. Uses conditional imports to load different command sets per environment.

### `main.tsx`

Commander.js-based CLI parser + React/Ink renderer initialization. At startup, parallelizes MDM settings, keychain prefetch, and GrowthBook initialization for faster boot.

---

## Tech Stack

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

---

## Notable Design Patterns

### Parallel Prefetch

Startup time is optimized by prefetching MDM settings, keychain reads, and API preconnect in parallel — before heavy module evaluation begins.

```typescript
// main.tsx — fired as side-effects before other imports
startMdmRawRead()
startKeychainPrefetch()
```

### Lazy Loading

Heavy modules (OpenTelemetry ~400KB, gRPC ~700KB) are deferred via dynamic `import()` until actually needed.

### Agent Swarms

Sub-agents are spawned via `AgentTool`, with `coordinator/` handling multi-agent orchestration. `TeamCreateTool` enables team-level parallel work.

### Skill System

Reusable workflows defined in `skills/` and executed through `SkillTool`. Users can add custom skills.

### Plugin Architecture

Built-in and third-party plugins are loaded through the `plugins/` subsystem.

### claude-mem Runtime Integration

Runtime observer/retrieval integration docs live in [`docs/claude-mem-runtime.md`](docs/claude-mem-runtime.md).

---

## Disclaimer

This repository archives source code that was leaked from Anthropic's npm registry on **2026-03-31**. All original source code is the property of [Anthropic](https://www.anthropic.com).
