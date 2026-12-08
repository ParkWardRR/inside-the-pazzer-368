# Security disclosure — Pazzer 3.68 e-reader cloud & update stack

A review of the Pazzer 3.68″ e-reader's stock firmware (`PKP4-JL` v113) for
backdoors and privacy/integrity weaknesses. Every finding was validated against
the firmware disassembly and, where possible, against the live vendor
infrastructure.

> [!NOTE]
> **This is a redacted, owner-facing disclosure.** It describes the *class* and
> *severity* of each issue and how to defend against it. It deliberately omits the
> literal shared secret, key material, exact code offsets, and the step-by-step
> procedure needed to impersonate the backend. The intent is awareness and
> defense, not an attack kit.

## Bottom line

**No classic backdoor** — no hidden shell, no hard-coded remote-login account, no
undocumented unlock command, no self-initiated file exfiltration, and (after
validation) **no path for the cloud to silently activate the microphone**.

**But the cloud control channel is weak in ways that matter for a connected
device:** it is plaintext, authenticated by a secret shared across all units, with
no real TLS trust anchor, and a vendor update path gated only by a server-supplied
checksum. Treat the cloud link as hostile.

## Findings

### 1. Plaintext, impersonable cloud control channel — **HIGH**

The device's primary command channel is **MQTT over plain TCP (no TLS)** to a
vendor broker on an Alibaba Cloud host. The broker offers **no encrypted (TLS)
MQTT port at all** — the plaintext port is confirmed open and the TLS port is not
offered.

Authentication is an HMAC over the device identity/payload, keyed with a
**hard-coded secret that is the same in every unit** (recovered from the firmware;
not reproduced here). Because the secret is build-wide and the transport is
unencrypted, anyone able to observe or redirect the device's network traffic can
**read everything it publishes** and, with knowledge of the firmware, **forge a
valid device signature and impersonate the broker**.

This is undocumented third-party infrastructure — no public documentation of the
backend domain or its protocol exists.

### 2. Content/task channel is file-download, not remote code execution — context

The device acts on server messages, but the task handler is **bounded to fetching
vendor content** (books, images, wallpaper) into local storage. No task path was
found that reads arbitrary files and uploads them, spawns a shell, returns raw
memory, or directly runs downloaded code. The risk is not task-RCE; it is that
this channel — and the OTA channel (finding 4) — trust only the shared secret over
the plaintext link.

### 3. Microphone — **locally initiated only (remote-activation claim withdrawn)**

The device has a microphone for its voice assistant, translation, and voice memos.
An early suspicion that the cloud could remotely enable it **did not survive
validation** and is withdrawn: the recording-status messages are the *device*
reporting *local* actions, and the voice-platform directives that would allow
remote mic activation are absent or unreferenced dead code.

**Residual privacy point (real):** when you *do* use voice or translation, the
recognized text and audio traverse the **plaintext** cloud link (finding 1) and
are readable by a network observer.

### 4. Update integrity — vendor OTA has no signature — **HIGH**

There are two independent update paths with very different guarantees:

- **The voice-platform (DuerOS) OTA path is cryptographically signed** — but with
  a **deprecated RSA-1024** key (below modern security margins).
- **The vendor's own OTA path is protected by an MD5 only** — and that MD5 is
  **supplied by the same impersonable broker** as the image. An attacker who
  controls or spoofs the broker chooses both the firmware and its checksum. The
  bootloader does **not** independently verify a signature, so it does not
  backstop this. **This is the most serious integrity gap**: the vendor update
  channel can be used to push a spoofed image.

### 5. No real TLS trust anchor — **MEDIUM**

The only certificates baked into the firmware are a well-known TLS library's
**sample/test certificates** (one expired in 2021) — **not a real certificate
authority trust store**. Any TLS the device performs is therefore **without
meaningful server authentication**.

### 6. Leftover debug endpoint shipped to production — **LOW**

A developer connectivity-test URL to a well-known Chinese online-tools site was
left in the shipping firmware, stored in an HTTP-client config. Not data
exfiltration, but an unexpected external host the device may contact.

### Not backdoors (checked, benign)

A full cellular/Bluetooth-handsfree AT command set, USB-MTP/transfer tokens, RTOS
thread names, the user-facing factory reset, and a "hide this book" UI feature all
look alarming in a strings dump but are standard platform code — not hidden access
paths. (It is a bare-metal RTOS; there is no login shell or `/bin/sh`.)

## What device owners should do

- **Assume everything the device sends to the cloud is visible in cleartext** on
  the network.
- **Assume a hostile party on your network path can push a spoofed firmware image**
  via the vendor OTA channel.
- If you only want to read books, **keep the device off untrusted Wi-Fi**, or
  firewall the hosts below. It reads local EPUB/TXT offline without any cloud
  contact.
- Consider that voice/translation features send your audio and transcripts over an
  unencrypted link.

**Hosts to firewall** (observable by anyone who runs the device behind a DNS
logger — published here so owners can block them):

| Host | Role |
|---|---|
| `screen.lmyiot.com` (port 1883, plaintext MQTT) | vendor cloud control channel (finding 1 & 4) |
| `*.lmyiot.com` | vendor backend |
| `iot.baidu.com`, `*.baidu.com` | Baidu DuerOS voice backend |
| `coolaf.com` | leftover debug endpoint (finding 6) |

(NTP to `*.time.edu.cn` is benign and can be left alone, or pointed at your own
time source.)

## Severity summary

| # | Finding | Severity |
|---|---|---|
| 1 | Plaintext, shared-secret, impersonable cloud channel | **HIGH** |
| 4 | Vendor OTA gated by server-supplied MD5; no boot-gate signature | **HIGH** |
| 5 | No real TLS trust anchor (test certs only) | MEDIUM |
| 4a | Signed voice-platform OTA uses deprecated RSA-1024 | MEDIUM |
| 6 | Leftover debug endpoint in production | LOW |
| 3 | Voice data crosses the plaintext link when used | LOW–MEDIUM |

## Responsible-disclosure note

These weaknesses are published for **owner awareness and defensive action**
against a shipping consumer device that reaches undocumented third-party
infrastructure. The unredacted technical detail (literal secret, offsets,
impersonation procedure) is **not** published here. A vendor wishing to remediate
can open an issue to establish a private channel for the full report.
