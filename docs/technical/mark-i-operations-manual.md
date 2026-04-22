---
title: "Mark-I Foldstream Engine: Operations and Maintenance Manual (TFA-TM-0125)"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "15 June 2130 STC"
author_in_universe: "TFA Engineering Corps"
word_count_target: 3000
classification: "RESTRICTED"
cross_references:
  - technical/foldstream-theory-manual.md
  - technical/exotic-matter-handling.md
  - technical/fold-sickness-medical-protocol.md
  - technical/safety-bulletin-fold-envelope-collapse.md
  - technical/damage-control-manual.md
---

# Mark-I Foldstream Engine: Operations and Maintenance Manual

**Publication Reference:** TFA-TM-0125
**Distribution:** RESTRICTED — Authorized Personnel Only
**Prepared by:** TFA Engineering Corps, Luna Fleet Command
**Effective Date:** 15 June 2130 STC

> **NOTICE:** This manual is classified RESTRICTED. Distribution is limited to TFA-certified Foldstream Engineers, vessel commanding officers, and designated maintenance personnel. Unauthorized disclosure is a violation of TFA Regulation 12-4 and is subject to criminal prosecution.

---

## 1. Engine Specifications

### 1.1 Performance Summary

| Parameter | Value |
|---|---|
| **Designation** | Mark-I Foldstream Engine |
| **Certification Date** | 10 January 2125 STC |
| **Effective Velocity** | 8c (sustained cruise) |
| **Maximum Fold Range** | 15 lightyears per fold sequence |
| **Cooldown Period** | 72 hours between fold sequences |
| **Crew/Passenger Capacity** | Up to 200 (colony-class vessels) |
| **Exotic Matter Consumption** | 2.3 grams per lightyear |
| **Minimum Safe Distance from Gravity Wells** | 0.5 AU |
| **Containment System** | SMLC-II (5-layer magnetic lattice) |
| **Engine Mass** | 340 tonnes |
| **Engine Dimensions** | 18m x 12m x 12m (cylindrical) |
| **Fold Initiation Time** | 4 minutes 30 seconds |
| **Emergency Jettison Time** | 0.3 seconds |
| **Service Life** | 50 years (with regular overhaul) |

### 1.2 Physical Layout

```
  MARK-I ENGINE ASSEMBLY — SIDE VIEW (Simplified)

  +----------------------------------------------------------+
  |                                                          |
  |  [A] EXOTIC MATTER    [B] CONTAINMENT    [C] LATTICE    |
  |      FEED SYSTEM          CORE           PROJECTORS     |
  |                                                          |
  |  +--------+         +------------+      +-----------+   |
  |  | EM     |-------->| SMLC-II    |----->| 5-Layer   |   |
  |  | Reserve|         | Annihil.   |      | Magnetic  |   |
  |  | Tanks  |         | Chamber    |      | Lattice   |   |
  |  | (x4)   |         |            |      | Array     |   |
  |  +--------+         +------------+      +-----------+   |
  |                                                          |
  |  [D] POWER COUPLING    [E] CONTROL      [F] JETTISON   |
  |      (from main        INTERFACE         EXPLOSIVE      |
  |       reactor)         (to bridge)       BOLTS (x8)     |
  |                                                          |
  +----------------------------------------------------------+
       <------- 18 meters ------->
```

1.2.1 The Mark-I engine assembly is a self-contained cylindrical unit mounted at the aft of the vessel. The assembly comprises six primary subsystems: exotic matter feed, containment core, lattice projectors, power coupling, control interface, and emergency jettison.

1.2.2 The engine is connected to the vessel hull by eight explosive bolt assemblies that enable emergency jettison in 0.3 seconds.

---

## 2. Pre-Flight Procedures

### 2.1 Exotic Matter Loading

> **WARNING:** Exotic matter handling requires SMLC-certified personnel. Contact between exotic matter and normal matter causes annihilation, releasing approximately 0.5 kilotons of energy per gram. All loading operations must follow TFA-SM-0180. [See: technical/exotic-matter-handling.md]

