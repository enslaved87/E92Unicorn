# E92 Unicorn user guide

For E92 Unicorn v1.0.4-beta · December 2026

## What E92 Unicorn is

E92 Unicorn boots a real GM E92/E92A engine computer’s firmware on your PC and runs its own code, so you can see what the ECU actually does with your calibration. You bring the firmware: a 4 MiB full read (FULLREAD) of an E92. Nothing ships inside the app.

Use it to:

- **Boot** an image key-on and watch the firmware come up to its idle loop.
- **Simulate** the firmware’s own airflow math across rpm and manifold pressure, and see the result as a heatmap and a chart.
- **Inspect** what an image contains: OS id, generation, identity, calibration areas.
- **Ask the ECU** standard diagnostic questions over a virtual CAN bus and read its replies.
- **Experiment** on a scratch copy of the image in the Write lab, then boot the copy to see the effect.

**What it is not**

- **Not a flasher.** Unicorn never programs a vehicle. Every edit happens on a scratch copy on your PC.
- **Not an engine model.** It runs the ECU’s code, not a simulated engine. Inputs such as rpm and MAP are set by you or by a recorded capture.
- **Not a substitute for a dyno or a datalog.** Simulated numbers show what the firmware computes from the inputs given, not what your engine will do.

**Honesty labels.** Every airflow number carries one of two labels. **Simulated — no bench metal** means the firmware computed it from the file and assumed inputs, with no real ECU to compare against. **Graded** means it was checked against a capture from a real ECU running the same OS. Unicorn never shows a Simulated number as Graded, and the firmware\_ve flag stays false until a grade backs it.

## What you need and what is supported

You need a Windows PC and your own 4 MiB FULLREAD of an E92 or E92A, with an 8-digit OS id at 0xC0110. Python is not required. How much works depends on the OS generation.

| Firmware | Boot key-on | Simulate airflow | Ask the ECU (CAN) | Write lab |
| --- | --- | --- | --- | --- |
| 12696753 generation (newer, LATE): 12677878, 12682377, 12683365, 12685939, 12686391, 12688025, 12691156, 12691210, 12696753, 12698119, 12699552, 12709263, 12710466, 12711157, 12711161, 12711163, 12711165, 12711167, 12720775 | Yes | Yes, labelled Simulated | Yes | Yes |
| Older EARLY images (e.g. 12664769) | Yes | Not yet: the air chain is mapped but gives no correct number | Yes | Yes |
| Any other 8-digit OS id | Yes | No: the app says the OS is not fully supported yet | Varies | Yes |
| No OS id at 0xC0110 | Refused | — | — | — |

Go Live, the graded check, also needs a running capture and a grade file for that same OS, placed beside the image (see Reading the results).

## Quick start

Five steps take you from a file to a filled airflow map in about two minutes.

1. Download `E92Unicorn.exe` from the GitHub Releases page and run it. Nothing installs.
2. Click the **folder icon** in the toolbar and pick your 4 MiB FULLREAD. The bar shows the file name, and the status line names the OS and generation.
3. Optional: **Read image** (Ctrl+R) lists what the file contains, without starting anything.
4. **Boot** (F5). A progress bar counts instructions (about 2 million) and shows the program counter. Boot is done when the ECU State pane says it reached the idle spin and Status shows *OS booted: ON*.
5. **Simulate**. The firmware’s air chain runs at each rpm × MAP point and the Test cell map fills cell by cell as a heatmap, with the airflow-vs-rpm chart below. The gauges show the point you picked (700 rpm by default).

To start over, **Stop** (Shift+F5) drops the booted sandbox. Your file is never changed.

## A tour of the window

The window is a toolbar over four panes: Status on the left, Test cell in the middle, ECU State and Measure on the right, and CAN below them.

**Toolbar**

