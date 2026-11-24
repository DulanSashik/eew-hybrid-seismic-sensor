# Low-Cost Hybrid MEMS–Geophone Sensor for Earthquake Early Warning

A ground-motion sensor for dense earthquake early-warning (EEW) and structural health monitoring networks, built as a 4-layer Raspberry Pi HAT. It pairs an analog MEMS accelerometer with a 4.5 Hz geophone, gives every channel its own 24-bit ADC on a shared clock, and streams calibrated, timestamped data to a central server. Hardware cost is about **USD 200 per unit**; commercial strong-motion sensors cost from a few hundred to tens of thousands of dollars.

Developed at the **Sri Lanka Institute of Information Technology (SLIIT)** with **CRISiSLab, Massey University (New Zealand)** and **LinkNLabs**, under a SLIIT research grant.

<p align="center">
  <img src="docs/images/completed_sensor.jpg" height="260" alt="Finished sensor in its clear enclosure: the HAT on a Raspberry Pi, with the geophone mounted below">
  &nbsp;
  <img src="docs/images/eew_pcb_3d.png" height="260" alt="3D view of the sensor HAT">
  <br><sub>Left: a finished sensor in its enclosure, with the geophone below the HAT. Right: 3D view of the HAT.</sub>
</p>

## Results

| Test | Result |
|---|---|
| **Real earthquake:** Mw 5.4, 9 Jan 2026, recorded in Wellington, NZ, 155 km from the epicentre | Peak ground acceleration within **~5 %** of a co-located Raspberry Shake 4D on all three axes (e.g. vertical 0.0178 vs 0.0183 m/s²) |
| Noise at rest, 60 min, against a Raspberry Shake 4D | RMS noise **40–75 % lower** on all three axes |
| Sine sweep 0.1–20 Hz on a commercial shake table | Frequency tracked at every test point; correlation up to r = 0.987, lag ≤ 150 ms |
| Historical earthquakes replayed on the shake table (El Centro, Kobe, Northridge, Cape Mendocino) | Correlation with the reference **r = 0.949–0.995** |

The 9 January comparison used a Raspberry Shake station's data downloaded over FDSN and aligned with the prototype's recording.

Prototype recording of the 9 January 2026 Mw 5.4 earthquake (0.1–25 Hz), one plot per channel:

<p align="center">
  <img src="docs/images/real_eq_enz.png" alt="Prototype vertical (ENZ) acceleration during the 9 January 2026 earthquake">
  <br><sub>Vertical (ENZ)</sub>
</p>

<p align="center">
  <img src="docs/images/real_eq_enn.png" alt="Prototype north (ENN) acceleration during the 9 January 2026 earthquake">
  <br><sub>North (ENN)</sub>
</p>

<p align="center">
  <img src="docs/images/real_eq_ene.png" alt="Prototype east (ENE) acceleration during the 9 January 2026 earthquake">
  <br><sub>East (ENE)</sub>
</p>

## Signal chain

```mermaid
flowchart LR
    G["4.5 Hz geophone<br/>(vertical velocity)"] --> IA["Low-noise<br/>instrumentation amp"] --> F1["Sallen-Key LPF<br/>fc ≈ 50 Hz"] --> A1["24-bit ΔΣ ADC"]
    X["3-axis MEMS<br/>accelerometer"] --> F2["3× Sallen-Key LPF<br/>fc ≈ 50 Hz"] --> A2["3× 24-bit ΔΣ ADC"]
    CLK["Shared MEMS clock<br/>common START"] -.-> A1 & A2
    A1 & A2 -->|"SPI"| PI["Raspberry Pi<br/>driver · calibration · timestamps"]
    PI --> UDP["UDP stream<br/>to CRISiSLab servers"]
    PI --> WEB["Web dashboard<br/>(WebSocket)"]
    PI --> DB["Local storage<br/>24 h rolling"]
```

- **Simultaneous sampling:** four 24-bit ΔΣ converters (one per channel) run from one clock and start on one shared command. All four samples in a frame are therefore taken at the same instant, at 100 samples/s per channel.
- **Analog front end:** zero-drift op-amp Sallen-Key anti-alias filters on every channel. The geophone has its own low-noise instrumentation amplifier with input clamping.
- **Board:** 65 × 56 mm Raspberry Pi HAT, 4 layers. The analog front end is laid out apart from the digital SPI section.
- **Software on the Pi:** SPI driver, calibration to m/s², timestamping, UDP streaming, a web dashboard and miniSEED/StationXML export. Channel names follow the SEED convention (EHZ, ENZ, ENN, ENE), so the output can be compared channel-for-channel with a Raspberry Shake.

## Design evolution

1. **Stage 1:** a MEMS accelerometer into one multiplexed 24-bit ADC, with one microcontroller for sampling and a separate Wi-Fi module for networking. It could not reach the target rate, and sampling the axes one after another skewed their timing.

   <img src="docs/images/stage1_prototype.jpg" width="300" alt="Assembled stage 1 prototype board in its enclosure">
2. **Stage 2 (this design):** one ADC per channel, synchronised, on a Raspberry Pi HAT. Two variants: accelerometer-only for high-intensity zones, and hybrid accelerometer + geophone for weaker, low-frequency motion.
3. **Next: standalone wireless node.** A 4-layer Wi-Fi MCU board (MEMS accelerometer, three 24-bit ADCs, USB-C) for a master–slave structural-health-monitoring network. Each node streams over MQTT to a Raspberry Pi that runs the FFT.

## Wireless structural-health-monitoring node

The standalone version of the sensor, built for monitoring buildings. Each node has its own Wi-Fi microcontroller, a 3-axis MEMS accelerometer and 24-bit ADCs. It streams vibration data over MQTT to a Raspberry Pi master, which analyses it and runs the FFT. Ten boards were fabricated.

## Three-axis shake table

A low-cost table that shakes in X, Y and Z, used to test and validate the sensors. It has three stacked plates on linear guides, each driven by its own DC motor. I built the motor-drive electronics, and the table was characterised against a Raspberry Shake 4D.

## My role

- Designed the sensor hardware: schematic, analog front end, 4-layer PCB layout in Altium, and board bring-up.
- Wrote the Python processing for filtering and event detection.
- Built the motor-drive electronics for a low-cost three-axis shake table used in early testing.
- Ran the comparisons against reference instruments.

## Publications

- D. Sashik, A. Iddamalgoda, N. Manchanayake, R. Prasanna and P. K. W. Abeygunawardhana, [*Low-Cost, High-Precision Vibration Analysis: Enhancing SHM and Seismic Data Acquisition Systems*](https://doi.org/10.1109/TENSYMP63728.2025.11145000), 2025 IEEE Region 10 Symposium (TENSYMP).
- A. Iddamalgoda, D. Sashik, A. Jayakody, N. Manchanayake, R. Prasanna and P. K. W. Abeygunawardhana, *Advanced Three-Axis Shake Table System for Comprehensive Earthquake Simulation and Structural Dynamics Research*, IEEE TENCON 2025.
