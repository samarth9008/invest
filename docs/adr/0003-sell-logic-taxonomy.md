---
status: accepted
---

# Sell logic is permitted, but only via three named triggers

The original framing ("no sell orders, only cash-flow rebalancing") prevented drift-correction churn but left the system unable to (a) exit a dead thesis, (b) enforce hard ceilings against price appreciation, or (c) execute Active sleeve retirement (ADR-0001). A buy-only system cannot enforce its own caps once a position runs, and half of the Policy Engine's tax rules (wash sale, hold periods, round-trip) presume sells will happen — an internal contradiction once we committed to a taxable brokerage account (ADR-0002).

Selling is therefore permitted, but only through three named, audited paths:

1. **Thesis-death sell** — agent-proposed full exit, human-approved in Slack. Capped at 2 per rolling quarter as a ceiling, not a target. Eligibility-failure exits (delisting, acquisition, enforcement action) are exempt from the cap.
2. **Ceiling-breach trim** — deterministic partial sell when a position exceeds its hard cap by more than the threshold (gem 3%→4%, stock 5%→6%). No LLM involvement. Tax-lot selection follows Alpaca's default (Compressed FIFO) — the broker's API does not support specific-lot identification as of 2026. HIFO is preferred in principle (defers gains and converts short-term to long-term over time) but is not implementable without broker support; the realised-gains differential is bounded at ~$100/yr on this system's scale and accepted as friction.
3. **Active sleeve retirement** — one-time bulk liquidation of the 55% active allocation when ADR-0001's Net alpha kill criterion fires. Spread across cycles to avoid a single-day tax bomb.

Explicitly excluded: stop-losses (intraday active trading), discretionary drift trimming (handled by cash-flow rebalancing), and tax-loss harvesting (out of scope for v1; not precluded later).

## Consequences

- The Policy Engine gains rules for the 2-per-quarter thesis-death cap and the ceiling-breach trim thresholds. Tax-lot selection is delegated to Alpaca's default (FIFO) — no Policy Engine rule needed. If the system migrates to a broker that supports specific-lot identification, HIFO can be reinstated via a superseding ADR.
- Risk Review gains a new responsibility: it may propose `EXIT_POSITION` actions with rationale, in addition to per-order risk verdicts.
- The audit trail must record the trigger type for every sell so 1099-B reconciliation can attribute gains to the right reason.
- Tax-loss harvesting is reserved as a future fourth trigger; current sell paths must not accidentally implement it implicitly.