| Group | Control | What it does | Shortcut |
| --- | --- | --- | --- |
| Image | Folder icon | Choose the FULLREAD that Boot, Simulate and Go Live use |  |
| Image | Read image | Lists what the file contains; does not boot | Ctrl+R |
| Image | Compare | Puts a second FULLREAD beside this one in Measure |  |
| Run | Boot | Boots the image in the sandbox up to the idle spin | F5 |
| Run | Run more | Runs one more instruction budget from where boot stopped | Ctrl+Enter |
| Run | Spin idle | Keeps the idle loop turning with a simulated crank (58X) and cam (4X) pattern |  |
| Run | Stop | Drops the booted sandbox; the file is left as it was | Shift+F5 |
| Live | Simulate | Runs the firmware’s air chain from the file and the rpm you pick; labelled Simulated |  |
| Live | Go Live | Replays a captured running point against a grade file; the graded check |  |
| Live | Identify | Reads the ECU’s identity from the booted image |  |
| Right side | Mode | Novice keeps the four panes fixed; Expert lets you drag them or pop ECU State out |  |
| Right side | Light / Pop out | Switches theme; floats a pane |  |

**Status (left).** Every live measurement in plain words: airflow, VE, engine speed, OS and generation, whether the OS booted, program counter, scheduler and task flags, analog channels, CAN frames sent and firmware\_ve. Hover a row for its internal name. The two lines above the table give the current label (for example *Simulated — no bench metal*) and VE fidelity.

**Test cell (middle).** The working area. Four gauges show engine speed, MAP, airflow and VE for the chosen point. Below them, the airflow map: rows are rpm (700 to 6000), columns are MAP (40 to 160 kPa), each cell in g/s, coloured from teal (low) to amber (high). Under the map, a chart draws airflow against rpm, one line per MAP column. The controls at the bottom pick an operating point and run it (**Run point**), compare the five running captures (**Sweep bands**), or fill every cell from the image (**Sweep grid**).

**ECU State (top right).** Where the firmware is: a one-line status (for example *Reached the idle spin at 0x105A34*) and a flowchart of boot stages from Reset through clock setup to the OS.

**Measure (right).** The image’s addresses, called doors. Click a row to see what that address holds and what it means. Compare puts a second image’s values beside this one.

**CAN (bottom right).** Ask the sandbox standard questions with **Current data**, **Module ID** and **Calibration ID**. Each frame appears with its bus, ID, length, raw data and a plain note, such as *Airflow (DID 11AC)* or *Module ID: VIN hidden*. The VIN is always hidden.

**Keyboard:** Ctrl+1 Test cell · Ctrl+2 ECU State · Ctrl+3 Doors · Ctrl+4 VE check · Ctrl+K Actions · Ctrl+E Experiment windows.

## How to…

**See the firmware’s airflow map for my tune**

1. Folder icon → pick your FULLREAD.
2. **Simulate**. The map fills from 700 to 6000 rpm and 40 to 160 kPa.
3. Read across a row to see airflow rise with MAP, and down a column to see it rise with rpm. Hover the chart lines for exact values.

**Check one operating point**

1. Set the rpm in the toolbar box (700 by default), or pick a point under the map.
2. **Run point**. The gauges and the line under the map show rpm, MAP, airflow, VE, the barometric value used and the assumed charge temperature.

**Find out what an image is before booting**

1. Open the file, then **Read image** (Ctrl+R).
2. Measure lists what the file contains. Click a row to see the address and what it means.

**Compare two tunes**

1. Open the first image.
2. **Compare** → pick the second FULLREAD.
3. Measure shows both values side by side, so you can spot what changed.

**See whether a change does what I expect**

1. Open the Write tab and **Prepare copy**.
2. Patch the calibration in the scratch copy and **Write scratch copy**.
3. **Boot** and **Simulate** the copy, then compare the map with the original’s.

**Read the ECU’s identity and calibration IDs**

1. **Boot** (F5).
2. In CAN, press **Module ID** or **Calibration ID**. Requests and replies appear with plain notes.

