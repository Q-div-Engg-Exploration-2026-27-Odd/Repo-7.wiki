## 1. Project Overview
The machine (about 2 ft long, final size to be confirmed) performs three operations:

1. Cup Placement: The cup is manually placed on the conveyor by the user. The conveyor transports the cup towards the labelling station.

2. Labelling: An IR sensor detects the approaching cup and stops the conveyor at the labelling station. A DC motor drives two vertical rollers, which rotate the cup while a roll-fed label is applied to its outer surface.

3. Beverage Dispensing: The user selects a beverage using a push button. One of the two pumps is activated to transfer the selected beverage from its respective tank through a nozzle into the labelled cup.
An Arduino UNO controls everything through an L298N motor driver and a 4-channel relay module.

> **Note:** All values below are design assumptions used for preliminary selection. They will be verified against actual component datasheets and measurements during testing.

## 2. Components Used

| Sl. No. | Component | Qty | Function |
|---|---|---|---|
| 1 | ESP32 | 1 | Main controller |
| 2 | L298N motor driver | 1 | Drives the conveyor and roller motors |
| 3 | 12 V DC geared motor | 2 | Conveyor drive and label roller drive |
| 4 | 12 V DC pump | 2 | Beverage transfer from the two tanks |
| 5 | 12 V solenoid | 2 | Cup release from the magazine |
| 6 | 4-channel relay module (5 V) | 1 | Switches the pumps and solenoids |
| 7 | IR obstacle sensor | 1 | Detects cup position |
| 8 | Push buttons | 2 | Beverage selection |
| 9 | Buck converter (12 V to 5 V) | 1 | Powers the Arduino and sensors |
| 10 | 1N4007 flyback diodes | 4 | Protect against inductive spikes |
| 11 | 12 V SMPS adapter | 1 | Main power source |

## 3. Load and Torque Calculations

### 3.1 Conveyor Motor

| Parameter | Value |
|---|---|
| Moving load (cups and belt) | 3 kg |
| Coefficient of friction (µ) | 0.3 |
| Drive roller radius (r) | 0.025 m |
| Belt speed (v) | 0.05 m/s |
| Efficiency (η) | 70% |
| Design factor | 2 |

**Calculations**

- Weight: W = m × g = 3 × 9.81 = **29.43 N**
- Friction force: F = µ × W = 0.3 × 29.43 = **8.83 N**
- Torque: T = F × r = 8.83 × 0.025 = **0.221 Nm**
- Design torque: Td = 0.221 × 2 = **0.442 Nm**
- Angular speed: ω = v / r = 0.05 / 0.025 = **2 rad/s** (about 19 RPM)
- Power: P = (Td × ω) / η = (0.442 × 2) / 0.7 = **1.26 W**

### 3.2 Label Roller Motor

| Parameter | Value |
|---|---|
| Roller contact force | 5 N |
| Roller radius | 0.02 m |
| Roller speed | 30 RPM |
| Efficiency (η) | 70% |
| Design factor | 2 |

**Calculations**

- Torque: T = F × r = 5 × 0.02 = **0.1 Nm**
- Design torque: Td = 0.1 × 2 = **0.2 Nm**
- Angular speed: ω = 2πN / 60 = 2π × 30 / 60 = **3.14 rad/s**
- Power: P = (Td × ω) / η = (0.2 × 3.14) / 0.7 = **0.90 W**

### 3.3 Beverage Pumps

| Parameter | Value |
|---|---|
| Flow rate (Q) | 1 L/min = 1.667 × 10⁻⁵ m³/s |
| Delivery head (H) | 2 m |
| Pump efficiency | about 20% |

**Calculations**

- Hydraulic power: Ph = ρ × g × Q × H = 1000 × 9.81 × 1.667×10⁻⁵ × 2 = **0.327 W**
- Electrical power needed: 0.327 / 0.2 = **1.64 W**
- A standard 12 V, 0.5 A (6 W) pump gives enough margin.

### 3.4 Solenoids
Each solenoid is rated 12 V, 1 A, so P = V × I = 12 × 1 = **12 W each**. The two solenoids are used only for a short time during cup release, not continuously.

## 4. Motor Selection

