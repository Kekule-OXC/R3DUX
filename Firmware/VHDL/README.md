# R3DUX CPLD firmware — v1.5

A modified version of the R3DUX X3 CPLD replacement firmware (Lattice LC4256V-75T100C),
based on EQ's upstream VHDL in `R3DUX/Firmware/VHDL` (last upstream VHDL commit
`540b051`, "fixed no switch bank size", 2025-12-04).

Version 1.5 (developed as "draft 7") rewrites how the X3 boots from and hands over between the backup and main
flash chips, stays off the LPC bus on an Xbox 1.6 while the chip is disabled, and
fixes a design that no longer fit the CPLD. A GHDL testbench covers all of it.

## Files

| File | What it is |
|---|---|
| `r3dux.vhd` | Top level (changed) |
| `pwm.vhd` | LCD backlight PWM (same as upstream) |
| `r3dux.lci` / `r3dux.lct` | Pin and fitter constraints (same as upstream, same pinout) |
| `tb_r3dux.vhd` | Testbench (new) |
| `run_sim.sh` | Runs the testbench in every board/boot mode with GHDL (new) |
| `r3dux.jed` | Fuse file built from the current `r3dux.vhd` |

## What changed vs upstream

### 1. Recovery boot and backup/main handover (rewritten)

**Upstream behaviour**

- `BACKUP_ENABLE` was a combinational latch set by eject+power or F501 bit 7.
  Once set it stayed set until power off.
- It handed back to the main flash only when a memory read hit an address whose
  low 18 bits are `0x22FAF` while F501 bit 7 was 0. That depends on one specific
  backup BIOS image. `SWITCH_TO_MAIN` was also sticky until power off.
- Result: after `0x8F` (flash the backup) every later read, write and reboot
  stayed on the backup chip until power off, unless that magic address was read.
- When on the backup, reads of `0xF0100`/`0xF0101` were spoofed as `1C`/`92` (backup chip ID).

**v1.5 behaviour**

- The boot chip is decided **once per boot**, on the first LPC clock after reset
  (`AFTER_RESET`). That boot runs from the backup (`BOOT_BACKUP`) if either:
  - eject+power was held at power on (`BTN_RECOVERY`), and that hasn't been used yet
    this power cycle (`BTN_USED`); or
  - F501 bit 7 was still set at reset (`0x8F` + reboot).
- F501 bit 7 is **consumed** at reset, so `0x8F` + reboot gives exactly one backup boot.
  While the console is running, bit 7 still selects the backup chip directly, and
  writing `0x0F` releases it straight away.
- **Handover to main** happens on either of these:
  - the first flash memory write. It is switched in `CYCTYPE_DIR`, so CE changes
    before WE goes low, and that write already goes to main.
  - an F502 write with bit 7 set (software bank select: PrometheOS / PrometheOS Tools,
    FlashBIOS 3.5 `0x8E`). This covers Tools, which reads before it writes.
- After the handover the normal bank decode applies (switches, or the F502 soft bank),
  as on a real X3. A 1MB-or-smaller image lands in the bank the switches select.
  A full 2MB flash from recovery needs the BIOS to write F502 = `0x8E` first.
  FlashBIOS 3.5 and the X3 BIOS do this; FlashBIOS 3.0.3 and XBlast don't.
- A recovery boot clears F502 bit 7, so a soft bank left behind by PrometheOS
  doesn't redirect a recovery flash.
- The next warm reboot boots the main flash again.
- The `0x22FAF` handover, `SWITCH_TO_MAIN` and the backup ID spoof are removed.
- The earlier drafts' (2–6) `MAIN_FLAT` flat map (bank decode off after the handover) is removed.
  It sent every 1MB-or-smaller recovery flash to `0x000000` whatever the switches said.
- `HARD_CHIP_DISABLE` (the power-button chip disable) is now also blocked by `BTN_RECOVERY`.
  `BACKUP_ENABLE` is only set on the first clock after reset, so without this,
  releasing eject+power could trip the chip disable.
- Side effect: the red LED now goes out at the handover instead of staying on until power off.

### 2. Chip disabled on an Xbox 1.6 (`MEM_QUIET`, new)

On an Xbox 1.6 the onboard LPC ROM shares the bus. Upstream kept answering memory cycles
while disabled (F501 bit 5, or power held at boot), so the X3 and the onboard ROM both
drove LAD. In simulation that gave 27 clocks of bus contention and garbage reads.

v1.5 latches `MEM_QUIET` at `CYCTYPE_DIR` for memory cycles while `CHIP_DISABLE` is set. Then:

- LAD stays tri-stated, and flash OE/WE stay inactive.
- In SYNC the state machine follows the onboard ROM's sync (`0000` ready, `0101`/`0110`
  wait, anything else = abort), so it doesn't miss the next START.
- IO cycles (F500–F507) are still answered.

Xbox 1.0–1.5 behaviour is unchanged (nothing else answers memory cycles there).

### 3. Fit fix (`IO_F50X`, new)

