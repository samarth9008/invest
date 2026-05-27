---
status: accepted
---

# Policy Engine rule shapes: asymmetric wash sale, off-portfolio buffer, soft turnover, distinct math/bug failure modes

The Policy Engine is the deterministic gate between agent output and the broker. CLAUDE.md mandates it must run on every cycle and fail closed. The thresholds themselves (dollar amounts, percentages) are configuration and can be tuned without architectural impact. The *shape* of each rule — what it rejects vs. warns about, what it counts against drift vs. ignores, what failure mode it covers — is load-bearing and shapes every downstream check. This ADR captures the shapes; the numbers live in `CONTEXT.md`.

## Decisions

### 1. Wash sale is asymmetric: hard reject on the buy leg, warn-only on the sell leg

The IRS wash-sale rule has two enforceable directions. The buy leg ("don't repurchase X within 31 days of a loss-sale of X") is cheap to enforce — the Analyst has many candidate tickers and substituting one is essentially free. The sell leg ("don't sell X at a loss within 31 days of buying X") is expensive to enforce — the sells that trigger it are thesis-death sells and ceiling-breach trims, both of which have urgency that materially exceeds the value of preserving a deferrable tax loss.

The wash sale's economic cost is also asymmetric to its apparent severity: a disallowed loss is added to the cost basis of replacement shares and recovered on the next sell. It is a timing penalty (typically months of deferral), not a permanent forfeiture. Blocking a thesis-death sell to preserve a few hundred dollars of deferred tax can cost more in continued position decay than the deferred tax is worth.

WS-001a hard-rejects buys that would complete a wash. WS-001b surfaces sell-side washes as Auditor warnings with the disallowed-loss dollar amount, and the human-in-the-loop decides at `/approve` time.

### 2. Cash buffer is off-portfolio working capital, not part of allocation math

The $50 cash buffer (CB-001) could plausibly be either inside or outside the portfolio-allocation calculation. Including it would mean the 45/45/10 target percentages of a $10,000 portfolio are computed on $10,000 — and as the buffer is held aside, the *deployed* portion drifts to 44.78/44.78/9.96. Excluding it means the percentages are computed on $9,950 of deployed capital, and the buffer is reasoned about as a separate concern.

Excluding wins on three grounds: (a) the buffer's purpose is operational (fractional-fill rounding, fee absorption, reconciliation drift), not investment; (b) drift calculations stay clean — a $50 buffer doesn't induce a permanent 0.5% under-allocation across every layer; (c) the buffer can be tuned upward later without re-baselining target weights.

### 3. Trailing-12-month turnover is a soft Auditor-surfaced metric, not a Policy Engine rule

A hard turnover ceiling would create a new failure mode: a legitimate thesis-death sell with breaking-news urgency blocked because earlier-quarter unrelated activity consumed the budget. This is precisely the kind of sell the system most needs to permit. The per-cycle sell triggers (2 thesis-death/quarter, ceiling-breach trims, sleeve retirement) already bound aggregate sell behaviour from below; adding a turnover ceiling adds little safety and removes meaningful flexibility.

Instead, trailing-12-month turnover is computed by Python every cycle and rendered as a row in the Auditor's deterministic message, with a visible warning when it exceeds 15%. Cross-cycle governance is the human-in-the-loop's job by design; the Auditor's role is to make the relevant number visible at approval time.

### 4. CB-001 and CYC-003 cover non-overlapping failure modes despite apparent redundancy

Both rules check that the cycle does not deploy too much capital. They are not duplicates:

- **CB-001** enforces the cash buffer floor *as math*: post-execution cash must remain ≥ $50. It fires when the Analyst is too aggressive — an honest case of "we wanted to deploy more than we should." The remediation is `INSUFFICIENT_CASH_BUFFER` and a cash rollover.
- **CYC-003** enforces structural consistency: the order set must not claim to deploy more dollars than the cycle was given (with 1.1× slack for fractional-fill rounding). It fires when the order builder has produced an impossible cycle — a bug signature. The remediation is `CYCLE_NOTIONAL_OVERCOMMIT` and a code investigation.

Logging them separately means an operator looking at the audit trail can tell at a glance whether the prior failure was "the Analyst pushed too hard" or "something is wrong with the code." Collapsing them into one rule would erase that signal.

### 5. Bootstrap cycle is exempt from MIN-001 (per-order minimum) but never from MAX-001 or any circuit breaker

The Bootstrap cycle's job is to establish breadth — one initial position per sector — and it must do this on a single $1,000 deposit. Per-sector seeds at GICS-11 granularity work out to ~$90 each and clear MIN-001 ($25) easily, but a future variant that seeds more positions could legitimately fall under $25. MIN-001's failure mode (runaway micro-orders, slippage dominance) doesn't apply to a one-time breadth-establishment event with hand-chosen seeds.

MAX-001 and the cycle circuit breakers (CYC-001/002/003) apply unchanged. The runaway-cycle and structural-bug failure modes those rules guard against are independent of whether the cycle is Bootstrap or normal.

## Considered Options

- **Symmetric hard wash-sale rejection on both legs.** Rejected — blocks the highest-priority sell type (thesis-death) for the lowest-value benefit (deferring tax timing).
- **Symmetric warn-only wash-sale enforcement.** Rejected — silently allows automated DCA cycles to re-buy a recently loss-sold ticker, the most preventable wash-sale shape.
- **Cash buffer as part of the 45/45/10 base.** Rejected — induces permanent under-allocation drift and couples a tunable operational parameter to investment targets.
- **Hard turnover ceiling at 20%.** Rejected — blocks legitimate urgent sells based on unrelated earlier activity. The human-in-the-loop is the correct governor for cross-cycle judgment.
- **Single combined "cycle dollar limit" rule replacing CB-001 + CYC-003.** Rejected — collapses two distinct failure-mode signals (math vs. bug) into one ambiguous reject code.
- **MIN-001 applies to Bootstrap.** Rejected — would force Bootstrap into fewer positions than the sector-breadth design intends.

## Consequences

- The Policy Engine has two reject-code families (`INSUFFICIENT_*` for math-edge cases, `CYCLE_*` for structural/bug signatures) that must be honoured by the Auditor's reject-rendering and by any future operator runbook.
- The Auditor's deterministic template grows two metric rows that Python computes every cycle: trailing-12-month turnover, and a wash-sale-warning row when WS-001b is triggered. Both must be Python-rendered, not LLM-generated, to honour the "no numbers from the LLM in the human-facing message" invariant (ADR-0004).
- `metrics.py` must compute drift on `total_market_value - cash_buffer_floor`, not on `total_market_value`. The buffer value used is the *floor* ($50), not whatever cash happens to be present — so a cycle holding $300 of un-deployed cash mid-month doesn't artificially under-report drift.
- The Bootstrap cycle's Policy Engine pass receives a `mode=bootstrap` flag that disables MIN-001. All other rules are evaluated normally. The flag is set by the cycle orchestrator, not derivable from order content, so a non-Bootstrap cycle cannot impersonate Bootstrap to bypass MIN-001.
- Specific dollar thresholds ($50, $25, $250, $2, 1.1×, 15%, 15 orders) live in `CONTEXT.md` and are config-tunable without invalidating this ADR. Changes to *shapes* (e.g. making WS-001b a hard reject, or making the buffer part of allocation math) would require a new ADR superseding this one.
