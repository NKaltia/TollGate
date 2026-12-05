# 1. Project Definition and Proposal

*v2 · December 2026 · follows the lesson 01 proposal structure · replaces v1, which described the earlier semantic-cache focus. The one-page overview approved by the supervisor is in `one-pager/`.*

## 1.1 Problem and user

**User.** A developer or a small team that has added an LLM feature to an application, such as a chatbot, a Q&A assistant or a RAG search. The project's own example user is the author's RAG assistant, AI Second Brain.

**Current difficulty.**
- Such applications usually send every request to one strong, expensive model, even though many requests (short facts, simple questions, rewrites) would be answered just as well by a model that costs many times less.
- Choosing the model per request by hand is impossible.
- Choosing it by a guess lowers quality in ways nobody notices until users complain.
- Most teams also cannot see what each call costs and how long it takes.

**Why it matters.** LLM calls are a growing share of the running cost of AI features. Routing between cheap and strong models is an established way to cut that cost (evidence review, theme A), but only if someone can show that quality did not drop.

## 1.2 Proposed solution

**Tollgate** is a cost-aware LLM gateway with an evaluation harness.
- **Gateway.** An OpenAI-compatible service. The client changes only the base URL, the API key and `model: "auto"`, and Tollgate's router picks a model for each request. Every call is traced with the chosen model, the routing reason, tokens, cost and latency.
- **Evaluation harness.** It measures whether the savings cost quality:
  1. it builds a response matrix (every candidate model answers every case of a public dataset once);
  2. it scores each routing strategy against trivial baselines with paired statistics;
  3. it blocks a router change in CI if quality drops significantly.

**Technical contribution** (what the author implements and investigates):
- a production-style backend: proxy, retries, tracing, cost accounting, tenant isolation;
- three routing strategies:
  - hand-written rules;
  - a kNN classifier over embeddings, trained on labels from the harness;
  - the Jev zero-shot classifier;
- an evaluation pipeline with a CI gate;
- a controlled comparison of the strategies that also reports the router's own overhead.

Similar routing already exists in products (LiteLLM, OpenRouter, Not Diamond). This project does not claim a new router. It builds the system end to end and compares the strategy families honestly on one workload (evidence review §2.5).

## 1.3 First version

| Core first version (Must) | Later possibilities (idea bank) | Outside this scope |
|---|---|---|
| OpenAI-compatible chat endpoint with tenant keys | Cascade strategy | Training or fine-tuning models |
| Retries and timeouts for provider calls | Response cache (exact or semantic) | Embedding-call routing |
| Trace and cost record for every call | Shadow mode | Multi-region, Kubernetes, microservices |
| Router: rules, kNN, Jev; fixed rule for tool requests; fallback on failure | Logistic-regression router | Publishing results from private user data |
| Harness: response matrix, strategy report with baselines, CI gate | Hebrew/Russian evaluation | |
| Small React dashboard | Smart routing of tool requests | |
| AI Second Brain connected as a real client | More providers; npm library | |

**Should** after the core: per-tenant budgets, session-level ("sticky") routing, streaming. The full prioritized list with acceptance criteria is in `04-requirements.md`.

## 1.4 Success check

| What we will demonstrate | How we will check it |
|---|---|
| AI Second Brain works through Tollgate after changing only its base URL, key and model name | Its existing tests pass through the gateway, and its calls appear in the trace log |
| Requests with `model: "auto"` reach the expected model; tool requests go to the tool model; a failing strategy falls back without an error | Automated routing-fixture test with a fake provider (R4) |
| The comparison report is correct | A synthetic response matrix with known answers; reported values match the hand calculation (R6) |
| A router change that lowers quality is blocked | A deliberately worsened config fails the CI gate; an unchanged one passes (R7) |
| The experiment answers the research question | Rules, kNN and Jev against always-cheap, always-strong and random-at-matched-share, with paired 95% confidence intervals and router overhead |
| The gateway adds little delay | p95 of its own processing time is ≤ 50 ms under load with a fake provider (Q1) |

Numerical targets (Q1–Q4) are stated in the requirements and will be confirmed with the supervisor.

## 1.5 Feasibility

**Capacity.**
- Solo project, about 5–8 hours per week; most implementation time falls in the second semester.
- The scope was deliberately cut to the core above, so that the Must items alone form a complete project.
- Implementation is done with AI coding assistants under explicit project rules (`AGENTS.md`), and every piece is reviewed and explained by the author.

**Resources.**
- **Models:** OpenRouter (one key, many models), within $10 per month. The response matrix is paid for once, and strategies are scored offline at no extra cost.
- **Datasets:** public ones with verifiable answers.
- **Jev:** a public API.
- **Infrastructure:** PostgreSQL + pgvector in Docker; a low-cost cloud host for the demo.

**Largest uncertainty.** Whether the learned (kNN) router can beat the random baseline at matched cost on our workload. Published unified benchmarks show that many routers barely beat simple baselines (evidence review, theme B). A negative result is still a valid result, because the harness exists to detect exactly that. The real risk is an experiment too small to tell.

**Early checks (spikes).**
1. One OpenRouter call through a minimal adapter: confirm that token usage and the cost fields are returned.
2. Measure Jev latency from Israel.
3. Measure pgvector k-nearest search on 5,000 vectors (ADR-0005).
4. Switch AI Second Brain's chat client to an OpenAI-compatible endpoint.
5. Build a small matrix (about 50 cases × 2 models) and check the cost per case, then size the main experiment within the budget.

## 1.6 Team and next action

- **Team.** Nikita Kaltia (solo): design, implementation, evaluation, documentation. Supervisor: Dr. Yair Even-Zohar.
- **Next concrete task.** Set up the repository skeleton:
  - TypeScript workspace;
  - Docker Compose with PostgreSQL + pgvector;
  - a CI workflow;
  - the gateway's `POST /v1/chat/completions` passing a pinned model through to OpenRouter with a trace record (R1, R3).

  This is the base for the runnable version due at class 10.
