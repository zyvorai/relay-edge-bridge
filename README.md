<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/relay-edge-banner-dark.png">
  <img src="docs/social/relay-edge-banner-light.png" width="840" alt="Relay Edge: bridge field protocols to events. Modbus, MQTT and HTTP, spooled through outages.">
</picture>

[![CI](https://github.com/zyvorai/relay-edge-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/relay-edge-bridge/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/relay-edge-bridge?label=release&color=0071e3)](https://github.com/zyvorai/relay-edge-bridge/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Guide](docs/guide.md) &nbsp;·&nbsp; [Architecture](docs/architecture.md) &nbsp;·&nbsp; [Operator console](relay-edge-console/)

</div>

Relay Edge converts physical and IoT protocols into a CloudEvents-compatible envelope, spools events on disk during WAN loss, forwards them to any Relay-compatible HTTP endpoint, and translates normalized actions back to devices.

## Quickstart

```bash
git clone https://github.com/zyvorai/relay-edge-bridge.git && cd relay-edge-bridge
docker compose up --build
```

This starts `relay-edge` on `:8080`, a mock Relay sink on `:8081`, a Modbus simulator on `:1502`, an MQTT broker simulator on `:1883` and an MQTT sensor publisher. In another shell:

```bash
curl http://127.0.0.1:8080/metrics
./scripts/action-demo.sh     # writes a Modbus setpoint
```

Example response:

```json
{"status":"verified","verified":true,"event_id":"..."}
```

For Modbus, `verified=true` means the register was read back after the write and matched the requested value. It does **not** mean the physical machine completed the real-world operation.

To run without Docker, see the [guide](docs/guide.md#quick-start-without-docker).

## What you get

| Capability | Status | Notes |
|---|---|---|
| HTTP ingest | Working | Arbitrary JSON sensor/device payloads |
| Modbus TCP read | Working | FC3/FC4, typed/scaled registers |
| Modbus TCP write | Working | FC6 + read-after-write verification |
| MQTT 3.1.1 subscribe | Working | QoS 0, `+`/`#` broker filters |
| MQTT command publish | Working | QoS 0; correctly reported as executed, not physically verified |
| Durable store-and-forward | Working | Atomic filesystem spool, no database dependency |
| Modbus simulator | Working | Dynamic temperature/pressure/RPM + writable setpoint |
| MQTT broker simulator | Working | Small CI/dev broker supporting CONNECT/SUBSCRIBE/PUBLISH/PING |
| MQTT sensor simulator | Working | Dynamic industrial telemetry |
| HTTP sensor simulator | Working | Dynamic industrial telemetry |
| Kubernetes deployment | Included | PVC, probes, non-root, NetworkPolicy skeleton |
| systemd deployment | Included | Hardened unit for bare Linux gateways |
| OPC-UA | Optional plugin | Separate Go submodule using `gopcua` |

The base module is **stdlib-only** and builds without downloading dependencies.

## How it works

```text
 PLC / sensor / camera / gateway
            |
   Modbus / MQTT / OPC-UA / HTTP
            |
       relay-edge
   normalize + spool + actions
            |
  CloudEvents-compatible HTTP
            |
          Relay
            |
 workflow / AI / humans / APIs
```

Relay stays generic (durability, routing, retry, replay); Relay Edge owns the protocol side. [Why they are separate](docs/guide.md#why-a-separate-project)

## Documentation

| Topic | Pages |
|---|---|
| Use | [Guide](docs/guide.md) · [Configuration](docs/guide.md#configuration) · [Actions](docs/guide.md#actions) |
| Deploy | [Kubernetes](deploy/k8s) (`kubectl apply -k deploy/k8s`; replace the sample URL, device IPs and NetworkPolicy first) · [Linux service](docs/guide.md#bare-linux--industrial-pc) |
| Design | [Architecture](docs/architecture.md) · [Security defaults](docs/guide.md#security-defaults) |
| Project | [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) |

## License model

**Free, with no order** ([Relay Edge Bridge Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

License: **Zyvor Production Licence v2.0** for the core, adapters and simulators. Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. Enterprise fleet management, policy packs, signed device catalogs and long-term support remain commercial products. Support from USD 8-18 per device per year (INR 793-1,784 incl. GST in India), USD 5,000 (INR 495,600) annual minimum; buy / get a quote at [zyvor.dev/buy](https://zyvor.dev/buy). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo.

## Support

Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. If it helps you, you can donate any amount you like: <https://rzp.io/rzp/utwdYh3>. A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).
