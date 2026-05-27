# Future Grilling Sessions

## Context

The project's design tree has been grilled to a stable state. Ten ADRs and a ~32-term `CONTEXT.md` cover project framing, portfolio model, agent pipeline, Policy Engine, control surface, deployment, bootstrap, and the structural-bet pipeline. The implementation plan is **Option D** (minimal PRD → iterate): Phase 1 covers the design-stable surface, Phase 2 needs the three sessions below.

**Run these sessions in parallel with Phase 1 coding, not sequentially before it.** Their outputs (ADRs 0011–0016) feed directly into the Phase 2 PRD. By the time implementation reaches the audit trail / data pipeline / testing layer, the design for those layers is already locked.

---

## Session 1 — Audit Trail + Persistence

**Goal:** lock the persistence layer's shape before audit trail writes become hard to migrate.

**Topics:**

- Event-sourced (every state change is an immutable event) vs. snapshot + append-only log vs. hybrid.
- SHA-256 hash chain structure — what fields each link includes, what gets hashed, how out-of-band operator edits are reconciled with the chain.
- Agent memory representation: JSONB blobs vs. typed columns vs. separate normalized tables. Trade-off is query convenience vs. schema evolution cost.
- Schema migration strategy on an append-only table — Alembic is in the tech stack, but how do you add columns to a chain whose hashes are already computed?
- Audit retention: forever, or a rolling window (IRS recommends 7 years)? S3 cold storage for tail data?
- The "Auditor renders no LLM numbers" invariant (ADR-0004) needs a persistence-side guarantee — the deterministic Slack message must be reproducible from the audit trail alone.

**Open questions surfaced in the main grilling:**

- ADR-0008 requires the Auditor to Python-render trailing-12-month turnover and wash-sale warnings from the audit trail. Schema must support these queries efficiently.
- ADR-0009's Bootstrap cycle has a `mode=bootstrap` flag set by the orchestrator — how is this persisted and verified at audit-replay time?
- `CLAUDE.md` mandates SHA-256 chaining. The hash function is named; the chain shape isn't.

**Likely ADRs:** 0011 (audit trail shape), 0012 (agent memory representation).

**Unblocks:** Phase 2 — Policy Engine logging, Auditor message generation, Risk Reviewer rationale persistence.

---

## Session 2 — Data Pipeline + Reconciliation

**Goal:** lock the failure semantics of data fetching and broker reconciliation before they become production incidents.

**Topics:**

- Cache invalidation cross-source: TTLs are pinned per source (`CONTEXT.md`), but what happens when FMP and EDGAR disagree on a fact (e.g. FMP revenue $1.2B vs. 10-Q revenue $1.1B)?
- Partial-fetch behavior: if FMP returns 8/10 requested tickers, does the cycle skip the missing 2, abort, or proceed with stale-cached data? What if the missing ticker is currently held?
- EDGAR rate-limit handling: their per-IP limit is conservative (~10 req/s). Queueing, retry, backoff strategy.
- Bootstrap-cycle data minimum: smallest viable cache state for cycle 1.
- Reconciliation job semantics: how does it resolve when Alpaca state diverges from system state (manual deposit, dividend reinvest, corporate action, UNCONFIRMED fills resolved out-of-band)? Idempotency on re-run.
- Order placement → fill poll → 5-min timeout → UNCONFIRMED logging — user-facing surface when a cycle has UNCONFIRMED orders pending into the next cycle.

**Open questions surfaced in the main grilling:**

- ADR-0010's defensibility score needs USPTO patent data — a new external source. Its failure semantics need to fit the same pattern as FMP/FRED/EDGAR.
- CB-001 (cash buffer) and CYC-003 (notional overcommit) both depend on `available_cash` being accurate at order-time — what if Alpaca's reported cash is stale?
- The Bootstrap ETF screener (ADR-0009) needs stable rankings on cold start — what's the minimum data state for that?

**Likely ADRs:** 0013 (cache + cross-source disagreement), 0014 (reconciliation behavior).

**Unblocks:** Phase 2 — live data fetchers, reconciliation job, live Alpaca integration.

---

## Session 3 — Testing + Observability

**Goal:** define what "tested" and "observable" mean for this system before code becomes the de facto spec.

**Topics:**

