<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cup Labelling and Beverage Dispensing Machine: Design Process</title>
<style>
:root{
  --bg:#eef1f5; --page:#ffffff; --ink:#17222d; --dim:#566673; --line:#c9d2db;
  --head:#b4c6e7; --head-ink:#10243f; --tick:#d2f1da; --grey:#eceff2; --accent:#1f5fa8; --rev:#c77d0a;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif}
main{max-width:960px;margin:24px auto;background:var(--page);padding:40px 44px 56px;border-radius:6px}
h1,h2,h3{font-family:Georgia,"Times New Roman",serif;line-height:1.2;color:var(--ink)}
h1{font-size:30px;margin:0 0 6px}
h2{font-size:23px;margin:46px 0 14px;padding-top:18px;border-top:2px solid var(--ink)}
h3{font-size:18px;margin:26px 0 8px}
p{margin:0 0 12px;max-width:76ch}
.sub{color:var(--dim);margin-bottom:22px}
nav ul{list-style:none;margin:0 0 6px;padding:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:4px 24px}
nav a{color:var(--accent);text-decoration:none}
nav a:hover,nav a:focus-visible{text-decoration:underline}
.note{border-left:4px solid var(--rev);background:#fff7e8;padding:10px 14px;margin:14px 0 18px;font-size:15px;max-width:76ch}
.tablewrap{overflow-x:auto;margin:10px 0 18px}
table{border-collapse:collapse;width:100%;font-size:15px}
th,td{border:1px solid #7b8793;padding:7px 10px;vertical-align:top;text-align:left}
th{background:var(--head);color:var(--head-ink);font-weight:700}
td.c,th.c{text-align:center}
td.tick{background:var(--tick);text-align:center;font-weight:700}
tr.rev td:first-child{border-left:5px solid var(--rev)}
tbody tr:nth-child(even) td:not(.tick){background:#f6f8fa}
.defn{background:#f1f6fc;border:1px solid #c5d6ec;border-radius:4px;padding:14px 18px;margin:16px 0}
.defn h3{margin-top:0}
.diagram{margin:16px 0 22px}
.diagram .scroll{overflow-x:auto;border:1px solid var(--line);border-radius:6px;background:#fff}
.diagram svg{display:block;width:100%;min-width:760px;height:auto}
figure{margin:0}
figure img{display:block;width:100%;height:auto;border:1px solid var(--line);border-radius:4px}
figcaption{font-size:14px;color:var(--dim);margin-top:6px}
ol.steps{list-style:none;margin:14px 0 20px;padding:0;counter-reset:s}
ol.steps li{counter-increment:s;position:relative;padding:8px 0 8px 52px;border-left:2px solid var(--line);margin-left:16px}
ol.steps li::before{content:counter(s);position:absolute;left:-17px;top:6px;width:32px;height:32px;border-radius:50%;background:var(--accent);color:#fff;font-weight:700;display:grid;place-items:center;font-size:15px}
ol.steps li b{display:block}
ol.steps li span{color:var(--dim);font-size:15px}
ul.plain{margin:0 0 14px;padding-left:22px;max-width:76ch}
footer{margin-top:40px;color:var(--dim);font-size:14px}
@media (max-width:700px){main{margin:0;padding:24px 16px 40px;border-radius:0}h1{font-size:25px}}
@media print{body{background:#fff}main{margin:0;padding:0;max-width:none}h2{break-after:avoid}table,figure,.defn,ol.steps li{break-inside:avoid}nav{display:none}}
</style>
</head>
<body>
<main>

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

<!-- 3.6 -->
<h2 id="s36">3.6 Working of the Machine</h2>
<figure class="diagram">
<div class="scroll">
<svg viewBox="0 0 960 450" role="img" aria-labelledby="dg-t dg-d">
<title id="dg-t">Top-view schematic of the cup labelling and dispensing machine</title>
<desc id="dg-d">A cup enters on a conveyor belt from the left, stops at the labelling station between a spin roller and a rack-and-pinion support roller, is labelled from the label unit, then moves to the nozzle station on the right, where the pump fills it.</desc>
<defs>
<marker id="ahw" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M2 1L8 5L2 9" fill="none" stroke="#ffffff" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></marker>
<marker id="ahl" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M2 1L8 5L2 9" fill="none" stroke="#9cc4f5" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></marker>
</defs>
<style>
text{font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;font-size:13px;fill:#17222d}
.w{fill:#ffffff}.b{font-weight:700}.c{text-anchor:middle}.e{text-anchor:end}
.badge{fill:#1f5fa8}.bt{fill:#ffffff;font-weight:700;font-size:12px;text-anchor:middle}
</style>

<!-- belt -->
<rect x="40" y="180" width="820" height="110" rx="12" fill="#2f3a45"/>
<line x1="60" y1="272" x2="150" y2="272" stroke="#fff" stroke-width="2" marker-end="url(#ahw)"/>
<text class="w" x="160" y="276">Conveyor belt</text>

<!-- cup entering -->
<circle cx="110" cy="235" r="34" fill="#ffffff" fill-opacity="0.12" stroke="#fff" stroke-dasharray="5 4"/>
<text class="c" x="110" y="168">Cup enters</text>

<!-- label unit -->
<text class="b" x="290" y="36" style="fill:#1f5fa8">Label unit</text>
<rect x="290" y="44" width="290" height="110" rx="8" fill="#eef4fb" stroke="#1f5fa8" stroke-width="1.5"/>
<circle cx="335" cy="104" r="22" fill="#fff" stroke="#1f5fa8" stroke-width="1.5"/><circle cx="335" cy="104" r="7" fill="#dbe7f6" stroke="#1f5fa8"/>
<text class="c" x="335" y="144" style="font-size:12px">Take-up</text>
<circle cx="420" cy="102" r="34" fill="#fff" stroke="#1f5fa8" stroke-width="1.5"/><circle cx="420" cy="102" r="12" fill="#dbe7f6" stroke="#1f5fa8"/>
<text class="c" x="420" y="148" style="font-size:12px">Label roll</text>
<circle cx="515" cy="118" r="15" fill="#dbe7f6" stroke="#1f5fa8" stroke-width="1.5"/>
<text class="c" x="492" y="148" style="font-size:12px">Feed roller</text>
<path d="M 447 118 L 500 118" stroke="#7aa6d8" stroke-width="5" fill="none"/>
<path d="M 515 103 Q 515 56 420 56 Q 335 56 335 82" stroke="#7aa6d8" stroke-width="3" stroke-dasharray="5 4" fill="none"/>
<path d="M 530 120 Q 548 170 462 208" stroke="#7aa6d8" stroke-width="5" fill="none"/>

<!-- spin roller -->
<circle cx="440" cy="181" r="20" fill="#dbe7f6" stroke="#1f5fa8" stroke-width="1.5"/><circle cx="440" cy="181" r="6" fill="#fff" stroke="#1f5fa8"/>
<text class="e" x="414" y="174" style="font-size:12px">Spin roller</text>

<!-- cup at labelling station -->
<circle cx="440" cy="235" r="34" fill="#fff" stroke="#17222d" stroke-width="2"/><circle cx="440" cy="235" r="26" fill="none" stroke="#c9d2db"/>
<path d="M 480 205 A 50 50 0 0 1 480 265" fill="none" stroke="#9cc4f5" stroke-width="2.5" marker-end="url(#ahl)"/>
<text class="w" x="498" y="239" style="font-size:12px">spins</text>

<!-- support roller + rack and pinion -->
<circle cx="440" cy="289" r="20" fill="#dbe7f6" stroke="#1f5fa8" stroke-width="1.5"/><circle cx="440" cy="289" r="6" fill="#fff" stroke="#1f5fa8"/>
<text x="468" y="302" style="font-size:12px">Support roller</text>
<rect x="430" y="309" width="20" height="76" fill="#dbe7f6" stroke="#1f5fa8" stroke-width="1.5"/>
<line x1="453" y1="310" x2="453" y2="384" stroke="#1f5fa8" stroke-width="6" stroke-dasharray="3 5"/>
<circle cx="473" cy="347" r="14" fill="#fff" stroke="#1f5fa8" stroke-width="1.5"/><circle cx="473" cy="347" r="17" fill="none" stroke="#1f5fa8" stroke-width="4" stroke-dasharray="3 3.5"/>
<rect x="498" y="333" width="74" height="28" rx="5" fill="#dbe7f6" stroke="#1f5fa8" stroke-width="1.5"/>
<text class="c" x="535" y="351" style="font-size:12px">30 rpm</text>
<rect x="398" y="322" width="12" height="12" fill="#f3c25b" stroke="#8a5a00"/><text class="e" x="392" y="332" style="font-size:12px">End switch</text>
<text class="e" x="392" y="362" style="font-size:12px">Rack and pinion</text>
<rect x="398" y="382" width="12" height="12" fill="#f3c25b" stroke="#8a5a00"/><text class="e" x="392" y="392" style="font-size:12px">Home switch</text>

<!-- IR sensor 1 -->
<line x1="300" y1="296" x2="300" y2="182" stroke="#f3c25b" stroke-width="2" stroke-dasharray="4 3"/>
<rect x="292" y="296" width="16" height="16" fill="#f3c25b" stroke="#8a5a00"/>
<text class="e" x="284" y="309" style="font-size:12px">IR sensor 1</text>

<!-- nozzle station -->
<circle cx="790" cy="235" r="34" fill="#fff" stroke="#17222d" stroke-width="2"/><circle cx="790" cy="235" r="26" fill="#bcd9f5"/>
<rect x="790" y="229" width="116" height="12" fill="#cfd6dc" stroke="#7b8793"/>
<rect x="898" y="220" width="22" height="30" fill="#cfd6dc" stroke="#7b8793"/>
<path d="M 906 352 L 906 235 L 797 235" fill="none" stroke="#1c7f78" stroke-width="3"/>
<circle cx="790" cy="235" r="8" fill="#9aa5af" stroke="#17222d"/>
<line x1="840" y1="158" x2="840" y2="227" stroke="#17222d"/>
<text class="c" x="840" y="150">Nozzle pipe and arm</text>
<rect x="852" y="352" width="96" height="40" rx="6" fill="#d8f0ee" stroke="#1c7f78" stroke-width="1.5"/>
<text class="c" x="900" y="377">R385 pump</text>

<!-- IR sensor 2 -->
<line x1="790" y1="296" x2="790" y2="270" stroke="#f3c25b" stroke-width="2" stroke-dasharray="4 3"/>
<rect x="782" y="296" width="16" height="16" fill="#f3c25b" stroke="#8a5a00"/>
<text class="c" x="790" y="334" style="font-size:12px">IR sensor 2</text>

<!-- step badges -->
<circle class="badge" cx="300" cy="328" r="11"/><text class="bt" x="300" y="332">2</text>
<circle class="badge" cx="380" cy="235" r="11"/><text class="bt" x="380" y="239">3</text>
<rect class="badge" x="352" y="292" width="42" height="22" rx="11"/><text class="bt" x="373" y="307">4, 6</text>
<circle class="badge" cx="548" cy="181" r="11"/><text class="bt" x="548" y="185">5</text>
<circle class="badge" cx="834" cy="314" r="11"/><text class="bt" x="834" y="318">7</text>
<circle class="badge" cx="740" cy="190" r="11"/><text class="bt" x="740" y="194">8</text>

<!-- legend -->
<rect x="40" y="422" width="12" height="12" fill="#f3c25b" stroke="#8a5a00"/><text x="58" y="433" style="font-size:12px">Sensor or limit switch</text>
<rect x="230" y="422" width="12" height="12" fill="#dbe7f6" stroke="#1f5fa8"/><text x="248" y="433" style="font-size:12px">Motor, roller or rack</text>
<rect x="420" y="422" width="12" height="12" fill="#d8f0ee" stroke="#1c7f78"/><text x="438" y="433" style="font-size:12px">Pump and tube</text>
<circle cx="596" cy="428" r="7" fill="#fff" stroke="#17222d"/><text x="610" y="433" style="font-size:12px">Cup</text>
</svg>

</div>
<figcaption>Fig. 1 Top-view schematic of the machine, not to scale. The numbers match the steps below. Step 1 (Start) and step 9 (Stop) are button actions, so they are not marked.</figcaption>
</figure>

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
