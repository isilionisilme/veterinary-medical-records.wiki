# Product Design — Document Interpretation & Layout Evolution

> **How to read this page**
>
> This document defines the **product meaning** — what the system does and why — without prescribing
> implementation or UI layout.
>
> | Part                        | Sections | Focus                                                              |
> | --------------------------- | -------- | ------------------------------------------------------------------ |
> | **Problem & goal**          | §1 – §3  | What problem we solve, for whom, and what success looks like.      |
> | **Product principles**      | §4       | The four rules that govern every product decision.                 |
> | **Veterinarian experience** | §5       | Step-by-step review workflow from the user's perspective.          |
> | **Confidence**              | §6       | What confidence means as a product signal.                        |
> | **Conceptual model**        | §7       | Local/Global Schema and how meaning becomes shared.               |
> | **Learning & governance**   | §8       | Structural signals, non-reversibility, safety boundaries.         |
> | **Final rule**              | §9       | The document's authority boundary.                                |
>
> **Authority boundaries:**
> - UX interaction contract (full detail) → [specs/ux-design.md](ux-design)
> - Visual design system → [specs/design-system.md](design-system)
> - Architecture, persistence, and API contracts → [technical-design.md](technical-design)
> - Implementation scope and sequencing → [implementation-plan.md](implementation-plan)
> - Full product specification (all detail preserved) → [specs/product-design-full.md](product-design-full)
>
> **Document scope** — This summary is the starting point for team and
> stakeholder alignment. The [full specification](product-design-full) is the
> single source of truth; if the two documents diverge, the full version prevails.

---

## 1. Problem

Veterinary clinics process medical documents — invoices, lab reports, referral letters — as part of daily clinical
and operational work. These documents are unstructured, inconsistent across sources, and must be reviewed under time
pressure.

Today that review is entirely manual: the veterinarian reads each document, mentally extracts the relevant
information, and decides what matters. This is repetitive, error-prone, and impossible to scale.

The opportunity is to **assist that review process** so that it becomes faster, more consistent, and progressively
smarter — without changing how veterinarians work or asking them to take responsibility for system behavior.

### Users

- **Veterinarian** (primary user): reviews uploaded medical records, inspects extracted and structured data, corrects
  errors, and makes final decisions with full traceability.
- **Reviewer** (future role): oversees system-level patterns and consistency across documents and clinics. Never
  participates in individual document review.

Out of scope for MVP: pet owners, external clinics, administrative staff.

---

## 2. Product Goal

Reduce the cognitive and mechanical load on veterinarians while transforming unavoidable corrections into structured
signals that allow the system to improve incrementally and safely over time.

Success is not defined by full automation, but by:

- **faster reviews** — less time per document,
- **fewer repetitive actions** — the system handles what it can,
- **higher confidence in system outputs** — veterinarians can trust more and check less,
- **a clear path toward scalable automation** — every review cycle makes the system better.

---

## 3. Design Premise

The system does not learn medical semantics. **The system learns operational consistency.**

Individual veterinary actions are contextual and potentially noisy. Value emerges only when similar corrections
repeat under similar conditions. The system improves based on patterns, stability, and accumulated evidence — not
on single decisions.

The veterinarian:

- does not give explicit feedback,
- does not train the system,
- does not change how they work.

They simply do their normal job — review, correct, confirm. The system **observes passively** and converts that
work into learning signals. This means zero friction, zero additional cost, and zero operational risk for the
clinician.

---

## 4. Product Principles

### 4.1 Assistance before automation

The system assists interpretation but never replaces medical judgment. Automation is considered only once sufficient
evidence of stability exists, and only where behavior is well understood, explainable, and reversible.

### 4.2 Visibility over magic

The system must clearly show what it understands, what it is unsure about, and where human input is needed.
Uncertainty is made explicit, never hidden. All meaningful changes remain observable and auditable.

### 4.3 Zero-friction correction

