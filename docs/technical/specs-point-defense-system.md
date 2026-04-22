---
title: "PD-7 Point Defense System Specifications"
document_type: equipment_specification
specification_id: TFA-SPEC-PD7-100
classification: UNCLASSIFIED
date_issued: 12 April 2250 STC
revision: 2.1 (updated 5 August 2360)
issuing_authority: TFA Engineering Division, Weapons Systems Branch
manufacturer: Sato-Meridian Heavy Industries (under TFA license)
in_universe_author: Engineering Division Technical Publications
keywords: [point defense, PD-7, laser array, weapons systems, defensive armament]
---

# PD-7 Point Defense System

## Technical Specifications — Revision 2.1

---

## 1. System Overview

The PD-7 Point Defense System is the standard automated defensive armament installed on all TFA military vessels and most civilian foldstream vessels of Mark-II generation and later. It provides autonomous detection, tracking, and interception of incoming projectiles, missiles, micro-debris, and small craft within its engagement envelope.

The PD-7 replaces the PD-5 system (in service 2130–2250) with improved tracking speed, increased beam power, and a redesigned fire control computer capable of simultaneously engaging 24 targets (up from 8 on the PD-5).

## 2. System Components

### 2.1 Emitter Turrets
Each PD-7 installation consists of multiple emitter turrets distributed across the vessel's hull to provide overlapping fields of fire. Each turret contains a high-energy laser emitter capable of continuous or pulsed operation.

| Parameter | Value |
|---|---|
| **Turret count (per installation)** | 4 (frigate), 8 (cruiser), 12 (capital ship) |
| **Turret rotation rate** | 360 degrees in 0.4 seconds |
| **Elevation range** | -15 to +90 degrees from hull plane |
| **Laser type** | Free-electron laser, frequency-agile |
| **Beam power (continuous)** | 2.5 MW per turret |
| **Beam power (pulsed, 10ms burst)** | 8 MW per turret |
| **Effective range** | 5,000 km (point target), 500 km (micro-debris) |
| **Beam diameter at 1,000 km** | 0.3 meters |

### 2.2 Sensor Array
Integrated sensor suite providing target detection and tracking data to the fire control computer.

| Parameter | Value |
|---|---|
| **Detection range** | 50,000 km (railgun projectile), 10,000 km (micro-debris) |
| **Tracking capacity** | 128 simultaneous objects |
| **Classification time** | 0.1 seconds (threat assessment per object) |
| **Sensor types** | LIDAR, passive infrared, radar, optical |

### 2.3 Fire Control Computer
Dedicated processing system that manages target prioritization, turret assignment, and firing solutions.

| Parameter | Value |
|---|---|
| **Simultaneous engagements** | 24 targets |
| **Target prioritization algorithm** | Threat-distance-angle weighted (TDA-7) |
| **Engagement decision time** | 15 milliseconds (from detection to firing command) |
| **Manual override** | Yes — weapons officer can designate priority targets or restrict engagement zones |
| **IFF integration** | Full integration with TFA Identification Friend-or-Foe system |

## 3. Performance

| Scenario | Intercept Probability |
|---|---|
| Light railgun projectile at 0.01c, single target | 94% at 3,000 km range |
| Medium railgun projectile at 0.015c, single target | 87% at 2,000 km range |
| Micro-debris field (100+ objects) | 99.7% clearance within engagement envelope |
| Incoming missile (guided) | 78% per engagement (multiple engagements standard) |
| Fold torpedo (upon materialization) | 12% (extremely limited engagement window) |

Note: Fold torpedoes present a unique challenge — they materialize inside the defensive perimeter with near-zero warning time. The PD-7 can engage a fold torpedo only during the 0.3-second window between materialization and detonation. The 12% intercept probability reflects this constraint.

## 4. Power and Installation

| Parameter | Value |
|---|---|
| **Total power consumption (8-turret installation)** | 45 kW (standby), 22 MW (all turrets firing) |
| **Power source** | Vessel main power grid (dedicated bus recommended) |
| **Coolant requirement** | Liquid nitrogen loop, 200 liters per turret |
| **Total system mass (8-turret installation)** | 18 tonnes (turrets, sensors, fire control, cabling) |
| **Installation footprint** | Distributed across hull; fire control unit 2m x 1.5m x 1m |
| **Service life** | 40 years (turrets), 20 years (fire control computer) |

## 5. Operating Modes

- **Standby:** Sensors active, turrets powered down. 15-second activation time.
- **Alert:** Sensors and turrets active, fire control armed. Immediate engagement capability.
- **Autonomous:** Full automatic engagement of all classified threats. Standard for combat and high-risk transit.
- **Semi-Autonomous:** Fire control identifies and tracks targets; weapons officer authorizes each engagement. Used in peacetime and crowded space.
- **Manual:** Weapons officer directly controls individual turrets. Used for precision operations.

## 6. Maintenance

- Laser emitter crystal replacement: every 5,000 hours of firing time or 20 years, whichever comes first.
- Sensor array calibration: every 500 hours of operation.
- Fire control computer firmware updates: as distributed by the Weapons Systems Branch.
- Full system inspection: annually at a certified maintenance facility.

## 7. Manufacturer

Sato-Meridian Heavy Industries, Division of Nexus Corporate Consortium
Primary facility: Caledonia Orbital Yards

---

*Filed under: TFA Equipment Specifications Archive*
*[See: technical/weapons-systems-overview.md]*
*[See: technical/damage-control-manual.md]*
*[See: technical/field-mod-point-defense-tracking-2280.md]*
