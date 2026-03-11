---
title: "Architecture Decision Records (ADR) Index"
type: reference
status: active
audience: all
last-updated: 2026-03-11
---

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

**Table of Contents** _generated with [DocToc](https://github.com/thlorenz/doctoc)_

- [Architecture Decision Records (ADR) Index](#architecture-decision-records-adr-index)
  - [ADR table](#adr-table)
  - [Usage](#usage)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Architecture Decision Records (ADR) Index

This directory stores architecture decisions that shape the current system design.

## ADR table

| ID                                                                         | Title                                                | Status   | Date       |
| -------------------------------------------------------------------------- | ---------------------------------------------------- | -------- | ---------- |
| [[ADR-ARCH-0001-modular-monolith|ADR-ARCH-0001]]                         | Modular Monolith over Microservices                  | Accepted | 2026-02-24 |
| [[ADR-ARCH-0002-sqlite-database|ADR-ARCH-0002]]                          | SQLite as Primary Database                           | Accepted | 2026-02-24 |
| [[ADR-ARCH-0003-raw-sql-repository-pattern|ADR-ARCH-0003]]               | Raw SQL with Repository Pattern (No ORM)             | Accepted | 2026-02-24 |
| [[ADR-ARCH-0004-in-process-async-processing|ADR-ARCH-0004]]              | In-Process Async Processing (No External Task Queue) | Accepted | 2026-02-24 |
| [[ADR-ARCH-0005-complexity-gate-thresholds|ADR-ARCH-0005]]               | Complexity Gate Thresholds for CI Enforcement        | Accepted | 2026-03-10 |
| [[ADR-ARCH-0006-frontend-stack-react-tanstack-query-vite|ADR-ARCH-0006]] | Frontend Stack (React + TanStack Query + Vite)       | Accepted | 2026-03-11 |
| [[ADR-ARCH-0007-re-accretion-prevention-governance|ADR-ARCH-0007]]       | Re-accretion Prevention Governance                   | Accepted | 2026-03-11 |
| [[ADR-ARCH-0008-confidence-scoring-algorithm|ADR-ARCH-0008]]             | Confidence Scoring Algorithm Design                  | Accepted | 2026-03-11 |

## Usage

- Read architecture ADRs first for high-level technical trade-offs.
- Use [`docs/README.md`](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/README.md) for full documentation reading order.
