# Active 2-Axis Gimbal Stabilization (Engineering Workflow)

> **TÜBİTAK & TUSAŞ Lift-Up Research Project** — Design, vibration isolation, and fuzzy-logic active stabilization workflow for armored vehicle-mounted electro-optical (EO) payloads.

*(Note: Raw CAD assemblies and proprietary control models are kept private during the active research phase. This repository documents the system architecture, engineering workflow, and milestone progress.)*

---

## System Architecture & Closed-Loop Workflow

```text
  Terrain Vibration & Disturbances (Armored Vehicle Chassis)
                              │
                              ▼
             [ Passive Isolation Stage ]
       3× 120°-Spaced Wire Rope Isolators (Base Chassis)
                              │
                              ▼
             [ Active 2-Axis Gimbal Stage ]
        Pitch / Roll Axes  ◄──  NEMA 17 Actuators
                              │
           IMU Feedback       │       Control Torque / Step Cmd
        ┌─────────────────────┴─────────────────────┐
        ▼                                           │
  Error (e) & Rate (de/dt) ──► [ Fuzzy Logic Controller ] ──┘
                               (MATLAB / Simulink)
