# Wiki — Documentation Index

Human-oriented index for all canonical documentation in this repository.

## Folder structure

```
docs/
├── shared/           ← standards and guidelines shared across all projects
├── projects/         ← per-initiative documentation
│   └── veterinary-medical-records/
└── metrics/          ← tooling data (llm_benchmarks)
```

## Documentation governance (normative)

- **Canonical source docs (human SoT):** `docs/shared/*` and `docs/projects/*`.
- **Directionality rule:** canonical docs are human-facing sources and should remain self-contained.
- Human-readable documentation → `docs/shared/` or `docs/projects/`.

## Shared Documentation

Standards that apply across all initiatives:

- [[engineering-playbook|engineering-playbook.md]] — engineering standards and working agreements.
- [[ux-guidelines|ux-guidelines.md]] — global UX principles.
- [[brand-guidelines|brand-guidelines.md]] — global brand rules.
- [[llm-benchmarks|llm-benchmarks.md]] — LLM benchmarks system explanation.

## Projects

- [veterinary-medical-records](https://github.com/isilionisilme/veterinary-medical-records/blob/docs/wiki-naming-cleanup/docs/projects/veterinary-medical-records) — AI-assisted veterinary clinical records processing.

See [projects/README.md](https://github.com/isilionisilme/veterinary-medical-records/blob/docs/wiki-naming-cleanup/docs/projects/README.md) for the full initiative listing.

## Evaluator first-pass (recommended, 10-15 min)

1. [[README|README.md]] — Docker-first quickstart, smoke path, and repository overview.
2. [[product-design|product-design.md]] — problem framing and intended outcomes.
3. [[technical-design|technical-design.md]] — architecture, contracts, and invariants.
4. [[index|ADR index]] — architecture decision records and trade-off rationale.
5. [[ux-design|ux-design.md]] — review workflow and UX interaction guarantees.
6. [[backend-implementation|backend-implementation.md]] and [[frontend-implementation|frontend-implementation.md]] — implementation details.

## Tooling (optional)

- [metrics/llm_benchmarks/README.md](https://github.com/isilionisilme/veterinary-medical-records/blob/docs/wiki-naming-cleanup/metrics/llm_benchmarks/README.md) — assistant usage benchmarks.

## Authority & precedence

If documents conflict, resolve in this order:

1. [[technical-design|technical-design.md]] — contracts and invariants
2. [[ux-design|ux-design.md]] — interaction contract
3. [[product-design|product-design.md]] — system meaning and governance boundary
4. [[implementation-plan|implementation-plan.md]] — sequencing and acceptance criteria
5. [[backend-implementation|backend-implementation.md]] and [[frontend-implementation|frontend-implementation.md]] — implementation notes

Shared docs (`docs/shared/*`) apply globally within their scope.

## Contribution and quality gates

For daily development and pull-request readiness checks, use the local quality-gate commands listed in [README.md](README#local-quality-gates-before-pushing).

## Dependency justification (Technical Design Appendix E3)

PDF text extraction uses **PyMuPDF** because it provides strong extraction quality for "digital text" PDFs with a small dependency footprint and straightforward integration.
