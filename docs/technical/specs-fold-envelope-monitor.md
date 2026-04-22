---
title: "Fold Envelope Monitoring System: Technical Specifications"
document_type: equipment_specification
specification_id: TFA-SPEC-FEMS-200
classification: UNCLASSIFIED
date_issued: 1 March 2140 STC
revision: 4.2 (updated 15 January 2360)
issuing_authority: TFA Engineering Division, Instrumentation Branch
manufacturer: TransPacific Aerospace (under TFA license)
in_universe_author: Engineering Division Technical Publications
keywords: [fold envelope, monitoring, FEMS, sensors, instrumentation, transit safety]
---

# Fold Envelope Monitoring System (FEMS)

## Technical Specifications — Revision 4.2

---

## 1. System Overview

The Fold Envelope Monitoring System (FEMS) provides real-time measurement and analysis of the fold envelope geometry during foldstream transit. It is the primary diagnostic instrument for detecting envelope asymmetry, oscillation, distortion, and other anomalies that could indicate containment problems or external interference.

FEMS is mandatory equipment on all certified foldstream vessels. No vessel may initiate a fold sequence without an operational FEMS installation.

## 2. Functional Description

FEMS operates by deploying an array of metric distortion sensors distributed across the exterior hull of the vessel. These sensors measure the local spacetime curvature at their position, allowing the FEMS computer to reconstruct a three-dimensional model of the fold envelope in real time. The model is compared against the predicted envelope geometry (calculated by the fold navigation computer based on engine output and fold corridor parameters), and any deviation triggers an alert.

## 3. Specifications

| Parameter | FEMS-200 (Mark-I vessels) | FEMS-400 (Mark-II vessels) | FEMS-600 (Mark-III vessels) |
|---|---|---|---|
| **Sensor count** | 48 (exterior hull) | 96 (exterior hull) | 192 (exterior hull + 12 boom-mounted) |
| **Measurement frequency** | 100 Hz | 500 Hz | 2,000 Hz |
| **Spatial resolution** | 0.5 meters at hull surface | 0.2 meters at hull surface | 0.05 meters at hull surface |
| **Distortion sensitivity** | 0.1% of envelope diameter | 0.01% of envelope diameter | 0.001% of envelope diameter |
| **Alert latency** | 200 milliseconds | 50 milliseconds | 10 milliseconds |
| **Processing unit** | FEMS-CPU-200 (dedicated) | FEMS-CPU-400 (dedicated) | FEMS-CPU-600 (dedicated, triple redundant) |
| **Data output** | Envelope geometry model, deviation alerts, trend analysis | Same + predictive modeling | Same + harmonic analysis, resonance monitoring |
| **Operating modes** | Standard, Alert, Diagnostic | Standard, Alert, Diagnostic, High-Resolution | Standard, Alert, Diagnostic, High-Resolution, Resonance Track |
| **Power consumption** | 2.4 kW | 4.8 kW | 3.1 kW (efficiency gains) |
| **Mass** | 120 kg (sensors + processor) | 210 kg | 180 kg (materials advance) |
| **Service life** | 25 years | 30 years | 50 years |
| **Calibration interval** | 500 hours of operation | 500 hours of operation | 1,000 hours of operation |

## 4. Operating Modes

### 4.1 Standard Mode
Continuous monitoring at normal measurement frequency. Alerts generated when envelope deviation exceeds 0.5% of predicted geometry. Default mode for routine transits.

### 4.2 Alert Mode
Increased monitoring sensitivity. Alerts generated at 0.05% deviation (FEMS-200) or 0.01% deviation (FEMS-400/600). Activated automatically when anomalous conditions are detected, or manually by the engineering officer.

### 4.3 Diagnostic Mode
Full sensor data recorded at maximum resolution for post-transit analysis. Increases data storage consumption by approximately 400%. Used during test transits, after anomalous events, or when ordered by Fleet Command.

### 4.4 High-Resolution Mode (FEMS-400/600 Only)
Maximum measurement frequency engaged. Provides sub-millisecond envelope geometry updates. Used during fold initiation and termination phases, when the envelope is most unstable.

### 4.5 Resonance Track Mode (FEMS-600 Only)
Specialized mode for Mark-III vessels. Monitors the harmonic relationship between the RMLC containment lattice and the fold envelope geometry, tracking resonant streaming stability. Designed in response to the RMLC calibration drift issue. [See: technical/safety-alert-mark-iii-calibration-drift-2358.md]

## 5. Alert Classifications

| Alert Level | Condition | Required Response |
|---|---|---|
| **GREEN** | Deviation < 0.1% | Normal operations |
| **YELLOW** | Deviation 0.1% – 0.5% | Engineering officer notified; increased monitoring |
| **ORANGE** | Deviation 0.5% – 2.0% | Captain notified; evaluate fold termination |
| **RED** | Deviation > 2.0% | IMMEDIATE fold termination or engine shutdown |
| **BLACK** | Envelope asymmetry detected | AUTOMATIC emergency engine shutdown (0.08 – 0.3 seconds depending on engine mark) |

## 6. Installation Requirements

- Sensors must be distributed symmetrically across the hull exterior with no sensor gap exceeding 4 meters (FEMS-200), 2 meters (FEMS-400), or 1 meter (FEMS-600).
- Boom-mounted sensors (FEMS-600) extend 15 meters from the hull on retractable booms, providing measurement points outside the hull boundary layer.
- The FEMS processing unit must be installed in a vibration-isolated mounting within the engineering section, with dedicated power supply and independent cooling.
- Data connections to the bridge, engineering station, and fold navigation computer are required.

## 7. Maintenance

- Exterior sensors require inspection every 500 hours of operation for radiation damage and micro-debris impact.
- Calibration against reference metric distortion standards every 500/1,000 hours (see specifications table).
- Processing unit firmware updates distributed via QEC by the Engineering Division as available.
- Full system overhaul every 10 years at a certified maintenance facility.

## 8. Manufacturer

TransPacific Aerospace, Division of Nexus Corporate Consortium
Singapore, Earth / Caledonia Orbital Yards

---

*Filed under: TFA Equipment Specifications Archive*
*[See: technical/mark-i-operations-manual.md]*
*[See: technical/mark-ii-operations-manual.md]*
*[See: technical/mark-iii-technical-brief.md]*
*[See: technical/safety-alert-fold-envelope-oscillation-2135.md]*