| Parameter | Conveyor Motor | Label Roller Motor |
|---|---|---|
| Voltage | 12 V DC | 12 V DC |
| Calculated design torque | 0.442 Nm | 0.2 Nm |
| **Selected torque** | **≥ 0.5 Nm** | **≥ 0.25 Nm** |
| Calculated power | 1.26 W | 0.90 W |
| **Selected motor power** | **5–10 W** | **5–10 W** |
| Speed | about 19 RPM | about 30 RPM |
| Type | Geared DC motor | Geared DC motor |

A geared DC motor is chosen because the machine needs low speed and high torque. The selected motors are larger than the calculated values to cover starting load and friction.

## 5. Power Requirement

| Component | Qty | Voltage | Current (each) | Power |
|---|---|---|---|---|
| Conveyor motor | 1 | 12 V | 0.8 A | 9.6 W |
| Label motor | 1 | 12 V | 0.6 A | 7.2 W |
| Pump | 2 | 12 V | 0.5 A | 12 W |
| Solenoid | 2 | 12 V | 1 A | 24 W |
| ESP32 and IR sensor | 1 set | 5 V | 0.30 A | 1.5 W |
| **Total** | | | | **53.55 W** |

- Total 12 V current: I = 0.8 + 0.6 + 0.5 + 0.5 + 1 + 1 = **4.4 A**
- Buck converter input current: (5 × 0.15) / (12 × 0.85) = **0.074 A**
- Total current: IT = 4.4 + 0.074 = **4.47 A**
- With 1.25 safety factor: Id = 4.47 × 1.25 = **5.59 A**
- Minimum power supply: P = 12 × 5.59 = **67 W**

## 6. Adapter / Battery Selection

### Selected Adapter

| Parameter | Specification |
|---|---|
| Type | Regulated SMPS |
| Input | 230 V AC, 50 Hz |
| Output | **12 V DC, 10 A (120 W)** |
| Protection | Overload, short-circuit, over-voltage |

The 10 A rating is above the 5.59 A requirement. This covers the starting surges of the motors, pumps and solenoids.

### Buck Converter
LM2596-type step-down module, 12 V in and 5 V out at 2 A, to power the Arduino, IR sensor and relay module.

### Alternative: Battery (portable use)

| Parameter | Value |
|---|---|
| Type | Sealed lead-acid (SLA) |
| Rating | 12 V, 7 Ah (84 Wh) |
| Average load current | about 3 A (estimated) |
| Run time | (7 × 0.8) / 3 = **about 1.9 hours** |

Run time depends on the real duty cycle of the pumps, motors and solenoids.

## 7. Final Selection Summary

| Sl. No. | Item | Selected Specification | Qty |
|---|---|---|---|
| 1 | Conveyor motor | 12 V DC geared, 5–10 W, ≥ 0.5 Nm, about 19 RPM | 1 |
| 2 | Label roller motor | 12 V DC geared, 5–10 W, ≥ 0.25 Nm, about 30 RPM | 1 |
| 3 | Beverage pump | 12 V DC, 0.5 A, 6 W, about 1 L/min | 2 |
| 4 | Solenoid | 12 V DC, 1 A, 12 W, push-pull | 2 |
| 5 | Motor driver | L298N dual H-bridge | 1 |
| 6 | Relay module | 4-channel, 5 V, with optocoupler | 1 |
| 7 | Buck converter | 12 V to 5 V, 2 A | 1 |
| 8 | Adapter | 12 V, 10 A SMPS | 1 |
| 9 | Battery (optional) | 12 V, 7 Ah SLA | 1 |

## 8. Safety and Design Notes
1. Never power motors, pumps or solenoids directly from Arduino pins.
2. Connect the grounds of the Arduino, driver, relay module and 12 V supply together.
3. Use flyback diodes (1N4007) across all pumps and solenoids.
4. The L298N drops about 2 V, so the motors will actually get about 10 V.
5. Use fuses on the 12 V line.
6. Use food-grade pumps and tubing for beverages.
7. Enclose the 230 V AC section properly.

## 9. Conclusion
Two 12 V geared DC motors are selected for the conveyor and label rollers, based on the calculated torque with a design factor of 2. Two 12 V pumps handle dispensing, and two 12 V solenoids handle cup release. The total estimated load is 53.55 W, so a 12 V, 10 A SMPS is selected as the main supply, with a 12 V to 5 V buck converter for the control electronics. A 12 V, 7 Ah SLA battery is the optional alternative. These are preliminary values and will be verified with the actual components during testing.

