
<h1>Cup Labelling and Beverage Dispensing Machine</h1>
<p class="sub">Design process, sections 3.1 to 3.7. Updated to match the working prototype.</p>

<nav aria-label="Sections">
<ul>
<li><a href="#s31">3.1 Question and answer</a></li>
<li><a href="#s32">3.2 Basic survey and requirement</a></li>
<li><a href="#s33">3.3 Client objectives</a></li>
<li><a href="#s34">3.4 Constraints</a></li>
<li><a href="#s35">3.5 Functions</a></li>
<li><a href="#s36">3.6 Working of the machine</a></li>
<li><a href="#s37">3.7 Components and control</a></li>
</ul>
</nav>

<p class="note">Rows marked with an orange bar in 3.1 were changed to describe the machine as it was built: one beverage and one pump, a cup spin roller in place of the rotary mechanism, and a single Start button.</p>

<!-- 3.1 -->
<h2 id="s31">3.1 Question and Answer</h2>
<div class="tablewrap">
<table>
<thead><tr><th class="c">Sl. No.</th><th>Questions</th><th>Answers</th><th class="c">Objective</th><th class="c">Function</th><th class="c">Constraint</th></tr></thead>
<tbody>
<tr class="rev"><td class="c">1</td><td>What is the main goal of the machine?</td><td>To label the cups and dispense the beverage.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr><td class="c">2</td><td>What is the function of the conveyor belt?</td><td>To move cups from one station to another.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr><td class="c">3</td><td>What is the maximum budget for building the machine?</td><td>The machine should be built within Rs. 5000.</td><td></td><td></td><td class="tick">✓</td></tr>
<tr><td class="c">4</td><td>What is the main purpose of automation in this project?</td><td>To reduce manual effort and improve serving efficiency.</td><td class="tick">✓</td><td></td><td></td></tr>
<tr class="rev"><td class="c">5</td><td>What should the machine do when the user starts it?</td><td>The user presses the Start button once. The machine then runs the whole cycle by itself: it finds the cup, labels it, carries it to the dispensing nozzle, fills it and stops.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr class="rev"><td class="c">6</td><td>What is the maximum quantity of beverage to be dispensed?</td><td>The quantity must not exceed the 250 mL limit of the cup capacity. The fill is timed (5 s by default) and the time can be adjusted so the volume stays within the limit.</td><td></td><td></td><td class="tick">✓</td></tr>
<tr><td class="c">7</td><td>How much time should it take to complete the process?</td><td>The machine should reduce the time needed to serve a cup of coke.</td><td class="tick">✓</td><td></td><td></td></tr>
<tr><td class="c">8</td><td>What is the function of the labelling mechanism?</td><td>It should label the cups with the brand name and logo.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr class="rev"><td class="c">9</td><td>Can the machine dispense more than one beverage into the same cup at once?</td><td>No. The machine has a single pump and dispenses one beverage per cup.</td><td></td><td></td><td class="tick">✓</td></tr>
<tr><td class="c">10</td><td>How can we reduce the time required to serve a beverage?</td><td>By optimizing the movement of cups and the dispensing process.</td><td class="tick">✓</td><td></td><td></td></tr>
<tr class="rev"><td class="c">11</td><td>What is the function of the cup spin roller?</td><td>To rotate the cup against the label so the label wraps around it evenly.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr><td class="c">12</td><td>What is the maximum size of the machine?</td><td>The machine must fit within the available space.</td><td></td><td></td><td class="tick">✓</td></tr>
<tr><td class="c">13</td><td>What is the main objective of the machine regarding liquid wastage?</td><td>The machine should minimize liquid wastage.</td><td class="tick">✓</td><td></td><td></td></tr>
<tr class="rev"><td class="c">14</td><td>What is the function of the cup detection sensors?</td><td>To detect the presence and position of a cup. Two IR sensors are used: one at the labelling station and one at the dispensing nozzle.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr><td class="c">15</td><td>What is the maximum number of cups the machine should process per hour?</td><td>The machine should process a maximum of 20 cups per hour under normal operating conditions.</td><td></td><td></td><td class="tick">✓</td></tr>
<tr><td class="c">16</td><td>What should the machine improve in the labelling process?</td><td>The machine should improve labelling accuracy.</td><td class="tick">✓</td><td></td><td></td></tr>
<tr class="rev"><td class="c">17</td><td>What is the function of the cup positioning mechanism?</td><td>A rack-and-pinion support roller pushes the cup against the spin roller, so the cup sits correctly for labelling.</td><td></td><td class="tick">✓</td><td></td></tr>
<tr><td class="c">18</td><td>What safety condition must the machine satisfy?</td><td>Electrical components must be protected from contact with spilled liquids.</td><td></td><td></td><td class="tick">✓</td></tr>
<tr><td class="c">19</td><td>What should the machine maximize regarding user satisfaction?</td><td>The machine should maximize convenience and ease of use.</td><td class="tick">✓</td><td></td><td></td></tr>
<tr class="rev"><td class="c">20</td><td>What is the function of the cup stopper mechanism?</td><td>The conveyor stops when an IR sensor sees the cup. At the labelling station the support roller then holds the cup in position during labelling, and at the nozzle the belt stops the cup under the pipe for filling.</td><td></td><td class="tick">✓</td><td></td></tr>
</tbody>
</table>
</div>

