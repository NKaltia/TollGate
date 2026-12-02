# Tollgate

**A cost-aware LLM gateway that routes each request to the cheapest model that is good enough, with an evaluation harness that proves the savings do not cost quality.**

*Tollgate is a working name.*

Final-year B.Sc. Computer Science project, Afeka College of Engineering.
Author: Nikita Kaltia · Supervisor: Yair

📄 One-page overview (approved by the supervisor): [PDF](docs/one-pager/Tollgate-one-pager.pdf)

---

## The problem

Applications that use LLMs often send every request to one strong, expensive model. Many requests are simple: a short factual question, a rewrite, a classification. A model that costs many times less would answer them just as well. Picking the model by hand for each request is impossible, and picking it badly lowers quality in ways that are hard to notice.

So there are two questions:
1. **Which model should answer this request?** It should be the cheapest one that will still answer well.
2. **How do we know the answer is right?** A cheaper setup must be measured, not assumed, to be good enough.

## The solution

Tollgate has two parts that work together.

- **The gateway (the product).** It is an OpenAI-compatible service that sits between an application and model providers. When a request asks for `model: "auto"`, a **router** decides which model to send it to. Every call is traced with the chosen model, the routing decision, tokens, cost and latency.
- **The evaluation harness (the measuring instrument).** It runs versioned datasets with known answers through the gateway, grades the answers and compares configurations with statistical confidence. It has three jobs:
  1. It produces **labelled data** to train the learned router.
  2. It produces a **cost-vs-quality report** for each routing strategy.
  3. It acts as a **CI gate** that blocks a change which significantly lowers quality.

The gateway saves money, and the harness shows what that saving costs in quality.

## Architecture

```mermaid
flowchart LR
    C["Client application<br/>(OpenAI SDK, LangChain, any<br/>OpenAI-compatible client)"]
    subgraph G["Tollgate gateway"]
        T["Tenant & policy<br/>API key, limits, settings"]
        R["Router<br/>pluggable strategies"]
        A["Provider adapters<br/>Strategy + Factory,<br/>timeouts, retries"]
        L[("Trace & cost log<br/>PostgreSQL")]
        T --> R --> A
        T -.-> L
        R -.-> L
        A -.-> L
    end
    P["Model providers<br/>OpenRouter, Gemini…<br/>cheap & fast / strong & costly"]
    H["Evaluation harness<br/>(offline & CI)"]
    C -- "OpenAI format<br/>model: auto" --> T
    A --> P
    H -- "tests & trains" --> T
```

- **Tenant & policy.** A tenant is a client of Tollgate: a company or an application with its own API key. This block authenticates the key, loads the tenant's settings (allowed models, routing strategy, cost-vs-quality trade-off, budget) and keeps tenants' data isolated.
- **Router.** It chooses a model for each `"auto"` request using one of the strategies below.
- **Provider adapters.** They translate between the OpenAI format and each provider's API, and handle timeouts and retries.
- **Trace & cost log.** It records every call so that costs and decisions can be inspected and evaluated.

The system is built as a **modular monolith** ([ADR-0002](docs/adr/0002-modular-monolith.md)) on **PostgreSQL + pgvector** ([ADR-0001](docs/adr/0001-database-postgresql.md)). The harness treats the system under test as a black box over HTTP ([ADR-0003](docs/adr/0003-sut-black-box-http.md)).

## Routing strategies

The research compares these strategies on the same datasets, measuring cost, quality and the router's own overhead (latency and price of the decision):

| # | Strategy | Idea |
|---|----------|------|
| 1 | **Rules** | Hand-written rules on simple features, such as request length and keywords. This is the baseline. |
| 2 | **Learned classifier** | kNN or logistic regression on request embeddings, trained on labels produced by the evaluation harness ("was the cheap model good enough for this request?"). |
| 3 | **Jev zero-shot classifier** | A ready-made classifier that picks from predefined options without training on our data. |
| 4 | **Cascade** *(if time allows)* | Try the cheap model first and escalate to a stronger one when the answer looks unreliable. |

**Requests with tools.** If a request carries a tool list (`tools`), the router's first rule sends it to the model the tenant configured for tool use (by default, the strong model). Automatic routing of agent traffic is future work, so the savings target is mainly tool-free traffic: chat, Q&A and RAG.

## How a client connects

The client keeps its existing LLM code. It changes only the base URL, the API key and, optionally, the model name. No new SDK or interface is needed, because Tollgate speaks the OpenAI-compatible API.

