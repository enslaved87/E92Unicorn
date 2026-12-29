# E92 Unicorn — virtual engine computer (beta)

A sandbox that boots a real GM E92/E92A ECU firmware image on your PC and runs
the firmware's own air/VE math — so you can open your firmware, see how it
behaves, make changes, and watch cause and effect. **Bring your own firmware.**

Repository: https://github.com/enslaved87/E92Unicorn

User guide: [USER_GUIDE.md](USER_GUIDE.md)

## The RC2 virus warning: fixed in RC3 (28 December 2026)

Windows Defender reported the RC2 download as `Trojan:Win32/Wacatac.B!ml`. The `!ml` means a machine-learning model
made a guess. It is not a match to known malware.

We unpacked RC2 and checked all 61 program files in it. 58 are the official files of Python, Qt, Microsoft, Capstone
and Unicorn Engine. The other three are this project's own code. We found nothing harmful, so we believe it was a
false alarm. Microsoft has not reviewed it.

RC2 was one file that unpacks itself, which virus scanners distrust. RC2 has been taken down. **Since RC3 the download is a normal folder
with the program in it, and Defender found no threats in RC3 on the two PCs we tried.**

The program is not signed, so Windows may still say "unknown publisher". That is not a virus warning. If a scanner names
a virus in any version, please do not click past it. Open an issue with the name of the scanner and the threat.

## What it is / isn't
- **Is:** a behavior HIL + a read/inspect microscope + a virtual (scratch-copy) write lab.
- **Is NOT:** a car flasher, and NOT a cycle-accurate engine model.
- Honesty is built in: computed-from-metal results are shown as **Graded**; math run
  without a bench reference is shown as **Simulated** and is never presented as metal truth.

## New in v1.1.0-beta: the Virtual ECU page
Press **F8**, then **Run on the virtual ECU**. Your image boots from reset, **unpatched**, on a model
of the whole controller chip. You get live ignition, crank speed, battery and sensor voltages, and you
see the CAN messages and interrupt rates the firmware produces. It can run slower than real time.
The page shows how fast it runs.

Everything on that page is **Simulated**. Parts such as the throttle body, the airflow meter, the companion
chips inside the ECU and a simple, generic engine can be switched on one by one. They are off at first, and
most other modules on the car are not modelled, so the ECU will set faults.
Do not take fuel, spark, airflow or torque numbers from it.

It works with both layouts, EARLY and LATE, and needs a complete 4 MB flash read. A read with
missing areas is refused, and the page says why.

## Supported firmware
- Any 4 MiB FULLREAD with an 8-digit OS id at `0xC0110` can **boot key-on**.
- Air/VE math runs for the 12696753 generation. Checked at 700 rpm and 92 kPa, with the result marked Simulated: `12677878`, `12682377`, `12683365`, `12685939`, `12686391`, `12688025`, `12691156`, `12691210`, `12696753`, `12698119`, `12699552`, `12709263`, `12710466`, `12711157`, `12711161`, `12711163`, `12711165`, `12711167`, `12720775`.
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

1. Download the zip from [Releases](https://github.com/enslaved87/E92Unicorn/releases), extract all of it to a folder, and run `E92Unicorn.exe` from there. Keep all the files together. Current build: **v1.1.0-beta RC4**. It starts on a PC that does not have Python installed.
2. Open your 4 MiB FULLREAD dump.
3. Press **F8** for the Virtual ECU page, use **Boot** for the earlier sandbox, or **Go Live** / **Simulate** to explore the air/VE math.

The program is not stored in the git history. This repository is the README, the user guide, and the license.

## Third-party software
The program includes Unicorn Engine (GNU GPL version 2, a separate `unicorn.dll`), Qt (GNU LGPL version 3) and
other open-source parts. Every part, its licence and its source location are in `THIRD_PARTY_NOTICES.txt` in the
download and under Help > Third-party notices.

## Status
Experimental **beta**, no warranty. Feedback welcome. The source will be open-sourced
after the beta period. Source code is not in this repository.
