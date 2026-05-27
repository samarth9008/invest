# Agentic Investing System

An automated personal investing system.

## Project Framing

**Hybrid portfolio**
A portfolio with a passive ETF core and rules-bounded active satellites. The 45% ETF
layer is passive — mechanical selection on cost and quality metrics. The 45% Stock
layer is active sector-conviction selection. The 10% Gem layer is active speculative
selection. The 55% active portion is benchmarked and governed as active management.

**Active sleeve**
The combined 45% Stock layer + 10% Gem layer — the 55% of the portfolio that does
active security selection. This is the unit the system is evaluated on.

**Passive comparable**
The hypothetical return the Active sleeve would have produced if the same dollars had
been DCA'd into VTI on the same schedule. The benchmark against which active sleeve
performance is judged.

**Net alpha**
Active sleeve return minus passive comparable return, minus all system operating costs
(infra, LLM, data feeds). Positive Net alpha means the agentic machinery earned its
keep. Computed over a 24-month rolling window.

**Active sleeve retirement**
The decision rule: if Net alpha is negative on a 24-month rolling basis, the Active
sleeve allocation is folded into the ETF layer and the system continues as 100% passive
DCA. The chassis (scheduler, Slack, audit trail, Policy Engine) is preserved.

**Success criteria**
The system has two co-equal success axes: (1) positive Net alpha — the financial axis;
(2) demonstrable competence in agentic development patterns — the learning axis. Design
trade-offs that improve one without harming the other are accepted. Trade-offs that
improve one at the expense of the other require explicit justification.

## Portfolio Model

**45/45/10**
The target allocation split: 45% ETF layer, 45% stock layer, 10% gem layer.
All drift calculations and rebalancing logic reference this as the baseline.

**ETF layer**
The stable foundation of the portfolio. Target 45%, band 42–48%.
ETFs are selected on objective quality metrics only — not to fill a sector gap.

**Stock layer**
Six individual sector bets held with conviction. Target 45%, band 42–48%.
Max 8–12 positions. Single stock cap: 5% of total portfolio.

**Gem layer**
High-conviction speculative positions. Hard ceiling: 10% of portfolio — never exceeded.
Contains two distinct sub-types: recovery gems and structural bets.
Single gem cap: 3% of total portfolio.

**Recovery gem**
A beaten-down stock with quantitative evidence of fundamental improvement.
Identified by the recovery gem screener (5-stage Python funnel).
Time horizon: 12–24 months. Score threshold for entry: ≥ 7.0/10.

**Structural bet**
A company solving a large unsolved problem with a defensible position.
May have zero revenue. Identified by LLM narrative review against a Python-curated
candidate universe (see Structural candidate universe), gated on the Python-computed
Defensibility score. Time horizon: 5–15 years. Score threshold for entry: ≥ 7.0/10.

**Structural candidate universe**
A Python-maintained table of tickers eligible for structural-bet nomination. Populated
quarterly from three sources: recent IPOs in configured themes, companies with 8-K
filings whose text matches theme keywords, and companies with at least one patent grant
in the last 12 months matching theme keywords. The Analyst may not propose structural
bets from outside this table — closing the open-universe hole where an LLM would
otherwise be free to surface any ticker from its training data.

**Defensibility score**
A Python-computed composite (0–10) that gates structural-bet entry. Inputs: patent count
growth rate, 8-K mentions of regulatory milestones, market-cap-to-mentioned-competitors
ratio, and time since last equity raise. The LLM produces narrative rationale; Python
produces the score. The 7.0/10 entry threshold gates on the Python score, not the
narrative — preserving the "Python calculates, LLM interprets" invariant.

Formula: weighted linear sum with per-dimension floor vetoes.

```
Normalize each dimension to [0, 1]:
  n_patents = clip(patent_growth_rate / 0.20, 0, 1)         # 20% YoY → 1.0
  n_8k      = clip(reg_milestone_8k_count / 4, 0, 1)        # 4 hits in 12mo → 1.0
  n_mcap    = clip(1 - mcap_to_competitor_ratio / 5, 0, 1)  # equal/smaller than competitors → 1.0
  n_time    = clip(months_since_raise / 12, 0, 1)           # 12+ months → 1.0

Per-dimension floors (any one fails → score = 0):
  patent_growth_rate >= -0.10    # not actively shrinking the patent base
  reg_milestone_8k_count >= 1    # at least one regulatory signal in 12mo
  mcap_to_competitor_ratio <= 8  # not the obvious laggard
  months_since_raise >= 6        # capital structure stable for ≥ 2 quarters

raw = 0.30 × n_patents + 0.25 × n_8k + 0.25 × n_mcap + 0.20 × n_time
score = 10 × raw   (or 0 if any floor fails)
```

