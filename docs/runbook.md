# Runbook: from a stock box to a running system

> Measured on: EC6108V9E / RK3228B, 1 GB DDR3 / 4 GB eMMC, boot chain in eMMC with the root
> filesystem on an SD card, Armbian 26.11 with kernel 6.18.63, vendor EL3 `51.1.0-333-gc9d95d1`.
> Full list: `README.md`.

The whole chain, in the order it has to happen, with a result you can check at every step and a
named cause when a check fails. Written from one board, so each step states what it assumes; a
step that assumes something the reader's board does not have is marked.

Terms, if a word below is unfamiliar: `mechanism.md` §10. Sources: `sources.md`, cited as `[S#]`.

---

## 0. Decide whether this applies

| Assumption | How to check it | If it fails |
|---|---|---|
| SoC is RK3228 / RK3228B (RK3229 behaves the same for everything here) | the marking on the chip, or `/proc/device-tree/compatible` on any running Linux | not this record |
| Four cores | `nproc`, or the SoC datasheet | a single-core boot never reaches the failure in §8, and everything else here still applies |
| The box boots from a medium you can write, or has a maskrom entry | §2 | without a recovery path, do not start |
| You have a second machine with USB and a card reader | — | needed for every read-back check below |

The chain this runbook assumes:

```
maskrom  →  idbloader (DDR init)  →  u-boot  →  FIT { kernel, device tree, EL3 }
                                                        ↓
                                               kernel  →  root filesystem
```

`EL3` is the secure-world image. On this SoC it is a single file that carries both the secure
monitor and the secure payload [S9][S10]. Which build of it you put in the FIT decides the
outcome of §8 before anything else in this document matters.

---

## 1. Identify what you have, read-only

Do this before writing anything. Three facts decide every later step.

**The SoC.** RK3228, RK3228B and RK3229 share the platform; the differences that matter here are
in the cached chip identifier, not in the boot path. A board that reports `3229` follows the same
runbook.

**The secure-world build.** The loader prints it, once, before the kernel starts. On this family
the console is UART2 at **1 500 000** baud — not 115 200, which is what the Linux side uses
later. The line to look for is a version string of the form `x.y.z-NNN-gXXXXXXX`, printed by the
secure payload during its own initialisation. Record it; it is the single most useful number in
this document.

**The storage layout.** Which medium holds the boot chain, which holds the root filesystem, and
whether they are the same device. Getting this wrong is the most common way a change appears to
do nothing: writing to a medium the board does not boot from looks exactly like a change with no
effect.

> **Check.** You can state, in one sentence, which device the boot ROM reads the chain from. If
> you cannot, stop here and find out — the loader's own console output names the device it read
> the image from, and that is the read-only answer.

---

## 2. Establish a recovery path before writing anything

Every write below touches the boot region. None of them touch a filesystem, and none of them can
damage data — but a wrong image means the board does not start, and the way back has to exist
before you need it.

The recovery path is the SoC's maskrom, reached over USB, independent of what is on the medium.
Entering it is a board-specific procedure (a test point held during power-up on this family).
Two rules that are not board-specific:

- make the contact **before** applying power, and release it once the device enumerates; do not
  make or break it while the board is powered;
- confirm the device enumerates and that you can **read** a sector back, before you write one.

> **Check.** Read the first sector of the medium through the maskrom path and get the partition
> table back. A path that can read can usually write; a path that has never read anything is not
> a recovery path yet.

Two more things worth knowing before §3:

- **The boot region is ahead of the first partition.** A first-stage loader, then u-boot, then
  the FIT. Writing there does not move or resize any partition.
- **Keep a copy of whatever you are about to overwrite**, on the second machine, and verify the
  copy by reading it back. It is the only way to answer "was it like this before?" later.

---

## 3. Lay down the boot chain

Three pieces, in this order, into the boot region:

1. **First-stage loader** — DDR initialisation plus the small loader that brings up the next
   stage. It is SoC-specific and memory-configuration-specific; a loader built for a different
   DRAM part fails as "no console output at all", which is indistinguishable from a dead board.