2.1.1 Verify SMLC-II containment integrity using the Mark-I Containment Diagnostic Suite (CDS). All five magnetic layers must register within tolerance (variance < 0.001%).

2.1.2 Connect shore-side SMLC transfer conduit to engine feed port Alpha-1.

2.1.3 Initiate transfer sequence. Monitor containment field coherence throughout transfer. Transfer rate: maximum 0.1 grams per minute.

2.1.4 Upon completion, verify reserve quantity against mission plan requirements. Standard loading: mission requirement + 25% reserve margin + 0.5 grams emergency reserve.

2.1.5 Seal feed port Alpha-1. Conduct post-loading containment verification.

### 2.2 Pre-Transit Checklist

The following checklist must be completed by the Chief Engineer and countersigned by the Commanding Officer prior to fold initiation:

1. [ ] SMLC-II containment integrity verified — all 5 layers within tolerance
2. [ ] Exotic matter reserve quantity confirmed adequate for planned transit
3. [ ] Reactor output stable at minimum 94% capacity
4. [ ] Lattice projector alignment verified — geometric coherence within 0.0005 radians
5. [ ] Navigation solution loaded and verified by two independent officers
6. [ ] Minimum safe distance from nearest gravity well confirmed (>0.5 AU)
7. [ ] All crew and passengers secured for fold transit
8. [ ] Medical officer confirms no MID-susceptible individuals aboard without LP-7 protocol authorization
9. [ ] QEC status confirmed (if equipped)
10. [ ] Emergency jettison system tested and armed
11. [ ] External communication: departure notification transmitted to nearest TFA traffic control

---

## 3. Fold Transit Procedures

### 3.1 Standard Fold Initiation Sequence

**Duration: 4 minutes 30 seconds**

| Time (mm:ss) | Action |
|---|---|
| 00:00 | Commanding Officer orders "Initiate fold sequence" |
| 00:00 | Chief Engineer engages fold initiation on engineering console |
| 00:15 | Reactor output increases to 100%. Containment lattice energizes |
| 00:45 | Exotic matter feed begins. Annihilation process commences |
| 01:30 | Lattice projectors activate. Fold envelope begins forming |
| 02:00 | Fold envelope detected on external sensors (compression/expansion gradient visible) |
| 03:00 | Fold envelope stabilizes. Streaming micro-folds commence |
| 04:00 | Effective velocity reaches cruise speed (8c) |
| 04:30 | **FOLD TRANSIT CONFIRMED.** Ship is now in fold transit |

3.1.1 During the 4-minute-30-second initiation window, the engine is vulnerable to disruption. If any containment alarm triggers during initiation, the Chief Engineer must execute an immediate abort. Abort during initiation is non-destructive but consumes approximately 0.2 grams of exotic matter and requires a 6-hour partial cooldown before re-attempt.

### 3.2 In-Transit Operations

3.2.1 During fold transit, the Chief Engineer or designated Foldstream Watch Officer must monitor the following parameters continuously:

- **Containment field coherence:** All 5 SMLC-II layers. Variance must remain below 0.003% during transit. If any layer exceeds 0.005%, execute immediate fold termination.
- **Exotic matter consumption rate:** Must remain within 5% of predicted rate. Deviation indicates lattice geometry drift.
- **Lattice projector temperature:** Maximum 340 K. Exceeding 360 K requires fold termination.
- **Reactor output:** Minimum 92% during transit. Below 90% risks envelope instability.
- **Fold geometry symmetry index:** Must remain above 0.997 (on a scale of 0 to 1). Below 0.995, execute immediate fold termination.

3.2.2 Communication with the external universe via electromagnetic means is impossible during fold transit. QEC communication remains functional.

3.2.3 Standard watch rotation during fold transit: 4-hour watches, 2 qualified engineers on duty at all times.

### 3.3 Standard Fold Termination Sequence

**Duration: Approximately 45 seconds**

