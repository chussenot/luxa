# luxa

![](luxafor.jpg)

**Notifications you see without looking.** A desk light that any script or
service can switch on.

`luxa` makes a **Luxafor Flag** scriptable. One command sets the light from a
shell; one YAML file maps HTTP webhooks to colours and blink patterns, so
anything that can send a request can reach your desk. It is a single Rust
binary that speaks USB directly — no vendor application, no system libraries.

## Why

Notifications compete for the same screen you are trying to work on, and most
of them lose: the tab is hidden, the channel is muted, the headphones are on.
A light in the corner of your eye does not need focus, a window, or sound.

Three ways people use it:

1. **A coding agent or long job that needs you.** Turn the light yellow when an
   agent is waiting for an answer and green when the build or test run is done.
   You stop checking the terminal and come back when the light changes.
2. **A doorbell you can see.** Have your home automation call a webhook when
   someone rings or the phone goes off. Useful with noise-cancelling headphones,
   and for people who are deaf or hard of hearing.
3. **An "occupied" sign for a shared resource.** Light it red while someone
   holds the staging environment, a deploy freeze is on, or the shared GPU is
   busy. The team sees the state without asking in chat.

## Quick start

Build from source with [`mise`](https://mise.jdx.dev/) (pins Rust 1.96) and
Cargo:

```bash
mise install        # install the Rust toolchain
mise run build      # optimized binary -> target/release/luxa
```

On **Linux**, grant your user access to the device once (the Flag is a USB HID
device that only `root` can write to by default):

```bash
sudo cp 99-luxafor.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger --action=add --attr-match=idVendor=04d8
# or simply unplug and replug the device
```

Light it:

```bash
cargo run -- flash blue --repeat 5   # hardware strobe
cargo run -- color "#ff8800"         # solid colour
cargo run -- off
```

After `mise run build`, call `target/release/luxa <command>` directly instead
of `cargo run --`.

## Use it from the shell

```bash
luxa flash blue --repeat 10 --speed 20   # strobe
luxa blink green --times 8                # software blink
luxa color "#ff8800"                      # solid colour (name or hex)
luxa off                                  # all LEDs off
luxa colors                               # built-in colour names
luxa behaviors                            # behaviors webhooks can use
luxa --help                               # every command and flag
```

A colour is a name (`red`, `green`, `blue`, `yellow`, `cyan`, `magenta`,
`white`, `orange`, `purple`, `pink`, `off`) or a hex value like `#ff8800`.

## Use it from HTTP webhooks

Declare webhook names in a YAML file and run the server — each entry becomes a
`GET`/`POST /webhook/<name>` route:

```bash
cp luxa.example.yaml luxa.yaml   # then edit luxa.yaml
luxa serve                        # serves on http://127.0.0.1:8765
```

```yaml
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
```

Trigger one from anything that can send an HTTP request (CI, deploys, alerts,
home automation):

```bash
curl -X POST http://127.0.0.1:8765/webhook/deploy-success
curl http://127.0.0.1:8765/health
```

Available behaviors: `solid`, `off`, `blink`, `slow_blink`, `fast_blink`,
`flash`, `fade`, `pulse`. The config is validated at startup, so a typo fails
immediately. The server has **no authentication** — keep it on `127.0.0.1` and
put a tunnel with access control in front of it before exposing it to the
internet.

Only one process can claim the USB device: while `luxa serve` is running it
owns the device, and `flash`/`blink`/`color`/`off` automatically forward to it
over HTTP. No server running? The commands drive the device directly.

## Keep it running

```bash
mise run install-service    # systemd user services: server + optional tunnel
```

This installs `luxa.service` (the webhook server) and a `cloudflared` tunnel
service as **user** services that start at boot. Manage them with
`systemctl --user`, and trigger the light from outside your machine through
the tunnel.

## Documentation

📖 The docs are published at **https://chussenot.github.io/luxa/** (built from
[`docs/`](docs/) by [GitHub Pages](.github/workflows/pages.yml) on every push to
`master`). Browse locally with `mise run docs`.

| If you want to…                                | Read                                            |
|------------------------------------------------|-------------------------------------------------|
| Build it and light the device once (tutorial)  | [Getting started](docs/getting-started.md)      |
| Map HTTP calls to light behaviors (how-to)     | [Webhooks](docs/webhooks.md)                     |
| Keep the server running across reboots         | [Run as a service](docs/systemd.md)              |
| Trigger the light from outside your machine   | [Expose with cloudflared](docs/cloudflared.md)  |
| Fix a device that does not respond             | [Troubleshooting](docs/troubleshooting.md)       |
| Publish a new version                          | [Releasing](docs/releasing.md)                   |
| Look up a command, flag or colour (reference)  | [CLI reference](docs/cli.md)                     |
| Look up an endpoint or status code (reference) | [HTTP API reference](docs/api.md)                |
| See how the binary is structured (C4 model)    | [Architecture](docs/architecture.md)             |
| Read the reverse-engineered USB protocol       | [Device protocol](docs/device-protocol.md)       |
| Understand why it is built this way            | [Decision records](docs/adr/index.md)            |

## Tested hardware

Tested with a [Luxafor Flag 1 (USB)](https://luxafor.com/product/flag2/), USB ID
`04d8:f372`. Other Luxafor models are untested.

## Disclaimer

`luxa` is an independent project. It is not affiliated with, endorsed by, or
supported by Luxafor. "Luxafor" is a trademark of its respective owner.
