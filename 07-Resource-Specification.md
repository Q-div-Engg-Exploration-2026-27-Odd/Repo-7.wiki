
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Component Selection and Calculations</title>

<style>
    body {
        font-family: Arial, sans-serif;
        line-height: 1.6;
        margin: 30px;
        color: #222;
    }

    h1, h2, h3 {
        color: #17365D;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        margin: 15px 0 25px 0;
    }

    th, td {
        border: 1px solid #999;
        padding: 10px;
        text-align: left;
    }

    th {
        background-color: #D9EAF7;
        color: #17365D;
    }

    tr:nth-child(even) {
        background-color: #F5F8FA;
    }

    .note {
        background: #FFF8E5;
        padding: 12px;
        border-left: 4px solid #D9A441;
    }

    .formula {
        background: #F3F3F3;
        padding: 12px;
        margin: 10px 0;
    }
</style>
</head>

<body>

<h1>Component Selection and Calculations</h1>
<h2>Cup Labelling and Beverage Dispensing Machine</h2>

<p>
Updated to match the built machine: one ESP32, two L298N drivers,
five geared DC motors, one pump and a 12 V adapter.
</p>

<h2>1. Project Overview</h2>

<p>
The machine (about 2 ft long, final size to be confirmed) performs
three operations:
</p>

<p><strong>Cup Placement:</strong> The cup is placed on the conveyor
by hand. The conveyor carries the cup towards the labelling station.</p>

<p><strong>Labelling:</strong> An IR sensor detects the approaching cup.
The belt runs on for a short set delay and stops, so the cup sits
between the spin roller and the support roller. A rack-and-pinion
support roller (60 rpm motor) pushes in until the end limit switch
is pressed. The cup spin roller (200 rpm motor) then rotates the cup
while the label feed roller (30 rpm motor) feeds the label from the
roll onto it, and a mini 200 rpm motor winds up the used label
backing. The support roller then retracts to the home limit switch.</p>

<p><strong>Beverage Dispensing:</strong> The conveyor carries the
labelled cup until a second IR sensor stops it under the nozzle.
One R385 pump fills the cup for a set time (5 s by default).
The machine then stops by itself and waits for the next press of
the Start button. An ESP32 controls everything through two L298N
motor drivers and a MOSFET.</p>

<p class="note">
<strong>Note:</strong> All values below are design assumptions used
for preliminary selection. They will be verified against actual
component datasheets and measurements during testing.
</p>

<h2>2. Components Used</h2>

<table>
<thead>
<tr>
<th>Sl. No.</th>
<th>Component</th>
<th>Quantity</th>
<th>Function</th>
</tr>
</thead>
<tbody>
<tr><td>1</td><td>ESP32 DevKit (with extension board)</td><td>1</td><td>Main controller</td></tr>
<tr><td>2</td><td>L298N Motor Driver</td><td>2</td><td>Driver 1: conveyor, and label feed with take-up. Driver 2: cup spin roller and support roller</td></tr>
<tr><td>3</td><td>12 V DC Geared Motor, 100 rpm</td><td>1</td><td>Conveyor drive</td></tr>
<tr><td>4</td><td>12 V DC Geared Motor, 60 rpm</td><td>1</td><td>Support roller, rack and pinion</td></tr>
<tr><td>5</td><td>12 V DC Geared Motor, 30 rpm</td><td>1</td><td>Label feed roller (centre shaft)</td></tr>
<tr><td>6</td><td>12 V DC Geared Motor, 200 rpm</td><td>1</td><td>Cup spin (main) roller</td></tr>
<tr><td>7</td><td>Mini DC Geared Motor, 200 rpm</td><td>1</td><td>Winds up the used label backing (take-up)</td></tr>
<tr><td>8</td><td>R385 12 V DC Mini Water Pump</td><td>1</td><td>Beverage transfer</td></tr>
<tr><td>9</td><td>IRLZ44N Logic-Level MOSFET with 220 ohm and 10 kohm resistors</td><td>1</td><td>Switches the pump from the ESP32</td></tr>
<tr><td>10</td><td>IR Obstacle Sensor</td><td>2</td><td>Cup position at the labelling station and at the nozzle</td></tr>
<tr><td>11</td><td>Limit Switch</td><td>2</td><td>Support roller home and end positions</td></tr>
<tr><td>12</td><td>Push Button</td><td>1</td><td>Start (also stops the machine while it runs)</td></tr>
<tr><td>13</td><td>1N4007 Flyback Diode</td><td>1</td><td>Protects the MOSFET from the pump's switch-off spike. The motor driver boards have their own diodes</td></tr>
<tr><td>14</td><td>Buck Converter, LM2596 Type, 12 V to 5 V, 2 A</td><td>1</td><td>Powers the ESP32 and the IR sensors from the 12 V adapter</td></tr>
<tr><td>15</td><td>12 V DC Adapter</td><td>1</td><td>Only power source: drivers, motors, pump and (through the buck converter) the ESP32</td></tr>
</tbody>
</table>

