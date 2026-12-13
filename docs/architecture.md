# Architecture

`luxa` is a **single Rust binary with two runtime roles**: a CLI you run from a
shell, and a long-lived HTTP server you point webhooks at. Both roles share the
same core modules — config, behaviors, colours, device controller, USB driver —
so a command typed in a terminal and a webhook fired by CI end up executing the
exact same code path on the device.

This page explains how the pieces fit together (C4 model) and **why** they are
built that way. For the USB packet format see [Device protocol](device-protocol.md);
for the recorded decisions see the [ADRs](adr/index.md).

## The why, up front

- **One binary, one device.** The Luxafor Flag can be claimed by only one
  process at a time. Instead of fighting over the device, `luxa serve` owns it
  while running, and the CLI commands transparently forward to it over HTTP
  (`POST /run`). No flags, no coordination — see
  [Commands while a server is running](cli.md#commands-while-a-server-is-running).
- **Declarative signals.** Webhook → behavior mappings live in YAML, validated
  at startup, so a typo fails when the server starts — not at 3 a.m. during an
  incident. ([ADR 0001](adr/0001-yaml-webhooks-to-luxafor-behaviors.md))
- **No vendor stack.** The device is driven directly over USB with the pure-Rust
  `nusb` crate — no libusb, no hidapi, no vendor application. ([ADR 0002](adr/0002-rewrite-in-rust.md))
- **Fail fast, reconnect once.** Config is validated before the socket opens;
  the device handle is reopened and the behavior retried once if the device was
  unplugged or the machine slept.

## C4 Level 1 — System context

```mermaid
C4Context
    title System context — what luxa is for
    Person(user, "User", "Runs scripts, agents and long jobs from a shell")
    System_Ext(ci, "External systems", "CI, deploys, alerting, home automation — anything that can send HTTP")
    System(luxa, "luxa", "CLI + webhook server that turns events into light")
    System_Ext(flag, "Luxafor Flag", "USB HID desk light, VID 04d8 / PID f372")
    Rel(user, luxa, "luxa flash blue, luxa serve, …")
    Rel(ci, luxa, "GET/POST /webhook/&lt;name&gt;", "HTTP")
    Rel(luxa, flag, "8-byte command packets", "USB (usbfs via nusb)")
```

## C4 Level 2 — Containers

One binary, two processes. The CLI and the server are the same executable; the
server is just the long-running form of it.

```mermaid
C4Container
    title Containers — one binary, two runtime roles
    Person(user, "User")
    System_Ext(ci, "External systems", "CI, alerts, home automation")
    Container_Boundary(b, "luxa binary") {
        Container(cli, "luxa CLI", "clap CLI: flash, blink, color, off, colors, behaviors, serve")
        Container(srv, "luxa serve", "axum HTTP server: /webhook/{name}, /run, /health")
        Container(core, "Shared core", "config.rs · behaviors.rs · color.rs · controller.rs · device.rs")
    }
    Container_Ext(flag, "Luxafor Flag", "USB HID device")
    Rel(user, cli, "shell commands")
    Rel(ci, srv, "HTTP webhooks")
    Rel(cli, srv, "POST /run (forward when server owns the device)", "HTTP via ureq, LUXA_SERVER")
    Rel(cli, core, "drives the device directly when no server is up")
    Rel(srv, core, "runs behaviors behind a mutex")
    Rel(core, flag, "8-byte interrupt OUT packets", "nusb / usbfs")
```

## C4 Level 3 — Components

How the binary is organized internally (`src/`):

```mermaid
C4Component
    title Components — modules inside the luxa binary
    Container_Boundary(b, "luxa binary") {
        Component(main, "main.rs", "clap CLI parsing + dispatch(): forward to server, else direct")
        Component(server, "server.rs", "axum routes: /health, /webhook/{name}, /run")
        Component(controller, "controller.rs", "owns the device handle; mutex; reconnect-once retry")
        Component(behaviors, "behaviors.rs", "BEHAVIORS registry (single source of truth) + run()")
        Component(config, "config.rs", "YAML load + startup validation (deny_unknown_fields)")
        Component(color, "color.rs", "named colours + hex parsing")
        Component(device, "device.rs", "USB HID driver: open, claim, 8-byte writes")
    }
    Rel(main, server, "POST /run when a server is reachable")
    Rel(main, controller, "direct device access otherwise")
    Rel(server, config, "webhook lookup")
    Rel(server, controller, "spawn_blocking + lock, run(spec)")
    Rel(controller, color, "parse_color")
    Rel(controller, behaviors, "run(spec, rgb)")
    Rel(behaviors, device, "set_color / off / blink / strobe / fade / wave")
    Rel(config, behaviors, "validates behavior names")
    Rel(config, color, "validates colours")
    Container_Ext(flag, "Luxafor Flag", "USB HID, 04d8:f372 — see device-protocol.md")
    Rel(device, flag, "8-byte interrupt OUT packets", "USB via nusb")
```

| Module | Responsibility | Why it exists |
|---|---|---|
| `main.rs` | CLI parsing and the forward-or-direct decision | One entry point; the `(via server)` suffix tells you where a command actually ran |
| `server.rs` | axum routes and HTTP status mapping (200/400/404/503) | Turns the YAML map into reachable endpoints |
| `controller.rs` | Single device handle + reconnect-once | The device is a shared, fallible resource |
| `behaviors.rs` | `BEHAVIORS` registry + `run()` | One source of truth: config validation, the `behaviors` CLI listing and execution all read it |
| `config.rs` | `WebhookSpec` / `ServerConfig`, validated at load | Fail fast on typos; `deny_unknown_fields` catches misspelled tuning keys |
| `color.rs` | Colour names and `#rrggbb` parsing | Humans write `red`, scripts write `#ff8800` |
| `device.rs` | USB HID driver over `nusb` | Talks to the hardware with zero C dependencies |

## Request flows

A webhook hit looks like this:

```mermaid
sequenceDiagram
    participant C as External system (CI, alert, script)
    participant S as luxa serve (axum)
    participant K as Controller (mutex)
    participant D as Luxafor Flag
    C->>S: POST /webhook/deploy-success
    S->>S: look up spec in YAML config
    alt unknown name
        S-->>C: 404 {error, known}
    else known
        S->>K: spawn_blocking: lock + run(spec)
        K->>D: e.g. blink green x3 (8-byte packets)
        D-->>K: ok
        K-->>S: done
        S-->>C: 200 {triggered, behavior, color}
    end
```

A CLI command takes one of two paths — the dispatch logic in `main.rs`:

```mermaid
sequenceDiagram
    participant U as User
    participant CLI as luxa flash blue
    participant S as luxa serve (if running)
    participant D as Luxafor Flag
    U->>CLI: luxa flash blue
    alt server reachable (LUXA_SERVER, default 127.0.0.1:8765)
        CLI->>S: POST /run {behavior: flash, color: blue, …}
        S->>D: strobe packets
        S-->>CLI: 200
        CLI-->>U: ⚡ flashing blue (x5) (via server)
    else no server
        CLI->>D: strobe packets directly
        CLI-->>U: ⚡ flashing blue (x5)
    end
```

## Concurrency and failure handling

Device work is blocking (USB writes, and software blinks that sleep for
seconds), so the server runs it on `tokio::task::spawn_blocking` behind an
`Arc<Mutex<Controller>>`. Concurrent webhooks queue on the mutex — a slow blink
delays queued ones, which is the right trade for a single desk light. If a run
fails (unplugged device, machine slept), the controller drops the handle,
reopens, and retries **once**; a second failure surfaces as HTTP 503.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: request acquires the mutex
    Running --> Idle: behavior finished, mutex released
    Running --> Reconnect: device error (unplug / sleep)
    Reconnect --> Running: reopen handle, retry once
    Reconnect --> Idle: still failing → 503 to the caller
```

## Dependencies

Everything is pinned exactly in `Cargo.toml`:

| Crate | Role |
|---|---|
| `clap` | CLI parsing (derive) |
| `axum` + `tokio` | HTTP server and async runtime |
| `nusb` | Pure-Rust USB device access (no libusb/hidapi) |
| `serde` / `serde_yaml` / `serde_json` | Config file and HTTP JSON |
| `ureq` | Localhost-only HTTP client used to forward CLI commands (no TLS needed) |
