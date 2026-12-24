Component Selection and Calculations: Cup Labelling and Beverage Dispensing Machine
Updated to match the built machine: one ESP32, two L298N drivers, five geared DC motors, one pump and a 12 V adapter.

**1. Project Overview**

The machine (about 2 ft long, final size to be confirmed) performs three operations:
Cup Placement: The cup is placed on the conveyor by hand. The conveyor carries the cup towards the labelling station.
Labelling: An IR sensor detects the approaching cup. The belt runs on for a short set delay and stops, so the cup sits between the spin roller and the support roller. A rack-and-pinion support roller (60 rpm motor) pushes in until the end limit switch is pressed. The cup spin roller (200 rpm motor) then rotates the cup while the label feed roller (30 rpm motor) feeds the label from the roll onto it, and a mini 200 rpm motor winds up the used label backing. The support roller then retracts to the home limit switch.
Beverage Dispensing: The conveyor carries the labelled cup until a second IR sensor stops it under the nozzle. One R385 pump fills the cup for a set time (5 s by default). The machine then stops by itself and waits for the next press of the Start button. An ESP32 controls everything through two L298N motor drivers and a MOSFET.
Note: All values below are design assumptions used for preliminary selection. They will be verified against actual component datasheets and measurements during testing.
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="8c73bda4d8811525f467fd77fd3a3529" data-pm-slice="1 4 []">2. Components Used</h2>
Sl. No. | Component | Qty | Function
-- | -- | -- | --
1 | ESP32 DevKit (with extension board) | 1 | Main controller
2 | L298N motor driver | 2 | Driver 1: conveyor, and label feed with take-up. Driver 2: cup spin roller and support roller
3 | 12 V DC geared motor, 100 rpm | 1 | Conveyor drive
4 | 12 V DC geared motor, 60 rpm | 1 | Support roller, rack and pinion
5 | 12 V DC geared motor, 30 rpm | 1 | Label feed roller (centre shaft)
6 | 12 V DC geared motor, 200 rpm | 1 | Cup spin (main) roller
7 | Mini DC geared motor, 200 rpm | 1 | Winds up the used label backing (take-up)
8 | R385 12 V DC mini water pump | 1 | Beverage transfer
9 | IRLZ44N logic-level MOSFET with 220 ohm and 10 kohm resistors | 1 | Switches the pump from the ESP32
10 | IR obstacle sensor | 2 | Cup position at the labelling station and at the nozzle
11 | Limit switch | 2 | Support roller home and end positions
12 | Push button | 1 | Start (also stops the machine while it runs)
13 | 1N4007 flyback diode | 1 | Protects the MOSFET from the pump’s switch-off spike. The motor driver boards have their own diodes
14 | Buck converter, LM2596 type, 12 V to 5 V, 2 A | 1 | Powers the ESP32 and the IR sensors from the 12 V adapter
15 | 12 V DC adapter | 1 | Only power source: drivers, motors, pump and (through the buck converter) the ESP32

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="10df04f99fc03afc5919556071a3f274" data-pm-slice="1 1 []">
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="9eae0301f8437c879934cffc4813eaa2" data-pm-slice="1 3 []">3. Load and Torque Calculations</h2><h3>3.1 Conveyor Motor (100 rpm)</h3>
Parameter | Value
-- | --
Moving load (cups and belt) | 3 kg
Coefficient of friction (µ) | 0.3
Drive roller radius (r) | 0.025 m
Motor speed | 100 rpm
Efficiency (η) | 70%
Design factor | 2

<p>Calculations:</p><ul><li>Weight: W = m × g = 3 × 9.81 = 29.43 N</li><li>Friction force: F = µ × W = 0.3 × 29.43 = 8.83 N</li><li>Torque: T = F × r = 8.83 × 0.025 = 0.221 Nm</li><li>Design torque: Td = 0.221 × 2 = 0.442 Nm</li><li>Angular speed: ω = 2πN / 60 = 2π × 100 / 60 = 10.47 rad/s</li><li>Belt speed: v = ω × r = 10.47 × 0.025 = 0.262 m/s (about 0.22 m/s when the motor gets about 10 V through the L298N)</li><li>Power: P = (Td × ω) / η = (0.442 × 10.47) / 0.7 = 6.61 W</li><li>Time to travel 0.4 m of belt (cup entry to the labelling station, assumed): 0.4 / 0.262 = about 1.5 s</li></ul><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="7cea7b797c6d379379f713197c59867d" data-pm-slice="1 3 []">3.2 Label Feed Roller Motor (30 rpm)</h3>
Parameter | Value
-- | --
Roller contact force | 5 N
Roller radius | 0.02 m
Motor speed | 30 rpm
Efficiency (η) | 70%
Design factor | 2

