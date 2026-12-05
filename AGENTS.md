# AGENTS.md: project context for AI coding agents

**Read `.cursor/rules/00-mentor.mdc` first.** It defines how to work with Nikita (mentor mode, importance levels 🔴🟠🟢, workflow). This file describes the project itself.

## What Tollgate is

Tollgate is a final-year CS project: a **cost-aware LLM gateway** that routes each request to the cheapest model that is good enough, plus an **evaluation harness** that proves the savings do not cost quality. Overview: `README.md` and `docs/one-pager/`.

- **Gateway (the product).** An OpenAI-compatible service (`POST /v1/chat/completions`). A request with `model: "auto"` goes through the router; a pinned model passes through with tracing only. Modules:
  - **tenant & policy:** API key, settings, limits, isolation;
  - **router:** pluggable strategies;
  - **provider adapters:** Strategy + Factory, timeouts, retries with jittered backoff;
  - **trace & cost log:** model, strategy, tokens, cost, latency per call.
- **Routing strategies:**
  1. rules (baseline);
  2. kNN on small embeddings, trained on harness labels;
  3. Jev zero-shot classifier.
  Cascade, response cache, shadow mode and other extras are in the idea bank, not in the first version (see `docs/04-requirements.md`, Exclusions).
- **Router rules that are always applied first:**
  - requests with `tools` go to the tenant's configured tool model (default: the strong model);
  - (Should) session-level (sticky) routing when a session ID is sent, to keep provider prompt caches valid.
- **Evaluation harness (the instrument).**
  - Builds a **response matrix** (every model answers every case once).
  - Scores each strategy offline against it.
  - Compares against baselines (always-cheap, always-strong, random at matched cost) with paired statistics and 95% CIs.
  - Produces training labels for the learned router.
  - Acts as a CI gate.
- **Dashboard (React, small).** Spend and savings, routing decisions, experiment results.
- **Real client.** The author's RAG app AI Second Brain sends its chat calls through Tollgate.
- **Experiment.** Rules vs kNN vs Jev vs three baselines on a response matrix, with paired 95% CIs and router overhead reported.

**Requirements with IDs and acceptance criteria: `docs/04-requirements.md`. Design, data model, invariants and contracts: `docs/05-detailed-design.md`. Build against them.**

Evidence behind these decisions: `docs/02-evidence-review.md`. Plan: `docs/ROADMAP.md`.

> `docs/ROADMAP.md` still describes the earlier focus and milestones; it will be rewritten before implementation starts. Where it conflicts with docs 01–05, the docs win.

## Vocabulary (use consistently)

- **Tenant:** a client of Tollgate (a company or app with its own API key), not an end user.
- **Strategy:** one routing method (rules, kNN, Jev).
- **Baseline strategies:** always-cheap, always-strong, random at matched cost.
- **Response matrix:** stored answers of every candidate model to every case of a dataset version.
- **Variant:** gateway config (strategy + settings + model list) under test.
- **Run:** one harness execution of a variant on a dataset version.
- **Trial:** one attempt of one test case.
- **Experiment:** compares variants on the same dataset version, **changing one variable at a time**.
- **Grader:** deterministic check, LLM judge (validated, run in both answer orders), or human label.

## Stack

TypeScript (strict), Node.js, Express, PostgreSQL + pgvector, Zod, Vitest, GitHub Actions, Docker / Docker Compose, OpenRouter as the main upstream. Modular monolith (ADR-0002). Optionally Python for analysis.

## Repository layout (planned; update as it evolves)

```
docs/            project documents, one-pager/, ROADMAP.md, adr/, learning/
packages/        (planned) gateway/, router/ (pure module, no HTTP), harness/, shared/
datasets/        (planned) versioned dataset files
.cursor/rules/   agent rules
```

## Current status

Direction approved by the supervisor (one-pager). Course documents 01–05 are rewritten for the routing focus. No implementation code yet; a runnable version is due at class 10. Next: rewrite the roadmap, then the repository skeleton (see `docs/01-project-definition.md` §1.6).
