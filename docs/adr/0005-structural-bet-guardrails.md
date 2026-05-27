---
status: accepted
---

# Structural-bet pipeline runs against a Python-curated universe, with six guardrails

Structural-bet scouting is the only reasoning step in the system where an LLM is permitted to introduce a name from its training data into a real-money decision. Every other step receives a Python-narrowed input set; here, "configured themes" alone is not a narrow input. Open-universe LLM picks are vulnerable to marketing/hype bias (training data is full of self-promotion), recency clipped at cutoff (stale narratives the model treats as current), confabulation under pressure (the model produces a pick when asked, even with no good candidate), and meme/penny-stock surface area. Catching all of these after the fact in the Policy Engine is a defence-in-depth play with too much surface area.

The pipeline is bounded by six rules:

1. **Universe is Python-curated.** A `structural_candidate_universe` table is populated quarterly from recent IPOs, theme-keyword 8-K filings, and recent patent grants in configured themes. The Analyst may not nominate names from outside this table.
2. **Every nomination cites primary-source evidence.** ≥1 EDGAR filing (Python re-validates the URL and content) and ≥1 quantitative FMP metric. No prose-only justifications.
3. **Defensibility scoring is Python, not LLM.** Composite of patent growth, regulatory-milestone 8-Ks, market-cap-to-competitors ratio, time-since-equity-raise. The 7.0/10 entry threshold gates on the Python score; the LLM produces narrative only.
4. **Repeat-appearance rule.** A new candidate must appear in nominations in two consecutive monthly cycles before becoming Policy Engine eligible.
5. **Max one new structural bet per quarter.** Already physically near-implied by the 10% gem layer × $1k/mo budget; made explicit as a Policy Engine rule so it is enforced rather than emergent.
6. **`no_candidate` is a valid output.** The Analyst's prompt schema includes an explicit "no candidate clears the bar this cycle" output and the prompt design rewards using it. Otherwise the LLM is biased to force a pick on every cycle.

No exclusion list (sectors, themes, countries) is applied. The universe is bounded by Python sourcing rules, not by negative lists.

## Considered Options

- **Open-universe LLM picks with after-the-fact Policy Engine filtering.** Rejected — relies on the Policy Engine enumerating every possible failure mode of LLM security selection, which is an unbounded surface.
- **No structural bets at all.** Rejected — structural bets are part of the project's stated identity ("hidden gem discovery") and the recovery pipeline alone doesn't cover pre-revenue defensibility plays.
- **Python-curated universe + six guardrails.** Chosen.

## Consequences

- The `structural_candidate_universe` table and its quarterly refresh job become a real system component, not boilerplate. Source data: FMP IPO calendar, EDGAR 8-K full-text search, USPTO patent grants API (or licensed equivalent).
- The `defensibility_score` formula needs to be defined precisely. Reserved for a future ADR; the spec is permitted to ship before the formula is finalised, but the gem layer cannot fund structural bets until it exists.
- The Analyst's gem-discovery phase prompt must include the `no_candidate` output and explicit anti-confabulation language. This is a prompt-engineering concern tracked in Langfuse versioning.
- Recovery-gem pipeline is unaffected — it was already quant-first and bounded.
