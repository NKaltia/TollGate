# Project context and decision log

The project's memory. Many decisions were made in conversations: brainstorming, supervisor meetings, lectures. This file records **what was decided and why**, so that any person or AI tool starting fresh has the same context. Newest entries are at the top of the log. Formal technical decisions go into ADRs (`adr/`); this file links to them.

## Why this project exists (the author's goals)

- **Main goal:** use the final project as a **career booster**. Nikita is looking for a student or junior position in backend, full-stack or AI engineering. The project should build practical, sellable skills: system design, production-style backend, reliability, data and metrics, evals, and end-to-end delivery.
- **Not a goal:** inventing a product nobody has built. Routing gateways already exist (LiteLLM, OpenRouter, Not Diamond). This is a "build your own X" project: understand how such a system works, build one, measure it honestly, and be able to defend every decision.
- **How it complements the CV:** AI Second Brain (an existing project) already shows an end-to-end RAG product. Triage adds platform and infrastructure work, evals and statistics.
- **Learning is a first-class goal.** Nikita must understand everything he builds. See the mentor rules in `../CLAUDE.md` and `../.cursor/rules/00-mentor.mdc`.

## How the work is organised

| Tool | Role |
|---|---|
| **Cursor** | Nikita writes the code here, with AI assistance under `.cursor/rules/` and `AGENTS.md`. 🔴 code is written by Nikita |
| **Claude Code** | Senior mentor: explains concepts, reviews diffs, runs milestone interviews and quizzes, keeps the learning log (`CLAUDE.md`) |
| **Claude chat** | Brainstorming and course documents. Its conclusions are copied into this file and into ADRs |
| **Notion** | Nikita's personal notes in Russian, written in plain language. Not a source of truth for tools |
| **This repository** | **The single source of truth.** If something important was decided elsewhere, it must be written here |

## Decision log

### 2026-12-05: Walking skeleton for class 10; binary routing; working style
- **Class 10 target is a walking skeleton,** not all of M0–M3: skeleton and CI, spikes 1–2, a gateway with traces and basic retries, a router-lite (tool rule, rules strategy, fallback), and AI Second Brain through Triage. List in `ROADMAP.md` (M3). Reasons: about 20–28 working hours remain before class 10, alongside other courses; a thin end-to-end system is also easier to understand while it is small. The harness, kNN, Jev and the dashboard follow after class 10. What the course expects at class 10 is to be confirmed with the supervisor.
- **Routing stays binary (cheap / strong).** Routing across three or four model tiers goes to the idea bank: it would change the labels, the baselines and kNN. Spike 2 may still try 3–4 candidate models and 2–3 datasets, to choose the best pair.
- **Supervisor notes** (questions and reports for meetings) are kept in Nikita's private Notion, not in this public repository.
- **Working style with the mentor** (simpler words, short messages, flexible sessions, teaching architecture, system design and interview topics along the way, light English practice) is recorded in `CLAUDE.md` and `.cursor/rules/00-mentor.mdc`.

### 2026-12-05: Spikes ordered by risk; class dates estimated
- **Only the risky spikes stay in M0:** the OpenRouter call, the mini-matrix and Jev. The mini-matrix is the highest risk: if the cheap and the strong model barely differ on the chosen dataset, no router can show savings. It also picks the model pair and the dataset, so it runs before any gateway code exists, as a throwaway script.
- **pgvector search and the AI Second Brain endpoint switch move to M3,** right before kNN and R9. Both are low risk: ADR-0005 already has a fallback behind the `NeighbourIndex` port, and the client switch is a configuration change. Checking them at the last responsible moment saves M0 time for the risky checks.
- **Class dates:** classes are weekly on Wednesdays, and class 7 is on 2026-12-09, so class 10 (runnable version) is around 2026-12-30. That leaves about three and a half weeks; the class-10 scope must be checked against that.

### 2026-12-05: Renamed to Triage; new competitor found
- **The project is renamed from Tollgate to Triage**, and the repository to `llm-triage`.
  - The metaphor: assess each request's severity and send it to the right level of care. Simple cases go to the cheap model, hard ones to the strong one. Requests with tools always go to the specialist, and if the assessment fails, the patient is still treated (fallback).
  - Alternatives considered: keep Tollgate; Rightsize; Goldilocks. "Switchyard" was taken by NVIDIA.
  - The one-pager was approved under the old name and is kept unchanged as a record.
- **NVIDIA NeMo Switchyard** (2026) is the closest existing system: typed routers including random and escalation, and metrics that separate routing overhead from model latency. The evidence review was updated to soften the "nobody reports router overhead" claim. Our gap is now the *published comparison against baselines*, plus Jev and kNN trained on the operator's own labels. Its metric split is worth borrowing.

### 2026-12-05: Review process and plan tracking
- **Automatic Claude review on every PR** (Claude GitHub App via `/install-github-app`), in English and advisory.
- **CI is the merge gate:** `main` requires green CI (already set up).
- **Deep review and interview with the Claude Code mentor at the end of every milestone.**
- **Why:** it is close to how industry teams work, keeps PRs moving without waiting, and still gives deep learning at milestone boundaries.
- **Plan tracking:** Nikita asked Claude Code to make sure the plan is followed. `docs/NEXT_STEPS.md` holds the open items and the per-PR and per-milestone checklists. `CLAUDE.md` tells Claude Code to read it every session and to point out skipped steps.

### 2026-12-05: Git workflow (lesson 06)
- `main` stays runnable, and every change goes through a short branch and a PR with the template (purpose, change, evidence, review request).
- Claude Code acts as the reviewing partner.
- Mistakes on `main` are undone with `git revert`.
- Rules: `CONTRIBUTING.md`. Until now documents were committed straight to `main`; this is the first change made through a PR.

