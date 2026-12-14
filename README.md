<div align="center">

# Active 2-Axis Gimbal Stabilization System

**Hybrid passive-active vibration isolation and fuzzy-logic stabilization architecture for armored vehicle-mounted electro-optical (EO) payloads.**

[![Program](https://img.shields.io/badge/Program-T%C3%9CB%C4%B0TAK%202209--A-C8102E?style=flat-square)](https://github.com/ugurtemur/active-2axis-gimbal-stabilization)
[![CAD](https://img.shields.io/badge/CAD-SOLIDWORKS%202025-E2231A?style=flat-square&logo=dassaultsystemes&logoColor=white)](https://github.com/ugurtemur/active-2axis-gimbal-stabilization)
[![Control](https://img.shields.io/badge/Control-MATLAB%20%2F%20Simulink%20%2B%20Fuzzy%20Logic-0076A8?style=flat-square)](https://github.com/ugurtemur/active-2axis-gimbal-stabilization)
[![FEA](https://img.shields.io/badge/FEA-ANSYS%20%26%20SW%20Simulation-FFB71B?style=flat-square)](https://github.com/ugurtemur/active-2axis-gimbal-stabilization)
[![Status](https://img.shields.io/badge/Status-Active%20Research%20(Beta__v1.0)-2EA44F?style=flat-square)](https://github.com/ugurtemur/active-2axis-gimbal-stabilization)

*Hybrid mechanical damping (120° wire rope isolators) paired with CoG-aligned 2-axis Pitch/Roll actuation and closed-loop Fuzzy Logic control.*

[System Overview](#system-overview) · [Technical Specifications](#technical-specifications) · [Architecture](#hybrid-stabilization-architecture) · [CAD-to-Simulink Pipeline](#cad-to-simulink-workflow) · [Roadmap](#engineering-roadmap)

</div>

---

> **Research IP Notice:** This repository documents the system architecture, mechanical design specifications (`Beta_v1.0`), control methodology, and milestone progress of an active **TÜBİTAK 2209-A** undergraduate research project. Native `.SLDPRT`/`.SLDASM` CAD assemblies and proprietary Simulink controller models are kept private during the active development and evaluation phase.

---

## System Overview

Electro-optical (EO) payloads mounted on armored vehicles experience severe multi-axis terrain vibrations, chassis pitch/roll excitations, and high-G shock transients that degrade optical targeting and tracking stability. Conventional linear PID controllers struggle when nonlinear friction, backlash, and abrupt off-road disturbances occur simultaneously.

This project implements a **two-stage hybrid stabilization approach**:
1. **Passive Isolation Stage:** Three **120°-spaced steel wire rope isolators** mounted on a hexagonal base chassis attenuate high-frequency structural vibrations and absorb multi-G chassis shocks before they reach the gimbal frame.
2. **Active Stabilization Stage:** A dynamically balanced **2-axis (Pitch / Roll)** gimbal driven by **NEMA 17** actuators and timing belt transmission compensates for low-frequency angular disturbances using IMU feedback and a **Fuzzy Logic Controller** designed in MATLAB/Simulink.

<!--
## Visual Showcase (Uncomment after uploading renders to docs/)

| Beta_v1.0 Mechanical Assembly | Exploded / Isolator Layout | Simulink Control Response |
| :---: | :---: | :---: |
| ![Beta v1.0 Assembly](docs/gimbal_beta_v1_iso.png) | ![Wire Rope Isolators](docs/gimbal_isolators.png) | ![Simulink Response](docs/simulink_fuzzy_response.png) |
| *2-axis Pitch/Roll assembly (~3.23 kg, Al 6061-T6 & AISI 304)* | *Hexagonal base chassis with 3× 120° wire rope isolators* | *Fuzzy Logic vs. baseline disturbance rejection* |
-->

---

## Technical Specifications (`Beta_v1.0`)

| Parameter | Specification / Design Choice |
| :--- | :--- |
| **Stabilization Topology** | Hybrid Passive-Active, 2-Axis (**Pitch & Roll**) |
| **Target Stability** | Sub-milliradian line-of-sight (LOS) stabilization under off-road excitation |
| **Total Assembly Mass** | **~3.23 kg** (`Beta_v1.0` full CAD assembly) |
| **Primary Structural Materials** | **Aluminum 6061-T6** (frames, yokes, hexagonal base) & **AISI 304 Stainless Steel** (shafts, fasteners, isolator hardware) |
| **Passive Damping Stage** | **3× Wire Rope Isolators** arranged symmetrically at **120°** intervals on the hexagonal base chassis |
| **Actuation & Transmission** | **NEMA 17** stepper motors with **timing belt (triger)** transmission and low-friction bearings |
| **Dynamic Balancing** | Pitch and Roll rotation axes intersect directly at the EO payload **Center of Gravity (CoG)** to minimize static unbalance and cross-coupled inertia terms |
| **Orientation Sensing** | **IMU / Rate Gyro** rigidly mounted flat and parallel to the optical axis on the inner pitch gimbal |
| **Control Architecture** | **Fuzzy Logic Controller** (MATLAB / Simulink & Fuzzy Logic Toolbox) |
| **CAE & Verification Stack** | SOLIDWORKS 2025, MATLAB/Simulink, Simscape Multibody, ANSYS & SOLIDWORKS Simulation (Static / Modal FEA) |

---

## Hybrid Stabilization Architecture

```text
  Armored Vehicle Chassis Disturbances (Off-Road Vibration & Multi-G Shock)
                                    │
                                    ▼
                 ┌─────────────────────────────────────┐
                 │      PASSIVE ISOLATION STAGE        │
                 │  Hexagonal Base + 3× 120° Wire Rope │
                 │  Isolators (High-Freq & Shock Cut)  │
                 └──────────────────┬──────────────────┘
                                    │ Attenuated Base Excitation
                                    ▼
                 ┌─────────────────────────────────────┐
                 │    ACTIVE 2-AXIS GIMBAL (Beta_v1)   │
                 │  Outer Roll Yoke & Inner Pitch Frame│
                 │  NEMA 17 + Timing Belt Transmission │
                 └──────────────────┬──────────────────┘
                                    │
            Inner-Gimbal IMU        │        Control Torque / Drive Cmd
        ┌───────────────────────────┴───────────────────────────┐
        ▼                                                       │
  Angular Error (e) & Rate (de/dt) ──► ┌──────────────────────┐ │
                                       │ Fuzzy Logic Control  ├─┘
                                       │  (MATLAB / Simulink) │
                                       └──────────────────────┘
