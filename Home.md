---
title: "Wiki — Documentation Index"
type: reference
status: active
audience: all
last-updated: 2026-03-02
---

# Wiki — Documentation Index

**Breadcrumbs:** Docs

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Folder structure](#folder-structure)
- [Sitemap](#sitemap)
- [Documentation governance (normative)](#documentation-governance-normative)
- [Shared Documentation](#shared-documentation)
- [Projects](#projects)
- [Evaluator first-pass (recommended, 10-15 min)](#evaluator-first-pass-recommended-10-15-min)
- [Tooling (optional)](#tooling-optional)
- [Authority & precedence](#authority--precedence)
- [Contribution and quality gates](#contribution-and-quality-gates)
- [Dependency justification (Technical Design Appendix E3)](#dependency-justification-technical-design-appendix-e3)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

Human-oriented index for all canonical documentation in this repository.

## Folder structure

```text
docs/
├── shared/           ← standards and guidelines shared across all projects
├── projects/         ← per-initiative documentation
│   └── veterinary-medical-records/
└── metrics/          ← tooling data (llm_benchmarks)
```

## Sitemap

- `docs/README.md`
- `docs/shared/`
  - `01-product/brand-guidelines.md`
  - `01-product/ux-guidelines.md`
  - `02-tech/coding-standards.md`
  - `02-tech/documentation-guidelines.md`
  - `02-tech/llm-benchmarks.md`
  - `03-ops/way-of-working.md`
- `docs/projects/veterinary-medical-records/`
  - `01-product/design-system.md`
  - `01-product/product-design.md`
  - `01-product/ux-design.md`
  - `02-tech/architecture.md`
  - `02-tech/backend-implementation.md`
  - `02-tech/extraction-quality.md`
  - `02-tech/frontend-implementation.md`
  - `02-tech/technical-design.md`
  - `03-ops/execution-rules.md` (compatibility stub)
  - `03-ops/manual-qa-regression-checklist.md`
  - `03-ops/plan-execution-protocol.md`
  - `03-ops/plan-e2e-test-coverage.md`
  - `04-delivery/copilot-usage.md`
  - `04-delivery/changelog-2026-03-09.md`
  - `04-delivery/delivery-summary.md`
  - `04-delivery/future-improvements.md`
  - `04-delivery/implementation-history.md`
  - `04-delivery/implementation-plan.md`

## Documentation governance (normative)

- **Canonical source docs (human SoT):** `docs/shared/*` and `docs/projects/*`.
- **Directionality rule:** canonical docs are human-facing sources and should remain self-contained.
- Human-readable documentation → `docs/shared/` or `docs/projects/`.

## Shared Documentation

Standards that apply across all initiatives:

- [[coding-standards|coding-standards.md]] — code style, architecture, contracts, naming, and technical
  standards.
- [[documentation-guidelines|documentation-guidelines.md]] — documentation rules, change
  classification, and verification.
- [[way-of-working|way-of-working.md]] — branch→commit→PR→review→merge lifecycle and working agreements.
- [[ux-guidelines|ux-guidelines.md]] — global UX principles.
- [[brand-guidelines|brand-guidelines.md]] — global brand rules.
- [[llm-benchmarks|llm-benchmarks.md]] — LLM benchmarks system explanation.

## Projects

- [veterinary-medical-records](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/veterinary-medical-records) — AI-assisted veterinary clinical records
  processing.

See [projects/README.md](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/README.md) for the full initiative listing.

## Evaluator first-pass (recommended, 10-15 min)

1. [[-README|README.md]] — Docker-first quickstart, smoke path, and repository overview.
2. [[product-design|product-design.md]] — problem framing and intended
   outcomes.
3. [[technical-design|technical-design.md]] — architecture, contracts, and
   invariants.
4. [[index|ADR index]] — architecture decision records and trade-off
   rationale.
5. [[ux-design|ux-design.md]] — review workflow and UX interaction
   guarantees.
6. [[backend-implementation|backend-implementation.md]] and
   [[frontend-implementation|frontend-implementation.md]] — implementation
   details.
7. [[delivery-summary|delivery-summary.md]] — current delivery scope,
   release framing, and follow-up references.

## Tooling (optional)

- [metrics/llm_benchmarks/README.md](https://github.com/isilionisilme/veterinary-medical-records/blob/main/metrics/llm_benchmarks/README.md) — assistant usage benchmarks.

## Authority & precedence

If documents conflict, resolve in this order:

1. [[technical-design|technical-design.md]] — contracts and invariants
2. [[ux-design|ux-design.md]] — interaction contract
3. [[product-design|product-design.md]] — system meaning and governance
   boundary
4. [[implementation-plan|implementation-plan.md]] — release sequencing
5. [[Backlog-README|Backlog/README.md]] and backlog item files — story
   scope and acceptance criteria
6. [[backend-implementation|backend-implementation.md]] and
   [[frontend-implementation|frontend-implementation.md]] — implementation
   notes

Shared docs (`docs/shared/*`) apply globally within their scope.

## Contribution and quality gates

For daily development and pull-request readiness checks, use the local quality-gate commands listed in
[README.md](-README#local-quality-gates-before-pushing).

## Dependency justification (Technical Design Appendix E3)

PDF text extraction uses **PyMuPDF** because it provides strong extraction quality for "digital text" PDFs with a small
dependency footprint and straightforward integration.