- Testing pyramid: unit (pure Python — metrics, screeners, Policy Engine rules), integration (data layer against recorded fixtures), cycle-replay (full cycle against frozen historical data), paper-money (live LLM, live Alpaca paper account, no real money).
- DRY_RUN simulation depth: does DRY_RUN exercise the Slack listener? Watchdog? Signed-URL endpoint? Or Python-only?
- Cycle determinism: given the same inputs (cached data + Langfuse-replayed LLM responses), can a cycle replay produce byte-identical output? If not, where does non-determinism live?
- Observability beyond Langfuse: process health, host metrics (CPU, disk, DB connections), alert routing (email is already the out-of-band channel; what about test-failure alerts in CI?).
- Pre-deployment merge gates: must local DRY_RUN pass? Must cycle replay match a known-good output?

**Open questions surfaced in the main grilling:**

- The watchdog and the monthly cycle scheduler (both `systemd`-managed per ADR-0007) are production-critical — how are they tested?
- ADR-0007 references a future `docs/runbook.md`. The runbook is part of operational testing — when is it authored?
- ADR-0008's reject-code families (`INSUFFICIENT_*`, `CYCLE_*`) need test coverage so every known failure routes to the right code.

**Likely ADRs:** 0015 (testing strategy), 0016 (operational observability).

**Unblocks:** Phase 3 — DRY_RUN → paper-money → live transition.

---

## Suggested Skills

For each session above:

- **`/grill-with-docs`** — same skill used for the main grilling rounds. Walks the design tree one decision at a time, updates `CONTEXT.md` inline as terms resolve, offers ADRs for hard-to-reverse decisions.

After each session produces its ADRs:

- **`/to-prd`** — when the design surface for Phase 2 is stable. Likely after Sessions 1 and 2; Session 3 (testing) can be written in parallel with implementation.
- **`/to-issues`** — to break the Phase 2 PRD into GitHub issues.

---

## Reference Material (Do Not Duplicate)

Existing decisions and definitions live in:

- `CLAUDE.md` — invariants and "do not do" list.
- `CONTEXT.md` — domain glossary, all Policy Engine thresholds, Bootstrap allocation, defensibility formula.
- `docs/system_design.md` — architecture, tech stack, deployment table.
- `docs/adr/0001-active-sleeve-benchmark.md`
- `docs/adr/0002-taxable-brokerage-account.md`
- `docs/adr/0003-sell-logic-taxonomy.md` (amended for FIFO via broker constraint)
- `docs/adr/0004-two-agent-pipeline.md`
- `docs/adr/0005-structural-bet-guardrails.md`
- `docs/adr/0006-control-surface-resilience.md`
- `docs/adr/0007-deployment-topology.md`
- `docs/adr/0008-policy-engine-shapes.md`
- `docs/adr/0009-bootstrap-cycle-behaviour.md`
- `docs/adr/0010-defensibility-score-formula.md`

---

## Settled — Do Not Re-Grill

- **Deployment**: t4g.small EC2 + self-hosted PostgreSQL + `systemd` + Caddy. Total ~$15–16/mo, firm ceiling $25/mo (ADR-0007).
- **Policy Engine thresholds**: CB-001 ($50 cash buffer), MIN-001 ($25 per-order), MAX-001 ($250 per-order), CYC-001 (15 orders/cycle), CYC-002 ($2 LLM/cycle), CYC-003 (1.1× available_cash), WS-001a (hard reject buy leg), WS-001b (warn-only sell leg).
- **Policy Engine shapes**: off-portfolio buffer, soft turnover (Auditor-surfaced only), distinct math/bug failure modes for CB-001 vs CYC-003 (ADR-0008).
- **Bootstrap cycle**: 7 GICS sectors (excl. Utilities, Real Estate, Materials, Cons. Staples), 50/50 ETF/Stock split, Python-driven pipeline with 7 narrow per-sector LLM calls, gem layer activates at month 3 (ADR-0009).
- **Tax-lot selection**: FIFO via Alpaca default — broker doesn't support specific-lot identification (ADR-0003).
- **Defensibility score**: weighted linear with per-dimension floor vetoes, weights 0.30/0.25/0.25/0.20 (ADR-0010).

These are stable. A future grilling session that re-opens any of them needs a strong reason (new constraint discovered during implementation, not "I want to reconsider").