<p>Calculations:</p><ul><li>Torque: T = F × r = 5 × 0.02 = 0.1 Nm</li><li>Design torque: Td = 0.1 × 2 = 0.2 Nm</li><li>Angular speed: ω = 2π × 30 / 60 = 3.14 rad/s</li><li>Label feed speed: v = ω × r = 3.14 × 0.02 = 0.063 m/s (63 mm/s)</li><li>Power: P = (0.2 × 3.14) / 0.7 = 0.90 W</li><li>In the 3 s labelling time the feed moves about 19 cm of label strip.</li></ul><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="baafb2189e498ca21dce149b45f17f36" data-pm-slice="1 1 []">3.3 Cup Spin Roller Motor (200 rpm)</h3>
Parameter | Value
-- | --
Cup radius (assumed) | 0.035 m
Support roller force on the cup (N) | 5 N
Drag coefficient of the cup (µ) | 0.3
Spin roller radius | 0.02 m
Motor speed | 200 rpm
Efficiency (η) | 70%
Design factor | 2

<p>Calculations:</p><ul><li>Drag force the roller must overcome: F = µ × N = 0.3 × 5 = 1.5 N</li><li>Torque: T = F × r = 1.5 × 0.02 = 0.03 Nm</li><li>Design torque: Td = 0.03 × 2 = 0.06 Nm</li><li>Angular speed: ω = 2π × 200 / 60 = 20.9 rad/s</li><li>Roller surface speed: v = 20.9 × 0.02 = 0.419 m/s</li><li>Cup spin speed: v / R(cup) = 0.419 / 0.035 = 12.0 rad/s, about 114 rpm</li><li>Power: P = (0.06 × 20.9) / 0.7 = 1.80 W</li></ul><p>In the 3 s labelling time the cup turns about 5.7 times, which is more than the one turn needed to wrap a label.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="a2c0dc20ed304ca1dcf32c44500c2d4d" data-pm-slice="1 1 []">3.4 Support Roller Motor (60 rpm, rack and pinion)</h3>
Parameter | Value
-- | --
Contact force on the cup | 5 N
Sliding friction of the rack (assumed) | 3 N
Pinion pitch radius (assumed) | 0.01 m
Rack travel (assumed) | 0.04 m
Motor speed | 60 rpm
Efficiency (η) | 70%
Design factor | 2

<p>Calculations:</p><ul><li>Force at the rack: F = 5 + 3 = 8 N</li><li>Torque: T = F × r = 8 × 0.01 = 0.08 Nm</li><li>Design torque: Td = 0.08 × 2 = 0.16 Nm</li><li>Angular speed: ω = 2π × 60 / 60 = 6.28 rad/s</li><li>Rack speed: v = 6.28 × 0.01 = 0.063 m/s (63 mm/s)</li><li>Travel time: 0.04 / 0.063 = about 0.6 s each way</li><li>Power: P = (0.16 × 6.28) / 0.7 = 1.44 W</li></ul><p>The L298N reverses the motor, so the rack moves forward and back without a relay. Limit switches stop it at both ends.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="adb55675ac10c6a4e394b3688dbfd4ee" data-pm-slice="1 1 []">3.5 Used-Label Take-Up Motor (mini, 200 rpm)</h3>
Parameter | Value
-- | --
Backing paper tension (assumed) | 1 N
Take-up core radius (assumed) | 0.015 m
Motor speed | 200 rpm
Efficiency (η) | 70%
Design factor | 2

