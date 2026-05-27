---
status: accepted
---

# Control surface: Slack primary, email out-of-band, signed-URL kill switch

Slack as the sole control surface had three undefined failure classes: liveness (outages, vacation, dead listener), out-of-band visibility (system events that occur outside an approval flow), and out-of-band control (the human needs to stop the system but cannot reach Slack). Solving all three through Slack alone is not possible; not solving them leaves the human-in-the-loop guarantee fragile.

The design adds two minimal channels around the Slack primary:

- **Email** as a one-way, read-only notification channel for heartbeat failures, executions, kill-switch activations, and thesis-death sell proposals. Email is intentionally read-only — it cannot accept commands because email is too easy to spoof for command authority.
- **A signed-URL kill switch** — a single-use, 24-hour-expiring HTTPS URL embedded in every approval message and notification email. Visiting it flips the kill-switch flag in PostgreSQL. This adds one inbound HTTP endpoint to the deployment.

Plus operational defences:

- **72-hour approval window.** Silence after 72h logs `SKIPPED_NO_APPROVAL` and the cash rolls into the next cycle (capped at 2× the monthly DCA).
- **Slack-listener heartbeat + watchdog.** Listener writes to PostgreSQL every 60s; watchdog checks every 5 min; email + restart on staleness.
- **Local CLI kill-switch script** in the repo as the last-resort SSH-into-the-host path.

## Considered Options

- **Slack only.** Rejected — single point of failure for the human-in-the-loop guarantee.
- **Slack + SMS (Twilio).** Rejected — Twilio costs money, requires phone-number verification, adds another vendor for marginal value over email + signed URL.
- **Slack + email + signed-URL kill switch.** Chosen.
- **Web UI.** Rejected — doubles scope; the project's design intent is "Slack + Python."
- **Multi-factor approval (two humans / hardware key).** Rejected — single-user personal system.

## Consequences

- The deployment must expose one inbound HTTP endpoint (for the signed URL). Otherwise the system is outbound-only.
- The deployment must be able to send email — adds a dependency on an SMTP provider (Gmail SMTP with app password is acceptable for v1; Mailgun/SES if scale grows).
- The watchdog and the cycle scheduler are conceptually independent of the Slack listener — they must run even if the listener is wedged. This shapes the deployment process topology.
- Slack workspace compromise = system compromise. This is an accepted residual risk; mitigated outside the system via Slack 2FA and password hygiene.
- The signed-URL token store needs single-use semantics (used tokens cannot be replayed). One-row-per-token in PostgreSQL with an `is_consumed` flag and a TTL check on read.
