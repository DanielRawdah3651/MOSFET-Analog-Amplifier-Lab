# MOSFET Analog Amplifiers — EECE-306 Experiment 2

<p align="center">
  <strong>BS170 N-Channel Enhancement-Mode MOSFET</strong><br>
  Common-source amplifier · Common-drain (source follower) · MOSFET switch
</p>

**Course:** EECE-306 Electronic Systems II, Manhattan University  
**Lab date:** May 4, 2026  
**Authors:** Daniel Rawdah and Lukas Gojcaj  
**Instructor:** Professor Ozturk

---

## Project overview

This repository documents the experiment in the same order as the course handout: establish the common-source amplifier's DC operating point; measure its gain, frequency response, and output resistance; characterize a common-drain source follower; extract the MOSFET parameters; and operate the device as a switch.

The procedure descriptions below are concise summaries of the handout. Experimental values, calculations, observations, and conclusions are transcribed from the submitted lab report. Where the report does not provide a value or a complete derivation, that gap is identified rather than filled with an assumed result.

## Objectives

1. Obtain the N-channel enhancement MOSFET parameters, VTN and KN, experimentally.
2. Find the Q-point of the common-source amplifier.
3. Measure common-source voltage gain and output resistance.
4. Investigate common-source frequency response.
5. Measure source-follower voltage gain and output resistance.
6. Use the N-channel enhancement MOSFET as a switch.

## Equipment

- BS170 N-channel enhancement-mode MOSFET
- Kikusui PAB 32-1.2 DC power supply
- Tenma 72-410A true-RMS digital multimeter
- Agilent MSO-X 2012A oscilloscope
- Breadboard, resistors, potentiometers, and capacitors

---

# Part I — Common-source amplifier DC measurements

## Circuit

The handout's Figure 2 is the common-source DC bias circuit used to establish the operating point. The divider biases the gate; the drain and source resistors establish the DC operating conditions.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part1_cs_bias_schematic.svg" width="420" alt="Common-source DC bias circuit">
</p>

## Procedure followed

1. Assemble the Figure 2 common-source bias circuit.
2. Measure the gate-divider resistors, drain resistor, and source resistor.
3. Measure VDD, VG, VGS, VDS, VS, and VRD.
4. Record the DC operating-point measurements.

## Experimental results

| Quantity | Experimental value |
|---|---:|
| VG | 6.72 V |
| VGS | 1.84 V |
| VDS | 5.06 V |
| VRD | 5.00 V |
| VS | 4.97 V |

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part1_overall_values.png" width="520" alt="Part I measured overall values">
</p>

### Reported comparison with theoretical values

| Measurement | Experimental | Theoretical | Percent error |
|---|---:|---:|---:|
| VG | 6.72 V | 6.875 V | −2.25% |
| VGS | 1.84 V | 2.14 V | −14.02% |
| VDS | 5.06 V | 5.52 V | −8.33% |
| VRD | 5.00 V | 4.74 V | 5.49% |
| VS | 4.97 V | 4.739 V | 4.87% |

The report states that all five percent errors were within 15%, indicating desirable agreement with the theoretical values.

### Recorded plots

<table>
  <tr>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part1_vds_graph.png" width="300" alt="Part I VDS graph"><br><sub>VDS graph</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part1_vrd_graph.png" width="300" alt="Part I VRD graph"><br><sub>VRD graph</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part1_vgs_graph.png" width="300" alt="Part I VGS graph"><br><sub>VGS graph</sub></td>
  </tr>
</table>

---

# Part II — Common-source amplifier AC measurements

Part II uses the common-source amplifier after adding the AC coupling and bypass components shown in the handout. It contains three separate investigations.

## II-A. Voltage gain and maximum unclipped output

### Circuit configuration

The voltage-gain setup is the common-source circuit with an AC input, coupling capacitors, source bypass capacitor, and load resistor. The DC bias network from Part I remains the basis of the amplifier.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part1_cs_bias_schematic.svg" width="360" alt="Common-source bias network used as the basis for the AC amplifier">
</p>

### Procedure followed

- Apply a small 1 kHz sinusoidal input.
- Confirm that the output is not clipped or distorted.
- Measure the input and load-output signal amplitudes.
- Calculate measured and theoretical voltage gain.
- Increase the input until the output begins to distort.
- Compare the observed maximum output with the AC load-line prediction.

