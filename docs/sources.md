# Sources

> "The board" in the M entries below: EC6108V9E / RK3228B, 1 GB DDR3 / 4 GB eMMC, Armbian
> 26.11 with kernel 6.18.63 — except where an entry names another stack. Full list: `README.md`.

Every factual claim in this repository is either **measured on the board** (and labelled as such,
with the run described in `evidence.md`) or **taken from a source listed here**. Inline markers
`[S#]` point at this table.

Three classes, kept apart on purpose:

- **D** — a document or source file the reader can open;
- **F** — a field report by someone else, quoted with its date and URL;
- **M** — a measurement made for this record. Not a citation; listed here only so the set is
  complete and the boundaries are visible.

---

## D — documents and source files

**S1 · Rockchip, *RK3228A/RK3228B Technical Reference Manual*, revision 1.0, January 2016.**
Used for: the CRU chapter — the per-PLL work-mode field (`dpll_work_mode`: slow / normal), the PLL
divider field layout and the worked frequency example (§3.8.1), the PHY clock-gate register and
its "high disables the clock" semantics, and the reset values (§3.6). The GRF chapter for the
scratch register at `+0x5d8` (§5.3), whose access attribute is given as `W` in the summary table
and `RW` on the register page. The TrustZone chapter for the secure/non-secure boundary and for
the secure monitor being the only entry from an operating system. The clock chapter also states
the single 24 MHz crystal input.

**S2 · Linux, `drivers/clk/rockchip/clk.h`.**
`RK2928_PLL_CON(x)`, `RK2928_MODE_CON` (`0x40`), `RK2928_CLKGATE_CON(x)` (`x*4 + 0xd0`), and the
`GFLAGS` combination that makes a gate write both high-word-masked and *set-to-disable* — i.e.
writing 1 turns a clock off. Without this file the two constants in `mechanism.md` §4 read
backwards.

**S3 · Linux, `drivers/clk/rockchip/clk-rk3228.c`.**
The `dpll` entry passing `RK2928_MODE_CON, 4, 6` (work-mode bit 4, lock bit 6); the rate table
that fixes 24 MHz as the reference and 1.2 GHz as refdiv 1 / fbdiv 50; the gate factors that name
`ddrphy` and `ddrphy4x` at `CLKGATE_CON(7)` bits 0 and 1; `PCLK_GRF` at `CLKGATE_CON(10)` bit 0.

**S4 · Linux, `include/soc/rockchip/rockchip_sip.h`.**
`ROCKCHIP_SIP_DRAM_FREQ` (`0x82000008`), the sub-command numbers, and the shared-memory page —
the non-secure end of the DRAM-scaling interface.

**S5 · Rockchip kernel, branch `release-3.10`, `include/linux/rockchip/psci.h`.**
The same interface from the vendor side: `PSCI_SIP_DRAM_FREQ_CONFIG` (`0x82000008`),
`PSCI_SIP_SHARE_MEM` (`0x82000009`), `PSCI_SIP_RKTF_VER` (`0x82000001`). Two independently
published headers describing the same call numbers is what makes the interface a documented fact
rather than an inference.

**S6 · Linux, `drivers/devfreq/rk3399_dmc.c` and `drivers/clk/rockchip/clk-ddr.c`.**
The consumer side: what a caller does before and after asking for a rate change. This is the
"operating system participates" half of `mechanism.md` §7.

**S7 · U-Boot, `drivers/ram/rockchip/dmc-rk322x.c`.**
The same SoC's DDR initialisation, including the thresholds at which U-Boot stops using the DLL and
hands over to the fixed-delay path, which split the frequency range into three groups. The existence of this file is also the reason the platform can be
brought up from mainline at all.

**S8 · OP-TEE, `OP-TEE/optee_os`, tag `4.11.0`** (BSD-2-Clause).
Tarball `optee_os-4.11.0.tar.gz`, sha256
`e357633822c5382adbbb3c62781eb362afd8260599a5ce158a243ead74beee8e`.
Used for: `core/arch/arm/plat-rockchip/conf.mk` — the `rk322x` flavor block quoted in
`runbook.md` §4, including `CFG_TZDRAM_START 0x68400000`, `CFG_TZDRAM_SIZE 0x00200000`,
`CFG_SHMEM_START 0x68600000`, `CFG_SHMEM_SIZE 0x00100000`, `CFG_PSCI_ARM32`,
`CFG_BOOT_SECONDARY_REQUEST`; `core/arch/arm/plat-rockchip/` for the platform files and the
`sm_platform_handler` hook, which five platforms implement and Rockchip does not.

