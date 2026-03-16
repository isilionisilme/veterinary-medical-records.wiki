# Document Interpretation & Layout Evolution

> **How to read this page**
>
> This document defines the **product meaning** — what the system does and why — without prescribing
> implementation or UI layout.
>
> | Part                        | Sections | Focus                                                              |
> | --------------------------- | -------- | ------------------------------------------------------------------ |
> | **Problem & goal**          | §1 – §3  | What problem we solve, for whom, and what success looks like.      |
> | **Product principles**      | §4       | The rules that govern our product decisions.                 |
> | **Veterinarian experience** | §5       | Step-by-step review workflow from the user's perspective.          |
> | **Product specification**   | §6       | Confidence, conceptual model, learning & governance (overview).   |
> | **Deployment strategy**     | §7       | Shadow mode, progressive automation, zero-friction introduction.  |
> | **Observability**           | §8       | Degradation detection, guardrails, the learning test.             |
>
> **Authority boundaries:**
> - UX interaction contract → [specs/ux-design.md](ux-design)
> - Visual design system → [specs/Design-System.md](Design-System)
> - Architecture, persistence, and API contracts → [technical-design.md](technical-design)
> - Implementation scope and sequencing → [implementation-plan.md](implementation-plan)
> - Full product specification → [specs/product-design-full.md](product-design-full)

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
> [specs/Design-System.md](Design-System)

---

## 6. Confidence, Conceptual Model & Learning

This section introduces the key product concepts that govern how the system interprets documents, builds
shared meaning, and improves over time. The [full product specification](product-design-full) is the
single source of truth for all normative detail.

### Confidence

Confidence is a **signal about interpretation stability**, not a decision or a truth claim. It guides
where veterinarians look first and translates to graduated system behavior — from local-only suggestions
to operational defaults — as evidence accumulates. Confidence may decrease faster than it increases when
new contradictory evidence appears.

### Conceptual model

Individual document interpretations (Local Schema) connect to a shared product vocabulary (Global Schema)
through context-aware mappings. A **visit** is one care episode within a document, scoped by date.
The UI reflects the structure provided by the interpretation — it does not invent its own grouping logic.

### Learning and governance

The system learns conservatively from repeated patterns across reviewed documents, never from isolated
corrections. Governance follows a two-tier model:

- **Self-promoting changes** — reversible mappings, synonyms, and ranking adjustments that do not alter
  the meaning of past data. These adjust system defaults automatically when evidence accumulates.
- **Mandatory-review changes** — new Global Schema fields, critical concept reclassifications, and any
  change that affects financial, medical, or legal semantics. These always require explicit reviewer
  approval regardless of confidence.

All system-level changes are prospective — past documents are never rewritten. Veterinarians resolve
individual documents; reviewers oversee system-level meaning. No user carries both responsibilities.

> **Full specification** — confidence semantics, `mapping_id`, policy states, calibration rules,
> governance safeguards, canonical field list, and panel semantics →
> [specs/product-design-full.md](product-design-full)
>
> **Technical contracts** — persistence, API, and implementation mechanics →
> [technical-design.md](technical-design)

---

## 7. Deployment Strategy

The system can be introduced with **zero friction** because it is designed to operate in progressive stages:

| Stage | What happens | Risk |
|-------|-------------|------|
| **Shadow mode** | System runs in parallel alongside existing workflows. It observes, extracts, and scores — but makes no decisions and changes nothing. Veterinarians are unaware of it. | None — no user-facing impact. |
| **Passive learning** | Human work (corrections, acceptances, overrides) is captured as structured evidence. The system builds a contextual dataset — real documents, real clinics, real countries — without interfering. | None — observation only. |
| **Assisted suggestions** | The system begins surfacing suggestions to veterinarians: "In documents like this, this field is accepted 98% of the time." Veterinarians accept or correct; the system learns from the pattern. | Low — suggestions are advisory, never binding. |
| **Progressive automation** | Fields and mappings with sustained high confidence and stable guardrails are promoted to automatic. Automation expands only where evidence supports it. | Controlled — guardrails gate every promotion. |

Each stage transition is a deliberate organizational decision, not a system threshold. The modular monolith already preserves the module boundaries needed for this evolution (see [Target architecture](architecture)).

**Key insight:** the veterinarian's work is not wasted effort — it is the system's primary input. Every correction, acceptance, and override becomes structured evidence that improves future accuracy. The system learns because each cycle requires less human intervention to maintain the same quality level.

---

## 8. Observability & Degradation Prevention

A learning system must prove it is improving — and detect when it is not — before problems reach users.

### What the system monitors

| Signal | What it detects | Response |
|--------|----------------|----------|
| **Override rate** per field/context | Veterinarians rejecting automatic suggestions at increasing rates | Confidence decreases; field routed back to human review |
| **Confidence vs. acceptance divergence** | System believes it is right, but humans disagree | Recalibration triggered; may indicate extractor drift or new document patterns |
| **Review time trends** | Veterinarians spending more time reviewing — a leading indicator of trust erosion | Surfaces before errors become visible; triggers investigation |
| **Distribution drift** | New document types, languages, layouts, or field combinations not seen during learning | Cases flagged as out-of-distribution; never auto-promoted |

### Design principle

The system **must also record when it does not know.** Low-confidence cases, escalations, and ambiguous
classifications are the most valuable signals — they define where to invest effort next.

### The learning test

The system is learning if:

> Automation coverage increases **while** override rate, review time, and escalation rate remain stable or improve.

If automation rises but guardrails degrade, the system is not learning — it is drifting. The response is always
to retract automation scope, never to suppress the signal.

---

## 9. Final Rule

This document defines **product meaning**. It does not prescribe implementation, UI layout, or technical
contracts. Normative detail for confidence, conceptual model, learning mechanics, and governance lives in
the [full product specification](product-design-full).