**Watch the boot more closely**

1. Switch Mode to **Expert** and pop ECU State out (Pop out), or open Experiment windows with Ctrl+E.
2. **Boot**, then **Run more** (Ctrl+Enter) to continue past a stop, or **Spin idle** to keep the idle loop turning with a simulated crank and cam.

**Share what I found**

- **Export session** saves the session, and **Export snapshot** saves the measurements. Neither includes your VIN.

## Reading the results

A number is only as good as its label, so check the label first.

| Label | Where it comes from | Use it for |
| --- | --- | --- |
| Simulated — no bench metal | Simulate or Run point: the firmware’s own code, run on the file with the rpm you pick, the file’s barometric failsafe (90 kPa) and an assumed 25 °C charge | Seeing the shape of the airflow map and how a calibration change moves it |
| Graded | Go Live: a captured running point from a real ECU on the same OS, checked against a grade file beside the image | Trusting the number as what that ECU computes |
| VE fidelity line | Filled from a .ve-grade.json file beside the image, or a passing Go Live; otherwise *no grade file beside this image* | Knowing whether any grade backs this image |

**The numbers**

- **Airflow (g/s)** is what the firmware’s air chain computes for that rpm and MAP. A map from Simulate is ungraded, even when it looks smooth.
- **VE** is the firmware’s raw volumetric-efficiency term (for example 2141), not a percentage.
- **Numerator** is the airflow before the firmware’s final scaling. It’s useful when comparing two images.
- **firmware\_ve** stays false until the airflow is graded on that OS. *Idle* in Status means the air float has not moved yet.
- **OS booted: off after Simulate** is normal. Simulate runs the air chain directly and does not need a full boot.

At key-on with the engine stopped, an airflow of 0 is correct: a real car reports the same.

## Write lab and safety

The Write tab edits a scratch copy of your image on this PC, then reads it back. It never programs a car.

1. **Prepare copy** makes the scratch copy.
2. Patch the calibration, the shadow area or the whole image.
3. **Write scratch copy**, then boot and simulate the copy to see the effect.

The tab shows what changed and the identity of the scratch copy. Writing a whole 4 MiB image, or bytes that are not checksum-valid, asks you to confirm first. A flasher should reject an image that isn’t checksum-valid.

**Brick warning.** A file you export can be flashed to a real ECU with other tools, and a bad edit can permanently brick it. When an export would be checksum-valid and flash-ready, Unicorn makes you acknowledge that first. Flashing anything to a vehicle is entirely at your own risk.

## Troubleshooting

| You see | What it means | What to do |
| --- | --- | --- |
| The image is refused | No 8-digit OS id at 0xC0110, or the file isn’t 4 MiB | Use a full 4 MiB read (FULLREAD), not a calibration-only or partial file |
| *This OS is not fully supported yet* | Key-on boot works; Simulate and Go Live don’t for this OS yet | Boot, Read image, CAN and the Write lab still work |
| The map stays empty on an older (EARLY) OS | Its air chain is mapped but doesn’t give a correct number yet | Expected in this release |
| Boot stops with *hit instruction budget* | The boot ran its 2 million instructions without reaching idle | **Run more** (Ctrl+Enter) continues from where it stopped |
| *Provide a graded image and its capture to go live* | Go Live needs a running capture and a grade file for this OS | Use Simulate instead; its numbers are labelled Simulated |
| Airflow is 0 after Boot | Key-on with the engine stopped: a real car reports 0 too | **Simulate** or **Run point** for running values |
| A CAN request gets no reply | Not every request is served by the sandbox yet | Use Module ID and Calibration ID, which reply on supported images |
| Panes won’t move | Mode is Novice | Switch to Expert, then drag panes or Pop out |

Found a bug or a confusing screen? Open an issue on the GitHub repository with the OS id, what you clicked and a screenshot. Leave out your VIN and the firmware file.
