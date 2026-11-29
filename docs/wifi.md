# WiFi: the SDIO card that never enumerates, and the pin with two owners

> Measured on: EC6108V9E / RK3228B, 1 GB DDR3 / 4 GB eMMC, Armbian 26.11 with kernel
> 6.18.63; WiFi module RTL8189ES (`024c:8179`) on `mmc@30010000`. Full list: `README.md`.

On the board measured here the onboard WiFi did not work under mainline Linux: the SDIO host
reported no card at all, below any driver. The cause is not the driver, not the supply, and not
the module. It is a **pin conflict in the device tree**: the pin that carries the SDIO
controller's power-enable output is claimed, earlier and silently, by the PWM channel that
regulates the CPU core voltage.

One pin reassignment — two device-tree properties — fixes it. After that the card enumerates 2.2 s
into boot, every time.

This document is the record of that: the whole chain from device tree to packet (§2), what the host
reports when it breaks (§1), how the owner of the pin was found (§3), what was changed (§4), and how
to check another board for the same thing (§7).

Sources are cited as `[S#]` against `sources.md`; the measurements are listed there as M8 and M9.

---

## 1. What the host reports

The controller is `mmc@30010000` (host `mmc1`). With the distribution device tree it prints, once
per attempt:

```
mmc1: Failed to initialize a non-removable card
```

and nothing appears on the SDIO bus:

```
$ ls /sys/bus/sdio/devices/
$                      # empty
```

Lowering the identification clock does not help. The kernel steps down through the standard
sequence and fails at every step:

```
Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
Bus speed (slot 0) = 300000Hz (slot req 300000Hz, actual 300000HZ div = 0)
Bus speed (slot 0) = 200000Hz (slot req 200000Hz, actual 200000HZ div = 0)
Bus speed (slot 0) = 100000Hz (slot req 100000Hz, actual 100000HZ div = 0)
```

100 kHz sits at the bottom of the identification range, where a timing or termination problem has
the *most* margin, not the least. That the failure survives it is the first sign that the cause is
not timing, termination, drive strength, or bus width.

### The response that is almost right

Enabling the MMC tracepoints shows the raw command responses. `CMD5`
(`IO_SEND_OP_COND`) came back in two forms, in different runs:

```
CMD5 arg=0x300000  resp=0x90fc0000  err=0
CMD5 arg=0x300000  resp=0x10fc0000  err=0
```

The two differ in exactly one bit — bit 31, `R4_CARD_POWER_UP_BUSY`, the card's own "my power-up
reset is complete" flag. Everything else matches: one I/O function, the same voltage window.

A single bit that is sometimes set and sometimes clear is not a protocol error. It is a card that
is awake enough to answer and not settled enough to declare itself ready — the signature of a
supply that is marginal rather than absent.

On a few runs the card got further: `CMD5`, `CMD3`, even `CMD7` succeeded, and the exchange then
died at `CMD52` while reading the card's register space.

---

## 2. The chain, end to end

Onboard WiFi is eight links in a row. The failure was in links 2 and 3 — who owns one pad — and
every link after them reported it as its own problem: a driver with nothing to bind to, an interface
with no carrier. That is why the search went as far as it did.

```
 ① device tree    pwm1-pin and sdio-clk both name bank0 pin30
       │
 ② pinctrl        first claim wins; the second is refused (-EBUSY) and not fatal
       │
 ③ GRF 0x0c       gpio0d6_sel = 2'b10 → the pad belongs to PWM1 for this boot
       │
 ④ pad, module    PWM1 runs at 200 kHz, 72 % — an enable input does not get a level
       │
 ⑤ host           PWREN bit 0 at 0x004 = 1; the controller believes the card is up
       │
 ⑥ card           CMD5 answers, the busy bit flips between runs; CMD52 dies
       │
 ⑦ SDIO bus       no function created → nothing for any driver to match
       │
 ⑧ wlan0          024c:8179 binds → WPA2 → DHCP → packets
```

**1 · The device tree names pins, not functions.** Two nodes claim the same pad: `pwm@110b0010`
through its `pwm1-pin` group, `mmc@30010000` through `sdio-clk`. Each group is plausible on its own.
The conflict exists only because both are compiled into one tree.

**2 · `pinctrl` arbitrates once, at probe.** One pad has one mux field and one owner; a second claim
for a different function is refused with `-EBUSY`, and the winner is whoever probed first — here
PWM1, the `vdd_arm` actuator. §3 has the runtime line that proves it, and the factory tree that
shows the assignment was never meant to be this one.

**3 · The GRF holds the result.** One 2-bit field per pad decides which of the pad's functions is
physically connected to the outside world: `gpio0d6_sel` at GRF + `0x0c`, bits [13:12] — the three
encodings are in §3. After the claim it holds the PWM function and stays there for the life of the
boot. Nothing above the pin controller can persuade that pad to carry anything else.

