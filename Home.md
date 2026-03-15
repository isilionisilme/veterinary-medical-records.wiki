# Veterinary Medical Records Wiki

This wiki contains curated project documentation for technical evaluation.

## Quality at a glance

| Area | Signal | Details |
|------|--------|---------|
| Backend | ~800 tests, >90 % coverage (85 % gate) | [implementation-history](implementation-history) |
| Frontend | ~350 tests (Vitest + RTL), ≥80 % gate | [implementation-history](implementation-history) |
| E2E | ~80 Playwright flows across 21 specs | [plan-e2e-test-coverage](plan-e2e-test-coverage) |
| Architecture | 11 ADRs, hexagonal backend | [adr-index](adr-index) |
| Audit | 9.1 / 10 overall quality score | [quality-audit-history](quality-audit-history) |

## Project Documentation

### 01 Product

- [Product Design](product-design) — vision, strategy, human-in-the-loop philosophy, conceptual model
- [Product Specifications](product-specs) — full product design, UX design, design system

### 02 Tech

- [Architecture](architecture) — modular monolith, module boundaries, data flow
- [Technical Design](technical-design) — extraction pipeline, confidence scoring, schema governance
- [Extraction Quality](extraction-quality) — quality metrics, confidence calibration, error taxonomy
- [Event Architecture](event-architecture) — async processing, event bus, state machine
- [Deployment](deployment) — Docker Compose, environment config, health checks
- [Architecture Decision Records](adr-index) — 11 ADRs covering key technical choices
- [Tech Specifications](tech-specs) — full technical design, backend & frontend implementation

### 03 Ops

- [Manual QA Regression Checklist](manual-qa-regression-checklist) — structured manual testing protocol
- [Plan E2E Test Coverage](plan-e2e-test-coverage) — Playwright test strategy and coverage goals
- [Architecture Audit Process](architecture-audit-process) — systematic quality evaluation methodology

### 04 Delivery

- [Implementation Plan](implementation-plan) — user stories, work breakdown, prioritization
- [Implementation History](implementation-history) — chronological build log with decisions
- [Quality Audit History](quality-audit-history) — audit scores, findings, remediation tracking
- [Future Improvements](future-improvements) — roadmap and technical debt backlog

## Shared Documentation

Cross-project standards and guidelines that apply to all projects in this organization, not only to this project.

- [UX Guidelines](ux-guidelines) — interaction patterns, accessibility, responsive behavior
- [Brand Guidelines](brand-guidelines) — colors, typography, visual identity
- [Way of Working](way-of-working) — development workflow, PR process, CI/CD
- [Coding Standards](coding-standards) — Python and TypeScript conventions, linting rules
- [Documentation Guidelines](documentation-guidelines) — writing style, structure, templates


