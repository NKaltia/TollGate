# Triage

**A cost-aware LLM gateway that routes each request to the cheapest model that is good enough, with an evaluation harness that proves the savings do not cost quality.**

*Formerly called Triage (renamed in December 2026). The one-page overview was approved under the old name.*

Final-year B.Sc. Computer Science project, Afeka College of Engineering.
Author: Nikita Kaltia · Supervisor: Dr. Yair Even-Zohar

📄 One-page overview (approved by the supervisor): [PDF](docs/one-pager/Tollgate-one-pager.pdf)

---

## The problem

Applications that use LLMs often send every request to one strong, expensive model. Many requests are simple: a short factual question, a rewrite, a classification. A model that costs many times less would answer them just as well. Picking the model by hand for each request is impossible, and picking it badly lowers quality in ways that are hard to notice.

So there are two questions:
1. **Which model should answer this request?** It should be the cheapest one that will still answer well.
2. **How do we know the answer is right?** A cheaper setup must be measured, not assumed, to be good enough.

## The solution

Triage has two parts that work together.

- **The gateway (the product).** It is an OpenAI-compatible service that sits between an application and model providers. When a request asks for `model: "auto"`, a **router** decides which model to send it to. Every call is traced with the chosen model, the routing decision, tokens, cost and latency.
- **The evaluation harness (the measuring instrument).** It runs versioned datasets with known answers through the gateway, grades the answers and compares configurations with statistical confidence. It has three jobs:
  1. It produces **labelled data** to train the learned router.
  2. It produces a **cost-vs-quality report** for each routing strategy.
  3. It acts as a **CI gate** that blocks a change which significantly lowers quality.

The gateway saves money, and the harness shows what that saving costs in quality. A small **React dashboard** shows spend, savings, routing decisions and experiment results. The author's RAG app, **AI Second Brain**, is connected as a real client.

## Architecture

```mermaid
flowchart LR
    C["Client application<br/>(OpenAI SDK, LangChain, any<br/>OpenAI-compatible client)"]
    subgraph G["Triage gateway"]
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

- **Tenant & policy.** A tenant is a client of Triage: a company or an application with its own API key. This block authenticates the key, loads the tenant's settings (allowed models, routing strategy, cost-vs-quality trade-off, budget) and keeps tenants' data isolated.
- **Router.** It chooses a model for each `"auto"` request using one of the strategies below.
- **Provider adapters.** They translate between the OpenAI format and each provider's API, and handle timeouts and retries.
- **Trace & cost log.** It records every call so that costs and decisions can be inspected and evaluated.

The system is built as a **modular monolith** ([ADR-0002](docs/adr/0002-modular-monolith.md)) on **PostgreSQL + pgvector** ([ADR-0001](docs/adr/0001-database-postgresql.md)). Strategies are scored offline against a stored response matrix ([ADR-0004](docs/adr/0004-offline-strategy-scoring.md)), and kNN search runs in pgvector behind a port ([ADR-0005](docs/adr/0005-knn-search-pgvector.md)).

## Routing strategies

The experiment compares these strategies with three baselines (always-cheap, always-strong, random at the same share of strong-model calls) on the same response matrix, measuring quality, cost and the router's own overhead:

| # | Strategy | Idea |
|---|----------|------|
| 1 | **Rules** | Hand-written rules on simple features, such as request length and keywords. This is the baseline. |
| 2 | **kNN** | Find the most similar labelled past questions (by embedding) and let them vote: did the cheap model handle them? Labels come from the evaluation harness. |
| 3 | **Jev zero-shot classifier** | A ready-made classifier that picks from predefined options without training on our data. |

If a strategy fails (e.g. a timeout), the request still succeeds with the tenant's default model. Other strategies, such as a cascade, are in the idea bank ([docs/CONTEXT.md](docs/CONTEXT.md)).

**Requests with tools.** If a request carries a tool list (`tools`), the router's first rule sends it to the model the tenant configured for tool use (by default, the strong model). Automatic routing of agent traffic is future work, so the savings target is mainly tool-free traffic: chat, Q&A and RAG.

## How a client connects

The client keeps its existing LLM code. It changes only the base URL, the API key and, optionally, the model name. No new SDK or interface is needed, because Triage speaks the OpenAI-compatible API.

```ts
// before
new ChatOpenAI({ model: "gpt-x", apiKey: PROVIDER_KEY });

