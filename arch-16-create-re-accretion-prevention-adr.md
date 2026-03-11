# ARCH-16 — Create Re-accretion Prevention ADR

**Status:** Completed

**Type:** Architecture Improvement (architecture governance)

**Target release:** Release 20 — Architecture hardening

**Origin:** [[architecture-review-2026-03-09|Architecture Review 2026-03-09]] — Phase 3 (§5.3)

**Severity:** HIGH  
**Effort:** S (1-2h)

**Problem Statement**
Decomposed files tend to grow back into hotspots without documented governance thresholds.

**Action**
Document architectural decision: maximum file LOC (500), maximum function CC (20), enforcement via CI gates (ARCH-03). Record rationale based on observed regression pattern.

**Acceptance Criteria**
- ADR exists documenting complexity thresholds and enforcement strategy
- References the re-accretion pattern observed in the codebase
- Links to ARCH-03 CI gates as the enforcement mechanism

**Authoritative References**
- Tech: Regression evidence and hotspot rationale: [[architecture-review-2026-03-09|Architecture Review 2026-03-09]]
- Tech: Re-accretion governance policy: [[ADR-ARCH-0007-re-accretion-prevention-governance|ADR-ARCH-0007]]
- Tech: CI enforcement mechanism: [[ADR-ARCH-0005-complexity-gate-thresholds|ADR-ARCH-0005]]

**Dependencies**
- ARCH-03 (CI complexity gates) for enforcement reference.
