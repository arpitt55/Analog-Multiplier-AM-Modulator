# Amplitude Modulation & Demodulation using Analog Multipliers

## 📌 Project Overview
This project implements a **coherent Amplitude Modulation (AM) and Demodulation system** using analog multipliers. Unlike standard diode-based envelope detectors, this design utilizes a **Gilbert Cell topology** (variable transconductance multiplier) to achieve superior linearity and signal fidelity.

The circuit was designed and simulated to demonstrate the multiplication of a message signal with a local carrier, followed by successful baseband recovery via low-pass filtering.

## ⚙️ Theory & Implementation
The core of the design is a **discrete analog multiplier** (simplified Gilbert Cell).
* **Modulation:** The circuit generates the AM wave by multiplying the input signal $s(t)$ with a carrier signal $V_{LC}$.
* **Demodulation:** A synchronous detection method is used. The received AM signal is multiplied again by a coherent local carrier, generating sum and difference frequencies. A Low Pass Filter (LPF) removes the high-frequency components to recover the original message.

## 📊 Simulation Results
The project files contain the complete circuit topology and waveform analysis.

### 1. Circuit Design
The design utilizes a transistor-level implementation of the multiplier to verify the $V_{out} = K \cdot V_1 V_2$ relationship.
[**📂 View Circuit Schematic (PDF)**](schematic.pdf)

### 2. Waveform Analysis
This document contains the simulation outputs for both stages:
* **Modulation:** Shows the carrier amplitude varying linearly with the message signal.
* **Demodulation:** Shows the recovered baseband signal (Red) closely matching the input message frequency, demonstrating effective synchronous demodulation.
[**📈 View Waveforms (PDF)**](waveform.pdf)

## 🚀 Advantages Over Envelope Detectors
Based on the comparative analysis performed in this project:
* **[span_0](start_span)Linearity:** The multiplier approach linearizes transistor behavior, minimizing harmonic distortion compared to non-linear diode rectification[span_0](end_span).
* **[span_1](start_span)Versatility:** Capable of demodulating **DSB-SC** (Double Sideband Suppressed Carrier) and **SSB** signals, whereas envelope detectors are limited to standard AM[span_1](end_span).
* **Signal Fidelity:** Significant reduction in DC offsets and noise interference.

## 📂 Files Included
* `schematic.pdf` - High-resolution circuit topology.
* `waveform.pdf` - Combined plots for Modulated and Demodulated signals.
* `Amplitude-Modulation-and-Demodulation-Using-Analog-Multipliers.pdf` - Full project presentation with mathematical derivations.
# Analog-Multiplier-AM-Modulator
Designed a discrete Gilbert Cell-based analog multiplier for coherent Amplitude Modulation and Demodulation. Validated circuit linearity and signal recovery vs. envelope detectors using LTspice.