| Time (mm:ss) | Action |
|---|---|
| 00:00 | Commanding Officer orders "Terminate fold sequence" or navigation system triggers automatic termination at destination |
| 00:05 | Exotic matter feed ceases |
| 00:10 | Lattice projectors begin powered de-energization |
| 00:20 | Fold envelope collapse begins (controlled) |
| 00:35 | Envelope fully collapsed. Vessel in normal space |
| 00:45 | **FOLD TRANSIT COMPLETE.** Position verification commences |

3.3.1 Upon termination, the navigation officer must immediately verify the vessel's position against the planned exit coordinates. Typical positional accuracy: within 0.01 AU of planned exit point.

3.3.2 The vessel's fold wake will persist for approximately 48 hours and is detectable by sensor-equipped vessels within 2 AU.

---

## 4. Cooldown and Recalibration

### 4.1 Mandatory Cooldown Period: 72 Hours

4.1.1 Following fold termination, the containment lattice requires a minimum 72-hour cooldown and recalibration period before the next fold sequence can be initiated. This is a hard limit imposed by the thermal and magnetic properties of the SMLC-II system.

4.1.2 During cooldown, the following maintenance tasks must be completed:

| Hour | Task |
|---|---|
| 0–6 | Thermal dissipation. Engine assembly temperature monitored passively |
| 6–18 | SMLC-II layer-by-layer diagnostic scan |
| 18–36 | Lattice projector recalibration (automated, with manual verification) |
| 36–54 | Exotic matter feed system purge and replenishment from reserves |
| 54–72 | Full containment integrity verification. Pre-transit checklist begins |

> **WARNING:** Attempting fold initiation before the 72-hour cooldown is complete risks containment lattice failure. There are no exceptions to this requirement. Commanding Officers who order premature initiation are personally liable under TFA Regulation 7-19.

---

## 5. Emergency Procedures

### 5.1 Containment Alarm During Transit

5.1.1 If any SMLC-II layer registers variance exceeding 0.005% during fold transit:

1. Sound general alarm: "CONTAINMENT ALERT — ALL HANDS TO EMERGENCY STATIONS"
2. Chief Engineer assesses containment status within 30 seconds
3. If a single layer is affected and variance is below 0.01%: attempt stabilization by increasing magnetic field strength to affected layer (manual override at engineering console)
4. If stabilization fails, or if multiple layers are affected, or if any single layer exceeds 0.01% variance: execute immediate fold termination
5. If fold termination fails: execute emergency jettison

### 5.2 Emergency Fold Termination

5.2.1 Emergency fold termination follows the same sequence as standard termination but bypasses the controlled de-energization phase. The lattice projectors are cut immediately, causing rapid (and stressful) envelope collapse.

5.2.2 Emergency termination is harder on the engine than standard termination. The lattice projectors will require a full recalibration, and the cooldown period extends to 96 hours.

5.2.3 Emergency termination may produce a positional error of up to 0.1 AU from the planned exit point.

### 5.3 Emergency Engine Jettison

> **WARNING:** Emergency jettison during active fold transit has a survival probability of 12–18%. Jettison is authorized ONLY when containment breach is imminent and fold termination has failed.

5.3.1 Emergency jettison procedure:

1. Commanding Officer authorizes jettison: "JETTISON THE ENGINE"
2. Chief Engineer activates jettison sequence (dual-key activation: engineering console + bridge override)
3. Eight explosive bolts fire simultaneously (0.3 seconds)
4. Engine assembly separates from vessel
5. Fold envelope collapses asymmetrically around the vessel
6. Vessel tumbles. All hands brace for impact

5.3.2 Post-jettison, the vessel will have no foldstream capability. Conventional propulsion must be used to reach the nearest inhabited system. The vessel must transmit a distress signal immediately.

### 5.4 Fold Envelope Collapse

5.4.1 Uncontrolled fold envelope collapse is the most dangerous failure mode. Causes include:

- Containment breach during transit
- External interference (foldstream interdiction while in formation phase)
- Power loss exceeding 15% during transit
- Lattice projector catastrophic failure

5.4.2 For prevention procedures, see TFA-SB-0301. [See: technical/safety-bulletin-fold-envelope-collapse.md]