### Experimental results and calculations

Measured gain:

```text
Av(measured) = vL / vsignal
             = 562 mV / 20 mV
             = 28.1
```

Theoretical gain reported: **27.93**, calculated in the report as 558.6 mV / 20 mV.

Percent error:

```text
(28.1 - 27.93) / 27.93 × 100 = 0.61%
```

The report states that the output began to distort at approximately **265 mVp-p**. The theoretical maximum from AC-load-line analysis was **285 mVp-p**.

```text
(265 mV - 285 mV) / 285 mV × 100 = -7.02%
```

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part2_cs_gain_capture.png" width="620" alt="Common-source gain oscilloscope capture">
  <br><sub>Oscilloscope capture for the common-source gain measurement.</sub>
</p>

## II-B. Frequency response

### Procedure followed

- Begin with a 1 kHz sinusoidal input and keep the input amplitude constant.
- Increase the frequency from 1 kHz and observe the output.
- Decrease the frequency from 1 kHz toward 0 Hz and observe the output.
- Record how the output amplitude changes outside the midband region.

### Observation in the report

The report states that the gain decreased when the frequency was increased well above or decreased well below the midband range. These changes were used to identify the amplifier's cutoff-frequency behavior.

**Data limitation:** The submitted report describes the observation but does not provide numerical upper and lower cutoff frequencies or a frequency-response data table. No cutoff values are inferred here.

## II-C. Output resistance

### Procedure followed

- Measure the open-circuit output signal, vOC, with no load connected.
- Connect a variable load resistor and adjust it until the output falls to approximately half of vOC.
- Remove and measure that resistance; it represents the output resistance under the handout's measurement method.

### Experimental result

The report states that approximately **2.7 kΩ** reduced the output to about half its open-circuit value. The reported measured output was **295 mVp-p**, and the theoretical value was **263.5 mVp-p**.

The report gives the percent difference as **11.91%**.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part2_cs_output_resistance_capture.png" width="620" alt="Common-source output-resistance oscilloscope capture">
  <br><sub>Oscilloscope capture for the common-source output-resistance measurement.</sub>
</p>

---

# Part III — Common-drain (source-follower) amplifier

## III-A. DC measurements

### Circuit

The source follower uses the common-drain configuration shown in the report's recreated bias schematic.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_sf_bias_schematic.svg" width="420" alt="Common-drain source-follower DC bias circuit">
</p>

### Procedure followed

1. Assemble the source-follower DC circuit.
2. Measure the gate-divider and source resistors.
3. Measure VDD, VG, VGS, VDS, and VS.
4. Record the DC operating point.

### Experimental results

| Quantity | Experimental value |
|---|---:|
| VG | 9.01 V |
| VGS | 1.70 V |
| VDS | 7.80 V |
| VS | 7.30 V |

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_overall_values.png" width="520" alt="Part III measured overall values">
</p>

### Reported comparison with theoretical values

| Measurement | Experimental | Theoretical | Percent error |
|---|---:|---:|---:|
| VG | 9.01 V | 9.0 V | 0.11% |
| VGS | 1.70 V | 2.1 V | −19.05% |
| VDS | 7.80 V | 8.1 V | −3.70% |
| VS | 7.30 V | 6.904 V | 5.74% |

The report describes the measured values as aligning well with the theoretical values. The VGS entry is nevertheless a **−19.05%** difference, as shown in the report's own table.

### Recorded plots

<table>
  <tr>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part3_vds_graph.png" width="360" alt="Part III VDS graph"><br><sub>VDS graph</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part3_vgs_graph.png" width="360" alt="Part III VGS graph"><br><sub>VGS graph</sub></td>
  </tr>
</table>

## III-B. Voltage gain

### Procedure followed

- Configure the source follower for AC gain measurement.
- Apply a 1 kHz sinusoidal input.
- Check that the output is not clipped or distorted.
- Measure input and output amplitudes and calculate Av = vL / vsignal.

### Experimental result

The report says a **100 mVp-p** input was used to demonstrate a gain near unity. It reports:

