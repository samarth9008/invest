---
status: accepted
---

# Bootstrap cycle: curated 7-sector seed, 50/50 ETF/Stock split, Python-driven pipeline

The Bootstrap cycle is the only cycle that runs against an empty portfolio. Every downstream rule — drift calculation, cash-flow rebalancing, the Analyst's phased prompts, the Risk Reviewer's adversarial framing — assumes prior positions exist. Without explicit Bootstrap design, the system either (a) cannot run cycle 1 at all, or (b) runs cycle 1 against the normal-cycle rules and produces incoherent output (sector tilts with no positions to tilt, drift signals against zero baselines, gem positions sized below MIN-001).

The three sub-decisions captured here lock day-1 portfolio shape, which is hard to reverse once executed (the system would have to liquidate positions to re-run Bootstrap differently).

## Decisions

### 1. Bootstrap sector list is GICS 11 minus four low-conviction sectors

The seven Bootstrap sectors are: Information Technology, Health Care, Financials, Consumer Discretionary, Communication Services, Industrials, Energy. Excluded: Utilities, Real Estate, Materials, Consumer Staples.

Excluded sectors are not blocked from the universe — the Analyst may propose them in any subsequent cycle. They are only absent from the Bootstrap *default seed*. Excluding them avoids forcing a one-time $90 seed into a sector the system would otherwise never add to, which becomes dead capital under the buy-only-for-rebalancing rule.

Seven sectors fits the Stock layer's target of 8–12 positions with headroom for the Analyst to add a second name in a high-conviction sector. Eleven sectors would saturate the lower bound on day one and remove that flexibility.

### 2. Cycle 1 allocates 50% ETF + 50% Stock; gem layer activates at month 3

The 45/45/10 target is mathematically awkward at $1k portfolio size. A 10% gem layer is $100, which (a) is one position at 10% of portfolio — exactly the *layer* cap, not a single-position size, and (b) a single $30 gem position respecting the 3% single-gem cap fails MIN-001's $25 floor by a narrow margin.

The chosen shape: $500 to two ETFs (top of the ETF screener), $500 split across the seven Bootstrap sectors at ~$71 each, gem layer skipped. Day-2 portfolio is 50/50/0 against 45/45/10 targets, and cycle 2 uses normal cash-flow rebalancing to close the gap.

Month 3 is the gem-layer activation gate: at ~$3,000 portfolio scale, a 3%-single-gem position is $90 — comfortably above MIN-001 and large enough to be materially-sized rather than symbolic.

### 3. Bootstrap pipeline is Python-driven with narrow per-sector LLM calls, not a phased Analyst run

A normal cycle's Analyst runs phased prompts (macro → sector stance → ETF confirmation → stock conviction → gem narrative). On Bootstrap, every assumption these phases rest on is invalid: there are no positions to evaluate conviction on, no allocation to tilt at the macro level, no drift to act against, and no gem layer to scout for.

Bootstrap collapses to:

1. **Python**: ETF screener returns top 2 ETFs by quality score; two $250 buys queued.
2. **LLM × 7**: one narrow per-sector prompt — "highest-quality large-cap seed in {sector}, return ticker + 1-line rationale." No phase chaining, no macro context, no drift inputs.
3. **Risk Reviewer**: runs with `bootstrap=true` context flag so its adversarial framing reflects "this is a default-quality seed, not a high-conviction add."
4. **Auditor**: renders a `BOOTSTRAP CYCLE` banner so the human-in-the-loop sees the cycle is structurally different from the monthly default.
5. **Policy Engine**: standard rules apply. MIN-001 (per-order minimum) is exempted via a `mode=bootstrap` flag set by the orchestrator; MAX-001, CB-001, CYC-001/002/003, and WS-001 apply unchanged.

LLM cost is ~$0.15 (7 narrow prompts + Risk Reviewer), well under CYC-002's $2 ceiling.

## Considered Options

- **Full GICS 11 sector seed.** Rejected — forces $90 seeds into low-conviction sectors (Utilities, Real Estate, Materials, Cons. Staples) that the Analyst would never voluntarily add to. Dead capital under cash-flow-only rebalancing.
- **Hand-picked thematic sector list (e.g. AI infra, biotech, energy transition).** Rejected — pre-commits the system to a thematic lens that may rotate; GICS-based selection is theme-neutral and re-derivable.
- **Strict 45/45/10 allocation on cycle 1.** Rejected — at $1k portfolio size, a 10% gem layer is mathematically degenerate (one position at 10% violates the layer cap shape; three $30 gems each fail MIN-001).
- **Equal-weight across 7 Bootstrap sectors only (skip ETF and Gem layers on cycle 1).** Rejected — produces 100% Stock layer day-2, requiring violent cash-flow rebalancing in cycle 2 to add ETF coverage.
- **Same phased Analyst prompts, with empty-state inputs.** Rejected — LLM behaviour on empty-state inputs is unpredictable across model versions; the prompts would need to be authored against the empty case anyway, at which point they are no longer the same prompts.
- **Fully separate Bootstrap prompt set in Langfuse.** Rejected — doubles prompt maintenance overhead for a single one-time event. The Python-driven shape with narrow per-sector calls achieves the same goal with less surface area.

## Consequences

- Bootstrap is a fundamentally different cycle shape from the steady-state monthly cycle. The orchestrator must branch at the top level (`if portfolio_is_empty: run_bootstrap() else: run_normal_cycle()`), not patch the normal cycle with empty-state branches inside each phase.
- The ETF screener must produce a deterministic ordering by quality score, since Bootstrap takes "top 2" without LLM mediation. The screener's scoring is already Python-only per the project's core invariant, but the ranking must be stable across runs given the same inputs.
- The seven per-sector LLM calls run sequentially or in parallel — design choice for the implementation phase; conceptually they're independent. Parallel reduces wall-clock cycle time but increases peak LLM concurrency. Either is compatible with this ADR.
- The `mode=bootstrap` flag must be set by the orchestrator, not derivable from order content. Otherwise a malformed normal cycle could impersonate Bootstrap to bypass MIN-001.
- Gem layer's first activation in month 3 means the structural-bet repeat-appearance rule (ADR-0005) can begin tracking nominations from month 1 — the Analyst can nominate structural candidates earlier than they can be funded, and the two-consecutive-cycle requirement runs in parallel with the gem-layer activation gate.
- Drift calculations in cycles 2–3 must handle "target layer weight > 0% but layer is intentionally empty" as a known state, not as a drift to close immediately. Otherwise cycle 2 would mass-allocate to the gem layer before scale supports material gem positions.
- This ADR fixes the *day-1 shape*, not the day-1 *names*. Which specific ETFs and which specific stock seeds Bootstrap picks remain LLM/Python outputs, re-derivable on each Bootstrap run.