**S9 · ARM Trusted Firmware, `plat/rockchip/`.**
Directory listing as of this record: `px30`, `rk3288`, `rk3328`, `rk3368`, `rk3399`, `rk3568`,
`rk3576`, `rk3588`, `rv1126b`. No `rk322x`, no `rk3128`, no `rk3036`. This is the single fact
behind "why a closed EL3 at all" — those platforms take an open BL31 with OP-TEE as BL32; these
three have no BL31 port, so a distribution's only EL3 is the vendor's combined image.

**S10 · Armbian build repository, `packages/blobs/rockchip/`.**
Four files, all `rk322x`: three DDR blobs and `rk322x_tee.bin`. No TEE blob for any other SoC —
because the others build theirs from source [S9]. Commit `baf9815f`, 2021-07-17, records the
switch from the open-source TEE to this blob, for DRAM frequency support. The same repository
carries five `rk322x-dmc-driver-*` changes that add the kernel side, and the device tree they add
keeps the memory-controller node `status = "disabled"`.

**S11 · AOSP boot image header.**
The `ANDROID!` header layout — kernel, ramdisk, `second` stage, page size — used to describe where
the device tree sits in the vendor boot image discussed in `evidence.md`. Public and stable.

**S12 · Linux, `drivers/mmc/host/dw_mmc.c` and `dw_mmc-rockchip.c`.**
The MMC/SDIO host controller driver. `dw_mci_set_ios()` sets `PWREN` bit 0 at offset `0x004` on
`MMC_POWER_UP` — the write that succeeds while the pad belongs to something else. It is also the
layer below which the host reported no card, so no amount of driver-side configuration changes the
outcome.

**S13 · Linux, `drivers/pinctrl/rockchip/pinctrl-rockchip.c`.**
The `rk3228` pin controller, including the runtime ownership listing at
`/sys/kernel/debug/pinctrl/*/pinmux-pins`. Used in `wifi.md` §3: pin control is exclusive, and
that listing names the device holding a pin — which is what identified the conflict.

*(Numbering follows the order entries were added, not their class: S21 and S22 below also belong
to this section.)*

**S21 · The `rk322x` device tree shipped by the distribution used here.**
The `pwm1-pin`, `pwm2-pin` and `pwm11-pin` groups, and which node references each. Relevant to
`wifi.md`: this tree maps PWM1 onto `bank0 pin30`, a pin the same SoC also uses for `sdio_pwren`.

**S22 · The device tree carried in the factory boot image of the board measured here.**
Used only for pin assignment: which pins `pwm1-pin` and `pwm2-pin` name, and the fact that
`pwm11-pin` (`bank0 pin30`) is defined and referenced by no node. Located inside the image using
the container layout in S11. No code, no offsets, no redistribution.

---

## F — field reports

Each entry: who, when, what they saw, what they did, what happened. Quoted as written; the
quotations are short and attributed.

**S14 · Armbian forum, *CSC Armbian for RK322x TV box boards*, topic 34923.**
`https://forum.armbian.com/topic/34923-csc-armbian-for-rk322x-tv-box-boards/`
The long-running thread for this target (3000+ replies). It is the place where the symptom is
reported, and also the reason it is hard to find: the reports sit inside a thread whose subject
is the board family, not the failure.

**S15 · hexdump and Alessandro, Armbian forum, 2020-02.**
Two independent measurements of the same interval in the same thread. hexdump: the box "absolutely
reliably shut down after **exactly 60 seconds** each time (and in those 60 seconds booted fine up
until x11)" for every image he tried, LibreELEC and Armbian alike — and it worked afterwards once
he wrote the trust image from the box's own eMMC to the card. Alessandro, measuring with a
stopwatch: "**exactly 60s** from the moment you plug the power supply and the moment the TV box
goes OFF". Two things make this the most useful early pair: the interval is measured rather than
estimated, and the change that fixed it was a different secure-world image — not a kernel, a
driver or a supply.

