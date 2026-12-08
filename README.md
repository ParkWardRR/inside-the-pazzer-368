# Pazzer 3.68″ e-reader — public notes & security disclosure

Independent research on the **Pazzer 3.68″ pocket e-ink reader**
(Amazon [B0HMWMX2G1](https://www.amazon.com/Pazzer-Reader-Paper-feel-Glare-Free-Extended/dp/B0HMWMX2G1)).
This repo holds the **publicly shareable** findings: what the device actually is,
and a **responsible security disclosure** of its cloud/update stack.

![SoC](https://img.shields.io/badge/SoC-JieLi%20AC791N%20(WL82)-1f6feb)
![core](https://img.shields.io/badge/core-pi32v2-1f6feb)
![panel](https://img.shields.io/badge/panel-528×792%20e--paper-555)
![disclosure](https://img.shields.io/badge/security-disclosure-orange)
![license](https://img.shields.io/badge/license-Blue%20Oak%201.0.0-blue)

> **Headline:** the Pazzer 3.68 is **not** the Xteink X3 it resembles. It is a
> **JieLi AC791N** (the X3 is an ESP32-C3). They share a panel, not a mainboard.
> And its cloud link is **plaintext MQTT with a build-wide shared secret** — see
> the disclosure below.

---

## What's here

| File | Contents |
|---|---|
| **[DEVICE-FACTS.md](DEVICE-FACTS.md)** | Hardware identification — SoC, panel, flash, radios. Useful if you own one. |
| **[SECURITY.md](SECURITY.md)** | Responsible disclosure of the cloud control channel and update-integrity weaknesses. Scrubbed: no secret material or exploit specifics. |
| **[LICENSE.md](LICENSE.md)** | Blue Oak Model License 1.0.0. |

The detailed reverse-engineering, firmware-extraction tooling, panel-driver port,
and custom-firmware work are kept in a separate, non-public working repo. This
repo is intentionally limited to device identification and the security
disclosure.

---

## The one thing to know if you bought this device

It identifies as a generic **"USB Composite Device"** from *Jieli Technology*, and
its screen snaps to the back of a phone — but it is a **full Wi-Fi-connected IoT
device** with a microphone and a voice assistant, not a dumb offline reader.

**It talks to a Chinese cloud backend in cleartext.** When connected to Wi-Fi, it
sends device and (if you use voice/translation) transcript data over an
**unencrypted** channel to a vendor server, authenticated by a secret that is the
**same in every unit**. See **[SECURITY.md](SECURITY.md)**.

If you just want to read books: **keep it off the internet**, or firewall its
cloud hosts (listed in the disclosure). It reads local EPUB/TXT fine offline.

---

## Device facts (short version)

| | |
|---|---|
| SoC | JieLi **AC791N** (family WL82), pi32v2 core, up to 320 MHz |
| Flash / RAM | 16 MB SPI NOR / 8 MB SDRAM |
| Display | 528 × 792 e-paper (UC8179-family controller) |
| Radios | Wi-Fi b/g/n, Bluetooth / BLE; has a microphone |
| USB id | `3654:5155` (Jieli Technology) |
| Stock firmware | `PKP4-JL` v113, delivered over the air |

Full table and how each fact was established: **[DEVICE-FACTS.md](DEVICE-FACTS.md)**.

---

## Disclosure status & contact

These findings concern **undocumented third-party vendor infrastructure**
(`lmyiot.com` / the `kaiconn` protocol) reached by a shipping consumer product.
They are published for **owner awareness and defensive action**. The disclosure is
**redacted** — it describes the *class* and *severity* of each weakness and how to
defend against it, but deliberately omits the literal secret, key material, and the
step-by-step broker-impersonation needed to weaponize it.

If you are the vendor (Pazzer / the ODM / the `lmyiot.com` operator) and want the
unredacted technical detail to fix these issues, open an issue here to establish
contact.

## License

[Blue Oak Model License 1.0.0](LICENSE.md) — a modern, plain-language permissive
license. Do what you like with these notes; there's no warranty.

## Disclaimer

Independent research on a device the author owns, for interoperability, security
awareness, and running the author's own software on their own hardware. No
affiliation with Pazzer, Xteink, JieLi, or any named vendor. No firmware binaries
are redistributed here.
