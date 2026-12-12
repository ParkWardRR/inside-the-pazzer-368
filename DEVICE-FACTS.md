# Pazzer 3.68 — device facts

What the Pazzer 3.68″ e-reader actually is, and how each fact was established.
Everything here is from the device's own USB descriptors, its vendor firmware
(delivered over the air), and standard analysis tools — reproducible by anyone
who owns one.

## It is not an Xteink X3

The Pazzer looks like the **Xteink X3** — same ~3.7″ panel, same 259 PPI, same
pocket form factor — and is widely assumed to be a rebrand. **It is not.**

| | Pazzer 3.68 | Xteink X3 |
|---|---|---|
| SoC | **JieLi AC791N** (pi32v2) | **Espressif ESP32-C3** (RISC-V) |
| USB identity | `3654:5155` (Jieli Technology) | `303a:1001` (Espressif) or a UART bridge |
| Connector | USB-C | magnetic pogo pins |
| Panel | **528 × 792, 259 PPI** | **528 × 792, 259 PPI** |

So they share a **panel supplier**, not a mainboard. The practical consequence:
**no Xteink X3 firmware runs on the Pazzer** (CrossPoint, CrossInk, InkPoint X,
Papyrix, etc. all build ESP32 images for a different architecture).

## How the chip was identified

Three independent confirmations, strongest first:

1. **SCSI INQUIRY string.** When the device exposes its storage, it reports
   `Vendor: WL82, Product: UDISK` — `WL82` is JieLi's family code for the AC791N.
2. **The firmware's own strings.** The vendor update image embeds the chip name
   `AC791N` and product id `AC791N_STORY`.
3. **USB vendor ID.** `0x3654` is the registered Zhuhai JieLi Technology vendor
   ID. An ESP32 would appear as Espressif's native USB (`0x303a`) or via a
   CP210x/CH34x/FTDI bridge — it is none of these.

## Hardware

| | |
|---|---|
| **SoC** | JieLi **AC791N** (family **WL82**) — dual-core **pi32v2** + FPU, up to **320 MHz** |
| **Flash** | **16 MB** SPI NOR; XIP window at `0x02000000` |
| **RAM** | **8 MB** SDRAM (+ on-die SRAM) |
| **Display** | **528 × 792** e-paper, **UC8179-family** controller, driven over SPI |
| **Radios** | Wi-Fi 802.11 b/g/n; Bluetooth 2.1 + EDR / BLE 5.x |
| **Audio** | microphone + speaker (voice assistant, translation, voice memos) |
| **Storage** | ~127 MB internal user volume + microSD slot |
| **USB** | composite: Mass Storage (`WL82 UDISK`) + CDC-ACM serial |
| **Oscillator** | 24 MHz crystal |
| **Debug** | UART TX on pin **PA09 @ 1,000,000 baud** |

Clock, SDRAM timings, and I/O voltages come from the `isd_config.ini` embedded in
the vendor firmware image.

## A USB quirk, explained

The Pazzer is notoriously **finicky to connect to a computer** — it often shows up
as charge-only, or appears for a second and vanishes. It's tempting to blame a bad
cable or a dead unit. It's neither.

Watching the USB data lines while the reader sits idle, its firmware runs a precise,
repeating **~3.65-second host-detection cycle** — it pulses the data lines in a fixed
pattern (roughly 2 s / 1 s / 0.5 s phases) instead of presenting a normal, persistent
USB connection, and otherwise falls back to charge-only. The timing is sub-millisecond
repeatable, so it's deliberate firmware logic, not a brownout or a flaky contact. A
factory reset doesn't change it.

**Practical upshot:** a host only occasionally catches it mid-cycle at the right
instant, which is why connecting is hit-or-miss. Keep retrying, or catch it during a
firmware activity (it enumerates reliably during an over-the-air update or factory
reset, when it *does* bring USB up properly).

## Software stack

The stock firmware (`PKP4-JL` v113) is built on:

- **JieLi `wifi_sdk`** — the vendor RTOS/SDK for AC79xx Wi-Fi parts
- **LVGL** — the UI toolkit
- **Baidu DuerOS** (`libduer-device`) — the cloud voice assistant
- a custom **UC8179-family e-paper** driver
- a plaintext-MQTT cloud client to the vendor backend (see [SECURITY.md](SECURITY.md))

## Firmware delivery

The device updates **over the air**: on connecting to Wi-Fi it contacts a vendor
MQTT broker, which hands it a `downloadUrl` and an MD5; it fetches the image from
an Alibaba Cloud object store. The image is a standard **JieLi "new firmware"
(JLFS) container** and unpacks with the open-source
[`kagaimiq/jl-misctools`](https://github.com/kagaimiq/jl-misctools) tools.

## For the curious

- JieLi chips, firmware format, and tooling:
  [`kagaimiq/jielie`](https://github.com/kagaimiq/jielie),
  [`jl-uboot-tool`](https://github.com/kagaimiq/jl-uboot-tool)
- pi32v2 Ghidra module:
  [`quarkslab/ghidra-jieli`](https://github.com/quarkslab/ghidra-jieli)
- pi32v2 toolchain (with macOS builds):
  [`jvitkauskas/pi32v2-llvm`](https://github.com/jvitkauskas/pi32v2-llvm)
- The same AC791N silicon powers the **M-VAVE FM-1 / SMK-37** music gear, which
  has an active custom-firmware community:
  [awesome-fm-1](https://github.com/cicloid/awesome-fm-1).