```text
Av(measured) = 111.25 mV / 100 mV = 1.11
Av(theoretical) = 1
Percent error = (1.11 - 1) / 1 × 100 = 11%
```

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_sf_gain_capture.png" width="620" alt="Source-follower gain oscilloscope capture">
  <br><sub>Oscilloscope capture for the source-follower gain measurement.</sub>
</p>

## III-C. Output resistance

### Procedure followed

- Apply a 200 mVp-p input and measure the open-circuit output.
- Connect the variable load and adjust it until the output is approximately half the open-circuit value.
- Remove and measure the load resistance.

### Experimental result

The report states that a **230 Ω** load produced an output of **105 mVp-p** from a **200 mVp-p** input. The theoretical half-output value was **107 mVp-p**.

```text
Measured ratio   = 105 / 200 = 0.525
Theoretical ratio = 107 / 200 = 0.535
Percent error     = (0.525 - 0.535) / 0.535 × 100 = -1.87%
```

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_sf_output_resistance_capture.png" width="620" alt="Source-follower output-resistance oscilloscope capture">
  <br><sub>Oscilloscope capture for the source-follower output-resistance measurement.</sub>
</p>

---

# Part IV — Experimental extraction of VTN and KN

The handout's appendix uses the MOSFET saturation-region relationship:

```text
ID = KN (VGS - VTN)²
```

Using two measured operating points, the handout derives VTN from the ratio of the drain currents and then calculates KN from either operating point:

```text
VTN = [VGS1 - √(ID1 / ID2) · VGS2] / [1 - √(ID1 / ID2)]

KN = ID1 / (VGS1 - VTN)²
   = ID2 / (VGS2 - VTN)²
```

### Results reported

| Data set | KN | VTN |
|---|---:|---:|
| Part I / common-source | 4.36 mA/V² | 1.37 V |
| Part III / source follower | 4.36 mA/V² | Not stated in the report table |

The report's Part IV table leaves the Part III threshold-voltage cell blank. It is intentionally shown as **not stated**, rather than assigning a value that is not present in the submitted report.

---

# Part V — MOSFET as a switch

## Circuit

<p align="center">
  <img src="MOSFET_Lab_Images/images/fig9_mosfet_switch_circuit.jpg" width="420" alt="MOSFET switch circuit">
</p>

The handout specifies a 1 kHz pulse input of 5.0 Vp-p and simultaneous oscilloscope display of input and output.

### Procedure followed

1. Assemble the MOSFET switch circuit.
2. Apply the 1 kHz, 5.0 Vp-p pulse input.
3. Display and measure the input and output signals simultaneously.
4. Compare the two waveforms to identify the logic function.

### Result and interpretation

The report identifies the circuit as an **inverter (NOT gate)**: the output is the inverse of the input.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part5_switch_capture.png" width="620" alt="MOSFET switch input and output oscilloscope capture">
  <br><sub>Oscilloscope capture of the switch input and output.</sub>
</p>

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part5_conclusion_capture.png" width="620" alt="Additional Part V oscilloscope capture in the report">
  <br><sub>Additional oscilloscope capture included in the report conclusion.</sub>
</p>

---

## Overall conclusion

The experiment demonstrated the BS170 MOSFET in common-source amplification, source-follower buffering, and switching applications. The common-source amplifier produced a measured gain of 28.1, close to the reported theoretical gain of 27.93. The source follower produced a measured gain of 1.11, near unity. The output-resistance measurements used the half-output method, and the switching experiment produced an inverted output waveform consistent with a NOT gate.

## Repository contents

- `README.md` — experiment walkthrough, results, calculations, figures, and conclusions.
- `MOSFET_Lab_Images/images/` — circuit diagrams, measured-value screenshots, graphs, and oscilloscope captures.

## Source and attribution

- **Procedure and circuit configurations:** *EECE-306 Electronic Systems II, Experiment 2: MOSFET Analog Amplifiers* course handout, Manhattan University, Spring 2026.
- **Experimental values, oscilloscope captures, calculations, and observations:** Daniel Rawdah and Lukas Gojcaj, *MOSFET Analog Amplifiers*, May 4, 2026.

The two bias schematics in this repository are redrawn from the lab report. The other included figures are report screenshots and captures. The repository summarizes the handout and does not replace the official course document.
