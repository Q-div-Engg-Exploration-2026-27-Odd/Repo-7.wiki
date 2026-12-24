
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Automated Cup Labelling and Filling Machine</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 30px;
    line-height: 1.5;
}

h2 {
    text-align: center;
    color: #1f3864;
}

h3 {
    color: #1f3864;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 30px;
}

th {
    background-color: #8DB5F8;
    border: 1px solid black;
    padding: 10px;
}

td {
    border: 1px solid black;
    padding: 9px;
}

tr:nth-child(even) {
    background-color: #f2f2f2;
}

.problem {
    background-color: #eaf1fb;
    padding: 15px;
    border-left: 4px solid #1f3864;
}
</style>
</head>

<body>

<h2>3.1 Question and Answer</h2>

<table>
<tr>
<th>Sl. No.</th>
<th>Questions</th>
<th>Answers</th>
<th>Objective</th>
<th>Function</th>
<th>Constraint</th>
</tr>

<tr>
<td>1</td>
<td>What is the main goal of the machine?</td>
<td>To automatically label cups and dispense the selected beverage.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>2</td>
<td>What is the function of the conveyor belt?</td>
<td>To transport cups from the input position to the labelling and filling stations.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>3</td>
<td>What is the maximum budget?</td>
<td>The machine should be constructed within Rs. 5000.</td>
<td></td><td></td><td>✓</td>
</tr>

<tr>
<td>4</td>
<td>What is the purpose of automation?</td>
<td>To reduce manual effort and improve the efficiency of cup labelling and filling.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>5</td>
<td>What happens when a cup is placed on the conveyor?</td>
<td>The conveyor transports the cup towards the processing stations.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>6</td>
<td>What is the maximum filling capacity?</td>
<td>The dispensed quantity must not exceed the capacity of the cup (250 mL).</td>
<td></td><td></td><td>✓</td>
</tr>

<tr>
<td>7</td>
<td>What is the function of the labelling mechanism?</td>
<td>To apply the brand label and logo around the cup using a label roll and applicator.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>8</td>
<td>What is the function of the dispensing mechanism?</td>
<td>To dispense the selected beverage into the cup through the dispensing arrangement.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>9</td>
<td>How is the cup transported?</td>
<td>By using a motor-driven conveyor belt.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>10</td>
<td>How can serving time be reduced?</td>
<td>By coordinating conveyor movement, labelling and beverage dispensing.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>11</td>
<td>What is the function of the motor?</td>
<td>To provide the required mechanical movement to the conveyor and associated mechanisms.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>12</td>
<td>What is the maximum size of the machine?</td>
<td>The machine should be compact and fit within the available space.</td>
<td></td><td></td><td>✓</td>
</tr>

<tr>
<td>13</td>
<td>What should the machine minimize?</td>
<td>It should minimize liquid wastage and spillage.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>14</td>
<td>What is the function of the cup detection sensor?</td>
<td>To detect the presence of a cup at the required position.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>15</td>
<td>How many cups should the machine process per hour?</td>
<td>A maximum of 20 cups per hour under normal operating conditions.</td>
<td></td><td></td><td>✓</td>
</tr>

<tr>
<td>16</td>
<td>What should the labelling mechanism improve?</td>
<td>It should improve the accuracy and consistency of labelling.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>17</td>
<td>What is the function of the dispensing position?</td>
<td>It ensures that the cup is positioned correctly below the dispensing nozzle.</td>
<td></td><td>✓</td><td></td>
</tr>

<tr>
<td>18</td>
<td>What safety condition must be satisfied?</td>
<td>Electrical components must be protected from liquid spills.</td>
<td></td><td></td><td>✓</td>
</tr>

<tr>
<td>19</td>
<td>What should the machine maximize?</td>
<td>Convenience, reliability and ease of operation.</td>
<td>✓</td><td></td><td></td>
</tr>

<tr>
<td>20</td>
<td>What is the function of the cup positioning mechanism?</td>
<td>To maintain the correct cup position during labelling and filling.</td>
<td></td><td>✓</td><td></td>
</tr>
</table>


<h2>3.2 Basic Survey and Requirement</h2>

<table>
<tr>
<th>Sl. No.</th>
<th>Observation</th>
<th>Requirement</th>
</tr>

<tr>
<td>1</td>
<td>Budget</td>
<td>Within Rs. 5000</td>
</tr>

<tr>
<td>2</td>
<td>Cup Capacity</td>
<td>Maximum filling capacity of 250 mL</td>
</tr>

<tr>
<td>3</td>
<td>Operating Time</td>
<td>Should operate for at least 3 hours</td>
</tr>

<tr>
<td>4</td>
<td>Size</td>
<td>Compact and suitable for available space</td>
</tr>

<tr>
<td>5</td>
<td>Labelling</td>
<td>Should apply the brand name and logo using a label roll mechanism</td>
</tr>

<tr>
<td>6</td>
<td>Conveyor</td>
<td>Should transport cups smoothly between stations</td>
</tr>

<tr>
<td>7</td>
<td>Dispensing</td>
<td>Should dispense the selected beverage into the cup</td>
</tr>