Data sources: USPTO PatentsView (free) or licensed equivalent for patents; EDGAR for
8-Ks and 10-K competition-section parsing; FMP for market cap and equity-raise dates.

**Repeat-appearance rule**
A new structural candidate must appear in the Analyst's nomination set in two consecutive
monthly cycles before becoming Policy Engine eligible. Kills hype-driven impulse picks
where a single news cycle surfaces a name once and it never reappears.

**DCA (Dollar-Cost Averaging)**
Investing a fixed dollar amount ($1,000/month) on a fixed monthly schedule,
regardless of market price. The system's core investment cadence.

**Drift**
How far each portfolio layer has moved from its target allocation.
Computed by `metrics.py` before any agent runs. Example: ETF layer at 41% = drifted 4% below target.

**Cash-flow rebalancing**
Directing new monthly deposits toward underweight layers rather than selling overweight ones.
No sell orders are generated for rebalancing — only buy orders.

**Thesis-death sell**
A full position exit triggered when the investment thesis is judged broken. Proposed by
the Risk Review agent with rationale, approved by the human in Slack, then executed as a
liquidation of the position. Capped at a maximum of 2 per rolling quarter — this is a
ceiling, not a target; the expected steady-state rate is well below 2/quarter. Exits
forced by instrument-eligibility failures (delisting, acquisition cash-out, SEC
enforcement, etc.) are exempt from the cap.

**Ceiling-breach trim**
A deterministic partial sell triggered when a single position breaches its hard cap by
more than a threshold (single-gem 3% cap → trim if the position exceeds 4%; single-stock
5% cap → trim if it exceeds 6%). No LLM involvement. Brings the position back to its
target weight. Tax-lot selection follows Alpaca's default (Compressed FIFO) — the broker
does not expose specific-lot identification via its API. HIFO is the preferred method in
principle but is not implementable without broker support; the realised-gains
differential is bounded at order-of-magnitude $100/yr on this system's scale.

**Trailing-12-month turnover**
The SEC mutual-fund turnover ratio applied to the active sleeve: trailing-12-month sale
proceeds divided by average portfolio value over that window. Computed by Python and
surfaced as a row in every Auditor message. A warning is rendered when it exceeds 15%.
Not a Policy Engine rule — the per-cycle sell triggers already bound aggregate sell
behaviour, and a hard ceiling would risk blocking a legitimate thesis-death sell because
of unrelated earlier activity. Cross-cycle governance is the human's job; the Auditor
makes the number visible at approval time.


## Agent Pipeline

**Analyst agent**
The single reasoning agent. Runs phased prompts: macro → sector stance → ETF confirmation
→ stock conviction review → gem narrative review (recovery + structural). Takes
pre-computed numbers from Python and produces qualitative judgments. Never emits a number
that the Policy Engine will act on — only labels, picks, and rationales.

**Risk Reviewer agent**
The adversarial agent. Critiques every proposed order with the goal of finding reasons to
reject, not reasons to act. May also propose `EXIT_POSITION` actions for thesis-death
sells (see Thesis-death sell). Runs after the Analyst, before the Policy Engine.

**Auditor**
A deterministic step (not an agent). A Jinja template renders the human-readable Slack
approval message from the structured order list and the agents' rationales. A single LLM
polish call may add a top-line narrative paragraph — but this paragraph contains no
numbers. All numerical content in the human-facing message is rendered by Python from the
audit trail.

## Policy Engine

**Policy Engine**
The deterministic Python rule evaluator that runs after all agents. Pure Python — no LLM.
Same inputs always produce the same outputs. Fails closed: any evaluation error returns REJECT.
No agent output can override it.

**Fails closed**
If any Policy Engine rule cannot be evaluated (e.g. missing data, runtime error),
it returns REJECT rather than APPROVE. Safety default.

