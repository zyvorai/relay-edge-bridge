<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Relay Edge: bridge field protocols to events. Modbus, MQTT and HTTP, spooled through outages.">

[![CI](https://github.com/zyvorai/relay-edge-bridge/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/relay-edge-bridge/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/relay-edge-bridge?label=release&color=0071e3)](https://github.com/zyvorai/relay-edge-bridge/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Guide](docs/guide.md) &nbsp;·&nbsp; [Architecture](docs/architecture.md) &nbsp;·&nbsp; [Operator console](relay-edge-console/)

</div>

**Speak Modbus and MQTT on one side, plain HTTP events on the other, and lose nothing in between outages.**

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

```mermaid
flowchart LR
  D([PLC · sensor · camera · gateway]) -- "Modbus / MQTT / OPC-UA / HTTP" --> E[relay-edge<br/>normalize + actions]
  E <--> S[(disk spool)]
  E -- "CloudEvents-compatible HTTP" --> R[Relay]
  R --> W([workflow · AI · humans · APIs])
  R -. normalized actions .-> E
  E -. write to device .-> D
```

Relay stays generic (durability, routing, retry, replay); Relay Edge owns the protocol side. [Why they are separate](docs/guide.md#why-a-separate-project)

## Documentation

| Topic | Pages |
|---|---|
| Use | [Guide](docs/guide.md) · [Configuration](docs/guide.md#configuration) · [Actions](docs/guide.md#actions) |
| Deploy | [Kubernetes](deploy/k8s) (`docker build -f deploy/docker/Dockerfile -t relay-edge-bridge:local .` and load or push it, then `kubectl apply -k deploy/k8s`; replace the sample URL, device IPs and NetworkPolicy first) · [Linux service](docs/guide.md#bare-linux--industrial-pc) |
| Design | [Architecture](docs/architecture.md) · [Security defaults](docs/guide.md#security-defaults) |
| Project | [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

Enterprise fleet management, policy packs, signed device catalogs and long-term support remain commercial products.
