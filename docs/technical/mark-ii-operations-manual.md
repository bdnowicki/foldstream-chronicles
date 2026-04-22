---
title: "Mark-II Foldstream Engine: Operations and Maintenance Manual (TFA-TM-0248)"
type: technical
universe: "The Foldstream Epoch"
era: "Fracture Era"
date_in_universe: "01 March 2252 STC"
author_in_universe: "TFA Engineering Corps"
word_count_target: 3000
classification: "RESTRICTED"
cross_references:
  - technical/foldstream-theory-manual.md
  - technical/mark-i-operations-manual.md
  - technical/exotic-matter-handling.md
  - technical/fold-sickness-medical-protocol.md
  - technical/interdiction-systems-manual.md
  - technical/safety-bulletin-fold-envelope-collapse.md
---

# Mark-II Foldstream Engine: Operations and Maintenance Manual

**Publication Reference:** TFA-TM-0248
**Distribution:** RESTRICTED — Authorized Personnel Only
**Prepared by:** TFA Engineering Corps, Luna Fleet Command
**Effective Date:** 01 March 2252 STC

> **NOTICE:** This manual is classified RESTRICTED. Distribution is limited to TFA-certified Mark-II Foldstream Engineers, vessel commanding officers, and designated maintenance personnel. The Mark-II engine represents a significant capability advancement over the Mark-I; operational security protocols are correspondingly elevated.

---

## 1. Engine Specifications

### 1.1 Performance Summary

| Parameter | Value |
|---|---|
| **Designation** | Mark-II Foldstream Engine |
| **Certification Date** | 01 January 2248 STC |
| **Effective Velocity** | 25c (sustained cruise) |
| **Maximum Fold Range** | 50 lightyears per fold sequence |
| **Cooldown Period** | 36 hours between fold sequences |
| **Crew/Passenger Capacity** | Up to 500 (capital-class vessels) |
| **Exotic Matter Consumption** | 6.8 grams per lightyear |
| **Minimum Safe Distance from Gravity Wells** | 0.3 AU |
| **Containment System** | SMLC-III (7-layer magnetic lattice with active feedback) |
| **Engine Mass** | 580 tonnes |
| **Engine Dimensions** | 24m x 16m x 16m (cylindrical) |
| **Fold Initiation Time** | 2 minutes 15 seconds |
| **Emergency Jettison Time** | 0.15 seconds |
| **Service Life** | 75 years (with regular overhaul) |

### 1.2 Key Improvements Over Mark-I

| Feature | Mark-I | Mark-II |
|---|---|---|
| Effective velocity | 8c | 25c (3.1x improvement) |
| Maximum fold range | 15 ly | 50 ly (3.3x improvement) |
| Cooldown period | 72 hours | 36 hours (50% reduction) |
| Fold initiation time | 4 min 30 sec | 2 min 15 sec (50% reduction) |
| Containment layers | 5 (passive) | 7 (active feedback) |
| Emergency jettison | 0.3 sec | 0.15 sec (50% faster) |
| Service life | 50 years | 75 years (50% increase) |
| Exotic matter consumption | 2.3 g/ly | 6.8 g/ly (2.95x increase) |

> **OPERATIONAL NOTE:** The Mark-II's primary advantage — dramatically improved speed and range — comes at the cost of substantially higher exotic matter consumption. Mission planning must account for this increased consumption rate. A Mark-II transit to Gliese 667 C (23.6 lightyears) consumes 160.5 grams of exotic matter, compared to 54.3 grams for a Mark-I transit of the same distance.

### 1.3 Physical Layout

```
  MARK-II ENGINE ASSEMBLY — SIDE VIEW (Simplified)

  +--------------------------------------------------------------------+
  |                                                                    |
  |  [A] EXOTIC MATTER    [B] CONTAINMENT    [C] LATTICE    [D] AFB   |
  |      FEED SYSTEM          CORE           PROJECTORS     ARRAY     |
  |                                                                    |
  |  +----------+       +--------------+    +------------+ +--------+ |
  |  | EM       |------>| SMLC-III     |--->| 7-Layer    | | Active | |
  |  | Reserve  |       | Annihil.     |    | Magnetic   | | Feed-  | |
  |  | Tanks    |       | Chamber      |    | Lattice    | | back   | |
  |  | (x8)     |       | (dual-wall)  |    | Array      | | Sensors| |
  |  +----------+       +--------------+    +------------+ +--------+ |
  |                                                                    |
  |  [E] POWER COUPLING    [F] CONTROL       [G] JETTISON             |
  |      (dual redundant       INTERFACE      EXPLOSIVE                |
  |       from main            (to bridge +    BOLTS (x12)             |
  |       reactor)              aux. eng.)                             |
  |                                                                    |
  +--------------------------------------------------------------------+
       <-------------- 24 meters -------------->
```