**4 · The pad therefore carries PWM1, not an enable.** PWM1 is running: 3600/5000 ns, inverse
polarity, 200 kHz at 72 % on the controller's only channel. A power-enable input fed that is fed a
waveform, not a level. How much of it survives the module's input capacitance was not measured; the
point is that it is not a stable enable either way.

**5 · The module's own supply is a separate thing, and it is fine.** The module carries its own
regulator: its inductor measures 1.1–1.3 V, and that rail is present whether or not the interface is
enabled. (Reading that inductor as the core regulator's is an inference from the board, not from a
schematic.) This is why the module is warm and "has power" while being unreachable, and why every
supply measurement was true and irrelevant.

**6 · The host cannot tell.** `dw_mci_set_ios()` sets `PWREN` bit 0 at offset `0x004` on
`MMC_POWER_UP` [S12]. The write lands, the controller's state machine proceeds, and the card never
sees a stable enable. What comes back is not silence but an almost-answer: `CMD5` returns `R4` with
the busy bit set on some runs and clear on others, `CMD3` and `CMD7` sometimes complete, and `CMD52`
— the first register access — is where it dies.

**7 · Enumeration gates everything downstream.** Only a completed `CMD5 → CMD3 → CMD7 → CMD52`
sequence puts a function on the SDIO bus. Before that there is no `mmc1:0001:1`, no `vendor` and no
`device`, and therefore nothing for any driver to match. "There is no driver for this chip" is the
natural conclusion and it is wrong: no driver can match a device that was never created.

**8 · Then the ordinary stack takes over.** `024c:8179` matches `sdio:c*v024Cd8179*`, `8189es`
probes and creates `wlan0`, `wpa_supplicant` runs the WPA2-PSK exchange, DHCP assigns an address,
packets flow. All of it was working the whole time, waiting on the pad.

Where each of those links is visible, and what a working board shows there:

| Link | Where to look | Working board |
|---|---|---|
| 2 · claim | `/sys/kernel/debug/pinctrl/*/pinmux-pins` | `pin 30 ... 30010000.mmc ... function sdio` |
| 3 · mux | GRF `0x0c`, bits [13:12] | `2'b01` |
| 6 · card | `dmesg`, `/sys/bus/sdio/devices/` | `mmc1: new high speed SDIO card at address 0001` |
| 6 · identity | `.../mmc1:0001:1/{vendor,device}` | `0x024c`, `0x8179` |
| 8 · link | `iw dev wlan0 link` | `Connected to ...`, a bitrate, a signal |
| 8 · address | `ip -br a show wlan0` | a DHCP lease |
| 8 · traffic | any request | an answer |

Reading that table backwards is the mistake that cost the first days. Every row below link 3 is a
symptom, and no row below link 3 can be fixed from where it appears. The change that repaired this
board touches links 2–3 and nothing else: no driver patch, no firmware, no clock, no supply.

---

## 3. The pin with two owners

`bank0 pin30` on this SoC has two functions that both matter here [S1]:

| `gpio0d6_sel` | Function |
|---|---|
| `2'b00` | GPIO |
| `2'b01` | **`sdio_pwren`** — the SDIO controller's power-enable output |
| `2'b10` | `pwm1_1` — output of PWM channel 1 |

The distribution's device tree assigns this pin to PWM1. PWM1 is not decorative: it is the
actuator for the `vdd_arm` regulator, the CPU core supply [S21].

```
pwm@110b0010  →  pinctrl-0 = pwm1-pin  →  rockchip,pins = <0 0x1e 2 ...>
```

Pin control is exclusive [S13]; §2 item 2 follows what that costs. What made this case findable was
that the controller names the owner, in one line:

```
$ cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep "pin 30 "
pin 30 (gpio0-30): 110b0010.pwm (GPIO UNCLAIMED) function pwm1 group pwm1-pin
```

The SDIO controller still sets its `PWREN` bit on every enumeration attempt — the register write
succeeds, the driver believes it has powered the card — but the signal stops inside the SoC: the pad
is not connected to the controller any more, it is connected to PWM1 (§2, items 3–4). The pad
belongs to PWM1.

### What the stock device tree does instead

The device tree carried in this board's factory boot image puts PWM1 somewhere else [S22]:

| | Factory device tree | Distribution device tree |
|---|---|---|
| PWM1 (`vdd_arm`) | `pwm1-pin` = **bank0 pin27** func1 | `pwm1-pin` = **bank0 pin30** func2 |
| PWM2 (`vdd_logic`) | `pwm2-pin` = bank0 pin28 func1 | `pwm2-pin` = bank1 pin12 func2 |
| `pwm11-pin` (bank0 pin30) | defined, **referenced by no node** | used as `pwm1-pin` |