### 2026-12-05: Roadmap v2; how AI tools are used
- Roadmap rewritten for the routing focus. Class 10 requires a **runnable version in GitHub**, so the router and the AI Second Brain integration come before the experiment (`ROADMAP.md`).
- Role split agreed: Cursor for writing code; Claude Code as senior mentor and reviewer. `CLAUDE.md` added.
- Course grading includes 5% for "use of advanced R&D tools"; this workflow is part of that story.

### 2026-12-04: Scope cut to a buildable core
- After the evidence review, the open question was "what is our own contribution?". Decision: the project's value is engineering depth plus an honest comparison, not novelty (see "Why this project exists").
- The first version is cut to five parts: (1) gateway, (2) router with rules, kNN and Jev, (3) harness, (4) a small React dashboard, (5) AI Second Brain as a real client.
- Everything else moved to the **idea bank** (below).
- Delivery: Docker Compose locally, plus one cloud demo.

### 2026-12-04: Evidence review changed two decisions
- **Baselines added:** always-cheap, always-strong, and random at a matched strong-call share. The reasons: a published test found a rule-based router near random, and several published routers fail to beat the best single model.
- **Session-level (sticky) routing added:** provider prompt caches are model-specific, so switching models in one conversation wastes the cache.
- Details: `02-evidence-review.md` §2.7.

### 2026-12-04: Design decisions
- **Offline strategy scoring on a response matrix** (ADR-0004, supersedes ADR-0003). AI Second Brain is an ordinary client of the gateway, not a "system under test" with its own contract.
- **kNN search in pgvector behind a port** (ADR-0005); a spike will confirm it.
- **Router behaviour on failure:** the router fails *open* (falls back to the default model), while authentication fails *closed* (503).
- **kNN labels:**
  - the cheap model is correct → `cheap_ok`;
  - the cheap model is wrong and the strong one is correct → `needs_strong`;
  - both are wrong → *open question*. Candidates: exclude the row from training, label it `needs_strong`, or label it `cheap_ok`. This could become an experiment.

### 2026-11-30: One-pager approved by the supervisor
- See `one-pager/`. Open questions from it (prompt caching vs. routing, tool requests, our own cache) were resolved in later entries.

### 2026-11-28: Focus moved from semantic caching to model routing
- The supervisor's feedback: comparing scores is trivial, and the earlier "cache + CI gate" scope felt scattered. He suggested routing requests by complexity, because cost optimisation is a current topic.
- New story: the gateway is the product, the router is the main mechanism, and the harness is the measuring instrument and the source of training labels.
- Requests with tools go to a model the tenant configures (default: strong). Automatic routing of agent traffic is future work. The reasons:
  - cheap models are weaker at tool use;
  - switching models mid-conversation breaks provider prompt caches.

### 2026-11 (earlier): Foundations
- PostgreSQL + pgvector (ADR-0001), modular monolith (ADR-0002).
- Working name Tollgate (the name EvalGate was dropped because of a name clash). Renamed to Triage on 2026-12-05.

## Idea bank (cut on 2026-12-04; add one at a time if the core is done)

- **Cascade:** cheap model first, escalate when the answer looks unreliable.
- **Response cache** (exact or semantic): the former main research topic.
- **Shadow mode:** log what the router *would* choose without applying it.
- **Logistic regression:** a second learned strategy.
- **Hebrew/Russian evaluation:** cheap models are weaker in these languages, and the same text needs more tokens.
- **A separate "how much labelled data" experiment.**
- **Smart routing of tool requests,** for example per step or per session.
- **More providers** (the adapters already use Strategy + Factory).
- **OpenRouter-style stickiness:** re-rank on every turn, but keep the session's model while it stays among the top candidates.
- **Tenant presets:** "save more" or "quality first".
- **Full LLM-judge validation** against human labels.
- **The router as an npm library.**
- **Multi-tier routing:** three or four model levels instead of cheap / strong.

## What each course lecture asks (Dr. Yair Even-Zohar)

| Lecture | Deliverable | Exit check (the closing self-check question) | Our document |
|---|---|---|---|
| 01 Project selection | One-page proposal: problem and user, first version, success check, feasibility, team, next action | — | `01-project-definition.md`, `one-pager/` |
| 02 Evidence review | 2–5 pages: scope and search, themes, evidence table, synthesis, contribution and baseline | Which project decision changed because of the evidence? | `02-evidence-review.md` |
| 04 Requirements | 2–4 pages: stakeholders, core journey, exclusions, requirements with IDs and acceptance criteria, quality and constraints | Can someone else tell whether the core requirement passes? | `04-requirements.md` |
| 05 Detailed design | 5–10 pages: architecture, data and invariants, core flow with a failure path, contracts, trade-off, ADRs, evaluation link | Where does the most important requirement become executable behaviour? | `05-detailed-design.md` |
| 06 Git collaboration lab | No document. Practise branch → PR → review → merge → revert; a team agreement | Can your partner see, review and run your change? | `CONTRIBUTING.md`, PR template |
| Later | Runnable code by class 10; a 30-minute presentation with 10–25 slides and a demo in classes 11–13; final submission and oral exam next semester | — | `COURSE_DELIVERABLES.md` |

## Open questions

- Which datasets to use; the size of the smoke set within the budget.
- Jev's real latency from Israel, and how to phrase the routing question.
- Where embeddings are computed: an API, or a small local model.
- The label for "both models wrong" rows (see above).
- Confirm the estimated class dates (weekly on Wednesdays; class 10 around 2026-12-30) and any holiday breaks.