1.3.1 The Mark-II engine assembly is 41% larger and 70% heavier than the Mark-I. It requires capital-class vessel hulls (minimum 150 meters length) for proper installation.

1.3.2 The SMLC-III containment system introduces **active feedback** — a network of 2,048 magnetic field sensors embedded in the containment core that continuously monitor field coherence and automatically adjust magnetic field strength in real time. This eliminates the majority of single-layer variance events that required manual intervention on the Mark-I.

1.3.3 The engine is secured by 12 explosive bolt assemblies (increased from 8 on the Mark-I) to handle the greater mass during emergency jettison.

---

## 2. Pre-Flight Procedures

### 2.1 Exotic Matter Loading

> **WARNING:** The Mark-II consumes exotic matter at 6.8 grams per lightyear — nearly three times the Mark-I rate. Mission planners must calculate exotic matter requirements with extreme precision. Insufficient reserves mid-transit will result in fold termination in deep space.

2.1.1 Conduct full SMLC-III containment diagnostic. All seven magnetic layers must register within tolerance (variance < 0.0008%). Active feedback system must report nominal status.

2.1.2 Connect shore-side SMLC transfer conduit to engine feed ports Alpha-1 and Alpha-2 (dual feed ports for faster loading). Transfer rate: maximum 0.15 grams per minute per port.

2.1.3 Standard loading: mission requirement + 30% reserve margin + 1.0 gram emergency reserve. The higher reserve margin reflects the Mark-II's increased consumption rate.

2.1.4 Seal both feed ports. Conduct post-loading containment verification with active feedback system engaged.

### 2.2 Pre-Transit Checklist

1. [ ] SMLC-III containment integrity verified — all 7 layers within tolerance, active feedback nominal
2. [ ] Exotic matter reserve confirmed adequate (mission requirement + 30% + 1.0g emergency)
3. [ ] Reactor output stable at minimum 96% capacity (increased from 94% for Mark-I)
4. [ ] Lattice projector alignment verified — geometric coherence within 0.0003 radians
5. [ ] Active feedback calibration check — all 2,048 sensors responding
6. [ ] Navigation solution loaded and verified by two independent officers
7. [ ] Minimum safe distance from nearest gravity well confirmed (>0.3 AU)
8. [ ] All crew and passengers secured for fold transit
9. [ ] Medical officer confirms MID screening compliance
10. [ ] QEC status confirmed (if equipped)
11. [ ] Emergency jettison system tested and armed (all 12 bolts)
12. [ ] Interdiction detection array active — confirm no interdiction fields in range
13. [ ] External communication: departure notification transmitted

---

## 3. Fold Transit Procedures

### 3.1 Standard Fold Initiation Sequence

**Duration: 2 minutes 15 seconds**

| Time (mm:ss) | Action |
|---|---|
| 00:00 | Commanding Officer orders "Initiate fold sequence" |
| 00:00 | Chief Engineer engages fold initiation |
| 00:10 | Reactor output to 100%. SMLC-III containment lattice energizes |
| 00:25 | Active feedback system enters transit monitoring mode |
| 00:30 | Exotic matter feed begins. Annihilation commences |
| 00:50 | Lattice projectors activate. Fold envelope begins forming |
| 01:10 | Fold envelope detected on external sensors |
| 01:30 | Envelope stabilizes. Streaming micro-folds commence |
| 02:00 | Effective velocity reaches cruise speed (25c) |
| 02:15 | **FOLD TRANSIT CONFIRMED** |

3.1.1 Abort during initiation consumes approximately 0.4 grams of exotic matter and requires a 4-hour partial cooldown.

### 3.2 Interdiction Detection

3.2.1 The Mark-II incorporates an interdiction detection array capable of sensing foldstream interdiction fields within 3 AU. If an interdiction field is detected during pre-initiation or initiation:

1. **Pre-initiation detection:** Do not initiate. The fold envelope cannot form within an active interdiction zone. Attempting initiation within an interdiction field will cause immediate initiation failure and may damage the SMLC-III active feedback sensors.

2. **Detection during initiation (before T+00:50):** Abort initiation immediately. The envelope has not yet begun forming; abort is non-destructive.