<tr>
<td>8</td>
<td>Production Capacity</td>
<td>Maximum of 20 cups per hour</td>
</tr>
</table>


<h2>3.3 Identify Client Objectives</h2>

<table>
<tr>
<th>Sl. No.</th>
<th>Objectives</th>
</tr>

<tr>
<td>1</td>
<td>Automatically label cups and dispense the selected beverage.</td>
</tr>

<tr>
<td>2</td>
<td>Reduce manual effort and improve serving efficiency.</td>
</tr>

<tr>
<td>3</td>
<td>Transport cups smoothly using a conveyor belt.</td>
</tr>

<tr>
<td>4</td>
<td>Improve the accuracy and consistency of cup labelling.</td>
</tr>

<tr>
<td>5</td>
<td>Reduce the time required for cup processing.</td>
</tr>

<tr>
<td>6</td>
<td>Minimize liquid wastage and spillage.</td>
</tr>

<tr>
<td>7</td>
<td>Improve convenience and ease of operation.</td>
</tr>
</table>

<h3>Problem Definition 1.1</h3>

<div class="problem">
There is a need for an automated cup labelling and beverage dispensing machine that reduces manual effort and improves serving efficiency. The proposed machine uses a motor-driven conveyor belt to transport cups between processing stations. A label roll and applicator mechanism apply the brand name and logo to the cups. A dispensing arrangement positioned above the conveyor fills the cups with the selected beverage. The machine aims to improve labelling accuracy, reduce processing time, minimize liquid wastage and provide a convenient and reliable automated system.
</div>


<h2>3.4 Identifying Constraints</h2>

<table>
<tr>
<th>Sl. No.</th>
<th>Constraints</th>
</tr>

<tr>
<td>1</td>
<td>The total construction budget should be within Rs. 5000.</td>
</tr>

<tr>
<td>2</td>
<td>The dispensed liquid quantity should not exceed 250 mL.</td>
</tr>

<tr>
<td>3</td>
<td>The machine must fit within the available space.</td>
</tr>

<tr>
<td>4</td>
<td>The machine should process a maximum of 20 cups per hour.</td>
</tr>

<tr>
<td>5</td>
<td>The components must withstand the operating conditions associated with the beverage.</td>
</tr>

<tr>
<td>6</td>
<td>Electrical components must be protected against liquid spillage.</td>
</tr>

<tr>
<td>7</td>
<td>The conveyor, labelling and dispensing mechanisms must operate reliably.</td>
</tr>
</table>

<h3>Problem Definition Version 1.2</h3>

<div class="problem">
The goal is to design a compact and affordable automated cup labelling and beverage dispensing machine within a budget of Rs. 5000. The machine should use a conveyor belt to transport cups, a label roll mechanism to apply branding, and a dispensing arrangement to fill the cups with a measured quantity of beverage not exceeding 250 mL. It should process up to 20 cups per hour, operate for at least 3 hours, minimize liquid wastage and ensure electrical safety and reliable operation.
</div>


<h2>3.5 Identifying Functions</h2>

<table>
<tr>
<th>Sl. No.</th>
<th>Functions</th>
</tr>

<tr>
<td>1</td>
<td>Transport cups from one station to another using a conveyor belt.</td>
</tr>

<tr>
<td>2</td>
<td>Drive the conveyor belt using a motor mechanism.</td>
</tr>

<tr>
<td>3</td>
<td>Detect the presence of cups using a sensor.</td>
</tr>

<tr>
<td>4</td>
<td>Position the cups correctly on the conveyor for processing.</td>
</tr>

<tr>
<td>5</td>
<td>Hold the label roll and supply labels to the applicator mechanism.</td>
</tr>

<tr>
<td>6</td>
<td>Apply the brand name and logo around the cup using the labelling mechanism.</td>
</tr>

<tr>
<td>7</td>
<td>Position the cup below the dispensing nozzle.</td>
</tr>

<tr>
<td>8</td>
<td>Dispense the selected beverage into the cup.</td>
</tr>

<tr>
<td>9</td>
<td>Control the movement of the conveyor and associated mechanisms.</td>
</tr>

<tr>
<td>10</td>
<td>Move the filled and labelled cup towards the output position.</td>
</tr>
</table>

<h3>Problem Definition Version 1.3</h3>

<div class="problem">
Beverage serving systems require an efficient method of labelling cups and dispensing beverages with minimum manual intervention. Manual labelling and filling can consume time and lead to inconsistent results.

The proposed automated machine consists of a motor-driven conveyor belt, a cup detection and positioning arrangement, a label roll and applicator mechanism, and a beverage dispensing arrangement.

Initially, cups are placed on the conveyor belt and transported towards the processing stations. The labelling mechanism applies the required brand name and logo to the cups. The cups are then positioned below the dispensing nozzle, where the selected beverage is dispensed.

The motor and associated mechanisms coordinate the movement of the system. The machine aims to provide accurate labelling, controlled beverage dispensing, reduced manual effort, minimum liquid wastage and improved overall serving efficiency.
</div>

</body>
</html>
