# Ducted Propeller with Thrust Vectoring

### Experimental Investigation of a Lab-Scale Ducted Propulsion System

**Course:** Aerodynamics Lab II  
**Institution:** Indian Institute of Technology Kharagpur

**Authors:** Vinayak Bhadra, Yogesh Sahu, Yugam Jain, Anuj Mangaj

---

## Overview

This project investigates the aerodynamic performance and thrust-vectoring characteristics of a lab-scale ducted propeller system. The setup uses a 3D-printed duct and a two-stage swivel elbow nozzle arrangement to redirect the propeller's exhaust flow.

The primary objective was to experimentally investigate how different combinations of nozzle joint angles influence axial thrust and lateral force at different throttle settings.

## System Configuration

| Component | Specification |
|---|---|
| Propeller | 6-inch, three-blade |
| Propeller pitch | 3 inches |
| Motor | A2212, 1000 kV BLDC |
| Duct | 3D-printed PLA |
| Duct throat diameter | 154.4 mm |
| Propeller tip clearance | 1.0 mm |
| Vectoring mechanism | Two swivel elbow joints |
| Joint actuation | MG90S servo motors |
| Joint angular range | −30° to +30° |
| Additional components | Motor spider and safety grille |

## Experimental Setup

### Ducted Propeller Assembly
![Ducted Propeller Assembly](images/ducted_propeller_assembly.png)

### Experimental Test Rig
![Experimental Test Rig](images/experimental_test_rig.png)

## Experimental Methodology

The experimental investigation covered nine combinations of the two nozzle joint angles:

- Joint 1: −30°, 0°, +30°
- Joint 2: −30°, 0°, +30°

Each configuration was tested at three throttle settings:

- 50%
- 75%
- 100%

A load-cell-based test rig was used to measure axial thrust and lateral force. The propulsion unit was remounted at 90° to measure the lateral force separately. The resultant force was therefore evaluated using measurements from separate runs, assuming sufficient run-to-run repeatability.

## Experimental Results

Selected measurements at 100% throttle:

| Joint 1 | Joint 2 | Axial thrust (gf) | Lateral force (gf) |
|---:|---:|---:|---:|
| 0° | 0° | 750 | 8 |
| +30° | 0° | 620 | 336 |
| −30° | 0° | 613 | −317 |
| +30° | +30° | 379 | 546 |
| −30° | −30° | 372 | −521 |
| +30° | −30° | 632 | 17 |
| −30° | +30° | 629 | −2 |

**Key observations:**

- The undeflected configuration produced the highest measured axial thrust: 750 gf.
- The +30°, +30° configuration produced the largest measured lateral force magnitude: 546 gf.
- Opposing joint angles produced relatively small lateral forces compared with configurations where both joints were deflected in the same direction.
- Joint commands do not translate directly into equivalent flow-deflection angles or lateral forces.

*Note: The reported force values are experimental measurements, not BEMT or simulation outputs.*

## Theoretical Analysis

The theoretical component provides an aerodynamic framework for interpreting the experimental behaviour. Geometry-derived and scaled operating-point estimates are distinguished from the measured load-cell results.

The analysis considers:

- Propeller and duct flow behaviour.
- Momentum-based thrust estimation.
- Nozzle-induced flow redirection.
- Effects of joint-angle combinations on the force components.

## Limitations

- Axial thrust and lateral force were measured separately rather than simultaneously.
- The resultant force calculation assumes repeatability between runs.
- Measurement uncertainty was not independently quantified.
- Bare-propeller and grille-fitted comparison configurations were not experimentally tested.
- Direct RPM and electrical power measurements would improve the validation of theoretical estimates.

## Repository Structure

```text
Ducted-Propeller-Thrust-Vectoring/
├── README.md
├── LICENSE
├── report/
│   └── Ducted_Propeller_Thrust_Vectoring_Report.pdf
├── images/
├── src/
└── data/
```

## Future Scope

- Simultaneous multi-axis force measurement.
- Direct RPM, voltage and current measurements.
- Improved characterization of nozzle flow turning.
- CFD-based analysis of duct and nozzle geometry.
- Optimization of joint-angle combinations for improved thrust-vectoring performance.

## Project Report

The project report is available in the [`report/`](report/) directory.

---

**Project domain:** Experimental Aerodynamics · Propulsion Systems · Thrust Vectoring