`gpio0d3_sel = 2'b01` is `pwm_1` on this SoC [S1], so bank0 pin27 is a legitimate PWM1 output and
the factory tree uses it. `pwm11-pin` — the alternative mapping onto pin30 — is defined in the
same file and then never used. The distribution picked the unused alternative.

That is the whole difference. On the factory tree pin30 is free for `sdio_pwren`; on the
distribution tree it is taken.

### Why the symptom reads as a power fault

The part's pin functions suggest two separate ways for the module to be "on": a core supply that
comes up from the 3.3 V input and runs whether or not the SDIO interface is enabled, and the SDIO
I/O ring, which follows `PWREN`. That reading is an interpretation of the observed behaviour, not
a measurement from inside the package — but it is the one that fits both halves of the evidence:
the module measures warm with a correct core rail while the interface stays silent, and it answers
`CMD5` on some runs and not others.

What reaches the module's enable input, then, is not a level at all — it is whatever the pad is
carrying while PWM1 runs, a 200 kHz waveform with 72 % duty. Whether the module's input sees that
chopped, or sees an average below its threshold, was not measured; either way it is a supply that is
marginal rather than absent, and that produces exactly the observed set: a card that sometimes
answers and sometimes does not, a ready bit that flips, a wake-up that takes tens of seconds, and a
failure that no clock rate can fix.

The measurements that pointed away from a hardware fault, before the pin was found:

| Observation | What it excluded |
|---|---|
| core rail 1.1–1.3 V present | module unpowered, regulator dead, module held in reset |
| module warm to the touch | supply completely absent |
| `gpio2-29` verified as GPIO output, driving high | enable GPIO not actually driven |
| 1.8 V I/O tried: card stops answering `CMD5` entirely | module I/O is 3.3 V, not 1.8 V |
| drive strength 2 mA → 12 mA: no change | pad drive strength |
| all four DAT lines idle high, no stuck busy | shorted or held data line |
| every clock rate from 400 kHz down to 100 kHz fails | timing, phase, bus width |

None of these is wrong. They are all true, and all of them are about the wrong side of the
problem: the SoC's own pin assignment.

---

## 4. The fix

Two property changes, delivered as a device-tree overlay so that a failed apply falls back to the
clean tree instead of leaving the board unbootable:

```dts
/dts-v1/;
/plugin/;

/* PWM1 back to the factory pin: bank0 pin27 func1 = pwm_1 */
&{/pinctrl/pwm1/pwm1-pin} {
	rockchip,pins = <0 0x1b 1 0x5e>;
};

/* pin30 to its other owner: bank0 pin30 func1 = sdio_pwren */
&{/pinctrl/sdio/sdio-clk} {
	rockchip,pins = <1 0x0 1 0x5f>,
			<0 0x1e 1 0x5d>;
};
```

The cell order is `<bank pin function phandle>`; `0x1b` is pin 27 and `0x1e` is pin 30. The
trailing cell is a `phandle` into the same tree — `pcfg-pull-none`, `pcfg-pull-down-2ma`,
`pcfg-pull-up` respectively — and must be read from the tree in use, since phandle numbers are not
portable between builds. The two `rockchip,pins` values replace the existing properties whole, so
the original entries have to be repeated.

Install as `/boot/dtb/overlay/<name>.dtbo` and add the name to `overlays=` in
`/boot/armbianEnv.txt`. On this board the boot script applies overlays with `fdt apply ... ||
setenv overlay_error "true"` and reloads a clean tree if any apply fails, so a broken overlay
costs a reboot, not a reflash.

Also make sure the driver loads at boot — the module advertises the SDIO ID, so
`/etc/modules-load.d/8189es.conf` containing `8189es` is enough:

```
$ modinfo 8189es | grep ^alias
alias:          sdio:c*v024Cd8179*
```

If the driver is not built at all, it has to be built separately: check that the kernel in use has
`CONFIG_RTL8189ES`. On the build measured here it is present as a module.

---

## 5. Verify

After a reboot, seven checks, in order:

**The pin has changed hands.**

```
$ cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep -E "pin (27|30) "
pin 27 (gpio0-27): 110b0010.pwm (GPIO UNCLAIMED) function pwm1 group pwm1-pin
pin 30 (gpio0-30): 30010000.mmc (GPIO UNCLAIMED) function sdio group sdio-clk
```

**The card enumerates, on its own, during boot.**

```
[    2.226711] mmc1: new high speed SDIO card at address 0001
```

**It is the chip you think it is.**

```
$ cat /sys/bus/sdio/devices/mmc1:0001:1/{vendor,device}
0x024c
0x8179
```

