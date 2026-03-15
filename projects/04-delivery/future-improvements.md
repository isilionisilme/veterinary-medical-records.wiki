---
title: "Known Limitations & Future Directions"
type: explanation
status: active
audience: staff-engineer
---

# Known Limitations & Future Directions


**Breadcrumbs:** [Docs](../../../README.md) / [Projects](../../README.md) / veterinary-medical-records / 04-delivery

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Known Limitations \& Future Directions](#known-limitations--future-directions)
  - [Completed improvements](#completed-improvements)
  - [Known limitations — conscious trade-offs](#known-limitations--conscious-trade-offs)
  - [If this were production](#if-this-were-production)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

---

## Completed improvements

Across 20 releases, **15 planned improvements** were fully resolved. See [implementation-history.md § Releases delivered](implementation-history.md#releases-delivered) for the complete delivery timeline with quality evidence and completion dates.

---

## Known limitations — conscious trade-offs

These items were evaluated and intentionally deferred. Each links to its authoritative decision record.

| # | Limitation | Decision record |
|---|---|---|
| 14 | No dedicated Compose worker profile | [ADR-in-process-async-processing](../../02-tech/adr/ADR-in-process-async-processing.md) |
| 16 | No persistent event tracing or Prometheus metrics | [ADR-structured-logging-no-metrics](../../02-tech/adr/ADR-structured-logging-no-metrics.md) |
| 17 | No PostgreSQL adapter | [ADR-sqlite-database](../../02-tech/adr/ADR-sqlite-database.md) + [ADR-raw-sql-repository-pattern](../../02-tech/adr/ADR-raw-sql-repository-pattern.md) |
| 18 | No schema migration tooling (Alembic) | [ADR-bootstrap-schema-no-migrations](../../02-tech/adr/ADR-bootstrap-schema-no-migrations.md) |
| 21 | WCAG 2.1 AA limited to critical violations | Iteration 12 resolved critical path (axe-core + aria-labels); moderate/minor deferred — see [technical-design.md §14](../../02-tech/technical-design.md#14-known-limitations) |
| 23 | Human-readable logs, no `/metrics` endpoint | [ADR-structured-logging-no-metrics](../../02-tech/adr/ADR-structured-logging-no-metrics.md) |
| 24 | Single Python version CI, no deploy previews | [ADR-ci-single-python-version](../../02-tech/adr/ADR-ci-single-python-version.md) |

---

## If this were production

If this project were taken to production, the first priorities would be:

1. **PostgreSQL migration** — Replace SQLite for multi-process write concurrency and connection pooling. The repository protocol makes this a clean swap.
2. **Authentication + RBAC** — Expand the token boundary to role-based access (veterinarian, admin, auditor). OAuth2/OIDC integration for clinic systems.
3. **Observability stack** — Structured logging (structlog), distributed tracing (OpenTelemetry), and Prometheus metrics for SLA monitoring.
4. **Background worker** — Extract processing pipeline to a dedicated worker via Compose profile or task queue (Celery/ARQ), enabling horizontal scaling independent of API response times.

---
