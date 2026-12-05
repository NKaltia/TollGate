# 5. Detailed Design

*Draft v1 · December 2026 · course deliverable for class 8 (5–10 pages) · replaces draft v0, which described the earlier semantic-cache focus. This is a living document and is kept current as the design changes.*

The design implements the requirements in `04-requirements.md` (R1–R12, Q1–Q4). The feature designed **end to end** is the core requirement **R4: a chat request with `model: "auto"` is routed, answered and traced**. It also exercises R1 (API), R2 (reliable upstream calls) and R3 (trace). The harness (R5–R7) and the dashboard (R8) are designed at the level of responsibilities, data and contracts.

## 5.1 Architecture

### Style

Triage is a **modular monolith** (ADR-0002): one TypeScript codebase and one deployable server, divided into modules with explicit boundaries. A module talks to another only through its public interface and never reads another module's tables. The **router is a pure module**: it contains no HTTP or SQL code. It depends only on small interfaces ("ports") that other modules implement. This keeps the routing logic unit-testable and reusable by the harness without a running server.

### Components and external dependencies

```mermaid
flowchart LR
    subgraph Clients
        APP["AI Second Brain<br/>(or any OpenAI-compatible client)"]
        OP["Operator<br/>(browser)"]
        CI["GitHub Actions"]
    end

    subgraph TG["Triage (one codebase, modular monolith)"]
        API["HTTP API<br/>validation, auth, errors"]
        TEN["Tenants<br/>keys, policy"]
        RT["Router (pure)<br/>rules · kNN · Jev"]
        PRV["Providers<br/>adapter, retries"]
        TR["Traces & pricing"]
        HAR["Harness + CLI<br/>matrix, compare, gate"]
        DASH["Dashboard API<br/>+ React UI"]
    end

    DB[("PostgreSQL + pgvector")]
    OR["OpenRouter<br/>(LLM provider)"]
    EMB["Embedding model"]
    JEV["Jev API"]

    APP -->|"POST /v1/chat/completions"| API
    OP --> DASH
    CI --> HAR
    API --> TEN --> RT --> PRV --> OR
    RT -.->|kNN| EMB
    RT -.->|zero-shot| JEV
    API --> TR
    HAR -->|"pinned-model calls"| API
    HAR -->|"scores strategies offline"| RT
    TEN --- DB
    TR --- DB
    HAR --- DB
    RT -.->|"neighbour search (port)"| DB
    DASH --- DB
```

| Part | Responsibility | Boundary |
|---|---|---|
| **HTTP API** | Parse and validate requests (Zod); authenticate; map every error to the OpenAI error format; assign a request ID | The only entry point for clients; calls modules through their interfaces |
| **Tenants** | Store tenants, hashed API keys and policy (allowed models, strategy, default and tool models, budget) | Owns `tenants`; exposes `authenticate(key)` and `getPolicy(tenantId)` |
| **Router** | Turn a request plus a policy into a decision: model, reason and timings | Pure module. Uses the ports `Embedder`, `NeighbourIndex` and `JevClient`; has no knowledge of HTTP or SQL |
| **Providers** | Call the LLM provider with a timeout and retries; classify errors; return text and token usage | `ProviderAdapter` interface (Strategy pattern); a factory picks the implementation. Real: OpenRouter. Test: fake provider |
| **Traces & pricing** | Write one trace per request; compute cost from a dated price table | Owns `gateway_calls` and `model_prices` |
| **Harness + CLI** | Datasets, response matrix, strategy comparison, CI gate, kNN training examples | Owns `datasets`, `test_cases`, `matrices`, `matrix_cells`, `router_examples`, `reports`. Calls models **through the gateway** with pinned models, and calls the router module directly for offline scoring |
| **Dashboard** | Read-only API with aggregates, plus a small React UI | Reads through views; writes nothing |
| **External: OpenRouter** | One API key, many models | Reached only through the Providers module |
| **External: embedding model and Jev** | Inputs for the kNN and Jev strategies | Behind ports. Each call has its own time limit, and a failure triggers the fallback |

