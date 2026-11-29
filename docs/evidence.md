# Evidence

> Measured on: EC6108V9E / RK3228B, 1 GB DDR3 / 4 GB eMMC; two stacks, Armbian 26.11 with
> kernel 6.18.63 and Armbian 24.2.5 with 6.6.22. Full list: `README.md`.

What was run, what it ruled out, and how the method itself was kept honest. The claims live in
`mechanism.md`; the procedure lives in `runbook.md`; this file is why either is believable.

---

## 1. What the field reports add up to

Six entries, seven people, six years (`sources.md` S15–S20), all of them posted inside one
board-family thread [S14]. Read together they say three things, and the third one is the
correction.

**The symptom is real and it is on a clock.** Two independent people measured it: "exactly 60
seconds each time" (2020) and "exactly after 60 seconds" (2025). Two more describe a box that
stops on its own within about a minute. That is not a thermal or a supply signature — those drift.

**Every fix that worked changed the secure-world image.** Three people, four attempts, one
variable. One copied the box's own trust image from its eMMC onto the card, and it worked. One
switched distribution, and got a different image by doing so. One swapped in another published
build and watched the interval move to about half an hour; the same person then rebuilt both
images around that build and reported it resolved. Not a kernel, not a driver, not a supply, not a
cooling mod — in four attempts, nobody moved anything else and got a different result.

**And yet it is not universal.** This is where an earlier draft of this record was wrong. The
maintainer's own words in 2020 were "one of the **few, but very few** hellish boards"; seven years
of reports number in the single digits; and a widely-read how-to for exactly this SoC family
(S20) has no such report at all. Stating "every image built after date X freezes" would be
contradicted by that how-to thread.

What reconciles the two: the failure needs the boot-time identification to have **succeeded** and
the runtime read to fail. A board where both fail has an inert handler and looks perfectly
normal — same firmware, same SoC, no symptom. So the affected set is not "this model" and not
"this image", it is the intersection, and that intersection is small. That is why the reports are
rare and the workarounds circulate by rumour.

---

## 2. How the observations were made

The board is headless and stops without output, so the evidence has to be written somewhere that
survives the stop. A small launcher ran as the first process, mounted what it needed, recorded the
current uptime, the online-core mask and a few markers into unused sectors of a removable card, and
repeated that on a fixed interval. After a run the card was read on another machine.

Two properties made this reliable: the writes were single-sector and flushed, and the launcher
could hand over to the real init once a run was over, so the same image could also test a normal
userland.

For these runs the card was **not** the medium the board booted from. The boot chain — loader,
u-boot and the FIT that carries the secure-world image — was on the soldered storage; the card
carried the root filesystem and the record. That was a consequence of how the chain has to be
written, not a design choice, and it turned out to be the better arrangement: the instrument
shared no storage with the object under change.

### Three instrument faults, recorded because they cost time

- **A multi-sector write blocked the init process.** It looked exactly like a kernel hang. Every
  later run used single-sector writes.
- **Raising the kernel log level moved a boot timestamp by 2.75 s** and produced RCU stalls. A
  timestamp that moves when verbosity changes is not a hardware property.
- **The launcher had a second role** — it was installed at a path the boot sequence also executes
  — and an early version mounted `/proc` and `/sys` in both roles. In the second role those mounts
  landed on top of the ones the init system had made and hid `/sys/fs/cgroup`; after that no unit
  that starts a process could run, while timers and sockets came up normally. Every service
  failed, and the failure looked like a fault in what was being measured.

---

## 3. The timing anchor

**Baseline, four cores up before the first expiry.** The last recorded heartbeat is at 39.5 s and
the next interval is empty, so the stop lands between 39.5 and 42.5 s; a finer cadence converges
on **41.5 s of uptime**. Stable across kernel versions, bootloaders, device trees, CPU
frequencies, supply voltages and ambient temperature.

**Single core.** The same image runs past 300 s with no failure.

**A second core brought up late.** Holding the image at one core and bringing a second up at about
14 s does not stop the board at that instant: it stops at the next grid point, 29 s later in that
boot. The delay is "whatever is left until the next node", not a fixed allowance — which is what
separates a grid from a budget.

Together: a 60 s periodic action, harmless while only one core is online, fatal when more than one
is.

---

## 4. Removing pieces of the handler

**The whole periodic body disabled.** Runs past 320 s with four cores. The failure is inside the
body, not in the timer and not in interrupt delivery.

**The handshake disabled only.** Stops at 41.5 s, unchanged. This run mattered because the
handshake had been the leading suspect — it performs the same gate write as the other two paths,
and disabling it looked like it should help. It did not, because two other paths still do it.

