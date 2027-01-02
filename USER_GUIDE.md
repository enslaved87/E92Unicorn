# E92 Unicorn user guide

For E92 Unicorn v1.1.0-beta · December 2026

## What E92 Unicorn is

E92 Unicorn boots a real GM E92/E92A engine computer’s firmware on your PC and runs its own code, so you can see what the ECU actually does with your calibration. You bring the firmware: a 4 MiB full read (FULLREAD) of an E92. Nothing ships inside the app.

Use it to:

- **Run it on the Virtual ECU** (new): the whole firmware runs from reset, unpatched, while you work the ignition, crank speed and sensor voltages.
- **Boot** an image key-on in the sandbox and watch the firmware come up to its idle loop.
- **Simulate** the firmware’s own airflow math across rpm and manifold pressure, and see the result as a heatmap and a chart.
- **Inspect** what an image contains: OS id, generation, identity, calibration areas.
- **Ask the ECU** standard diagnostic questions over a virtual CAN bus and read its replies.
- **Experiment** on a scratch copy of the image in the Write lab, then boot the copy to see the effect.

**What it is not**

- **Not a flasher.** Unicorn never programs a vehicle. Every edit happens on a scratch copy on your PC.
- **Not an engine model.** It runs the ECU’s code, not a simulated engine. Inputs such as rpm, MAP and sensor voltages are set by you or by a recorded capture.
- **Not a substitute for a dyno or a datalog.** Simulated numbers show what the firmware computes from the inputs given, not what your engine will do.

**Honesty labels.** Everything on the Virtual ECU page is labelled **Simulated**. In the sandbox, every airflow number carries one of two labels. **Simulated — no bench metal** means the firmware computed it from the file and assumed inputs, with no real ECU to compare against. **Graded** means it was checked against a capture from a real ECU running the same OS. Unicorn never shows a Simulated number as Graded.

## What you need and what is supported

You need a Windows PC and your own 4 MiB FULLREAD of an E92 or E92A, with an 8-digit OS id at 0xC0110. Python is not required. How much works depends on the OS generation.

| Firmware | Virtual ECU | Boot key-on | Simulate airflow | Ask the ECU (CAN) | Write lab |
| --- | --- | --- | --- | --- | --- |
| 12696753 generation (newer, LATE): 12677878, 12682377, 12683365, 12685939, 12686391, 12688025, 12691156, 12691210, 12696753, 12698119, 12699552, 12709263, 12710466, 12711157, 12711161, 12711163, 12711165, 12711167, 12720775 | Yes | Yes | Yes, labelled Simulated | Yes | Yes |
| Older EARLY images (e.g. 12664769) | Yes | Yes | Not yet: the air chain is mapped but gives no correct number | Yes | Yes |
| Any other 8-digit OS id | Usually. The page tells you if the image does not start | Yes | No: the app says the OS is not fully supported yet | Varies | Yes |
| No OS id at 0xC0110 | Not checked | Refused | — | — | — |

The Virtual ECU needs a complete read. A file with blank gaps is refused, and the page says why.

Go Live, the graded check, also needs a running capture and a grade file for that same OS, placed beside the image (see Reading the results).

## Quick start

Five steps take you from a file to a filled airflow map in about two minutes.

1. Download the zip from the GitHub Releases page and **extract all of it** to a folder. Run `E92Unicorn.exe` from that folder. Nothing installs. Keep all the files together: the program will not start without them.
2. Click **Open image…** on the start screen, or the **folder icon** in the toolbar, and pick your 4 MiB FULLREAD. The bar shows the file name, and the status line names the OS and generation.
3. The program reads the file and lists what it contains. **Read image** (Ctrl+R) does the same again at any time. Neither starts anything.
4. **Boot** (F5). A progress bar counts instructions (about 2 million) and shows the program counter. Boot is done when the ECU State pane says it reached its idle loop and Status shows *OS booted: ON*.
5. **Simulate**. The firmware’s air chain runs at each rpm × MAP point and the Test cell map fills cell by cell as a heatmap, with the airflow-vs-rpm chart below. The gauges show the point you picked (700 rpm by default).