<p>Calculations:</p><ul><li>Torque: T = 1 × 0.015 = 0.015 Nm</li><li>Design torque: Td = 0.015 × 2 = 0.03 Nm</li><li>Angular speed: ω = 2π × 200 / 60 = 20.9 rad/s</li><li>Surface speed: v = 20.9 × 0.015 = 0.314 m/s</li><li>Power: P = (0.03 × 20.9) / 0.7 = 0.90 W</li></ul><p>The take-up surface speed (0.314 m/s) is about 5 times the label feed speed (0.063 m/s). The spool therefore needs a friction slip (for example a loose rubber band drive) so that it keeps the backing tight without tearing it. This motor shares the label feed channel on the L298N and runs at the same time.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="f41bc014c7b5938d7d621315aca7c32a" data-pm-slice="1 1 []">3.6 Beverage Pump (R385)</h3>
Parameter | Value
-- | --
Flow rate (Q) | 1 L/min = 1.667 × 10⁻⁵ m³/s
Delivery head (H) | 2 m
Pump efficiency | about 20%

<p>The real flow of the pump must be measured by timing it into a measuring cup. Then the fill time is set to V / Q so the quantity never exceeds the 250 mL limit.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="0bcc1a973aac72027f178f8ccf2922f4" data-pm-slice="1 1 []">4. Motor Selection</h2>
Parameter | Conveyor | Label feed | Cup spin | Support roller | Take-up
-- | -- | -- | -- | -- | --
Voltage | 12 V DC | 12 V DC | 12 V DC | 12 V DC | 12 V DC
Speed | 100 rpm | 30 rpm | 200 rpm | 60 rpm | 200 rpm (mini)
Calculated design torque | 0.442 Nm | 0.2 Nm | 0.06 Nm | 0.16 Nm | 0.03 Nm
Selected torque | ≥ 0.5 Nm | ≥ 0.25 Nm | ≥ 0.1 Nm | ≥ 0.25 Nm | ≥ 0.05 Nm
Calculated power | 6.61 W | 0.90 W | 1.80 W | 1.44 W | 0.90 W
Selected motor power | 10 W | 5–10 W | 3–6 W | 3–6 W | 1–3 W
Type | Geared DC | Geared DC | Geared DC | Geared DC | Mini geared DC

<p>Geared DC motors are chosen because the machine needs low speed and high torque. The selected motors are larger than the calculated values to cover starting load and friction. The L298N drops about 2 V, so the motors actually run on about 10 V and turn about 17% slower than their 12 V rating.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="5ff8d93b6582f3cabf18d010a6a24175" data-pm-slice="1 1 []">5. Power Requirement</h2>
Component | Qty | Voltage | Current (each) | Power
-- | -- | -- | -- | --
Conveyor motor (100 rpm) | 1 | 12 V | 0.8 A | 9.6 W
Label feed motor (30 rpm) | 1 | 12 V | 0.6 A | 7.2 W
Cup spin motor (200 rpm) | 1 | 12 V | 0.4 A | 4.8 W
Support roller motor (60 rpm) | 1 | 12 V | 0.4 A | 4.8 W
Take-up motor (mini, 200 rpm) | 1 | 12 V | 0.2 A | 2.4 W
R385 pump | 1 | 12 V | 0.5 A | 6.0 W
ESP32 and 2 IR sensors | 1 set | 5 V | 0.35 A | 1.75 W
Total |   |   |   | 36.55 W

<ul><li>Pauses between movements (5 × 0.3 s) and the drip wait (0.5 s) add 2 s, so one cup takes about 14.7 s.</li><li>Average 12 V motor current while running: 9.38 / 14.7 = 0.64 A. Peak: 1.2 A during labelling. The buck converter adds a steady 0.17 A.</li><li>Energy per cup: 9.38 × 12 = 113 J, about 0.031 Wh.</li><li>Capacity: 3600 / 14.7 = about 245 cups per hour, far above the 20 cups per hour limit. The limit is set by how fast cups are placed by hand.</li></ul><p>The belt travel times (1.5 s each) assume 0.4 m of belt between the stations at 0.262 m/s, and will be replaced with measured times.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="a752c3450d34d8efff19ae94d67cc425" data-pm-slice="1 1 []">6. Adapter Selection</h2><p><strong>12 V adapter (selected)</strong></p>
Parameter | Specification
-- | --
Type | Regulated SMPS
Input | 230 V AC, 50 Hz
Output | 12 V DC, 5 A (60 W) or higher
Protection | Overload, short-circuit, over-voltage