`024c:8179` is Realtek RTL8189ES. Note that the same board family ships at least two different
modules — one variant carries an 8188FTV, which needs `8189fs`, a different driver. Identify the
part before choosing one.

**The radio works.**

```
$ ip link set wlan0 up && iw dev wlan0 scan | grep -c '^BSS'
24
```

**It associates, takes a lease, and carries traffic.** Against a WPA2-PSK access point on channel 3,
with `wlan0` managed by `wpa_supplicant` and `systemd-networkd` — the two config files that did it
are in `runbook.md` §7:

```
$ iw dev wlan0 link
Connected to <bssid> (on wlan0)
	SSID: <the access point>
	freq: 2422.0
	signal: -6 dBm
	tx bitrate: 72.2 MBit/s

$ ip -br a show wlan0
wlan0            UP             192.168.1.42/24 metric 600

$ ping -c3 -I wlan0 192.168.1.1
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 3.180/3.659/4.218/0.427 ms
```

−6 dBm is a board a metre from the router, not a range test. One request over the finished link
returned `HTTP 204`; a single ICMP probe to a public address was dropped before the next two
answered in 23.0 and 25.2 ms. The loss is recorded, not explained: the TCP handshake and HTTP
response behind it succeeded, and no repeat measurement was taken.

**One log line to expect on join.** The vendor driver raises a `WARNING` from
`cfg80211_ch_switch_notify()` (`net/wireless/nl80211.c`), through `rtw_chk_start_clnt_join()` on
`RTW_CMD_THREAD`. It is a vendor driver calling a newer cfg80211 entry point at a moment the core
does not expect it; the join completes and traffic flows. Recorded here so the next person does not
read it as the cause of something.

**The CPU side is unaffected.** Moving PWM1 must not disturb `vdd_arm`:

```
$ cat /sys/kernel/debug/regulator/regulator_summary | grep vdd_arm
    vdd_arm    2    1    0 unknown  1274mV  0mA  950mV  1400mV
$ cat /sys/kernel/debug/pwm | grep -A2 110b0010
 requested configuration:  enabled, 3600/5000 ns, inverse polarity
```

A load test — four busy loops for 40 s — held 1.2 GHz with the core rail unchanged. The core rail
read the same 1274 mV before and after the change, which is consistent with the regulator having
run at a default level either way: on the distribution tree PWM1 was driving the pin that belongs
to the SDIO power enable, not the pin the factory tree uses.

---

## 6. Why a generic device tree gets this wrong

The distribution's tree for this SoC family is written once for many boards. It has to pick one
mapping per pin, and for a pin like `sdio_pwren` / `pwm1_1` it can only be right for the boards
that share its choice.

The factory tree is not more correct in general. It is correct **for this board**, because it was
written against this board's schematic. Where the two disagree on a pin that carries a
board-specific function, the factory tree wins.

This is the same class of failure as the 60-second stop documented in `mechanism.md`: a generic
software stack that does not match the specific board underneath it. In that case the mismatch is
a chip identifier the secure world expects and a mainline chain never sets; here it is a pin
assignment. Neither is a hardware fault, and neither is fixable by tuning the layer above.

---

## 7. Checking another board

The whole diagnosis is three commands, and the first one decides it:

```
# 1. who owns bank0 pin30?
cat /sys/kernel/debug/pinctrl/*/pinmux-pins | grep "pin 30 "
#    if this names a pwm device, stop here -- this is the bug

# 2. did the controller ever see a card?
dmesg | grep -E "mmc1.*(new|Failed)"
ls /sys/bus/sdio/devices/

# 3. what does the card say about itself?
cat /sys/bus/sdio/devices/*/{vendor,device} 2>/dev/null
```

If step 1 names a PWM device and step 2 says `Failed to initialize a non-removable card`, the
device-tree mapping is the thing to change — not the driver, not the supply, not the module.

If step 1 says the SDIO controller owns the pin, this document does not apply; look at supply,
enable, and the module itself.

The same pattern can appear on any pin that carries two functions across two trees. The pin
controller's own listing is the authority on who owns what at runtime; comparing device-tree
*pin groups* without checking which node references them will not show the conflict, because
both trees define plausible groups. What differs is which one is used.

---

## 8. What this does not cover

- **Throughput, range, and power management.** Association, a DHCP lease and one HTTP request are
  verified. Goodput, sustained transfer, range and suspend/resume were not measured, and the module
  runs in the default polling configuration — out-of-band SDIO interrupt was never exercised.
- **The 8188FTV variant.** It needs `8189fs`, a different driver, which the kernel measured here
  does not build. The pin conflict described here would still have to be fixed first, but the
  driver is a separate problem.
- **Whether every board of this model has this pin assignment.** One board was measured. The
  factory tree is the evidence that the assignment is the intended one, but a board that differs
  from both trees would need its own schematic.