2. **u-boot** — mainline works on this family. It reads the FIT from the same region.
3. **FIT** — a container holding the kernel, the device tree, and the EL3 image, each as an
   entry with its own load address, entry point, and data offset/size.

Where the pieces come from: the distribution's build for this target produces all three, and the
u-boot tree carries the DDR initialisation driver for this SoC [S7]. Building the chain yourself is
a larger job than the rest of this runbook and is a project in its own right; using a
distribution's build and replacing only the EL3 entry (§4) is the smaller change and the one
measured here.

> **Check.** The loader console shows the u-boot banner, and u-boot reports reading the FIT.
> Nothing after this point can be diagnosed until that much is true.

If nothing appears on the console, the order that finds the cause fastest:

| | |
|---|---|
| wrong baud rate | this family's loader speaks **1 500 000**, not 115 200 — a Linux console at 115 200 shows the kernel and nothing before it |
| loader not executed at all | the boot ROM did not accept it: wrong region, or a loader for a different DRAM configuration |
| loader ran, then silence | the FIT was not found, or its first entry's load address does not match where it was linked |
| banner, then a reset loop | the EL3 entry is the wrong size or the wrong image for that slot |

Where the FIT's entries point is not arbitrary: the EL3 entry's load address has to equal the
address the secure image was linked for, and its size has to match what the entry declares. On
this platform those are `0x68400000` and 2 MB of TZDRAM, with a 1 MB shared page above it
[S8]. Those defaults match the vendor image, which is why §4 can be a same-size swap.

---

## 4. Put the secure world in the FIT

Two options. Both are legitimate; they differ in what you can inspect afterwards.

| Option | What it is | Consequence |
|---|---|---|
| the vendor image the distribution ships | one closed file, EL3 and payload together | you cannot read it, rebuild it, or fix it — and on one build it ends the boot (§8) |
| upstream OP-TEE, built from source | the secure payload alone, no separate BL31 | readable, rebuildable, and it does not contain the task in §8 |

**Building the second one.** It is an ordinary cross-compile against the vendor-independent
source tree [S8]:

```
curl -LO https://github.com/OP-TEE/optee_os/archive/refs/tags/4.11.0.tar.gz
# sha256 e357633822c5382adbbb3c62781eb362afd8260599a5ce158a243ead74beee8e
tar xf 4.11.0.tar.gz && cd optee_os-4.11.0
make PLATFORM=rockchip PLATFORM_FLAVOR=rk322x \
     CROSS_COMPILE=arm-linux-gnueabihf- -j"$(nproc)"
```

Host packages beyond the cross compiler: `python3-pycryptodome`, `python3-pyelftools`,
`device-tree-compiler`. `pyelftools` is the one that fails late, at the link step, with a message
that does not name it.

Two packaging steps, both consequences of how the FIT references an entry:

1. **Strip the container header.** `tee.bin` begins with a 28-byte header (magic, version, arch,
   flags, init size, load address, memory usage, paged size). The FIT wants the payload, not the
   container. After stripping, the first word is the entry instruction.
2. **Pad to the size the entry declares.** Same size in means the entry's `data-size`, `load` and
   `entry` all stay valid and nothing else in the FIT has to be recomputed. Do not shrink the
   padding to "save space"; the following entries were placed assuming this one's length.

If the board's FIT declares a different load address, override the build's `CFG_TZDRAM_START` to
match it rather than editing the image.

**On images that carry a hash or signature for that entry**, this step does not apply. Those
entries cannot be replaced without the key that signed them, and this record offers no way
around that — the options there are to keep the vendor image or to build a complete chain from
source.

> **Check.** A secure-world banner appears before the kernel banner, then `nproc` reports 4 and
> `/proc/stat` shows four `cpuN` lines accumulating. If the banner appears but only one core
> comes up, the problem is PSCI, not the payload — check that the entry was built with
> `CFG_PSCI_ARM32` and that secondary-core bring-up is enabled [S8].

