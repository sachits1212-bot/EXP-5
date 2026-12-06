# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | Sachit | **Reg. No.:** | 26010839 |
|---|---|---|---|
| **Date:** | 25/11/2026 | **Batch / Section:** | 26ODJ150 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1042" height="517" alt="image" src="https://github.com/user-attachments/assets/0af58e94-b469-4ac5-a34b-f896c5df8d1b" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1032" height="592" alt="image" src="https://github.com/user-attachments/assets/8ec1c774-11b4-475e-80c4-3abeb4f2defa" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1047" height="587" alt="image" src="https://github.com/user-attachments/assets/a4715ac8-0310-4f55-a6bc-569e9fd56aae" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1040" height="695" alt="image" src="https://github.com/user-attachments/assets/9dd1fed0-9266-45c1-ba78-89dc67f9725d" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 1K Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 9V | 4.5V |
| 2 | 8V | 4V |
| 3 | 7V | 3.5V |
| 4 | 6V | 3V |
| 5 | 5V | 2.5V |
| 6 | 4V | 2V |
| 7 | 3V | 1.5V |
| 8 | 2V | 1V |

### B. Load regulation (Vin = 9 V, constant)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | 500 | 3V |
| 2 | 750 | 3.86V |
| 3 | 1K | 4.5V |
| 4 | 1.5K | 5.4V |
| 5 | 2K | 6V |
| 6 | 3K | 6.75V |
| 7 | 4K | 7.2V |
| 8 | 5K | 7.5V |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="695" height="687" alt="image" src="https://github.com/user-attachments/assets/bfe53ee1-aebe-4d9a-a2e3-8d94fb7fabf0" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="695" height="687" alt="Screenshot 2026-12-06 150603" src="https://github.com/user-attachments/assets/3d1e7961-c380-4b74-9010-de908f23f62e" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
