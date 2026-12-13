# HTTP API reference

Reference for the server started by `luxa serve`. Base URL:
`http://<host>:<port>` — `http://127.0.0.1:8765` by default (from `luxa.yaml`,
overridable with `--host`/`--port`).

## Endpoints

| Method and path        | Description                                                        |
|------------------------|--------------------------------------------------------------------|
| `GET /health`         | Liveness + configured webhook names                                |
| `GET`/`POST /webhook/{name}` | Run the behavior configured for `{name}`                     |
| `POST /run`            | Run an arbitrary behavior spec (JSON body); used by the CLI to [forward commands](cli.md#commands-while-a-server-is-running) |

## Status codes

| Code  | Meaning                                                       |
|-------|---------------------------------------------------------------|
| `200` | Behavior ran on the device                                    |
| `400` | Invalid `POST /run` body: unknown behavior, unknown colour, or unparseable JSON |
| `404` | Unknown webhook name (body lists the known names)             |
| `422` | `POST /run` body is valid JSON but has wrong or missing fields |
| `503` | Device unreachable (e.g. permission problem)                  |

## Bodies

`GET /health`:

```json
{ "status": "ok", "webhooks": ["deploy-failed", "deploy-success", "incident"] }
```

`POST /webhook/deploy-success`:

```json
{ "triggered": "deploy-success", "behavior": "blink", "color": "green" }
```

`POST /run` accepts the same fields as a webhook entry:

```bash
curl -X POST localhost:8765/run \
  -H 'Content-Type: application/json' \
  -d '{"behavior":"flash","color":"blue","repeat":10}'
```

```json
{ "ran": true, "behavior": "flash", "color": "blue" }
```

## Behaviors

| Behavior     | Effect                              | Tuning params                     |
|--------------|-------------------------------------|-----------------------------------|
| `solid`      | Steady colour                       | —                                 |
| `off`        | Light off                           | —                                 |
| `blink`      | Software blink (~0.3s on/off)      | `times`, `on`, `off`              |
| `slow_blink` | Slow blink (~0.8s)                  | `times`, `on`, `off`              |
| `fast_blink` | Fast blink (~0.1s)                  | `times`, `on`, `off`              |
| `flash`      | Hardware strobe                     | `speed`, `repeat`                 |
| `fade`       | Fade to colour                      | `duration`                        |
| `pulse`      | Hardware wave                       | `wave_type`, `repeat`, `speed`    |

Run `luxa behaviors` to list them at any time. A colour is a name or hex value —
see [Colours](cli.md#colours).

## Notes

- Requests that touch the device are serialized behind a lock, so overlapping
  requests run one at a time; a long behavior (e.g. a slow blink) delays queued
  ones.
- There is no authentication — bind to `127.0.0.1` (the default) unless you add
  your own; see [Expose with cloudflared](cloudflared.md) for the security note.
