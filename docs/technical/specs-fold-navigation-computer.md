---
title: "FNC-3 Fold Navigation Computer Specifications"
document_type: equipment_specification
specification_id: TFA-SPEC-FNC3-100
classification: UNCLASSIFIED
date_issued: 1 September 2248 STC
revision: 6.0 (updated 8 May 2362)
issuing_authority: TFA Engineering Division, Navigation Systems Branch
manufacturer: TransPacific Aerospace (under TFA license)
in_universe_author: Navigation Systems Branch Technical Publications
keywords: [fold navigation, FNC-3, navigation computer, fold corridor, transit planning]
---

# FNC-3 Fold Navigation Computer

## Technical Specifications — Revision 6.0

---

## 1. System Overview

The FNC-3 Fold Navigation Computer is the primary navigation system for Mark-II and Mark-III foldstream vessels. It performs all functions required for fold transit planning, execution, and monitoring: corridor calculation, fold geometry optimization, exotic matter consumption planning, hazard avoidance, and real-time course correction during transit.

The FNC-3 supersedes the FNC-2 (Mark-I standard) and is backward-compatible with Mark-I engine interfaces. It is mandatory equipment on all Mark-II and Mark-III vessels and has been retrofitted to most active Mark-I vessels.

## 2. Core Functions

### 2.1 Corridor Calculation
Computes optimal fold corridors between origin and destination, accounting for:
- Gravity well exclusion zones (0.5 AU for Mark-I, 0.3 AU for Mark-II, 0.2 AU for Mark-III)
- Known spacetime anomalies (fold ghost signatures, residual interdiction zones, corridor saturation)
- Fold wake traffic (avoids recently used corridors where wake hasn't dissipated)
- Exotic matter consumption optimization (minimum-fuel vs. minimum-time routing)

### 2.2 Fold Geometry Optimization
Calculates the optimal fold envelope geometry for the current engine configuration, vessel mass, and corridor conditions. Interfaces with the Fold Envelope Monitoring System (FEMS) to adjust geometry in real-time during transit.

### 2.3 Hazard Detection
Monitors sensor inputs during transit for:
- Active foldstream interdiction fields (automatic fold abort if detected)
- Unexpected gravity sources (rogue bodies, uncharted objects)
- Fold ghost signatures (alert and avoidance per TFA-SA-2280-006)
- Other vessel fold wakes (collision avoidance)

### 2.4 Multi-Fold Sequencing
For long-range transits requiring multiple fold sequences, the FNC-3 plans the complete sequence including:
- Waypoint selection for fold termination and re-initiation
- Cooldown period scheduling
- Exotic matter budgeting across all sequences
- Contingency waypoints in case of emergency fold termination

## 3. Hardware Specifications

| Parameter | Value |
|---|---|
| **Processing architecture** | Triple-redundant, error-correcting (TMR design) |
| **Processing speed** | 4.2 x 10^15 operations per second |
| **Memory** | 2.4 petabytes (corridor database + operational) |
| **Star catalog** | 847 million objects to magnitude 22 |
| **Corridor database** | 12,400 pre-calculated corridors + real-time calculation capability |
| **Update frequency** | Corridor database updated via QEC quarterly; star catalog updated annually |
| **Physical dimensions** | 1.8m x 1.2m x 0.8m (main unit) |
| **Mass** | 480 kg |
| **Power consumption** | 6.2 kW (normal), 12 kW (corridor calculation peak) |
| **Operating temperature** | 10–35C (liquid-cooled) |
| **Service life** | 50 years (hardware), software updates ongoing |

## 4. Interfaces

| Interface | Connection |
|---|---|
| **Foldstream Engine** | Direct data bus; provides fold geometry commands, receives engine telemetry |
| **FEMS** | Bidirectional; receives envelope data, sends geometry corrections |
| **Sensor array** | Receives all navigational sensor data (star trackers, gravity sensors, fold wake detectors) |
| **QEC** | Receives corridor updates, transmits navigation logs |
| **Bridge display** | Provides real-time navigation display to commanding officer and navigation officer |
| **Engineering station** | Provides engine interface data and diagnostic information |

## 5. Operating Modes

- **Planning:** Pre-transit corridor calculation and mission planning. Full interactive interface for navigation officer.
- **Transit:** Real-time navigation during fold sequence. Automated operation with manual override capability.
- **Emergency:** Automatic fold termination and safe-exit calculations. Activates when hazard detection triggers or engine anomaly is reported.
- **Diagnostic:** Full system self-test and calibration. Requires 2 hours; recommended every 1,000 hours of operation.

## 6. Accuracy

| Parameter | FNC-3 (Mark-II) | FNC-3 (Mark-III, firmware 6.0) |
|---|---|---|
| **Termination accuracy (10 ly transit)** | +/- 0.0005 AU | +/- 0.0001 AU |
| **Termination accuracy (50 ly transit)** | +/- 0.002 AU | +/- 0.0005 AU |
| **Termination accuracy (200 ly transit)** | N/A (beyond Mark-II range) | +/- 0.003 AU |
| **Exotic matter consumption prediction** | +/- 3% of actual | +/- 1% of actual |
| **Transit time prediction** | +/- 0.5% of actual | +/- 0.1% of actual |

## 7. Known Limitations

- The FNC-3 may generate erratic corridor predictions when processing Fold Ghost sensor data. [See: technical/safety-alert-fold-ghost-proximity-2280.md]
- Residual interdiction fields can trigger false interdiction detection alarms. [See: technical/safety-alert-interdiction-residual-field-2265.md]
- Corridor database must be updated regularly; outdated corridors may route through saturated vectors. [See: technical/safety-alert-fold-corridor-instability-2205.md]

## 8. Manufacturer

TransPacific Aerospace, Division of Nexus Corporate Consortium
Primary facility: Singapore Aerospace Complex, Earth

---

*Filed under: TFA Equipment Specifications Archive*
*[See: technical/navigation-fold-corridor-charts.md]*
*[See: technical/procedure-fold-transit-checklist.md]*
