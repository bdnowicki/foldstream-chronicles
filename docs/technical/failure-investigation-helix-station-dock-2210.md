---
title: "Failure Investigation: Helix Station Docking Bay 7 Decompression"
type: technical
universe: "The Foldstream Epoch"
era: "Expansion Era"
date_in_universe: "10 October 2210 STC"
author_in_universe: "Helix Station Engineering, Joint Investigation Board"
word_count_target: 1500
classification: "PUBLIC"
cross_references:
  - technical/engineering-specifications-helix-station.md
  - technical/damage-control-manual.md
---

# FAILURE INVESTIGATION REPORT

**Report Number:** HS-JIB-2210-004
**Facility:** Helix Station, Deep Space
**Date of Incident:** 18 August 2210 STC
**Location:** Docking Bay 7, Central Hub
**Classification:** Structural failure — explosive decompression
**Casualties:** 7 killed, 22 injured
**Investigating Authority:** Helix Station Engineering, Joint Investigation Board (TFA, Compact, Nexus representatives)
**Report Date:** 10 October 2210 STC

---

## 1. Summary

1.1 On 18 August 2210, Docking Bay 7 in Helix Station's central hub experienced an explosive decompression event during the unloading of NCV *Crucible Runner*, a Nexus transport vessel carrying exotic matter containment equipment and standard cargo. The outer pressure door of the docking bay failed catastrophically, venting the bay's atmosphere to space in approximately 4 seconds. Seven personnel were killed and twenty-two injured.

---

## 2. Background

2.1 Helix Station's central hub contains 12 docking bays arranged around the hub's circumference. Each bay accommodates vessels up to 200 meters in length. Docking bays are pressurized compartments sealed by massive outer pressure doors (15m x 20m, 40 tonnes each) that open to vacuum for vessel entry and close for pressurized unloading operations.

2.2 Docking Bay 7 was one of the original 12 bays constructed during Helix Station's building in 2158. At the time of the incident, it had been in continuous service for 52 years.

---

## 3. Sequence of Events

| Time (STC) | Event |
|---|---|
| 0900 | NCV *Crucible Runner* docks at Bay 7. Outer pressure door closed; bay pressurized |
| 0920 | Unloading operations commence. 34 personnel in the bay (12 station dockworkers, 8 *Crucible Runner* crew, 14 Nexus cargo specialists) |
| 1045 | Unloading approximately 60% complete |
| 1045:12 | **Dockworker reports unusual noise — "metallic popping" — from the outer pressure door hinges** |
| 1045:18 | **Bay supervisor orders halt to operations; begins inspection of door** |
| 1045:24 | **Outer pressure door hinge assembly fails catastrophically** |
| 1045:24 | **Door swings outward 3 degrees, breaking pressure seal. Bay decompresses** |
| 1045:28 | Full decompression (4 seconds). Atmosphere, loose cargo, and 3 personnel ejected through the gap |
| 1045:30 | Emergency bulkheads seal at bay entrance, isolating the hub |
| 1046 | *Crucible Runner*'s hull integrity intact; ship's own atmosphere preserved. Vessel crew secure |
| 1047 | Rescue teams respond from adjacent bays |

---

## 4. Casualties

4.1 Seven personnel were killed:
- 3 ejected through the door gap (bodies unrecoverable)
- 2 killed by rapid decompression (pulmonary barotrauma)
- 2 killed by impact with loose cargo during the decompression event

4.2 Twenty-two personnel were injured:
- 8 serious (decompression sickness, barotrauma)
- 14 minor (contusions, lacerations from flying debris)

4.3 All survivors were within the bay's inner section, shielded by cargo containers that partially blocked the decompression wind.

---

## 5. Root Cause Analysis

### 5.1 The Door Hinge Assembly

5.1.1 Each outer pressure door is mounted on 4 hinge assemblies — massive steel pivot mechanisms that bear the door's weight and resist the atmospheric pressure load (approximately 100 kPa across the 300 m^2 door area = 30,000 kN total force, distributed across 4 hinges at 7,500 kN each).

5.1.2 Examination of the failed hinge assembly revealed a fatigue crack that had propagated through approximately 85% of the hinge pin's cross-section. The remaining 15% was insufficient to bear the load, resulting in sudden failure.

### 5.2 Fatigue Mechanism

5.2.1 The hinge pin is subject to cyclic stress every time the door opens and closes. Over 52 years, Bay 7 had conducted approximately 18,000 door cycles. The hinge pin was designed for a fatigue life of 25,000 cycles — well above the actual count.

5.2.2 However, the fatigue life calculation assumed uniform loading. Investigation revealed that Bay 7's door had been operating with a progressive misalignment — the door frame had shifted approximately 3 mm over 52 years due to cumulative thermal expansion/contraction of the hub structure. This misalignment imposed asymmetric loading on hinge 3, increasing its stress by approximately 40% relative to design assumptions.

5.2.3 At 140% of design stress, the hinge pin's effective fatigue life was reduced from 25,000 cycles to approximately 16,000 cycles. At 18,000 cycles, the hinge was operating 2,000 cycles beyond its reduced fatigue life.

### 5.3 Missed Detection

5.3.1 The station's inspection program called for hinge assembly inspection every 5 years. The most recent inspection (March 2208, 2.5 years before the failure) included visual inspection and dimensional measurement but not ultrasonic crack detection.

5.3.2 At the time of the March 2208 inspection, the fatigue crack had likely already initiated but was too small for visual detection. Ultrasonic inspection would have detected it.

---

## 6. Findings

6.1 **Primary finding:** Docking Bay 7's outer pressure door failed due to fatigue cracking of the hinge pin, caused by asymmetric loading from a progressive door frame misalignment.

6.2 **Secondary finding:** The 5-year visual inspection interval was insufficient for detecting fatigue cracks in hinge pins operating under elevated stress. Ultrasonic crack detection was not part of the inspection protocol.

6.3 **Tertiary finding:** The door frame misalignment (3 mm over 52 years) was not monitored. No alignment measurement had been performed since the station's original construction survey.

---

## 7. Recommendations

7.1 **Immediate: Ultrasonic inspection of all 12 docking bay door hinge assemblies.** Results to be reviewed within 30 days. Any hinge showing crack indications must be replaced before the bay is returned to pressurized service.

7.2 **Door frame alignment survey:** Measure the frame alignment of all 12 docking bays and compare to original construction survey data. Bays showing misalignment exceeding 1 mm require engineering assessment of hinge loading.

7.3 **Revised inspection protocol:**
- Ultrasonic crack detection on all hinge pins: annually
- Door frame alignment measurement: every 2 years
- Hinge pin replacement: at 50% of calculated fatigue life (conservative replacement interval)

7.4 **Emergency response improvement:** Install personal emergency pressure suits (PEPS) at all docking bay work stations. PEPS provide 15 minutes of breathable atmosphere and pressure protection — sufficient to survive a decompression event until rescue.

7.5 **Decompression barriers:** Install breakaway cargo restraint barriers that remain anchored during decompression, providing personnel with something to hold and shielding them from the decompression wind.

---

## 8. Implementation

8.1 Immediate hinge inspections completed within 14 days of the incident. Findings:
- Bay 3: early-stage cracking detected in hinge 2 (replaced)
- Bay 9: misalignment of 2.1 mm detected (hinges within acceptable life but placed on enhanced monitoring)
- All other bays: nominal

8.2 PEPS deployment to all docking bays: completed September 2210.

8.3 Decompression barriers: design approved; installation estimated Q1 2211.

---

*Joint Investigation Board Chair: Station Engineer Hiroko Tanaka*
*End of Report HS-JIB-2210-004*
