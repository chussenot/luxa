# Device protocol (reverse-engineered)

How `luxa` talks to the **Luxafor Flag** at the byte level, as implemented in
[`src/device.rs`](https://github.com/chussenot/luxa/blob/master/src/device.rs).

## USB identity and topology

| Property | Value |
|---|---|
| Vendor / product ID | `04d8:f372` (Microchip) |
| Device class | HID |
| Interface claimed | `0` (the kernel HID driver is detached first) |
| Endpoint | interrupt **OUT** `0x01` — the only one |
| Packet size | **8 bytes**, one command per packet |

`Luxafor::open()` lists USB devices with `nusb`, finds the first match on
VID/PID, opens it, detaches and claims interface 0, and grabs the interrupt OUT
endpoint. `write()` submits the 8-byte buffer and waits for completion with a
**2-second timeout**.

## Command packet layout

```text
[ mode, arg1, R, G, B, arg2, arg3, arg4 ]
  byte0  byte1  byte2 byte3 byte4 byte5  byte6  byte7
```

```mermaid
flowchart LR
    subgraph PKT["One 8-byte command packet"]
        B0["byte 0<br/><b>mode</b>"] --> B1["byte 1<br/>arg (LED mask / wave type)"]
        B1 --> B2["byte 2<br/><b>R</b>"] --> B3["byte 3<br/><b>G</b>"] --> B4["byte 4<br/><b>B</b>"]
        B4 --> B5["byte 5<br/>arg"] --> B6["byte 6<br/>arg"] --> B7["byte 7<br/>arg"]
    end
```

`0xff` in the LED-mask position means "all LEDs".

## Modes

| Mode | Byte 0 | Packet | Effect | Used by behavior |
|---|---|---|---|---|
| Static | `1` | `[1, 0xff, R, G, B, 0, 0, 0]` | Solid colour, immediately | `solid`, `off` (RGB = 0,0,0), software `blink` steps |
| Fade | `2` | `[2, 0xff, R, G, B, duration, 0, 0]` | Fade to colour over `duration` device ticks (~10 ms each) | `fade` |
| Strobe | `3` | `[3, 0xff, R, G, B, speed, 0, repeat]` | Hardware flash, `speed`/`repeat` 0–255 | `flash` |
| Wave | `4` | `[4, wave_type, R, G, B, 0, repeat, speed]` | Hardware wave, `wave_type` 1–5 | `pulse` |

## Hardware vs. software effects

```mermaid
flowchart TD
    A[behavior requested] --> B{hardware mode available?}
    B -->|strobe / fade / wave| HW[one 8-byte packet<br/>device animates by itself]
    B -->|blink| SW[host-side loop:<br/>static-on, sleep, static-off, sleep, × times<br/>then off]
    HW --> D[Luxafor Flag]
    SW --> D
```

`blink`, `slow_blink` and `fast_blink` are **software** effects: the host sends
repeated static packets and sleeps between them (`src/device.rs` `blink()`),
which is why a long blink holds the controller mutex for its whole duration.
`flash`, `fade` and `pulse` are **hardware** effects: a single packet and the
device animates on its own.

## Why direct USB, and why `nusb`

- The vendor desktop app is a heavyweight GUI; a desk light needs a 30-line
  driver, not an application. Sending the packets ourselves means **no vendor
  software, no system libraries** — see [ADR 0002](adr/0002-rewrite-in-rust.md).
- `nusb` is pure Rust and talks to the kernel through **usbfs**
  (`/dev/bus/usb/<bus>/<dev>`), so the permissions that matter are on that node,
  not on `/dev/hidraw*`. That is why Linux needs the one-time
  [udev rule](getting-started.md#2-grant-device-access-linux-one-time) granting
  `0666` — see [Troubleshooting](troubleshooting.md#permission-denied-errno-13).
- Only one process may hold the claimed interface — hence the
  [single-owner forwarding design](architecture.md#the-why-up-front) and the
  `interface is busy (errno 16)` error in [Troubleshooting](troubleshooting.md#interface-is-busy-errno-16).