<h2>3. Load and Torque Calculations</h2>

<h3>3.1 Conveyor Motor (100 rpm)</h3>

<table>
<thead><tr><th>Parameter</th><th>Value</th></tr></thead>
<tbody>
<tr><td>Moving load (cups and belt)</td><td>3 kg</td></tr>
<tr><td>Coefficient of friction (µ)</td><td>0.3</td></tr>
<tr><td>Drive roller radius (r)</td><td>0.025 m</td></tr>
<tr><td>Motor speed</td><td>100 rpm</td></tr>
<tr><td>Efficiency (η)</td><td>70%</td></tr>
<tr><td>Design factor</td><td>2</td></tr>
</tbody>
</table>

<strong>Calculations:</strong>
<ul>
<li>Weight: W = m × g = 3 × 9.81 = 29.43 N</li>
<li>Friction force: F = µ × W = 0.3 × 29.43 = 8.83 N</li>
<li>Torque: T = F × r = 8.83 × 0.025 = 0.221 Nm</li>
<li>Design torque: Td = 0.221 × 2 = 0.442 Nm</li>
<li>Angular speed: ω = 2πN / 60 = 2π × 100 / 60 = 10.47 rad/s</li>
<li>Belt speed: v = ω × r = 10.47 × 0.025 = 0.262 m/s (about 0.22 m/s when the motor gets about 10 V through the L298N)</li>
<li>Power: P = (Td × ω) / η = (0.442 × 10.47) / 0.7 = 6.61 W</li>
<li>Time to travel 0.4 m of belt (cup entry to the labelling station, assumed): 0.4 / 0.262 = about 1.5 s</li>
</ul>

<h3>3.2 Label Feed Roller Motor (30 rpm)</h3>

<table>
<thead><tr><th>Parameter</th><th>Value</th></tr></thead>
<tbody>
<tr><td>Roller contact force</td><td>5 N</td></tr>
<tr><td>Roller radius</td><td>0.02 m</td></tr>
<tr><td>Motor speed</td><td>30 rpm</td></tr>
<tr><td>Efficiency (η)</td><td>70%</td></tr>
<tr><td>Design factor</td><td>2</td></tr>
</tbody>
</table>

<strong>Calculations:</strong>
<ul>
<li>Torque: T = F × r = 5 × 0.02 = 0.1 Nm</li>
<li>Design torque: Td = 0.1 × 2 = 0.2 Nm</li>
<li>Angular speed: ω = 2π × 30 / 60 = 3.14 rad/s</li>
<li>Label feed speed: v = ω × r = 3.14 × 0.02 = 0.063 m/s (63 mm/s)</li>
<li>Power: P = (0.2 × 3.14) / 0.7 = 0.90 W</li>
<li>In the 3 s labelling time the feed moves about 19 cm of label strip.</li>
</ul>

<h3>3.3 Cup Spin Roller Motor (200 rpm)</h3>

<table>
<thead><tr><th>Parameter</th><th>Value</th></tr></thead>
<tbody>
<tr><td>Cup radius (assumed)</td><td>0.035 m</td></tr>
<tr><td>Support roller force on the cup</td><td>5 N</td></tr>
<tr><td>Drag coefficient of the cup (µ)</td><td>0.3</td></tr>
<tr><td>Spin roller radius</td><td>0.02 m</td></tr>
<tr><td>Motor speed</td><td>200 rpm</td></tr>
<tr><td>Efficiency (η)</td><td>70%</td></tr>
<tr><td>Design factor</td><td>2</td></tr>
</tbody>
</table>

<strong>Calculations:</strong>
<ul>
<li>Drag force the roller must overcome: F = µ × N = 0.3 × 5 = 1.5 N</li>
<li>Torque: T = F × r = 1.5 × 0.02 = 0.03 Nm</li>
<li>Design torque: Td = 0.03 × 2 = 0.06 Nm</li>
<li>Angular speed: ω = 2π × 200 / 60 = 20.9 rad/s</li>
<li>Roller surface speed: v = 20.9 × 0.02 = 0.419 m/s</li>
<li>Cup spin speed: v / R(cup) = 0.419 / 0.035 = 12.0 rad/s, about 114 rpm</li>
<li>Power: P = (0.06 × 20.9) / 0.7 = 1.80 W</li>
</ul>