Veterinarians must be able to correct the system immediately, without approval workflows or additional steps. Speed
is critical. The system's learning needs must never slow down clinical work.

### 4.4 Controlled learning

Corrections can influence future behavior, but never silently. Structural changes are proposed, not automatically
applied. The system reacts quickly to instability and cautiously to apparent correctness.

This strategy deliberately prioritizes safety over speed, clarity over automation depth, and evolvability over
premature optimization.

---

## 5. Veterinarian Experience (MVP)

This section describes the review workflow from the veterinarian's perspective — what they see and do at each step,
and why the product is designed that way.

### Step 1 — Upload & processing visibility

The veterinarian uploads a PDF medical document. The system immediately provides a clear processing state and
visibility into whether the document is ready for review. This removes uncertainty and waiting.

### Step 2 — Interpretation presented for review

The system presents three things together, never split across screens:

- the **original document**,
- the **extracted raw text**,
- and a **structured medical record** — the system's current interpretation, not ground truth.

### Step 3 — Confidence-guided attention

Each structured field includes a confidence indicator. This allows the veterinarian to focus attention where it
matters, trust high-confidence data, and quickly spot likely errors. Confidence never blocks or forces decisions;
it only guides where to look first.

### Step 4 — Immediate correction

The veterinarian can edit incorrect values, reassign information to a different field, or identify information that
does not fit the existing structure. Corrections apply instantly to the current case, so work continues without
interruption. The veterinarian is never slowed down by the system's learning needs.

### Step 5 — Completion and implicit learning

A single **Mark as reviewed** action completes the review. Behind the scenes, the system records any corrections as
signals for future improvement — but from the veterinarian's perspective, nothing extra happens. No approval step,
no explicit feedback, no responsibility for system-wide decisions.

```mermaid
flowchart LR
    S1["1. Upload doc"] --> S2["2. Review interpretation<br>+ confidence"]
    S2 --> S3["3. Correct locally"]
    S3 --> S4["4. Mark as reviewed"]
    S4 -.->|"lightweight signal"| SYS["System<br>learning"]

    style S1 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style S2 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style S3 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style S4 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style SYS fill:#161b22,stroke:#30363d,color:#8b949e
```

### Confidence visibility

Confidence is shown as a **qualitative signal** (visual weight, emphasis) at a glance. Numeric detail is secondary,
accessible via tooltips. The rule: confidence guides _where to look first_, not _what to decide_.

> **Full UX contract** (rendering rules, label tables, tooltip breakdown, empty states, reviewer interaction model,
> sensitive changes policy) → [specs/ux-design.md](ux-design)
>
> **Visual design system** (CSS tokens, component primitives, accessibility rules) →
> [specs/design-system.md](design-system)

---

## 6. Confidence as a Product Signal

Confidence is a **signal about interpretation stability**, not a decision or a truth claim.

- Confidence guides attention and prioritization; it never blocks decisions or actions.
- Confidence reflects **consistency across similar contexts over time** — not how frequently a value appears. A field
  that is chosen often but contradicted regularly should not be considered stable.
- Confidence may decrease faster than it increases when new contradictory evidence appears.
- A single correction is treated as a **weak signal**, not as ground truth. Confidence should never overreact to
  isolated events, small user groups, or short periods of activity.
- There are two distinct confidence concepts: **extraction confidence** (how certain the system is about one
  interpretation in one run) and **mapping confidence** (how stable a mapping appears across similar situations over
  time). They serve different purposes and must not be conflated.
- Confidence does not belong to a field in the abstract. It is assigned to a **mapping observed in context** —
  where context may include document type, language, country, clinic, or other relevant signals. The same field
  may carry different confidence in different contexts.
- All confidence-based effects are soft, gradual, and fully reversible. If patterns change or are invalidated,
  confidence adjusts accordingly and recommendations disappear — without rewriting past decisions.

---

## 7. Conceptual Model: From Document Interpretation to Shared Meaning

At product level, the goal is simple: turn one document's interpretation into something clinicians can review quickly
and the system can understand consistently over time.

