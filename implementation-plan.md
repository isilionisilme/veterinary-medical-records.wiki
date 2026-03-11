---
title: "Implementation Plan"
type: reference
status: active
audience: contributor
last-updated: 2026-03-08
---

# Note for readers:

**Breadcrumbs:** [[Home|Docs]] / [Projects](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/README.md) / veterinary-medical-records / 04-delivery

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Introduction](#introduction)
  - [Purpose](#purpose)
  - [How to use this document](#how-to-use-this-document)
  - [Contract boundary (non-negotiable)](#contract-boundary-non-negotiable)
  - [Scope](#scope)
  - [Execution Rules](#execution-rules)
- [Implementation Plan](#implementation-plan)
  - [Release 1 — Document upload & access](#release-1--document-upload--access)
    - [Goal](#goal)
    - [Scope](#scope-1)
    - [User Stories (in order)](#user-stories-in-order)
  - [Release 2 — Automatic processing & traceability](#release-2--automatic-processing--traceability)
    - [Goal](#goal-1)
    - [Scope](#scope-2)
    - [Format support note](#format-support-note)
    - [User Stories (in order)](#user-stories-in-order-1)
  - [Release 3 — Extraction transparency (trust & debuggability)](#release-3--extraction-transparency-trust--debuggability)
    - [Goal](#goal-2)
    - [Scope](#scope-3)
    - [User Stories (in order)](#user-stories-in-order-2)
  - [Release 4 — Assisted review in context (high value / higher risk)](#release-4--assisted-review-in-context-high-value--higher-risk)
    - [Goal](#goal-3)
    - [Scope](#scope-4)
    - [User Stories (in order)](#user-stories-in-order-3)
  - [Release 5 — Editing & learning signals (human corrections)](#release-5--editing--learning-signals-human-corrections)
    - [Goal](#goal-4)
    - [Scope](#scope-5)
    - [User Stories (in order)](#user-stories-in-order-4)
  - [Release 6 — Explicit overrides & workflow closure](#release-6--explicit-overrides--workflow-closure)
    - [Goal](#goal-5)
    - [Scope](#scope-6)
    - [User Stories (in order)](#user-stories-in-order-5)
  - [Release 7 — Edit workflow hardening](#release-7--edit-workflow-hardening)
    - [Goal](#goal-6)
    - [Scope](#scope-7)
    - [User Stories (in order)](#user-stories-in-order-6)
  - [Release 8 — Evidence navigation & document interaction](#release-8--evidence-navigation--document-interaction)
    - [Goal](#goal-7)
    - [Scope](#scope-8)
    - [User Stories (in order)](#user-stories-in-order-7)
  - [Release 9 — Extraction quality & language](#release-9--extraction-quality--language)
    - [Goal](#goal-8)
    - [Scope](#scope-9)
    - [User Stories (in order)](#user-stories-in-order-8)
  - [Release 10 — UX polish & upload ergonomics](#release-10--ux-polish--upload-ergonomics)
    - [Goal](#goal-9)
    - [Scope](#scope-10)
    - [User Stories (in order)](#user-stories-in-order-9)
  - [Release 11 — Help, content externalization & i18n](#release-11--help-content-externalization--i18n)
    - [Goal](#goal-10)
    - [Scope](#scope-11)
    - [User Stories (in order)](#user-stories-in-order-10)
  - [Release 12 — Additional formats & OCR](#release-12--additional-formats--ocr)
    - [Goal](#goal-11)
    - [Scope](#scope-12)
    - [User Stories (in order)](#user-stories-in-order-11)
  - [Release 13 — Schema evolution (isolated reviewer workflows)](#release-13--schema-evolution-isolated-reviewer-workflows)
    - [Goal](#goal-12)
    - [Scope](#scope-13)
    - [User Stories (in order)](#user-stories-in-order-12)
  - [Release 14 — Research & operational readiness](#release-14--research--operational-readiness)
    - [Goal](#goal-13)
    - [Scope](#scope-14)
    - [User Stories (in order)](#user-stories-in-order-13)
  - [Release 15 — Extraction field expansion (golden loops)](#release-15--extraction-field-expansion-golden-loops)
    - [Goal](#goal-14)
    - [Scope](#scope-15)
    - [User Stories (in order)](#user-stories-in-order-14)
  - [Release 16 — Multi-visit detection & per-visit extraction](#release-16--multi-visit-detection--per-visit-extraction)
    - [Goal](#goal-15)
    - [Scope](#scope-16)
    - [User Stories (in order)](#user-stories-in-order-15)
  - [Release 17 — Engineering quality & project governance](#release-17--engineering-quality--project-governance)
    - [Goal](#goal-16)
    - [Scope](#scope-17)
    - [User Stories (in order)](#user-stories-in-order-16)
  - [Release 18 — Frontend observability for evaluators](#release-18--frontend-observability-for-evaluators)
    - [Goal](#goal-17)
    - [Scope](#scope-18)
    - [User Stories (in order)](#user-stories-in-order-17)
  - [Release 19 — Critical architecture remediation](#release-19--critical-architecture-remediation)
    - [Goal](#goal-18)
    - [Scope](#scope-19)
    - [Items (in order)](#items-in-order)
  - [Release 20 — Architecture hardening](#release-20--architecture-hardening)
    - [Goal](#goal-19)
    - [Scope](#scope-20)
    - [Items (in order)](#items-in-order-1)
  - [Release 21 — Architecture polish & operational maturity](#release-21--architecture-polish--operational-maturity)
    - [Goal](#goal-20)
    - [Scope](#scope-21)
    - [Items (in order)](#items-in-order-2)
- [[Backlog-README|Backlog Index]]

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

This document is intended to provide structured context to an AI Coding Assistant during implementation.

The version of this document written for evaluators and reviewers is available here:
https://docs.google.com/document/d/1b1rvBJu9bGjv8Z42OdDz9qwjecbqDbpilkn0KkYuD-M

Reading order, document authority, and precedence rules are defined in [[Home|`docs/README.md`]].
If any conflict is detected, **STOP and ask before proceeding**.

# Introduction

## Purpose

This document is the **release sequencing authority** for the project.

It defines:
- the **order of implementation**,
- the **release assignment** of each user story and improvement,
- the **backlog references** that own story-level scope and acceptance criteria.

This document does **not** define:
- product meaning or governance,
- UX semantics or interaction contracts,
- architecture, system invariants, or API contracts,
- cross-cutting implementation principles,
- backend/frontend implementation details.

Those are defined in their respective authoritative documents as described in [[Home|`docs/README.md`]].

Features or behaviors not explicitly listed here are not part of this plan.

---

## How to use this document

The AI Coding Assistant must:
- enter via [`AGENTS.md`](https://github.com/isilionisilme/veterinary-medical-records/blob/main/AGENTS.md) and load only the router module(s) relevant to the current task/story,
- implement user stories **strictly in the order defined here**,
- treat the acceptance criteria in the linked backlog item files as **exit conditions**, not suggestions.

Ordering rule:
- Story order is defined by the **order of release sections and item lists in this document**, not by story numeric identifiers.

If a user story appears underspecified or conflicts with an authoritative document,
**STOP and ask before implementing**.

---

## Contract boundary (non-negotiable)

This plan MUST NOT specify or restate cross-cutting technical contracts, even as “examples”:
- endpoint paths, request/response payload shapes, or per-endpoint semantics,
- error codes or error semantics,
- persistence schemas/tables/entities or field-level models,
- structured interpretation schema fields,
- logging `event_type` values,
- library/framework choices, module structure, or code patterns.

If a story depends on any of the above, it MUST include an **Authoritative References** section naming the canonical doc and section (e.g. "TECHNICAL_DESIGN Appendix B3").
At execution time, the agent MUST NOT open those canonical docs directly; instead, enter via [`AGENTS.md`](https://github.com/isilionisilme/veterinary-medical-records/blob/main/AGENTS.md) and load only the router module that covers the needed section.

---

## Scope

This plan defines releases and backlog item ordering.
Work is implemented sequentially following the release/item order in this document.

All scope boundaries, acceptance criteria, and story-specific references must be expressed in each backlog item file under [[Backlog-README|`Backlog/`]].
If a behavior is not described by the currently scheduled stories, it should be introduced via a dedicated user story (and any required design updates).

---

## Execution Rules

- Work is executed **one user story at a time**
- A story is complete only when all acceptance criteria pass
- No story may redefine contracts owned elsewhere
- Any change to contracts requires updating the authoritative document first

---

# Implementation Plan
## Release 1 — Document upload & access

### Goal
Allow users to upload documents and access them reliably, establishing a stable and observable foundation.

### Scope
- Upload documents
- Persist original documents
- Initialize and expose document status
- Download and preview original documents
- List uploaded documents with their status

### User Stories (in order)
- [[us-01-upload-document-api|US-01 — Upload document (API)]]
- [[us-02-view-document-status|US-02 — View document status]]
- [[us-03-download-preview-original-document|US-03 — Download / preview original document]]
- [[us-04-list-uploaded-documents-and-their-status|US-04 — List uploaded documents and their status]]

---

## Release 2 — Automatic processing & traceability

### Goal
Automatically process uploaded **PDF** documents in a **non-blocking** way, with full traceability and safe reprocessing.

### Scope
- Automatic processing after upload (PDF)
- Explicit processing states
- Failure classification
- Manual reprocessing
- Append-only processing history

### Format support note
Supported upload types are defined by [[technical-design|`docs/projects/veterinary-medical-records/02-tech/technical-design.md`]] Appendix B3. DOCX and image format expansion are sequenced as the final stories (US-19 and US-20).

### User Stories (in order)
- [[us-05-process-document|US-05 — Process document]]
- [[us-21-upload-medical-documents-end-user-ui|US-21 — Upload medical documents (end-user UI)]]
- [[us-11-view-document-processing-history|US-11 — View document processing history]]

---

## Release 3 — Extraction transparency (trust & debuggability)

### Goal
Make visible and explainable **what the system has read**, before any interpretation is applied.

### Scope
- Raw text extraction visibility
- Language visibility
- Persistent extraction artifacts
- On-demand access via progressive disclosure

### User Stories (in order)
- [[us-06-view-extracted-text|US-06 — View extracted text]]

---

## Release 4 — Assisted review in context (high value / higher risk)

### Goal
Enable veterinarians to review the system’s interpretation **in context**, side-by-side with the original document.

### Scope
- Structured extracted data
- Per-field confidence signals
- Evidence via page + snippet (approximate by design)
- Side-by-side document review
- Progressive enhancement (review usable even if highlighting fails)
- Non-blocking, explainable UX

### User Stories (in order)
- [[us-07-review-document-in-context|US-07 — Review document in context]]
- [[us-34-search-filters-in-structured-data-panel|US-34 — Search & filters in Structured Data panel]]
- [[us-35-resizable-splitter-between-pdf-viewer-and-structur|US-35 — Resizable splitter between PDF Viewer and Structured Data panel]]
- [[us-38-mark-document-as-reviewed-toggle|US-38 — Mark document as reviewed (toggle)]]

---

## Release 5 — Editing & learning signals (human corrections)

### Goal
Allow veterinarians to correct structured data naturally, while capturing append-only correction signals—without changing their workflow.

### Scope
- Edit existing structured fields
- Create new structured fields
- Versioned structured records
- Field-level change logs
- Capture append-only correction signals (no behavior change)

### User Stories (in order)
- [[us-36-lean-design-system-tokens-primitives|US-36 — Lean design system (tokens + primitives)]]
- [[us-08-edit-structured-data|US-08 — Edit structured data]]
- [[us-09-capture-correction-signals|US-09 — Capture correction signals]]
- [[us-41-show-top-5-candidate-suggestions-in-field-edit-mod|US-41 — Show Top-5 Candidate Suggestions in Field Edit Modal]]
- [[us-39-align-veterinarian-confidence-signal-with-mapping|US-39 — Align veterinarian confidence signal with mapping confidence policy]]
- [[us-40-implement-field-level-confidence-tooltip-breakdown|US-40 — Implement field-level confidence tooltip breakdown]] (Implemented 2026-02-18)

---

## Release 6 — Explicit overrides & workflow closure

### Goal
Focus this release on visit-grouped review rendering (contract-driven) and evaluator-ready workflow closure.

### Scope
- Visit-grouped rendering when `canonical contract` with deterministic ordering and no UI heuristics
- Evaluator-friendly installation and execution packaging/runbook

### User Stories (in order)
- [[us-32-align-review-rendering-to-global-schema-template|US-32 — Align review rendering to Global Schema template]] (Implemented 2026-02-17)
- [[us-44-medical-record-mvp-update-extracted-data-panel-str|US-44 — Medical Record MVP: Update Extracted Data panel structure, labels, and scope]] (Implemented 2026-02-20)
- [[us-43-render-visitas-agrupadas-cuando-canonical-contract|US-43 — Render “Visitas” agrupadas cuando `canonical contract` (contract-driven, no heuristics)]]
- [[us-45-visit-detection-mvp-deterministic-contract-driven|US-45 — Visit Detection MVP (Deterministic, Contract-Driven Coverage Improvement)]] (Implemented 2026-02-21)
- [[us-46-deterministic-visit-assignment-coverage-mvp-schema|US-46 — Deterministic Visit Assignment Coverage MVP (Schema)]]
- [[us-42-provide-evaluator-friendly-installation-execution|US-42 — Provide evaluator-friendly installation & execution (Docker-first)]] (Implemented 2026-02-19)

---

## Release 7 — Edit workflow hardening

### Goal
Make field editing robust and predictable, preventing data loss and ensuring correct modification semantics.

### Scope
- Dirty state tracking and discard confirmation in field edit dialog
- Reset individual fields or all fields to originally detected values
- Correct modification tracking when saving the originally suggested value
- Confidence refresh after editing a reopened reviewed document

### User Stories (in order)
- [[us-47-prevent-losing-unsaved-field-edits-dirty-state-con|US-47 — Prevent losing unsaved field edits (dirty state + confirm discard)]]
- [[us-48-reset-field-s-to-original-detected-value|US-48 — Reset field(s) to original detected value]]
- [[us-49-treat-save-of-originally-suggested-value-as-unmodi|US-49 — Treat save of originally suggested value as unmodified]]
- [[us-59-refresh-visible-confidence-after-edits-on-reopened|US-59 — Refresh visible confidence after edits on reopened document]]

---

## Release 8 — Evidence navigation & document interaction

### Goal
Enable precise evidence inspection and text search within the document viewer.

### Scope
- Click-to-navigate from structured field to exact location in document viewer
- Full-text search within the PDF viewer
- PDF zoom controls

### User Stories (in order)
- [[us-50-navigate-to-and-highlight-field-evidence-in-docume|US-50 — Navigate to and highlight field evidence in document viewer]]
- [[us-51-text-search-in-pdf-viewer|US-51 — Text search in PDF viewer]]
- [[us-33-pdf-viewer-zoom|US-33 — PDF Viewer Zoom]]

---

## Release 9 — Extraction quality & language

### Goal
Improve extraction coverage, visit detection, clinical utility, and language support.

### Scope
- Visit detection heuristic improvements
- General extraction heuristic improvements
- Patient history summary field (antecedentes)
- Document language override and reprocessing

### User Stories (in order)
- [[us-52-improve-visit-detection-heuristics|US-52 — Improve visit detection heuristics]]
- [[us-53-improve-general-extraction-heuristics|US-53 — Improve general extraction heuristics]]
- [[us-54-patient-history-summary-field-antecedentes|US-54 — Patient history summary field (antecedentes)]]
- [[us-10-change-document-language-and-reprocess|US-10 — Change document language and reprocess]]

---

## Release 10 — UX polish & upload ergonomics

### Goal
Improve document interaction ergonomics and visual polish without changing core workflow semantics.

### Scope
- Document list readability and navigation
- Upload convenience (drag-and-drop + bulk)
- Toast behavior

### User Stories (in order)
- [[us-23-improve-document-list-filename-visibility-and-tool|US-23 — Improve document list filename visibility and tooltip details]]
- [[us-24-support-global-drag-and-drop-pdf-upload-across-rel|US-24 — Support global drag-and-drop PDF upload across relevant screens]]
- [[us-25-upload-a-folder-of-pdfs-bulk|US-25 — Upload a folder of PDFs (bulk)]]
- [[us-29-improve-toast-queue-behavior|US-29 — Improve toast queue behavior]]

---

## Release 11 — Help, content externalization & i18n

### Goal
Provide comprehensive in-app help, externalize UI texts for editing/translation, and add multilingual UI support.

### Scope
- Keyboard shortcuts and help modal
- In-app help wiki and entry point
- Contextual help icons throughout UI
- UI text externalization
- Document lifecycle management (soft-delete)
- Multilingual UI and externalized settings

### User Stories (in order)
- [[us-26-add-keyboard-shortcuts-and-help-modal|US-26 — Add keyboard shortcuts and help modal]]
- [[us-27-add-in-app-help-wiki-and-entry-point|US-27 — Add in-app help wiki and entry point]]
- [[us-55-contextual-help-icons-with-wiki-links-throughout-u|US-55 — Contextual help icons with wiki links throughout UI]]
- [[us-56-externalize-ui-texts-to-editable-files|US-56 — Externalize UI texts to editable files]]
- [[us-28-delete-uploaded-document-from-list-soft-delete-arc|US-28 — Delete uploaded document from list (soft-delete/archive)]]
- [[us-30-change-application-ui-language-multilingual-ui|US-30 — Change application UI language (multilingual UI)]]
- [[us-31-externalize-configuration-and-expose-settings-in-u|US-31 — Externalize configuration and expose settings in UI]]

---

## Release 12 — Additional formats & OCR

### Goal
Expand format support beyond PDF and add optional OCR for scanned documents.

### Scope
- DOCX and image format end-to-end support
- Optional OCR for scanned PDFs and images (depends on image support)

### User Stories (in order)
- [[us-19-add-docx-end-to-end-support|US-19 — Add DOCX end-to-end support]]
- [[us-20-add-images-end-to-end-support|US-20 — Add Images end-to-end support]]
- [[us-22-optional-ocr-support-for-scanned-medical-records-p|US-22 — Optional OCR support for scanned medical records (PDF/Image)]]

---

## Release 13 — Schema evolution (isolated reviewer workflows)

### Goal
Introduce reviewer-facing governance for global schema evolution, fully isolated from veterinarian workflows.

### Scope
- Aggregation of pending structural change candidates
- Reviewer-facing inspection, filtering, and prioritization
- Approval, rejection, and deferral
- Canonical schema evolution governance (prospective only)
- Append-only governance audit trail

### User Stories (in order)
- [[us-13-review-aggregated-pending-structural-changes|US-13 — Review aggregated pending structural changes]]
- [[us-14-filter-and-prioritize-pending-structural-changes|US-14 — Filter and prioritize pending structural changes]]
- [[us-15-approve-structural-changes-into-the-global-schema|US-15 — Approve structural changes into the global schema]]
- [[us-16-reject-or-defer-structural-changes|US-16 — Reject or defer structural changes]]
- [[us-17-govern-critical-non-reversible-structural-changes|US-17 — Govern critical (non-reversible) structural changes]]
- [[us-18-audit-trail-of-schema-governance-decisions|US-18 — Audit trail of schema governance decisions]]

---

## Release 14 — Research & operational readiness

### Goal
Investigate field standardization opportunities and define operational policies for production readiness.

### Scope
- Research ISO and international standards applicability to structured fields
- Define production DB reset policy for reviewed documents

### User Stories (in order)
- [[us-57-research-field-standardization-iso-international-r|US-57 — Research field standardization (ISO, international recommendations)]]
- [[us-58-define-production-db-reset-policy-for-reviewed-doc|US-58 — Define production DB reset policy for reviewed documents]]

---

## Release 15 — Extraction field expansion (golden loops)

### Goal
Expand extraction coverage to all critical patient and clinic fields via the golden loop pattern, ensuring each field has dedicated fixtures, benchmark tests, labeled patterns, and normalization.

### Scope
- Pet name extraction hardening
- Clinic name extraction hardening
- Clinic address extraction hardening
- Bidirectional clinic enrichment (name ↔ address)
- Date of birth (DOB) extraction hardening
- Microchip ID extraction hardening
- Owner address extraction (active)

### User Stories (in order)
- [[us-69-extract-pet-name-accurately|US-69 — Extract pet name accurately]] (Implemented 2026-03-02)
- [[us-70-extract-clinic-name-accurately|US-70 — Extract clinic name accurately]] (Implemented 2026-03-03)
- [[us-71-extract-clinic-address-accurately|US-71 — Extract clinic address accurately]] (Implemented 2026-03-04)
- [[us-72-complete-clinic-address-from-name-and-vice-versa-o|US-72 — Complete clinic address from name (and vice versa) on demand]] (Implemented 2026-03-04)
- [[us-61-extract-patient-date-of-birth-accurately|US-61 — Extract patient date of birth accurately]] (Implemented 2026-03-05)
- [[us-62-extract-patient-microchip-number-accurately|US-62 — Extract patient microchip number accurately]] (Implemented 2026-03-04)
- [[us-63-extract-owner-address-without-confusing-it-with-th|US-63 — Extract owner address without confusing it with clinic address]]

---

## Release 16 — Multi-visit detection & per-visit extraction

### Goal
Detect all visits in a medical document from raw text boundaries and assign clinical data to each specific visit, with observability for debugging assignment problems.

### Scope
- Multi-visit detection from raw text boundaries
- Per-visit field extraction from segment text
- Visit scoping observability and documentation (conditional)

### User Stories (in order)
- [[us-64-detect-all-visits-in-the-document-even-when-dates|US-64 — Detect all visits in the document even when dates are not in explicit fields]] (Implemented 2026-03-06)
- [[us-65-view-clinical-data-assigned-to-each-specific-visit|US-65 — View clinical data assigned to each specific visit]]
- [[us-66-diagnose-visit-to-data-assignment-problems-conditi|US-66 — Diagnose visit-to-data assignment problems (conditional)]]

---

## Release 17 — Engineering quality & project governance

### Goal
Establish modular architecture, comprehensive test coverage, production hardening, local validation pipelines, canonical documentation, and consistent project governance conventions.

### Scope
- Architecture audit, modularization, and component decomposition
- Automated test and E2E coverage in CI
- Security, performance, and resilience hardening
- L1/L2/L3 local validation pipeline
- Canonical documentation restructuring and derivation automation
- Worktree-prefixed branch naming convention
- Documentation improvement (wiki audit, restructure, standardization)

### User Stories (in order)
- [[us-73-modular-architecture-and-maintainable-code|US-73 — Modular architecture and maintainable code]] (Implemented)
- [[us-74-automated-test-and-e2e-coverage-in-ci|US-74 — Automated test and E2E coverage in CI]] (Implemented)
- [[us-75-production-security-performance-and-resilience|US-75 — Production security, performance, and resilience]] (Implemented)
- [[us-76-functional-l1-l2-l3-local-validation-pipeline-on-w|US-76 — Functional L1/L2/L3 local validation pipeline on Windows]] (Implemented)
- [[us-77-canonical-documentation-as-source-of-truth-with-au|US-77 — Canonical documentation as source of truth with automatic derivation]] (Implemented)
- [[us-68-identify-the-source-worktree-of-each-branch-at-a-g|US-68 — Identify the source worktree of each branch at a glance]] (Implemented 2026-03-06)
- [[us-67-auditable-navigable-and-consistent-project-documen|US-67 — Auditable, navigable, and consistent project documentation]]
- [[us-79-architecture-health-evaluation-with-quantified-metr|US-79 — Architecture health evaluation with quantified metrics and remediation path]] (In Progress)
- [[imp-01-canonical-operational-execution-policy-alignment|IMP-01 — Canonical Operational Execution Policy Alignment]] (Implemented)
- [[imp-02-router-and-doc-updates-contract-synchronization|IMP-02 — Router and DOC_UPDATES Contract Synchronization]] (Implemented)
- [[imp-03-plan-execution-guard-enforcement-local-ci|IMP-03 — Plan Execution Guard Enforcement (Local + CI)]] (Implemented)
- [[imp-04-active-plan-migration-and-global-index-cleanup|IMP-04 — Active Plan Migration and Global Index Cleanup]] (Planned)
- [[imp-05-plan-root-file-naming-alignment|IMP-05 — Plan Root File Naming Alignment]] (Implemented)
- [[imp-06-preflight-wrapper-integrity-and-l3-entrypoint-hardening|IMP-06 — Preflight Wrapper Integrity and L3 Entrypoint Hardening]] (Planned)

---

## Release 18 — Frontend observability for evaluators

### Goal
Enhance the frontend to provide evaluators with clear, informative processing history including state badges, per-run durations, and per-run raw text access.

### Scope
- Processing history UI enhancements (frontend-only, no backend changes)

### User Stories (in order)
- [[us-78-enhanced-processing-history-ui-for-evaluator-obser|US-78 — Enhanced processing history UI for evaluator observability]]

---

## Release 19 — Critical architecture remediation

### Goal
Address the highest-impact architecture findings: decompose God Modules, add CI complexity gates, and close critical documentation gaps (security architecture, production deployment).

### Scope
- Backend God Module decomposition (review_service.py, candidate_mining.py)
- CI complexity and LOC gates
- Security architecture and production deployment documentation

### Items (in order)
- [ARCH-03 — Add CI Complexity Gates](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/veterinary-medical-records/04-delivery/Backlog/arch-03-add-ci-complexity-gates.md) (Planned)
- [[arch-01-decompose-review-service|ARCH-01 — Decompose `review_service.py`]] (Implemented)
- [[arch-02-decompose-candidate-mining|ARCH-02 — Decompose `candidate_mining.py`]] (Done)
- [[arch-06-create-security-architecture-documentation|ARCH-06 — Create Security Architecture Documentation]] (Planned)
- [[arch-07-create-production-deployment-documentation|ARCH-07 — Create Production Deployment Documentation]] (Planned)

---

## Release 20 — Architecture hardening

### Goal
Fix remaining hexagonal violations, improve code hygiene, add missing ADRs, close documentation gaps, and implement production security improvements.

### Scope
- Hexagonal architecture violation fixes
- Structured logging for critical paths
- Missing ADRs and documentation (ER diagram, monitoring, ADRs)
- Production authentication, dependency hygiene, and security patterns

### Items (in order)
- [ARCH-04 — Fix infra→application Dependency Violation](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/veterinary-medical-records/04-delivery/Backlog/arch-04-fix-infra-application-hex-violation.md) (Planned)
- [[arch-08-expose-shared-functions-publicly|ARCH-08 — Expose `_shared` Functions Publicly]] (Done)
- [[arch-15-declare-pydantic-in-requirements|ARCH-15 — Explicitly Declare pydantic in requirements.txt]] (Planned)
- [[arch-22-parameterize-pragma-table-info|ARCH-22 — Parameterize PRAGMA table_info Call]] (Planned)
- [[arch-24-replace-wildcard-re-export|ARCH-24 — Replace Wildcard Re-export with Explicit Imports]] (Planned)
- [[arch-05-add-structured-logging-critical-paths|ARCH-05 — Add Structured Logging to Critical Paths]] (Planned)
- [[arch-09-add-er-diagram-to-technical-design|ARCH-09 — Add ER Diagram to technical-design.md]] (Planned)
- [[arch-10-write-missing-adrs|ARCH-10 — Write Missing ADRs]] (Planned)
- [ARCH-16 — Create Re-accretion Prevention ADR](https://github.com/isilionisilme/veterinary-medical-records/blob/main/docs/projects/veterinary-medical-records/04-delivery/Backlog/arch-16-create-re-accretion-prevention-adr.md) (Planned)
- [[arch-11-add-monitoring-alerting-strategy-docs|ARCH-11 — Add Monitoring/Alerting Strategy Documentation]] (Planned)
- [[arch-13-implement-production-authentication|ARCH-13 — Implement Production Authentication]] (Planned)

---

## Release 21 — Architecture polish & operational maturity

### Goal
Complete remaining architecture improvements: capacity planning, content validation, frontend state management, runtime observability, operational runbooks, and configuration documentation.

### Scope
- Capacity planning and configuration reference documentation
- PDF upload content validation
- Frontend state management refactor
- Runtime metrics collection and rate limiting
- Operational runbooks

### Items (in order)
- [[arch-12-add-capacity-planning-documentation|ARCH-12 — Add Capacity Planning Documentation]] (Planned)
- [[arch-23-add-configuration-reference-docs|ARCH-23 — Add Configuration Reference Documentation]] (Planned)
- [[arch-14-add-content-validation-pdf-uploads|ARCH-14 — Add Content Validation for PDF Uploads]] (Planned)
- [[arch-17-simplify-extraction-observability|ARCH-17 — Simplify extraction_observability/ Subsystem]] (Planned)
- [[arch-19-create-operational-runbooks|ARCH-19 — Create Operational Runbooks]] (Planned)
- [[arch-18-extract-frontend-state-management|ARCH-18 — Extract Frontend State Management Layer]] (Planned)
- [[arch-20-add-metrics-collection-infrastructure|ARCH-20 — Add Metrics Collection Infrastructure]] (Planned)
- [[arch-21-add-rate-limiting-write-endpoints|ARCH-21 — Add Rate Limiting to Write Endpoints]] (Planned)

---

> For detailed User Story and Improvement specifications, see [[Backlog-README|Backlog Index]].
