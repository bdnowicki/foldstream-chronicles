---
title: "Field Modification: Point Defense Tracking Algorithm Update (FM-2280-005)"
type: technical
universe: "The Foldstream Epoch"
era: "Reclamation Era"
date_in_universe: "5 June 2280 STC"
author_in_universe: "TFA Weapons Systems Division, Defensive Systems Branch"
word_count_target: 1000
classification: "RESTRICTED"
cross_references:
  - technical/weapons-systems-overview.md
  - technical/design-doc-fold-torpedo-2260.md
---

# FIELD MODIFICATION NOTICE

**FM Number:** FM-2280-005
**Title:** Point Defense Tracking Algorithm Update
**Priority:** MANDATORY (Military vessels); RECOMMENDED (Civilian vessels)
**Applicable Vessels:** All vessels equipped with automated point defense laser arrays
**Issued by:** TFA Weapons Systems Division, Defensive Systems Branch
**Date:** 5 June 2280 STC
**Compliance Deadline:** Military vessels: 31 August 2280 STC. Civilian vessels: next scheduled maintenance.

---

## 1. Problem Description

1.1 The automated point defense laser array is standard equipment on all military vessels and most civilian foldstream vessels. Its primary function is to intercept incoming projectiles, missiles, and micro-debris before they impact the hull.

1.2 The current tracking algorithm (PD-TRACK-240, deployed since 2240) was designed to engage conventional kinetic threats — railgun projectiles, conventional missiles, and natural debris. These threats have predictable ballistic trajectories that the algorithm models accurately.

1.3 Post-war tactical analysis has identified a class of threats that the PD-TRACK-240 algorithm handles poorly: **high-velocity terminal-phase fold torpedo fragments**. When a fold torpedo emerges from fold transit near a target, it spends approximately 6 seconds in normal space before impact. During this phase, the torpedo may fragment or deploy decoy elements. The current algorithm treats each fragment as an independent ballistic threat and engages them sequentially — wasting shots on non-threatening fragments while the warhead-bearing body approaches unengaged.

1.4 Additionally, the algorithm's target prioritization does not account for exotic matter warheads. A fold torpedo's 0.1 gram exotic matter payload represents a categorically different threat level than a conventional projectile, and should be prioritized above all other targets.

---

## 2. Modification Description

### 2.1 Summary

Replace the PD-TRACK-240 tracking algorithm with PD-TRACK-280, which incorporates fold torpedo recognition, fragment discrimination, and exotic matter threat prioritization.

### 2.2 Algorithm Improvements

| Feature | PD-TRACK-240 | PD-TRACK-280 |
|---|---|---|
| **Threat classification** | All targets treated as generic kinetic threats | Targets classified by type: projectile, missile, debris, fold torpedo, fragment |
| **Fold torpedo recognition** | None | Detects fold transit termination signature (gravitational wave pulse) and classifies emerging objects as potential fold torpedoes |
| **Fragment discrimination** | None (each fragment engaged equally) | Analyzes fragment mass, trajectory, and energy signature to identify warhead-bearing body |
| **Threat prioritization** | Closest target first | Exotic matter threats first, then by kinetic energy, then by proximity |
| **Engagement efficiency** | Sequential engagement | Simultaneous multi-target engagement (up to 4 laser turrets on a single target for rapid kill) |
| **False positive rate** | 2.1% (engages non-threats) | 0.4% (improved target discrimination) |

### 2.3 Performance Metrics (Simulation)

| Scenario | PD-TRACK-240 | PD-TRACK-280 |
|---|---|---|
| Single fold torpedo (6-sec terminal phase) | 12% intercept probability | 45% intercept probability |
| Fold torpedo with 4 decoy fragments | 3% intercept probability | 38% intercept probability |
| Conventional railgun salvo (10 projectiles) | 78% kill rate | 82% kill rate |
| Micro-debris field | 95% clearance | 96% clearance |

2.3.1 The PD-TRACK-280 significantly improves fold torpedo intercept probability. However, even at 45%, point defense is not a reliable counter to fold torpedoes — foldstream interdiction remains the primary defense. Point defense provides a last-ditch layer.

---

## 3. Installation

### 3.1 Materials Required

| Item | Quantity | Specification |
|---|---|---|
| PD-TRACK-280 software module | 1 | TFA-PD-SW-280 (loaded on update chip) |
| Gravitational wave sensor adapter | 1 per vessel | TFA-GWS-PD-280 (interfaces vessel's gravimetric sensors with point defense fire control) |

### 3.2 Installation Procedure

**Estimated time:** 6 hours (2-person weapons maintenance team)
**Prerequisites:** Point defense system in SAFE mode. No active threat environment.

1. Set all point defense turrets to SAFE mode (verify on fire control console)
2. Install gravitational wave sensor adapter:
   a. Connect TFA-GWS-PD-280 adapter between vessel's gravimetric sensor data bus and point defense fire control computer
   b. Verify data link (adapter self-test: PASS required)
3. Install PD-TRACK-280 software:
   a. Insert TFA-PD-SW-280 chip into fire control computer update slot
   b. Execute update (automatic installation: approximately 20 minutes)
   c. Verify software version: PD-TRACK-280 v1.0
4. Conduct system calibration:
   a. Run PD-TRACK-280 target recognition self-test (presents simulated threat scenarios)
   b. All 12 test scenarios must be correctly classified
   c. Response time for threat classification: <0.5 seconds per target
5. Conduct live tracking test:
   a. Deploy calibration target drone at 500 km
   b. Command point defense to track (NOT engage) the drone
   c. Verify tracking accuracy: <0.01 degree pointing error
6. Restore point defense to operational mode
7. Record modification in weapons maintenance log

### 3.3 Acceptance Criteria

| Parameter | Requirement |
|---|---|
| Software version | PD-TRACK-280 v1.0 |
| Self-test scenarios | 12/12 correct classification |
| Classification response time | <0.5 seconds |
| Tracking accuracy | <0.01 degree pointing error |
| Gravitational wave adapter | Self-test PASS |

---

## 4. Operational Notes

4.1 PD-TRACK-280 is backward-compatible with PD-TRACK-240 engagement modes. Operators can select "legacy mode" if the new algorithm produces unexpected behavior in a specific tactical situation — though this is not recommended for any scenario involving fold torpedo threats.

4.2 The gravitational wave sensor adapter enables the point defense system to detect fold transit termination signatures — the brief gravitational wave pulse that occurs when a fold torpedo (or any fold-equipped object) exits fold transit. This provides approximately 0.5 seconds of additional warning before the torpedo becomes visible on conventional sensors.

4.3 Civilian vessels: while civilian vessels are unlikely targets for fold torpedoes, the PD-TRACK-280's improved debris and projectile discrimination benefits all vessels. The fold torpedo recognition features are dormant unless a fold transit termination is detected nearby.

---

## 5. Safety

> **WARNING:** Point defense must remain in SAFE mode throughout the installation. Accidental discharge of laser turrets during maintenance is immediately lethal and can damage adjacent vessels or station infrastructure.

> **NOTE:** The PD-TRACK-280 software is classified at the RESTRICTED level. Do not distribute the update chip to unauthorized personnel or non-allied vessels.

---

*Authorized by: Commander Reyes-Okafor, Defensive Systems Branch*
*End of FM-2280-005*
