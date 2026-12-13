# R3DUX CPLD firmware — v1.5

A modified version of the R3DUX X3 CPLD replacement firmware (Lattice LC4256V-75T100C),
based on EQ's upstream VHDL in `R3DUX/Firmware/VHDL` (last upstream VHDL commit
`540b051`, "fixed no switch bank size", 2025-12-04).

Version 1.5 rewrites how the X3 boots from and hands over between the backup and main flash chips, stays off the LPC bus on an Xbox 1.6 while the chip is disabled. 

The original and main reason behind this speciifc VHDL update is to allow any BIOS to boot from Recovery chip, and function just like a genuine X3. Essentially, to boot from the Recovery flash and to flip back to the Main flash while in something like Flashbios. Please also checkout my Flashbios 3.5 release. 

## Files

| File | What it is |
|---|---|
| `r3dux.vhd` | Top level (changed) |
| `pwm.vhd` | LCD backlight PWM (same as upstream) |
| `r3dux.lci` / `r3dux.lct` | Pin and fitter constraints (same as upstream, same pinout) |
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

The X3 boots the backup (recovery) chip only when asked. It switches to the main chip
as soon as the recovery BIOS starts flashing, and the next reboot is normal again.

- **Getting a backup boot.** The chip is chosen once, as the Xbox comes out of reset.
  It boots the backup if either:
  - eject+power was held at power on. This works once per power on: switch the Xbox
    off and on again to repeat it.
  - software wrote `0x8F` to F501 and rebooted (e.g. PrometheOS "launch recovery").
    The request is used up by that one reboot.
- **Switching back to main.** During a backup boot it reads the backup until either:
  - the BIOS writes to flash. That first write (the chip ID command) already goes to main.
  - the BIOS writes F502 with bit 7 set (software bank select: PrometheOS Tools, or
    FlashBIOS 3.5 with `0x8E`). Tools reads main before it writes, so this covers it.

  After that it stays on main for the rest of the boot, and the next warm reboot boots main.
- **Where a recovery flash lands.** The normal bank rules apply, as on a real X3:
  - An image of 1MB or less goes to the bank the switches select.
  - A full 2MB image needs F502 = `0x8E` first to select the whole chip. FlashBIOS 3.5
    and the X3 BIOS do this; FlashBIOS 3.0.3 and XBlast don't.
  - A recovery boot clears any software bank PrometheOS left selected (F502 bit 7), so
    it can't redirect the flash.
- **Flashing the backup chip from a dashboard.** F501 bit 7 also switches chips directly
  while running: `0x8F` selects the backup and `0x0F` returns to main, with no reboot needed.
- **Removed:** the `0x22FAF` handover, `SWITCH_TO_MAIN` and the backup ID spoof.
- **Power button disable:** holding power at boot disables the X3. That is now ignored when
  eject+power is held, so a recovery boot can't switch the X3 off by mistake.
- **Red LED:** lit while the backup chip is selected, so it now goes out at the switch to main.

Examples:

| Situation | What happens |
|---|---|
| Bricked main, eject+power | Recovery boots → FlashBIOS's first write switches to main → the image goes to the switch bank → reboot boots main |
| PrometheOS "launch recovery" (`0x8F` + reboot) | One recovery boot, then as above. The next reboot is normal |
| Flash the backup from the dashboard | `0x8F` → flash the backup → `0x0F` → back on main, no reboot |

### 2. Chip disabled on an Xbox 1.6 (`MEM_QUIET`, new)

**What "disabled" means.** The X3 can be switched off so the Xbox boots its own onboard
BIOS. That happens when power is held at boot, or when software sets F501 bit 5
(e.g. `0x2F` + reboot). The X3 then releases D0. On an Xbox 1.6, D0 is wired to the
onboard BIOS chip's LFRAME#, so releasing it lets the onboard BIOS answer on the LPC bus again.

**The problem upstream.** On a 1.6 the onboard BIOS and the X3 share the same LPC bus.
Upstream released D0 but still answered every BIOS read itself. Both chips then drove the bus
at the same time, so the Xbox read garbage. In simulation this was 27 clocks of
two chips driving at once.

**v1.5 behaviour.** While disabled, the X3 stays silent for BIOS (memory) reads and writes:

- It doesn't drive the LPC data lines, and it doesn't touch its own flash chips.
- It still watches each cycle and follows the onboard BIOS's replies, so it knows when the
  cycle ends and doesn't miss the start of the next one.
- It still answers its own IO registers (F500–F507), so X3 tools and the LCD keep working.
  A software disable can also be undone by clearing F501 bit 5. A power-held disable lasts
  until power off.

In the VHDL: `MEM_QUIET` is set at `CYCTYPE_DIR` for a memory cycle while `CHIP_DISABLE`
is set. LAD stays tri-stated, flash OE/WE stay inactive, and SYNC follows the ROM's sync
(`0000` ready, `0101`/`0110` wait, anything else = abort).

Xbox 1.0–1.4 behaviour is unchanged (nothing else answers memory cycles there).


### Unchanged from upstream

The port list and pinout are the same, and so are:

- the LPC state machine timing;
- the bank decode table (including upstream's switches `0000` = 1MB bank 1-4);
- the F500 version `0xE1`, and the F501/F502 read-back;
- the LCD registers and backlight PWM;
- the D0 FET control.

## Testing and hardware

Scenarios covered and working: 

- normal boot with the dip switches on any bank
- PrometheOS-Tools (1.6.0's) flashing the backup recovery + main chip
- Flashbios 3.5 from recovery chip booting and flashing. 
- With Flasbios 3.5 Flashing a 2MB image will flash and overwrite the main chip, as expected. 
- Booting to Recovery flash with P+E (wiring harness needed) - see behaviour section. 

## Hardware:
- Xbox 1.0, 1.1, and 1.6 with Xecuter 3.1 boards (Sick-Git's variant of the R3DUX)

## Behaviour: 
- On Xbox 1.0 and 1.1 (possibly 1.2-1.4 as well but I don't have those boards): Booting to Recovery with Power + Eject will appear as a FRAG at first, keep holding the buttons untii you see Recovery 
- On Xbox 1.6: to boot to recovery, from what I've witnessed, press and hold Eject first and quickly after press and hold Power until you see Recovery menu.

## Known issues 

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

Shouout to Kekule and others who worked on creating R3DUX.
Team Resurgent / EqUiNoX for PrometheOS, as well as resolving the banking issues pre Prom1.6.0 and for assisting me along the way. 