**S16 · fabiobassa (maintainer), Armbian forum, 2020-11-27**, replying to zero48.
"I suspect you have one of the few, but very few hellish boards that use a particular trust os",
followed by a procedure to try a different trust image. This is the maintainer-side statement of
the same conclusion, seven years before this record: it is a property of *which* secure-world
image a board runs, and it affects few boards.

**S17 · sam6o9, Armbian forum, 2025-09-15 and 2025-09-16.**
"almost every one (even multitool) goes to a black screen and freezes **exactly after 60
seconds**"; and, the next day, that the older workaround "only worked with multitool.img — with
new armbian images it doesn't even boot after applying the trick". The second half matters: the
same workaround, applied to two images that carry different secure-world builds, gives two
different results.

**S18 · Victor Picinin, Armbian forum, October 2025 and January 2026.**
"boots into armbian fine but after like **60sec** the screen turns black and both blue LED stays
on". He then replaced the secure-world image with `rk322x_tee_1.0.1-72-gf230aa2.bin` and reported
the interval changing to about **30 minutes** before it still failed, and later reported the
problem resolved after rebuilding both the tool image and the distribution image with that
component. Recorded as he wrote it: this is a report of the interval moving, not of the mechanism
disappearing, and it is consistent with a different build carrying a different subset of the same
routine.

**S19 · LibreELEC forum, *[UNOFFICIAL][RK3228/RK3229] builds*, thread 25236** and the poster
pages of `presko` (2024-04-19) and `jatinegara` (2024-11-03).
Two reports of a box that reaches the user interface and then stops on its own within about a
minute — "one minute maximum" and "maybe 30sec or so". Neither is a stopwatch measurement against
a grid, so they are listed as consistent reports, not as data points for the timing law.

**S20 · 恩山无线论坛, thread 8325154, 2023-12-31.**
A step-by-step guide to writing Armbian onto RK3228/RK3229 boxes over USB. It has been read and
replied to for years and contains **no** report of a one-minute stop. Its usefulness here is
negative evidence: a widely-read how-to for exactly this family, where the failure does not
appear. That is consistent with S16 — the affected set is small, not universal.

---

## M — measurements made for this record

Not citations. Listed so the boundary between "read somewhere" and "observed here" is explicit.
Each is described, with its controls and its failure modes, in `evidence.md` (M1–M7) or
`wifi.md` (M8–M9).

| # | What was measured |
|---|---|
| M1 | Five clock-controller registers and the GRF scratch register, read on a running, healthy board, in four dumps across two kernel versions |
| M2 | The death point on a 60 s grid: 41.5 s with four cores at boot; 221.4 s when one path was removed; 3622 s survived when all three were |
| M3 | Single-core boot: no failure beyond 300 s |
| M4 | A delayed second core: death at the next grid point, not a fixed interval after the core appears |
| M5 | Five single-variable changes with their outcomes, and five predictions written before them |
| M6 | The replacement booted: four cores, both grid points, login prompt, then 18,031 s across 300 expiries |
| M7 | The scratch register accepts and returns a written value across a reset (so it is `RW`, not `W`) |
| M8 | Pin ownership and one reassignment: before, `bank0 pin30` was held by PWM1 and the SDIO host reported no card; after, the same pin was held by the SDIO controller and the card enumerated 2.2 s into boot — three consecutive re-enumerations, then again after a reboot, with the core rail and PWM1 unchanged |
| M9 | The repaired link used end to end: WPA2-PSK association on channel 3 at −6 dBm and 72.2 Mbit/s, a DHCP lease, three of three probes to the gateway at 3.2–4.2 ms, one request answered `HTTP 204`; the vendor driver logged one `cfg80211_ch_switch_notify` warning on the join path. Throughput not measured |

---

## What is deliberately not cited

- **The contents of the vendor image.** It is described by behaviour observed from outside, by
  the register values it acts on, and by comparison with other published builds. No byte offsets,
  no listing, no reconstruction is published here, and the file itself is not redistributed.
- **Any claim about intent.** Where the record says a routine does something, that is an
  observation about an effect. Why the routine exists is stated only where a public document
  describes the feature it belongs to [S4][S5][S6].
- **Any claim that a rate change works or fails on this board.** It is not reachable under the
  default configuration [S10], and reachability was not manufactured for this record.