**What the swap changes, and what it does not.**

| | vendor image | upstream build |
|---|---|---|
| the 60 s periodic task | present | **absent — the code does not exist** |
| bringing up secondary cores | works; waits with no timeout | works; bounded wait, returns an error on failure |
| a DRAM rate request over SMC | accepted, work delegated outside the image | refused (or generic unknown-call error) |
| trusted applications shipped in the image | a media-decryption TA, a remote-wake TA, eFuse and RPMB helpers | absent; the kernel reaches these by its own paths, and the media one has no Linux consumer |
| kernel, device tree, bootloader, DRAM timing | — | **unchanged** |

Only the third row costs anything, and only on a board where the kernel side of DRAM scaling has
been enabled. On the target here it is disabled in the device tree [S10], so no request is ever
made.

---

## 5. Root filesystem

Independent of §3–§4 except for one thing: **the kernel finds its root by name, and names
collide.**

- Partition the medium, make the filesystem, and give it a **fresh UUID**. Images from the same
  build source can carry the same UUID — two releases of one distribution did here — and a board
  with two of them will pick one at random, or worse, boot one kernel with the other's root.
- Point the boot configuration at that UUID, and remove any one-shot debug arguments left over
  from earlier experiments (`init=`, `rootdelay=`, `ip=`). A stale `init=` is the classic way to
  get a system that boots and then does nothing visible.

> **Check.** `findmnt -no SOURCE /` names the device you intended, and `/proc/cmdline` carries
> the same device in `root=`. That answers "which root filesystem am I in" — it does **not**
> answer "which medium did the boot ROM read the chain from" (§1, §3).

---

## 6. Verify the boot

Four checks, in increasing cost. The uptime numbers are not arbitrary — see §8.

| Check | Command | Pass |
|---|---|---|
| cores | `nproc`; `cat /sys/devices/system/cpu/online` | `4`; `0-3` |
| first grid point | sample `uptime` at ~45 s and again at ~60 s | still responsive past 41.5 s |
| second | sample again after ~4 min | still responsive past 221 s |
| PSCI health | `dmesg`, grepped for `psci` | no errors, no CPU hotplug failures |

If the board dies at the first or second of those, go to §8 — do not start changing the kernel.

A note on what "it booted" is worth: a boot proves the chain is coherent. It says nothing about
stability. The acceptance run for anything in this document is several multiples of the period,
under real load, on the resource the change touched — `evidence.md` has the two soaks that were
actually run and what each one does and does not cover.

---

## 7. After it boots

Four things that are not part of the chain but will be mistaken for chain problems.

**Display.** The kernel picks a mode from the sink's EDID. A monitor accepts modes a television
rejects; the symptom is "works on the monitor, black on the TV", and the television's own message
is usually the useful one ("unsupported resolution"). Force a conservative mode from the kernel
command line, one change at a time:

```
video=HDMI-A-1:1920x1080@60      # then @50, then 1280x720@60, then append D for DVI
```

A connector that shows `crtc=(null)` in `/sys/kernel/debug/dri/0/state` never got a working mode
set — that is the confirmation, not the guess.

**Network.** If the board has one, check the link speed and whether the port it is plugged into
is a switched port on a router rather than an ISP port bound to a set-top service. A port that is
bound will not pass ordinary LAN traffic, and the symptom is "the interface is up and has no
address".

**Storage identity.** See §5. Before inserting a second medium that was built from the same
source, change its UUID: `tune2fs -U random /dev/<device>`.

**WiFi.** If the onboard module is silent — the SDIO host reports no card at all — check who owns
`bank0 pin30` before touching the driver or the supply:

```
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep "pin 30 "
```

On this board the distribution device tree gives that pin to PWM1 (the `vdd_arm` regulator), while
the same SoC uses its other function for `sdio_pwren`, the SDIO controller's power-enable output.
The controller sets its enable bit, the write succeeds, and the signal stops inside the SoC. One
overlay reassigns the pin; `wifi.md` has the diagnosis, the fix and the verification.

