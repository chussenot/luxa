# luxa

`luxa` drives a **Luxafor Flag** (USB `04d8:f372`) from the command line and
from HTTP webhooks. It is a single Rust binary that talks to the device directly
over USB.

The docs are organized by what you need:

| Type | If you want to… | Read |
|------|-----------------|------|
| **Tutorial** | Learn by doing — build it and light the device | [Getting started](getting-started.md) |
| **How-to** | Map HTTP calls to light behaviors | [Webhooks](webhooks.md) |
| **How-to** | Keep the server running across reboots | [Run as a service](systemd.md) |
| **How-to** | Trigger the light from outside your machine | [Expose with cloudflared](cloudflared.md) |
| **How-to** | Fix a device that does not respond | [Troubleshooting](troubleshooting.md) |
| **How-to** | Publish a new version | [Releasing](releasing.md) |
| **Reference** | Look up a command, flag or colour | [CLI reference](cli.md) |
| **Reference** | Look up an endpoint, behavior or status code | [HTTP API reference](api.md) |
| **Explanation** | See how the binary is structured (C4 model) | [Architecture](architecture.md) |
| **Explanation** | Read the reverse-engineered USB protocol | [Device protocol](device-protocol.md) |
| **Explanation** | Understand why it is built this way | [Decision records](adr/index.md) |
