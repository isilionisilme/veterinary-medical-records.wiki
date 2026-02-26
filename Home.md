This file defines:
- what each document is in this repository
- reading order

# Scope

This file is a human-oriented index for canonical documentation.

# Folder structure

Canonical documentation is organized into:
- [`docs/shared/`](https://github.com/isilionisilme/veterinary-medical-records/blob/improvement/iteration-9-e2e/docs/shared): company-wide, project-agnostic standards and guidelines.
- [`docs/project/`](https://github.com/isilionisilme/veterinary-medical-records/blob/improvement/iteration-9-e2e/docs/project): documents specific to this initiative.

## Documentation governance (normative)

- **Canonical source docs (human SoT):** `docs/project/*` and `docs/shared/*`.
- **Directionality rule:** canonical docs are human-facing sources and should remain self-contained.

## Top-level folders policy (normative)

Only these top-level folders are allowed under `docs/`:
- `docs/shared/` — human-facing, cross-project standards and guidance.
- `docs/project/` — human-facing, project-specific documentation.
- one operational router folder — assistant execution/router material (non-canonical).

Classification rule:
- Human-readable source documentation must live in `docs/shared/` or `docs/project/`.
- Operational assistant material must live in the operational router folder under `docs/`.

## Reading order (mandatory)
### Evaluator first-pass (recommended, 10-15 min)
1. [[Project-README|`README.md`]] — Docker-first quickstart, smoke path, and repository overview.
2. [[Project-PRODUCT-DESIGN|`docs/project/PRODUCT_DESIGN.md`]] — problem framing and intended outcomes.
3. [[Project-TECHNICAL-DESIGN|`docs/project/TECHNICAL_DESIGN.md`]] — architecture, contracts, and invariants.
4. [[Project-ADR-Index|`docs/project/adr/README.md`]] — architecture decision records and trade-off rationale.
5. [[Project-UX-DESIGN|`docs/project/UX_DESIGN.md`]] — review workflow and UX interaction guarantees.
6. [[Project-BACKEND-IMPLEMENTATION|`docs/project/BACKEND_IMPLEMENTATION.md`]] and [[Project-FRONTEND-IMPLEMENTATION|`docs/project/FRONTEND_IMPLEMENTATION.md`]] — implementation details.

### Documentation shared across projects
- [[Shared-ENGINEERING-PLAYBOOK|`docs/shared/ENGINEERING_PLAYBOOK.md`]] — engineering standards and working agreements.
- [[Shared-UX-GUIDELINES|`docs/shared/UX_GUIDELINES.md`]] — global UX principles.
- [[Shared-BRAND-GUIDELINES|`docs/shared/BRAND_GUIDELINES.md`]] — global brand rules.

### Tooling (optional)
- [`metrics/llm_benchmarks/README.md`](https://github.com/isilionisilme/veterinary-medical-records/blob/improvement/iteration-9-e2e/metrics/llm_benchmarks/README.md) — assistant usage benchmarks (opt-in; used only when requested, e.g. `#metrics`).

### Documentation specific to the project
- [[Project-PRODUCT-DESIGN|`docs/project/PRODUCT_DESIGN.md`]] — product meaning, scope, and governance.
- [[Project-UX-DESIGN|`docs/project/UX_DESIGN.md`]] — UX interaction contract.
- [[Project-DESIGN-SYSTEM|`docs/project/DESIGN_SYSTEM.md`]] — design tokens, primitives, and wrappers.
- [[Project-TECHNICAL-DESIGN|`docs/project/TECHNICAL_DESIGN.md`]] — architecture, contracts, and invariants.
- [[Project-BACKEND-IMPLEMENTATION|`docs/project/BACKEND_IMPLEMENTATION.md`]] — backend implementation notes.
- [[Project-FRONTEND-IMPLEMENTATION|`docs/project/FRONTEND_IMPLEMENTATION.md`]] — frontend implementation notes.
- [[Project-IMPLEMENTATION-PLAN|`docs/project/IMPLEMENTATION_PLAN.md`]] — scope, story ordering, and acceptance criteria.
- [[Project-FUTURE-IMPROVEMENTS|`docs/project/FUTURE_IMPROVEMENTS.md`]] — 2/4/8-week roadmap with prioritized next steps.

### Audit trail and incremental evidence
- [[Project-refactor-DELIVERY-SUMMARY|`docs/project/refactor/DELIVERY_SUMMARY.md`]] — quantitative summary of what was delivered (start here for the delta).
- [[Project-refactor-12-FACTOR-AUDIT|`docs/project/refactor/12_FACTOR_AUDIT.md`]] — architecture and deployment-factor audit findings.
- [[Project-refactor-codebase-audit|`docs/project/refactor/codebase_audit.md`]] — maintainability and structural quality audit findings.
- [[Project-implementation-IMPLEMENTATION-HISTORY|`docs/project/implementation/IMPLEMENTATION_HISTORY.md`]] — iterative improvement timeline and execution log.
- [[Project-FUTURE-IMPROVEMENTS|`docs/project/FUTURE_IMPROVEMENTS.md`]] — forward roadmap derived from audits and ADRs.
- [[Project-ADR-Index|`docs/project/adr/README.md`]] — architecture ADR index.

## Authority & precedence

If documents conflict, resolve in this order:
1) [[Project-TECHNICAL-DESIGN|`docs/project/TECHNICAL_DESIGN.md`]] — contracts and invariants
2) [[Project-UX-DESIGN|`docs/project/UX_DESIGN.md`]] — interaction contract
3) [[Project-PRODUCT-DESIGN|`docs/project/PRODUCT_DESIGN.md`]] — system meaning and governance boundary
4) [[Project-IMPLEMENTATION-PLAN|`docs/project/IMPLEMENTATION_PLAN.md`]] — sequencing and acceptance criteria
5) [[Project-BACKEND-IMPLEMENTATION|`docs/project/BACKEND_IMPLEMENTATION.md`]] and [[Project-FRONTEND-IMPLEMENTATION|`docs/project/FRONTEND_IMPLEMENTATION.md`]] — implementation notes

Shared docs (`docs/shared/*`) apply globally within their scope.

## Dependency justification (Technical Design Appendix E3)

PDF text extraction uses **PyMuPDF** because it provides strong extraction quality for “digital text” PDFs with a small dependency footprint and straightforward integration.

Language detection uses **langdetect** because it is lightweight and sufficient to populate a best-effort `language_used` value for processing runs.

Current extraction and processing stories rely on text extraction; OCR for scanned PDFs is not required by the currently scheduled stories. OCR may be introduced by a future user story if/when needed.

## Running (Evaluator Path)

Follow the run instructions in the repository root [[Project-README|`README.md`]].

## Contribution and quality gates

For daily development and pull-request readiness checks, use the local quality-gate commands listed in [`README.md`](Project-README#local-quality-gates-before-pushing).
