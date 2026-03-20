---
summary: "Complete call path from CLI entry point through the gateway to LLM invocation"
read_when:
  - Understanding how the CLI routes a user message to an LLM
  - Debugging agent command failures
  - Contributing to CLI or agent execution layers
title: "CLI to LLM call path"
---

# CLI to LLM call path

This document traces the full execution path from the moment a user runs
`openclaw agent` through every layer until the LLM returns a response.

## High-level overview

```
User command
    ↓
entry.ts          ← executable wrapper / Node bootstrap
    ↓
run-main.ts       ← environment setup, fast-path routing, Commander build
    ↓
build-program.ts  ← Commander instance + pre-action hooks
    ↓
register.agent.ts ← "agent" command definition and option wiring
    ↓
agent-via-gateway.ts  ← resolves mode (local vs gateway)
    ↓
gateway/call.ts   ← WebSocket RPC to the gateway daemon
    ↓
[Gateway daemon]
    ↓
server-methods/agent.ts   ← validates + dispatches agent run
    ↓
agents/agent-command.ts   ← session, model, and auth resolution
    ↓
agents/pi-embedded-runner/run.ts  ← LLM provider client + streaming
    ↓
LLM provider API  ← Anthropic / OpenAI / Google / …
```

## Detailed call path

### 1. `src/entry.ts` — executable wrapper

The `openclaw` binary (`openclaw.mjs`) runs `entry.ts` as its main module.
This layer handles low-level bootstrap concerns before any CLI parsing:

- Suppresses Node.js experimental-feature warnings
  (`installProcessWarningFilter`).
- Normalizes Windows-style argument quoting (`normalizeWindowsArgv`).
- Parses `--profile` / `OPENCLAW_PROFILE` early to apply per-profile
  environment overrides (`parseCliProfileArgs`, `applyCliProfileEnv`).
- Short-circuits for `--version` and root `--help` to avoid loading the full
  program graph.
- Delegates to `runCli(argv)` from `run-main.ts`.

### 2. `src/cli/run-main.ts` — program orchestration

`runCli(argv)` wires together everything needed to build and execute the
Commander program:

1. **`loadCliDotEnv()`** — loads `.env` from the project root.
2. **`tryRouteCli(argv)`** — fast-path dispatcher for commands like
   `status`, `health`, and `models list` that can skip the full Commander
   build for startup performance.
3. **`buildProgram(argv)`** — builds the full Commander instance when no
   fast-path matches, then calls `program.parseAsync(argv)`.

### 3. `src/cli/program/build-program.ts` — Commander setup

`buildProgram()` creates the root `Command` instance and installs:

- **`createProgramContext()`** — creates the shared `CliContext` object (deps,
  config path, runtime flags) passed to every sub-command.
- **`configureProgramHelp()`** — custom help format and section ordering.
- **`registerPreActionHooks()`** — hooks that run before every command action
  (path setup, log level, analytics, etc.).
- **`registerProgramCommands(program, ctx, argv)`** — mounts all sub-commands
  onto the program.

### 4. `src/cli/program/register.agent.ts` — `agent` command definition

`registerAgentCommands()` calls `program.command("agent")` and declares:

| Option | Description |
|---|---|
| `--message <text>` | The prompt to send to the agent (required) |
| `--agent <id>` | Override the configured agent identity |
| `--to <address>` | Target channel/session address |
| `--session-id <id>` | Explicit session key |
| `--thinking <level>` | Extended thinking level (`off`/`low`/`medium`/`high`) |
| `--model <ref>` | Model override (`provider:model-id`) |
| `--provider <id>` | Provider override |
| `--local` | Run agent in-process (skip gateway) |
| `--deliver` | Deliver reply to the target channel |
| `--timeout <seconds>` | Maximum run duration |

The command's `.action()` handler calls `agentCliCommand(opts, runtime, deps)`.

### 5. `src/commands/agent-via-gateway.ts` — mode selection

`agentCliCommand()` checks the `--local` flag:

- **`--local` set** → calls `agentCommand()` directly, running the embedded
  agent in the CLI process (useful for debugging without a running gateway).
- **`--local` not set** (default) → calls `agentViaGatewayCommand()`.

`agentViaGatewayCommand()` performs:

1. Loads config via `loadConfig()` to obtain the gateway URL and credentials.
2. Constructs JSON-RPC params: `{ message, agentId, sessionKey, model,
   provider, thinking, timeout, deliver, … }`.
3. Calls `callGateway({ method: "agent", params, … })`.

### 6. `src/gateway/call.ts` — WebSocket RPC

`callGateway()` resolves operator scopes and then calls
`callGatewayWithScopes()`, which:

1. Resolves the gateway URL (local loopback by default).
2. Creates a `GatewayClient` (WebSocket connection defined in
   `src/gateway/client.ts`).
3. Sends a JSON-RPC request frame: `{ type:"req", method:"agent", params }`.
4. Waits for a final response frame or streams intermediate events back to the
   CLI.

### 7. `src/gateway/server-methods/agent.ts` — gateway handler

The gateway daemon receives the `agent` RPC method. `agentHandlers.agent()`:

1. **Validates params** via `validateAgentParams()`.
2. **Checks authorization** — confirms `senderIsOwner`, optional
   `allowModelOverride`, and scope policies.
3. Sends an immediate `accepted` acknowledgement back to the CLI.
4. **Dispatches asynchronously** via `dispatchAgentRunFromGateway()`, which
   calls `agentCommandFromIngress()` without blocking the WebSocket response.

