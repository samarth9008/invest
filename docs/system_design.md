# Agentic Investing System — System Design

## What This System Does

A self-running monthly investment system. On a fixed schedule it collects market and macro
data, scores assets using deterministic financial metrics, passes those scores to a reasoning
layer that interprets them, validates every proposed order against a hard rule set, then asks
the human for approval before touching the broker. No order executes without explicit human
confirmation.


## Goals

| Goal | What It Means |
|------|---------------|
| Hybrid personal investing | Passive ETF core (45%) plus rules-bounded active satellites (55%) — fixed monthly amount on autopilot |
| Hidden gem discovery | Surface undervalued recovery plays and long-horizon structural bets before the market prices them in |
| Agentic AI in production | Real multi-agent coordination, human-in-the-loop patterns, and LLM observability on a live system |


## Architecture

```
HUMAN
  ↓ approve / veto / modify
NOTIFICATION LAYER     — delivers plan, receives commands
AGENT PIPELINE         — analyst (macro → sector → asset → gem) → risk reviewer → audited summary
POLICY ENGINE            — deterministic hard rules, fails closed, no AI involvement
EXECUTION ENGINE       — places orders only after human approval and rule clearance
DATA LAYER             — market data, macro indicators, filings, portfolio state
PERSISTENT STORE       — cache, agent memory, audit trail, workflow checkpoints
```

Each layer has one responsibility. No order reaches execution without clearing the
Policy Engine. No order reaches execution without human approval.


## Core Workflow

1. **Fetch** — pull portfolio state, asset prices, fundamentals, macro indicators, filings
2. **Calculate** — compute all metrics in deterministic code: drift, quality scores, gem scores, order sizes
3. **Reason** — agent pipeline interprets the numbers: macro regime, asset stances, gem thesis review, risk flags
4. **Validate** — policy engine evaluates every proposed order against hard constraints; fails closed
5. **Notify** — send human a plain-English plan with per-order rationale and projected portfolio state
6. **Decide** — human approves, vetoes, or modifies; silence skips the cycle
7. **Execute** — place orders, confirm fills, log everything, close the audit trail

Steps 1–2 are pure deterministic code. Steps 3–4 are the reasoning and rule layer.
Steps 5–7 are human and execution.


## Key Constraints

| Constraint | Rule |
|------------|------|
| Math boundary | All financial calculations happen in deterministic code. The reasoning layer receives pre-computed numbers only |
| Human gate | No order reaches the broker without an explicit approval command |
| Silence handling | No response within the approval window = skip cycle, never auto-execute |
| Policy engine | Deterministic, no LLM. Fails closed — any evaluation error returns reject, never approve |
| Audit trail | Every decision is logged with its inputs, outputs, and the human action that authorised it |
| Compliance | Monthly cadence, minimum hold periods, and turnover caps enforced in code — not discretion |

---

## Portfolio Model

Three layers. New monthly deposits are directed toward underweight layers — no sells for
rebalancing, no tax events.

| Layer | Target | Band | Purpose |
|-------|--------|------|---------|
| Stable foundation | 45% | 42–48% | Low-cost diversified assets selected on quality metrics |
| Conviction bets | 45% | 42–48% | Individual positions held across key sectors |
| Speculative layer | 10% | Hard ceiling | Recovery turnarounds and long-horizon structural bets |

**Recovery candidate** — a beaten-down asset with quantitative evidence of improving
fundamentals. Time horizon: 12–24 months. Identified by a multi-stage quantitative screener.

**Structural bet** — a company solving a large unsolved problem with a defensible position.
May have zero revenue. Time horizon: 5–15 years. Identified by thematic reasoning scan.


## Agent Pipeline

Two agents in sequence, plus a deterministic auditor step. Each agent appends to a shared
state object — none modify what a prior agent wrote. All inputs are pre-computed by
deterministic code before the pipeline starts.

| Step | Type | Responsibility |
|------|------|---------------|
| Analyst | LLM agent | Phased reasoning: macro regime → sector stance → ETF confirmation → stock conviction → gem narrative review (recovery + structural). Produces labels and picks, never numbers. |
| Risk Reviewer | LLM agent | Adversarial critique of every proposed order. May propose `EXIT_POSITION` for thesis-death sells. Pauses the pipeline on any rejection for human input. |
| Auditor | Deterministic + LLM polish | Jinja template renders the Slack message from the structured order list. A single LLM call may add a top-line narrative paragraph containing **no numbers**. All numerical content is rendered by Python from the audit trail. |


## Gem Discovery — Two Pipelines

The speculative layer uses two separate discovery pipelines because the signals are
fundamentally different. Running a revenue-recovery screen against a pre-revenue
infrastructure company would eliminate it for the wrong reasons.

**Recovery pipeline** — quantitative funnel first. Deterministic code filters thousands of
candidates to ~15–20 survivors. The reasoning layer reviews only survivors, keeping cost low.
Signals: revenue re-acceleration, margin expansion, cash flow inflection, insider buying.

