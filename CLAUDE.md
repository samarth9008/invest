# Agentic Investing System

## What This Is

An automated personal investing system with a hybrid portfolio: a passive ETF core and
rules-bounded active satellites. Every month it fetches market data, computes financial
metrics in Python, runs a pipeline of AI agents that reason about those numbers, applies
a deterministic Policy Engine, and sends a Slack message asking for your approval. No
order reaches the broker without an explicit `/approve`.

## The Fundamental Rule

**Python calculates. The LLM interprets.**

Every number — portfolio drift, quality scores, gem composite scores, order amounts — is
computed by Python before any agent runs. Agents receive pre-computed numbers and reason
about them. They never recalculate.

```
Correct:   "NVDA is 3.6% of your portfolio (Python). Cap is 5%. Reinforce?"
Incorrect: "Calculate how much of $990 to allocate to NVDA given it is 3.6% of $12,400."
```

## Do Not Do

- Let any LLM calculate a financial number. All math is Python. Always.
- Auto-execute without `/approve`. Silence = skip cycle. Never auto-approve.
- Day trade, swing trade, or place intraday orders. Monthly cadence only.
- Invest directly in cryptocurrency. Blockchain-adjacent equities only.
- Use leverage, margin, options, futures, short positions, or leveraged ETFs.
- Generate SELL orders for rebalancing. Use cash-flow rebalancing (buy underweight layers).
- Skip the Policy Engine. No order reaches Alpaca without clearing all the deterministic rules.

## Domain Docs

- See `CONTEXT.md` for all term definitions used in this codebase.
- ADRs under `docs/adr`