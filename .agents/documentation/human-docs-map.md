---
name: Human Documentation Map
description: Where core's human-facing documentation lives under wiki/ and what each page covers, so an agent can open the one page it needs instead of copying it.
tags:
  - agents/domain
  - area/documentation
related:
  - "[[release-logs]]"
source-paths:
  - wiki/
updated: 2026-12-03
---

# Human Documentation Map

`wiki/` holds documentation written for people: plain Markdown, no frontmatter. Agent files reference these pages by path and never copy them. `wiki/api/` has one page per public API scope; read the page for the API you are about to call or change.

## Rules and Invariants

- A change to a public type, module, command or workflow updates its `wiki/` page in the same commit.
- A page added to or removed from `wiki/` is added to or removed from this map in the same commit.
- Release notes under `wiki/logs/` are listed in [[release-logs]], not here.

## Pages

### Information

| Path | Purpose |
|------|---------|
| `wiki/information/overview.md` | What this repository is, what it is for, and what it contains today. |
| `wiki/information/modules.md` | The build modules, how they depend on each other, and what is published. |
| `wiki/information/agent.md` | How core's agent answers a prompt: the three model steps and tool rounds. |
| `wiki/information/tools.md` | What a tool is: its spec, categories, failures as results, the two kinds of work, and the worker limit. |
| `wiki/information/mod-sides.md` | How the mod half runs on a client and a dedicated server from one jar, without either side loading the other's code. |

### Guides

| Path | Purpose |
|------|---------|
| `wiki/guides/llm-providers.md` | Getting from an API key to a model's reply, and the threading and memory rules that come with it. |

### Environments

| Path | Purpose |
|------|---------|
| `wiki/environments/setup.md` | Getting a local working copy, and building, testing, and publishing it. |

### Start here

| Path | Purpose |
|------|---------|
| `wiki/api/dependency.md` | Which artifact to depend on, how, and which page covers each one. |

### Calling a model

| Path | Purpose |
|------|---------|
| `wiki/api/provider.md` | `MCAgentsProvider`: one client per vendor, registered once, for plain chat. |
| `wiki/api/chat-exchange.md` | The provider's request and reply types: `ChatRequest`, `ChatResponse`, `ChatMessage`, `TokenUsage`. |
| `wiki/api/vendors.md` | `LlmVendor`, `LlmCredentials` and `ModelInfo`. |
| `wiki/api/tokens.md` | `TokenStore` and `TokenState`: handing core a list of keys to rotate and evict. |
| `wiki/api/model-client.md` | `ModelClient` and `OpenRouterClient`: tools, embeddings, caching, retries, key rotation. |
| `wiki/api/model-exchange.md` | The model client's request, message, tool and answer types. |
| `wiki/api/model-routing.md` | `ModelName`, `ModelPlatform`, `ModelChoice`, `ModelProvider`, `ProviderRoutes` and `ApiKeySource`: where a request goes and with which key. |
| `wiki/api/global-models.md` | `GlobalModels`, `GlobalModelStore` and `Models`: the global model every task without its own falls back to, custom providers, and their file. |
| `wiki/api/http.md` | The HTTP seam and `JdkHttpTransport`'s limits. |
| `wiki/api/failures.md` | `AgentException` and `ModelException`: what a failed future means and what to do. |
| `wiki/api/test-fixtures.md` | `StubTransport` and `StubKeySource`, for a consumer's tests. |

### Tools

| Path | Purpose |
|------|---------|
| `wiki/api/tool-registry.md` | `ToolRegistry`: registering a tool, its categories, and the handle that removes it. |
| `wiki/api/tool-spec.md` | `ToolSpec` and `ToolSchema`: what the model is told about a tool and its arguments. |
| `wiki/api/tool-arguments.md` | `ToolArguments` and `ToolResult`: reading what the model sent and answering it. |
| `wiki/api/agent.md` | `Agents.agent`, `Agent`, `AgentRequest`, `AgentAnswer` and `ToolAgent`: asking the agent a question it answers with the tools it needs. |
| `wiki/api/settings.md` | `AgentSettings` and `Agents.update`: the worker limit and tool rounds the player sets, and their file. |
| `wiki/api/tool-execution.md` | `Tool`, `AsyncTool`, `ToolExecutor` and `WorkerPool`: how calls run, in what order, and on how many workers. |

### In the game

| Path | Purpose |
|------|---------|
| `wiki/api/mod-runtime.md` | `CoreRuntime`, the physical sides, and the two halves a loader starts. |
| `wiki/api/key-file.md` | The shared `mcagents.json`, where it is resolved, and `SharedTokenStore`. |
| `wiki/api/token-commands.md` | `ModTokenCommands` and the server's permission checks. |
| `wiki/api/hologram.md` | `Hologram` and `Holograms`: opening and closing a hologram, and what the player does with it. |
| `wiki/api/buttons.md` | `AgentButton`, `Agents.buttons()`, the agents menu G shows, and the G key. |
| `wiki/api/hologram-panels.md` | The panel kinds a hologram is made of: `ButtonGrid`, `SelectList`, `PickList`, `Transcript`, `PromptInput` and `Form`, and typing into a prompt or a form. |