Two design choices follow from the evidence review. First, the harness sends its model calls through the gateway as its own tenant (`harness`). The experiment then reuses the real adapters, retries and pricing, and every experiment call shows up in the traces. Second, strategies are scored **offline** against a stored response matrix instead of live traffic (ADR-0004).

## 5.2 Data model

```mermaid
erDiagram
    TENANTS ||--o{ GATEWAY_CALLS : makes
    MODEL_PRICES ||--o{ GATEWAY_CALLS : "prices (version)"
    DATASETS ||--o{ DATASET_VERSIONS : has
    DATASET_VERSIONS ||--o{ TEST_CASES : contains
    DATASET_VERSIONS ||--o{ MATRICES : "answered in"
    MATRICES ||--o{ MATRIX_CELLS : has
    TEST_CASES ||--o{ MATRIX_CELLS : "answered by model"
    MATRICES ||--o{ ROUTER_EXAMPLES : "labels from"
    MATRICES ||--o{ REPORTS : "scored in"
```

| Entity | Essential fields | Why it matters |
|---|---|---|
| `tenants` | id, name, api_key_hash, allowed_models[], strategy, strategy_config (JSONB), default_model, tool_model, budget_usd (R10) | Isolation and per-tenant routing policy |
| `model_prices` | model, price_version, input_per_mtok, cached_input_per_mtok, output_per_mtok, valid_from | Prices change. Every cost must be traceable to the price list used |
| `gateway_calls` (trace) | id, request_id (unique), tenant_id, session_id?, requested_model, chosen_model, strategy, decision_reason, router_local_ms, router_external_ms, upstream_ms, total_ms, attempts, input_tokens, cached_tokens, output_tokens, cost_usd, price_version, status, error_code, created_at | R3, the dashboard (R8) and the Q1/Q2 measurements |
| `datasets`, `dataset_versions` | name; version, content_hash, frozen | A fair comparison needs identical test data |
| `test_cases` | id, dataset_version_id, external_id, split (`train` / `eval`), input (JSONB), expected (JSONB) | One question with its answer key; the split prevents data leakage |
| `matrices` | id, dataset_version_id, model_list[], price_version, status | One response matrix: a fixed dataset, models and prices |
| `matrix_cells` | matrix_id, test_case_id, model, answer, passed, grader_reason, tokens, cost_usd, latency_ms, status | One model's graded answer to one case |
| `router_examples` | id, matrix_id, test_case_id, embedding vector(384), label (`cheap_ok` / `needs_strong`), embedding_model | Training data for the kNN strategy |
| `reports` | id, matrix_id, strategy, config_hash, seed, results (JSONB), created_at | Reproducible experiment results (Q3) |

Status values: trace `succeeded | failed`; matrix `building | complete | complete_with_errors`; cell `ok | error`.

### Invariants

| # | Invariant | How it is enforced |
|---|---|---|
| I1 | Exactly one trace per client request | `request_id` is unique. The trace is written on every exit path (success and failure) before the response is sent |
| I2 | The chosen model is always in the tenant's `allowed_models` | Checked when the policy is saved and again after every decision. A violation counts as a router failure and triggers the fallback |
| I3 | A dataset version that a matrix has used is never modified | `frozen = true` on first use. New content creates a new version |
| I4 | At most one cell per (matrix, case, model) | `UNIQUE (matrix_id, test_case_id, model)`. Building or resuming a matrix is idempotent and never pays twice for the same cell |
| I5 | Strategies are compared only within one matrix | The comparer receives a single `matrix_id`. Comparing across matrices is refused |
| I6 | kNN training examples never come from `eval` cases | Examples are built only from `split = 'train'`. A test asserts that the two sets do not overlap |
| I7 | Every cost can be recomputed | The trace stores the token counts and `price_version`; cost = tokens × prices of that version |
| I8 | A tenant never sees another tenant's data | Every query on tenant data filters by `tenant_id`; an isolation test covers it |

