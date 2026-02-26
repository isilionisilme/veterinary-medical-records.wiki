# Plan: Iteration 9 — E2E testing + evaluator experience polish

> **Operational rules:** See [[Project-implementation-EXECUTION-RULES|EXECUTION_RULES.md]] for agent execution protocol, SCOPE BOUNDARY template, commit conventions, and handoff messages.

**Rama:** `improvement/iteration-9-e2e`
**PR:** TBD (single PR → `main`)
**Prerequisito:** Playwright installed by Codex (setup on `improvement/playwright` branch, merged before this iteration starts).

## Context

Post-merge Iteration 8: all files >500 LOC are modularized, backend coverage 90%, frontend 85%. The most impactful gap is the total absence of E2E tests — every iteration has broken something visible (PdfViewer 3 times, toolbar, blob URLs) that unit tests don't detect. An evaluator seeing E2E in CI gains immediate confidence.

**Entry metrics:** 372 backend tests (90%), 263 frontend tests (85%), 0 lint, 8 CI jobs green.

---

## Estado de ejecución — update on completion of each step

> **Protocolo "Continúa":** open a new chat, select the correct agent, attach this file and write `Continúa`. The agent reads the state, executes the next step, and stops on completion.

**Automation legend:**
- 🔄 **auto-chain** — Codex executes alone; you review the result *afterwards*.
- 🚧 **hard-gate** — Requires your decision before continuing. Do not skip.

### Fase 15 — Iteration 9 (E2E testing + evaluator experience polish)

- [ ] F15-A 🔄 — Playwright config tuning: verify config, add CI job, add `data-testid` attributes to key components (Codex)
- [ ] F15-B 🔄 — E2E: upload flow — navigate → upload PDF → verify processing starts → wait for completion (Codex)
- [ ] F15-C 🔄 — E2E: review flow — select document → verify PDF renders with toolbar → verify structured data panel loads (Codex)
- [ ] F15-D 🔄 — E2E: edit flow — edit a field → confirm edit → verify persistence (reload page) (Codex)
- [ ] F15-E 🔄 — E2E: mark reviewed — toggle reviewed status → verify banner/state change (Codex)
- [ ] F15-F 🚧 — DELIVERY_SUMMARY.md refresh: update metrics for Iter 7-8, add E2E evidence (Claude)
- [ ] F15-G 🚧 — TECHNICAL_DESIGN.md §14 refresh: verify/update Known Limitations post-Iter 8 (Claude)
- [ ] F15-H 🚧 — README E2E section: add instructions to run E2E tests + CI badge (Claude)
- [ ] F15-I 🔄 — cli.py tests: coverage 0% → 80%+ (Codex)
- [ ] F15-J 🔄 — Docker healthcheck: nginx serves `/index.html` (not just TCP) (Codex)
- [ ] F15-K 🚧 — FUTURE_IMPROVEMENTS refresh + smoke test + merge → main (Claude)

---

## Cola de prompts

> Pre-written prompts for semi-unattended execution. Codex reads these directly.

_To be populated by Claude at iteration start._

---

## Prompt activo

### Paso objetivo
_Vacío._

### Prompt
_Vacío._
