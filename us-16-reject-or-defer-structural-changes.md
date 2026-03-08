# US-16 — Reject or defer structural changes

**User Story**
As a reviewer, I want to reject or defer structural changes so that unsafe or low-quality candidates do not become part of the canonical schema.

**Acceptance Criteria**
- I can reject a candidate.
- I can defer a candidate.
- Decisions are auditable and append-only.
- Decisions do not affect veterinarian workflows.

**Scope Clarification**
- Rejection/deferral does not delete candidate history.

**Authoritative References**
- Tech: Governance decision log: [[technical-design|`docs/projects/veterinary-medical-records/02-tech/technical-design.md`]] Appendix B2.9
- Tech: Governance endpoints: [[technical-design|`docs/projects/veterinary-medical-records/02-tech/technical-design.md`]] Appendix B3
- Tech: Governance invariants: [[technical-design|`docs/projects/veterinary-medical-records/02-tech/technical-design.md`]] Appendix A7

**Test Expectations**
- Decisions append to the audit trail and update candidate status consistently.

**Definition of Done (DoD)**
- Acceptance criteria satisfied.
- Unit + integration tests per [[technical-design|docs/projects/veterinary-medical-records/02-tech/technical-design.md]] Appendix B7.
- When the story includes user-facing UI, interaction, accessibility, or copy changes, consult only the relevant sections of [[ux-guidelines|docs/shared/01-product/ux-guidelines.md]] and [[ux-design|docs/projects/veterinary-medical-records/01-product/ux-design.md]].
- When the story introduces or updates user-visible copy/branding, consult only the relevant sections of [[brand-guidelines|docs/shared/01-product/brand-guidelines.md]].

---
