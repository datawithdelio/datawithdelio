
<p align="center">
  <a href="https://delio-portfolio-nine.vercel.app"><strong>🌐 VIEW MY PORTFOLIO</strong></a>
</p>

<div align="center">

# Delio Rincon

### Data Scientist & Software Engineer

**Causal Inference · Experimentation · Data-Intensive Systems · TDD**

I build statistically rigorous analyses and the production systems that make them reliable.

[![Python](https://img.shields.io/badge/Python-Data%20Science-informational?logo=python)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-APIs-informational?logo=fastapi)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-System%20of%20Record-informational?logo=postgresql)](https://www.postgresql.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-Engineering-informational?logo=typescript)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-Frontend-informational?logo=nextdotjs)](https://nextjs.org/)

</div>

---

## What I Build

I work across two connected areas:

**Data Science / Causal Inference** — turning business questions into defensible causal estimates through identification, estimation, diagnostics, refutation, and sensitivity analysis.

**Software Engineering / Data-Intensive Systems** — building reliable APIs, durable workflows, transactional systems, asynchronous workers, and testable production infrastructure.

```text
Business Question
      │
      ▼
Causal Design ──► Estimation ──► Diagnostics ──► Decision
      │
      └───────────────────────────────────────────┐
                                                  ▼
                                     Production System
                                     APIs · Jobs · Workers
                                     Postgres · Recovery
                                     Observability · Tests
```

---

## Causal Inference & Experimentation

### Methods

`A/B Testing` · `Difference-in-Differences` · `Synthetic Control` · `Matching` · `Propensity Scores` · `IPW` · `Doubly Robust Estimation` · `DML` · `Instrumental Variables` · `RDD` · `CATE` · `MMM`

### Identification & Causal Reasoning

`Estimands` · `Potential Outcomes` · `DAGs` · `Backdoor Identification` · `Exchangeability` · `Positivity` · `Consistency` · `SUTVA`

### Diagnostics & Robustness

`Overlap` · `Covariate Balance` · `Effective Sample Size` · `Pre-Trends` · `Placebo Tests` · `Permutation Tests` · `Refutation` · `Sensitivity Analysis`

---

## Data-Intensive Systems

### Sync / Async Architecture

`Synchronous Request Paths` · `Asynchronous Processing` · `Background Workers` · `Durable Jobs` · `Service / Repository Architecture`

### Transactions & Concurrency

`Atomic Transactions` · `Transaction Boundaries` · `Concurrency Control` · `Database Constraints` · `FOR UPDATE SKIP LOCKED` · `Atomic State Transitions`

### Reliable Distributed Work

`Transactional Outbox` · `Worker Leases` · `At-Least-Once Processing` · `Idempotency` · `Replay-Safe Processing` · `Retries` · `Exponential Backoff` · `Stale-Job Recovery`

### Data Architecture

`PostgreSQL System of Record` · `Object Storage` · `Data Lineage` · `Immutable Snapshots` · `Derived Data` · `Rebuildable Projections`

### Production Reliability

`Failure Recovery` · `Observability` · `Metrics` · `Health Checks` · `Auditability` · `Backpressure` · `WebSockets`

---

## Testing & Engineering Quality

I treat testing as part of architecture, not as a final step.

`TDD` · `Unit Tests` · `Integration Tests` · `API Tests` · `Concurrency Tests` · `End-to-End Tests` · `Pytest` · `Vitest` · `Playwright`

---

## Featured Work

### [Incrementality & Lift Suite](https://github.com/datawithdelio/incrementality-lift-suite)

**Causal inference + experimentation + production engineering**

A production-oriented platform for estimating incremental business impact using experimental and observational causal methods.

`A/B` · `DiD` · `Synthetic Control` · `Matching` · `IPW` · `DR` · `DML` · `RDD` · `IV` · `MMM`

`Python` · `FastAPI` · `PostgreSQL` · `React` · `Workers` · `Durable Jobs` · `Data Lineage`

---

### [Experimentation Platform](https://github.com/datawithdelio/experimentation-platform)

**Experimentation infrastructure + statistical analysis**

A system for causal estimation, persistent analyses, background execution, diagnostics, and reproducible results.

`FastAPI` · `PostgreSQL` · `Background Workers` · `Durable State` · `Retry Recovery` · `TDD`

---

### [MatchAI](https://github.com/datawithdelio/matchai-v1)

**Full-stack software engineering + DDIA-style system design**

A marketplace system built around transactional correctness, reliable asynchronous processing, concurrency-safe workflows, and event delivery.

`Next.js` · `Express` · `PostgreSQL` · `Prisma` · `Transactional Outbox` · `Worker Leases` · `Idempotency` · `WebSockets`

---

## Architecture Principles I Care About

```text
                         USER / CLIENT
                              │
                              ▼
                    ┌───────────────────┐
                    │ Synchronous API   │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │    PostgreSQL     │
                    │ System of Record  │
                    └─────────┬─────────┘
                              │
                   ┌──────────┴──────────┐
                   ▼                     ▼
             Durable Job            Outbox Event
                   │                     │
                   └──────────┬──────────┘
                              ▼
                    ┌───────────────────┐
                    │ Async Workers     │
                    └─────────┬─────────┘
                              │
                 ┌────────────┼────────────┐
                 ▼            ▼            ▼
             Analysis     Projections    Reports
                 │            │            │
                 └────────────┼────────────┘
                              ▼
                 Idempotency · Retries
                 Recovery · Observability
```

---

## Technical Stack

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL |
| **Backend** | FastAPI, Express, Node.js |
| **Frontend** | React, Next.js |
| **Data** | PostgreSQL, Prisma, Object Storage |
| **Causal / ML** | pandas, NumPy, scikit-learn, EconML, DoWhy |
| **Testing** | Pytest, Vitest, Playwright |
| **Engineering** | Git, GitHub Actions, Docker |

---

<div align="center">

### Building causal analyses that survive scrutiny — and systems that survive failure.

</div>
