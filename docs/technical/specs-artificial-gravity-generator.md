---
title: "AG-2 Artificial Gravity Generator Specifications"
document_type: equipment_specification
specification_id: TFA-SPEC-AG2-100
classification: UNCLASSIFIED
date_issued: 14 June 2240 STC
revision: 3.0 (updated 20 September 2358)
issuing_authority: TFA Engineering Division, Habitability Systems Branch
manufacturer: Baltic Energy Group
in_universe_author: Habitability Systems Branch Technical Publications
keywords: [artificial gravity, AG-2, rotational gravity, station, habitability]
---

# AG-2 Artificial Gravity Generator

## Technical Specifications — Revision 3.0

---

## 1. System Overview

The AG-2 Artificial Gravity Generator provides centripetal acceleration to rotating space station sections, simulating gravitational force for crew comfort and health. The AG-2 does not generate "true" artificial gravity (no technology in the Foldstream Epoch can do this) — it drives and maintains the rotation of station habitation modules, creating centripetal acceleration that occupants experience as gravity.

**Important distinction:** Foldstream vessels in transit do not have artificial gravity. During fold transit, the fold envelope creates a locally flat spacetime region around the vessel — the crew experiences microgravity. Only stations and large non-transiting structures use rotational gravity. Shipboard crews rely on exercise regimens and medical countermeasures to mitigate microgravity effects during extended missions.

## 2. Operating Principle

The AG-2 drives the rotation of a toroidal or cylindrical habitat section around a central hub. Rotation speed is calibrated to produce the desired centripetal acceleration at the habitation deck. The relationship between rotation rate and apparent gravity follows: a = omega^2 * r, where a is the centripetal acceleration, omega is the angular velocity, and r is the radius from the rotation axis.

## 3. Specifications

| Parameter | Value |
|---|---|
| **Maximum habitation section diameter** | 4,000 meters |
| **Minimum habitation section diameter** | 200 meters (below this, Coriolis effects cause motion sickness) |
| **Gravity range** | 0.1g to 1.2g (adjustable) |
| **Gravity uniformity** | +/- 0.5% across habitation deck at design radius |
| **Rotation rate (at 0.8g, 3.2 km diameter)** | 0.70 RPM (Helix Station configuration) |
| **Spin-up time (from stationary to operational)** | 48 hours (gradual acceleration to prevent structural stress) |
| **Spin-down time** | 48 hours (emergency: 4 hours with structural risk) |
| **Drive type** | Electromagnetic torque motors (8 units per installation) |
| **Total drive power (Helix Station class)** | 12 MW |
| **Steady-state power (maintaining rotation against friction)** | 800 kW |
| **Bearing type** | Magnetic levitation (frictionless primary) + mechanical backup |
| **Bearing lifespan** | 50 years (magnetic), 10 years (mechanical backup) |
| **System mass** | 2,400 tonnes (Helix Station class installation) |

## 4. Design Considerations

### 4.1 Coriolis Effects
Rotation produces Coriolis forces that affect moving objects and occupants. At the rotation rates used by large stations (< 2 RPM), Coriolis effects are manageable but noticeable:
- Walking along the direction of rotation feels slightly lighter; walking against rotation feels heavier.
- Objects dropped fall in a slight curve rather than straight down.
- Throwing or kicking objects requires adjustment.
- New arrivals typically acclimate within 3–5 days.

### 4.2 Gravity Gradient
Gravity varies with distance from the rotation axis. At Helix Station (1.6 km radius), gravity decreases by approximately 0.5% per 8 meters toward the hub. Multi-story buildings are oriented with "up" toward the hub, so upper floors experience slightly lower gravity.

### 4.3 Hub Operations
The central hub of a rotating station is in microgravity. Docking operations, cargo transfer, and some manufacturing processes are conducted in the hub. Crew transition between the rotating section and the hub through pressurized spoke corridors equipped with gradual gravity transition zones.

## 5. Safety Systems

- **Rotation monitoring:** Continuous measurement of rotation rate, bearing temperature, and structural stress.
- **Automatic speed regulation:** Maintains constant gravity despite mass changes (docking vessels, cargo movement).
- **Emergency braking:** Can halt rotation in 4 hours if catastrophic structural failure is detected. This subjects the station to significant deceleration stress — emergency braking is a last resort.
- **Bearing failure response:** If primary magnetic bearings fail, mechanical backup bearings engage automatically. Mechanical bearings generate friction heat and have limited lifespan — rotation must be halted for repair within 72 hours.

## 6. Installations

| Station | Diameter | Gravity Setting | AG-2 Units |
|---|---|---|---|
| Helix Station | 3,200 m | 0.8g | 1 (8 drive motors) |
| Crucible-I | 400 m | 0.6g | 1 (4 drive motors) |
| Crucible-II | 450 m | 0.6g | 1 (4 drive motors) |
| Threshold Station | 1,800 m | 0.9g | 1 (8 drive motors) |
| FTF-1 (research section) | 200 m | 0.3g | 1 (2 drive motors) |

## 7. Manufacturer

Baltic Energy Group, Division of Nexus Corporate Consortium
Primary facility: Earth orbital manufacturing complex, L1

---

*Filed under: TFA Equipment Specifications Archive*
*[See: technical/engineering-specifications-helix-station.md]*