<!-- 3.2 -->
<h2 id="s32">3.2 Basic Survey and Requirement</h2>
<div class="tablewrap">
<table>
<thead><tr><th class="c">Sl. No.</th><th>Observation</th><th>Requirement</th></tr></thead>
<tbody>
<tr><td class="c">1</td><td>Budget</td><td>Within Rs. 5000</td></tr>
<tr><td class="c">2</td><td>Quantity</td><td>Must not exceed 250 mL</td></tr>
<tr><td class="c">3</td><td>Time limit</td><td>Works fine for at least 3 hours</td></tr>
<tr><td class="c">4</td><td>Size</td><td>Fit within available space</td></tr>
<tr><td class="c">5</td><td>Function</td><td>It should label the cups with a label and logo</td></tr>
<tr><td class="c">6</td><td>No. of cups per hour</td><td>Maximum of 20 cups</td></tr>
</tbody>
</table>
</div>

<!-- 3.3 -->
<h2 id="s33">3.3 Identify Client Objectives</h2>
<div class="tablewrap">
<table>
<thead><tr><th class="c">Sl. No.</th><th>Objectives</th></tr></thead>
<tbody>
<tr><td class="c">1</td><td>Label the cups and dispense the beverage</td></tr>
<tr><td class="c">2</td><td>Reduce manual effort and improve serving efficiency</td></tr>
<tr><td class="c">3</td><td>The machine should reduce the time needed to serve a cup of coke</td></tr>
<tr><td class="c">4</td><td>Reduce the time by optimising the movement of the cups and the dispensing process</td></tr>
<tr><td class="c">5</td><td>The machine should minimize liquid wastage</td></tr>
<tr><td class="c">6</td><td>The machine should improve labelling accuracy</td></tr>
<tr><td class="c">7</td><td>The machine should maximize convenience and ease of use</td></tr>
</tbody>
</table>
</div>
<div class="defn">
<h3>Problem Definition 1.1</h3>
<p>There is a need for an automated machine that labels cups with a label and logo and dispenses the beverage, serving up to 20 cups per hour. It should reduce serving time by optimising the movement between the cups and the dispenser, minimise liquid wastage, improve labelling accuracy, and be convenient and easy to use.</p>
</div>

<!-- 3.4 -->
<h2 id="s34">3.4 Identifying Constraints</h2>
<div class="tablewrap">
<table>
<thead><tr><th class="c">Sl. No.</th><th>Constraints</th></tr></thead>
<tbody>
<tr><td class="c">1</td><td>Budget within Rs. 5000</td></tr>
<tr><td class="c">2</td><td>Quantity should not exceed the limit of the cup</td></tr>
<tr><td class="c">3</td><td>The machine must fit within the available space</td></tr>
<tr><td class="c">4</td><td>The machine should process a maximum of 20 cups per hour</td></tr>
<tr><td class="c">5</td><td>Machine components should withstand the operating temperature of hot liquid</td></tr>
</tbody>
</table>
</div>
<div class="defn">
<h3>Problem Definition version 1.2</h3>
<p>The goal is to design a compact, affordable beverage dispensing machine (budget up to Rs. 5000) that delivers a measured quantity of drink that never overflows the cup. It should handle up to 20 cups per hour, fit in the available space, keep its electrical components shielded from spills, tolerate hot liquid temperatures, and be safe and durable.</p>
</div>