**Kill switch**
A PostgreSQL flag that causes the Policy Engine to reject all orders immediately.
Activated by `/pause` in Slack. Reversed by `/resume`.

**Wash sale**
IRS rule: buying a security within 31 days before or after selling it at a loss
disallows the tax loss deduction. The disallowed loss is added to the cost basis of
the replacement shares, recovered on the next sell — a timing penalty, not a permanent
forfeiture. Enforced by Policy Engine rule WS-001 in two legs:

- **WS-001a (buy leg, hard reject):** REJECT any buy of a ticker that has a realised
  loss in the trailing 31 days. The buy is cheap to block — the Analyst can pick a
  different ticker.
- **WS-001b (sell leg, warn only):** when a sell (thesis-death, ceiling-breach trim,
  or sleeve retirement) would create a wash because of a buy in the trailing 31 days,
  render a warning row in the Auditor's Slack message with the disallowed-loss dollar
  amount. Do not REJECT. Thesis-death urgency wins over preserving a deferrable tax
  loss; the human decides at approval time.

**Round-trip**
A BUY and SELL of the same ticker within 30 days

**Cash buffer**
A fixed $50 floor of available cash held in the Alpaca account at all times. Enforced by
Policy Engine rule CB-001: any order set whose post-execution cash would fall below $50
is rejected. Absorbs fractional-fill rounding, unexpected fees, and reconciliation drift
without exhausting the next cycle. Cycles that begin already below the floor (e.g. after
a manual withdrawal) are rejected with `INSUFFICIENT_CASH_BUFFER` and the deposit rolls
over per Cash rollover. The buffer is off-portfolio working capital — drift calculations
in `metrics.py` exclude it from total market value, so the 45/45/10 percentages are not
diluted as the buffer is held.

**Per-order minimum**
$25. Enforced by Policy Engine rule MIN-001: any individual buy order below $25 notional
is rejected. Guards against runaway micro-order cycles and slippage/fill-noise dominance
on very small fractional buys. The Bootstrap cycle is exempt — it may place sub-$25
seed positions to establish breadth on day one.

**Per-order maximum**
$250. Enforced by Policy Engine rule MAX-001: any individual buy order above $250 notional
is rejected. Circuit breaker against an Analyst output that — through prompt regression,
hallucinated conviction, or malformed JSON — proposes deploying the entire monthly DCA
into one ticker. Applies to all cycles including Bootstrap, with no exemptions.

**Cycle circuit breakers**
Three Policy Engine rules that bound the cycle as a whole, catching runaway cycles where
the per-order rules pass but the aggregate has gone off the rails:

- **CYC-001 max orders per cycle: 15.** Above this, REJECT the cycle with
  `CYCLE_ORDER_COUNT_EXCEEDED`. Normal cycles touch 3–6 positions; the portfolio holds at
  most ~15 total, so a cycle hitting every position is already abnormal.
- **CYC-002 max LLM cost per cycle: $2 USD.** Computed from Langfuse generation costs
  during the cycle. Above this, REJECT with `CYCLE_LLM_COST_EXCEEDED`. Catches prompt
  regressions, loops, and runaway responses before they accumulate into a Net alpha drag.
- **CYC-003 max total notional per cycle: 1.1× available_cash.** Above this, REJECT with
  `CYCLE_NOTIONAL_OVERCOMMIT`. Catches order-builder bugs that produce structurally
  impossible cycles (deploying more dollars than the cycle was given). The 1.1× slack
  absorbs fractional-fill rounding without firing on legitimate cycles. Distinct from
  CB-001: CYC-003 catches *bug signatures* in the order set; CB-001 catches the *math
  outcome* of the buffer floor.

## Data Layer

**FMP (Financial Modeling Prep)**
Primary financial data source. Provides stock prices, quarterly fundamentals, ETF metrics,
insider trades, and earnings surprises

**FRED**
Federal Reserve Economic Data API. Provides the five macro series:
FEDFUNDS, CPIAUCSL, T10Y2Y (yield curve), VIXCLS, UNRATE.

**EDGAR**
SEC's public filing database. Used for 10-Q, 10-K, 8-K, and Form 4 filings.
EDGAR is the fallback source for insider trades when FMP data fails validation.