Without it, the fitter fails with `GLB O: 37 required array inputs exceed the limit of 36`.
The F500–F507 block decode (`LPC_ADDRESS(15:4) = F50`) is now registered once, on
the last address nibble. Each register compare then needs 5 inputs instead of 16.
It is used one clock later, so the behaviour is identical.

### 4. Simulation fix (`COUNT` underflow)

`COUNT` is an integer 0–7. Upstream decremented it below 0 in `ADDRESS` and `SYNC`.
In hardware that wraps harmlessly, but GHDL aborts with a bound check failure.
Both decrements are now guarded. No change in hardware.

### Unchanged from upstream

The port list and pinout are the same, and so are:

- the LPC state machine timing;
- the bank decode table (including upstream's switches `0000` = 1MB bank 1-4);
- the F500 version `0xE1`, and the F501/F502 read-back;
- the LCD registers and backlight PWM;
- the D0 FET control.

## Testing

`tb_r3dux.vhd` drives real LPC memory/IO cycles and checks, for every access:

- which flash chip it reached (main or backup), and at what address;
- D0 behaviour and LAD contention.

With `XBOX_16` set, it also models the Xbox 1.6 onboard LPC ROM on `LFRAME#`.

Scenarios covered:

- normal boot with the switches on a 256K bank, and with all switches high
- PrometheOS flashing the backup (`0x8F … 0x0F`)
- IO register decode
- PrometheOS launching recovery (`0x8F` + reboot), with the switches on different banks
- PrometheOS Tools from recovery with a stale F502 `0x80`
- FlashBIOS from recovery: with a stale soft bank, on 1MB bank 5678, and with 2MB images
- patched FlashBIOS (F502 `0x8E`) from recovery and from main
- software chip disable (`0x2F` + reboot)
- eject+power at power on, then the first warm reboot after a recovery flash
- power held at power on (chip disabled), back-to-back cycles, and a reboot that stays on the onboard BIOS

Run:

```sh
./run_sim.sh            # all 6 modes: {Xbox 1.0-1.5, Xbox 1.6} x {normal, eject+power, power held}
./run_sim.sh --wave     # also write r3dux_*.ghw for GTKWave
./run_sim.sh other.vhd  # run the same tests against another r3dux.vhd
```

Results (2026-12-09):

| Mode | R3DUX v1.5 | Upstream* |
|---|---|---|
| Xbox 1.0–1.5, normal | 100 pass | 41 fail |
| Xbox 1.0–1.5, eject+power | 46 pass | pass |
| Xbox 1.0–1.5, power held | 2 pass | pass |
| Xbox 1.6, normal | 159 pass | 47 fail |
| Xbox 1.6, eject+power | 70 pass | pass |
| Xbox 1.6, power held | 33 pass | 21 fail |
| **Total** | **410 / 0 fail** | **301 / 109 fail** |

\*Upstream needs the two `COUNT` decrements guarded before GHDL can run it; nothing else is changed.
Its failures are all from the sticky backup latch / `0x22FAF` handover (accesses stay on
the backup chip at the wrong address) and from LAD contention on the Xbox 1.6 while disabled.

## Build

ispLEVER Classic 2.0 (Synplify Pro I-2014.03LC), LC4256V-75T100C.
Timing report for the current `r3dux.jed`:

- fMAX is 148 MHz (LPC is 33 MHz).
- LAD output enable is about 20.4 ns after the clock edge. That is inside the 30 ns cycle,
  but the margin is small: check here first if a board shows unreliable reads.
- Flash OE/WE and D0 switch about 13.5 ns after the clock edge.

Check that the build outputs belong to the same run. The `.jed` here was built from the
current source. In the last copy, the `R3DUX.srr`, `R3DUX.edi` and `r3dux.rpt` next to it came
from an earlier, failed fit of a version without `IO_F50X`.
`synwork/R3DUX_comp.fdep` records the timestamp of the source each synthesis used.

## Known issues (also in upstream)

- `REG_X3_CONTROL_WRITE(3:0)` is driven both by a concurrent latch from `SWITCH_BANK`
  and by the clocked IO write. Synplify reports a combinational loop, and F501 read-back
  is ill-defined while F502 bit 7 is 0.
- `HARD_CHIP_DISABLE`, `BTN_RECOVERY` and `D0LEVEL` are asynchronous latches; the
  mapper treats some of them as clock sources. The button latch is only sampled at reset now,
  which helps. The buttons are still not debounced.
- `REG_X3_CONTROL_READ`, `REG_X3_STATUS_READ`, the PWM `reset` input and `HAS_BOOTED`
  are unused or undriven. The `DISP_O_DIR_*` registers are written but pruned.

## Open questions

- **Backup ID spoof removed:** if any X3-era tool (X3CL, the X3 BIOS) refuses to flash the
  backup unless it reads ID `1C 92`, it will now see the real chip's ID instead.
- **Hardware testing:** _fill in boards/revisions and BIOSes tested._
