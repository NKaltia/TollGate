# 0004. Strategies are scored offline on a stored response matrix

- Status: Accepted
- Date: 2026-12-04
- Supersedes: [0003](0003-sut-black-box-http.md)

## Context
The project's question changed from "is this RAG system better or worse?" to "which routing strategy gives the best cost-vs-quality trade-off?". To answer it, several strategies and three baselines must be compared on the same cases. The constraints are:
- LLM spend of at most $10 per month;
- results must be reproducible;
- the comparison must be fair, with paired results on identical cases.

## Options considered
1. **Live runs per strategy.** Send the dataset through the gateway once per strategy and grade the answers. Cons: cost grows with every strategy and every rerun; model randomness differs between runs, so the comparison is noisier.
2. **Response matrix, offline scoring.** Every candidate model answers every case once. The answers are graded and stored. A strategy is then scored by choosing, for each case, the stored answer of the model it would pick. Cons: the matrix ages as models and prices change, and it holds one answer per model and case.
3. **Keep the black-box SUT contract (ADR-0003).** The harness calls an application's `/ask` endpoint. Cons: it measures a whole application rather than the routing decision, and it needs a contract the client app does not otherwise have.

## Decision
Option 2. The matrix is built by the harness **through the gateway** as its own tenant, with pinned models, so it reuses the real adapters, retries and pricing. Strategies are scored by calling the router module directly. AI Second Brain becomes an ordinary gateway client and no longer implements a test contract.

## Consequences
- A new strategy or baseline costs no model calls, and the comparison is paired.
- Every matrix is dated and tied to a price version, and results are reported per matrix.
- Each case has only one answer per model, so model randomness is not measured. This is accepted for the first version.
- Integration with real traffic (AI Second Brain) shows that the gateway works and produces traces, but it is not the source of the experiment's numbers.

## How we will know it was right
Re-running a comparison on the same matrix gives identical reports (Q3), and building the main matrix stays within the monthly budget.
