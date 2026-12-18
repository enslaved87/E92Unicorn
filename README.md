# E92 Unicorn — virtual engine computer (beta)

A sandbox that boots a real GM E92/E92A ECU firmware image on your PC and runs
the firmware's own air/VE math — so you can open your firmware, see how it
behaves, make changes, and watch cause and effect. **Bring your own firmware.**

Repository: https://github.com/enslaved87/E92Unicorn

User guide: [USER_GUIDE.md](USER_GUIDE.md)

## What it is / isn't
- **Is:** a behavior HIL + a read/inspect microscope + a virtual (scratch-copy) write lab.
- **Is NOT:** a car flasher, and NOT a cycle-accurate engine model.
- Honesty is built in: computed-from-metal results are shown as **Graded**; math run
  without a bench reference is shown as **Simulated** and is never presented as metal truth.

## Supported firmware
- Any 4 MiB FULLREAD with an 8-digit OS id at `0xC0110` can **boot key-on**.
- Air/VE math runs for the 12696753 generation. Checked at 700 rpm and 92 kPa, with the result marked Simulated and `firmware_ve` left false: `12677878`, `12682377`, `12683365`, `12685939`, `12686391`, `12688025`, `12691156`, `12691210`, `12696753`, `12698119`, `12699552`, `12709263`, `12710466`, `12711157`, `12711161`, `12711163`, `12711165`, `12711167`, `12720775`.
- EARLY (`12664769`) boots key-on. Its air chain is mapped but does not yet produce a correct airflow number, so Simulate and Go Live show no air number for it.
- Any other OS still boots. The app says that OS is **not fully supported yet**: key-on boot runs, and air/VE Simulate and Go Live will not work yet.
- An image with no OS id at `0xC0110` is refused. The app does not guess.
- **Ships with no firmware.** Provide your own 4 MiB FULLREAD dump.

## Flashing / brick warning
This app **never flashes a vehicle.** The Write tab only edits a **scratch copy** on
your PC. But a file you export **can** be flashed with external tools, and a bad edit
**can permanently brick an ECU.** When an exported image would be checksum-valid
(flash-ready), the app requires an explicit acknowledgment first. **Flashing anything
to a real vehicle is entirely at your own risk.**

## Quick start
The [user guide](USER_GUIDE.md) walks through boot, Simulate, and the Write lab.

1. Download `E92Unicorn.exe` from [Releases](https://github.com/enslaved87/E92Unicorn/releases) and run it. Current build: **v1.0.4-beta**. It starts on a PC that does not have Python installed.
2. Open your 4 MiB FULLREAD dump.
3. **Boot** the virtual ECU, or **Go Live** / **Simulate** to explore the air/VE math.

The program is not stored in the git history. This repository is the README, the user guide, and the license.

## Status
Experimental **beta**, no warranty. Feedback welcome. The source will be open-sourced
after the beta period. Source code is not in this repository.