- **Field:** a semantic unit of information (e.g. diagnosis, medication name, invoice total). A field may exist
  in the Local Schema (detected in one document), in the Global Schema (standardized), or in both.
- **Local Schema:** the structured interpretation for one document — the set of fields detected in that specific
  run, with their values, evidence, and confidence.
- **Global Schema:** the shared vocabulary the product uses to present similar concepts consistently across
  documents. On day one, the team defines an initial Global Schema (v0) with a baseline set of standardized
  fields. Over time, accumulated evidence and governance decisions may incorporate new fields or retire existing
  ones — but every change to the Global Schema follows governance rules, never emerges automatically.
- **Mapping:** the contextual relationship between a field detected in a document and a standardized field in the
  shared vocabulary. The context may include language, document type, clinic, country, or other relevant signals.
  Mapping is what allows the system to generalize safely across documents and contexts.

This section explains the meaning of the model, not its storage shape, API contract, or learning mechanics.

```mermaid
flowchart LR
    subgraph "Per document/run"
        LS["Local Schema<br>document interpretation"]
    end
    subgraph "System-wide"
        GS["Global Schema<br>shared product vocabulary"]
    end

    LS -- "mapping" --> GS

    VET["Veterinarian<br>review and corrections"] -.->|"learning signal"| CAL["Gradual product<br>learning"]
    CAL -.->|"improves consistency<br>over time"| GS

    style LS fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style GS fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style VET fill:#2d333b,stroke:#30363d,color:#e6edf3
    style CAL fill:#2d333b,stroke:#30363d,color:#e6edf3
```

### Visit interpretation in MVP

- A **visit** is one care episode identified primarily by its date, with optional admission/discharge dates and
  reason.
- Clinical concepts are **visit-scoped**: the product treats them as belonging to a specific care episode rather than
  to the record as a whole.
- The UI should reflect the structure provided by the interpretation, not invent its own visit grouping logic.
- MVP excludes cross-document deduplication and longitudinal visit tracking.
- Review completion is **document-level**: **Mark as reviewed** applies to the full document including all visits.

> **Specification-level detail** (canonical field inventory, learning mechanics, policy states, panel semantics,
> and historical schema reference) is preserved in [specs/product-design-full.md](product-design-full). Technical
> contracts and implementation mechanics remain in [technical-design.md](technical-design).

---

## 8. Learning, Governance & Safety

### How the system learns

- Reviewed documents contribute to gradual improvement, so repeated human review work becomes long-term product value.
- The product learns conservatively from repeated patterns, not from isolated corrections.
- Review stays lightweight for veterinarians; the system learns from normal review activity without asking for extra
  feedback steps.
- Shared meaning may improve over time, but product-wide changes must remain controlled and auditable.

### Progressive impact

Confidence translates to system behavior in graduated steps:

- **Low confidence** — effect is local only. The system presents its interpretation but makes no recommendations
  beyond the current document.
- **Medium confidence** — the system may offer non-binding recommendations for similar future documents, clearly
  marked as suggestions.
- **High confidence** — the mapping becomes an operational default for new documents in similar contexts, while
  remaining fully traceable and reversible.

### Structural signals

Some human actions carry **system-level meaning** beyond a single document. A structural signal represents a
**repeated, semantically similar correction** observed across multiple documents under comparable conditions.

Structural signals are accumulated over time, evaluated in aggregate, and never trigger automatic system changes.
When those signals indicate a potential need for intervention, they inform governance decisions for future behavior
only. They never block veterinary workflows, never rewrite past interpretations, and never create hidden operational
burden for clinicians.

### Non-reversible changes

Not all structural changes are equal. Some are considered **non-reversible** — not because they cannot be undone
technically, but because reverting them safely would mean re-evaluating past decisions, reinterpreting historical
data, or accepting legal and operational risk.

A change is non-reversible when:

- it can influence downstream decisions once introduced,
- it can be stored and reused across historical records,
- or it changes the semantic meaning of data already processed.