### 8. `src/agents/agent-command.ts` — agent orchestration

`agentCommandFromIngress()` sets up the execution context and calls
`agentCommandInternal()`.

`agentCommandInternal()` delegates to `prepareAgentCommandExecution()` to:

- `loadConfig()` — read models, auth, and skill configuration.
- `loadModelCatalog()` — discover all models available for all configured
  providers.
- Load the session transcript from the session store.
- **`resolveConfiguredModelRef()`** — pick the model to use (CLI override →
  session override → default model in config).
- Build the workspace skill snapshot.
- Resolve auth profiles for the selected provider.

It then calls `runAgentAttempt()`:

- If the resolved provider is a CLI backend (`claude-cli`, `codex-cli`) →
  `runCliAgent()` in `src/agents/cli-runner.ts` (spawns an external process).
- Otherwise → `runEmbeddedPiAgent()`.

### 9. `src/agents/pi-embedded-runner/run.ts` — LLM invocation

`runEmbeddedPiAgent()` is where the actual LLM call happens:

1. Loads the full session transcript via `SessionManager`.
2. Resolves credentials for the selected provider from the auth store.
3. **`buildModel()`** — instantiates the provider-specific LLM client
   (Anthropic Claude, OpenAI, Google Gemini, etc.) configured by
   `src/agents/models-config.ts`.
4. Calls `subscribeEmbeddedPiSession()` to start the Pi coding-agent loop,
   which:
   - Formats the message and prior context into provider-specific request
     payloads.
   - Calls the provider API (streaming).
   - Handles tool/function calls and iterates until the model produces a
     final reply.
   - Emits partial content back through the gateway to the waiting CLI.

## Full sequence diagram

```mermaid
sequenceDiagram
    participant User
    participant entry.ts
    participant run-main.ts
    participant Commander
    participant agent-via-gateway.ts
    participant GatewayClient
    participant GatewayServer
    participant agent-command.ts
    participant pi-embedded-runner
    participant LLM

    User->>entry.ts: openclaw agent --message "..."
    entry.ts->>run-main.ts: runCli(argv)
    run-main.ts->>Commander: buildProgram() + parseAsync()
    Commander->>agent-via-gateway.ts: agentCliCommand(opts)
    agent-via-gateway.ts->>GatewayClient: callGateway("agent", params)
    GatewayClient->>GatewayServer: WS req { method:"agent", params }
    GatewayServer-->>GatewayClient: ack { status:"accepted" }
    GatewayServer->>agent-command.ts: agentCommandFromIngress()
    agent-command.ts->>agent-command.ts: resolveModel(), loadSession()
    agent-command.ts->>pi-embedded-runner: runEmbeddedPiAgent(params)
    pi-embedded-runner->>LLM: provider API call (streaming)
    LLM-->>pi-embedded-runner: streamed tokens
    pi-embedded-runner-->>GatewayServer: agent events (partial + final)
    GatewayServer-->>GatewayClient: WS event:agent (streaming)
    GatewayClient-->>agent-via-gateway.ts: final response
    agent-via-gateway.ts-->>User: print to stdout
```

## Key files reference

| File | Role |
|---|---|
| `src/entry.ts` | Binary entry point; Node bootstrap, env normalization |
| `src/cli/run-main.ts` | `runCli()` orchestrator; builds Commander program |
| `src/cli/route.ts` | Fast-path router for common read-only commands |
| `src/cli/program/build-program.ts` | Creates Commander instance with context and hooks |
| `src/cli/program/command-registry.ts` | Mounts all CLI sub-commands |
| `src/cli/program/register.agent.ts` | Declares `agent` command options and action handler |
| `src/commands/agent-via-gateway.ts` | Chooses local vs gateway execution; builds RPC call |
| `src/gateway/call.ts` | Establishes WebSocket connection and sends JSON-RPC request |
| `src/gateway/client.ts` | `GatewayClient` WebSocket implementation |
| `src/gateway/server-methods/agent.ts` | Gateway handler for `agent` RPC method |
| `src/agents/agent-command.ts` | Agent orchestration: session, model, auth, run dispatch |
| `src/agents/pi-embedded-runner/run.ts` | LLM client instantiation and response streaming |
| `src/agents/model-catalog.ts` | Discovers and indexes available models from config |
| `src/agents/model-selection.ts` | Resolves a model reference from CLI args or config |
| `src/agents/models-config.ts` | Loads model provider configurations |
| `src/agents/cli-runner.ts` | Spawns external CLI backends (Claude CLI, Codex CLI) |
| `src/config/config.ts` | Loads `config.json` (models, agents, channels, auth) |

## Model resolution

The model used for an agent run is resolved in priority order:

1. `--model` / `--provider` CLI flags.
2. Session-level model override (stored in the session transcript).
3. Per-agent `model` in `config.json`.
4. Global default model in `config.json`.

`resolveConfiguredModelRef()` in `src/agents/model-selection.ts` implements
this chain and returns a `ModelRef { provider, model }` that is passed into
`buildModel()`.

## `--local` mode

When `--local` is passed, `agentCliCommand()` calls `agentCommand()` directly
without opening a gateway WebSocket connection.  This path is useful when no
gateway daemon is running (e.g., CI, scripting) and follows the same
`agentCommandInternal()` → `runEmbeddedPiAgent()` execution from step 8
onward.

## Related docs

- [Gateway architecture](/concepts/architecture)
- [Agent loop](/concepts/agent-loop)
- [Sessions](/concepts/session)
- [Models](/concepts/models)