3. **Detection during initiation (after T+00:50):** The envelope is partially formed. Abort will cause a partial envelope collapse. Damage to lattice projectors is likely. Emergency cooldown: 48 hours.

> **WARNING:** Foldstream interdiction cannot affect a vessel already in fold transit. If the interdiction field is detected only after T+02:15 (transit confirmed), no action is required — the vessel will transit through the interdiction zone safely. [See: technical/interdiction-systems-manual.md]

### 3.3 In-Transit Monitoring

3.3.1 The SMLC-III active feedback system handles most containment variance events automatically. However, the Foldstream Watch Officer must monitor:

- **Active feedback status:** All 2,048 sensors reporting. If more than 50 sensors (2.4%) are offline, execute fold termination.
- **Containment field coherence:** Monitored automatically; manual override available. Variance exceeding 0.004% on any layer triggers automatic corrective action. If correction fails within 60 seconds, the system automatically initiates fold termination.
- **Exotic matter consumption rate:** Must remain within 3% of predicted rate (tighter tolerance than Mark-I due to higher consumption).
- **Lattice projector temperature:** Maximum 360 K. The Mark-II projectors run hotter than the Mark-I due to increased power throughput.
- **Fold geometry symmetry index:** Must remain above 0.998 (tighter than Mark-I's 0.997 due to higher effective velocity).

3.3.2 Standard watch rotation: 4-hour watches, 3 qualified engineers on duty at all times (increased from 2 for the Mark-I).

### 3.4 Standard Fold Termination

**Duration: Approximately 30 seconds**

| Time (mm:ss) | Action |
|---|---|
| 00:00 | Termination ordered or auto-triggered |
| 00:03 | Exotic matter feed ceases |
| 00:08 | Lattice projectors begin de-energization |
| 00:12 | Active feedback system transitions to post-transit diagnostic mode |
| 00:18 | Fold envelope collapse begins (controlled) |
| 00:25 | Envelope fully collapsed |
| 00:30 | **FOLD TRANSIT COMPLETE** |

3.4.1 Typical positional accuracy: within 0.005 AU of planned exit point (improved over Mark-I).

---

## 4. Cooldown and Recalibration

### 4.1 Mandatory Cooldown Period: 36 Hours

| Hour | Task |
|---|---|
| 0–4 | Thermal dissipation |
| 4–12 | SMLC-III layer-by-layer diagnostic (automated with active feedback data) |
| 12–20 | Lattice projector recalibration |
| 20–28 | Exotic matter feed system purge and replenishment |
| 28–36 | Full containment integrity verification. Pre-transit checklist |

4.1.1 The Mark-II's reduced cooldown (36 hours vs. 72 hours for the Mark-I) is achieved through the active feedback system's ability to maintain tighter containment tolerances during transit, resulting in less lattice stress requiring recalibration.

> **WARNING:** As with the Mark-I, premature fold initiation before cooldown completion risks containment failure. The shorter cooldown period does not indicate lesser risk — it reflects improved engineering, not relaxed safety standards.

---

## 5. Emergency Procedures

### 5.1 Containment Alert During Transit

5.1.1 The SMLC-III active feedback system will automatically attempt to correct containment variance events. The Foldstream Watch Officer should:

1. Monitor active feedback response. In most cases, the system will correct the variance within 15 seconds.
2. If automatic correction fails after 60 seconds, the system will automatically initiate fold termination. Do not override this automatic termination.
3. If automatic termination fails, execute manual emergency fold termination.
4. If manual termination fails, execute emergency jettison.

### 5.2 Emergency Fold Termination

5.2.1 Bypasses controlled de-energization. Lattice projectors are cut immediately. The active feedback system records all sensor data for post-incident analysis.

5.2.2 Post-emergency termination cooldown: 72 hours (same as a full Mark-I cooldown).

5.2.3 Positional error following emergency termination: up to 0.05 AU.

### 5.3 Emergency Engine Jettison

5.3.1 The Mark-II jettison system activates 12 explosive bolts in 0.15 seconds. Dual-key activation required (engineering console + bridge override).

5.3.2 Survival probability following mid-transit jettison: estimated 15–22% (slightly improved over Mark-I due to faster jettison time and improved hull structural design on capital-class vessels).

> **WARNING:** Mid-transit jettison remains a last-resort procedure. The improved survival probability does not make it routine. [See: technical/safety-bulletin-fold-envelope-collapse.md]

### 5.4 Active Feedback System Failure

5.4.1 If the active feedback system fails entirely during transit (all 2,048 sensors offline), the Mark-II engine can be operated in "passive mode" — effectively reverting to Mark-I-class manual containment monitoring. However:

- Passive mode requires immediate reduction of effective velocity to 12c (reduction in streaming rate)
- All 3 on-duty engineers must shift to manual containment monitoring
- Fold termination should be executed at the earliest safe opportunity
- The engine must not be operated in passive mode for more than 6 hours

---

## 6. Maintenance Schedule

### 6.1 Routine Maintenance

| Interval | Task |
|---|---|
| After every fold sequence | Post-transit diagnostic (automated via active feedback) |
| Every 60 days | Full containment integrity assessment (6-hour procedure) |
| Every 150 days | Lattice projector replacement (preventive) |
| Every 300 days | Active feedback sensor calibration (full array) |
| Every 365 days | Complete engine assembly inspection (vessel in port) |
| Every 7 years | Major overhaul (vessel docked, 45-day procedure) |
| Every 20 years | Containment core replacement |

### 6.2 Component Service Life

| Component | Service Life | Replacement Time |
|---|---|---|
| SMLC-III Containment Core | 20 years | 96 hours (dry dock) |
| Lattice Projector Array | 150 days (preventive) | 18 hours |
| Active Feedback Sensor Array | 5 years | 36 hours |
| Exotic Matter Feed Injectors | 3 years | 12 hours |
| Explosive Bolt Assemblies (x12) | 10 years or 1 firing | 6 hours |
| Power Coupling Interface (dual) | 30 years | 36 hours (dry dock) |
| Control Interface Modules | 10 years | 2 hours |

### 6.3 Active Feedback System Maintenance

6.3.1 The active feedback system's 2,048 sensors require periodic calibration to maintain accuracy. Sensors that drift beyond calibration tolerance must be replaced individually — the system can tolerate up to 100 failed sensors (4.9%) before degraded operation is declared, and up to 200 (9.8%) before the engine is restricted to passive mode only.

6.3.2 Sensor replacement is a field-serviceable operation that can be performed by Mark-II certified engineers without dry dock facilities.

---

## 7. Exotic Matter Consumption Planning

### 7.1 Mission Planning Tables

| Destination (from Sol) | Distance (ly) | EM Required (g) | EM with 30% Reserve (g) | Total with Emergency (g) |
|---|---|---|---|---|
| Proxima Centauri | 4.24 | 28.8 | 37.5 | 38.5 |
| Tau Ceti | 11.9 | 80.9 | 105.2 | 106.2 |
| Epsilon Eridani | 10.5 | 71.4 | 92.8 | 93.8 |
| 61 Cygni | 11.4 | 77.5 | 100.8 | 101.8 |
| Gliese 667 C | 23.6 | 160.5 | 208.7 | 209.7 |

7.1.1 These figures assume a single fold sequence for destinations within the 50-lightyear maximum range. For destinations beyond 50 lightyears, multiple sequences are required, and consumption calculations must account for the additional overhead of each fold initiation (approximately 0.4 grams per initiation).

> **STRATEGIC NOTE:** The Mark-II's exotic matter consumption rate of 6.8 grams per lightyear represents the engine's most significant operational limitation. During the early deployment period, this consumption rate contributed to strategic concerns about exotic matter supply sustainability. All Mark-II operations must be planned with careful attention to available exotic matter reserves and resupply schedules.

---

## 8. Compatibility and Transition Notes

### 8.1 Mark-I to Mark-II Transition

8.1.1 Personnel transitioning from Mark-I to Mark-II operations must complete the TFA Mark-II Conversion Course (6 weeks) in addition to their existing Mark-I certification.

8.1.2 Mark-II exotic matter reserves are not interchangeable with Mark-I reserves. While the exotic matter itself is identical, the SMLC-III containment units use a different magnetic field geometry than the SMLC-II units. Transfer between systems requires a compatible adapter (TFA Part No. EM-ADAPT-23).

8.1.3 Mark-II vessels can operate in Mark-I shipping lanes and use Mark-I port facilities, but Mark-II engines require larger maintenance bays and heavier crane equipment for component replacement.

---

## 9. Document Control

This manual is maintained by the TFA Engineering Corps, Luna Fleet Command.

**Current revision:** Revision 1 (01 March 2252 STC)
**Classification review date:** 01 March 2257 STC

For technical inquiries, contact: TFA Engineering Corps, Mark-II Programs Office, Luna Fleet Command, Tycho Crater, Luna.

*End of Document TFA-TM-0248*
