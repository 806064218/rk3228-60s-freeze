# Start here

> Measured on: EC6108V9E / RK3228B, 1 GB DDR3 / 4 GB eMMC, Armbian 26.11 with kernel
> 6.18.63. The full list — bootloader, EL3 build, console — is in `README.md`.

Two symptoms, two answers. No register names on this page; each answer ends with where the detail
is. If neither symptom is yours, this repository is probably not about your box.

## Which box is this

One command, on any Linux already running on it:

```
cat /proc/device-tree/compatible
```

`rockchip,rk3228b` — everything here applies. Anything else does not, and that includes the
similarly-named **EC6108V9 / V9C**: those are Hi3798MV100 boards. Different SoC, different boot
chain, different secure world — nothing in this repository transfers to them.

---

## A · The box stops after about a minute

**What you see.** It boots — login prompt, maybe a desktop — and then it is gone. No panic, no
message on the console, no reboot. The only way back is to cut power.

**The one test.** Note the time from power-on to the freeze. On four cores it lands at **41.5 s**
(which is 60 s minus the 18.5 s the timer is armed before the kernel starts counting uptime). A stop
at "about a minute, every time" is this. A stop at a time that moves when you change log verbosity
is not — that is the instrument.

**Why, in one sentence.** The secure-world file the distribution ships [S10] carries a timer that
fires every 60 s and parks the DRAM clock whenever it does not recognise the chip it is running on;
a mainline boot chain never gives it the identification it expects, and nothing in the file undoes
the parking.

**What to do.** In increasing order of effort:

| Route | What it costs |
|---|---|
| Replace the EL3 segment in the FIT with upstream OP-TEE | the timer is gone; needs a build and a recovery path — `runbook.md` §4 |
| Boot with one core | works, and gives away three quarters of the machine — `runbook.md` §8 |
| Anything else | does not work; §8 lists what was tried and why each attempt kept the timer |

**Honest cost.** One to two hours the first time, a card reader, and a way back if the write is
wrong (`runbook.md` §2). If the box holds data you care about, image it first.

---

## B · The WiFi never appears

**What you see.** No `wlan0`, and in the log:

```
mmc1: Failed to initialize a non-removable card
```

**The one test.** One command decides it:

```
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep "pin 30 "
```

If that line names a **pwm** device, the pin that should power the WiFi module belongs to the CPU
regulator instead — that is the whole fault, and it is a device-tree assignment, not a driver.

**What to do.** Two property changes, applied as an overlay, then reboot. The exact text, and the
reason each number is what it is: `wifi.md` §4. Ten minutes, and the card enumerates 2.2 s into
boot. The numbers in the overlay come from the tree on your box — copy the shape, not the values.

**If the line names the mmc controller instead**, this does not apply: the pin is fine, and the
problem is supply, enable, or the module itself (`wifi.md` §3 has the measurements that rule each
one out).

---

## What this repository is not

- **Not an image and not a one-click tool.** No binaries are published here; the vendor file is
  described by behaviour, never redistributed.
- **Not a fix for every box of this model.** One board was measured. Whether yours stops is decided
  at boot by a value in the secure-world file, not by the model number.
- **Not a promise that the WiFi chip is the same.** At least two modules ship on this board family;
  the other one needs a different driver (`wifi.md` §5).

## What it assumes you can do

Read a `dmesg`. Edit a text file that controls the bootloader. Copy a file to a FAT partition.
That is the whole list. If "device tree" is a new phrase, start with `wifi.md` §2 — it walks the
whole path once, from the file that names the pins to the packet that leaves the box, and every
step says where it can be seen.

---

## Where the detail is

| Question | File |
|---|---|
| How do I get from a stock box to a running system? | `runbook.md` |
| Why exactly does it stop, and which registers are involved? | `mechanism.md` |
| What was tried, with what result, and how was the method kept honest? | `evidence.md` |
| Why is the WiFi silent, and what is the one-line diagnosis? | `wifi.md` |
| Where does each claim come from? | `sources.md` |