<p>In the 3 s labelling time the cup turns about 5.7 times,
which is more than the one turn needed to wrap a label.</p>

<h3>3.4 Support Roller Motor (60 rpm, Rack and Pinion)</h3>

<table>
<thead><tr><th>Parameter</th><th>Value</th></tr></thead>
<tbody>
<tr><td>Contact force on the cup</td><td>5 N</td></tr>
<tr><td>Sliding friction of the rack (assumed)</td><td>3 N</td></tr>
<tr><td>Pinion pitch radius (assumed)</td><td>0.01 m</td></tr>
<tr><td>Rack travel (assumed)</td><td>0.04 m</td></tr>
<tr><td>Motor speed</td><td>60 rpm</td></tr>
<tr><td>Efficiency (η)</td><td>70%</td></tr>
<tr><td>Design factor</td><td>2</td></tr>
</tbody>
</table>

<strong>Calculations:</strong>
<ul>
<li>Force at the rack: F = 5 + 3 = 8 N</li>
<li>Torque: T = F × r = 8 × 0.01 = 0.08 Nm</li>
<li>Design torque: Td = 0.08 × 2 = 0.16 Nm</li>
<li>Angular speed: ω = 2π × 60 / 60 = 6.28 rad/s</li>
<li>Rack speed: v = 6.28 × 0.01 = 0.063 m/s (63 mm/s)</li>
<li>Travel time: 0.04 / 0.063 = about 0.6 s each way</li>
<li>Power: P = (0.16 × 6.28) / 0.7 = 1.44 W</li>
</ul>

<p>The L298N reverses the motor, so the rack moves forward and back
without a relay. Limit switches stop it at both ends.</p>

<h3>3.5 Used-Label Take-Up Motor (Mini, 200 rpm)</h3>

<table>
<thead><tr><th>Parameter</th><th>Value</th></tr></thead>
<tbody>
<tr><td>Backing paper tension (assumed)</td><td>1 N</td></tr>
<tr><td>Take-up core radius (assumed)</td><td>0.015 m</td></tr>
<tr><td>Motor speed</td><td>200 rpm</td></tr>
<tr><td>Efficiency (η)</td><td>70%</td></tr>
<tr><td>Design factor</td><td>2</td></tr>
</tbody>
</table>

<strong>Calculations:</strong>
<ul>
<li>Torque: T = 1 × 0.015 = 0.015 Nm</li>
<li>Design torque: Td = 0.015 × 2 = 0.03 Nm</li>
<li>Angular speed: ω = 2π × 200 / 60 = 20.9 rad/s</li>
<li>Surface speed: v = 20.9 × 0.015 = 0.314 m/s</li>
<li>Power: P = (0.03 × 20.9) / 0.7 = 0.90 W</li>
</ul>

<p>The take-up surface speed (0.314 m/s) is about 5 times the
label feed speed (0.063 m/s). The spool therefore needs a friction
slip (for example a loose rubber band drive) so that it keeps the
backing tight without tearing it. This motor shares the label feed
channel on the L298N and runs at the same time.</p>

<h3>3.6 Beverage Pump (R385)</h3>

<table>
<thead><tr><th>Parameter</th><th>Value</th></tr></thead>
<tbody>
<tr><td>Flow rate (Q)</td><td>1 L/min = 1.667 × 10⁻⁵ m³/s</td></tr>
<tr><td>Delivery head (H)</td><td>2 m</td></tr>
<tr><td>Pump efficiency</td><td>About 20%</td></tr>
</tbody>
</table>

<p>The real flow of the pump must be measured by timing it into
a measuring cup. Then the fill time is set to V / Q so the quantity
never exceeds the 250 mL limit.</p>

<h2>4. Motor Selection</h2>

