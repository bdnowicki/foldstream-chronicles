---
title: "Interstellar Emergency Beacon: Technical Specifications"
document_type: equipment_specification
specification_id: TFA-SPEC-IEB-100
classification: UNCLASSIFIED
date_issued: 20 January 2145 STC
revision: 4.0 (updated 1 December 2355)
issuing_authority: TFA Fleet Command, Search and Rescue Division
manufacturer: TransPacific Aerospace
in_universe_author: Search and Rescue Division Technical Publications
keywords: [emergency beacon, distress signal, search and rescue, IEB, interstellar]
---

# Interstellar Emergency Beacon (IEB)

## Technical Specifications — Revision 4.0

---

## 1. System Overview

The Interstellar Emergency Beacon (IEB) is a self-contained distress signaling device carried by all foldstream vessels. Upon activation, it transmits a standardized distress signal on multiple frequencies, providing the vessel's identity, position, nature of emergency, and crew status. The IEB is designed to operate autonomously for extended periods in the event that the host vessel is disabled or destroyed.

## 2. Signal Characteristics

### 2.1 Electromagnetic Distress Signal
| Parameter | Value |
|---|---|
| **Frequency bands** | Standard maritime distress (406 MHz), TFA emergency (2.4 GHz), broadband sweep (1–10 GHz) |
| **Transmission power** | 500 watts (pulsed) |
| **Effective range (electromagnetic)** | 2 AU (detection by standard shipboard sensors) |
| **Signal format** | TFA Standard Distress Format (SDF-4): vessel ID, timestamp, coordinates, emergency type code, crew count, life support status |
| **Repetition rate** | Signal burst every 30 seconds |

### 2.2 Fold Wake Signature
The IEB includes a miniature fold wake emitter — a small device that creates a detectable but harmless spacetime disturbance approximately 10^-6 the strength of a Mark-I fold wake. This signature is detectable at significantly greater range than electromagnetic signals.

| Parameter | Value |
|---|---|
| **Fold wake signature type** | Standardized distress pattern (3 short, 3 long, 3 short — analogous to Morse SOS) |
| **Effective range (fold wake)** | 0.5 lightyears (detection by FEMS-equipped vessels) |
| **Exotic matter consumption** | 0.00001 grams per hour of operation |
| **Exotic matter reserve** | 0.01 grams (1,000 hours of operation) |

### 2.3 QEC Burst (if equipped)
Vessels with QEC arrays may configure the IEB to transmit a single distress burst via QEC upon activation, reaching the paired station instantaneously. This is a one-time transmission (QEC bandwidth is too limited for repeated distress calls).

## 3. Physical Specifications

| Parameter | Value |
|---|---|
| **Dimensions** | 0.6m x 0.4m x 0.4m |
| **Mass** | 45 kg |
| **Hull** | Impact-resistant titanium-composite, rated to 200g shock |
| **Buoyancy** | Positive (floats in water — applicable for emergency ocean landings) |
| **Operating temperature** | -200C to +150C |
| **Color** | International Orange with reflective striping |
| **Visibility** | Integral strobe light (visible to 50 km in atmosphere, 500 km in vacuum) |

## 4. Power System

| Parameter | Value |
|---|---|
| **Primary power** | Radioisotope thermoelectric generator (RTG), rated for 25 years |
| **Secondary power** | Lithium-deuterium battery, 30 days |
| **Power output** | 50 watts continuous |
| **Operational endurance (electromagnetic only)** | 25 years |
| **Operational endurance (electromagnetic + fold wake)** | 1,000 hours (41 days) — limited by exotic matter reserve |

## 5. Activation

### 5.1 Manual Activation
Accessible from the bridge, engineering section, and escape pods. Requires deliberate two-step activation (cover lift + button press) to prevent accidental triggering.

### 5.2 Automatic Activation
The IEB activates automatically upon:
- Loss of vessel main power for more than 60 seconds
- Detection of catastrophic hull breach (pressure drop > 50% in < 10 seconds)
- Escape pod deployment
- SMLC containment failure alarm

### 5.3 Ejection
The IEB is mounted in an external hull cradle with explosive bolt ejection. Upon activation, the beacon is ejected to a distance of 500 meters from the vessel. This ensures the beacon survives even if the vessel is subsequently destroyed.

## 6. Detection and Response

When a distress signal is detected by any foldstream vessel:

1. The vessel's communication system automatically alerts the commanding officer.
2. Under the Geneva Protocols, all vessels are legally required to render assistance or relay the distress signal if unable to assist.
3. The detecting vessel transmits the distress data to the nearest TFA Fleet Command via QEC.
4. TFA Search and Rescue coordinates response. Average response time: 4–21 days (depending on distance and available assets).

## 7. Maintenance

- Annual functional test (automated self-test plus manual activation drill)
- RTG power output check every 5 years
- Exotic matter reserve check every 2 years (fold wake emitter)
- Explosive bolt replacement every 15 years
- Full system overhaul every 10 years at certified facility

## 8. Regulatory Requirement

All foldstream vessels — military, civilian, and commercial — are required to carry at least one operational IEB per the Geneva Protocols, Article 12. Vessels carrying more than 50 persons must carry two IEBs. Failure to carry an operational IEB is grounds for immediate grounding.

## 9. Manufacturer

TransPacific Aerospace, Division of Nexus Corporate Consortium
Primary facility: Singapore Aerospace Complex, Earth

---

*Filed under: TFA Equipment Specifications Archive*
*[See: technical/damage-control-manual.md]*
*[See: technical/procedure-emergency-fold-abort.md]*