**The park call disabled only.** Stops at 41.5 s, unchanged. Without that call the handler no
longer selects the 24 MHz oscillator by itself — but the second routine still ends by closing both
gates, and that alone is fatal.

**The park call and the second routine's gate store removed.** The board now survives three ticks
and stops at the fourth, around 221 s. With the gates left open, what remains is the divider walk:
one step per tick, +7.3 % by the fourth, outside what the link tolerates. This is the most
informative run in the set — it turned "one bad instruction" into "a cumulative action", and it
predicted where the next stop would be before the run was made.

**All three sites removed.** Survives past 320 s with four cores, and the recorded markers show a
real userland coming up afterwards. The same image had then crossed five consecutive grid points.

---

## 5. The soak runs

Surviving five grid points is not stability, because none of the runs above carried a workload.
Two soaks answer two different halves.

**The vendor image, one hour, under load.** The same image as above, handing over to the real init
instead of looping in a stand-in script, with two things alongside: a marker every 30 s recording
uptime, the online-core mask and the load average; and a job every ten minutes that allocates a
128 MB buffer, fills it, reads it back and compares. The second is the part that matters — real
traffic to the DRAM whose clock the handler had been stopping.

Result: **3622 s of uptime, four cores at every sample**, 60 consecutive expiries with no missed
beat, last memory pass reporting success at 3592 s. No panic, no watchdog, no reboot.

One incidental confirmation of the handover: the launcher was re-entered once at 13.9 s by the
init system itself, which can only happen if a real userland is running.

**The replacement, five hours, idle.** A record every 30 s for as long as the machine stayed up;
the run ended only because the record stops at 600 samples. First sample at 16.6 s of uptime, last
at 18,031.8 s, four cores in all 600, no interval longer than 30.25 s, **300 expiries** of the
60 s timer inside the span. Nothing was restarted or rewritten in between — it is one boot, the
same one that produced the login prompt.

What that does **not** cover: load. The load average in the record falls to zero. So the vendor
soak shows the remaining code is inert while the DRAM is busy, and this one shows the replacement
is inert across 300 ticks. A long run of the replacement under memory pressure is not claimed.

---

## 6. The state machine, executed

The handler is a state machine: three registers, a 32-entry table, four conditions. Reasoned about
by hand, that is easy to get wrong in a way that produces a plausible story rather than a visible
mistake. So it was executed — every write recorded, every condition swept, every tick stepped.
The question it answers is narrow: *which registers does this handler write, and with what values*.

Modelled: the timer and its phase; the clock-controller page and the register-file page with their
write-mask semantics; the two routines; the identifier reading zero; the identifier cached at
boot; the counter value feeding the divide-by-32 lookup. Stubbed: delays, the PHY per-lane
calibration, the core count and the handshake return values (swept as parameters).

**The park function has no inputs.** Whatever the SoC, the cached identifier or the core count, it
emits exactly two writes: clear the work-mode field, set both gates. No branch changes that.

**The trim table is thirty-two zeros and ones.** Not a spread-spectrum profile. The only possible
effect is "add nothing" or "add one".

**The index can never change.** 60 s at 24 MHz is 1,440,000,000 counts = 32 × 45 000 000 with no
remainder. Whichever entry the phase selects at boot, it selects for every subsequent tick.
Combined with a read-modify-write of the divider, that makes the trim monotonic — a divider that
walks one step per minute, surviving three steps and failing on the fourth. Without the write-mask
semantics this is invisible: the mask bits look like stored data, so the register looks stable.

**The decision table.** `A` = park, `B` = trim, `H` = handshake.

| board id ↓ / chip id → | sentinel | unknown | 3228A | 3228B | 3229 |
|---|---|---|---|---|---|
| **sentinel** | — | — | — | — | — |
| **unknown** | A | A | AB | AB | AB |
| **3228A** | ABH | ABH | H | BH | BH |
| **3228B** | ABH | ABH | BH | H | BH |
| **3229** | AB | AB | B | B | — |

Two things fall out. The **sentinel row is inert**: with the boot-time identifier left at the
sentinel, neither function runs, whatever the runtime read says — that is the "same firmware, no
freeze" case in §1. And **only the diagonal skips both**; every off-diagonal combination runs at
least one of them. `H` appears only on the two 3228 rows, and on this board the status bits it
depends on do not match, which is why removing it changed nothing (§4).

**Five predictions, written before the runs.**

