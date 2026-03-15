# Product Design — Document Interpretation & Layout Evolution

> **How to read this page**
>
> This document defines the **product meaning** — what the system does and why — without prescribing
> implementation or UI layout.
>
> | Part                      | Sections           | Focus                                                                             |
> | ------------------------- | ------------------ | --------------------------------------------------------------------------------- |
> | **Strategy & philosophy** | §1 – §4            | Product strategy, human-in-the-loop philosophy, confidence, structural signals.   |
> | **Conceptual model**      | §5                 | Product concepts, confidence meaning, gradual learning, and governance boundaries. |
> | **UX vision**             | §6                 | User roles, review flow, confidence visibility.                                   |
> | **Governance**            | §7 – §9            | Separation of responsibilities, learning principles, and the final product rule.  |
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

## High-level product approach

The product approach focuses on improving the interpretation of unstructured veterinary medical documents in a **safe,
incremental, and non-disruptive way**.

Instead of attempting full automation, the system:

- assists veterinarians during document review,
- makes uncertainty and confidence explicit,
- and passively captures corrections as signals for gradual improvement.

The key principle is to convert **inevitable human review work into cumulative system learning**, without changing how
veterinarians work or introducing operational risk.

---

## 1. Core Product Strategy

The system is designed to enable **incremental, human-in-the-loop automation** without disrupting existing veterinary
workflows.

The product assumes that:

- deterministic checks can eventually be automated safely,
- interpretative reasoning must remain **assistive**, never authoritative,
- high-stakes or irreversible decisions always require **explicit human action**.

The long-term goal is to convert **inevitable human corrections** into **cumulative system improvement**, without asking
users to change how they work, provide explicit feedback, or take responsibility for system behavior.

This strategy deliberately prioritizes:

- safety over speed,
- clarity over automation depth,
- evolvability over premature optimization.

---

## 2. Human-in-the-Loop Philosophy

Human involvement is not a fallback mechanism; it is a **first-class design choice**.

Product-level rules:

- The system may suggest, highlight, and assist.
- The system must never silently decide or override.
- All meaningful changes remain observable and auditable.
- Human judgment always has the final word.

Automation is introduced **incrementally**, and only where its behavior is well understood, explainable, and reversible.

---

## 3. Confidence Principles

Confidence is a **signal about interpretation stability**, not a decision or a truth claim.

Product guarantees:

- Confidence guides attention and prioritization; it never blocks decisions or actions.
- Confidence reflects consistency over time/context for similar interpretations.
- Confidence may decrease faster than it increases when new contradictory evidence appears.
- There are two distinct confidence concepts: **extraction confidence** (how certain the system is about one
  interpretation in one run) and **mapping confidence** (how stable a mapping appears across similar situations over
  time). They serve different purposes and must not be conflated.

---

## 4. Structural Signals, Critical Concepts & Governance

### Structural signals

Some human actions carry **system-level meaning** beyond a single document. A structural signal represents a **repeated, semantically similar correction** observed across multiple documents under comparable conditions.

Structural signals are accumulated over time, evaluated in aggregate, and never trigger automatic system changes.

When those signals indicate a potential need for intervention, they inform governance decisions for future behavior only. They never block veterinary workflows, never rewrite past interpretations, and never create hidden operational burden for clinicians.

### Critical concepts

Some concepts are inherently **high-risk or high-impact** if misinterpreted (e.g. patient identity, species, visit dates, monetary amounts). These are defined explicitly by product policy — never inferred dynamically — and may evolve only through deliberate human review.

Edits affecting critical concepts always apply locally and immediately, generate high-priority structural signals, and never block document review. Critical concepts introduce a stricter governance threshold: no automatic promotion to system-wide behavior, explicit human review required before any global effect, decisions affect future interpretations only.

### Non-reversible changes

Some system-level changes — such as altering the shared vocabulary, redefining how concepts map across documents, or reclassifying what counts as critical — are treated as **critical/non-reversible** because they reshape future interpretation semantics and are costly to undo. Veterinarian workflow never carries governance burden; stricter handling applies only to governance decisions.

---

## 5. Conceptual Model: From Document Interpretation to Shared Meaning

At product level, the goal is simple: turn one document's interpretation into something clinicians can review quickly
and the system can understand consistently over time.

- **Local Schema:** the structured interpretation for one document, including the extracted meaning and the context
  needed to review it.
- **Global Schema:** the shared vocabulary the product uses to present similar concepts consistently across documents.
- **Mapping:** the product-level relationship between a document-specific interpretation and that shared vocabulary.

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

### Confidence at product level

