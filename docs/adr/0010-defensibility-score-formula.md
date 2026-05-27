---
status: accepted
---

# Defensibility score: weighted linear with per-dimension floor vetoes

ADR-0005 reserved the precise formula for the Python-computed defensibility score that gates structural-bet entry. The score's four input dimensions were named (patent count growth rate, regulatory-milestone 8-K count, market-cap-to-mentioned-competitors ratio, time since last equity raise) but the combination function was deferred — the spec was permitted to ship without it, with the explicit constraint that the gem layer cannot fund structural bets until the formula exists.

The composition function carries genuine design choice. "Defensibility" is conceptually multi-dimensional: a company can score brilliantly on one dimension and be undefensible because of weakness on another. The chosen function must (a) reward strength across dimensions, (b) disqualify candidates with structural weaknesses regardless of compensating strengths, and (c) remain interpretable when surfaced in the Auditor's Slack message.

## Decision

A weighted linear sum of four normalized dimension scores, gated by per-dimension floors.

```
Normalize each dimension to [0, 1]:
  n_patents = clip(patent_growth_rate / 0.20, 0, 1)
  n_8k      = clip(reg_milestone_8k_count / 4, 0, 1)
  n_mcap    = clip(1 - mcap_to_competitor_ratio / 5, 0, 1)
  n_time    = clip(months_since_raise / 12, 0, 1)

Per-dimension floors (any one fails → score = 0):
  patent_growth_rate >= -0.10
  reg_milestone_8k_count >= 1
  mcap_to_competitor_ratio <= 8
  months_since_raise >= 6

raw = 0.30 × n_patents + 0.25 × n_8k + 0.25 × n_mcap + 0.20 × n_time
score = 10 × raw   (or 0 if any floor fails)
```

The Policy Engine entry threshold (≥ 7.0/10) is unchanged from ADR-0005.

### Weight rationale

- **Patents (30%)** — the most direct quantitative signal of structural moat. Weighted highest because patent activity is the dimension hardest to fake or front-run.
- **Regulatory 8-Ks (25%)** — qualitative validation that the problem the company is solving has been formally engaged with regulators. Not weighted equal to patents because regulatory-milestone 8-K count is a noisier proxy (counts press-release 8-Ks alongside genuine FDA/SEC filings).
- **Mcap-to-competitors (25%)** — relative scale signal. Smaller-than-competitors candidates have more upside if defensibility translates to share gain. Equal weight to 8-Ks because both are external-validation signals of different kinds.
- **Time since equity raise (20%)** — capital-structure stability filter. Lowest weight because it is fundamentally an inverse-noise filter (recent raises predict future dilution), not a positive signal.

### Floor rationale

Each floor expresses a "below this, the score is meaningless regardless of other dimensions":

- **patent_growth_rate ≥ -0.10**: A company actively shrinking its patent base by more than 10% YoY is letting moat erode, not building it. No amount of regulatory or scale advantage compensates.
- **reg_milestone_8k_count ≥ 1**: Zero regulatory 8-Ks in 12 months means the company has not formally engaged with the regulatory environment around its claimed problem. The "defensible position" claim is unsubstantiated.
- **mcap_to_competitor_ratio ≤ 8**: A candidate 8× or more behind its named competitors by market cap is structurally a laggard, not a defensible challenger. The defensibility score is for asymmetric upside; obvious laggards belong in the recovery-gem pipeline, not the structural pipeline.
- **months_since_raise ≥ 6**: A company that raised equity in the last 6 months is likely to dilute again or has structural cash-flow problems. Either way, the entry price is unstable and a defensibility-based entry is premature.

## Considered Options

- **Weighted linear sum without floors.** Rejected — a candidate strong on three dimensions and zero on the fourth can still clear the 7.0 threshold, defeating the multi-dimensional intent. Defensibility is not arithmetic; structural weakness in any dimension is a veto.
- **Multiplicative geometric mean.** Rejected — zero on any dimension produces zero overall, which is the right *intent* but is brittle against data gaps. A genuinely strong candidate with one missing data point (no 8-Ks in window, or competitor parsing failed) silently disqualifies. The chosen design separates *floors* (intentional vetoes on bad data) from *score* (graceful degradation on missing data).
- **Logistic / sigmoid combination.** Rejected — adds opacity without functional benefit. The 7.0/10 threshold is interpretable on a linear scale; a sigmoid would make "why was this rejected at 6.8?" harder to answer in the Auditor's message.
- **LLM-determined composition.** Rejected outright — violates CLAUDE.md's "Python calculates, LLM interprets" invariant. The score must be reproducible across runs given the same inputs.

## Consequences

- **New data dependency.** USPTO PatentsView (free) or a licensed patents API enters the data layer. The data layer's resilience (cache TTL, fallback paths) must extend to cover it — patent data lag and API outages are real failure modes that should not produce a score-of-zero false negative.
- **10-K competition-section parsing.** The mcap-to-competitors dimension requires extracting named competitors from each candidate's 10-K and resolving them to tickers. A Python parser using EDGAR's full-text search plus a ticker-resolution dictionary handles the common case; novel competitors (non-public, foreign-listed) need a fallback (operator override list, or treat as "ratio = 1.0" with a flag).
- **Defensibility score becomes config-tunable, but its shape is fixed.** Weights (0.30/0.25/0.25/0.20), floor values, and normalization endpoints are configuration that can be tuned without invalidating this ADR. The decision to use linear-with-floors vs. multiplicative vs. logistic is the architectural choice and is fixed here.
- **Floor failures surface explicitly in the Auditor's message.** A candidate that scores zero because of a floor failure renders not as `defensibility: 0/10` but as `defensibility: DISQUALIFIED (months_since_raise = 3, requires ≥ 6)`. The reason for disqualification must be visible, not lost in a zero score.
- **The Auditor message must render the four sub-scores when defensibility is the gating constraint.** When a structural candidate is rejected with `defensibility = 6.4/10`, the operator should see the dimensional breakdown, not just the total. This is a Python-rendered table in the deterministic Auditor template; no LLM involvement.
- **Tuning is governed.** Weight changes are config but should be ADR-tracked when they materially shift which candidates pass. A regime where defensibility-pass rate drifts above ~20% of structural nominations or below ~5% is a signal to revisit weights or floors.
