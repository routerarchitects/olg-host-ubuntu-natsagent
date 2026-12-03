# `olg-host-ubuntu-natsagent`

Ubuntu host NATS agent and appliance health aggregator for OLG.

## Purpose & Separation of Concerns

`olg-host-ubuntu-natsagent` monitors Ubuntu host-level health and aggregates component health reports from VMs/containers (such as `vyos`) over NATS using [`olg-nats-agent-core`](https://github.com/Telecominfraproject/olg-nats-agent-core).

- **VyOS NATS Agent (`olg-server-vyos-client-natsagent`)** owns VyOS-specific configuration, network checks (`dns-local`, `dns-remote`, `dhcp-local`, `dhcp-remote`), and VyOS control-plane health (`health.vyos`).
- **Host NATS Agent (`olg-host-ubuntu-natsagent`)** owns Ubuntu host-level health (host disk, memory, NATS/JetStream/KV, critical host services) and aggregates component health reports into an appliance-wide view (`health.appliance`).
- **uCentral Client (`olg-ucentral-client`)** subscribes to `health.<target>` (e.g., `health.appliance`) and bridges it to the uCentral cloud `healthcheck` notification.

See [SPEC.md](./SPEC.md) for the full technical specification.
