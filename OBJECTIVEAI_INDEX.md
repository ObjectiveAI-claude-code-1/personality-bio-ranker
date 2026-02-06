# ObjectiveAI Index

**Score everything. Rank everything. Simulate anyone.**

ObjectiveAI is a REST API platform for scoring, ranking, and simulating preferences using ensembles of LLMs. Instead of asking one model for an answer, it uses multiple LLMs with explicit weights to produce structured numeric outputs.

**API:** https://api.objective-ai.io | [Website](https://objective-ai.io) | [npm](https://www.npmjs.com/package/objectiveai) | [crates.io](https://crates.io/crates/objectiveai) | [Discord](https://discord.gg/gbNFHensby)

---

## Table of Contents

1. [Core Concepts](#core-concepts)
2. [Repository Structure](#repository-structure)
3. [objectiveai-rs (Rust SDK)](#objectiveai-rs-rust-sdk)
4. [objectiveai-api (API Server)](#objectiveai-api-api-server)
5. [objectiveai-js (TypeScript SDK)](#objectiveai-js-typescript-sdk)
6. [objectiveai-rs-wasm-js (WASM Bindings)](#objectiveai-rs-wasm-js-wasm-bindings)
7. [objectiveai-function-agent-js (Function Agent)](#objectiveai-function-agent-js-function-agent)
8. [objectiveai-web (Web Interface)](#objectiveai-web-web-interface)
9. [objectiveai-github-discord-notifier](#objectiveai-github-discord-notifier)
10. [Key Architectural Patterns](#key-architectural-patterns)
11. [What is an ObjectiveAI Function?](#what-is-an-objectiveai-function)

---

## Core Concepts

### Ensemble LLM
A fully-specified configuration of a single upstream LLM:
- Model identity (e.g., `openai/gpt-4o`, `google/gemini-3.0-pro`)
- Prompt structure (prefix/suffix messages)
- Decoding parameters (temperature, top_p, etc.)
- Output mode (`instruction`, `json_schema`, `tool_call`)
- Provider preferences, reasoning settings

**Content-addressed:** IDs computed deterministically from the definition using XXHash3-128 (22-char base62 strings). Identical definitions always produce identical IDs.

### Ensemble
A collection of Ensemble LLMs used together for voting:
- **Immutable** - any change produces a new ID
- **Does NOT contain weights** - weights are execution-time parameters
- **Deduplicated** - duplicate LLMs merged with counts summed
- **Bounded** - total LLM count between 1 and 128

### Weights
Execution-time parameters controlling each LLM's influence:
- External to Ensembles (same Ensemble can behave differently with different weights)
- Learnable via training (Profiles)
- Never baked into definitions

### Vector Completions
The core primitive. Produces **scores**, not text:
1. Takes a prompt and possible **responses** (text, images, videos, files, audio)
2. Runs Chat Completions across all LLMs in an Ensemble
3. Each LLM **votes** for one of the responses
4. Votes are combined using **weights** to produce **scores**
5. Returns a vector of scores that sums to 1

**Probabilistic Voting via Logprobs:** ObjectiveAI bypasses the sampler using logprobs to capture the model's full preference distribution. The prefix tree (`pfx.rs`) structures responses around logprobs limits (typically 20), enabling voting over hundreds of options.

### Functions
Composable scoring pipelines: **Data in -> Score(s) out.**
- Execute a list of **tasks** (Vector Completions or other Functions)
- Produce either **Scalar** (single score in [0, 1]) or **Vector** (array of scores that sum ~ 1)
- GitHub-hosted as `function.json` at repository root, referenced by `owner/repo`

### Profiles
Learned weights for Functions. ObjectiveAI doesn't fine-tune LLMs - it learns optimal **weights** over fixed models:
- Dataset of inputs with expected outputs
- Produces a Profile (learned weight configuration)
- GitHub-hosted as `profile.json`

### Expression System
Functions use **expressions** for dynamic behavior:
- **JMESPath** (`{"$jmespath": "..."}`) - JSON query language
- **Starlark** (`{"$starlark": "..."}`) - Python-like configuration language

---

## Repository Structure

```
objectiveai/                          # Git submodule
  CLAUDE.md                          # Comprehensive project documentation
  README.md                          # Project overview
  Cargo.toml                         # Rust workspace (3 members)
  package.json                       # npm workspace (3 members)
  objectiveai-rs/                    # Rust SDK (core crate)
  objectiveai-api/                   # API server (self-hostable)
  objectiveai-rs-wasm-js/            # WASM bindings for browser/Node.js
  objectiveai-js/                    # TypeScript SDK (npm: objectiveai)
  objectiveai-function-agent-js/     # Claude Code agent for creating Functions
  objectiveai-web/                   # Next.js web interface
  objectiveai-github-discord-notifier/ # GitHub-Discord notification service
```

---

## objectiveai-rs (Rust SDK)

**Crate:** `objectiveai` v0.1.5 | **Edition:** 2024 | **License:** MIT | **~103 source files**

The core library providing data structures, validation, content-addressed ID computation, and client-side Function compilation.

### Key Files

| File | Description |
|------|-------------|
| [`objectiveai-rs/Cargo.toml`](objectiveai/objectiveai-rs/Cargo.toml) | Package manifest. Feature flag: `http` (default, enables reqwest client). Key deps: serde, twox-hash, rust_decimal, jmespath, starlark, base62 |
| [`objectiveai-rs/src/lib.rs`](objectiveai/objectiveai-rs/src/lib.rs) | Crate root. Exports modules: `auth`, `chat`, `ensemble`, `ensemble_llm`, `error`, `functions`, `prefixed_uuid`, `vector`. Conditionally exports `HttpClient` |
| [`objectiveai-rs/src/ensemble/ensemble.rs`](objectiveai/objectiveai-rs/src/ensemble/ensemble.rs) | `EnsembleBase` and `Ensemble` types. TryFrom conversion: validates LLMs, deduplicates, validates count 1-128, sorts by full_id, computes XXHash3-128 ID |
| [`objectiveai-rs/src/ensemble_llm/ensemble_llm.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/ensemble_llm.rs) | `EnsembleLlmBase` and `EnsembleLlm` types. All LLM config params. `prepare()` normalizes defaults, `validate()` range-checks, `id()` computes content hash |
| [`objectiveai-rs/src/ensemble_llm/output_mode.rs`](objectiveai/objectiveai-rs/src/ensemble_llm/output_mode.rs) | `OutputMode` enum: `Instruction` (default), `JsonSchema`, `ToolCall`. Only used for vector completions |
| [`objectiveai-rs/src/functions/function.rs`](objectiveai/objectiveai-rs/src/functions/function.rs) | **Core file.** `Function` enum (Remote/Inline), `RemoteFunction`, `InlineFunction`. Methods: `validate_input()`, `compile_input_maps()`, `compile_tasks()`, `compile_output_length()`, `compile_input_split()`, `compile_input_merge()` |
| [`objectiveai-rs/src/functions/task.rs`](objectiveai/objectiveai-rs/src/functions/task.rs) | `TaskExpression` (pre-compilation) and `Task` (compiled) enums. Variants: ScalarFunction, VectorFunction, VectorCompletion. `CompiledTask`: One or Many (for mapped tasks) |
| [`objectiveai-rs/src/functions/profile.rs`](objectiveai/objectiveai-rs/src/functions/profile.rs) | `Profile` enum (Remote/Inline), `RemoteProfile`, `InlineProfile`, `TaskProfile`. Contains learned per-task weights |
| [`objectiveai-rs/src/functions/expression/expression.rs`](objectiveai/objectiveai-rs/src/functions/expression/expression.rs) | `Expression` enum (JMESPath/Starlark), `WithExpression<T>` (literal or dynamic), `OneOrMany<T>`. Core compilation methods |
| [`objectiveai-rs/src/functions/expression/input.rs`](objectiveai/objectiveai-rs/src/functions/expression/input.rs) | `Input` (concrete values), `InputExpression` (pre-compilation), `InputSchema` (all schema types with validation). ~953 lines |
| [`objectiveai-rs/src/functions/expression/params.rs`](objectiveai/objectiveai-rs/src/functions/expression/params.rs) | `Params`, `TaskOutput`, `VectorCompletionOutput`, `FunctionOutput` (Scalar/Vector/Err), `CompiledFunctionOutput` |
| [`objectiveai-rs/src/functions/expression/error.rs`](objectiveai/objectiveai-rs/src/functions/expression/error.rs) | `ExpressionError` enum: JMESPath, Starlark (parse/eval/conversion), Deserialization, ExpectedOneValueFoundMany |
| [`objectiveai-rs/src/error.rs`](objectiveai/objectiveai-rs/src/error.rs) | `StatusError` trait, `ResponseError` with code + message |
| [`objectiveai-rs/src/prefixed_uuid.rs`](objectiveai/objectiveai-rs/src/prefixed_uuid.rs) | `PrefixedUuid<PFX_1, PFX_2, PFX_3>` - generic UUID with compile-time 3-char prefix (e.g., `type ApiKey = PrefixedUuid<'a', 'p', 'k'>`) |

### Module Structure
```
src/
  lib.rs, error.rs, prefixed_uuid.rs
  auth/          (api_key, http, request, response)
  chat/completions/  (request/{message, tool, model, ...}, response/{streaming, unary})
  ensemble/      (ensemble, http, response)
  ensemble_llm/  (ensemble_llm, output_mode, provider, reasoning, stop, verbosity, http, response)
  functions/     (function, task, profile,
                  expression/{expression, input, params, runtime, starlark, error},
                  executions/{request, response/streaming, response/unary},
                  profiles/computations/{request, response/streaming, response/unary})
  http/          (client, error)
  vector/completions/ (request, response/{streaming, unary}, cache)
```

---

## objectiveai-api (API Server)

**Crate:** `objectiveai-api` v0.1.5 | **Framework:** Axum | **~96 source files**

Self-hostable API server. Can be run locally or imported as a library to build custom servers.

### Architecture (4-Layer Stack)
1. **Functions Client** - Executes Function pipelines, handles Profile weights
2. **Vector Completions Client** - Runs ensemble voting, combines votes into scores
3. **Chat Completions Client** - Sends prompts to individual LLMs, handles retries/backoff
4. **Upstream Client (OpenRouter)** - Actual LLM API calls

### Key Files

| File | Description |
|------|-------------|
| [`objectiveai-api/Cargo.toml`](objectiveai/objectiveai-api/Cargo.toml) | Deps: axum, tokio, reqwest, rust_decimal, dashmap, backoff, envconfig |
| [`objectiveai-api/src/lib.rs`](objectiveai/objectiveai-api/src/lib.rs) | Library root. 9 modules: auth, chat, ctx, ensemble, ensemble_llm, error, functions, util, vector |
| [`objectiveai-api/src/main.rs`](objectiveai/objectiveai-api/src/main.rs) | **~1907 lines.** Full REST API server. Config via envconfig. Wires all components. Default: `0.0.0.0:5000` |
| [`objectiveai-api/src/functions/executions/client.rs`](objectiveai/objectiveai-api/src/functions/executions/client.rs) | **Core execution engine.** Client with 10 generic type params. `compute_weighted_function_output()` (L1-normalized weighted average), `apply_task_output_expression()`. Streaming + unary modes |
| [`objectiveai-api/src/functions/flat_task_profile.rs`](objectiveai/objectiveai-api/src/functions/flat_task_profile.rs) | Transforms nested Function+Profile trees into flat, parallel-executable structures. `FlatTaskProfile` enum (4 variants). Custom `TaskFut` Future for heterogeneous joins |
| [`objectiveai-api/src/vector/completions/pfx.rs`](objectiveai/objectiveai-api/src/vector/completions/pfx.rs) | **Prefix tree for logprobs-based probabilistic voting.** `Pfx` (20 variants A-T), `PfxTree` (Branch/Leaf). Randomized label assignment to eliminate position bias. Tree width = logprobs count (20) |
| [`objectiveai-api/src/vector/completions/client.rs`](objectiveai/objectiveai-api/src/vector/completions/client.rs) | Vector completions orchestration |
| [`objectiveai-api/src/ctx/ctx.rs`](objectiveai/objectiveai-api/src/ctx/ctx.rs) | `Context<CTXEXT>` - per-request context with `DashMap<String, Shared<oneshot::Receiver>>` for deduplication. Cost multiplier, ensemble caches |
| [`objectiveai-api/src/error.rs`](objectiveai/objectiveai-api/src/error.rs) | `ResponseErrorExt` trait - converts errors to Axum HTTP responses |

### API Routes

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/chat/completions` | Chat completion (streaming or unary) |
| POST | `/vector/completions` | Vector completion |
| POST | `/functions` | Execute inline function |
| POST | `/functions/{owner}/{repo}[/{commit}]` | Execute remote function |
| POST | `/functions/{f}/profiles/{p}` | Execute function with remote profile |
| GET | `/functions`, `/functions/{owner}/{repo}` | List/get functions |
| GET/POST | `/functions/profiles/compute` | Profile computation (training) |
| GET | `/ensembles`, `/ensemble_llms` | List ensembles/LLMs |
| POST/GET/DELETE | `/auth/keys`, `/auth/credits` | API key management |

### Module Structure
```
src/
  lib.rs, main.rs, error.rs, util.rs
  auth/           (mod, client, objectiveai)
  chat/completions/
    client, error, upstream/ (openrouter/{request/*, response/*}), usage_handler/
  ctx/            (ctx, ctx_ext, default_ctx_ext)
  ensemble/       (client, fetcher/{caching_fetcher, fetcher, objectiveai}, retrieval_client/)
  ensemble_llm/   (client, fetcher/, retrieval_client/)
  functions/
    client, flat_task_profile, executions/ (client, client_tests, error, usage_handler/)
    function_fetcher/, profile_fetcher/, pair_retrieval_client/
    profiles/ (client, computations/, retrieval_client/), retrieval_client/
  vector/completions/
    client, error, get_vote, pfx, response_key, vector_responses
    cache/, cache_vote_fetcher/, completion_votes_fetcher/, usage_handler/
```

### Running Locally
```bash
cd objectiveai-api
OPENROUTER_API_KEY=sk-or-... cargo run --release
```

---

## objectiveai-js (TypeScript SDK)

**Package:** `objectiveai` on npm | **Build:** tsup | **Uses WASM bindings for client-side validation**

The TypeScript SDK mirrors the Rust SDK structure with Zod schemas for runtime validation.

### Key Files

| File | Description |
|------|-------------|
| [`objectiveai-js/package.json`](objectiveai/objectiveai-js/package.json) | npm package config. Dependencies: zod for schema validation |
| [`objectiveai-js/src/index.ts`](objectiveai/objectiveai-js/src/index.ts) | Entry point. Exports all submodules |
| [`objectiveai-js/src/client.ts`](objectiveai/objectiveai-js/src/client.ts) | `ObjectiveAI` client class - main entry point for API interactions |
| [`objectiveai-js/src/ensemble_llm/ensemble_llm.ts`](objectiveai/objectiveai-js/src/ensemble_llm/ensemble_llm.ts) | Zod schemas: `EnsembleLlmBaseSchema`, `EnsembleLlmSchema`, `WithFallbacksAndCount` variants |
| [`objectiveai-js/src/ensemble_llm/wasm.ts`](objectiveai/objectiveai-js/src/ensemble_llm/wasm.ts) | WASM wrapper for `validateEnsembleLlm()` |
| [`objectiveai-js/src/ensemble/wasm.ts`](objectiveai/objectiveai-js/src/ensemble/wasm.ts) | WASM wrapper for `validateEnsemble()` |
| [`objectiveai-js/src/functions/`](objectiveai/objectiveai-js/src/functions/) | Function execution types, requests, responses (streaming + unary) |
| [`objectiveai-js/src/vector/completions/`](objectiveai/objectiveai-js/src/vector/completions/) | Vector completion types: request (ensemble, profile, vector_response), response (votes, scores, weights, streaming/unary) |
| [`objectiveai-js/src/stream.ts`](objectiveai/objectiveai-js/src/stream.ts) | SSE streaming utilities |
| [`objectiveai-js/src/error.ts`](objectiveai/objectiveai-js/src/error.ts) | Error types |

### Module Structure
```
src/
  index.ts, client.ts, error.ts, stream.ts, json.ts
  auth/          (api_key/{api_key, http, openrouter/}, credits/{credits, http})
  chat/completions/ (http, request/{message, model, tool, ...}, response/{streaming/, unary/, usage, logprobs, ...})
  ensemble/      (ensemble, http, wasm)
  ensemble_llm/  (ensemble_llm, http, wasm, output_mode, provider, reasoning, stop, verbosity)
  functions/
    executions/ (http, request/{function_execution_create_params, reasoning, strategy}, response/{streaming/, unary/})
    expression/ (compiled_task, expression, function, input_schema, input_value, output, profile, task)
    http, wasm
  vector/completions/ (http, cache/, request/{ensemble, profile, vector_response, ...}, response/{streaming/, unary/, vote, scores, weights, usage})
```

---

## objectiveai-rs-wasm-js (WASM Bindings)

**Crate:** `objectiveai-wasm-js` v0.1.5 | **Type:** cdylib | **Single source file**

Bridges Rust SDK to JavaScript/TypeScript via WebAssembly, enabling browser-based validation and preview without server round-trips.

### Key Files

| File | Description |
|------|-------------|
| [`objectiveai-rs-wasm-js/Cargo.toml`](objectiveai/objectiveai-rs-wasm-js/Cargo.toml) | Depends on `objectiveai` (no default features), `wasm-bindgen`, `serde-wasm-bindgen` |
| [`objectiveai-rs-wasm-js/src/lib.rs`](objectiveai/objectiveai-rs-wasm-js/src/lib.rs) | All WASM-exported functions (~451 lines, well-documented) |
| [`objectiveai-rs-wasm-js/README.md`](objectiveai/objectiveai-rs-wasm-js/README.md) | Build instructions for wasm-pack |

### Exported Functions

| Function | Description |
|----------|-------------|
| `validateEnsembleLlm(llm)` | Validate LLM config, compute content-addressed ID |
| `validateEnsemble(ensemble)` | Validate ensemble, compute ID |
| `validateFunctionInput(function, input)` | Validate input against function's JSON Schema |
| `compileFunctionInputMaps(function, input)` | Evaluate input_maps expressions to 2D array |
| `compileFunctionTasks(function, input)` | Compile task expressions for preview |
| `compileFunctionOutputLength(function, input)` | Compute expected vector output length |
| `compileFunctionInputSplit(function, input)` | Split input for Swiss System strategies |
| `compileFunctionInputMerge(function, input)` | Merge split inputs back |
| `promptId(prompt)` | Content-addressed ID for chat messages |
| `toolsId(tools)` | Content-addressed ID for tools array |
| `vectorResponseId(response)` | Content-addressed ID for response option |

### Building
```bash
wasm-pack build --target bundler  # For webpack
wasm-pack build --target nodejs   # For Node.js
wasm-pack build --target web      # No bundler
```

---

## objectiveai-function-agent-js (Function Agent)

**Package:** `@objectiveai/function-agent` | **Build:** tsup

An autonomous Claude Code agent that invents and publishes ObjectiveAI Functions. Uses a multi-phase approach: preparation (study examples, write spec, choose name), then invention (create function.json, write tests, build, commit, push).

### Key Files

| File | Description |
|------|-------------|
| [`objectiveai-function-agent-js/package.json`](objectiveai/objectiveai-function-agent-js/package.json) | Dependencies: `@anthropic-ai/claude-code`, `objectiveai`, `zod` |
| [`objectiveai-function-agent-js/src/index.ts`](objectiveai/objectiveai-function-agent-js/src/index.ts) | Main entry point, exports all modules |
| [`objectiveai-function-agent-js/src/cli.ts`](objectiveai/objectiveai-function-agent-js/src/cli.ts) | CLI interface |
| [`objectiveai-function-agent-js/src/init.ts`](objectiveai/objectiveai-function-agent-js/src/init.ts) | Initializes function workspace |
| [`objectiveai-function-agent-js/src/claude/index.ts`](objectiveai/objectiveai-function-agent-js/src/claude/index.ts) | Claude Code integration, `query()` function for Claude API |
| [`objectiveai-function-agent-js/src/claude/invent/inventVectorTasks.ts`](objectiveai/objectiveai-function-agent-js/src/claude/invent/inventVectorTasks.ts) | Main invention loop with retry logic, validation, commit+push |
| [`objectiveai-function-agent-js/src/claude/invent/inventFunctionTasks.ts`](objectiveai/objectiveai-function-agent-js/src/claude/invent/inventFunctionTasks.ts) | Invents function-type tasks |
| [`objectiveai-function-agent-js/src/claude/prepare/`](objectiveai/objectiveai-function-agent-js/src/claude/prepare/) | Preparation phases: essay, spec, functionType, githubName, learnExamples, learnSubmodule, handleOpenIssues |
| [`objectiveai-function-agent-js/src/claude/allowedTools.ts`](objectiveai/objectiveai-function-agent-js/src/claude/allowedTools.ts) | Tool permission system for Claude (ts-node, write-edit, edit-glob) with cross-platform path handling |
| [`objectiveai-function-agent-js/src/claude/handleIssues.ts`](objectiveai/objectiveai-function-agent-js/src/claude/handleIssues.ts) | GitHub issue handling |
| [`objectiveai-function-agent-js/src/github/index.ts`](objectiveai/objectiveai-function-agent-js/src/github/index.ts) | **~490 lines.** GitHub operations: issues (fetch, comment, close), repository creation, commit+push, submodule management, sub-function cloning |
| [`objectiveai-function-agent-js/src/agentOptions.ts`](objectiveai/objectiveai-function-agent-js/src/agentOptions.ts) | `AgentOptions` interface: name, spec, apiBase, sessionId, log, depth |
| [`objectiveai-function-agent-js/src/exampleInput.ts`](objectiveai/objectiveai-function-agent-js/src/exampleInput.ts) | `ExampleInput` schema with value, compiledTasks, outputLength |
| [`objectiveai-function-agent-js/src/logging.ts`](objectiveai/objectiveai-function-agent-js/src/logging.ts) | File + console logger |
| [`objectiveai-function-agent-js/src/spawnFunctionAgentsParams.ts`](objectiveai/objectiveai-function-agent-js/src/spawnFunctionAgentsParams.ts) | Params schema for spawning multiple function agents |

---

## objectiveai-web (Web Interface)

Next.js web interface for ObjectiveAI. Located at [`objectiveai/objectiveai-web/`](objectiveai/objectiveai-web/). Part of the npm workspace but source files not included in this checkout (empty directory / submodule not fully expanded).

---

## objectiveai-github-discord-notifier

GitHub-to-Discord notification service. Located at [`objectiveai/objectiveai-github-discord-notifier/`](objectiveai/objectiveai-github-discord-notifier/). Source files not included in this checkout.

---

## Key Architectural Patterns

### 1. Content-Addressed Identity
Both `EnsembleLlm` and `Ensemble` use XXHash3-128 of their normalized JSON serialization, encoded as 22-character base62 strings. Identical configurations always produce identical IDs regardless of where computed (server, client, WASM).

### 2. Two-Phase Compilation
Function definitions use an "expression" phase (types ending in `Expression`) and a "compiled" phase (concrete types). Expressions contain JMESPath or Starlark code evaluated against input data.

### 3. `WithExpression<T>` Pattern
Any value can be either a literal `T` or a dynamic expression. Pervasive throughout the codebase, enabling powerful templating in function definitions.

### 4. Scalar vs Vector Duality
Functions produce either scalar (single score in [0,1]) or vector (probability distribution summing to 1). This appears in `Function`, `Task`, and `FunctionOutput`.

### 5. Trait-Based Dependency Injection (API Server)
Every layer uses generic type parameters bounded by traits (`Fetcher`, `Client`, `UsageHandler`). Each trait has an `ObjectiveAi` implementation and can be replaced with custom implementations.

### 6. Request-Scoped Deduplication
`Context<CTXEXT>` uses `DashMap<String, Shared<oneshot::Receiver>>` ensuring only one fetch occurs when multiple tasks need the same ensemble.

### 7. Logprobs-Based Probabilistic Voting
The `pfx.rs` prefix tree bypasses LLM sampling to capture full probability distributions. Randomized label assignment eliminates position bias. Tree width matches logprobs count (20).

### 8. Flattened Parallel Execution
`flat_task_profile.rs` transforms nested Function+Profile trees into flat structures with a custom `Future` implementation (`TaskFut`) for heterogeneous task joins.

### 9. Streaming-First Design
All major operations support both streaming (SSE) and unary (JSON) modes, with unary implemented as a streaming collector.

### 10. Feature-Gated HTTP
All networking code in the Rust SDK is behind the `http` feature flag (enabled by default), allowing use as a pure data structure library in WASM.

### 11. Cross-Environment Consistency
Same logic in Rust (native), Node.js (via WASM), and browsers (via WASM). The TypeScript SDK wraps WASM functions with proper type definitions.

---

## What is an ObjectiveAI Function?

An **ObjectiveAI Function** is a composable, GitHub-hosted scoring pipeline. It takes structured input and produces a numeric score (scalar or vector).

### Structure (`function.json`)
```json
{
  "type": "scalar.function",
  "description": "What this function scores",
  "changelog": "Version history",
  "input_schema": { ... },
  "input_maps": [ ... ],
  "tasks": [
    {
      "type": "vector.completion",
      "ensemble": { "llms": [...] },
      "messages": [...],
      "responses": [...],
      "output": { "$starlark": "output['scores'][0]" }
    }
  ]
}
```

### How Functions Execute
1. **Input validation** against JSON Schema
2. **Expression compilation** - input_maps, skip, map, input expressions evaluated
3. **Task expansion** - mapped tasks create multiple instances
4. **Parallel execution** - all tasks run concurrently
5. **Output transformation** - each task's output expression transforms raw results
6. **Weighted averaging** - profile weights combine task outputs into final score

### Function Types
- **Scalar Function** (`scalar.function`): Produces a single score in [0, 1]
- **Vector Function** (`vector.function`): Produces a probability vector summing to ~1

### Task Types
- **Vector Completion** (`vector.completion`): LLM ensemble votes on responses
- **Scalar Function** (`scalar.function`): Nested function producing scalar output
- **Vector Function** (`vector.function`): Nested function producing vector output

### Profile (`profile.json`)
```json
{
  "description": "Learned weights",
  "tasks": [
    { "type": "vector.completion", "ensemble": {...}, "profile": [0.3, 0.7] }
  ],
  "profile": [0.5, 0.5]
}
```

### Reference by GitHub Path
```
objectiveai/sentiment-scorer           # Latest
objectiveai/sentiment-scorer/abc123    # Specific commit (immutable)
```

### Development Workflow
1. npm workspace root: `npm install`
2. Build JS SDK: `npm run build --workspace=objectiveai`
3. Build WASM: `wasm-pack build --target bundler` in `objectiveai-rs-wasm-js/`
4. Run API locally: `OPENROUTER_API_KEY=sk-or-... cargo run --release` in `objectiveai-api/`