**Cache TTL**
How long a PostgreSQL-cached API response is considered fresh before a new API call is made.
Prices: 1 day. Fundamentals: 7 days. ETF fees: 90 days. Earnings surprises: 90 days.

## Execution

**Account type**
Taxable individual brokerage account at Alpaca. Not a Roth IRA, not a Traditional IRA.
All deposits are post-tax; all gains are taxable in the year realized. Wash sale,
short-term vs long-term capital gains, cost basis, and tax-lot selection are all real
concerns for this system.

**Fractional order**
A buy order specified in dollar amount, not share count. Allows exact dollar deployment
(e.g. `buy $130 of NVDA`) without rounding to whole shares.

**Notional order**
Fractional order specified by dollar value.
Used for all buy orders in this system.

**Fill**
Confirmation that an order executed at a specific price.
Orders poll `GET /v2/orders/{id}` until filled or a 5-minute timeout.
Timeout → logged as UNCONFIRMED; reconciliation job resolves.

**Bootstrap cycle**
The first live trading cycle. Invests one initial position per Bootstrap sector to
establish the portfolio breadth before regular DCA cycles begin. The Bootstrap sector
list is GICS 11 minus four low-conviction sectors (Utilities, Real Estate, Materials,
Consumer Staples), leaving seven: Information Technology, Health Care, Financials,
Consumer Discretionary, Communication Services, Industrials, Energy. Excluded sectors
remain in the universe and may be proposed by the Analyst in subsequent cycles — they
are only absent from the Bootstrap default. Bootstrap is exempt from Policy Engine
rule MIN-001 (per-order minimum) but bound by all other rules including MAX-001 and
the cycle circuit breakers.

Bootstrap allocation: 50% to the ETF layer (2 ETFs × $250 each from the ETF screener's
top picks), 50% split equally across the 7 Bootstrap sectors (~$71 each), gem layer
skipped. The gem layer activates at month 3, when portfolio scale (~$3,000) means a
3%-single-gem position exceeds MIN-001 with material sizing. The 50/50 ETF/Stock split
deviates from the 45/45/10 target on cycle 1; cycle 2 onward uses cash-flow rebalancing
to close the gap toward target.

Bootstrap pipeline: Python-driven, not a phased Analyst run. ETF picks come directly
from the ETF screener's top 2. Stock picks come from 7 narrow per-sector LLM calls
("highest-quality large-cap seed in {sector}") — one call per sector, no macro phase,
no drift phase, no gem phase. The Risk Reviewer agent runs with `bootstrap=true`
context. The Auditor renders a `BOOTSTRAP CYCLE` banner in the Slack message. The
Policy Engine applies standard rules with MIN-001 exempted.

**DRY_RUN**
Environment config flag. When `true`, simulates all order logic without calling the Alpaca API.
Used for all testing before live money.

## Control Surface and Resilience

**Approval window**
The 72-hour period after the Auditor message is posted to Slack during which the human
may issue `/approve`, `/veto`, or `/modify`. After 72 hours of silence the cycle is
logged as `SKIPPED_NO_APPROVAL`. Silence never executes.

**Cash rollover**
When a cycle is skipped (`SKIPPED_NO_APPROVAL` or any other non-execution outcome), the
month's deposit accumulates as available cash for the next cycle. Capped at 2× the
monthly DCA amount to prevent unbounded accumulation during extended absences.

**Signed-URL kill switch**
A single-use, 24-hour-expiring HTTPS URL embedded in every Slack approval message and
every out-of-band notification email. Visiting the URL flips the kill switch flag in
PostgreSQL and halts all execution. Lets the human stop the system from any web browser
without needing the Slack app. The only inbound HTTP endpoint the deployment exposes.

**Slack-listener heartbeat**
The always-on Slack listener writes a heartbeat row to PostgreSQL every 60 seconds. A
watchdog job runs every 5 minutes; if the heartbeat is older than 3 minutes the watchdog
sends an out-of-band notification email and attempts a process restart. Catches the
silent-dead-bot failure mode where the WebSocket appears connected but events are not
being processed.

**Out-of-band notification channel**
Email — read-only. Sends notifications for heartbeat failures, Slack post failures, kill
switch activations, order executions, and proposed thesis-death sells. Never accepts
commands. Email is too easy to spoof for command authority; it exists only to inform.