<table>
<thead>
<tr>
<th>Parameter</th>
<th>Conveyor</th>
<th>Label Feed</th>
<th>Cup Spin</th>
<th>Support Roller</th>
<th>Take-Up</th>
</tr>
</thead>
<tbody>
<tr><td>Voltage</td><td>12 V DC</td><td>12 V DC</td><td>12 V DC</td><td>12 V DC</td><td>12 V DC</td></tr>
<tr><td>Speed</td><td>100 rpm</td><td>30 rpm</td><td>200 rpm</td><td>60 rpm</td><td>200 rpm (mini)</td></tr>
<tr><td>Calculated design torque</td><td>0.442 Nm</td><td>0.2 Nm</td><td>0.06 Nm</td><td>0.16 Nm</td><td>0.03 Nm</td></tr>
<tr><td>Selected torque</td><td>≥ 0.5 Nm</td><td>≥ 0.25 Nm</td><td>≥ 0.1 Nm</td><td>≥ 0.25 Nm</td><td>≥ 0.05 Nm</td></tr>
<tr><td>Calculated power</td><td>6.61 W</td><td>0.90 W</td><td>1.80 W</td><td>1.44 W</td><td>0.90 W</td></tr>
<tr><td>Selected motor power</td><td>10 W</td><td>5–10 W</td><td>3–6 W</td><td>3–6 W</td><td>1–3 W</td></tr>
<tr><td>Type</td><td>Geared DC</td><td>Geared DC</td><td>Geared DC</td><td>Geared DC</td><td>Mini Geared DC</td></tr>
</tbody>
</table>

<p>Geared DC motors are chosen because the machine needs low
speed and high torque. The selected motors are larger than the
calculated values to cover starting load and friction. The L298N
drops about 2 V, so the motors actually run on about 10 V and
turn about 17% slower than their 12 V rating.</p>

<h2>5. Power Requirement</h2>

<table>
<thead>
<tr>
<th>Component</th>
<th>Quantity</th>
<th>Voltage</th>
<th>Current (Each)</th>
<th>Power</th>
</tr>
</thead>
<tbody>
<tr><td>Conveyor motor (100 rpm)</td><td>1</td><td>12 V</td><td>0.8 A</td><td>9.6 W</td></tr>
<tr><td>Label feed motor (30 rpm)</td><td>1</td><td>12 V</td><td>0.6 A</td><td>7.2 W</td></tr>
<tr><td>Cup spin motor (200 rpm)</td><td>1</td><td>12 V</td><td>0.4 A</td><td>4.8 W</td></tr>
<tr><td>Support roller motor (60 rpm)</td><td>1</td><td>12 V</td><td>0.4 A</td><td>4.8 W</td></tr>
<tr><td>Take-up motor (mini, 200 rpm)</td><td>1</td><td>12 V</td><td>0.2 A</td><td>2.4 W</td></tr>
<tr><td>R385 pump</td><td>1</td><td>12 V</td><td>0.5 A</td><td>6.0 W</td></tr>
<tr><td>ESP32 and 2 IR sensors</td><td>1 set</td><td>5 V</td><td>0.35 A</td><td>1.75 W</td></tr>
<tr><th>Total</th><th></th><th></th><th></th><th>36.55 W</th></tr>
</tbody>
</table>

<ul>
<li>Pauses between movements (5 × 0.3 s) and the drip wait (0.5 s) add 2 s, so one cup takes about 14.7 s.</li>
<li>Average 12 V motor current while running: 9.38 / 14.7 = 0.64 A. Peak: 1.2 A during labelling. The buck converter adds a steady 0.17 A.</li>
<li>Energy per cup: 9.38 × 12 = 113 J, about 0.031 Wh.</li>
<li>Capacity: 3600 / 14.7 = about 245 cups per hour, far above the 20 cups per hour limit. The limit is set by how fast cups are placed by hand.</li>
</ul>

<p>The belt travel times (1.5 s each) assume 0.4 m of belt between
the stations at 0.262 m/s, and will be replaced with measured times.</p>

<h2>6. Adapter Selection</h2>

<h3>12 V Adapter (Selected)</h3>

<table>
<thead><tr><th>Parameter</th><th>Specification</th></tr></thead>
<tbody>
<tr><td>Type</td><td>Regulated SMPS</td></tr>
<tr><td>Input</td><td>230 V AC, 50 Hz</td></tr>
<tr><td>Output</td><td>12 V DC, 5 A (60 W) or higher</td></tr>
<tr><td>Protection</td><td>Overload, short-circuit, over-voltage</td></tr>
</tbody>
</table>

<p>The 5 A rating is above the 3.84 A requirement and covers
the starting surges of the motors and pump. In the real sequence
the highest load at one time is only about 1.4 A (1.2 A of motors
plus 0.17 A for the buck converter), so a smaller adapter (3 A or
more) can also run the machine, but 5 A leaves the margin.
Check the rating printed on the adapter that is actually used.</p>

<h3>Buck Converter for the Control Electronics</h3>

