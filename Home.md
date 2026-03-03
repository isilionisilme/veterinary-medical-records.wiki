---
title: "Wiki — Documentation Index"
type: index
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
```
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
  - `02-tech/llm-benchmarks.md`
  - `03-ops/engineering-playbook.md`
- `docs/projects/veterinary-medical-records/`
  - `01-product/design-system.md`
  - `01-product/product-design.md`
  - `01-product/ux-design.md`
  - `02-tech/architecture.md`
  - `02-tech/backend-implementation.md`
  - `02-tech/frontend-implementation.md`
  - `02-tech/technical-design.md`
  - `03-ops/execution-rules.md`
  - `03-ops/manual-qa-regression-checklist.md`
  - `03-ops/plan-e2e-test-coverage.md`
  - `04-delivery/copilot-usage.md`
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

- [[engineering-playbook.md|engineering-playbook]] — engineering standards and working agreements.
- [[ux-guidelines.md|ux-guidelines]] — global UX principles.
- [[brand-guidelines.md|brand-guidelines]] — global brand rules.
- [[llm-benchmarks.md|llm-benchmarks]] — LLM benchmarks system explanation.

## Projects

- [veterinary-medical-records](https://github.com/isilionisilme/veterinary-medical-records/blob/HEAD/docs/projects/veterinary-medical-records) — AI-assisted veterinary clinical records processing.

See [projects/README.md](https://github.com/isilionisilme/veterinary-medical-records/blob/HEAD/docs/projects/README.md) for the full initiative listing.

## Evaluator first-pass (recommended, 10-15 min)

1. [[README.md|README]] — Docker-first quickstart, smoke path, and repository overview.
2. [[product-design.md|product-design]] — problem framing and intended outcomes.
3. [[technical-design.md|technical-design]] — architecture, contracts, and invariants.
4. [[ADR index|index]] — architecture decision records and trade-off rationale.
5. [[ux-design.md|ux-design]] — review workflow and UX interaction guarantees.
6. [[backend-implementation.md|backend-implementation]] and [[frontend-implementation.md|frontend-implementation]] — implementation details.

## Tooling (optional)

- [metrics/llm_benchmarks/README.md](https://github.com/isilionisilme/veterinary-medical-records/blob/HEAD/metrics/llm_benchmarks/README.md) — assistant usage benchmarks.

## Authority & precedence

If documents conflict, resolve in this order:

1. [[technical-design.md|technical-design]] — contracts and invariants
2. [[ux-design.md|ux-design]] — interaction contract
3. [[product-design.md|product-design]] — system meaning and governance boundary
4. [[implementation-plan.md|implementation-plan]] — sequencing and acceptance criteria
5. [[backend-implementation.md|backend-implementation]] and [[frontend-implementation.md|frontend-implementation]] — implementation notes

Shared docs (`docs/shared/*`) apply globally within their scope.

## Contribution and quality gates

For daily development and pull-request readiness checks, use the local quality-gate commands listed in [README.md](README#local-quality-gates-before-pushing).

## Dependency justification (Technical Design Appendix E3)

PDF text extraction uses **PyMuPDF** because it provides strong extraction quality for "digital text" PDFs with a small dependency footprint and straightforward integration.
