# `olg-host-ubuntu-natsagent` — Technical Specification

## 1. Overview & Design Goals

`olg-host-ubuntu-natsagent` is the Ubuntu host NATS agent and appliance health aggregator. It:

1. Collects **Ubuntu host-level** health.
2. Subscribes to **component health reports** published by VMs/containers (e.g., `health.vyos`).
3. Merges host and component health into a single **appliance-level** health report published to a distinct NATS subject (e.g., `health.appliance`) for consumption by `olg-ucentral-client`.

All shared NATS envelopes, payload schemas, and transport APIs come from `olg-nats-agent-core` (`agentcore`).

---

## 2. Health Pipeline Specification

### 2.1 Host-Level (`system`) Collector Contracts

| Check | Objective | Data Source / Probe | Timeout | `pass` / `fail` / `unknown` Criteria |
| --- | --- | --- | --- | --- |
| `host-disk` | Verify sufficient free space on host filesystems | `syscall.Statfs` on `/` and `/var/log` (or mounted host rootfs when containerized) | `1s` | `pass`: all checked mounts `< 90%` used; `fail`: any mount `>= 90%` used; `unknown`: `Statfs` error |
| `host-memory` | Verify Ubuntu host is not under critical memory pressure | `/proc/meminfo` (`MemAvailable / MemTotal`) | `1s` | `pass`: `MemAvailable > 10%` of `MemTotal`; `fail`: `MemAvailable <= 10%`; `unknown`: `/proc/meminfo` unreadable |
| `nats` | Verify local NATS connection | `agentcore` client `Health()` / `Connected` | `1s` | `pass`: connected; `fail`: disconnected or error; `unknown`: client uninitialized |
| `jetstream` | Verify JetStream API responsiveness | `js.AccountInfo()` | `2s` | `pass`: `AccountInfo` succeeds; `fail`: timeout or JetStream error; `unknown`: JetStream context unavailable |
| `kv` | Verify desired-config KV bucket accessibility | `kv.Status()` | `2s` | `pass`: `Status()` succeeds; `fail`: bucket missing or timeout; `unknown`: KV handle unavailable |
| `host-services` | Verify critical host systemd units are active | `systemctl is-active` for configured units (e.g., `nats-server`, `ucentral-client`) | `2s` | `pass`: all required units `active`; `fail`: any unit `inactive`/`failed`; `unknown`: `systemctl` unavailable |

*Containerized deployment note:* When running inside a container, mount host `/proc` and host filesystem paths read-only (e.g., `/:/hostfs:ro`) so `host-disk` and `host-memory` measure the Ubuntu host rather than the container overlay.

---

### 2.2 Component Aggregation (`health.<component>` → `health.appliance`)

- **Input Subjects:** Subscribes via `agentcore.SubscribeHealth` to each configured component target (e.g., `vyos` on `health.vyos`).
- **Output Subject:** Publishes merged `agentcore.HealthEnvelope` via `agentcore.PublishHealth` to a distinct target (default `appliance` on `health.appliance`) so the aggregator never subscribes to its own output.
- **UUID Ownership:** Preserves the applied configuration `UUID` from the configured primary config owner (e.g., `vyos`), falling back to `""` before first configuration.
- **Silent / Expired Components:** If an expected component has not published a snapshot within `2 × reporting_interval` (default `240s`), mark its checks/component status as `unknown` (or `fail` if configured as mandatory) rather than replaying stale `pass` results.
- **Payload Merging:** Combines component `agentcore.HealthPayload` (`network` and component `system` checks, prefixed or namespaced on collision) with host `system` checks into `agentcore.HealthPayload`.

---

### 2.3 Sanity Score Calculation

$$\text{Sanity} = \text{round}\left(\frac{\text{Passed checks}}{\text{Applicable checks}} \times 100\right)$$

- `pass`: included in denominator, counts as passed.
- `fail` / `unknown`: included in denominator, counts as failed.
- `disabled` / `skipped`: excluded from denominator.
- If `Applicable == 0`, report `0`.
- If any mandatory `system` check (host or primary component) fails, cap `Sanity` (e.g., `<= 50`).

---

### 2.4 Lifecycle & Intervals

- **Default Reporting Interval:** OLG-local default of `120s` (2 minutes).
- **Single Non-Overlapping Loop:** Run collection, merge, and `PublishHealth` synchronously inside one cancellable loop; never launch overlapping cycles.
- **Startup Jitter:** Wait a bounded randomized jitter (`0–15s`) before the first report.
- **Whole-Cycle Deadline:** Bound each cycle with a `15s` context deadline; individual check failures/timeouts do not abort other checks.
- **Missed Ticks & Cancellation:** Skip missed ticks (no backlog); on `ctx.Done()`, abort in-flight probes and exit cleanly without publishing partial reports.
- **NATS Reconnect:** Drop reports if NATS is disconnected during a tick (no buffering/replay); resume with fresh observations on the next tick.
