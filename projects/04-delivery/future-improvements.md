# Known Limitations & Future Directions

---

## Completed improvements

Across 20 releases, **15 planned improvements** were fully resolved. See [implementation-history.md § Releases delivered](implementation-history.md#releases-delivered) for the complete delivery timeline with quality evidence and completion dates.

---

## Known limitations — conscious trade-offs

These items were evaluated and intentionally deferred. Each links to its authoritative decision record.

| # | Limitation | Decision record |
|---|---|---|
| 14 | No dedicated Compose worker profile | [ADR-in-process-async-processing](ADR-in-process-async-processing) |
| 16 | No persistent event tracing or Prometheus metrics | [ADR-structured-logging-no-metrics](ADR-structured-logging-no-metrics) |
| 17 | No PostgreSQL adapter | [ADR-sqlite-database](ADR-sqlite-database) + [ADR-raw-sql-repository-pattern](ADR-raw-sql-repository-pattern) |
| 18 | No schema migration tooling (Alembic) | [ADR-bootstrap-schema-no-migrations](ADR-bootstrap-schema-no-migrations) |
| 21 | WCAG 2.1 AA limited to critical violations | Iteration 12 resolved critical path (axe-core + aria-labels); moderate/minor deferred — see [technical-design.md §14](../../02-tech/technical-design.md#14-known-limitations) |
| 23 | Human-readable logs, no `/metrics` endpoint | [ADR-structured-logging-no-metrics](ADR-structured-logging-no-metrics) |
| 24 | Single Python version CI, no deploy previews | [ADR-ci-single-python-version](ADR-ci-single-python-version) |

---

## If this were production

If this project were taken to production, the first priorities we would tackle would be:

1. **Authentication + RBAC** — Expand the current token boundary to role-based access (veterinarian, admin, auditor), with OAuth2/OIDC integration for clinic systems.
2. **PostgreSQL migration** — Replace SQLite for multi-process write concurrency, connection pooling, and production-grade operational tooling.
3. **Secrets management + transport security** — Move credentials to a secret manager, enforce key rotation and TLS end-to-end, and harden upload boundaries with payload/rate limits and content scanning.
4. **Observability stack** — Add structured logging (structlog), distributed tracing (OpenTelemetry), and Prometheus metrics for SLA monitoring and incident response.
5. **Background worker hardening** — Extract processing to a dedicated worker (Compose profile or queue such as Celery/ARQ) with idempotency, retries/backoff, timeouts, and dead-letter handling.
6. **Backups, disaster recovery, and data governance** — Define tested backup/restore procedures (RPO/RTO), immutable audit trails, and retention/deletion policies for medical-document data.
7. **Standards, interoperability & legal compliance** — A production veterinary records system must align with internationally recognized standards for data exchange, clinical terminology, medical record structure, and legal obligations. Key adoption areas:
   - *Data interchange* — [HL7 FHIR](https://hl7.org/fhir/) is the dominant standard for healthcare data exchange. Adopting FHIR would enable future integration with hospitals, laboratories, and insurance systems.
   - *Clinical terminology* — [SNOMED CT](https://www.snomed.org/) Veterinary Extension provides a universal coded vocabulary for diseases, symptoms, and procedures.
   - *Medical record structure* — The AAHA-recommended [POVMR](https://www.aaha.org/) (Problem-Oriented Veterinary Medical Record) format with SOAP progress notes.
8. **Applicable international standards (ISO)** — ISO 8601 dates (already adopted), ISO 11784/11785 microchip ID validation, ISO 3166-1 country codes, ISO 639-1 language codes (already used).
9. **Legal and regulatory requirements** — Record immutability (24 h freeze), GDPR compliance, EU Regulation 2019/6 (electronic veterinary prescriptions), GVP risk documentation, and full audit trail traceability.

---
