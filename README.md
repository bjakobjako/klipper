# Klipper fork for the Sovol SV06 Plus ACE

**This is not upstream Klipper.** Branch `sv06-plus-ace` carries the vendor
modifications the Sovol SV06 Plus ACE needs, rebuilt as a clean, documented commit
series on top of upstream commit `12cd1d9e` (v0.12.0-267) — the exact base the
factory firmware was built from. The factory ships these changes as uncommitted
edits to a git checkout, which blocks Moonraker updates and hides what was changed;
this fork exists to fix that transparently.

## Branch policy

- `master`: upstream Klipper, untouched.
- `sv06-plus-ace`: `master`@`12cd1d9e` + the commit series below. This is what the
  printer runs and what Moonraker's `[update_manager klipper]` tracks.
- The base is pinned to the version the factory MCU firmware speaks. Do not
  fast-forward onto newer upstream without also planning the MCU reflash
  (see roadmap below).

## Carried modifications (one commit each, `git log 12cd1d9e..` to review)

| Commit | Area | What / why |
|---|---|---|
| extras: add hx711 host module | host | Strain-gauge (HX711) driver for the custom toolhead MCU protocol; Z probing depends on it |
| homing: integrate hx711 | host | Load-cell zeroing before homing, Z double-home consistency retry, probe pre-trigger retry |
| smart_effector: arm/disarm hx711 | host | Starts/stops HX711 measurement around each probe |
| mcu: TRSYNC_TIMEOUT 0.05 | host | Multi-MCU homing timeout headroom (UART main board + USB toolhead) |
| fan: tachometer stall watchdog | host | Warn on part-fan stall; shutdown on hotend-fan stall |
| lis2dw: keep FIFO at capture end | host | Accelerometer clone-chip quirk workaround |
| stm32: HX711 sensor firmware | mcu | `sensor_hx711.c` + **closed-source `libdev_hx711.a` blob** (see below), build plumbing |
| stm32f1: fans low at boot | mcu | Toolhead fans off between MCU reset and host connect |
| sched: defer late timers | mcu | **Workaround, do not reuse**: masks 'Timer too close' from the HX711 capture task; slated for removal in Phase 2 |

## Fixes added by this fork (not in the factory tree)

| Commit | Why |
|---|---|
| build: make libdev_hx711.a link with current toolchains | Shipped link line fails with Arm GNU Toolchain ≥ 14 (archive order, LTO vs. blob); no behavior change |
| sensor_hx711: re-declare the blob's response encoders | **The published factory tree cannot rebuild working toolhead firmware**: the hx711 response encoders live only inside the blob, which the build never harvests, so the data dictionary lacks every hx711 response and klippy aborts at connect. This fork's rebuild is the first from public sources that passes a full multi-MCU connect |

## Factory modifications intentionally NOT carried

| Dropped change | Replacement |
|---|---|
| bed_mesh: +0.06/+0.03 mm silently added to 24 fixed points of the 7×7 mesh | None — meshes now store honest measurements |
| shaper_calibrate: autotune restricted to mzv | Use `SHAPER_CALIBRATE SHAPERS=mzv` |
| configfile: SAVE_CONFIG issued firmware_restart | Upstream `restart` behavior |
| temperature_mcu: hardcoded STM32F4 calibration (GD32 clone lacks ST cal registers) | `sensor_temperature1/sensor_adc1` + `sensor_temperature2/sensor_adc2` in printer config |
| klippy.py chmod +x (mode change only, no content) | Not needed |
| Kconfig: seven unreferenced SENSER_*/DISPLAYS_* switches | Dead config, removed |

## Known issues

- `libdev_hx711.a` is a precompiled binary provided by Sovol/Makerbase without
  source. It is required to link toolhead (stm32f103xe) firmware and is a GPLv3
  compliance concern inherited from the vendor. Roadmap: replace the whole HX711
  stack with upstream Klipper's native `[load_cell_probe]` / `sensor_hx71x.c`
  (supported since 2025), which needs no blob — tracked as Phase 2, together with
  rebasing onto current upstream and reflashing both MCUs.

---

Upstream README follows.

---

Welcome to the Klipper project!

[![Klipper](docs/img/klipper-logo-small.png)](https://www.klipper3d.org/)

https://www.klipper3d.org/

Klipper is a 3d-Printer firmware. It combines the power of a general
purpose computer with one or more micro-controllers. See the
[features document](https://www.klipper3d.org/Features.html) for more
information on why you should use Klipper.

To begin using Klipper start by
[installing](https://www.klipper3d.org/Installation.html) it.

Klipper is Free Software. See the [license](COPYING) or read the
[documentation](https://www.klipper3d.org/Overview.html). We depend on
the generous support from our
[sponsors](https://www.klipper3d.org/Sponsors.html).