// after: same code, pointed at Triage
new ChatOpenAI({
  model: "auto", // let the router choose; or pin a model to get tracing only
  apiKey: TRIAGE_KEY,
  configuration: { baseURL: "https://triage.example/v1" },
});
```

What the client can choose:
- **`"auto"` or a fixed model.** With `"auto"` the router decides. With a pinned model, the request passes through and only gets tracing.
- **The routing strategy per tenant.**
- **The model for tool requests.**
- **Easy exit.** Switching the base URL back disconnects Triage.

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

## Scope of the first version

| Priority | Feature |
|----------|---------|
| **Must** | OpenAI-compatible gateway: tenant keys, retries and timeouts, trace and cost for every call |
| **Must** | Router: rules, kNN, Jev; fixed rule for tool requests; fallback on failure |
| **Must** | Evaluation harness: response matrix, strategy report with baselines, CI gate |
| **Must** | Small React dashboard; AI Second Brain connected as a real client |
| **Should** | Per-tenant budgets · session-level ("sticky") routing · streaming |

Everything else (cascade, response cache, shadow mode, Hebrew/Russian evaluation, more providers, …) is in the **idea bank** and may be added if time allows. Full requirements: [docs/04-requirements.md](docs/04-requirements.md).

## Research question

Which routing strategy gives the best **cost vs. quality** trade-off on one workload, once the router's own latency and cost are counted? Is a learned (kNN) router actually better than random routing at the same cost?

## Documents

| # | Document | Status |
|---|----------|--------|
| — | [One-page overview](docs/one-pager/Tollgate-one-pager.pdf) | Approved by supervisor |
| 1 | [Project definition and proposal](docs/01-project-definition.md) | v2 (routing focus) |
| 2 | [Evidence review: research and existing solutions](docs/02-evidence-review.md) | Draft v2 (routing focus) |
| 4 | [Requirements: testable MVP scope](docs/04-requirements.md) | Draft v2 (routing focus, reduced scope) |
| 5 | [Detailed design](docs/05-detailed-design.md) | Draft v1 (routing focus) |
| — | [Roadmap and milestones](docs/ROADMAP.md) | v2 (routing focus) |
| — | [Project context and decision log](docs/CONTEXT.md) | Ongoing |
| — | [Next steps and checklists](docs/NEXT_STEPS.md) | Ongoing |
| — | [Course deliverables tracker](docs/COURSE_DELIVERABLES.md) | Ongoing |
| — | [Architecture Decision Records](docs/adr/README.md) | Ongoing |
| — | [Learning log](docs/learning/LEARNING_LOG.md) | Ongoing |

> **Note on the focus change.** An earlier version of this project made semantic-cache safety the main research question. After the supervisor's feedback, the focus moved to **comparing routing strategies**. This connects the gateway (the product), the router (the main mechanism) and the evaluation harness (the instrument and source of training data) into one story.

## Status

Course documents 01–05 are done for the routing focus, and the direction was approved by the supervisor. Next come the early checks (spikes) and the repository skeleton. A runnable version is due at class 10. See the [roadmap](docs/ROADMAP.md).

## How the project is worked on

AI tools are part of the method, and their roles are separated:
- **Cursor.** The author writes the code with AI assistance, following [`AGENTS.md`](AGENTS.md) and the rules in `.cursor/rules/`: small steps, and the important parts are written by the author.
- **Claude Code.** A senior mentor: it explains concepts, reviews diffs, runs milestone interviews and keeps the learning log ([`CLAUDE.md`](CLAUDE.md)).
- **Git workflow:** short branches; pull requests with a template; an automatic Claude review on every PR; green CI required to merge; `main` always runnable ([`CONTRIBUTING.md`](CONTRIBUTING.md)).
- **The repository is the single source of truth.** Decisions go into ADRs, and context into [`docs/CONTEXT.md`](docs/CONTEXT.md), so every tool and every reader sees the same project.

## Related work

- **Research:** RouteLLM (ICLR 2025), FrugalGPT (2023), kNN routers (2025), LLMRouterBench (2026). See the [evidence review](docs/02-evidence-review.md).
- **Products and gateways:** LiteLLM, OpenRouter Auto Router, Not Diamond.

## Planned stack

TypeScript (strict), Node.js, Express, Zod, Vitest, PostgreSQL + pgvector, React, Docker / Docker Compose, GitHub Actions, OpenRouter.
