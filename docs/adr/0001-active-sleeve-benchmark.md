---
status: accepted
---

# Active sleeve, net of costs, is the primary benchmark

The system is a hybrid portfolio (passive ETF core + active satellites). The ETF layer mechanically tracks the market and would track it whether or not the agentic machinery exists, so evaluating the whole portfolio against VTI conflates the active layer's contribution with the inert ETF core. We benchmark the **Active sleeve** (Stock layer + Gem layer) against its **Passive comparable** — the return the same dollars would have produced DCA'd into VTI — and judge **Net alpha** after subtracting infrastructure, LLM, and data-feed costs. Evaluation window is 24-month rolling.

If Net alpha is negative over a 24-month window, the system executes **Active sleeve retirement**: the 55% active allocation is folded into the ETF layer and the system continues as a 100% passive DCA. The chassis (scheduler, Slack control plane, audit trail, Policy Engine) is preserved so the project can be revived in a different market regime without rebuilding.

## Considered Options

- **A. Total portfolio vs. VTI.** Rejected — mixes the inert ETF core with the active layer; produces the same dollar number as the chosen rule but forces a more destructive decision (delete everything) on failure.
- **B. Sharpe vs. VTI.** Rejected as primary — adds volatility-adjustment complexity without changing the core question; kept implicitly because the Gem layer's volatility is bounded by hard caps in the Policy Engine.
- **C. Active sleeve net of costs.** Chosen.
- **D. No financial benchmark (learning-only).** Rejected as sole framing, but **adopted as a co-equal secondary axis**: success requires both positive Net alpha *and* demonstrable competence in agentic development patterns.

## Consequences

- Cost-bearing design decisions (paid data tiers, multi-agent pipelines, model upgrades) must justify themselves on Net alpha grounds when their learning value is comparable to a cheaper alternative.
- The Policy Engine must record per-cycle data and LLM costs in the audit trail so Net alpha is computable without estimation.
- Active sleeve retirement is a state transition the system must support — i.e. the rebalancing logic must be able to take a configuration flag and treat the active layers as ETF allocation, without code changes.
