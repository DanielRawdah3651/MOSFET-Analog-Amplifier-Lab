# MOSFET Analog Amplifiers — EECE-306 Experiment 2

<p align="center">
  <strong>BS170 N-Channel Enhancement-Mode MOSFET</strong><br>
  Common-source amplifier · Common-drain (source follower) · MOSFET switch
</p>

**Course:** EECE-306 Electronic Systems II, Manhattan University  
**Lab date:** May 4, 2026  
**Authors:** Daniel Rawdah and Lukas Gojcaj  
**Instructor:** Professor Ozturk

Each section below pairs one part of the lab with the handout circuit figure it uses and the results from our lab report. Figure numbers are the handout's own numbering. The report contains measured data and oscilloscope captures only; it has no circuit-simulation results, so none are shown.

## Objectives

1. Obtain the N-channel enhancement MOSFET parameters, V<sub>TN</sub> and K<sub>N</sub>, experimentally.
2. Find the Q-point of the common-source amplifier.
3. Find the voltage gain and output resistance of the common-source amplifier.
4. Examine the frequency response of the common-source amplifier.
5. Find the voltage gain and output resistance of the source follower.
6. Use the MOSFET as a switch.

## Equipment

BS170 N-channel enhancement MOSFET, Kikusui PAB 32-1.2 DC power supply, Tenma 72-410A true-RMS multimeter, Agilent MSO-X 2012A oscilloscope, breadboard, resistors, potentiometers, and capacitors.

## Map of lab parts, figures, and results

| Handout part | Circuit | Report results |
|---|---|---|
| Part I, Q-point | Fig. 2 | Part 1 table, graphs, percent errors |
| Part II-i, voltage gain | Fig. 3 | Gain 28.1 vs 27.93, max output 265 vs 285 mVp-p |
| Part II-ii, frequency response | Fig. 3 circuit | Observation only, no numeric cutoffs |
| Part II-iii, output resistance | Figs. 5 and 6 | 2.7 kΩ, 295 vs 263.5 mVp-p |
| Part III-i, source follower DC | Fig. 9 | Part 3 table, graphs, percent errors |
| Part III-ii, voltage gain | Fig. 10 | Gain 1.11 vs 1 |
| Part III-iii, output resistance | Figs. 12 and 13 | 230 Ω, 105 vs 107 mVp-p |
| Part IV, V<sub>TN</sub> and K<sub>N</sub> | Uses Part I and Part III data | K<sub>N</sub> 4.36 mA/V², V<sub>TN</sub> 1.37 V |
| Part V, switch | Fig. 14 | Inverter (NOT gate) |

---

# Part I — Common-source DC measurements

<p align="center">
  <img src="MOSFET_Circuit_Images/images/handout_fig2_cs_dc_bias_circuit.png" width="380" alt="Handout Figure 2: common-source DC bias circuit"><br>
  <sub><b>Fig. 2.</b> Common-source DC bias circuit.</sub>
</p>

| Measurement | Experimental | Theoretical | Percent error |
|---|---:|---:|---:|
| V<sub>G</sub> | 6.72 V | 6.875 V | −2.25% |
| V<sub>GS</sub> | 1.84 V | 2.14 V | −14.02% |
| V<sub>DS</sub> | 5.06 V | 5.52 V | −8.33% |
| V<sub>RD</sub> | 5.00 V | 4.74 V | 5.49% |
| V<sub>S</sub> | 4.97 V | 4.739 V | 4.87% |

All five errors were within 15%, which the report describes as desirable agreement.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part1_overall_values.png" width="420" alt="Part 1 overall values from the report"><br>
  <sub>Part 1 overall values, from the report.</sub>
</p>

<table>
  <tr>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part1_vds_graph.png" width="300" alt="Part 1 VDS graph"><br><sub>V<sub>DS</sub> graph</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part1_vrd_graph.png" width="300" alt="Part 1 VRD graph"><br><sub>V<sub>RD</sub> graph</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part1_vgs_graph.png" width="300" alt="Part 1 VGS graph"><br><sub>V<sub>GS</sub> graph</sub></td>
  </tr>
</table>

---

# Part II — Common-source AC measurements

