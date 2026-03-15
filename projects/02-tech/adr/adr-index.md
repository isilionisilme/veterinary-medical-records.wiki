---
title: "Architecture Decision Records (ADR) Index"
type: reference
status: active
audience: all
---

# Architecture Decision Records

## Core architecture

| ADR | Title | Date |
|-----|-------|------|
| [ADR-modular-monolith](ADR-modular-monolith) | Modular Monolith over Microservices | 2026-02-24 |
| [ADR-sqlite-database](ADR-sqlite-database) | SQLite as Primary Database | 2026-02-24 |
| [ADR-in-process-async-processing](ADR-in-process-async-processing) | In-Process Async Processing (No External Task Queue) | 2026-02-24 |

## Implementation decisions

| ADR | Title | Date |
|-----|-------|------|
| [ADR-raw-sql-repository-pattern](ADR-raw-sql-repository-pattern) | Raw SQL with Repository Pattern (No ORM) | 2026-02-24 |
| [ADR-frontend-stack-react-tanstack-query-vite](ADR-frontend-stack-react-tanstack-query-vite) | Frontend Stack (React + TanStack Query + Vite) | 2026-03-11 |
| [ADR-confidence-scoring-algorithm](ADR-confidence-scoring-algorithm) | Confidence Scoring Algorithm Design | 2026-03-11 |
| [ADR-bootstrap-schema-no-migrations](ADR-bootstrap-schema-no-migrations) | Bootstrap Schema without Migration Tooling | 2026-03-15 |

## Operational decisions

| ADR | Title | Date |
|-----|-------|------|
| [ADR-complexity-gate-thresholds](ADR-complexity-gate-thresholds) | Complexity Gate Thresholds for CI Enforcement | 2026-03-10 |
| [ADR-re-accretion-prevention-governance](ADR-re-accretion-prevention-governance) | Re-accretion Prevention Governance | 2026-03-11 |
| [ADR-structured-logging-no-metrics](ADR-structured-logging-no-metrics) | Human-Readable Logging without Metrics Endpoint | 2026-03-15 |
| [ADR-ci-single-python-version](ADR-ci-single-python-version) | Single Python Version CI (No Matrix) | 2026-03-15 |