- **Extraction confidence** expresses how certain the system is about one interpretation in one run.
- **Mapping confidence** expresses how stable a mapping appears across similar situations over time.
- Neither measure represents medical truth; both are operational signals that help users understand where closer
  review may be needed.
- Confidence guides attention and prioritization, but it must never block veterinary work or replace judgment.

### Learning at product level

- Reviewed documents contribute to gradual improvement, so repeated human review work becomes long-term product value.
- The product should learn conservatively from repeated patterns, not overreact to isolated corrections.
- Review should stay lightweight for veterinarians; the system may learn from normal review activity without asking for
  extra feedback steps.
- Shared meaning may improve over time, but product-wide changes must remain controlled and auditable.

### Governance at product level

- Product-wide meaning evolves prospectively only; it must never silently rewrite past documents.
- High-risk concepts and high-impact consequences require explicit governance review before affecting broader behavior.
- Any change affecting money, coverage, or medical/legal interpretation must remain human-controlled.

### Visit interpretation in MVP

- A **visit** is one care episode identified primarily by its date, with optional admission/discharge dates and
  reason.
- Clinical concepts are **visit-scoped**: the product treats them as belonging to a specific care episode rather than
  to the record as a whole.
- The UI should reflect the structure provided by the interpretation, not invent its own visit grouping logic.
- MVP excludes cross-document deduplication and longitudinal visit tracking.
- Review completion is **document-level**: `Mark as reviewed` applies to the full document including all visits.

> **Specification-level detail** (canonical field inventory, learning mechanics, policy states, panel semantics,
> and historical schema reference) is preserved in [specs/product-design-full.md](product-design-full). Technical
> contracts and implementation mechanics remain in [technical-design.md](technical-design).

---

## 6. UX Vision

The UX is designed around two distinct user roles with **asymmetric, decoupled workflows**.

### Veterinarian — document review under time pressure

The veterinarian reviews medical documents as part of clinical and operational work. The UX optimizes for **scanning,
not reading**: reduce cognitive load, minimize context switching, make uncertainty explicit, and answer
_"What do I need to decide or fix now?"_ on every screen.

### Reviewer — system-level oversight

The reviewer operates at system level, overseeing global patterns and long-term consistency. They never resolve
individual documents and focus on trends, stability, and risk.

### Review flow

```mermaid
flowchart LR
    S1["1. View doc +<br>interpretation +<br>confidence"] --> S2["2. Attention guided<br>by confidence"]
    S2 --> S3["3. Edit/correct<br>locally"]
    S3 --> S4["4. Mark as<br>reviewed"]
    S4 -.->|"lightweight signal"| SYS["System<br>learning"]

    style S1 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style S2 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style S3 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style S4 fill:#2d333b,stroke:#6d5dfc,color:#e6edf3
    style SYS fill:#161b22,stroke:#30363d,color:#8b949e
```

The veterinarian sees the original document, structured interpretation, and confidence indicators together — never
split across screens. Low-confidence fields stand out visually; corrections apply immediately to the current
document. A single **Mark as reviewed** action completes review and can contribute to system learning without
adding extra workflow steps. No governance terminology is exposed in veterinarian UX.

### Confidence visibility

Confidence is shown as a **qualitative signal** (visual weight, emphasis) at a glance. Numeric detail is secondary,
accessible via tooltips. The rule: confidence guides _where to look first_, not _what to decide_.

> **Full UX contract** (rendering rules, label tables, tooltip breakdown, empty states, reviewer interaction model,
> sensitive changes policy) → [specs/ux-design.md](ux-design)
>
> **Visual design system** (CSS tokens, component primitives, accessibility rules) →
> [specs/design-system.md](design-system)

---

## 7. Separation of Responsibilities (Product-Level)

The product enforces a strict separation of responsibility:

- **Veterinarians** — resolve individual documents, correct and validate locally, never manage system behavior.
- **Reviewers** — oversee system-level meaning, review aggregated patterns, never participate in document workflows.

This separation is intentional, asymmetric, and non-negotiable. No user is responsible for both document resolution
and system governance within the same workflow.

---

## 8. Learning & Governance

This project is designed to keep veterinary workflows operational and safe while enabling deliberate, auditable
system-level evolution over time.

Any change that affects global behavior or schema meaning should be introduced via explicit governance and
corresponding product, UX, and technical design updates.

---

## 9. Final Product Rule

This document defines **what the system means and why**.

It does not define UI layout or interaction patterns, architectural or implementation details, or API/persistence
contracts.

If a decision cannot be justified using this document, UX Design, or Technical Design —
**stop and clarify before proceeding.**