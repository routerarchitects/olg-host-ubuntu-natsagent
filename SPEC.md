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
| `host-services` | Verify critical host systemd units are active | `systemctl is-active` (native) or read-only systemd D-Bus `GetUnit`/`ActiveState` query (containerized) for configured units (e.g., `nats-server`, `ucentral-client`) | `2s` | `pass`: all required units `active`; `fail`: any unit `inactive`/`failed`; `unknown`: D-Bus/`systemctl` unavailable |

### Deployment Model (`native` vs. `containerized`)
- **Primary (Recommended): Native systemd service** on the Ubuntu host (running as a dedicated non-root user with systemd hardening), giving direct access to host filesystems, `/proc/meminfo`, `systemctl is-active`, and local NATS without exposing host sockets to a container.
- **Containerized (Optional):** If deployed in a container:
  - Mount `/proc` read-only and mount only the specific filesystem paths/mountpoints required for `Statfs` (avoid mounting the entire host `/` rootfs).
  - For `host-services`, run the container as an unprivileged non-root UID and rely on D-Bus/polkit policy to permit only read-only unit-state queries (`GetUnit` / `ActiveState`) on `/run/dbus/system_bus_socket` (never rely on `:ro` on the Unix socket for authorization, and avoid `--privileged` or `/var/run/docker.sock`); if D-Bus access is not provided, mark `host-services` as `unknown` with `reason: "dbus_unavailable"`.

---

### 2.2 Component Aggregation (`health.<component>` → `health.appliance`)

- **Input Subjects:** Subscribes via `agentcore.SubscribeHealth` to each configured component target (e.g., `vyos` on `health.vyos`).
- **Output Subject:** Publishes merged `agentcore.HealthEnvelope` via `agentcore.PublishHealth` to a distinct target (default `appliance` on `health.appliance`) so the aggregator never subscribes to its own output.
- **UUID Ownership:** Preserves the applied configuration `UUID` from the configured primary config owner (e.g., `vyos`), falling back to `""` only before any configuration has ever been observed. If the primary component becomes unavailable/expired after a non-empty `UUID` was received, **retain the last known applied `UUID`** (never revert to `""` / `0`).
- **Silent / Expired Components:** Each component's expiry threshold is `2 × component.IntervalSeconds` (defaulting to `240s` before the first report arrives), measured using **local reception time** (`now - receivedAt`) so clock skew between host and component does not cause false expiry.
  - **Out-of-order protection:** Ignore incoming reports whose producer `Timestamp` is older than the latest accepted report from that component.
  - If a component has **never reported** or its last report is **expired**, emit `system["component-<target>"]` (e.g., `component-vyos`) with `status: "fail"` (for mandatory components like `vyos`) or `status: "unknown"` (for optional components) and `reason: "component_unavailable"`, instead of omitting the component or replaying stale `pass` results.
  - If a fresh report is present, emit `system["component-<target>"]` with `status: "pass"` and merge its `network` and `system` checks into `agentcore.HealthPayload`.
- **Payload Merging:** Combines component `agentcore.HealthPayload` (`network` and component `system` checks) with host `system` checks (`host-disk`, `host-memory`, `nats`, `jetstream`, `kv`, `host-services`) into `agentcore.HealthPayload`. Key names are deterministic: prefixing is determined by the **configured deployment** (e.g., `len(components) > 1` always prefixes component checks with `<target>.<check>`), never by which components are currently online. The `component-*` key prefix is reserved exclusively for aggregator-generated availability checks. If the merged `HealthEnvelope` exceeds `agentcore`'s effective size limit, **reject/drop publication and log an error** rather than silently truncating checks.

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

- **Default & Dynamic Reporting Interval:** Starts at the OLG-local default of `120s` (2 minutes), and dynamically aligns to the primary component's `HealthEnvelope.IntervalSeconds` (if `>= 60`). When `SubscribeHealth` receives a primary component report with a changed `IntervalSeconds` (or changed `UUID`), **immediately wake/reset the aggregator's reporting ticker** to the new interval and trigger an immediate publish cycle rather than waiting for the old ticker to expire. Retain the last known `IntervalSeconds` during temporary component unavailability rather than reverting to `120s`. Set `IntervalSeconds` on the outgoing `health.appliance` envelope.
- **Single Non-Overlapping Loop:** Run collection, merge, and `PublishHealth` synchronously inside one cancellable loop; never launch overlapping cycles.
- **Startup Jitter & Initial Grace Window:** Wait a bounded randomized jitter (e.g., `15–25s`) before the first `health.appliance` publish so components like `vyos` (which publish immediately after `0–15s` startup jitter) can deliver their initial report before `component-vyos` is evaluated.
- **Concurrent Collection & Whole-Cycle Deadline:** Execute independent host `system` probes **concurrently** (each bounded by its `1–2s` per-check timeout) within a `15s` whole-cycle deadline (`cycleCtx`). Individual check failures/timeouts do not abort other checks.
- **Missed Ticks & Cancellation:** Skip missed ticks (no backlog). On **agent shutdown** (`parentCtx.Done()`), abort in-flight probes immediately and exit cleanly without publishing partial reports. If only the `15s` `cycleCtx` deadline expires while running, mark unfinished probes as `unknown` (`reason: "probe_timeout"`) and still publish so an unhealthy appliance is not silenced.
- **NATS Reconnect:** Drop reports if NATS is disconnected during a tick (no buffering/replay); resume with fresh observations on the next tick.
