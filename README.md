# Pazzer 3.68″ e-reader — what's actually inside

A **$70 pocket e-ink reader** sold on Amazon as the
[Pazzer 3.68″](https://www.amazon.com/Pazzer-Reader-Paper-feel-Glare-Free-Extended/dp/B0HMWMX2G1)
— 259 PPI, Wi-Fi, "snaps to the back of your phone." It looks exactly like the
popular **Xteink X3**, so everyone assumes it's a rebrand.

**It isn't.** This repo is the teardown-by-software: what the chip really is, how
we proved it, and how we pulled its firmware **over the air without opening the
case**.

![SoC](https://img.shields.io/badge/SoC-JieLi%20AC791N%20(WL82)-1f6feb)
![core](https://img.shields.io/badge/core-pi32v2-1f6feb)
![flash](https://img.shields.io/badge/flash-16%20MB-555)
![panel](https://img.shields.io/badge/panel-528×792%20UC8179-555)
![firmware](https://img.shields.io/badge/firmware-pulled%20OTA%20%26%20unpacked-success)
![license](https://img.shields.io/badge/license-Blue%20Oak%201.0.0-blue)

---

## The short version

- 🕵️ **It's a JieLi AC791N, not an Xteink X3.** The X3 is an Espressif ESP32-C3.
  The Pazzer is a JieLi part running a proprietary **pi32v2** core. They share a
  *panel*, not a mainboard — which is the whole reason the rebrand looked plausible.
- 📡 **We got the official firmware over the air** — no soldering, no flash dump,
  no opening the device. Stood it up on a Wi-Fi access point we controlled, watched
  it ask its cloud for an update **in plaintext**, and downloaded the image from the
  URL it was handed.
- 📦 **The firmware unpacks cleanly** into a standard JieLi container: the app, the
  bootloader, the hardware config, the resources — revealing the whole software
  stack (LVGL UI, Baidu voice assistant, a custom e-paper driver).
- 🔌 **It's a surprisingly capable little computer** — 320 MHz dual-core, 8 MB
  SDRAM, 16 MB flash, Wi-Fi + Bluetooth, and a **microphone** with a cloud voice
  assistant. Not the dumb offline reader it looks like.
- 🗂️ **We pulled every firmware the vendor ever shipped** — the update bucket is
  publicly *listable*, so we grabbed and diffed all 12 builds. It's **one SKU in a
  whole white-label e-reader family**, and the cloud weaknesses have been there,
  unfixed, the entire time. ([firmware history →](FIRMWARE-HISTORY.md))
- 🔒 **Its cloud stack is weak** — plaintext, a shared secret baked into every unit,
  no real TLS. If you just want to read books, keep it offline. ([details →](SECURITY.md))

---

## What it is

| | |
|---|---|
| **SoC** | JieLi **AC791N** (family WL82) — dual-core **pi32v2** + FPU, up to **320 MHz** |
| **Flash / RAM** | **16 MB** SPI NOR / **8 MB** SDRAM |
| **Display** | **528 × 792** e-paper, **UC8179-family** controller over SPI |
| **Radios** | Wi-Fi b/g/n, Bluetooth / BLE — plus a **microphone** + voice assistant |
| **USB** | `3654:5155` (Jieli Technology) — Mass Storage + serial |
| **Stock firmware** | `PKP4-JL` v113, delivered over the air |

Full spec and the three ways we confirmed the chip: **[DEVICE-FACTS.md](DEVICE-FACTS.md)**.

---

## How we figured it out

### 1. The identity: not an X3

Plugged into a computer, it enumerates as a generic *"USB Composite Device"* from
**Jieli Technology** (USB vendor `0x3654`). That one ID settles it — an ESP32-C3
(what the X3 uses) would appear as an Espressif device or through a known
USB-UART bridge chip. It's none of those. Three independent checks agree: the USB
vendor ID, the SCSI `INQUIRY` string (`WL82 / UDISK`), and the firmware's own
embedded chip name (`AC791N`). → [DEVICE-FACTS.md](DEVICE-FACTS.md)

### 2. Pulling the firmware without opening the device

The reader updates itself over Wi-Fi, so we let it — through us:

1. Ran a 2.4 GHz access point on a Raspberry Pi and gave the device real internet
   through it.
2. It connected and immediately started chatting to its cloud backend using
   **MQTT with no encryption** — so every message was readable.
3. The server pushed an "update available" message containing a plain
   **download URL and a checksum**.
4. We downloaded the image from that (unauthenticated) link. The checksum matched
   the one the server sent. Done — the **official firmware, straight off the
   vendor's own update channel.**

The full method, the pitfalls, and why it worked is the most reusable thing here —
it's a general recipe for any cheap IoT gadget that updates over Wi-Fi in the clear.

### 3. What's inside the firmware

The downloaded image is a standard **JieLi "new firmware" (JLFS) container**, and
the open-source [`jl-misctools`](https://github.com/kagaimiq/jl-misctools) unpacker
opens it right up. Inside:

- **`app.bin`** — the ~10 MB application (the interesting part)
- **`uboot.boot`** — the second-stage bootloader
- **`isd_config.ini`** — the board's hardware config: clocks, SDRAM timings, I/O
  voltages, and the debug-UART pin. This is where the 320 MHz / 8 MB SDRAM / PA09
  @ 1 Mbaud facts come from.
- resources — fonts, the boot sounds, screensavers

The application is built on **JieLi's `wifi_sdk`**, **LVGL** for the interface,
**Baidu DuerOS** for the voice assistant, and a custom **UC8179** e-paper driver.
The 528×792 screensavers in the stock image are the same resolution as the Xteink
X3's panel — confirming a **shared panel supplier** while the mainboards differ
entirely.

### 4. Every version, and the whole product family

Because the update bucket is publicly **listable** (not just downloadable), we
pulled **all 12 firmware builds** the vendor ever shipped for this device and diffed
them. Highlights:

- 8 distinct code bases + 4 pure relabels; **nothing newer than what ships today**.
- "Version" labels aren't unique — the vendor re-uploads identical code under a
  *lower* label hours later (so "V114" is really V113 with one digit flipped).
- The Pazzer is **one SKU in a broad white-label e-reader family** — the same bucket
  ships firmware for `PKS3`, `PKX1_AIR`, `PKV3`, `PKS1*` and more, all on the same
  AC791N platform.
- The cloud surface and the security weaknesses are **byte-identical across the
  entire history** — nothing was ever fixed.

Full breakdown: **[FIRMWARE-HISTORY.md](FIRMWARE-HISTORY.md)**.

---

## Security notes

Along the way, the cloud stack turned out to be careless in ways worth knowing if
you own one: a **plaintext** control channel authenticated by a **secret that's the
same in every unit**, **no real TLS trust anchor**, and a vendor update path gated
by a server-supplied checksum with **no signature**. No deliberate backdoor, and
(after checking) no way for the cloud to secretly switch on the microphone — but
everything it sends to the cloud is readable on the network.

**If you just want to read books, keep it off untrusted Wi-Fi.** It reads local
EPUB/TXT fine offline. Full write-up, severities, and a hosts-to-firewall list:
**[SECURITY.md](SECURITY.md)**.

---

## Where the deep stuff is

The detailed reverse-engineering — the `app.bin` disassembly, the recovered e-paper
driver internals, the flash-access protocol, the tooling, and work toward running
custom code on the device — is kept in a separate working repo and isn't published.
This repo is the **device writeup and findings**: what it is, how we know, and
what's inside.

## Credits & prior art

- [`kagaimiq/jielie`](https://github.com/kagaimiq/jielie) &
  [`jl-uboot-tool`](https://github.com/kagaimiq/jl-uboot-tool) — JieLi chip,
  firmware-format, and protocol reference
- [`quarkslab/ghidra-jieli`](https://github.com/quarkslab/ghidra-jieli) — pi32v2
  Ghidra processor module
- [`jvitkauskas/pi32v2-llvm`](https://github.com/jvitkauskas/pi32v2-llvm) — pi32v2
  toolchain with macOS builds
- The **M-VAVE FM-1 / SMK-37** community
  ([awesome-fm-1](https://github.com/cicloid/awesome-fm-1),
  [FM-1-RE](https://github.com/AL-255/FM-1-RE)) — same AC791N silicon, different product

## License

[Blue Oak Model License 1.0.0](LICENSE.md). No warranty.

## Disclaimer

Independent research on a device the author owns, for interoperability and security
awareness. No affiliation with Pazzer, Xteink, JieLi, or Baidu. No firmware binaries
are redistributed here — the notes record how the vendor's own update channel serves
them.