```ts
// before
new ChatOpenAI({ model: "gpt-x", apiKey: PROVIDER_KEY });

// after: same code, pointed at Tollgate
new ChatOpenAI({
  model: "auto", // let the router choose; or pin a model to get tracing only
  apiKey: TOLLGATE_KEY,
  configuration: { baseURL: "https://tollgate.example/v1" },
});
```

What the client can choose:
- **`"auto"` or a fixed model.** With `"auto"` the router decides. With a pinned model, the request passes through and only gets tracing.
- **Strategy and trade-off per tenant,** for example "save more" or "quality first".
- **The model for tool requests.**
- **Easy exit.** Switching the base URL back disconnects Tollgate.

## Delivery options

There is one Docker image, and it can run in two places:

| | Hosted service (demo) | Self-hosted (Docker Compose) | Embedded npm library *(not planned)* |
|---|---|---|---|
| Who runs it, pays, keeps it up | we do: cloud host + managed Postgres | the client, on its own servers | runs inside the client's app (JS/TS only) |
| Prompts and data | pass through us (a third party) | stay with the client | stay with the client |
| Extra network hop | yes, a few ms against seconds for the LLM call | yes, inside the client's network | no |
| Traces, keys, budgets | central, on our side | central, at the client | spread across apps |
| Router updates | we deploy once | the client pulls a new image | every app is redeployed |

The router is written as a pure module with no HTTP code inside, so it could later be published as a library without changes.

## Scope

| Priority | Feature |
|----------|---------|
| **Must** | OpenAI-compatible gateway with provider adapters (1–3 providers) |
| **Must** | Router with three strategies: rules, learned classifier, Jev zero-shot |
| **Must** | Trace & cost log for every call |
| **Must** | Evaluation harness: datasets, graders, strategy comparison, CI gate |
| **Should** | Cascade strategy · per-tenant policies |
| **Could** | Shadow mode (log what the router *would* choose) · exact/semantic response cache · dashboard |

**Out of scope:** training large models, automatic routing of tool requests, multi-region deployment.

## Research questions

- Which routing strategy gives the best **cost vs. quality** trade-off on a given workload?
- How much labelled evaluation data does a learned router need?
- What does the routing decision itself cost in latency and money?
- *Optional:* does routing quality hold for Hebrew and Russian, not only English? Cheap models are often weaker in these languages, and the same text takes more tokens.

## Open design questions

- **Routing vs. provider prompt caching.** Providers cache the repeated start of a prompt (system prompt, tool list) separately for each model, and cached input is much cheaper. Switching models between requests of one conversation loses that cache, so per-request routing can cost more than it saves. A possible answer is session-level ("sticky") routing when the client sends a session ID.
- **Our own response cache.** Does it add enough on top of routing and provider caching to be worth measuring?

## Documents

| # | Document | Status |
|---|----------|--------|
| — | [One-page overview](docs/one-pager/Tollgate-one-pager.pdf) | Approved by supervisor |
| 1 | [Project definition](docs/01-project-definition.md) | Draft v1, being updated for the routing focus |
| 2 | [Literature review](docs/02-literature-review.md) | Draft v1, routing papers to be added |
| 3 | [Competitors review](docs/03-competitors-review.md) | Draft v1, routers to be added |
| 4 | [Requirements: testable MVP scope](docs/04-requirements.md) | Draft v1, being updated for the routing focus |
| 5 | [Detailed design](docs/05-detailed-design.md) | Draft v0, being updated for the routing focus |
| — | [Roadmap and milestones](docs/ROADMAP.md) | v1 |
| — | [Course deliverables tracker](docs/COURSE_DELIVERABLES.md) | Ongoing |
| — | [Architecture Decision Records](docs/adr/README.md) | Ongoing |
| — | [Learning log](docs/learning/LEARNING_LOG.md) | Ongoing |

> **Note on the focus change.** An earlier version of this project made semantic-cache safety the main research question. After the supervisor's feedback, the focus moved to **comparing routing strategies**. This connects the gateway (the product), the router (the main mechanism) and the evaluation harness (the instrument and source of training data) into one story. Documents 1–5 still partly describe the earlier focus and are being updated.

## Status

Planning and design phase. The direction was approved by the supervisor; implementation code has not started yet.

## Related work

- **Research:** RouteLLM (ICLR 2025), FrugalGPT (2023).
- **Products:** OpenRouter Auto Router, Not Diamond.
- **Gateways:** LiteLLM, Portkey.

## Planned stack

TypeScript, Node.js, PostgreSQL + pgvector, Docker / Docker Compose, GitHub Actions, OpenRouter and provider APIs.