<!-- 3.5 -->
<h2 id="s35">3.5 Identifying Functions</h2>
<div class="tablewrap">
<table>
<thead><tr><th class="c">Sl. No.</th><th>Functions</th></tr></thead>
<tbody>
<tr><td class="c">1</td><td>Cups move from one station to another on the conveyor belt</td></tr>
<tr><td class="c">2</td><td>The machine carries the cup to the dispensing nozzle</td></tr>
<tr><td class="c">3</td><td>The label feed roller feeds the label from the roll onto the cup, and a take-up motor winds up the used label backing</td></tr>
<tr><td class="c">4</td><td>The cup spin roller rotates the cup so the label wraps around it</td></tr>
<tr><td class="c">5</td><td>IR cup detection sensors detect the presence of the cup at the labelling station and at the nozzle</td></tr>
<tr><td class="c">6</td><td>The rack-and-pinion support roller positions the cup correctly for labelling, and limit switches mark its start and end positions</td></tr>
<tr><td class="c">7</td><td>The cup stopper mechanism (belt stop on the IR sensor, plus the support roller) holds the cup in the correct position during labelling and filling</td></tr>
<tr><td class="c">8</td><td>A pump dispenses a timed quantity of the beverage into the cup</td></tr>
<tr><td class="c">9</td><td>A controller (ESP32) runs the sequence from one Start press and stops the machine automatically after filling</td></tr>
</tbody>
</table>
</div>
<div class="defn">
<h3>Problem Definition version 1.3</h3>
<p>Beverage vending businesses need to serve drinks in branded cups quickly, consistently and with little manual effort. Doing this by hand is slow and error-prone, and leads to cups that are misplaced or unlabelled. An automated machine is needed that carries each cup through detection, positioning, labelling and filling with minimal human intervention.</p>
<p>The proposed machine transports cups on a conveyor belt and detects each cup with IR sensors. A rack-and-pinion support roller and a cup spin roller position and rotate the cup so the label can be applied accurately, while a label feed roller supplies the label and a take-up motor collects the used backing. The belt then carries the cup to the nozzle, where a pump fills it for a set time. After filling, the machine stops by itself and waits for the next Start press. The system aims to provide faster, consistent, safe and reliable cup handling, labelling and beverage dispensing.</p>
</div>

<h3>Sequence of operation</h3>
<ol class="steps">
<li><b>Start</b><span>The user presses the Start button (or Start on the phone dashboard). If the support roller is not at its home position, it first retracts until the Home limit switch is pressed.</span></li>
<li><b>Find the cup</b><span>The conveyor runs until the IR sensor at the labelling station sees the cup.</span></li>
<li><b>Position the cup</b><span>The belt runs on for a short set delay, then stops, so the cup sits between the spin roller and the support roller.</span></li>
<li><b>Grip the cup</b><span>The rack-and-pinion support roller pushes in until the End limit switch is pressed.</span></li>
<li><b>Label the cup</b><span>The spin roller and the label feed roller run together for a set time. The cup rotates while the label is fed onto it, and the take-up motor winds up the used backing.</span></li>
<li><b>Release the cup</b><span>The support roller retracts until the Home limit switch is pressed.</span></li>
<li><b>Move to the nozzle</b><span>The conveyor runs until the nozzle IR sensor sees the cup, then stops it under the dispensing pipe. The sensor ignores the cup that was just labelled passing by, and the next cup is not filled twice.</span></li>
<li><b>Dispense</b><span>The pump runs for the set fill time (5 s by default). If the cup is taken away during filling, the pump stops and the machine reports a fault.</span></li>
<li><b>Stop</b><span>After a short drip wait, the belt, motors and pump are all off. The machine waits for the next Start press.</span></li>
</ol>

