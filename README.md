<h1 align="center">MOSFET Analog Amplifiers Lab</h1>

<p align="center">
  <b>BS170 N-Channel Enhancement MOSFET: Common-Source, Common-Drain, and Switch Circuits</b><br />
  Electronics 2 · Manhattan University · May 4, 2026
</p>

<p align="center">
  <sub><b>Fig. 2.</b> Common-source amplifier: V<sub>DD</sub> = 15 V, R<sub>G1</sub> = 390 kΩ, R<sub>G2</sub> = 330 kΩ, R<sub>D</sub> = 5.1 kΩ, R<sub>S</sub> = 5.1 kΩ, C<sub>C1</sub> = C<sub>C2</sub> = 4.7 µF, C<sub>S</sub> = 68 µF, R<sub>L</sub> = 15 kΩ.</sub>
</p>

---

## Overview
This lab characterizes a BS170 N-channel enhancement-mode MOSFET in three roles: a common-source voltage amplifier, a common-drain (source follower) buffer, and a switch. Measured values were taken on a breadboard with an oscilloscope, multimeter, and DC supply and compared with theoretical values.

**Lab partner:** Lukas Gojcaj · **Instructor:** Professor Ozturk

**Objectives**
- Extract the transistor parameters V<sub>TN</sub> and K<sub>N</sub> experimentally.
- Find the Q-point of the common-source amplifier.
- Measure voltage gain, output resistance, and frequency response of the common-source amplifier.
- Measure voltage gain and output resistance of the source follower.
- Use the MOSFET as a switch.

## Part 1: Common-Source Bias Point
<p align="center">
  <sub><b>Fig. 1.</b> Common-source DC bias circuit with V<sub>G</sub>, V<sub>GS</sub>, V<sub>DS</sub>, V<sub>RD</sub>, and V<sub>S</sub> measurement points.</sub>
</p>

| Measurement | Experimental (V) | Theoretical (V) | Percent error |
|---|---|---|---|
| V<sub>G</sub> | 6.72 | 6.875 | −2.25% |
| V<sub>GS</sub> | 1.84 | 2.14 | −14.02% |
| V<sub>DS</sub> | 5.06 | 5.52 | −8.33% |
| V<sub>RD</sub> | 5.00 | 4.74 | 5.49% |
| V<sub>S</sub> | 4.97 | 4.739 | 4.87% |

All DC values were within 15% of theory.

- **Voltage gain:** 28.1 measured (562 mV / 20 mV) against 27.93 theoretical, a 0.61% error.
- **Maximum unclipped output:** the output began to distort at about 265 mVp-p of input, against 285 mVp-p from AC load-line analysis, a −7.02% error.
- **Frequency response:** gain fell when the frequency was raised well above or lowered well below the midband range, which located the cutoff frequencies.
- **Output resistance:** a resistance of about 2.7 kΩ brought the output to half its open-circuit value (295 mVp-p measured against 263.5 mVp-p theoretical, an 11.91% difference).

<p align="center">
  <sub><b>Fig. 8.</b> Source follower with a 500 Ω potentiometer at the output, adjusted until the output falls to v<sub>OC</sub>/2.</sub>
</p>

- **Voltage gain:** about 1.11 measured (111.25 mV / 100 mV) against an ideal gain of 1, with a 100 mVp-p input.
- **Output resistance:** with a 230 Ω resistor the output halved, from 200 mVp-p to 105 mVp-p measured against 107 mVp-p theoretical, a −1.87% error.

<table align="center">
  <tr>
    <td align="center">
      <img width="440" alt="Source follower gain oscilloscope capture" src="https://raw.githubusercontent.com/DanielRawdah3651/MOSFET-Analog-Amplifier-Lab/main/MOSFET_Lab_Images/images/report_part3_sf_gain_capture.png" /><br />
      <sub><b>Part 3 (ii).</b> Source follower voltage gain measurement.</sub>
    </td>
    <td align="center">
      <img width="440" alt="Source follower output resistance oscilloscope capture" src="https://raw.githubusercontent.com/DanielRawdah3651/MOSFET-Analog-Amplifier-Lab/main/MOSFET_Lab_Images/images/report_part3_sf_output_resistance_capture.png" /><br />
      <sub><b>Part 3 (iii).</b> Source follower output resistance measurement.</sub>
    </td>
  </tr>
</table>

## Part 4: Extracted Transistor Parameters
K<sub>N</sub> and V<sub>TN</sub> were calculated from the measured data for Parts 1 and 3:

| Part | K<sub>N</sub> | V<sub>TN</sub> |
|---|---|---|
| 1 (common source) | 4.36 mA/V² | 1.37 V |
| 3 (source follower) | 4.36 mA/V² | n/a |

## Part 5: MOSFET as a Switch
<p align="center">
  <img width="340" alt="MOSFET switch circuit with 5 V supply and 8.2 kOhm drain resistor" src="https://raw.githubusercontent.com/DanielRawdah3651/MOSFET-Analog-Amplifier-Lab/main/MOSFET_Lab_Images/images/fig9_mosfet_switch_circuit.jpg" /><br />
  <sub><b>Fig. 9.</b> MOSFET switch: V<sub>DD</sub> = 5 V, R<sub>D</sub> = 8.2 kΩ, driven by a 5 V p-p square wave at the gate.</sub>
</p>

With a 5 V p-p pulse input, the output was the inverse of the input, so the circuit behaves as a **NOT gate (inverter)**. This shows how a single MOSFET can serve as the basic element of logic circuits.

<p align="center">
  <img width="560" alt="Switch oscilloscope capture" src="https://raw.githubusercontent.com/DanielRawdah3651/MOSFET-Analog-Amplifier-Lab/main/MOSFET_Lab_Images/images/report_part5_switch_capture.png" /><br />
  <sub><b>Part 5.</b> Oscilloscope capture of the switch circuit input and output.</sub>
</p>

## Equipment
BS170 N-channel enhancement MOSFET, Agilent MSO-X 2012A oscilloscope, Kikusui PAB 32-1.2 DC power supply, Tenma 72-410A true-RMS multimeter, and a breadboard with discrete resistors and capacitors.

## Notes
The circuit diagrams come from the course lab handout (Manhattan University, Electronic Systems II). The measurements, calculations, and conclusions are from my own lab report.
