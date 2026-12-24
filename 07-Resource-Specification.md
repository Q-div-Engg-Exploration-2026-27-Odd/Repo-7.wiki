Component Selection and Calculations: Cup Labelling and Beverage Dispensing Machine
Updated to match the built machine: one ESP32, two L298N drivers, five geared DC motors, one pump and a 12 V adapter.
1. Project Overview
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
<!--StartFragment--><h2 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="10df04f99fc03afc5919556071a3f274" data-pm-slice="1 1 []">3. Load and Torque Calculations</h2><h3>3.1 Conveyor Motor (100 rpm)</h3>
Parameter | Value
-- | --
Moving load (cups and belt) | 3 kg
Coefficient of friction (µ) | 0.3
Drive roller radius (r) | 0.025 m
Motor speed | 100 rpm
Efficiency (η) | 70%
Design factor | 2

<p>Calculations:</p><ul><li>Force at the rack: F = 5 + 3 = 8 N</li><li>Torque: T = F × r = 8 × 0.01 = 0.08 Nm</li><li>Design torque: Td = 0.08 × 2 = 0.16 Nm</li><li>Angular speed: ω = 2π × 60 / 60 = 6.28 rad/s</li><li>Rack speed: v = 6.28 × 0.01 = 0.063 m/s (63 mm/s)</li><li>Travel time: 0.04 / 0.063 = about 0.6 s each way</li><li>Power: P = (0.16 × 6.28) / 0.7 = 1.44 W</li></ul><p>The L298N reverses the motor, so the rack moves forward and back without a relay. Limit switches stop it at both ends.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3 data-lfile-copied-in="52dd9c8c" data-lfile-drawn-in="52dd9c8c" data-lfile-clip="f53bb4d9f59b8f4eb168b8731bcb255f" data-pm-slice="1 1 []">3.5 Used-Label Take-Up Motor (mini, 200 rpm)</h3>
Parameter | Value
-- | --
Backing paper tension (assumed) | 1 N
Take-up core radius (assumed) | 0.015 m
Motor speed | 200 rpm
Efficiency (η) | 70%
Design factor | 2

<h2>8. Safety and Design Notes</h2><ul><li>Never power motors or the pump directly from ESP32 pins. The ESP32 pins give only a few milliamps, so every load goes through an L298N channel or the MOSFET.</li><li>Connect the grounds of the ESP32, the buck converter, both drivers, the MOSFET and the 12 V adapter together.</li><li>Use a flyback diode (1N4007) across the pump. The L298N boards have their own diodes for the motors.</li><li>The L298N drops about 2 V, so the motors get about 10 V and run a little slower.</li><li>Use a fuse on the 12 V line.</li><li>Keep the take-up spool on a friction slip so it cannot tear the label backing.</li><li>The code limits the time of every movement. If a sensor or limit switch does not respond, the machine stops and reports a fault, so a motor never runs on against its end stop.</li><li>Use food-grade pump tubing for beverages, and keep the electronics shielded from spills.</li><li>Enclose the 230 V AC adapter section properly.</li></ul><h2>9. Conclusion</h2><p>Five geared DC motors are selected for the moving parts: a 100 rpm conveyor, a 30 rpm label feed roller, a 200 rpm cup spin roller, a 60 rpm rack-and-pinion support roller and a mini 200 rpm take-up motor. Each was sized from the calculated design torque with a design factor of 2. One R385 pump handles dispensing, with the fill time set from the measured flow so the cup never overflows. Two L298N drivers and a MOSFET, controlled by an ESP32, drive everything. The total installed load is 36.55 W, the highest load at one time is about 16 W, and a 12 V, 5 A SMPS gives a comfortable margin, with a 12 V to 5 V buck converter for the control electronics. One cup takes about 15 s, well inside the 20 cups per hour limit. These are preliminary values and will be verified with the actual components during testing.</p><!--EndFragment-->
</body>
</html>