In other words: **a change is non-reversible if its presence could have altered a past decision.** This definition
is intentionally conservative. Non-reversible changes must never be auto-promoted, regardless of confidence
thresholds, and always require explicit review.

### Categories of non-reversible change

**Critical concepts** — fields or entities that can affect coverage or eligibility decisions, have direct economic
implications, or carry medical or legal meaning on their own (e.g. pre-existing condition, confirmed diagnosis,
emergency procedure, experimental treatment, covered amount, reimbursable cost). Once such a concept exists, it may
be used in claim decisions, persisted in historical records, or interpreted by other systems. If later reverted,
past decisions may no longer be valid and historical data may change meaning. Critical concepts are defined
explicitly by product policy — never inferred dynamically — and cannot emerge automatically from observed
corrections. Edits affecting critical concepts always apply locally and immediately, generate high-priority
structural signals, and never block document review.

**Business rules** — any logic that affects claim eligibility, coverage determination, prioritization,
classification, or downstream processing flows (e.g. fast-tracking emergency procedures, applying partner
reimbursement models, requiring additional review above a threshold). Business rules produce side effects —
approvals, financial calculations, customer communications, operational actions. Even if a rule is later reverted,
its effects have already occurred. Reversing them safely would require auditing past decisions, recalculating
outcomes, and potentially correcting customer-facing results.

**Economic decisions** — determining which amounts are reimbursable, defining the base for financial calculation,
or assigning monetary meaning to extracted values. Once money has been calculated, communicated, or paid, there is
no safe automatic undo. Any change that can influence financial outcomes is non-reversible.

**Medical interpretation** — distinguishing diagnosis from symptoms, classifying treatments or procedures, or
inferring clinical severity. These interpretations may influence medical judgment, claim acceptance, and legal
accountability. Because of their sensitivity and downstream impact, medical interpretations are never auto-promoted.

### Design constraint

Only changes that:

- do not alter the meaning of data,
- do not affect economic or medical decisions,
- and do not invalidate historical interpretation

may be promoted automatically based on confidence. All other changes require human review.

Examples of changes that **can** self-promote when confidence is sufficient: mappings between existing fields,
aliases and synonyms, and soft reorganizations with no downstream impact. These are inherently reversible and
do not alter the semantic meaning of past data.

**Summary principle:** if a change can affect money, coverage, or medical interpretation, it cannot self-promote.
This ensures the system improves safely, without trading scalability for irreversible risk.

### Governance boundaries

- Product-wide meaning evolves prospectively only; it must never silently rewrite past documents.
- Veterinarian workflow never carries governance burden; stricter handling applies only to governance decisions.

### Safety in MVP

Structural changes identified during review are not applied globally in the MVP. Instead, they are stored as
explicit, reviewable signals and reserved for a future operator workflow. This ensures veterinarians are empowered
but not burdened, and the system evolves safely and consistently.

### Separation of responsibilities

- **Veterinarians** — resolve individual documents, correct and validate locally, never manage system behavior.
- **Reviewers** — oversee system-level meaning, review aggregated patterns, never participate in document workflows.

This separation is intentional, asymmetric, and non-negotiable. No user is responsible for both document resolution
and system governance within the same workflow.

### Reviewer workflow (illustrative example)

The reviewer does not inspect individual corrections. They review **aggregated candidates** — mappings or evolution
proposals grouped by pattern and context, backed by accumulated evidence.

Example: across a large number of Spanish-language invoices from a specific clinic, veterinarians consistently
correct a recurring extracted value so that it maps to a standardized financial field. The system aggregates
these corrections, calculates consistency, and presents the pattern as a candidate — including representative
examples, consistency metrics, and an impact classification (in this case: financial, therefore **critical**).
Because the impact is critical, the system does not auto-promote. The reviewer evaluates the evidence and decides:
approve, reject, or adjust. That decision updates the Global Schema prospectively — past documents are never
rewritten.


