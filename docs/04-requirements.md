# 4. Requirements: Testable MVP Scope

*Draft v2 · December 2026 · course deliverable for class 6 · replaces draft v1, which described the earlier semantic-cache focus*

## 4.1 Scope and stakeholders

### Stakeholders

| Stakeholder | Question | What we need to learn |
|---|---|---|
| **Application developer** (primary user, a *tenant*). Example: the author's RAG assistant AI Second Brain | "If I point my app at Tollgate, do I pay less without worse answers? Can I see what each call cost?" | Minimal client change; which cost and quality numbers matter |
| **Platform operator** (runs Tollgate; in this project, the author) | "Which routing strategy should a tenant use, and is a router change safe to release?" | Tenant settings, experiment report, CI release rule |
| **End users of the client app** (indirect) | "Are answers still correct and fast? Is my data separate from other apps'?" | Latency limits, tenant isolation |
| **Course team** | "Where does the demo run, and can the results be reproduced?" | Deployment and budget constraints, reproducibility |

### Core journey

1. The operator creates a tenant with an API key. The tenant's settings are: allowed models, a routing strategy, a model for tool requests, and a default model.
2. The developer changes three settings in the existing app: base URL, API key, and `model: "auto"`. No other code changes.
3. For every request, Tollgate authenticates the tenant, lets the router pick a model, calls the provider, returns the answer in OpenAI format and stores a trace with cost and latency.
4. The operator runs an experiment. The harness builds a **response matrix**: every candidate model answers every case of a dataset version once. It then scores each strategy and each baseline against that matrix and produces a cost-vs-quality report.
5. A dashboard shows spend, estimated savings, recent routing decisions and the latest experiment results.
6. In CI, a change to the router or its configuration is blocked if it significantly lowers quality.

### Exclusions

- **Out of the first version** (kept in the idea bank and may be added later): cascade strategy, response caching, shadow mode, a second learned strategy (logistic regression), Hebrew/Russian evaluation, automatic routing of tool requests, a second upstream provider, an npm library.
- **Never in scope:** training models; routing embedding calls (client apps send them directly to their provider); multi-region deployment, Kubernetes, microservices; publishing results based on private user data (experiments use public datasets).

## 4.2 Prioritized functional requirements

Priorities: **Must** = essential to the first version; **Should** = after the core works. Could/Later items are the idea bank listed under Exclusions.

| ID | Requirement | Acceptance check (summary) | Priority |
|---|---|---|---|
| R1 | OpenAI-compatible `POST /v1/chat/completions` with tenant API keys; a pinned model passes through unchanged | The official OpenAI SDK, pointed at Tollgate, gets a valid response; an invalid key gets 401 and no upstream call is made | Must |
| R2 | Reliable upstream calls: timeout, retries with exponential backoff and jitter on retryable errors only | With a fake provider that fails twice and then succeeds, the client gets one success after exactly 3 upstream attempts; a 400 from the provider is not retried | Must |
| R3 | A trace record for every call: tenant, requested and chosen model, strategy, decision reason, tokens, cost, latency split (router / upstream / total), status | After 20 requests, exactly 20 trace records exist, and each cost equals tokens × the price table | Must |
| R4 | Router for `model: "auto"` with three per-tenant strategies (rules, kNN, Jev) and fixed rules for tool requests and router failure | Fixture requests are routed as specified (see details below) | Must |
| R5 | Harness builds a response matrix for a dataset version and grades it with deterministic graders | A 3-case dataset × 2 models produces 6 graded cells; a malformed dataset is rejected before any model call | Must |
| R6 | Strategy comparison report: each strategy and three baselines (always-cheap, always-strong, random at matched strong-call share) with quality, cost and a paired 95% CI against the random baseline | On a synthetic matrix with known answers, the report matches values computed by hand | Must |
| R7 | CI gate on router or config changes, run on a small smoke dataset | A deliberately worsened router config fails the check; an unchanged config passes | Must |
| R8 | React dashboard: spend and estimated savings per tenant and day, recent routing decisions, latest experiment report | For a seeded trace table, every number on the dashboard equals the matching SQL aggregate | Must |
| R9 | Integration: AI Second Brain sends its chat-completion calls through Tollgate | Its existing tests pass through Tollgate, and its calls appear in the trace log under its tenant | Must |
| R10 | Per-tenant budget limit | Requests beyond the limit are rejected with 429 and a clear reason (see Q4) | Should |
| R11 | Session-level ("sticky") routing when the client sends a session ID | Two requests with the same session ID get the same model, even if the strategy would choose differently | Should |
| R12 | Streaming responses (`stream: true`) | A streamed answer arrives in chunks, and its trace has correct token counts | Should |

### Detailed acceptance criteria for the core requirements