**Structural bet pipeline** — Python-curated universe, LLM narrative review. Quarterly,
Python populates a `structural_candidate_universe` table from three sources: recent IPOs
in configured themes, companies whose 8-K filings match theme keywords, and companies
with patent grants in the last 12 months matching theme keywords. The Analyst may nominate
**only** from this curated pool. Every nomination must cite ≥1 EDGAR filing (Python
re-validates the URL exists and contains the claimed content) and ≥1 quantitative FMP
metric. The Python-computed `defensibility_score` gates entry at ≥7.0/10 — the LLM
produces narrative, Python produces the number. A new candidate must appear in the
Analyst's nominations in two consecutive monthly cycles before becoming Policy Engine
eligible. The Analyst may always output `no_candidate` and this is a successful outcome.
Maximum one new structural bet per quarter.


## Policy Engine

Last gate before execution. Deterministic code only — no AI, no interpretation. Covers:

- Layer allocation bands and hard ceilings
- Single-position concentration caps
- Sector concentration caps
- Minimum hold periods and annual turnover limits
- Cash buffer and per-order size limits
- Instrument eligibility (no leverage, no crypto tokens, no penny stocks)
- Wash sale blocking
- New position limits per cycle
- Kill switch (manual pause propagates to all orders immediately)
- Circuit breakers (volatility spike, rapid drawdown)


## Data Sources

Every piece of data has exactly one source. The system never fetches the same metric from
two places. This table is the authoritative reference for what comes from where.

| Source | What It Provides | Cadence | Cost |
|--------|-----------------|---------|------|
| **Financial Modeling Prep (FMP)** | Stock prices, quarterly fundamentals (revenue, gross profit, operating income, FCF), ETF metrics, insider trades (Form 4), earnings surprises, market cap, sector, exchange | Prices: daily. Fundamentals: weekly. Insider trades: weekly | Free (paper trading) / $19/mo (live — required for insider and earnings data) |
| **FRED (Federal Reserve)** | Fed funds rate, CPI inflation, yield curve (10yr–2yr spread), VIX, unemployment rate | Daily | Free |
| **SEC EDGAR** | 10-Q filings (management narrative), 10-K filings (competitive landscape), 8-K filings (contracts, regulatory approvals, moat events), Form 4 insider transactions | 8-K: weekly. 10-Q: quarterly. 10-K: annually. Form 4: fallback when FMP anomalies detected | Free |
| **Alpaca Markets** | Live portfolio positions, cash balance, buying power, order placement, fill tracking | Real-time on execution. Positions: each cycle | Free |
| **Persistent store (local)** | Cached API responses, agent memory across cycles, audit trail, workflow checkpoints | Always available | $0 (self-hosted) |


## Tech Stack

Chosen tools for each system concern. The coding agent should map these to the architecture
layers above and propose how they connect.

### Language and Frameworks

| Concern | Choice | Why |
|---------|--------|-----|
| Primary language | Python 3.12 | Data ecosystem, LangGraph, FMP/FRED clients all Python-native |
| Agent orchestration | LangGraph | Stateful directed graph, built-in checkpointing, human-in-the-loop interrupts |
| Schema migrations | Alembic | Version-controlled database schema evolution |

### AI and Observability

| Concern | Choice | Why |
|---------|--------|-----|
| LLM | Claude Sonnet (Anthropic API) | Reasoning quality for macro synthesis and narrative review |
| LLM observability | Langfuse | Traces every call — prompt, response, tokens, cost, latency. Prompt versioning outside codebase. Free hobby tier covers this system's usage (~300 events/month) |

### Data and Storage

| Concern | Choice | Why |
|---------|--------|-----|
| Primary database | PostgreSQL 16 | JSONB with GIN indexes for agent memory queries, concurrent writes from bot and scheduler, Alembic migrations |
| Agent memory pattern | JSONB columns in PostgreSQL | Stores reasoning artifacts across cycles — Research Agent in month 6 can reference month 3 stance |
| Audit trail pattern | Append-only table with SHA-256 hash chaining | Every decision attributable to a specific cycle, prompt version, and human approval |

### Interfaces

| Concern | Choice | Why |
|---------|--------|-----|
| Human notification and commands | Slack (Socket Mode) | Mobile-first approval flow, free plan sufficient |
| Slack connection mode | Socket Mode (outbound WebSocket) | No always-open inbound port for command delivery |
| Out-of-band notification | Email (read-only) | Independent of Slack; informs about heartbeat failures, executions, kill-switch events. Never accepts commands |
| Emergency stop | Signed-URL kill switch | Single-use HTTPS URL embedded in every approval message and notification email. The only inbound HTTP endpoint the deployment exposes |
| Liveness | Slack-listener heartbeat + watchdog | Listener writes to PostgreSQL every 60s; watchdog checks every 5 min and emails + restarts on staleness |

## Control Surface and Resilience

The human-in-the-loop guarantee depends on the human being reachable. The control surface is hardened against three failure classes:

**Liveness — Slack outages, missed phone, vacation.** The approval window is 72 hours. After that the cycle skips and the deposit rolls into the next cycle (capped at 2×). The Slack listener writes a heartbeat to PostgreSQL every 60s; a watchdog catches silent-dead-bot states within 5 minutes.

