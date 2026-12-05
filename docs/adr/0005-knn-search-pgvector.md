# 0005. kNN neighbour search runs in pgvector, behind a port

- Status: Accepted (to be confirmed by a spike test in M3, before the kNN strategy is built)
- Date: 2026-12-04

## Context
The kNN strategy (R4) must find the k nearest labelled examples for each request, within the local router budget of Q2 (≤ 10 ms at p95). The expected size is up to about 5,000 examples of 384 dimensions per model pair.

## Options considered
1. **pgvector query in PostgreSQL.** The examples and the search live in one store, with no syncing. Cost: one database round-trip per decision.
2. **In-memory index in the gateway process.** Brute-force cosine distance over an array. Fast and simple, but it must be loaded at startup and reloaded after retraining, and each process holds a copy.

## Decision
Option 1, accessed only through the `NeighbourIndex` port, so the router does not know where the search runs.

## Consequences
- One source of truth for the examples. The database's pgvector extension stays justified after the semantic cache was removed.
- If the measurement fails, switching to option 2 changes only the port implementation.

## How we will know it was right
Spike test: 5,000 random vectors and 1,000 queries against the local Compose database. Accept if p95 ≤ 10 ms; otherwise switch to option 2.
