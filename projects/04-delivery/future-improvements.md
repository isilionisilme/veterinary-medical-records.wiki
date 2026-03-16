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

---

## Standards, interoperability & legal compliance

A production veterinary records system must align with internationally recognized standards for data exchange, clinical terminology, medical record structure, and legal obligations. This section maps the landscape and identifies adoption priorities.

### 1. Data interchange — HL7 FHIR

[HL7 FHIR](https://hl7.org/fhir/) (Fast Healthcare Interoperability Resources) is the dominant standard for healthcare data exchange. Adopting FHIR would enable future integration with hospitals, laboratories, and insurance systems.

- **Patient-Animal extension** (`http://hl7.org/fhir/StructureDefinition/patient-animal`) adds veterinary-specific fields: `species`, `breed`, `genderStatus`.
- Our current Global Schema field list (Appendix A of [product-design](product-design)) maps naturally to FHIR resources — a future adapter layer could expose FHIR-compatible endpoints without changing internal models.

### 2. Clinical terminology — SNOMED CT Veterinary Extension

Free-text diagnoses limit interoperability. [SNOMED CT](https://www.snomed.org/) with its Veterinary Extension provides a universal coded vocabulary for diseases, symptoms, and procedures.

- Benefit: a code for "Canine Parvovirus" is identical worldwide, enabling aggregation, analytics, and cross-system communication.
- Adoption path: add optional coded fields alongside free-text values; the system already supports `key`/`value` pairs in structured interpretations, so coded fields can coexist without breaking the current contract.

### 3. Medical record structure — POVMR / SOAP

The American Animal Hospital Association (AAHA) recommends the **POVMR** (Problem-Oriented Veterinary Medical Record) format, structured in four sections:

| Section | Content |
|---|---|
| **Database** | Patient signalment, anamnesis, physical exam |
| **Problem list** | Detected findings |
| **Initial plan** | Diagnostic tests and treatment |
| **Progress notes (SOAP)** | **S**ubjective (owner report) · **O**bjective (vitals, lab results) · **A**ssessment (diagnosis/suspicion) · **P**lan (next steps, prescriptions) |

Our current visit-scoped field model (Appendix D9 of [technical-design-appendices](technical-design-appendices)) could be extended to map fields into SOAP sections, improving both clinical usability and standards alignment.

### 4. Date and identifier standards (ISO)

| Domain | Standard | Application |
|---|---|---|
| Dates | ISO 8601 | Already adopted in our canonical contract (`YYYY-MM-DD`) |
| Microchip IDs | ISO 11784 / 11785 | 15-digit transponder code — should be validated on input |
| Country codes | ISO 3166-1 | Clinic country identification for multi-country deployments |
| Language codes | ISO 639-1 | Already used for `language_used` in processing runs |

### 5. Legal and regulatory requirements

| Requirement | Standard / regulation | Impact |
|---|---|---|
| **Record immutability** | Industry best practice (max 24 h) | After a grace period, records must become read-only; subsequent corrections are appended as audit-trail entries. Our append-only interpretation versioning (Appendix A3) already provides the foundation. |
| **Data protection** | GDPR (EU), local equivalents | Medical records are linked to owner personal data — consent management, data minimization, right to erasure (with legal retention exceptions), and breach notification required. |
| **Electronic prescriptions** | EU Regulation 2019/6 (veterinary medicines) | Prescriptions must include the animal's microchip number (ISO 11784/11785) and the prescribing veterinarian's license number. |
| **Risk documentation** | Good Veterinary Practice (GVP) guidelines | Surgical consent forms, anesthesia risk disclosures, and treatment authorizations must be digitally stored with signed acknowledgment. |
| **Audit trail** | Common across healthcare IT standards | All access, modifications, and deletions must be traceable. Our `FieldChangeLog` and `GovernanceDecision` entities provide the structural basis. |

### Priority assessment

| Priority | Item | Effort | Rationale |
|---|---|---|---|
| High | Record immutability (24 h freeze) | Medium | Legal requirement; append-only model is 80% there |
| High | GDPR compliance layer | High | Mandatory for EU deployment |
| Medium | ISO 11784/11785 microchip validation | Low | Simple format validation on existing field |
| Medium | SNOMED CT coded fields | Medium | High interoperability value, can coexist with free text |
| Low | Full FHIR adapter | High | Important for ecosystem integration, not needed for MVP |
| Low | POVMR/SOAP structure mapping | Medium | Clinical best practice; valuable but not blocking |

---