<p>The ESP32 and IR sensors draw about 0.35 A at 5 V.
An LM2596-type buck converter (12 V in, 5 V out, rated 2 A)
is fed from the 12 V adapter and powers the ESP32 through its
VIN pin, and the IR sensors run from the ESP32 3.3 V pin.
Set the converter output to 5 V before connecting the ESP32.
The grounds of the adapter, the buck converter, both L298Ns
and the MOSFET are joined together. Do not connect the USB
cable and the buck converter to the ESP32 at the same time.</p>

<h2>7. Final Selection Summary</h2>

<table>
<thead>
<tr>
<th>Sl. No.</th>
<th>Item</th>
<th>Selected Specification</th>
<th>Quantity</th>
</tr>
</thead>
<tbody>
<tr><td>1</td><td>Conveyor motor</td><td>12 V DC geared, 100 rpm, 10 W, ≥ 0.5 Nm</td><td>1</td></tr>
<tr><td>2</td><td>Label feed roller motor</td><td>12 V DC geared, 30 rpm, 5–10 W, ≥ 0.25 Nm</td><td>1</td></tr>
<tr><td>3</td><td>Cup spin roller motor</td><td>12 V DC geared, 200 rpm, 3–6 W, ≥ 0.1 Nm</td><td>1</td></tr>
<tr><td>4</td><td>Support roller motor</td><td>12 V DC geared, 60 rpm, 3–6 W, ≥ 0.25 Nm, rack and pinion</td><td>1</td></tr>
<tr><td>5</td><td>Take-up motor</td><td>Mini DC geared, 200 rpm, 1–3 W, ≥ 0.05 Nm</td><td>1</td></tr>
<tr><td>6</td><td>Beverage pump</td><td>R385, 12 V DC, about 0.5 A, 6 W</td><td>1</td></tr>
<tr><td>7</td><td>Motor driver</td><td>L298N dual H-bridge</td><td>2</td></tr>
<tr><td>8</td><td>Pump switch</td><td>IRLZ44N MOSFET, with 220 ohm and 10 kohm resistors and a 1N4007 diode</td><td>1</td></tr>
<tr><td>9</td><td>Controller</td><td>ESP32 DevKit</td><td>1</td></tr>
<tr><td>10</td><td>Sensors</td><td>IR obstacle sensor (2), limit switch (2), Start push button (1)</td><td>5</td></tr>
<tr><td>11</td><td>Buck converter</td><td>LM2596 type, 12 V to 5 V, 2 A</td><td>1</td></tr>
<tr><td>12</td><td>Adapter</td><td>12 V, 5 A regulated SMPS</td><td>1</td></tr>
</tbody>
</table>

<h2>8. Safety and Design Notes</h2>

<ul>
<li>Never power motors or the pump directly from ESP32 pins. The ESP32 pins give only a few milliamps, so every load goes through an L298N channel or the MOSFET.</li>
<li>Connect the grounds of the ESP32, the buck converter, both drivers, the MOSFET and the 12 V adapter together.</li>
<li>Use a flyback diode (1N4007) across the pump. The L298N boards have their own diodes for the motors.</li>
<li>The L298N drops about 2 V, so the motors get about 10 V and run a little slower.</li>
<li>Use a fuse on the 12 V line.</li>
<li>Keep the take-up spool on a friction slip so it cannot tear the label backing.</li>
<li>The code limits the time of every movement. If a sensor or limit switch does not respond, the machine stops and reports a fault, so a motor never runs on against its end stop.</li>
<li>Use food-grade pump tubing for beverages, and keep the electronics shielded from spills.</li>
<li>Enclose the 230 V AC adapter section properly.</li>
</ul>

<h2>9. Conclusion</h2>

<p>
Five geared DC motors are selected for the moving parts: a
100 rpm conveyor, a 30 rpm label feed roller, a 200 rpm cup spin
roller, a 60 rpm rack-and-pinion support roller and a mini 200 rpm
take-up motor. Each was sized from the calculated design torque
with a design factor of 2.
</p>

<p>
One R385 pump handles dispensing, with the fill time set from
the measured flow so the cup never overflows. Two L298N drivers
and a MOSFET, controlled by an ESP32, drive everything.
The total installed load is 36.55 W, the highest load at one time
is about 16 W, and a 12 V, 5 A SMPS gives a comfortable margin,
with a 12 V to 5 V buck converter for the control electronics.
One cup takes about 15 s, well inside the 20 cups per hour limit.
These are preliminary values and will be verified with the actual
components during testing.
</p>

</body>
</html>