**Out-of-band visibility.** Email mirrors every significant event (proposed orders, executions, kill switch activations, heartbeat failures). Email is informational only — it cannot issue commands.

**Out-of-band control.** Each Slack approval message and notification email contains a single-use, 24-hour signed URL. Visiting it flips the kill switch flag in PostgreSQL from any browser. This is the only inbound HTTP endpoint the deployment exposes. A last-resort `kill-switch.sh` script in the repo provides a SSH-into-the-host path if even the URL is unreachable.

The threat model accepts that compromise of the Slack workspace = compromise of the system. Mitigation is Slack 2FA + a unique strong password, not additional in-system auth.

### Broker

| Concern | Choice | Why |
|---------|--------|-----|
| Broker API | Alpaca Markets REST | Fractional/notional orders (buy by dollar amount, not share count), paper trading account, commission-free, simple REST API |
| Order type | Fractional notional buy | Exact dollar deployment without rounding to whole shares |

### Secrets

| Concern | Choice | Why |
|---------|--------|-----|
| Secrets management | AWS Secrets Manager + IAM Instance Profile | No credentials in code or environment files. App retrieves keys at runtime via attached IAM role |


## Observability

Every LLM call is traced via Langfuse: exact prompt, response, token count, cost, latency.
Agent prompts are versioned in Langfuse and loaded at runtime — updateable without a code
change or restart. Each monthly cycle produces a single trace with spans for every phase
and scores for compliance, cost, and fill rate.

Langfuse trace structure per cycle:

| Level | What It Is | Example |
|-------|-----------|---------|
| Trace | One complete monthly cycle | `monthly-cycle-2025-06` |
| Span | One logical phase | `data-fetch`, `analyst`, `risk-reviewer`, `policy-engine` |
| Generation | One LLM API call | `claude-sonnet` call inside `analyst` span |
| Score | Custom metric on the trace | `compliance_passed=1`, `llm_cost_usd=0.07`, `fill_rate=1.0` |


## Deployment

The deployment shape is a single AWS EC2 instance with PostgreSQL co-located, `systemd` for process supervision and scheduling, and Caddy fronting one inbound HTTPS endpoint. The full rationale and migration triggers are in ADR-0007.

The shape is constrained by Net alpha math: at $1k/mo DCA, every $10/mo of infra is a ~1% headline drag on the active sleeve. Cloud-native managed services (~$30–50/mo) carry a 3–5% perpetual drag for benefits the single-user monthly-cadence workload does not need. The chosen topology trades managed-service convenience for ~$10–15/mo savings while preserving a documented escape hatch to ECS/RDS.

| Component | Technology | Monthly Cost | Notes |
|-----------|-----------|-------------|-------|
| Compute | AWS EC2 `t4g.small` (ARM Graviton, 2 vCPU, 2 GiB RAM) in `us-east-1` | ~$12 | Reserved instance pricing reduces this materially after 12 months of operation |
| Scheduler | `systemd` timer | $0 | Fires the monthly cycle on the configured day; logs to journald. No managed scheduler dependency |
| Process manager | `systemd` services | $0 | Two services (Slack listener + watchdog) with `Restart=on-failure`; one timer for the cycle; one timer for nightly backups |
| Database | PostgreSQL 16, self-hosted on the same host | $0 | Dataset is small (audit trail + cached API data + agent memory, projected <5 GiB for years). Co-location removes the RDS `db.t4g.micro` baseline (~$13/mo) and storage/IOPS charges |
| Inbound endpoint | Caddy reverse proxy + Let's Encrypt | $0 | Terminates TLS on port 443; routes only the signed-URL kill switch path; everything else rejected at the proxy |
| Backups | Nightly `pg_dump` → S3, 90-day lifecycle expiry | ~$0.50 | Third `systemd` timer; rebuild procedure documented in `docs/runbook.md` |
| Secrets | AWS Secrets Manager + IAM Instance Profile | ~$2 | App fetches secrets at process start via the attached role. No `.env` on disk |
| DNS | Route 53 hosted zone for the kill-switch subdomain | ~$0.50 | Single A record + the AWS-mandated hosted-zone fee |
| Outbound email | Gmail SMTP with app password | $0 | Acceptable for v1 volumes. Mailgun/SES if scale grows |
| **Total** | | **~$15–16/mo** | Firm ceiling of $25/mo per ADR-0007; exceeding it is a signal to revisit topology |

**Migration trigger to ECS Fargate + RDS (Option C, ~$30–50/mo):** any of (1) audit trail exceeds 50 GiB or write rate saturates the host, (2) monthly cycle peak memory exceeds 1.5 GiB, (3) multi-AZ durability becomes a requirement, (4) the signed-URL endpoint requires WAF + managed TLS beyond Caddy. None are expected in the first 24 months. See ADR-0007 for the full migration trigger list.

**Operator responsibilities** absorbed by choosing a single host: SSH key management, OS patching (covered by `unattended-upgrades` for security updates), Caddy/PostgreSQL package upgrades, and manual `pg_upgrade` runs for PostgreSQL major-version bumps (~annual cadence).