## II-i. Voltage gain and maximum unclipped output

<p align="center">
  <img src="MOSFET_Circuit_Images/images/handout_fig3_cs_voltage_gain_circuit.png" width="460" alt="Handout Figure 3: common-source voltage gain circuit"><br>
  <sub><b>Fig. 3.</b> Common-source amplifier with coupling and bypass capacitors and load.</sub>
</p>

```text
Av(measured)    = 562 mV / 20 mV    = 28.1
Av(theoretical) = 558.6 mV / 20 mV  = 27.93
Percent error   = (28.1 - 27.93) / 27.93 x 100 = 0.61%
```

The output began to distort at about **265 mVp-p**, against **285 mVp-p** from the AC load-line analysis, a −7.02% error.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part2_cs_gain_capture.png" width="620" alt="Common-source gain oscilloscope capture"><br>
  <sub>Part 2 (i): oscilloscope capture.</sub>
</p>

## II-ii. Frequency response

The frequency was raised well above and lowered well below 1 kHz with the input amplitude held constant. In both cases the gain fell once the frequency left the midband range, which is how the cutoff behavior was identified. The report gives no numeric cutoff frequencies or frequency-response table, so none are listed here.

## II-iii. Output resistance

<table>
  <tr>
    <td align="center"><img src="MOSFET_Circuit_Images/images/handout_fig5_cs_open_circuit_output_circuit.png" width="400" alt="Handout Figure 5: open-circuit output"><br><sub><b>Fig. 5.</b> Open-circuit output measurement.</sub></td>
    <td align="center"><img src="MOSFET_Circuit_Images/images/handout_fig6_cs_output_resistance_circuit.png" width="400" alt="Handout Figure 6: output resistance with variable resistor"><br><sub><b>Fig. 6.</b> Variable resistor R<sub>x</sub> added at the output.</sub></td>
  </tr>
</table>

A resistance of about **2.7 kΩ** cut the output to about half its open-circuit value. The report gives a measured output of 295 mVp-p against a theoretical 263.5 mVp-p. Dividing each output by the 20 mVp-p input gives a measured value of 14.75 and a theoretical value of 13.18. The report's percent-error line, (14.75 − 13.18) / 13.18 × 100 = **11.91%**, compares those two output-to-input ratios (measured vs theoretical). It is not a percent error in the output resistance itself.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part2_cs_output_resistance_capture.png" width="620" alt="Common-source output resistance oscilloscope capture"><br>
  <sub>Part 2 (iii): oscilloscope capture.</sub>
</p>

---

# Part III — Common-drain (source follower)

## III-i. DC measurements

<p align="center">
  <img src="MOSFET_Circuit_Images/images/handout_fig9_sf_dc_bias_circuit.png" width="380" alt="Handout Figure 9: source follower DC circuit"><br>
  <sub><b>Fig. 9.</b> Source follower DC circuit.</sub>
</p>

| Measurement | Experimental | Theoretical | Percent error |
|---|---:|---:|---:|
| V<sub>G</sub> | 9.01 V | 9.0 V | 0.11% |
| V<sub>GS</sub> | 1.70 V | 2.1 V | −19.05% |
| V<sub>DS</sub> | 7.80 V | 8.1 V | −3.70% |
| V<sub>S</sub> | 7.30 V | 6.904 V | 5.74% |

The report says these values align well with theory. The V<sub>GS</sub> difference is −19.05%, as its own table shows.

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_overall_values.png" width="420" alt="Part 3 overall values from the report"><br>
  <sub>Part 3 overall values, from the report.</sub>
</p>

<table>
  <tr>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part3_vds_graph.png" width="360" alt="Part 3 VDS graph"><br><sub>V<sub>DS</sub> graph</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part3_vgs_graph.png" width="360" alt="Part 3 VGS graph"><br><sub>V<sub>GS</sub> graph</sub></td>
  </tr>
</table>

## III-ii. Voltage gain

<p align="center">
  <img src="MOSFET_Circuit_Images/images/handout_fig10_sf_voltage_gain_circuit.png" width="460" alt="Handout Figure 10: source follower voltage gain circuit"><br>
  <sub><b>Fig. 10.</b> Source follower voltage gain circuit.</sub>