<h3>Default timing (adjustable)</h3>
<div class="tablewrap">
<table>
<thead><tr><th>Step</th><th>Default setting</th></tr></thead>
<tbody>
<tr><td>Belt run after the cup is seen</td><td>0.5 s</td></tr>
<tr><td>Pause between movements</td><td>0.3 s</td></tr>
<tr><td>Spin and label time</td><td>3 s</td></tr>
<tr><td>Fill (pump) time</td><td>5 s</td></tr>
<tr><td>Drip wait after filling</td><td>0.5 s</td></tr>
<tr><td>Time limit for the support roller to reach a limit switch</td><td>10 s</td></tr>
<tr><td>Time limit for the cup to reach the nozzle sensor</td><td>10 s</td></tr>
</tbody>
</table>
</div>
<p>Protection: if a sensor or limit switch does not respond within its time limit, the machine stops and shows the reason as a fault. The Stop button on the dashboard, or pressing the machine’s button again while it runs, stops everything at once.</p>

<!-- 3.7 -->
<h2 id="s37">3.7 Components and Control</h2>
<h3>Motors and pump</h3>
<div class="tablewrap">
<table>
<thead><tr><th>Part</th><th>Type</th><th>Job</th><th>Driven by</th></tr></thead>
<tbody>
<tr><td>Conveyor motor</td><td>12 V DC gear motor, 60 rpm</td><td>Moves the belt</td><td>L298N #1, channel A</td></tr>
<tr><td>Label feed roller motor</td><td>12 V DC gear motor, 60 rpm (centre shaft)</td><td>Feeds the label from the roll</td><td>L298N #1, channel B</td></tr>
<tr><td>Used-label take-up motor</td><td>Mini DC gear motor, 200 rpm</td><td>Winds up the used label backing</td><td>L298N #1, channel B, in parallel with the label feed motor</td></tr>
<tr><td>Cup spin roller motor</td><td>12 V DC gear motor, 200 rpm</td><td>Rotates the cup during labelling</td><td>L298N #2, channel A</td></tr>
<tr><td>Support roller motor</td><td>12 V DC gear motor, 30 rpm, rack and pinion</td><td>Pushes the support roller in and out, reversed by the driver</td><td>L298N #2, channel B</td></tr>
<tr><td>Beverage pump</td><td>R385 mini DC water pump</td><td>Fills the cup</td><td>IRLZ44N MOSFET with a flyback diode</td></tr>
</tbody>
</table>
</div>

<h3>Sensors, inputs and controller</h3>
<div class="tablewrap">
<table>
<thead><tr><th>Part</th><th>Job</th><th>ESP32 pin</th></tr></thead>
<tbody>
<tr><td>IR obstacle sensor 1</td><td>Detects the cup at the labelling station</td><td>GPIO34</td></tr>
<tr><td>IR obstacle sensor 2</td><td>Detects the cup at the nozzle</td><td>GPIO35</td></tr>
<tr><td>Home limit switch</td><td>Support roller fully back</td><td>GPIO16</td></tr>
<tr><td>End limit switch</td><td>Support roller fully in (against the hex nut)</td><td>GPIO17</td></tr>
<tr><td>Start button</td><td>Starts the cycle, and stops it while running</td><td>GPIO13</td></tr>
<tr><td>Pump MOSFET gate</td><td>Switches the pump</td><td>GPIO23</td></tr>
<tr><td>L298N #1: conveyor IN1 and IN2, label feed IN3 and IN4</td><td>Direction control</td><td>GPIO26, 27, 32, 33</td></tr>
<tr><td>L298N #2: spin roller IN1 and IN2, support roller IN3 and IN4</td><td>Direction control</td><td>GPIO21, 22, 18, 19</td></tr>
<tr><td>L298N enable pins (conveyor, label feed, spin roller)</td><td>Motor on/off and speed</td><td>GPIO25, 14, 4</td></tr>
</tbody>
</table>
</div>

<h3>Power and user interface</h3>
<ul class="plain">
<li>A 12 V adapter powers the two L298N drivers and the pump.</li>
<li>A separate 5 V adapter powers the ESP32 DevKit. All grounds are joined.</li>
<li>The ESP32 creates its own Wi-Fi hotspot with a phone dashboard to start and stop the machine, change the timings, and run each motor by hand for testing.</li>
</ul>

<footer>Cup Labelling and Beverage Dispensing Machine: design process document.</footer>
</main>
</body>
</html>