---

## 6. Maintenance Schedule

### 6.1 Routine Maintenance

| Interval | Task |
|---|---|
| After every fold sequence | Post-transit diagnostic (Section 4) |
| Every 90 days | Full containment integrity assessment (8-hour procedure) |
| Every 180 days | Lattice projector replacement (preventive, even if within tolerance) |
| Every 365 days | Complete engine assembly inspection (vessel must be in port) |
| Every 5 years | Major overhaul (vessel docked, 30-day procedure) |
| Every 15 years | Containment core replacement |

### 6.2 Component Service Life

| Component | Service Life | Replacement Time |
|---|---|---|
| SMLC-II Containment Core | 15 years | 72 hours (dry dock) |
| Lattice Projector Array | 180 days (preventive) | 12 hours |
| Exotic Matter Feed Injectors | 2 years | 8 hours |
| Explosive Bolt Assemblies | 10 years or 1 firing | 4 hours |
| Power Coupling Interface | 25 years | 24 hours (dry dock) |
| Control Interface Modules | 10 years | 2 hours |

### 6.3 Condemned Component Disposal

6.3.1 Lattice projectors that have exceeded service life must be disposed of through TFA-certified recycling facilities. Do not dispose of projectors containing residual exotic matter trace contamination through standard waste channels.

6.3.2 SMLC-II containment cores must be returned to Luna Fleet Command for controlled decommissioning.

---

## 7. Operating Limitations

### 7.1 Maximum Fold Range Per Sequence

7.1.1 The Mark-I engine has a maximum fold range of 15 lightyears per fold sequence. Exceeding this distance in a single sequence will deplete the exotic matter feed beyond the lattice's ability to maintain geometric coherence, resulting in envelope instability.

7.1.2 For destinations beyond 15 lightyears, multiple fold sequences with intervening 72-hour cooldowns are required.

### 7.2 Environmental Restrictions

| Condition | Restriction |
|---|---|
| Within 0.5 AU of a gravity well | Fold initiation prohibited |
| Within active foldstream interdiction zone | Fold initiation will fail; do not attempt |
| During solar flare (within 2 AU of affected star) | Fold initiation postponed until flare subsides |
| Vessel mass exceeding 50,000 tonnes | Mark-I engine insufficient; Mark-II required |

### 7.3 Crew Requirements

7.3.1 Minimum qualified engineering crew for fold operations: 4 TFA-certified Foldstream Engineers, with at least 1 holding Senior certification.

7.3.2 All fold-qualified engineers must complete TFA Foldstream Operations Course (12 weeks) and pass certification examination annually.

---

## 8. Troubleshooting Guide

| Symptom | Probable Cause | Action |
|---|---|---|
| Fold initiation fails at T+01:30 | Lattice projector misalignment | Recalibrate projectors; re-attempt after 6 hours |
| Containment variance spike during transit | Micro-debris impact on hull near engine assembly | Assess hull integrity; execute fold termination if variance exceeds limits |
| Exotic matter consumption 10%+ above predicted | Lattice geometry drift | Execute fold termination; full projector recalibration during cooldown |
| Reactor output drops below 92% during transit | Reactor fuel feed issue | Engineering team to reactor. If output drops below 90%, execute fold termination |
| Fold geometry symmetry index below 0.997 | Lattice projector degradation | Execute fold termination; replace projectors |
| Post-transit position error > 0.05 AU | Navigation solution error or lattice geometry drift | Verify navigation systems; full engine diagnostic |

---

## 9. Document Control

This manual is maintained by the TFA Engineering Corps, Luna Fleet Command. Amendments are issued as numbered Engineering Change Notices (ECNs). All holders of this manual are responsible for incorporating ECNs upon receipt.

**Current revision:** Revision 3 (15 June 2130 STC)
**Previous revisions:** Rev 1 (10 January 2125), Rev 2 (22 October 2127)

For technical inquiries, contact: TFA Engineering Corps, Technical Publications Section, Luna Fleet Command, Tycho Crater, Luna.

*End of Document TFA-TM-0125*