<p>The 5 A rating is above the 3.84 A requirement and covers the starting surges of the motors and pump. In the real sequence the highest load at one time is only about 1.4 A (1.2 A of motors plus 0.17 A for the buck converter), so a smaller adapter (3 A or more) can also run the machine, but 5 A leaves the margin. Check the rating printed on the adapter that is actually used.</p><p><strong>Buck converter for the control electronics</strong></p><p>The ESP32 and IR sensors draw about 0.35 A at 5 V. An LM2596-type buck converter (12 V in, 5 V out, rated 2 A) is fed from the 12 V adapter and powers the ESP32 through its VIN pin, and the IR sensors run from the ESP32 3.3 V pin. Set the converter output to 5 V before connecting the ESP32. The grounds of the adapter, the buck converter, both L298Ns and the MOSFET are joined together. Do not connect the USB cable and the buck converter to the ESP32 at the same time.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="8262de07bc7354b47a459e65d90b6493" data-pm-slice="1 4 []">7. Final Selection Summary</h2>
Sl. No. | Item | Selected Specification | Qty
-- | -- | -- | --
1 | Conveyor motor | 12 V DC geared, 100 rpm, 10 W, ≥ 0.5 Nm | 1
2 | Label feed roller motor | 12 V DC geared, 30 rpm, 5–10 W, ≥ 0.25 Nm | 1
3 | Cup spin roller motor | 12 V DC geared, 200 rpm, 3–6 W, ≥ 0.1 Nm | 1
4 | Support roller motor | 12 V DC geared, 60 rpm, 3–6 W, ≥ 0.25 Nm, rack and pinion | 1
5 | Take-up motor | Mini DC geared, 200 rpm, 1–3 W, ≥ 0.05 Nm | 1
6 | Beverage pump | R385, 12 V DC, about 0.5 A, 6 W | 1
7 | Motor driver | L298N dual H-bridge | 2
8 | Pump switch | IRLZ44N MOSFET, with 220 ohm and 10 kohm resistors and a 1N4007 diode | 1
9 | Controller | ESP32 DevKit | 1
10 | Sensors | IR obstacle sensor (2), limit switch (2), Start push button (1) | 5
11 | Buck converter | LM2596 type, 12 V to 5 V, 2 A | 1
12 | Adapter | 12 V, 5 A regulated SMPS | 1

<!--EndFragment-->
</body>
</html>
8. Safety and Design Notes
• Never power motors or the pump directly from ESP32 pins. The ESP32 pins give only a few milliamps, so every load goes through an L298N channel or the MOSFET.
• Connect the grounds of the ESP32, the buck converter, both drivers, the MOSFET and the 12 V adapter together.
• Use a flyback diode (1N4007) across the pump. The L298N boards have their own diodes for the motors.
• The L298N drops about 2 V, so the motors get about 10 V and run a little slower.
• Use a fuse on the 12 V line.
• Keep the take-up spool on a friction slip so it cannot tear the label backing.
• The code limits the time of every movement. If a sensor or limit switch does not respond, the machine stops and reports a fault, so a motor never runs on against its end stop.
• Use food-grade pump tubing for beverages, and keep the electronics shielded from spills.
• Enclose the 230 V AC adapter section properly.
9. Conclusion
Five geared DC motors are selected for the moving parts: a 100 rpm conveyor, a 30 rpm label feed roller, a 200 rpm cup spin roller, a 60 rpm rack-and-pinion support roller and a mini 200 rpm take-up motor. Each was sized from the calculated design torque with a design factor of 2. One R385 pump handles dispensing, with the fill time set from the measured flow so the cup never overflows. Two L298N drivers and a MOSFET, controlled by an ESP32, drive everything. The total installed load is 36.55 W, the highest load at one time is about 16 W, and a 12 V, 5 A SMPS gives a comfortable margin, with a 12 V to 5 V buck converter for the control electronics. One cup takes about 15 s, well inside the 20 cups per hour limit. These are preliminary values and will be verified with the actual components during testing.