**R4: Router for `model: "auto"` (the core requirement)**
- **Given** a tenant whose strategy is set to S, and a fixture set of prompts whose expected choice under S is known,
- **When** each prompt is sent with `model: "auto"`,
- **Then** the chosen model equals the expected one for every fixture. The trace records the strategy, the chosen model and a decision reason.
- **Also check (tools):** a request with a non-empty `tools` field goes to the tenant's tool model whatever the strategy, and the reason is recorded as `rule:tools`.
- **Also check (failure):** if the strategy fails, for example when the Jev API times out or the embedding call errors, the request still succeeds with the tenant's default model. The trace records `fallback:<cause>`. The client never sees the router's error.

**R6: Strategy comparison report**
- **Given** a completed response matrix for one dataset version,
- **When** the operator runs the comparison,
- **Then** for each strategy and baseline, the report shows:
  - accuracy;
  - total cost;
  - share of calls sent to the strong model;
  - the paired accuracy difference against the random baseline at the same share, with a 95% bootstrap confidence interval.
- **Evidence (how R6 itself is tested):** a synthetic matrix of 100 cases in which the cheap model is correct on exactly 60 known cases. An "oracle" test strategy must reach 100% accuracy with 40% strong calls. Always-cheap must reach 60%. Both values are checked against the hand calculation. With a fixed seed the random baseline gives the same numbers on every run.

**R7: CI gate**
- **Given** a pull request that changes the router code or a strategy configuration,
- **When** CI scores the changed strategy on the smoke dataset's stored response matrix,
- **Then** the check fails only if accuracy drops significantly against the stored baseline (95% CI of the paired difference entirely below 0), and the report is attached to the CI run.
- **Also check (failure):** if the matrix is missing or the budget is exhausted, the check fails with an infrastructure reason. It never passes by default.

## 4.3 Quality requirements (measurable)

| ID | Requirement | Measurement method and environment |
|---|---|---|
| Q1 | **Gateway overhead.** For 95% of requests, the gateway's own processing time, excluding upstream time and the router's external calls, is ≤ 50 ms. | A fake provider that answers instantly, and 10 concurrent clients sending 1,000 requests. The gateway records its handling time minus upstream wait and external router calls, and we report the p95. Cross-check: the p95 through the gateway compared with the p95 sent directly to the fake. Hardware and versions are recorded. |
| Q2 | **Router decision time.** The local part of a decision (rules, or the kNN lookup without the embedding call) is ≤ 10 ms at p95. External calls (embedding, Jev) are measured and reported per decision. | Same load test as Q1, router timings from the trace. |
| Q3 | **Reproducibility.** Re-scoring any strategy on the same response matrix gives identical numbers. | Run the comparison twice (the random baseline uses a fixed seed) and compare the reports byte for byte. |
| Q4 | **Budget safety** (with R10). Spend never exceeds the limit by more than the cost of requests already in flight when the limit was reached. | A low limit, 10 concurrent clients; recorded spend is compared with the limit. |

## 4.4 Constraints

| Constraint | Justification |
|---|---|
| Runs with Docker Compose on one laptop. The demo runs on a free or low-cost cloud host with managed PostgreSQL. | Course demo environment, no hosting budget. Delivery choice in the README |
| LLM API spend ≤ $10 per month | Personal budget. The response matrix is built once per dataset version, and strategies are scored offline at no extra cost (evidence review, theme E) |
| One upstream provider: OpenRouter (one key, many models); a fake provider for tests | Budget and time. Adapters use Strategy + Factory so a second provider can be added |
| Public datasets with verifiable answers for experiments; AI Second Brain traffic only for live traces | Reproducibility; no third-party user data |
| Single developer, about 5–8 hours per week | The Must requirements alone form a complete project |
| TypeScript, Node.js, PostgreSQL + pgvector | Design choices, justified in ADR-0001 and ADR-0002 |

## 4.5 Traceability

Router and harness requirements follow the evidence review (`02-evidence-review.md`):
- R4 follows themes B and D: rules as a baseline, kNN, Jev.
- R5 and R6 follow themes A, B and E: baselines, the response matrix and paired confidence intervals.
- R11 follows theme F: provider prompt caching.
- R2 follows theme H: retries.

## 4.6 Exit check: can someone else tell whether the core requirement passes?

- **Requirement:** R4, routing for `model: "auto"`.
- **Criterion:** every fixture prompt reaches its expected model. Tool requests go to the tool model. A failing strategy falls back to the default model without an error reaching the client.
- **Evidence collected:** an automated integration test (running gateway, fake provider) sends the fixtures, reads the trace table and asserts the chosen model and reason per fixture. Anyone can run it with one command.

## 4.7 Largest open details

- **Datasets:** which public datasets with verifiable answers to use (candidates: MMLU-Pro, GSM8K, MATH), and how large the smoke set can be within budget.
- **Jev and models:** Jev's real latency from Israel; which cheap and strong models to use. Every experiment is tied to a dated model list and price table.