</p>

With a 100 mVp-p input the input and output amplitudes were nearly the same.

```text
Av(measured)    = 111.25 mV / 100 mV = 1.11
Av(theoretical) = 1
Percent error   = (1.11 - 1) / 1 x 100 = 11%
```

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_sf_gain_capture.png" width="620" alt="Source follower gain oscilloscope capture"><br>
  <sub>Part 3 (ii): oscilloscope capture.</sub>
</p>

## III-iii. Output resistance

<table>
  <tr>
    <td align="center"><img src="MOSFET_Circuit_Images/images/handout_fig12_sf_open_circuit_output_circuit.png" width="380" alt="Handout Figure 12: source follower open-circuit output"><br><sub><b>Fig. 12.</b> Open-circuit output measurement.</sub></td>
    <td align="center"><img src="MOSFET_Circuit_Images/images/handout_fig13_sf_output_resistance_circuit.png" width="420" alt="Handout Figure 13: source follower output resistance"><br><sub><b>Fig. 13.</b> Variable resistor R<sub>x</sub> added at the output.</sub></td>
  </tr>
</table>

The input was raised from 100 mVp-p to 200 mVp-p. A **230 Ω** load gave an output of **105 mVp-p**, against a theoretical 107 mVp-p.

```text
Measured ratio    = 105 / 200 = 0.525
Theoretical ratio = 107 / 200 = 0.535
Percent error     = (0.525 - 0.535) / 0.535 x 100 = -1.87%
```

<p align="center">
  <img src="MOSFET_Lab_Images/images/report_part3_sf_output_resistance_capture.png" width="620" alt="Source follower output resistance oscilloscope capture"><br>
  <sub>Part 3 (iii): oscilloscope capture.</sub>
</p>

---

# Part IV — Extracting V<sub>TN</sub> and K<sub>N</sub>

The two parameters were calculated from the saturation-region drain-current relationship, using the V<sub>GS</sub> and I<sub>D</sub> values from Part I and Part III.

| Part | K<sub>N</sub> | V<sub>TN</sub> |
|---|---:|---:|
| 1 (common source) | 4.36 mA/V² | 1.37 V |
| 3 (source follower) | 4.36 mA/V² | Not stated in the report |

---

# Part V — MOSFET as a switch

<p align="center">
  <img src="MOSFET_Circuit_Images/images/handout_fig14_mosfet_switch_circuit.png" width="340" alt="Handout Figure 14: MOSFET switch circuit"><br>
  <sub><b>Fig. 14.</b> MOSFET switch circuit.</sub>
</p>

A pulse wave was applied at the input. The output was the inverse of the input, so the circuit is an **inverter (NOT gate)**: the input controls the switch and the output is its negative.

<table>
  <tr>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part5_switch_capture.png" width="440" alt="Switch input and output oscilloscope capture"><br><sub>Part 5 results capture.</sub></td>
    <td align="center"><img src="MOSFET_Lab_Images/images/report_part5_conclusion_capture.png" width="440" alt="Part 5 oscilloscope capture from the conclusion"><br><sub>Part 5 conclusion capture.</sub></td>
  </tr>
</table>

---

## Conclusion

The lab used the BS170 as a common-source amplifier (gain 28.1 against 27.93 theoretical), a source follower (gain 1.11, near unity), and a switch that behaves as a NOT gate. Both output resistances were found with the half-output method. The report notes that the MOSFET can be used in logic circuits, as Part 5 shows.

## Repository contents

- `README.md` — walkthrough, results, and figures.
- `MOSFET_Circuit_Images/images/` — handout circuit figures (`handout_fig*.png`).
- `MOSFET_Lab_Images/images/` — report graphs, captures, and value screenshots (`report_*.png`).

## Source and attribution

- **Circuit figures and procedure:** *EECE-306 Electronic Systems II, Experiment 2: MOSFET Analog Amplifiers*, Manhattan University, Spring 2026 course handout. The circuit figures are reproduced from the handout for reference, and this repository does not replace the official document.
- **Measurements, captures, calculations, and observations:** Daniel Rawdah and Lukas Gojcaj, *MOSFET Analog Amplifiers*, May 4, 2026.
