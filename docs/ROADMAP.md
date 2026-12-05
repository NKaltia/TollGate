# Roadmap

*v2 · December 2026 · replaces v1 (semantic-cache focus). Targets, not promises: review after every milestone. Course dates are in `COURSE_DELIVERABLES.md`.*

Legend: 🔴 understand deeply · 🟠 solid working understanding · 🟢 awareness

**Every milestone ends with:**
1. its "done when" condition met and shown in a short demo;
2. ADRs written for the decisions made;
3. the learning log updated;
4. a **milestone interview** with the mentor (Claude Code) on the 🔴 topics, before the next milestone starts.

**Requirement IDs** (R1–R12, Q1–Q4) refer to `04-requirements.md`; the design is in `05-detailed-design.md`.

---

## M0: Documents, spikes and skeleton *(December)*

- ✅ Course documents 01, 02, 04 and 05 rewritten for the routing focus; one-pager approved.
- **Spikes** (short time-boxed checks; the code may be thrown away), ordered by risk. Only the risky ones run in M0:
  1. one OpenRouter call: confirm that token usage and cost fields come back;
  2. a mini-matrix (about 50 cases × 2–4 candidate models): cost per case, the accuracy gap, and the variance needed to size the experiment. **The highest-risk check:** without a real gap between the cheap and the strong model no router can show savings. It also picks the model pair and the dataset;
  3. Jev latency from Israel and a first routing question.

  The low-risk spikes move to M3, right before the work that needs them (see `CONTEXT.md`, 2026-12-05): pgvector search (ADR-0005 already has a fallback behind its port) and the AI Second Brain endpoint switch (a configuration change).
- **Workflow setup:** the Claude GitHub App for automatic PR review, `gh` login, and the full cycle checked on a tiny PR (`NEXT_STEPS.md` §A).
- **Repository skeleton:**
  - TypeScript strict, ESLint, Prettier, Vitest;
  - Docker Compose with PostgreSQL + pgvector;
  - `.env.example`;
  - GitHub Actions running lint and tests.

**Concepts**
- 🔴 What a spike is and why risky assumptions are checked first
- 🔴 Modular monolith layout: the modules from the design and their boundaries
- 🟠 Docker Compose; environment variables and secrets; CI basics
- 🟢 Linter and formatter configuration; tsconfig options

**Done when:** the results of spikes 1–3 are written down (in `CONTEXT.md` or ADRs), `docker compose up` starts the database, and CI is green.

---

## M1: Gateway core (R1, R2, R3) *(December–January)*

- `POST /v1/chat/completions` with tenant API keys; a pinned model passes through to OpenRouter.
- `ProviderAdapter` (Strategy + Factory): the OpenRouter adapter and a scripted **fake provider**.
- Timeouts, and retries with exponential backoff and jitter; errors in OpenAI format.
- A trace record for every request: tokens, cost from the dated price table, latency split.

**Concepts**
- 🔴 Request lifecycle through the gateway
- 🔴 Retries, backoff and jitter; retryable vs. non-retryable errors
- 🔴 Strategy + Factory for adapters
- 🔴 Trace data model; invariant I1
- 🟠 Zod validation; API key hashing; cost calculation; Express error middleware
- 🟢 OpenAI API format details

**Done when:** the OpenAI SDK, pointed at Triage, gets answers; the fake provider's failure scripts pass the R2 tests; every call is in `gateway_calls`.

---

## M2: Harness and response matrix (R5) *(January)*

- Dataset format, versions and the train/eval split; loader for a public dataset with verifiable answers.
- `triage matrix build`: calls the models **through the gateway** (as the `harness` tenant), grades the answers deterministically, stores the cells; resumable.
- A synthetic matrix fixture for tests.

**Concepts**
- 🔴 The response matrix and why it makes comparisons paired and cheap (ADR-0004)
- 🔴 Deterministic grading
- 🔴 Idempotent, resumable builds (invariant I4)
- 🟠 CLI design and exit codes; concurrency limits
- 🟢 Dataset licences and formats

**Done when:** a real matrix of about 100 or more cases × 2 models is built within budget, and rerunning the command does not pay again.

---

## M3: Router (R4) → runnable version for class 10

- Spikes moved from M0: pgvector k-nearest search on 5,000 vectors (before kNN, ADR-0005); AI Second Brain's chat client switched to an OpenAI-compatible endpoint (before R9).
- Router module (pure) with ports; the tool rule; fallback to the default model (fail-open).
- The **rules** strategy first, then **kNN** (`router_examples` built from the train split, pgvector search), then **Jev**.
- AI Second Brain connected with `model: "auto"` (R9).

**Concepts**
- 🔴 Ports and adapters (why the router has no HTTP or SQL inside)
- 🔴 kNN: embeddings, cosine similarity, voting, k and θ
- 🔴 Data leakage and the train/eval split (invariant I6)
- 🔴 Fail-open vs. fail-closed
- 🟠 pgvector queries; per-tenant policy
- 🟢 Other classifiers in the idea bank

**Class 10 target: a walking skeleton** (`CONTEXT.md`, 2026-12-05). The thinnest version that works end to end:
1. the skeleton and CI; spikes 1–2 (the spike-2 mini-matrix is the first matrix);
2. the gateway with pinned models: R1 passthrough, R3 traces, basic R2 retries tested with the fake provider;
3. a router-lite: the tool rule, the **rules** strategy and the fallback;
4. AI Second Brain answering through Triage with `"auto"` (R9).

The full harness (R5–R7), kNN, Jev and the dashboard come after class 10.

---

## M4: Experiment and CI gate (R6, R7) *(February–March)*

- `triage compare`: strategies and the three baselines, accuracy, cost, strong-call share, paired 95% bootstrap CIs; fixed seed (Q3).
- `triage gate` in GitHub Actions on a stored smoke matrix; fails closed.
- The main experiment run, and its results written up, including negative results.

**Concepts**
- 🔴 Baselines (always-cheap, always-strong, random at matched share)
- 🔴 Paired comparison and bootstrap confidence intervals
- 🔴 Statistical power: why a small experiment can be uninformative
- 🔴 Fail-closed CI gate
- 🟠 GitHub Actions workflows and secrets; report generation
- 🟢 Power analysis formulas

**Done when:** the report is reproducible byte for byte, and a deliberately worsened router config fails the gate.

---

## M5: Dashboard, measurements and demo (R8, Q1, Q2) *(March–April)*

- Small React dashboard: spend and estimated savings, recent decisions, fallbacks, the latest report.
- Load test with the fake provider: gateway overhead (Q1) and router decision time (Q2).
- Cloud demo deployment (the same image, managed Postgres).

**Concepts**
- 🟠 React data fetching and charts; SQL aggregates and views
- 🔴 How p95 is measured, and what the overhead numbers mean
- 🟠 Deploying a container with secrets

**Done when:** the dashboard numbers equal the SQL aggregates, and the Q1/Q2 numbers are measured and recorded with the hardware used.

---

## M6: Should items, report and defense *(April–June)*

- Time-boxed **Should** items, in order: budgets (R10, Q4: race conditions), session pinning (R11), streaming (R12).
- Presentation for classes 11–13 (10–25 slides and a demo); peer reviews.
- Final report and preparation for the oral exam.

**Concepts**
- 🔴 Race conditions and atomic reservations (if budgets are done)
- 🔴 Explaining the whole system end to end, every ADR and every result

---

## Scope rule

M0–M4 together with a minimal dashboard form a complete project. If time runs short, cut the Should items first and never the quality of the core. New ideas go to the idea bank in `CONTEXT.md`, not into the current milestone.