To start over, **Stop** (Shift+F5) drops the booted sandbox. Your file is never changed.

To see the whole firmware run instead, press **F8** and go to [The Virtual ECU page](#the-virtual-ecu-page).

## A tour of the window

The window is a toolbar over four panes: Status on the left, Test cell in the middle, and ECU State, Measure and CAN on the right. On a tall window the three on the right are stacked. On a shorter one they are tabs, so each gets the full height. The Virtual ECU page replaces the panes while it is open.

**Toolbar**

| Group | Control | What it does | Shortcut |
| --- | --- | --- | --- |
| Image | Folder icon and file name | Choose the FULLREAD that every button uses. Opening an image reads it |  |
| Page | Sandbox / Virtual ECU | Switches between the sandbox and the Virtual ECU page | F8 |
| Run | Boot | Boots the image in the sandbox up to its idle loop | F5 |
| Run | Simulate, and the rpm box | Runs the firmware’s air chain from the file at that rpm; labelled Simulated |  |
| Run | Stop | Drops the booted sandbox, or stops the virtual ECU when its page is open; the file is left as it was | Shift+F5 |
| Right side | Novice / Expert | Novice keeps the panes fixed and hides the firmware-only rows; Expert shows them and lets you drag panes |  |
| Right side | Light / Dark | Switches the theme |  |

**Menus.** Everything that is not on the toolbar is in a menu, with the same shortcut as before.

| Menu | Item | What it does | Shortcut |
| --- | --- | --- | --- |
| File | Read image | Lists what the file contains again; does not boot | Ctrl+R |
| File | Compare with another image… | Puts a second FULLREAD beside this one in Measure | Ctrl+Shift+R |
| Run | Run more | Runs one more instruction budget from where boot stopped | Ctrl+Enter |
| Run | Go Live | Replays a captured running point against a grade file; the graded check. It only appears when a capture and grade file for your OS are present |  |
| Run | Identify | Reads the ECU’s identity from the booted image | F7 |
| Window | Pop out ECU State | Expert mode: floats the ECU State pane |  |

**Status (left).** Every live measurement in plain words: airflow, VE, engine speed, OS and generation, whether the OS booted, program counter, scheduler and task flags, analog channels and CAN frames sent. Hover a row for its internal name. The two lines above the table give the current label (for example *Simulated — no bench metal*) and what a grade file beside the image says. A dash means the value is not known on this OS.

**Test cell (middle).** The working area. Four gauges show engine speed, MAP, airflow and VE for the chosen point. Below them, the airflow map: rows are rpm (700 to 6000), columns are MAP (40 to 160 kPa), each cell in g/s, coloured from teal (low) to amber (high). Under the map, a chart draws airflow against rpm, one line per MAP column. The controls at the bottom pick an operating point and run it (**Run point**), compare every recorded speed (**Sweep bands**, only with a capture of your OS), or fill every cell from the image (**Sweep grid**).

**ECU State (top right).** Two tabs. **ECU map** shows the running Virtual ECU as a picture with live values; click a block to look inside it, or press the button there to run your image. **Sandbox boot steps** shows where the sandbox boot is: a one-line status (for example *The OS reached its idle loop at 0x105A34*) and a flowchart of boot stages from Reset through clock setup to the OS.

**Measure (right).** What Read image found in the file. Click a row to see what that address holds and what it means. Compare puts a second image’s values beside this one.

**CAN (bottom right).** Ask the sandbox standard questions with **Current data**, **Module ID** and **Calibration ID**. Each frame appears with its bus, ID, length, raw data and a plain note, such as *Airflow (DID 11AC)* or *Module ID: VIN hidden*. The VIN is always hidden.

**Keyboard:** Ctrl+1 Test cell · Ctrl+2 ECU State · Ctrl+3 Measure · Ctrl+K Actions · F1 Help · F8 Virtual ECU. **Help > Shortcuts** lists them all.

## The Virtual ECU page

The Virtual ECU runs your whole image from reset, unpatched, on a model of the controller chip: the processor, the timer co-processor, the analog converters and CAN. You work the ignition, the crank and the sensor pins. The firmware decides everything else.

It is separate from the sandbox. **Boot** starts the firmware with some help and stops at the idle loop. The Virtual ECU gives no help and keeps running until you stop it.

![The Virtual ECU page with the engine running, according to the ECU](images/vecu-running.png)

### Run it

1. Press **F8**, or click **Virtual ECU** in the toolbar or on the start screen.
2. If no image is open, click **Open image…** on the page and pick your FULLREAD.
3. Click **Run on the virtual ECU**. After a few seconds the first CAN messages appear and the page says *Operating system running, engine stopped*.
4. Click **Idle 800**. The firmware counts crank teeth, finds sync with the cam, and the page changes to *Engine running, according to the ECU*.
5. Move a slider under **Sensor pins, in volts**, for example Coolant temperature (ECT), and watch the CAN data change.
6. Clear **Ignition on**. Within about a second of simulated time the ECU stops transmitting. Set it again and the ECU wakes up.
7. Click **Stop** when you are done. **F8** goes back to the sandbox, and the virtual ECU keeps running until you stop it.

![The page before the first run](images/vecu-ready.png)

### The controls

| Control | What it does |
| --- | --- |
| Run on the virtual ECU | Boots the open image from reset |
| Pause / Resume | Stops and restarts the simulated clock. Nothing is lost. A change you make while paused takes effect after Resume |
| Power cycle | Disconnects the battery and boots again with blank memory |
| Stop | Ends the session and clears the page |
| Ignition on | The ignition feeds. Clear it and the ECU decides for itself when to stop sending |
| Brake pedal pressed | The brake switch inputs |
| Crank speed | Teeth on the crank and cam inputs, 0 to 7000 rpm. **Stopped**, **Crank 200**, **Idle 800** and **Cruise 2000** are presets |
| Battery | Supply voltage, 6 to 16 V |
| Sensor pins, in volts | The voltage on each sensor pin, 0 to 5 V. These are volts, not kPa or degrees. On the three temperature sensors, lower volts means hotter. Manifold pressure rests at the voltage your image reads as 40 kPa, which is 1.60 V for most images and lower for one that expects a wider-range sensor |
| Resting values | Puts every sensor pin back to its starting voltage |

### What to look at

- **Colors:** a value in blue is measured or reported. A value in violet is one the ECU asks for, or one you set. Amber is a warning. **Window > Text size** makes all text smaller or larger.
- **The line at the top** names the OS, its generation (EARLY or LATE) and what the ECU is doing.
- **Engine speed the ECU reports** comes from the CAN messages the firmware sends. It is the ECU’s own answer, not a copy of the slider.
- **Time inside the simulation** and **Simulation speed** show how much ECU time has passed and how slow it is running.
- **Your firmware image** reads *unpatched* as long as the image in memory is still identical to your file.
- **The milestone line** shows when, in simulated time, the ECU sent its first CAN message, first saw crank speed and first reported the engine running.
- **ECU map** is the whole ECU as a picture: driver, torque, throttle, air, fuel, spark, engine and exhaust, with live values the ECU reports. The lines move while the simulation runs. A block that a fault code belongs to changes color and names the code. **Click a block to look inside it**: what you can change, everything the ECU reports about it with a small chart, what the simulated parts do, and its fault codes. **Esc** goes back.
- **Engine** has two pages, chosen at the top. **Diagram** draws the engine like a plant diagram, with every live value at the place where its sensor sits: air from left to right, fuel up from the tank, exhaust out on the right. The throttle blade, the piston and the flows follow the numbers, in slow motion. Which engine is drawn (plain, supercharged or twin turbo) follows the image. A value with a fault code turns amber. Point at a value to read what it is, or click it to open its page of the ECU map. The drawing is a generic engine, not yours. **Dials** has the simulated engine’s own numbers beside what the ECU reports, see The Engine part below.
- **Torque** shows how the ECU settles on torque, see The Torque tab below.
- **Scan tool** is what a scan tool would read from the ECU, in two lists. The upper one has the live values: engine speed, temperatures, airflow, spark, fuel trims and more. A scan tool built into the program asks the ECU over its own CAN bus with standard OBD-II requests. *Waiting* means the ECU has not answered yet. It never asks for the VIN. The lower one has the fault codes: the stored, pending and permanent codes the ECU reports. Most are set because this bench has missing parts, so do not read them as faults of your car. A few can come from values stored in the file. When the program knows which missing part sets a code, the last column says so. Drag the bar between the lists to give one of them more room.
- **CAN** lists every message the ECU sends, with its bus, period, count and data. Data in color changed since the last update.
- **Chip** shows the hardware behind it: clock, watchdog, processor, interrupts, converters, timers, CAN, SPI and LIN, each with how much it is doing. It is the page for finding out what is stuck. A block that worked and then stops is marked, and the list below says when each block started or went quiet. Click a block for its channels and counters. **Interrupts** lists every source with its rate. **Pause when something goes wrong** stops the simulation at that moment.
- **Watch** lists the code that uses an address you type, see below.
- **Parts** is where you plug in simulated parts, see below.
- **The Simulated button** at the top left opens a window that says what this page is, and what this session could not supply.

![The ECU map](images/vecu-map.png)

![Inside the Air block](images/vecu-map-air.png)

![The Engine tab, page Diagram](images/vecu-diagram.png)

![The Scan tool tab](images/vecu-live.png)

![The chip, block by block](images/vecu-chip.png)

![Inside the Interrupts block of the chip](images/vecu-rates.png)

### The Torque tab

An E92 ECU thinks in torque. The pedal is a torque request, and throttle and spark follow from it. This tab shows that while it happens.

![The Torque tab at idle](images/vecu-torque.png)

- **Driver asks** and **Engine makes** come from the torque message the ECU sends on CAN. Both are the ECU’s own numbers. Every image tried sends this message.
- **ECU wants now** and **and soon** are the two requests behind it. The first sets the spark. The second sets the throttle, because air is slow. When the second is higher, the ECU keeps a **reserve**: more air than it needs, with the spark held back, so that it can add torque at once. That is how it holds a steady idle.
- **Normal** and **In use** are the spark without torque control, and the spark the ECU settles on. What lies between them is **held back** for torque.
- **The list** has every time that torque control took spark away, how long it lasted and how much it took off. It catches moments that are too short for the chart.
- Point at a chart to read the numbers at that moment.

The two requests and the spark angles are read from the running ECU’s memory. The program finds them by the code that uses them, on 21 of the 35 operating systems tried. On the others the tab shows the torque message only.

To see it work, plug in all simulated parts, set 800 rpm, then Stopped, and move the accelerator pedal. Torque control needs an engine that fires. Many images hold the fuel off until an immobilizer answers, see **Immobilizer override** in the Parts tab. The engine is a generic one. The tab shows how your image decides. It does not show how much torque your car makes.

### Watch: which code uses an address

The **Watch** tab answers one question: while my image runs, which code reads this address, and which code writes it?

![The Watch tab](images/vecu-watch.png)

1. Type an address in hexadecimal, with or without `0x`. It can be a place in your image (`000000` to `3FFFFF`), for example a calibration value, or a place in RAM (`40000000` to `4003FFFF`).
2. Type how many bytes to watch, from 1 to 4,096. For a table, tick **It is a table** and give its rows, its columns and the bytes per cell.
3. Press **Watch**. You can set four watches. They stay when you stop the ECU, and start again with the next run.

Each row of the list is one instruction in your firmware: where it is, whether it reads or writes, how often, when first and last in simulated time, and the last value. Click a row to see the instructions around it. A table also gets a grid that shows how often each cell was used. The ECU checks its own memory all the time, and that check reads every cell. Click the row of the code you are interested in, and the grid counts only that code.

- You need to know the address. The program has no list of tables or names.
- A watch only looks. It does not change what the ECU does. It counts from the moment it is set. Press **Power cycle** to count from reset.
- Code that never runs on this bench never shows up here.
- Values are shown as hexadecimal, as whole numbers and as a float. The program does not know which of these the firmware means.
- A row named **DMA controller** means that the chip moved the data by itself.
- The grid uses the rows and columns you typed. The program cannot check that this is the real shape of the table.

### Simulated parts

The bench starts with only the crank, a simple cam signal and the sensor voltages. In the **Parts** tab you can plug in more, one at a time or with **All on**:

- the chips inside the ECU (monitor processor and injector drivers)
- the camshaft wheels (one signal, or four on an engine with four camshafts)
- the ignition coil and injector fuses
- the electronic throttle body
- a simple engine: manifold pressure, airflow, oil pressure and oxygen sensors follow throttle and crank speed
- the oxygen sensor heaters
- the humidity and second intake temperature sensor
- the generator feedback
- the airflow meter
- the fuel rail pressure sensor
- the fuel pump module, on the second CAN bus
- fuel feed pressure messages on the main CAN bus, for images where another module runs the pump
- the fuel composition sensor of a flex-fuel car (10 % ethanol)
- the immobilizer override (off at first; it works on 12696753, 12698119 and 12709263 so far). It is not a part: it sets the immobilizer result inside the simulated processor to "accepted", so that the engine can run. It is the only switch that sets a value inside the ECU
- the shift lever sensor of a manual gearbox (rests in neutral; on the images it was checked on, you can choose a gear in the list below the part)
- the transmission controller of an automatic, standing in Park
- the battery sensor, grille shutters and cooling fans on the ECU's LIN bus, a slow bus for small modules

![The Parts tab](images/vecu-parts.png)

A part is plugged in only after your image has shown that it uses that input. Each one says what it does and what is **assumed**, because a typical number is not a measurement of your parts.

**The Engine part.** Without it, crank speed and every sensor stay where you put them. With it, manifold pressure falls when the throttle closes and rises when it opens, and airflow agrees with it. A slider you have moved keeps its voltage. The crank speed slider works like a starter: it turns the engine at least that fast. The engine makes torque only from the injector and coil pulses your image really sends. Rail pressure comes from a high-pressure pump that the ECU drives, less what the injectors take out. If the ECU holds fuel off, the part says so and only turns with the slider. No immobilizer answers on this bench, and an ECU that waits for one holds fuel off. The engine is generic: its numbers are typical ones, not your car's. The **Dials** page of the Engine tab shows it: the needles and the left column are the engine, the small triangles and the right column are what the ECU reports about it. You can choose another engine size in the list below the part.

![The Engine tab, page Dials](images/vecu-engine.png)

A code that is already set stays set. Turn the parts on first and press **Power cycle** to see which codes stay away. With all parts on, the simulation runs at about half the speed.

### Compare two images

Click **Compare two images…** on the page and open image A and image B.

The top table lists each segment of the file with its part number, its checksum and how many bytes differ. Open a row to see the address ranges. Between two different operating systems a table can sit at another address, so a changed byte is not always a changed setting. An EARLY and a LATE image cannot be compared byte by byte.

**Run both** starts both images on the virtual ECU, gives them the same inputs, and lists what each ECU reports with the ignition on, at 800 rpm and at 3000 rpm. This takes a few minutes. The bench sets the speed and the sensors, so airflow, spark and torque there say nothing about a real engine.

### Preview a change: Drive both

Before anyone writes a changed file to an ECU, let the original and the changed file drive the same short route here.

1. Open the original as image A and the changed file as image B. Or, on the **Scratch copy** page, press **Preview against the original**.
2. Choose the tab **Drive both** and press **Drive both**.

![Drive both](images/vecu-drive-both.png)

Each image is driven once: power on, crank and start, idle, a light push on the pedal, hold, lift, back to idle. If both images have a manual gearbox with a shift lever sensor, first gear, second gear and neutral follow. It takes a few minutes. Then you get a list of what came out different, the most important first. If the two ECUs did exactly the same, it says *Nothing differs*.

Read the lines above the list first.

- **Was the change used at all?** For a small change the program watches the changed bytes during the drive. If only the ECU’ own memory check read them, it says that the changed value was never used. Then *Nothing differs* says nothing about your change.
- **Checksum.** After an edit the checksum in the file is usually wrong, and an ECU with a wrong calibration checksum sets P0601 and does not run the engine. A tune tool normally works the checksum out again when it writes. With **Checksums as a tune tool writes them** ticked, this drive does the same in memory. Your file is not changed and its checksum stays wrong. Clear the box to see what the ECU does with the file exactly as it is.
- **The engine never fired.** Most images hold fuel and spark off until an immobilizer answers, and none does here. The bench then turns the engine at 900 rpm for the whole drive, which proves less. Three operating systems have an **Immobilizer override** you can tick: 12696753, 12698119 and 12709263.
- **Same car.** Both images meet the same simulated car, the one that fits image A.

This drive is 15 seconds long and gentle. It is a generic engine without knock and without a real load, and the car stands still. It shows what the ECU decides, not how the car drives. **Nothing differs does not mean that a file is safe to write to an ECU.**

### Find a place from A in B

You know an address in image A, for example where a table starts, and want to know where the same thing is in image B, which has another operating system. Open both images, choose the tab **Find a place from A in B**, type the address and press **Find**.

![Find a place from A in B](images/vecu-find.png)

The program compares code, not the stored numbers. It takes the instructions that use your address in image A, looks for exactly the same instructions in image B, and reads the address they use there.

- **Found**: separate pieces of code gave the same address, and none gave another. Or one did, and the places next to yours moved by the same distance.
- **Found by its block**: no instruction uses your address itself, which is normal inside a table. The nearest places before and after it moved by the same distance, so yours moved with them.
- **Same address**: the two files have the same program, so every address means the same in both.
- **Not confirmed**: there is a candidate, but not enough behind it. Do not use it without checking it yourself.
- **Not found**: the program has no answer. It does not guess.

Below the result is the evidence: the code in both images, and what both files hold at the two addresses. Check that the kind of value fits before you use an address. An EARLY and a LATE image cannot be searched across, because they use different instruction sets.

### Patch files

A patch file carries a change from one person to another without carrying anybody’ firmware. It is a small text file that ends in `.e92patch`. It names the operating system and holds, for each change, the address, the old bytes, the new bytes and a note.

- **Make one:** open the original as A and the changed file as B and press **Save as patch file…**. Or press **Save changes as patch file…** on the Scratch copy page.
- **Apply one:** on the Scratch copy page press **1. Prepare copy**, then **Apply a patch file…**. You see every change before anything happens. It is applied only when the operating system is the same and the old bytes are found at every address. It is all or nothing, and **Undo** puts the old bytes back.

Only the scratch copy is changed. Your own file is never touched, nothing is sent to an ECU, and no checksum is repaired. A patch file never contains the VIN, serial numbers, immobilizer data or anything else from the vehicle data area, and never more than 4,096 bytes. The program checks that a patch fits your image. It cannot check that the change is a good idea. Read a patch before you trust it.

**Help > Patching guide** explains how an image is laid out, what a checksum is, what can brick an ECU, and a safe order of work.

### Limits

- **It can be slower than real time.** Expect to wait up to a few seconds for each simulated second, depending on your PC. The page shows the current speed. It never runs faster than real time.
- **The ECU will set faults.** Most other modules are not on the CAN bus, and the simulated parts are off until you turn them on. A few codes stay even with every part on.
- **Do not read fuel, spark, airflow or torque from this page.** Without the Engine part, crank speed and sensors stay where you put them. With it, they follow a generic engine, not yours. Either way the numbers are not what your car would send.
- **Learned values start blank** at every power-up.
- **Everything is Simulated.** Nothing on this page is graded, and it is not a measurement of a real ECU.

### Virtual ECU troubleshooting

| You see | What it means | What to do |
| --- | --- | --- |
| *Open an image first* | No image is open | Click **Open image…** |
| The image is refused | The file is not a complete 4 MB read, or it has blank gaps | Read the ECU again and use the full file |
| *The image started but never reached its operating system* | Usually a read with missing areas. One 12665218 file is also known to do this | Try another full read |
| *Booting. No CAN message has been sent yet* for a long time | The firmware is still setting itself up. Slow PCs need longer | Check that **Time inside the simulation** is rising. On the two images used for testing, the first message comes at about 0.1 s |
| *Seeing crank teeth, not yet running* | Crank speed is below the firmware’s run threshold, or sync is not done yet | Click **Idle 800** and wait a few seconds |
| *The processor stopped* | The firmware reached code the model could not run | Click **Power cycle**. If it happens again, report it with the OS id |
| *The image changed. Run it to start again* | You opened another file while the virtual ECU was running | Click **Run on the virtual ECU** |
| A second E92Unicorn process in Task Manager | Normal. The virtual ECU runs in its own process so the window stays smooth | Nothing |

## How to…

**See the firmware’s airflow map for my tune**

1. Folder icon → pick your FULLREAD.
2. **Simulate**. The map fills from 700 to 6000 rpm and 40 to 160 kPa.
3. Read across a row to see airflow rise with MAP, and down a column to see it rise with rpm. Hover the chart lines for exact values.

**Check one operating point**

1. Set the rpm in the toolbar box (700 by default), or pick a point above the map.
2. **Run point**. The gauges and the line under the buttons show rpm, MAP, airflow, VE, the barometric value used and the assumed charge temperature.

**Find out what an image is before booting**

1. Open the file, then **Read image** (Ctrl+R).
2. Measure lists what the file contains. Click a row to see the address and what it means.

**Compare two tunes**

1. Open the first image.
2. **File > Compare with another image…** → pick the second FULLREAD.
3. Measure shows both values side by side, so you can spot what changed.

**See whether a change does what I expect**

1. Open **File > Scratch copy** and press **1. Prepare copy**.
2. Enter the bytes to patch and press **2. Write scratch copy**.
3. **Boot** and **Simulate** the copy, then compare the map with the original’s.
4. **Preview against the original**, then **Drive both**, lists what the ECU does differently with the change.

**Find my table in another operating system**

1. On the Virtual ECU page click **Compare two images…**. Open the file you know as A and the other one as B.
2. **Find a place from A in B** → type the address → **Find**.
3. Read the evidence under the result before you use the address.

**Read the ECU’s identity and calibration IDs**

1. **Boot** (F5).
2. In CAN, press **Module ID** or **Calibration ID**. Requests and replies appear with plain notes.

**Watch the boot more closely**

1. Switch to **Expert** and pop ECU State out (**Window > Pop out ECU State**).
2. **Boot**, then **Run > Run more** (Ctrl+Enter) to continue past a stop. To turn the engine, use the Virtual ECU page (F8).

**Share what I found**

- **File > Export session…** saves the file name, mode, settings and status line. It does not include your firmware or your VIN. If your file name contains a VIN, rename the file first.

**See who made the parts inside this program**

- **Help > Third-party notices** lists every library with its licence. The same texts are in the download as `THIRD_PARTY_NOTICES.txt` and the `licenses` folder.

## Reading the results

A number is only as good as its label, so check the label first.

| Label | Where it comes from | Use it for |
| --- | --- | --- |
| Simulated — no bench metal | Simulate or Run point: the firmware’s own code, run on the file with the rpm you pick, the file’s barometric failsafe (90 kPa) and an assumed 25 °C charge | Seeing the shape of the airflow map and how a calibration change moves it |
| Graded | Go Live: a captured running point from a real ECU on the same OS, checked against a grade file beside the image | Trusting the number as what that ECU computes |
| VE grade line | Filled from a .ve-grade.json file beside the image that names the same OS, or a Go Live; otherwise *no grade file beside this image* | Knowing whether any grade backs this image |

**The numbers**

- **Airflow (g/s)** is what the firmware’s air chain computes for that rpm and MAP. A map from Simulate is ungraded, even when it looks smooth.
- **VE** is the firmware’s raw volumetric-efficiency term the airflow was computed from (for example 2155), not a percentage. Click a map cell to see its VE and zone.
- A **dash** on the map means the airflow math went below zero there. That point is outside the calibration.
- **Air term** (the numerator) is the airflow before the firmware’s final scaling. It’s useful when comparing two images.
- **Air idle** in Status means the booted computer has not stored a running airflow number.
- **OS booted: off after Simulate** is normal. Simulate runs the air chain directly and does not need a full boot.

At key-on with the engine stopped, an airflow of 0 is correct: a real car reports the same.

## Write lab and safety

**File > Scratch copy** opens the Write copy page. It edits a scratch copy of your image on this PC, then reads it back. It never programs a car.

1. **1. Prepare copy** makes the scratch copy.
2. Pick **Calibration (low)** or **Entire 4 MiB image** and enter the bytes.
3. **2. Write scratch copy**, then **3. Read back**. Boot and simulate the copy to see the effect.

The page shows what changed and the identity of the scratch copy. Only the bytes you typed change. Writing a whole 4 MiB image asks you to confirm first. A flasher should reject an image that isn’t checksum-valid.

**Brick warning.** A file you export can be flashed to a real ECU with other tools, and a bad edit can permanently brick it. When the copy would be checksum-valid, or its checksums could not be checked, Unicorn makes you acknowledge that first. Flashing anything to a vehicle is entirely at your own risk.

## Troubleshooting

| You see | What it means | What to do |
| --- | --- | --- |
| *unicorn.dll is missing* when you start the program | The program was started from inside the zip, or the file was removed. Antivirus software sometimes does this | Extract the whole zip to a folder and start it from there |
| The image is refused | No 8-digit OS id at 0xC0110, or the file isn’t 4 MiB | Use a full 4 MiB read (FULLREAD), not a calibration-only or partial file |
| *This OS is not fully supported yet* | Key-on boot works; Simulate and Go Live don’t for this OS yet | Boot, Read image, CAN and the Write lab still work |
| The map stays empty on an older (EARLY) OS | Its air chain is mapped but doesn’t give a correct number yet | Expected in this release |
| Boot stops with *hit instruction budget* | The boot ran its 2 million instructions without reaching idle | **Run more** (Ctrl+Enter) continues from where it stopped |
| *Go Live replays a bench capture of this OS* | Go Live needs a running capture and a grade file for this OS | Use Simulate instead; its numbers are labelled Simulated |
| Airflow is 0 after Boot | Key-on with the engine stopped: a real car reports 0 too | **Simulate** or **Run point** for running values |
| A CAN request gets no reply | Not every request is served by the sandbox yet | Use Module ID and Calibration ID, which reply on supported images |
| The Virtual ECU page does something unexpected | | See [Virtual ECU troubleshooting](#virtual-ecu-troubleshooting) |
| Panes won’t move | Mode is Novice | Switch to Expert, then drag panes or Pop out |

Found a bug or a confusing screen? Open an issue on the GitHub repository with the OS id, what you clicked and a screenshot. Leave out your VIN and the firmware file.