## 5.3 Core feature end to end: a chat request with `model: "auto"` (R4)

### Normal flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client app
    participant A as HTTP API
    participant T as Tenants
    participant R as Router
    participant X as Embedder / Jev
    participant P as Provider adapter
    participant O as OpenRouter
    participant L as Traces

    C->>A: POST /v1/chat/completions {model:"auto", messages}
    A->>A: validate body (Zod), assign request_id
    A->>T: authenticate(key), getPolicy(tenant)
    T-->>A: policy
    A->>R: decide(request, policy)
    alt request has tools
        R-->>A: {model: tool_model, reason: "rule:tools"}
    else normal request
        R->>X: embed / ask Jev (only if the strategy needs it, time-limited)
        X-->>R: vector / probabilities
        R-->>A: {model, reason, router timings}
    end
    A->>P: chat(model, messages, timeout)
    P->>O: HTTP request
    O-->>P: answer + token usage
    P-->>A: normalized response
    A->>L: write trace (tokens, cost, timings, status)
    A-->>C: 200 OpenAI-format response + X-Triage-Model, X-Triage-Request-Id
```

| Step | Interaction | Result |
|---|---|---|
| 1–2 | The client sends a request; the API validates the body | An invalid body gets 400 at once, with no upstream call |
| 3–4 | The key is checked and the tenant's policy is loaded | An unknown key gets 401 |
| 5–9 | The router applies the fixed tool rule, then the tenant's strategy | Decision with model, reason (e.g. `knn:cheap_ok(k=7, 5/7)`) and local and external timings |
| 10–13 | The adapter calls OpenRouter with a timeout | Answer and token usage |
| 14 | The trace is written | One row per request (I1); cost from the current price version (I7) |
| 15 | The response returns to the client | The body is unchanged in OpenAI format; the headers show the chosen model and the request ID |

**Strategies (R4).**
- **Rules:** thresholds on simple features such as prompt length, number of messages and keywords. Configured per tenant; no external calls.
- **kNN:**
  1. embed the last user message;
  2. find the k nearest `router_examples` (cosine distance, ADR-0005);
  3. if the share of `needs_strong` labels is at least a threshold θ, choose the strong model, otherwise the cheap one.

  k and θ are tuned on the `train` split only.
- **Jev:** send the last user message with one typed question, such as "can a small model answer this correctly?" with options `yes` / `no`. Choose the cheap model if P(yes) ≥ θ.
- **Session pinning (R11, Should):** if `X-Session-Id` was seen in the last hour, reuse that session's model and skip the strategy.

### Failure path 1: the strategy fails (fail-open)

| Step | Interaction | Result |
|---|---|---|
| 6a | The Jev or embedding call exceeds its time limit (e.g. 300 ms) or returns an error, or the decision names a model outside `allowed_models` (I2) | The router catches the failure and returns `{model: default_model, reason: "fallback:<cause>"}` |
| 10–15 | The normal flow continues with the default model | The client gets a normal answer. The trace shows the fallback, and the dashboard counts fallbacks per strategy |

A helper component must not break the client's request, so the router fails *open*.

### Failure path 2: the provider fails (no false success)

| Step | Interaction | Result |
|---|---|---|
| 11a | OpenRouter times out, or returns 429 or 5xx | The adapter classifies the error as retryable and retries up to 2 more times with exponential backoff and jitter (R2) |
| 11b | A retry succeeds | The flow continues; the trace records `attempts = 2` or `3` |
| 11c | All attempts fail, or the error is not retryable (e.g. 400) | The API returns 502/504 (or 400) in OpenAI error format with the request ID. The trace is written with `status = failed` and `error_code` |

**Other failures, in brief.** If the database is unavailable during authentication, the API returns 503: it fails *closed*, because an unauthenticated request must never be served. If the trace write fails after a successful answer, the answer is still returned and the error is logged with the request ID. Losing one trace row is better than failing a request the user has already paid for. This is a known exception to I1, and an alert counts it.

## 5.4 Interface contracts

### 5.4.1 Public HTTP API (R1)

| Item | Specification |
|---|---|
| Operation | `POST /v1/chat/completions` |
| Input | Headers: `Authorization: Bearer <tenant key>`, optional `X-Session-Id`. Body (OpenAI subset): `model` (`"auto"` or an allowed model ID), `messages`, optional `tools`, `temperature`, `max_tokens`, `stream` (Should, R12) |
| Success | `200` with an OpenAI `chat.completion` object. Headers: `X-Triage-Request-Id`, `X-Triage-Model`, `X-Triage-Reason` |
| Expected failures | `400 invalid_request`, `401 invalid_api_key`, `403 model_not_allowed`, `429 budget_exceeded` (R10), `502 upstream_error`, `504 upstream_timeout`, `503 service_unavailable`; all in OpenAI error format |
| Unexpected failure | `500 internal_error` with the request ID. The full stack trace goes only to the server log, never to the client |

Because the body format is OpenAI's, the client integration (R9) is a configuration change: AI Second Brain only sets the base URL, the key and `model: "auto"`.

### 5.4.2 Internal module contracts (TypeScript)

```ts
// Router (pure module)
interface RoutingInput { lastUserMessage: string; messageCount: number; hasTools: boolean; sessionId?: string }
interface Decision { model: string; reason: string; localMs: number; externalMs: number }
interface RoutingStrategy { readonly name: "rules" | "knn" | "jev"; decide(input: RoutingInput, policy: TenantPolicy): Promise<Decision> }

