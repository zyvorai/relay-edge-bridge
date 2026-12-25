# Relay Edge guide

Running without Docker, the event and action formats, configuration and deployment.

[Back to the README](https://github.com/zyvorai/relay-edge-bridge/blob/main/README.md)

## Why a separate project?

Putting Modbus/OPC-UA/MQTT directly into Relay would make Relay an IoT gateway and couple its release cycle to field protocols. `relay-edge` is the anti-corruption layer between the physical world and Relay.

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

## Quick start without Docker

`examples/config.local.json` uses the loopback ports below. It does not set `action_log_dir`, which then defaults to a path under `/var/lib`, so copy it and point that somewhere writable:

```bash
sed 's|"spool_dir": "./spool",|"spool_dir": "./spool",\n  "action_log_dir": "./actionlog",|' examples/config.local.json > config.local.json
```

Run each of these in its own terminal:

```bash
go run ./cmd/relay-mock -listen 127.0.0.1:18081
go run ./cmd/relay-sim -mode modbus -listen 127.0.0.1:11502
go run ./cmd/relay-sim -mode mqtt-broker -listen 127.0.0.1:11883
go run ./cmd/relay-edge -config ./config.local.json
```

Generate MQTT telemetry:

```bash
go run ./cmd/relay-sim \
  -mode mqtt-sensor \
  -endpoint mqtt://127.0.0.1:11883 \
  -topic factory/plant-01/pump-17/telemetry \
  -device pump-17
```

Write a Modbus setpoint:

```bash
curl -sS -X POST http://127.0.0.1:18080/v1/actions \
  -H 'content-type: application/json' \
  -d '{"id":"demo-rpm-1","device_id":"pump-17","target":"rpm_setpoint","value":1450}'
```

## Canonical event

Example emitted event:

```json
{
  "specversion":"1.0",
  "id":"c9dd...",
  "source":"relay-edge://edge-gw-01/modbus/pump-17",
  "type":"io.relay.telemetry.modbus",
  "subject":"device/pump-17",
  "time":"2026-08-27T17:00:00Z",
  "datacontenttype":"application/json",
  "tenant":"acme",
  "site":"plant-01",
  "gateway":"edge-gw-01",
  "priority":1,
  "data":{
    "protocol":"modbus-tcp",
    "values":{"temperature_c":75.2,"pressure_bar":13.6,"rpm":1775}
  }
}
```

Relay should consume the envelope based on `type`, `subject`, extensions and `data`; it should never need protocol-specific code.

## Actions

Relay, an operator, or an agent can call:

```http
POST /v1/actions
Content-Type: application/json
```

```json
{
  "id":"action-123",
  "device_id":"pump-17",
  "target":"rpm_setpoint",
  "value":1450
}
```

The result is also emitted as an event:

- `io.relay.action.verified` — state could be read back and matched.
- `io.relay.action.executed` — command was handed to the protocol but physical state is not proven.
- `io.relay.action.failed` — adapter rejected or failed the command.

This distinction is important for autonomous/agentic operations.

## Configuration

The base project uses JSON intentionally so the executable remains dependency-free.

```json
{
  "tenant":"acme",
  "site":"plant-01",
  "gateway":"edge-gw-01",
  "listen":":8080",
  "spool_dir":"/var/lib/relay-edge/spool",
  "relay":{"endpoint":"https://relay.example.com/v1/events","token":"...","timeout_ms":3000},
  "devices":[]
}
```

See `examples/config.json` for Modbus and MQTT examples.

## Protocol design

New protocol packages implement one or more tiny interfaces in `pkg/protocol`:

```go
type Poller interface {
    Poll(context.Context) (model.Event, error)
}

type Streamer interface {
    Run(context.Context, func(model.Event) error) error
}

type Writer interface {
    Write(context.Context, string, float64) (ActionResult, error)
}
```

Recommended future adapters:

- OPC-UA
- SNMP v2/v3
- CAN/CANopen
- BACnet/IP
- ONVIF camera events
- LoRaWAN Network Server webhooks
- NMEA / GPS
- serial/RS-485 adapters
- GPIO/IIO Linux sensors
- Kubernetes events and node telemetry
- Cilium/Hubble network events

Keep vendor-specific mappings in profiles/configuration wherever possible.

## Store and forward

Events are written atomically to `spool_dir` before forwarding. When Relay/WAN is unavailable the files remain on disk. The forward loop resumes in lexical insertion order when connectivity returns.

For very high-rate deployments, replace the spool package behind the same API with an embedded WAL such as Pebble/RocksDB or a site-local stream, but do not force those dependencies onto small gateways.

## Bare Linux / industrial PC

```bash
make linux-amd64
# or
make linux-arm64
```

Install the binary, create a `relay-edge` system user, put config at `/etc/relay-edge/config.json`, then install `deploy/systemd/relay-edge.service`.

## Security defaults

- Core container is non-root and supports read-only root filesystem.
- Device writes must be explicitly configured with `writable:true`.
- HTTP body sizes are bounded.
- Spool filenames are sanitized and atomically renamed.
- The sample NetworkPolicy is a starting point, not a finished plant policy.
- Production MQTT should add TLS/auth and QoS1 before critical control use.
- Production control actions should include authorization/policy, idempotency and safety interlocks in Relay.

## Repository relationship

```text
relay
  generic durable event/action fabric

relay-edge
  generic edge/device protocol bridge (this repo)

relay-edge/plugins/opcua
  optional heavier protocol dependency
```

Do not rename `relay` into an IoT product. Its generality is the strategic advantage.
