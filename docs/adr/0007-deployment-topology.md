---
status: accepted
---

# Deployment: single t4g.small EC2, self-hosted PostgreSQL, with documented path to ECS/RDS

The deployment must run two long-running processes (Slack listener + watchdog), one scheduled monthly job (the cycle), and expose exactly one inbound HTTPS endpoint (signed-URL kill switch). Steady-state load is near-zero; the monthly burst is order-of-magnitude minutes. AWS Secrets Manager + IAM Instance Profile is already committed (ADR pre-dates Net alpha framing) and is preserved.

The dominant constraint is Net alpha drag: at $1k/mo DCA, every $10/mo of infra subtracts ~1% from the active sleeve's headline performance. Cloud-native options (ECS Fargate + RDS + API Gateway + EventBridge) come in around $30–50/mo on this load profile, which is a 3–5% perpetual drag for marginal architectural benefit at single-user scale.

The chosen shape:

- **Single `t4g.small` EC2 instance** (ARM Graviton, 2 vCPU, 2 GiB RAM, ~$12/mo on-demand in `us-east-1`). Reserved instance pricing brings this lower if the system survives its first 12 months.
- **PostgreSQL 16 self-hosted on the same instance** via the OS package. The dataset is small (audit trail + cached API data + memory state — well under 5 GiB for the first several years). Co-location removes RDS's ~$13/mo `db.t4g.micro` baseline plus storage/IOPS charges.
- **`systemd` for everything.** Two `systemd` services (Slack listener + watchdog) with `Restart=on-failure`. One `systemd` timer fires the monthly cycle. No supervisor daemon, no container runtime — `systemd` already does both jobs.
- **`Caddy` as the inbound reverse proxy** on port 443 with automatic Let's Encrypt. Single subdomain points at the kill-switch endpoint; everything else is rejected.
- **`pg_dump` to S3** nightly via a third `systemd` timer. S3 lifecycle policy expires backups after 90 days. Backup restore procedure documented in `docs/runbook.md` (to be authored alongside implementation).
- **AWS Secrets Manager + IAM Instance Profile** retained as decided. App fetches secrets at process start via the attached role; no `.env` file on disk.

The deployment is intentionally legible — one host, one OS-level process manager, one database. Migration to ECS/RDS/EventBridge is the documented escape hatch, not the starting point.

## Migration Trigger to Cloud-Native (Option C)

The system migrates from this shape to ECS Fargate + RDS when **any** of the following becomes true:

1. Audit trail size exceeds 50 GiB or write rate exceeds what a single t4g.small can sustain alongside the cycle workload.
2. The monthly cycle's peak memory footprint exceeds 1.5 GiB (leaves no headroom on a 2 GiB box).
3. Multi-AZ durability becomes a requirement (e.g. the system is extended beyond a single user or starts handling third-party capital).
4. The signed-URL endpoint sees adversarial traffic that warrants WAF + managed TLS termination beyond what Caddy + a security group can absorb.

None of these are expected in the first 24 months of operation.

## Considered Options

- **Bare-minimum VPS (Hetzner / Linode / DigitalOcean, ~$5–10/mo).** Rejected. Secrets Manager + IAM Instance Profile is already committed; running on a non-AWS host means either dropping that decision or building a secrets-bridging hack. The $5–10/mo savings against a $1k/mo DCA is sub-1% drag — not enough to justify undoing a deliberate prior decision.
- **Conservative AWS — t4g.small + self-hosted PostgreSQL.** Chosen.
- **Cloud-native AWS — ECS Fargate + RDS + Lambda + API Gateway + EventBridge (~$30–50/mo).** Rejected as a starting point. ~3–5% perpetual Net alpha drag for benefits (managed HA, autoscaling) that single-user monthly-cadence workload does not need. Documented as the migration target if scale demands it.
- **Lambda for the cycle + small EC2 for the listener.** Rejected. The 15-minute Lambda limit is a real risk for cycles that may grow with portfolio size and added agent phases; splitting state between EC2-local PostgreSQL and Lambda invocations doubles the failure modes for marginal cost savings.

## Consequences

- **Single point of failure.** Host death = full outage. Mitigated by `pg_dump` to S3 + a documented rebuild runbook. Acceptable because the system's worst-case outage cost is one missed monthly DCA cycle, which is recoverable.
- **No automated failover.** AZ outage during the monthly cycle blocks execution; the cycle re-runs on the next scheduled fire or on manual trigger after recovery. The 72h approval window + cash rollover already absorb missed cycles cleanly.
- **PostgreSQL upgrades are an operator chore.** Major-version upgrades require manual `pg_upgrade` on the host; on RDS this would be a click. Accepted — Postgres majors are roughly annual and have ~10 years of support each.
- **Operator must hold the keys to the host.** SSH key management, OS patching, and Caddy/PostgreSQL package updates are now in scope. Unattended security updates via `unattended-upgrades` cover the OS layer.
- **Cost ceiling is firm at ~$25/mo.** If the deployment table totals materially above $25/mo, that is a signal to revisit the topology rather than absorb the drag.