// Ports the router depends on (implemented outside it)
interface Embedder { embed(text: string, signal: AbortSignal): Promise<number[]> }
interface NeighbourIndex { nearest(vector: number[], k: number): Promise<{ label: "cheap_ok" | "needs_strong"; distance: number }[]> }
interface JevClient { classify(text: string, options: readonly string[], signal: AbortSignal): Promise<Record<string, number>> } // probability per option

// Providers (Strategy + Factory)
interface ProviderAdapter {
  chat(req: ChatRequest, opts: { timeoutMs: number }): Promise<ProviderResult> // throws ProviderError { retryable: boolean, code }
}
```

### 5.4.3 Harness CLI (R5–R7)

| Command | What it does | Exit codes |
|---|---|---|
| `triage matrix build --dataset <name>@<ver> --models <a,b>` | Each model answers each case through the gateway; cells are graded and stored; resumable (I4) | 0 complete; 2 invalid input; 3 infrastructure |
| `triage compare --matrix <id> --strategies rules,knn,jev [--seed N]` | Scores the strategies and the three baselines offline; writes a report | 0; 2 |
| `triage gate --matrix <id> --baseline <report>` | R7: fails if accuracy drops significantly against the baseline report | 0 pass; 1 quality regression; 3 infrastructure, never a silent pass |

## 5.5 Technical trade-off: where the kNN search runs

The kNN strategy must find the nearest training examples within Q2's local budget (≤ 10 ms at p95). The expected workload is up to about 5,000 examples of 384 dimensions per model pair.

| Criterion | A: pgvector query in PostgreSQL | B: in-memory index in the gateway process |
|---|---|---|
| Required operations | Exact or HNSW k-nearest search in SQL; same store as the examples | Brute-force cosine distance over an array: at 5,000 × 384 that is about 2 million multiply-adds per query |
| Team and delivery | One source of truth; no syncing; teaches vector search in Postgres | Simple code, but needs loading at startup and reloading after retraining |
| Operations | One database round-trip per decision | Memory per process; each instance must reload after an update |
| Evidence | **Spike test (M3, before kNN is built):** 5,000 random vectors, 1,000 queries, measure p95 | The same spike, in process |

**Decision:** A, pgvector (ADR-0005). It keeps one source of truth, and it is the main reason the database includes pgvector now that the semantic cache has been cut. If the spike shows p95 above 10 ms, switch to B behind the same `NeighbourIndex` port. No other code changes, because the router only knows the interface.

## 5.6 Decision records

| ADR | Decision | Main reason | Cost we accept | Reconsider when |
|---|---|---|---|---|
| 0001 | PostgreSQL + pgvector | SQL for statistics, transactions for budgets, vector search for kNN, one database | Migrations and schema discipline | Vector search becomes a measured bottleneck |
| 0002 | Modular monolith | Solo developer, low load; simple deployment; boundaries kept | One release cycle for all modules | A module needs independent scaling |
| 0003 | ~~The harness calls the system under test over HTTP~~ | Superseded by 0004 | — | — |
| **0004** | Strategies are scored offline on a stored response matrix; models are called through the gateway | Paired comparison, budget (each cell is paid once), reproducibility | The matrix ages as models and prices change, so every matrix is dated | Live A/B traffic becomes available |
| **0005** | kNN neighbour search in pgvector, behind a port | One source of truth; swappable | A database round-trip per decision | The spike shows p95 above 10 ms |

The full ADRs are in `docs/adr/`.

## 5.7 Deployment

- **Local and CI.** Docker Compose starts three services:
  - `db`: PostgreSQL with pgvector;
  - `gateway`: the Node server, which also serves the built React dashboard;
  - `harness`: the same image, started with the CLI entry point.

  One command, `docker compose up`, starts everything. GitHub Actions uses the same Compose file.
- **Cloud demo.** The same image runs on a low-cost container host with managed PostgreSQL. Secrets (OpenRouter and Jev keys) come only from environment variables and are never committed.
- **CI pipeline.**
  1. Lint and unit tests.
  2. Integration tests against the gateway with the fake provider.
  3. The gate job: scores the changed strategy on the stored smoke matrix, a JSON fixture in the repository that includes precomputed embeddings. The job makes no paid model calls and fails closed (exit 3) if a required external call, such as Jev, is unavailable.

## 5.8 How the design supports acceptance tests and experiments

- **Fake provider.** A scripted provider adapter answers instantly and can be told to time out or fail N times. It drives the R2 retry tests, the R4 routing tests and the Q1 overhead measurement.
- **Routing fixtures.** Fixture prompts with known expected models, together with stub `Embedder`, `NeighbourIndex` and `JevClient` ports, make R4 deterministic. A stub that times out tests failure path 1.
- **Synthetic matrix.** 100 cases in which the cheap model is correct on 60 known ones. It checks the R6 report against a hand calculation.
- **Timing fields in the trace.** `router_local_ms`, `router_external_ms`, `upstream_ms` and `total_ms` give Q1 and Q2 directly from SQL, with no separate instrumentation.
- **Reproducibility.** Frozen dataset versions (I3), dated prices (I7), a fixed random seed and a train/eval split (I6) mean a report can be re-run byte for byte (Q3).
- **Experiment.** One matrix is built from the public datasets; rules, kNN and Jev are compared with always-cheap, always-strong and random-at-matched-share, each with paired 95% bootstrap confidence intervals. The router's own latency and cost are reported next to quality.

## 5.9 Exit check: where does the most important requirement become executable behaviour?

- **Requirement:** R4, routing for `model: "auto"`.
- **Responsible component:** the Router module. Its `RoutingStrategy.decide()` contract (§5.4.2) is called by the HTTP API (§5.4.1).
- **Test:** an integration test that starts the gateway with the fake provider and stubbed ports. It sends the routing fixtures and then queries `gateway_calls`. It asserts:
  - the chosen model and reason for each fixture;
  - `rule:tools` for requests with tools;
  - `fallback:jev_timeout` with a successful 200 when the Jev stub times out.

## 5.10 Open questions

- **Where embeddings are computed.** Options: an embedding API (a network call of about 50–200 ms) or a small local model in the Node process (about 384 dimensions, no network). This decides whether kNN meets Q2 end to end. It will be measured in the spike together with ADR-0005.
- **The Jev question format.** The exact question and options, and the latency measured from Israel.
- **Streaming (R12).** How to read token usage from a streamed answer from OpenRouter, so that traces stay correct.
