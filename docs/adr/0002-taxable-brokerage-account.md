---
status: accepted
---

# Account type is a taxable individual brokerage

The system runs in a taxable Alpaca brokerage account, not a Roth or Traditional IRA. This makes the wash sale rule (WS-001), short-term vs long-term hold-period rules, round-trip tracking, cost basis, and tax-lot selection load-bearing parts of the Policy Engine — not theatre.

## Considered Options

- **Roth IRA.** Rejected. The 2026 Roth contribution limit (~$7,500 under 50) is below the system's $12,000/yr DCA, so deposits would hit the cap in month 8 and force a second account anyway. The tax-aware Policy Engine rules already in the spec would become no-ops.
- **Traditional IRA.** Rejected for the same contribution-cap reason, with the added downside that withdrawals are taxable and there's no Net alpha advantage over taxable in the project's evaluation horizon.
- **Taxable individual brokerage.** Chosen. No contribution cap, all Policy Engine tax rules have teeth, opens tax-loss harvesting as a future enhancement, and matches Alpaca's flagship paper-to-live trading path with the least friction.

## Consequences

- The Policy Engine retains WS-001, hold-period rules, and round-trip tracking as real enforcement, not placeholders.
- A cost-basis / tax-lot selection mechanism must be designed when sell logic is introduced (FIFO vs specific-lot — open question, see future ADR).
- Year-end 1099-B reconciliation is an operational concern; the audit trail must be sufficient to verify broker tax forms.
- Tax-loss harvesting is a legitimate future feature; not in initial scope but the design should not preclude it.
