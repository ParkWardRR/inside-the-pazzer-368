# Firmware history — every version the vendor has shipped

The Pazzer updates over the air from a vendor cloud bucket (see how we found that
in the [README](README.md)). That bucket turned out to be **publicly listable**,
so we could enumerate not just the version our unit runs, but **every build the
vendor has ever published** for this product — and for its whole sibling product
line.

All firmware for the Pazzer 3.68 carries the product code **`PKP4-JL`**. Scraped
2026-12-08.

## What we found

- **12 published `PKP4-JL` images = 8 distinct code bases + 4 pure relabels.**
- **Nothing newer than what ships today** — the latest "version" is just a relabel
  of the current build.
- **The cloud surface never changed.** Every cloud server name and message topic is
  byte-identical across every build from Oct 2026 to Nov 2026.
- **No firmware lock, no anti-rollback, no signature check** appears in *any* build
  — the security weaknesses ([SECURITY.md](SECURITY.md)) have been present the whole
  time and were never fixed.
- **Only the application ever changes.** The config, resources, and boot sounds are
  byte-identical across all 12 images.

## The lineage

Eight distinct code bases, in upload order (version label = the label the vendor
settled on after the relabel shuffle below):

| Version | app size | Uploaded (UTC) | Notable change |
|---|---|---|---|
| V103 | 10,529,116 | 2026-10-13 | (baseline) |
| V106 | 10,528,988 | 2026-10-14 | dropped the *Pictures* and *Transfer* menu features |
| V106* | 10,475,932 | 2026-10-22 | ~52 KB of code removed (same version label) |
| V107 | 10,477,820 | 2026-10-23 | update-check UI reworked ("Already up to date", etc.) |
| V108 | 10,477,820 | 2026-10-23 | localization tweak ("about 10 minutes… please wait") |
| V109 | 10,478,044 | 2026-10-24 | firmware-update screen rewording |
| V111 | 10,482,140 | 2026-11-24 | **timezone-offset support**; resumable-download file |
| **V113** | 10,487,520 | 2026-11-30 | **what ships now** — SD-card error handling, EPUB shelf path |

Labels `V104`, `V105`, `V110` were never published. `V112` and `V114` exist only as
withdrawn relabels (below).

> **Version labels are not unique.** V106, V107, and V109 each label *two different
> builds* — V106 at two different sizes. The only reliable identifier is the file's
> checksum, never the version string.

## The relabel habit

Four times, the vendor uploaded a build and then re-uploaded the **identical code**
under the **next-lower** label a few hours later — and the OTA backend serves the
lower label. In each case the only difference between the two files is **a single
ASCII digit** inside an embedded version string:

| Uploaded first | Re-uploaded as | Bytes changed |
|---|---|---|
| V107 (13:07) | V106 (13:42) | 4 |
| V109 (09:07) | V108 (09:30) | 7 |
| V112 (12:45) | V111 (14:17) | 6 |
| V114 (02:09) | V113 (06:08) | 7 |

So **"V114" is not a newer version** — it's the same code as V113 with one digit
flipped. Chasing it is pointless, and the withdrawn labels stay downloadable
forever. This is the vendor's standing habit, not a one-off.

## The vendor makes a whole family of these

The same bucket ships firmware for the vendor's **entire product line**, all built
on the same JieLi AC791N SoC/SDK family as the Pazzer. Other reader lines we saw
(by their product codes and how many builds each):

| Product code | Builds | Image size |
|---|---|---|
| **`PKP4-JL`** (the Pazzer 3.68) | 12 | ~10.8 MB |
| `PKS3-JL` / `PKS3-10x` | 30 | 12.0–15.2 MB |
| `PKX1_AIR-JL` | 20 | ~12.1 MB |
| `PKV3-JL` | 14 | ~15.1 MB |
| `PKS1_AIR-JL` | 6 | ~10.8 MB |
| `PKS1-10x`, `PKS1_EN-106` (older gen) | 9 | 9.3–10.6 MB |

Plus non-reader firmware in the same bucket — thermal printers, a few others — that
don't concern this device. **93 of the 122 objects** carry the shared AC791N family
tag. So the Pazzer is one SKU in a broad white-label e-reader catalogue, and the
findings here very likely generalise across the family.

## A loose end: a version string hidden in a second USB identity

Each build embeds **two** USB storage identities. The one our unit actually shows
(`WL82 / UDISK / 1.00`) is the same in every build, so it tells you nothing about
the version. The *other* one carries a short tag that **does** track the build
(`…V1.0`, `…V1.6`, `…V1.8`, `…V1.9`, `HOME`). We never got the device to present it
— it's probably tied to the microSD slot — so reading the firmware version over
plain USB remains an untested idea, noted here as a curiosity.

---

*How each fact was established (byte-diff method, traps, and the full per-version
breakdown) is kept in the private working repo; this is the reader-facing summary.*
