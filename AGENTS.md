# AGENTS.md: project context for AI coding agents

**Read `.cursor/rules/00-mentor.mdc` first.** It defines how to work with Nikita (mentor mode, importance levels 🔴🟠🟢, workflow). This file describes the project itself. Decisions made outside the code, and the reasons for them, are in `docs/CONTEXT.md`. Claude Code's mentor role is defined in `CLAUDE.md`.

## What Triage is

Triage is a final-year CS project: a **cost-aware LLM gateway** that routes each request to the cheapest model that is good enough, plus an **evaluation harness** that proves the savings do not cost quality. Overview: `README.md` and `docs/one-pager/`.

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
- **Real client.** The author's RAG app AI Second Brain sends its chat calls through Triage.
- **Experiment.** Rules vs kNN vs Jev vs three baselines on a response matrix, with paired 95% CIs and router overhead reported.

**Requirements with IDs and acceptance criteria: `docs/04-requirements.md`. Design, data model, invariants and contracts: `docs/05-detailed-design.md`. Build against them.**

Evidence behind these decisions: `docs/02-evidence-review.md`. Plan and current milestone: `docs/ROADMAP.md`.

## Vocabulary (use consistently)

- **Tenant:** a client of Triage (a company or an app with its own API key), not an end user.
- **Policy:** a tenant's settings: allowed models, strategy, default model, tool model, budget.
- **Strategy:** one routing method (rules, kNN, Jev). **Decision:** chosen model, reason and timings.
- **Fallback:** the default model used when a strategy fails (the router fails open).
- **Baselines:** always-cheap, always-strong, random at a matched strong-call share.
- **Dataset version:** a frozen set of test cases, each in the `train` or `eval` split.
- **Response matrix:** stored, graded answers of every candidate model to every case of a dataset version. **Cell:** one model's answer to one case.
- **Router examples:** embeddings of `train` cases with the labels `cheap_ok` / `needs_strong`, used by kNN.
- **Report:** the scores of strategies and baselines on one matrix (fixed seed).
- **Fake provider:** a scripted provider adapter used for tests and load measurements.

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

Direction approved by the supervisor (one-pager). Course documents 01–05 are rewritten for the routing focus. No implementation code yet; a runnable version is due at class 10 (around 2026-12-30); the target for it is a walking skeleton (`docs/ROADMAP.md`, M3). Current milestone: **M0** (spikes and repository skeleton) in `docs/ROADMAP.md`. Open items and checklists: `docs/NEXT_STEPS.md`.
