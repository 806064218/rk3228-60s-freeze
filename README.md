# RK3228 / RK3228B TV boxes: mainline Linux end to end

**In one line.** A complete boot chain for these boxes — loader, u-boot, secure world, root
filesystem — written as a runbook with a checkable result at every step, plus the record of what a
generic stack gets wrong on this board: the component that decides whether it survives its first
minute, and the pin that decides whether its WiFi works at all.

## The board and the stack this was measured on

| | |
|---|---|
| Set-top | **EC6108V9E**, the RK3228B variant. The model name alone does not identify the SoC — the sibling model EC6108V9 is a Hi3798MV100 board, a different SoC family with a different boot chain — so the SoC row below, not the badge, is what this record is keyed to. |
| SoC | Rockchip **RK3228B**, four Cortex-A7. Vendor device tree: `rockchip,rk3228b`. Chip id `0x3228` read at GRF + `0x48c`; that value does not distinguish A from B. |
| Memory / storage | **1 GB DDR3** / **4 GB eMMC** (≈3.5 GiB visible to Linux) |
| Onboard WiFi | Realtek **RTL8189ES** on SDIO, host `mmc@30010000`, ids `024c:8179`. Some units of this family carry an 8188FTV instead, which needs a different driver — `wifi.md` §5. |
| Boot media | boot chain in eMMC, root filesystem on an SD card — `runbook.md` §1, §3 |
| Bootloader | mainline u-boot **2022.04** (the build Armbian ships) and **2026.04** |
| Kernel / distribution | Armbian community **26.11.0-trunk.130** — Debian **trixie** user space on Armbian's mainline kernel **6.18.63-current-rockchip**, not on Debian's own kernel package. Part of the A/B work also ran **24.2.5** with **6.6.22**, and says so where it matters. |
| EL3 as shipped | vendor **`51.1.0-333-gc9d95d1`**, 2018-08-17, 702,396 bytes |
| EL3 as replaced | upstream **OP-TEE 4.11.0**, built from source, same size and load address |
| Console | USB-TTL on the board's UART2 pads: **1 500 000** baud for the loader, **115 200** for Linux. HDMI for the kernel, SSH over the wired interface. |

One board was measured. Where a statement depends on the individual unit rather than the model, it
says so at that point.

```
maskrom  →  idbloader (DDR init)  →  u-boot  →  FIT { kernel, device tree, EL3 }
                                                        ↓
                                               kernel  →  root filesystem
```

## Does this apply to you?

- **The box stops after about a minute.** 41.5 s from power-on with four cores, no log, no panic,
  power cycle to recover → `docs/quickstart.md` §A, then `runbook.md` §4.
- **The WiFi never appears.** `mmc1: Failed to initialize a non-removable card`, no `wlan0` →
  `docs/quickstart.md` §B, then `wifi.md`.
- **Neither of those.** The rest of this file is about what the box does, not about what to do
  about it.

`docs/quickstart.md` is one screen, no register names, and says how long each fix takes.

## The one thing that bites

These SoCs have no open BL31 port — `plat/rockchip/` carries nine platforms and not this one, nor
its siblings [S9] — so what a distribution ships as EL3 is the vendor's combined `trust.img`
[S10], or, as here, an OP-TEE build from source with no separate BL31. One build of that vendor
file, the one Armbian has shipped since 2021-07-17 [S10], carries a periodic task
that runs every 60 s and, whenever its chip-identification precondition is not met, parks the DRAM
clock and closes both PHY gates [S1][S2][S3]. Nothing in a mainline chain meets that precondition.
Nothing in the file undoes it either: the initialisation path has a park-on-unknown-chip branch,
and the periodic task reaches the same routine. The task then reloads and fires again every 60 s.

That build is not the first to behave this way — the earliest field reports are from 2020, against
an image that carried a different build of the same component [S15]. The file changed; the
behaviour did not.

On the boards where this lands, the system stops at **41.5 s of uptime** — 60 s minus the 18.5 s
between the timer being armed and the kernel starting to count uptime. No log, no panic, no reboot,
and a power cycle is the only way back.

Upstream OP-TEE for the same platform has no such task [S8]. It boots here, and then ran five
hours.

## What is in here

| File | The question it answers |
|---|---|
| **`docs/quickstart.md`** | Is this about my box, and how long will it take? One screen, two symptoms, no register names. |
| **`docs/runbook.md`** | How do I get from a stock box to a running system, and how do I know each step worked? |
| `docs/mechanism.md` | What exactly does that task do, which registers does it touch, and why can nothing undo it? |
| `docs/evidence.md` | What was run, what did it rule out, what do the field reports say, and how was the method kept honest? |
| `docs/wifi.md` | Why the onboard SDIO WiFi never enumerated — the chain from device tree to packet, the one pin with two owners, the fix, and the three-command check for another board. |
| `docs/sources.md` | Where does every claim come from — document, source file, commit, or forum post with a date? |

Read `quickstart.md` if you are deciding whether to bother; `runbook.md` if you are doing the work;
`mechanism.md` if you only want to know why the box stops; `wifi.md` if the WiFi is the thing that is
broken.

## Status

| Item | Value |
|---|---|
| Board | EC6108V9E set-top, RK3228B, four cores |
| EL3, as shipped | `51.1.0-333-gc9d95d1`, 2018-08-17, 702,396 bytes |
| Kernel / distribution | mainline 6.18.63 and 6.6.22; Armbian 26.11 and 24.2.5 |
| Bootloader | mainline u-boot 2022.04 and 2026.04 |
| Replacement EL3 | upstream OP-TEE 4.11.0, built from source, same size and load address |
| Result of the replacement | four cores, both grid points, login prompt, then **18,031 s across 300 expiries** |
| DRAM frequency scaling | node present in the device tree, `status = "disabled"`, opt-in only [S10] |
| Onboard WiFi | RTL8189ES on SDIO (`024c:8179`). Silent under the distribution device tree; one pin reassignment fixes it. After the fix: enumerates 2.2 s into boot, 24 APs in a scan, joins a WPA2-PSK network, DHCP lease, traffic through it — `wifi.md` |
| Fix for the 60 s stop, in firmware or distribution | none |

## What is not in here

- **No binaries, no images, no offsets into the firmware image.** The vendor file is described by
  behaviour and by the register values it acts on. It is not redistributed, and no procedure for
  editing it is given.
- **No workaround as a solution.** Booting with one core, swapping one closed build for another,
  and writing the identifier the task expects are all listed in `runbook.md` §8 with what each
  costs. None of them is a fix: they leave the periodic task in place.
- **No claim about intent.** Where the record says a routine does something, that is an
  observation about an effect, not a statement about why it was written.
- **No claim that a DRAM rate change works or fails here.** It is not reachable under the default
  configuration, and reachability was not manufactured to find out.

## Notice

An analysis and procedure record. Where a number appears it came either from a register dump or a
run on the board above, or from a document cited in `sources.md`; the two are kept apart on
purpose. Text is MIT-licensed (`LICENSE`). The firmware discussed is not part of this repository
and is not covered by that licence — no copy, no permission, no claim.