**Joining a network on a minimal image.** The image measured here carries `wpa_supplicant` and
`systemd-networkd` and no `dhclient`, `dhcpcd` or `nmcli`. One config file for the supplicant, one
unit that owns the interface, one `.network` file — `networkd` does DHCP itself:

```
# /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
ctrl_interface=/run/wpa_supplicant
country=CN

network={
    ssid="<name>"
    psk="<passphrase>"
}
```

```
systemctl disable --now wpa_supplicant.service      # dbus-activated; one owner per interface
systemctl enable --now wpa_supplicant@wlan0.service
```

And one `.network` file, so `networkd` runs DHCP on the interface by itself:

```
# /etc/systemd/network/25-wlan0.network
[Match]
Name=wlan0

[Network]
DHCP=yes

[DHCPv4]
RouteMetric=600
```

Then `systemctl restart systemd-networkd`, and `iw dev wlan0 link` should name the access point
with a signal and a bitrate. The route metric keeps the wired interface first when both are up.

To go back to wired only, and stay there across reboots:

```
systemctl disable --now wpa_supplicant@wlan0.service
mv /etc/systemd/network/25-wlan0.network{,.disabled}    # networkd leaves it alone
ip link set wlan0 down
```

Putting it back is the same steps in reverse: `mv` the file back, then
`systemctl enable --now wpa_supplicant@wlan0.service`.

The overlay is unaffected either way: the card keeps enumerating at boot, it simply has no network on
top.

---

## 8. When it stops at about 41.5 s

The failure this record exists for. Use the symptom, not the theory.

| Symptom | What it means | What to do |
|---|---|---|
| stops at ~41.5 s of uptime, four cores, no log, no panic, needs a power cycle | the EL3 build in the FIT carries the 60 s task and its precondition is unmet | §4, second option |
| **after** a partial change, stops later but still on a grid (e.g. ~221 s) | same task, cumulative branch — you have already removed one of its paths and the divider walk is now what gets there | keep going: remove the remaining paths |
| never stops with one core, always with four | same task — its early-out is "exactly one core" | §4, second option |
| never stops at all, same firmware | the boot-time identification also failed, so the handler is inert on this board | nothing to fix; it still ticks |
| stops at a time that moves when you change kernel log level or verbosity | not this — the instrument moved the number | `evidence.md` §2, instrument faults |

The second row is the one that gets misread. An unmodified stock unit does **not** stop at 221 s;
it stops at 41.5 s. The later grid point only appears once one of the task's two paths has been
removed — it is a symptom of work in progress, not of a different fault.

There is no way to tell in advance. The identification happens at boot and the first tick is the
test, so the answer is simply whether the box is still answering after a minute — which is why
"it has been up for ten minutes" is the only field test worth quoting, and why a report of "it
freezes sometimes" carries no information.

**Retired approaches, and why they are not in this runbook.** All three keep the closed image:

- *boot with one core* — works, and costs three quarters of the machine;
- *swap one closed build for another* — the symptom moves or disappears, the timer stays, and
  which builds behave which way is a property of files that cannot be inspected;
- *write the identifier the task expects from the bootloader* — the value is known, the write is
  one store, and it has not been run here. It would convert "who was supposed to write this" into
  a measurement, not into a fix: the periodic task would still run every 60 s, one mis-compare
  away from the same outcome.

The shape of the failure, the register values it acts on, and why no write in the image undoes
it: `mechanism.md`. The runs that established each clause, and the five predictions that were
made before them: `evidence.md`.

---

## 9. Known gaps

Stated so they are not mistaken for solved.

- **DRAM frequency scaling** is not implemented in the replacement. On this target the kernel side
  is disabled in the device tree, so nothing requests a change and nothing is lost; on a board
  where it is enabled, it is a real loss.
- **A load-carrying soak of the replacement** has not been run. The five-hour run was idle; the
  vendor-binary soak was the one under memory pressure.
- **Which boards are affected** is a property of the board's boot-time identification, not of the
  model number. `evidence.md` lists what the field reports say and how few there are.
