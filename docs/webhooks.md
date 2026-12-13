# How to drive the light from HTTP webhooks

**Goal:** by the end of this guide, an external system (CI, deploys, alerts,
home automation) can trigger a light behavior with a single HTTP call.
Assumes you have [built luxa and lit the device once](getting-started.md).
For endpoint details, status codes and the behavior list, see the
[HTTP API reference](api.md). Design rationale:
[ADR 0001](adr/0001-yaml-webhooks-to-luxafor-behaviors.md).

## 1. Configure the webhooks

Copy the example and edit it:

```bash
cp luxa.example.yaml luxa.yaml
```

```yaml
host: 127.0.0.1
port: 8765
webhooks:
  deploy-success:
    behavior: blink
    color: green
    times: 3
  deploy-failed:
    behavior: flash
    color: red
    repeat: 10
  incident:
    behavior: fast_blink
    color: "#ff0033"
  idle:
    behavior: "off"      # quote it — YAML 1.1 tools read bare `off` as false
```

- **behavior** — one of the [behaviors](api.md#behaviors).
- **color** — a name or hex value; see [Colours](cli.md#colours).
- **tuning** (optional, per behavior) — `times`, `on`, `off`, `speed`,
  `repeat`, `duration`, `wave_type`. Omit to use the behavior's defaults.

The config is validated on startup: an unknown behavior or unparseable color
fails immediately with a clear message, so a typo never reaches request time.

## 2. Run the server

```bash
cargo run -- serve                      # uses ./luxa.yaml
cargo run -- serve -c other.yaml        # custom config
cargo run -- serve --host 0.0.0.0 --port 9000   # override host/port
# or: mise run serve
```

## 3. Trigger a webhook

Each webhook accepts `GET` or `POST`:

```bash
curl -X POST http://127.0.0.1:8765/webhook/deploy-success
# {"triggered":"deploy-success","behavior":"blink","color":"green"}

curl http://127.0.0.1:8765/health
# {"status":"ok","webhooks":[...]}
```

## Notes

- The single USB device is shared behind a lock, so overlapping requests run
  one at a time; a long behavior (e.g. a slow blink) delays queued ones.
- There's no auth — bind to `127.0.0.1` (the default) unless you add your own.
- To trigger it from the internet, tunnel the port out with
  [cloudflared](cloudflared.md) (and read the security note there first).
- While the server runs it owns the device; the CLI's `flash`/`blink`/`color`/
  `off` then forward to it automatically via `POST /run` — see
  [Commands while a server is running](cli.md#commands-while-a-server-is-running)
  and the [HTTP API reference](api.md#endpoints).
