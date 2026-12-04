# `olg-host-ubuntu-natsagent` — Technical Specification

## 1. Overview & Design Goals

`olg-host-ubuntu-natsagent` is a **request-driven** Ubuntu host NATS agent and appliance health aggregator. It:

1. Listens for component health reports published by VMs/containers (e.g., `health.vyos`) and retains only the latest valid report per component.
2. Registers a NATS request/reply handler on `health.get.appliance`.
3. Upon receiving a health request from `olg-ucentral-client`, concurrently collects Ubuntu host-level health, aggregates the latest component reports, calculates appliance sanity, and returns the consolidated `agentcore.HealthEnvelope`.

All shared NATS envelopes, payload schemas, validation, and transport APIs come from `olg-nats-agent-core` (`agentcore`).

---

## 2. Request-Driven Health Aggregation Specification

### 2.1 Host-Level (`system`) Collector Contracts

*Note:* The Core NATS connectivity check is **not** performed by `olg-host-ubuntu-natsagent`; `olg-ucentral-client` handles Core NATS failure reporting directly.

| Check | Objective | Data Source / Probe | Timeout | `pass` / `fail` / `unknown` Criteria |
| --- | --- | --- | --- | --- |
| `host-disk` | Verify sufficient free space on host filesystems | `syscall.Statfs` on `/` and `/var/log` (or specific mounted host paths when containerized) | `1s` | `pass`: all checked mounts `< 90%` used; `fail`: any mount `>= 90%` used; `unknown`: `Statfs` error |
| `host-memory` | Verify Ubuntu host is not under critical memory pressure | `/proc/meminfo` (`MemAvailable / MemTotal`) | `1s` | `pass`: `MemAvailable > 10%` of `MemTotal`; `fail`: `MemAvailable <= 10%`; `unknown`: `/proc/meminfo` unreadable |
| `jetstream` | Verify JetStream API responsiveness | `js.AccountInfo()` | `2s` | `pass`: `AccountInfo` succeeds; `fail`: timeout, JetStream error, or JetStream context unavailable |
| `kv` | Verify desired-config KV bucket accessibility | `kv.Status()` | `2s` | `pass`: `Status()` succeeds; `fail`: bucket missing, timeout, or KV handle unavailable |
| `host-services` | Verify critical host systemd units are active | `systemctl is-active` (native) or read-only systemd D-Bus `GetUnit`/`ActiveState` query (containerized) for configured units (e.g., `nats-server`, `ucentral-client`) | `2s` | `pass`: all required units `active`; `fail`: any unit `inactive`/`failed`; `unknown`: D-Bus/`systemctl` unavailable |

### Deployment Model (`native` vs. `containerized`)
- **Primary (Recommended): Native systemd service** on the Ubuntu host (running as a dedicated non-root user with systemd hardening), giving direct access to host filesystems, `/proc/meminfo`, `systemctl is-active`, and local NATS without exposing host sockets to a container.
- **Containerized (Optional):** If deployed in a container:
  - Mount `/proc` read-only and mount only the specific filesystem paths/mountpoints required for `Statfs` (avoid mounting the entire host `/` rootfs).
  - For `host-services`, run the container as an unprivileged non-root UID and rely on D-Bus/polkit policy to permit only read-only unit-state queries (`GetUnit` / `ActiveState`) on `/run/dbus/system_bus_socket` (never rely on `:ro` on the Unix socket for authorization, and avoid `--privileged` or `/var/run/docker.sock`); if D-Bus access is not provided, mark `host-services` as `unknown` with `reason: "dbus_unavailable"`.

---

### 2.2 Component Aggregation (`health.<component>` → `health.get.appliance`)

- **Component Subscriptions:** Subscribes via `agentcore.SubscribeHealth` to each configured component target (e.g., `vyos` on `health.vyos`) and retains **only the latest valid received report** per component (no producer-timestamp ordering or rejection logic).
- **UUID Ownership:** Preserves the applied configuration `UUID` from the configured primary config owner (e.g., `vyos`), falling back to `""` only before any configuration has ever been observed. If the primary component becomes unavailable/expired after a non-empty `UUID` was received, **retain the last known applied `UUID`** (never revert to `""` / `0`).
- **Silent / Expired Components:** Each component's expiry threshold is `2 × component.IntervalSeconds` (computed with overflow-safe duration arithmetic, defaulting to `240s` before the first report arrives), measured using **local reception time** (`now - receivedAt`).
  - If a component has **never reported** or its last report is **expired**, emit `system["component-<target>"]` (e.g., `component-vyos`) with `status: "fail"` (for mandatory components like `vyos`) or `status: "unknown"` (for optional components) and `reason: "component_unavailable"`, instead of omitting the component or replaying stale `pass` results.
  - If a fresh report is present, emit `system["component-<target>"]` with `status: "pass"` and merge its `network` and `system` checks into `agentcore.HealthPayload`.
- **Payload Merging:** Combines component `agentcore.HealthPayload` (`network` and component `system` checks) with host `system` checks (`host-disk`, `host-memory`, `jetstream`, `kv`, `host-services`) into `agentcore.HealthPayload`. Key names are deterministic: prefixing is determined by the **configured deployment** (e.g., `len(components) > 1` always prefixes component checks with `<target>.<check>`), never by which components are currently online. All host-owned keys (`component-*`, `host-*`, `jetstream`, `kv`) are reserved exclusively for the host aggregator; component checks using reserved keys are rejected/ignored and never overwrite host checks. If the merged `HealthEnvelope` exceeds `agentcore`'s effective size limit, **reject/drop the reply and log an error** rather than silently truncating checks.

---

### 2.3 Sanity Score Calculation

$$\text{Sanity} = \text{round}\left(\frac{\text{Passed checks}}{\text{Applicable checks}} \times 100\right)$$

- `pass`: included in denominator, counts as passed.
- `fail` / `unknown`: included in denominator, counts as failed.
- `disabled` / `skipped`: excluded from denominator.
- If `Applicable == 0`, report `0`.
- If any mandatory `system` check (host or any mandatory component, including its `component-<target>` availability check) is `fail` or `unknown`, cap `Sanity` at `50` (`min(rawScore, 50)`).

---

### 2.4 Request/Reply Lifecycle (`health.get.appliance`)

- **No Periodic Loop or Caching:** `olg-host-ubuntu-natsagent` has **no** periodic reporting loop, reporting timer, startup jitter, dynamic interval management, periodic `health.appliance` publication, cached appliance health report, retry logic, or persistent health storage.
- **Request Handler:** Registers a NATS request/reply handler on `health.get.appliance`.
- **Concurrent Collection & Bounded Deadline:** Upon receiving a request, executes independent host `system` collectors **concurrently** within a bounded **`15s` collection deadline** (`cycleCtx`), aggregates the latest component reports, calculates appliance `Sanity`, and replies with the consolidated `agentcore.HealthEnvelope`.
- **Cancellation & Timeout:** On **agent shutdown** (`parentCtx.Done()`), abort in-flight probes without replying. If only the `15s` `cycleCtx` deadline expires while running, mark unfinished host probes as `unknown` (`reason: "probe_timeout"`) and still reply so an unhealthy appliance is not silenced.
