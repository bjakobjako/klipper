# Klipper fork for the Sovol SV06 Plus Ace — mainline branch

**Branch `sv06-plus-ace-mainline`**: current upstream master (pinned base
recorded below) plus exactly two commits:

1. `temperature_mcu: skip chip calibration when fully manually calibrated` —
   required for this printer's GD32-clone F407 (upstream PR planned; commit is
   dropped once merged upstream)
2. `fan: tachometer stall watchdog (ported)` — carried vendor safety feature

Probing uses upstream `[load_cell_probe]` (no vendor code, no binary blobs).
The v0.12-based branch `sv06-plus-ace` remains as the factory-compatible
rollback branch; see its README for the full modification catalog.

Pinned base: 0499b3037 (v0.13.0-733). Rebase policy: deliberate, never
auto-tracking.

---

Welcome to the Klipper project!

[![Klipper](docs/img/klipper-logo-small.png)](https://www.klipper3d.org/)

https://www.klipper3d.org/

The Klipper firmware controls 3d-Printers. It combines the power of a
general purpose computer with one or more micro-controllers. See the
[features document](https://www.klipper3d.org/Features.html) for more
information on why you should use the Klipper software.

Start by [installing Klipper software](https://www.klipper3d.org/Installation.html).

Klipper software is Free Software. See the [license](COPYING) or read
the [documentation](https://www.klipper3d.org/Overview.html). We
depend on the generous support from our
[sponsors](https://www.klipper3d.org/Sponsors.html).