| Change | Predicted | Observed |
|---|---|---|
| whole handler body disabled | no writes, survives | survived |
| handshake disabled | A and B still run, stops at the first tick | stopped at ~41.5 s |
| park call disabled | B still gates, stops at the first tick | stopped at ~41.5 s |
| park call and gate removed | divider walks, stops at the fourth tick | stopped at ~221 s |
| all three sites removed | no writes, survives | survived |

Five for five, including the two counter-intuitive ones. The last row was then carried further
than a prediction: an hour under the real init with periodic memory pressure, covering 60
expiries — because the model's claim is a claim about *every* tick, and an hour is the shortest
run that could falsify it.

**Limits.** The model starts from the description in `mechanism.md`, so it cannot detect an error
in that description; what constrains the description is the runs. The core-count and handshake
return values are assumptions, and the PHY calibration is stubbed — anything depending on those is
a hypothesis, not a measurement.

---

## 7. What the runs collectively exclude

Kernel version and configuration, bootloader version, device-tree contents, DRAM training
parameters, supply voltage and its regulator settings, CPU clock, die temperature, the watchdog,
the interrupt controller. Each was varied alone; none moved the 41.5 s point.

What did move it: removing writes to the clock controller from inside the periodic handler.

---

## 8. The method, compressed

This is the part worth reusing. The defect is one routine in one file; the method is what turns
"it stops sometimes" into a named action in a bounded number of runs. It is written for the
general case — **closed firmware, silent death, no logs**.

1. **Write the death predicate.** Not a description — a condition that can be false. "Stops after
   a while" cannot guide anything; "stops iff the identifier is unknown, more than one core is
   online, and the boot-time value is not the early-out sentinel" names an experiment per clause.
2. **Establish the timing law before the theory.** Periodic, cumulative and budgeted failures look
   identical in one trace and diverge under a delayed trigger. One run with a deliberately moved
   trigger separates them.
3. **Audit the rig before the theory.** More wrong conclusions came from the instrument than from
   the object: the blocking write, the log level that moved a timestamp, two media where only one
   was in use, a recorder with a second role in the boot. For every number ask whether the
   instrument could have produced it.
4. **Eliminate layers, and write the negative down.** Cheap negatives are worth more than clever
   hypotheses, and they answer "did you check the kernel?" a year later.
5. **Model the suspect, then run it.** Hand-reasoning about bit-fields and write masks is quietly
   wrong; it produces a plausible story instead of a visible mistake.
6. **Predict, then run.** A model that reproduces five past runs is an explanation; one that calls
   the sixth is evidence. Write the expected outcome first, or every outcome gets retrofitted.
7. **Change the action, not the switch — once you know the actions are separable.** If removing
   the timer makes the symptom go while the harmful action remains, that is a way around the
   action, not a fix.
   But when two routines each take the same resource away, removing one leaves the other
   sufficient: a null result then says "not sufficient alone", not "theory wrong". The way out is
   the group experiment — apply the whole change, confirm the symptom goes, bisect back
   afterwards. That is exactly what happened here (§4).
8. **Keep a retraction log.** Half the value of a long investigation is the list of conclusions
   that died, and why. Without it the attractive hypothesis returns a month later.
9. **Soak past the period, under load.** Several multiples of the period, the real init rather
   than a stand-in loop, and a workload aimed at the resource the change touched. Anything shorter
   is a smoke test being described as a fix.

### What this order would have saved here

| Wrong turn | Step that prevents it |
|---|---|
| "a 30 s per-CPU budget" vs "a 60 s grid" | 2 — move the trigger, watch the delay |
| "the handshake must be the killer, it writes the same register" | 5, 6 — the model shows two other paths write it |
| "disabling one write changed nothing, so the theory is wrong" | 7 — the actions were not separable |
| "the log level changed boot time, so the kernel is involved" | 3 — the instrument moved the number |
| "the change had no effect" (while the other medium was in use) | 3 — verify which medium booted |
| three re-investigations of the same layer | 4 — write the negative down |
| "it survived 320 s, so it is fixed" | 9 — soak for many periods, under load |

### A checklist to copy

- Can I state the failure as a condition that could be false?
- Do I know whether it is periodic, cumulative or budgeted — from a run, not a guess?
- Have I written down what the instrument could have invented?
- Which layers have I varied *alone*, and where is that written?
- Am I reasoning about the behaviour, or running a model of it?
- Did I write the expected result before the run?
- Were the harmful actions separable, or did the fix have to remove the group?
- Did I predict where the failure would move if the change did not fix it?
- After the change, what is still running?
- How many periods, and how much real traffic, did the acceptance run cover?
- What did I believe last week that is now dead, and why?
