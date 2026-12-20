# Frequency Response Analysis (FRA) for Detection of Transformer Mechanical Deformation

**Course:** Electrical Machines (EE-346) — Section A  
**Institution:** Department of Electrical Engineering, NED University of Engineering and Technology (NEDUET), Karachi  
**Semester:** Fall 2026 (5th Semester) | **Batch:** 2024 (Third Year)  
**Submitted to:** Dr. Ghani Abro  
**Date of Submission:** 14 November 2026

## Overview

This repository documents a technical study and literature review on **Sweep Frequency Response Analysis (SFRA/FRA)** as a non-invasive diagnostic tool for detecting mechanical deformation in oil-immersed power transformers. It covers the physical principle of transfer function measurement, fault-specific frequency regions, fingerprint comparison and correlation indices, repeatability constraints, and international testing standards.

> **Note:** This is a literature and standards-based technical study. The FRA magnitude plots shown in the report for fault and comparison illustrations are schematic/simulated curves for explanation—not raw field measurements.

## Core Principles

A power transformer behaves as a distributed network of resistances ($R$), inductances ($L$), and capacitances ($C$) determined by its winding, core, and lead geometry. In SFRA, a low-voltage sinusoidal signal of constant amplitude is swept across roughly **20 Hz to 1–2 MHz** (per IEC 60076-18: up to 1 MHz above 72.5 kV, and up to 2 MHz at or below 72.5 kV):

$$H(f) = \frac{V_{\text{out}}(f)}{V_{\text{in}}(f)}, \qquad \text{Magnitude (dB)} = 20 \log_{10} |H(f)|$$

Mechanical deformation alters local $L$ or $C$, shifting the resonant frequencies of the equivalent network:

$$f_r = \frac{1}{2\pi\sqrt{LC}}$$

## Frequency Sub-Bands & Fault Sensitivity

| Frequency Band | Dominant Component | Typical Fault Indications |
| :--- | :--- | :--- |
| **< 2 kHz** | Core, winding inductance | Core deformation or movement, core-ground problems, shorted turns, open circuits |
| **2 – 20 kHz** | Bulk winding / inter-winding | Bulk winding movement, winding-to-winding displacement |
| **20 – 400 kHz** | Main winding | Deformation within the main or tap winding (e.g., buckling, tilting) |
| **400 kHz – 2 MHz** | Main/tap winding, internal leads | Movement of tap winding and leads; ground impedance variations |

## Detectable Mechanical & Electrical Faults

* **Winding Displacement (Axial / Radial):** Alters spacing between winding sections and between HV/LV windings, shifting mid-frequency resonances and peak amplitudes.
* **Winding Buckling:** Local bending or compression from heavy short-circuit forces, causing resonance shifts, amplitude changes, and new/missing resonances.
* **Core Movement:** Changes magnetic reluctance and magnetizing inductance, primarily affecting the low-frequency region (< 2 kHz).
* **Connection Problems:** Loose joints, tap-changer contact issues, or lead faults, causing amplitude damping and high-frequency irregularities.

## Baseline Comparison & Statistical Indices

Because SFRA has no absolute pass/fail threshold, measured traces must be compared against a reference:

| Baseline Type | Reference Used | Confidence |
| :--- | :--- | :---: |
| **Time-based (Own Fingerprint)** | Earlier FRA of the same unit, winding, and tap (ideally FAT/commissioning) | High |
| **Type-based (Sister Unit)** | Identical-design transformer from the same manufacturer | Medium |
| **Phase-to-phase (Construction-based)** | Phases A, B, and C of the same winding (accounting for centre-phase LF difference) | Medium-low |

Band-wise numerical indices support visual interpretation:

$$\rho_{XY} = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \cdot \sum (y_i - \bar{y})^2}}, \qquad R_{XY} = -\log_{10}(1 - \rho_{XY})$$

In the **DL/T 911** relative factor ($R_{XY}$) guidelines for the low band: $R \ge 2.0$ indicates normal, $1.0\text{–}2.0$ slight, $0.6\text{–}1.0$ obvious, and $< 0.6$ severe deformation. Per IEEE C57.149 and CIGRE TB 342, numerical indices assist—but do not replace—expert judgement.

## International Standards & Test Configurations

* **IEEE C57.149 (2012 / revised 2024):** Application and interpretation guide for oil-immersed transformers, winding setups, and false-positive troubleshooting.
* **IEC 60076-18:2012:** Equipment requirements (dynamic range $>100\text{ dB}$, $50\ \Omega$ output impedance), measurement technique, and standardized data formats (XML/CSV).
* **CIGRE TB 342 (2008) & TB 812 (2020):** Mechanical-condition assessment and advances in FRA interpretation.

**Standard Test Connections:**
1. **End-to-End Open Circuit:** Signal injected at one terminal and measured at the other end of the same winding with all other windings open.
2. **End-to-End Short Circuit:** Adjacent winding terminals short-circuited to suppress core influence and isolate leakage flux paths.
3. **Capacitive Inter-Winding:** Signal injected on HV and measured on LV to assess inter-winding clearance and insulation.

## Diagnostic Workflow & Repeatability Controls

1. **Pre-Test Preparation:** Record nameplate data, oil temperature, and tap position; demagnetize the core; disconnect external busbars and surge arresters; use short, low-inductance coaxial ground braids.
2. **Baseline Comparison:** Compare against the FAT/commissioning fingerprint, or phase-to-phase if unavailable.
3. **Band-Wise Analysis:** Inspect LF (< 2 kHz), MF (2–200 kHz), and HF (> 200 kHz) regions separately.
4. **False-Positive Check:** Verify lead routing, grounding continuity, and tap-changer position before declaring a fault.
5. **Decision & Complementary Tests:** Confirm significant deviations with short-circuit impedance, capacitance, and excitation-current tests prior to internal inspection.

## Key Case Examples Referenced

From IEC 60076-18 Annex B:
* **Fig. B.18:** Tap winding partial axial collapse and localized inter-turn short-circuit.
* **Fig. B.19:** LV winding axial collapse due to clamping failure (after Buchholz alarm vs. seven years earlier).
* **Fig. B.20:** Tap winding conductor tilting.

## Group Members & Contributions

| Name | Roll No. | Contribution |
| :--- | :---: | :--- |
| **Maha Tariq** | `EE-24023` | Introduction (principle of SFRA/FRA); Transfer Function Measurement and Detection |
| **Fareena Azeem Khan** | `EE-24002` | Introduction (principle of SFRA/FRA); Transfer Function Measurement and Detection |
| **Sania Tariq** | `EE-24027` | Fingerprint Comparison and Challenges |
| **Maliha Seemi Anwar** | `EE-24004` | Standards, Diagnostics & Case Analysis |

## Primary References

1. IEEE Std C57.149-2012, *IEEE Guide for the Application and Interpretation of Frequency Response Analysis for Oil-Immersed Transformers*.
2. IEC Std 60076-18:2012, *Power Transformers – Part 18: Measurement of Frequency Response*.
3. CIGRE WG A2.26, *Mechanical-condition assessment of transformer windings using FRA*, Tech. Brochure 342, 2008.
4. CIGRE WG A2.53, *Advances in the interpretation of transformer FRA*, Tech. Brochure 812, 2020.
5. DL/T 911, *Frequency Response Analysis on Winding Deformation of Power Transformers*.
