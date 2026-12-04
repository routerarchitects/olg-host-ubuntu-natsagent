# `olg-host-ubuntu-natsagent`

Ubuntu host NATS agent and request-driven appliance health aggregator for OLG.

## Purpose & Separation of Concerns

`olg-host-ubuntu-natsagent` monitors Ubuntu host-level health on demand and aggregates component health reports from VMs/containers (such as `vyos`) over NATS using [`olg-nats-agent-core`](https://github.com/Telecominfraproject/olg-nats-agent-core).

- **VyOS NATS Agent (`olg-server-vyos-client-natsagent`)** owns VyOS-specific configuration, network checks (`dns-local`, `dns-remote`, `dhcp-local`, `dhcp-remote`), and VyOS control-plane health (`health.vyos`).
- **Host NATS Agent (`olg-host-ubuntu-natsagent`)** handles NATS request/reply on `health.get.appliance`: upon request, it collects Ubuntu host-level health (host disk, memory, JetStream, KV, critical host services), merges the latest component health reports, computes appliance sanity, and returns the consolidated `HealthEnvelope`.
- **uCentral Client (`olg-ucentral-client`)** owns the appliance health reporting timer, requests health from `health.get.appliance`, handles Core NATS failure reporting, and sends `healthcheck` notifications to the cloud.

See [SPEC.md](./SPEC.md) for the full technical specification.
