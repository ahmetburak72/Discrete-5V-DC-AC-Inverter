# Discrete 5V DC to AC Inverter (BC547)

This project turns a single **5V DC** supply into a **±4V square-wave AC** output using only 4 BC547 transistors, resistors and capacitors, without any ICs or microcontrollers. It was simulated in LTspice, built on a breadboard and measured with an oscilloscope.

<table>
<tr>
<td><img src="images/led_red.jpg" alt="Red LED on"></td>
<td><img src="images/led_green.jpg" alt="Green LED on"></td>
</tr>
</table>

The two LEDs are connected in opposite directions, so they light up in turn as the current reverses.



https://github.com/user-attachments/assets/2a9687d9-273a-4df1-875f-d8d5bde5891a



---

## What I Learned & Key Steps Taken

### 1. Getting Negative Voltage from a Single Supply
* Realized that with only +5V and GND, no point in the circuit stays below 0V.
* Instead of trying to pull one wire negative, I took the output **between two emitters** (`E1` and `E2`) that go high in turn.
* The load sees `E1 - E2`, which swings between about +4V and -4V.

### 2. Timing with an Astable Multivibrator
* Used the classic cross-coupled circuit (`Q1`, `Q2`), where each transistor turns the other one off through a capacitor.
* When `Q1` turns on, the base of `Q2` is pushed to about -4.2V and `Q2` stays off until `RB2` charges it back up.
* Half period: `t ≈ 0.72 x RB x C`. For 0.5 s with 10 µF, RB comes out as 69k, so I used 68k.

### 3. Checking Transistor Saturation
* Base current with 68k is about 63 µA and collector current is 5 mA, so a gain of at least 80 is needed.
* The BC547 has a minimum gain of 110, so the transistors turn on fully.

### 4. Pull-Down Resistors & Loading
* The output that is off needs a 1k pull-down, otherwise its emitter is left floating.
* The load current also returns through this resistor, so a smaller load gets less voltage: ±3.9V at 10k, ±2.1V at 1k, ±0.4V at 100 ohm (simulated).

### 5. Finding Out Why It Ran Slow
* Calculated half period was 0.49 s, but I measured about 0.75 s.
* RB measured 67.5k, so the resistor was not the problem.
* A capacitor measured 12 µF instead of 10 µF, which explains only part of it (0.58 s).
* The rise time (24 ms) was also longer than expected. Both times depend on C, so I think the capacitors behave like about 15 µF in the circuit. I have not confirmed this with a separate test yet.



https://github.com/user-attachments/assets/d561bc98-c32c-4f40-a1e5-48f1f6b6cbc0



---

## Schematic

<img src="images/schematic.png" alt="Schematic">

| Part | Value | Job |
| :--- | :--- | :--- |
| **Q1, Q2** | BC547 | Timer, they turn each other off |
| **Q3, Q4** | BC547 | Emitter followers that drive the load |
| **RC1, RC2** | 1k | Collector resistors |
| **RB1, RB2** | 68k | Set the timing together with C1, C2 |
| **C1, C2** | 10 µF | Timing capacitors, + side to the collector |
| **RPD1, RPD2** | 1k | Pull the off output down to GND |
| **RL** | 10k | Load |

---

## Results

| | Simulation | Measured |
| :--- | :--- | :--- |
| **Positive side** | +3.9V | about +4.1V |
| **Negative side** | -3.9V | about -3.9V |
| **Half period** | 0.49 s | about 0.75 s |

<img src="images/scope_load_voltage.jpg" alt="Voltage across the load" width="49%"> <img src="images/scope_500ms.jpg" alt="Several periods at 500 ms/div" width="49%">

The probe is on `E1` and the ground clip is on `E2`. This only works because the oscilloscope is a handheld one. On a mains-powered scope, use two probes and CH1 - CH2.

<img src="images/simulation.png" alt="Simulation result">

---

## How to Run
1. Open `simulation/inverter.asc` in LTspice and click **Run**.
2. Plot `V(E1,E2)` to see the AC across the load. The output may stay at 0V for a short moment at the start, because both halves are identical in simulation.
3. To build it, set the supply to **5V** with a current limit of about 40 mA. The circuit draws around 10 mA in simulation.

Do not go above 5V. The base of the off transistor goes negative by almost the full supply voltage, and the BC547 can only take 6V in reverse there.

---

## Next Steps
* **v2:** Replace the pull-downs with transistors (full H-bridge) and design a PCB.
* **v3:** Drive the bridge from an FPGA with sine PWM and set the frequency over UART.
