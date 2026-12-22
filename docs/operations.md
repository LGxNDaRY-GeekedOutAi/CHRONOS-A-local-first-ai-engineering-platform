# CHRONOS — Autonomous Operations

*How the platform monitors itself, heals itself, and alerts you from outside — without ever taking unapproved action on your machine.*

---

## 1. Three Monitors, Three Mandates

| Monitor | Watches | May do | May never do |
| --- | --- | --- | --- |
| **Sentinel** | Your computer: event logs, processes, ports, disk headroom, hardware telemetry | Detect anomalies, learn baselines, deduplicate alerts, prepare suggested runbooks | Change the system or run a repair without explicit operator approval |
| **Watchdog** | CHRONOS itself: heartbeats, scheduler lag, database integrity, stuck turns, leaked leases, failing tools, provider errors | Invoke deterministic, pre-tested healers within bounded attempts, auto-quarantine misbehaving healers | Invent new repairs, exceed attempt caps, or touch operator data |
| **Watchman** | The whole machine, from a *second* computer | Ping the control plane, run canary probes, page you directly (push, messaging, email) | Remediate anything — it is strictly detection and paging |

Together they answer the three questions most agent platforms cannot: *Is my computer healthy? Is the agent healthy? Is the computer even on?*

## 2. Sentinel in Detail

- **Rolling baselines.** Per-metric baselines are learned continuously, so "unusual" means unusual *for your machine*, not a generic threshold.
- **Alert deduplication.** Fifty identical minor glitches in five minutes become one clean alert with a count, not fifty pages.
- **Correlation & history.** Alerts correlate against past incidents, so recurring problems surface as patterns.
- **Runbooks, gated.** Sentinel can prepare a suggested remediation runbook — but execution always requires your explicit approval, and dry-run previews show exactly what would change.

## 3. Watchdog in Detail

- **Deterministic healers only.** Watchdog picks from a small shelf of pre-tested repairs. A model may choose *which* safe repair to try; it can never write or invent repair code.
- **Bounded attempts with verification.** Each heal is capped, and every attempt is followed by a verification check. If the problem persists, Watchdog stops and pages you.
- **Fail-closed quarantine.** A healer that crashes or times out is locked away automatically, so a broken fix can never keep failing in a loop.
- **Schema-aware.** Watchdog continuously verifies the platform's own database schema matches the version the running code expects, catching upgrade drift before it corrupts state.

## 4. Watchman in Detail

- **Zero dependencies.** A single standalone script using only built-in tools — no CHRONOS install needed on the second machine.
- **Two-signal diagnosis.** It distinguishes "the application crashed, the computer is up" from "the whole machine went dark" by combining a control-plane ping with a canary probe.
- **Direct paging.** Alerts go straight from the second machine to you — push notification, messaging, or email — so a dead primary host cannot silence the alarm.

## 5. Approvals: The Human in the Loop

High-consequence operations surface in a unified **approval queue** with:

- **Argument-bound approvals.** An approval is bound to the exact arguments of the specific request — approving one action does not authorize a different action on the same tool.
- **Dry-run previews.** You see precisely what would change before you decide.
- **One-shot and scoped grants.** Approvals expire, and session-scoped grants are keyed to normalized arguments with expiry — never a blanket pass for a tool.
- **Mobile approvals.** Pending approvals can be answered from the mobile companion over a private network.

## 6. Scheduling & Reactive Triggers

Recurring jobs (cron-style) and reactive triggers (file changes, non-invasive git branch/commit polling) run through the control plane with durable run state, lease-based single-writer guarantees, and retry/status tracking. A scheduled job survives restarts; its history is queryable; its runs are cancellable mid-flight.

## 7. The Operations Dashboard

The operations workspace surfaces all of the above in one place: live gateway and provider health, alert timelines, healer activity, quarantine state, scheduled jobs, GPU workload visibility, and the approval queue — with one-click handoffs into the coding workspace for "fix it" follow-ups.

---

*See also: [Security & Privacy](security_and_privacy.md) · [Technical Overview](technical_overview.md) · [Product Guide](product_guide.md)*